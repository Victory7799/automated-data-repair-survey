# Efficient Architectures for Automated Data Repair

### A Critical Survey of Small-Model, Hybrid, and Agentic Approaches (2026)

**Author:** Peijie Yang (杨培杰) · **Student ID:** 26723824  
**Course:** Data Engineering · **Date:** 27 November 2026

---

## Abstract

Data repair—the detection and correction of erroneous or missing values—is a core data-engineering task and a natural application of large language models (LLMs). The 2026 literature, however, has shifted from prompting frontier models towards smaller, specialised, and hybrid systems. This report critically surveys ten research papers published between January and November 2026 that propose or evaluate efficient architectures for automated data repair on tabular and multivariate time-series data, with a focus on models of at most 30 billion parameters.

We organise the literature into five architecture families: specialist small-language-model (SLM) ensembles, instructor–corrector collaboration, last-mile repair, post-training of compact numerical models, and agentic or reinforcement-learning pipelines. A comparative analysis shows that small models are not merely cheaper approximations of frontier models: when paired with task decomposition, calibrated abstention, executable verification, or targeted post-training, 1B–30B systems can match or exceed much larger models on narrow repair tasks at a small fraction of inference cost. The same evidence exposes three weaknesses: supervision is expensive and often synthetic; evaluation is fragmented and frequently optimistic; and agentic capability does not improve performance monotonically.

**Keywords:** data repair, data cleaning, small language models, calibrated abstention, agentic data engineering, tabular data.

---

## Files

| File | Description |
|---|---|
| [`report/26723824-YangPeijie-ResearchReport.pdf`](report/26723824-YangPeijie-ResearchReport.pdf) | Final report, 14 pages, English |
| [`report/26723824-YangPeijie-ResearchReport.docx`](report/26723824-YangPeijie-ResearchReport.docx) | Editable Word version |
| [`viva/26723824-YangPeijie-VivaQA.pdf`](viva/26723824-YangPeijie-VivaQA.pdf) | 25 viva questions + answers, English–Chinese |
| [`viva/26723824-YangPeijie-VivaQA.docx`](viva/26723824-YangPeijie-VivaQA.docx) | Editable Q&A version |
| [`latex/research_report.tex`](latex/research_report.tex) | LaTeX source of the report |

---

## The ten papers

All papers were submitted after January 2026.

| # | Paper | Task | Model size | Headline evidence |
|---|---|---|---|---|
| 1 | **Auto-Fill** — Liu et al., arXiv:2607.19847 | Missing-cell prediction | Qwen3 1.7B–8B; GPT-4.1 mini | R@P=0.9 0.63–0.66 vs 0.56 for o3-pro, at <1% cost |
| 2 | **LasRepair** — Chen et al., arXiv:2606.17582 | Cell repair | T5-large 0.77B + GPT-5 instructor | F1 0.813 vs 0.688 (+18.1%); 74% faster repair than GIDCL |
| 3 | **LIFT** — Khaitan & Tiwari, arXiv:2605.13424 | Table explicitation | 1B–24B SLM + GPT-4o draft | 0.936 TEDS (14B); +0.144 TEDS with only 1K examples |
| 4 | **MoMaTune** — Lyu et al., arXiv:2610.15235 | Numerical records / imputation | Qwen 1.5B–27B | Imputation 0.106 → 0.401 at 1.5B; gains persist to 27B |
| 5 | **DeepPrep** — Fan et al., arXiv:2602.07371 | Data-preparation pipelines | 0.6B–14B | 67.18 vs GPT-5 67.03, at 15× lower inference cost |
| 6 | **AegisTS** — Shi et al., arXiv:2605.04902 | Multivariate time-series cleaning | Small HRL policies | Up to 96% quality and 27% downstream gain |
| 7 | **L2C-TFM** — Berti-Equille, arXiv:2604.25154 | Cleaning policy for TabPFN | TabPFN v2 + PPO/DQN/A2C | Ties RF reward on accuracy; 3/7 reward designs collapse |
| 8 | **Agentic Data Cleaning** — Fadlallah, arXiv:2608.14765 | Reference-free cleaning | gpt-oss-20b | F1 0.421 vs 0.561 for deterministic profiling; repair match 0.028 |
| 9 | **Clean Me If You Can** — Ahmadi et al., arXiv:2606.31983 | Real-world benchmark | Rule/learning/LLM baselines | 9.3M addresses; best correction F1 ≈ 0.46; no system reliable |
| 10 | **LLMs for Missing Data Imputation** — Mangussi et al., arXiv:2603.22332 | Missing-data imputation | 5 frontier LLMs | LLMs win on real data, MICE wins on synthetic; high cost |

---

## Key findings

1. **Task decomposition beats raw scale on narrow repair tasks.** A 0.77B corrector can outperform LLM-based repair when the LLM is used only to select context; 1.7B–8B specialists can beat frontier models on high-precision missing-cell prediction.
2. **Calibrated abstention is a first-class design variable.** Repair errors are asymmetric: a missed error is a known defect, while a wrong repair can propagate silently. Precision-at-coverage is a better metric than a single F1.
3. **Supervision is the hidden cost.** Teacher labels, EM pseudo-labels, synthetic corruption, and RL rewards all encode assumptions. Most papers report inference cost only, not total cost.
4. **Evaluation is the weakest link.** Benchmarks are small, often use injected errors, and can reward detection while correction remains poor. Real-world data (Clean Me) breaks systems that look strong on synthetic benchmarks.
5. **Agentic capability is not monotonically beneficial.** Tools and evidence can improve safety and auditability without improving detection or repair accuracy.

---

## Repository structure

```
.
├── README.md
├── report/
│   ├── 26723824-YangPeijie-ResearchReport.pdf
│   └── 26723824-YangPeijie-ResearchReport.docx
├── viva/
│   ├── 26723824-YangPeijie-VivaQA.pdf
│   └── 26723824-YangPeijie-VivaQA.docx
└── latex/
    └── research_report.tex
```

## Build the PDF

The report was compiled with [Tectonic](https://tectonic-typesetting.github.io/) (XeTeX):

```bash
tectonic -X compile latex/research_report.tex
```

The LaTeX source uses only standard packages plus `newtxtext`, `newtxmath`, `booktabs`, `tabularx`, and `hyperref`.

## Notes

- This is an independent critical survey. All numerical values are the **authors' reported results**; experiments were not re-run.
- The Q&A document states explicitly where a claim is an inference or a criticism.
- The report is written in English; the viva preparation document is English–Chinese bilingual.

---

<sub>杨培杰 · 26723824 · 数据工程 · 2026 年 11 月</sub>
