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
    - [3. Filter Reads](#3-filter-reads)
    - [4. Extract Reads](#4-extract-reads)
    - [5. Classify Consensus with Minimap2](#5-classify-consensus-minimap2)
    - [6. Trim Sequences](#6-trim)
    - [7. Generate Statistics](#7-generate-statistics)
6. [Viewing Results](#viewing-results)
7. [Troubleshooting](#troubleshooting)
8. [Additional Resources](#additional-resources)

---

## Introduction

**q2-pinocchio** is a QIIME 2 plugin tailored for the pairwise alignment of long-read nucleotide sequences. It facilitates quality control, taxonomic classification, and comprehensive analysis of high-throughput sequencing data using tools like Minimap2, Samtools, and NanoPlot. This plugin is especially useful for researchers working with long-read sequencing technologies who require robust alignment and classification workflows.

---

## Prerequisites

Before you begin, ensure that you have the following:

- **QIIME 2** installed on your system. If not, follow the [QIIME 2 Installation Guide](https://docs.qiime2.org/2024.10/install/native/).
- **Mamba** installed for managing conda environments. If not, install it by following the [Mamba Installation Instructions](https://mamba.readthedocs.io/en/latest/installation.html).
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

