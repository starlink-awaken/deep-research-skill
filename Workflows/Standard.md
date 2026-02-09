# Standard Workflow — DeepResearch 标准深度研究

**执行模式**: Phase 1 → Phase 2 → Phase 5  
**时间预算**: 2-3 分钟  
**并行 Agents**: 2 个 Researcher agents  
**适用场景**: 快速深度研究、日常信息收集、决策支持

---

## 工作流概览

```
Step 0: 初始化 (5-10s)
   ↓
Step 1: Phase 1 — 知识侦察 (30-60s)
   ├─ KnowledgeManager 查询已有笔记
   ├─ 本地文件扫描 (如果提供 --sources)
   └─ 识别知识缺口
   ↓
Step 2: Phase 2 — 广度探索 (60-90s)
   ├─ ClaudeResearcher: 学术深度 + 战略视角
   └─ GeminiResearcher: 多视角 + 反向观点
   ↓
Step 3: Phase 5 — 综合输出 (30-60s)
   ├─ 结构化报告生成
   ├─ URL 验证
   ├─ 持久化到 Knowledge 和 History
   └─ Voice notification
```

---

## Step 0: 初始化

**时间预算**: 5-10 秒

### 执行步骤

**0.1 语音通知**
```bash
curl -X POST http://localhost:8888/notify \
  -H "Content-Type: application/json" \
  -d '{
    "message": "DeepResearch Standard 模式开始: {topic}",
    "voice_id": "YOUR_VOICE_ID_HERE",
    "title": "DeepResearch Agent"
  }'
```

**0.2 生成工作 ID**
```bash
work_id="dr-$(date +%Y%m%d-%H%M%S)"
echo "Work ID: ${work_id}"
```

**0.3 创建工作目录**
```bash
scratch_dir="${HOME}/.claude/MEMORY/WORK/${work_id}/scratch"
mkdir -p "${scratch_dir}"
echo "Scratch directory: ${scratch_dir}"
```

**0.4 解析参数**
- `topic`: 研究主题 (必需)
- `--sources`: 本地文件/目录路径 (可选，支持多个)
- `--interactive`: 交互式确认 flag (可选)

**0.5 记录元数据**
```markdown
# 保存到 {scratch_dir}/metadata.json
{
  "work_id": "{work_id}",
  "workflow": "Standard",
  "topic": "{topic}",
  "sources": ["{source1}", "{source2}"],
  "interactive": true/false,
  "start_time": "{ISO8601 timestamp}",
  "phases": ["P1", "P2", "P5"]
}
```

---

## Step 1: Phase 1 — 知识侦察 (Knowledge Reconnaissance)

**时间预算**: 30-60 秒  
**目标**: 建立知识基线，识别关键缺口

### 1a: Query KnowledgeManager

**查询已有笔记**
```bash
# 使用 explore agent 搜索 Zettelkasten
task agent_type=explore \
  prompt="Search ~/Knowledge/ for notes related to '{topic}'. 
  Look in:
  - ~/Knowledge/literature/ (Literature Notes)
  - ~/Knowledge/permanent/ (Permanent Notes)
  - ~/Knowledge/index/ (Index Notes)
  
  Find:
  - Related concepts and definitions
  - Historical context or background
  - Key frameworks or models
  - Previous research findings
  
  Return: List of relevant note files with brief content summaries."
```

**输出结构**:
```markdown
### Existing Knowledge
- **Note 1**: {filename} - {1-sentence summary}
- **Note 2**: {filename} - {1-sentence summary}
...

### Key Concepts Identified
- {concept 1}: {brief definition}
- {concept 2}: {brief definition}
```

### 1b: 本地文件扫描 (如果提供 --sources)

**检查 sources 参数**:
```bash
if [ -n "$sources" ]; then
  # 处理本地文件
fi
```

**文件类型处理矩阵**:

| 文件类型 | 处理方式 | 工具 |
|---------|---------|------|
| `.md`, `.txt` | 直接读取 | `view` tool |
| `.pdf` | 文本提取 | Documents skill |
| `.docx`, `.pptx` | 文本提取 | Documents skill |
| 目录 | 递归扫描 | `glob` + `explore` agent |

**并行处理策略**:
```bash
# 示例：处理多个文件
# File 1: Markdown
view {source1.md}

# File 2: PDF (并行)
task agent_type=explore \
  prompt="Use Documents skill to extract text from {source2.pdf}. 
  Summarize: key findings, data points, conclusions."

# File 3: Directory (并行)
task agent_type=explore \
  prompt="Scan directory {source3_dir}/ for relevant files. 
  Focus on: .md, .txt, .pdf files.
  Summarize: main topics, key documents."
```

**输出结构**:
```markdown
### Local Sources Analysis
**Source 1**: {filename}
- Type: {file_type}
- Key Points:
  - {point 1}
  - {point 2}
  - {point 3}

**Source 2**: {filename}
- Type: {file_type}
- Key Points:
  - {point 1}
  - {point 2}
```

### 1c: 编译知识基线

**综合分析**:
```markdown
## Phase 1 Knowledge Baseline

### What We Already Know
1. **{aspect 1}**: {summary from existing notes/sources}
2. **{aspect 2}**: {summary from existing notes/sources}
3. **{aspect 3}**: {summary from existing notes/sources}

### Key Knowledge Gaps (至少 3 个)
1. **Gap 1**: {What is unclear about...?}
   - Why important: {reason}
   - Research angle: {how to explore this}

2. **Gap 2**: {What don't we know about...?}
   - Why important: {reason}
   - Research angle: {how to explore this}

3. **Gap 3**: {What needs deeper investigation...?}
   - Why important: {reason}
   - Research angle: {how to explore this}

### Recommended Research Directions
- **Direction 1**: {based on gap 1 + gap 2}
- **Direction 2**: {based on gap 3 + contradictions found}
```

**保存基线**:
```bash
# Save to scratch directory
cat > "${scratch_dir}/phase1_baseline.md" << 'EOF'
{上述 baseline 内容}
EOF
```

### 1d: 交互式确认 (如果 --interactive=true)

**询问用户**:
```markdown
📋 **Phase 1 完成 — 知识侦察结果**

已识别 {N} 个知识缺口，推荐 2 个研究方向：

1. **{Direction 1}**: {brief description}
2. **{Direction 2}**: {brief description}

❓ **请确认**:
- 是否同意这些研究方向？
- 是否有额外的约束或关注点？
  (例如: 时间范围、地理区域、特定视角)

回复 "继续" 或提供调整建议。
```

**等待用户输入**，解析额外约束，调整 Phase 2 查询策略。

---

## Step 2: Phase 2 — 广度探索 (Breadth Exploration)

**时间预算**: 60-90 秒  
**并行 Agents**: 2 个 (ClaudeResearcher + GeminiResearcher)  
**目标**: 从多个视角收集高质量信息

### 2a: 生成 2 个差异化搜索角度

**基于 Phase 1 知识缺口，设计 2 个查询**:

```markdown
### Angle 1 — ClaudeResearcher (学术深度 + 战略视角)
**目标**: 深度理解核心机制、理论框架、长期影响

**Query Template**:
"Research {topic} with focus on:
- Academic foundations and theoretical frameworks
- Strategic implications for {relevant domain}
- Expert perspectives from {field 1} and {field 2}
- Historical evolution and future trajectories

Address these gaps from our baseline:
- {Gap 1 from Phase 1}
- {Gap 2 from Phase 1}

Prioritize: scholarly sources, expert analysis, long-form content."

---

### Angle 2 — GeminiResearcher (多视角 + 反向观点)
**目标**: 发现不同观点、潜在争议、实用案例

**Query Template**:
"Investigate {topic} from multiple perspectives:
- Contrarian or critical viewpoints
- Practical applications and real-world case studies
- Different stakeholder perspectives ({stakeholder 1}, {stakeholder 2})
- Emerging debates or controversies

Address this gap from our baseline:
- {Gap 3 from Phase 1}

Prioritize: diverse sources, recent developments, practical insights."
```

**差异化策略矩阵**:

| 维度 | ClaudeResearcher | GeminiResearcher |
|-----|-----------------|------------------|
| **深度** | 深入单一主题 | 广泛多个子主题 |
| **时间** | 历史纵向分析 | 当前横向快照 |
| **来源** | 学术/权威 | 多样/新兴 |
| **视角** | 专家共识 | 多方争论 |
| **输出** | 结构化理论 | 案例与实践 |

### 2b: 启动并行研究任务

**Launch 2 agents in PARALLEL**:

```bash
# Agent 1: ClaudeResearcher
task agent_type=ClaudeResearcher \
  mode=background \
  description="Academic depth research" \
  prompt="{Angle 1 Query from 2a}"

# 记录 agent_id_1
agent_id_1="{returned agent_id}"

# Agent 2: GeminiResearcher  
task agent_type=GeminiResearcher \
  mode=background \
  description="Multi-perspective research" \
  prompt="{Angle 2 Query from 2a}"

# 记录 agent_id_2
agent_id_2="{returned agent_id}"
```

**等待完成**:
```bash
# Wait for Agent 1
read_agent agent_id="${agent_id_1}" wait=true timeout=90

# Wait for Agent 2
read_agent agent_id="${agent_id_2}" wait=true timeout=90
```

### 2c: 收集与去重结果

**数据处理流程**:

```markdown
## Phase 2 Research Materials

### ClaudeResearcher Results
**Query**: {Angle 1 query}
**Sources Found**: {N}

#### Key Findings:
1. **{Finding 1}**
   - Source: {citation}
   - Confidence: {high/medium/low}
   - Key insight: {1-2 sentences}

2. **{Finding 2}**
   - Source: {citation}
   - Confidence: {high/medium/low}
   - Key insight: {1-2 sentences}

3. ...

---

### GeminiResearcher Results
**Query**: {Angle 2 query}
**Sources Found**: {N}

#### Key Findings:
1. **{Finding 1}**
   - Source: {citation}
   - Confidence: {high/medium/low}
   - Key insight: {1-2 sentences}

2. **{Finding 2}**
   - Source: {citation}
   - Confidence: {high/medium/low}
   - Key insight: {1-2 sentences}

3. ...

---

### Cross-Analysis

#### Agreements (共识)
- **Point 1**: Both agents found {agreement}
  - Claude source: {source 1}
  - Gemini source: {source 2}

#### Contradictions (矛盾)
- **Point 2**: Conflicting views on {topic}
  - Claude view: {view 1} (source: {X})
  - Gemini view: {view 2} (source: {Y})
  - Analysis: {brief reconciliation or note}

#### Unique Insights (独特发现)
- **From Claude only**: {insight}
- **From Gemini only**: {insight}

#### Thematic Clusters (主题聚类)
1. **Theme 1**: {theme name}
   - Findings: {F1, F3, F7}
   - Strength: {number of sources}

2. **Theme 2**: {theme name}
   - Findings: {F2, F5, F8}
   - Strength: {number of sources}

3. ...
```

**去重策略**:
- 相同 URL → 保留更详细的引用
- 相同核心观点但不同来源 → 标记为"多源验证"
- 矛盾观点 → 保留双方，注明需要深入验证

**保存材料**:
```bash
cat > "${scratch_dir}/phase2_materials.md" << 'EOF'
{上述 materials 内容}
EOF
```

---

## Step 3: Phase 5 — 综合输出 (Synthesis & Output)

**时间预算**: 30-60 秒  
**目标**: 生成结构化报告并持久化到知识库

### 3a: 综合发现为结构化报告

**按照 OutputFormat.md 模板 (Standard 级别)**:

```markdown
# DeepResearch Report: {Topic}

**研究模式**: Standard (Phase 1→2→5)  
**完成时间**: {ISO8601 timestamp}  
**Work ID**: {work_id}  
**研究时长**: {actual duration}

---

## Executive Summary (执行摘要)

{3 句话总结核心发现}

1. **核心发现**: {最重要的 insight}
2. **关键结论**: {主要结论}
3. **建议行动**: {1-2 个高层次建议}

---

## Key Findings (关键发现)

### 1. {Finding 1 标题}
**置信度**: ⭐⭐⭐ (高/中/低)

{2-3 段描述}

**支持证据**:
- {Source 1}: {key quote or data point}
- {Source 2}: {key quote or data point}

**影响**: {为什么这个发现重要}

---

### 2. {Finding 2 标题}
**置信度**: ⭐⭐ (高/中/低)

{2-3 段描述}

**支持证据**:
- {Source 1}: {key quote or data point}

**影响**: {为什么这个发现重要}

**注意**: {any caveats or limitations}

---

### 3. {Finding 3 标题}
**置信度**: ⭐⭐⭐ (高/中/低)

{描述}

---

### 4-5. {Additional findings if applicable}

---

## Knowledge Gaps Addressed (已解决的知识缺口)

| Phase 1 Gap | Status | Key Answer |
|------------|--------|-----------|
| {Gap 1} | ✅ 已解决 | {brief answer} |
| {Gap 2} | ⚠️ 部分解决 | {what we learned + what remains unclear} |
| {Gap 3} | ✅ 已解决 | {brief answer} |

---

## Contradictions & Uncertainties (矛盾与不确定性)

### Identified Contradictions
1. **{Topic}**: 
   - View A: {summary} (Source: {X})
   - View B: {summary} (Source: {Y})
   - Analysis: {possible reconciliation or note}

### Remaining Uncertainties
1. **{Uncertainty 1}**: {what is still unclear}
2. **{Uncertainty 2}**: {what needs further investigation}

---

## Action Recommendations (行动建议)

### Immediate Actions (立即行动)
1. **{Action 1}**: {brief description}
   - Rationale: {why}
   - Expected outcome: {what}

2. **{Action 2}**: {brief description}
   - Rationale: {why}

### Strategic Considerations (战略考虑)
- **{Consideration 1}**: {longer-term implication}
- **{Consideration 2}**: {risk or opportunity}

---

## Follow-Up Research Directions (后续研究方向)

### Recommended Next Steps
1. **{Direction 1}**: {why this would be valuable}
   - Suggested workflow: {Standard/Extensive/Max}
   - Estimated time: {X minutes/hours}

2. **{Direction 2}**: {why this would be valuable}
   - Suggested workflow: {Standard/Extensive/Max}

### Questions for Deeper Investigation
- {Question 1 that emerged from this research}
- {Question 2 that emerged from this research}

---

## Source Quality Assessment (来源质量评估)

| Source Type | Count | Average Quality |
|------------|-------|-----------------|
| Academic/Scholarly | {N} | ⭐⭐⭐⭐ |
| Industry Reports | {N} | ⭐⭐⭐ |
| News/Media | {N} | ⭐⭐ |
| Expert Commentary | {N} | ⭐⭐⭐⭐ |

**Total Unique Sources**: {N}  
**Sources Verified**: {N}/{total}

---

## Appendix: Full Source List

### Academic Sources
1. {Author, Year}. "{Title}". {Journal/Publisher}. [{URL - verified}]

### Industry Reports
1. {Organization, Year}. "{Title}". [{URL - verified}]

### Web Sources
1. {Author/Site, Date}. "{Title}". [{URL - verified}]

---

## Metadata

```json
{
  "work_id": "{work_id}",
  "workflow": "Standard",
  "topic": "{topic}",
  "phases_executed": ["P1", "P2", "P5"],
  "agents_used": ["ClaudeResearcher", "GeminiResearcher"],
  "total_sources": {N},
  "verified_sources": {N},
  "confidence_distribution": {
    "high": {N},
    "medium": {N},
    "low": {N}
  },
  "execution_time": {
    "total_seconds": {X},
    "phase1_seconds": {X},
    "phase2_seconds": {X},
    "phase5_seconds": {X}
  },
  "knowledge_gaps_resolved": {N}/3,
  "timestamp": "{ISO8601}"
}
```
```

### 3b: URL 验证

**验证所有引用的 URLs**:

```bash
# 提取所有 URLs from report
urls=$(grep -oP 'https?://[^\s\]]+' "${scratch_dir}/report_draft.md")

# 逐个验证 (最多 30 个)
for url in $urls; do
  # Method 1: Try web_fetch (优先)
  web_fetch url="$url" max_length=500
  
  # Method 2: Fallback to curl
  if [ $? -ne 0 ]; then
    curl -I "$url" -m 5
  fi
  
  # 根据结果标记
  if [ $? -eq 0 ]; then
    echo "✅ $url"
  else
    echo "❌ $url [DEAD LINK - REMOVED]"
    # 从报告中移除或标记为 [未验证]
  fi
done
```

**处理失败的 URLs**:
- **死链**: 移除该引用，或标记为 `[链接失效]`
- **超时**: 标记为 `[未验证 - 无法访问]`
- **Paywalled**: 保留但标记为 `[需要订阅]`

### 3c: 持久化到知识库

**3c.1: 保存最终报告到 History**

```bash
# 生成 topic slug
topic_slug=$(echo "$topic" | tr '[:upper:]' '[:lower:]' | tr ' ' '-' | sed 's/[^a-z0-9-]//g')

# 创建 History 目录
history_dir="${HOME}/.claude/History/research/$(date +%Y-%m-%d)_${topic_slug}"
mkdir -p "${history_dir}"

# 保存报告
cp "${scratch_dir}/report_draft.md" "${history_dir}/report.md"

# 保存原始材料
cp "${scratch_dir}/phase1_baseline.md" "${history_dir}/"
cp "${scratch_dir}/phase2_materials.md" "${history_dir}/"
cp "${scratch_dir}/metadata.json" "${history_dir}/"
```

**3c.2: 创建 Literature Notes**

**为 1-2 个最重要的来源创建 Literature Notes**:

```bash
# 选择 top 2 sources (基于引用频率或质量分数)
# 为每个 source 创建 Literature Note

lit_note_path="${HOME}/Knowledge/literature/$(date +%Y%m%d)-${source_slug}.md"

cat > "$lit_note_path" << 'EOF'
# {Source Title}

**作者**: {Author}  
**日期**: {Publication Date}  
**来源**: {URL or Citation}  
**类型**: {Academic/Industry/News/etc}

## 核心观点

{2-3 段总结该来源的核心论点}

## 关键引用

> "{Key quote 1}"

{为什么这个引用重要}

> "{Key quote 2}"

{为什么这个引用重要}

## 相关概念

- [[{Concept 1}]]: {简短说明}
- [[{Concept 2}]]: {简短说明}

## 批判性思考

**优势**: {该来源的优点}

**局限**: {该来源的局限性}

**可信度评估**: ⭐⭐⭐⭐ (高/中/低)

---

**Tags**: #{topic_tag} #literature-note #deepresearch  
**Created**: {timestamp}  
**Source Research**: [[{work_id}]]
EOF
```

**3c.3: 更新/创建 Index Note**

```bash
index_note_path="${HOME}/Knowledge/index/${topic_slug}.md"

# 如果 Index Note 已存在，追加新的研究链接
# 如果不存在，创建新的 Index Note

if [ -f "$index_note_path" ]; then
  # 追加模式
  cat >> "$index_note_path" << 'EOF'

## Research $(date +%Y-%m-%d)

**Work ID**: [[{work_id}]]  
**Workflow**: Standard  

### 核心发现
- {Finding 1 one-liner}
- {Finding 2 one-liner}
- {Finding 3 one-liner}

### 相关笔记
- [[{lit_note_1}]]
- [[{lit_note_2}]]

EOF
else
  # 创建新 Index Note
  cat > "$index_note_path" << 'EOF'
# {Topic}

**领域**: {relevant domain}  
**创建日期**: {timestamp}  
**最后更新**: {timestamp}

## 概述

{1-2 段对该主题的高层次概述}

## 相关研究

### Research $(date +%Y-%m-%d)

**Work ID**: [[{work_id}]]  
**Workflow**: Standard  

#### 核心发现
- {Finding 1 one-liner}
- {Finding 2 one-liner}
- {Finding 3 one-liner}

#### 相关笔记
- [[{lit_note_1}]]
- [[{lit_note_2}]]

## 关键概念

- [[{Concept 1}]]: {定义}
- [[{Concept 2}]]: {定义}

## 延伸方向

- {Direction 1 from report}
- {Direction 2 from report}

---

**Tags**: #{topic_tag} #index-note  
**Created**: {timestamp}
EOF
fi
```

### 3d: 语音通知 + 返回报告

**最终语音通知**:

```bash
# 提取 one-sentence conclusion from Executive Summary
conclusion="{从报告中提取的核心结论}"

curl -X POST http://localhost:8888/notify \
  -H "Content-Type: application/json" \
  -d "{
    \"message\": \"DeepResearch 完成: ${topic} - ${conclusion}\",
    \"voice_id\": \"YOUR_VOICE_ID_HERE\",
    \"title\": \"DeepResearch Complete\"
  }"
```

**返回最终报告给用户**:

```markdown
✅ **DeepResearch Standard 完成**

**主题**: {topic}  
**Work ID**: `{work_id}`  
**总时长**: {X 分 Y 秒}

---

{显示完整报告内容 from 3a}

---

📁 **文件保存位置**:
- 完整报告: `~/.claude/History/research/{date}_{topic_slug}/report.md`
- 知识笔记: 
  - `~/Knowledge/literature/{lit_note_1}.md`
  - `~/Knowledge/literature/{lit_note_2}.md`
- Index 更新: `~/Knowledge/index/{topic_slug}.md`

💡 **建议后续行动**:
{从报告中提取的 1-2 个行动建议}
```

---

## 错误处理 (Error Handling)

### Agent Timeout (>90s)

**检测**:
```bash
# 如果 read_agent 超过 90 秒仍未返回
if [ $elapsed_time -gt 90 ]; then
  echo "⚠️ Agent ${agent_id} timeout - proceeding with available results"
fi
```

**处理策略**:
- **Skip 该 agent**: 不等待，使用另一个 agent 的结果
- **记录 Warning**: 在报告中注明 "仅来自 {available agent} 的数据"
- **降低置信度**: 所有发现标记为 ⭐⭐ (中等置信度)

### No KnowledgeManager Results

**检测**:
```bash
if [ -z "$knowledge_notes" ]; then
  echo "ℹ️ 无已有知识 - 从零开始研究"
fi
```

**处理策略**:
- Phase 1 baseline 中标记 "无已有知识"
- Phase 2 生成更广泛的查询 (less focused)
- 继续执行，不影响后续步骤

### Local File Read Failure

**检测**:
```bash
# view tool 返回错误
# Documents skill 无法解析 PDF
```

**处理策略**:
- **Log Error**: 记录到 `{scratch_dir}/errors.log`
- **Skip File**: 继续处理其他文件
- **用户通知**: 在最终报告中列出 "无法读取的文件: {filename}"
- **不中断工作流**: 使用可用的其他 sources

### URL Verification Failure

**检测**:
```bash
# curl 返回 4xx/5xx
# web_fetch 失败
```

**处理策略**:
- **标记为 [未验证]**: 保留引用但添加警告标签
- **不移除**: 除非明确是 404 死链
- **用户告知**: 在报告末尾添加 "部分 URL 未能验证" 注释

### Complete Research Failure (Both Agents Fail)

**检测**:
```bash
if [ -z "$claude_results" ] && [ -z "$gemini_results" ]; then
  echo "❌ Critical: Both research agents failed"
fi
```

**处理策略**:
- **Abort Workflow**: 无法继续到 Phase 5
- **返回 Phase 1 Baseline**: 至少提供知识缺口分析
- **建议用户**: "建议使用 Extensive 或 Max 模式重试，或手动指定不同的查询角度"

---

## 时间预算 (Timing Budget)

| Step | 目标时间 | 最大时间 | 累计 (目标) | 累计 (最大) |
|------|---------|---------|-----------|-----------|
| **Step 0: 初始化** | 5s | 10s | 5s | 10s |
| **Step 1: Phase 1 — 知识侦察** | 30s | 60s | 35s | 70s |
| **Step 2: Phase 2 — 广度探索** | 60s | 90s | 95s | 160s |
| **Step 3: Phase 5 — 综合输出** | 30s | 60s | 125s | 220s |
| **Total** | **~2 分钟** | **~3.5 分钟** | **2:05** | **3:40** |

**性能优化提示**:
- **并行化**: Step 1b 的多文件扫描应并行
- **Early Termination**: 如果 Phase 1 在 20s 内完成，可以延长 Phase 2 到 100s
- **Timeout Strict**: Phase 2 单个 agent 超过 90s 必须 terminate

---

## 工作流检查清单 (Workflow Checklist)

**执行前**:
- [ ] 确认 topic 参数已提供
- [ ] 检查 KnowledgeManager 可访问 (`~/Knowledge/` 存在)
- [ ] 检查 History 目录可写 (`~/.claude/History/research/`)
- [ ] 语音服务可用 (http://localhost:8888/notify)

**Step 0**:
- [ ] 语音通知已发送
- [ ] work_id 已生成
- [ ] scratch 目录已创建
- [ ] metadata.json 已保存

**Step 1**:
- [ ] KnowledgeManager 查询已完成
- [ ] 本地 sources 已处理 (如果提供)
- [ ] 至少识别 3 个知识缺口
- [ ] phase1_baseline.md 已保存
- [ ] 交互式确认已完成 (如果 --interactive)

**Step 2**:
- [ ] 2 个差异化查询已生成
- [ ] ClaudeResearcher 已启动
- [ ] GeminiResearcher 已启动
- [ ] 两个 agents 都已返回结果 (或已 timeout)
- [ ] 结果已去重并聚类
- [ ] phase2_materials.md 已保存

**Step 3**:
- [ ] 结构化报告已生成 (符合 OutputFormat.md)
- [ ] Executive Summary 包含 3 句话
- [ ] 3-5 个 Key Findings 都有置信度标记
- [ ] 所有 URLs 已验证 (或标记为 [未验证])
- [ ] 报告已保存到 History
- [ ] 1-2 个 Literature Notes 已创建
- [ ] Index Note 已更新/创建
- [ ] 最终语音通知已发送
- [ ] 完整报告已返回给用户

**错误处理**:
- [ ] 所有错误都已 logged 到 errors.log
- [ ] 关键错误已通知用户
- [ ] 工作流未因非关键错误而中断

---

## 示例执行流程 (Example Execution)

**用户输入**:
```bash
DeepResearch --mode=standard --topic="Rust 异步编程最佳实践" --interactive
```

**Step 0**: (5s)
```
✅ 语音通知: "DeepResearch Standard 模式开始: Rust 异步编程最佳实践"
✅ Work ID: dr-20250119-143052
✅ Scratch: ~/.claude/MEMORY/WORK/dr-20250119-143052/scratch/
```

**Step 1**: (45s)
```
🔍 KnowledgeManager 查询...
  ✅ 找到 2 个相关笔记:
    - tokio_basics.md (Tokio runtime 基础)
    - async_await_intro.md (async/await 语法入门)

🔍 本地 sources: (无)

📊 知识缺口识别:
  1. Tokio vs async-std: 何时选择哪个？
  2. Pin 和 Unpin 的实际应用场景
  3. 异步生命周期管理的最佳实践

❓ 交互式确认:
  "是否同意这些研究方向？[继续]"
  
用户回复: "继续，额外关注性能优化"

✅ phase1_baseline.md 保存完成
```

**Step 2**: (80s)
```
🚀 启动 ClaudeResearcher (学术深度)...
  Query: "Research Rust async programming best practices focusing on:
  - Theoretical foundations of tokio vs async-std
  - Pin/Unpin semantics and safety guarantees
  - Academic perspectives on async lifetime management"

🚀 启动 GeminiResearcher (多视角)...
  Query: "Investigate Rust async programming from multiple angles:
  - Real-world case studies of tokio/async-std choices
  - Performance benchmarks and optimization techniques
  - Practical debugging strategies for async code"

⏳ 等待结果... (60s)

✅ ClaudeResearcher 完成: 12 个来源
✅ GeminiResearcher 完成: 15 个来源

🔄 去重与聚类...
  - 共识: tokio 适合生态系统整合，async-std 适合简单场景
  - 矛盾: 关于 Pin 是否应该被抽象化有争议
  - 独特发现 (Claude): Send/Sync 边界的理论模型
  - 独特发现 (Gemini): tracing 工具的实战技巧

✅ phase2_materials.md 保存完成
```

**Step 3**: (40s)
```
📝 生成结构化报告...
  - Executive Summary: 3 句话 ✅
  - Key Findings: 4 个发现 (2 高置信度, 2 中置信度) ✅
  - Action Recommendations: 3 个建议 ✅
  - Follow-up Directions: 2 个方向 ✅

🔗 URL 验证... (27 个 URLs)
  ✅ 25 个有效
  ❌ 2 个死链 (已标记 [未验证])

💾 持久化...
  ✅ Report: ~/.claude/History/research/2025-01-19_rust-async-best-practices/report.md
  ✅ Literature Note 1: ~/Knowledge/literature/20250119-tokio-async-std-comparison.md
  ✅ Literature Note 2: ~/Knowledge/literature/20250119-async-performance-optimization.md
  ✅ Index Note: ~/Knowledge/index/rust-async-programming.md (已更新)

🔊 语音通知: "DeepResearch 完成: Rust 异步编程最佳实践 - Tokio 适合大型项目, 性能优化应关注 task spawn 策略"

✅ 报告已返回给用户
```

**总时长**: 2 分 50 秒 (在预算内)

---

## 版本信息

- **Workflow**: Standard
- **Version**: 1.0.0
- **Last Updated**: 2025-01-19
- **Compatibility**: DeepResearch Skill v1.x
- **Required Agents**: ClaudeResearcher, GeminiResearcher
- **Optional Agents**: explore (用于 KnowledgeManager 查询)

---

## 相关文档

- `../README.md` - DeepResearch Skill 总览
- `../Config/WorkflowSelector.md` - 工作流选择指南
- `../Config/OutputFormat.md` - 报告格式规范
- `./Extensive.md` - Extensive 深度工作流 (Phase 1→2→3→4→5)
- `./Max.md` - Max 深度工作流 (All phases + 4 agents)
- `../Agents/ClaudeResearcher.md` - ClaudeResearcher 配置
- `../Agents/GeminiResearcher.md` - GeminiResearcher 配置
