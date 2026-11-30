# Ningyu Sun

I build tools for checking AI-generated scientific work and run computational biology
benchmarks that test what carries over to new genes, cohorts, compounds, or sites.

## Trustworthy AI4Science & Agent Verification Stack

Three repositories form the stack. Each one carries its own benchmark or demo in-tree,
so the code and the evidence for it are reviewed, tested and versioned together.

| Repository | What it does | Built in |
|---|---|---|
| **[bioai-evidence-validator](https://github.com/NingyuSUN/bioai-evidence-validator)**<br/>★ 151 | Deterministic policy engine for AI-assisted biological curation. It checks each evidence record against pinned sources and admits it, holds it for review, or rejects it. The `BEV027` semantic support check asks whether a verified quotation supports the claim attached to it. A ClinGen-style gene–disease validity profile covers all seven classification tiers. | **BioCuration-Bench**: 90 synthetic cases in 3 tracks (quote provenance, semantic fidelity, curation policy) with a static leaderboard. The full stack scores Youden's J = 0.933.<br/><br/>**ACMG/AMP evidence-grounded clinical variant triage** in `examples/acmg_triage/`: on a 28-case synthetic benchmark, false Pathogenic / Likely Pathogenic calls on the adversarial cases fall from 6/6 to 0/6. Research use only. |
| **[evidport](https://github.com/NingyuSUN/evidport)** | Traceable paper provenance for AI agents. Every quotation is tied to the original PDF, the exact page region and a recorded check. The sentence-scoped OCR hazard gate, with hybrid hazard-first and position-quoted modes, admits clean sentences automatically and holds those with a detected transcription hazard for an OCR tie-break, a position-based quotation or a person. | **Interactive Provenance Workbench and static demo** in `workbench/`: a page and bounding-box viewer beside an audit card with the transcription decision, the validator's findings and the `BEV027` verdict. The static demo replays recorded evaluations offline. |
| **[research-orchestrator](https://github.com/NingyuSUN/research-orchestrator)** | Bounded multi-model orchestration for long research tasks. A lead splits the work, each part is routed to a model and effort level, and every result passes deterministic evidence checks and independent review before it is accepted. | **P3 multi-tier verification benchmark** in `benchmarks/p3_multitier/`: 1,301 evaluations across 10 models. Deterministic checks act as a `$0` notary (0/24 false blocks). A light reviewer behind them reaches J = +0.958. A `2/3` majority quorum keeps 24/24 recall with fewer false blocks than unanimity. |

```mermaid
flowchart LR
    A["Research task"] --> B["research-orchestrator<br/>Route and execute"]
    B --> C["Stage 4<br/>Deterministic evidence checks"]
    P["evidport<br/>Pinned passages and OCR gate"] --> C
    V["bioai-evidence-validator<br/>Policy rules and BEV027"] --> C
    C --> D["Stage 5<br/>Model review and 2/3 quorum"]
    D -->|"Targeted revision"| B
    D --> E["Report and decision record"]
    W["Provenance Workbench<br/>evidport · workbench/"] -. inspects .-> P
    K["BioCuration-Bench and ACMG triage<br/>bioai-evidence-validator"] -. evaluates .-> V
    F["P3 benchmark<br/>research-orchestrator · benchmarks/p3_multitier/"] -. evaluates .-> C
    F -. evaluates .-> D
```

## Leak-Free Computational Biology & ML Benchmarks

| Project | Evaluation focus |
|---|---|
| [clinvar-hearingloss-ml](https://github.com/NingyuSUN/clinvar-hearingloss-ml) | Hearing-loss variant classification with gene-group holdouts and a prospective ClinVar snapshot. |
| [endotarget-evidence](https://github.com/NingyuSUN/endotarget-evidence) | Endometriosis target prioritization using donor-level transcriptomics, host-tissue controls, and human genetics. |
| [prmt5-sourcebench](https://github.com/NingyuSUN/prmt5-sourcebench) | Source-audited transfer across PRMT5 inhibitor series and cofactor states, with scaffold and source-family split controls. |
| [drugperturb](https://github.com/NingyuSUN/drugperturb) | Transcriptional response prediction with held-out compounds, scaffolds, or cell lines and information-matched baselines. |
| [celltype-transfer](https://github.com/NingyuSUN/celltype-transfer) | Cross-study uterine cell-type annotation comparing fine-tuned scGPT with logistic regression and PCA-based nearest neighbors. |
| [adhd-mri-fmri](https://github.com/NingyuSUN/adhd-mri-fmri) | ADHD-200 imaging benchmarks with subject-level splits, held-out sites, and demographic and motion baselines. |
| [dioscorea-tenuipes-genomics](https://github.com/NingyuSUN/dioscorea-tenuipes-genomics) | Genome assembly and annotation, population genomics, organelle validation, and nuclear–chloroplast comparison. |
