# Highworth AI ホワイトペーパー

**AI モデルの「価値」を測るベイズ合意指標**

[![GitHub stars](https://img.shields.io/github/stars/NadirAI/highworth-whitepaper?style=social)](https://github.com/NadirAI/highworth-whitepaper/stargazers)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24710023.svg)](https://doi.org/10.5281/zenodo.24710023)

このリポジトリには Highworth AI ホワイトペーパー（5 言語、LaTeX 組版）と、より長い技術論文を収録しています。

---

## これは何か

ベンチマークはモデルが「**何ができるか**」を測りますが、モデルが「**価値があるか**」は測りません。
本ホワイトペーパーは **worth-it スコア** —— **ポジティブな評価（ユーザーの口コミ）** を返した
評価の割合をベイズ縮小した推定値 —— を定義し、その推定量・不確実性・既知のバイアスを導出します。

中心メッセージ：

> *「ベンチマークはモデルが何ができるかを測る。それ自体は、そのモデルが実ユーザーにとって
> 価値があるかを測らない。」*

## 手法をひとことで

各評価は**ポジティブ**・**ネガティブ**・**混合**に分類されます。スコアは
Beta-Binomial モデルの事後平均です：

```
w_s   = 0.3 (GitHub issues), 1.0 otherwise
avg_p = Σ w_s·p_s / Σ w_s
score = (Σ w_s·(pos_s + 0.5·mix_s) + M·avg_p) / (Σ w_s·n_s + M)
M     = 15 all-time / 10 weekly (once per model)
```

- **チャネル別事前分布** —— 各コミュニティに独自の基準値（GitHub issue は約 34% ポジティブ、
  Hacker News は約 55%）。スコアは「どこで議論されたか」に左右されません。
- **保守的な順位付け** —— 事後分布の保守的下限（`p − 1.645·SE`）で並べ、点推定では並べません。
- **3 つの公開シグナル** —— worth-it スコア、カテゴリ内グレード（A+…D）、価格調整済みバリュー指数、
  さらに**コンセンサス**（一致 ≠ 承認）。
- **逐語・出典付き** —— 保存される各評価は公開ソースからの逐語引用（リンク付き）。捏造はしません。

## 言語

| 言語 | PDF | ソース |
|---|---|---|
| English | [Highworth-AI-Whitepaper-EN.pdf](Highworth-AI-Whitepaper-EN.pdf) | [whitepaper-en.tex](whitepaper-en.tex) |
| 中文 | [Highworth-AI-Whitepaper-ZH.pdf](Highworth-AI-Whitepaper-ZH.pdf) | [whitepaper-zh.tex](whitepaper-zh.tex) |
| Español | [Highworth-AI-Whitepaper-ES.pdf](Highworth-AI-Whitepaper-ES.pdf) | [whitepaper-es.tex](whitepaper-es.tex) |
| Français | [Highworth-AI-Whitepaper-FR.pdf](Highworth-AI-Whitepaper-FR.pdf) | [whitepaper-fr.tex](whitepaper-fr.tex) |
| العربية | [Highworth-AI-Whitepaper-AR.pdf](Highworth-AI-Whitepaper-AR.pdf) | [whitepaper-ar.tex](whitepaper-ar.tex) |

## ライブサイト

**[highworth.ai](https://highworth.ai)** で実際のスコアをご覧ください —— 実際に使う人々が採点する
コミュニティ主導の AI モデル・ランキングです。

## オープンデータ

全データセットは CC BY 4.0 で公開され、Zenodo にアーカイブされています。concept DOI は常に最新の
週次スナップショットを指します：**10.5281/zenodo.24710023**。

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

## Star 履歴

[![Star History Chart](https://api.star-history.com/svg?repos=NadirAI/highworth-whitepaper&type=Date)](https://star-history.com/#NadirAI/highworth-whitepaper&Date)

---

**CC BY 4.0** · [Highworth AI](https://highworth.ai) による制作 —— AI モデルを評価する力は、実際に使う人にこそ属するべきです。
