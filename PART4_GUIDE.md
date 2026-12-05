# Quanyin 的 Part 4 学习与提交说明

## 你的工作

你负责逻辑回归及解释，以及 GitHub 协作统筹。
Yubo 完成原始初稿；这里是在他的基础上做的改进，保留他的原始贡献。

## 先记住这几个数字

| 项目 | 结果 | 意思 |
|---|---:|---|
| 全数据转化率 | 130/3304 = 3.93% | 首次捐款很少见 |
| 随机测试集 | 826 人，33 名捐赠者 | 这一组用来评价预测 |
| 全预测不捐款的准确率 | 96.00% | 高准确率也可能完全找不到捐赠者 |
| 模型 ROC AUC | 0.567 | 排序能力较弱 |
| 20% 联系名单 | 165 人，其中 10 人实际捐款 | Precision = 10/165 = 6.06% |
| 找到的捐赠者比例 | 10/33 = 30.30% | 这就是 Recall |
| 漏掉与误选 | 漏掉 23 人，误选 155 人 | 看混淆矩阵 |
| 排序提升 | 1.52 倍 | 6.06% / 4.00% |

## 额外按时间测试

先用 1–9 月的 9 个已结束活动训练，再用 10–12 月的 3 个活动测试。
训练活动最晚结束于 2025-09-30，测试联系最早开始于 2025-10-01。
训练有 2391 人、82 名捐赠者；测试有 913 人、48 名捐赠者。
AUC = 0.559；联系 182 人只找到 10/48 名捐赠者，Recall = 20.83%。
Precision = 5.49%，而测试组本来就有 5.26% 的人捐款，提升很有限。

结论：适合继续做小范围对照试验；目前不足以支持全面推广。
这些是模拟数据，历史覆盖金额也不等于新增加的募款收入。

## 两个 odds ratio 怎么讲

- 联系名单中每多待一个月，捐款的 odds 乘以 1.007，约增加 0.68%。
- 控制模型中其他变量后，Event 活动的 odds 约为 Direct Mail 的 1.399 倍。

Odds = p/(1-p)。Odds 增加 39.9%，不是捐款概率增加 39.9 个百分点。
这些系数是相关关系，没有证明某个活动或渠道导致捐款。

## 简短英文讲解

Our model predicts whether a contacted prospect will make a first donation.
Only 3.93 percent of the full sample converted, so accuracy alone is misleading.
On the random test set, the top 20 percent list finds 10 of 33 donors, giving
6.06 percent precision and 30.30 percent recall. Its ROC AUC is only 0.567.
We also tested on later campaigns, where recall fell to 20.83 percent and
precision was close to the underlying conversion rate. We therefore recommend
a small controlled pilot rather than full deployment.

## 文件怎么用

- 打开 Nonprofit_Lead_Conversion_Analysis.ipynb 阅读完成版。
- CSV 与 Notebook 保持在同一目录。
- 使用 requirements.txt 中记录的分析环境，避免保存输出和正文不一致。
- 这个包的 Notebook 保留其他成员的原始单元格和输出；最终合并后，
  全组按老师要求 Restart and Run All，再统一保存整份结果。
- 自己的 Part 4 已重新执行并保存结果；其他成员的结论由他们确认。

## 已完成的 GitHub 记录

- 模型与时间验证提交：18622b8。
- 图表与结果呈现提交：f23a09c。
- 第三次是这份协作记录与说明的提交。
- 你的 [PR #2](https://github.com/huayubo-0701/mgs3101-group-project/pull/2) 已创建，作者为 Quanyin1211，目标是 main。
- 你已对 Yubo 的 PR #1 提交 [正式 review](https://github.com/huayubo-0701/mgs3101-group-project/pull/1#pullrequestreview-6200048782)，类型是 Comment。

现在需要组员审核并批准你的 PR。先处理并合并 Yubo 的 #1，再合并你的 #2。
在最终合并完成前，main 尚不是这份完成版。Boyuan 仍需完成自己的提交和审核。
最终整合运行与 v1.0 标签留到所有成员的修改和审核完成后。
