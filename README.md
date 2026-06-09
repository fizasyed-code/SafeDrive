# SafeDrive Diffusion

SafeDrive Diffusion is a Jupyter Notebook workflow for generating and evaluating adverse-weather driving scenes using geometry-aware diffusion augmentation. The notebook is organized around Cityscapes and ACDC-style autonomous-driving data and includes preprocessing, diffusion-based weather synthesis, evaluation, baseline training, and comparative robustness analysis.

> Original notebook outputs were removed so the notebook can be uploaded to GitHub safely.

## Project workflow

```mermaid
flowchart LR
    A[Cityscapes / ACDC datasets] --> B[Preprocessing]
    B --> C[RGB + segmentation + disparity/depth manifests]
    C --> D[ControlNet depth/canny conditioning]
    D --> E[Synthetic fog / rain / night generation]
    E --> F[Realism and domain-shift metrics]
    F --> G[Baseline and WeatherAug training]
    G --> H[In-domain and OOD evaluation]
    H --> I[Tables, panels, and journal-ready visuals]
```

## Repository contents

```text
.
├── safedrive_diffusion.ipynb   # cleaned notebook without heavy outputs
├── requirements.txt            # Python dependencies
├── .gitignore                  # excludes datasets, checkpoints, outputs, and caches
└── README.md                   # project description and usage guide
```

## Main notebook phases

1. **Preprocessing**
   - Builds Cityscapes RGB / segmentation / disparity triplets.
   - Creates resized cached data for faster training and inference.
   - Generates ACDC file lists for later evaluation.

2. **Weather synthesis**
   - Uses Stable Diffusion 1.5 with ControlNet depth/canny conditioning.
   - Generates synthetic fog, rain, and night driving images.

3. **Realism and domain-shift evaluation**
   - Computes metrics such as FID, LPIPS, SSIM, and t-SNE visualizations.
   - Produces paper-ready comparison panels.

4. **Training and evaluation**
   - Includes baseline and WeatherAug training/evaluation flows.
   - Evaluates in-domain Cityscapes and out-of-domain ACDC fog/rain/night conditions.

5. **Explainability and reporting**
   - Produces visual panels, tables, and journal-style evaluation outputs.

## Installation

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate      # macOS/Linux
# .venv\Scripts\activate       # Windows PowerShell
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter notebook safedrive_diffusion.ipynb
```

## Dataset preparation

This repository does **not** include large datasets. Download datasets separately and place them under:

```text
data/
├── cityscapes/
│   ├── leftImg8bit/
│   ├── gtFine/
│   └── disparity/
└── acdc/
```

Expected Cityscapes archive examples used by the notebook include:

```text
leftImg8bit_trainvaltest.zip
gtFine_trainvaltest.zip
disparity_trainvaltest.zip
```

Generated files will be written mainly to:

```text
results/
outputs/
checkpoints/
```

These folders are ignored by Git because they can become very large.

## Model notes

The notebook uses Hugging Face Diffusers models such as:

- `runwayml/stable-diffusion-v1-5`
- `lllyasviel/sd-controlnet-depth`
- `lllyasviel/sd-controlnet-canny`

Some models may require accepting a license or logging in with a Hugging Face token.

## Recommended GitHub upload steps

```bash
git init
git add README.md requirements.txt .gitignore safedrive_diffusion.ipynb
git commit -m "Add SafeDrive diffusion notebook"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

Replace `YOUR_USERNAME` and `YOUR_REPOSITORY` with your GitHub account and repository name.

## Important GitHub size warning

Do not upload the original notebook with saved outputs. The original file is large because it contains embedded notebook outputs. Use the cleaned notebook in this repository instead.

For very large files such as trained checkpoints or sample datasets, use external storage, GitHub Releases, or Git LFS instead of normal Git tracking.

## Suggested citation

If this repository is related to a paper, add your BibTeX citation here after publication.

```bibtex
@misc{safedrive_diffusion,
  title  = {SafeDrive Diffusion: Geometry-Aware Diffusion Augmentation for Adverse-Weather Driving},
  author = {Your Name and Coauthors},
  year   = {2026},
  note   = {GitHub repository}
}
```
