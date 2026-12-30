# Hi, I'm Mojtaba

Bioinformatics & Computational Genomics developer focused on **reproducible Python pipelines**, **zero-trust scientific auditing**, and **clinically aware variant and transcriptomics analysis**.

Every flagship repository below includes publication-grade vector/300-DPI figures, an interactive HTML report deployed on GitHub Pages, automated GitHub Actions CI, pinned dependencies, and an isolated Reviewer #2 reconciliation audit.

## Flagship Bioinformatics Portfolio

| Repository | Focus | Interactive Report | CI |
| :--- | :--- | :---: | :---: |
| **[rnaseq-batch-rescue-q1](https://github.com/Mojtaba20011/rnaseq-batch-rescue-q1)** | Bulk RNA-seq batch effect rescue, outlier forensics, and Q1 figure pipeline (`GSE161731`) | [Live Report](https://mojtaba20011.github.io/rnaseq-batch-rescue-q1/) | [![CI](https://github.com/Mojtaba20011/rnaseq-batch-rescue-q1/actions/workflows/ci.yml/badge.svg)](https://github.com/Mojtaba20011/rnaseq-batch-rescue-q1/actions/workflows/ci.yml) |
| **[rnaseq-fastq-salmon-hsf1-q1](https://github.com/Mojtaba20011/rnaseq-fastq-salmon-hsf1-q1)** | End-to-end FASTQ-to-DE RNA-seq pipeline (`fastp`, `FastQC`, `Salmon`, `MultiQC`) with 3'DGE length-bias audit (`GSE280707`) | [Live Report](https://mojtaba20011.github.io/rnaseq-fastq-salmon-hsf1-q1/) | [![CI](https://github.com/Mojtaba20011/rnaseq-fastq-salmon-hsf1-q1/actions/workflows/ci.yml/badge.svg)](https://github.com/Mojtaba20011/rnaseq-fastq-salmon-hsf1-q1/actions/workflows/ci.yml) |
| **[clinical-variant-pseudogene-audit](https://github.com/Mojtaba20011/clinical-variant-pseudogene-audit)** | Streaming clinical variant audit detecting `MAPQ=0` and `PTEN`/`PTENP1` pseudogene traps (`ClinVar` + `GIAB v4.2.1/CMRG`) | [Live Report](https://mojtaba20011.github.io/clinical-variant-pseudogene-audit/) | [![CI](https://github.com/Mojtaba20011/clinical-variant-pseudogene-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/Mojtaba20011/clinical-variant-pseudogene-audit/actions/workflows/ci.yml) |
| **[protein-vus-phylo-3d-mapper](https://github.com/Mojtaba20011/protein-vus-phylo-3d-mapper)** | Multi-gene VUS pathogenicity mapper integrating phylogenetics (`MAFFT`/`IQ-TREE2`) and 3D structures (`AlphaFold`/`wwPDB`) | [Live Report](https://mojtaba20011.github.io/protein-vus-phylo-3d-mapper/) | [![CI](https://github.com/Mojtaba20011/protein-vus-phylo-3d-mapper/actions/workflows/ci.yml/badge.svg)](https://github.com/Mojtaba20011/protein-vus-phylo-3d-mapper/actions/workflows/ci.yml) |
| **[wetlab-sanger-qpcr-toolkit](https://github.com/Mojtaba20011/wetlab-sanger-qpcr-toolkit)** | MIQE-compliant RT-qPCR efficiency/`geNorm` audit, Sanger `.ab1` chromatogram QC, and pseudogene-safe primer toolkit | [Live Report](https://mojtaba20011.github.io/wetlab-sanger-qpcr-toolkit/) | [![CI](https://github.com/Mojtaba20011/wetlab-sanger-qpcr-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/Mojtaba20011/wetlab-sanger-qpcr-toolkit/actions/workflows/ci.yml) |
| **[bio-variant-auditor-cli](https://github.com/Mojtaba20011/bio-variant-auditor-cli)** | `O(1)`-RAM streaming VCF auditor, Tan et al. normalizer, and `chr`-drift-safe diff CLI (`Typer` + `Pydantic v2` + `pytest`) | [Live Report](https://mojtaba20011.github.io/bio-variant-auditor-cli/) | [![CI](https://github.com/Mojtaba20011/bio-variant-auditor-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/Mojtaba20011/bio-variant-auditor-cli/actions/workflows/ci.yml) |

## Technical Stack

- **Languages & Engineering:** Python, Git, GitHub Actions CI/CD, GitHub Pages, `pytest`, `ruff`, `Typer`, `Pydantic v2`
- **Transcriptomics:** `fastp`, `FastQC`, `Salmon`, `MultiQC`, `PyDESeq2` / `DESeq2`, GSEA & ORA, batch effect & outlier forensics
- **Variant & Clinical Genomics:** `ClinVar`, `GIAB v4.2.1` / `CMRG`, VCF streaming & normalization, pseudogene/`MAPQ=0` auditing
- **Structural Biology & Phylogenetics:** `MAFFT`, `IQ-TREE2`, `AlphaFold`, `wwPDB`, multi-gene VUS triage
- **Wet-Lab Informatics:** MIQE RT-qPCR (`Pfaffl` / `geNorm`), Sanger `.ab1` chromatogram QC, `Primer3`, `gnomAD` / `Ensembl MANE Select`

## Reproducibility & Quality Standards

- **Primary-source integrity:** Checksum verification and metadata forensics prior to modeling.
- **Methodology parity:** Automated reconciliation ensuring code, tables, figures, and HTML reports match exactly.
- **Biological pitfalls highlighted:** Each repository documents real-world artifacts caught before downstream interpretation.
