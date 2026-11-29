# Consumer Finance Risk Modeling & Decision Strategy Validation

**消费金融全生命周期风险建模与决策策略验证**

Credit Risk Modeling | Scorecard Development | Risk Strategy | Fraud Detection | Model Validation

## 1. Project Overview

本项目面向消费金融业务中的全生命周期风险管理问题，基于三个公开数据集，构建覆盖贷前申请审批、贷中行为风险、贷后催收分层、多期风险预警、预期损失情景分析及开户反欺诈的六个独立建模实验。

区别于仅关注分类模型预测性能的传统信用评分项目，本项目重点研究如何将统计学习与机器学习模型转化为可解释、可验证且具有业务约束的风险决策工具。

项目主要围绕以下问题展开：

- 如何构建具有可解释性、可逐箱复算的信用评分卡？
- 如何将违约概率（PD）转化为审批阈值与风险决策？
- 如何利用历史账单与还款行为识别存量客户风险迁移？
- 如何在有限人工审核与催收产能下进行风险排序？
- 如何识别跨时间分布变化、概率失准与模型排序失效？
- 如何评估风险、额度与损失参数变化对资产组合的影响？

## 2. Project Framework

| Module | Business Scenario | Modeling Objective |
|---|---|---|
| A — Application Scoring | 贷前申请审批 | 信用评分与审批阈值优化 |
| B — Behavioral Scoring | 贷中行为管理 | 下一账期逾期风险预测 |
| C — Collection Scoring | 贷后催收管理 | 持续逾期风险与案件优先级排序 |
| D — Early Warning | 多期风险预警 | 未来两期风险状态恶化预测 |
| E — Expected Loss Analysis | 额度与损失管理 | PD、LGD、EAD 情景敏感性分析 |
| F — Fraud Detection | 开户反欺诈 | 低基率欺诈识别与审核资源配置 |

整体建模流程：

**Business Definition → Data Processing → Observation & Performance Window → Feature Engineering → Risk Modeling → Probability Calibration → Strategy Simulation → Model Validation & Monitoring**

## 3. Dataset

项目使用三个公开数据集，覆盖约 118 万条原始记录。

| Dataset | Sample Size | Application |
|---|---:|---|
| Give Me Some Credit | 150,000 | Application Scoring & Loss Analysis |
| UCI Default of Credit Card Clients | 30,000 | Behavioral Scoring, Collection & Early Warning |
| Feedzai Bank Account Fraud — Base | 1,000,000 | Fraud Detection |

**Data Sources**

- [Give Me Some Credit — Kaggle](https://www.kaggle.com/competitions/GiveMeSomeCredit/data)
- [Default of Credit Card Clients — UCI](https://doi.org/10.24432/C55S3H)
- [Bank Account Fraud Dataset — NeurIPS 2022](https://www.kaggle.com/datasets/sgpjesus/bank-account-fraud-dataset-neurips-2022)

三个数据集来源于不同机构场景与时期，分别用于独立实验，而非直接拼接构建统一客户生命周期数据库。其中 Feedzai BAF 为基于真实业务特征生成的合成数据。

## 4. Methodology

### Module A — Application Scorecard & Approval Strategy

针对贷前信用风险评估与审批决策问题，构建可解释的 WOE Logistic Regression 信用评分卡。

**Technical Methods**

- Monotonic Binning & Missing-value Binning
- Weight of Evidence（WOE）
- Information Value（IV）
- Spearman Correlation-based Feature Selection
- L2-regularized Constrained Logistic Regression
- Logit Probability Calibration
- PDO-based Score Scaling
- Scorecard Reason Codes
- Bootstrap Confidence Intervals
- Approval Cutoff Optimization

采用带非负系数约束的逻辑回归，结合 PDO 评分映射，实现从违约概率到逐变量、逐分箱信用分值的转换，并使用 HistGradientBoosting 作为非线性对照模型。

在最低审批通过率约束下，基于假设的好坏客户收益结构进行阈值优化，并在独立留样上回放冻结审批策略。

**Key Results**

- WOE-LR AUC：0.844
- KS：0.532
- AUC 95% Bootstrap CI：[0.834, 0.855]
- 审批通过率：83.8%
- 通过客群坏率：6.5%（全部通过基准）→ 2.8%
- 坏样本拦截率：64.1%

### Module B — Behavioral Risk Modeling & Model Failure Diagnosis

针对存量信用卡客户的动态风险管理问题，基于历史账单金额、还款金额、支付比例与账期状态构造时变行为特征，预测下一账期发生正滞后状态的风险。

**Technical Methods**

- Observation / Performance Window
- Temporal Feature Engineering
- Customer-level Data Partitioning
- Out-of-Time Validation（OOT）
- Population Stability Index（PSI）
- Roll-rate Analysis
- Risk Migration Diagnosis

跨月验证发现模型排序性能显著退化，AUC 从校准期的 0.659 下降至测试期的 0.377，而同期 PSI 仅为 0.0394。

通过固定客户队列的风险状态迁移分析，进一步定位到进入状态 1 的比例由 0.1% 上升至 7.4%。

该实验保留模型验证失败的结果，并讨论仅依赖 PSI 无法充分识别条件风险关系变化的问题。在缺乏原始业务日志的情况下，不对排序反转作未经验证的因果归因。

### Module C — Collection Scoring & Capacity-constrained Strategy

针对有限催收资源下的案件优先级管理问题，构建持续逾期风险预测模型，并依据风险评分进行案件分层及处置容量回放。

**Technical Methods**

- Conditional Risk Modeling
- WOE Logistic Regression
- Delinquency Risk Stratification
- Capacity-constrained Threshold Selection
- Probability Calibration Diagnostics

**Key Results**

- OOT AUC：0.787
- KS：0.527
- 相较历史状态基线，AUC 提升 0.276
- 测试期选中队列的持续逾期率：97.6%

同时识别出跨月概率低估问题，区分风险预测能力与催收干预的真实增量价值，为进一步引入 Uplift Modeling 或随机对照实验提供研究方向。

### Module D — Multi-period Risk Early Warning

基于历史行为信息，预测尚未达到较高风险状态的客户，在未来两个账期内发生风险状态恶化的概率。

**Technical Methods**

- Multi-period Label Construction
- Temporal Validation
- Risk State Transition
- Early Warning Risk Ranking
- Population Stability Monitoring

**Key Results**

- OOT AUC：0.677
- KS：0.271
- 相较状态基线，AUC 提升 0.177

该模块将单期行为风险预测拓展至多期风险预警，支持提前识别潜在风险恶化客群。

### Module E — Expected Loss & Credit Exposure Stress Testing

基于 A 卡冻结审批客群，构建预期损失情景分析框架：

**Expected Loss = PD × LGD × EAD**

通过改变违约赔率、违约损失率与风险敞口，模拟不同风险压力和额度策略下的组合损失。

| Scenario | Relative Expected Loss |
|---|---:|
| Baseline | 1.00× |
| PD & LGD Stress | 1.95× |
| Stress with Credit Limit Increase | 2.54× |
| Stress with Credit Limit Decrease | 1.37× |

该实验用于分析风险假设与额度变化向组合损失的传导机制，不作为正式会计减值计量或真实额度策略收益估计。

### Module F — Fraud Detection & Review Capacity Optimization

针对低欺诈发生率与有限人工审核资源的问题，构建基于 WOE-LR 与 Histogram-based Gradient Boosting 的欺诈识别模型。

**Technical Methods**

- Imbalanced Classification
- Histogram-based Gradient Boosting
- Temporal Train / Validation / Test Split
- Precision–Recall Analysis
- Average Precision（AP）
- Recall@K
- Fixed-threshold Policy Simulation
- Fixed-capacity Policy Simulation

在固定阈值和固定审核容量两种决策机制下，比较模型的风险拦截能力与人工审核资源使用效率。

**Key Results**

- 测试集欺诈发生率：1.4%
- ROC-AUC：0.838
- KS：0.520
- Average Precision：0.124
- 固定阈值下，审核约 2.6% 的申请，捕获 27.9% 的欺诈样本
- 固定 2% 审核容量下，HistGB 相较 WOE-LR 额外识别 74 笔欺诈样本

## 5. Experimental Results

| Module | Validation | AUC | KS | AP |
|---|---|---:|---:|---:|
| A — Application | Grouped Holdout | 0.844 | 0.532 | 0.351 |
| B — Behavior | OOT | 0.377 | 0.001 | 0.095 |
| C — Collection | OOT | 0.787 | 0.527 | 0.966 |
| D — Early Warning | OOT | 0.677 | 0.271 | 0.153 |
| F — Fraud | OOT | 0.838 | 0.520 | 0.124 |

各模块具有不同的样本进入条件、事件定义、预测窗口与正类发生率，因此评价指标不宜直接横向比较。

## 6. Model Validation & Risk Governance

项目从以下五个维度评估模型及策略的有效性：

| Dimension | Evaluation Methods |
|---|---|
| Discrimination | AUC, KS, Gini, AP |
| Calibration | Brier Score, Calibration Curve, Mean PD vs. Observed Event Rate |
| Stability | PSI, OOT Validation, Roll-rate Analysis |
| Business Performance | Approval Rate, Bad Rate, Bad Capture Rate, Recall@K |
| Interpretability | WOE, IV, Score Decomposition, Reason Codes |

进一步讨论模型版本管理、标签成熟度、特征时点一致性、模型异常诊断、策略回滚及上线前独立验证等模型治理问题。

## 7. Key Contributions

- **Lifecycle-oriented Risk Modeling：** 从单一信用违约分类拓展至申请审批、行为管理、催收、预警、损失分析及反欺诈等业务场景。
- **Interpretable Scorecard Development：** 实现从单调分箱、特征筛选、约束优化到概率校准、评分映射与原因码生成的完整建卡流程。
- **Decision-oriented Modeling：** 将风险预测与审批通过率、审核容量、坏客户拦截及代理贡献等业务目标结合。
- **Temporal Robustness Validation：** 通过跨月验证、风险迁移分析与概率校准诊断识别模型退化，而非仅报告表现良好的实验。
- **Reproducible Experiments：** 固定数据版本、随机种子与样本划分，记录原始文件 SHA-256 校验值及实验结果。

## 8. Tech Stack

| Category | Tools & Methods |
|---|---|
| Programming | Python, Jupyter Notebook |
| Data Processing | Pandas, NumPy |
| Statistical Modeling | Logistic Regression, WOE/IV, Probability Calibration |
| Machine Learning | Histogram-based Gradient Boosting |
| Numerical Optimization | SciPy |
| Model Validation | Scikit-learn, Bootstrap |
| Visualization | Matplotlib |
| Data Acquisition | KaggleHub |

## 9. Reproducibility

**Environment**

Python 3.11+

Required packages:

`numpy` · `pandas` · `scipy` · `scikit-learn` · `matplotlib` · `kagglehub` · `ipykernel` · `threadpoolctl`

**Running the Project**

1. Install the required Python packages.
2. Configure Kaggle credentials if necessary, or download the specified dataset versions manually.
3. Set the environment variable `SCORECARD_DATA_DIR` to the directory containing the original CSV files when using local data.
4. Open the Jupyter Notebook and execute Restart & Run All.

The Notebook automatically checks dataset versions and SHA-256 checksums before executing the modeling pipeline.

## 10. Limitations & Future Work

本项目为基于公开数据的离线风控研究与建模验证，不代表真实金融机构的生产环境部署结果。

后续研究以及完善方向包括：

- Reject Inference & Selective Label Bias
- Distribution Shift & Robust Risk Modeling
- Survival Analysis for Dynamic Default Prediction
- Causal Inference & Uplift Modeling for Collection Strategy
- Risk-based Pricing & Credit Limit Optimization
- Automated Model Monitoring & Champion–Challenger Framework
