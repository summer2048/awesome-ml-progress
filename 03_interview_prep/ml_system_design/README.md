# ML 系统设计

> MLE 面试最重要的一环。目标：**8 道经典题**达到"能白板讲 45 分钟"的熟练度。

## 经典题目池（先学这几道）

| # | 题目 | 难点 | 优先级 |
|---|---|---|---|
| 1 | News feed ranking（类 Meta） | multi-task、scale | 高 |
| 2 | YouTube video recommendation | 召回+精排、冷启动 | 高 |
| 3 | Google/Bing search ranking | LTR、query understanding | 高 |
| 4 | Ad CTR prediction | feature engineering、calibration | 高 |
| 5 | Fraud / abuse detection | imbalance、adversarial | 中 |
| 6 | Harmful content detection | multi-modal、labeling | 中 |
| 7 | ETA / 运单匹配 | 时空、强 baseline | 中 |
| 8 | Personalized chatbot / RAG 系统 | LLM、evaluation | 高（LLM 方向必会） |

## 答题框架（Ali Aminian 的 7 步）

1. **Clarify requirements** — 业务目标、约束、scale、success metric
2. **Frame as ML problem** — 分类/回归/ranking，输入输出
3. **Data** — 数据源、标注、特征
4. **Model** — baseline → 改进，讲权衡
5. **Evaluation** — 离线 metric + 在线 metric + A/B
6. **Deployment & serving** — 模型大小、延迟、缓存、冷启动
7. **Monitoring & iteration** — 漂移、反馈循环、retraining

## 每道题的文件结构

每道题在本目录下建一个 .md：

```markdown
## [题目]

### Scoping / Clarifying
- 业务目标：
- scale：QPS / 用户数 / 数据量
- 成功指标：

### ML 建模
- 任务形式：
- 输入输出：
- 标注方式：

### 数据 & 特征
- 

### 模型方案
- Baseline：
- V1：
- V2（进阶）：
- 取舍：

### 评估
- Offline metric：
- Online metric：
- A/B 设计：

### 系统架构
（画图或用 mermaid）

### 监控 / 迭代
- 

### 常见追问
- 
```

## 进度

- [ ] 题 1：
- [ ] 题 2：
- ...
