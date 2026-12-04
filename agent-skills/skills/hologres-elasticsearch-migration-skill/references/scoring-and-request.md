## 7. Multi-match and multi-field scoring

Hologres 当前没有接受列数组的单个 `TEXT_SEARCH`，也不支持多列 `FULLTEXT` 索引。每个字段必须独立搜索。

### 7.1 best_fields / dis_max

**ES Query DSL**

```json
{
  "multi_match": {
    "query": "hologres full text",
    "fields": [
      "title^3",
      "body"
    ],
    "type": "best_fields",
    "tie_breaker": 0.1
  }
}
```

**Hologres SQL**

```sql
WITH hits AS (
  SELECT id, 3.0 * TEXT_SEARCH(title, 'hologres full text') AS field_score
  FROM documents
  WHERE TEXT_SEARCH(title, 'hologres full text') > 0
  UNION ALL
  SELECT id, TEXT_SEARCH(body, 'hologres full text')
  FROM documents WHERE TEXT_SEARCH(body, 'hologres full text') > 0
)
SELECT id, MAX(field_score) + 0.1 * (SUM(field_score) - MAX(field_score)) AS score
FROM hits GROUP BY id
ORDER BY score DESC, id
LIMIT 10;
```

每个字段分支都能单独检查 Scan 的全文过滤，代价是增加扫描和按主键聚合。`tie_breaker=0` 时直接取各命中字段的最高分。

### 7.2 most_fields

本例搜索标题和正文。任一字段命中即可返回该文档；标题得分乘以 3，正文得分按原值计入。两个字段都命中时，两项得分相加。

**ES Query DSL**

```json
{
  "multi_match": {
    "query": "hologres full text",
    "fields": [
      "title^3",
      "body"
    ],
    "type": "most_fields"
  }
}
```

**Hologres SQL**

```sql
WITH hits AS (
  SELECT id, 3.0 * TEXT_SEARCH(title, 'hologres full text') AS field_score
  FROM documents
  WHERE TEXT_SEARCH(title, 'hologres full text') > 0
  UNION ALL
  SELECT id, TEXT_SEARCH(body, 'hologres full text') AS field_score
  FROM documents
  WHERE TEXT_SEARCH(body, 'hologres full text') > 0
)
SELECT id, SUM(field_score) AS score
FROM hits
GROUP BY id
ORDER BY score DESC, id
LIMIT 10;
```

`UNION ALL` 保留每个命中字段的得分，按文档主键 `id` 求和后每份文档只返回一次。两端的 BM25 统计可能不同，分数和前 10 条的顺序需按第 11 节验收。

### 7.3 cross_fields

ES `cross_fields` 会把多个字段近似视为一个大字段处理词频和 operator。多个独立 `TEXT_SEARCH` 不能严格复现这一统计和分词语义。

**ES Query DSL**

```json
{
  "multi_match": {
    "query": "machine learning",
    "fields": [
      "title",
      "body"
    ],
    "type": "cross_fields",
    "operator": "and"
  }
}
```

当两个字段使用相同的 analyzer 且允许近似评分时，可在写入时将两个字段的非空文本用空格隔开，物化到 `search_all` 并建立相同 analyzer 的全文索引。这样即使 `machine` 在标题、`learning` 在正文，也能满足本例的 AND 条件。

**Hologres SQL**

```sql
SELECT id, TEXT_SEARCH(search_all, 'machine learning', operator => 'AND') AS score
FROM documents
WHERE TEXT_SEARCH(search_all, 'machine learning', operator => 'AND') > 0
ORDER BY score DESC, id LIMIT 10;
```

此写法用合并列计算 BM25。若必须复现 ES 按 analyzer 分组和跨字段混合词频的评分，应标记为 `unsupported`，不能把合并列的分数作为等价结果。

### 7.4 phrase / phrase_prefix / bool_prefix

以下三个请求都搜索 `title` 和 `body`，每个字段单独匹配，再按文档 ID 合并。假设字段采用兼容的分词器，查询分词后得到示例中的英文词项。

**phrase：在同一个字段内匹配完整短语。** 默认 `tie_breaker=0`，取命中字段的最高分。

**ES Query DSL**

```json
{
  "multi_match": {
    "query": "quick brown fox",
    "fields": [
      "title",
      "body"
    ],
    "type": "phrase"
  }
}
```

**Hologres SQL**

```sql
WITH hits AS (
  SELECT id, TEXT_SEARCH(title, 'quick brown fox', mode => 'phrase') AS field_score
  FROM documents WHERE TEXT_SEARCH(title, 'quick brown fox', mode => 'phrase') > 0
  UNION ALL
  SELECT id, TEXT_SEARCH(body, 'quick brown fox', mode => 'phrase') AS field_score
  FROM documents WHERE TEXT_SEARCH(body, 'quick brown fox', mode => 'phrase') > 0
)
SELECT id, MAX(field_score) AS score
FROM hits GROUP BY id
ORDER BY score DESC, id LIMIT 10;
```

**phrase_prefix：在同一字段内匹配短语，最后一个词项按前缀匹配。** V5.0 起可以使用双引号包住短语、星号放在引号外的语法。需要对齐前缀展开上限时，还应比较实际候选词项。

**ES Query DSL**

```json
{
  "multi_match": {
    "query": "quick brown f",
    "fields": [
      "title",
      "body"
    ],
    "type": "phrase_prefix"
  }
}
```

**Hologres SQL**

```sql
WITH hits AS (
  SELECT id, TEXT_SEARCH(title, '"quick brown f"*', mode => 'natural_language') AS field_score
  FROM documents WHERE TEXT_SEARCH(title, '"quick brown f"*', mode => 'natural_language') > 0
  UNION ALL
  SELECT id, TEXT_SEARCH(body, '"quick brown f"*', mode => 'natural_language') AS field_score
  FROM documents WHERE TEXT_SEARCH(body, '"quick brown f"*', mode => 'natural_language') > 0
)
SELECT id, MAX(field_score) AS score
FROM hits GROUP BY id
ORDER BY score DESC, id LIMIT 10;
```

**bool_prefix：本例指定 AND，要求同一字段包含 quick、brown 和以 f 开头的词项，不要求它们相邻。** Hologres 可用布尔查询串表达这个命中条件，再对多个字段的命中分数求和。前缀展开和 BM25 评分可能与 ES 不同，不能承诺排名一致。

**ES Query DSL**

```json
{
  "multi_match": {
    "query": "quick brown f",
    "fields": [
      "title",
      "body"
    ],
    "type": "bool_prefix",
    "operator": "and"
  }
}
```

**Hologres SQL**

```sql
WITH hits AS (
  SELECT id, TEXT_SEARCH(title, 'quick AND brown AND "f"*', mode => 'natural_language') AS field_score
  FROM documents WHERE TEXT_SEARCH(title, 'quick AND brown AND "f"*', mode => 'natural_language') > 0
  UNION ALL
  SELECT id, TEXT_SEARCH(body, 'quick AND brown AND "f"*', mode => 'natural_language') AS field_score
  FROM documents WHERE TEXT_SEARCH(body, 'quick AND brown AND "f"*', mode => 'natural_language') > 0
)
SELECT id, SUM(field_score) AS score
FROM hits GROUP BY id
ORDER BY score DESC, id LIMIT 10;
```

## 8. Compound scoring queries

### 8.1 Boost

ES clause 的 `boost` 只调整分数，不改变是否命中：

**ES Query DSL**

```json
{
  "match": {
    "title": {
      "query": "hologres",
      "boost": 2.5
    }
  }
}
```

**Hologres SQL**

```sql
2.5 * COALESCE(TEXT_SEARCH(title, 'hologres'), 0)
```

过滤谓词仍使用 `TEXT_SEARCH(title, 'hologres') > 0`。

### 8.2 Constant score

**ES Query DSL**

```json
{
  "constant_score": {
    "filter": {
      "term": {
        "status": "published"
      }
    },
    "boost": 5
  }
}
```

**Hologres SQL**

```sql
SELECT id, 5.0 AS score
FROM documents
WHERE status = 'published'
ORDER BY id
LIMIT 10;
```

本例是顶层查询，命中行统一返回 5 分。同分时按主键稳定排序。作为可选评分子句时，才按是否命中用 `CASE` 计算它的分数贡献。

### 8.3 Dis max

本例的 ES `dis_max` 在标题和正文中分别查 `hologres`。SQL 按文档合并两个 `match` 的命中分数，最高分全额计入，其余按 `tie_breaker=0.1` 计入。

**ES Query DSL**

```json
{
  "dis_max": {
    "queries": [
      {
        "match": {
          "title": "hologres"
        }
      },
      {
        "match": {
          "body": "hologres"
        }
      }
    ],
    "tie_breaker": 0.1
  }
}
```

**Hologres SQL**

```sql
WITH hits AS (
  SELECT id, TEXT_SEARCH(title, 'hologres') AS field_score
  FROM documents WHERE TEXT_SEARCH(title, 'hologres') > 0
  UNION ALL
  SELECT id, TEXT_SEARCH(body, 'hologres') AS field_score
  FROM documents WHERE TEXT_SEARCH(body, 'hologres') > 0
)
SELECT id, MAX(field_score) + 0.1 * (SUM(field_score) - MAX(field_score)) AS score
FROM hits GROUP BY id
ORDER BY score DESC, id LIMIT 10;
```

### 8.4 Function score and min_score

本例的 ES `function_score` 将 `status = 'featured'` 的正文命中分数乘以 2，其余命中保留原分。顶层 `min_score` 要求加权后至少得 0.1 分。

**ES Query DSL**

```json
{
  "query": {
    "function_score": {
      "query": {
        "match": {
          "body": "machine learning"
        }
      },
      "functions": [
        {
          "filter": {
            "term": {
              "status": "featured"
            }
          },
          "weight": 2
        }
      ],
      "score_mode": "multiply",
      "boost_mode": "multiply"
    }
  },
  "min_score": 0.1
}
```

**Hologres SQL**

```sql
WITH ranked AS (
  SELECT id, TEXT_SEARCH(body, 'machine learning')
             * CASE WHEN status = 'featured' THEN 2.0 ELSE 1.0 END AS score
  FROM documents
  WHERE TEXT_SEARCH(body, 'machine learning') > 0
)
SELECT id, score
FROM ranked
WHERE score >= 0.1::double precision
ORDER BY score DESC, id LIMIT 10;
```

复杂 script、随机分、decay 或插件评分需要专项设计，迁移时还要核对数值类型、NULL 和溢出边界。

比较 `TEXT_SEARCH` 得分时，将阈值绑定或显式转换为 `double precision`。有 rescore 时仍在候选窗口之前应用顶层阈值。

### 8.5 Query rescore

ES 在每个源 shard 内按原 `query` 收集粗排候选，对其中前 `window_size` 条使用 `rescore_query`，再由协调节点合并。省略 `window_size` 时默认 10，`query_weight` 和 `rescore_query_weight` 默认均为 1，`score_mode` 默认为 `total`。在 `total` 模式下，命中二阶段查询时相加两个加权分数，未命中时保留加权后的原分。

**目标表未保留源分片身份时，本例用全局候选窗口。** 例如，ES 查询覆盖两个 shard，`window_size=20`、`size=20` 时，每个 shard 各取最多 20 条参加重排，最终返回 20 条。下面的 SQL 从所有命中行中取粗排前 20 条参加重排。因此，一条在某个源 shard 内排第 1、在全表粗排第 21 的文档，在 ES 中有机会进入最终结果，在这个 SQL 示例中会提前出局。源查询跨多个 shard 时，应将全局窗口标为近似。若业务必须保留 ES 的分片候选规则，迁移时须保留或可靠重建源分片身份。

对于单段 `rescore.query`，如果两阶段评分都能在同一基表表达，优先使用以下双 CTE。

1. `scored` 在基表上计算原查询分数 `query_score` 和重排查询分数 `rescore_query_score`，在基表 WHERE 中直接应用原查询的全文命中和标量过滤。所有 `TEXT_SEARCH` 的第一参数直接引用有索引的基表列。
2. `candidates` 对已命中的行按 `query_score` 确定窗口。候选排序包含稳定唯一键，`rescore_query_score` 只参与后续融合。
3. 外层计算融合分、稳定排序、应用分页并投影需要返回的字段。

下面的示例对应 `match`（`OR`、`minimum_should_match=60%`）加 `match_phrase`（`slop=10`），权重 1 和 2，`window_size=20`、`from=0`、`size=20`。它使用 2.6 节的 `documents` 表和全局候选窗口，适用于已接受窗口差异的迁移。

**ES Query DSL**

```json
{
  "from": 0,
  "size": 20,
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "body": {
              "query": "alpha beta gamma delta epsilon zeta",
              "operator": "or",
              "minimum_should_match": "60%"
            }
          }
        }
      ],
      "filter": [
        {
          "term": {
            "status": "published"
          }
        }
      ]
    }
  },
  "rescore": {
    "window_size": 20,
    "query": {
      "rescore_query": {
        "match_phrase": {
          "body": {
            "query": "alpha beta gamma delta epsilon zeta theta",
            "slop": 10
          }
        }
      },
      "query_weight": 1,
      "rescore_query_weight": 2,
      "score_mode": "total"
    }
  }
}
```

**Hologres SQL**

```sql
WITH scored AS (
  SELECT d.id, d.title, d.status,
         TEXT_SEARCH(d.body, 'alpha beta gamma delta epsilon zeta',
                     mode => 'match', operator => 'OR',
                     options => 'minimum_should_match=60%;') AS query_score,
         TEXT_SEARCH(d.body, 'alpha beta gamma delta epsilon zeta theta',
                     mode => 'phrase', options => 'slop=10;') AS rescore_query_score
  FROM documents AS d
  WHERE d.status = 'published'
    AND TEXT_SEARCH(d.body, 'alpha beta gamma delta epsilon zeta',
                    mode => 'match', operator => 'OR',
                    options => 'minimum_should_match=60%;') > 0
), candidates AS (
  SELECT id, title, status, query_score, rescore_query_score
  FROM scored
  ORDER BY query_score DESC, id
  LIMIT 20  -- 全局候选数，可按召回需求调大
)
SELECT id, title, status,
       query_score + 2::real * COALESCE(rescore_query_score, 0::real) AS score
FROM candidates
ORDER BY score DESC, id
LIMIT 20;  -- 最终返回条数，对应 ES size
```

生成业务 SQL 时分别绑定查询文本、过滤值、窗口和分页大小。只生成请求实际包含的过滤谓词。试跑 SQL 可以像上例一样内联已知值。

**何时放大窗口。** 如果 ES Top-20 中的文档在全局粗排阶段就被淘汰，可先只把 `candidates` 的 `LIMIT 20` 调到 `LIMIT 40`，让粗排第 21～40 条也参加重排。外层仍用 `LIMIT 20`。用代表性请求比较两种窗口与 ES Top-20 的文档重合度、排序及查询耗时，再决定窗口大小。40 只是调优示例；任何固定倍数都不能保证复现 ES 的分片候选集合。

**分页。** 翻页时固定全局重排窗口。如果 `from + size` 超过该窗口，粗排时还要保留到第 `from + size` 条以供分页。只有窗口内的文档参加重排，窗口外的文档保留 `query_weight * query_score`，最后统一排序并应用 `OFFSET` 和 `LIMIT`。

**核对执行计划。** 在目标 Hologres 实例上执行 `EXPLAIN (VERBOSE, COSTS OFF)`，检查基表扫描次数、`Fulltext Filter`、分数投影与 Top-N 的位置。如果两种 `TEXT_SEARCH` 都由粗排 `LIMIT` 前的基表 Scan 输出，窗口约束的是参与融合的文档。使用候选主键回表时也要检查实际评分范围。如果 CTE 方案增加了物化或扫描，比较等价子查询的执行计划和返回结果。ES 的窗口与评分规则见 Elasticsearch 官方文档《Rescore search results》。

## 9. Request-level parameters

第 4–8 节的谓词和评分片段说明子句映射。生成完整搜索请求时，按下表补上 hits 的排序、返回条数与分页；聚合使用其自身的作用域。

| ES request 参数 | Hologres SQL |
| --- | --- |
| `_source: [a,b]` | `SELECT a, b` |
| `_source.excludes` | 显式投影其余返回列 |
| `size` | hits 在最外层取 `LIMIT size`，省略时默认 10；`size: 0` 时省略 hits 分支，仍计算请求的聚合 |
| `from` | 最终排序后 `OFFSET`，深分页不推荐 |
| `sort: _score desc` | `ORDER BY score DESC` |
| 字段排序 | 默认缺失值排最后，升降序均显式写 `NULLS LAST`；`missing: "_first"` 用 `NULLS FIRST`，指定替代值时按该值参与排序。这里假设缺失字段对应 SQL NULL |
| `search_after` | 基于完整排序键和唯一键的 keyset predicate，需专项生成 |
| `min_score` | 在所属 query 的评分后应用，顶层阈值在 rescore 窗口前应用 |
| `post_filter` | 在命中窗口前过滤 hits，聚合分支保持其独立作用域 |
| `rescore` | 候选窗口和输出大小分别表达，见 8.5 |
| `track_total_hits: false` | 命中查询省略总数统计 |
| `timeout` | SQL 执行限时可用事务内 `SET LOCAL statement_timeout`，超时取消语句。ES 可按设置返回部分结果及 `timed_out` |
| aggregations | SQL `GROUP BY`、聚合函数；不属于 `TEXT_SEARCH` 本身，详见 10 |
| highlight | 无本文范围内的直接 `TEXT_SEARCH` 等价物 |

若需要返回 `hits.total`，应保留请求的计数阈值和 `relation`（`eq` 或 `gte`），默认跟踪至 10000 条。

**`keyword` 字段排序。** 核对 ES 实际参与排序的值，包括 `normalizer` 转换和 `ignore_above` 导致的缺失。ES 对实际排序值按 UTF-8 字节序比较，Hologres 文本排序取决于查询中生效的排序规则（collation）。`TEXT` 类型、主键唯一性和仅包含 ASCII 的样本都不足以确认两端比较规则一致。

该字段影响 Top-K 或分页且比较规则待核实时，将排序判为 `conditional`，并在请求级结论中保留该前提。用同一批包含大小写、标点和非 ASCII 字符的排序值核对两端顺序及分页边界。排序键有重复时，核对两端实际使用的同值排序键。确认请求所需的排序规则后，再按 13.4 更新整条请求的等级。

始终为相关性排序增加稳定的唯一键，例如 `ORDER BY score DESC, id`。只按浮点分数排序时，同分文档的顺序不稳定，分页容易重复或漏行。
