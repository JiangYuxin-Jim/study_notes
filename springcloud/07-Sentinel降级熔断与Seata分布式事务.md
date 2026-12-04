# 07 - Sentinel 降级熔断 · 分布式事务 Seata（XA / AT）

> 📅 2026-12-04
> 🎯 课程：黑马 2026 微服务技术栈（BV1S142197x7）· 服务保护章节后半段
> 🧪 实验环境：
> - Sentinel 降级：`~/nacos_lab/cloud-demo`（order 18080 + user 8081 + Sentinel Dashboard 8858）
> - Seata AT：`~/seata_lab/seata-at-demo`（order 18091 + storage 18090 + Seata Server 2.0.0 8091/7091 + MySQL 8 在 13306）
> - XA 原理：`~/seata_lab/run_xa.sh`、`run_xa_orphan.sh`（纯 MySQL 命令行实测）

---

## 0. 一句话总纲

**降级是「调用失败了我还能返回什么」，熔断是「别再去调了」，分布式事务是「多个数据库要么全成要么全不成」。**

三者解决三个完全不同层面的问题：

| 机制 | 解决什么 | 谁来做决定 |
|------|---------|-----------|
| 降级 fallback | 单次调用失败了，给个兜底答案 | **调用方自己**（业务逻辑） |
| 熔断 breaker | 下游持续不可靠，提前停止尝试 | **Sentinel**（自动统计） |
| 分布式事务 | 跨服务/跨库的数据一致性 | **Seata TC**（协调者） |

> **降级是「兜底」，熔断是「止损」，分布式事务是「原子性」。** 三者可以叠在同一段代码上，各管一段。

---

## 1. Feign 远程调用降级（fallback / fallbackFactory）

### 1.1 两种写法，选后者

```java
// 写法一：fallback —— 只能给一个「无脑兜底」，不知道为啥失败
@FeignClient(name = "user-service", fallback = UserClientFallback.class)

// 写法二：fallbackFactory —— 多一个 Throwable，能知道失败原因 ★ 推荐
@FeignClient(name = "user-service", fallbackFactory = UserClientFallbackFactory.class)
```

```java
@Component
public class UserClientFallbackFactory implements FallbackFactory<UserClient> {
    @Override
    public UserClient create(Throwable cause) {
        return new UserClient() {
            @Override
            public String queryUser(Long id) {
                return "user#" + id + " [降级兜底] 原因=" + cause.getClass().getSimpleName();
            }
            @Override
            public String slowUser(long ms) { /* 每个方法都要实现 */ }
        };
    }
}
```

### 1.2 ★ 三个必须同时满足的条件

降级不生效，99% 是这三件事里少了任何一件：

| # | 条件 | 漏了会怎样 |
|---|------|-----------|
| 1 | 引入 `spring-cloud-starter-alibaba-sentinel` | 没有 SentinelFeign，`fallbackFactory` 被静默忽略 |
| 2 | **`feign.sentinel.enabled: true`** | 同上，也是静默忽略 |
| 3 | 配置写在 **YAML 根层级** | 写成 `spring.feign...` 就变成了 `spring.feign.sentinel.enabled`，等于没配 |

**🔴 踩坑 1（我亲自踩的）：`feign:` 缩进到 `spring:` 下面**

```yaml
# ❌ 错误：实际属性名变成 spring.feign.sentinel.enabled
spring:
  feign:
    sentinel:
      enabled: true

# ✅ 正确：属性名才是 feign.sentinel.enabled
feign:
  sentinel:
    enabled: true
spring:
  ...
```

现象极具迷惑性：**服务正常启动、正常调用，但失败时异常原样抛给浏览器（500），一行降级日志都没有**。

定位手段（比猜快一百倍）：

```bash
java -Ddebug=true -cp ... cn.itcast.order.OrderApplication
# 日志里会打印条件评估报告：
#   SentinelFeignAutoConfiguration matched:
#     - @ConditionalOnProperty (feign.sentinel.enabled) did not find property 'feign.sentinel.enabled'
```

> **教训：Spring Boot 的 `@ConditionalOnProperty` 不匹配是「静默跳过」，不报错。遇到"配置了但没生效"，第一反应是 `-Ddebug=true` 看条件报告，别靠猜。**

### 1.3 ★ 实测三种降级场景

配置：`connectTimeout: 500`、`readTimeout: 500`（故意调小便于观察）

| 场景 | 操作 | 返回 | 原因 |
|------|------|------|------|
| ① 读超时 | storage sleep 1500ms | `user slow 1500ms [降级兜底] 原因=RetryableException` | `SocketTimeoutException: Read timed out` |
| ② 服务下线 | `kill -9` 掉 user-service | `user#1 [降级兜底] 原因=RetryableException` | `Connection refused` |
| ③ 接口不存在 | 调不存在的路径 | `原因=NotFound` | Feign 把 404 也当失败 |

耗时对比（场景 ②）：**从正常 200ms+ 降到 46ms** —— 连不上立刻降级，不等待。

> **注意：降级工厂会捕获所有异常，包括 404 这种「代码写错了」的错误。** 生产环境要注意：如果是 `FeignException.NotFound` 这类编程错误，应该往上抛而不是降级掩盖，否则会变成"接口路径写错了但永远返回兜底数据"的幽灵 bug。

### 1.4 和 Sentinel 熔断的关系

`fallbackFactory` 只是**单次调用的兜底**，不做统计。让它真正变成"熔断"的，是 Sentinel 在 Feign 调用外面套了一层资源统计：

```
Feign 调用 → Sentinel 资源（资源名 = GET:http://user-service/user/slow/{ms}）
           → 统计 RT / 异常
           → 触发熔断规则 → 抛 DegradeException
           → 被 fallbackFactory 接住 → 返回兜底
```

**这是关键理解：`fallbackFactory` 是「结果的出口」，Sentinel 是「判断的脑子」。** 两者配合才是完整的"熔断 + 降级"。

---

## 2. Sentinel 远程调用熔断（实测）

### 2.1 资源名规则（最容易配错的地方）

Sentinel 版 Feign **按方法签名生成资源名**，格式：

```
GET:http://服务名/路径
```

例如 `UserClient.slowUser(long ms)` → `GET:http://user-service/user/slow/{ms}`

> 🔴 **踩坑 2：规则里的资源名必须和这个格式完全一致**。写成 `user-service` 或 `/user/slow` 都不生效，且**不报错**，只是永远不触发。

### 2.2 ★ 实测：慢调用比例熔断

规则：`RT > 300ms` 且慢调用比例 `> 60%`，统计窗口 10s，熔断 5s，最小请求数 3。

连打 6 次 `/order/slowcall/400`（实际耗时 ~450ms）：

```
第1次: 耗时=531ms  → 正常（storage 侧有随机耗时，偶尔触发超时降级）
第2次: 耗时=445ms  → 正常
第3次: 耗时=470ms  → 正常
第4次: 耗时=44ms   → 🔴 降级：原因=DegradeException   ← 熔断！
第5次: 耗时=9ms    → 🔴 降级：原因=DegradeException
第6次: 耗时=9ms    → 🔴 降级：原因=DegradeException
```

**两个关键观察**：

1. **降级原因从 `RetryableException` 变成了 `DegradeException`** —— 这是判断"是真熔断还是普通失败"的唯一可靠信号
2. **耗时从 ~450ms 掉到 9ms** —— 熔断后根本不发起网络请求，是"秒拒"而非"快速失败"

### 2.3 ★ 熔断按资源隔离

熔断 `/user/slow` 期间调用 `/order/1`（不同资源）→ **200 正常，tag 都变了**（说明另一个服务实例在响应）。

> 熔断器**一个资源一个实例**。A 接口熔断，B 接口照常。所以**资源划分不能太粗**，否则一个烂接口连累全组。

### 2.4 熔断器的"抖动"现象

5s 窗口过后第一次请求（半开探测）：
```
第1次: 耗时=446ms  → 放行了（HALF_OPEN 探测）
第2次: 耗时=11ms   → DegradeException（探测失败，回 OPEN）
第3次: 耗时=23ms   → DegradeException
```

**半开只放 1 个探测请求真跑**，结果它又慢了（446ms > 300ms）→ 立刻回 OPEN 再等 5s。

> 这个行为和 06 篇里单体 Sentinel 的熔断完全一致，**说明 Feign 熔断只是把熔断器挂到 Feign 资源上，机制本身没变**。

---

## 3. 分布式事务：为什么需要它

### 3.1 问题现场

```
订单服务：insert into t_order          ← 数据库 A
库存服务：update stock set num = num-1  ← 数据库 B（甚至是另一台机器）
```

单机 `@Transactional` 只管**一个数据源的一个连接**。跨服务、跨库时，本地事务各管各的：

```
t_order 提交成功 ✅   然后   storage 扣库存失败 ❌
→ 订单有了，库存没扣 → 超卖
```

**这已经不是"事务"问题，而是"分布式系统的原子性"问题。**

### 3.2 分布式事务的理论模型

| 模型 | 代表 | 一致性 | 性能 | 侵入性 |
|------|------|--------|------|--------|
| **2PC/XA** | 数据库原生 XA | 强一致 | 差（同步阻塞） | 低（改配置） |
| **TCC** | Seata TCC | 最终一致 | 好 | **高**（写 Try/Confirm/Cancel 三个方法） |
| **SAGA** | Seata Saga | 最终一致 | 好 | 中（写正向+补偿） |
| **AT** | Seata AT | 最终一致（默认读未提交） | 较好 | **极低**（一个注解） |
| **MQ 最终一致** | RocketMQ 事务消息 | 最终一致 | 最好 | 中 |

### 3.3 Seata 的三个角色

```
        ┌──────────────┐
        │  TC 事务协调者 │  ← Seata Server（独立进程，端口 8091）
        └──────┬───────┘
     ┌─────────┴─────────┐
     ▼                   ▼
┌─────────┐         ┌─────────┐
│  TM     │         │  RM     │
│ 事务管理者│         │ 资源管理者│
└─────────┘         └─────────┘
  发起全局事务         管理每个分支的
  （@GlobalTransactional） 本地事务 + undo_log
```

**TM 在每个全局事务的发起方（1 个），RM 在所有参与写库的服务里（N 个）。**

---

## 4. XA 模式：数据库原生的两阶段提交

### 4.1 XA 的两阶段到底是什么

```
阶段一（Prepare）：所有参与者执行 SQL，但不提交，进入 PREPARED 状态
                    → 协调者收集所有参与者的投票（READY / FAIL）
阶段二（Commit/Rollback）：协调者根据投票下发最终指令
```

XA 的**魔法全在"PREPARED 状态"**：数据已经改好了，但**对任何会话都不可见**，且**事务不随连接断开关闭**。

### 4.2 ★ 实测一：PREPARED 状态下的可见性

```sql
-- 会话 A
XA START 'xid-demo-001';
UPDATE seata_demo.account SET money = money - 100 WHERE id = 1;
XA END 'xid-demo-001';
XA PREPARE 'xid-demo-001';
```

实测结果：

```
初始：                Alice=1000  Bob=1000
PREPARE 之后（另一个会话查）：Alice=1000  Bob=1000    ← 看不见！
XA RECOVER 能看到：  1  12  0  xid-demo-001          ← 但事务真实存在
XA COMMIT 之后：      Alice=900   Bob=1000            ← 此刻才对所有人可见
```

**这就是"两阶段"的全部意义：把"改数据"和"让数据可见"彻底拆开。**

### 4.3 ★ 实测二：PREPARED 事务能活过连接断开（XA 的本质）

这是 XA 和本地事务**最根本的差别**：

```sql
XA START 'xid-orphan';
UPDATE xa_test.t SET v = v - 50 WHERE id = 1;
XA END 'xid-orphan';
XA PREPARE 'xid-orphan';
-- 此时进程直接退出，连接被强拆
```

新的连接来查：

```
数据：        1  100          ← 没变（不可见）
XA RECOVER：  1  10  0  xid-orphan   ← 🔥 孤儿事务还活着！
XA COMMIT 'xid-orphan';      → 成功
数据：        1  50            ← 新连接把别人的事务提交了
```

对照组（本地事务）：

```
START TRANSACTION; UPDATE ...; -- 连接断开
→ 事务自动回滚，数据不变
```

> **一句话记住：本地事务的生死绑在连接上；XA 的 PREPARED 事务独立于连接，能把"未完成的事务"作为一个持久状态保存下来，交给协调者事后决定。**
>
> 这正是分布式事务能跨网络、跨进程工作的物理基础 —— **如果 PREPARED 事务随连接消失，那"协调者晚一点下发提交"就永远不可能实现。**

### 4.4 XA 的致命缺点

| 缺点 | 表现 |
|------|------|
| **同步阻塞** | PREPARE 后数据库锁一直持有，直到阶段二 |
| **协调者单点** | TC 挂了，所有 PREPARED 事务悬着 |
| **性能差** | 一次事务 = 2 倍网络往返 + 长时间持锁 |
| **数据库依赖** | 需要数据库支持 XA（MySQL 支持，但一些云数据库限制） |

**所以 Seata 主推的是 AT 模式，XA 只在对一致性要求极高、并发不高的场景使用。**

---

## 5. AT 模式：Seata 的招牌（★ 全部实测）

### 5.1 AT 的核心思路：用 undo_log 换掉数据库的 PREPARED 状态

XA 的两阶段依赖数据库的 PREPARED 状态（长事务、长持锁）。AT 换了个思路：

```
阶段一：直接提交本地事务（不等别人！），但提交前先把「改前的数据 + 改后的数据」写进 undo_log
阶段二：全局成功 → 异步删 undo_log（几乎零成本）
       全局失败 → 用 undo_log 里的 beforeImage 反向生成 SQL，把数据改回去
```

**关键差别：AT 阶段一的本地事务是「真提交」的，不持有数据库行锁；隔离性靠 Seata 自己的「全局锁」保证。**

### 5.2 AT 的四个组件

| 组件 | 作用 |
|------|------|
| **数据源代理** | 拦截 SQL，自动生成 beforeImage / afterImage |
| **undo_log 表** | 每个分支事务的前后镜像，回滚的唯一依据 |
| **全局锁** | TC 端的 `lockKey`（表名:主键值），保证同一行的写串行 |
| **TC 协调** | 收集分支状态，决定全局提交/回滚 |

### 5.3 必需的 undo_log 表

```sql
CREATE TABLE undo_log (
  id BIGINT NOT NULL AUTO_INCREMENT,
  branch_id BIGINT NOT NULL,
  xid VARCHAR(128) NOT NULL,
  context VARCHAR(128) NOT NULL,
  rollback_info LONGBLOB NOT NULL,     -- ← 精髓：JSON 序列化的前后镜像
  log_status INT NOT NULL,
  log_created DATETIME(6) NOT NULL,
  log_modified DATETIME(6) NOT NULL,
  ext VARCHAR(100) DEFAULT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY ux_undo_log (xid, branch_id)
) ENGINE=InnoDB;
```

> 🔴 **踩坑 3：每个参与 AT 的数据库都必须建 undo_log 表**，少建一个，那个分支回滚时会失败，且错误信息很隐蔽（提示找不到表）。

### 5.4 ★ 实测：undo_log 里到底存了什么

拦截一个正在执行的全局事务，抓出 `rollback_info` 并解码：

```json
{
  "@class": "io.seata.rm.datasource.undo.BranchUndoLog",
  "xid": "10.255.0.1:8091:8395561427949207566",
  "branchId": 8395561427949207567,
  "sqlUndoLogs": [{
    "@class": "io.seata.rm.datasource.undo.SQLUndoLog",
    "sqlType": "INSERT",
    "tableName": "t_order",
    "beforeImage": {
      "@class": "...TableRecords$EmptyTableRecords",
      "tableName": "t_order",
      "rows": []                              ← INSERT 的「前」是空
    },
    "afterImage": {
      "@class": "...TableRecords",
      "tableName": "t_order",
      "rows": [{
        "fields": [
          {"name": "id",       "keyType": "PRIMARY_KEY", "type": -5, "value": 1},
          {"name": "goods_id", "keyType": "NULL",        "type": 12, "value": "G1001"},
          {"name": "num",      "keyType": "NULL",        "type": 4,  "value": 10}
        ]
      }]
    }
  }]
}
```

**这就是回滚的全部依据**：回滚时 Seata 根据 `sqlType=INSERT` 知道要生成 `DELETE FROM t_order WHERE id = 1`。

不同 SQL 类型的补偿方式：

| 原始 SQL | beforeImage | 回滚时生成 |
|----------|-------------|-----------|
| INSERT | 空 | `DELETE` |
| UPDATE | 改前的行 | `UPDATE ... SET 原值`（**必须用主键定位**） |
| DELETE | 被删的行 | `INSERT` 回去 |

> 🔴 **踩坑 4：AT 要求每个表必须有主键**。没主键的表，UPDATE/DELETE 无法定位回滚目标，Seata 会直接报错拒绝参与。这是"表设计规范"变成了"框架强制要求"。

### 5.5 ★ 实测三场景

环境：order-service（TM + RM，写 `t_order`）+ storage-service（RM，写 `stock`）

#### 场景 1：全部成功 → 全局提交

```
调用前: 库存 G1001=100    订单 (无)     undo_log 0
POST /order/create?goodsId=G1001&num=10
调用后: 库存 G1001=90     订单 1:G1001x10   undo_log 0
```

日志链路（这才是分布式事务的真实执行顺序）：

```
order:  branch register success ... lockKeys:t_order:1
storage: branch register success ... lockKeys:stock:1
order:  rm client handle branch commit process:BranchCommitRequest
order:  Branch commit result: PhaseTwo_Committed
storage:Branch commit result: PhaseTwo_Committed
```

> **注意 `lockKeys` —— 这就是全局锁，锁的是「表名:主键值」，不是整行，也不是整个表。**

#### 场景 2：storage 抛异常（扣完库存再失败）→ 全局回滚

```
调用前: 库存 100  订单 (无)
POST /order/create?...&storageFail=true  → 500
调用后: 库存 100  订单 (无)   ← ✅ 完美回滚
```

storage 侧日志：

```
rm handle branch rollback process:BranchRollbackRequest
Branch Rollbacking: ... branchId = 8395561427949207563
xid ... branch ..., undo_log deleted with GlobalFinished   ← 用完删掉
branch rollback success
Branch Rollbacked result: PhaseTwo_Rollbacked
```

#### 场景 3：order 抛异常（**库存已经扣成功了**）→ 全局回滚

```
调用前: 库存 100  订单 (无)
POST /order/create?...&orderFail=true  → 500
调用后: 库存 100  订单 (无)   ← ✅ 库存被"隔空"还回来了
```

> **场景 3 才是分布式事务的价值所在**：库存服务的本地事务**已经提交了**，数据真实落库了，但因为全局事务失败，Seata 用 undo_log 把它**反向补偿**了回去。这是普通 `@Transactional` 绝对做不到的 —— 它根本不知道另一个库发生了什么。

### 5.6 ★ 实测：全局锁防脏写

这是 AT **最被低估的机制**。AT 阶段一直接提交，靠什么保证两个全局事务不打架？**TC 端的全局锁。**

实验：T1 扣库存后持锁 sleep 3s，T2 同时扣同一行。

```
T1 启动 ...
T2 启动（0.8s 后）
  T2 完成 http=200 耗时=9.29s     ← 🔴 被阻塞了 9 秒！
  T1 完成 http=200 耗时=12.96s
最终库存: 90（期望 90）            ← ✅ 两个都扣成功，无脏写
```

对照 TC 端日志（时间戳才是铁证）：

```
17:21:00.674  T1(...7575): Register branch successfully, lockKeys = stock:1
17:21:02.063  T1(...7575): Committing global transaction is successfully done   ← 锁释放
17:21:04.175  T2(...7576): Register branch successfully, lockKeys = stock:1     ← 才拿到锁
```

**T2 的 `stock:1` 锁请求在 T1 全局提交完成（02.063）之前一直拿不到，直到 04.175 才注册成功。** 这中间近 2 秒就是锁等待。

> 🔴 **踩坑 5：全局锁是无序重试，不是排队**。冲突时 RM 按 `retryInterval=10ms × retryTimes=30` 反复尝试约 300ms，还拿不到才抛异常让业务重试。所以**高并发下大量冲突会表现为"响应时间巨大 + 频繁失败"，而不是优雅排队**。
>
> 缓解办法：`retryPolicyBranchRollbackOnConflict`（拿不到锁就回滚重试，默认 true）、减少热点行、或改用 TCC/SAGA。

### 5.7 AT 的隔离级别真相

**这是面试高频题，也是 AT 最大的坑：**

| 隔离级别 | AT 的行为 |
|---------|----------|
| **写隔离** | ✅ 全局锁保证。两个全局事务不能同时写同一行 |
| **读隔离** | ❌ **默认读未提交**！别人阶段性提交的数据，你看得到 |

```
T1: update stock set num = 90   （本地已提交，全局还没提交）
T2: select num from stock       → 读到 90（脏读！）
    如果 T1 后来全局回滚了，T2 读的就是"从未存在过的数据"
```

**解决办法**：`@GlobalTransactional(lockRetryInterval=..., isolationLevel=...)` 或者用 `select ... for update` 强制走全局锁查询（性能代价大）。

> **所以 AT 的定位是「最终一致 + 高吞吐 + 低侵入」，不是「强一致」。** 需要强一致读的场景（如金融账户余额），要么走 XA，要么业务层自己加锁。

---

## 6. AT / XA / TCC 怎么选

| 维度 | XA | AT | TCC |
|------|-----|-----|-----|
| 一致性 | 强一致 | 最终一致（读未提交） | 最终一致 |
| 性能 | ❌ 差（阻塞、长持锁） | ✅ 好（阶段一直接提交） | ✅ 最好（无锁） |
| 侵入性 | 低（改配置） | ✅ 极低（一个注解） | ❌ 高（写 3 个方法） |
| 回滚方式 | 数据库原生 | undo_log 反向补偿 | 业务自己写 Cancel |
| 要求 | 数据库支持 XA | **表必须有主键** | 接口必须支持幂等+悬挂+空回滚 |
| 适用 | 强一致、低并发 | 大多数业务场景 ★ | 高并发、非关系型资源（如扣积分/发券） |

**选择口诀：**

> **能 AT 就 AT，AT 不行上 TCC，实在要强一致才 XA。**
>
> "AT 不行"的典型场景：非数据库资源（调第三方接口扣款）、高热点行（全局锁冲突严重）、需要中间状态可见的业务。

---

## 7. 踩坑速查表

### Sentinel 降级熔断

| # | 坑 | 现象 | 解法 |
|---|----|------|------|
| 1 | `feign.sentinel.enabled` 缩进错 | 降级静默失效，异常直冒 500 | 放在 **YAML 根层级**，`-Ddebug=true` 看条件报告 |
| 2 | 没引 `spring-cloud-starter-alibaba-sentinel` | 同上 | 加依赖 |
| 3 | Feign 资源名写错 | 熔断规则永不触发 | 资源名 = `GET:http://服务名/路径` |
| 4 | 用 `fallback` 而非 `fallbackFactory` | 不知道失败原因 | 用 Factory，拿 `Throwable` |
| 5 | 降级把 404 也兜底了 | 接口写错却永远返回兜底数据 | 判断 `FeignException.NotFound` 重新抛 |
| 6 | 接口加了方法还用 lambda 写 Factory | 编译报 `not a functional interface` | 改匿名类，逐个实现 |

### Seata

| # | 坑 | 现象 | 解法 |
|---|----|------|------|
| 7 | 只配 `spring.cloud.alibaba.seata.tx-service-group` | `No available service` / `vgroupMapping.default_tx_group required` | 2023.x 要配根级 `seata.tx-service-group` + `seata.service.vgroup-mapping` |
| 8 | 配 `seata.conf` 却没用 `registry.conf` 指过去 | 配置完全不加载 | 用 `registry.conf` + `file.conf` 最稳 |
| 9 | 某个库没建 `undo_log` | 回滚时报找不到表 | 每个参与库都建 |
| 10 | 业务表没主键 | AT 拒绝参与 / 无法回滚 | **建主键是硬性要求** |
| 11 | 误以为 AT 是强一致 | 读到别人未提交的数据 | AT 默认**读未提交**，要读一致性需特殊处理 |
| 12 | 热点行高并发 | 大量锁冲突、响应巨大 | 调 retry 参数、拆热点，或改 TCC |
| 13 | 事务分组名对不上 | `can not get cluster name in registry config` | `tx-service-group` 必须与 `vgroup-mapping` 的 key 一致 |

---

## 8. 与 AI 侧知识的对照

| 这一章 | AI 侧对应 | 共同抽象 |
|--------|----------|---------|
| Feign fallbackFactory | Agent 的工具调用失败兜底 | **失败不是终点，要有降级策略** |
| Sentinel 熔断三态 | LangGraph interrupt 暂停/恢复 | **先停下、再试探、再决定** |
| 全局锁 lockKey | Agent 并发写同一 state 的冲突 | **并发下的写序化** |
| undo_log 反向补偿 | LangGraph checkpointer 回滚 | **留痕才能回退** |
| AT 的 beforeImage/afterImage | RAG 的原始文档 + 处理后文档 | **前后快照是可恢复性的基础** |

> **最有价值的类比**：`undo_log` 之于 AT，就像 `checkpointer` 之于 LangGraph。**都是"在不可逆操作前先存一份可回退的状态"。** 这个模式在分布式事务、Agent 编排、数据库迁移、甚至 Git 里都是同一个东西。

---

## 9. 一句话记忆

> **降级**：调不通了，我给你个假的（但要告诉你为什么）。
> **熔断**：已经确定调不通了，我连试都不试（`DegradeException` 就是暗号）。
> **XA**：先都准备好，我数一二三大家再一起提交（数据库的长事务，强但慢）。
> **AT**：各自先提交，出事了拿小抄（undo_log）反向擦掉，同时用全局锁防止互相踩。
>
> **AT 的灵魂是 undo_log + 全局锁；XA 的灵魂是 PREPARED 状态不随连接消失。**

---

## 附：实验环境

```
~/nacos_lab/cloud-demo/            # Sentinel 降级熔断
├── order-service  :18080          feign.sentinel.enabled=true + fallbackFactory
│   └── UserClientFallbackFactory.java   降级工厂（含原因）
│   └── DegradeRuleEndpoint.java         /rule/breaker 远程调用熔断规则
└── user-service   :8081
脚本：restart_order.sh / restart_user.sh / test_fallback.sh

~/seata_lab/                      # Seata 分布式事务
├── seata/                        Seata Server 2.0.0（TC 8091 / 控制台 7091）
├── seata-at-demo/
│   ├── order-service   :18091    TM + RM（写 t_order）
│   └── storage-service :18090    RM（写 stock）
├── run_xa.sh / run_xa_orphan.sh  XA 两阶段 + 孤儿事务实测
└── at_schema.sql                 undo_log + 业务表 DDL
脚本：seata-at-demo/restart.sh / test_at.sh / test_lock.sh / peek_undo.sh / decode_undo.sh

MySQL 8.0.46（用户级实例，端口 13306，datadir ~/seata_lab/mysql_data）
启动：mysqld --datadir=~/seata_lab/mysql_data --port=13306 --socket=~/seata_lab/mysql.sock --mysqlx=OFF
```

**关键配置（AT 客户端，2023.0.1.0 踩坑后最终可用版）：**

```yaml
spring:
  datasource:
    url: jdbc:mysql://127.0.0.1:13306/seata_demo?...
    # ★ 数据源要交给 Seata 代理，enable-auto-data-source-proxy 默认 true 即可
  cloud:
    alibaba:
      seata:
        tx-service-group: my_tx_group

# ★★ 2023.0.1.0 真正生效的是根级 seata.*，不是 spring.cloud.alibaba.seata.*
seata:
  enabled: true
  application-id: ${spring.application.name}
  tx-service-group: my_tx_group
  enable-auto-data-source-proxy: true
  registry: { type: file }
  config:   { type: file }
  service:
    vgroup-mapping:
      my_tx_group: default
    grouplist:
      default: 127.0.0.1:8091
```
