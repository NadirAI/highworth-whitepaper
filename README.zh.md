# Highworth AI 白皮书

**一种衡量 AI 模型「值得与否」的贝叶斯共识度量**

[![GitHub stars](https://img.shields.io/github/stars/NadirAI/highworth-whitepaper?style=social)](https://github.com/NadirAI/highworth-whitepaper/stargazers)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24710023.svg)](https://doi.org/10.5281/zenodo.24710023)

本仓库收录 Highworth AI 白皮书（五种语言，LaTeX 排版）及一份更长的技术论文。

---

## 这是什么

基准测试衡量的是模型「**能做什么**」，而非它「**值不值得**」。本白皮书定义
**worth-it 分数** —— 给出**正面评价（用户口碑）**的评价占比的贝叶斯收缩估计 —— 并推导其
估计量、不确定性与已知偏差。

核心信息：

> *「基准测试衡量模型能做什么；它们本身并不衡量模型对真实用户值不值得。」*

## 一句话说清方法

每条评价被分为**正面**、**负面**或**混合**。分数是 Beta-Binomial 模型的后验均值：

```
w_s   = 0.3 (GitHub issues), 1.0 otherwise
avg_p = Σ w_s·p_s / Σ w_s
score = (Σ w_s·(pos_s + 0.5·mix_s) + M·avg_p) / (Σ w_s·n_s + M)
M     = 15 all-time / 10 weekly (once per model)
```

- **分渠道先验** —— 每个社区有各自的基线（GitHub issue 约 34% 正面，Hacker News 约
  55%），模型分数不取决于它在哪儿被讨论。
- **保守排序** —— 按后验分布的保守下界（`p − 1.645·SE`）排序，而非点估计，几条热情
  好评无法霸榜。
- **三个公开信号** —— worth-it 分数、类内等级（A+…D）、性价比指数，外加**共识度**
  （一致 ≠ 认可）。
- **逐字可溯源** —— 每条入库评价都是公开来源的逐字引用，附链接；绝不编造。

## 语言

| 语言 | PDF | 源码 |
|---|---|---|
| English | [Highworth-AI-Whitepaper-EN.pdf](Highworth-AI-Whitepaper-EN.pdf) | [whitepaper-en.tex](whitepaper-en.tex) |
| 中文 | [Highworth-AI-Whitepaper-ZH.pdf](Highworth-AI-Whitepaper-ZH.pdf) | [whitepaper-zh.tex](whitepaper-zh.tex) |
| Español | [Highworth-AI-Whitepaper-ES.pdf](Highworth-AI-Whitepaper-ES.pdf) | [whitepaper-es.tex](whitepaper-es.tex) |
| Français | [Highworth-AI-Whitepaper-FR.pdf](Highworth-AI-Whitepaper-FR.pdf) | [whitepaper-fr.tex](whitepaper-fr.tex) |
| العربية | [Highworth-AI-Whitepaper-AR.pdf](Highworth-AI-Whitepaper-AR.pdf) | [whitepaper-ar.tex](whitepaper-ar.tex) |

## 在线站点

在 **[highworth.ai](https://highworth.ai)** 查看实时分数 —— 一个社区驱动的 AI 模型排行榜，
由真正使用它们的人打分。

## 开放数据

完整数据集以 CC BY 4.0 发布，归档于 Zenodo，concept DOI 永远指向最新周快照：
**10.5281/zenodo.24710023**。

## 引用

```bibtex
@misc{highworth2026worthit,
  title    = {Highworth AI — Worth-It Scores for AI Models (Open Dataset & Whitepaper)},
  author   = {Highworth AI},
  year     = {2026},
  doi      = {10.5281/zenodo.24710023},
  url      = {https://highworth.ai}
}
```

## Star 趋势

[![Star History Chart](https://api.star-history.com/svg?repos=NadirAI/highworth-whitepaper&type=Date)](https://star-history.com/#NadirAI/highworth-whitepaper&Date)

---

**CC BY 4.0** · 由 [Highworth AI](https://highworth.ai) 构建 —— 判断一个 AI 模型的权力，应属于真正使用它的人。
