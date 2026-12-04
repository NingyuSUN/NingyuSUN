<p align="center">
  <img src="assets/profile-hero.svg" width="100%"
       alt="Ningyu Sun, AI4Science and Computational Biology. Verifiable AI4Science systems and leak-free biological ML. 150+ GitHub stars on the flagship validator; 0% of flawed AI claims admitted; 7,001 benchmark evaluations; 8 computational biology projects.">
</p>

<p align="center">
  <a href="https://pypi.org/project/bioai-evidence-validator/"><img
     src="https://img.shields.io/pypi/v/bioai-evidence-validator?style=flat-square&label=PyPI&color=197A56"
     alt="bioai-evidence-validator on PyPI"></a>
  <a href="https://github.com/NingyuSUN/bioai-evidence-validator"><img
     src="https://img.shields.io/github/stars/NingyuSUN/bioai-evidence-validator?style=flat-square&label=validator%20stars&color=03522D"
     alt="GitHub stars on bioai-evidence-validator"></a>
  <a href="https://ningyusun.github.io/evidport/"><img
     src="https://img.shields.io/badge/live%20demo-EvidPort%20Workbench-197A56?style=flat-square"
     alt="Live demo: EvidPort Workbench"></a>
  <a href="https://ningyusun.github.io/bioai-evidence-validator/leaderboard_v2/"><img
     src="https://img.shields.io/badge/leaderboard-BioCuration--Bench%20v2-03522D?style=flat-square"
     alt="BioCuration-Bench v2 leaderboard"></a>
  <a href="https://ningyusun.github.io/bioai-evidence-validator/hallucination_atlas/"><img
     src="https://img.shields.io/badge/web%20atlas-100%20PMC%20Papers-03522D?style=flat-square"
     alt="Biomedical LLM Hallucination Atlas"></a>
  <a href="https://ningyusun.github.io/target-dossier-bench/"><img
     src="https://img.shields.io/badge/live%20explorer-TargetDossier--Bench-197A56?style=flat-square"
     alt="Live explorer: TargetDossier-Bench"></a>
  <a href="https://github.com/NingyuSUN?tab=repositories"><img
     src="https://img.shields.io/github/followers/NingyuSUN?style=flat-square&label=follow&color=197A56"
     alt="Follow Ningyu Sun on GitHub"></a>
  <a href="mailto:woshiwosunny@gmail.com"><img
     src="https://img.shields.io/badge/email-woshiwosunny%40gmail.com-03522D?style=flat-square"
     alt="Email Ningyu Sun"></a>
</p>

<p align="center">
  <a href="https://ningyusun.github.io/target-dossier-bench/"><b>TargetDossier Explorer</b></a> ·
  <a href="https://ningyusun.github.io/bioai-evidence-validator/hallucination_atlas/"><b>Hallucination Atlas (100 PMC)</b></a> ·
  <a href="https://ningyusun.github.io/bioai-evidence-validator/leaderboard_v2/"><b>BioCuration-Bench v2</b></a> ·
  <a href="https://ningyusun.github.io/bioai-evidence-validator/reference_review_demo/"><b>Blind Review Demo</b></a> ·
  <a href="https://github.com/NingyuSUN/bioai-evidence-validator#architecture"><b>5-Layer Architecture</b></a> ·
  <a href="https://ningyusun.github.io/evidport/"><b>EvidPort Workbench</b></a>
</p>

I build tools that check AI-generated scientific work before anyone relies on it, and I run computational biology benchmarks that count only what carries over to new genes, donors, compounds or sites. Both follow one rule: a claim is traced to its evidence, or it is not admitted.

## Pillar 1 · Verifiable AI4Science Stack

Four flagship systems spanning **7,001 benchmark evaluations** (`5,700` blind/wild curation, variant & dossier claims + `1,301` multi-model orchestration runs). Each ships with its own benchmark or live interactive demo, versioned and tested alongside the code.

| System | What it does | Measured |
|---|---|---|
| **[bioai-evidence-validator](https://github.com/NingyuSUN/bioai-evidence-validator)**<br/>`150+★`&nbsp;·&nbsp;[PyPI&nbsp;v0.9.0](https://pypi.org/project/bioai-evidence-validator/)<br/>[Architecture](https://github.com/NingyuSUN/bioai-evidence-validator#architecture)&nbsp;·&nbsp;[Blind&nbsp;Review&nbsp;Demo](https://ningyusun.github.io/bioai-evidence-validator/reference_review_demo/) | Deterministic [5-layer policy engine](https://github.com/NingyuSUN/bioai-evidence-validator#architecture) & blinded [human review kit](https://ningyusun.github.io/bioai-evidence-validator/reference_review_demo/) gating AI curation claims against pinned sources. | **0 of 198** flawed claims admitted (40 papers).<br/>• [BioCuration-Bench v2](https://ningyusun.github.io/bioai-evidence-validator/leaderboard_v2/) (300 PMC items, 1,800 calls): Hybrid **J = 0.987** (0% leak, `$1.29/1k`) vs `0.500–0.907` raw<br/>• [Hallucination Atlas](https://ningyusun.github.io/bioai-evidence-validator/hallucination_atlas/) (100 PMC, 1,800 claims): **9.8%** flagged; `$0` `EvidPort + BEV027` catches **100%** of quote defects<br/>• [ACMG-Triage v2](https://github.com/NingyuSUN/bioai-evidence-validator/tree/main/examples/acmg_triage_v2) (200 ClinVar, 1,200 calls): macro-F1 **51.4% → 69.1%**, reversals **−84.6%** (`0.0%` at `2/3`), bad quotes **40.9% → 0.0%** |
| **[target-dossier-bench](https://github.com/NingyuSUN/target-dossier-bench)**<br/>[Live&nbsp;Dossier&nbsp;Explorer](https://ningyusun.github.io/target-dossier-bench/) | Agentic drug-target dossiers grounded across 6 live bio APIs (OpenTargets, ChEMBL, gnomAD, HPA, UniProt/STRING, Europe PMC) + `EvidPort` & `BEV027`. | **180 dossiers** (30 clinical targets × 3 vendors, 900 claims):<br/>• Unverified quotes **70.2% → 0.2%** (`0.0%` admitted) · Gate pass **26.9% → 98.9%**<br/>• DB metric fidelity **70.4% → 100.0%** · Go/No-Go **AUROC 0.998** |
| **[evidport](https://github.com/NingyuSUN/evidport)**<br/>[Live&nbsp;Workbench&nbsp;Demo](https://ningyusun.github.io/evidport/) | Local PDF provenance & 13-tool MCP server tying every quote to its SHA-256 conversion, page span & hazard check. | • Hybrid OCR hazard gate admits **86.2%** of 4,549 sentences unattended vs 72.3% blanket OCR (**-57%** OCR holdback)<br/>• All 4 gate policies held **48/48** known or seeded defects |
| **[research-orchestrator](https://github.com/NingyuSUN/research-orchestrator)**<br/>P3&nbsp;benchmark&nbsp;in-tree | Bounded multi-model orchestrator: lead task-splitting, capability routing, deterministic notary & `2/3` review quorum. | **1,301 evaluations** (10 models, 3 vendors):<br/>• `$0` notary (`10/24` blocked, `0/24` false) + light reviewer: **J = +0.958**<br/>• Budget `2/3` quorum cuts false blocks `13 → 5` of 24 at **24/24** recall |

```bash
pip install bioai-evidence-validator   # the flagship, on PyPI
```

<p align="center">
  <img src="assets/ecosystem-loop.svg" width="100%"
       alt="One closed loop: verify every result before admission. Six stages: 1 Recall, 2 Split, 3 Work, 4 Evidence (the deterministic core), 5 Validate, 6 Record. Rework returns from Validate to Work, and each record feeds the next Recall. BioAI Evidence Validator powers stage 4 (BioCuration-Bench v2 J = 0.987), TargetDossier-Bench powers stages 1, 3 and 4 (180 dossiers, Go/No-Go AUROC 0.998), EvidPort and its workbench power stages 1 and 4 (57% less holdback than blanket OCR), and Research Orchestrator powers stages 1 to 6 (1,301 evaluations, J = +0.958).">
</p>

## Pillar 2 · Leak-Free Computational Biology Benchmarks

Seven benchmarks that hold out the unit that matters, plus one reproducible genome project (**8** projects total). Each headline is quoted from that repository's README, where the protocol, intervals and limits are stated.

| Project | Domain | Headline result |
|---|---|---|
| [sencat-snrnaseq](https://github.com/NingyuSUN/sencat-snrnaseq) | <code>Single-cell&nbsp;audit</code> | Across **260,684** mouse lung & kidney nuclei (`GSE302792`), `p53_targets_core` GSEA hits **100/145** contrasts vs **1/179** for `SenCat_ML_all`; random gene sets reproduce label-supervised R refinement calls. |
| [clinvar-hearingloss-ml](https://github.com/NingyuSUN/clinvar-hearingloss-ml) | <code>Clinical&nbsp;genomics</code> | Holding out whole genes cuts ROC-AUC from 0.996 to 0.930. The locked model then scores **0.987** on 957 prospective ClinVar variants. |
| [endotarget-evidence](https://github.com/NingyuSUN/endotarget-evidence) | <code>Target&nbsp;discovery</code> | **13/13** replicated naive lesion hits fail the matched host-peritoneum control. `RUNX1` alone passes all four pre-locked gates. |
| [prmt5-sourcebench](https://github.com/NingyuSUN/prmt5-sourcebench) | <code>Drug&nbsp;discovery</code> | Chiral 2D + 3D pocket physics reaches **AP 0.655** (16/20 top hits) on 98 held-out 2024–25 compounds, against 0.449 prevalence. |
| [drugperturb](https://github.com/NingyuSUN/drugperturb) | <code>Perturbation&nbsp;biology</code> | Six prespecified tests, six nulls: on unseen Tahoe-100M cell lines chemCPA only matches a plate-anchored mean (**+0.0010** [−0.0007, +0.0039]). |
| [celltype-transfer](https://github.com/NingyuSUN/celltype-transfer) | <code>Single-cell&nbsp;models</code> | On an independent uterus study, fine-tuned scGPT scores macro-F1 **0.854**; kNN on PCA scores 0.870. |
| [adhd-mri-fmri](https://github.com/NingyuSUN/adhd-mri-fmri) | <code>Neuroimaging&nbsp;ML</code> | On held-out sites, age + sex + motion reach ROC-AUC **0.686**; frozen BrainLM reaches 0.512 (409 subjects). |
| [dioscorea-tenuipes-genomics](https://github.com/NingyuSUN/dioscorea-tenuipes-genomics) | <code>Plant&nbsp;genomics</code> | **403.8 Mb** assembly and 5.56 M SNPs across 14 individuals. Population structure holds under three alternative panels (r > 0.999). |

- **Hold out what matters.** Splits are by gene, donor, scaffold, cell line or site, never by row.
- **Freeze, seal, then score.** Where a test is confirmatory, the protocol is committed and predictions are sealed before held-out labels are read.
- **Publish the nulls.** Six prespecified nulls in `drugperturb`, no scGPT gain in `celltype-transfer`, no imaging gain over confounds in `adhd-mri-fmri`.

## Open-Source Developer Tooling

| Project | Domain | What it ships |
|---|---|---|
| **[claude-aurora-mod](https://github.com/NingyuSUN/claude-aurora-mod)**<br/>`v3.7.2`&nbsp;·&nbsp;[Live&nbsp;CI](https://github.com/NingyuSUN/claude-aurora-mod/actions/workflows/ci.yml) | <code>Claude&nbsp;Code&nbsp;plugin</code> | Official Hooks, `Backdrop` & 30fps `Shader` studio for Claude Desktop (**v3.7.2**): native 1-click Quick Dock, independent `Bg / Chat / Sidebar / Buddy` switches, frameless viewport-edge aurora lighting + `$.ui.status`, clickable 30fps GPU Buddies with `10/100/200/500` milestone unlocks, 10 WCAG-AA palettes, whitelist SVG sandbox & zero-install `preview.html` (**59/59** tests passing). |

## Core Stack

<p align="center">
  <img src="https://img.shields.io/badge/Python-03522D?style=flat-square" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-03522D?style=flat-square" alt="PyTorch">
  <img src="https://img.shields.io/badge/Nextflow-197A56?style=flat-square" alt="Nextflow">
  <img src="https://img.shields.io/badge/Snakemake-197A56?style=flat-square" alt="Snakemake">
  <img src="https://img.shields.io/badge/LinkML-197A56?style=flat-square" alt="LinkML">
  <img src="https://img.shields.io/badge/FastAPI-03522D?style=flat-square" alt="FastAPI">
  <img src="https://img.shields.io/badge/React%20%2F%20TypeScript-03522D?style=flat-square" alt="React and TypeScript">
  <img src="https://img.shields.io/badge/MCP-197A56?style=flat-square" alt="Model Context Protocol">
</p>

<p align="center">
  <sub><a href="https://github.com/NingyuSUN?tab=repositories">All repositories</a></sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NingyuSUN/NingyuSUN/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/NingyuSUN/NingyuSUN/output/github-contribution-grid-snake.svg">
    <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/NingyuSUN/NingyuSUN/output/github-contribution-grid-snake.svg">
  </picture>
</p>
