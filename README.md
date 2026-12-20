# Memory Nexus

面向 AI 编程助手的本地长期记忆服务，通过 MCP 提供检索、维护、关联与恢复工具。

系统将记忆存放在本地 Markdown 文件与元数据索引中，写入前查重，冲突时按 ADD / UPDATE 处理，删除进入回收站，并在巩固与迁移前创建 zip 快照。

设计参考了以下开源项目：

| 来源 | 参考机制 |
|------|---------|
| [mem0](https://github.com/mem0ai/mem0) | 抽取到巩固的两阶段管线；ADD / UPDATE 冲突处理 |
| [Letta/MemGPT](https://www.letta.com/blog/agent-memory) | 分层记忆（常驻核心记忆与外置归档记忆）与自编辑工具 |
| [Zep/Graphiti](https://github.com/getzep/graphiti) | 双时间轴（created / updated / last_used）与生命周期状态 |
| [claude-mem](https://docs.claude-mem.ai/introduction) | 会话末语义压缩与可检索的持久上下文 |

## 架构

```
L1  MEMORY.md      分组路由表，由宿主在每次会话注入（核心记忆，由引擎重写保持精简）
L2  index.json     全库元数据索引（type / tags / links / importance / 时间戳 / 使用计数）
L3  *.md           单条事实文件；按需加载，支持 BM25 中英混合检索

_backups/          巩固与迁移前自动创建的 zip 快照，保留 10 份
_trash/            软删除回收站，可通过 memory_restore 恢复
```

## MCP 工具（12 个）

`memory_search`（BM25 + 重要度 + 新鲜度 + 使用度，跨项目检索，命中自动计数）·
`memory_read` · `memory_write`（校验 / 原子写 / 入索引 / 刷新路由表 / 凭据警告）·
`memory_update` · `memory_delete`（软删除）· `memory_restore` ·
`memory_link`（双向关联）· `memory_graph`（BFS 关联图展开）·
`memory_stats`（健康检查）· `memory_consolidate`（巩固管线）·
`memory_backup` · `memory_projects`

## 命令

`/memory-search` 检索 · `/memory-stats` 检查 · `/memory-consolidate` 巩固

## 技能

`skills/memory-nexus/SKILL.md`：记忆工程规范，包括五种记忆类型判定、禁记清单、写入前查重、会话末捕获、巩固节奏与检索失败处理。

## 首次迁移

```bash
python assets/migrate_v1.py --dry-run   # 预览，自动创建只读备份
python assets/migrate_v1.py             # 写入：补全 28 条记忆元数据，重建索引与路由表
```

## 依赖

Python 3.10+、PyYAML（无其他第三方依赖）。可通过 `MEMORY_NEXUS_ROOT` 环境变量指定记忆根目录。

## 许可

MITNC-1.0（SPDX：`LicenseRef-MITNC-1.0`，source-available，非 OSI 开源）— 见 [LICENSE](LICENSE)。该许可在 MIT 条款基础上排除了 Anthropic, PBC 及其关联方；参考项目与外部依赖仍适用各自许可，本仓库不包含它们的源码。
