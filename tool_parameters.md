# Tool Parameters — Complete Reference

This file documents all tool parameters used in the VGP genome assembly pipeline,
as run on Galaxy (galaxy-main.usegalaxy.org, version 26.0.1).

---

## 1. Cutadapt (v4.4+galaxy0)
**Purpose:** Adapter removal from HiFi reads

| Parameter | Value |
|-----------|-------|
| Single or Paired-end reads | Single-end |
| Adapter sequence (3' end) | `ATCTCTCTCAACAACAACAACGGAGGAGGAGGAAAAGAGAGAGAT` |
| Optional adapter sequence (3' end) | `ATCTCTCTCTTTTCCTCCTCCTCCGTTGTTGTTGTTGAGAGAGAT` |
| Maximum error rate | 0.1 |
| Minimum overlap length | 35 |
| Search reverse complement | Yes |
| Discard trimmed reads | Yes |
| Input collection | HiFi data (3 FASTA files) |

---

## 2. Meryl (v1.3+galaxy6)
**Purpose:** k-mer counting and database construction

### 2a. Count (run on collection)
| Parameter | Value |
|-----------|-------|
| Operation | Count |
| k-mer size | 31 |
| Input | HiFi_collection (trimmed) |

### 2b. Merge
| Parameter | Value |
|-----------|-------|
| Operation | Union-sum |
| Input | All 3 Meryl count outputs |

### 2c. Histogram
| Parameter | Value |
|-----------|-------|
| Operation | Histogram |
| Input | Merged Meryl database |

---

## 3. GenomeScope2 (v2.0+galaxy2)
**Purpose:** Genome size and heterozygosity estimation

| Parameter | Value |
|-----------|-------|
| Input | Meryl histogram |
| k-mer length | 31 |
| Ploidy | 2 |

---

## 4. hifiasm (v0.19.8+galaxy0)
**Purpose:** De novo contig assembly

| Parameter | Value |
|-----------|-------|
| Assembly mode | Standard |
| Input HiFi reads | HiFi_collection (trimmed) |
| Hi-C reads (R1) | Hi-C_dataset_F |
| Hi-C reads (R2) | Hi-C_dataset_R |
| Output format | GFA |

---

## 5. gfastats (v1.3.6+galaxy0)
**Purpose:** Assembly statistics and GFA→FASTA conversion

| Parameter | Value |
|-----------|-------|
| Input | Hap1 GFA / Hap2 GFA |
| Expected genome size | 11747160 |
| Generate sequences from paths | Yes |

---

## 6. BUSCO (v5.5.0+galaxy0)
**Purpose:** Gene completeness assessment

| Parameter | Value |
|-----------|-------|
| Input assembly | Hap1 FASTA / Hap2 FASTA |
| Lineage | saccharomycetes_odb10 |
| Mode | genome |
| Gene predictor | metaeuk |

---

## 7. Merqury (v1.3+galaxy3)
**Purpose:** k-mer based quality value and phasing completeness

| Parameter | Value |
|-----------|-------|
| k-mer database | Meryl merged database |
| Assembly 1 | Hap1 FASTA |
| Assembly 2 | Hap2 FASTA |

---

## 8. Bionano Hybrid Scaffold (v3.7.0+galaxy3)
**Purpose:** Optical map scaffolding

| Parameter | Value |
|-----------|-------|
| Input FASTA | Hap1 contigs FASTA |
| Input genome maps | bionano.cmap |
| Configuration | VGP genome maps |
| Genome maps conflict filter | Cut contig at conflict |
| Sequences conflict filter | Cut contig at conflict |

---

## 9. BWA-MEM2 (v2.2.1+galaxy1)
**Purpose:** Hi-C read alignment (run twice — once per read file)

| Parameter | Value |
|-----------|-------|
| Reference genome | Hap1 assembly bionano |
| Input reads (Run 1) | SRR7126301_1.fastq.gz (R1 only) |
| Input reads (Run 2) | SRR7126301_2.fastq.gz (R2 only) |
| Mapping mode | Single-end |
| Output sort order | Sort by read name (QNAME) |

---

## 10. Filter and merge Hi-C reads (v1.0+galaxy1)
**Purpose:** Chimeric read filtering and BAM merging

| Parameter | Value |
|-----------|-------|
| Input BAM 1 | BWA-MEM2 output (R1) |
| Input BAM 2 | BWA-MEM2 output (R2) |

---

## 11. PretextMap (v0.1.9+galaxy0)
**Purpose:** Contact map generation (run before and after YaHS)

| Parameter | Value |
|-----------|-------|
| Input BAM | BAM Hi-C reads |
| Minimum mapping quality | 0 |

---

## 12. Pretext Snapshot (v0.0.3+galaxy1)
**Purpose:** Contact map visualization

| Parameter | Value |
|-----------|-------|
| Input | PretextMap output |
| Output format | PNG |

---

## 13. YaHS (v1.2a.2+galaxy1)
**Purpose:** Hi-C scaffolding to chromosome scale

| Parameter | Value |
|-----------|-------|
| Input contigs | Hap1 assembly bionano (FASTA) |
| Hi-C alignments | BAM Hi-C reads |
| Restriction enzyme | CTTAAG |
