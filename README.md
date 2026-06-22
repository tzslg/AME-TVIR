````markdown
# AME-TVIR: Adaptive Multi-Evidence Thermal--Visible Image Registration

This repository provides the official implementation of our paper:

**Adaptive Multi-Evidence Matching for Thermal--Visible Image Registration**

AME-TVIR is designed for thermal infrared--visible image registration under cross-modal appearance differences, resolution differences, boundary broadening, and high outlier rates.

## Overview

Thermal and visible images differ in imaging mechanism, radiometric response, spatial resolution, texture visibility, and boundary response. These differences make it difficult for a single local cue or a fixed matching representation to remain reliable across different scenes.

The proposed method consists of three main components:

1. **Modality-specific multi-scale multi-evidence representation**  
   Phase structure, local self-similarity, contour geometry, and local topology are used to describe candidate correspondences from complementary structural levels.

2. **Candidate-dependent discriminability-aware fusion**  
   Candidate compatibility responses are computed for different evidence channels, and evidence discriminability is estimated from the current candidate set to suppress ambiguous evidence.

3. **Quality-aware progressive geometric verification**  
   Front-end matching quality is propagated into candidate ranking, progressive sampling, model scoring, and local re-estimation to reduce the influence of low-quality and pseudo-consistent correspondences.

## Repository Structure

```text
AME-TVIR/
├── README.md
├── LICENSE
├── requirements.txt
├── configs/
│   └── uavtirvis.yaml
├── data/
│   └── README.md
├── src/
│   ├── features/
│   ├── matching/
│   ├── geometry/
│   ├── evaluation/
│   └── utils/
├── scripts/
│   ├── run_pair.py
│   ├── run_uavtirvis.py
│   └── evaluate_uavtirvis.py
├── results/
│   └── README.md
└── docs/
    └── figures/
````

The repository is organized into feature extraction, multi-evidence matching, geometric verification, and evaluation modules.

## Installation

Create a conda environment:

```bash
conda create -n ame-tvir python=3.12 -y
conda activate ame-tvir
```

Install dependencies:

```bash
pip install -r requirements.txt
```

The experiments in the paper were conducted with:

```text
Python 3.12.4
PyTorch 2.3.1
CUDA 12.1
NVIDIA driver 566.24
```

## Data Preparation

The experiments are conducted on the UAV-TIRVis thermal--visible image registration dataset.

Please download the dataset from the official dataset page:

```text
[<DATASET_URL>](https://gitlab.cs.pub.ro/etti/dcae-public/arh/research/uav-tirvis/-/tree/main/automatedRegistration/evaluationDataset?ref_type=heads)
```

After downloading, organize the data as follows:

```text
data/UAV-TIRVis/
├── thermal/
├── visible/
├── landmarks/
└── pairs.txt
```

Each line in `pairs.txt` should contain one thermal--visible image pair and its landmark file:

```text
thermal/Mountain_001.png visible/Mountain_001.png landmarks/Mountain_001.txt
```

The landmark file should contain manually annotated landmark pairs in the following format:

```text
x_thermal y_thermal x_visible y_visible
```

Only image pairs with valid landmark annotations are used for quantitative evaluation.

## Quick Start

Run registration on a single image pair:

```bash
python scripts/run_pair.py \
    --thermal data/UAV-TIRVis/thermal/example.png \
    --visible data/UAV-TIRVis/visible/example.png \
    --config configs/uavtirvis.yaml \
    --output results/example/
```

Run registration on the UAV-TIRVis dataset:

```bash
python scripts/run_uavtirvis.py \
    --data_root data/UAV-TIRVis \
    --config configs/uavtirvis.yaml \
    --output results/uavtirvis/
```

Evaluate landmark registration errors:

```bash
python scripts/evaluate_uavtirvis.py \
    --data_root data/UAV-TIRVis \
    --result_root results/uavtirvis/ \
    --output results/uavtirvis/evaluation.csv
```

## Evaluation Protocol

For each image pair, the output match set is transformed to the original image coordinate system. A unified RANSAC estimator is then used to estimate the final evaluation transform.

The following metrics are reported:

* `SR20`, `SR30`, and `SR50`: registration success rates under 20-, 30-, and 50-pixel landmark median error thresholds.
* `MeanPenalty_Med`: failure-penalized mean landmark median error.
* `MedErrSucc_Med`: median landmark median error over successful samples.
* `MeanLCM20`: average number of landmarks aligned within 20 pixels.
* `MeanLPCK20`: average ratio of landmarks aligned within 20 pixels.
* `MeanInliers`: average number of inliers obtained by the unified RANSAC backend.

If a method fails to return a valid transform, the corresponding image pair is treated as a registration failure.

## Reproducibility

The implementation fixes the random seed by default. Minor numerical differences may still occur across different GPU hardware, CUDA versions, and driver versions.

For fair comparison, all methods should be evaluated using the same image pairs, landmark annotations, and final evaluation backend.

## Citation

If this code is useful for your research, please cite our paper:

```bibtex
@article{shi2026ametvir,
  title   = {Adaptive Multi-Evidence Matching for Thermal--Visible Image Registration},
  }
```

Please also cite the UAV-TIRVis dataset if you use it in your experiments.

## License

This project is released under the MIT License.

Please check the license of the UAV-TIRVis dataset before redistributing raw images or annotations.

```
```
