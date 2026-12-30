# Malaria Parasite Segmentation

**First-year undergraduate research internship | May to July 2023**

My first research internship explored whether classical image processing could help isolate and count candidate *Plasmodium* parasite regions in pre-segmented red blood cell images. The work focused on the structures inside individual cell crops, not RBC detection across entire blood smear slides.

The original 2023 experiments were reorganised in December 2026 for my research portfolio.

## Dataset

My research guide supplied seven cell images for the original experiments. I subsequently identified the source as the [Cell Images for Detecting Malaria dataset](https://www.kaggle.com/datasets/iarunava/cell-images-for-detecting-malaria), which contains pre-segmented cell crops from thin blood smears. The internship used only the seven supplied images, not the complete dataset.

Images and original research outputs are not included in this repository.

## Notebooks

| Notebook | Experiments |
| --- | --- |
| [01_image_filters.ipynb](01_image_filters.ipynb) | Gaussian, median, bilateral and non-local means filtering; unsharp masking |
| [02_image_enhancement.ipynb](02_image_enhancement.ipynb) | Combined enhancement using Gaussian smoothing, Sobel edges and bilateral filtering; image similarity metrics |
| [03_parasite_segmentation.ipynb](03_parasite_segmentation.ipynb) | Thresholding, morphology, K-means clustering, marker-based watershed and candidate region counting |

## Running the notebooks

```bash
python -m pip install -r requirements.txt
jupyter notebook
```

Run Jupyter from the repository root. Put an authorised image in the local `data/` directory and set `image_path` in each notebook. The segmentation notebook also contains a loop for processing multiple cell images.

## Limitations

The original watershed experiment used a pixel-area heuristic to count candidate regions. These candidates are not necessarily parasites. The small sample size and absence of parasite-level ground truth prevent conclusions about counting accuracy, sensitivity or diagnostic performance.

MSE, NRMSE, PSNR and SSIM compare the enhanced image to its input; they do not measure parasite segmentation accuracy. The notebooks were reorganised after the internship, with path handling, visualisation, metric calculation and candidate-label filtering corrected while preserving the original classical approaches and parameter settings.
