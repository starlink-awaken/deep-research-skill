# DeepResearch — Exhaustive 模式工作流

**深度级别**: exhaustive (10-20 分钟)
**阶段**: Phase 1 → 2 → 3 → 4↺ → 5（含迭代验证）
**Agent 数量**: 9+ Researcher + Council + FirstPrinciples + AiCliRouter
**来源**: 全部 Tier 1-4

---

## Step 0: 初始化

```
curl -s -X POST http://localhost:8888/notify -H "Content-Type: application/json" \
  -d '{"message": "DeepResearch Exhaustive 模式开始: {topic}"}'
```

1. 生成 work_id: `dr-{timestamp}`
2. 创建工作目录: `~/.claude/MEMORY/WORK/{work_id}/scratch/`
3. 解析参数:
   - `topic`: 研究主题（必需）
   - `sources`: 本地文件/目录路径（可选）
   - `interactive`: 是否在阶段间暂停（默认 false）
4. 初始化迭代计数器: `iteration = 0, max_iterations = 3`
5. 记录开始时间用于耗时统计

---

## Step 1: Phase 1 — 知识侦察 (60-90 seconds)

### 1a: 穷尽式知识库搜索

使用多个 explore agent 并行查询 KnowledgeManager:
- 查询变体 1: 主题原文搜索
- 查询变体 2: 同义词/近义词搜索
- 查询变体 3: 上位概念搜索（更宽泛的领域）

```
# 并行启动
task agent_type=explore: "在 ~/Knowledge/ 中搜索与 '{topic}' 直接相关的笔记" mode=background
task agent_type=explore: "在 ~/Knowledge/ 中搜索与 '{topic_synonyms}' 相关的笔记" mode=background
task agent_type=explore: "在 ~/Knowledge/ 中搜索 '{broader_domain}' 领域的笔记" mode=background
```

### 1b: 深度本地文件扫描

如果 --sources 提供了文件/目录:

| 文件类型 | 处理方式 |
|---------|---------|
| `.md` / `.txt` | 直接 view 读取 |
| `.pdf` | Documents 技能 PDF 提取 |
| `.docx` | Documents 技能 DOCX 提取 |
| `.pptx` | Documents 技能 PPTX 提取 |
| `.xlsx` / `.csv` | 加载到 SQL 工具做结构化查询 |
| 代码文件 | grep/view 提取关键信息 |
| 超过 50KB 的文件 | 使用 Fabric summarize 提取摘要 |

多文件使用 explore agent 并行扫描。

### 1c: NotebookLM 深度查询

如果主题可能有相关 Notebook:
- 调用 notebooklm 技能查询
- 提取文档驱动的引用回答

### 1d: 综合 Baseline 编制

输出结构:
- **已知知识详图**: 对主题的完整现有认知
- **8+ 关键研究问题**: 按优先级排序
- **初始假设种子**: 基于已有知识的初步假设
- **来源交叉引用**: 不同来源间的一致性和冲突

保存到 `{scratch}/phase1_baseline.md`

### Interactive 检查点

如果 interactive=true:
- 展示知识 baseline 摘要
- ask_user 确认研究方向、补充约束或追加问题

---

## Step 2: Phase 2 — 广度探索 (180-300 seconds)

### 2a: 生成 9 个创意搜索角度

使用 BeCreative (extended thinking) 生成差异化角度:

**ClaudeResearcher (3 个角度)**:
- 角度 1: 学术/理论深度 — 该领域的学术前沿和理论基础
- 角度 2: 战略/长期分析 — 二阶效应和长期趋势
- 角度 3: 历史/演变 — 历史发展脉络和关键转折点

**GeminiResearcher (3 个角度)**:
- 角度 4: 多利益相关方 — 不同角色如何看待这个问题
- 角度 5: 跨领域类比 — 其他领域的类似模式和解决方案
- 角度 6: 反直觉/逆向 — 挑战主流观点的证据

**GrokResearcher (3 个角度)**:
- 角度 7: 反叙事 — 主流媒体可能忽略的视角
- 角度 8: 数据驱动 — 统计数据和实证研究
- 角度 9: 实时社交 — 社交媒体上的当前讨论和趋势

### 2b: 启动 9 个 Agent 线程 (并行)

```
# 第一组: ClaudeResearcher × 3
task agent_type=ClaudeResearcher: "[角度1 query]" mode=background  → agent-A1
task agent_type=ClaudeResearcher: "[角度2 query]" mode=background  → agent-A2
task agent_type=ClaudeResearcher: "[角度3 query]" mode=background  → agent-A3

# 第二组: GeminiResearcher × 3
task agent_type=GeminiResearcher: "[角度4 query]" mode=background  → agent-B1
task agent_type=GeminiResearcher: "[角度5 query]" mode=background  → agent-B2
task agent_type=GeminiResearcher: "[角度6 query]" mode=background  → agent-B3

# 第三组: GrokResearcher × 3
task agent_type=GrokResearcher: "[角度7 query]" mode=background  → agent-C1
task agent_type=GrokResearcher: "[角度8 query]" mode=background  → agent-C2
task agent_type=GrokResearcher: "[角度9 query]" mode=background  → agent-C3
```

硬超时: 300 秒。使用 read_agent wait=true 收集全部结果。

### 2c: CodexResearcher 技术深挖

如果主题涉及技术维度:
```
task agent_type=CodexResearcher: "[技术实现细节 query]" mode=background
```
利用 O3、GPT-5-Codex 进行跨模型分析。

### 2d: 激活全部相关 Tier 3/4 来源

根据主题关键词自动判断:

| 条件 | 动作 |
|------|------|
| 发现重要但无法访问的 URL | BrightData 4层递进抓取 |
| 主题涉及社交媒体 | Apify (Instagram/LinkedIn/TikTok/YouTube) |
| 主题涉及商业/竞品 | Apify (Google Maps/Amazon) |
| 主题涉及安全领域 | SECUpdates 安全情报 |
| 主题涉及开源/代码 | GitHub search_code |

### 2e: 综合材料处理

1. **全量去重**: 跨 9+ 来源去除重复信息
2. **主题聚类**: 按主题将材料分组
3. **冲突标记**: 标注来源间的矛盾和分歧
4. **来源可信度评分**: 高(学术/官方) / 中(行业) / 低(社交/博客)
5. **信息完整性评估**: 哪些领域信息充足，哪些仍有空白

保存到 `{scratch}/phase2_materials.md`

### Interactive 检查点

如果 interactive=true:
- 展示材料概览和关键发现
- ask_user 确认是否需要在特定方向深挖

---

## Step 3: Phase 3 — 假设构建 (90-120 seconds)

### 3a: 多层洞察提取

使用 Fabric 模式（如可用）:
- `extract_wisdom`: 核心智慧和深层洞察
- `extract_insights`: 可行动的洞见
- `analyze_claims`: 关键论点的有效性分析
- 目标: 生成 24-30 个原子化洞察点（参照 ExtractAlpha 模式）

### 3b: 扩展深度思考

使用 BeCreative (maximum creativity mode):
- 聚焦: 二阶效应、跨领域模式、反直觉发现
- 识别: 低概率但高影响的洞察
- 方法: 将洞察分类为「共识」「争议」「盲点」

### 3c: 全面假设构建

参照 HypothesisProtocol.md:
- 每个关键研究问题生成 2-3 个竞争假设
- 所有假设必须可证伪 (falsifiable)
- 标注初始置信度和推理依据
- 假设间应互斥或有明确差异

### 3d: 完整证据矩阵

```markdown
| 证据 | 来源 | 可信度 | 时效性 | H1 | H2 | H3 |
|------|------|--------|--------|----|----|-----|
| 证据A | [来源] | 高 | 2025 | ++ | - | 0 |
| 证据B | [来源] | 中 | 2024 | 0 | ++ | + |
```

标注: ++(强支持) / +(弱支持) / 0(中性) / -(弱反对) / --(强反对)

### 3e: 验证目标优先级排序

按 **影响力 × 不确定性** 排序假设:
- 高影响 × 高不确定 → Phase 4 优先验证
- 高影响 × 低不确定 → 快速确认即可
- 低影响 → 记录但不优先验证

保存到 `{scratch}/phase3_hypotheses.md`

### Interactive 检查点

如果 interactive=true:
- 展示假设清单和优先级
- ask_user 调整优先级或补充假设

---

## Step 4: Phase 4 — 深度验证 (迭代, 每轮 150-240 seconds)

**迭代循环**: 最多 3 轮，直到满足收敛条件。

### 每轮迭代流程:

#### 4a: 定向反证搜索 (并行)

针对 top 3 假设，专门搜索反面证据:

```
# 为每个高置信假设搜索反证
task agent_type=ClaudeResearcher: "有什么证据表明 '{hypothesis_1}' 是错误的？" mode=background
task agent_type=GeminiResearcher: "从反面角度分析 '{hypothesis_2}'，找出其弱点" mode=background
task agent_type=GrokResearcher: "challenge the claim that '{hypothesis_3}'" mode=background
```

#### 4b: Council 完整辩论 (3 轮)

调用 Council 技能 Debate 工作流:
- **辩论主题**: 最具争议的 1-2 个假设
- **4 个角色**:
  - Architect: 系统性/长期视角 — "从架构角度看..."
  - Designer: 用户/实际使用视角 — "从用户体验看..."
  - Engineer: 技术实现/可行性 — "从实现角度看..."
  - Researcher: 数据/证据视角 — "根据数据..."
- **3 轮辩论**:
  - Round 1: 初始立场陈述
  - Round 2: 回应和挑战
  - Round 3: 综合和最终推荐
- **捕获**: 收敛点、剩余分歧、意外洞察

#### 4c: FirstPrinciples 根因分析

调用 FirstPrinciples 技能:
1. **解构 (Deconstruct)**: 核心研究问题的组成要素是什么？
2. **挑战 (Challenge)**: 分类每个约束:
   - 硬约束: 物理/现实限制（不可改变）
   - 软约束: 政策/选择（可改变）
   - 假设: 未验证的信念（可能是错的）
3. **重建 (Reconstruct)**: 仅从已验证事实出发，最优结论是什么？

#### 4d: 多模型交叉验证

通过 AiCliRouter 调用多个 AI 模型:
- 将关键假设提交给不同模型
- 对比: 模型共识 = 强信号，模型分歧 = 需更深挖掘
- 关注模型间给出不同结论的领域

#### 4e: 收敛评估

更新证据矩阵，重新评估所有假设置信度。

**收敛条件** (满足任一即停止迭代):

1. ✅ 所有核心假设置信度 ≥ 80% 或已标记为「不可判定」
2. ✅ 连续两轮未产生新的实质性证据
3. ✅ 达到最大迭代次数 (iteration = 3)

**未收敛时**:
- `iteration++`
- 调整搜索策略（换角度、换来源、换模型）
- 回到 4a 继续

保存每轮结果到 `{scratch}/phase4_verification_round{N}.md`

### Interactive 检查点

如果 interactive=true:
- 展示本轮验证结果和假设更新
- ask_user 决定是否继续迭代或调整方向

---

## Step 5: Phase 5 — 综合输出 (90-120 seconds)

### 5a: 生成 Exhaustive 级别研究报告

参照 OutputFormat.md 模板（exhaustive 级别）:

- **执行摘要**: 5 句话概括核心发现
- **研究背景**: 详细的问题陈述和已有知识
- **关键发现**: 10-15 个，每个含完整证据链
- **竞争假设分析**: 含全部迭代历史记录
- **完整证据矩阵**: 多轮更新版本
- **行动建议**: 详细 + 优先级排序
- **后续研究方向**: 5-8 个
- **知识关系图**: 发现之间的关联关系

### 5b: 严格 URL 验证

所有 URL 必须验证（可能 50+ 个）:
- 使用 explore agent 并行验证
- 分类: ✅已验证 / ⚠️未验证 / ❌不可访问
- 不可访问的 URL: 移除并标注原因

### 5c: 全面持久化

**文件系统**:

保存到 `~/.claude/History/research/YYYY-MM-DD_{topic_slug}/`:
- `report.md` — 最终报告
- `sources.md` — 来源详情
- `hypotheses.md` — 假设分析过程
- `verification_rounds/` — 所有迭代记录
  - `round_1.md`, `round_2.md`, `round_3.md`
- `metadata.json`:
  ```json
  {
    "topic": "{topic}",
    "depth": "exhaustive",
    "duration_seconds": N,
    "source_count": N,
    "agent_count": N,
    "iteration_count": N,
    "timestamp": "ISO-8601"
  }
  ```

**Zettelkasten 知识库**:

| 笔记类型 | 数量 | 存放位置 |
|---------|------|---------|
| Literature Note | 5-10 个 | `~/Knowledge/literature/` |
| Permanent Note | 5-8 个 | `~/Knowledge/permanent/` |
| Index Note | 1-2 个 | `~/Knowledge/index/` |

- Literature Note: 每个关键来源一个，含 YAML frontmatter + 来源摘要
- Permanent Note: 每个核心洞察一个，原子化表述 + 双向链接
- Index Note: 主题和子主题的概览索引，链接所有相关笔记
- 如已有相关 Index Note: 追加更新而非覆盖

### 5d: 研究延续计划

- 哪些问题仍未回答？
- 研究过程中涌现了哪些新问题？
- 建议的后续研究深度和焦点
- 推荐的额外来源和方法

### 5e: Voice 通知

```
curl -s -X POST http://localhost:8888/notify -H "Content-Type: application/json" \
  -d '{"message": "DeepResearch Exhaustive 完成: {topic} - {核心结论一句话}"}'
```

返回最终报告给用户。

---

## 错误处理

| 错误场景 | 处理方式 |
|---------|---------|
| Agent 超时 (>180s) | 跳过该 Agent，用已有结果继续 |
| 迭代未收敛 | 3 轮后强制综合最佳可用证据 |
| MCP 工具不可用 | 降级: BrightData → curl → WebFetch |
| Fabric 不可用 | 手动洞察提取 |
| Council/FirstPrinciples 不可用 | 日志记录，改用 Researcher 定向验证 |
| NotebookLM 不可用 | 跳过，在 baseline 中标注 |
| 本地文件读取失败 | 日志错误，跳过该文件 |
| URL 验证失败 | 标注 [未验证] 或 [不可访问] |

---

## 时间预算

| 步骤 | 目标耗时 | 最大耗时 |
|------|---------|---------|
| Step 0 初始化 | 5s | 10s |
| Step 1 知识侦察 | 60s | 90s |
| Step 2 广度探索 | 180s | 300s |
| Step 3 假设构建 | 90s | 120s |
| Step 4 验证 ×1 | 150s | 240s |
| Step 4 验证 ×2 (如需) | 150s | 240s |
| Step 4 验证 ×3 (如需) | 150s | 240s |
| Step 5 综合输出 | 90s | 120s |
| **合计 (1 轮验证)** | **~10 min** | **~15 min** |
| **合计 (3 轮验证)** | **~15 min** | **~25 min** |

---

## 工作流检查清单

- [ ] Step 0: Voice 通知已发送，工作目录已创建
- [ ] Step 1: 知识 baseline 完成，8+ 研究问题已识别
- [ ] Step 2: 9+ Agent 结果已收集，材料已聚类去重
- [ ] Step 3: 竞争假设已构建，证据矩阵已填充
- [ ] Step 4: 至少 1 轮验证完成，假设置信度已更新
- [ ] Step 5: 报告已生成，URL 已验证，知识库已更新
- [ ] 最终: Voice 通知完成，报告已返回用户
