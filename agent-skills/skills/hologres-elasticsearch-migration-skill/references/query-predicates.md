## 3. TEXT_SEARCH 速查

`TEXT_SEARCH` 返回非负 `FLOAT4` 得分；输入为 SQL NULL 时需考虑得分为 NULL 的情形。命中谓词直接写为 `TEXT_SEARCH(...) > 0`。

**Hologres SQL**

```sql
TEXT_SEARCH(
  search_data,
  search_expression,
  mode            => 'match',
  operator        => 'OR',
  tokenizer       => '',
  analyzer_params => '',
  options         => ''
)
```

| Hologres `TEXT_SEARCH` 参数 | 取值与用途 |
| --- | --- |
| `search_data` | 已建全文索引的文本列，或 V5.1 起与 subpath 索引匹配的 JSONB 字符串路径（沿途使用 `->`，见 2.5） |
| `search_expression` | SQL 字符串常量或绑定参数；不能是另一个逐行计算的列表达式 |
| `mode` | `match`、`phrase`、`bool`、`natural_language`、`term`、`fuzzy` |
| `operator` | 仅 `match` 使用，取 `OR` 或 `AND` |
| `tokenizer`、`analyzer_params` | 查询期分词器及配置。默认沿用索引的搜索 analyzer，显式指定时需与索引词项兼容，见 2.9 |
| `options` | `key=value;...`；支持 `slop`、fuzzy 参数（`fuzziness`、`fuzzy_match_prefix` 等）和 V5.0 `minimum_should_match` |

`bool` 与 `natural_language` 的查询串解析行为高度重叠。新迁移优先生成 `natural_language`，只在兼容已有 SQL 时保留 `bool`。

生产调用可使用下列参数化模板。后续 DSL 对照示例直接写出请求中的具体值。

**Hologres SQL**

```sql
PREPARE search_documents(TEXT) AS
SELECT id,
       title,
       TEXT_SEARCH(body, $1) AS score
FROM documents
WHERE TEXT_SEARCH(body, $1) > 0
ORDER BY score DESC, id
LIMIT 20;
```

只有 `search_expression` 可以在当前规划链路中使用绑定参数；`mode`、`operator`、分词器配置和 `options` 应在生成 SQL 时确定为常量。列名等 SQL 标识符也不能作为绑定参数，必须来自可信 schema 和 allowlist。

对普通用户输入优先使用 `match` / `phrase`，不要直接拼入 `natural_language`。SQL 参数化只能防止 SQL 注入，不能阻止用户输入被全文查询解析器解释为 `AND`、`-term`、引号、`*` 等查询语法。

## 4. Full-text queries

本节的 ES 代码块展示查询子句，SQL 按示例给出命中谓词、评分表达式或完整查询。各例的字段类型以本例说明为准。生成完整 hits 请求时，排序和分页见第 9 节。

### 4.1 Match query

**ES Query DSL**

```json
{
  "match": {
    "body": {
      "query": "machine learning",
      "operator": "and"
    }
  }
}
```

**按相关性返回结果。** 当上述 `match` 是主查询且请求未指定 `sort` 时，ES 默认按相关性排序。即使调用方只读取文档，也应保留分数排序。下例同时返回分数：

**Hologres SQL**

```sql
SELECT id,
       body,
       TEXT_SEARCH(body, 'machine learning', mode => 'match', operator => 'AND') AS score
FROM documents
WHERE TEXT_SEARCH(body, 'machine learning', mode => 'match', operator => 'AND') > 0
ORDER BY score DESC, id
LIMIT 10;
```

**只判断是否命中。** 当上述 `match` 用在 `bool.filter` 中时，只在 `WHERE` 中判断得分是否大于 0。下面只展示命中集合。生成完整 hits 请求时，按第 9 节补上原请求的排序、`from` 与 `size`。

**Hologres SQL**

```sql
SELECT id, body
FROM documents
WHERE TEXT_SEARCH(body, 'machine learning', mode => 'match', operator => 'AND') > 0;
```

参数映射：

| ES `match` 参数 | Hologres |
| --- | --- |
| `query` | `search_expression` |
| `operator: or/and` | `operator => 'OR'/'AND'` |
| `analyzer` | `tokenizer` + `analyzer_params`，或使用索引默认搜索 analyzer |
| `fuzziness` | `options => 'fuzziness=...'` |
| `max_expansions` | `fuzzy_max_expansions` |
| `fuzzy_transpositions` | `fuzzy_transpositions` |
| `minimum_should_match` | V5.0：`minimum_should_match` |
| `boost` | 将 `TEXT_SEARCH` 分数乘以 boost |
| `prefix_length`、`lenient`、`zero_terms_query` 等 | 无通用直接参数，需显式降级或在应用层处理 |

**带模糊匹配的独立示例。** 仍在 `body` 上查 `machine learning`，这次用 `OR` 组合词项，并允许模糊匹配。

**ES Query DSL**

```json
{
  "match": {
    "body": {
      "query": "machine learning",
      "operator": "or",
      "fuzziness": "AUTO",
      "max_expansions": 50,
      "fuzzy_transpositions": true
    }
  }
}
```

**Hologres SQL（评分表达式）**

```sql
TEXT_SEARCH(
  body,
  'machine learning',
  mode => 'match',
  operator => 'OR',
  options => 'fuzziness=AUTO;fuzzy_max_expansions=50;fuzzy_transpositions=true;'
)
```

### 4.2 `minimum_should_match`

本节的 `minimum_should_match` 作用于单个 ES `match` 分析后产生的可选子句。Hologres V5.0 起可在对应的 `TEXT_SEARCH` 中使用整数、负整数、百分比、负百分比和条件组合。

**ES Query DSL**

```json
{
  "match": {
    "body": {
      "query": "apple banana cherry",
      "operator": "or",
      "minimum_should_match": "75%"
    }
  }
}
```

**Hologres SQL**

```sql
WHERE TEXT_SEARCH(
        body,
        'apple banana cherry',
        mode => 'match',
        operator => 'OR',
        options => 'minimum_should_match=75%;'
      ) > 0
```

若 `apple banana cherry` 分析后产生三个可选子句，本例的 `75%` 向下取整，至少命中两个才返回。其他门槛写法包括 `2`、`-1`、`-25%`、`3<-25%`、`2<-25% 9<-3`。

注意：

- 它只对单个 `TEXT_SEARCH` 内构造出的 SHOULD 子句生效。
- 正百分比以分析后构造的 SHOULD 子句数为分母，乘积向下取整。例如六个可选子句的 `60%` 门槛为三。重复词和同位置 token 如何形成子句需用目标 analyzer 验证。
- `match` + `AND` 时词项都是 MUST；再指定正的 `minimum_should_match` 可能得到空集。
- `natural_language` / `bool` 只有顶层解析结果是布尔查询时才生效。
- `phrase`、`term`、`fuzzy` 模式会忽略该选项，但仍校验 spec 格式。
- 它只过滤召回集，不修改已命中文档的 BM25 分数。

ES `bool.should` 在多个独立子句之间设置的门槛按 6.2 处理。

### 4.3 Match phrase query

**ES Query DSL**

```json
{
  "match_phrase": {
    "body": {
      "query": "machine learning",
      "slop": 2
    }
  }
}
```

**Hologres SQL**

```sql
WHERE TEXT_SEARCH(
        body,
        'machine learning',
        mode => 'phrase',
        options => 'slop=2;'
      ) > 0
```

Hologres 的多词短语查询要求 `index_options='positions'`。在 Hologres 中，`standard`、`simple`、`whitespace` 通常按 token 顺序编号。`ik`、`jieba`、`icu` 给出的 `position` 是词首在输入文本中的字符下标，从 0 开始。例如用这些按字符编号的分词器处理“机器学习”，若切出“机器”和“学习”，两个词的位置分别为 0 和 2。短语匹配比较查询和文档中词项的相对位置。若两词之间插入一个双字词且原有词项的切分不变，后一词的位置会后移 2，`slop=1` 未必能匹配。

### 4.4 Match phrase prefix query

V5.0 的 `natural_language` 模式支持尾部前缀语法：

**ES Query DSL**

```json
{
  "match_phrase_prefix": {
    "body": {
      "query": "shandong uni",
      "slop": 0
    }
  }
}
```

**Hologres SQL**

```sql
WHERE TEXT_SEARCH(
        body,
        '"shandong uni"*',
        mode => 'natural_language'
      ) > 0
```

这一写法不是独立的检索模式，而是 `natural_language` 查询串语法的一部分：引号包起短语、末尾跟一个 `*`。**引号不能省。** 写成 `shandong uni*` 时，`*` 会在分词阶段被丢弃，查询退化成普通词项匹配，不报错但前缀召回全部丢失（详见 4.8）。

### 4.5 Query string / simple query string

ES `query_string` 的布尔、括号、正负词、短语和短语 slop 子集可以转换为 `natural_language`：

**ES Query DSL**

```json
{
  "query_string": {
    "default_field": "body",
    "query": "+machine -(legacy OR obsolete) \"learning system\"~2"
  }
}
```

**Hologres SQL**

```sql
WHERE TEXT_SEARCH(
        body,
        '+machine -(legacy OR obsolete) "learning system"~2',
        mode => 'natural_language'
      ) > 0
```

| Hologres `TEXT_SEARCH` 的 `natural_language` 查询串 | 匹配规则 |
| --- | --- |
| `a AND b` | 两者必须命中 |
| `a OR b` | 任一命中 |
| `+a` | 必须命中 |
| `-a` / `NOT a` | 必须排除 |
| `(a OR b) AND c` | 分组组合 |
| `"a b"` | 短语 |
| `"a b"~2` | 带 slop 的短语 |
| `"prefix"*` | 单词前缀查询（V5.0；**引号必须保留**，见 4.8） |
| `"a pre"*` | 短语前缀查询（V5.0） |
| `*` | 匹配全部索引文档 |

不能整体透传 ES `query_string`：

- ES 字段限定如 `title:foo OR body:bar` 应拆成不同列上的 `TEXT_SEARCH`。
- 范围、日期、数值、exists 等结构化条件应转换为 SQL 类型表达式。
- ES 的 regexp、任意位置 wildcard、复杂 escaping、lenient 行为和 Hologres 的查询串 parser 并不完全相同。
- `simple_query_string` 的“非法语法尽量忽略”不能由严格的 `natural_language` 等价保证。
- 使用者提供的 query string 是一种查询语言，不应当作普通文本直接接受；应用必须有语法 allowlist、长度限制和复杂度限制。

### 4.6 Fuzzy query

**ES Query DSL**

```json
{
  "fuzzy": {
    "body": {
      "value": "shandong",
      "fuzziness": 1,
      "max_expansions": 50,
      "transpositions": true
    }
  }
}
```

**Hologres SQL**

```sql
WHERE TEXT_SEARCH(
        body,
        'shandong',
        mode => 'fuzzy',
        options => 'fuzziness=1;fuzzy_max_expansions=50;fuzzy_transpositions=true;'
      ) > 0
```

`fuzzy` 模式默认 `fuzziness=AUTO`，也支持 `0`、`1`、`2`、`AUTO:low,high`。Hologres V4.2 起支持模糊检索。

ES 的 `prefix_length` 要求开头指定个数的字符完全相同。它和 ES 的 rewrite 策略都没有通用 SQL 参数。下表比较 Hologres `mode => 'fuzzy'` 对单个词项的三种匹配方式。`fuzzy_match_prefix` 控制编辑距离的比较范围，开启后每次命中的分数恒为 1。

| Hologres `fuzzy` 模式的选项 | 召回 | 命中分数 |
| --- | --- | --- |
| `options => 'fuzzy_match_prefix=false'`（默认） | 与整个 token 编辑距离在阈值内 | BM25 |
| `options => 'fuzzy_match_prefix=true'` | token 前缀编辑距离在阈值内 | 恒为 `1` |
| `options => 'fuzziness=0;fuzzy_match_prefix=true'` | token 精确前缀 | 恒为 `1` |

### 4.7 Term query

必须先判断 ES 字段是 `keyword` 还是 analyzed `text`。

对 `keyword` / 数值 / 日期字段，优先用结构化 SQL。本例的 `status` 是单值 `keyword`，目标列保存与 ES 一致的可检索整值。

**ES Query DSL**

```json
{
  "term": {
    "status": "published"
  }
}
```

**Hologres SQL**

```sql
WHERE status = 'published'
```

如果列的不同取值很少，且经常用于等值过滤，**强烈建议将该列加入 `bitmap_columns`**。生成列存表 DDL 时，保留已有或已选定的位图索引列，将 `status` 加入清单并去重。例如，已选定 `category` 和 `region` 时，完整写法为 `WITH (bitmap_columns = 'category,region,status')`。这样 `WHERE status = 'published'` 可以利用位图索引定位匹配行。

**分词文本上的 `term`。** 下面改查 `body` 的索引词项 `machine`，目标列已按源 analyzer 建全文索引。

**ES Query DSL**

```json
{
  "term": {
    "body": "machine"
  }
}
```

**Hologres SQL**

```sql
WHERE TEXT_SEARCH(body, 'machine', mode => 'term') > 0
```

Hologres 的 `TEXT_SEARCH(..., mode => 'term')` 将整个查询串作为一个索引词项查找。查 `machine learning` 时，即使索引里分别有 `machine` 和 `learning`，也要存在含空格的完整词项才会命中。ES `keyword` 上的整值查询按 2.3 处理 normalizer，再做等值比较。

### 4.8 Prefix query

ES `prefix` 查询的是索引 term 前缀，不必然等价于原始字符串前缀。

**分词文本字段。** 在 `body` 的索引词项中匹配前缀 `shand`，例如词项 `shandong`。ES 的 `value` 直接写前缀本身。

**ES Query DSL**

```json
{
  "prefix": {
    "body": {
      "value": "shand"
    }
  }
}
```

**Hologres SQL（V5.0 起，只需按词项前缀过滤）**

优先用编辑距离为 0 的 `fuzzy` 前缀匹配。命中分数恒为 1。

```sql
WHERE TEXT_SEARCH(body, 'shand', mode => 'fuzzy',
                  options => 'fuzziness=0;fuzzy_match_prefix=true') > 0
```

**Hologres SQL（V5.0 起，需要 Hologres BM25 排序）**

`natural_language` 的带引号前缀查询有词项展开上限（默认 50）。先确认展开范围覆盖所需词项，或业务接受漏召回，再采用此写法。若需保留 ES 的评分顺序，还须核对源 `rewrite` 和评分方式。

```sql
SELECT id, TEXT_SEARCH(body, '"shand"*', mode => 'natural_language') AS score
FROM documents
WHERE TEXT_SEARCH(body, '"shand"*', mode => 'natural_language') > 0
ORDER BY score DESC, id
LIMIT 10;
```

保留 `"shand"` 两侧的双引号，并将 `*` 放在引号外。写成 `'shand*'` 时，星号会在分词阶段被丢弃，只含词项 `shandong` 的文档会漏掉。

**整值 keyword 字段。** 匹配以 `pub` 开头的 `status`，例如 `published`。当目标列保存了与 ES 索引词项相同的规范化值时，可直接用 `LIKE`。

**ES Query DSL**

```json
{
  "prefix": {
    "status": {
      "value": "pub"
    }
  }
}
```

**Hologres SQL**

```sql
WHERE status LIKE 'pub%' ESCAPE '\'
```

例如，`body` 的值为 `visit shandong` 且索引中含词项 `shandong` 时，前缀 `shand` 可以命中。把同一原文当作整值做 `LIKE 'shand%'` 则不会命中，因为字符串以 `visit` 开头。

### 4.9 Wildcard and regexp queries

**ES Query DSL**

```json
{
  "wildcard": {
    "user": {
      "value": "ki*y"
    }
  }
}
```

本例假设 `user` 是单值 keyword，目标列保存与 ES 可检索词项相同的值。

**Hologres SQL**

```sql
WHERE "user" LIKE 'ki%y' ESCAPE '\'
```

先解码 JSON 字符串并解析 ES 转义，再生成 LIKE 模式：通配符 `*`、`?` 分别转成 `%`、`_`，字面字符中的 `%`、`_` 和 SQL escape 字符要转义。例如 ES JSON 中的 `"ki\\*y"` 解码后以 `\*` 表示字面星号，对应 SQL 为 `LIKE 'ki*y'`，只匹配 `ki*y`。对单值 ASCII keyword，若 DSL 指定 `case_insensitive: true`，优先生成 `LOWER("user") LIKE LOWER('ki%y') ESCAPE '\'`。该谓词可用于 WHERE 和聚合 FILTER。含 Unicode 或自定义 normalizer 时，先对照实际大小写规则和命中集合。

ES `regexp` 要求整个索引词项匹配。对上述 keyword，只翻译已确认语义相同的正则子集，并把整个表达式分组后限定到字符串首尾。遇到无法翻译的 Lucene 运算符时按第 12 节处理；分词文本还须逐索引词项匹配。

**ES Query DSL**

```json
{
  "regexp": {
    "user": "abc|def"
  }
}
```

**Hologres SQL**

```sql
WHERE "user" ~ '^(abc|def)$'
```

这个例子匹配整值 `abc` 或 `def`。省略首尾约束会额外命中 `xabcx`。

**用 Ngram 加速整值包含查询。** 另以 ES 单值 `keyword` 字段 `body` 为例，`wildcard` 模式 `*learn*` 要求可检索整值中含有字面串 `learn`。目标列 `body` 保存该整值，`body_ngram` 是从同一值生成并建了 Ngram 全文索引的副本。SQL 用全文索引取候选，再用 `LIKE` 逐行核对整值。

**ES Query DSL**

```json
{
  "wildcard": {
    "body": {
      "value": "*learn*"
    }
  }
}
```

**Hologres SQL**

```sql
WHERE TEXT_SEARCH(body_ngram, 'learn', mode => 'match', operator => 'AND') > 0
  AND body LIKE '%learn%' ESCAPE '\'
```

`LIKE` 能剔除多取的候选。短查询、词边界、大小写、标点及 `min_gram` / `max_gram` 设置也可能使候选阶段漏掉本应命中的行，此时复核无法找回。若无法证明召回完备，必须标记为近似转换。若源字段是分词 `text`，ES 的 `wildcard` 逐个匹配索引词项，整值复核不适用。`TEXT_SEARCH` 没有直接对应任意 ES `wildcard` 或 `regexp` 的模式。

## 5. Term-level and scalar queries

### 5.1 IDs

ES `_id` 没有可自动对应的 Hologres 隐式文档 ID。本例按原始字符串保存为 `document_id`，因此 `"01"` 和 `"1"` 可分别定位。

**ES Query DSL**

```json
{
  "ids": {
    "values": [
      "1",
      "4",
      "100"
    ]
  }
}
```

**Hologres SQL**

```sql
WHERE document_id IN ('1', '4', '100')
```

固定列表直接用 `IN`；整组字符串 ID 也可绑定为 `ANY($1::TEXT[])`。只有确认源 ID 与目标数值主键一一对应且转换无损时，才写 `WHERE id IN (1, 4, 100)` 或使用 `BIGINT[]` 参数。

### 5.2 ES Terms query

ES `terms` 要求命中列表中任一项。以下示例给出对应的 Hologres 命中谓词。本例的 `status` 是单值 `keyword`，源 normalizer 将 ASCII 字母转为小写，目标列保存可检索的小写整值。生成 `IN` 列表时也逐项转为小写，因此查询值 `PUBLISHED` 能命中原值 `Published`。

**ES Query DSL**

```json
{
  "terms": {
    "status": [
      "PUBLISHED",
      "archived"
    ]
  }
}
```

**Hologres SQL**

```sql
WHERE status IN ('published', 'archived')
```

没有配置 normalizer 的 `keyword` 按原值生成 `IN` 列表，保留大小写。若 ES `terms` 查询分词 `text` 上的多个精确索引词项，目标端要逐项匹配：Hologres `TEXT_SEARCH` 的精确词项模式名为 `term`，每次接收一个词项，没有 `terms` 模式。每项生成一个 `TEXT_SEARCH(..., mode => 'term') > 0`，用 SQL `OR` 组合。

### 5.3 Range

本例把 ES 的 `date` 字段 `created_at` 存为 `TIMESTAMPTZ`，按请求中给出的两个 UTC 时刻取左闭右开区间。

**ES Query DSL**

```json
{
  "range": {
    "created_at": {
      "gte": "2026-01-01T00:00:00Z",
      "lt": "2026-02-01T00:00:00Z"
    }
  }
}
```

**Hologres SQL**

```sql
WHERE created_at >= '2026-01-01T00:00:00Z'::TIMESTAMPTZ
  AND created_at <  '2026-02-01T00:00:00Z'::TIMESTAMPTZ
```

`gt/gte/lt/lte` 分别映射为 `>` / `>=` / `<` / `<=`。迁移日期查询时还必须处理 ES mapping 的 `format`、`time_zone`、date math 和毫秒 epoch；不要把日期当普通文本比较。

### 5.4 Exists

本例假设 `body` 是可检索的单值文本，ES 中存在可检索值恰好对应目标列为非 NULL。

**ES Query DSL**

```json
{
  "exists": {
    "field": "body"
  }
}
```

**Hologres SQL**

```sql
WHERE body IS NOT NULL
```

差异：ES 的 `[]`、`[null]`、mapping `null_value`、`ignore_above`、`index:false` 会影响 exists 语义；SQL `IS NOT NULL` 只看存储值是否为 NULL。空字符串在两边通常都算“存在”。数组和 JSON 字段必须按实际 schema 单独转换。

### 5.5 Match all / match none

**ES Query DSL**

```json
{
  "match_all": {}
}
```

**Hologres SQL**

```sql
WHERE TRUE
```

**ES Query DSL**

```json
{
  "match_none": {}
}
```

**Hologres SQL**

```sql
WHERE FALSE
```

不要为了 `match_all` 调用 `TEXT_SEARCH(col, '*', 'natural_language')`；SQL `TRUE` 更直接，也不会错误排除 NULL 或未进入全文索引的行。

## 6. Boolean query

### 6.1 must / filter / must_not / should

**ES Query DSL**

```json
{
  "bool": {
    "must": [
      {
        "match": {
          "body": "distributed database"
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
          "price": {
            "lte": 100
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
    ],
    "should": [
      {
        "match": {
          "title": {
            "query": "hologres",
            "boost": 2
          }
        }
      }
    ]
  }
}
```

**Hologres SQL**

```sql
SELECT id,
       title,
       TEXT_SEARCH(body, 'distributed database')
         + 2.0 * COALESCE(TEXT_SEARCH(title, 'hologres'), 0) AS score
FROM documents
WHERE TEXT_SEARCH(body, 'distributed database') > 0
  AND status = 'published'
  AND price <= 100
  AND TEXT_SEARCH(body, 'deprecated') <= 0
ORDER BY score DESC, id
LIMIT 10;
```

转换规则：

| ES bool clause | 命中谓词 | 对 `_score` 的贡献 |
| --- | --- | --- |
| `must` | `AND` | 默认参与累加 |
| `filter` | `AND` | 不参与评分 |
| `must_not` | `AND NOT` | 不参与评分 |
| `should` | 按 6.2 确定门槛。有 `must` / `filter` 且门槛为 0 时保留全部满足必选条件的文档 | 命中的 should 分数默认累加 |

全文过滤直接比较基表上的 `TEXT_SEARCH(...)`：命中用 `> 0`，排除命中用 `<= 0`，以便谓词下推到 Scan。用于 SELECT 评分的表达式可以用 `COALESCE` 补零；生成 WHERE 时重新使用原始全文谓词。ES 的 `must_not` 保留缺失字段的文档；上述 SQL 在得分为 0 时保留该行，在得分为 SQL NULL 时会漏掉该行。

### 6.2 Should 与 minimum_should_match

这里统计同一个 ES `bool` 的直接 `should` 子句。先读取显式的 `minimum_should_match`。省略时，有 `must` 或 `filter` 则门槛为 0。有 `should` 且没有 `must` 和 `filter` 时，即使门槛省略或指定为 0，也至少要命中一个 `should`。只有 `must_not` 的情形见 6.3。

**有必选条件，门槛为 0。** 保留通过 `must`、`filter` 和 `must_not` 的全部文档。若调用方只需要命中集合，可省去可选子句的计算。若需要评分，在必选子句的得分上累加各个命中 `should` 的得分，未命中的贡献为 0。

本例的 `status` 是单值 `keyword`，`title` 已建兼容的全文索引。所有已发布文档都有资格返回，标题命中 `hologres` 的排在前面。请求只有一个必选 `filter`，它对分数的贡献为 0。

**ES Query DSL**

```json
{
  "bool": {
    "filter": {
      "term": {
        "status": "published"
      }
    },
    "should": {
      "match": {
        "title": "hologres"
      }
    },
    "minimum_should_match": 0
  }
}
```

**Hologres SQL**

```sql
SELECT id, COALESCE(TEXT_SEARCH(title, 'hologres'), 0) AS score
FROM documents
WHERE status = 'published'
ORDER BY score DESC, id
LIMIT 10;
```

**至少命中一个可选子句。** 门槛为 1 时可直接用各子句的命中谓词做 `OR`。要统计命中了几项或累加各子句的分数时，可让每个命中分支为每份文档产生一行，再按主键汇总。本例有三个独立的 `should`，要求至少命中两个。若请求还含必选或排除条件，应在各分支应用相同条件，或将汇总结果与满足这些条件的文档按主键相交。

**ES Query DSL**

```json
{
  "bool": {
    "should": [
      {
        "match": {
          "title": "hologres"
        }
      },
      {
        "match": {
          "body": "database"
        }
      },
      {
        "match_phrase": {
          "body": "machine learning"
        }
      }
    ],
    "minimum_should_match": 2
  }
}
```

**Hologres SQL**

```sql
WITH hits AS (
  SELECT id, TEXT_SEARCH(title, 'hologres') AS clause_score
  FROM documents WHERE TEXT_SEARCH(title, 'hologres') > 0
  UNION ALL
  SELECT id, TEXT_SEARCH(body, 'database')
  FROM documents WHERE TEXT_SEARCH(body, 'database') > 0
  UNION ALL
  SELECT id, TEXT_SEARCH(body, 'machine learning', mode => 'phrase')
  FROM documents WHERE TEXT_SEARCH(body, 'machine learning', mode => 'phrase') > 0
)
SELECT id, SUM(clause_score) AS score
FROM hits GROUP BY id HAVING COUNT(*) >= 2
ORDER BY score DESC, id
LIMIT 10;
```

单个 `match` 分词后产生的词项门槛按 4.2 在一个 `TEXT_SEARCH` 内处理。这里的每项是完整的 DSL 子句，示例中的 `match_phrase` 命中时计一项。

### 6.3 只有 must_not 的 bool

本例的 ES `bool` 只有一个 `must_not` 子句，从所有文档中排除正文命中 `deprecated` 的文档。

**ES Query DSL**

```json
{
  "bool": {
    "must_not": [
      {
        "match": {
          "body": "deprecated"
        }
      }
    ]
  }
}
```

**Hologres SQL**

```sql
WHERE TEXT_SEARCH(body, 'deprecated') <= 0
```

如果全文得分为 NULL，这个过滤条件会排除该行；ES 的同一请求会保留缺失 `body` 的文档。迁移时应明确记录这项召回差异。
