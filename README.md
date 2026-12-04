# SafeDrive

**SafeDrive: Improving Adverse-Weather Robustness in Autonomous Driving via Geometry-Aware Diffusion Augmentation**  
Syeda Fiza Rubab, Arslan Abdul Ghaffar, Ingyu Lee, and Gyu Sang Choi  
**CVPR Workshop on Autonomous Driving 2026**

[Read the paper](https://openaccess.thecvf.com/content/CVPR2026W/WAD/html/Rubab_SafeDrive_Improving_Adverse-Weather_Robustness_in_Autonomous_Driving_via_Geometry-Aware_Diffusion_CVPRW_2026_paper.html)

## Overview

SafeDrive investigates geometry-aware diffusion augmentation for visual perception under adverse weather. This repository contains a Jupyter Notebook workflow for generating and evaluating driving scenes, organized around Cityscapes and ACDC-style data.

The workflow covers preprocessing, depth/canny conditioning, synthetic fog/rain/night generation, baseline and augmented-model evaluation, and visual reporting.

## Repository status

The public repository includes [safedrive_diffusion.ipynb](safedrive_diffusion.ipynb), with saved outputs removed. Datasets, trained checkpoints, and generated experiment outputs are not included.

**Reproducibility status:** the repository does not include saved experiment outputs or a verified reproduction record. Dependencies are unpinned, and the notebook contains CUDA-specific cells. Configure the environment and data paths before running it; the opening commands below do not establish reproduction of the paper's results.

## Workflow

```mermaid
flowchart LR
    A[Cityscapes / ACDC datasets] --> B[Preprocessing]
    B --> C[RGB + segmentation + disparity/depth manifests]
    C --> D[ControlNet depth/canny conditioning]
    D --> E[Synthetic fog / rain / night generation]
    E --> F[Realism and domain-shift metrics]
    F --> G[Baseline and augmented-model training]
    G --> H[In-domain and adverse-weather evaluation]
    H --> I[Tables and visual comparisons]
```

## Public repository contents

```text
.
├── .gitattributes
├── .gitignore
├── README.md
├── github_upload_commands.txt
├── requirements.txt
└── safedrive_diffusion.ipynb
```

`github_upload_commands.txt` contains repository upload notes; it is not needed to run the notebook.

## Setup and opening the notebook

The notebook metadata records **Python 3.10.19** with a Python 3 kernel. The dependency file includes Jupyter and ipykernel. Create a virtual environment from the repository root:

```bash
python -m venv .venv
```

Activate it using the command for your shell:

```bash
# macOS / Linux
source .venv/bin/activate
```

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

Install the listed dependencies, then open the notebook:

```bash
python -m pip install -r requirements.txt
python -m notebook safedrive_diffusion.ipynb
```

Open the notebook from the repository root: its data and output paths are resolved relative to the working directory. Review the configuration and model access requirements before running cells. Several generation and training cells explicitly select CUDA or use CUDA autocasting, so CPU execution requires adaptations. The repository does not specify a tested dependency lockfile or minimum GPU memory.

## Data and models

Obtain the datasets separately under their respective access and usage terms. The documented data layout is:

```text
data/
├── cityscapes/
│   ├── leftImg8bit/
│   ├── gtFine/
│   └── disparity/
└── acdc/
```

The workflow refers to the Cityscapes archives `leftImg8bit_trainvaltest.zip`, `gtFine_trainvaltest.zip`, and `disparity_trainvaltest.zip`. Check and update the notebook's actual paths for your environment.

The documented model dependencies include:

- `runwayml/stable-diffusion-v1-5`
- `lllyasviel/sd-controlnet-depth`
- `lllyasviel/sd-controlnet-canny`

Model availability, authentication, and license requirements depend on the provider. Keep credentials out of notebooks and committed files.

Generated data, results, and checkpoints are expected under directories such as `results/`, `outputs/`, and `checkpoints/`; these are excluded from normal Git tracking by the repository's ignore rules.

## Evaluation scope

The workflow covers Cityscapes in-domain evaluation and ACDC fog/rain/night evaluation, together with image comparison and domain-shift analysis. See the published paper for the experimental protocol and reported findings. No reproduced metrics are claimed for this public notebook release.

## Citation

```bibtex
@inproceedings{rubab2026safedrive,
  title = {SafeDrive: Improving Adverse-Weather Robustness in Autonomous Driving via Geometry-Aware Diffusion Augmentation},
  author = {Syeda Fiza Rubab and Arslan Abdul Ghaffar and Ingyu Lee and Gyu Sang Choi},
  booktitle = {CVPR Workshop on Autonomous Driving},
  year = {2026},
  url = {https://openaccess.thecvf.com/content/CVPR2026W/WAD/html/Rubab_SafeDrive_Improving_Adverse-Weather_Robustness_in_Autonomous_Driving_via_Geometry-Aware_Diffusion_CVPRW_2026_paper.html}
}
```

## License

A repository license has not been specified. Datasets, pretrained models, and the published paper remain subject to their respective terms.
