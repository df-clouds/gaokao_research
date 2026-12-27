# 高考数学研究 · gaokao_research

> 基于高考真题的研究型资料库：把题目、解答、方法、命题规律和核验过程整理成可检索、可复核、可持续更新的成果。

**在线成果主页：** <https://df-clouds.github.io/gaokao_research/>

## 最新发布：专题 10 · 数列（2022—2026）

从 12 页原卷出发，完成 4 个考点、64 道真题的分类精解，统一标注 19 类方法，并用 Python 对 25 项关键结果进行程序核验。

| 指标 | 结果 |
|---|---:|
| 高考真题 | 64 题（17 + 18 + 14 + 15） |
| 方法题次 | 169 次，平均每题 2.64 次 |
| 基本量方程或公式直用 | 45 / 64 题（70.3%） |
| 关键结果程序核验 | 25 / 25 通过 |
| 成果文件 | 9 份，覆盖 PDF / HTML / Markdown / CSV / TXT |

### 在线阅览与下载

| 成果 | 推荐入口 | 其他格式 |
|---|---|---|
| 2022—2026 高考真题分类精解（73 页） | [PDF 完整解答](topics/10-sequences/01-complete-solutions.pdf) | [HTML](topics/10-sequences/01-complete-solutions.html) · [Markdown](topics/10-sequences/01-complete-solutions.md) |
| 方法统计与命题规律（12 页） | [PDF 方法报告](topics/10-sequences/02-method-statistics.pdf) | [HTML](topics/10-sequences/02-method-statistics.html) · [Markdown](topics/10-sequences/02-method-statistics.md) |
| 64 题逐题方法索引 | [CSV 索引](topics/10-sequences/03-question-method-index.csv) | — |
| 研究路径与证据链 | [HTML 研究路径](topics/10-sequences/05-research-path.html) | — |
| 关键结果程序核验 | [TXT 核验记录](topics/10-sequences/04-verification-record.txt) | — |

### 核心结论

1. **基本盘稳定。** 45 / 64 题（70.3%）至少使用一次“基本量方程法”或“通项与前 $n$ 项和公式直用”，基础运算与性质族贡献了 52.1% 的方法题次。
2. **求和技术集中且灵活。** 考点 03 有 10 / 14 题（71.4%）使用至少一种求和技术，重点是错位相减、分组求和与并项求和。
3. **压轴题从“算”转向“证”。** 放缩估值、函数单调性、分类讨论、组合构造与逻辑证明主要出现在后两节；考点 04 中有 7 / 15 题使用充要条件、反例或逻辑推理。
4. **方法统计不是官方评分标准。** 它是对解答过程的结构化复盘，以题为计数单位，一题可多标签。

完整目录、统计口径与文件说明见[专题 10 发布包说明](topics/10-sequences/README.md)。

## 仓库结构

```text
.
├── index.html                  # GitHub Pages 成果主页
├── topics/
│   └── 10-sequences/           # 专题 10 数列成果包
├── .github/workflows/pages.yml # Pages 自动部署
└── README.md
```

## 研究口径

- 题面以原卷页面图像为准；原卷文字层使用自定义字体导致乱码，因此未将直接文本抽取结果作为证据。
- 方法标签按“解答中是否实质使用”标注，不以关键词机械命中。
- 程序核验针对可枚举、可代入或可可行性检查的关键结果；它补充人工复核，不替代完整证明审查。
- 个别原卷表述与通行版本存在差异时，在解答中保留说明，不静默改写。
