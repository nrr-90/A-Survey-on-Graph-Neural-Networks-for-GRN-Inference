# GRN-GNN-Survey Benchmark

This repository provides the benchmarking and evaluation pipeline developed for the paper:

**"A Comprehensive Survey on Graph Neural Networks for Gene Regulatory Network Inference"**

## Overview

This project evaluates state-of-the-art graph neural network (GNN)-based methods for gene regulatory network (GRN) inference using both simulated and real-world transcriptomic datasets. The goal is to provide a unified and reproducible framework for comparing different GRN inference approaches under consistent experimental settings.

## Key Features

* Benchmarking of multiple GNN-based GRN inference models
* Evaluation on both bulk RNA-seq and single-cell RNA-seq datasets
* Simulation of datasets using GeneNetWeaver (GNW) and SERGIO
* Standardized evaluation using AUROC and AUPR metrics
* Visualization scripts for comparative performance analysis
* Support for scalability and sparsity analysis across different dataset sizes

## Scope

This repository focuses on:

* Reproducible evaluation of existing GRN inference methods
* Standardized comparison across datasets and experimental conditions
* Generation of figures and tables used in the survey paper

Note: This repository does not reimplement the original models but integrates their publicly available implementations for benchmarking purposes.

## Data Availability

Due to the size of the generated datasets and benchmarking outputs, all datasets used in this study are publicly available via Zenodo:

**🔗 Zenodo Repository:** (https://doi.org/10.5281/zenodo.19280487)

This includes:

* Simulated bulk RNA-seq datasets generated using GeneNetWeaver (GNW)
* Simulated single-cell RNA-seq datasets generated using SERGIO
* Processed benchmark datasets used in the evaluation

All datasets are provided to ensure full reproducibility of the experimental results presented in the paper.

---

## Computational Requirements

Some of the evaluated GRN inference methods require high-performance computing (HPC) resources due to their computational complexity and memory requirements, particularly for large-scale networks (e.g., 1000–3000 genes).

Experiments in this study were conducted using:

* Multi-core CPU environments
* High-memory configurations (≥ 32GB RAM recommended)
* GPU acceleration where supported (optional for some models)

Users attempting to reproduce large-scale experiments may require access to HPC clusters or cloud-based compute environments.

For smaller datasets (e.g., 100–500 genes), most experiments can be executed on standard desktop or laptop machines.

## Contact: 
Noor Alkhateeb, nrr.light.90@gmail.com
