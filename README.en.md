<p align="center">
  <img src="./assets/easymeta-hero-handdrawn-white.png" alt="EasyMeta" width="920">
</p>
<p align="center">
  <a href="#quick-start"><img alt="Input: studies and data" src="https://img.shields.io/badge/INPUT-STUDIES_%2B_DATA-25A9E0?style=for-the-badge&amp;labelColor=555555"></a>
  <a href="#outputs"><img alt="Output: auditable synthesis" src="https://img.shields.io/badge/OUTPUT-AUDITABLE_SYNTHESIS-39A96B?style=for-the-badge&amp;labelColor=555555"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/LICENSE-MIT-FF6699?style=for-the-badge&amp;labelColor=555555"></a>
</p>

<div align="center">

# EasyMeta

[简体中文](./README.md) · **English**

**Systematic review and meta-analysis for medicine, ecology and biodiversity.** EasyMeta checks whether studies can be pooled, records effect sizes and flags shared controls or repeated measurements. A review can stop at a structured evidence table when the data do not support pooling.

</div>

> These three treatment arms share a control. Map the dependencies, list missing fields and explain which effects are comparable before fitting a model.

<div align="center">

[Quick start](#quick-start) · [Outputs](#outputs) · [Review criteria](easymeta/references/evidence-synthesis-core.md) · [Skill instructions](easymeta/SKILL.md)

</div>

## Quick Start

Ask your agent to install the skill.

```text
Install EasyMeta from https://github.com/Rimagination/easymeta.
```

The Python validators and R analyses can run locally. Your agent, model and connectors determine whether full texts or unpublished data leave your computer. Check permissions, privacy, ethics and institutional policies before sharing files.

Try this hypothetical design without uploading data.

```text
Use EasyMeta to inspect a study with three treatments sharing a control.
The same plots were measured in two consecutive years. Map dependencies,
list missing fields and covariance information, and stop before fitting a model.
```

**What to check** The response should identify both the shared control and repeated observations. With only this description, the next step is a request for more information. A pooled estimate would be premature.

## Examples

### Plan a review

Provide a research question, protocol or paper.

```text
Use EasyMeta to plan a systematic review and meta-analysis.
Specify the question, estimand, eligibility criteria, effect measure
and dependence structure. Stop if pooling is unsupported.
```

### Audit an extraction table

```text
Check the study-to-report mapping, effect direction, sampling units,
dependence and analysis scale. Propose an R analysis and sensitivity checks.
```

### Review a plant biodiversity analysis

```text
Distinguish alpha, beta, gamma and compositional outcomes, taxonomic,
phylogenetic and functional dimensions, Hill q, grain, extent and sampling units.
Separate observed from estimated diversity.
```

## Outputs

Choose the artifacts needed for the project. Names below are examples. The repository provides CSV, JSON and YAML templates. Each judgment still needs expert review.

| Artifact | What it records |
| --- | --- |
| `route.json` | Review type, data levels, estimand, dependence, specialist criteria and the `runner_allowed` decision. |
| `study-report-map.csv` | Reports per study, overlapping samples and unresolved identities. |
| `raw-extraction.csv` | Source values, page or table locations, units, direction and extractor. |
| `analysis-effects.csv` | Checked `yi`, `vi`, transformations, analysis scale and independent sampling clusters. |
| `V.csv` and model specification | Sampling covariance, random effects, robust clusters and assumptions. |
| Model and sensitivity results | Pooled effects, heterogeneity, prediction intervals, influence and leave-one-cluster-out checks. |
| Appraisal and certainty tables | Separate assessments of bias, evidence certainty, review reliability and reporting completeness. |
| `field-lineage.csv` | Inputs, scripts, versions, transformations and SHA-256 records for individual fields. |

## When to Pool and When to Stop

| Decision | Scope |
| --- | --- |
| Supported analysis | Continuous, binary and proportion effects. Common-effect, random-effects and multilevel models after identifying independent clusters. Prespecified meta-regression, sampling `V`, cluster deletion and conditional CR2/CRVE. |
| Specific inputs required | Paired, crossover, change-score, BACI, shared-control and cluster-adjusted effects. One diagnostic threshold per study, two-stage linear dose response through the origin, common-effect consistency networks and validated phylogenetic correlation matrices. |
| Specialist assessment first | Community matrices, composition, multidimensional biodiversity, scale dependence, variability, multifunctionality, factorial interactions, recovery trajectories, complex spatial or temporal correlation and second-order synthesis. Spatial and temporal support currently validates matrices only. |
| Stop | Unclear estimand, incompatible outcomes, unrecoverable variance, unidentified dependencies or unsupported model. |

The diagnostic route excludes multiple thresholds, SROC and AUC. The network route excludes random effects, inconsistency, transitivity assessment and ranking. If no reliable specialist calculation is available, document the missing requirements. A generic `yi/vi` analysis may be inappropriate.

- Preserve dependencies across effects from the same study. Never duplicate shared controls to inflate information.
- Define biodiversity outcomes before combining them.
- A heterogeneity test p-value alone cannot select an effect model.
- Funnel plots, Egger tests, trim-and-fill or a single selection model cannot deliver a binary publication bias verdict.
- Keep risk of bias, certainty, review reliability and reporting completeness separate.
- Journal prestige does not determine modeling defaults.
- Humans remain responsible for study selection, extraction, bias appraisal and clinical or ecological interpretation. EasyMeta does not give personal diagnoses or treatment advice.

## Review Workflow

1. Define the review type, PICO or PECO, estimand, outcomes, scales, dates and decision context.
2. Plan searches and screening. Connect reports to studies and document independent extraction, adjudication and completeness checks.
3. Harmonize effect direction, units and analysis scale. Record transformations, clusters, sampling covariance and the true-effect structure.
4. Choose a supported model or a narrative synthesis. Record heterogeneity, prediction targets, influential studies, missing evidence and sensitivity checks.
5. Report appraisals separately and keep a record of decisions, assumptions, deviations, versions and field provenance.

## Development

```powershell
git clone https://github.com/Rimagination/easymeta.git
cd easymeta
python easymeta/tests/run_contract_tests.py
```

The complete suite also requires R, [metafor](https://wviechtb.github.io/metafor/) and [clubSandwich](https://jepusto.github.io/clubSandwich/). Set `R_SCRIPT` if `Rscript` is outside `PATH`, and `META_TEST_R_LIBRARY` for a custom R library. Replace the example paths below.

```powershell
$env:R_SCRIPT = 'path\to\Rscript.exe'
$env:META_TEST_R_LIBRARY = 'path\to\R-library'
python easymeta/tests/run_all_tests.py
```

The project reports successful P0-1 through P0-5 checks and 31 P1 end-to-end cases using R 4.5.3, `metafor 5.0.1`, `clubSandwich 0.7.0` and `jsonlite 2.0.0`. These tests cover implementation behavior and data contracts. A real review requires separate scientific appraisal.

Under `easymeta/`, the agent configuration lives in `agents/openai.yaml`, templates in `assets/`, method notes in `references/`, Python and R programs in `scripts/` and verification suites in `tests/`.

## Project Documentation

- [`easymeta/SKILL.md`](easymeta/SKILL.md) covers the workflow, decision rules and execution steps.
- [`evidence-synthesis-core.md`](easymeta/references/evidence-synthesis-core.md) covers core systematic review methods.
- [`medical-review.md`](easymeta/references/medical-review.md) covers medicine and public health.
- [`ecology-review.md`](easymeta/references/ecology-review.md) covers ecology, environmental reviews and systematic maps.
- [`effect-size-and-models.md`](easymeta/references/effect-size-and-models.md) covers effect sizes, dependence, heterogeneity and models.
- [`plant-biodiversity-specialist-routes.md`](easymeta/references/plant-biodiversity-specialist-routes.md) covers specialized plant and biodiversity questions.
- [`source-registry.md`](easymeta/references/source-registry.md) covers source versions, scope, permissions and review schedules.

## License

The [MIT License](LICENSE) covers original code and documentation. Third-party standards, papers, books and tools retain their respective rights. EasyMeta provides method summaries, field designs and tests without redistributing full copyrighted manuals, checklists, instruments, figures or chapters.

## Method Sources

The [source registry](easymeta/references/source-registry.md) tracks versions, access dates, permissions, replacements and review intervals. The [bias and certainty guide](easymeta/references/bias-and-certainty.md) records specialist sources including GRADE, RoB 2, ROBINS and QUADAS.

### Review Conduct and Reporting

- [Cochrane Handbook for Systematic Reviews of Interventions, v6.5 (2024)](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current) — scope, search, extraction and interpretation for interventions.
- [JBI Manual for Evidence Synthesis](https://synthesismanual.jbi.global/) (online and 2024 editions) — protocols, duplicate appraisal and extraction.
- [Cochrane Handbook for Systematic Reviews of Diagnostic Test Accuracy, v2.0 (2023)](https://www.cochrane.org/authors/handbooks-and-manuals/handbook-systematic-reviews-diagnostic-test-accuracy) — diagnostic accuracy reviews.
- [CEE Guidelines and Standards for Evidence Synthesis in Environmental Management, v5.1](https://environmentalevidence.org/information-for-authors/guidelines-for-authors/) — environmental reviews and systematic maps.
- [PRISMA 2020](https://www.prisma-statement.org/prisma-2020) and [PRISMA-S](https://www.prisma-statement.org/prisma-search) — review and search reporting.
- [ROSES 1.0](https://www.roses-reporting.com/) and [PRISMA-EcoEvo](https://www.prisma-statement.org/ecoevo) — environmental and evolutionary reporting.

### Meta-analysis, Dependence and R

- Borenstein, Hedges, Higgins & Rothstein, [*Introduction to Meta-Analysis*, 2nd ed.](https://www.wiley-vch.de/en/areas-interest/mathematics-statistics/statistics-16st/biostatistics-16st3/introduction-to-meta-analysis-978-1-119-55835-4) — effect measures, heterogeneity and common mistakes.
- Koricheva, Gurevitch & Mengersen (eds.), [*Handbook of Meta-analysis in Ecology and Evolution*](https://academic.oup.com/princeton-scholarship-online/book/27898) — methods for ecology and evolution.
- Gurevitch et al. (2018), [*Meta-analysis and the science of research synthesis*](https://www.nature.com/articles/nature25753) — principles and limits of synthesis.
- Nakagawa et al. (2023), [*Quantitative evidence synthesis: a practical guide on meta-analysis, meta-regression, and publication bias*](https://doi.org/10.1186/s13750-023-00301-6) — multilevel and multivariate synthesis.
- Hedges, Gurevitch & Curtis (1999) on [response ratios](https://doi.org/10.1890/0012-9658%281999%29080%5B1150%3ATMAORR%5D2.0.CO%3B2), plus Lajeunesse on [correlated and multi-group ratios](https://doi.org/10.1890/11-0423.1) and [small-sample bias correction](https://doi.org/10.1890/14-2402.1) — ecological effects and sampling variance.
- Pustejovsky & Tipton (2022), [correlated and hierarchical effects with CRVE](https://doi.org/10.1007/s11121-021-01246-3) — CR2 and small-sample inference.
- Nakagawa et al. (2022), [publication-bias methods for ecology and evolution](https://doi.org/10.1111/2041-210X.13724) — small-study effects and sensitivity.
- Williams et al. (2025), [dependent effect sizes simulation study](https://doi.org/10.1111/2041-210X.70156) and Yang et al. (2025), [pluralistic heterogeneity reporting](https://doi.org/10.1111/2041-210X.70155) — variance components and heterogeneity reporting.
- [`metafor` documentation](https://wviechtb.github.io/metafor/) and Harrer et al., [*Doing Meta-Analysis with R*](https://doing-meta.guide/) — reproducible R examples.

### Plant Ecology, Biodiversity and Restoration

- Koricheva & Gurevitch (2014), [*Uses and misuses of meta-analysis in plant ecology*](https://doi.org/10.1111/1365-2745.12224) — independence, search and sensitivity.
- Spake & Doncaster (2017), [forest biodiversity Meta-analysis challenges](https://www.sciencedirect.com/science/article/pii/S0378112717303778) — forest comparators, scale and weights.
- Spake et al. (2021), [scale dependence of biodiversity responses](https://doi.org/10.1111/ele.13641) — sampling coverage and extent.
- Chao et al. (2021), [Hill-number diversity framework](https://doi.org/10.1111/2041-210X.13682) — coverage standardization.
- Cinar et al. (2022), [phylogenetic multilevel meta-analysis](https://doi.org/10.1111/2041-210X.13760) — species variance and phylogenetic dependence.
- Duncan & Kefford (2021), [scale-dependent interactions](https://doi.org/10.1111/2041-210X.13714) — interaction estimands.
- Byrnes, Roger & Bagchi (2023), [Hill-number multifunctionality](https://doi.org/10.1111/oik.09402) — multifunctionality and sensitivity.
- Gann et al. (2026), [*International principles and standards for ecological restoration*, 3rd ed.](https://doi.org/10.1111/rec.70441) — reference models and restoration targets.

### Bias, Certainty, Review Appraisal and AI

- [RoB 2](https://www.riskofbias.info/welcome/rob-2-0-tool/current-version-of-rob-2), [ROBINS-I / ROBINS-E](https://www.riskofbias.info/welcome/home), [QUADAS-3](https://www.bristol.ac.uk/population-health-sciences/projects/quadas/quadas-3/) and [JBI Critical Appraisal Tools](https://jbi.global/critical-appraisal-tools) — design-specific bias appraisal.
- [GRADE Book](https://book.gradepro.org/) and [Cochrane Handbook Chapter 14](https://training.cochrane.org/handbook/current/chapter-14) — outcome-level certainty.
- [CEESAT](https://environmentalevidence.org/ceeder/about-ceesat/), [MATES](https://doi.org/10.1016/j.envint.2025.109935) and [FEAT](https://doi.org/10.1186/s13750-022-00264-0) — review reliability, reporting and appraisal design, respectively.
- [Joint AI position statement from Cochrane, Campbell, JBI and CEE (2025)](https://doi.org/10.1186/s13750-025-00374-5) and [CEE AI reporting guidance](https://environmentalevidence.org/artificial-intelligence-reporting-guidance/) — human responsibility, validation, privacy and protocol deviations.

### Applied Test Cases

The [plant biodiversity casebook](easymeta/references/plant-biodiversity-benchmark-casebook.md) uses 19 studies to test decisions about estimands, scale, dependence and interpretation. This exercise examines how analytical routes are chosen. It does not establish that datasets were downloaded or that published results were reproduced.

Three *Nature* papers in the registry provide additional test cases.

- Chen et al. (2025), [plant diversity effects on productivity](https://www.nature.com/articles/s41586-024-08407-8)
- Keck et al. (2025), [global human impact on biodiversity](https://www.nature.com/articles/s41586-025-08752-2)
- Shaw et al. (2025), [global genetic diversity loss](https://www.nature.com/articles/s41586-024-08458-x)

The audit separates the methods each paper used from a current methodological assessment. A published choice does not automatically become a default.

## About the author

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="Contact card for 川柏同学 with GitHub handle Rimagination and a WeChat QR code. Open the full-size image."></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Feasymeta&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Feasymeta&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Feasymeta&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub star history for Rimagination/easymeta">
    </picture>
  </a>
</p>

[Open the interactive Star History chart](https://www.star-history.com/?repos=Rimagination%2Feasymeta&type=date&legend=top-left)
