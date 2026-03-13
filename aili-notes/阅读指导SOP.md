# AiLi Notes 阅读指导 SOP

本文档为 aili-notes 仓库的结构化阅读指南，按"先全局后局部、先独立后依赖"的原则组织，帮助读者在最短时间内建立完整认知。

---

## 阅读前须知

- 本仓库是一个 AI 资产库，包含 Prompts / Skills / Commands / Workflows 四类资产
- 核心产物是"CLAUDE.md 工厂系统"——一套两层架构的提示词生成体系
- 文件权威性规则（canonical source）：
  - Skills 正本在 `skills/` 目录，`workflows/.../skills/` 是部署路径示例，修改以正本为准
  - monitor command 正本在 `commands/coding/monitor-openspec-codex.md`，`workflows/` 下为指针文件
- OpenSpec 版本：当前使用 v1.2.0（OPSX 工作流），旧版 0.21.0 已废弃

---

## Phase 1: 项目全局（10 分钟）

目标：理解仓库定位、目录结构、整体边界。

| 顺序 | 文件 | 读什么 | 关注点 |
|------|------|--------|--------|
| 1 | `README.md` | 仓库定位 + 目录结构 + 四类资产说明 | 搞清楚 prompts / skills / commands / workflows 分别是什么 |
| 2 | `交接文档：CLAUDE.md 工厂系统` | 项目背景、架构决策、进度状态、踩坑记录 | 这是最关键的上下文文件，后续所有内容的"为什么"都在这里 |

读完这两个文件后，你应该能回答：
- 这个仓库解决什么问题？
- Layer 1 和 Layer 2 分别是什么？
- 单 Agent 和双 Agent 模式的区别？

---

## Phase 2: 工厂系统核心（20 分钟）

目标：理解 CLAUDE.md 的生成流程和产物规范。

| 顺序 | 文件 | 读什么 | 关注点 |
|------|------|--------|--------|
| 3 | `Layer1_MetaPrompt_claude-ai.md` | 元提示词全文（XML 格式） | Phase 1-4 的分步流程、ModeSelection 的单/双 Agent 判断条件、CoreRules |
| 4 | `Layer2_CLAUDE-md_Template_Example.md` | Layer 1 的示例输出 | 对照 Layer 1 的 Phase 3-4 规范，理解最终产物长什么样（n8n+飞书 case） |

读完后你应该能回答：
- 元提示词收集哪些信息？
- 生成的 CLAUDE.md 包含哪 8 个 section？
- 150 行上限 + @引用机制是怎么回事？

---

## Phase 3: 独立资产——Prompts（15 分钟）

目标：了解可直接复用的提示词模板。这部分与工厂系统无依赖，可独立使用。

### 3A: 研究类

| 顺序 | 文件 | 用途 |
|------|------|------|
| 5 | `prompts/research/AI辅助阅读/全局.md` | 论文交互式深度阅读助手（ArtiMind），分段阅读 + Q&A |
| 6 | `prompts/research/AI辅助阅读/框架.md` | 文献框架总结，提取核心要点输出结构化 Markdown |
| 7 | `prompts/research/AI辅助阅读/精读.md` | 精读笔记模板，六段式输出（概况/方法/内容/结论/创新/启示） |
| 8 | `prompts/research/文献检索.md` | CNKI + Web of Science 检索式生成 |

三个阅读提示词的关系：`全局.md`（交互式逐段读）> `框架.md`（结构化总结）> `精读.md`（笔记模板），按深度递进。

### 3B: 写作类

| 顺序 | 文件 | 用途 |
|------|------|------|
| 9 | `prompts/writing/高保真润色模拟器.md` | 学术论文润色（中文版） |
| 10 | `prompts/writing/High-Fidelity Polishing Simulator.md` | 同上英文版 |

### 3C: 通用模板

| 顺序 | 文件 | 用途 |
|------|------|------|
| 11 | `prompts/templates/AI明确需求.md` | 苏格拉底式对话澄清需求，DETAIL/BASIC 双模式 |

---

## Phase 4: 独立资产——Skills（15 分钟）

目标：理解 AI Agent 技能的定义规范和触发方式。

| 顺序 | 文件 | 用途 | 宿主 |
|------|------|------|------|
| 12 | `skills/code-polish/SKILL.md` | 代码重构标准化（多语言） | Claude Code |
| 13 | `skills/openspec-unblock-research/SKILL.md` | Supervisor 卡点研究 | Claude Code |
| 14 | `skills/openspec-change-interviewer/SKILL.md` | 采访式需求对齐 | Codex |
| 15 | `skills/openspec-feature-list/SKILL.md` | 生成 feature_list.json | Codex |

阅读要点：
- 每个 SKILL.md 的结构：触发条件 > 输入输出 > 执行步骤 > 约束
- code-polish 是通用技能，与 OpenSpec 无关
- 后三个是双 Agent 工作流的专用技能，依赖 OpenSpec 体系

如需查看 references 子文件，按 SKILL.md 中的 @引用路径进入。

---

## Phase 5: 双 Agent 工作流（30 分钟）

目标：理解 Claude Code(Supervisor) + Codex(Worker) 的完整协作机制。这是本仓库最复杂的部分。

前置知识：确保已读完 Phase 2（Layer 1 的 ModeSelection）和 Phase 4（三个 OpenSpec skills）。

| 顺序 | 文件 | 读什么 | 关注点 |
|------|------|--------|--------|
| 16 | `workflows/claudecode_openspec_codex/如何使用.md` | 端到端操作手册 | OpenSpec @latest 安装 > OPSX 初始化 > MCP 设置 > Skills 部署 > 重复流程 |
| 17 | `workflows/claudecode_openspec_codex/CLAUDE.md` | Supervisor 的运行时规则 | 双账本机制、Worker 禁止清单、证据包结构、批量循环 + /compact 规则 |
| 18 | `workflows/claudecode_openspec_codex/project.md` | OpenSpec 项目配置模板 | tasks.md 格式规范 |
| 19 | `workflows/claudecode_openspec_codex/openspec-proposal.md` | 变更提案模板 | Codex prompt 中 Steps 6 之后的追加内容 |
| 20 | `commands/coding/monitor-openspec-codex.md` | 监工命令定义 | Supervisor 如何循环调度 Worker |

读完后你应该能画出这张流程图：

```
用户提需求 (Codex)
  -> $openspec-change-interviewer  （需求对齐）
  -> $openspec-feature-list        （生成 feature_list.json）
  -> /monitor-openspec-codex       （Claude Code 启动监督）
       -> 读 tasks.md，选下一个未完成任务
       -> 启动 Codex Worker 执行单个任务
       -> Worker 产出代码 + 验证包（auto_test_openspec/）
       -> Supervisor 通过 run.sh 验证 CLI；GUI 通过 playwright-mcp 执行 runbook DOM 查询
       -> PASS: 勾选 checkbox + 更新 feature_list + git commit + /compact 压缩 context
       -> FAIL: 重试（最多 MAX_ATTEMPTS 次）或标记 BLOCKED/MAXED
       -> 批量循环下一个任务，直到全部完成或依赖阻塞停止
```

阅读时注意以下架构要点（均已在文件中体现）：
- Supervisor 运行批量循环（非单任务单停），每完成一个 PASS 验收后执行 /compact 防 context 溢出
- GUI/MIXED 验证不使用可执行脚本，Supervisor 通过 playwright-mcp 执行 MCP runbook 中的 DOM 级断言（选择器+预期值）作为主判据，截图为辅
- OpenSpec 使用 OPSX 工作流（`/opsx:propose` 等），不依赖旧版 `openspec validate`
- change-interviewer 验证步骤有三级 fallback：OPSX > legacy 0.21.x > 手动检查

---

## Phase 6: 深挖参考文件（按需）

以下文件仅在需要修改或扩展对应功能时才需阅读：

| 文件 | 何时读 |
|------|--------|
| `skills/code-polish/references/*.md` | 需要了解特定语言的代码规范时 |
| `skills/openspec-unblock-research/references/` | 需要理解卡点研究的模板和示例时 |
| `skills/openspec-change-interviewer/references/doc-templates.md` | 需要了解采访输出的文档格式时 |

---

## 速查：按角色的最短路径

### 我只想用现成的提示词
Phase 1（README）-> Phase 3（Prompts），完毕。

### 我想给自己的项目生成 CLAUDE.md
Phase 1 -> Phase 2（Layer 1 + Layer 2），然后去 claude.ai 粘贴 Layer 1 元提示词开始对话。

### 我想搭建双 Agent 工作流
Phase 1 -> Phase 2 -> Phase 4 -> Phase 5，全部读完，然后按"如何使用.md"操作。

### 我想贡献/扩展这个仓库
全部读完，特别关注"交接文档"中的待处理项和踩坑记录。
