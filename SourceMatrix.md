# DeepResearch 数据来源矩阵 (Source Matrix)

## 概述 (Overview)

本文档定义 DeepResearch 技能的所有可用数据来源、调用规则和编排策略。遵循分层递进原则：从内部知识到外部搜索，从简单抓取到深度爬取，按需启用专项数据源。

**设计原则:**
- **内部优先**: 始终先查询本地知识库，避免重复研究
- **并行采集**: Web 搜索阶段使用多 Agent 并行，最大化信息覆盖
- **递进策略**: 深度抓取按成本/复杂度递进，优先使用简单工具
- **质量评估**: 对所有来源进行可信度、时效性、相关度标注

---

## 来源分类体系 (Source Classification System)

### Tier 1: 内部知识 (Internal Knowledge)
**始终最先查询，避免外部搜索浪费**

| 来源 | 工具 | 用途 | 调用方式 |
|------|------|------|---------|
| Zettelkasten 知识库 | KnowledgeManager 技能 | 查询已有笔记和研究成果 | 通过 skill 调用搜索功能 |
| 本地文件/目录 | Documents 技能 + view/grep | 扫描用户指定的文件和目录 | 直接读取 + PDF/DOCX 提取 |
| NotebookLM | notebooklm 技能 | 文档驱动的问答系统 | Browser automation 查询 |

**调用时机:**
- 研究启动时立即查询 Zettelkasten
- 用户指定 `--sources <path>` 时扫描本地文件
- 当主题涉及之前研究过的领域时查询 NotebookLM

**优势:**
- ✅ 零成本、零延迟
- ✅ 可能包含独家洞察
- ✅ 避免重复研究

---

### Tier 2: Web 搜索 (Web Search)
**核心信息采集层，多 Agent 并行执行**

| 来源 | 工具 | 强项 | 并行策略 |
|------|------|------|---------|
| Claude WebSearch | ClaudeResearcher Agent | 学术深度、战略分析、长文本理解 | 并行 |
| Google Gemini | GeminiResearcher Agent | 多视角、矛盾分析、3-10 查询变体 | 并行 |
| Codex + GPT | CodexResearcher Agent | 技术深度、TypeScript、实时 Web | 并行 |
| xAI Grok | GrokResearcher Agent | 反叙事、实时社交、事实为本 | 并行 |

**Agent 数量决策:**

```
depth=standard  → 2 Agent (Claude + Gemini)
depth=deep      → 4 Agent (全部并行)
depth=exhaustive → 4 Agent × 多线程 (参考 ExtensiveResearch 9线程模式)
```

**查询策略:**
- **主查询**: 用户的原始研究问题
- **分解查询**: 将复杂问题拆分为 3-5 个子问题
- **对抗查询**: GrokResearcher 负责反叙事视角
- **技术查询**: CodexResearcher 负责技术实现细节

**结果合并:**
- 使用 BeCreative (extended thinking) 进行深度综合
- 标注每个信息的来源 Agent
- 识别共识点和分歧点
- 提取独特洞察（只有某个 Agent 发现的信息）

**优势:**
- ✅ 多视角、减少盲点
- ✅ 并行执行、高效率
- ✅ 覆盖学术、技术、实时、反叙事四个维度

---

### Tier 3: 深度抓取 (Deep Scraping)
**按需启用，递进策略处理难访问页面**

| 来源 | 工具 | 启用条件 | 递进策略 |
|------|------|---------|---------|
| 简单页面 | web_fetch (内置 MCP) | 默认首选 | Tier 3-1 |
| 反爬页面 | curl + Chrome headers | web_fetch 失败时 | Tier 3-2 |
| JS 渲染页面 | Browser 技能 (Playwright) | 需要 JavaScript 执行 | Tier 3-3 |
| CAPTCHA/高防 | BrightData MCP | 前 3 层全部失败 | Tier 3-4 |

**递进流程:**

```
发现重要 URL (Phase 2/4)
  ├── Step 1: 使用 web_fetch 尝试获取
  │     ├── 成功 → 提取内容
  │     └── 失败 (403/429/空内容) → Step 2
  ├── Step 2: 使用 curl + User-Agent/Referer 模拟浏览器
  │     ├── 成功 → 提取内容
  │     └── 失败 (JS 渲染) → Step 3
  ├── Step 3: 使用 Browser 技能 (Playwright)
  │     ├── 成功 → 截图 + 提取内容
  │     └── 失败 (CAPTCHA/高防) → Step 4
  └── Step 4: 使用 BrightData 渐进式抓取
        ├── Level 1: 基础代理
        ├── Level 2: 浏览器模拟
        └── Level 3: CAPTCHA 解决
```

**内容提取策略:**
- HTML 页面: 使用 Fabric extract_article 提取正文
- 学术 PDF: Documents 技能提取 + 结构化分析
- 新闻/博客: 提取标题、作者、时间、正文
- 视频/音频: 提取描述、评论、关键时间点

**优势:**
- ✅ 递进式成本控制
- ✅ 覆盖绝大多数页面类型
- ✅ 只在必要时使用高成本工具

---

### Tier 4: 专项数据 (Specialized Data)
**特定场景启用，避免过度采集**

| 来源 | 工具 | 启用条件 |
|------|------|---------|
| 社交媒体 | Apify (Instagram/LinkedIn/TikTok/YouTube/Facebook) | 研究涉及社交媒体趋势、KOL 分析 |
| 商业数据 | Apify (Google Maps/Amazon) | 研究涉及商业情报、竞品分析 |
| 安全情报 | SECUpdates/Recon 技能 | 研究涉及安全领域、漏洞分析 |
| GitHub 代码 | github-mcp-server search_code | 研究涉及开源项目/技术实现 |

**启用触发词:**

```
社交媒体: Instagram, TikTok, LinkedIn, YouTube, Facebook, 网红, KOL, 社交趋势
商业情报: 竞品分析, 市场调研, Google Maps, 商业数据, Amazon 销量
安全领域: 漏洞, CVE, 安全威胁, 攻击面, 渗透测试, 安全情报
开源/代码: GitHub, 开源项目, 代码实现, 技术架构, 源码分析
```

**调用策略:**
- **Apify 社交媒体**: 抓取最近 50-100 条帖子/视频，分析趋势
- **Apify 商业数据**: Google Maps 抓取竞品评价，Amazon 抓取销量/评论
- **SECUpdates**: 查询最近 30 天安全更新
- **GitHub search_code**: 搜索相关代码片段，分析实现方式

**优势:**
- ✅ 精准命中特定领域
- ✅ 获取一般搜索无法触达的深度数据
- ✅ 支持时间序列分析（社交/安全趋势）

---

## 来源选择决策树 (Source Selection Decision Tree)

```
研究主题输入
  │
  ├─► [Phase 1: 内部知识查询] (ALWAYS)
  │     ├── KnowledgeManager 搜索相关笔记
  │     ├── 如有 --sources 参数 → 扫描本地文件
  │     └── 如有相关 NotebookLM → 查询
  │
  ├─► [Phase 2: Web 搜索] (ALWAYS)
  │     ├── depth=standard  → 2 Agent (Claude + Gemini)
  │     ├── depth=deep      → 4 Agent (全部并行)
  │     └── depth=exhaustive → 4 Agent × 多线程
  │
  ├─► [Phase 3: 深度抓取] (CONDITIONAL)
  │     ├── 条件: Phase 2 中发现重要 URL 但无法直接访问
  │     └── 执行: Tier 3 递进策略 (web_fetch → curl → Browser → BrightData)
  │
  └─► [Phase 4: 专项数据] (CONDITIONAL)
        ├── 主题含社交媒体关键词 → Apify 社交
        ├── 主题含商业/竞品关键词 → Apify 商业
        ├── 主题含安全/漏洞关键词 → SECUpdates
        └── 主题含开源/代码关键词 → GitHub search
```

**并行执行优化:**
- Phase 1 和 Phase 2 可部分重叠（本地文件扫描 + Web 搜索并行）
- Phase 2 的 4 个 Agent 完全并行
- Phase 3 的多个 URL 可并行抓取（但递进策略串行）
- Phase 4 的多个专项来源可并行启用

---

## 内容分析工具 (Content Analysis Tools)

### Fabric Pattern 集成

| 工具 | 阶段 | 用途 | 输入 | 输出 |
|------|------|------|------|------|
| extract_wisdom | Phase 3 | 从材料中提取核心洞察 | 长文本/文章 | 核心观点、引言、洞察 |
| extract_insights | Phase 3 | 提取可行动的洞见 | 研究材料 | 可行动建议列表 |
| analyze_claims | Phase 4 | 分析论点的有效性 | 主张/论点 | 有效性评分、支持证据 |
| summarize | Phase 1/3 | 压缩大文件 | 超过 50KB 的文件 | 核心摘要 |
| extract_article | Phase 3 | 从 HTML 提取正文 | 网页 HTML | 纯文本正文 |

### 高级分析技能

| 工具 | 阶段 | 用途 | 调用时机 |
|------|------|------|---------|
| BeCreative (extended thinking) | Phase 3/4 | 深度思考和创造性分析 | 需要跨领域综合、发现隐藏关联时 |
| Council (多 Agent 辩论) | Phase 4 | 多角色假设验证 | 发现矛盾信息、需要多视角评估时 |
| FirstPrinciples | Phase 4 | 根因分析和假设拆解 | 需要质疑基本假设、深入本质时 |
| AiCliRouter | Phase 4 | 多模型交叉验证 | 关键结论需要多模型确认时 |

**使用策略:**
- **extract_wisdom**: 对每个重要来源的长文本使用
- **BeCreative**: 在综合 Phase 2 的多 Agent 结果时使用
- **Council**: 当发现多个来源有矛盾时启动辩论
- **FirstPrinciples**: 对研究主题进行根本性质疑

---

## 本地文件处理规则 (Local File Processing Rules)

### 启用条件
用户指定 `--sources <path>` 参数时启动本地文件处理流程。

### 处理流程

**1. 目录扫描**
```bash
# 递归扫描指定目录
glob pattern: **/* (递归所有文件)
排除: .git/, node_modules/, .DS_Store, 缓存目录
```

**2. 文件类型路由**

| 文件类型 | 工具 | 处理方式 |
|---------|------|---------|
| `.md` `.txt` | view | 直接读取全文 |
| `.pdf` | Documents 技能 | PDF 提取 + 结构化分析 |
| `.docx` | Documents 技能 | DOCX 提取 + 格式保留 |
| `.pptx` | Documents 技能 | PPTX 提取 (标题+内容) |
| `.xlsx` `.csv` | SQL 工具 | 加载到数据库分析 |
| `.js` `.ts` `.py` `.go` `.java` | grep/view | 提取函数签名、注释、TODO |
| `.json` `.yaml` | view | 直接解析结构 |
| `.html` | web_fetch 或 view | 提取正文内容 |

**3. 大文件策略**
```
文件大小判断:
  ├── < 50KB  → 直接读取全文
  ├── 50-500KB → 分块读取 + view with ranges
  └── > 500KB → Fabric summarize 提取摘要
```

**4. 并行处理优化**
```
文件数量判断:
  ├── 1-5 个文件   → 串行处理
  ├── 6-20 个文件  → 启动 2 个 explore agent 并行
  └── > 20 个文件  → 启动 4 个 explore agent + 批处理
```

### 内容提取模板

**代码文件:**
```
grep 策略:
  - 提取函数定义: pattern="function |def |class "
  - 提取注释: pattern="\/\/|\/\*|#"
  - 提取 TODO: pattern="TODO|FIXME|XXX"
```

**文档文件:**
```
提取结构:
  - 标题层级 (H1-H3)
  - 关键段落 (包含研究主题关键词)
  - 引用/参考文献
```

**数据文件:**
```
SQL 分析:
  CREATE TABLE data AS SELECT * FROM read_csv('file.csv');
  SELECT column, COUNT(*) FROM data GROUP BY column;
```

---

## 来源质量评估 (Source Quality Assessment)

### 评估维度

对每个来源返回的信息进行标注:

**1. 可信度 (Credibility)**
- 🟢 **高**: 学术论文、官方文档、政府报告
- 🟡 **中**: 行业报告、专业媒体、知名博客
- 🔴 **低**: 社交媒体、个人博客、论坛

**2. 时效性 (Timeliness)**
- 🟢 **新**: 最近 6 个月内
- 🟡 **中**: 6 个月 - 2 年内
- 🔴 **旧**: 2 年以上

**3. 相关度 (Relevance)**
- 🟢 **高**: 直接回答研究问题
- 🟡 **中**: 部分相关或背景信息
- 🔴 **低**: 仅提及关键词但不相关

**4. 独立性 (Independence)**
- ✅ **独立**: 与其他来源无重叠
- ⚠️ **部分重叠**: 与其他来源有共同引用
- ❌ **回音室**: 重复其他来源的信息

### 标注格式

```markdown
## 来源: [标题]
- **类型**: [Tier 1/2/3/4 - 具体工具]
- **URL**: [链接]
- **可信度**: 🟢/🟡/🔴
- **时效性**: 🟢/🟡/🔴 (发布日期: YYYY-MM-DD)
- **相关度**: 🟢/🟡/🔴
- **独立性**: ✅/⚠️/❌
- **核心观点**: [1-2 句话总结]
```

### 质量权重计算

```
质量分数 = (可信度 × 0.4) + (时效性 × 0.2) + (相关度 × 0.3) + (独立性 × 0.1)

可信度: 高=3, 中=2, 低=1
时效性: 新=3, 中=2, 旧=1
相关度: 高=3, 中=2, 低=1
独立性: 独立=3, 部分=2, 回音=1

最终输出时按质量分数降序排列来源
```

---

## 来源冲突处理 (Source Conflict Resolution)

### 矛盾检测

当不同来源出现矛盾时:

**1. 标记矛盾点**
```markdown
⚠️ **信息冲突**:
- 来源 A (Claude): [观点 A]
- 来源 B (Grok): [观点 B]
- 差异类型: 数据/观点/时间
```

**2. 启动验证流程**
```
发现矛盾
  ├── 检查时效性 (是否因时间差导致)
  ├── 检查可信度 (优先采信高可信度来源)
  ├── 使用 Council 技能启动多 Agent 辩论
  └── 使用 FirstPrinciples 进行根因分析
```

**3. 输出策略**
- 如有明确证据 → 标注可信度更高的观点
- 如无法确定 → 列出所有观点 + 来源 + 用户自行判断
- 如涉及事实 → 使用 AiCliRouter 多模型交叉验证

---

## 引用规范 (Citation Standards)

### 引用格式

所有使用的信息必须标注来源:

**学术格式 (APA Style):**
```
Author. (Year). Title. Source. URL
```

**简化格式 (研究报告):**
```
[来源标签] 观点内容 (Author, Year)
```

**内联引用:**
```markdown
根据 Claude WebSearch 的调查，技术 X 在 2024 年增长了 300% [^1]。

[^1]: TechReport. (2024). Technology X Growth Analysis. https://example.com
```

### 来源追溯

在最终报告中提供完整来源列表:

```markdown
## 参考来源 (References)

### Tier 1: 内部知识
- [Zettelkasten] 相关笔记 3 条
- [本地文件] ./research/topic-x.pdf

### Tier 2: Web 搜索
- [Claude] 来源 1, 来源 2
- [Gemini] 来源 3, 来源 4
- [Codex] 来源 5
- [Grok] 来源 6

### Tier 3: 深度抓取
- [Browser] 页面 1, 页面 2

### Tier 4: 专项数据
- [GitHub] 项目 1, 项目 2
```

---

## 成本控制与优化 (Cost Control & Optimization)

### 成本分层

| Tier | 成本 | 速度 | 使用策略 |
|------|------|------|---------|
| Tier 1 | 零成本 | 即时 | 始终最先使用 |
| Tier 2 | 中等 (API 调用) | 快 (并行) | 核心采集层 |
| Tier 3-1/2 | 低 | 快 | 优先使用 |
| Tier 3-3 | 中 (Browser) | 中 | 按需使用 |
| Tier 3-4 | 高 (BrightData) | 慢 | 最后手段 |
| Tier 4 | 高 (专项 API) | 中 | 精准命中时使用 |

### 优化策略

**1. 提前终止 (Early Termination)**
```
如果 Tier 1 已经找到充足信息 (> 80% 完整度):
  └── 询问用户是否继续 Tier 2
```

**2. 采样验证 (Sampling)**
```
depth=standard:
  └── Tier 3 只抓取前 3 个 URL
depth=deep:
  └── Tier 3 抓取前 10 个 URL
depth=exhaustive:
  └── Tier 3 抓取所有 URL
```

**3. 缓存机制 (Caching)**
```
已抓取的 URL 保存到 session 数据库:
  CREATE TABLE fetched_urls (url TEXT PRIMARY KEY, content TEXT, timestamp INTEGER);
  避免重复抓取
```

---

## 更新日志 (Changelog)

### v1.0.0 (2024-XX-XX)
- 初始版本
- 定义 4 层数据来源体系
- 建立来源选择决策树
- 集成 Fabric 和高级分析工具
- 定义本地文件处理规则
- 建立来源质量评估标准
