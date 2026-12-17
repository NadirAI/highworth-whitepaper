# Highworth AI Whitepaper

**A Bayesian Consensus Metric for AI Model Worth**

This repository contains the Highworth AI whitepaper in five languages, typeset in LaTeX.

## What it is

Benchmarks measure what a model can do; they do not measure what a model is worth. This
whitepaper defines the **worth-it score** — the Bayesian-shrunk share of evaluations that
express a positive willingness to pay for a model again — and derives the estimator, its
uncertainty, and its known biases.

- **Score**: the posterior mean of a Beta-Binomial model with an empirical prior set to the site-wide mean.
- **Ordering**: a conservative lower bound of the posterior, not the point estimate.
- **Sources**: verbatim, attributable reviews from public communities (Reddit, Hacker News, V2EX, Zhihu, YouTube, Bilibili, GitHub, and more).
- **Open data**: CC BY 4.0, archived on Zenodo (DOI 10.5281/zenodo.24710023).

## Languages

| Language | PDF | Source |
|---|---|---|
| English | [Highworth-AI-Whitepaper-EN.pdf](Highworth-AI-Whitepaper-EN.pdf) | [whitepaper-en.tex](whitepaper-en.tex) |
| 中文 | [Highworth-AI-Whitepaper-ZH.pdf](Highworth-AI-Whitepaper-ZH.pdf) | [whitepaper-zh.tex](whitepaper-zh.tex) |
| Español | [Highworth-AI-Whitepaper-ES.pdf](Highworth-AI-Whitepaper-ES.pdf) | [whitepaper-es.tex](whitepaper-es.tex) |
| Français | [Highworth-AI-Whitepaper-FR.pdf](Highworth-AI-Whitepaper-FR.pdf) | [whitepaper-fr.tex](whitepaper-fr.tex) |
| العربية | [Highworth-AI-Whitepaper-AR.pdf](Highworth-AI-Whitepaper-AR.pdf) | [whitepaper-ar.tex](whitepaper-ar.tex) |

## Live site

See the scores in action at [highworth.ai](https://highworth.ai) — a community-driven
leaderboard of AI models, scored by the people who actually use them.

## Research paper (technical document)

A deeper technical write-up of the method, with empirical results on 6,950 evaluations of
120 models: [Highworth-AI-Research-Paper.pdf](Highworth-AI-Research-Paper.pdf)
([source](research-paper.tex)).

> Drafted with AI assistance · not peer-reviewed.
