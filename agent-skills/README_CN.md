# Hologres Agent Skills

一个交互式安装器，用于将 Hologres AI Agent 技能分发到各类 AI 编程工具。

## 包含的技能

| 技能 | 依赖 | 说明 |
|------|------|------|
| `hologres-cli` | — | 教会 AI Agent 如何使用 Hologres CLI 工具 — 命令用法、安全特性、输出格式处理和最佳实践 |
| `hologres-query-optimizer` | `hologres-cli` | 使 AI Agent 能够分析和优化 Hologres SQL 查询执行计划 |
| `hologres-slow-query-analysis` | `hologres-cli` | 使 AI Agent 能够通过 `hologres.hg_query_log` 系统表诊断慢查询和失败查询 |
| `hologres-schema-generator` | `hologres-cli` | Hologres DDL 建表专家 — 存储格式选择、索引配置、分区表设计、数据类型推荐 |
| `hologres-elasticsearch-migration-skill` | — | 将 Elasticsearch Mapping 和 Query DSL 转为 Hologres DDL 和 SQL，并给出语义和执行计划核验方法 |
| `hologres-privileges` | `hologres-cli` | Hologres 权限管理 — 基于 PostgreSQL 标准 GRANT/REVOKE 授权模型的细粒度访问控制 |
| `hologres-uv-compute` | `hologres-cli` | 基于 Dynamic Table + RoaringBitmap 的实时 UV/PV 去重计算方案 |
| `hologres-bsi-profile-analysis` | `hologres-cli` | 基于 BSI（位切片索引）的用户画像分析 — 标签计算、人群圈选、GMV 分析 |
| `hologres-ad-campaign` | `hologres-cli` | 基于 AI Function 的广告素材生成与投放分析 — 视频合成、虚拟投放模拟、Dynamic Table 实时 ROI 分析 |
| `hologres-instance-health-analyse` | `hologres-cli` | 实例健康诊断与巡检 — Warehouse 资源巡检、报错归类分析、CPU/内存慢查询分析、结构化诊断报告 |
| `hologres-diagnosis-cpu` | `hologres-cli` | CPU 异常诊断 — 四象限归因分析（宏观定性 / Worker-Shard 分布定位 / 查询归因 / 后台任务干扰），输出结构化诊断报告与治理行动清单 |
| `hologres-diagnosis-memory` | `hologres-cli` | 内存异常诊断 — OOM / 持续高位 / Worker 倾斜 / 泄漏归因，沿 Query 主线 / 倾斜主线 / Write 后台主线 / System 元数据主线四大维度自动下钻，输出结构化诊断报告与治理行动清单 |
| `hologres-daily-report` | `hologres-cli` | 运维诊断日报 — 输出"诊断结论 + 根因解释 + 行动建议"型每日巡检报告，覆盖实例健康、可用性、计算资源、SQL 性能、成本治理、容量预测六大维度 |
| `hologres-knowledge-base` | `hologres-cli` | 检索与 RAG 知识库 — 全文倒排索引（Tantivy + BM25）、HGraph 向量索引、单条 SQL 内完成向量 + BM25 + 标量混合检索；embedding 可走服务端 `ai_gen()` 或客户端 `holo-search-sdk` |

> 选中的技能若在表中列出了 `hologres-cli` 依赖，请一并安装。Elasticsearch 迁移技能可根据提供的文件和目标版本离线生成 DDL 和 SQL。

## 支持的 AI 工具

Claude Code、OpenClaw、Cursor、Codex、OpenCode、GitHub Copilot、Qoder、Trae

## 快速开始

### 通过 uvx 安装（推荐）

```bash
# 无需预安装，直接运行
uvx hologres-agent-skills
```

### 通过 pip 安装

```bash
pip install hologres-agent-skills
hologres-agent-skills
```

### 从源码安装（开发模式）

```bash
cd agent-skills
uv sync
uv run hologres-agent-skills
```

## 使用方式

安装器会引导你完成以下交互流程：

1. **选择工具** — 选择要安装技能的 AI 编程工具
2. **确认路径** — 确认安装目录
3. **选择技能** — 勾选一个或多个技能
4. **完成** — 技能文件被拷贝到对应工具的技能目录

```
$ hologres-agent-skills

🚀 Hologres Agent Skills Installer
==================================================

📋 Select tool to install to:
? Select one tool: Claude Code

📁 Project root: /path/to/your/project
   (Skills will be installed under .claude/skills)
? Install skills to this directory? Yes

📦 Select skills to install:
? Select skills:
  ● hologres-cli
  ● hologres-query-optimizer
  ● hologres-slow-query-analysis
  ● hologres-schema-generator
  ○ hologres-elasticsearch-migration-skill
  ● hologres-privileges
  ● hologres-uv-compute
  ● hologres-bsi-profile-analysis
  ● hologres-ad-campaign
  ● hologres-instance-health-analyse
  ● hologres-diagnosis-cpu
  ● hologres-diagnosis-memory
  ● hologres-daily-report
  ● hologres-knowledge-base

✨ Installation complete
```

## 开发

### 构建与发布到 PyPI

```bash
cd agent-skills

# 仅构建（产物在 dist/ 目录）
python upload_to_pypi.py --build

# 上传到 TestPyPI（验证）
export TEST_PYPI_TOKEN="pypi-xxx"
python upload_to_pypi.py --test

# 上传到正式 PyPI
export UV_PUBLISH_TOKEN="pypi-xxx"
python upload_to_pypi.py --publish

# 指定版本号并发布
python upload_to_pypi.py --publish --version 0.2.0
```

### 发布到 ClawHub (OpenClaw Skill 市场)

将技能发布到 [ClawHub](https://clawhub.ai) 公共技能市场：

```bash
cd agent-skills

# 前置条件
npm i -g clawhub
clawhub login

# 发布全部技能
python publish_to_clawhub.py

# 发布指定技能
python publish_to_clawhub.py --skill hologres-cli

# 预览模式（不实际发布）
python publish_to_clawhub.py --dry-run

# 自动递增 patch 版本后发布
python publish_to_clawhub.py --bump

# 指定版本号
python publish_to_clawhub.py --version 1.2.0

# 使用组织名发布
python publish_to_clawhub.py --owner holomcp
```

### 发布到 Aone (contextlab) 平台

将单个技能发布到 Aone 平台：

```bash
cd agent-skills

# 设置认证 Token
export AONE_TOKEN=<your-token>

# 发布全部技能
python publish_to_aone.py

# 发布指定技能
python publish_to_aone.py --skill hologres-cli

# 预览模式（不实际发布）
python publish_to_aone.py --dry-run

# 自动递增 patch 版本后发布
python publish_to_aone.py --bump

# 指定版本号
python publish_to_aone.py --version 1.2.0
```

### Catalog 一致性校验

Skill 名字在 **5 个 catalog 文件**里重复维护（installer + 4 个 README）。每加一个新 skill，
5 处都要更新，否则 `uvx hologres-agent-skills` 用户看不到也装不上。校验脚本可以提前发现 drift：

```bash
# 独立运行（drift 时退出码 1，干净时退出码 0）
python agent-skills/tests/test_catalog_consistency.py

# 或走 pytest
pytest agent-skills/tests/test_catalog_consistency.py -v
```

#### 安装到本地 pre-commit hook（可选，推荐）

仓库自带一个 pre-commit 钩子 [`.githooks/pre-commit`](../.githooks/pre-commit)，先转发用户
全局的 pre-commit（例如阿里 AccessKey 扫描），再跑 catalog 校验。每次 clone 后一次性激活：

```bash
git config --local core.hooksPath .githooks
```

卸载：`git config --local --unset core.hooksPath`。

> **为什么要包装一层？** 当全局设了 `core.hooksPath`（例如阿里 AK 扫描默认安装在
> `~/.aliyunAKScanHook/hooks`），仓库本地 `.git/hooks/` 就会被忽略。我们把
> `core.hooksPath` 指到仓库内的 `.githooks` 目录，并在包装脚本里显式再调用一次全局
> 钩子，AK 扫描就不会丢。

### 项目结构

```
agent-skills/
├── skills/                          # 源技能文件
│   ├── hologres-cli/
│   ├── hologres-query-optimizer/
│   ├── hologres-slow-query-analysis/
│   ├── hologres-schema-generator/
│   ├── hologres-elasticsearch-migration-skill/
│   ├── hologres-privileges/
│   ├── hologres-uv-compute/
│   ├── hologres-bsi-profile-analysis/
│   ├── hologres-ad-campaign/
│   ├── hologres-instance-health-analyse/
│   ├── hologres-diagnosis-cpu/
│   ├── hologres-diagnosis-memory/
│   ├── hologres-daily-report/
│   └── hologres-knowledge-base/
├── src/
│   └── holo_plugin_installer/
│       ├── __init__.py
│       └── main.py
├── pyproject.toml
├── MANIFEST.in
├── upload_to_pypi.py
├── publish_to_aone.py
├── README.md
└── README_CN.md
```

## 许可证

[Apache License 2.0](../LICENSE) — Copyright 2026 Alibaba Cloud
