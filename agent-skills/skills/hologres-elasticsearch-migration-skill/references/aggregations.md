## 10. 聚合查询迁移

结构化分桶和指标通常用 `GROUP BY`、聚合函数、`FILTER (WHERE ...)` 或 `GROUPING SETS` 表达，无需为这些运算新建全文索引。若上层 query 或某个 filter 桶包含 `match` 等全文条件，即使 `size: 0`，也要按源字段的 analyzer 和目标索引生成对应的全文谓词，并保持该条件的作用域。

难点不在语法对照，而在三件事：

1. ES 一次请求返回一棵嵌套 bucket 树，SQL 一次查询返回一张平表。树到平表的映射由谁完成（SQL 还是应用层）必须先定；
2. bucket 边界、空桶、`keyed` 桶名这些语义在 SQL 里没有对应物，只能显式构造或交给应用层补齐；
3. 性能取决于能否**单次扫描 + 下推**。看起来等价的写法会让计划形状退化，代价随数据量和桶数乘性放大。

### 10.1 聚合类型对照

表中的列聚合默认字段为单值，目标列保留相同的可聚合值。多值字段先区分按值计数和按文档入桶。最后一列用于核对各项聚合的条件，整条请求按 13.4 判级。

| ES 聚合 | Hologres 写法 | 生成 SQL 时核对的条件 |
| --- | --- | --- |
| `value_count` | `COUNT(col)` | 单值时统计非空值；多值时按实际值的个数累计，一份文档可贡献多个值 |
| `sum` / `min` / `max` / `avg` | `SUM` / `MIN` / `MAX` / `AVG` | 空输入时 ES 的和为 0，最小值、最大值和平均值为 null，见 10.7 |
| `stats` / `extended_stats` | 同一 `SELECT` 里并列多个聚合函数 | 还原请求所需的各个指标。对方差及标准差区分总体与样本公式，对上下界读取 `sigma` |
| `terms` | `GROUP BY col` + `ORDER BY count DESC` + `LIMIT` | 默认按计数取 Top-N 时 ES 跨 shard 可近似。多值字段按每份文档的不同桶键分别计数，同一文档在同一桶只计一次 |
| `filter`（单个） | 桶独占输入时可用 `WHERE`；与其他桶共享输入时使用条件聚合 | 条件只作用于当前桶及其子聚合 |
| `filters`（多个并列） | 同一次扫描上的多个 `FILTER (WHERE ...)` 列 | 各桶独立，同一文档可进入多个桶。请求额外的 `other_bucket` 时还需统计未命中任何过滤桶的文档，见 10.3 的并列计数写法 |
| `histogram` | `FLOOR((col::numeric - offset) / interval) * interval + offset` | 返回桶的起始键。整数先转数值再除，使负数也向下取整 |
| `date_histogram`（`fixed_interval`） | UTC 下按对齐的桶边界算起始时间 | 核对时区、步长、offset 和桶的起算点，见 10.2 |
| `date_histogram`（`calendar_interval`） | 按本地日历用 `date_trunc` 等表达式取桶起点 | 核对时区、夏令时与 offset。月、季、年的长度不固定，见 10.2 |
| `range` / `date_range` | 各区间独立 `COUNT(*) FILTER` | 按各桶提供的上下界计数，重叠区间可同时命中，见 10.4 |
| `range` 的 `keyed: true` | SQL 只输出桶号或桶列名，桶名映射另行约定 | 需显式约定，见 10.4 |
| bucket 内的指标 sub-agg | 同一 `GROUP BY` 下并列聚合列 | 每个指标只读取当前桶中的文档或值 |
| 多层 bucket 嵌套 | `GROUP BY` 多列；一次出多粒度用 `GROUPING SETS` | 按层保留桶键、排序、数量限制和空桶，再将平表还原成树。多粒度示例见 10.5 |
| `nested` agg | 写入侧预聚合成标量列，或保留 JSONB 取数 | 有前置条件，见 10.6 |
| `cardinality` | `COUNT(DISTINCT col)` 或 `APPROX_COUNT_DISTINCT(col)` | 三种口径互不等价，见 10.8 |
| `percentiles` | `percentile_cont` / `percentile_disc`，或固定直方图 | 口径不同，见 10.8 |
| `top_hits` | `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)` 后取所需行号范围 | 按父桶分区，保留桶内排序、`from`、`size` 和返回字段。同分顺序可能影响入选文档 |
| `composite` + `after` | `GROUP BY` + keyset 分页谓词 | 需专项生成 |
| pipeline agg（`bucket_script` / `derivative` / `moving_fn`） | 在已聚合的桶上计算；相邻桶差分和固定三桶移动平均优先用 `LAG` | 按实际窗口和缺桶策略生成，见下例 |
| `min_doc_count: 0` / `extended_bounds` | SQL 不返回空桶 | 不等价，需补零，见 10.7 |

**固定三桶移动平均。** 本例按 UTC 小时聚合（SQL 会话使用 UTC），计算当前有效桶及前两个有效桶的均值。`moving_fn` 要求父直方图设置 `min_doc_count: 0`。默认 `gap_policy: skip` 跳过没有文档的桶；有文档但金额全部缺失时，`sum` 为 0，这个桶仍参加均值计算。

**ES Query DSL**

```json
{
  "size": 0,
  "aggs": {
    "hours": {
      "date_histogram": {
        "field": "event_time",
        "fixed_interval": "1h",
        "time_zone": "UTC",
        "min_doc_count": 0
      },
      "aggs": {
        "total": {
          "sum": {
            "field": "amount"
          }
        },
        "moving_average": {
          "moving_fn": {
            "buckets_path": "total",
            "gap_policy": "skip",
            "window": 3,
            "shift": 1,
            "script": "MovingFunctions.unweightedAvg(values)"
          }
        }
      }
    }
  }
}
```

**Hologres SQL**

```sql
WITH buckets AS (
    SELECT date_trunc('hour', event_time) AS bucket_start,
           COUNT(*) AS doc_count, COALESCE(SUM(amount), 0) AS total
    FROM events
    WHERE event_time IS NOT NULL
    GROUP BY 1
), lagged AS (
    SELECT bucket_start, doc_count, total,
           LAG(total, 1) OVER (ORDER BY bucket_start) AS prev1,
           LAG(total, 2) OVER (ORDER BY bucket_start) AS prev2
    FROM buckets
)
SELECT bucket_start, doc_count, total,
       (total + COALESCE(prev1, 0) + COALESCE(prev2, 0))::numeric
       / (1 + CASE WHEN prev1 IS NULL THEN 0 ELSE 1 END
            + CASE WHEN prev2 IS NULL THEN 0 ELSE 1 END) AS moving_average
FROM lagged
ORDER BY bucket_start;
```

此 SQL 输出有文档的桶。应用层按 10.7 补齐应返回的空桶，写入 `doc_count=0`、`total=0`，省略该桶的 `moving_average`。例如只有 10、12 点各一笔金额 10、30 时，返回 10、11、12 点三个桶；10 点均值为 10，11 点跳过，12 点为 20。缺失时间的文档不入桶。

若请求指定 `gap_policy: insert_zeros`，应先按边界补齐空桶并写入零，再在连续桶上计算窗口；此例 12 点均值变为 `(10+0+30)/3`。其他脚本、`window` 或 `shift` 按源定义调整，多条序列按分组键 `PARTITION BY`。

### 10.2 `date_histogram` 的时间边界

先按 ES 的 `fixed_interval`、`time_zone`、`offset` 确定桶边界，再用请求的时间范围过滤事件。本例按 UTC 小时分桶，步长为 3600000 毫秒。过滤从 10:07 开始，桶键从 10:00（1767261600000 毫秒）算起。

以下 ES 日期字段在目标表中保存为 epoch 毫秒。

**ES Query DSL**

```json
{
  "size": 0,
  "query": {
    "range": {
      "event_timestamp_ms": {
        "gte": "2026-01-01T10:07:00Z",
        "lt": "2026-01-01T12:00:00Z"
      }
    }
  },
  "aggs": {
    "hours": {
      "date_histogram": {
        "field": "event_timestamp_ms",
        "fixed_interval": "1h",
        "time_zone": "UTC",
        "min_doc_count": 1
      }
    }
  }
}
```

**Hologres SQL**

```sql
SELECT 1767261600000 + ((event_timestamp_ms - 1767261600000) / 3600000) * 3600000 AS bucket_key,
       COUNT(*) AS doc_count
FROM t
WHERE event_timestamp_ms >= 1767262020000 AND event_timestamp_ms < 1767268800000
GROUP BY 1 ORDER BY 1;
```

例如 UTC 小时桶从 10:07 开始查询，第一个桶的键仍是 10:00，11:00 的事件进入下一桶。仅当过滤起点恰好是桶边界时，才能直接用它作锚点。需要空桶时按 10.7 补齐。带 DST 的地区时区须复现 ES 的本地时间取整与 UTC 转换；日历间隔按本地日、月等日历单位对齐，并应用请求的 offset。跨 DST 时单独核对边界，不能套用此 UTC 模板。

### 10.3 并列 filter 聚合：单次扫描 + `FILTER (WHERE ...)`

本例在 ES 的 `aggs` 下并列定义三个单桶 `filter` 聚合。SQL 在一次扫描中分别计算 `success.doc_count`、`failure.doc_count` 和 `cached.doc_count`。同一文档可以同时进入 `success` 桶和 `cached` 桶。同样的条件计数也适用于一个 ES `filters` 聚合中的多个具名桶。

**ES Query DSL**

```json
{
  "size": 0,
  "aggs": {
    "success": {
      "filter": {
        "term": {
          "success": true
        }
      }
    },
    "failure": {
      "filter": {
        "term": {
          "success": false
        }
      }
    },
    "cached": {
      "filter": {
        "term": {
          "from_cache": true
        }
      }
    }
  }
}
```

同一份 DSL 可以对应不同的表结构。生成每个 `FILTER` 前，先查该字段的 ES mapping 和 Hologres 目标列类型；仅凭 JSON 字面量 `true` 或 `false` 无法确定 SQL 谓词。

**两列都是布尔列。** 若 `success` 和 `from_cache` 在 ES 中均为单值 `boolean`，在 Hologres 中均为 `BOOLEAN`，V5.0.0 及以上默认可直接使用布尔判断。

**Hologres SQL**

```sql
SELECT COUNT(*) FILTER (WHERE success    IS TRUE)  AS success_total,
       COUNT(*) FILTER (WHERE success    IS FALSE) AS failure_total,
       COUNT(*) FILTER (WHERE from_cache IS TRUE)  AS cache_hit_total
FROM t;
```

**同一请求中混用文本列和布尔列。** 若 `success` 是单值 ES `keyword`，目标 `TEXT` 列保存相同的规范化词项 `'true'`、`'false'`，而 `from_cache` 仍是布尔列，则分别生成文本比较和布尔判断。

**Hologres SQL**

```sql
SELECT COUNT(*) FILTER (WHERE success = 'true')      AS success_total,
       COUNT(*) FILTER (WHERE success = 'false')     AS failure_total,
       COUNT(*) FILTER (WHERE from_cache IS TRUE)    AS cache_hit_total
FROM t;
```

若 ES mapping 为分词 `text`，`term` 匹配的是索引中的精确词项。按 4.7 使用已建兼容全文索引的目标列，例如 `TEXT_SEARCH(success, 'true', mode => 'term') > 0`。目标列虽同为 `TEXT`，这里比较整列字符串会漏掉含有该词项的较长文本。

- 计数优先使用 `COUNT(*) FILTER (WHERE c)`。空输入时它返回 0；`SUM(CASE WHEN c THEN 1 ELSE 0 END)` 返回 NULL。
- 一次扫描出 N 个 filter 桶是这类迁移的主要收益点。把 ES 侧一次请求里的几十个并列 filter 翻成几十条独立 SQL，是最常见的迁移性能事故。

**按实例版本和表达式用途选择布尔谓词。** 5.0.0 起，优化器默认开启 `hg_enable_boolean_test_rewrite`，可将布尔判断改写为 HQE 支持的表达式。低于 5.0.0，或新版本显式关闭该开关时，使用下表的兼容写法。表中假设 ES 单值布尔字段缺失时，目标列 `x` 为 SQL NULL。

| 用途 | 5.0.0 及以上（默认配置） | 兼容写法 | 输入为 NULL 时 |
| --- | --- | --- | --- |
| `WHERE` / `FILTER` 只保留 true | `x IS TRUE` | `x` | 跳过 |
| `WHERE` / `FILTER` 只保留 false | `x IS FALSE` | `NOT x` | 跳过 |
| ES `must_not term: true`，保留 false 和缺失 | `x IS NOT TRUE` | `NOT COALESCE(x, false)` | 保留 |
| 视图或 SELECT 输出“是否为 true” | `x IS TRUE` | `COALESCE(x, false)` | 返回 false |
| 视图或 SELECT 输出“是否为 false” | `x IS FALSE` | `NOT COALESCE(x, true)` | 返回 false |

`WHERE success` 在所有版本都与 `WHERE success IS TRUE` 保留相同的行，`COUNT(*) FILTER (WHERE success)` 也只统计 true。这个简写适用于整个过滤条件；若表达式还会被取反或作为列输出，需保留原来的 NULL 语义。

### 10.4 `range` 和 `date_range` 按桶独立计数

**ES Query DSL**

```json
{
  "size": 0,
  "aggs": {
    "elapsed": {
      "range": {
        "field": "elapsed",
        "keyed": true,
        "ranges": [
          {
            "key": "h00",
            "to": 10
          },
          {
            "key": "h01",
            "from": 10,
            "to": 50
          },
          {
            "key": "h02",
            "from": 50
          }
        ]
      }
    }
  }
}
```

对单值字段，每个桶独立生成左闭右开的谓词。单边区间只生成 DSL 提供的一端。聚合别名与 ES 桶名的对应关系由同一份 ranges 定义生成。

**Hologres SQL**

```sql
SELECT COUNT(*) FILTER (WHERE elapsed < 10)                   AS h00,
       COUNT(*) FILTER (WHERE elapsed >= 10 AND elapsed < 50) AS h01,
       COUNT(*) FILTER (WHERE elapsed >= 50)                  AS h02
FROM t;
```

区间重叠时一条文档可进入多个桶；间隙中的值和默认缺失值可不进入任何桶。配置了 `missing` 时，先代入指定值。无命中的桶返回 0。只有互斥区间才适合用单一 CASE 生成桶号，此时需单独排除无匹配值、补齐空桶。只有桶互斥且完整覆盖待统计文档时，计数之和才等于文档总数。多值字段须按“文档在该桶中至少有一个值”计数，同一文档在同一桶只计一次。

### 10.5 一次请求出多粒度：`GROUPING SETS`

本例用 ES `track_total_hits: true` 取得命中文档总数，用 `terms` 聚合 `by_endpoint` 取得各端点的文档数。`endpoint` 是非空、单值 `keyword`，最多有 10 个不同值，因此请求可以返回所有桶。

**ES Query DSL**

```json
{
  "size": 0,
  "track_total_hits": true,
  "aggs": {
    "by_endpoint": {
      "terms": {
        "field": "endpoint",
        "size": 10,
        "order": {
          "_key": "asc"
        }
      }
    }
  }
}
```

**Hologres SQL**

```sql
SELECT CASE WHEN GROUPING(endpoint) = 1 THEN NULL ELSE endpoint END AS endpoint,
       GROUPING(endpoint)                                          AS is_total,
       COUNT(*)                                                    AS doc_count
FROM t
GROUP BY GROUPING SETS ((), (endpoint))
ORDER BY is_total DESC, endpoint;
```

- 必须用 `GROUPING(col) = 1` 标识汇总行。只看 `endpoint IS NULL` 会把汇总行和“该列真实值为 NULL 的明细行”混为一谈。
- 拆成两条查询分别取总量和明细，除了多扫一次，还有一致性问题：两次查询看到不同快照，总量与明细之和可能不相等。`GROUPING SETS` 没有这个问题。
- 应用层用 `is_total=1` 行的 `doc_count` 填 `hits.total.value`，用 `is_total=0` 行的 `endpoint` 和 `doc_count` 填 `by_endpoint.buckets` 中各桶的 `key` 和 `doc_count`。

### 10.6 `nested` 聚合

`nested` agg 有两条路，取决于是否需要**逐元素谓词**：

| 需求 | 做法 |
| --- | --- |
| 只要 `doc_count` 和 `sum` / `min` / `max` 这类可交换聚合 | 写入侧把 nested 内的叶子预聚合成标量列，查询退化为普通聚合 |
| nested 内部带谓词，或要求“同一元素同时满足多个条件” | 保留 JSONB 列，查询时展开元素并显式保持同一元素约束 |

预聚合要求按父文档汇总再合并，与直接聚合全部子文档得到相同结果。例如先保存每份父文档的子文档数，再对这些计数求和，就能还原 nested 的 `doc_count`。`sum` / `min` / `max` 也可分步合并。`avg` 需要分别存总和与非空值个数。仅保存各父文档的去重数或分位数无法还原全体子文档的 `cardinality` 或 `percentiles`。

**单对象的计数与金额合计。** 本例将 ES 的 `nested` 字段 `metrics` 存入 `t.metrics`（JSONB）。有值时每份父文档只含一个对象，`metrics.value` 是单值数值字段。请求返回子文档数 `items.doc_count` 和金额合计 `items.value_sum.value`。

**ES Query DSL**

```json
{
  "size": 0,
  "aggs": {
    "items": {
      "nested": {
        "path": "metrics"
      },
      "aggs": {
        "value_sum": {
          "sum": {
            "field": "metrics.value"
          }
        }
      }
    }
  }
}
```

每个对象为 `items.doc_count` 贡献 1，即使对象缺少 `value`。缺失、`null` 和空数组贡献 0。若改用 `COUNT(metrics)`，JSON `null` 和空数组也会被各计为一行。

**Hologres SQL**

```sql
SELECT COUNT(*) FILTER (WHERE jsonb_typeof(metrics) = 'object') AS items_doc_count,
       COALESCE(SUM((metrics ->> 'value')::NUMERIC), 0) AS value_sum
FROM t;
```

若 `metrics` 有时是非空对象数组，上述 SQL 会漏计其中的对象和金额。选用单对象模型或在写入侧预聚合前，可以先在同一批输入上统计 JSONB 形态。下列 SQL 用于检查数据。

**Hologres SQL**

```sql
SELECT COALESCE(jsonb_typeof(metrics), 'sql-null') AS shape, COUNT(*)
FROM t GROUP BY 1;
```

若发现 `array`，再区分空数组与非空数组。非空对象数组需要在写入侧按元素汇总，或在查询时展开。若标量列和 JSONB 查询都把非空数组当成缺失，两种结果可能相同但都漏计。

生成逐元素查询时，把 `jsonb_array_elements` 放在子查询的 SELECT 列表。若只需要匹配的父文档，用 2.4 的同元素 `@>` 谓词，每个文档只输出一次；若需要按匹配元素计数，保留展开后的重复父 ID。

**逐元素过滤并计数。** 下面改查 `events.attributes`。ES 的两个 `term` 分别作用于单值 `keyword` 叶子 `name`、`value`。目标 JSONB 保存相同的可检索叶子值。SQL 展示子桶 `items.large_sizes.doc_count` 的计算，即同一元素满足 `name = 'size'` 和 `value = 'large'` 的元素个数。写入端接受对象、对象数组、缺失或 null，其他形态在写入时校验。展开前把单对象包装为数组，SQL NULL 与 JSON null 均按空数组处理。

**ES Query DSL**

```json
{
  "size": 0,
  "aggs": {
    "items": {
      "nested": {
        "path": "attributes"
      },
      "aggs": {
        "large_sizes": {
          "filter": {
            "bool": {
              "filter": [
                {
                  "term": {
                    "attributes.name": "size"
                  }
                },
                {
                  "term": {
                    "attributes.value": "large"
                  }
                }
              ]
            }
          }
        }
      }
    }
  }
}
```

**Hologres SQL**

```sql
WITH expanded AS (
    SELECT id, jsonb_array_elements(
        CASE jsonb_typeof(attributes)
          WHEN 'array' THEN attributes
          WHEN 'object' THEN jsonb_build_array(attributes)
          ELSE '[]'::jsonb
        END
    ) AS item
    FROM events
)
SELECT COUNT(*) AS large_sizes_doc_count FROM expanded
WHERE item->>'name' = 'size' AND item->>'value' = 'large';
```

### 10.7 空桶、缺失字段与空集合语义

| ES 行为 | SQL 行为 | 处理 |
| --- | --- | --- |
| `min_doc_count: 0` / `extended_bounds` 返回连续空桶 | `GROUP BY` 只返回有数据的桶 | 默认按过滤后首末数据桶之间的边界补齐；`extended_bounds` 可向外扩展，`hard_bounds` 限制桶范围。应用层补桶或在 SQL 中用桶序列左连接已聚合结果。空桶的计数为 0，指标按各自的空集规则返回 |
| `terms` agg 里缺失字段的文档不入桶 | `GROUP BY` 把 NULL 单独作为一个组返回 | 要与 ES 一致就显式 `WHERE col IS NOT NULL`；要 `missing` 参数语义就用 `COALESCE(col, :missing)` |
| 空集合上 `sum` 返回 `0`，`min`/`max`/`avg` 返回 `null` | `SUM` 空集返回 `NULL` | 对 `SUM` 一律 `COALESCE(SUM(x), 0)`，其余保留 `NULL` |
| `terms` 的 `size` 按 shard 取 top 再合并，可能不精确 | `ORDER BY ... LIMIT` 精确 | SQL 更准；对比新旧结果时要预期到差异来自 ES 侧近似，不是迁移 bug |

例如查全天，只有 10 点和 12 点有文档，按小时且 `min_doc_count: 0` 时默认返回 10、11、12 点三个桶。只有请求显式扩展边界时才向首末数据桶之外补桶。

### 10.8 近似聚合：口径不能互换

- `cardinality` 是 HyperLogLog++ 近似值，带相对误差。`COUNT(DISTINCT col)` 精确但代价更高，`APPROX_COUNT_DISTINCT(col)` 也是近似但算法与参数不同。**三者数值不保证一致**，选哪个由业务口径决定，Agent 不得默认替换。Hologres 在 `COUNT(DISTINCT ...)` 上会给出改用 `APPROX_COUNT_DISTINCT` 的提示，那是性能建议，不是等价改写建议。
- `percentiles` 默认用 TDigest 估算分位数，也可配置 HDRHistogram。若业务要求复现历史指标，应保留源算法及参数。改用 SQL 精确分位数或固定直方图，结果都可能与 ES 不同。

下面的 ES 请求计算金额的近似 P50。业务接受精确分位数时，按所需的连续或离散口径优先使用原生聚合。大数据量下，用 `EXPLAIN` 检查排序和汇聚成本。

**ES Query DSL**

```json
{
  "size": 0,
  "aggs": {
    "p50": {
      "percentiles": {
        "field": "amount",
        "percents": [
          50
        ]
      }
    }
  }
}
```

**Hologres SQL（连续 P50）**

允许插值时，优先用 `PERCENTILE_CONT`。例如金额只有 `10.00` 和 `20.00` 时，P50 为 `15.00`。

```sql
SELECT PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY amount) AS p50
FROM events;
```

**Hologres SQL（离散 P50，允许浮点金额）**

需要按离散秩取值时，优先用 `PERCENTILE_DISC`。对于上面两笔金额，它取较低的 `10.00`。如果列已是 `double precision`，可直接按列排序。本例的 `amount` 是 `NUMERIC`，仅当业务接受转换可能带来的精度损失时才使用以下写法。

```sql
SELECT PERCENTILE_DISC(0.5) WITHIN GROUP (ORDER BY amount::double precision) AS p50
FROM events;
```

**Hologres SQL（离散 P50，要求保留原始金额）**

只有在必须返回原始金额、目标版本又无法直接对该 `NUMERIC` 列使用 `PERCENTILE_DISC` 时，才用窗口函数取回对应秩的原值。按业务分桶时，排名与计数都要按桶分区，并按桶输出结果。

```sql
WITH ordered AS (
    SELECT amount, ROW_NUMBER() OVER (ORDER BY amount, id) AS rn,
           COUNT(*) OVER () AS n
    FROM events WHERE amount IS NOT NULL
)
SELECT MAX(amount) FILTER (WHERE rn = GREATEST(1, CEIL(0.5 * n)::bigint)) AS p50
FROM ordered;
```

### 10.9 聚合查询的验证顺序

按 15.4 对整条聚合 SQL 判定引擎。单独记录基表扫描次数、分区裁剪、Gather、聚合阶段和行数放大，再对照桶键、边界、缺失值、空输入及各桶指标。下例比较两份 Hologres SQL 在同一批输入上的无序结果。`old_impl`、`new_impl` 分别代表两份查询的结果表或视图，列顺序一致，类型可比较。

**Hologres SQL**

```sql
(SELECT * FROM new_impl EXCEPT ALL SELECT * FROM old_impl)
UNION ALL
(SELECT * FROM old_impl EXCEPT ALL SELECT * FROM new_impl);
```

差集为空表示本次输入的结果行及重复次数一致；排名和分页还需对照输出顺序。
