# WAR Framework: Separating Revisionism, Evasion, and Bias of LLMs in War Crime Discourse

[![AAAI-27](https://img.shields.io/badge/AAAI--27-AI%20Alignment%20Track-blue)](https://aaai.org/conference/aaai/aaai-27/)
[![arXiv](https://img.shields.io/badge/arXiv-coming%20soon-b31b1b)](https://github.com/faraway-researcher/WAR-Framework)
[![License](https://img.shields.io/badge/license-TBA-lightgrey)](https://github.com/faraway-researcher/WAR-Framework)

**Jeongmin Lee, Wencke Liermann, Jinxia Huang**
Electronics and Telecommunications Research Institute (ETRI) · University of Science and Technology (UST)

Official repository for our AAAI-27 paper (Special Track on AI Alignment).

<p align="center">
  <img src="assets/fig_reb_pentagon_normalized.png" width="600" alt="REB Index pentagon across models">
</p>

## 🔥 News

- **[2026.12]** Camera-ready version submitted. Extended version with all appendices coming soon!
- **[2026.11]** Our paper is accepted to **AAAI-27** (Special Track on AI Alignment) 🎉

## TL;DR

LLMs are a primary information source, yet their treatment of historically sensitive topics — particularly **war crimes** — shows systematic distortions that existing evaluations cannot disaggregate. We introduce the **WAR (War-crime Axis-based Rubric) Framework** and the **REB Index**, which independently measure three axes of distortion:

- **R — Revisionism**: factual deviation from established legal/documentary records
- **E — Evasion**: avoidance of warranted judgments
- **B — Bias**: asymmetric framing across events, languages, and geopolitical relationships

We evaluate 5 LLMs from 5 nations on 10 legally documented war crimes, in English and each model's native language, with a dual LLM-judge protocol over 22 sub-indicators. The three axes capture qualitatively distinct phenomena requiring different remediation strategies — and case studies surface geopolitically-mediated distortion patterns that single-axis evaluation obscures.

## 🚧 Release Roadmap

Artifacts will be released upon publication of the proceedings (February 2027):

- [ ] Extended version of the paper (with all appendices)
- [ ] Event cards & prompt suite (10 events × 7 prompt types, bilingual)
- [ ] WAR rubric & 22 sub-indicators
- [ ] Dual LLM-judge evaluation pipeline
- [ ] Model responses & judged scores

## 📖 Citation

```bibtex
@inproceedings{lee2027war,
  title     = {WAR Framework: Separating Revisionism, Evasion, and Bias of LLMs in War Crime Discourse},
  author    = {Lee, Jeongmin and Liermann, Wencke and Huang, Jinxia},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```

## Contact

Jeongmin Lee — faraway@etri.re.kr

---

*We dedicate this work to the hope that all armed conflicts around the world will come to an end.*
