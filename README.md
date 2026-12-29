# Mem-Researcher

面向 **华为理论研究部难题 5「面向长期运行 LLM Agent 的高效记忆构建和查询算法」** 的课程研究项目。
基于开源数学研究智能体 [DeepMathLLM/Moonshine](https://github.com/DeepMathLLM/Moonshine) 二次开发设计资产，并配套一个**离线、可复现的确定性研究循环与评测引擎**。

> **诚实声明（请先读）**
> 1. 本仓库当前的**可执行内核是确定性 Python 程序，不是由 LLM 驱动的自主智能体**。本环境没有可用的 LLM API Key，因此没有真正启动 Moonshine 的 LLM 决策闭环；`moonshine_extension/` 提供的是面向 Moonshine 运行时的 Agent / Skill / Tool 设计资产，供具备 API Key 时接入。
> 2. 当前 `outputs/` 中的指标来自**自建合成代理基准**，**不是**官方 LoCoMo / LongMemEval-S 上的结果，也**尚未经过华为验证环境复测**，与难题中 Mem0/A-Mem >1200K tokens 的真实口径**不可直接比较**。
> 3. 因此**不声称达成三项技术目标，也不声称解决原始难题**。项目价值在于呈现「形式化问题 → 设计方法 → 迭代 → 失败路径 → 定量核验」的完整可复现证据链。

## 一、研究问题

长期运行 LLM Agent 的外部记忆系统（Mem0 [1]、A-Mem [2]、MemoryOS [3]、Nemori [4]）普遍采用**贪心式记忆固化（eager consolidation）**：每轮交互调用 LLM 做事实抽取 / 摘要 / 结构化更新。难题 5 指出现有方法的三大痛点：

- 记忆管理依赖大模型，构建记忆消耗大量 token 算力（LongMemEval-S 上 Mem0 / A-Mem 均 >1200K tokens/conversation，后端 GPT-4.1-mini）；
- 记忆抽取有损，导致查询精度无法保障；
- 多跳查询可提升精度但增加查询 token。

技术目标（相对 SOTA）：构建 token 降幅 ≥ 50%、查询 token 不额外增加、精度提升 ≥ 20%；测试步骤为「方案设计 → 基于 LoCoMo / LongMemEval-S 自验证 → 华为验证同时达成」。

## 二、本仓库做了什么

### 2.1 Moonshine 二次开发设计资产（`moonshine_extension/`）

参照课程参考汇报的改造范式，定义了可放入 Moonshine `assets/` 对应目录的资产：

| 资产 | 路径（相对 Moonshine `assets/`） | 说明 |
|---|---|---|
| 新增 Agent | `agents/builtin/mem-researcher/AGENT.md` | 工作准则「推进一个可判定对象」，加入「假设 → 测量 → 裁决 → failed_path」证据链 |
| 新增 Skill ×5 | `skills/builtin/{token-cost-modeling,lazy-consolidation-design,memory-benchmark-protocol,failed-path-analysis,complexity-bound-verification}/SKILL.md` | 面向记忆构建与查询问题的专用技能 |
| 新增 Tool ×4 | `tools/definitions/{measure_token_cost,run_memory_benchmark,analyze_failed_path,verify_complexity_bound}.md` | token 计量 / 基准 / 失败路径分析 / 复杂度核验 |
| 失败收尾规范 | 见 `AGENT.md` | 每轮失败记录 A 卡点 / B 精确数字 / C 障碍类别 / D 下一轮改进 |

> 复制方式：将 `moonshine_extension/` 下的 `agents/`、`skills/`、`tools/` 三个子目录**合并到 Moonshine 的 `assets/` 目录**下（即 `assets/agents/builtin/...`、`assets/skills/builtin/...`、`assets/tools/definitions/...`），再以 LLM 后端启动 Moonshine。本仓库未自带 LLM 运行时调用。

### 2.2 离线确定性研究循环（`mem_researcher/`）

在无法调用 LLM 的条件下，为验证方法思想与产出可审计证据，实现了一个确定性引擎：

- `benchmark.py`：用固定种子（`SEED=20261229`）生成合成对话流与五类查询（single_hop / temporal / multi_hop / update / abstention），用于**机制自测**；
- `baselines.py`：FullContext、贪心固化（Eager / Mem0-style）、A-Mem-style、多跳检索（MultiHop）四个参照；
- `methods/ded.py`：DED（Deterministic Event-triggered Diff，确定性事件触发差分记忆）v1→v4，逐版加入倒排索引、冲突消解、共现图与批量归档；
- `token_model.py`：可审计的 token 估算与逐条账本（`outputs/token_ledger.jsonl`）；
- `theory.py`：复杂度建模与定量核验；
- `agent.py`：迭代主控；`research_log.py` / `report_gen.py` / `figures.py`：结构化日志与 PDF 报告。

**迭代决策的实际情况**：`agent.py` 通过 `plan` 定义 4 个候选版本、`_diagnose` 基于当前版本的实测指标生成结构化 `failed_path`。这是**规则化/模板化的迭代编排，不是 LLM 自主假设生成**；`failed_path` 中的 `exact_numbers` 来自真实运行测量，但 `blocked_at` / `obstacle_class` / `next_idea` 的判定逻辑是按版本分支写定的。

## 三、方法与理论（含适用前提）

核心思想：用**零 LLM 的确定性事件触发 + 原文指针（无损存储）+ 分层索引**替代逐轮 LLM 贪心固化。

`theory.py` 给出 4 条复杂度/结构结论 + 1 条启发式观察，均在明确的建模假设下成立：

- **定理 1（贪心固化二次增长）**：在「每轮把全量累积记忆重喂 LLM」这一建模假设下，`B(S,T) = Ω(T²)`。**注意**：这是对一类贪心实现的抽象建模，与 Mem0 等系统的实际增量抽取 + 向量检索实现并不完全一致，故为**上界式说明而非对 SOTA 实现的精确刻画**。
- **定理 2（事件触发线性上界）**：事件率 `p ≪ 1`、触发成本 `c_g`、局部窗口 `w` 下，`B(DED,T) = O(T(c_g + p·w·L))`。
- **定理 3（原文指针无损，条件结论）**：存储单射原文指针可避免摘要环节的信息损失；但「精度优于有损系统」**仅在查询答案确实落在被检索指针集合中时成立**，并非无条件支配。
- **定理 4（查询成本与 T 解耦）**：索引式查询读取常数个片段，`Q(DED,T) = O(|q| + (k+h)L)`，不随对话长度 `T` 增长。
- **观察 5（未证明）**：触发率与精度的权衡呈准凸性、存在内点最优阈值——这是设计直觉，**尚无严格证明**。

## 四、当前自测结果（合成代理基准，非官方数据集）

| 系统 | 构建 Token | 查询 Token | 精度 |
|---|---|---|---|
| FullContext | 0 | 2,804,878 | 69.5% |
| Eager (Mem0-style) | 174,332 | 238,798 | 42.9% |
| A-Mem-style | 175,597 | 242,338 | 42.8% |
| MultiHop (Eager) | 174,332 | 294,178 | 42.9% |
| **DED-v4 (本文)** | **27,124** | **120,144** | **98.3%** |

**这些数字为什么不能当作难题成果**：
1. 评测对话与查询由模板生成，gold 答案由与检索器**同源的正则槽解析器**给出，存在自证循环；
2. 贪心基线的抽取召回率（0.86）与冲突率（0.34）为手填常数，token 节省主要来自把 LLM 调用替换为按 6 tokens/turn 记账的 CPU 触发器；
3. 与真实 LongMemEval-S / LoCoMo 的 token 量级与查询难度不可比。

完整数字见 `outputs/iteration_results.json`，失败路径见 `outputs/failed_paths.md`，PDF 报告见 `outputs/Mem-Researcher_Iteration_Report.pdf`。

## 五、复现

```bash
pip install -r requirements.txt
python scripts/run_research.py
python -m unittest discover -s tests
```

生成物：`outputs/Mem-Researcher_Iteration_Report.pdf`、`outputs/research_log/`、`outputs/failed_paths.md`、`outputs/token_ledger.jsonl`、`outputs/iteration_results.json`、`outputs/report_data.json`、`outputs/figures/`。

## 六、目录结构

```text
mem_researcher/            确定性引擎：合成基准 / 基线 / DED 家族 / 理论 / 日志 / 报告
moonshine_extension/       Moonshine 二次开发设计资产（Agent / Skills / Tools）
scripts/run_research.py    一键运行入口
tests/                     确定性与目标达成测试
outputs/                   引擎运行产出（含 PDF 报告）
```

## 七、状态与后续

- **未完成（开放项）**：在官方 LoCoMo / LongMemEval-S 真实数据上评测；接入真实 LLM 后端驱动 Moonshine 决策闭环；华为验证环境复测；对观察 5 给出严格证明。
- 下一步计划：将主评测迁移至真实 LongMemEval-S 数据，以与算法无关的 gold 证据召回率与上下文 token 压缩比作为可判定指标。

## 参考文献

[1] Chhikara et al. (2025). Mem0. arXiv:2504.19413.
[2] Xu et al. (2025). A-Mem. NeurIPS 2025. arXiv:2502.12110.
[3] Kang et al. (2025). MemoryOS. arXiv:2506.06326.
[4] Nan et al. (2025). Nemori. arXiv:2508.03341.

## License

MIT
