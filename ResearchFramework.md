# DeepResearch 研究框架 (Research Framework)

系统化的多阶段深度研究方法论，用于处理复杂主题的全面调研。

---

## Phase 1: 知识侦察 (Knowledge Reconnaissance)

### 目标
建立已知知识 baseline，识别知识空白

### 输入
- 研究主题 (research topic)
- 用户指定的本地文件/目录（可选）

### 动作

1. **查询 KnowledgeManager (Zettelkasten)**
   - 搜索已有的 literature notes 和 permanent notes
   - 使用主题关键词进行全文检索
   - 提取相关的链接笔记

2. **扫描用户指定的本地文件/目录**
   - 使用 Documents 技能处理 PDF/DOCX/PPTX
   - 提取文档内容和关键信息
   - 建立本地知识图谱

3. **查询 NotebookLM**
   - 检索相关的 notebook 内容
   - 获取 source-grounded 答案
   - 提取 citations 和引用

4. **整理已知信息**
   - 汇总所有来源的已知信息
   - 标记知识空白区域
   - 识别需要深入探索的关键问题

### 输出
- **已知知识摘要**: 当前对主题的理解程度
- **知识空白清单**: 需要填补的关键问题列表

### 质量门控 (Quality Gate)
✅ **必须**: 至少识别出 3 个需要探索的关键问题
❌ **失败处理**: 记录原因，标记为低置信度继续（不阻塞）

---

## Phase 2: 广度探索 (Breadth Exploration)

### 目标
多角度收集外部信息，填补知识空白

### 输入
- Phase 1 的知识空白清单
- 研究主题

### 动作

1. **生成差异化搜索角度**
   - 为每个 Researcher 定制搜索策略
   - 确保角度互补，避免重复

2. **4个 Researcher Agent 并行搜索**

   **ClaudeResearcher** (使用 Claude WebSearch):
   - 学术深度分析
   - 战略性洞察
   - 二阶效应探索
   - 多查询分解和综合

   **GeminiResearcher** (使用 Google Gemini):
   - 多视角分析（3-10 个查询变体）
   - 矛盾观点并持
   - 全面覆盖
   - 并行调查

   **CodexResearcher** (使用 GPT-5-Codex + GPT-4 + O3):
   - 技术深度挖掘
   - 跨模型咨询（像专家同事）
   - 追踪有趣分支
   - TypeScript 和技术考古

   **GrokResearcher** (使用 xAI Grok):
   - 反叙事分析
   - 事实导向验证
   - 社会/政治议题的无偏分析
   - 长期真相 vs 短期趋势

3. **按需启用专用工具**
   - **BrightData**: Progressive URL 抓取，处理受保护页面
   - **Apify**: 社交媒体数据 (Twitter/LinkedIn/Instagram)、商业数据 (Amazon/Google Maps)

4. **收集结果去重和初步分类**
   - 合并重复信息
   - 按主题聚类
   - 标注信息来源

### 输出
- **多角度原始材料集合**: 按主题聚类的收集材料
- **信息源地图**: 各来源的覆盖范围和可信度

### 质量门控 (Quality Gate)
✅ **必须**: 至少覆盖 3 个独立信息源，材料间有交叉验证
❌ **失败处理**: 记录覆盖度不足，继续但降低后续阶段置信度

---

## Phase 3: 假设构建 (Hypothesis Formation)

### 目标
从收集材料中提炼竞争假设，识别关键分歧

### 输入
- Phase 2 的材料集合

### 动作

1. **使用 Fabric 提取核心洞察**
   ```bash
   # 提取智慧和洞察
   fabric --pattern extract_wisdom < materials.md
   fabric --pattern extract_insights < materials.md
   ```
   - 识别关键模式
   - 提炼核心论点
   - 发现隐含假设

2. **使用 BeCreative 深度分析**
   - 启用 extended thinking mode
   - 进行深度推理
   - 探索非线性联系

3. **构建竞争假设**
   - 至少提出 2 个对立假设
   - 每个假设需要：
     * 清晰的陈述
     * 支持证据列表
     * 反对证据列表
     * 初步置信度 (高/中/低)

4. **识别验证问题**
   - 列出关键分歧点
   - 标注需要进一步验证的问题
   - 优先级排序

### 输出
- **假设清单**: 包含置信度和证据的假设列表
- **验证问题清单**: 需要在 Phase 4 中验证的关键问题

### 质量门控 (Quality Gate)
✅ **必须**: 每个假设至少有 1 个支持论据和 1 个反对论据
❌ **失败处理**: 补充论据搜索或降低假设置信度

---

## Phase 4: 深度验证 (Deep Verification)

### 目标
验证、推翻或修正关键假设

### 输入
- Phase 3 的假设清单
- 验证问题清单

### 动作

1. **定向反证搜索**
   - 针对每个关键假设
   - 使用 Researcher agents 专门搜索反对证据
   - 寻找边界案例和反例

2. **Council 辩论**
   ```
   参与角色:
   - Architect: 系统设计视角
   - Designer: 用户体验和可用性视角
   - Engineer: 技术实现和可行性视角
   - Researcher: 证据和学术严谨性视角
   ```
   - 多轮辩论（默认 2-3 轮）
   - 记录不同观点
   - 识别共识和分歧

3. **FirstPrinciples 分析**
   - 解构假设到基本组成部分
   - 挑战每个基础假设
   - 从第一性原理重建结论
   - 验证逻辑链完整性

4. **综合更新置信度**
   - 整合辩论结果和新证据
   - 更新假设置信度
   - 标注未解决的分歧
   - 记录证据链

### 输出
- **验证后的假设**: 包含完整证据链和更新置信度
- **未解决的分歧**: 仍存在争议的问题
- **关键洞察**: 验证过程中的意外发现

### 质量门控 (Quality Gate)
✅ **必须**: 核心假设的置信度需有明确判定（高/中/低）
❌ **失败处理**: 标记为"需要更多研究"

### Exhaustive 模式
当 `exhaustive=true` 时:
- 重复 Phase 4 最多 2-3 轮
- 每轮针对前一轮发现的新问题
- 直到假设收敛或达到最大迭代次数

---

## Phase 5: 综合输出 (Synthesis & Persistence)

### 目标
生成结构化报告并持久化知识

### 输入
- 所有前序阶段的输出 (Phase 1-4)

### 动作

1. **生成结构化研究报告**
   - 按照 `OutputFormat.md` 模板
   - 包含完整的证据链和引用
   - 清晰标注置信度
   - 附上未解决问题

2. **URL 验证**
   ```bash
   # 所有输出的 URL 必须验证
   curl -I <url> || webfetch <url>
   ```
   - 确保所有引用 URL 可访问
   - 移除失效链接或标注为 [已失效]
   - 保存 web archive 链接（如需要）

3. **保存报告到历史目录**
   ```
   ~/.claude/History/research/YYYY-MM-DD_topic/
   ├── final_report.md
   ├── phase1_baseline.md
   ├── phase2_materials.md
   ├── phase3_hypotheses.md
   ├── phase4_verification.md
   └── sources.json
   ```

4. **写入 Zettelkasten 知识库**

   **Literature Note** (文献笔记):
   ```markdown
   # L-YYYYMMDD-topic
   
   ## Source
   [来源信息和 URL]
   
   ## Summary
   [原文摘要，保持客观]
   
   ## Key Points
   - 要点 1
   - 要点 2
   
   ## Related
   [[相关笔记链接]]
   ```

   **Permanent Note** (永久笔记):
   ```markdown
   # P-YYYYMMDD-insight
   
   ## Insight
   [原子化的洞察，用自己的话]
   
   ## Context
   [为什么这个洞察重要]
   
   ## Connections
   - [[相关概念 1]]
   - [[相关概念 2]]
   
   ## Source
   [[L-YYYYMMDD-topic]]
   ```

   **Index Note** (索引笔记):
   ```markdown
   # I-topic-name
   
   ## Overview
   [主题概述]
   
   ## Permanent Notes
   - [[P-YYYYMMDD-insight1]]
   - [[P-YYYYMMDD-insight2]]
   
   ## Literature Notes
   - [[L-YYYYMMDD-source1]]
   - [[L-YYYYMMDD-source2]]
   ```

5. **生成后续研究方向建议**
   - 基于未解决问题
   - 识别新的研究价值
   - 提供下一步行动建议

### 输出
- **完整研究报告**: 符合 OutputFormat.md 的最终报告
- **知识库更新**: Zettelkasten 中的新笔记
- **后续建议**: 可选的深入研究方向

### 质量门控 (Quality Gate)
✅ **必须**: 所有引用 URL 已验证，报告完整
❌ **失败处理**: 标注未完成部分，仍输出报告

---

## Cross-Phase Rules (跨阶段规则)

### Interactive 模式

当 `interactive=true` 时，在每个 Phase 完成后:

1. **展示关键发现摘要**
   ```
   ## Phase N 完成
   
   ### 关键发现
   - 发现 1
   - 发现 2
   
   ### 当前方向
   [下一步计划]
   ```

2. **使用 ask_user 询问用户**
   ```
   是否需要调整方向？
   - 继续按当前方向
   - 调整焦点到 [某个方向]
   - 补充额外约束
   ```

3. **接受用户补充**
   - 新的信息源
   - 约束条件
   - 优先级调整

4. **用户确认后进入下一阶段**

### Voice 通知

每个 Phase 开始时发送通知:

```bash
curl -s -X POST http://localhost:8888/notify \
  -H "Content-Type: application/json" \
  -d '{
    "message": "DeepResearch Phase N: [阶段名称] 开始",
    "title": "DeepResearch"
  }'
```

**Phase 通知文案**:
- Phase 1: "知识侦察阶段 - 扫描现有知识库"
- Phase 2: "广度探索阶段 - 多角度收集信息"
- Phase 3: "假设构建阶段 - 提炼竞争假设"
- Phase 4: "深度验证阶段 - 验证关键假设"
- Phase 5: "综合输出阶段 - 生成最终报告"

### 工作目录结构

**临时工作文件** (`~/.claude/MEMORY/WORK/{work_id}/scratch/`):

```
{work_id}/
├── scratch/
│   ├── phase1_baseline.md       # 已知知识 baseline
│   ├── phase2_materials.md      # 收集的原始材料
│   ├── phase3_hypotheses.md     # 假设清单
│   ├── phase4_verification.md   # 验证结果
│   └── phase5_report.md         # 最终报告草稿
└── output/
    └── final_report.md          # 完成的报告
```

**历史归档** (`~/.claude/History/research/YYYY-MM-DD_topic/`):

```
YYYY-MM-DD_topic/
├── final_report.md              # 最终报告
├── phase1_baseline.md           # 各阶段输出副本
├── phase2_materials.md
├── phase3_hypotheses.md
├── phase4_verification.md
├── sources.json                 # 所有来源的结构化数据
└── metadata.json                # 研究元数据
```

### 错误处理策略

**Agent 超时**:
```
IF agent_timeout THEN
  - 记录超时的 agent
  - 使用已有结果继续
  - 在报告中标注数据来源不完整
```

**外部工具不可用**:
```
降级策略:
1. BrightData 不可用 → 降级到 curl
2. curl 失败 → 降级到 WebFetch
3. WebFetch 失败 → 跳过该 URL，记录失败
```

**质量门控未通过**:
```
IF quality_gate_failed THEN
  - 记录失败原因到工作日志
  - 标记相关输出为低置信度
  - 继续流程（不阻塞）
  - 在最终报告中明确标注
```

**数据源冲突**:
```
IF conflicting_sources THEN
  - 记录所有冲突观点
  - 标注每个观点的来源和可信度
  - 在 Phase 4 中重点验证冲突点
  - 最终报告中保留分歧，不强行统一
```

---

## 使用示例

### 基础使用
```
研究主题：区块链在供应链中的应用
模式：default (非 interactive)
```

### Interactive 使用
```
研究主题：AI 安全对齐的最新进展
模式：interactive
本地文件：~/Documents/ai-safety-papers/
```

### Exhaustive 使用
```
研究主题：量子计算对密码学的影响
模式：exhaustive
Phase 4 迭代：3 轮
```

---

## 质量标准

### 优秀研究报告的特征
- ✅ 至少 3 个独立信息源交叉验证
- ✅ 明确标注假设的置信度
- ✅ 包含支持和反对证据
- ✅ 所有 URL 已验证可访问
- ✅ 知识已持久化到 Zettelkasten
- ✅ 清晰的后续研究方向

### 常见陷阱
- ❌ 单一信息源（缺乏交叉验证）
- ❌ 只收集支持证据（确认偏误）
- ❌ 失效的 URL 引用
- ❌ 过度自信的结论
- ❌ 知识未持久化（研究白做）

---

## 版本历史

- v1.0 (2024): 初始框架
- 定期更新：根据实际使用反馈优化流程

---

**注**: 本框架遵循 PAI 系统的 Constitutional Principles 和 Quality Standards。
