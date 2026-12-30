# Mojtaba Rahmati

I build reproducible Python workflows for bulk RNA-seq, clinical variant auditing, protein variant interpretation, and wet-lab sequence QC. Each project below runs locally without HPC hardware and checks its inputs, confounders, and final numbers before reporting results.

Every repository includes vector (SVG) and 300-DPI (PNG) figures, an interactive HTML report on GitHub Pages, automated GitHub Actions CI, pinned dependencies, and a written audit comparing reported numbers against code and tables.

## Bioinformatics portfolio

| Repository | Scope | Report | CI |
| :--- | :--- | :---: | :---: |
| **[rnaseq-batch-rescue-q1](https://github.com/Mojtaba20011/rnaseq-batch-rescue-q1)** | Bulk RNA-seq batch-effect modeling, duplicate/QC filtering, sex-check contamination audit, and age-confounder testing (`GSE161731`) | [Live Report](https://mojtaba20011.github.io/rnaseq-batch-rescue-q1/) | [![CI](https://github.com/Mojtaba20011/rnaseq-batch-rescue-q1/actions/workflows/ci.yml/badge.svg)](https://github.com/Mojtaba20011/rnaseq-batch-rescue-q1/actions/workflows/ci.yml) |
| **[rnaseq-fastq-salmon-hsf1-q1](https://github.com/Mojtaba20011/rnaseq-fastq-salmon-hsf1-q1)** | Raw FASTQ-to-DE pipeline (`fastp`, `FastQC`, `Salmon`, `MultiQC`) with a 3'DGE length-bias audit (`GSE280707`) | [Live Report](https://mojtaba20011.github.io/rnaseq-fastq-salmon-hsf1-q1/) | [![CI](https://github.com/Mojtaba20011/rnaseq-fastq-salmon-hsf1-q1/actions/workflows/ci.yml/badge.svg)](https://github.com/Mojtaba20011/rnaseq-fastq-salmon-hsf1-q1/actions/workflows/ci.yml) |
| **[clinical-variant-pseudogene-audit](https://github.com/Mojtaba20011/clinical-variant-pseudogene-audit)** | Streaming variant audit for `MAPQ=0` and `PTEN`/`PTENP1` pseudogene traps (`ClinVar` and `GIAB v4.2.1/CMRG`) | [Live Report](https://mojtaba20011.github.io/clinical-variant-pseudogene-audit/) | [![CI](https://github.com/Mojtaba20011/clinical-variant-pseudogene-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/Mojtaba20011/clinical-variant-pseudogene-audit/actions/workflows/ci.yml) |
| **[protein-vus-phylo-3d-mapper](https://github.com/Mojtaba20011/protein-vus-phylo-3d-mapper)** | Multi-gene VUS mapping combining phylogenetics (`MAFFT`/`IQ-TREE2`) and 3D structures (`AlphaFold`/`wwPDB`) | [Live Report](https://mojtaba20011.github.io/protein-vus-phylo-3d-mapper/) | [![CI](https://github.com/Mojtaba20011/protein-vus-phylo-3d-mapper/actions/workflows/ci.yml/badge.svg)](https://github.com/Mojtaba20011/protein-vus-phylo-3d-mapper/actions/workflows/ci.yml) |
| **[wetlab-sanger-qpcr-toolkit](https://github.com/Mojtaba20011/wetlab-sanger-qpcr-toolkit)** | MIQE RT-qPCR efficiency and `geNorm` analysis, Sanger `.ab1` trace QC, and pseudogene-safe primer checks | [Live Report](https://mojtaba20011.github.io/wetlab-sanger-qpcr-toolkit/) | [![CI](https://github.com/Mojtaba20011/wetlab-sanger-qpcr-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/Mojtaba20011/wetlab-sanger-qpcr-toolkit/actions/workflows/ci.yml) |
| **[bio-variant-auditor-cli](https://github.com/Mojtaba20011/bio-variant-auditor-cli)** | Constant-memory VCF auditor, Tan et al. normalizer, and contig-safe diff CLI (`Typer`, `Pydantic v2`, `pytest`) | [Live Report](https://mojtaba20011.github.io/bio-variant-auditor-cli/) | [![CI](https://github.com/Mojtaba20011/bio-variant-auditor-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/Mojtaba20011/bio-variant-auditor-cli/actions/workflows/ci.yml) |

## Technical stack

- **Languages and tooling:** Python, Git, GitHub Actions, GitHub Pages, `pytest`, `ruff`, `Typer`, `Pydantic v2`
- **Transcriptomics:** `fastp`, `FastQC`, `Salmon`, `MultiQC`, `PyDESeq2` / `DESeq2`, GSEA and ORA, batch and outlier QC
- **Clinical genomics:** `ClinVar`, `GIAB v4.2.1` / `CMRG`, streaming VCF normalization, pseudogene and `MAPQ=0` checks
- **Phylogenetics and structure:** `MAFFT`, `IQ-TREE2`, `AlphaFold`, `wwPDB`, multi-gene VUS triage
- **Wet-lab informatics:** MIQE RT-qPCR (`Pfaffl`, `geNorm`), Sanger `.ab1` chromatogram QC, `Primer3`, `gnomAD`, `Ensembl MANE Select`

## How these projects are checked

- Input files are checksum-verified and inspected for sample metadata issues before modeling.
- Reported counts, effect sizes, and p-values are reconciled against source scripts and output tables.
- Each repository documents specific data artifacts or confounders found during analysis, such as age confounding, pseudogene cross-mapping, or failed sequencing runs.
