# Highworth AI — الورقة البيضاء

**مقياس توافق بايزي لقياس «قيمة» نماذج الذكاء الاصطناعي**

[![GitHub stars](https://img.shields.io/github/stars/NadirAI/highworth-whitepaper?style=social)](https://github.com/NadirAI/highworth-whitepaper/stargazers)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24710023.svg)](https://doi.org/10.5281/zenodo.24710023)

يحتوي هذا المستودع على الورقة البيضاء لـ Highworth AI بخمس لغات (منسّقة بـ LaTeX)،
إضافة إلى ورقة بحثية تقنية أطول.

---

## ما هذا؟

تقيس المعايير (benchmarks) **ما يستطيع النموذج فعله**، لكنها لا تقيس **ما يستحقه النموذج**.
تُعرّف هذه الورقة **درجة worth-it** —— النسبة المُنكمَشة بايزيًا من التقييمات التي تعطي
**مراجعة إيجابية (سمعة المستخدمين)** —— وتشتق المُقدِّر وعدم اليقين والانحيازات المعروفة.

الرسالة المركزية:

> *«تقيس المعايير ما يستطيع النموذج فعله. وهي بذاتها لا تقيس ما يستحقه النموذج لدى المستخدمين الحقيقيين.»*

## الطريقة في سطر واحد

يُصنَّف كل تقييم إلى **إيجابي** أو **سلبي** أو **مختلط**. الدرجة هي المتوسط اللاحق لنموذج
بيتا-ثنائي الحدين:

```
w_s   = 0.3 (GitHub issues), 1.0 otherwise
avg_p = Σ w_s·p_s / Σ w_s
score = (Σ w_s·(pos_s + 0.5·mix_s) + M·avg_p) / (Σ w_s·n_s + M)
M     = 15 all-time / 10 weekly (once per model)
```

- **تقديرات قبلية لكل قناة** —— لكل مجتمع خط أساس خاص (مشكلات GitHub إيجابية بنحو 34%،
  وHacker News بنحو 55%)، فلا تعتمد درجة النموذج على مكان مناقشته.
- **ترتيب محافظ** —— تُرتَّب النماذج بالحد الأدنى المحافظ للتوزيع اللاحق (`p − 1.645·SE`)،
  لا بالتقدير النقطي.
- **ثلاث إشارات عامة** —— درجة worth-it، ودرجة ضمن الفئة (A+…D)، ومؤشر قيمة معدَّل بالسعر،
  إضافة إلى **درجة التوافق** (الاتفاق ≠ الاستحسان).
- **اقتباسات حرفية منسوبة** —— كل تقييم مُخزَّن هو اقتباس حرفي من مصدر عام، مع رابط حيثما وُجد. لا شيء مُلفَّق.

## اللغات

| اللغة | PDF | المصدر |
|---|---|---|
| English | [Highworth-AI-Whitepaper-EN.pdf](Highworth-AI-Whitepaper-EN.pdf) | [whitepaper-en.tex](whitepaper-en.tex) |
| 中文 | [Highworth-AI-Whitepaper-ZH.pdf](Highworth-AI-Whitepaper-ZH.pdf) | [whitepaper-zh.tex](whitepaper-zh.tex) |
| Español | [Highworth-AI-Whitepaper-ES.pdf](Highworth-AI-Whitepaper-ES.pdf) | [whitepaper-es.tex](whitepaper-es.tex) |
| Français | [Highworth-AI-Whitepaper-FR.pdf](Highworth-AI-Whitepaper-FR.pdf) | [whitepaper-fr.tex](whitepaper-fr.tex) |
| العربية | [Highworth-AI-Whitepaper-AR.pdf](Highworth-AI-Whitepaper-AR.pdf) | [whitepaper-ar.tex](whitepaper-ar.tex) |

## الموقع المباشر

شاهد الدرجات مباشرة على **[highworth.ai](https://highworth.ai)** —— لوحة صدارة مجتمعية
لنماذج الذكاء الاصطناعي، يُقيّمها من يستخدمها فعلًا.

## البيانات المفتوحة

تُنشر مجموعة البيانات كاملة بترخيص CC BY 4.0 وتُؤرشَف على Zenodo، حيث يشير مفهوم DOI دائمًا
إلى أحدث لقطة أسبوعية: **10.5281/zenodo.24710023**.

## الاستشهاد

```bibtex
@misc{highworth2026worthit,
  title    = {Highworth AI — Worth-It Scores for AI Models (Open Dataset & Whitepaper)},
  author   = {Highworth AI},
  year     = {2026},
  doi      = {10.5281/zenodo.24710023},
  url      = {https://highworth.ai}
}
```

## سجل النجوم (Star history)

[![Star History Chart](https://api.star-history.com/svg?repos=NadirAI/highworth-whitepaper&type=Date)](https://star-history.com/#NadirAI/highworth-whitepaper&Date)

---

**CC BY 4.0** · من إعداد [Highworth AI](https://highworth.ai) —— سلطة الحكم على نموذج ذكاء اصطناعي ينبغي أن تكون لمن يستخدمه فعلًا.
