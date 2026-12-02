# 05 - 网关 Gateway · 路由 · 登录校验 · 配置中心

> 学习时间：2026-12-02
> 环境：JDK 17 (Dragonwell) / Spring Boot 3.2.5 / Spring Cloud 2023.0.1 / Spring Cloud Alibaba 2023.0.1.0
> Nacos 2.3.2 standalone（Docker 容器 `nacos-standalone`，8848 + 9848）
> 实验工程：`~/nacos_lab/cloud-demo`（父 POM + user-service 8081 + order-service 18080 + **gateway 18083**）
> 本篇所有结论均为**本机实跑 + 日志/curl 验证**，不是纯看视频。

---

## 一、这一章到底在解决什么

上一章（04）解决了「服务之间怎么互相找到、怎么互相调用」。
但真实系统的入口只有一个域名，用户不会去记 `user-service:8081`、`order-service:18080`。

**网关 = 所有外部流量的唯一入口（南北向流量）**，它干四件事：

| 职责 | 说明 | 本文对应章节 |
|------|------|------------|
| 路由转发 | `/order/**` 转给 order-service，`/user/**` 转给 user-service | 二、三 |
| 鉴权 | 统一登录校验，校验通过才放行到下游 | 四 |
| 限流/熔断/降级 | 后面 Sentinel 那一章 | 后续 |
| 日志/监控/灰度 | 过滤器链上一个都不落 | 五 |

> **一句话定位**：网关是微服务对外的「前台 + 门卫 + 接线员」。
> 服务内部（东西向）靠 Nacos + OpenFeign；服务对外（南北向）靠 Gateway。

---

## 二、快速搭建：三个概念 + 四步

### 2.1 三个核心概念（务必分清）

- **Route（路由）**：最小转发单元 = `id` + `uri`（目标）+ `predicates`（何时匹配）+ `filters`（匹配后怎么加工）
- **Predicate（断言）**：匹配条件，**必须全部为 true 才走这条路由**（Path / Method / Header / Cookie / Query / Host / After / Before / Between / Weight / RemoteAddr …）
- **Filter（过滤器）**：请求发出前后的加工（StripPrefix / AddRequestHeader / RewritePath / RequestRateLimiter …）

> **判断依据一句话**：Predicate 决定「要不要走这条路」，Filter 决定「走的时候怎么改这个请求」。

### 2.2 四步建起来

1. 新建 `gateway` 模块，依赖 `spring-cloud-starter-gateway` + `nacos-discovery` + `loadbalancer`
2. 启动类 `@SpringBootApplication`（**不需要** `@EnableDiscoveryClient`，新版自动）
3. `application.yml` 配 `spring.cloud.gateway.routes`
4. `uri: lb://order-service` 走 Nacos 负载均衡（**`lb://` 前缀**，不是 `http://`）

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: order-service
          uri: lb://order-service
          predicates:
            - Path=/order/**
        - id: user-service
          uri: lb://user-service
          predicates:
            - Path=/user/**
```

实测：

```
GET http://127.0.0.1:18083/order/1  -> order#1 -> user#1 from 127.0.0.1:8081 tag=default cost=54ms
GET http://127.0.0.1:18083/user/7   -> user#7 from 127.0.0.1:8081 tag=default tag=... 
GET http://127.0.0.1:18083/xxx      -> 404（没有路由匹配，Gateway 自己返回）
```

### 2.3 底层不是 Tomcat，是 Netty + WebFlux

启动日志里是 `NettyWebServer  : Netty started on port 18083`。

**这是本章最重要的一条纪律：网关代码全程响应式（Mono/Flux），不能阻塞。**

- ❌ 不能在过滤器里写 `Thread.sleep` / `.block()` / 同步 JDBC
- ✅ 已登录用户 ID 之类的"阻塞结果"应该放缓存（Redis 响应式客户端）或直接用无状态的 JWT

> 因为一个 Netty 线程能同时挂几千个连接，你阻塞一次，就阻塞了这一批请求。
> 这也是为什么网关不引 `spring-boot-starter-web`（引了会冲突报错）。

---

## 三、路由进阶

### 3.1 `lb://` = 把服务发现接进路由

`uri: lb://order-service` 里的 `lb` 是 LoadBalancer 协议头，Gateway 拿到后会：
1. 问 Nacos：「order-service 有哪些实例」
2. 按 RoundRobin 选一个
3. 转发过去

**如果改成 `http://localhost:18080` 也能通，但服务一扩容/换 IP 就废了** —— 这就是 04 章说的"地址腐坏"。

### 3.2 服务发现路由（DiscoveryLocator）

一行开关，让 `服务名` 直接当路径前缀：

```yaml
spring:
  cloud:
    gateway:
      discovery:
        locator:
          enabled: true
```

实测：

```
GET /user-service/user/9  ->  user#9 from 127.0.0.1:8081 ...  [200]
```

> 开发期调试很方便，**生产建议关掉**：等于把所有服务的所有接口都暴露到了根路径上，绕过你精心设计的路由与外层鉴权规则。

### 3.3 过滤器实战：StripPrefix / AddResponseHeader

动态路由 `api-order`：

```json
{
  "id": "api-order",
  "uri": "lb://order-service",
  "predicates": [{ "name": "Path", "args": { "_genkey_0": "/api/order/**" } }],
  "filters":    [{ "name": "StripPrefix", "args": { "_genkey_0": "1" } }]
}
```

`/api/order/4` → 剥掉第一段 `/api` → 转发 `/order/4` → `order#4` ✅

> `StripPrefix=1` 里的 1 是"剥几段"。多段网关前缀（如 `/gateway/v1/order/**`）就填 2。
> 常见翻车：路径剥错层级，下游 404，但网关日志一切正常 —— 因为网关"转发成功了"，是下游没这个接口。

`AddResponseHeader` 也实测通过，`curl -D` 能看到 `X-From: gateway`。

---

## 四、网关登录校验（GlobalFilter）

### 4.1 思路：把「谁在访问」的判断提到最外层

```
用户 --token--> [Gateway 鉴权] --(校验通过, 带上 userId)--> [各微服务]
                    |
                    +--(失败)--> 直接 401，永不进入下游
```

好处：
1. **每个微服务不用各写一套拦截器**
2. **下游压根收不到非法流量**（连攻击面都缩小了）
3. 校验通过后把 `user-info` 塞进请求头，下游直接取，**不用再解一次 token**

### 4.2 代码骨架

```java
@Component
public class AuthGlobalFilter implements GlobalFilter, Ordered {

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String path = exchange.getRequest().getURI().getPath();
        if (matchWhiteList(path)) return chain.filter(exchange);      // 白名单放行

        String token = getToken(exchange.getRequest());
        if (!JwtTool.verify(token)) return unauthorized(exchange);    // 拦截

        ServerHttpRequest mutated = exchange.getRequest().mutate()
                .header("user-info", JwtTool.getUserId(token))
                .build();
        return chain.filter(exchange.mutate().request(mutated).build()); // 传递身份
    }

    @Override public int getOrder() { return -1; }  // 越小越先执行
}
```

要点：

- **`GlobalFilter` vs `GatewayFilter`**：`GlobalFilter` 对所有路由生效；`GatewayFilter` 只在某条路由的 `filters` 里生效
- **必须返回 `Mono`，不能 `.block()`**
- **`getOrder()` 越小越先执行**。鉴权必须排在 StripPrefix 之前，否则你拿到的 path 已经被剥过了，白名单匹配会错
- **401 要自己写**：`response.setStatusCode(HttpStatus.UNAUTHORIZED)` + `bufferFactory().wrap(...)` 写 JSON body
- **JWT 无状态**：不查库、不查 Redis，验签 + 过期时间就够，天然适合网关高并发

### 4.3 实测结果

| 场景 | 结果 |
|------|------|
| `POST /auth/login` 拿 token | 200，返回 `eyJhbGciOi...` |
| 无 token 访问 `/user/7` | **401** `{"msg":"401 UNAUTHORIZED: token missing or invalid"}` |
| 带合法 token 访问 `/user/7` | **200** `user#7 from 127.0.0.1:8081 tag=shared-v1` |
| 篡改 token（`xxxxx.yyyyy.zzzzz`） | **401**（验签失败） |
| 白名单路径 `/auth/login` | 200（不过鉴权） |

> 这里 JWT 用的是自写的 HS256 极简实现（30 行），生产直接上 `jjwt` / `nimbus-jose-jwt`。
> 但**原理必须清楚**：`header.payload.signature`，前两段 Base64URL 明文可读，安全性全靠第三段 HMAC。

---

## 五、Nacos 配置中心

### 5.1 为什么要配置中心

| 痛点 | 配置中心怎么解 |
|------|--------------|
| 改一个开关要重新打包发布 20 个服务 | 改 Nacos，**秒级热更新** |
| 每个服务的数据库/Redis/日志配置重复粘贴 | **共享配置**（shared-common.yaml），改一处全生效 |
| 谁改了什么、改之前是什么 | 版本历史 + 回滚 + 灰度 |
| 环境切换（dev/test/prod） | Namespace 正交隔离 |

### 5.2 两种接入风格（新版 vs 老视频）

**老视频（bootstrap 模式）**：引 `spring-cloud-starter-bootstrap`，写 `bootstrap.yml` + `spring.cloud.nacos.config.*`

**新版（推荐，Boot 2.4+ / Boot 3）**：

```yaml
spring:
  config:
    import:
      - optional:nacos:shared-common.yaml?group=DEFAULT_GROUP&refreshEnabled=true
      - optional:nacos:gateway.yaml?group=DEFAULT_GROUP&refreshEnabled=true
```

- `optional:` = 配置不存在也不报错启动失败
- 不写 `optional:` 且 Nacos 里没这条配置 → **启动直接抛 `spring.config.import` 相关异常**

### 5.3 共享配置实测

把 Nacos 的 `shared-common.yaml` 设为：

```yaml
app:
  tag: shared-v1
```

user-service 只写本地兜底 `app.tag: default`，启动后：

```
GET /user/1 -> user#1 from 127.0.0.1:8081 tag=shared-v1
```

→ **Nacos 的共享配置覆盖了本地默认值**（import 的配置优先级高于本地 application.yml）✅

---

## 六、动态路由（本篇最硬的一块）

### 6.1 为什么需要

改一条路由（比如新上线一个服务、调整路径前缀）不应该重启网关 —— 网关是**全站唯一入口**，重启就是全站闪断。

### 6.2 三个核心 API

```java
RouteDefinitionWriter     // 路由表读写（save / delete）
RefreshRoutesEvent        // 刷新事件
ApplicationEventPublisher // 发事件
```

**流程**：Nacos 读到 JSON → 转成 `List<RouteDefinition>` → `writer.save()` → **`publisher.publishEvent(new RefreshRoutesEvent(this))`**

> ⚠️ **漏掉第三步，路由表写进去了，但路由不生效。** 这是动态路由最常见的坑。
> 写入只是更新了"待用表"，`RefreshRoutesEvent` 才让 `RouteDefinitionRouteLocator` 重建缓存。

### 6.3 Nacos 里的 routes.json

```json
[
  {
    "id": "order-api",
    "uri": "lb://order-service",
    "predicates": [{ "name": "Path", "args": { "_genkey_0": "/api/order/**" } }],
    "filters":    [{ "name": "StripPrefix", "args": { "_genkey_0": "1" } }]
  },
  {
    "id": "user-api",
    "uri": "lb://user-service",
    "predicates": [{ "name": "Path", "args": { "_genkey_0": "/api/user/**" } }],
    "filters":    [{ "name": "StripPrefix", "args": { "_genkey_0": "1" } }]
  }
]
```

`_genkey_0` / `_genkey_1` 是 `NameUtils` 生成的断言/过滤器参数占位键（对应构造参数的位置）。

### 6.4 实测：改完立即生效

| 操作 | 结果 |
|------|------|
| 发布 v1（只有 order-api） | `/api/order/5` → 200；`/api/user/5` → **404** |
| 发布 v2（加 user-api + AddResponseHeader） | `/api/user/5` → 200，响应头有 `X-From: gateway`，**order-api 仍 200** |
| **重启验证** | 重启后自动从 Nacos 拉最新路由，无需任何打包 |

日志：

```
[动态路由] 首次拉取 routes.json 内容长度=395
[动态路由] 收到变更，重新加载
[动态路由] 生效 2 条: [order-api, user-api]
```

### 6.5 五个真坑（全部实测踩过）

#### ① 启动即死锁：`@PostConstruct` 里写路由 → 应用永久卡住

用 `jstack` 抓到的现场：

```
"main" waiting on CountDownLatch
  -> BlockingSingleSubscriber.blockingGet
  -> WeightCalculatorWebFilter.lambda$onApplicationEvent$3
```

**原因**：`@PostConstruct` 阶段容器还没 Ready，此时 `writer.save()` 触发 `WeightCalculatorWebFilter` 在**当前线程**上 `blockLast()` 等路由加载，而路由加载又要等当前线程释放 —— 自己等自己。

**解法**：改在 `ApplicationReadyEvent` 里做。

```java
public class DynamicRouteLoader implements ApplicationListener<ApplicationReadyEvent> {
    @Override public void onApplicationEvent(ApplicationReadyEvent e) { init(); }
}
```

> 这是一个非常典型的「初始化时机」坑：**任何依赖完整上下文的初始化，都不要放在 `@PostConstruct`。**

#### ② 删掉的路由不会自动消失（内存残留）

`writer.save()` 只增改，不删。把配里的 `order-api` 删掉后重新发布，实测：

```
user-api: 200
order-api(已从 json 删掉): 200   ← 还在！
```

**解法**：维护一个"上次生效的 id 集合"，本次配置里没有的就主动 `writer.delete(id)`。

修完后：`[动态路由] 移除废弃路由 order-api`，再请求 `order-api` → 404 ✅

#### ③ `writer.delete()` 一个不存在的 id 会喷 `503 RouteDefinition not found`

```
reactor.core.Exceptions$ErrorCallbackNotImplemented:
  NotFoundException: 503 SERVICE_UNAVAILABLE "RouteDefinition not found: MonoJust"
```

虽然是 `onErrorDropped` 噪音（不影响功能），但日志脏。
**解法**：`.onErrorResume(e -> Mono.empty())` 吞掉。

> 顺带一提：这也说明响应式链路里 **`.subscribe()` 抛出的异常没人接**，就会走 `onErrorDropped`。

#### ④ 静态路由和动态路由混用 → 删掉动态路由后"复活"

本地 `application.yml` 里写死的 `routes:` 和 `routes.json` 下发的**是同名 id**时，动态删除只会删动态那份，静态那份还在。

**结论**：**两者不要混用**。要么全静态（改了就重启），要么全动态（Nacos 托管）。本文最终统一用动态。

#### ⑤ 配置热更新"看起来没生效" —— 本篇最费时间的坑

背景：Spring Cloud Alibaba 2023 + `spring.config.import` 模式下，`app.auth.whitelist` 由 Nacos 的 `gateway.yaml` 提供。

改完 Nacos、日志明确打印了：

```
RefreshEventListener : Refresh keys changed: [app.auth.whitelist[1]]
```

但请求 `curl /user/7` **依然是 401**。

依次排除了：

| 怀疑点 | 验证 | 结论 |
|--------|------|------|
| 配置没拉下来 | 日志 `data-received` + `Load config success` | ✅ 拉下来了 |
| 事件没触发 | `Refresh keys changed` | ✅ 触发了 |
| 字段缓存了旧值 | 改构造器 → 每次请求现读 `env.getProperty` | ❌ 还是 401 |
| Environment 没更新 | 打印 PropertySource 名字 | ❌ **`src=[]`，即 Environment 里根本没有这个 key 的 source** |

**根因**：`spring.config.import` 导入的 Nacos 配置，值是能读到的（启动时那次），但 **refresh 之后不会重建对应的 PropertySource**，`env.getProperty()` 永远返回刷新前的值。

**最终解法（稳定可用）**：不依赖 `@RefreshScope`/Environment 刷新，**自己用 Nacos 原生 `ConfigService.addListener` 监听，收到内容后自己解析更新到一个 `volatile` 字段**：

```java
cs.addListener("gateway.yaml", "DEFAULT_GROUP", new Listener() {
    @Override public Executor getExecutor() { return null; }
    @Override public void receiveConfigInfo(String cfg) {
        // 自己解析 -> 更新 volatile whiteList
    }
});
```

实测：

```
>>> 白名单热更新为 [/auth/**, /user/**]
/user/7 无token(应200) -> user#7 ... [200]      ✅
/order/7 无token(应401) -> 401                  ✅（反向验证，其余路由仍然要鉴权）
```

> **方法论教训**：
> 1. **"日志说刷新了" ≠ "值真的更新了"** —— 必须打印实际读到的值
> 2. 排查这类问题要按「数据源 → 事件 → 内存值 → 生效位置」逐层验证，不要跳
> 3. 框架的自动刷新有版本/接入模式的副作用，**关键配置宁可自己监听，行为可控**

---

## 七、最终验收（一套回归）

```
1 无token /user/7        -> 401                     ✅
2 带token /user/7        -> user#7 from ...:8081     ✅
3 /order/3               -> order#3 -> user#3 ...    ✅  网关→订单→用户 链路通
4 /api/order/4 (Strip)   -> order#4 ...              ✅  过滤器生效
5 白名单 /auth/login     -> 200                      ✅
6 未知路径 /nope         -> 404                      ✅
应用日志 ERROR 数        -> 0                        ✅
```

---

## 八、踩坑速查表

| # | 现象 | 根因 | 解法 |
|---|------|------|------|
| 1 | 启动报 `spring.config.import` 相关异常 | Nacos 里没有对应 dataId 且没加 `optional:` | 加 `optional:` 前缀，或先把配置建好 |
| 2 | 页面上配了路由但 404 | 路由写在自建前缀（如 `mygateway.routes`）下，没人读 | 必须写在 `spring.cloud.gateway.routes`，或自己绑 `RouteDefinitionLocator` |
| 3 | 网关启动卡死，无日志 | `@PostConstruct` 里写动态路由 → 与 `WeightCalculatorWebFilter` 自锁 | 改 `ApplicationReadyEvent` |
| 4 | 动态删掉的路由还能访问 | `save` 不删旧 id | 维护 id 集合，主动 `delete` |
| 5 | 日志刷 `503 RouteDefinition not found` | delete 不存在的 id → `onErrorDropped` | `.onErrorResume(e -> Mono.empty())` |
| 6 | 动态路由写了不生效 | 忘了 `publishEvent(RefreshRoutesEvent)` | 写完必须发事件 |
| 7 | 静态 + 动态同名路由，删不掉 | 两份定义各存各的 | 只用一种 |
| 8 | 配置改了但代码里读到的还是旧值 | `spring.config.import` 模式 refresh 不重建 PropertySource | 自己 `addListener` 更新 volatile 字段 |
| 9 | 白名单匹配不到 | `getOrder()` 让鉴权排在 StripPrefix 之后，path 已被剥 | 鉴权 `getOrder()` 设成 `-1` |
| 10 | 网关里写同步代码，TPS 骤降 | Netty 事件循环被阻塞 | 全程 Mono/Flux，禁止 `.block()` |
| 11 | 引了 `spring-boot-starter-web` 后网关起不来 | WebFlux 与 Servlet 容器冲突 | 网关模块只引 `starter-gateway` |

---

## 九、发散：从"能跑"到"能用"

- **动态路由 + 灰度**：`routes.json` 里给 uri 配 `lb://user-service` 时，结合 Nacos 的 `weight`/`metadata` 做权重灰度（04 章已验证权重生效但要等客户端刷新周期）
- **鉴权下沉**：白名单、JWT 密钥也放配置中心（本文已做白名单热更新，密钥同理）
- **限流**：`RequestRateLimiter` 过滤器 + Redis（令牌桶），KeyResolver 按 `user-info` 头限流 —— 正好用上第 4 步塞进去的 userId
- **熔断**：`CircuitBreaker` 过滤器（Resilience4j），下一章 Sentinel 会做更完整的
- **可观测**：`GlobalFilter` 里记开始/结束时间 + 路由 id，就是最朴素的链路追踪（后面 Zipkin/Micrometer 的正统做法）

---

## 十、一句话总结

> **网关 = 微服务的反向代理 + 统一拦截器 + 配置驱动的路由表。**
> 路由的本质是「断言匹配 + 目标 + 过滤器」三件套；
> 鉴权的价值是「把非法流量挡在系统之外，并给下游传递已认证身份」；
> 动态路由的价值是「改流量规则不用重启全站唯一入口」——
> 而它真正难的地方不是 API，而是**初始化时机、旧状态清理、刷新是否真的生效**这三件"工程细节"。

---

## 附：实验工程结构

```
~/nacos_lab/cloud-demo/
├── pom.xml                      # Boot 3.2.5 + Cloud 2023.0.1 + Alibaba 2023.0.1.0
├── user-service/                # :8081  接 shared-common.yaml
├── order-service/               # :18080 走 OpenFeign 调 user-service
└── gateway/                     # :18083
    └── src/main/java/cn/itcast/gateway/
        ├── GatewayApplication.java
        ├── AuthGlobalFilter.java     # 统一鉴权（白名单热更新）
        ├── JwtTool.java              # 极简 HS256 JWT
        ├── LoginController.java      # /auth/login 发 token
        └── DynamicRouteLoader.java   # Nacos routes.json → 运行时路由表
```

Nacos 里的配置项：

| dataId | 用途 |
|--------|------|
| `shared-common.yaml` | 共享配置（`app.tag`），user-service 与 gateway 都引 |
| `gateway.yaml` | 网关自身配置（`app.auth.whitelist` 白名单，热更新） |
| `routes.json` | 动态路由定义（JSON 数组） |
