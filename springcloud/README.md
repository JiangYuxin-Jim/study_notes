# 微服务技术栈

> 📚 课程：[黑马程序员 2026 微服务技术栈（BV1S142197x7）](https://www.bilibili.com/video/BV1S142197x7)
> 定位：Java 工程落地主线。AI 板块用 Python 学原理，这里用 Java/Spring 做生产级实现。

---

## 模块进度

| 模块 | 集数 | 状态 |
|------|------|------|
| MyBatis-Plus | 20 | ✅ 完成（01 总览 + 02 Wrapper 精讲） |
| Docker | 14 | ✅ 完成（03 基础与实战） |
| 微服务（服务拆分/网关/Nacos/OpenFeign） | ~40 | 🔄 进行中（Nacos + OpenFeign ✅，网关 + 配置中心 ✅） |
| 服务保护（Sentinel/雪崩/Seata） | ~25 | ✅ 完成（限流·隔离·熔断 ✅ + Feign 降级 + Seata XA/AT ✅） |
| 消息队列（RabbitMQ） | ~30 | ✅ 入门(08) + 可靠性(09) + 业务改造与延迟消息(10)，MQ 高级全部完成 |
| Elasticsearch | ~25 | 🔄 进行中（倒排索引·IK分词·索引库操作·Java RestClient ✅） |
| 面试篇 | ~17 | ⏳ 未开始 |

---

## 笔记目录

| 序号 | 内容 | 完成时间 |
|------|------|----------|
| [11 - Elasticsearch 基础 · 倒排索引 · IK 分词 · 索引库操作](./11-Elasticsearch基础-倒排索引与索引库操作.md) | **ES = 一个"倒着存"的数据库**：正排 id→内容 / **倒排 词→文档 id 列表**（★`_termvectors` 实测 11 个 term，切出怪词 `区外`、`华/尔/道夫` → 搜「华尔道夫」0 命中，**分词决定能不能搜到**）；standard 中文切单字 → **必须 IK**（`ik_max_word` 最细 vs `ik_smart` 最粗，**写入细分+查询粗切**）；MySQL↔ES 七对照（表=索引库·行=文档·schema=**mapping**·SQL=**DSL**）；★单节点实测 3 主分片+1 副本 → 副本 UNASSIGNED、health **yellow**；**mapping 已有字段类型不可改**（实测 400 `mapper [city] cannot be changed`）→ 只能重建+切别名；**文档 CRUD 实测**：PUT 同 id = **全量覆盖（没传的字段被洗掉）**·`_update` 才局部·**version 删后重建不归零**·**内容相同 PUT 是 noop 不涨 version**·**不 refresh 立刻查 0 条**（近实时 1s）；DSL `match`/`term`/`range`/`copy_to`——**term 查 text 整串 = 0，keyword 才中**；**Java 侧用低层 `elasticsearch-rest-client` 8.9.2（8.x 已弃 RestHighLevelClient）**，🔴 GET 不存在文档**抛 `ResponseException` 404** 而非 found:false；别名 + `_delete_by_query`；12 条踩坑 + 环境备忘（自装 ES 8.9.2 + IK，`~/es_lab`，java-client 7 测试全绿） | 2026-12-16 |
| [01 - MyBatis-Plus](./01-MyBatisPlus.md) | MP 是 MyBatis 增强非替代、BaseMapper 17 方法、IService 体系、Wrapper 条件构造器（Lambda 首选·`or` 必配 `and` 包裹）、常用注解与主键策略（雪花算法）、`@TableLogic` 逻辑删除、MetaObjectHandler 自动填充、`@Version` 乐观锁、分页拦截器与拦截链、代码生成器、选型与 12 条踩坑 | 2026-11-17 |
| [02 - LambdaQueryWrapper 与 LambdaUpdateWrapper](./02-LambdaQuery与LambdaUpdate.md) | 二者继承自 `AbstractWrapper` 故条件能力完全一致（Update 只是多 `set` 系列）；`SerializedLambda` 把 `User::getAge` 反射成列名（**必须有 getter**）；**每个条件方法都有 `boolean condition` 首参** = 动态 SQL 的唯一正确姿势；`or()` 破坏优先级必须 `and/or/nested(Consumer)` 包括号（`nested` 不带连接词·`not` 取反）；`set`/`setSql`/**3.5.x 新增 `setIncrBy`/`setDecrBy`** 原子自增；`update(null, uw)` 与 `update(entity, uw)` 的 SET 合并语义；`BlockAttackInnerInterceptor` 防无 WHERE 全表（在 `mybatis-plus-jsqlparser` 包里）；`IService.lambdaQuery()/lambdaUpdate()` 链式终结方法 vs Wrapper 可复用；12 条踩坑（空 `in` 集合·wrapper 复用状态错位·`likeRight` 能走索引·幂等 CAS 写法） | 2026-11-18 |
| [03 - Docker 基础与实战](./03-Docker.md) | **Docker = 镜像(类) / 容器(对象) / 仓库(中央仓库) 一物三态**，不是 VM（共享内核·7.8MB vs GB 级）；镜像**只读分层 + CoW**（`docker history` 实测 RUN/COPY/ADD 生成真实层、ENV/WORKDIR/CMD 只是元数据层）；**`CMD` 会被 `run` 后参数整条替换**（实测报 `exec: "a": not found`）→ 传参必须 `ENTRYPOINT`；分层缓存「某层变则其下全失效」→ 越稳定越靠前、多阶段构建砍体积；**数据卷三选**（bind/volume/tmpfs）——**容器删了可写层就没了**，数据库一律挂卷；**🔴 UID 权限坑实测**：容器内 UID = 宿主 UID（无 userns-remap），root 容器写出的文件属主是 root → 后续非 root 读写 Permission denied；网络四模式 + `-p 宿主:容器` + 自定义网络**容器名即 DNS**（服务发现原型）；Compose 声明式编排（`depends_on` 只保证启动顺序不等于就绪）；**国内镜像源实测**（老 registry-mirrors 全废、`dockerproxy.net` 可用）；**排障实录：下载插件「退出码 0 但文件是假的」**；12 条踩坑 + 速查表 | 2026-11-21 |
| [04 - Nacos 注册中心与 OpenFeign](./04-Nacos与OpenFeign.md) | **Nacos = 会自我更新的电话簿，Feign = 声明式拨号器**；**注册中心的价值不是「存地址」而是「让地址集合自动保鲜」**（人工维护列表永远是腐烂快照）；五层模型 Namespace→Group→Service→Cluster→Instance 是**正交隔离维度**；**临时实例 vs 持久实例**两套生死机制（临时 5s 心跳 / 15s 不健康 / 30s 摘除；持久由服务端探活、客户端改不了健康状态）→ **🔴 同一服务不能混用两种类型：脏数据会让正常启动的 Spring 服务 `register failed` + 容器启动失败**（伪装成代码 bug）；**四条独立时间线**（注册 / 心跳 / 服务端推送 / 30s 兜底拉取）——★实测 `kill -9` 后 **2s 内摘除**（gRPC 断连触发推送）证明 2.x 是**推模式准实时**，但**网络分区才是真场景**（连接看似半开 → 退回 15s 心跳超时，流量打黑洞）；★新实例上线 **10s 内即被分发**；Feign 三步 `@EnableFeignClients` → `@FeignClient(name="user-service")` → 注入即用（**接口里永不出现 IP/端口**）；**`spring-cloud-starter-loadbalancer` 必须显式引**（2020 后 Ribbon 移除）；实测两实例**严格轮询**；**Feign 日志要两处齐开**（`logger-level` + 包级别 debug）；默认 `HttpURLConnection` **无连接池**；**权重 / enabled 灰度不发版但要等客户端刷新周期**（实测降权重后 20 次仍 10:10、下线后 20/20 全走存活节点、恢复后 3:3）；`healthy` / `enabled` / `weight` 三个独立开关别用错；10 条踩坑 + 速查表 | 2026-11-25 |
| [05 - 网关 Gateway·路由·登录校验·配置中心](./05-Gateway网关与配置中心.md) | **网关 = 唯一入口（南北向）**：Route(id+uri+predicates+filters) / Predicate 决定「走不走」 / Filter 决定「怎么改」；`lb://` 接 Nacos 负载均衡；**Netty+WebFlux 全程禁止 `.block()`**；DiscoveryLocator 服务发现路由（生产建议关）；`StripPrefix`/`AddResponseHeader` 实测；**GlobalFilter 统一鉴权**（白名单 + JWT 无状态 + 塞 `user-info` 头给下游，`getOrder()=-1` 必须早于 StripPrefix）；配置中心 `spring.config.import` 新式接入 + 共享配置覆盖本地；**动态路由三件套 RouteDefinitionWriter + save + `RefreshRoutesEvent`（漏发事件=不生效）**；**五大真坑**：`@PostConstruct` 写路由自锁卡死（改 `ApplicationReadyEvent`）·删除路由内存残留（维护 id 集合主动删）·delete 不存在 id 喷 503 噪音·静态动态混用复活·**`spring.config.import` 模式 refresh 不重建 PropertySource 导致热更新「看起来没生效」（改 Nacos 原生 addListener + volatile）**；11 条踩坑速查 | 2026-12-02 |
| [06 - Sentinel 快速入门 · 请求限流 · 线程隔离](./06-Sentinel快速入门与限流.md) | **Sentinel = 给每个接口装独立电表 + 独立闸刀**（先统计 QPS/线程数/RT/异常，再按规则放行/拒绝/熔断）；核心概念 资源·规则·Entry，**Slot 责任链**（NodeSelector→ClusterNodeBuilder→Statistic→Flow→Degrade→System，与 MyBatis 拦截链/Gateway Filter 同套路）；**三个必改配置**：`transport.port`（同机多服务必须错开 8719/8720）·`eager:true`（默认懒加载，控制台完全看不到服务）·`web-context-unify:true`（路径归一 `/order/1`→`/order/{id}`）；**🔴 包名坑**：`BlockExceptionHandler` 在 `...spring.webmvc.callback`（jar 名叫 `-6x-adapter` 但包名没有 v6x，`javap` 验证过），参数是 `jakarta.servlet`；**限流两维**：QPS（保护处理能力）vs 并发线程数（保护线程池，下游慢时唯一有效）；三种流控效果 快速失败/预热 Warm Up/排队 RateLimiter；★实测 QPS=3：同秒 10 并发 3 过 7 拦、**下一秒仍全 429**（窗口未滑动，不是 bug）、2QPS 全过、5 个打 3 过 2 拦；**线程隔离 = 信号量隔离**（Sentinel 不创建线程只计数，官方原话；Hystrix 是线程池隔离）——★实测 5 个 hold/2000 只过 2 个，**同时快接口完全不受影响**（这才是隔离的意义：不是限总量而是防传染），🔴 快接口打不出线程限流效果（线程用完立刻释放）；熔断器三态 **CLOSED→OPEN→HALF_OPEN→CLOSED** 全链路实测（慢调用 RT>200ms 50% → 熔断后请求耗时从 400ms 降到 **8ms 秒拒**；半开探测「慢请求 → 回 OPEN」「快请求 → 回 CLOSED」）；异常比例熔断触发值 0.8、**熔断前业务异常原样冒 500**（Sentinel 只记账不改响应）；熔断**按资源隔离**（err 熔断时 `/order/1` 仍 200）；规则三来源取舍 → **生产必须 Nacos 持久化**（控制台默认内存存储，重启即丢）；10 条踩坑速查 | 2026-12-03 |
| [08 - RabbitMQ 入门 · 工作队列 · 三大交换机](./08-RabbitMQ入门-工作队列与交换机.md) | **MQ = 把调用方和被调方拆开的一刀**：同步调用四大罪状（耦合度高/性能串行下降/线程资源浪费/级联失败）→ 异步换解耦·削峰·故障隔离，代价是一致性 + 可观测性；技术选型四维（RabbitMQ 赢在低延迟 + 灵活路由）；**核心认知：消息发给交换机、交换机决定投哪些队列，生产者不知道队列存在**（publisher/consumer/queue/exchange/binding/routingKey/vhost 七概念）；**四种交换机** default/fanout/direct/topic；★本机真跑（Docker 镜像源全挂 → 用户级 Erlang 28 + RabbitMQ 3.13.7 generic-unix，5672/15672，`~/mq_lab` 三模块 + 三脚本）；Spring AMQP 入门（`convertAndSend` + `@RabbitListener`，消费者秒级消费 & 消息可长期堆积）；**★WorkQueue 能者多劳实测**：prefetch=1 快消费者吃 **43/50**、慢吃 7，渐进与突发投递结果一致 → **prefetch 不配=平均推、配 1=按能力拉**；★**fanout 一消息两队列各拿完整副本**（vs WorkQueue 一条只给一人）；★**direct** red→两队列 / blue→仅 queue1 / green→静默丢；★**topic** `china.#` 与 `#.news` 四组 key 全对；**🔴 两个静默丢消息死角**：交换机不存在（异步 404 不抛异常）、routingKey 无匹配（完全无提示）；**★转换器踩坑实录**：默认 JDK 序列化体积大·跨语言读不了 → Jackson JSON 恢复正常；**只换消费者 = `'json' keyword missing` → `AmqpRejectAndDontRequeueException` → 消息被丢弃**；`starter-amqp` 不传递 `jackson-databind`（`NoClassDefFoundError: JsonMapper`）；Bean 配置多套 Queue → `required a single bean, but 7 were found` → `@Qualifier`；`queues=` 队列不存在则启动崩 → `queuesToDeclare`；Bean 声明 vs 注解声明取舍；12 条踩坑速查 + 环境脚本 | 2026-12-11 |
| [10 - RabbitMQ 业务改造 · 延迟消息](./10-RabbitMQ业务改造与延迟消息.md) | **同步改异步换的不是速度是解耦**：★实测四下游串行 1150ms → 发 MQ 仅 **8ms**，下游并行 409ms≈最慢那个；**异步不是让下游变快，是让下游不阻塞我**，实测验证券 400ms→3000ms 劣化时同步链路 1150→**3750ms** 且可能整笔失败、异步主链路纹丝不动；代价表（最终一致·必须幂等·可观测性要求高）；**延迟消息两方案**：TTL+死信 vs 延迟插件——**★★ 实测队头阻塞**（同队列先发 TTL=10s 再发 TTL=2s → 2s 那条硬等 **10 秒**、且队头走掉后 **3ms** 就跟出，证明它没在计时只是在排队），插件版同场景 2s **准时先到**；⚠️ 插件必须 `CustomExchange` + `x-delayed-type`，`setDelay`(int ms) 而非 `setExpiration`(String)；**实战取消超时订单**：下单挂延迟消息 → 消费时**先查订单最新状态**；**★★ 延迟消息发出去撤不回来**——★实测已付款订单照样触发取消通知，`if(status!=UNPAID) return` **是正确性前提不是防御性代码**；延迟消息=定时提醒不是定时执行；对比定时任务扫库 / Redis 过期标记可撤回方案 | 2026-12-14 |
| [09 - RabbitMQ 可靠性 · 发送者与消费者](./09-RabbitMQ可靠性-发送者与消费者.md) | **可靠 = 三道关串联，缺一环全是假的**；**关1 发送者**：Confirm（交换机收没收到）与 Return（路由不出去）分界线就在交换机——★实测一次发送两回调同现（`RETURN NO_ROUTE` + `CONFIRM-ACK`），**Return 场景 Confirm 依然 ACK**，二者不可互替；🔴 `mandatory=true` 不开则 Return 是哑的；`CorrelationData` 是重发凭据/幂等键；★投不存在交换机 → **NACK 带 404 NOT_FOUND**（convertAndSend 仍不抛异常，但失败变可观测）；**关2 MQ 自身**：交换机 durable + 队列 durable + 消息 PERSISTENT **三层缺一层链就断**（durable 队列+非持久消息=队列在消息没，最阴）；LazyQueue 消息直接落盘不挤内存，⚠️**3.12 起 classic 默认即 lazy**；**关3 消费者**：ack 三模式（none/auto/manual），auto 本质是 Spring 方法外加 try-catch；★重试实测 1s→2s 后第 3 次成功；**★★ 关键机制（我原以为错、实验纠正）**：`retry` 是**应用内无状态重试不经过 broker**，耗尽后 Spring 用 `RejectAndDontRequeueRecoverer` 即 `basicReject(requeue=false)` **不是重新发布** → **配 DLX 才转、没配就彻底丢**；硬指标：`message_stats.deliver` 远大于 `publish` 说明重试在消费者内部；**`ack` 计数不能判断处理成功**（nack+requeue=false 在 broker 侧既不算 ack 也不算 nack）；🔴 **手动 nack 撞 `PRECONDITION_FAILED - unknown delivery tag`**：auto 模式下 Spring 方法返回后还会再 ack → **手动 ack 必须 `acknowledge-mode=manual`，不能混用**；`requeue=true` 是死循环陷阱；死信三来源（nack requeue=false / TTL / 超长）；幂等四方案——**MQ 只保证 at-least-once，at-most-once 必须业务自己实现**；三关完整配置清单 + 5 个测试类实验工程 | 2026-12-14 |
| [07 - Sentinel 降级熔断 · Seata 分布式事务](./07-Sentinel降级熔断与Seata分布式事务.md) | **降级给兜底 · 熔断先止损 · 分布式事务保原子性**（三者叠在同一段代码上各管一段）；`fallbackFactory` 优于 `fallback`（拿得到 `Throwable` 知道为什么失败）；**🔴 降级失效三条件**：缺 sentinel 依赖·缺 `feign.sentinel.enabled`·**配置缩进错放 `spring:` 下变成 `spring.feign...`（`-Ddebug=true` 看条件报告才能定位，`@ConditionalOnProperty` 不匹配是静默跳过）**；★三场景实测（读超时 `RetryableException` / 服务下线 `Connection refused` 46ms 即降级 / 404 也被兜底——生产要重新抛 `NotFound`）；**Sentinel Feign 资源名 = `GET:http://服务名/路径`**（写错永不触发且不报错）；★远程熔断实测：第 4 次起原因从 `RetryableException` 变 **`DegradeException`**、耗时 450ms→**9ms 秒拒**、熔断按资源隔离（`/order/1` 照常 200）、半开探测真放行不成功就回 OPEN；**XA 两阶段魔法全在 PREPARED**——★实测 PREPARE 后另一会话看不见改动、`XA RECOVER` 能看到；**★★ XA 本质：PREPARED 事务不随连接断开消失**（进程退出后新连接仍可 `XA COMMIT` 提交别人的孤儿事务，对照本地事务断连即回滚）——这是协调者能「晚点下发提交」的物理基础；**AT 用 undo_log 换掉 PREPARED**（阶段一真提交不持库锁，隔离靠 TC 全局锁）；★实测解码 `rollback_info`：`sqlType=INSERT` + `beforeImage` 空 + `afterImage` 新行 → 回滚生成 DELETE；**🔴 表必须有主键**否则无法定位回滚目标；★三场景全过（成功 100→90、storage 失败回滚、**order 失败时 storage 已提交的库存被隔空补偿回来**——这是 `@Transactional` 绝对做不到的）；★**全局锁实测**：T1 持 `stock:1` 锁 sleep 3s，T2 同锁请求耗时 **9.29s**，TC 日志时间戳铁证（T1 02.063 提交释放 → T2 04.175 才注册成功）；🔴 全局锁是**无序重试非排队**（10ms×30 次≈300ms 拿不到就抛异常重试）；**AT 隔离级别真相：写隔离有（全局锁）· 读隔离无（默认读未提交！）**；XA/AT/TCC 选型口诀「能 AT 就 AT，AT 不行上 TCC，实在要强一致才 XA」；13 条踩坑速查 | 2026-12-04 |

---

## 学习笔记说明

- 单表 CRUD 用 MP（Wrapper），多表 JOIN 用 XML，两者同一个 Mapper 共存
- 所有增强（分页 / 逻辑删除 / 乐观锁 / 多租户 / 字段填充）本质上都是 **MyBatis 拦截器 + 注解**
- 这个「横切逻辑统一插桩」的思路，和 Redis 的多级缓存、后面的网关/Sentinel 是同一个套路
- Docker 是**微服务的地基不是微服务本身**：后面 Nacos/Sentinel/RabbitMQ/ES 全都以容器方式起，学它是为了统一环境，不是学架构
- **`undo_log` 之于 AT ≈ `checkpointer` 之于 LangGraph**：都是「在不可逆操作前先存一份可回退的状态」，同一抽象
- 容器化的三个正交视角：**Namespace 管「看到什么」 · Cgroups 管「能用多少」 · UnionFS 管「文件从哪来」**

- **注册中心治的是「地址腐坏」不是「地址存储」**：人工维护的列表永远是滞后快照；Nacos 用「注册 + 心跳 + 推送 + 兜底拉取」四条机制让表持续逼近真相
- **临时实例 vs 持久实例 = 两种生死观**：临时实例靠客户端心跳（进程活它就活），持久实例靠服务端探活（地址固定、不归注册中心管生死）；两者**不能在同一服务里混用**
- **Feign 的意义是把 HTTP 调用降级成接口调用**：`@FeignClient(name=服务名)` 一行完成「查地址 + 负载均衡 + 发请求 + 反序列化」，接口里出现 IP 就说明退化了
- 后面**网关（Gateway）**要用 Nacos 做服务发现，**Sentinel** 要用 Nacos 做规则持久化 —— 这一模块是后续所有模块的地基

- **限流管「这一秒进多少」· 熔断管「下游还值不值得调」· 隔离管「谁出事别连累我」**：三者是三个不同故障模式的三把刀，不是替代关系
- **线程隔离 ≠ 限制总量**：它的价值在于**防止一个慢依赖把整个线程池吃光**（慢接口线程被占死时，快接口仍 200 —— 这是 QPS 限流做不到的）

- **同步 = 打电话（等接完才继续）· 异步 = 发短信（发完就走）**：MQ 换来的不是「更快」而是「不再互相拖死」
- **fanout 无视 key · direct 死磕 key · topic 玩 key**；**WorkQueue = 一条消息给一个人（分工）· Fanout = 一条消息复制给所有人（通知）**
- **prefetch 不配 = 平均分配 · prefetch=1 = 能者多劳**
- **两个静默丢消息死角：交换机不存在、routingKey 无匹配** → 正是「发送者确认（publisher confirm）+ mandatory」存在的理由
- **序列化方式必须两端一致**，不一致 = 消息被 reject 后直接丢弃（比丢失更隐蔽）
