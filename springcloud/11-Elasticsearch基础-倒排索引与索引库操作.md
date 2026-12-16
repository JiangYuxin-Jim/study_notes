# 11 - Elasticsearch 基础 · 倒排索引 · IK 分词 · 索引库操作 · Java RestClient

> 📚 黑马程序员 2026 微服务技术栈（BV1S142197x7）ES 模块
> 环境：本机真跑，**ES 8.9.2 用户级安装**（`~/es_lab/elasticsearch-8.9.2`，9200，512m 堆）+ **analysis-ik 8.9.2**
> 实验工程：`~/es_lab/java-client`（Maven，7 个测试全绿）

---

## 0. 一句话定位

**ES = 一个"倒着存"的数据库**：MySQL 是「文档 → 词」正着放，ES 把「词 → 文档列表」倒过来存成索引，所以它能**按词查文档**而不是按整行扫表。
代价是：**写入时就要把文本切词建索引**（所以才有 analyzer），**改一条文档本质是"删了重建索引项"**，**近实时**（写进去不立刻能搜到）。

---

## 1. 倒排索引（Inverted Index）

### 1.1 正排 vs 倒排

| | 正排索引（MySQL） | 倒排索引（ES） |
|---|---|---|
| 存法 | id → 原始内容 | **词（term）→ [id1, id2, ...]** |
| 查询 | `LIKE '%外滩%'` 全表扫 | 先查词表 "外滩" → 直接拿 id 列表 |
| 代价 | 模糊查询无法走索引 | 写入要分词建索引、不支持 join |

**倒排索引表 = 词条（term）→（文档 id + 位置/词频）**，例如 doc1「上海浦东新区外滩华尔道夫酒店」切片后：

```
词条       → docIds
上海浦东   → [1]
上海       → [1]
外滩       → [1]
酒店       → [1]
...
```

★ 本机实测 `_termvectors` 看到的真实倒排表（doc 1 的 `name` 字段，11 个 term）：

```json
"terms": {
  "上海":    {"term_freq":1,"tokens":[{"position":1,"start_offset":0,"end_offset":2}]},
  "上海浦东":{"term_freq":1,"tokens":[{"position":0,...}]},
  "区外":    {"term_freq":1,"tokens":[{"position":5,"start_offset":5,"end_offset":7}]},
  "外滩":    {"term_freq":1,"tokens":[{"position":6,"start_offset":6,"end_offset":8}]},
  "华": "尔": "道夫": "酒店": ... （共 11 条）
}
```

⚠️ 注意 **`区外`** 这个奇葩 term —— IK 在「浦东新区**区外**滩」这个位置切出了「区外」，说明**分词结果直接决定你能不能搜到**（切到 区外 而不是 外滩，搜「外滩」就搜不到）。这就是为什么中文必须用 IK 而不是默认 standard。

### 1.2 倒排索引的三个核心概念

- **词条（term）**：分词后的最小单位，是索引里的 key
- **文档频率（doc_freq）**：多少篇文档包含该词 → 相关度打分（BM25）的原料，罕见词权重高
- **词频（term_freq）**：该词在这篇文档里出现几次 → 也是打分原料

★ 实测 `termvectors` 返回的 `field_statistics`：
```json
"field_statistics": {"sum_doc_freq":11,"doc_count":1,"sum_ttf":11}
```
11 个 term，1 篇文档，11 次总词频。

---

## 2. 分词器 Analyzer 与 IK

### 2.1 ES 默认分词器 standard 的灾难

```bash
curl -XPOST '127.0.0.1:9200/_analyze' -d '{"text":"中华人民共和国","analyzer":"standard"}'
```
结果：`['中','华','人','民','共','和','国']` —— **中文按单字切**，毫无语义。

对「黑马程序员学习Elasticsearch倒排索引」用 standard：
```
['黑','马','程','序','员','学','习','elasticsearch','倒','排','索','引']
```
连「倒排」「索引」都被切碎了。

### 2.2 IK 两种模式（实测对比）

| 文本 | `ik_max_word` | `ik_smart` |
|---|---|---|
| 中华人民共和国 | 中华人民共和国 / 中华 / 人民 / 共和国 / 共和 / 国 ... | **中华人民共和国**（整词） |
| 黑马程序员学习Elasticsearch倒排索引 | 黑马 / 程序员 / 程序 / 员 / 学习 / elasticsearch / 倒排 / 索引 | 黑马 / 程序员 / 学习 / elasticsearch / 倒排 / 索引 |

- `ik_max_word`：**最细粒度**，穷举所有可能拆分 → 召回率高，索引大
- `ik_smart`：**最粗粒度**，按词性做一次最优切分 → 召回率低，索引小

### 2.3 索引与搜索用不同的 analyzer（标准搭配）

```json
"name": {
  "type": "text",
  "analyzer": "ik_max_word",        // 写文档时：切得越细，能搜到的路径越多
  "search_analyzer": "ik_smart"     // 搜的时候：用户输入按最优切，避免过细导致命中乱七八糟
}
```
**写入细分（建更多 term）+ 查询粗切（少而准）** = 召回和精度的折中。

### 2.4 💡 加分项：自定义词库（IK 扩展词/停用词）

IK 认不出新词时会切错。按官方插件的扩展方式，在配置里 `ext_dict` 指向你的 `ext.dic`（每行一个词），`stopwords` 指向 `stopword.dic`。改完必须**重启 ES 才生效**（IK 的词库是启动时加载进内存的）。
- 扩展词：品牌名、人名、行业术语（如「华尔道夫」要是被切成「华」「尔」「道夫」，搜「华尔道夫」就搜不到）
- 停用词：「的」「了」「是」等无意义词 → 减小索引体积，且避免「的」把所有文档拉出来

★ 本机实测就撞上了：`上海浦东新区外滩华尔道夫酒店` 被切成 `华/尔/道夫`，**搜「华尔道夫」直接 0 命中**（用 term 查也是 0）—— 这就是要维护扩展词库的现实理由。

---

## 3. MySQL 与 ES 的两组概念对照

| MySQL | ES | 说明 |
|---|---|---|
| Table 表 | **Index 索引库** | ES 的 index 是"表"，不是"索引"，命名容易懵 |
| Row 行 | **Document 文档** | JSON 形式，schema 弱 |
| Column 列 | **Field 字段** | 要配 mapping（类型/是否分词/是否索引） |
| Schema | **Mapping** | 字段的类型 + 分词器 + 是否被索引（`index: false` 则不可搜） |
| SQL 语法 | **DSL** | JSON 查询语句 |
| 主键 id | `_id` | 默认自动生成，也可指定 |
| **分片/副本** | Shard / Replica | ES 特有：横向扩展 + 高可用 |

### 3.1 分片与副本（本机实测）

```bash
curl -XPUT '127.0.0.1:9200/hotel' -d '{"settings":{"number_of_shards":3,"number_of_replicas":1}, ...}'
# _cat/shards/hotel?v 实测输出：
hotel 0  p  STARTED  0  0b  127.0.0.1 node-1
hotel 0  r  UNASSIGNED
hotel 1  p  STARTED  ...
hotel 1  r  UNASSIGNED
hotel 2  p  STARTED
hotel 2  r  UNASSIGNED
# _cat/indices: health=yellow pri=3 rep=1
```

- **分片（shard）**：一个 index 拆成 3 份，**主分片数量创建后不能改**（要改只能 rebuild：新建索引 + reindex）
- **副本（replica）**：单节点时副本无处分配 → `UNASSIGNED`，集群健康 **yellow**（主分片都 STARTED 只是缺副本）。**单节点永远是 yellow，不要慌**；双节点才会 green。

---

## 4. 索引库操作（DSL 版）

| 操作 | 请求 | 备注 |
|---|---|---|
| 创建索引 | `PUT /hotel` + `settings` + `mappings` | 一次成型 |
| 查询所有 | `GET /_cat/indices?v` | 看 health / docs.count |
| 查询单个 | `GET /hotel` | settings + mappings |
| 查询 mapping | `GET /hotel/_mapping` | ★ 只看字段定义 |
| 存在性 | `HEAD /hotel` | **200=存在 / 404=不存在**（不返回 body） |
| 删除 | `DELETE /hotel` | 删索引 = 删掉里面所有文档+索引 |
| 改 mapping | `PUT /hotel/_mapping` | **只能"加字段"，不能改已有字段类型** |

### 🔴 改类型的实测报错（铁证）

```json
PUT /hotel/_mapping  {"properties":{"city":{"type":"text"}}}
→ 400 illegal_argument_exception:
  "mapper [city] cannot be changed from type [keyword] to [text]"
```
**已写入字段类型不可改、分词器不可改**。真改不了就 `_reindex` 到新索引再切别名（这正是别名存在的理由之一）。

---

## 5. 文档操作（DSL 版）——含版本号的真实行为

本机实测 doc3 的一生（`_version` 一路走）：

| 操作 | 请求 | `result` | `_version` |
|---|---|---|---|
| 新增 | `PUT /hotel/_doc/3` | created | 1 |
| 同 id 再 PUT（**全量覆盖**） | `PUT /hotel/_doc/3` | updated | 2 |
| 局部更新 | `POST /hotel/_update/3` `{"doc":{"price":350}}` | updated | 3 |
| **全量 PUT 且内容完全相同** | `PUT /hotel/_doc/3` | updated | **仍 3（noop，不产生新版本）** |
| 删除 | `DELETE /hotel/_doc/3` | deleted | 4 |
| 删后重建 | `PUT /hotel/_doc/3` | **created** | **5（不归零！）** |

#### 5 个必须记住的点

1. **PUT 同 id = 全量覆盖**：没传的字段会被**洗掉**。实测：局部更新后 `name` 仍保留，但全量 PUT 只传 `{id,name,price}` 后，`brand`、`city`、`score` 全都消失了。
   → 改单个字段**必须用 `_update`（局部）或 `POST`**，或把完整文档传齐。
2. **`_update` 是真正的局部更新**：`{"doc":{...}}` 只改指定字段，其余不动。
3. **version 不归零**：删了重建 → `created` 但 version 从 5 开始，**不是 1**。它是内部乐观锁的计数器（可配 `version_type`）。
4. **内容完全相同的 PUT 不涨 version**（noop）——所以「版本号=写入次数」这个直觉是错的。
5. **查询必须带 `refresh=true` 才能立刻查到**：

```bash
# 实测：不带 refresh 写入，立即 _search → hits=0；约 1 秒后才变 1
PUT /rt/_doc/1                      → 立刻查: 0
sleep 2                             → 再查: 1
```

ES 写入先进内存缓冲区 + translog，**默认 1 秒做一次 refresh** 才可被搜（这就是「近实时」）。测试/脚本里要立刻查就加 `?refresh=true` 或 `POST /hotel/_refresh`。**生产千万不要为了"立刻可见"每次写都 refresh** → 每秒生成很多小段（segment），性能雪崩。

### 5.1 批量操作 `_bulk`

一次请求里拼多行「操作行 + 数据行」：
```
POST /_bulk
{"index":{"_index":"hotel","_id":"1"}}
{"name":"..."}
{"delete":{"_index":"hotel","_id":"2"}}
```
⚠️ **不发 JSON 数组**，是**每行一个完整 JSON、行尾换行**（用 `\n` 分隔，JSON Lines 格式）。用 Java 写时要把换行拼对，漏了换行会整批报错。

### 5.2 条件删除 `_delete_by_query`

```bash
POST /hotel/_delete_by_query?refresh=true {"query":{"range":{"price":{"lt":400}}}}
# 实测返回 {"deleted":1,...}
```

---

## 6. DSL 查询（与倒排索引直接挂钩）

| 查询 | 用途 | 是否分词 | 实测 |
|---|---|---|---|
| `match` | 全文检索 | ✅ 先分文本再查 | `match name="外滩"` → 命中 1 篇 ✅ |
| `term` | 精确匹配 | ❌ 整串当 term 查 | `term city="上海"` → 命中 ✅ |
| `range` | 范围 | — | `price 400~2000` → 命中 2 篇（排序正常） |
| `match_all` | 全部 | — | — |
| `term` 查 text 整串 | **查不到** | — | `term name="上海浦东新区外滩华尔道夫酒店"` → **0** |
| `match` 查多词默认 OR | 命中任一即中 | ✅ | `match name="外滩华尔道夫"` → 命中 1 |

### 🔴 text vs keyword：同一段文本，分词结果天壤之别（实测）

```
文本「测试刷新」：
  text 字段（ik）    分词 → ['测试','刷新']
  keyword 字段       分词 → ['测试刷新'] （整串一个 term）
term keyword="测试刷新"  → 命中 1
term text   ="测试刷新"  → 命中 0   ← keyword 用 term 查中，text 用 term 查不中
term text   ="测试"      → 命中 1   ← text 要用「词」去 term 查
```

**一句话：`keyword` 不分词（适合精确过滤：品牌/城市/状态），`text` 分词（适合全文搜索：标题/描述）。**

### 6.1 `copy_to`：一个字段搜多个字段（本机实测）

```json
"name":    {"type":"text", "copy_to":"all"},
"brand":   {"type":"keyword","copy_to":"all"},
"all":     {"type":"text", "analyzer":"ik_max_word"}
```
→ `match all="上海 希尔顿"` 能同时命中「上海」（来自 name/address/city）和「希尔顿」（来自 brand）。**不用自己写 multi_match**，但代价是 allo 字段索引变大。

---

## 7. Java RestClient 实战（本机 7 个测试全绿）

### 7.1 依赖：只用低层 `elasticsearch-rest-client`（8.9.2）

```xml
<dependency>
  <groupId>org.elasticsearch.client</groupId>
  <artifactId>elasticsearch-rest-client</artifactId>
  <version>8.9.2</version>       <!-- 必须和 ES server 同版本 -->
</dependency>
<dependency>
  <groupId>com.fasterxml.jackson.core</groupId>
  <artifactId>jackson-databind</artifactId>
  <version>2.15.2</version>      <!-- 解析响应 JSON -->
</dependency>
```
⚠️ **`RestHighLevelClient` 在 8.x 已废弃**（官方迁移到 `ElasticsearchClient`，即新的 `co.elastic.clients`）。课程若用旧版 HLRC，和 8.x 服务端配不上——所以本实验统一用低层 `RestClient` 直接发 JSON，透明、版本无关。

### 7.2 创建客户端 + 请求模板

```java
RestClient client = RestClient.builder(new HttpHost("127.0.0.1", 9200, "http")).build();

Request request = new Request("PUT", "/hotel_java/_doc/1?refresh=true");
request.setJsonEntity(jsonString);
Response response = client.performRequest(request);
String body = EntityUtils.toString(response.getEntity());   // 拿到原始 JSON
```

其余全部交给 Jackson 解析：`MAPPER.readTree(body)` → `JsonNode`。

### 7.3 索引库操作

```java
// 创建
PUT /hotel_java   {"settings":{...},"mappings":{...}}
// 判断存在：HEAD 请求只看状态码，不看 body
Response head = client.performRequest(new Request("HEAD", "/hotel_java"));
head.getStatusLine().getStatusCode();   // 200 存在 / 404 不存在
```

### 7.4 文档 CRUD（实测输出）

| 步骤 | 请求 | 输出 |
|---|---|---|
| 新增 | `PUT /hotel_java/_doc/1?refresh=true` | `created version=1` |
| 同 id 覆盖 | 同上 | `updated version=2` |
| 局部更新 | `POST /hotel_java/_update/3` `{"doc":{"price":350}}` | price=350，**其余字段保留** |
| 全量更新 | `PUT /hotel_java/_doc/3`（只传3字段） | **brand/city 被洗掉**，version=3 |
| 删除 | `DELETE /hotel_java/_doc/3` | `deleted version=4` |
| 删后重建 | `PUT /hotel_java/_doc/3` | `created version=5`（不归零） |

### 🔴 7.5 一个反直觉的坑：GET 不存在的文档会抛异常

```java
// curl 行为：200 + {"found":false}
// Java 低层 client 行为：
ResponseException e = assertThrows(ResponseException.class,
        () -> send("GET", "/hotel_java/_doc/3", null));
e.getResponse().getStatusLine().getStatusCode();  // 404
```
**低层 `RestClient` 把 HTTP 4xx 直接当异常抛出**（`ResponseException`）。所以：
- 查不存在的文档要自己 catch
- 同理会把 400（如 mapping 冲突）也抛出来——**这是好事**，比静默吞掉强
- 判断存在性**优先用 HEAD 返回码**，或 catch 404

### 7.6 搜索（Java 侧）

```java
POST /hotel_java/_search
{"query":{"match":{"name":"外滩"}}}                       // → 1 条
{"query":{"term":{"city":"上海"}}}                        // → 2 条
{"query":{"term":{"name":"上海浦东新区外滩华尔道夫酒店"}}}   // → 0 条（text 不用整串）
{"query":{"range":{"price":{"gte":400,"lte":2000}}},"sort":[{"price":"asc"}]}  // → 2 条
{"query":{"match":{"all":"上海 希尔顿"}}}                  // → 2 条（copy_to 生效）
```

### 7.7 别名 + 条件删除

```java
POST /_aliases  {"actions":[{"add":{"index":"hotel_java","alias":"hotel_java_alias"}}]}
POST /hotel_java_alias/_search  → 命中 3（别名=索引的别名，读写都能走）
POST /hotel_java/_delete_by_query?refresh=true  {"query":{"range":{"price":{"lt":400}}}}  → deleted=1
```
别名的真正价值：**索引重建/切换时业务代码不用改**（旧索引构建完 → 把别名从旧切到新 → 删旧）。

---

## 8. 踩坑速查（本日实测）

| # | 坑 | 现象 | 解法 |
|---|---|---|---|
| 1 | 默认 standard 分词器切中文 | `中华人民共和国`→ 7 个单字 | 装 IK，text 字段配 `ik_max_word`/`ik_smart` |
| 2 | IK 切出怪词 | `区外`、`华/尔/道夫` | 维护扩展词库 + `ext_dict`，重启 ES |
| 3 | 改已有字段类型 | `mapper [city] cannot be changed` | 新建索引 + reindex + 切别名 |
| 4 | 全量 PUT 洗掉字段 | brand/city 消失 | 改字段用 `_update` 局部更新 |
| 5 | 写完立刻查 0 条 | 近实时，默认 1s refresh | 查询加 `?refresh=true`，或 `_refresh` |
| 6 | 以为 version 删了重来 | 删后重建 version=5 | version 只增不减 |
| 7 | 内容一样还涨 version | 实际上**不涨**（noop） | 别拿 version 当"写入次数" |
| 8 | Java client GET 不存在文档 | 抛 `ResponseException` 404 | catch，或用 HEAD 判断存在 |
| 9 | 单节点 yellow | 副本 `UNASSIGNED` | 正常，单节点永远 yellow |
| 10 | 索引分片数 | 创建后不可改 | 一开始就规划好（默认 1，别乱给大值） |
| 11 | 堆内存过大起不来 | 本机 1.8G 内存，默认堆 4G 会 OOM/起不来 | `config/jvm.options.d/heap.options` 写 `-Xms512m -Xmx512m` |
| 12 | 磁盘水位 90% | `high disk watermark exceeded` | 单节点实验环境调低阈值，或清盘 |

---

## 9. 环境备忘（本机）

```
ES 8.9.2   ：~/es_lab/elasticsearch-8.9.2   （用户级 tar 包，非系统服务）
        启动：cd ~/es_lab/elasticsearch-8.9.2 && ./bin/elasticsearch
        端口：9200（HTTP） / 9300（transport）
        配置：config/elasticsearch.yml → single-node / 127.0.0.1 / xpack.security.enabled: false
        堆   ：config/jvm.options.d/heap.options → -Xms512m -Xmx512m
IK 8.9.2   ：~/es_lab/elasticsearch-8.9.2/plugins/ik  （版本必须和 ES 完全一致）
包源       ：华为云镜像 https://mirrors.huaweicloud.com/elasticsearch/8.9.2/elasticsearch-8.9.2-linux-x86_64.tar.gz
IK 包      ：https://get.infini.cloud/elasticsearch/analysis-ik/8.9.2
Java 工程  ：~/es_lab/java-client  （mvn test → 7 passed）
```

**安装踩坑**：
- ⚠️ `curl` 直接 `-o` 中途断线会留下**残缺文件**（下载完必须 `unzip -t` / `tar -tzf` 验一遍再装，否则报错一堆找不到类）
- ⚠️ 解压时目录搞错：`unzip ik.zip -d plugins/ik` 在**相对路径下没 `cd`** 会解到上层目录 → `plugin loaded [analysis-ik]` 才会出现在日志里，**检查 `_cat/plugins` 有输出才算装好**
- ⚠️ ES 内存不够会启动很慢（本机 1.8G 内存、512m 堆，启动约 1-2 分钟）；`logs/start.log` 里有 `loaded plugin [analysis-ik]` 和 `java.net` 才算正常

---

## 10. 一句话总结

- **倒排索引 = 词 → 文档 id 列表**，所以能搜词；所以写入必须分词建索引；所以 `analyzer` 是 ES 的灵魂
- **`text` 分词给全文搜索，`keyword` 不分词给精确过滤**，`term` 只查 keyword（或 text 切出来的单个词）
- **索引库 = 表、文档 = 行、mapping = schema 且类型不可改、分片数不可改**
- **PUT 全量覆盖 / `_update` 局部更新**；写完要 `refresh` 才搜得到（近实时）
- **Java 侧用低层 `RestClient`（8.x 已弃用 HighLevelClient）直接发 JSON**，要注意 4xx 会抛 `ResponseException`
- **别名**是零停机重建索引的关键
