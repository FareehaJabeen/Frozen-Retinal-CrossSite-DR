# Frozen Retinal Representations Under Cross-Site Shift

Code for the paper

> F. Jabeen, A. Mirza, F. Akram, S. Jabeen and W. S. Qureshi, "Frozen Retinal Representations Under Cross-Site Shift: Diagnosing the Generalization Gap and the Role of the Probe," submitted to *IEEE Access*.

The study keeps pretrained encoders frozen and measures how well their features carry diabetic retinopathy (DR) grading to a dataset that was not used in training. Five public DR datasets (APTOS 2019, EyeQ, DDR, IDRiD, Messidor-2) are held out in turn, and DeepDRiD is kept as a sealed sixth dataset.

## Notebooks

All notebooks were run on Kaggle (Python 3, one Tesla T4 GPU where a GPU is needed). Run them in this order:

| Notebook | What it does | Main output |
|---|---|---|
| `01_prepare_DR5.ipynb` | Reads the five datasets, resizes every image so the longer side is 512 px (JPEG quality 95), and fixes the train/test splits | `DR5/` images and `DR5/all_manifest.csv` |
| `02_extract_embeddings.ipynb` | Extracts frozen features from RETFound, DINOv2, EfficientNet-B3, MAE-ImageNet and RETFound-DINOv2 (all readouts) and flags test images identical to a training image | `emb/` (`.npy` features, `index_<dataset>.csv`, `dup_flags.csv`) |
| `03_analysis.ipynb` | Duplicate audit, in-domain and leave-one-dataset-out probes, bootstrap intervals, readout and 2x2 (data x objective) comparisons, PCA grid, five probe classifiers, site-explained variance and effective rank, class-matched CKA, cluster-transfer NMI, regression, and pooling of source datasets | `paper_outputs.zip` (tables as CSV/LaTeX, figures) |
| `04_external_deepdrid.ipynb` | Extracts DeepDRiD features with the same encoders and tests probes trained on the five development datasets once on DeepDRiD (default, 256 PCs, and 256 PCs with C = 0.001), with patient-level bootstrap | `dd_external/` tables and figure |
| `05_finetuning.ipynb` | End-to-end fine-tuning of DINOv2, RETFound and RETFound-DINOv2 with APTOS or DDR held out, compared with frozen probes on the same images | `ft_outputs/results.csv` |

`03_analysis.ipynb` saves its intermediate results in `paper_cache.zip`. If a run stops at the time budget, attach that file as an input and run the notebook again; finished parts are not recomputed.

## Data

The datasets are not redistributed here. Download them from their original sources:

- APTOS 2019 Blindness Detection (Kaggle); the labelled images are used with the public 2,930 / 366 / 366 partition (`mariaherrerot/aptos2019` on Kaggle)
- EyeQ labels (Fu et al., MICCAI 2019) with the EyePACS images of the Kaggle *Diabetic Retinopathy Detection* competition
- DDR (Li et al., 2019), 12,522 gradable images
- IDRiD disease grading set (Porwal et al., 2018), official 413 / 103 split
- Messidor-2 with the adjudicated grades of Krause et al. (2018), 1,744 gradable images
- DeepDRiD regular fundus images (Liu et al., 2022): <https://github.com/deepdrdoc/DeepDRiD>

The train/test splits used in the paper are rebuilt exactly by `01_prepare_DR5.ipynb` (fixed partitions and seed 42). The list of test images removed as duplicates (`dup_flags.csv`) is produced by `02_extract_embeddings.ipynb`.

## Pretrained weights

- RETFound (MAE, colour fundus): `YukunZhou/RETFound_mae_natureCFP` on Hugging Face (access must be requested)
- RETFound-DINOv2: `YukunZhou/RETFound_dinov2_meh` on Hugging Face
- DINOv2 ViT-B/14: `facebook/dinov2-base`
- EfficientNet-B3 and MAE ViT-L/16 (ImageNet): `timm` (`efficientnet_b3`, `vit_large_patch16_224.mae`)

Set a Kaggle secret or environment variable `HF_TOKEN` for the Hugging Face downloads.

## Requirements

See `requirements.txt`. The notebooks were run on the standard Kaggle Python image.

## Citation

If you use this code, please cite the paper (citation details will be added after publication).

## License

MIT License (see `LICENSE`).
