# RabbitMQ 业务改造与延迟消息

> 上一篇 [09-RabbitMQ可靠性](./09-RabbitMQ可靠性-发送者与消费者.md) 解决了「消息不丢」。
> 这一篇讲两件事：**为什么要把同步 Feign 改成发 MQ**，以及**延迟消息的两种实现与各自的坑**。
>
> 全部实测，实验工程 `~/mq_lab/delay`（4 个测试类）。

---

## 1. 业务改造：支付成功后，同步 Feign → 发 MQ

### 1.1 原来的样子

```
用户支付成功
   │
   ├─▶ 调通知服务（Feign）     200ms
   ├─▶ 调积分服务（Feign）     300ms
   ├─▶ 调优惠券服务（Feign）   400ms
   └─▶ 调短信服务（Feign）     250ms
   ↓
才返回「支付成功」
```

这四行代码就是四个隐患：

| 隐患 | 具体后果 |
|---|---|
| **性能串行** | 总耗时 = 200+300+400+250 = **1150ms**，用户干等 |
| **级联失败** | 短信服务挂了 → 整笔支付回滚 → **用户钱扣了却看到失败** |
| **线程占用** | 上游 Tomcat 线程被下游最慢那家绑死 → 支付接口整体吞吐被拖死 |
| **无法重试** | Feign 失败只能当场抛异常，没有「稍后再试」的余地 |

### 1.2 改成发 MQ 之后

```
用户支付成功
   │
   └─▶ 发一条 MQ 消息  ≈ 8ms
   ↓
立即返回「支付成功」

        队列
     ┌───┼───┬───┐
     ▼   ▼   ▼   ▼
   通知 积分 券 短信   ← 各自并行消费，互不阻塞
```

**实测对比**（`FeignVsMqTests`）：

```
[同步 Feign] 串行总耗时 1150ms（= 各下游之和）
[异步 MQ  ] 主链路耗时 8ms（只剩发消息）
[异步 MQ  ] 下游并行耗时 409ms ≈ 最慢的那个 400ms（4 个任务全完成）
```

> **1150ms → 8ms**，而且这个 8ms 与下游有几家、每家多慢**完全无关**。

### 1.3 ★ 关键在于：异步不是让下游变快，是让下游「不阻塞我」

这是最容易理解歪的一点。下游该跑 400ms 还是 400ms，总工作量一点没少。
变的是**谁在等**：原来是用户在等，现在是队列在等。

**级联失败也就此被切断**（实测）：

```
[同步] 发券劣化后，支付响应耗时 ≈ 3750ms
[同步] 若发券彻底超时 → 整笔支付失败，用户重复点击 → 更严重

[异步] 支付照常 8ms 返回；发券变慢只影响它自己的消费速度
[异步] 队列堆积可观测（messages 指标），可扩容消费者
```

发券从 400ms 劣化到 3000ms：
- **同步**：支付接口跟着从 1150ms 劣化到 3750ms，还可能导致整笔失败
- **异步**：支付接口纹丝不动，只是队列多堆几条，看监控扩容就行

### 1.4 代价（异步不是白拿的）

| 代价 | 说明 | 应对 |
|---|---|---|
| **一致性变成最终一致** | 支付成功了，积分可能几秒后才到 | 接受它；页面显示「积分到账中」 |
| **可观测性要求变高** | 消息卡在队列里没人知道 | 监控 `messages` 堆积 + 告警（接上一篇的死信） |
| **必须幂等** | 消息可能重复投递（至少一次） | 用订单号做唯一键（上一篇 3.5） |
| **排查链路变长** | 出问题要追 MQ | 消息里带 `traceId` / 订单号 |

> **一句话**：同步 = 打电话（等对方接完才继续），异步 = 发短信（发完就走）。
> 换来的不是「更快」，是「不再互相拖死」。

---

## 2. 延迟消息：两种实现

### 2.1 方案A：TTL + 死信交换机（原生，但有致命缺陷）

**思路**：消息先扔进一个队列，给它设 TTL；过期后按死信规则转到真正的业务队列。

```java
@Bean
public Queue ttlQueue() {
    return QueueBuilder.durable(TTL_QUEUE)
            .withArgument("x-dead-letter-exchange", DLX_EXCHANGE)
            .withArgument("x-dead-letter-routing-key", "dlx")
            .build();
}
```

发送时给消息设过期时间（毫秒，字符串）：

```java
rabbitTemplate.convertAndSend(TTL_EXCHANGE, "ttl", "消息", m -> {
    m.getMessageProperties().setExpiration("10000");   // 10 秒后过期
    return m;
});
```

> 区分两种 TTL：**队列级 `x-message-ttl`**（整个队列统一失效时间）
> vs **消息级 `setExpiration`**（每条自己计时）。做延迟消息要用**消息级**。

### 2.2 ★ 致命缺陷：队头阻塞（Head-of-Line Blocking）

**问题**：RabbitMQ 判定过期，**只看队头那一条**。队头没过期，后面的就算早就过期了也得排队等着。

**实测**（`DelayCompareTests#ttlHeadOfLineBlocking`）：
同一队列，先发 TTL=10s，500ms 后再发 TTL=2s。

```
>>> 发送时刻 14:10:21.286
[TTL-DLX ] 收到 at 14:10:31.456 → TTL=10s(先发,队头)
[TTL-DLX ] 收到 at 14:10:31.459 → TTL=2s(后发,应2秒到)   ⬅️ 本该 14:10:23 到！
```

**那条 2 秒的消息，硬生生等了 10 秒**，而且在队头走掉后 **3 毫秒内**就出来了 ——
这不是它自己的计时到了，是**队头腾位置时才被顺带检查出来**。

> 结论：**TTL 死信方案在同一队列里塞不同延迟时长 = 延迟精度完全不可控。**
> 想用它，就必须**每种延迟时长一个队列**（比如 1min/5min/30min 各一个），数量爆炸且不灵活。

### 2.3 方案B：延迟插件（推荐）

**安装**（本机 RabbitMQ 3.13.7）：

```bash
# 插件版本必须与 RabbitMQ 主版本对应：3.13.x → v3.13.0
curl -fsSL -o dly.ez "https://ghfast.top/https://github.com/rabbitmq/rabbitmq-delayed-message-exchange/releases/download/v3.13.0/rabbitmq_delayed_message_exchange-3.13.0.ez"
cp dly.ez ~/mq_lab/rabbitmq_server-3.13.7/plugins/rabbitmq_delayed_message_exchange-3.13.0.ez
rabbitmq-plugins enable rabbitmq_delayed_message_exchange
```

**声明交换机**：类型是 `x-delayed-message`，再用 `x-delayed-type` 指定内部按什么类型路由。

```java
@Bean
public CustomExchange delayExchange() {
    Map<String, Object> args = new HashMap<>();
    args.put("x-delayed-type", "direct");   // 内部按 direct 路由
    return new CustomExchange(DELAY_EXCHANGE, "x-delayed-message", true, false, args);
}
```

> ⚠️ **必须用 `CustomExchange`**，Spring 内置的 `DirectExchange` 不认这个自定义类型。

**发送**：用 `setDelay`（毫秒，int）：

```java
rabbitTemplate.convertAndSend(DELAY_EXCHANGE, "delay", "消息", m -> {
    m.getMessageProperties().setDelay(10000);   // 注意：是 setDelay，不是 setExpiration
    return m;
});
```

**实测**（同样先发 10s、后发 2s）：

```
>>> 发送时刻 14:11:26.430
[PLUGIN  ] 收到 at 14:11:29.060 → PLUGIN=2s(后发,应2秒到)   ✅ 准时
[PLUGIN  ] 收到 at 14:11:36.519 → PLUGIN=10s(先发)          ✅ 准时
```

**顺序反过来了 —— 2 秒的那条先到，完全按自己的计时。** 没有队头阻塞。

### 2.4 两种方案对照

| 维度 | TTL + 死信 | 延迟插件 |
|---|---|---|
| 是否需要插件 | 不需要（原生） | **需要** |
| 延迟精度 | **受队头阻塞影响，不可控** | 每条独立计时，准确 |
| 不同延迟时长 | 每种时长一个队列 | **同一个交换机随便设** |
| 最大延迟 | 无明确上限（但精度崩） | 一般建议 ≤ 数天，太长有内存/性能问题 |
| 消息属性 | `setExpiration`（String） | `setDelay`（int 毫秒） |
| 适用场景 | 只有单一固定延迟，且不想装插件 | **生产首选** |

---

## 3. 实战：取消超时未支付订单

### 3.1 流程

```
用户下单 ──▶ 创建订单（状态：待支付）
                │
                └─▶ 发延迟消息（30 分钟）──┐
                                            ▼
                          30 分钟后投递到 order.timeout.queue
                                            │
                                            ▼
                                  消费者：查订单当前状态
                                    ├─ 仍是待支付 → 取消订单 + 回滚库存
                                    └─ 已支付     → 什么都不做
```

### 3.2 代码

```java
// 下单时挂一条延迟消息（生产值 30 分钟 = 1800000ms）
rabbitTemplate.convertAndSend(DELAY_EXCHANGE, "order.timeout", orderId, m -> {
    m.getMessageProperties().setDelay(1800000);
    m.getMessageProperties().setHeader("orderId", orderId);
    m.getMessageProperties().setHeader("bizType", "ORDER_TIMEOUT_CANCEL");
    return m;
});
```

```java
@RabbitListener(queues = "order.timeout.queue")
public void onOrderTimeout(String orderId) {
    Order order = orderService.getById(orderId);
    if (order == null) return;
    if (order.getStatus() != OrderStatus.UNPAID) {
        // 已经付过了，什么都不做 —— 这一步是必须的！
        return;
    }
    orderService.cancel(orderId);
    stockService.rollback(orderId);
}
```

**实测**（延时设成 5 秒做等价验证）：

```
>>> 下单 ORDER-20261214-0001，挂延迟消息 delay=5000ms（生产值 1800000ms = 30min）
[ORDER   ] 超时取消 at 14:13:03.791 → ORDER-20261214-0001
```

### 3.3 ★★ 这个方案最大的坑：延迟消息发出去就撤不回来

用户下单后 **1 分钟就付款了**，但那条「30 分钟后检查」的消息还在队列里排队。
**RabbitMQ 没有「撤回单条消息」的稳定 API**，它到期照样投递。

**实测验证**（`OrderTimeoutTests#demonstrateStaleMessageProblem`）：

```
>>> 已下单 ORDER-20261214-0002 并挂 3s 延迟
>>> 假设用户 1s 后就付款了 —— 但延迟消息无法撤回，
>>> 3s 后它依然会被投递，消费者必须【先查订单状态】才知道该不该取消
[ORDER   ] 超时取消 at 14:13:10.833 → ORDER-20261214-0002   ⬅️ 已付款也照样触发
```

> 所以消费者里那句 **`if (order.getStatus() != UNPAID) return;` 不是可选的，是整个方案正确性的前提**。
> 延迟消息只能当「**定时提醒**」，绝不能当「**定时执行**」——
> 真正的判断必须在消费时用**最新数据**重新做一遍。

对比一下：如果当初选的是**定时任务扫库**（每分钟扫一次「待支付且超时」的订单），
反而没有这个问题（因为扫描时看的就是最新状态）。延迟消息的优势是**准时**（30 分 0 秒就触发，不用等下一轮扫描），
代价就是**必须自己防「消息与状态不一致」**。

### 3.4 另一种思路：取消时用 Redis 存过期标记

有些团队会混着用：
- 下单时同时写 `Redis: order:timeout:{id} = 1, EX 1800`
- 付款时 `DEL` 这个 key（**Redis 可以撤回**！）
- 定时任务扫 `order:timeout:*`，只剩过期的才处理

这样既准时又能撤回，代价是多维护一套 Redis。**取舍看业务要不要那么精确。**

---

## 4. 我的理解（人话版）

- **同步改异步，换的不是速度是「解耦」**：1150ms→8ms 看着夸张，但那 1150ms 的工作量一秒都没少，
  只是从「用户等着」变成「队列等着」。真正的收益是**下游变慢/挂掉不再传染给支付主链路**。

- **异步的代价马上就来了**：一致性变最终一致、必须幂等、链路变长不好查。
  所以不是所有 Feign 都该改 MQ —— **只有「主流程不需要它的结果」的调用才适合**。
  （查库存算价格这种必须同步，发积分发短信这种可以异步。）

- **TTL 死信方案的坑不在配置，在机制**：队头阻塞是 RabbitMQ 的过期判定只扫队头导致的。
  我实测到的现象特别有说服力 —— 2 秒的消息在 10 秒那条走掉后 **3ms** 就跟着出来了，
  说明它根本没有在计时，只是在排队等。

- **延迟插件才是正解**，代价是多一个插件依赖。生产上优先走插件。

- **延迟消息 = 定时提醒，不是定时执行**：消息投递时会话可能早就变了。
  「先查最新状态再决定」这一步不是防御性编程，是**正确性的一部分**。

- 和前面学的串起来：**这跟 Sentinel 的熔断是一个思路** ——
  都是「别让一个慢/坏的环节拖垮整条链路」。
  Sentinel 是在调用时**快速失败**，MQ 是在时间上**解耦**。两个不同的刀，切同一个病。

---

## 5. 实验环境

| 项目 | 路径 / 命令 |
|---|---|
| RabbitMQ | `~/mq_lab/rabbitmq_server-3.13.7`（已启用 `rabbitmq_delayed_message_exchange` 3.13.0） |
| 实验工程 | `~/mq_lab/delay`（Spring Boot 3.2.5 + Java 17） |
| 对比延迟 | `mvn test -Dtest=DelayCompareTests` |
| 订单超时 | `mvn test -Dtest=OrderTimeoutTests` |
| Feign vs MQ | `mvn test -Dtest=FeignVsMqTests` |

**队列清单**：`ttl.queue`/`ttl.dlx.queue`（TTL 方案） · `delay.queue`（插件方案） · `order.timeout.queue`（订单超时）

⚠️ **插件版本必须和 RabbitMQ 主版本对齐**：3.13.x 用 `v3.13.0`，装错了 `rabbitmq-plugins enable` 会直接失败。
