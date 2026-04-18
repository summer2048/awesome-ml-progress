# ML 理论面试题

> 目标：每个话题能 3-5 分钟口头讲清楚，不照着笔记念。

## 必备话题清单（30 个）

### 基础
- [ ] Bias-variance tradeoff
- [ ] 过拟合信号 & 应对手段
- [ ] 交叉验证 & 数据泄漏
- [ ] 不平衡数据处理
- [ ] 特征工程常见技巧
- [ ] 正则化（L1/L2/dropout/early stopping）

### 经典模型
- [ ] Linear / Logistic regression 推导
- [ ] SVM 核方法直觉
- [ ] 决策树分裂准则 & 剪枝
- [ ] GBDT（XGBoost / LightGBM）的核心思想和区别
- [ ] Random Forest vs GBDT

### 深度学习
- [ ] 反向传播手推
- [ ] 优化器（SGD / Adam / AdamW）对比
- [ ] BatchNorm / LayerNorm 区别 & 为什么有效
- [ ] 梯度消失/爆炸原因 & 解决
- [ ] CNN / RNN / Transformer 对比
- [ ] Attention 机制公式 + 直觉

### LLM / 现代
- [ ] Transformer 架构细节
- [ ] Positional encoding 各种做法
- [ ] Tokenization（BPE / WordPiece / SentencePiece）
- [ ] Pretraining / SFT / RLHF / DPO 流程
- [ ] RAG 原理 & 评估
- [ ] KV cache 是什么、为什么能加速

### 评估 / 实验
- [ ] Precision/Recall/F1/AUC/PR 曲线
- [ ] NDCG / MAP / MRR
- [ ] A/B 测试设计常见陷阱
- [ ] 因果推断基础（confounding / 反事实）
- [ ] 模型校准（calibration）

### 工程
- [ ] 线上线下不一致原因
- [ ] 特征服务 vs 在线 inference 架构
- [ ] 模型监控要看哪些指标

## 使用方法

1. 每天挑 1-2 个话题写一页笔记（在本目录下 .md 文件）
2. 写完后尝试 5 分钟口头讲给自己听
3. 录音回放找语言 bug
