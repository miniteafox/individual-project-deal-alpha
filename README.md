# Deal Alpha · 并购模拟与案例分析

**[打开并购模拟器](https://miniteafox.github.io/individual-project-deal-alpha/#simulate)**　·　[真实并购案例](https://miniteafox.github.io/individual-project-deal-alpha/#cases)　·　[模型说明](https://miniteafox.github.io/individual-project-deal-alpha/models.html)　·　[历史回测](https://miniteafox.github.io/individual-project-deal-alpha/backtest.html)　·　[数据与复算](docs/README.md)

两家公司合并后，每年要多产生多少经营现金流，才能在三年内收回整合成本？

Deal Alpha 先用交割日前已披露的财报，分别预测两家公司独立经营时的现金流，再用两者之和作比较。你可以从 **1,035 家 A 股公司**中选择收购方和目标公司，在热力图上切换 42 组协同与成本假设，查看三年净增量。

[![并购模拟界面。左侧展示两家公司历史与预测现金流，右侧展示不同协同和成本组合下的三年净增量。](docs/simulation.png)](https://miniteafox.github.io/individual-project-deal-alpha/#simulate)

## 用默认案例试算

1. 打开模拟器，保留**长电科技**和**华天科技**，假设交割日为 2026 年 12 月 15 日，点击「生成预测」。两家公司在 2027—2029 年独立经营的现金流预测合计为 **276.14 亿元**。
2. 在热力图中选择年协同 **1%**、首年整合成本 **2%**。两项比例都以华天科技 2025 年末总资产 431.21 亿元为基数。
3. 展开「并购可行性分析报告」，查看协同收益减半、整合成本超支 20% 同时发生时，结果如何变化。

| 假设情景 | 每年协同收益 | 一次性整合成本 | 三年净增量 |
| --- | ---: | ---: | ---: |
| 按所选假设兑现 | 4.31 亿元 | 8.62 亿元 | **+4.31 亿元** |
| 协同减半且成本超支 | 2.16 亿元 | 10.35 亿元 | **−3.88 亿元** |

**三年净增量 = 3 × 每年协同收益 − 首年整合成本**。按原始金额计算后再四舍五入。原情景下，每年协同收益达到约 2.87 亿元即可覆盖成本。

这是一次假设交易。净增量未折现，也未扣除交易对价和融资成本，不能据此判断收购价格是否合理。

## 如何看回测

[现金流预测回测](https://miniteafox.github.io/individual-project-deal-alpha/method-r6.html)检验单家公司独立经营时的预测误差。首年 2,937 组预测中，1,911 组的绝对误差不超过基年总资产的 5%，达标率为 **65.1%**。这个比例不能用来推算并购成功率或协同兑现概率。

[并购后经营表现回测](https://miniteafox.github.io/individual-project-deal-alpha/backtest.html)考察收购方相对同行的经营变化。[案例库](https://miniteafox.github.io/individual-project-deal-alpha/#cases)另收录 340 条精选与公告档案、5,030 条平台待核记录。档案条数、已完成交易数和回测样本量各有不同。

## 本地运行

### 并购模拟器 · GitHub Pages

网页和预计算数据在 [`gh-pages/docs`](https://github.com/miniteafox/individual-project-deal-alpha/tree/gh-pages/docs)。只需 Git 和 Python 3，无需安装模型依赖或配置密钥。

```bash
git clone --depth 1 --branch gh-pages https://github.com/miniteafox/individual-project-deal-alpha.git deal-alpha-demo
cd deal-alpha-demo
python3 -m http.server 8000 --bind 127.0.0.1 --directory docs
```

用浏览器打开 <http://127.0.0.1:8000/>。

### 公告效应研究 · Streamlit

`main` 分支保留了早期的[事件研究应用](app.py)。它比较收购方与被收购方在公告窗口的累计异常收益（CAR），并按交易逐笔留出做预测检验。以下命令适用于 macOS 和 Linux。

```bash
git clone --depth 1 --branch main https://github.com/miniteafox/individual-project-deal-alpha.git deal-alpha-study
cd deal-alpha-study
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

图表和规则解读可以直接使用。只有可选的 AI 解读需要在 Streamlit Secrets 中配置 `OPENAI_API_KEY`。请勿将密钥提交到仓库。

[数据与复算指南](docs/README.md)列出两套应用的数据文件、指标口径及三年累计误差的复算代码。

《数据分析与可视化》个人课程项目，仅用于研究与教学演示。
