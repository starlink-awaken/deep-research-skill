# DeepResearch 输出格式规范

本文档定义了 DeepResearch skill 的输出格式、报告模板和知识持久化规则。

---

## 输出语言规范

### 主体语言
- **中文**：所有分析、结论、建议使用中文表述
- **清晰性优先**：使用简洁明了的语言，避免冗长和模糊表述

### 专业术语处理
- **首次出现**：英文术语（中文释义）
  - 例：Competitive Hypothesis Analysis（竞争假设分析）
- **后续出现**：可使用英文缩写或术语
- **技术概念**：保留原文以确保准确性

### 特殊内容
- **代码/命令**：完全使用英文
- **引用文献**：保留原文语言
- **URL**：保留原始格式
- **变量/参数**：使用英文命名

---

## 研究报告模板

### 标准模板结构

```markdown
# [研究主题] — 深度研究报告

**研究深度**: standard / deep / exhaustive
**研究日期**: YYYY-MM-DD
**耗时**: X 分 Y 秒
**来源数量**: N 个独立来源
**研究者**: DeepResearch Agent

---

## 📋 执行摘要

[3-5 句话概括核心发现和建议]
[这段内容将驱动 voice 输出，需要简洁有力]
[包含：研究问题、主要发现、核心结论、关键建议]

---

## 🔍 研究背景

### 研究问题
[明确的研究问题陈述]
- **主要问题**：[核心研究问题]
- **子问题**：[分解的具体问题]
- **研究范围**：[时间、地域、领域等限定]

### 已有知识 (Phase 1: Knowledge Base)
[从知识库和本地文件中获取的已有认知]
- **相关 Zettelkasten 笔记**：[链接]
- **历史研究**：[相关过往研究]
- **本地文档**：[相关文件路径]
- **知识空白**：[识别出需要通过 web search 填补的空白]

---

## 📊 关键发现

### 发现 1: [简明扼要的标题]
- **结论**: [一句话核心结论]
- **置信度**: 高 / 中 / 低
- **支持证据**: 
  - [来源1]：[具体论据]
  - [来源2]：[具体论据]
- **反面证据**: [如有不同观点或相反证据]
- **影响**: [这个发现的实际意义]

### 发现 2: [标题]
[同上结构]

### 发现 3: [标题]
[同上结构]

[根据研究深度，包含 3-15 个关键发现]

---

## ⚖️ 竞争假设分析 (ACH)

> **仅适用于**: deep 和 exhaustive 模式

### 研究假设

#### 假设 H1: [假设描述]
- **初始置信度**: X%
- **最终置信度**: Y%
- **支持证据**:
  - E1: [证据描述] — 权重：高/中/低
  - E2: [证据描述] — 权重：高/中/低
- **反对证据**:
  - E3: [证据描述] — 权重：高/中/低
- **翻转条件**: [什么新证据或情况会改变这个假设]

#### 假设 H2: [假设描述]
[同上结构]

### 假设-证据诊断矩阵

| 证据 | 来源 | H1 | H2 | H3 | 证据可信度 | 诊断价值 |
|------|------|----|----|----|-----------| ---------|
| E1: [描述] | [来源] | ++ | - | 0 | 高 | 高 |
| E2: [描述] | [来源] | + | ++ | - | 中 | 中 |
| E3: [描述] | [来源] | - | + | ++ | 高 | 高 |

**符号说明**:
- `++` : 强烈支持
- `+`  : 支持
- `0`  : 中性/不相关
- `-`  : 反对
- `--` : 强烈反对

### 迭代分析记录 (exhaustive only)

**Round 1**: [初始假设和证据]
**Round 2**: [新证据导致的假设调整]
**Round 3**: [进一步的证据收集和分析]

---

## 🎯 结论与建议

### 核心结论

按重要性和置信度排序：

1. **[结论1]** — 置信度：高/中/低
   - 支持理由：[简要说明]
   - 实际意义：[影响分析]

2. **[结论2]** — 置信度：高/中/低
   - 支持理由：[简要说明]
   - 实际意义：[影响分析]

3. **[结论3]** — 置信度：高/中/低
   - 支持理由：[简要说明]
   - 实际意义：[影响分析]

### 行动建议

**立即行动** (高优先级):
1. [具体可执行的建议]
2. [具体可执行的建议]

**短期行动** (中优先级):
1. [具体可执行的建议]
2. [具体可执行的建议]

**长期规划** (低优先级):
1. [具体可执行的建议]
2. [具体可执行的建议]

### 风险与不确定性

**高不确定领域**:
- [明确标注哪些方面证据不足或结论不确定]
- [说明需要额外验证的内容]

**潜在风险**:
- [识别出的风险因素]
- [缓解建议]

**假设前提**:
- [本研究基于的关键假设]
- [假设不成立时的影响]

---

## 🔮 后续研究方向

识别出的知识空白和建议的后续研究问题：

1. **[研究方向1]**
   - 现有空白：[描述]
   - 研究价值：[说明]
   - 建议方法：[如何研究]

2. **[研究方向2]**
   - 现有空白：[描述]
   - 研究价值：[说明]
   - 建议方法：[如何研究]

[根据研究深度，包含 1-8 个后续方向]

---

## 📚 来源清单

### 主要来源 (Primary Sources)

1. **[来源标题]**
   - URL: [验证通过的链接]
   - 类型: 学术论文 / 技术文档 / 新闻报道 / 行业报告
   - 可信度: 高 / 中 / 低
   - 时效性: 最新 / 近期 / 过时
   - 引用次数: [在报告中被引用的次数]

2. **[来源标题]**
   [同上结构]

### 次要来源 (Secondary Sources)

[背景信息、补充资料等]

### 无法验证的来源

- [来源] — 原因：[404 / 访问限制 / 内容不匹配]

---

## 📊 研究元数据

```json
{
  "topic": "[研究主题]",
  "depth_level": "standard/deep/exhaustive",
  "start_time": "YYYY-MM-DD HH:MM:SS",
  "end_time": "YYYY-MM-DD HH:MM:SS",
  "duration_seconds": 0,
  "source_count": 0,
  "hypothesis_count": 0,
  "evidence_count": 0,
  "confidence_score": 0.0,
  "knowledge_base_used": true/false,
  "web_search_used": true/false
}
```

---

## 🎯 COMPLETED

[12 字以内的研究成果总结，用于 voice 输出]
```

---

## 不同深度级别的输出差异

### 对比表格

| 报告部分 | standard (15分钟) | deep (30-45分钟) | exhaustive (60-90分钟) |
|---------|------------------|-----------------|----------------------|
| **执行摘要** | ✅ 3句话 | ✅ 5句话 | ✅ 5句话 + 关键数据 |
| **研究背景** | ✅ 简要问题陈述 | ✅ 详细背景 + 知识库检索 | ✅ 详细背景 + 知识库 + 历史研究 |
| **关键发现** | ✅ 3-5个 | ✅ 5-10个 | ✅ 10-15个 |
| **证据深度** | 基础引用 | 详细论证 + 反面证据 | 完整论证 + 证据质量评估 |
| **竞争假设分析** | ❌ 不包含 | ✅ 基础 ACH | ✅ 完整 ACH + 迭代记录 |
| **假设-证据矩阵** | ❌ | ✅ 单次评估 | ✅ 多轮更新 + 诊断价值 |
| **行动建议** | ✅ 简要列表 | ✅ 详细 + 优先级 | ✅ 详细 + 优先级 + 风险评估 |
| **不确定性分析** | ✅ 简要提及 | ✅ 明确标注 | ✅ 详细分析 + 缓解方案 |
| **后续研究方向** | ✅ 1-2个 | ✅ 3-5个 | ✅ 5-8个 + 研究方法 |
| **来源清单** | ✅ URL列表 | ✅ URL + 可信度 | ✅ URL + 可信度 + 时效性 + 引用统计 |
| **Zettelkasten** | ✅ Literature Notes | ✅ Literature + Permanent | ✅ Literature + Permanent + Index更新 |

### 质量标准

**Standard 模式**:
- 快速回答明确问题
- 基础事实核查
- 3-5 个可靠来源
- 适合：快速调研、事实核查、初步探索

**Deep 模式**:
- 深入分析复杂问题
- 多角度证据收集
- 5-10 个高质量来源
- 基础竞争假设分析
- 适合：战略决策、技术选型、市场分析

**Exhaustive 模式**:
- 系统性全面研究
- 完整的 ACH 分析
- 10+ 个多样化来源
- 迭代式假设验证
- 适合：关键决策、学术研究、深度调研

---

## 文件持久化规则

### 研究报告存储结构

```
~/.claude/History/research/
└── YYYY-MM-DD_{topic_slug}/
    ├── report.md              # 最终研究报告（完整模板）
    ├── sources.md             # 来源详情和验证记录
    ├── hypotheses.md          # 假设分析过程（deep/exhaustive）
    ├── metadata.json          # 研究元数据
    ├── evidence/              # 证据材料（可选）
    │   ├── source1.md
    │   └── source2.md
    └── iterations/            # 迭代记录（exhaustive only）
        ├── round1.md
        └── round2.md
```

### 文件命名规范

- **topic_slug**: 小写英文，单词间用 `-` 连接
  - 例：`ai-agent-architecture`
  - 例：`market-analysis-2024`
- **日期格式**: `YYYY-MM-DD` (ISO 8601)
- **避免特殊字符**: 仅使用 `a-z`, `0-9`, `-`, `_`

### 自动创建

研究完成后，DeepResearch agent 自动执行：

```bash
# 1. 创建目录结构
mkdir -p ~/.claude/History/research/$(date +%Y-%m-%d)_{topic_slug}/{evidence,iterations}

# 2. 保存报告文件
# report.md, sources.md, hypotheses.md, metadata.json

# 3. 更新索引
# ~/.claude/History/research/INDEX.md
```

---

## Zettelkasten 知识库持久化

### Literature Note（文献笔记）

**目的**: 记录每个关键来源的核心内容

**位置**: `~/Knowledge/literature/`

**命名**: `lit_YYYYMMDD_author_title.md`

**模板**:

```markdown
---
type: literature
source: [URL或出处]
author: [作者]
date: YYYY-MM-DD
tags: [tag1, tag2, tag3]
credibility: high/medium/low
related: [[permanent_note_1]], [[permanent_note_2]]
---

# [来源标题]

## 来源信息
- **类型**: 学术论文 / 技术文档 / 博客文章 / 新闻报道
- **发布日期**: YYYY-MM-DD
- **作者背景**: [简要说明]
- **可信度评估**: [为什么评为此可信度]

## 核心论点

### 论点1
[作者的主要观点，用自己的话概括]

### 论点2
[第二个重要观点]

## 关键引用

> [原文重要引用]
> — 页码/章节

## 相关思考

[这个来源如何关联到你的研究问题]
[与其他笔记的连接点]

## 链接

- [[permanent_note_1]] — 这个文献支持该永久笔记的观点
- [[permanent_note_2]] — 与该笔记形成对比
```

### Permanent Note（永久笔记）

**目的**: 原子化的核心洞察，用自己的话表述

**位置**: `~/Knowledge/permanent/`

**命名**: `perm_YYYYMMDD_concept_slug.md`

**原则**:
- **一个笔记一个想法** (Atomicity)
- **用自己的话** (Reformulation)
- **完整可理解** (Self-contained)
- **可链接** (Linkable)

**模板**:

```markdown
---
type: permanent
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [tag1, tag2, tag3]
confidence: high/medium/low
related: [[perm_note_1]], [[perm_note_2]]
sources: [[lit_note_1]], [[lit_note_2]]
---

# [核心洞察标题]

## 核心观点

[用一句话表述这个洞察]

## 详细解释

[用自己的话展开这个观点]
[为什么这个观点重要？]
[这个观点的边界和适用条件是什么？]

## 推理过程

[你是如何得出这个结论的？]
[哪些证据支持？]
[有哪些反例或限制？]

## 实际应用

[这个洞察可以如何应用？]
[具体场景举例]

## 相关连接

### 支持这个观点
- [[lit_note_1]] — 提供了直接证据
- [[lit_note_2]] — 从不同角度支持

### 延伸思考
- [[perm_note_3]] — 这个观点的下一步推论
- [[perm_note_4]] — 相关但不同的视角

### 对比观点
- [[perm_note_5]] — 相反的观点，值得对比
```

### Index Note（索引笔记）

**目的**: 主题概览和导航中心

**位置**: `~/Knowledge/index/`

**命名**: `index_{topic_slug}.md`

**更新规则**: 
- 如果该主题的 Index Note 已存在 → **追加新内容**
- 如果不存在 → 创建新的 Index Note

**模板**:

```markdown
---
type: index
topic: [研究主题]
created: YYYY-MM-DD
updated: YYYY-MM-DD
research_count: N
tags: [tag1, tag2, tag3]
---

# [主题名称] — 知识索引

## 主题概览

[这个主题的整体描述]
[为什么这个主题重要？]
[主题的范围和边界]

## 核心洞察

关键的 Permanent Notes:
- [[perm_note_1]] — [一句话说明]
- [[perm_note_2]] — [一句话说明]
- [[perm_note_3]] — [一句话说明]

## 研究历史

### 研究1: [标题] (YYYY-MM-DD)
- **深度**: standard/deep/exhaustive
- **主要发现**: [简要概括]
- **报告路径**: `~/.claude/History/research/YYYY-MM-DD_{slug}/report.md`

### 研究2: [标题] (YYYY-MM-DD)
[同上]

## 文献来源

按类型分组的 Literature Notes:
- **学术**: [[lit_note_1]], [[lit_note_2]]
- **技术**: [[lit_note_3]], [[lit_note_4]]
- **行业**: [[lit_note_5]], [[lit_note_6]]

## 知识图谱

```mermaid
graph TD
    A[主题] --> B[子主题1]
    A --> C[子主题2]
    B --> D[洞察1]
    B --> E[洞察2]
    C --> F[洞察3]
```

## 未解问题

- [ ] [问题1] — 优先级：高/中/低
- [ ] [问题2] — 优先级：高/中/低

## 标签

#tag1 #tag2 #tag3
```

### 双向链接维护

**原则**: 每次创建新笔记时，更新相关笔记的链接

**执行**:
1. 创建新 Permanent Note 时 → 在相关 Literature Note 中添加链接
2. 创建新 Literature Note 时 → 在引用它的 Permanent Note 中添加链接
3. 更新 Index Note 时 → 确保所有新笔记都被索引

---

## URL 验证协议

### 验证要求

**所有输出中的 URL 必须验证通过才能包含在最终报告中**

### 验证流程

```bash
# 1. 使用 web_fetch 或 curl 验证
curl -I -L -s -o /dev/null -w "%{http_code}" [URL]

# 2. 检查状态码
# 200-299: 成功
# 300-399: 重定向（跟踪最终URL）
# 400-499: 客户端错误（标记为无法访问）
# 500-599: 服务器错误（标记为暂时不可用）
```

### 验证标准

1. **HTTP 状态码**: 返回 200-299
2. **内容匹配**: 页面内容与引用上下文相符
3. **时效性**: 内容不是过时或已删除
4. **可访问性**: 无需登录或特殊权限

### 处理规则

| 情况 | 处理方式 | 报告中标记 |
|------|---------|-----------|
| 验证通过 | 正常包含 | 无标记 |
| 404/410 | 移除或寻找替代来源 | ❌ [来源已失效] |
| 403/401 | 标注访问限制 | 🔒 [需要授权访问] |
| 500-599 | 标注暂时不可用 | ⚠️ [服务器暂时不可用] |
| 内容不匹配 | 移除 | ❌ [内容已变更] |
| 重定向 | 使用最终URL | ✅ [已更新至新地址] |

### 死链处理

**无法验证的 URL 处理流程**:

1. **尝试 Internet Archive**: `https://web.archive.org/web/[URL]`
2. **搜索替代来源**: 使用标题和作者查找其他发布渠道
3. **降低置信度**: 如果来源重要但无法验证，降低该发现的置信度
4. **标注说明**: 在来源清单中明确说明验证失败原因

**报告中标注示例**:

```markdown
## 📚 来源清单

### 已验证来源

1. **AI Agent Architecture Patterns** ✅
   - URL: https://example.com/article
   - 验证时间: 2024-01-15
   - 状态: 200 OK

### 无法验证的来源

1. **Outdated Research Paper** ❌
   - 原始 URL: https://old-site.com/paper.pdf
   - 验证失败原因: 404 Not Found
   - Archive 版本: [Internet Archive链接]
   - 替代来源: [如有]
   - **注意**: 该发现的置信度已从"高"降至"中"
```

---

## Voice 输出规范

### 研究开始通知

```bash
curl -s -X POST http://localhost:8888/notify \
  -H "Content-Type: application/json" \
  -d '{
    "message": "开始 DeepResearch: [topic] - 深度级别 [standard/deep/exhaustive]",
    "voice_id": "DEEPRESEARCH_VOICE_ID",
    "title": "DeepResearch"
  }'
```

### 研究完成通知

```bash
curl -s -X POST http://localhost:8888/notify \
  -H "Content-Type: application/json" \
  -d '{
    "message": "DeepResearch 完成: [topic] - [核心结论一句话]",
    "voice_id": "DEEPRESEARCH_VOICE_ID",
    "title": "DeepResearch"
  }'
```

### 🎯 COMPLETED 行规范

**用途**: 每个研究报告末尾的 🎯 COMPLETED 行用于生成 voice 输出

**要求**:
- **长度**: 8-16 词最佳，最多 20 词
- **内容**: 研究主题 + 核心发现（一句话）
- **语法**: 必须是完整的、可朗读的句子
- **避免**: 技术术语过多、复杂从句、URL

**示例**:

✅ **好的 COMPLETED 行**:
- "AI Agent 架构研究完成：多层级设计优于单体架构"
- "市场分析显示：SaaS 增长放缓但企业需求仍强劲"
- "技术选型结论：Rust 在性能关键场景下显著优于 Python"

❌ **不好的 COMPLETED 行**:
- "研究完成" （太简略）
- "基于对15个来源的综合分析和竞争假设分析，我们得出结论..." （太长）
- "https://example.com/research" （包含 URL）

---

## 输出质量检查清单

### 发布前必查项

**内容完整性**:
- [ ] 所有必需章节都已包含
- [ ] 根据深度级别包含对应内容
- [ ] 执行摘要清晰有力
- [ ] 结论与证据匹配

**来源验证**:
- [ ] 所有 URL 已验证
- [ ] 死链已处理或标注
- [ ] 来源可信度已评估
- [ ] 引用准确无误

**语言质量**:
- [ ] 中文表述清晰准确
- [ ] 英文术语使用恰当
- [ ] 无语法错误
- [ ] 格式规范统一

**知识持久化**:
- [ ] Literature Notes 已创建
- [ ] Permanent Notes 已创建
- [ ] Index Note 已更新
- [ ] 双向链接已建立

**元数据**:
- [ ] metadata.json 信息完整
- [ ] 文件路径正确
- [ ] 时间戳准确
- [ ] 统计数据正确

**Voice 输出**:
- [ ] 🎯 COMPLETED 行符合规范
- [ ] Voice 通知已发送
- [ ] 消息清晰可朗读

---

## 版本历史

- **v1.0** (2024-01-15): 初始版本
- 后续更新将记录在此

---

## 相关文档

- `DeepResearch.skill.md` — Skill 定义
- `ResearchProtocol.md` — 研究流程
- `ACH_Guide.md` — 竞争假设分析指南
- `~/Knowledge/README.md` — Zettelkasten 知识库说明
