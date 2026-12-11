# 08 - RabbitMQ 入门 · 工作队列 · 三大交换机

> 📅 2026-12-11
> 🎯 课程：黑马 2026 微服务技术栈（BV1S142197x7）· **MQ 入门 P85~P99**（P100 业务改造未做）
> 🧪 实验环境：`~/mq_lab/`（RabbitMQ 3.13.7 用户级实例 + Spring Boot 3.2.5 + RabbitMQ Java Client 5.19）

---

## 0. 一句话总纲

**MQ 是「把调用方和被调方拆开」的那一刀**：原本 A 调 B 必须同步等结果（要么成功要么失败），加了消息队列后 A 只需要把「事情发生了」这件事**扔进一个中间人**，然后立刻去干别的——**A 不再知道 B 是谁、B 死了也不影响 A、B 慢了也不会拖死 A**。

代价是：A 不知道结果了（要另想办法）、多了个中间人（要运维）、消息可能丢/重（要可靠性设计）。

**和前面章节的接力关系**：

| 组件 | 管什么 | 一句话 |
|------|--------|--------|
| Nacos | 服务**在哪** | 地址表自动保鲜 |
| OpenFeign | 服务**怎么调** | 声明式拨号器 |
| Gateway | 流量**从哪进** | 唯一入口 + 鉴权 |
| Sentinel / Seata | 流量**放多少**、事务**原不原子** | 限流熔断 + 分布式事务 |
| **RabbitMQ** | 服务**什么时候处理** | 异步解耦 + 削峰填谷 |

---

## 1. 同步调用 vs 异步调用（为什么需要 MQ）

以「支付成功后要做五件事」为例：

```
支付服务 → 扣减库存（Feign）
        → 更新订单状态（Feign）
        → 通知物流（Feign）
        → 发短信（Feign）
        → 加积分（Feign）
```

### 1.1 同步调用（OpenFeign 直连）

| 优点 | 缺点 |
|------|------|
| 时效性强，立刻拿到结果 | **耦合度高**：新增业务必须改支付服务代码 + 重启 |
| 代码直观 | **性能下降**：串行等，总耗时 = 所有下游耗时之和 |
|  | **资源浪费**：支付服务线程在等下游 IO，空转 |
|  | **级联失败**：任何一个下游挂了/慢了，整条链路一起死 |

> ★ 记住：**耦合度高、性能下降、资源浪费、级联失败** —— 同步调用四大罪状。

### 1.2 异步调用（MQ 通知）

```
支付服务 → 发一条消息到 MQ → 立即返回
                     ↓
        ┌────────────┼────────────┬────────────┐
     库存服务      物流服务      短信服务      积分服务
```

| 优点 | 缺点 |
|------|------|
| **解耦**：新增业务只订阅消息，支付服务一行不改 | **依赖 MQ 可用性**（MQ 挂了全链路停摆） |
| **性能提升**：发消息 ≈ 1ms，不等下游 | **架构复杂度上升**：多一个组件要运维、监控 |
| **削峰填谷**：洪水流量先进队列，下游按自己速度消费 | **一致性问题**：A 成功了 B 可能失败（要做可靠性） |
| **故障隔离**：下游挂了，消息在队列里等着，不丢 | **结果不可知**：异步通常拿不到直接返回值 |

> ★ **异步调用的本质是用「一致性」和「可观测性」换「解耦 + 性能」**。

### 1.3 MQ 技术选型（P88）

| 维度 | RabbitMQ | Kafka | RocketMQ | ActiveMQ |
|------|----------|-------|----------|----------|
| 吞吐量 | 万级 | **十万~百万级** | 十万级 | 万级（最差） |
| 延迟 | **微秒~毫秒（最低）** | 毫秒 | 毫秒 | 毫秒 |
| 可靠性 | 高（确认+持久化） | 高 | 高 | 中 |
| 功能丰富度 | **高**（路由灵活·死信·延迟） | 较简单（分区模型） | 高 | 一般 |
| 学习/运维成本 | 低 | 中 | 中 | 低 |
| 典型场景 | 业务解耦、任务分发 | 日志采集、大数据管道 | 电商交易、金融 | 遗留系统 |

> 选 RabbitMQ 的核心原因：**业务场景要的不是百万吞吐，而是灵活路由 + 可靠投递**。

---

## 2. RabbitMQ 核心概念（快速入门 P90）

```
生产者 publisher
      │
      ▼  ┌──────────────────────── exchange（交换机）───────────────────────┐
      │  │  按 routingKey + 类型 决定把消息复制几份、发到哪                    │
      │  └───────┬───────────────────────┬────────────────────────────────┘
      │          ▼                       ▼
      │    queue1（队列）           queue2（队列）
      │          │                       │
      │          ▼                       ▼
      └──── 消费者 consumer1         consumer2
```

| 概念 | 一句话 | 类比 |
|------|--------|------|
| **publisher** | 发消息的一方 | 寄快递的人 |
| **consumer** | 收消息的一方 | 收快递的人 |
| **queue** | 存储消息的缓冲区 | 快递柜（**消息只能待在队列里等人来取**） |
| **exchange** | 交换机，决定消息路由到哪些队列 | 快递分拣中心 |
| **binding** | exchange 与 queue 的绑定关系（含 bindingKey） | 分拣规则单 |
| **routingKey** | 消息自带的路由键 | 快递单上的目的地编码 |
| **virtual host** | 虚拟主机，隔离单位（不同项目用不同 vhost） | 不同小区的快递点 |

### ★ 最关键的一条认知

> **消息不是「生产者直接发给队列」，而是「发给交换机，交换机决定投到哪些队列」**。
> 生产者甚至不知道队列存不存在 —— 这是 RabbitMQ 和「点对点队列模型」最大的区别，也是它路由能力强的根源。

四种交换机类型：

| 类型 | 路由规则 | 典型场景 |
|------|----------|----------|
| **default**（默认，名字是 ""） | 只能按 routingKey = 队列名 精确投递 | 简单点对点 |
| **fanout** | 完全忽略 routingKey，**绑了谁就发给谁** | 广播、通知 |
| **direct** | routingKey **精确匹配** bindingKey | 按类型分发 |
| **topic** | routingKey 按 `.` 分单词，支持 `*`（1词）/ `#`（0~N词）通配 | 多级分类订阅 |

---

## 3. 安装部署（P89 → 本机实测）

课程用 Docker 起，**本机 docker.io 完全拉不动镜像**（`registry-1.docker.io` 连接超时，4 个国内镜像源均 401/404），改为**用户级安装**：

```bash
# 1. Erlang（系统 yum 自带 28.x，满足 RabbitMQ 3.13 的 26.x+ 要求）
sudo yum install -y erlang

# 2. RabbitMQ generic-unix 包（GitHub 直连极慢 → 走 ghfast.top 前缀）
curl -L -o rmq.tar.xz "https://ghfast.top/https://github.com/rabbitmq/rabbitmq-server/releases/download/v3.13.7/rabbitmq-server-generic-unix-3.13.7.tar.xz"
tar -xf rmq.tar.xz -C ~/mq_lab       # ~/mq_lab/rabbitmq_server-3.13.7

# 3. 启动（必须指定 nodename，否则取主机名会带奇怪字符）
cd ~/mq_lab/rabbitmq_server-3.13.7
export RABBITMQ_NODENAME=rabbit@localhost
./sbin/rabbitmq-server -detached

# 4. 管理插件 + 用户
./sbin/rabbitmq-plugins enable rabbitmq_management
./sbin/rabbitmqctl add_user admin admin123
./sbin/rabbitmqctl set_user_tags admin administrator
./sbin/rabbitmqctl set_permissions -p / admin ".*" ".*" ".*"
```

| 端口 | 用途 |
|------|------|
| **5672** | AMQP 协议端口（程序连这个） |
| **15672** | 管理控制台 Web（浏览器访问） |
| 25672 | Erlang 集群内部通信 |
| 4369 | epmd 节点发现 |

控制台：`http://localhost:15672`，账号 `admin / admin123`

> **坑 1**：`rabbitmqctl` 不带 `RABBITMQ_NODENAME` 会报找不到节点 —— 它要和 server 用同一个 nodename 才能通信。
> **坑 2**：默认 guest 用户只能**本机**登录，跨机器调试必须建新用户。

---

## 4. Spring AMQP 快速入门（P90 / P92）

### 4.1 依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
```

### 4.2 连接配置（publisher 与 consumer 相同）

```properties
spring.rabbitmq.host=localhost
spring.rabbitmq.port=5672
spring.rabbitmq.username=admin
spring.rabbitmq.password=admin123
spring.rabbitmq.virtual-host=/
```

### 4.3 生产者：注入 `RabbitTemplate`

```java
@Autowired
private RabbitTemplate rabbitTemplate;

@Test
void testSendSimple() {
    // 参数1：队列名（默认交换机 "" 下，routingKey 就是队列名）
    // 参数2：消息体
    rabbitTemplate.convertAndSend("simple.queue", "hello, spring amqp!");
}
```

### 4.4 消费者：`@RabbitListener`

```java
@Component
public class SimpleQueueListener {
    @RabbitListener(queues = "simple.queue")   // 队列不存在会自动创建
    public void listenSimpleQueue(String msg) {
        log.info("收到消息: {}", msg);
    }
}
```

> 消费者端**只要加注解就完事**，不用写 while 循环拉消息、不用管重连 —— `SimpleMessageListenerContainer` 在底层一直帮你监听 + 自动重连。

### ★ 实测结果

```
Publisher: >>> [simple.queue] <- hello, spring amqp!
Consumer : 【simple 消费者-1】收到消息: "hello, spring amqp!"
Queue    : simple.queue msgs=0 consumers=1 durable=False
```

> ★ 注意消费者打印的是 `"hello, spring amqp!"`（**带引号**）—— 因为默认转换器 `SimpleMessageConverter` 对 `String` 消息走 `toString()`+序列化，Spring AMQP 3.x 用 `SimpleMessageConverter` 时序列化后反序列化会保留引号标注。重点：**String 也不要裸传，统一走转换器**（见第 8 节）。

### 4.5 数据隔离 —— virtual host（P91）

| 隔离维度 | 说明 |
|----------|------|
| **virtual host** | 逻辑隔离，各 vhost 有**独立的队列/交换机/绑定/权限** |
| **user + permission** | 用户可被授权访问哪些 vhost、读写/配置权限 |

> 生产环境：**每个项目一个 vhost**，避免队列名冲突 + 权限隔离。guest 默认只能本机 + 只能进 `/`。

---

## 5. Java 客户端原生写法 vs Spring AMQP（P92 对比）

课程先用官方 Java Client，再换 Spring AMQP。本机两种都实测了：

| 对比项 | 原生 `amqp-client` | Spring AMQP |
|--------|-------------------|-------------|
| 声明队列 | `channel.queueDeclare(...)` 手写 | 注解 / `@Bean` 自动 |
| 发消息 | `channel.basicPublish(...)` | `rabbitTemplate.convertAndSend(...)` |
| 收消息 | `channel.basicConsume` + `DefaultConsumer` 回调 | `@RabbitListener` 方法 |
| 连接管理 | 自己 new Connection / 关连接 | `CachingConnectionFactory` 池化复用 |
| 重连 | 自己写 | 自动 |
| 序列化 | 自己 getBytes | `MessageConverter` |

> **Spring AMQP 的价值 = 把「连接池 + 重连 + 反序列化 + 线程模型」全包了**，业务只剩「收什么、怎么处理」。

---

## 6. WorkQueue 工作队列（P93）★ 能者多劳

**一个队列，多个消费者抢** —— 每条消息只被一个消费者拿到（不像 fanout，消息会被复制）。

```java
// 同一个应用里两个 @RabbitListener = 两个消费者（真实场景是两个实例）
@RabbitListener(queuesToDeclare = @Queue("work.queue"))
public void listenWorkQueue1(String msg) { Thread.sleep(20); }   // 快

@RabbitListener(queuesToDeclare = @Queue("work.queue"))
public void listenWorkQueue2(String msg) { Thread.sleep(200); }  // 慢 10 倍
```

**关键配置（消费者端）**：

```properties
spring.rabbitmq.listener.simple.prefetch=1
```

### ★ 实测数据（本机）

| 投递方式 | 快消费者(20ms) | 慢消费者(200ms) |
|----------|----------------|-----------------|
| 每 5ms 发 1 条，共 50 条（**渐进投递**） | **43 条** | **7 条** |
| 一次性灌 50 条（**突发投递**） | 44 条 | 6 条 |

> ★ 结论：**prefetch=1 时 RabbitMQ 是「能者多劳」**：谁处理完谁来领，快的多干活。

### 🔴 必须理解的 prefetch 语义

| prefetch | 行为 | 现象 |
|----------|------|------|
| **不设（0，无限制）** | 一次性把队列里能拿的全推到消费者本地缓冲 | **平均分配**：慢的也囤了一堆，快的手上没活干，整体变慢 |
| **1** | 每次只预取 1 条，处理完才领下一条 | **能者多劳**：按处理能力分配 |

> 这是**面试高频**：`prefetch` 不配 = 默认「平均分配（round-robin 推）」；配成 1 = 「能者多劳（拉模式）」。切换发生在 `basicQos`。

### ★ 顺带验证的两件事

1. **`queuesToDeclare = @Queue("work.queue")` 声明出的队列是 `durable=true`**（Spring 默认持久化），而对 `/api/queues` 手工建的 `simple.queue` 是 `durable=false`。
2. `simple.queue` 里**有一条消息一直没被消费**（consumers=0 时堆积），消费者启动后**立刻消费掉了** —— 说明**队列里的消息是「堆积等消费者」的，先发后消费完全没问题**（这也正是异步解耦的物理基础）。

---

## 7. 三大交换机（P94~P98）

### 7.1 Fanout 广播交换机

**不看 routingKey，绑了谁发给谁**。

```java
@Bean public FanoutExchange fanoutExchange() { return new FanoutExchange("itcast.fanout"); }
@Bean public Queue fanoutQueue1() { return new Queue("fanout.queue1"); }
@Bean public Binding bindingQueue1(FanoutExchange fanoutExchange, Queue fanoutQueue1) {
    return BindingBuilder.bind(fanoutQueue1).to(fanoutExchange);   // 没有 .with(key)
}
```

**★ 实测**：一条消息 → 两个队列**各收到一份完整副本**

```
【fanout.queue2】收到: hello fanout
【fanout.queue1】收到: hello fanout
```

> ★ 这和 WorkQueue 是**根本区别**：WorkQueue 是「一条消息给一个人」（分工），Fanout 是「一条消息复制给所有人」（通知）。

### 7.2 Direct 定向交换机

**routingKey 精确匹配 bindingKey**。

```java
// queue1 绑 red、blue；queue2 只绑 red
BindingBuilder.bind(directQueue1).to(directExchange).with("red");
BindingBuilder.bind(directQueue1).to(directExchange).with("blue");
BindingBuilder.bind(directQueue2).to(directExchange).with("red");
```

**★ 实测**（发 red / blue / green 三条）：

| 发送 routingKey | direct.queue1 | direct.queue2 |
|-----------------|---------------|---------------|
| `red` | ✅ | ✅ |
| `blue` | ✅ | ❌ |
| `green` | ❌（**无人接收，消息消失**） | ❌ |

控制台绑定关系实测：
```
[('direct.queue1', 'blue'), ('direct.queue1', 'red'), ('direct.queue2', 'red')]
```

### 7.3 Topic 话题交换机 ★ 最常用

routingKey 用 `.` 分单词，bindingKey 支持通配：

- `*`：匹配**恰好 1 个**单词
- `#`：匹配 **0 个或多个**单词

```java
BindingBuilder.bind(topicQueue1).to(topicExchange).with("china.#");   // china 开头的一切
BindingBuilder.bind(topicQueue2).to(topicExchange).with("#.news");    // news 结尾的一切
```

**★ 实测**（4 条消息）：

| routingKey | topic.queue1 (`china.#`) | topic.queue2 (`#.news`) |
|------------|--------------------------|-------------------------|
| `china.news` | ✅ | ✅ |
| `china.weather` | ✅ | ❌ |
| `japan.news` | ❌ | ✅ |
| `usa.weather` | ❌ | ❌ |

> ★ 一句话记牢：**fanout 无视 key · direct 死磕 key · topic 玩 key**。
> topic 最适合「多级业务分类」：`order.pay.success`、`order.refund.fail` 这类结构化事件名。

### 7.4 🔴 两个「消息静默消失」的坑（本机实测）

| 场景 | 表现 |
|------|------|
| 投递到**不存在的交换机** | `convertAndSend` **不抛异常**，控制台异步打 `channel error; reply-code=404 NOT_FOUND - no exchange 'itcast.fanout.nonexist'` → **消息没了** |
| 投递到存在但**没有队列匹配**的 routingKey | 完全无报错，**消息直接丢弃** |

> 这就是为什么必须学「MQ 高级」里的**发送者确认机制（publisher confirm）+ mandatory 退回** —— 入门阶段这两个坑是最容易在生产吃亏的地方。

---

## 8. 消息转换器（P99）★ 一个非常真实的踩坑

### 8.1 默认行为

Spring AMQP 默认 `SimpleMessageConverter`：
- `byte[]` → 原样
- `String` → UTF-8 字节
- **其他对象 → JDK 序列化（`application/x-java-serialized-object`）**

实测发一个 `Map`，队列里消息的属性是：
```
contentType=application/x-java-serialized-object, Body:'[serialized object]'
```

问题：
1. **体积大**（带类描述符，比 JSON 大 2~5 倍）
2. **跨语言不可读**（Python/Go 消费者无法解析）
3. **有反序列化漏洞风险**（JDK 序列化是老牌 RCE 面）

### 8.2 换成 Jackson JSON

```java
@Configuration
public class ObjectConfig {
    @Bean
    public MessageConverter jsonMessageConverter() {
        return new Jackson2JsonMessageConverter();
    }
}
```

**★ 实测（换成 JSON 后）**：
```
【object.queue】收到对象: {name=张三, age=21}
```

### 🔴 踩坑实录：只换一端 = 消息被丢弃

我最初只给**消费者**配了 `Jackson2JsonMessageConverter`，**生产者仍用默认 JDK 序列化**，结果：

```
WARN Jackson2JsonMessageConverter : Could not convert incoming message
     with content-type [application/x-java-serialized-object], 'json' keyword missing.
WARN ConditionalRejectingErrorHandler : Execution of Rabbit message listener failed.
ERROR SimpleMessageListenerContainer : ... the error handler threw an exception
org.springframework.amqp.AmqpRejectAndDontRequeueException: Error Handler converted exception to fatal
→ Fatal message conversion error; message rejected; it will be dropped or routed to a DLX
```

> ★★ **转换失败 = 消息被 reject 且不重回队列 = 直接丢弃**（除非配了死信交换机）。
> **结论：生产者和消费者的 `MessageConverter` 必须一致**，跨团队协作时要在协议文档里写死序列化方式。

### 8.3 顺带一个 Maven 依赖坑

`spring-boot-starter-amqp` **不传递 `jackson-databind`**（因为 AMQP 本身不依赖 JSON）。只用 `new Jackson2JsonMessageConverter()` 而没引 Jackson 时，**启动直接崩**：

```
BeanInstantiationException: Factory method 'jsonMessageConverter' threw exception:
java.lang.NoClassDefFoundError: com/fasterxml/jackson/databind/json/JsonMapper
```

修：显式加依赖
```xml
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
</dependency>
```

---

## 9. 基于 Bean 声明 vs 基于注解声明（P97 / P98）

| 方式 | 写法 | 适用 |
|------|------|------|
| **@Bean 配置类** | `FanoutExchange` / `Queue` / `Binding` 三个 @Bean | 结构复杂、要多处复用、交换机队列分离管理 |
| **注解式** | `@RabbitListener(bindings = @QueueBinding(value=@Queue, exchange=@Exchange, key=...))` | 简单场景，**一处声明监听+队列+交换机+绑定**，最少代码 |

注解式实测：

```java
@RabbitListener(bindings = @QueueBinding(
        value = @Queue(name = "topic.queue3"),
        exchange = @Exchange(name = "itcast.topic3", type = ExchangeTypes.TOPIC),
        key = "*.weather"))
public void listenTopic3(String msg) { ... }
```

启动后控制台自动出现 `topic.queue3`，绑定关系 `*.weather` —— **一行注解搞定全套声明**。

### 🔴 Bean 配置类的一个隐蔽坑：多个 Queue/Exchange 类型参数歧义

我在同一个工程里定义了 fanout/direct/topic 三套配置，启动报：

```
Parameter 1 of method directBind1 required a single bean, but 7 were found:
	- topicQueue1 / topicQueue2 / fanoutQueue1 / fanoutQueue2 / directQueue1 / directQueue2 ...
```

原因：**容器里有 7 个 `Queue` 类型的 Bean**，`Binding` 方法参数按**类型**注入时无法确定用哪个。

两种修法：
1. 参数名与 `@Bean` 方法名一致（Spring 按名字兜底，**但易碎**）
2. **显式 `@Qualifier("directQueue1")`**（推荐）

```java
@Bean
public Binding directBind1(@Qualifier("directExchange") DirectExchange ex, @Qualifier("directQueue1") Queue q) { ... }
```

> 这和第 07 章 Sentinel 的 `@ConditionalOnProperty` 静默跳过是同一类问题：**Spring 的按类型注入在「同类型多 Bean」时不会智能选择，而是直接报错或按名字猜**。

---

## 10. 环境与实验工程（复用备查）

```
~/mq_lab/
├── rabbitmq_server-3.13.7/         RabbitMQ 3.13.7（用户级）
├── publisher/                      生产者 + 全部 @Test 用例
│   └── src/test/java/cn/itcast/mq/
│       ├── PublisherApplicationTests.java   simple / work（渐进投递）
│       ├── WorkQueueTests.java              50 条突发投递
│       └── ExchangeTests.java               fanout / direct / topic / 对象 / 异常场景
├── consumer/                       消费者：simple.queue + work.queue（两消费者，20ms vs 200ms）
├── all-exchanges/                  消费者：fanout/direct/topic/object 全部监听 + 注解声明
├── native/                         原生 amqp-client 对照实验
├── start_rabbitmq.sh               启动 RabbitMQ
├── start_consumers.sh              启动两个消费者应用
└── reset_mq.sh                     清空所有队列
```

**跑实验的标准流程**：

```bash
bash ~/mq_lab/start_rabbitmq.sh        # 1. 起 RabbitMQ（5672 + 15672）
bash ~/mq_lab/start_consumers.sh       # 2. 起消费者（~25s，两个 Spring Boot）
cd ~/mq_lab/publisher && mvn -Dtest=ExchangeTests#topic test   # 3. 发消息
# 4. 看 /tmp/consumer.log、/tmp/ex.log，或控制台 http://localhost:15672
```

**端口清单**：5672（AMQP）· 15672（控制台）· 25672（集群）· 4369（epmd）

---

## 11. 踩坑速查表

| # | 坑 | 现象 | 解法 |
|---|-----|------|------|
| 1 | MQ 装了但 `rabbitmqctl` 找不到节点 | `could not find node` | `export RABBITMQ_NODENAME=rabbit@localhost`（与 server 一致） |
| 2 | guest 用户连不上 | 跨机访问被拒 | 新建用户 + `set_permissions` |
| 3 | **投递到不存在的交换机** | **不报错，异步 404，消息丢失** | publisher confirm + mandatory |
| 4 | **routingKey 无人匹配** | **完全静默，消息丢失** | 同 3；或改用 fanout 兜底 |
| 5 | work 队列「平均分配」而非能者多劳 | 慢消费者囤一堆，快的手闲 | `listener.simple.prefetch=1` |
| 6 | 对象消息体积大/跨语言读不了 | `application/x-java-serialized-object` | 两端都配 `Jackson2JsonMessageConverter` |
| 7 | **只给一端配 JSON 转换器** | `'json' keyword missing` → `AmqpRejectAndDontRequeueException` → **消息被丢弃** | 生产者 + 消费者转换器必须一致 |
| 8 | `Jackson2JsonMessageConverter` 启动崩 | `NoClassDefFoundError: JsonMapper` | 显式引 `jackson-databind`（starter-amqp 不传递） |
| 9 | 同工程多套交换机配置启动失败 | `required a single bean, but 7 were found` | `@Qualifier("队列Bean名")` 显式指定 |
| 10 | `@RabbitListener(queues="x")` 队列不存在时启动失败 | `NOT_FOUND - no queue 'x'`（**消费者启动即崩**） | 用 `queuesToDeclare = @Queue("x")` 自动创建 |
| 11 | 本机 Docker 拉镜像全挂 | `registry-1.docker.io` 超时 / 镜像源 401、404 | 改用户级安装（Erlang + generic-unix 包） |
| 12 | Listener 打印带引号 | `"hello, spring amqp!"` | 统一用 MessageConverter，别裸传 String 做类型判断 |

---

## 12. 一句话记忆卡

- **同步 = 打电话（等对方接完才继续）· 异步 = 发短信（发完就走）**
- **消息发给交换机，交换机决定投哪些队列** —— 生产者不知道队列，这是 RabbitMQ 灵活路由的根
- **fanout 无视 key · direct 死磕 key · topic 玩 key**
- **WorkQueue = 一条消息给一个人（分工）· Fanout = 一条消息复制给所有人（通知）**
- **prefetch 不配 = 平均分配 · prefetch=1 = 能者多劳**
- **两个静默丢消息的死角：交换机不存在、routingKey 无匹配** → 这就是「MQ 高级」要解决的
- **序列化方式必须两端一致**，不一致 = 消息被 reject 后丢弃

---

## 13. 下一步

- **MQ 入门收尾**：P100「业务改造」（把支付后的同步 Feign 调用改成发 MQ 消息，直接改写前面 cloud-demo 的 order 服务 —— 这集是把本章知识落地的关键）
- **MQ 高级（P101~P113）**：发送者可靠性（重连 / 确认机制 / 代码实现）· MQ 自身可靠性（持久化 / LazyQueue）· 消费者可靠性（ack / 失败重试 / 业务幂等）· **延迟消息（死信交换机 / 延迟插件 / 取消超时订单实战 30 分钟）**
