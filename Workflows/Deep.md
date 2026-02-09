# Deep 深度研究工作流

**工作流层级**: Deep (完整五阶段研究)  
**目标时长**: 5-10 分钟  
**复杂度**: 最高 - 4个研究智能体 + Council辩论 + FirstPrinciples分析  
**适用场景**: 需要全面、深入、多维度验证的研究任务

---

## 概述

Deep模式执行完整的五阶段研究流程，适合需要高质量、经过充分验证的研究成果。通过并行调用4个具有不同专长的Researcher智能体，结合Council多智能体辩论和FirstPrinciples第一性原理分析，实现对研究主题的全方位理解和假设验证。

**核心特点**:
- ✅ 五阶段完整流程 (Phase 1→2→3→4→5)
- ✅ 4个Researcher智能体并行探索
- ✅ Council多角度辩论验证
- ✅ FirstPrinciples基础原理分解
- ✅ 假设构建与反证验证
- ✅ Zettelkasten知识沉淀

---

## Step 0: 初始化

### 0.1 Voice Notification
```bash
curl -X POST http://localhost:8888/notify \
  -H "Content-Type: application/json" \
  -d '{"message":"DeepResearch Deep 模式开始: {topic}","voice_id":"nPczCjzI2devNBz1zQrb","title":"DeepResearch"}'
```

### 0.2 Work ID 生成
```bash
work_id="dr-$(date +%s)"
echo "Work ID: ${work_id}"
```

### 0.3 创建工作目录
```bash
mkdir -p ~/.claude/MEMORY/WORK/${work_id}/scratch/
cd ~/.claude/MEMORY/WORK/${work_id}/
```

### 0.4 解析参数
- `topic`: 研究主题 (必选)
- `sources`: 本地文件/目录列表 (可选)
- `interactive`: 是否在每个阶段后等待用户确认 (可选, 默认false)

### 0.5 记录元数据
创建 `metadata.json`:
```json
{
  "work_id": "${work_id}",
  "depth": "deep",
  "topic": "{topic}",
  "start_time": "{ISO8601}",
  "parameters": {
    "sources": [],
    "interactive": false
  }
}
```

**预算时长**: 5-10 秒

---

## Step 1: Phase 1 — 知识侦察 (Knowledge Reconnaissance)

**目标**: 建立当前知识基线，识别知识空白，形成初步假设

### 1.1 Query KnowledgeManager

**调用 KnowledgeManager skill**:
```
skill: KnowledgeManager
action: search
query: "{topic}"
```

如果KnowledgeManager不可用，使用explore智能体搜索:
```
task agent_type=explore:
"在 ~/Knowledge/ 目录中搜索与 '{topic}' 相关的所有笔记。
返回文件路径列表及简要摘要。"
```

**输出**: `phase1_knowledge_notes.txt`

### 1.2 扫描本地来源 (如果提供 --sources)

**并行扫描所有提供的文件/目录**:

- **Markdown/Text 文件** (.md, .txt, .org):
  ```
  view: {source_path}
  ```

- **PDF/Word/PPT** (.pdf, .docx, .pptx):
  ```
  skill: Documents
  action: extract
  file: {source_path}
  ```

- **Excel/CSV** (.xlsx, .csv):
  ```sql
  CREATE TABLE source_data AS SELECT * FROM read_csv('{source_path}');
  SELECT * FROM source_data LIMIT 100;
  ```

- **目录扫描**:
  ```
  task agent_type=explore:
  "递归扫描目录 {source_dir}，查找与 '{topic}' 相关的所有文件。
  对每个文件进行摘要并识别关键信息。"
  mode: background
  ```
  使用 `read_agent` 获取结果

**输出**: `phase1_local_sources.md`

### 1.3 检查 NotebookLM

如果主题可能关联现有notebooks:
```
skill: notebooklm
action: list_notebooks
filter: {topic_keywords}
```

如果找到相关notebook:
```
skill: notebooklm
action: query
notebook_id: {id}
question: "{topic} 的核心观点和未解决的问题"
```

**输出**: `phase1_notebooklm.md` (如果适用)

### 1.4 深度基线编制

**综合所有信息源，生成**:

1. **现有知识全景** (2-3段落):
   - 当前对主题的理解深度
   - 主要理论、观点、数据
   - 共识与争议点

2. **知识空白分析** (5-10个关键问题):
   - 当前知识无法回答的核心问题
   - 信息缺失或不一致的领域
   - 需要进一步验证的假设

3. **初始假设** (3-5个):
   - 基于现有知识的推测性结论
   - 每个假设标注置信度 (高/中/低)
   - 验证假设需要的证据类型

**保存到**: `scratch/phase1_baseline.md`

### 1.5 Interactive Checkpoint (如果启用)
```
如果 interactive=true:
  向用户展示 phase1_baseline.md
  询问: "基线分析完成。是否需要调整研究方向？(继续/调整方向/添加特定问题)"
  等待用户输入
```

**预算时长**: 30-60 秒

---

## Step 2: Phase 2 — 广度探索 (Breadth Exploration)

**目标**: 通过多角度并行搜索，获取全面、多维度的信息材料

### 2.1 生成4个差异化搜索角度

**为每个Researcher智能体设计独特的搜索策略**:

#### ClaudeResearcher 角度 (学术深度)
```
重点: 学术文献、权威来源、二阶效应
查询: "{topic} academic research papers systematic review meta-analysis"
期望: 深度学术视角，长期影响分析
```

#### GeminiResearcher 角度 (多元视角)
```
重点: 多种观点、矛盾信息、复杂性
查询: "{topic} different perspectives competing theories"
查询: "{topic} advantages disadvantages trade-offs"
查询: "{topic} success stories failures lessons"
期望: 3-10个并行查询，保留矛盾观点
```

#### CodexResearcher 角度 (技术深度)
```
重点: 技术实现、代码示例、实际应用
查询: "{topic} implementation details technical architecture"
查询: "{topic} GitHub repositories code examples"
期望: 技术细节，实操经验
```

#### GrokResearcher 角度 (逆向思维)
```
重点: 反主流观点、实时社交数据、未被主流认可的观点
查询: "{topic} contrarian view unpopular opinion"
查询: "{topic} real-time Twitter discussion"
期望: 挑战共识，发现盲点
```

### 2.2 并行启动所有智能体

```
# 启动4个background agents
task agent_type=ClaudeResearcher mode=background:
"研究 '{topic}' 的学术和权威视角。
查询: {ClaudeResearcher_angle}
返回: 5-10个高质量来源，每个来源包含摘要、关键论点、可信度评估。"

task agent_type=GeminiResearcher mode=background:
"从多个视角研究 '{topic}'。
查询角度: {GeminiResearcher_angles}
返回: 涵盖不同观点和矛盾信息的综合报告。"

task agent_type=CodexResearcher mode=background:
"研究 '{topic}' 的技术实现和实际应用。
查询: {CodexResearcher_angle}
返回: 技术细节、代码示例、实现经验。"

task agent_type=GrokResearcher mode=background:
"寻找关于 '{topic}' 的反主流观点和实时讨论。
查询: {GrokResearcher_angle}
返回: 挑战性观点、社交媒体趋势、未被主流关注的角度。"
```

**等待所有智能体完成**:
```
read_agent agent_id={claude_id} wait=true timeout=120
read_agent agent_id={gemini_id} wait=true timeout=120
read_agent agent_id={codex_id} wait=true timeout=120
read_agent agent_id={grok_id} wait=true timeout=120
```

**硬超时策略**: 如果任何智能体超过120秒未完成，跳过并记录日志

### 2.3 Tier 3/4 来源检查

**根据主题和初步结果，决定是否需要专门技能**:

#### BrightData (受限URL)
```
如果发现重要URL无法访问或被封禁:
  skill: BrightData
  action: progressive_scrape
  urls: [blocked_url_list]
  tier: 3  # 或 4，根据重要性
```

#### Apify (社交媒体数据)
```
如果主题涉及社交媒体趋势:
  skill: Apify
  action: scrape_twitter  # 或其他平台
  search_terms: [topic_keywords]
  max_results: 100
```

#### SECUpdates (安全主题)
```
如果主题涉及网络安全:
  skill: SECUpdates
  action: search_recent
  query: "{topic}"
  time_range: "30d"
```

#### GitHub Code Search (代码/技术主题)
```
如果主题涉及技术实现:
  github-mcp-server-search_code:
  query: "{topic} language:Python OR language:JavaScript"
  perPage: 30
```

### 2.4 去重与聚类

**综合所有来源，执行深度整理**:

1. **URL去重**:
   - 识别重复来源
   - 保留最详细/权威的版本
   - 记录来源重叠度 (某个来源被多个智能体引用 = 高权威性)

2. **主题聚类**:
   - 将所有信息点按主题聚类
   - 识别5-10个核心主题
   - 每个主题下关联所有相关来源

3. **来源一致性映射**:
   - 对每个核心观点，标注支持/反对的来源
   - 标识共识点 (多来源一致)
   - 标识争议点 (来源矛盾)

4. **可信度评估**:
   - 每个来源标注可信度 (高/中/低)
   - 评估依据: 权威性、时效性、引用情况、智能体评分

**保存到**: `scratch/phase2_materials.md`

**结构示例**:
```markdown
## 核心主题 1: {theme_name}

### 主要观点
- [观点1] - 支持来源: [src1, src2] (可信度: 高)
- [观点2] - 支持来源: [src3] vs 反对来源: [src4] (争议)

### 关联来源
1. [Source1] - URL - 摘要 - 可信度: 高 - 智能体: Claude
2. [Source2] - URL - 摘要 - 可信度: 中 - 智能体: Gemini, Codex
...
```

### 2.5 Interactive Checkpoint (如果启用)
```
如果 interactive=true:
  向用户展示:
    - 核心主题列表
    - 每个主题的关键发现
    - 共识点与争议点
  询问: "广度探索完成。是否需要深入探索特定主题？(继续/聚焦特定主题/添加搜索角度)"
  等待用户输入
```

**预算时长**: 90-150 秒

---

## Step 3: Phase 3 — 假设构建 (Hypothesis Formation)

**目标**: 从材料中提炼洞察，构建可验证的假设体系

### 3.1 使用 Fabric Patterns 提取洞察

**如果 Fabric skill 可用**:

```
# 运行 extract_wisdom pattern
skill: Fabric
pattern: extract_wisdom
input: {phase2_materials.md}
output: scratch/phase3_wisdom.md
```

```
# 运行 extract_insights pattern
skill: Fabric
pattern: extract_insights
input: {phase2_materials.md}
output: scratch/phase3_insights.md
```

**目标输出**: 15-20个原子化的洞察点

**如果 Fabric 不可用**，手动提取:
- 使用explore智能体分析phase2_materials.md
- 提取关键模式、趋势、反常现象
- 识别因果关系和相关性

### 3.2 深度思考 (BeCreative)

**调用 BeCreative skill 进行扩展推理**:

```
skill: BeCreative
mode: extended_thinking
prompt: "分析关于 '{topic}' 的以下材料。
重点关注:
1. 非显而易见的模式和联系
2. 二阶效应和长期影响
3. 矛盾信息背后的深层原因
4. 跨领域的类比和启示

材料: {phase2_materials.md}"
```

**期望输出**:
- 隐藏模式识别
- 反直觉的联系
- 系统性因果分析
- 潜在未来趋势

**保存到**: `scratch/phase3_deep_thinking.md`

### 3.3 构建竞争性假设

**对每个核心研究问题 (来自Phase 1的知识空白)，生成2-3个竞争假设**:

**假设构建原则**:
1. **可证伪性**: 每个假设必须能被证据反驳
2. **互斥性**: 竞争假设之间应有明确区别
3. **完备性**: 假设集合应覆盖主要可能性
4. **可操作性**: 假设应能指导下一步验证

**假设模板**:
```markdown
### 研究问题: {research_question}

#### 假设 A: {hypothesis_statement}
- **描述**: [详细说明]
- **支持理由**: [基于现有证据的推理]
- **初始置信度**: 高/中/低
- **可证伪方式**: [什么证据会推翻此假设]
- **预测**: [如果假设为真，应该观察到什么]

#### 假设 B: {alternative_hypothesis}
- [同上结构]

#### 假设 C: {another_alternative}
- [同上结构]
```

**为每个核心问题生成假设集**

### 3.4 构建证据矩阵

**创建假设-证据映射表**:

| 证据编号 | 证据内容 | 来源 | 可信度 | H1 | H2 | H3 | H4 | H5 |
|---------|---------|-----|--------|----|----|----|----|-----|
| E001 | [evidence] | [src] | 高 | ++ | 0 | - | + | 0 |
| E002 | [evidence] | [src] | 中 | + | ++ | 0 | -- | + |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |

**评分系统**:
- `++` : 强支持
- `+`  : 支持
- `0`  : 中性/不相关
- `-`  : 反对
- `--` : 强反对

**额外标注**:
- 每条证据标注可信度 (高/中/低)
- 识别关键证据 (critical evidence) 
- 标记证据空白 (需要Phase 4填补)

**保存到**: `scratch/phase3_hypotheses.md`

### 3.5 Interactive Checkpoint (如果启用)
```
如果 interactive=true:
  向用户展示:
    - 所有假设及其初始置信度
    - 证据矩阵摘要
    - 关键证据空白
  询问: "假设构建完成。是否需要调整假设或添加约束？(继续/修改假设/添加约束)"
  等待用户输入
```

**预算时长**: 60-90 秒

---

## Step 4: Phase 4 — 深度验证 (Deep Verification)

**目标**: 通过反证搜索、多智能体辩论、第一性原理分析来验证假设

### 4.1 定向反证搜索

**对每个高置信度假设，主动寻找反驳证据**:

```
对于每个置信度="高"的假设:
  
  # 生成反证查询
  anti_query_1 = "为什么 {hypothesis} 可能是错误的"
  anti_query_2 = "{hypothesis} 的反例和失败案例"
  
  # 并行启动2个Researcher智能体寻找反证
  task agent_type=ClaudeResearcher mode=background:
  "寻找反驳以下假设的证据:
  假设: {hypothesis}
  查询: {anti_query_1}, {anti_query_2}
  要求: 专注于反例、反对观点、失败案例"
  
  task agent_type=GeminiResearcher mode=background:
  "从多个角度挑战以下假设:
  假设: {hypothesis}
  要求: 寻找矛盾数据、替代解释、边界条件"
  
  # 收集结果
  read_agent wait=true timeout=90
```

**整合反证**:
- 将新发现的反证添加到证据矩阵
- 重新评估假设置信度
- 识别假设的适用边界

**保存到**: `scratch/phase4_counter_evidence.md`

### 4.2 Council 辩论

**选择1-2个最核心/最有争议的假设进行多智能体辩论**:

```
skill: Council
workflow: Debate
topic: "
辩题: {最核心假设的陈述}

背景: {研究主题和context}

材料: {phase2_materials.md 摘要}

要求: 4个角色从各自专业角度辩论此假设的有效性
"
rounds: 3
roles: ["Architect", "Designer", "Engineer", "Researcher"]
```

**辩论轮次**:
1. **Round 1 - 初始立场**: 每个角色陈述观点
2. **Round 2 - 交叉质疑**: 角色之间互相挑战
3. **Round 3 - 综合结论**: 达成共识或识别分歧

**从辩论中提取**:
- 每个角色的核心论点
- 不同视角下的优先级差异
- 被多角色认同的稳健结论
- 无法解决的根本性分歧

**保存到**: `scratch/phase4_council_debate.md`

### 4.3 FirstPrinciples 分析

**对核心研究问题进行第一性原理分解**:

```
skill: FirstPrinciples
prompt: "对以下研究问题进行第一性原理分析:

问题: {核心研究问题}

当前主流观点: {主流假设}

要求:
1. 解构 - 将问题分解到基础组件
2. 质疑 - 识别并挑战所有隐含假设
3. 重构 - 从基本原理重新推导结论
4. 边界 - 区分硬约束、软约束、假设

材料: {phase2_materials.md 相关部分}
"
```

**FirstPrinciples输出应包含**:
- 问题的基础构成要素
- 被质疑的隐含假设列表
- 从基础原理重新推导的逻辑链
- 硬约束 vs 软约束 vs 纯假设的分类

**保存到**: `scratch/phase4_firstprinciples.md`

### 4.4 更新假设置信度

**综合所有Phase 4的证据**:

1. **整合新证据**:
   - 反证搜索结果 → 证据矩阵
   - Council辩论论点 → 证据矩阵
   - FirstPrinciples洞察 → 证据矩阵

2. **重新计算置信度**:
   ```
   对每个假设:
     支持分数 = sum(支持证据 × 可信度)
     反对分数 = sum(反对证据 × 可信度)
     净分数 = 支持分数 - 反对分数
     
     新置信度 = 
       if 净分数 > threshold_high: "高"
       elif 净分数 > threshold_medium: "中"
       else: "低"
   ```

3. **标注假设状态**:
   - ✅ **已验证**: 多方证据强支持，反证弱
   - ⚠️ **部分成立**: 在特定条件下成立
   - ❌ **已推翻**: 反证强，需修正或放弃
   - ❓ **不可解**: 证据不足或根本性分歧

4. **记录无法解决的分歧**:
   - 列出所有"不可解"的假设
   - 说明分歧的根本原因
   - 提出未来可能解决的方法

**更新**: `scratch/phase3_hypotheses.md` (添加Phase 4验证结果)

### 4.5 Interactive Checkpoint (如果启用)
```
如果 interactive=true:
  向用户展示:
    - 更新后的假设置信度
    - 关键洞察来自Council和FirstPrinciples
    - 被验证/推翻的假设
  询问: "深度验证完成。是否需要进一步验证特定假设？(继续/深入验证/调整假设)"
  等待用户输入
```

**预算时长**: 120-180 秒

---

## Step 5: Phase 5 — 综合输出 (Synthesis & Output)

**目标**: 生成高质量研究报告，并实现知识的长期沉淀

### 5.1 生成综合研究报告

**按照 OutputFormat.md (deep level) 模板生成**:

```markdown
# {Topic} 深度研究报告

**研究ID**: {work_id}  
**研究深度**: Deep  
**完成时间**: {timestamp}  
**研究时长**: {duration}

---

## 执行摘要 (Executive Summary)

[5句话总结核心发现]
1. {最重要的发现}
2. {第二重要的发现}
3. {关键洞察}
4. {主要争议或不确定性}
5. {核心行动建议}

---

## 核心发现 (Key Findings)

### Finding 1: {核心发现陈述}

**置信度**: ⭐⭐⭐⭐⭐ (高/中/低)

**支持证据**:
- [证据1 - 来源 - 可信度]
- [证据2 - 来源 - 可信度]
- [证据3 - 来源 - 可信度]

**反对证据**:
- [反证1 - 来源 - 可信度]

**洞察**: [为什么这个发现重要，其二阶效应是什么]

**适用边界**: [此发现在什么条件下成立]

---

[重复 Finding 2-10...]

---

## 假设分析 (Hypothesis Analysis)

### 研究问题1: {question}

| 假设 | 最终置信度 | 状态 | 关键证据 | 结论 |
|------|-----------|------|---------|------|
| H1: {hypothesis} | 高 | ✅ 已验证 | E1, E5, E7 | [简述结论] |
| H2: {hypothesis} | 低 | ❌ 已推翻 | E3反驳 | [简述原因] |
| H3: {hypothesis} | 中 | ⚠️ 部分成立 | E2, E4支持但E6限制 | [简述条件] |

**证据矩阵** (完整版见附录)

---

## 深度洞察 (Deep Insights)

### 从 Council 辩论中提炼
- **Architect视角**: {核心论点}
- **Designer视角**: {核心论点}
- **Engineer视角**: {核心论点}
- **Researcher视角**: {核心论点}
- **共识点**: {多角色一致认同的结论}
- **根本性分歧**: {无法调和的观点差异及原因}

### 从 FirstPrinciples 分析中提炼
- **被质疑的假设**: {哪些常识性假设其实是可疑的}
- **基础原理重构**: {从第一性原理推导出的核心逻辑}
- **硬约束识别**: {不可改变的物理/经济/政治约束}

### 从 BeCreative 深度思考中提炼
- **隐藏模式**: {非显而易见的趋势}
- **二阶效应**: {长期和间接影响}
- **跨领域类比**: {其他领域的相似案例及启示}

---

## 行动建议 (Action Recommendations)

### 立即行动 (Immediate)
1. **[行动1]** - 基于: {finding_id} - 优先级: 高
   - 具体步骤: {详细说明}
   - 预期影响: {expected outcome}

2. **[行动2]** - 基于: {finding_id} - 优先级: 高
   - ...

### 短期行动 (1-3 months)
3. **[行动3]** - 基于: {finding_id} - 优先级: 中
   - ...

### 长期规划 (3-12 months)
4. **[行动4]** - 基于: {finding_id} - 优先级: 中
   - ...

---

## 后续研究方向 (Follow-up Research Directions)

1. **[研究方向1]**: {未解决的关键问题}
   - **为什么重要**: {impact}
   - **所需资源**: {what's needed}
   - **预期时长**: {estimated duration}

2. **[研究方向2]**: {Phase 4中发现的新问题}
   - ...

3. **[研究方向3]**: {根本性分歧需要的进一步验证}
   - ...

---

## 附录 (Appendices)

### A. 完整证据矩阵
[详细的假设-证据映射表]

### B. 所有来源列表
[按主题分类的完整来源清单，包含URL]

### C. 方法论说明
- 研究智能体: ClaudeResearcher, GeminiResearcher, CodexResearcher, GrokResearcher
- 验证方法: Council辩论, FirstPrinciples分析, 反证搜索
- 数据来源: [列出所有使用的技能和工具]

### D. 局限性声明
- [研究过程中的限制]
- [数据可得性的限制]
- [时间和资源的限制]
- [潜在偏差的说明]

---

**生成时间**: {timestamp}  
**Work ID**: {work_id}
```

**保存到**: `scratch/final_report.md`

### 5.2 URL 验证 (CRITICAL)

**对报告中的所有URL执行验证**:

```bash
# 提取所有URL
grep -Eo 'https?://[^ )]+' scratch/final_report.md > scratch/urls.txt

# 验证每个URL
while read url; do
  # 尝试 WebFetch
  status=$(web_fetch url="$url" 2>&1 | grep -c "error")
  
  if [ $status -gt 0 ]; then
    # WebFetch失败，尝试 curl
    http_code=$(curl -s -o /dev/null -w "%{http_code}" --max-time 10 "$url")
    
    if [ "$http_code" != "200" ]; then
      echo "DEAD: $url (HTTP $http_code)" >> scratch/dead_links.txt
    fi
  fi
done < scratch/urls.txt
```

**处理死链接**:
- 从报告中移除无法访问的URL
- 在来源列表中标注 `[链接失效]`
- 尝试在Wayback Machine查找存档版本

**处理无法验证的链接**:
- 需要登录/付费墙: 标注 `[需要访问权限]`
- 超时/不稳定: 标注 `[未验证 - 连接不稳定]`
- 保留URL但添加警告标注

**更新报告**: `scratch/final_report.md` (移除/标注问题链接)

### 5.3 完整持久化

#### 5.3.1 创建历史记录目录

```bash
topic_slug=$(echo "{topic}" | sed 's/[^a-zA-Z0-9]/_/g' | tr '[:upper:]' '[:lower:]')
history_dir=~/.claude/History/research/$(date +%Y-%m-%d)_${topic_slug}
mkdir -p "$history_dir"
```

#### 5.3.2 保存核心文件

```bash
cp scratch/final_report.md "$history_dir/report.md"
cp scratch/phase2_materials.md "$history_dir/sources.md"
cp scratch/phase3_hypotheses.md "$history_dir/hypotheses.md"
cp metadata.json "$history_dir/metadata.json"

# 可选: 保存所有中间文件
cp -r scratch/* "$history_dir/scratch/"
```

#### 5.3.3 Zettelkasten 知识集成

**如果 KnowledgeManager 可用**:

```
skill: KnowledgeManager
action: create_literature_notes
sources: [从phase2_materials.md提取的3-5个最重要来源]
for each source:
  create:
    filename: {YYYYMMDD}_{source_slug}.md
    type: Literature Note
    content:
      - 来源元数据
      - 核心论点摘要
      - 关键引用
      - 个人思考
      - 相关主题标签
```

```
skill: KnowledgeManager
action: create_permanent_notes
insights: [从final_report.md提取的2-3个核心洞察]
for each insight:
  create:
    filename: {YYYYMMDD}_{insight_slug}.md
    type: Permanent Note
    content:
      - 原子化陈述 (一个核心idea)
      - 支持此idea的证据链
      - 与其他笔记的连接
      - 实际应用场景
      - 相关主题标签
```

```
skill: KnowledgeManager
action: create_index_note
topic: {topic}
content:
  - 研究主题概述
  - 指向所有相关Literature Notes的链接
  - 指向所有相关Permanent Notes的链接
  - 主要发现的结构化索引
  - 后续研究方向的链接
filename: {YYYYMMDD}_index_{topic_slug}.md
```

**如果 KnowledgeManager 不可用**，手动创建:

```bash
# Literature Notes
for source in [top 3-5 sources]; do
  create ~/.claude/Knowledge/Literature/{timestamp}_{source_slug}.md
done

# Permanent Notes
for insight in [top 2-3 insights]; do
  create ~/.claude/Knowledge/Permanent/{timestamp}_{insight_slug}.md
done

# Index Note
create ~/.claude/Knowledge/Index/{timestamp}_index_{topic_slug}.md
```

### 5.4 最终语音通知

```bash
# 提取核心结论 (final_report.md的第一个Finding)
core_conclusion=$(grep -A 5 "### Finding 1:" scratch/final_report.md | head -n 1)

curl -X POST http://localhost:8888/notify \
  -H "Content-Type: application/json" \
  -d "{\"message\":\"DeepResearch Deep 完成: {topic} - ${core_conclusion}\",\"voice_id\":\"nPczCjzI2devNBz1zQrb\",\"title\":\"DeepResearch\"}"
```

### 5.5 返回最终报告

**向用户返回**:
1. `final_report.md` 的完整内容
2. 保存位置: `$history_dir`
3. Zettelkasten笔记链接 (如果创建)
4. Work ID 以便后续引用

**预算时长**: 60-90 秒

---

## 错误处理 (Error Handling)

### Agent 超时
```
如果任何Researcher智能体超过120秒未完成:
  - 记录日志: "Agent {agent_type} timeout after 120s"
  - 使用已收集的其他智能体结果继续
  - 在最终报告的"局限性声明"中注明
```

### Council/FirstPrinciples 不可用
```
如果 Council skill 或 FirstPrinciples skill 不可用:
  - 记录日志: "Skill {skill_name} unavailable, skipping"
  - 依赖Phase 2材料和Phase 4反证搜索继续
  - 在方法论说明中注明未使用的验证方法
```

### Fabric Patterns 不可用
```
如果 Fabric skill 不可用:
  - 使用 explore智能体手动提取洞察
  - task agent_type=explore: "从以下材料中提取15-20个原子化洞察: {phase2_materials.md}"
```

### NotebookLM 不可用
```
如果 notebooklm skill 不可用:
  - 跳过Phase 1.3步骤
  - 在phase1_baseline.md中注明: "NotebookLM查询未执行"
```

### URL 验证失败
```
如果大量URL验证失败 (>30%):
  - 检查网络连接
  - 如果网络正常，保留URL但添加警告: "[⚠️ 本报告生成时部分链接无法验证]"
```

### 磁盘空间不足
```
如果创建工作目录失败:
  - 尝试清理旧的WORK目录: rm -rf ~/.claude/MEMORY/WORK/dr-*
  - 如果仍失败，使用临时目录: /tmp/deepresearch-{work_id}
```

---

## 时间预算 (Timing Budget)

| 步骤 | 目标时长 | 最大时长 | 占比 |
|------|---------|---------|------|
| Step 0: 初始化 | 5s | 10s | 2% |
| Step 1: Phase 1 — 知识侦察 | 45s | 60s | 10% |
| Step 2: Phase 2 — 广度探索 | 90s | 150s | 25% |
| Step 3: Phase 3 — 假设构建 | 60s | 90s | 15% |
| Step 4: Phase 4 — 深度验证 | 150s | 180s | 35% |
| Step 5: Phase 5 — 综合输出 | 60s | 90s | 13% |
| **总计** | **~7 min** | **~10 min** | **100%** |

**关键时间节点**:
- 2分钟: Phase 1完成，baseline建立
- 4.5分钟: Phase 2完成，材料收集完毕
- 6分钟: Phase 3完成，假设体系建立
- 9分钟: Phase 4完成，假设验证完成
- 10分钟: Phase 5完成，最终报告生成

**优化策略**:
- 所有可并行的智能体调用必须并行执行
- 使用硬超时防止单个智能体拖延整体进度
- Interactive模式会增加等待用户输入的时间 (不计入时间预算)

---

## 质量保证检查清单 (QA Checklist)

**在完成前，确认以下所有项**:

### Phase 1 ✓
- [ ] 已搜索 KnowledgeManager / 本地Knowledge目录
- [ ] 如提供sources，已扫描所有文件/目录
- [ ] phase1_baseline.md 包含: 现有知识全景 + 5-10个知识空白 + 3-5个初始假设

### Phase 2 ✓
- [ ] 已启动4个Researcher智能体 (Claude/Gemini/Codex/Grok)
- [ ] 已检查是否需要Tier 3/4来源 (BrightData/Apify/SECUpdates/GitHub)
- [ ] phase2_materials.md 包含: 主题聚类 + 来源去重 + 一致性映射 + 可信度评估

### Phase 3 ✓
- [ ] 已尝试使用Fabric patterns提取洞察 (或手动提取15-20个洞察)
- [ ] 已调用BeCreative进行深度思考
- [ ] phase3_hypotheses.md 包含: 每个研究问题的2-3个竞争假设 + 证据矩阵

### Phase 4 ✓
- [ ] 已对高置信度假设进行反证搜索
- [ ] 已调用Council进行多智能体辩论
- [ ] 已调用FirstPrinciples进行基础原理分析
- [ ] 已更新所有假设的置信度和状态

### Phase 5 ✓
- [ ] final_report.md 包含: 执行摘要 + 5-10个Key Findings + 假设分析 + 深度洞察 + 行动建议 + 后续研究方向
- [ ] 已验证所有URL，移除/标注失效链接
- [ ] 已保存到 ~/.claude/History/research/
- [ ] 已创建 Zettelkasten 笔记 (3-5 Literature Notes + 2-3 Permanent Notes + 1 Index Note)
- [ ] 已发送最终语音通知

---

## 使用示例 (Usage Examples)

### 示例 1: 基础调用

```
DeepResearch:
  depth: deep
  topic: "大语言模型的涌现能力 (emergent abilities) 是否真实存在"
  interactive: false
```

**预期输出**:
- 10分钟内完成
- 4个Researcher智能体并行搜索学术、技术、多元、逆向视角
- Council辩论"涌现能力"的存在性
- FirstPrinciples分析"涌现"的定义和评估标准
- 最终报告包含对不同假设的置信度评估

### 示例 2: 带本地来源

```
DeepResearch:
  depth: deep
  topic: "我们公司的2024 Q4销售数据分析"
  sources:
    - ~/Documents/Sales_Q4_2024.xlsx
    - ~/Documents/Customer_Feedback/
    - ~/Documents/Competitor_Analysis.pdf
  interactive: true
```

**预期输出**:
- Phase 1会加载并分析所有本地文件
- Excel数据导入SQL进行结构化分析
- PDF和目录并行扫描
- Interactive模式在每个Phase后等待用户确认方向
- 最终报告整合定量数据(Excel)和定性洞察(反馈/竞品)

### 示例 3: 安全研究主题

```
DeepResearch:
  depth: deep
  topic: "2024年最新的供应链攻击趋势和防御策略"
  interactive: false
```

**预期输出**:
- Phase 2会自动检测这是安全主题，调用SECUpdates
- GrokResearcher会搜索Twitter/Reddit的实时威胁讨论
- Council辩论中Engineer会关注实现可行性，Architect会考虑系统级防御
- FirstPrinciples会分解"供应链攻击"的基础要素
- 行动建议包含立即可实施的防御措施

---

## 与其他深度级别的对比

| 特性 | Quick | Standard | Deep |
|------|-------|----------|------|
| **阶段数** | 2 | 3 | 5 |
| **Researcher智能体** | 1 | 2-3 | 4 |
| **Council辩论** | ❌ | ❌ | ✅ |
| **FirstPrinciples** | ❌ | ❌ | ✅ |
| **反证搜索** | ❌ | 简单 | 深度 |
| **假设验证** | 无 | 初步 | 完整 |
| **Zettelkasten集成** | 可选 | 可选 | 强制 |
| **目标时长** | 1-2 min | 3-5 min | 5-10 min |
| **适用场景** | 快速答疑 | 日常研究 | 关键决策 |

**选择建议**:
- 需要快速了解某个概念 → Quick
- 日常工作中的研究任务 → Standard
- 重要决策、学术研究、复杂问题 → Deep

---

## 附录: 技术实现细节

### A. Parallel Agent Execution Pattern

```bash
# 并行启动agents
agent1_id=$(task agent_type=ClaudeResearcher mode=background ...)
agent2_id=$(task agent_type=GeminiResearcher mode=background ...)
agent3_id=$(task agent_type=CodexResearcher mode=background ...)
agent4_id=$(task agent_type=GrokResearcher mode=background ...)

# 并行等待所有agents (最大120s)
read_agent agent_id=$agent1_id wait=true timeout=120 &
read_agent agent_id=$agent2_id wait=true timeout=120 &
read_agent agent_id=$agent3_id wait=true timeout=120 &
read_agent agent_id=$agent4_id wait=true timeout=120 &

wait # 等待所有后台read_agent完成

# 收集结果
result1=$(cat agent1_output.txt)
result2=$(cat agent2_output.txt)
...
```

### B. Evidence Matrix Scoring Algorithm

```python
def calculate_hypothesis_confidence(hypothesis_id, evidence_matrix):
    support_score = 0
    oppose_score = 0
    
    for evidence in evidence_matrix:
        credibility = {"高": 1.0, "中": 0.6, "低": 0.3}[evidence.credibility]
        score_map = {"++": 2, "+": 1, "0": 0, "-": -1, "--": -2}
        score = score_map[evidence.scores[hypothesis_id]]
        
        if score > 0:
            support_score += score * credibility
        elif score < 0:
            oppose_score += abs(score) * credibility
    
    net_score = support_score - oppose_score
    
    if net_score > 5:
        return "高"
    elif net_score > 2:
        return "中"
    else:
        return "低"
```

### C. URL Verification Script

```bash
#!/bin/bash
# verify_urls.sh

input_file=$1
output_file=$2
dead_links_file=$3

grep -Eo 'https?://[^ )]+' "$input_file" | sort -u | while read url; do
    http_code=$(curl -s -o /dev/null -w "%{http_code}" \
                     --max-time 10 \
                     --user-agent "Mozilla/5.0" \
                     "$url")
    
    if [ "$http_code" = "200" ]; then
        echo "$url" >> "$output_file"
    else
        echo "$url (HTTP $http_code)" >> "$dead_links_file"
    fi
    
    sleep 0.5  # 避免rate limiting
done
```

---

## 版本历史

- **v1.0** (2024-01-XX): 初始版本，完整五阶段流程
- 未来计划: 
  - 支持自定义Researcher智能体组合
  - 支持流式输出 (边研究边展示发现)
  - 支持Resume功能 (从中断处继续)

---

**结束标记**: 本工作流定义完成  
**维护者**: DeepResearch Skill  
**最后更新**: {current_date}
