# DF-Makeup

> *This repository is directly related to our manuscript currently under submission to **The Visual Computer**.*  


## Overview

### Framework

![DF-Makeup framework](images/framework.png)
**Semantic-Guided Selective High-Frequency Enhancement for Unsupervised Makeup Transfer**

DF-Makeup is a dual-frequency generative adversarial framework for unsupervised makeup transfer. It combines low-frequency makeup-style transfer with selective high-frequency detail enhancement to transfer reference makeup while preserving source facial structure.

The framework uses semantic correspondence, region-constrained high-frequency detail injection, and adaptive gating to model fine-grained makeup details. A regional high-frequency consistency loss further constrains makeup detail transfer and source-detail preservation.

## Method Highlights

- Low-frequency makeup-style alignment guided by semantic correspondence.
- Selective high-frequency detail injection within makeup-sensitive regions.
- Regional high-frequency consistency supervision for detail transfer and preservation.

## Experimental Environment

The experiments reported in the manuscript used:

- Ubuntu 20.04
- Python 3.8.16
- PyTorch 1.12.1
- CUDA 11.6
- NVIDIA GeForce RTX 4090

This is the reported experimental environment, not a statement of minimum hardware requirements.

## Installation

Installation instructions and dependency specifications will be provided with the code release.

## Datasets

The manuscript evaluates DF-Makeup on the MT, Makeup-Wild, and LADN datasets.

Dataset access and preprocessing instructions are being prepared. Please follow the original dataset providers' terms of use.

## Usage

Training and inference instructions, configuration details, and checkpoint information will be provided with the code release.

## Results

Qualitative examples and instructions for reproducing the reported evaluations are being prepared.

![DF-Makeup qualitative results](images/results.png)
## Citation

The manuscript has not yet been accepted for publication. A provisional citation is provided below:

```bibtex
@unpublished{fei2026dfmakeup,
  author = {Fei, Wenjie and Zhao, Huihuang and Zhou, Yugui},
  title = {Semantic-Guided Selective High-Frequency Enhancement for Unsupervised Makeup Transfer},
  year = {2026},
  note = {Manuscript submitted to The Visual Computer}
}
```

## Contact

For questions about this work, please contact:

- Wenjie Fei: wenjie@hynu.edu.cn
- Huihuang Zhao: happyday.huihuang@gmail.com
