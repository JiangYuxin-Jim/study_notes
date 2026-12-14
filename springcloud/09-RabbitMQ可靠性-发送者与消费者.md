# RabbitMQ 可靠性三关：发送者、MQ 自身、消费者

> 上一篇 [08-RabbitMQ入门](./08-RabbitMQ入门-工作队列与交换机.md) 把消息「送进去、分得对」学会了。
> 这一篇解决的是另一种问题：**消息在任何一个环节掉了，你怎么知道、怎么补救。**
>
> 本文所有结论都在本机 RabbitMQ 3.13.7 + Spring Boot 3.2.5 上**真跑验证**过，
> 实验工程：`~/mq_lab/reliability`（5 个测试类，可复现）。

---

## 0. 先立一张全局地图

一条消息从产生到被消费完，要过三道关，每道关都有各自的丢消息方式和对应机制：

```
生产者 ──【关1：发送者可靠性】──▶ 交换机 ──▶ 队列 ──【关3：消费者可靠性】──▶ 消费者方法
                                      ▲
                                      │
                              【关2：MQ 自身可靠性】
```

| 关卡 | 出问题的方式 | 对应机制 |
|---|---|---|
| 关1 发送者 | 交换机没收到 / 收到了但没有队列能路由 | **Publisher Confirm** + **Publisher Return** + 重试 |
| 关2 MQ 自身 | 服务器宕机，内存里的消息没了 | **交换机/队列/消息三重持久化** + **LazyQueue** |
| 关3 消费者 | 消费到一半挂了 / 处理总是失败 | **消费者确认（ack）** + **失败重试** + **死信** + **业务幂等** |

⚠️ **三关是串联的，缺一环整个「可靠」就是假的**：
只开 Confirm 不开持久化 → MQ 重启照样丢；
只持久化不 ack → 消费者挂了消息状态永远卡在 unacked。

---

## 1. 关1：发送者可靠性

### 1.1 两个回调，管的是两件完全不同的事

这是最容易混的一对概念。它们的分工界限是 **「交换机」这个边界**：

```
                    ┌────────────┐
生产者 ──发布────▶ │  交换机     │ ──路由──▶ 队列
                    └────────────┘
       ↑                  │                    ↑
       │                  │                    │
  ConfirmCallback 在这里触发        这里路由失败 → ReturnsCallback
  （交换机收到没有？）                （没有任何队列匹配）
```

| 机制 | 作用 | 触发时机 |
|---|---|---|
| **Publisher Confirm** | 确认 MQ 是否成功处理了本次消息发布 | 交换机**收到**消息（不管有没有队列） |
| **Publisher Return** | 通知生产者消息无法路由到任何队列 | 交换机收到了，但**没有任何队列能匹配** |

**关键认知：Return 的场景 Confirm 依然是 ACK 的。** 因为从交换机的角度，它确实「收到了」，只是无处可投。

我实测的证据（一次发送、两个回调同时打印）：

```
[RETURN      ] replyCode=312 replyText=NO_ROUTE exchange=rel.exchange routingKey=no-binding-key body="无人接收的消息"
[CONFIRM-ACK ] id=order-1003 → 交换机已接收
```

> 所以 **Return 不能替代 Confirm，Confirm 也发现不了路由失败**。两个都要开。

### 1.2 代码：两个回调必须手动注册

```java
@Bean
public RabbitTemplate rabbitTemplate(ConnectionFactory cf) {
    RabbitTemplate template = new RabbitTemplate(cf);
    template.setMessageConverter(jsonConverter());

    // ===== 1. Publisher Confirm =====
    template.setConfirmCallback((correlationData, ack, cause) -> {
        String id = correlationData == null ? "null" : correlationData.getId();
        if (ack) {
            System.out.println("[CONFIRM-ACK ] id=" + id + " → 交换机已接收");
        } else {
            System.out.println("[CONFIRM-NACK] id=" + id + " → 交换机拒收，cause=" + cause);
            // 生产环境：落库 + 定时重发
        }
    });

    // ===== 2. Publisher Return =====
    template.setReturnsCallback(returned -> {
        System.out.println("[RETURN] replyCode=" + returned.getReplyCode()
                + " routingKey=" + returned.getRoutingKey());
    });

    // mandatory=true：无法路由时不要静默丢弃，走 ReturnsCallback
    template.setMandatory(true);
    return template;
}
```

对应配置：

```properties
spring.rabbitmq.publisher-confirm-type=correlated
spring.rabbitmq.publisher-returns=true
```

### 1.3 三个必须知道的前提

**① `mandatory=true` 不开，Return 永远不触发。**
这是 Return 的开关。不开的话 MQ 直接静默丢弃，`setReturnsCallback` 写了也白写。

**② 必须用 `CorrelationData` 才能对应上「哪条消息」的确认。**

```java
CorrelationData cd = new CorrelationData("order-1001");   // 业务唯一 id
rabbitTemplate.convertAndSend(EXCHANGE, "rel", "正常消息", cd);
cd.getFuture().get(5, TimeUnit.SECONDS);                  // 阻塞拿结果
boolean isAck = cd.getFuture().get().isAck();
```

不带 `CorrelationData` 的话，回调里的 id 是 `null`，你根本不知道该重发哪条。
**这个 id 就是幂等键 / 重发凭据。**

**③ Confirm 是异步的。** `convertAndSend` 返回不代表 MQ 收到了。
要拿确定结果就 `cd.getFuture().get()`（或注册 `whenComplete`）。

### 1.4 实测：投递到不存在的交换机

```java
CorrelationData cd = new CorrelationData("order-1002");
rabbitTemplate.convertAndSend("no.such.exchange", "rel", "发给不存在的交换机", cd);
```

实测输出：

```
[CONFIRM-NACK] id=order-1002 → 交换机拒收，cause=channel error;
  protocol method: #method<channel.close>(reply-code=404,
  reply-text=NOT_FOUND - no exchange 'no.such.exchange' in vhost '/')
```

对比上一篇的结论：**`convertAndSend` 依然不抛异常**，但这次你**收到了明确的 NACK 通知**。
—— 这就是 Confirm 存在的意义：把「静默丢失」变成「可观测的失败」。

### 1.5 发送者侧的完整可靠链路

```
convertAndSend
   ├─ 成功 ACK ──────────────▶ 结束
   └─ NACK（交换机不存在等） ─▶ 落库失败记录 + 定时重发（要有最大重试次数）
Return（路由不到）
   └─▶ 记录 + 人工/自动补救（补绑队列，或转错误队列）
```

**重试的两个要点**（我理解的部分，工程上必须注意）：
- **重试要有限度**：无限重发会把错误放大成雪崩
- **重试要幂等**：同一条消息重发多次，业务结果必须只生效一次（这一条和第 3 关的幂等是同一个问题）

---

## 2. 关2：MQ 自身的可靠性（持久化）

MQ 重启 / 宕机，内存里的东西全没。所以三个层级都要持久化：

| 对象 | 怎么持久化 | 代码 |
|---|---|---|
| **交换机** | 声明时 `durable=true` | `new DirectExchange(NAME, true, false)` |
| **队列** | 声明时 `durable=true` | `QueueBuilder.durable(QUEUE).build()` |
| **消息** | `deliveryMode=PERSISTENT` | `setDeliveryMode(MessageDeliveryMode.PERSISTENT)` |

```java
@Bean
public DirectExchange relExchange() {
    return new DirectExchange(EXCHANGE, true, false);   // durable=true
}

@Bean
public Queue relQueue() {
    return QueueBuilder.durable(QUEUE).build();          // durable=true
}
```

发送时给消息打标记：

```java
rabbitTemplate.convertAndSend(EXCHANGE, "rel", "持久化消息", m -> {
    m.getMessageProperties().setDeliveryMode(MessageDeliveryMode.PERSISTENT);
    return m;
}, cd);
```

实测确认队列属性：`queue durable= True name= rel.queue`

> ⚠️ **Spring Boot 的 `RabbitTemplate` 默认已经是 PERSISTENT**，
> 所以很多人「没写也持久化成功」。但队列/交换机 durable 必须自己声明对 —— 
> **durable 队列 + 非持久消息 = 队列还在、消息没了**，这是最隐蔽的组合。

### 2.1 LazyQueue（3.12 之后已经是默认）

**为什么需要它**：普通队列（classic）把消息尽量放内存，只在内存吃紧时才换出到磁盘。
消息堆积到百万级时，内存被打满 → **阻塞其他所有队列**（RabbitMQ 是共享内存的）。

**LazyQueue 的做法**：消息**直接落盘**，内存里只留索引。吞吐略降，但堆积时不会拖垮整个 broker。

**怎么开**：⚠️ **不能用队列参数 `x-queue-mode` 建出来**，必须用 policy。

```bash
rabbitmqctl set_policy LazyTest '^rel\.lazy' '{"queue-mode":"lazy"}' --apply-to queues
```

实测生效确认（通过 Management API 读队列属性）：

```
policy= LazyTest
message_stats= {'publish': 1000, 'publish_details': {'rate': 93.8}}
```

压入 1000 条全部成功、`policy` 字段挂上了 `LazyTest`。

> 📌 **版本差异（面试考点）**：RabbitMQ **3.12 起 classic 队列默认就是 lazy 行为**，
> 不再需要手动配置。学这一节更多是理解「为什么设计成这样」——
> **内存是稀缺共享资源，堆积场景下宁可牺牲吞吐换稳定**。

---

## 3. 关3：消费者可靠性

### 3.1 ack 模式：谁决定「消息算处理完了」

| 模式 | 谁 ack | 什么时候 | 风险 |
|---|---|---|---|
| `none` | 没人 | 投递即认为完成 | **消费者崩了消息就丢了** |
| `auto`（默认） | Spring 帮你 | 方法**正常返回**后 ack，**抛异常**则 nack | 最常见，配合 retry 用 |
| `manual` | 你手动 | `channel.basicAck/basicNack` | 最灵活，也最容易写错 |

```properties
spring.rabbitmq.listener.simple.acknowledge-mode=auto
```

**`auto` 的本质**：Spring 在方法外面包了一层 try-catch。
- 正常返回 → `basicAck`
- 抛异常 → 交给 **Retry 拦截器**处理（见 3.2）

**手动 ack 的写法**：

```java
@RabbitListener(queues = "rel.manual.queue")
public void manual(Message message, Channel channel) throws Exception {
    long tag = message.getMessageProperties().getDeliveryTag();
    try {
        // 业务
        channel.basicAck(tag, false);
    } catch (Exception e) {
        // requeue=false → 不重回队列，直接进死信
        channel.basicNack(tag, false, false);
    }
}
```

> 🔴 **`requeue=true` 是个陷阱**：处理逻辑永远失败（比如数据本身有问题）时，
> 消息会无限重回队列 → **死循环刷满 CPU**。生产上几乎总是 `requeue=false` + 死信队列兜底。

### 3.2 失败重试：本地重试

```properties
spring.rabbitmq.listener.simple.retry.enabled=true
spring.rabbitmq.listener.simple.retry.max-attempts=3
spring.rabbitmq.listener.simple.retry.initial-interval=1000
spring.rabbitmq.listener.simple.retry.multiplier=2
spring.rabbitmq.listener.simple.retry.max-interval=10000
```

间隔是 **1s → 2s → 4s**（multiplier=2 指数退避，封顶 10s）。

**实测：前 2 次失败、第 3 次成功**

```java
@RabbitListener(queues = "rel.retry.queue")
public void flaky(String msg) {
    flakyCount++;
    if (flakyCount <= 2) throw new RuntimeException("模拟业务失败 第" + flakyCount + "次");
}
```

实测输出，重试确实生效：

```
[FLAKY] 第 1 次收到: 需要重试的消息
[FLAKY] 第 2 次收到: 需要重试的消息
[FLAKY] 第 3 次收到: 需要重试的消息
[FLAKY] 第 3 次 → 成功
>>> 最终 flakyCount=3 (期望 3)
```

### 3.3 ★ 机制深挖：重试耗尽之后消息去哪了？（我踩过的坑）

这是本篇最有价值的一段，因为**我一开始的理解是错的，靠实验纠正的**。

**第一层认知：本地重试 ≠ 消息重回队列。**

`spring.rabbitmq.listener.simple.retry` 是 **应用内的 StatelessRetry**：
三次尝试都发生在**同一个消费者的内存里**，中间**没有经过 broker**。
所以从 MQ 角度看，这只是一条消息被投递了一次。

**第二层认知：重试耗尽后，Spring 用 `RejectAndDontRequeueRecoverer` 兜底，即 `basicReject(requeue=false)`。**

这个动作是**告诉 broker「这条我不要了」，而不是「重新发布到死信交换机」**。

于是结论是：

> **配了 DLX → broker 按死信规则转发；
> 没配 DLX → 消息直接被丢弃，什么都没留下。**

**验证过程中的一个真实困惑**：我在 `rel.dead.queue` 上挂了消费者抛异常，想观察死信进去。
结果查 API 一直是 `messages=0`，看起来像「死信没生效」。

查 `rel.dead.queue` 的 `message_stats`：

```
deliver=4  publish=4  ack=0
```

`deliver` 远大于 `publish` —— 说明**重试发生在消费者内部**，broker 侧只看到「投递 1 次」（另外 3 次是我跑了 3 轮测试）。
**重试不增加 broker 的投递计数，这是本地重试与「重回队列重试」的分水岭。**

而 `ack=0` 很有价值：**重试耗尽 + requeue=false 时，broker 侧既不算 ack 也不算 nack（nack+requeue=false 的语义就是「丢弃/转死信」）**。
**所以 `ack` 计数不能用来判断「消息是否处理成功」** —— 这是我在监控层面学到的教训。

**手动 nack 踩的另一个坑**：我用 `basicNack(tag, false, false)` 演示死信，结果报

```
PRECONDITION_FAILED - unknown delivery tag 1
```

原因：我把 nack 逻辑放在了**没有重试、但配置是 auto 的监听器**上。
`acknowledge-mode=auto` 时，Spring 会在方法返回后**自己再 ack 一次**，
但我已经手动 nack 过了 → tag 已被消费 → 第二次 ack 找不到 tag。
**结论：手动 ack/nack 的监听器必须把 `acknowledge-mode` 设成 `manual`，不能混用。**

### 3.4 死信队列（DLX）：怎么配

```java
@Bean
public Queue retryQueue() {
    return QueueBuilder.durable(RETRY_QUEUE)
            .withArgument("x-dead-letter-exchange", DLX_EXCHANGE)   // 死信转去哪
            .withArgument("x-dead-letter-routing-key", "dlx")       // 用什么 key 路由
            .build();
}
```

**消息变成「死信」的三种情况**：
1. 消费者 `basicNack/basicReject` 且 `requeue=false`
2. 消息 TTL 过期
3. 队列长度超限（`x-max-length`）被挤掉

**配置检查**（我用 Management API 核对过绑定是否成立）：

```
rel.dlx.exchange --(key=dlx)--> rel.dlx.queue   ✅
arguments= {"x-dead-letter-exchange": "rel.dlx.exchange",
            "x-dead-letter-routing-key": "dlx"}
```

> ⚠️ **常见错误**：队列参数里的 `x-dead-letter-routing-key` 必须和死信交换机上的绑定 key 一致，
> 否则消息转过去后**路由不到任何队列，照样丢**（且不再有第二次死信机会）。

### 3.5 业务幂等：可靠性链条的最后一环

ack/重试/死信保证的是「**消息不丢**」，但**不保证「不重复」**：

- Confirm 的 NACK 你选择重发 → 可能第一次其实成功了
- 消费者处理完了但**在发 ack 前崩了** → 消息重回队列再消费一次
- 网络抖动导致 broker 没收到 ack → 重复投递

**所以业务必须是幂等的**（这是「至少一次」投递的必然代价）：

| 方案 | 做法 |
|---|---|
| **唯一键去重** | 用消息里的业务 id（`CorrelationData` 的 id 就是现成的）建唯一索引 |
| **状态机** | 只有 `待支付 → 已支付` 这种单向流转，重复执行直接返回 |
| **分布式锁** | 同一业务 id 加锁，防并发双消费 |
| **去重表** | 处理前先查/写「已处理消息 id」表 |

> **一句话**：MQ 只能保证 **at-least-once（至少一次）**，
> **at-most-once（只一次）必须靠业务自己实现**。

---

## 4. 三关串起来：完整配置清单

```properties
# ===== 关1：发送者 =====
spring.rabbitmq.publisher-confirm-type=correlated
spring.rabbitmq.publisher-returns=true
# 代码里还要：setMandatory(true) + setConfirmCallback + setReturnsCallback

# ===== 关3：消费者 =====
spring.rabbitmq.listener.simple.acknowledge-mode=auto
spring.rabbitmq.listener.simple.retry.enabled=true
spring.rabbitmq.listener.simple.retry.max-attempts=3
spring.rabbitmq.listener.simple.retry.initial-interval=1000
spring.rabbitmq.listener.simple.retry.multiplier=2
spring.rabbitmq.listener.simple.retry.max-interval=10000

# ===== 关3：prefetch =====
spring.rabbitmq.listener.simple.prefetch=1
```

| 关 | 手段 | 只做了这个会怎样 |
|---|---|---|
| 发送者 | Confirm | 知道失败了，但没补救 → 还是丢 |
| 发送者 | Return | 只覆盖「路由不到」，覆盖不了「交换机不存在」 |
| MQ | 持久化 | MQ 不丢，但消费者挂了消息卡 unacked |
| 消费者 | ack | 消息不丢，但重复消费业务出错 |
| 消费者 | 死信 | 失败消息留痕，但仍可能重复 |

---

## 5. 我的理解（人话版总结）

- **Confirm 管「到没到」· Return 管「投不投得出去」**：分界线就是交换机。
  Return 触发时 Confirm 依然是 ACK —— 所以它俩不是二选一，是两道不同的闸。

- **`mandatory=false` 时 Return 是哑的**：这是最容易被漏掉的一行配置。
  写了 `setReturnsCallback` 却没开 mandatory，等于装了个不响的门铃。

- **本地重试不经过 broker**：三次重试 = 消费者内存里跑三次。
  所以重试不会增加队列的投递计数，这是识别「本地重试 vs 重回队列」的硬指标。

- **重试耗尽后 Spring 是 `basicReject(requeue=false)`，不是重新发布**：
  配了 DLX 才有死信，没配 DLX 就是彻底丢了。**别指望框架自动帮你兜底存一份**。

- **持久化是三层，缺一层整条链就断**：交换机 durable / 队列 durable / 消息 PERSISTENT。
  `durable 队列 + 非持久消息` = 队列还在消息没了，这个组合最阴。

- **LazyQueue 是「堆积场景下的稳定优先」**：吞吐让位给内存安全，3.12 后成了默认。

- **ack 模式的本质是「谁在什么时候说这句话」**：auto 是 Spring 在方法返回后替你 ack，
  所以它和手动 ack **绝对不能混用**（我实测撞出 `unknown delivery tag`）。

- **可靠性是「至少一次」，幂等是「只一次」** —— 前者是 MQ 的责任，后者是你的责任。

- 和前面学的串起来看：**这跟 Seata 的 AT 是同一个思路** ——
  AT 用 `undo_log` 让「已提交的操作可回退」，MQ 用 Confirm/ack/死信让「已发送的消息可追溯」。
  **都是在关键动作前后各留一个凭据。**

---

## 6. 实验环境

| 项目 | 路径 / 命令 |
|---|---|
| RabbitMQ | `~/mq_lab/rabbitmq_server-3.13.7`，`bash ~/mq_lab/start_rabbitmq.sh` |
| 控制台 | http://localhost:15672 （admin/admin123） |
| 实验工程 | `~/mq_lab/reliability`（Spring Boot 3.2.5 + Java 17） |
| Maven | `~/tools/apache-maven-3.9.16/bin/mvn` |
| 发送者实验 | `mvn test -Dtest=PublisherReliabilityTests`（4 例） |
| 消费者实验 | `mvn test -Dtest=ConsumerReliabilityTests`（2 例） |
| 死信诊断 | `mvn test -Dtest=DeadLetterDiagnosisTests` |
| 手动 ack | `mvn test -Dtest=ManualAckTests` |
| LazyQueue | `mvn test -Dtest=LazyQueueTests` + `rabbitmqctl set_policy` |

**队列清单**：`rel.queue`（正常）/ `rel.retry.queue`（重试）/ `rel.dead.queue`（失败）/
`rel.dlx.queue`（死信）/ `rel.manual.queue`（手动 ack）/ `rel.lazy.queue`（Lazy 实验）
