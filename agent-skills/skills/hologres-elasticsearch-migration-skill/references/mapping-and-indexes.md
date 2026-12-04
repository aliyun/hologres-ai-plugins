## 2. ES Mapping 到 Hologres DDL

新建表时，按本节将源 Mapping 转成目标列和索引。在已有表上转换查询时，只核对请求涉及的字段；发现缺少影响该请求的列或索引时，再提出相应的模型变更。

### 2.1 总体映射原则

1. 遍历 `mappings.properties`，为每个需要迁移的源字段生成 Hologres 列或明确的派生列。
2. 默认不为 ES `_source` 创建 `raw_source`、`_source` 等冗余 JSONB 列。需完整返回源文档时，先核对声明字段以外的数据和原始结构是否也有承载方式。
3. ES `_id` 是文档元数据，不属于 `_source`。仅当业务需要 `ids` 查询、幂等写入或唯一定位时，才将它显式写入业务主键列，例如 `document_id TEXT PRIMARY KEY`。
4. 同时判断字段的 `type`、`index`、`analyzer`、`search_analyzer`、`normalizer`、`ignore_above`、`enabled`、`dynamic`、`fields` 等参数，不能只按 `type` 映射 SQL 类型。
5. Hologres DDL 应表达真实业务约束。说明数据形态、写入规则和查询行为，按 13.4 判定这些条件或差异对本次迁移的影响。

“不创建 `_source` 列”以 Mapping 已声明需要迁移的字段为前提：

- `dynamic: false`：仅迁移已声明字段的查询时，按 `properties` 建模即可。普通 ES 索引的 `_source` 仍可能包含未声明字段。若需完整返回原文档，须为这些内容保留存储位置，例如用 JSONB 承载未声明部分。
- `dynamic: true` 或存在无法枚举的动态字段：必须先采样并固化 schema，或由用户明确决定是否增加承载动态内容的 JSONB 列。不能一边丢弃动态字段，一边声称已无损迁移 `_source`。
- `_source` includes/excludes、synthetic source、ingest pipeline 改写等特殊配置需要单独审计。

### 2.2 字段类型映射

常见类型的默认映射如下。这里的“默认”不是无条件等价；数组、多值字段、格式参数和目标版本仍需单独检查。

| ES Mapping | Hologres 建议类型/DDL | 注意事项 |
| --- | --- | --- |
| `keyword` | `TEXT` | 默认优先选择；用于 `=`、`IN`、分组和排序，不需要创建全文索引 |
| `keyword` + `ignore_above: n` | 默认仍为 `TEXT`；确认长度契约后可尝试 `VARCHAR(n)` | `ignore_above` 只跳过 ES 索引，`VARCHAR(n)` 会约束存储，详见 2.3 |
| `text` + `index: false` | 普通 `TEXT` | 保存原值，不创建 `FULLTEXT` 索引 |
| `text` + `index: true` 或省略 `index` | `TEXT` + `CREATE INDEX ... USING FULLTEXT` | 按源 analyzer 建索引（如 IK 显式指定 `ik_smart` 或 `ik_max_word`）；分词文本的查询清单不完整时保留 `positions`，见 2.8 |
| `byte` / `short` | `SMALLINT` | 若必须保持 ES 数值范围，应在写入侧或约束中校验 |
| `integer` | `INTEGER` | 检查源数据是否启用了特殊 coercion |
| `long` | `BIGINT` | epoch 时间只有在确认单位后才能进一步转时间类型 |
| `float` / `half_float` | `REAL` | 浮点精度与 ES 量化行为可能不同 |
| `double` | `DOUBLE PRECISION` | 仍需验证 NaN、Infinity 和范围语义 |
| `scaled_float` | 带精度和小数位的 `NUMERIC(p,s)` 或按 scaling factor 物化的整数 | 必须读取 `scaling_factor`，不能直接当普通浮点数 |
| `boolean` | `BOOLEAN` | ES 对字符串/数值 coercion 的接受范围不应自动沿用 |
| `date` | `TIMESTAMPTZ`、`TIMESTAMP` 或 `BIGINT` | 根据 `format`、时区和 epoch 单位选择；不能仅凭字段名猜测 |
| `object` + `enabled: false` | `JSONB` | ES 不解析其内部字段；Hologres 也不应擅自为内部属性建索引 |
| 属性固定的 `object` | 展平为普通列，或保留为 `JSONB` | 高频过滤/聚合适合展平；结构保真和低频访问适合 JSONB |
| 仅含基本类型的 `nested` | 主表 `JSONB` | 推荐开启列式 JSONB；同一元素语义由查询保证 |
| 含 analyzed `text` 的 `nested` | 按 2.4 的版本与数据形态选择物化文本列或 JSONB subpath 全文索引 | 多元素 nested 仍需保留元素边界 |
| `dense_vector`、`geo_*`、`join` 等 | 专项建模 | 不属于普通全文 DDL 的机械类型转换 |

ES 没有独立的“数组类型”：几乎任何字段都可能在文档中出现多个值。若生产数据实际为多值，不能直接塞入 Hologres 标量列；应根据查询语义选择 `JSONB`、SQL 数组、子表，或写入时明确聚合成派生文本列。

### 2.3 Mapping 参数映射

| ES 参数 | Hologres 处理方式 |
| --- | --- |
| `index: false` | 只建普通存储列，不创建 `FULLTEXT` 或为了模拟 ES 而额外创建检索索引 |
| `analyzer` | 对 `text` 列生成 `FULLTEXT` 索引的 `tokenizer` 与 `analyzer_params` |
| `search_analyzer` | 在 `FULLTEXT` 索引上用 `search_analyzer_params` 指定搜索期 analyzer，见 2.9 |
| `ignore_above: n` | 默认保留为 `TEXT` 并记录差异；只有确认超长值处理契约后才使用 `VARCHAR(n)` |
| `normalizer` | ES `keyword` 在写入和查询时都使用字段的 normalizer。目标列保存规范化后的可检索整值，生成 SQL 或绑定参数时对 `term` 的查询值、`terms` 列表中的每一项应用同一规则，见 5.2 |
| `enabled: false` | 将整个对象保存为 `JSONB`，不解析或索引内部属性 |
| `dynamic: false` | 只为已声明的 `properties` 建模；不为未知字段自动加列 |
| `fields` | 按 multi-fields 语义决定复用普通列或增加 analyzer 专用物理副本列，见 2.10 |
| `null_value` | 需要在写入侧物化相同替代值，或在 SQL 中显式处理 NULL；不能只靠列类型复现 |
| `format` | 为日期、数值等选择对应 SQL 类型和解析规则 |
| `doc_values` / `store` | 没有一一对应的 Hologres 列声明；根据过滤、聚合和访问模式选择 Hologres 存储及索引策略 |
| `copy_to` | 在写入链路物化目标拼接列，并在需要时为该列创建 `FULLTEXT` 索引 |
| `index_options` | `docs`、`freqs`、`positions` 可按能力映射；ES `offsets` 没有直接等价的 Hologres 记录级别，需降级并声明差异 |
| `similarity`、`norms`、`term_vector`、`fielddata` 等 | 无通用的一一对应 DDL；只有确认目标能力后才生成专项配置，否则记录为差异 |

遇到表中未列出的 ES 类型或参数，先核对源定义及目标版本能力。信息不足时列出待确认项；存在可行模型时说明其前提，按 13.4 判级。

#### `ignore_above` 与 `VARCHAR(n)`

两者不能直接认定为严格等价：

- ES `keyword` 的值超过 `ignore_above` 时，完整值仍保留在 `_source`，但不进入该字段的倒排索引，因此 `term`、`exists` 等索引查询看不到它。
- Hologres `VARCHAR(n)` 是存储约束。超长值可能写入失败；它不是“完整保存但不参与索引”。

按目标选择以下方案：

1. **源数据兼容优先**：映射为 `TEXT`，完整保存所有值。若查询结果必须模拟 ES，再在 `term` / `exists` 转换中增加与 ES 相同口径的长度门槛。
2. **长度约束优先**：只有数据契约能保证值不超过 `n`，或业务明确接受拒绝超长写入时，才映射为 `VARCHAR(n)`。
3. **严格保留并区分索引资格**：保存原始 `TEXT`，另行物化“可索引值”或资格标记列。该方案最接近 ES，但增加写入和查询复杂度。

Agent 不能仅看到 `ignore_above: 256` 就声称 `VARCHAR(256)` 与 ES 完全等价。

### 2.4 `object` 与 `nested` 的决策规则

Hologres 没有 ES 的独立 `nested` 字段类型。按内部字段和访问方式选择：

| 条件 | 推荐模型 |
| --- | --- |
| `nested` 内都是 `keyword`、整数、布尔等基本类型，主要用于保存或低频过滤 | 主表 `JSONB`，并开启 `enable_columnar_type` |
| `nested` 实际始终是单个对象，且内部字段高频过滤/聚合 | 直接展平为主表普通列 |
| `nested` 含可检索的 `text` 叶子（省略 `index` 或显式为 `true`），Hologres V5.1 以下且支持全文索引 | 可物化待检索叶子为上层 `TEXT` 并按源 analyzer 建全文索引，按需同时保留 JSONB |
| `nested` 含可检索的 `text` 叶子，Hologres V5.1 及以上，沿对象键路径可取到单个字符串 | 优先保留 JSONB，在该 subpath 上按源 analyzer 建全文索引，查询沿相同路径使用 `->`。显式 `index: false` 的叶子在各版本均跳过全文索引 |
| `nested` 含多个元素，且必须严格保持“多个条件命中同一元素”或逐元素评分 | 使用 JSONB 展开查询，或专项设计子表；不能用互不关联的标量列冒充 |

本例的 ES `nested` 字段 `attributes` 和 `metrics` 只含基本类型的叶子，各自存入一个 Hologres JSONB 列。

**Hologres DDL**

```sql
CREATE TABLE nested_documents (
  document_id TEXT PRIMARY KEY,
  attributes  JSONB,
  metrics     JSONB
)
WITH (
  orientation = 'column',
  distribution_key = 'document_id'
);

ALTER TABLE nested_documents
  ALTER COLUMN attributes SET (enable_columnar_type = ON);
ALTER TABLE nested_documents
  ALTER COLUMN metrics SET (enable_columnar_type = ON);
```

若 `attributes` 保存为 JSON 对象数组，且 `name` 和 `value` 都是字符串，可用包含谓词检查两项是否同时出现在同一个对象里。

**Hologres SQL**

```sql
SELECT d.*
FROM nested_documents AS d
WHERE d.attributes @> jsonb_build_array(
  jsonb_build_object('name', $1::TEXT, 'value', $2::TEXT)
);
```

### 2.5 JSONB 字符串叶子的全文索引

V5.1 起可在 JSONB 对象的字符串叶子上建立全文索引。查询路径须与索引路径匹配，末级也使用 `->` 保留 JSONB 类型。`enable_columnar_type` 控制列存，路径全文索引需用 `CREATE INDEX` 创建。

本例中，`json_documents.payload` 是 JSONB 列，形如 `{"attributes":{"label":"blue"}}`。`attributes` 是对象，待检索的字符串在 `attributes.label`。

**Hologres DDL 与 SQL**

```sql
CREATE INDEX json_documents_label_ft ON json_documents USING FULLTEXT (payload)
WITH (jsonb_path = $$'attributes'->'label'$$, jsonb_path_match = 'exact', tokenizer = 'standard');
SELECT id FROM json_documents
WHERE TEXT_SEARCH(payload->'attributes'->'label', 'blue') > 0;
```

若同一 `payload` 下还有需要检索的字符串叶子 `attributes.other`，V5.1 起可在同一列上增加第二个索引：

**Hologres DDL**

```sql
CREATE INDEX json_documents_other_ft ON json_documents USING FULLTEXT (payload)
WITH (jsonb_path = $$'attributes'->'other'$$, jsonb_path_match = 'exact', tokenizer = 'standard');
```

**升级建议。** 若实例低于 V5.1，原始数据保存在 JSONB 中，且需要检索多个对象字符串路径，建议升级到 V5.1 或以上。这样可以保留原 JSONB 列，为实际查询的路径分别建索引，省去为每个叶子维护派生文本列和写入同步逻辑。

若实际存储为 `{"comments":[{"body":"blue"},{"body":"red"}]}`，`payload->'comments'` 取到的是数组；继续写 `->'body'` 不会逐个访问其中的对象，即使数组只有一个元素也是如此。要复现“同一条评论的作者和正文都命中”或逐评论评分，各版本均可将每个元素建为子表的一行，在子表的正文列建全文索引，匹配后按父文档 ID 汇总。

V5.1 以下的文档级召回示例：保留 `comments JSONB`，在写入链路生成 `comments_body TEXT`，按源字段的 `ik_smart` 配置创建全文索引。

**Hologres DDL**

```sql
ALTER TABLE nested_documents ADD COLUMN comments JSONB;
ALTER TABLE nested_documents ADD COLUMN comments_body TEXT;

ALTER TABLE nested_documents
  ALTER COLUMN comments SET (enable_columnar_type = ON);

CREATE INDEX nested_documents_comments_body_ft
ON nested_documents USING FULLTEXT (comments_body)
WITH (
  tokenizer = 'ik',
  analyzer_params = '{"tokenizer":{"type":"ik","mode":"ik_smart","enable_lowercase":true}}',
  index_options = 'positions'
);
```

若原 nested 数组有多个对象，简单拼接所有 `body` 适合“文档级是否包含文本”的召回，但不能严格保留逐元素布尔条件、短语边界和评分。业务依赖这些语义时，应改用子表或其他能保留元素边界的模型，按实际模型和请求结果判级（见 13.4）。


### 2.6 基本文本表与索引示例

后续使用 `documents` 的查询默认 `title`、`body` 对应 ES 分词文本，`status` 保存单值 `keyword` 的可检索整值，`price` 和 `created_at` 分别用于数值和时间过滤。表中两套全文索引仅为示例，迁移时按源字段选择相应的分词配置（见 2.9）。

**Hologres DDL**

```sql
CREATE TABLE documents (
  id          BIGINT PRIMARY KEY,
  title       TEXT,
  body        TEXT,
  status      TEXT,
  price       NUMERIC(18,2),
  created_at  TIMESTAMPTZ
);

CREATE INDEX documents_title_ft
ON documents USING FULLTEXT (title)
WITH (tokenizer = 'standard', index_options = 'positions');

CREATE INDEX documents_body_ft
ON documents USING FULLTEXT (body)
WITH (tokenizer = 'ik', index_options = 'positions');
```

### 2.7 FULLTEXT 索引约束

- Hologres V4.0 起支持全文倒排索引。
- 仅列存表和行列共存表支持，行存表不支持。
- 普通文本列使用 `TEXT`、`VARCHAR` 或 `CHAR`。V5.1 起可按 2.5 为 JSONB 字符串叶子创建路径全文索引；V5.0 使用物化文本列。
- 每个全文索引引用一列。普通文本列限一个全文索引；V5.1 起 JSONB 列允许多个 subpath 全文索引，示例见 2.5。
- 查询只能作用在已经创建全文索引的列上，不能自动退化为全表暴力计算。
- 建索引之后，已有数据和批量导入数据通常随 Compaction 异步构建索引。必要时执行 `VACUUM schema.table`，并用 `hg_show_build_index_progress` 查看进度。
- 实时写入的索引可见性存在刷新窗口。V4.0.8 起默认按约 1 秒周期异步刷新内存索引。

### 2.8 `index_options`

| Hologres FULLTEXT 的 `index_options` | 索引记录 | 可用能力 |
| --- | --- | --- |
| `positions` | 文档、词频、位置 | 默认值；支持 BM25 和短语/邻近查询 |
| `freqs` | 文档、词频 | 支持 BM25；短语查询报错 |
| `docs` | 仅文档 | 适合存在性过滤；无词频差异；短语查询报错 |

按源 mapping 和字段用途选目标索引。先区分整值、分词文本和数值，再决定是否需要记录词位置。

| 源字段和查询 | 生成目标 DDL 和查询的规则 |
| --- | --- |
| 可检索的分词 `text` | 在初始 DDL 中按源索引 analyzer 建 `FULLTEXT`。多词 `match_phrase`、短语 slop 或多词 phrase prefix 需要位置。**查询清单不完整、无法判断以后是否会用多词短语时，默认保留 `positions`**；目标版本支持显式配置时写出 `index_options='positions'`。仅在明确不需要词位置且较低记录级别满足评分需求时选择 `freqs` 或 `docs`。若比源 mapping 保存了更多信息，记录这一差异。 |
| `keyword` 整值匹配 | 普通列按源 normalizer 和 `ignore_above` 的语义做等值过滤。若已有兼容的 keyword 全文索引，直接使用 `TEXT_SEARCH(col, $1, mode=>'term') > 0`；整个值是一个词项，`docs` 即可。即使值包含空格，也无需为整值匹配补位置索引。 |
| 数值字段或 JSON 对象中的数值叶子 | 按源数值类型生成等值或范围谓词。JSONB 路径只在源字段确实要求文本分词检索时才考虑路径全文索引。 |
| `text,index:false` | 保留普通存储列，跳过全文索引。 |


### 2.9 ES analyzer 到 Hologres analyzer

先从字段 mapping 和源索引的 `settings.analysis` 找到实际生效的索引期、搜索期 analyzer；查询显式指定 analyzer 时也要读取该配置。字段省略 `analyzer` 时，先查源索引的默认 analyzer，未自定义时才按 ES 默认的 `standard` 处理。迁移自定义 analyzer 时，分别核对输入文本的预处理（char filter）、切词边界（tokenizer）和切词后的处理顺序（token filter）。

#### 2.9.1 Char filter（切词前）

Hologres 的全文 analyzer 目前只接受 `tokenizer` 和 `filter`，没有 ES `char_filter` 配置项。遇到 `html_strip`、`mapping`、`pattern_replace` 等源配置时，先分别读取索引期和搜索期的字符处理链，再按各自的顺序迁移：

- 索引期用到的规则在写入侧执行，将处理后的文本写入派生列，并在该列建全文索引；需要返回原文时保留原列。
- 搜索期用到的规则在绑定全文查询文本前执行。例如源 `mapping` 将 `＆` 映射为 `&`，只有使用该搜索 analyzer 的输入才做同样替换。精确词项查询仍按源字段的词项规则处理。
- 用会改变词边界的样本对照原 ES 命中结果。若业务还依赖字符偏移，须核对处理后的位置能否对应回原文。必要语义无法保留时按 13.4 标为 `unsupported`；业务接受的差异按 `approximate` 说明。

#### 2.9.2 Tokenizer（切词）

| ES 源配置 | Hologres 迁移选择 | 影响命中的条件 |
| --- | --- | --- |
| `standard` analyzer | 优先选 `tokenizer='standard'` | 对齐大小写、`max_token_length` 和停用词，用含标点、中英文混排和超长词的样本对照边界 |
| `simple` analyzer | `tokenizer='simple'` 可作候选，数字边界有已知差异 | 源 ES 在数字处断词，Hologres 会保留词内数字。若依赖这一边界，需复现源切词规则或按 13.4 标明差异 |
| `whitespace` analyzer | `tokenizer='whitespace'` | 默认保留大小写和词内标点。若源配置额外加了 lowercase 等过滤器，按原顺序配置 |
| `keyword` analyzer（用于全文字段） | `tokenizer='keyword'`，整段输入作为一个词项 | 若源字段类型本身就是 `keyword` 且只做整值过滤，直接使用保存可检索整值的普通列，见 2.8 |
| IK `ik_smart` / `ik_max_word` | `tokenizer='ik'`，索引期和查询期各自指定与源一致的 `mode` | 同时核对扩展词典、停用词及英文大小写。用业务专名检验词项，有短语需求时再检验位置，见 4.3 |
| 拼音插件的 `pinyin` tokenizer 或 token filter | 源端直接按拼音切词时选 `tokenizer='pinyin'`；源端先切词再转拼音时，保留对应 tokenizer，在 `filter` 的相同位置配置 `pinyin` 过滤器 | 用“北京”核对业务需要哪些词项：`bei`、`jing`（`keep_full_pinyin`），`beijing`（`keep_joined_full_pinyin`），`bj`（`keep_first_letter`），以及“北京”（`keep_original`）。按源配置分别取舍 |
| Jieba 中文分词插件 | `tokenizer='jieba'`，按源切分粒度选择 `mode='exact'`（精确模式）或 `mode='search'`（搜索模式），并对齐 `hmm` 新词识别设置 | 用业务专名核对词典及长词是否还会切出短词；中英混排时核对英文小写、停用词和词干过滤；短语查询再核对位置，见 4.3 |
| ES ICU 插件的 `icu_tokenizer` 或含 ICU 组件的 analyzer | 多语言切词选 `tokenizer='icu'`。若源 analyzer 还含 Unicode 规范化、折叠或音译，逐项核对相应处理及顺序 | 用中英混排检查词边界，用全角／半角或带重音词检查源配置要求的归一化。单独指定 `icu` 只选择切词组件，无法据此认定整套 analyzer 等价 |
| `ngram` / `edge_ngram` tokenizer | `tokenizer='ngram'`，前缀切分设置 `prefix_only=true` | 对齐 `min_gram`、`max_gram` 与参与切分的字符类别。源配置若是跟在其他 tokenizer 后的 ngram **过滤器**，需另行核对输入词项和位置 |
| 自定义或插件 analyzer | 按源定义组合目标版本支持的组件 | 字符预处理见 2.9.1，切词后的过滤器逐项按 2.9.3 转换 |

对表中候选配置，分别以索引文本和查询文本对照 ES `_analyze` 与 Hologres `TOKENIZE`，方法见 15.2。例如比较两端默认的 `simple` 配置时，字段只含型号 `Abc123Def`。ES 索引词项为 `abc`、`def`，Hologres 索引词项为 `abc123def`。用 `match` 查 `abc`，只有 ES 会命中该文档。

若 ES 搜索期使用 `ik_smart`，可用下列 Hologres 配置检查“南京市长江大桥”的切词结果。

**Hologres SQL**

```sql
SELECT TOKENIZE(
  '南京市长江大桥',
  'ik',
  '{"tokenizer":{"type":"ik","mode":"ik_smart","enable_lowercase":true}}'
);
```

默认情况下，`TEXT_SEARCH` 使用目标列全文索引对应的搜索分词配置。也可以在查询中显式传 `tokenizer` 和 `analyzer_params`，但索引期与查询期的 token 空间必须兼容，否则会静默降低召回率。

若 ES 的 `body` 在索引期用 `ik_max_word`、搜索期用 `ik_smart`，在 2.6 建表时将 `body` 的索引定义替换为下例。`analyzer_params` 指定索引期配置，`search_analyzer_params` 指定搜索期配置。

**Hologres DDL**

```sql
CREATE INDEX docs_body_ft ON documents USING FULLTEXT (body)
WITH (tokenizer              = 'ik',
      analyzer_params        = '{"tokenizer":{"type":"ik","mode":"ik_max_word"}}',
      search_analyzer_params = '{"tokenizer":{"type":"ik","mode":"ik_smart"}}',
      index_options          = 'positions');
```

注意 `analyzer_params` 自身必须包含 `tokenizer` 键，否则建索引报 `invalid analyzer_params: "tokenizer" must be set`；DDL 上的 `tokenizer = '...'` 不会自动填进 JSON 里。

#### 2.9.3 Token filter（切词后）

从 ES 的 `settings.analysis.filter` 解析自定义过滤器的名称、类型和参数。下表中 Hologres 配置均为 `filter` 数组中的**单个元素**。分别按索引期和搜索期的原始顺序组装，并核对目标版本支持的选项。

| ES token filter 或源操作 | Hologres 配置示例 | 迁移条件 |
| --- | --- | --- |
| `lowercase` | `"lowercase"` | 适用于通用小写转换。源端指定土耳其语等语言专用规则时，要核对该语言的字符映射 |
| `asciifolding` | `"asciifolding"` | 对照实际字符的折叠结果。ES 开启 `preserve_original` 会额外保留原词，目标配置没有该开关 |
| `stop` | `{"type":"stop","stop_words":["the","and"]}` | 将源 `stopwords` 或词表文件解析为实际词表。保留大小写处理顺序；短语查询还需对照移除停用词后的词位置 |
| `stemmer` / `snowball` | `{"type":"stemmer","language":"english"}` | 按源算法和语言选取；同一语言的不同词干算法也可能输出不同词项 |
| `length` | `{"type":"length","max":4}` | Hologres 只支持正整数上限，按 UTF-8 字节计长。ES 按 UTF-16 单元计长：`北京` 在 ES 长度为 2，在 Hologres 为 6；同设上限 4 会改变命中 |
| `dictionary_decompounder` | `{"type":"decompounder","word_list":["rain","bow"]}` 仅供接受召回差异时选用 | ES 保留原词，并从各位置查找满足长度条件的词典子词。Hologres 从左向右优先取最长匹配，连续覆盖整词时只输出拆出的部分，否则只输出原词。要求保持 ES 词项时，拒绝此直接映射 |
| `shingle` | `{"type":"shingle","min_shingle_size":2,"max_shingle_size":2,"output_unigrams":true}` | 用第 16 节的 SQL 确认目标实例支持 `shingle`。对齐窗口、单词项输出、分隔符和空位填充。当前不支持接在 IK、Jieba、ICU、Pinyin tokenizer 之后，也不能接在拼音或复合词拆分过滤器之后 |
| 拼音插件的 `pinyin` filter | `{"type":"pinyin","keep_original":true}` | 放在源处理链的相同位置，全拼、首字母等其余选项按 2.9.2 对齐 |
| 按正则条件筛选整个词项，如仅依据词项文本作判断的 `predicate_token_filter` | `{"type":"regex","expr":"^[0-9]+$"}` | Hologres 在每个词项内查找匹配，命中就输出整个原词，未命中则丢弃。仅当源谓词的匹配范围、正则语法和标志一致时可映射；整词匹配需加首尾约束 |
| 保留完全由 ASCII 字母或数字组成的词项 | `"alphanumonly"` | `A9` 保留，`a.b`、`北京` 均被过滤 |
| 保留含汉字的词项 | `"cncharonly"` | 至少含一个 Han 字符即保留整个词项，例如 `北京A` 完整保留 |
| 保留含汉字、ASCII 字母或数字的词项 | `"cnalphanumonly"` | 任一字符满足条件即保留整个词项，例如 `a.b` 完整保留 |
| 按标点等非字母数字字符过滤词项 | `"removepunct"` 或 `{"type":"removepunct","mode":"if_any"}` | 默认 `if_all` 保留至少含一个 Unicode 字母或数字的词项；`if_any` 要求所有字符均为字母或数字。因此 `a.b` 在前者保留，在后者整词丢弃 |
| `synonym` / `synonym_graph`、`word_delimiter_graph`、`pattern_replace` token filter | 无直接等价的 SQL analyzer 配置 | 需要扩展同义词、保留词图或改写词项内容时，应指出缺失的行为；请求依赖该行为且无法复现时拒绝等价转换 |

表中按 Hologres SQL 可配置的过滤器列出迁移选择。遇到其他 ES 内置或插件过滤器时，先确认目标版本是否接受该配置，再按源行为判断能否等价迁移。例如 `icu_tokenizer` 可按 2.9.2 选择切词方案，但这不能覆盖 ES 的 `icu_folding` token filter。

**词典拆词示例。** 比较 ES `dictionary_decompounder` 与 Hologres `decompounder` 对单个输入词项的处理。两端均使用词典 `["rain", "bow"]`，其余参数取默认值。Hologres 使用 Tantivy 上游的 `SplitCompoundWords`，沿用其“词典子词连续覆盖整个输入词项才拆分”的规则。

| 输入词项 | ES `dictionary_decompounder` 输出 | Hologres `decompounder` 输出 |
| --- | --- | --- |
| `rainbow` | `rainbow`、`rain`、`bow` | `rain`、`bow` |
| `raincoat` | `raincoat`、`rain` | `raincoat` |

**正则过滤示例。** 输入词项为 `A12`，正则为 `([0-9]+)`。ES 的 `pattern_capture` 关闭 `preserve_original` 时输出 `12`，`pattern_replace` 将数字替换为 `#` 时输出 `A#`。Hologres 的 `regex` 检查词项中是否有匹配，因此保留整个 `A12`；若表达式改为 `^[0-9]+$`，则丢弃该词项。

**过滤器顺序示例。** ES 和 Hologres 都先用 `whitespace` 切词，再依次用 `lowercase` 转小写、用 `stop` 移除停用词 `the`。输入 `The QUICK` 时只输出 `quick`。若交换两个过滤器，`The` 会先通过区分大小写的停用词检查，最终输出 `the` 和 `quick`。

**ES `_analyze` 请求体**

```json
{
  "text": "The QUICK",
  "tokenizer": "whitespace",
  "filter": [
    "lowercase",
    {
      "type": "stop",
      "stopwords": [
        "the"
      ]
    }
  ]
}
```

**Hologres SQL**

```sql
SELECT TOKENIZE(
  'The QUICK',
  'whitespace',
  '{"tokenizer":{"type":"whitespace"},"filter":["lowercase",{"type":"stop","stop_words":["the"]}]}'
);
```

### 2.10 ES multi-fields 的处理

ES 可以为同一个源字段同时建立 `title`、`title.keyword`、`title.ik` 等多个索引视图。对同一个普通文本值应用多套 analyzer 时，Hologres 普通文本列仍受单全文索引限制；2.5 的 JSONB 多索引方案适用于不同路径上的值。按字段用途选择：

- `title.keyword` 仅用于原始整值过滤、聚合或排序：仅当普通列的值与子字段按 normalizer 产生的词项一致，且保留了 `ignore_above` 等索引资格时，才直接使用该列。否则保留原值用于返回，另用规范化且可检索的值过滤、分组和排序，见 2.3 及附录 A。
- 同一个源值确实需要多个全文 analyzer：在数据模型中增加物理副本列，例如 `title_standard`、`title_ik`，分别建全文索引，并在写入链路保持同步。
- 不要把 ES 的 `.keyword` 自动翻译为 `TEXT_SEARCH(..., mode => 'term')`。前者通常表示原始整值字段，后者表示“精确索引 token”，两者只有在 keyword 分词和规范化配置完全一致时才等价。

完整的 Mapping、DDL 和写入派生示例见附录 A。

## 附录 A：端到端 Mapping 转换示例

**ES Mapping**

```json
{
  "mappings": {
    "dynamic": false,
    "properties": {
      "status": {
        "type": "keyword",
        "ignore_above": 64
      },
      "fullText": {
        "type": "text",
        "analyzer": "ik_smart"
      },
      "error": {
        "type": "text",
        "index": false
      },
      "attributes": {
        "type": "nested",
        "properties": {
          "name": {
            "type": "keyword"
          },
          "value": {
            "type": "keyword"
          }
        }
      },
      "comments": {
        "type": "nested",
        "properties": {
          "body": {
            "type": "text",
            "analyzer": "ik_smart"
          }
        }
      }
    }
  }
}
```

**示例前提。** 目标版本为 V5.1 及以上，业务用 ES `_id` 做幂等写入，只需返回已声明的字段。若要完整返回普通 ES 索引的 `_source`，还须按 2.1 保存 `dynamic: false` 下可能出现的未声明字段。`status` 为单值字符串，需要保留原文并按 ES 的 `ignore_above` 规则过滤。`attributes` 可包含多个对象，`comments` 有值时始终是单个对象，其 `body` 为单值字符串。写入端已确认这些形态；单凭 `nested` mapping 无法判断是对象还是数组。

**Hologres DDL**

```sql
CREATE TABLE mapped_documents (
  document_id    TEXT PRIMARY KEY,
  status         TEXT,
  status_indexed TEXT,
  full_text      TEXT,
  error          TEXT,
  attributes     JSONB,
  comments       JSONB
)
WITH (
  orientation = 'column',
  distribution_key = 'document_id'
);

ALTER TABLE mapped_documents
  ALTER COLUMN attributes SET (enable_columnar_type = ON);
ALTER TABLE mapped_documents
  ALTER COLUMN comments SET (enable_columnar_type = ON);

CREATE INDEX mapped_documents_full_text_ft
ON mapped_documents USING FULLTEXT (full_text)
WITH (
  tokenizer = 'ik',
  analyzer_params = '{"tokenizer":{"type":"ik","mode":"ik_smart","enable_lowercase":true}}',
  index_options = 'positions'
);

CREATE INDEX mapped_documents_comments_body_ft
ON mapped_documents USING FULLTEXT (comments)
WITH (
  jsonb_path = $$'body'$$,
  jsonb_path_match = 'exact',
  tokenizer = 'ik',
  analyzer_params = '{"tokenizer":{"type":"ik","mode":"ik_smart","enable_lowercase":true}}',
  index_options = 'positions'
);
```

**字段映射与写入规则**

- `_id` 写入 `document_id`，`fullText` 写入 `full_text`。`error` 按 `index: false` 仅保存原值。
- `status` 保存完整原值，供返回文档使用。写入时按源 ES 的长度口径判断：缺失、null 或超过 64 时将 `status_indexed` 写为 SQL NULL，其余写入原值。对 `status` 的 `term` 和 `exists` 查询使用 `status_indexed`。验证时至少包含恰好达到阈值和超过阈值的字符串，见 2.3。
- `attributes` 和 `comments` 原样写入各自的 JSONB 列。检索本例的 `comments.body` 使用与索引相同的路径，如 `TEXT_SEARCH(comments->'body', '全文检索') > 0`。

若目标版本低于 V5.1 且支持相应全文能力，可按 2.5 将正文物化为 `comments_body TEXT` 并建索引。若实际输入是对象数组，普通对象键路径无法逐项访问，即使在 V5.1 及以上也应按需求选模型：只需文档级词项召回时可物化文本；要求同一评论内匹配、严格的短语边界或逐评论评分时，将每条评论写入子表，按父文档 ID 汇总。
