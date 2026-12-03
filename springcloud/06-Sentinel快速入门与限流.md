# 06 - Sentinel 快速入门 · 请求限流 · 线程隔离

> 📅 2026-12-03
> 🎯 课程：黑马 2026 微服务技术栈（BV1S142197x7）· 服务保护章节前半段
> 🧪 实验工程：`~/sentinel_lab/sentinel-demo`（Spring Boot 3.2.5 + Sentinel 1.8.6，端口 18085）

---

## 0. 一句话总纲

**Sentinel 是「给每个接口装一块独立电表 + 一把独立闸刀」**：先统计（QPS / 线程数 / RT / 异常率），再按规则决定放行、排队、拒绝还是熔断。它解决的不是"业务正确性"，而是**流量的正确性**——系统在什么量级下还能体面地活着。

**和前面几章的接力关系**：

| 组件 | 管什么 | 一句话 |
|------|--------|--------|
| Nacos | 服务**在哪** | 地址表自动保鲜 |
| OpenFeign | 服务**怎么调** | 声明式拨号器 |
| Gateway | 流量**从哪进** | 唯一入口 + 鉴权 |
| **Sentinel** | 流量**放多少进** | 统计 + 限流 + 熔断 |

---

## 1. 为什么需要服务保护（雪崩）

下游（DB / 第三方 API / 另一个微服务）响应变慢时，调用方的线程会被一直占住：

```
下游变慢 → 调用方线程等待 → 线程池被占满 → 调用方自己也不可用
        → 它的上游也跟着占满 → 层层放大 → 整条链路雪崩
```

核心认知：**"慢"比"挂"更可怕**。挂掉的请求立刻失败、线程立刻释放；慢的请求占着线程，失败得快不起来。所以服务保护的第一优先级不是"拦住坏请求"，而是**拦住在坏的时机进来的正常请求**。

服务保护的三个正交动作：

1. **限流**（Flow）：超过阈值的请求直接拒 / 排队 / 预热放行 —— 保护**自己**
2. **熔断**（Degrade）：下游已经不可靠了，就别再打了 —— 保护**调用方**
3. **隔离**（Thread / Semaphore）：不同业务互不抢线程 —— 保护**彼此**

---

## 2. Sentinel 核心概念：资源 / 规则 / Entry

- **资源（Resource）**：被保护的东西。默认 Web 场景下，**接口路径就是资源名**（`/order/{id}`）。
  ⚠️ 注意 `spring.cloud.sentinel.web-context-unify: true` 时，`/order/1` `/order/2` 会**统一归一化成 `/order/{id}`**，这才是正确姿势（否则每个 id 都是新资源，规则根本配不完）。
- **规则（Rule）**：资源的处置策略，`FlowRule`（限流）/ `DegradeRule`（熔断）/ `ParamFlowRule`（热点）/ `SystemRule`（系统自适应）。
- **Entry**：一次资源访问的入口对象，Sentinel 所有统计都挂在 Entry 上。

**工作主流程（官方文档）**：

```
请求 → Entry 创建（自动/注解/API）
     → SlotChain 依次处理：
        NodeSelectorSlot      建调用树
        ClusterNodeBuilderSlot 统计来源
        StatisticSlot         统计（QPS/线程数/RT/异常）★ 核心
        FlowSlot              限流判断
        DegradeSlot           熔断判断
        SystemSlot            系统级判断
     → 全通过 → 执行业务
     → 任一拦截 → 抛 BlockException
```

**Slot 链是责任链模式**，这点和前面 MyBatis 的拦截链、Gateway 的 Filter 链是同一套设计思路——**横切逻辑统一插桩**。

---

## 3. 快速入门（接入三步 + 实测）

### 3.1 依赖与配置

```xml
<dependency>
  <groupId>com.alibaba.cloud</groupId>
  <artifactId>spring-cloud-starter-alibaba-sentinel</artifactId>
</dependency>
```

```yaml
spring:
  cloud:
    sentinel:
      transport:
        dashboard: 127.0.0.1:8858   # 控制台地址
        port: 8719                  # ★ 应用与控制台通信端口，同机多服务必须错开
      eager: true                   # ★ 关掉懒加载：默认第一次请求才注册，控制台看不到
      web-context-unify: true       # ★ 路径归一化 /order/1 → /order/{id}
```

**三个必改配置，全是"不配就看不到效果"的坑**：

| 配置 | 默认值 | 不改的后果 |
|------|--------|-----------|
| `transport.port` | 8719 | 同机起第二个服务直接端口冲突、注册不上 |
| `eager` | false | 控制台里**完全看不到这个服务**（懒加载，得先有请求） |
| `web-context-unify` | true | 关了的话每个 URL 一个资源，规则配到天荒地老 |

### 3.2 自定义拦截响应

默认被限流会返回 **500 + `Blocked by Sentinel (flow limiting)`** 的纯文本，前端不可用。要自己接管：

```java
import com.alibaba.csp.sentinel.adapter.spring.webmvc.callback.BlockExceptionHandler;

@Component
public class SentinelBlockHandler implements BlockExceptionHandler {
    @Override
    public void handle(HttpServletRequest req, HttpServletResponse resp, BlockException e) throws Exception {
        resp.setStatus(429);                       // 用 429 Too Many Requests 更语义化
        resp.setContentType("application/json;charset=UTF-8");
        resp.getWriter().write("{\"code\":429,\"msg\":\"被限流/熔断\"}");
    }
}
```

> 🔴 **踩坑 1：包名别猜。** 网上/老视频写的是 `...spring.webmvc_v6x.callback.BlockExceptionHandler`，实测 **jar 名叫 `sentinel-spring-webmvc-6x-adapter`，但类包名仍是 `...spring.webmvc.callback`**（没有 v6x）。我是用 `javap` 反编译确认的：
> ```
> public interface BlockExceptionHandler {
>   void handle(jakarta.servlet.http.HttpServletRequest, jakarta.servlet.http.HttpServletResponse, BlockException) throws Exception;
> }
> ```
> 参数是 `jakarta.servlet`（Boot 3），不是 `javax.servlet`。**报 `package does not exist` 时，`find ~/.m2 -name '*adapter*.jar'` + `unzip -l` 比搜索快十倍。**

---

## 4. 请求限流（FlowRule）

### 4.1 两个统计维度

| grade | 含义 | 适用 |
|-------|------|------|
| `FLOW_GRADE_QPS`(1) | 每秒请求数 | 保护**接口处理能力**（最常见的入口限流） |
| `FLOW_GRADE_THREAD`(0) | **并发占用的线程数** | 保护**线程池**（下游慢、线程被占死时唯一有效） |

### 4.2 三种流控效果（controlBehavior）

- `CONTROL_BEHAVIOR_DEFAULT` 快速失败：超过直接拒（最简单、最常用）
- `Warm Up` 预热：阈值从 `count/3` 慢慢爬到 `count`，防冷启动被瞬时流量打死（缓存冷、JIT 没热）
- `Rate Limiter` 排队等待：匀速放行（漏桶），会**拉长 RT**，有 `maxQueueingTimeMs` 上限

### 4.3 实测：QPS 直连限流（阈值 3）

```java
FlowRule rule = new FlowRule("/order/{id}");
rule.setGrade(RuleConstant.FLOW_GRADE_QPS);
rule.setCount(3);
FlowRuleManager.loadRules(List.of(rule));
```

| 实验 | 结果 | 结论 |
|------|------|------|
| 同一秒 10 个并发 | 3×200 + 7×429 | 阈值精确生效 |
| 立刻再来 10 个 | **10×429** | 慢窗口被前一轮占满，不是"每秒重置"那么简单 |
| 2 秒后，每 0.5s 一个（2 QPS） | 5×200 全过 | 低于阈值不拦截 |
| 严格 1 秒内打 5 个 | 3×200 + 2×429 | 精确 3 QPS |
| 间隔 1.2s 打 4 个 | 4×200 全过 | 跨窗口全部放行 |

> 💡 **"每秒 3 个"指的是滑动统计窗口内的瞬时通过量，不是自然秒计数器。** 上面第 2 行那个「全 429」值得记一辈子：**上一秒把额度用完 → 这一秒开头仍然是满的**（因为统计窗口还没滑动完）。生产上表现为"限流一触发就成片拒"，不是 bug。

---

## 5. 线程隔离：并发线程数限流

### 5.1 概念：线程池隔离 vs 信号量隔离

下游服务 B 变慢，服务 A 调 B 的线程全部堆积 → A 的 Tomcat 200 线程被吃光 → **A 的所有接口都不可用**（包括跟 B 无关的）。

两种隔离手段：

| 方案 | 机制 | 代价 | 代表 |
|------|------|------|------|
| **线程池隔离** | 每类依赖一个独立线程池，用池大小硬隔离 | 线程创建/切换开销大，池要预热 | Hystrix |
| **信号量隔离** | 计数器控制同时进入的请求数，超了就拒 | 极轻量，但**无法控制排队时间** | **Sentinel 的做法** |

**Sentinel 不创建、不管理线程**（这也是它与 Hystrix 最大的定位差异）：它只做**计数**，超过阈值直接拒绝，让调用方线程自己释放。官方原话：*"线程数限流不负责创建和管理线程池，只是简单统计当前线程数，超过阈值就对新的请求直接拒绝。"*

### 5.2 实测（`/order/hold/{ms}`，阈值 2 线程）

```
同时发 5 个 hold/2000（每个占线程 2s）：200 200，其余 3 个 429，总耗时 2.1s
保持 2 个 hold 占住 4s，再发第 3 个 hold → 429
同一时刻发 /order/7（普通快接口）       → 200   ← ★ 关键
2s 内连发 5 个快速接口（线程立刻释放）    → 全部 200，并发数从未到 2
```

> ★ **最值钱的一条实测**：慢接口的线程被"锁死"时，**快接口完全不受影响**。
> 这正是隔离的意义——**不是"限制总量"，而是"防止 A 的坏运气传染给 B"**。QPS 限流做不到这一点（它只看入口数量，不看占用时长），所以**下游变慢时必须用线程数限流，而不是 QPS 限流**。

> 🔴 **踩坑 2：并发线程数限流对"快接口"几乎无效。** 同一个 `/order/{id}` 在 2s 内连发 5 个全过——因为每次请求毫秒级返回、线程立刻释放，瞬时并发从来没到 2。**要观察线程数限流，必须让被测接口"慢下来占住线程"**，否则会误以为限流没生效。

---

## 6. 熔断（DegradeRule）：本笔记只做验证，原理细化留给下一篇

### 6.1 熔断器状态机

```
       失败率/慢调用率超阈值
CLOSED ────────────────────> OPEN
   ↑                            │ 熔断时长结束
   │   探测请求成功              ↓
   └────────────────────── HALF_OPEN
                              │ 探测请求仍失败
                              └────────> OPEN（重新计时）
```

- **CLOSED**：正常放行 + 统计
- **OPEN**：**全部拒绝，不调用下游**（默认 Blocker，抛 `DegradeException`），持续 `timeWindow` 秒
- **HALF_OPEN**：放 **1 个**探测请求过去。成功 → CLOSED；失败 → 立刻回 OPEN 再等一个窗口

### 6.2 三种熔断策略（1.8.0+ 新版）

| 策略 | grade | count 含义 | 关键参数 |
|------|-------|-----------|---------|
| 慢调用比例 SLOW_REQUEST_RATIO | 0 | 慢调用临界 RT(ms) | `slowRatioThreshold` 比例阈值、`statIntervalMs` 统计窗口 |
| 异常比例 ERROR_RATIO | 1 | 异常比例 [0,1] | `minRequestAmount`、`statIntervalMs` |
| 异常数 ERROR_COUNT | 2 | 窗口内异常个数 | `statIntervalMs` |

**`minRequestAmount`（默认 5）是救命参数**：请求量太少时即使 100% 失败也不熔断——防止"1 个请求失败 → 熔断整个接口"的误杀。

### 6.3 实测：慢调用比例熔断（RT>200ms，比例>50%，窗口 10s，熔断 10s）

请求序列 `/order/slow/400` 连打 6 次：

```
200 200 200 200 200 429      ← 第 6 次开始熔断
熔断期间请求耗时：8ms / 23ms / 15ms   ← ★ 不再等 400ms，直接秒拒
```

状态机日志（自己注册 `CircuitBreakerStateChangeObserver` 打的）：

```
🔴 CLOSED -> OPEN，触发值=1.0          熔断时长=10s
🟡 OPEN -> HALF_OPEN，开始放一个探测请求   ← 10s 后
```

**半开探测的两次实测（最关键）**：

| 探测请求 | 结果 | 状态变化 |
|---------|------|---------|
| `slow/400`（>200ms 阈值） | 放行、耗时 400ms | `HALF_OPEN -> OPEN`（探测失败，重新熔断 10s）|
| `slow/10`（<200ms 阈值） | 放行、耗时 24ms | `HALF_OPEN -> CLOSED`（探测成功，恢复正常）|

> ★ **半开时探测请求是"真放过去执行"的**，不是假装通过。所以恢复判据取决于它自己的 RT。这一条只能靠状态监听日志看到，控制台看不出来。

### 6.4 实测：异常比例熔断（异常率>50%，熔断 10s）

`/order/err/80`（80% 概率抛异常）连打 8 次：

```
500 500 500 200 500 429 429 429     ← 前 5 次进业务，第 6 次触发熔断
熔断后连打 err/0（本来 100% 成功）→ 429 429 429
状态日志：🔴 CLOSED -> OPEN，触发值=0.8
```

> 🔴 **踩坑 3：熔断未触发前的异常会原样冒到客户端（500），Sentinel 只是"记账"不改变响应。** 想要熔断期间的响应也统一（比如返回兜底数据），得在 `BlockExceptionHandler` 里按 `e instanceof DegradeException` 分支处理，否则前端看到的是"先一堆 500、然后一堆 429"。
>
> 🔴 **踩坑 4：业务异常要能被统计到，必须让它穿出资源边界。** Sentinel 的 Web 适配器会自动 `Tracer.trace(ex)`，但**如果你在方法内 try-catch 把异常吞了，熔断永远不触发**。要么不吞，要么手动 `Tracer.trace(e)`。

### 6.5 熔断是「按资源隔离」的

熔断 `/order/err/{rate}` 期间访问 `/order/1` → **200 正常**。

> 熔断器是**每个资源一个实例**。A 接口熔断不影响 B 接口。这也是为什么要"细粒度资源划分"：粒度太粗（比如整个 Controller 一个资源），一个烂接口会连累全组。

---

## 7. 规则从哪来：三种方式的取舍

| 方式 | 写法 | 优点 | 缺点 |
|------|------|------|------|
| 代码硬编码 | `FlowRuleManager.loadRules()` | 可复现、适合测试 | 改阈值要发版 |
| 控制台（Dashboard） | 页面点点点 | 实时生效 | **默认只存内存，应用重启规则全丢** |
| **Nacos 持久化** | `sentinel-datasource-nacos` + `data-source` 配置 | 重启不丢 + 集群共享 | 需要额外配置 |

**生产必须走第三种**。控制台的规则默认写在应用内存里（`InMemoryRuleRepository`），这是初学者"昨天配好的限流今天怎么没了"的根本原因——**不是 Sentinel 有问题，是它压根没打算帮你存**。

---

## 8. 踩坑速查表

| # | 坑 | 现象 | 解法 |
|---|----|------|------|
| 1 | `BlockExceptionHandler` 包名写成 `webmvc_v6x` | 编译 `package does not exist` | 包名是 `...spring.webmvc.callback`，jar 名才是 `-6x-adapter` |
| 2 | 控制台看不到服务 | 一片空白，无应用 | `spring.cloud.sentinel.eager: true`（默认懒加载） |
| 3 | 同机多服务注册冲突 | 第二个服务报端口占用 | 每个服务 `transport.port` 不同（8719/8720/...） |
| 4 | 规则配了不生效 | 资源名对不上 | `web-context-unify: true` 后资源名是 `/order/{id}` 不是 `/order/1` |
| 5 | QPS 限流"一触发就成片拒" | 连着整秒全 429 | 统计窗口未滑动，正常现象非 bug |
| 6 | 线程数限流测试无效 | 快接口怎么打都 200 | 被测接口必须**慢到占住线程** |
| 7 | 熔断不触发 | 明明一堆异常 | 异常被 try-catch 吞了，需 `Tracer.trace(e)` |
| 8 | 重启后规则消失 | 昨天配的限流没了 | 控制台默认内存存储，要接 Nacos 持久化 |
| 9 | 限流响应是 500 HTML | 前端报错信息恶心 | 自定义 `BlockExceptionHandler` 返回 429 JSON |
| 10 | `minRequestAmount` 太小 | 少量失败就熔断 | 低流量接口把它调大（默认 5） |

---

## 9. 与 AI 侧知识的对照

- Sentinel 的 **Slot 责任链** ↔ LangChain 的 **Middleware 钩子链** ↔ Claude Code 的 **Hook** —— 都是"把横切逻辑从主流程里剥离成可插拔链"。
- **熔断器的 CLOSED/OPEN/HALF_OPEN 三态** ↔ LangGraph 的 **interrupt 暂停/恢复** —— 都是"先停下、再试探、再决定继续还是继续停"。
- **限流的三种效果（快速失败/预热/排队）** ↔ LLM 推理服务的 **rate limit / concurrency limit**（OpenAI API 的 RPM+TPM 限流，本质是同一个东西）。
- **线程隔离 vs 信号量隔离** ↔ 线程池 vs `Semaphore`，是 JavaSE 并发那一章的直接应用，不是新知识。

---

## 10. 一句话记忆

> **限流管"这一秒进多少"，熔断管"下游还值不值得调"，隔离管"谁出事别连累我"。**
> 三者不是替代关系，是**三个不同故障模式的三把不同的刀**：
> 流量突增 → 限流；下游变慢/报错 → 熔断；线程被一批慢请求占死 → 隔离。

---

## 附：实验工程与脚本

```
~/sentinel_lab/sentinel-demo/
├── pom.xml                       Spring Boot 3.2.5 + spring-cloud-alibaba 2023.0.1.0
├── cp.txt                        mvn dependency:build-classpath 产物
└── src/main/java/cn/itcast/sentinel/
    ├── SentinelDemoApplication.java
    ├── OrderController.java      /order/{id} /slow/{ms} /err/{rate} /hold/{ms}
    ├── RuleController.java       /rule/flow-qps|flow-thread|slow|error|clear|show
    ├── RuleConfig.java           四种规则的代码定义（含注释说明每个参数）
    ├── SentinelBlockHandler.java 统一 429 JSON 响应
    └── BreakerObserver.java      熔断器状态变化日志（观察半开探测的唯一手段）
```

启动：`~/sentinel_lab/sentinel-demo/cp.sh`（编译 + 后台启动 + 等端口就绪）
端口：应用 18085 / Sentinel 客户端端口 8719 / 控制台 8858（本机 8080-8083 已被其他项目占用）
