# [UMH](https://arxiv.org/abs/2511.03260)

Official repository for UMH: Enhancing Medical Image Segmentation via Heat Conduction Equation.

## Installation 
Requirements: `Ubuntu 22.04`, `CUDA 12.8`

1. Create a virtual environment: `conda create -n UMH python=3.11 -y` and `conda activate UMH `
2. Install [Pytorch](https://pytorch.org/get-started/previous-versions/#linux-and-windows-4) 2.4.1: `pip install torch==2.4.1 torchvision==0.19 --index-url https://download.pytorch.org/whl/cu128`
3. Install [Mamba](https://github.com/state-spaces/mamba): `pip install causal-conv1d>=1.2.0` and `pip install mamba-ssm --no-cache-dir`
4. Download code: `git clone https://github.com/Rows21/UMH`
5. `cd UMH/umamba` and run `pip install -e .`


sanity test: Enter python command-line interface and run

```bash
import torch
import mamba_ssm
```
![network](https://github.com/Rows21/UMH/blob/main/assets/overview_uh.png)



## Model Training
UMH is built on [nnU-Net](https://github.com/MIC-DKFZ/nnUNet).
please follow this [guideline](https://github.com/MIC-DKFZ/nnUNet/blob/master/documentation/dataset_format.md) to prepare your own dataset. 
The dataset used in the paper is [here](https://drive.google.com/drive/folders/1DmyIye4Gc9wwaA7MVKFVi-bWD2qQb-qN?usp=sharing). 

### Preprocessing
```bash
nnUNetv2_plan_and_preprocess -d DATASET_ID --verify_dataset_integrity
```

### Train 2D models

- Train 2D `U-Mamba_Bot` model

```bash
nnUNetv2_train DATASET_ID 2d all -tr nnUNetTrainerUMH
```

### Train 3D models

- Train 3D `U-Mamba_Bot` model

```bash
nnUNetv2_train DATASET_ID 3d_fullres all -tr nnUNetTrainerUMH
```


## Inference

- Predict testing cases with `U-Mamba_Bot` model

```bash
nnUNetv2_predict -i INPUT_FOLDER -o OUTPUT_FOLDER -d DATASET_ID -c CONFIGURATION -f all -tr nnUNetTrainerUMH --disable_tta
```
``

> `CONFIGURATION` can be `2d` and `3d_fullres` for 2D and 3D models, respectively.

## Paper

```
@article{wu2025enhancing,
  title={Enhancing Medical Image Segmentation via Heat Conduction Equation},
  author={Wu, Rong and Yu, Yim-Sang},
  journal={arXiv preprint arXiv:2511.03260},
  year={2025}
}
```


## Acknowledgements

We acknowledge all the authors of the employed public datasets, allowing the community to use these valuable resources for research purposes. We also thank the authors of [nnU-Net](https://github.com/MIC-DKFZ/nnUNet) and [U-Mamba](https://github.com/bowang-lab/U-Mamba) for making their valuable code publicly available.

