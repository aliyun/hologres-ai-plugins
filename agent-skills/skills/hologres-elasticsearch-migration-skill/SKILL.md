---
name: hologres-elasticsearch-migration-skill
description: >-
  将 Elasticsearch（ES）Mapping、Query DSL 和聚合迁移到 Hologres。适用于将 Mapping 转为建表和全文索引 DDL、将 DSL 转为查询已有表的 SQL、同时建模并迁移查询，以及审阅迁移后的语义、版本条件和执行计划。 Triggers: "ES 迁移到 Hologres", "Elasticsearch 迁移", "Mapping 转 DDL", "Query DSL 转 SQL", "Elasticsearch to Hologres migration", "convert ES mapping to DDL", "convert Elasticsearch DSL to SQL".
---

> **前置条件**：可根据用户提供的 Mapping、DSL、目标版本和表定义离线转换。迁移到已有表时，若还缺少列或索引定义，按[前置条件](references/preconditions.md)补齐。

> **最终交付协议**
> 1. 在输出交付物之前完成所有工具调用、任务清单更新和中间分析。
> 2. 工具调用结束后，一次性输出完整、自包含的交付物。
> 3. 将交付物作为本轮最后一段回复，输出后结束本轮。
> 4. 在最终回复中说明转换结论。存在可行写法时给出完整 SQL 和适用条件。
> 5. 如果交付后还需要调用工具，在工具调用全部结束后重新输出完整交付物。

# Elasticsearch 到 Hologres 迁移

依据迁移指南生成 Hologres DDL 和查询 SQL，说明哪些 Elasticsearch 语义可以保留，以及如何在目标实例验收。

## 输入参数

| 参数 | 适用场景 | 说明 |
| --- | --- | --- |
| ES Mapping | 全部 | 提供相关字段的 Mapping。使用自定义 analyzer 或 normalizer 时，附对应的 `settings.analysis`。 |
| ES 请求 | 转换查询 | 提供完整请求体，包括过滤、投影、排序、分页和聚合。 |
| 目标 Hologres 版本 | 全部 | 提供涉及能力的版本信息。缺少版本且影响写法时，说明候选写法的版本条件。 |
| 目标表列及索引 | 查询已有表 | 提供现有表和索引 DDL，或提供 Agent 能读取的带 Schema 表名。 |
| 写入形态及业务约束 | 建表或语义有差异时 | 确认主键用途、实际的单值或多值形态、`nested` 元素边界，以及允许的召回、排序和聚合差异。 |

## 调用注意事项

用户提供的材料足以确定目标表结构时，直接使用。请求涉及已有表且需要从目标实例补充结构时，按 [前置条件](references/preconditions.md) 获取列和索引，然后回到转换流程。生成的 DDL、查询 SQL 与核验语句作为交付物。

## 迁移流程

1. **选任务路径。** 读 [迁移流程](references/migration-workflow.md) 第 1 节和第 13 节，区分仅转换 Mapping、查询已有表和建表并转换查询。先确定必须保留的语义，再在可行写法中优先选择 HQE。
2. **核对字段与索引。** 用 [映射与索引](references/mapping-and-indexes.md) 选择目标列、Analyzer 和全文索引。查询已有表时，复用能满足请求的列和索引，只对影响本次请求的缺口给出 DDL。新建表时，说明字段映射和写入派生规则。
3. **按请求转换。** 选读 [查询谓词](references/query-predicates.md)、[评分与请求参数](references/scoring-and-request.md) 和 [聚合](references/aggregations.md)。按完整请求保留 hits 和聚合的作用域、排序和分页。同一请求拆成多条 SQL 时，说明如何使用同一数据快照保留结果一致性。按 [兼容性与版本](references/compatibility.md) 核实版本条件及能力边界。
4. **交付并给出核验方法。** 按 13.2–13.4 确定可以交付的 SQL、绑定参数及类型，以及请求级语义等级。用 [示例与验收](references/examples-and-validation.md) 核对业务结果和完整计划。已有目标实例计划时，报告执行引擎和全文谓词下推。已有候选 SQL、尚无完整计划时，标注“执行计划待验证”并给出核验 SQL。

## 执行指导

源 Mapping、DSL 和用户提供的目标 DDL 可并行读取。先对齐字段和索引，再生成查询谓词、评分、聚合与绑定参数。按需要读取对应章节，最后依次检查请求语义、版本条件和执行证据。

## Failure handling

| 场景 | 处理方式 |
| --- | --- |
| 缺少决定语义的输入 | 指出具体字段和缺项。成立条件明确时给条件方案及核实方法。 |
| 已有表缺少必要列或索引 | 说明影响，给出满足本次请求的 DDL 与写入条件。 |
| 无法完整保留请求语义 | 按 13.4 判级。近似方案给出差异、触发条件和验收方法。判为 `unsupported` 时指出 DSL 节点和缺失能力。 |
| 实例元数据读取不可用 | 按 [前置条件](references/preconditions.md) 报告缺失项，使用用户提供的 DDL 或给出待核实条件。 |

## References

| 主题 | 文件 |
| --- | --- |
| 离线输入、线上元数据复用 | [preconditions.md](references/preconditions.md) |
| 任务入口、Agent 转换约定、调用示例（第 1、13 节，附录 B） | [migration-workflow.md](references/migration-workflow.md) |
| 类型、全文索引、Analyzer、`nested` 和建表示例（第 2 节，附录 A） | [mapping-and-indexes.md](references/mapping-and-indexes.md) |
| 全文、标量和布尔谓词（第 3–6 节） | [query-predicates.md](references/query-predicates.md) |
| 多字段、组合评分、重排与请求参数（第 7–9 节） | [scoring-and-request.md](references/scoring-and-request.md) |
| 聚合、分桶与返回结构（第 10 节） | [aggregations.md](references/aggregations.md) |
| BM25 差异、能力边界与版本（第 11、12、16 节） | [compatibility.md](references/compatibility.md) |
| 查询示例、语义验收与执行计划（第 14、15 节） | [examples-and-validation.md](references/examples-and-validation.md) |

## 注意事项

- 按 13.4 对请求实际使用的结果判级。`exact` 要求所需条件均已核实。分词、排序规则或完整 `_source` 的保留条件仍需核实时，给出 `conditional` 及核实方法。涉及 `keyword` 的 Top-K 或分页时，按 [第 9 节](references/scoring-and-request.md#9-request-level-parameters) 核实排序规则。停用词、大小写等 Analyzer 配置以实际设置和指南证据为准。
- 对查询文本和过滤值使用绑定参数，从可信 Schema 选择标识符。按 13.3 处理要求为 SQL 常量的全文检索配置。
- 分别核对结果语义和完整执行计划。给出的 `EXPLAIN` 使用代入样例参数的完整查询。执行引擎及下推情况以目标实例计划为依据。
