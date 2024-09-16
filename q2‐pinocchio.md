# q2-pinocchio Tutorial

Welcome to the **q2-pinocchio** tutorial! This guide will help you install and use the QIIME 2 plugin designed for quality control and taxonomic classification of long-read nucleotide sequence data. Whether you're new to QIIME 2 or looking to process long-read sequences efficiently, this tutorial will get you started.

## Table of Contents

1. [Introduction](#introduction)
2. [Prerequisites](#prerequisites)
3. [Installation](#installation)
4. [Provided Actions](#provided-actions)
5. [Workflow Examples](#workflow-examples)
    - [1. Build Index](#1-build-index)
    - [2. Minimap2 Search](#2-minimap2-search)
    - [3. Filter Reads (SampleData - FASTQ)](#3-filter-reads)
    - [4. Extract Reads (FeatureData - FASTA)](#4-extract-reads)
    - [5. Classify Consensus with Minimap2](#5-classify-consensus-minimap2)
    - [6. Trim Sequences](#6-trim)
    - [7. Generate Statistics](#7-generate-statistics)
6. [Viewing Results](#viewing-results)
7. [Troubleshooting](#troubleshooting)
8. [Additional Resources](#additional-resources)

---

## Introduction
**q2-pinocchio** is a QIIME 2 plugin tailored for processing long-read nucleotide sequences, providing tools for various sequence analysis and manipulation tasks. It facilitates quality control, taxonomic classification, and comprehensive analysis of high-throughput sequencing data using tools like Minimap2, Samtools, Chopper and NanoPlot. This plugin is especially useful for researchers working with long-read sequencing technologies who require robust alignment and classification workflows.

---

## Prerequisites

Before you begin, ensure that you have the following:
- **Mamba** installed for managing conda environments. If not, install it by following the [Mamba Installation Instructions](https://mamba.readthedocs.io/en/latest/installation/mamba-installation.html).
- **Git** installed to clone repositories (optional, if you're installing from a local clone).

---

## Installation

Follow these steps to install **q2-pinocchio**:

### Step 1: Create `q2-pinocchio` Environment

Open your terminal and execute the following command to create a new conda environment named `q2-pinocchio` with all necessary dependencies:
```shell
mamba create -n q2-pinocchio -c conda-forge -c bioconda -c https://packages.qiime2.org/qiime2/2024.10/metagenome/passed/ -c defaults q2cli q2-types q2-feature-classifier minimap2 bs4 samtools gzip chopper nanoplot
```

### Step 2: Activate `q2-pinocchio` Environment
Activate the newly created environment:
```shell
conda activate q2-pinocchio
```

### Step 3: Install the Python Package
Navigate to the directory containing the `q2-pinocchio` repository and install the package using `pip`:
```shell

pip install .
```

---

## Provided Actions

**q2-pinocchio** offers a suite of actions to process long-read sequencing data:

1. **build-index**
    - Build a Minimap2 index database from reference sequences.

2. **minimap2-search**
    - Search for top hits in a reference database using alignment between the query sequences and reference database sequences using Minimap2.

3. **filter-reads**
    - Align long-read sequencing data to reference sequences and filter based on alignment identity.

4. **extract-reads**
    - Extract reads that match or do not match reference sequences based on alignment.

5. **classify-consensus-minimap2**
    - Assign taxonomy to query sequences using consensus from Minimap2 alignments.

6. **trim**
    - Trim long demultiplexed sequences using the Chopper tool.

7. **stats**
    - Generate quality control statistics of long-read sequencing data using NanoPlot.

---

## Workflow Examples

Below are step-by-step examples demonstrating how to use each action provided by **q2-pinocchio**. Ensure you have downloaded the necessary input datasets [here](https://polybox.ethz.ch/index.php/s/hnRGi1JkxG1nUmK).

***

### 1. Build Index

**Purpose:** Create a Minimap2 index from your reference sequences.

**Command:**

```shell
qiime pinocchio build-index --i-reference reference.qza --o-index index.qza --verbose
```

**Explanation:**
- `--i-reference`: Input reference sequences in QIIME 2 artifact format (`.qza`).
- `--o-index`: Output Minimap2 index artifact.
- `--verbose`: Enables detailed logging.

***

### 2. Minimap2 Search
**Purpose:** Align query sequences against the reference index to find top hits.
a. Generate Both Hits and No Hits (Primary Mapping Only)
```shell
qiime pinocchio minimap2-search --i-query fasta_reads.qza --i-index index.qza --o-search-results paf.qza --verbose
```

b. Generate Only Hits (Primary Mappings)
```shell
qiime pinocchio minimap2-search --i-query fasta_reads.qza --i-index index.qza --o-search-results paf_only_hits.qza --p-output-no-hits false --verbose
```

c. Generate Hits with Multiple Accepts and Minimum Similarity
```shell
qiime pinocchio minimap2-search --i-query fasta_reads.qza --i-index index.qza --o-search-results paf_only_hits_ma3.qza --p-maxaccepts 3 --p-output-no-hits false --verbose
```

**Explanation:**
- `--p-maxaccepts`: Maximum number of hits per query.
- `--p-output-no-hits`: Whether to include queries with no hits.
- Additional parameters set minimum similarity if needed.

***

### 3. Filter Reads 
**Purpose:**  Retain reads based on their alignment status (mapped or unmapped).

a. Keep Mapped Single-End Reads
```shell
qiime pinocchio filter-reads --i-query single-end-reads.qza --i-index index.qza --o-filtered-query mapped_se.qza --verbose
```

b. Keep Unmapped Single-End Reads
```shell
qiime pinocchio filter-reads --i-query single-end-reads.qza --i-index index.qza --p-keep unmapped --o-filtered-query unmapped_se.qza --verbose
```

c. Keep Mapped Paired-End Reads
```shell
qiime pinocchio filter-reads --i-query paired-end-reads.qza --i-index index.qza --o-filtered-query mapped_pe.qza --verbose
```

d. Keep Mapped Reads with ≥98% Identity (Paired-End)
```shell
qiime pinocchio filter-reads --i-query paired-end-reads.qza --i-index index.qza --p-min-per-identity 0.98 --o-filtered-query mapped_pe_over_98p_id.qza --verbose
```

**Explanation:**
- `--p-keep`: Specifies whether to keep `mapped` or `unmapped` reads.
- `--p-min-per-identity`: Sets the minimum identity percentage for filtering.

***

### 4. Extract Reads (FeatureData - FASTA)
**Purpose:**  Extract specific reads (mapped or unmapped) from your dataset.
a. Extract Mapped Reads
```shell
qiime pinocchio extract-reads --i-sequences fasta_reads.qza --i-index index.qza --o-extracted-reads mapped_fasta.qza --verbose
```

b. Extract Unmapped Reads
```shell
qiime pinocchio extract-reads --i-sequences fasta_reads.qza --i-index index.qza --p-extract unmapped --o-extracted-reads unmapped_fasta.qza --verbose
```

c. Extract Mapped Reads with ≥87% Identity
```shell
qiime pinocchio extract-reads --i-sequences fasta_reads.qza --i-index index.qza --p-min-per-identity 0.87 --o-extracted-reads mapped_fasta_ido_ver_87.qza --verbose
```

**Explanation:**
- `--p-extract`: Defines whether to extract `mapped` or `unmapped` reads.
- `--p-min-per-identity`: Minimum identity threshold for extraction.

***

### 5. Classify Consensus with Minimap2
**Purpose:** Assign taxonomy to query sequences based on consensus from Minimap2 alignments.

**Command:**

```shell
qiime pinocchio classify-consensus-minimap2 --i-query n1K_initial_reads_SILVA132.fna.qza --i-index ccm_index.qza --i-reference-taxonomy raw_taxonomy.qza --p-n-threads 8 --output-dir classification_output --verbose
```

**Explanation:**
- `--i-reference-taxonomy`: Reference taxonomy in QIIME 2 artifact format.
- `--p-n-threads`: Number of threads to use for processing.
- `--output-dir`: Directory to store classification results.

***

### 6. Trim Sequences
**Purpose:** Trim sequencing reads based on quality scores or sequence length.

a. Filter Based on Minimum Quality
```shell
qiime pinocchio trim --i-query single-end-reads.qza --p-min-quality 7 --o-filtered-query filt_qual_min.qza --verbose
```

b. Filter Based on Maximum Quality
```shell
qiime pinocchio trim --i-query single-end-reads.qza --p-max-quality 7 --o-filtered-query filt_qual_max.qza --verbose
```

c. Headcrop All Sequences
```shell
qiime pinocchio trim --i-query single-end-reads.qza --p-headcrop 10 --o-filtered-query headcrop.qza --verbose
```

d. Filter Based on Minimum Sequence Length
```shell
qiime pinocchio trim --i-query single-end-reads.qza --p-min-length 3000 --o-filtered-query filt_len_min.qza --verbose
```

***

### 7. Generate Statistics
**Purpose:** Create visualizations summarizing the quality and characteristics of your sequencing data.

**Command:**
```shell
qiime pinocchio stats --i-sequences single-end-reads.qza --o-visualization stats.qzv
```
**Explanation:**
- `--i-sequences`: Input sequencing data in QIIME 2 artifact format.
- `--o-visualization`: Output visualization file in QIIME 2 visualization format (`.qzv`).
**Explanation:**
- `--i-sequences`: Input sequencing data in QIIME 2 artifact format.
- `--o-visualization`: Output visualization file in QIIME 2 visualization format (`.qzv`).
**To View the Visualization:**
```shell
qiime tools view stats.qzv
```


---

## Viewing Results

After executing the actions, you can view the resulting .qza and .qzv files using QIIME 2 tools:

- **QIIME 2 View**: For visualizations (.qzv files), use:
```shell
qiime tools view <visualization-file>.qzv
```
- **QIIME 2 Artifact Inspection**: To inspect .qza files:
```shell
qiime tools peek <artifact-file>.qza
```


---

## Troubleshooting
If you encounter issues during installation or while running commands:

1. **Environment Activation**: Ensure that the `q2-pinocchio` environment is activated:
```shell
conda activate q2-pinocchio
```

2. **Dependency Conflicts**: Verify that all dependencies are correctly installed. Recreate the environment if necessary.

3. **Command Errors**: Double-check command syntax and parameter values.

4. **Insufficient Resources**: For large datasets, ensure your system has enough memory and processing power. Adjust the `--p-n-threads` parameter as needed.

5. **Seek Help**: If problems persist, consider opening an issue on the [q2-pinocchio GitHub repository](https://github.com/bokulich-lab/q2-pinocchio) or consulting the QIIME 2 community forums.

---

## Additional Resources
- [q2-pinocchio Repository](https://github.com/bokulich-lab/q2-pinocchio)
- [QIIME 2 Documentation](https://docs.qiime2.org/2024.5/)
- [Minimap2 Documentation](https://lh3.github.io/minimap2/minimap2.html)
- [Samtools Documentation](https://www.htslib.org/doc/)
- [NanoPlot Documentation](https://github.com/wdecoster/NanoPlot)
- [Chopper Documentation](https://github.com/wdecoster/chopper)


