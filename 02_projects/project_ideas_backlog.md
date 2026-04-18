# 项目 Idea 储备池

> 未定稿的想法都先扔这里。每次 review 时挑 1-2 个启动。

## 评估维度（每个 idea 过一遍）

- 业务故事清晰度：能不能 30 秒讲清做什么、为谁做
- 数据可得性：数据从哪来、标注成本高不高
- 技术深度：能不能在面试展示设计取舍
- 可部署性：能不能做到有 demo
- 工作量：2-4 周能不能到 MVP

## 🎯 Bandit / 决策算法方向（差异化重点，niche = data-centric decision-making）

- [ ] **Contextual Bandit 推荐 demo**：在公开数据（MovieLens / MSLR）上对比 ε-greedy / UCB / Thompson Sampling / LinUCB 的 regret 曲线，写成 benchmark 博客
- [ ] **Bandit 驱动的 A/B 测试替代方案**：做一个"动态流量分配"工具，对比传统固定流量 A/B vs adaptive bandit，用模拟数据展示 regret 节省
- [ ] **RL-based 排序器 vs LTR baseline**：DQN / PPO 做 ranking，对比 LambdaMART，重点分析 offline evaluation 的坑
- [ ] **Off-policy evaluation 工具**：实现 IPS / Doubly Robust 估计器，做一个可视化 demo，展示 bandit 策略评估的典型问题

## LLM / GenAI / Agent 方向（实用优先）

- [ ] **带评估的 RAG 系统**：本地文档 + 向量库 + reranker + 一个真正认真的 eval 框架（用 RAGAS / trulens），大部分人只做 demo，这个做评估就能脱颖而出
- [ ] **LLM Agent 做决策优化**：例如"agent 帮你选餐 / 选股 / 选商品"，内置 bandit 做 exploration，和 niche 完美契合
- [ ] **Agent 可靠性项目**：一个复杂 agent（多 tool 调用）+ 系统的错误注入测试 + failure mode 分析报告
- [ ] **小模型微调 + 路由**：fine-tune 一个 3B/7B 模型在特定任务，做一个"小模型 + 大模型 fallback"的智能路由（cost/quality trade-off，很 data-centric）
- [ ] **LLM-as-judge 评估框架**：针对某个具体场景，做一个完整的 LLM eval 方案，包括 prompt、rubric、bias 检测、meta-eval

## 搜广推方向（主流 MLE 就业市场）

- [ ] **端到端推荐系统**：用开源数据（MovieLens / Amazon reviews / MIND）做召回+精排，重点在工程化和 online evaluation 模拟
- [ ] **多模态搜索引擎**：图像+文本 embedding，部署成可搜索服务，加 re-ranking 层
- [ ] **Cold-start 策略对比**：针对新用户/新物品的多种方案实验（meta-learning / bandit / content-based fallback）
- [ ] **学习排序对比实验**：LambdaMART vs Transformer-based rankers，在公开 LETOR / MSLR 数据上 benchmark
- [ ] **🔥 LLM + Recsys 融合**：用 LLM 做 item description enrichment / 生成推荐理由 / 冷启动 embedding，对比纯 ID-based baseline（串联两方向的亮点项目）
- [ ] **Feature Store 轻量实现**：一个微型 feature platform，展示工程化能力（可以配合上面任一项目做）

## CV / NLP / 传统 ML 方向

- [ ] **一个具体领域的分类/检测任务 + 部署**：例如商品识别、票据结构化
- [ ] **文本分类基线 + 深度对比**：从 TF-IDF 到 BERT，体现方法演进
- [ ] **时序预测系统**：股价/能源/销量，带特征工程和不确定性量化

## MLOps 方向（任一方向都能加 MLOps 色彩）

- [ ] **实验追踪 + 模型注册表**：用 MLflow / W&B 搭完整流程
- [ ] **CI/CD for ML**：加一个 GitHub Actions 训练/评估流水线
- [ ] **漂移检测服务**：部署一个监控数据漂移的小工具

## 💡 跨方向组合 idea（最契合我的 niche）

> 把两个以上方向串起来的项目——这是差异化的核心，比单一方向的项目更能讲故事。

- **Agent + Bandit**：一个 LLM agent 需要在多种工具 / 多种子模型之间做选择，用 contextual bandit 做动态路由，学习"哪类问题该用哪个工具 / 模型"。
- **Recsys + Bandit**：推荐系统的 exploration 问题，用 Thompson Sampling 做新 item 的冷启动，对比传统召回混排。
- **CV + Decision**：视觉输入（图片 / 短视频）→ embedding → 决策推荐 → bandit 迭代。可以把多相机系统里的视觉能力延展出来。
- **LLM + A/B 测试**：一个"自动 A/B 结果解读 + 建议"工具——LLM 读取实验数据，判断显著性、指出常见谬误（多重比较、季节性）、给下一步建议。Data-centric 色彩极强。
- **因果推断 + Recsys**：用 do-calculus / IPS / DR 做 off-policy evaluation，展示"为什么你的 offline metric 骗人"的分析报告。

## 选题决策（pre-MSDS 5 个月）

> 目标：2-3 个项目。至少 1 个是跨方向组合。每个必须回答"怎么服务 data-centric decision-making 叙事"。

- **项目 1（主力 · 2 个月）**：（待定）
- **项目 2（差异化 · 1.5 个月）**：（待定）
- **项目 3（快速补足 · 1 个月）**：（待定，可选）

决策日期：_________

### 决策标准

1. **串方向**：至少 1 个项目融合 2 个以上 direction
2. **有评估**：不能只是能跑，必须对比 baseline 并量化提升
3. **有业务故事**：30 秒能讲清楚为谁、解决什么问题
4. **MVP 清晰**：4 周内能到 demoable 状态（不要无限扩张）
5. **可对外**：每个项目配一篇技术博客
