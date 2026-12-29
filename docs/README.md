# Deal Alpha 数据与复算指南

[返回项目首页](../README.md) · [在线模拟](https://miniteafox.github.io/individual-project-deal-alpha/#simulate) · [第六轮检验方法](https://miniteafox.github.io/individual-project-deal-alpha/method-r6.html)

## 独立经营现金流

[网页发布目录](https://github.com/miniteafox/individual-project-deal-alpha/tree/gh-pages/docs)在 `gh-pages` 分支。模拟器读取 [index.html](https://github.com/miniteafox/individual-project-deal-alpha/blob/gh-pages/docs/index.html) 内嵌的预测值。下列 CSV 用于核对数据和回测结果。

| 文件 | 可以核对什么 |
| --- | --- |
| [accounts.csv](https://github.com/miniteafox/individual-project-deal-alpha/blob/gh-pages/docs/accounts.csv) | 按公司代码 `code`、财年 `year` 和披露日 `filed` 查年报。经营现金流 `n_cashflow_act` 和总资产 `total_assets` 以元计，网页以亿元显示。 |
| [r6-scores.csv](https://github.com/miniteafox/individual-project-deal-alpha/blob/gh-pages/docs/r6-scores.csv) | 选取 `task=independent`、`scope=all` 和 `model=mix`。期限 `3` 只看第三年，`sum3` 合计三年。 |
| [r6-sum3.csv](https://github.com/miniteafox/individual-project-deal-alpha/blob/gh-pages/docs/r6-sum3.csv) | 每行对应一家公司和一个模拟年份。实际值 `actual`、等权组合 `mix` 和原固定组合 `blend` 均按基年总资产归一化。 |
| [r6-paired.csv](https://github.com/miniteafox/individual-project-deal-alpha/blob/gh-pages/docs/r6-paired.csv) | 在同一组样本上比较两种模型的误差。`delta_pp` 为前者减后者，负值表示前者误差更小。 |

### 复算三年累计误差

按首页说明下载 `gh-pages` 分支后，在 `deal-alpha-demo` 根目录执行以下代码。只需 Python 3 标准库。每组先把三年现金流相加，再计算预测与实际之差的绝对值。

```python
import csv
from statistics import mean

with open("docs/r6-sum3.csv", encoding="utf-8-sig", newline="") as f:
    rows = list(csv.DictReader(f))

print(len(rows), len({row["code"] for row in rows}))
for model in ("mix", "blend"):
    mae = mean(abs(float(row[model]) - float(row["actual"])) for row in rows)
    print(model, f"{100 * mae:.3f} 个百分点")
```

2017—2022 年的模拟共覆盖 **432 家公司、1,018 组记录**。等权组合的平均绝对误差为 15.903 个百分点，原固定组合为 16.156 个百分点。按公司重抽样得到的差值 95% 区间为 [−0.608, +0.101] 个百分点，包含零。等权组合是在首轮比较后追加的试验，现有结果还不足以说明它能稳定降低误差。

## 并购后的经营表现

- [收购方逐笔预测](https://github.com/miniteafox/individual-project-deal-alpha/blob/gh-pages/docs/r6-merger_predictions.csv)用结果年末总资产作分母。独立经营预测使用基年总资产，两张表的误差不能直接比较。
- [同行匹配明细](https://github.com/miniteafox/individual-project-deal-alpha/blob/gh-pages/docs/r6-matches.csv)中的 `gap_pp` 是收购方与匹配同行的现金流回报率变化之差。同期其他交易和匹配前趋势都会影响比较，不能把差值全部归因于并购。

## 公告窗口的市场反应

以下文件与 [Streamlit 应用](../app.py)同在 `main` 分支。按 `case_id` 和 `perspective` 识别一笔交易中的收购方或目标方。

| 文件 | 内容 |
| --- | --- |
| [案例特征](../data/processed/case_features.csv) | 公告日、交易规模、支付方式、数据来源及核验状态 |
| [逐日收益](../outputs/tables/car_series.csv) | `rel` 为相对事件日的交易日序号，`ar` 为实际收益减去市场模型估计的正常收益 |
| [窗口结果](../outputs/tables/event_study_main.csv) | 例如 `car_m1p1` 为事件日前一日至后一日共三个交易日的异常收益之和 |

如需核对估计窗口、行情口径和待核字段，参见[数据源评估报告](数据源评估报告.md)和[事件研究报告](阶段2-事件研究完成报告.md)。这些报告记录早期公告研究，适用范围与线上现金流模拟不同。
