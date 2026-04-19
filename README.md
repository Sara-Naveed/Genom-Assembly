# 🧬 VGP Genome Assembly — *Saccharomyces cerevisiae* S288C

**Course:** Bioinformatics / Genomics Lab  
**Tutorial:** [Galaxy Training Network — VGP Genome Assembly](https://training.galaxyproject.org/training-material/topics/assembly/tutorials/vgp_genome_assembly/tutorial.html)  
**Platform:** [Galaxy](https://usegalaxy.org) (v26.0.1)  
**Organism:** *Saccharomyces cerevisiae* S288C (synthetic diploid reads)  
**Date:** April 2026

---

## 📋 Table of Contents

- [Overview](#overview)
- [Pipeline Summary](#pipeline-summary)
- [Tools Used](#tools-used)
- [Input Data](#input-data)
- [Repository Structure](#repository-structure)
- [Key Results](#key-results)
- [References](#references)

---

## Overview

This repository documents the full completion of the **Vertebrate Genomes Project (VGP) genome assembly tutorial** using the Galaxy bioinformatics platform. The goal is to assemble a **high-quality, chromosome-level, haplotype-resolved genome** from raw sequencing reads using a complementary three-technology approach.

The pipeline combines:

| Technology | Data Type | Purpose |
|------------|-----------|---------|
| **PacBio HiFi** | FASTA (long reads, 10–25 kbp, ≥99% accuracy) | Primary contig assembly |
| **Bionano Optical Maps** | CMAP | Long-range scaffolding, structural validation |
| **Illumina Hi-C** | FASTQ (paired-end) | Chromosome-scale scaffolding |

*Saccharomyces cerevisiae* S288C was chosen as the model organism due to its small (~12 Mb), well-annotated genome and known karyotype (16 chromosomes + mtDNA), making it ideal for benchmarking assembly quality and validating pipeline outputs.

---

## Pipeline Summary

```
Raw HiFi reads (3 × FASTA)
        │
        ▼
[Cutadapt] ── adapter removal (discard chimeric reads)
        │
        ▼
[Meryl] ── k-mer counting (k=31) → merged database → histogram
        │
        ▼
[GenomeScope2] ── genome size ~11.7 Mb │ heterozygosity ~0.576% │ coverage ~50×
        │
        ▼
[hifiasm (Hi-C mode)] ── phased contig assembly
        │
        ├── Hap1 GFA ──[gfastats]──► Hap1 contigs FASTA
        └── Hap2 GFA ──[gfastats]──► Hap2 contigs FASTA
                │
                ▼
        [BUSCO + Merqury] ── gene completeness & k-mer QV
                │
                ▼
        [Bionano Hybrid Scaffold] ── optical map scaffolding
                │
                ▼
        [BWA-MEM2 (×2)] ── individual Hi-C read mapping
                │
                ▼
        [Filter & Merge] ── chimeric read removal
                │
                ▼
        [YaHS] ── Hi-C chromosome-scale scaffolding
                │
                ▼
        [PretextMap + Pretext Snapshot] ── contact map QC
                │
                ▼
        ✅ Final chromosome-level assembly (17 scaffolds)
```

---

## Tools Used

| Tool | Version | Purpose |
|------|---------|---------|
| Cutadapt | 4.4+galaxy0 | Adapter trimming / removal |
| Meryl | 1.3+galaxy6 | k-mer counting and histogram |
| GenomeScope2 | 2.0+galaxy2 | Genome size and heterozygosity estimation |
| hifiasm | 0.19.8+galaxy0 | De novo phased contig assembly |
| gfastats | 1.3.6+galaxy0 | Assembly statistics, GFA→FASTA conversion |
| BUSCO | 5.5.0+galaxy0 | Gene completeness assessment |
| Merqury | 1.3+galaxy3 | k-mer QV and phasing completeness |
| Bionano Hybrid Scaffold | 3.7.0+galaxy3 | Optical map scaffolding |
| BWA-MEM2 | 2.2.1+galaxy1 | Hi-C read alignment |
| Filter and merge | 1.0+galaxy1 | Chimeric Hi-C read filtering |
| YaHS | 1.2a.2+galaxy1 | Hi-C scaffolding |
| PretextMap | 0.1.9+galaxy0 | Contact map generation |
| Pretext Snapshot | 0.0.3+galaxy1 | Contact map visualization |

---

## Input Data

All input data is publicly available from Zenodo:

### HiFi Reads (FASTA) — Synthetic 50× coverage
```
https://zenodo.org/record/6098306/files/HiFi_synthetic_50x_01.fasta
https://zenodo.org/record/6098306/files/HiFi_synthetic_50x_02.fasta
https://zenodo.org/record/6098306/files/HiFi_synthetic_50x_03.fasta
```

### Hi-C Reads (FASTQ) — Illumina paired-end
```
https://zenodo.org/record/5550653/files/SRR7126301_1.fastq.gz  (Forward)
https://zenodo.org/record/5550653/files/SRR7126301_2.fastq.gz  (Reverse)
```

### Bionano Optical Map (CMAP)
```
https://zenodo.org/records/5887339/files/bionano.cmap
```

---

## Repository Structure

```
vgp-genome-assembly-yeast/
│
├── README.md                        ← This file
├── glossary.md                      ← Definitions of all key terms
│
├── Methods/
│   ├── 01_preprocessing.md          ← Cutadapt adapter removal
│   ├── 02_kmer_profiling.md         ← Meryl + GenomeScope2
│   ├── 03_hifiasm_assembly.md       ← hifiasm Hi-C phased assembly
│   ├── 04_evaluation.md             ← gfastats, BUSCO, Merqury
│   ├── 05_bionano.md                ← Bionano optical map scaffolding
│   └── 06_hic_scaffolding.md        ← BWA-MEM2 + YaHS + PretextMap
│
├── Results/
│   ├── genomescope_summary.txt      ← GenomeScope2 output
│   ├── gfastats_hap1_hap2.txt       ← Assembly statistics across pipeline
│   ├── busco_summary_hap1.txt       ← BUSCO short summary (Hap1)
│   └── busco_summary_hap2.txt       ← BUSCO short summary (Hap2)
│
├── Parameters/
│   └── tool_parameters.md           ← All tool parameters in one place
│
└── Discussion/
    └── Discussion.md                ← Interpretation and biological significance
```

---

## Key Results

| Metric | Value |
|--------|-------|
| Estimated genome size (GenomeScope2) | ~11.7 Mb |
| Estimated heterozygosity | ~0.576% |
| Sequencing depth | ~50× diploid |
| Hap1 contigs (post-hifiasm) | 16 contigs |
| Hap2 contigs (post-hifiasm) | 17 contigs |
| BUSCO completeness (Hap1) | 96.8% |
| BUSCO completeness (Hap2) | 96.2% |
| BUSCO duplication (both haplotypes) | <2% |
| Final scaffolds after YaHS | **17** (= 16 chr + mtDNA ✅) |
| Assembly matches reference karyotype | **Yes** |
| Hi-C contact map — diagonal signal | Clean, no inter-chromosomal misjoins |

The final assembly closely matches the known *S. cerevisiae* S288C karyotype in both sequence length and scaffold number. The Hi-C contact maps confirm correct chromosome-scale organisation.

---

## References

1. Cheng, H. et al. (2021). Haplotype-resolved de novo assembly using phased assembly graphs with hifiasm. *Nature Methods*, 18, 170–175.
2. Rhie, A. et al. (2020). Merqury: reference-free quality, completeness, and phasing assessment for genome assemblies. *Genome Biology*, 21, 245.
3. Rhie, A. et al. (2021). Towards complete and error-free genome assemblies of all vertebrate species. *Nature*, 592, 737–746.
4. Ranallo-Benavidez, T.R. et al. (2020). GenomeScope 2.0 and Smudgeplots for reference-free profiling of polyploid genomes. *Nature Communications*, 11, 1432.
5. Simão, F.A. et al. (2015). BUSCO: assessing genome assembly and annotation completeness with single-copy orthologs. *Bioinformatics*, 31(19), 3210–3212.
6. Zhou, C. et al. (2023). YaHS: yet another Hi-C scaffolding tool. *Bioinformatics*, 39(1), btac808.
7. Formenti, G. et al. (2022). Gfastats: conversion, evaluation and manipulation of genome sequences using assembly graphs. *Bioinformatics*, 38(17), 4214–4216.
8. Galaxy Training Network. VGP Genome Assembly Tutorial. https://training.galaxyproject.org/training-material/topics/assembly/tutorials/vgp_genome_assembly/tutorial.html
