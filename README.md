# DeepResearch Skill

Systematic multi-phase deep research framework for AI agents with multi-agent orchestration, external tool integration, and knowledge persistence.

## 概述

DeepResearch 是一个通用的深度研究技能，支持对任意事物进行系统性、多阶段、多角色的深度调研。

## 核心特性

- **5 阶段递进式研究框架**：知识侦察 → 广度探索 → 假设构建 → 深度验证 → 综合输出
- **3 个深度级别**：standard (2-3分钟) / deep (5-10分钟) / exhaustive (10-20分钟)
- **多 Agent 并行**：复用 ClaudeResearcher、GeminiResearcher、CodexResearcher、GrokResearcher
- **外部工具集成**：BrightData、Apify、NotebookLM、Fabric、Council、FirstPrinciples
- **知识持久化**：自动写入 Zettelkasten 知识库和文件系统
- **本地文件支持**：可指定本地文件/目录作为研究来源

## 使用方式

```bash
# Standard 模式（快速）
"deep research standard Kubernetes 架构"

# Deep 模式（默认）
"deep research AI Agent 设计模式"

# Exhaustive 模式（深度迭代验证）
"exhaustive research 区块链技术演进" --sources ~/Documents/papers/

# Interactive 模式（阶段间暂停确认）
"deep research 量子计算应用" --interactive
```

## 参数说明

- **topic**: 研究主题（必需）
- **depth**: standard / deep / exhaustive（默认 deep）
- **sources**: 本地文件/目录路径（可选）
- **interactive**: true/false - 阶段间暂停等待用户确认（默认 false）
- **language**: 输出语言（默认：中文为主，专业术语英文）

## 架构

### 5 阶段研究流程

| 阶段 | 核心动作 | 关键来源 |
|------|---------|---------|
| 1️⃣ 知识侦察 | 查已有知识 + 扫描本地文件 | KnowledgeManager, Documents, NotebookLM, 用户文件 |
| 2️⃣ 广度探索 | 多Agent并行 + MCP按需 | 4个Researcher, BrightData, Apify |
| 3️⃣ 假设构建 | 提取洞察 + 深度思考 | Fabric, BeCreative |
| 4️⃣ 深度验证 | 定向深挖 + 辩论 + 根因分析 | Council, FirstPrinciples, 定向搜索 |
| 5️⃣ 综合输出 | 报告 + 持久化 | Zettelkasten, 文件系统 |

### 深度级别对比

| 阶段 | standard | deep | exhaustive |
|------|----------|------|-----------|
| Phase 1 知识侦察 | ✅ 快速查询 | ✅ 深度扫描 | ✅ 穷尽式搜索 |
| Phase 2 广度探索 | ✅ 2 Agent | ✅ 4 Agent + MCP | ✅ 9 Agent + 全部MCP |
| Phase 3 假设构建 | ❌ 跳过 | ✅ 单轮 | ✅ 多轮 |
| Phase 4 深度验证 | ❌ 跳过 | ✅ 单轮验证 | ✅ 迭代验证(2-3轮) |
| Phase 5 综合输出 | ✅ 简报 | ✅ 完整报告 | ✅ 完整报告+知识图谱 |

## 数据来源矩阵

| 来源类型 | 具体工具 | 何时启用 |
|---------|---------|---------|
| 知识库 | KnowledgeManager (Zettelkasten) | 始终（Phase 1） |
| 本地文件 | 用户指定 + Documents 技能 | 用户传入时 |
| Web 搜索 | 4个Researcher Agent | 始终（Phase 2） |
| 深度抓取 | BrightData (4层递进) | 受保护页面时 |
| 社交/商业 | Apify (9个Actor) | 涉及社媒/商业时 |
| 文档笔记本 | NotebookLM | 有相关Notebook时 |
| 内容分析 | Fabric (240+模式) | Phase 3 提取洞察 |
| AI CLI | AiCliRouter | 多模型分析时 |
| 辩论 | Council | Phase 4 假设验证 |
| 根因分析 | FirstPrinciples | Phase 4 深度理解 |
| 深度思考 | BeCreative | Phase 3 假设构建 |

## 文件结构

```
DeepResearch/
├── SKILL.md                    # 路由表 + 触发词
├── ResearchFramework.md        # 5阶段框架详细说明
├── SourceMatrix.md             # 数据来源矩阵和编排规则
├── HypothesisProtocol.md       # 假设构建与验证方法论
├── OutputFormat.md             # 报告模板和输出格式
└── Workflows/
    ├── Standard.md             # standard 模式 (Phase 1→2→5)
    ├── Deep.md                 # deep 模式 (Phase 1→2→3→4→5)
    └── Exhaustive.md           # exhaustive 模式 (Phase 1→2→3→4↺→5)
```

## 输出示例

研究报告包含：
- 📋 执行摘要（3-5句话）
- 🔍 研究背景
- 📊 关键发现（含置信度和证据链）
- ⚖️ 竞争假设分析（deep/exhaustive）
- 🎯 结论与建议
- 🔮 后续研究方向
- 📚 来源清单（已验证URL）

自动持久化到：
- `~/.claude/History/research/YYYY-MM-DD_{topic}/` - 研究报告和过程记录
- `~/Knowledge/` - Zettelkasten 知识库（Literature/Permanent/Index Notes）

## 设计原则

1. **假设驱动**: 基于 Analysis of Competing Hypotheses (ACH) 方法论
2. **多源验证**: 跨来源交叉验证，标注可信度和独立性
3. **迭代收敛**: exhaustive 模式支持多轮验证直到假设收敛
4. **知识复用**: 优先查询已有知识，避免重复研究
5. **健康优先**: 输出中文为主，专业术语保留英文

## 依赖技能

- KnowledgeManager - Zettelkasten 知识库管理
- Documents - PDF/DOCX/PPTX 处理
- Fabric - 240+ 分析模式
- Council - 多角色辩论系统
- FirstPrinciples - 根因分析
- BeCreative - 扩展思考
- BrightData - 深度网页抓取
- Apify - 社交媒体和商业数据
- NotebookLM - 文档驱动问答

## 版本信息

- **版本**: 1.0.0
- **创建日期**: 2026-02-09
- **作者**: starlink-awaken
- **License**: MIT

## 贡献

欢迎提交 Issue 和 Pull Request！

## 致谢

基于 Anthropic 的 Claude 4.x Best Practices 和 PAI 技能生态系统构建。
