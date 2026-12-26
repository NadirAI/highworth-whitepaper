# Highworth AI Whitepaper

**A Bayesian Consensus Metric for AI Model Worth**

[![GitHub stars](https://img.shields.io/github/stars/NadirAI/highworth-whitepaper?style=social)](https://github.com/NadirAI/highworth-whitepaper/stargazers)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24710023.svg)](https://doi.org/10.5281/zenodo.24710023)
[![Languages](https://img.shields.io/badge/languages-5-7c3aed.svg)](#languages)

This repository contains the Highworth AI whitepaper in five languages, typeset in LaTeX,
plus a longer technical research paper.

---

## What it is

Benchmarks measure **what a model can do**; they do **not** measure **what a model is
worth**. This whitepaper defines the **worth-it score** — the Bayesian-shrunk share of
evaluations that give a **positive review (user word-of-mouth)** — and derives the
estimator, its uncertainty, and its known biases.

The central message:

> *"Benchmarks measure what a model can do. They do not, by themselves, measure what a
> model is worth to real users."*

## The method in one paragraph

Every evaluation is classified **positive**, **negative**, or **mixed**. The score is the
posterior mean of a Beta-Binomial model:

```
w_s   = 0.3 (GitHub issues), 1.0 otherwise
avg_p = Σ w_s·p_s / Σ w_s
score = (Σ w_s·(pos_s + 0.5·mix_s) + M·avg_p) / (Σ w_s·n_s + M)
M     = 15 all-time / 10 weekly (once per model)
```

- **Per-channel priors** — each community gets its own baseline (GitHub issues run ~34%
  positive, Hacker News ~55%), so a model's score doesn't depend on where it happens to be
  discussed.
- **Conservative ordering** — models are ranked by a conservative lower bound of the
  posterior (`p − 1.645·SE`), not the point estimate, so a handful of enthusiastic reviews
  can't own the leaderboard.
- **Three public signals** — the worth-it score, a within-category grade (A+…D), and a
  price-adjusted value index, plus a **consensus** number (agreement ≠ approval).
- **Verbatim, attributable reviews** — every stored evaluation is a verbatim quotation from
  a public source, with a link where one exists. Nothing is fabricated.

## Languages

| Language | PDF | Source |
|---|---|---|
| English | [Highworth-AI-Whitepaper-EN.pdf](Highworth-AI-Whitepaper-EN.pdf) | [whitepaper-en.tex](whitepaper-en.tex) |
| 中文 (Chinese) | [Highworth-AI-Whitepaper-ZH.pdf](Highworth-AI-Whitepaper-ZH.pdf) | [whitepaper-zh.tex](whitepaper-zh.tex) |
| Español | [Highworth-AI-Whitepaper-ES.pdf](Highworth-AI-Whitepaper-ES.pdf) | [whitepaper-es.tex](whitepaper-es.tex) |
| Français | [Highworth-AI-Whitepaper-FR.pdf](Highworth-AI-Whitepaper-FR.pdf) | [whitepaper-fr.tex](whitepaper-fr.tex) |
| العربية (Arabic) | [Highworth-AI-Whitepaper-AR.pdf](Highworth-AI-Whitepaper-AR.pdf) | [whitepaper-ar.tex](whitepaper-ar.tex) |

Other-language READMEs: [中文](README.zh.md) · [日本語](README.ja.md) · [العربية](README.ar.md)

## Live site

See the scores in action at **[highworth.ai](https://highworth.ai)** — a community-driven
leaderboard of AI models, scored by the people who actually use them.

## Research paper (technical document)

A deeper technical write-up of the method, with empirical results on 8,588 evaluations of
131 models: [Highworth-AI-Research-Paper.pdf](Highworth-AI-Research-Paper.pdf)
([source](research-paper.tex)).

## Open data

The full dataset is published under CC BY 4.0 and archived on Zenodo with a concept DOI
that always resolves to the latest weekly snapshot: **10.5281/zenodo.24710023**.

## Citing

```bibtex
@misc{highworth2026worthit,
  title    = {Highworth AI — Worth-It Scores for AI Models (Open Dataset & Whitepaper)},
  author   = {Highworth AI},
  year     = {2026},
  doi      = {10.5281/zenodo.24710023},
  url      = {https://highworth.ai}
}
```

## Star history

[![Star History Chart](https://api.star-history.com/svg?repos=NadirAI/highworth-whitepaper&type=Date)](https://star-history.com/#NadirAI/highworth-whitepaper&Date)

---

**CC BY 4.0** · Built by [Highworth AI](https://highworth.ai) — the power to judge an AI
model should belong to the people who actually use it.
