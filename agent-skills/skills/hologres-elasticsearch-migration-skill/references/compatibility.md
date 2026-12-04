## 11. BM25 分数差异

不要把“召回结果等价”误认为“分数数值相同”。即使 query 和 analyzer 一致，ES 与 Hologres 的 `_score` / `TEXT_SEARCH` 仍可能不同，原因包括：

- analyzer、停用词、stemming、同义词和 token position 不同；
- ES 和 Hologres 的文档集合、deleted doc 统计和 shard 划分不同；
- Hologres V5.0 之前或默认配置下，BM25 统计可能是文件级，同一 shard 的不同文件分数不完全可比；
- 字段 boost、norm、similarity 参数和 compound query 评分模型不同；
- 多字段查询在 Hologres 中由多个独立分数组合，而不是 ES 原生 multi-match scorer。

在 Hologres V5.0 及以上版本，如果业务按 BM25 分数排序，且对评分准确度要求较高，建议在数据库级别将统计范围设为 `shard`。将下例中的 `your_database` 替换为目标数据库名。设置对该数据库的新连接生效。

**Hologres SQL**

```sql
ALTER DATABASE your_database SET hg_text_search_bm25_statistics_level = 'shard';
```

它聚合同一 Hologres shard 内参与统计的数据文件和内存索引，使 shard 内分数更可比。默认值仍是 `file`，当前可用统计范围为 `file` 和 `shard`。该设置影响实际消费分数的查询。文件范围、分区裁剪和 shard 布局的变化都可能影响得分，与 ES 的分数和排序仍需分别验收。

迁移验收应分两层：

1. 先验证命中文档集合、布尔边界和 NULL 行为；
2. 再用 NDCG、Recall@K、人工标注等指标验证排序，不用“分数必须相等”作为目标。

## 12. 不可直接转换的能力

以下 DSL 不应由 Agent 静默生成一个看似可运行的 `TEXT_SEARCH`：

| 能力 | 原因 | 推荐处理 |
| --- | --- | --- |
| `nested` | 多个条件可能要求命中同一元素 | 父文档精确过滤、逐元素展开与子表按 2.4、10.6 选择；普通字符串路径索引不保证多元素关联或评分 |
| parent/child | 要求跨文档关系和 score mode | 关系表 JOIN/EXISTS，并专项定义分数聚合 |
| span / intervals | 词序、间隔、排除及组合会改变命中 | 简单词项近邻可表达为 `TEXT_SEARCH(body,'machine learning',mode=>'phrase',options=>'slop=2;') > 0`。核对位置、顺序与间隔；只覆盖近似需求时须显式标记。要求原语义而无法保留（如嵌套 span、位置排除）时拒绝转换 |
| 逐行搜索串 | `TEXT_SEARCH(body,title)` 要求每行使用不同查询文本 | 拒绝；只支持请求级常量或绑定参数 |
| payload query/score | 依赖逐词 posting payload | 拒绝生成等价 HQE SQL |
| percolate | 要用传入文档匹配已存储的查询 | 拒绝生成等价 HQE SQL |
| highlight | ES 的 `highlight.<字段名>` 返回带标记的片段数组，只有一个片段时也保留数组结构 | 必须返回高亮结果时，拒绝生成等价 HQE SQL |
| script query / script score | 任意脚本执行环境不同 | 翻译到受控 SQL 表达式 allowlist，无法翻译则拒绝 |
| geo queries | 取决于坐标和几何模型 | 已建模的平面点按下例生成矩形过滤；球面距离、跨经线和复杂形状需专项迁移 |
| kNN | 需明确向量类型、距离和候选策略 | 同维度稠密 `real[]` 的精确 L2 Top-K 用 `ORDER BY euclidean_distance(embedding, $1::real[]), id LIMIT $2`。此写法不复现 ES ANN 候选选择或返回的相关性分数；要求这些行为时另行设计 |
| RRF（倒数排名融合） | 依赖各路检索各自的候选窗口和名次 | 先分别生成各路排名，再按源配置合并同一文档的倒数排名得分。无法还原所需候选或名次时，拒绝等价转换 |

**平面矩形包含点。** 对单值点的有限数值坐标 `x`、`y`，若矩形与坐标轴平行且包含边界，优先生成两个数值范围谓词。参数按各轴下界、上界传入。经纬度框跨越 ±180° 时经度范围会分成两段，不能套用单段 BETWEEN。

例如，ES 的 location 映射为笛卡尔 shape，实际值均为点；目标列 x、y 保存其坐标。

**ES Query DSL**

```json
{
  "shape": {
    "location": {
      "shape": {
        "type": "envelope",
        "coordinates": [
          [
            2,
            2
          ],
          [
            6,
            1
          ]
        ]
      },
      "relation": "intersects"
    }
  }
}
```

**Hologres SQL**

```sql
WHERE x BETWEEN 2 AND 6
  AND y BETWEEN 1 AND 2
```

如果使用近似转换，输出必须包含：近似点、可能漏召回/多召回的条件、是否需要 recheck、验收方法。不能只写“基本等价”。

## 16. 版本速查

| 能力 | 版本/状态 |
| --- | --- |
| FULLTEXT / TEXT_SEARCH 基础能力 | Hologres V4.0+ |
| 实时索引约 1 秒异步刷新 | V4.0.8+ |
| IK、Ngram、Pinyin | V4.0.9+ |
| `index_options` | V4.1.9+ |
| fuzzy 模式与 fuzzy options | V4.2+ |
| 单个 `TEXT_SEARCH` 的 `minimum_should_match` 词项门槛 | V5.0 可用，见 4.2。ES `bool.should` 的独立子句门槛见 6.2 |
| `IS TRUE` / `IS FALSE` 的 HQE 改写 | V5.0.0 起默认开启，见 10.3 |
| JSONB 字符串路径全文索引 | V5.1 起支持同一 JSONB 列建多个 subpath 全文索引 |
| `shingle` token filter | 在 Hologres V5.1 实例上，使用下方 SQL 确认是否支持 `shingle` |
| shard 级 BM25 统计 | V5.0 可用，默认 `file`。数据库级配置与适用场景见第 11 节 |
| `natural_language` 单词/短语前缀（`"..."*`） | V5.0 可用 |
| `fuzzy_match_prefix` 选项 | V5.0 可用 |
| `search_analyzer_params` 索引参数 | V5.0 可用 |
| 一个全文索引覆盖多个物理列、一个普通文本列建多个全文索引 | 当前不支持 |
| global BM25 统计 | 尚不可用 |

**Hologres SQL（检查 shingle 能力）**

```sql
SELECT TOKENIZE(
  'red fox', 'whitespace',
  '{"tokenizer":{"type":"whitespace"},"filter":[{"type":"shingle","output_unigrams":false}]}'
);
```

支持该配置时，返回一个词项 `red fox`。
