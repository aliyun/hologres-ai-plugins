## 14. Query DSL 端到端转换示例

**ES Query DSL**

```json
{
  "_source": [
    "id",
    "title",
    "status"
  ],
  "size": 20,
  "query": {
    "bool": {
      "must": [
        {
          "multi_match": {
            "query": "实时数仓 全文检索",
            "fields": [
              "title^3",
              "body"
            ],
            "type": "best_fields",
            "tie_breaker": 0.1
          }
        }
      ],
      "filter": [
        {
          "term": {
            "status": "published"
          }
        },
        {
          "range": {
            "created_at": {
              "gte": "now-30d"
            }
          }
        }
      ],
      "must_not": [
        {
          "match": {
            "body": "deprecated"
          }
        }
      ]
    }
  },
  "sort": [
    "_score"
  ]
}
```

本例使用 2.6 的 `documents` 表，假设 `id` 唯一、`status` 保存源 keyword 的可检索整值，且 `title`、`body` 的全文索引与源字段的 analyzer 兼容。请求时间取 2026-02-01 00:00:00 UTC，故 `now-30d` 为 2026-01-02 00:00:00 UTC。

**Hologres SQL**

```sql
WITH hits AS (
  SELECT id, title, status, 3.0 * TEXT_SEARCH(title, '实时数仓 全文检索') AS field_score
  FROM documents
  WHERE status = 'published'
    AND created_at >= '2026-01-02T00:00:00Z'::TIMESTAMPTZ
    AND TEXT_SEARCH(body, 'deprecated') <= 0
    AND TEXT_SEARCH(title, '实时数仓 全文检索') > 0
  UNION ALL
  SELECT id, title, status, TEXT_SEARCH(body, '实时数仓 全文检索')
  FROM documents
  WHERE status = 'published'
    AND created_at >= '2026-01-02T00:00:00Z'::TIMESTAMPTZ
    AND TEXT_SEARCH(body, 'deprecated') <= 0
    AND TEXT_SEARCH(body, '实时数仓 全文检索') > 0
)
SELECT id, title, status, MAX(field_score) + 0.1 * (SUM(field_score) - MAX(field_score)) AS score
FROM hits GROUP BY id, title, status
ORDER BY score DESC, id
LIMIT 20;
```

生产调用时，按本次请求时间解析 ES date math，并将查询文本、过滤值和解析后的绝对时间作为绑定参数传入。

**整条请求为 `approximate`。** 验收时分两步核对：

- **命中集合。** 构造标题命中、`body` 缺失且满足状态和时间条件的文档。ES 保留该文档，SQL 的正文排除谓词在得分为 NULL 时会将其滤掉。这里按 6.3 保留直接全文谓词，以便下推到 Scan。
- **前 20 条。** 在相同数据和请求时间上对照两侧前 20 个文档 ID 及顺序。BM25 统计差异可能改变入选文档，SQL 增加的 `id` 排序键也会影响同分文档的先后。排序验收见第 11 节。

## 15. 验证与排障

### 15.1 检查 Mapping 与 DDL

在导入全量数据前，至少验证：

- 每个要迁移的 `mappings.properties` 字段都有目标列或明确的派生/JSONB 承载方式；
- 没有默认生成 `_source` / `raw_source` 冗余列；
- `text,index:false` 列不存在 `FULLTEXT` 索引；
- 每个 analyzed text 列的 tokenizer、analyzer 参数和 `index_options` 符合 Mapping 与查询需求；
- nested JSONB 列已设置 `enable_columnar_type=on`；
- 对 `VARCHAR(n)` 执行边界值和超长值写入测试，确认行为符合业务契约；
- 写入程序实际生成了 multi-fields 副本、`copy_to` 列或 nested 展平文本等派生数据。

使用 `pg_attribute.attoptions` 核对列选项，使用 `pg_indexes.indexdef` 核对索引列、路径与分词配置。

### 15.2 检查分词

对照同一文本在 ES `_analyze` 和 Hologres `TOKENIZE` 中的词项，索引期和查询期各用实际配置测一次。下例检查 Hologres 的 IK 分词，`$1` 是待分词文本，`$2` 是该阶段的完整 analyzer JSON。检查其他 tokenizer 时，同时替换 `'ik'` 和 JSON 配置。

**Hologres SQL**

```sql
SELECT TOKENIZE($1, 'ik', $2);
```

样本应覆盖业务依赖的中文词边界、英文大小写、停用词、词干、标点、URL、邮箱、数字、空字符串和超长 token。例如用 2.9.2 的 `Abc123Def` 检查两端 `simple` 配置在数字处的切分。涉及短语距离时，再用位置有差异的文档实际检索。

### 15.3 检查索引进度

批量导入或重建索引后，可用 `SELECT * FROM hg_show_build_index_progress('schema.table')` 确认目标表的索引构建进度。

### 15.4 核对完整执行计划

对最终业务 SQL（含外层过滤、聚合、窗口和排序）执行 `EXPLAIN (ANALYZE, VERBOSE, COSTS OFF)`。按完整计划分别记录以下结果。

| 检查项 | 如何判读 |
| --- | --- |
| 执行引擎 | 任一节点出现 `ExecuteExternalSQL on PQE` 就记录为含 PQE，结合 `PQE Reason` 定位表达式。分布式 QE 计划没有 PQE 节点时记录 HQE；常量折叠和目录诊断可由 FE 执行。缺少判定证据时保留原计划待查。 |
| 全文过滤 | 按当前 Scan 分支判断。若该分支只需返回全文命中的行（如 6.2 中 `UNION ALL` 的正文分支），检查该谓词是否下推为 `Fulltext Filter`。若在同一次扫描中计票，且其他 `should` 子句也能凑够票数，正文未命中的行仍须保留并参与计票。分区过滤单独核对。 |
| 评分 | `TEXT_SEARCH` 只在 `SELECT` 中给可选子句计分时，检查分数投影。用一条满足必选条件却未命中可选子句的文档，确认该行仍返回、该子句贡献 0 分（见 6.2）。重排时再核对评分与候选截断的先后及基表扫描次数。 |
| 执行代价 | 记录 Gather、扫描与中间行数。单阶段聚合也能走 HQE，范围 JOIN 也能走 HQE 但可能放大行数。 |


### 15.5 按请求选择验收用例

使用同一批数据和相同的请求时间对照 ES 与 Hologres。过滤核对文档 ID，排序核对 Top-K 的成员与顺序，聚合按桶键核对计数与指标值。比较两份 SQL 的无序结果（包括重复行数）时，可按 10.9 使用双向 `EXCEPT ALL`。执行计划单独按 15.4 检查。

| 请求涉及的能力 | 验收用例 |
| --- | --- |
| Mapping/DDL | 字段覆盖、无冗余 `_source`、类型边界、`index:false`、JSONB 列存化、派生列写入 |
| `ignore_above` | 等于/小于/大于阈值、Unicode、超长写入、term/exists 差异 |
| object/nested | 测试单对象、单元素和多元素数组。例如两个元素分别为 `{"name":"size","value":"small"}` 和 `{"name":"color","value":"large"}`，查询“同一元素的 name 为 size 且 value 为 large”应返回 0 个匹配元素。模型选择见 2.4 |
| analyzer | 中英文、大小写、停用词、stem、标点、空值 |
| match | OR、AND、重复词、全部词被 filter 移除 |
| phrase | slop=0、slop>0、词序、同位置多 token |
| bool | 对 6.2 的已发布文档示例，令 ID 1 标题为 `hologres`、ID 2 为 `storage`，两者均已发布。门槛为 0 或省略时应依次返回 1、2，且 2 得 0 分；门槛为 1 时只返回 1。去掉 `filter` 且省略门槛时也只返回 1。只有 `must_not` 时另按 6.3 核对 NULL 行 |
| 单值布尔字段 | 输入 true、false、NULL 各一行。10.3 的 true/false 两个过滤桶应各计 1；排除 true 的请求应保留 false 和缺失行。按目标版本选择谓词 |
| term | 用 `machine learning` 作为单值输入。`term: machine` 在无 normalizer 的 `keyword` 上应不命中，在切出 `machine`、`learning` 的 `text` 上应命中；以整串做 `term` 查询时两者结果相反 |
| fuzzy | 0/1/2/AUTO、transposition、扩展上限 |
| prefix/wildcard | 前缀对应超过 50 个不同词项时的召回、`"..."*` 引号、字面星号、大小写与 recheck；regexp 用整值和只含匹配子串的值对照 |
| `keyword` 排序与分页 | 用 `A-2`、`a-1`、`a_2`、`é-1`、`中-1` 对照 ES 和 Hologres 的升降序。每页取两条，比较前两页的文档 ID 及顺序。目标排序规则未知且影响 Top-K 或分页时，预期排序判为 `conditional` 并说明核对方法，见第 9 节 |
| BM25 排序 | 覆盖多文件、多 shard 与同分文档。按第 11 节设置数据库级统计后，在新连接中用 `SHOW hg_text_search_bm25_statistics_level` 确认值为 `shard`，对照 ES 的 Top-K 文档和顺序 |
| query rescore | 比较候选窗口放大前后的 Top-K 与耗时，核对最终返回条数、二阶段未命中、窗口外尾部和分页；检查谓词下推与评分位置 |
| freshness | 实时写入刷新窗口、批量导入和 Compaction |
| 聚合分桶 | 负数和 offset、过滤起点与桶边界不对齐、区间重叠和间隙、时区与缺失时间；对有空小时的移动平均分别核对返回桶和参与窗口的值 |
| 聚合口径 | nested `doc_count` 与子文档数、JSON `null` 与 SQL NULL、`SUM` 空集合、NULL 分组、`terms` top-N 精确性 |
| 分位数 | 仅输入金额 `10.00` 和 `20.00` 时，精确连续 P50 应为 15，精确离散 P50 应为 10；要求保留原始金额时同时核对结果类型与精度。ES 近似 P50 按约定口径单独验收，见 10.8 |
