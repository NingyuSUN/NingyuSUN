# Ningyu Sun

I build tools for checking AI-generated scientific work and run computational biology
benchmarks that test what carries over to new genes, cohorts, compounds, or sites.

## Trustworthy AI4Science & Agent Verification Stack

| Project | Focus |
|---|---|
| **[bioai-evidence-validator](https://github.com/NingyuSUN/bioai-evidence-validator)** | Rule-based validation of AI-assisted biological curation. Checks structured evidence records and flags cases for human review. |
| [evidport](https://github.com/NingyuSUN/evidport) | Pins quotations to source PDFs, exact page regions, and recorded verification checks. |
| [research-orchestrator](https://github.com/NingyuSUN/research-orchestrator) | Coordinates bounded multi-model research tasks, checks evidence, and records independent review decisions. |
| [p3-verification-bench](https://github.com/NingyuSUN/p3-verification-bench) | P3 aggregate results on deterministic evidence checks, reviewer scaling, voting rules, and rework. |

```mermaid
flowchart LR
    A["Research task"] --> B["Research Orchestrator<br/>Route and execute"]
    B --> C["Stage 4<br/>Deterministic evidence checks"]
    P["EvidPort<br/>Pinned passages"] --> C
    V["BioAI Evidence Validator<br/>Record checks"] --> C
    C --> D["Stage 5<br/>Model review and decision"]
    D -->|"Targeted revision"| B
    D --> E["Report and decision record"]
    F["P3 Verification Benchmark"] -. evaluates .-> C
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
