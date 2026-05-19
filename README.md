# MHC Genomics Analysis using NGS Data

A bioinformatics project focused on the analysis of the Major Histocompatibility Complex (MHC) region using next-generation sequencing (NGS) data. The project implements a complete analysis pipeline covering quality control, gene annotation, MHC-specific coverage analysis, and HLA allele typing across multiple samples.

<p align="center">
  <img src="https://img.shields.io/badge/Bioinformatics-NGS-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Focus-MHC%20Genomics-success?style=for-the-badge">
  <img src="https://img.shields.io/badge/Tools-samtools%20%7C%20bedtools-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/Analysis-HLA%20Typing-red?style=for-the-badge">
</p>

---

## Overview

The Major Histocompatibility Complex (MHC) is one of the most polymorphic and biologically important regions of the human genome. Located on chromosome 6, the MHC region contains immune-related genes responsible for antigen presentation and immune recognition.

This project analyzes aligned NGS sequencing data from 19 samples to investigate:

* sequencing and alignment quality
* gene-level coverage
* MHC-specific coverage patterns
* HLA allele representation
* variability across immune-related genes

The workflow combines standard bioinformatics tools with downstream analysis and visualization to produce biologically interpretable results.

---

## Project Goals

The main objectives of this project are:

* evaluate sequencing quality across samples
* analyze read coverage in MHC genes
* identify coverage variability between HLA loci
* perform allele typing for immune-related genes
* explore limitations of short-read sequencing in highly polymorphic genomic regions

---

## Dataset

The project uses:

* aligned BAM files from chromosome 6
* GTF/GFF gene annotation files
* chromosome 6 reference FASTA sequences

### Samples

| Dataset | Count |
| ------- | ----: |
| Samples |    19 |

---

## Pipeline Overview

The workflow is divided into five major stages.

---

# 1. Quality Control (QC)

The first stage evaluates sequencing and alignment quality before downstream analysis.

### QC Metrics

Using `samtools`, the pipeline extracts:

* total reads
* mapped reads
* properly paired reads
* mapping quality (MAPQ)

### QC Analysis Includes

* per-sample MAPQ histograms
* average MAPQ comparison across samples
* alignment summary tables
* detection of low-quality or problematic samples

### Key Observation

All samples showed:

* high mapping rates
* strong pairing statistics
* consistently high MAPQ values

This indicates reliable alignment performance even within the highly polymorphic MHC region.

---

# 2. Gene Annotation Analysis

Aligned reads are annotated with gene-level information using chromosome 6 reference annotations.

### Methods

* extract chromosome 6 genes from GENCODE annotations
* convert annotations into BED format
* calculate gene coverage using `bedtools coverage`
* extract nucleotide sequences using `bedtools getfasta`

### Outputs

* per-sample gene annotation tables
* coverage statistics
* ranked lists of highly covered genes

### Findings

Coverage was uneven across genes, with some non-MHC genes showing extremely high read counts due to factors such as:

* gene length
* local genomic structure
* sequencing bias

---

# 3. MHC-Specific Coverage Analysis

This stage focuses specifically on immune-related genes within the MHC region.

### Genes Examined

#### MHC Class I

* HLA-A
* HLA-B
* HLA-C

#### MHC Class II

* HLA-DPA1
* HLA-DPB1
* HLA-DQA1
* HLA-DQB1
* HLA-DRB1

#### MIC Genes

* MICA
* MICB

### Analysis

Coverage depth was compared:

* across genes
* across samples
* between MHC classes

### Visualizations

* bar plots
* heatmaps
* gene coverage matrices

### Key Findings

* HLA-B consistently showed higher coverage than HLA-A and HLA-C
* strong variability existed between samples
* MHC coverage was highly uneven

These patterns suggest systematic sequencing or alignment biases within the MHC region.

---

# 4. HLA Allele Typing

The project performs alignment-based HLA allele typing using extracted gene sequences.

### Approach

* align sample-derived sequences to reference HLA alleles
* compute alignment scores
* calculate percent identity from CIGAR strings
* rank candidate alleles by alignment quality

### Metrics Used

| Metric           | Purpose               |
| ---------------- | --------------------- |
| Alignment Score  | Alignment quality     |
| Percent Identity | Sequence similarity   |
| Read Support     | Confidence estimation |

### Final Output

For each sample:

* predicted allele
* supporting reads
* alignment score
* percent identity
* MHC class

---

# 5. Biological Interpretation

The project also evaluates the biological meaning and limitations of the allele typing results.

### Observations

* low apparent allelic diversity across samples
* highly similar allele patterns between individuals
* limited resolution caused by short-read sequencing

### Interpretation

The results suggest that:

* closely related HLA alleles may collapse into single reference matches
* short-read sequencing limits accurate allele resolution
* specialized HLA typing methods may improve diversity detection

---

## Tools and Technologies

| Tool         | Purpose                           |
| ------------ | --------------------------------- |
| `samtools`   | BAM processing and QC             |
| `bedtools`   | Coverage and sequence extraction  |
| `Python`     | Data processing and visualization |
| `Pandas`     | Tabular analysis                  |
| `Matplotlib` | Visualization                     |
| `NGS Data`   | Sequencing analysis               |

---

## Visualizations

The project generates several plots and figures, including:

* MAPQ histograms
* average MAPQ comparisons
* top covered genes
* HLA coverage bar plots
* MHC heatmaps
* allele diversity plots

These visualizations help identify:

* alignment reliability
* coverage biases
* variability between MHC loci
* allele representation patterns

---

## Key Results

### Quality Control

* consistently high mapping quality across all samples
* no low-quality samples identified

### Coverage Analysis

* uneven MHC gene coverage
* HLA-B frequently showed the strongest coverage

### Allele Typing

* representative HLA alleles successfully identified
* observed diversity was lower than expected biologically

### Main Limitation

Short-read sequencing likely underestimates true HLA diversity due to:

* sequence similarity
* ambiguous mapping
* incomplete allele resolution

---

## Future Improvements

Potential future extensions include:

* long-read sequencing (PacBio / Oxford Nanopore)
* graph-based HLA typing approaches
* k-mer based allele analysis
* targeted HLA enrichment methods
* integration with specialized immunogenomics pipelines

---

## Potential Applications

This type of analysis can support:

* immunogenomics research
* transplant compatibility studies
* immune profiling
* population genetics
* autoimmune disease research
* cancer immunology studies

### Example Clinical Relevance

Accurate HLA typing is important for matching organ transplant donors and recipients. Improved MHC analysis can also help researchers study how immune-related genetic variation influences disease susceptibility and treatment response.

---
