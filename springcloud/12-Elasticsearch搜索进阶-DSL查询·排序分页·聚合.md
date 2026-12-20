# 12 - Elasticsearch 搜索进阶 · DSL 查询 · 排序分页 · 聚合

> 📚 黑马程序员 2026 微服务技术栈（BV1S142197x7）ES 模块 · 第二篇
> 环境：本机真跑 ES 8.9.2 + IK（`~/es_lab`，9200）+ 低层 RestClient（`~/es_lab/java-client`）
> 前一篇：`11-Elasticsearch基础-倒排索引与索引库操作.md`（倒排索引 · IK 分词 · 索引库/文档 CRUD）

---

## 0. 一句话定位

基础篇解决的是「**能不能搜到**」（分词 + term/match）；
这一篇解决的是「**搜出来的结果对不对、排得顺不顺、能不能拿来算账**」：

| 能力 | 解决的问题 | DSL 关键字 |
|------|-----------|-----------|
| 复合查询 | 多条件组合、有没有、不含、范围 | `bool` |
| 排序 | 谁排前面 | `sort` |
| 分页 | 拿第几页 | `from` / `size` |
| 高亮 | 关键词标红 | `highlight` |
| 聚合 | 统计/分组（SQL 的 GROUP BY + COUNT） | `aggs` |

**一句话串起来：`bool` 算「选哪些」，`sort/from/size` 算「怎么摆」，`aggs` 算「有多少」。**

---

## 1. 查询分类总览

ES 查询 DSL 分两大类，这个划分是整个搜索的骨架：

```
query
├── 叶子查询（Leaf）—— 单条件
│   ├── 全文检索：match / multi_match / match_all
│   ├── 精确查询：term / terms / range / terms_set / ids
│   └── 地理、exists …
└── 复合查询（Compound）—— 把多个叶子拼起来
    ├── bool（最核心）
    ├── function_score（打分干预）
    └── constant_score / boosting
```

### 1.1 全文检索 vs 精确查询，本质差在「分不分词」

| | 会不会对查询词分词 | 命中条件 | 用在哪 |
|---|---|---|---|
| `match` | **会**（用字段的 search_analyzer） | 任一词命中即命中，且**算相关性打分** | 酒店名、地址、描述 |
| `term` | **不会**（整串当 token） | 必须**完全等于**倒排里的某个 term | 品牌、城市、星级（keyword 字段） |
| `range` | — | 数值/日期区间 | 价格、时间 |
| `exists` | — | 字段有值 | 「有图的价格区间」 |

🔴 **同一个坑再强调一次**：`term` 查 `text` 字段 = **必 0 命中**（因为 text 的倒排存的是切好的词，不是整句）。要整串匹配就必须 `keyword`。

### 1.2 本机实测（hotel 索引，2 条数据）

```json
GET /hotel/_search
{
  "query": { "match": { "name": "外滩华尔道夫" } }
}
```
→ `上海浦东新区外滩华尔道夫酒店` 命中，`_score` 高于普通命中（相关性打分生效）。

```json
GET /hotel/_search
{ "query": { "term": { "city": "北京" } } }
```
→ 只出北京那条。⚠️ 若写成 `term: { name: "外滩华尔道夫" }` → **0 条**（name 是 text，被 IK 切成 `外滩`/`华尔道夫`/`华尔`/`道夫` …… 整串根本不是 term，正是基础篇 `_termvectors` 里看到的怪词来源）。

---

## 2. `bool` 复合查询 —— 搜索的逻辑骨架

```json
GET /hotel/_search
{
  "query": {
    "bool": {
      "must":     [ { "match": { "name": "酒店" } } ],
      "should":   [ { "term": { "brand": "四季" } } ],
      "filter":   [
        { "range": { "price": { "gte": 1000, "lte": 2000 } } },
        { "term": { "city": "上海" } }
      ],
      "must_not": [ { "term": { "starName": "三星级" } } ],
      "minimum_should_match": 1
    }
  }
}
```

四条子句的语义记牢：

| 子句 | 语义 | 影响 `_score` 吗 | 能否缓存 |
|------|------|-----------------|---------|
| `must` | 必须满足，**参与打分** | ✅ 影响 | ❌ |
| `should` | 应满足，满足则加分 | ✅ 影响 | ❌ |
| `filter` | 必须满足，**不算分** | ❌ 不影响 | ✅ **可缓存**（bitset） |
| `must_not` | 必须不满足（filter 语义） | ❌ 不影响 | ✅ 可缓存 |

⭐ **最重要的实战规则**：**过滤条件（品牌/城市/价格区间）一律放 `filter` 不放 `must`**。
- 不影响相关性排序（硬条件不是「相关度」）
- 跳过打分 → 省算力
- **结果可被 ES 缓存**（filter cache），重复查询快很多

⚠️ 另一个坑：`should` 只要 `must`/`filter` 存在，**默认不强制**（满足加分，不满足也出结果）；想强制就写 `minimum_should_match: 1`。

---

## 3. 排序 `sort`

```json
GET /hotel/_search
{
  "query": { "match": { "name": "酒店" } },
  "sort": [
    { "score": { "order": "desc" } },
    { "price": { "order": "asc" } }
  ]
}
```
- 多个 sort 字段 = **第一排序键相同再比第二个**（和 SQL ORDER BY 一致）
- 🔴 **用了 `sort` 之后 `_score` 就是 `null`**（因为不再按相关性排）。想保留 score 就写 `"_score": { "order": "desc" }` 显式加回排序列表里。
  ★本机实测：`match:酒店` + `sort:[{price:asc}]` → 返回 `"max_score":null`，每条 `_score:null`、`sort:[1500]` / `[2000]`。
- 排序字段最好用 `keyword` / 数值 / 日期；**`text` 字段排序是按分词后的 term 字典序**（基本无意义），要排就给它配 `"fielddata": true` 或额外搞一个 keyword 子字段。
- 小坑：`sort` 排序结果默认不擅长深分页（见下一节）。

---

## 4. 分页 `from` / `size`

```json
{ "from": 0, "size": 10 }
```
`from = (页码-1) * size`。返回里的 `hits.total.value` 才是**总数**（翻页 UI 要用的）。

### 4.1 深分页问题（ES 的真实限制）

默认 `index.max_result_window = 10000` —— `from + size > 10000` 直接报错：

```
Result window is too large, from + size must be less than or equal to: [10000]
```

★本机实测铁证（`from:10000, size:10`）：
```
Result window is too large, from + size must be less than or equal to: [10000] but was [10010].
```
注意报错里是 **10010** —— 说明判定的是 `from+size` 之和，不是 from；翻第 1000 页（from=9990,size=10）刚好过，第 1001 页就炸。

原因：**`from+size` 分页是「每个分片都取 from+size 条，协调节点汇总再排序」**——翻到 1000 页，**每个分片都要先捞出 10000 条**，内存炸。

三种解法，按场景选：

| 方案 | 用法 | 适用 |
|------|------|------|
| 提高 limit | `settings.index.max_result_window: 50000` | 临时凑合，**不解决内存本质问题** |
| `search_after` | 上一页最后一条的 sort 值当 `search_after` | **无限滚动/深翻页**，不能跳页 |
| `scroll` | 游标快照，滚动导出 | 导出全量数据（如同步到别处） |

`search_after` 要点：**必须配合 `sort` 使用**（无 sort 就没有游标），且 sort 要加唯一 tiebreaker（比如 `_id`）保证不重复不漏。

```json
{
  "size": 10,
  "sort": [ { "price": "asc" }, { "_id": "asc" } ],
  "search_after": [ 1500, "2" ]
}
```

---

## 5. 高亮 `highlight`

```json
GET /hotel/_search
{
  "query": { "match": { "name": "华尔道夫" } },
  "highlight": {
    "fields": { "name": {} },
    "pre_tags": ["<em>"],
    "post_tags": ["</em>"]
  }
}
```
- 结果另放在 `highlight` 字段（**原文 `_source` 不变**，前端拿 highlight 渲染）
- 默认 tags 是 `<em></em>`，前端可以自己换成 `<span class="hl">`
- ⚠️ 高亮基于「命中的 term」：**`term` 精确查询不会高亮**（没分词就没有词可标）；`match` 才可以
- ★本机实测：`match: name=华尔道夫` → `"highlight":{"name":["上海浦东新区外滩<em>华</em><em>尔</em><em>道夫</em>酒店"]}` —— **IK 把它切成 `华`/`尔`/`道夫` 三个 term，标签是碎的**，不是整词 `<em>华尔道夫</em>`；而 `term: city=北京` 的命中结果里**根本没有 `highlight` 字段**（term 不亮，实测确认）
- 想高亮哪个字段，可以在 `highlight.fields` 里单独配 `require_field_match: false` 来跟随 query
- 高亮字段类型必须 `text`（keyword 也能亮，但只能整串）

---

## 6. 聚合 `aggs` —— ES 的 GROUP BY

**聚合 = 桶（bucket） + 度量（metric）**：

- **桶聚合**：按条件分组（GROUP BY）→ `terms` / `range` / `date_histogram` / `histogram` / `nested`...
- **度量聚合**：组内算数（COUNT/AVG/MAX/SUM/STATS）→ `avg` / `sum` / `max` / `min` / `stats` / `cardinality`(去重计数 ≈ COUNT DISTINCT)

```json
GET /hotel/_search
{
  "size": 0,
  "aggs": {
    "by_brand": {
      "terms": { "field": "brand", "size": 10 },
      "aggs": {
        "avg_price": { "avg": { "field": "price" } },
        "max_price": { "max": { "field": "price" } }
      }
    }
  }
}
```

三件必知的事：

1. **`"size": 0` 必须写** ——不写的话每条命中文档还会白拿一遍 `_source`，聚合只需要统计值。这是聚合查询的标准写法。
2. **terms 聚合只能对 `keyword` / 数值 / 日期字段做**。对 `text` 字段做会报：
   ```
   Text fields are not optimised for operations that require per-document field data like aggregations and sorting
   ```
   （要聚合就把它 mapping 成 keyword，或加 `fielddata:true`——后者吃内存，**不推荐**）
   ★本机实测（`terms: {field: name}`）报 400：`Fielddata is disabled on [name] in [hotel]. Text fields are not optimised for operations that require per-document field data like aggregations and sorting... Please use a keyword field instead. Alternatively, set fielddata=true on [name] in order to load field data by uninverting the inverted index. Note that this can use significant memory.`
   🔑 关键词 **uninverting the inverted index** —— `fielddata` 是「把倒排倒着重建一张正排」换来的，所以才吃内存且不建议。
3. **aggs 是嵌套的**：`terms` 里套 `aggs` = 分组后再分组 / 组内算指标，就是「GROUP BY 品牌 → 每组算平均价」。

### 6.1 常用聚合速查

| 需求 | 聚合类型 |
|------|---------|
| 按品牌分组统计数量 | `terms: { field: "brand" }` |
| 价格按区间分组 | `range: { field: "price", ranges: [ {to:500}, {from:500,to:1000}, {from:1000} ] }` |
| 按时间分组 | `date_histogram: { field: "@timestamp", calendar_interval: "day" }` |
| 平均/最大/总和 | `avg` / `max` / `sum` |
| 一次拿全（min/max/avg/sum/count） | `stats` |
| 去重计数 | `cardinality` |

### 6.2 本机实测结果（hotel 索引 2 条）

```json
{
  "size": 0,
  "aggs": { "by_city": { "terms": { "field": "city" }, "aggs": { "avg_price": { "avg": { "field": "price" } } } } }
}
```
→ `buckets`: `北京 (doc_count:1, avg_price:2000)`、`上海 (doc_count:1, avg_price:1500)`。
**`terms` 默认按 `doc_count` 降序**返回，可以 `"order": { "_key": "asc" }` 改按 key 排。

### 6.3 聚合与查询的关系

聚合**只看 `query` 命中的文档**——所以「先查再聚合」是天然支持的：

```json
{
  "query": { "range": { "price": { "gte": 1000 } } },
  "size": 0,
  "aggs": { "by_brand": { "terms": { "field": "brand" } } }
}
```
= 「1000 元以上的酒店按品牌分布」。（这就等价于 `SELECT brand, COUNT(*) ... WHERE price>=1000 GROUP BY brand`）

---

## 7. Java 侧（低层 RestClient 发 JSON）

基础篇已经搭好 `RestClient` + `send(method, endpoint, json)` 的模板，进阶查询就是**换个 JSON 字符串**，所以这一节只列要点：

- 在路径上带查询：`/" + INDEX + "/_search"`
- `Request.setJsonEntity(jsonString)` 传 DSL（用 Java 15+ 的 `"""` 文本块写最舒服）
- 聚合查询的 `size: 0` 别忘了
- ⚠️ 如果 DSL 写错（比如对 text 字段聚合），低层 client 会抛 **`ResponseException`（400）**——和基础篇 GET 不存在文档的 404 同一个坑：**要 try-catch 拿到 response body 才能看清报错原因**，光看异常类型只能知道「400」
- 高亮结果的 JSON 结构：
  ```java
  for (JsonNode hit : root.at("/hits/hits")) {
      String source = hit.at("_source").toString();
      JsonNode hl = hit.get("highlight");          // 可能为 null（term 查询不亮）
      if (hl != null) {
          hl.at("/name/0").asText();               // 高亮后的字符串（带 <em>）
      }
  }
  ```

---

## 8. 踩坑速查（本篇）

1. 🔴 **`sort` 之后 `_score` 为 null** —— 不显式把 `_score` 加进 sort 列表就没有相关性分了。
2. 🔴 **`text` 字段聚合/排序会报 `field data` 错** —— 只有 keyword/数值/日期能聚合；`fielddata:true` 能救但吃内存。
3. 🔴 **`from + size > 10000` 直接报错**（`index.max_result_window`）—— 这才是深分页的真实门槛，别以为 Elasticsearch 能随便翻。
4. **`should` 默认不强制** —— 有 `must`/`filter` 时 should 只是加分项，要强制加 `minimum_should_match: 1`。
5. **过滤条件放 `filter` 不放 `must`** —— 不影响打分 + 能走缓存，这是性能与排序的双重要求。
6. **聚合一定加 `"size": 0`** —— 否则白拿一遍文档。
7. **`term` 查询不高亮**（没有分词就没有可标红的 term）。
8. **`terms` 聚合默认按 doc_count 降序**，要按 key 排得显式 `"order": {"_key":"asc"}`。
9. **`search_after` 必须配 `sort`，且 sort 要有唯一 tiebreaker**（`_id`），否则翻页会重复/漏。
10. **低层 RestClient 的 400/404 都是抛 `ResponseException`** —— 必须 catch 并读 body 才能看到 ES 的具体报错。

---

## 9. 与前一篇 + 后面内容的连接

- 第 11 篇讲「**索引层**（倒排/分词/mapping）」—— 决定了能不能搜到；
  本篇讲「**查询层**（bool/sort/page/aggs）」—— 决定了搜得准不准、排得对不对。
- 这两个层合起来 = 项目里「**酒店搜索**」的全部：用户输关键词 → `bool+match` 搜名过滤城市 → `sort` 按价格/分数 → `from/size` 翻页 → `highlight` 标红 → 右侧筛选项 `aggs` 出「品牌分布/城市分布」。
- 下一步就是把这套 DSL 接到项目里（**搜索服务 + 数据同步**：数据库酒店数据同步进 ES 是主流收尾场景）。聚合还会在「**数据统计/仪表盘**」里反复出现。
- 底层心法：**`bool` 之于 ES ≈ `Wrapper` 之于 MyBatis-Plus —— 都是「把多个条件拼成一个可组合的查询树」**；`aggs` 之于 ES ≈ `GROUP BY` 之于 SQL 且是**可嵌套的**。

---

## 补充：JavaRestClient 查询 + 聚合（P135–P141）与 ES 模块收尾

> 前文 P129–P134 讲的是 **DSL 层**（可直接在 Kibana/curl 打），这一段讲 **Java 层怎么把这些 DSL 拼出来**。
> 结论先给：**Java 客户端没有"另一种查询"，只是把 JSON 换成了代码**——结构一一对应。

### 1. 快速入门骨架（P135）

```
1. 构建 SearchRequest（指定索引）
2. 构建请求体 SearchSourceBuilder：query / from+size / sort / highlight / aggs
3. 塞进 request.source(...) → client.search(request, RequestOptions.DEFAULT)
4. 解析 SearchResponse：hits.total / hits.hits / aggregation / suggest
```

⚠️ 与 `match` 单条文档不同，**搜索结果不会自动抛异常**：查询失败要看 `response` 和 status。

### 2. 构建查询条件（P136）

| DSL | Java |
|-----|------|
| `{"query":{"match_all":{}}}` | `new MatchAllQueryBuilder()` |
| `match` | `new MatchQueryBuilder("name","酒店")` |
| `term` | `new TermQueryBuilder("city","北京")` |
| `range` | `RangeQueryBuilder.range("price").gte(1000).lte(3000)` |
| `bool.must` | `new BoolQueryBuilder().must(...)` |
| `bool.filter` | `.filter(...)`（**同样要不计分就放 filter**） |

**代码里最要命的不是语法，是「语法写错不报错」**——`QueryBuilders.matchQuery("namexx", ...)`

### 3. 排序分页 + 高亮（P137–P138）

- 排序：`source.sort("price", SortOrder.ASC)`；要保住相关性分必须显式加 `SortBuilders.scoreSort()`
- 分页：`source.from(0).size(10)`；⚠️ **`from+size` 一旦 >10000 直接 400**，服务层要在 `size` 上做校验
- 高亮：`HighlightBuilder().field("name").preTags("<em>").postTags("</em>")`
  - Java 侧拿结果：`hit.getHighlightFields().get("name").fragments()[0].string()`
  - ⚠️ 只有 `match` 这类会分词的查询才有高亮片段；`term` 查出来是空的

### 4. 聚合 Java 实现（P139–P141）

```
// 按城市分桶 + 求平均价
TermsAggregationBuilder byCity = AggregationBuilders.terms("by_city").field("city.keyword").size(10)
        .subAggregation(AggregationBuilders.avg("avg_price").field("price"));
source.aggregation(byCity);
source.size(0);            // ★ 聚合照抄 DSL 那条：size 0 只要统计不要文档

// 读结果
Terms byCityAgg = response.getAggregations().get("by_city");
for (Terms.Bucket b : byCityAgg.getBuckets()) {
    Avg avg = b.getAggregations().get("avg_price");
    // b.getKeyAsString() / b.getDocCount() / avg.getValue()
}
```

要点：
- 聚合**只算 query 命中的那部分**（先查再 GROUP BY）→ 过滤条件写进 `query` 也就是会影响聚合结果，这是特性不是 bug
- Java 侧一遇 text 字段聚合一样炸 `Fielddata is disabled`，要改用 `field.keyword`
- 聚合结果取出来要**按名字取**（`get("by_city")`），名字写错是 `null` + NPE（DSL 里名字写错则不会报错，只是拿不到）

### 5. ES 模块（P114–P141，共 28 集）收尾

| 阶段 | 集数 | 笔记 |
|------|------|------|
| ES 基础：安装 / 倒排索引 / IK / Mapping / 文档 CRUD / JavaRestClient | P114–P128 | 11 |
| DSL 查询 / 排序分页 / 高亮 / 聚合 + Java 客户端实现 | P129–P141 | 12（含本节补 P135–P141） |

⚠️ **本课程 ES 章节到 P141 结束，P142 直接进入 Redis 面试篇**——没有「数据同步 MySQL→ES」「酒店搜索实战」这两章（那是黑马另一门 ES 实战项目的内容，不在 BV1S142197x7 里）。

### 6. 踩坑速查（本节新增）

1. Java 查询「结果不对」先打印 `request.source().toString()` 看真正发出的 DSL——**90% 是拼错字段名/少了 filter**
2. `getBuckets()` 返回空 = 该字段是 text 或映射错了（不是聚合写错）
3. 高亮结果不在 `_source` 里，要单独从 `getHighlightFields()` 取
4. `SearchResponse` 的 `hits.total.value` 默认只给到 10000（`track_total_hits` 未开），统计总数要 `trackTotalHits(true)`
5. 分页深了性能差，生产优先 `search_after`
