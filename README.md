# Metadata-Based Digital Forensic File Threat Detection — RF vs. 1D-CNN

Reproducibility package for:

> Y. K. U. Budihardjo, E. P. Ghani, A. F. Rochim, and K. T. Martono,
> "Comparative Analysis of Random Forest and 1D CNN for Metadata-Based
> Digital Forensic File Threat Detection," *[Journal name, year — update on publication]*.

This repository contains the dataset-generation templates, feature-extraction
code, and the Random Forest / 1D-CNN training and evaluation pipeline used in
the paper. It is released to support reproducibility, in response to reviewer
requests for the controlled-metadata generation design (Sec. III-A/B).

## Contents

```
.
├── notebooks/
│   └── file_threat_detection_rf_1dcnn.ipynb   # End-to-end pipeline
├── supplementary/
│   └── metadata_generation_templates.csv      # All 108 controlled templates
├── requirements.txt
└── LICENSE
```

### `notebooks/file_threat_detection_rf_1dcnn.ipynb`

Single notebook covering the full pipeline, in order:

1. Download of the public TensorFlow flower-photos dataset (3,670 source images).
2. Source-grouped train/validation/test split (70/15/15), performed **before**
   metadata generation, to prevent paired-image and template leakage.
3. Controlled benign/suspicious metadata generation from the template pools
   in `supplementary/metadata_generation_templates.csv`, using
   [ExifTool](https://exiftool.org/) to write and export metadata.
4. Feature engineering (18 statistical/structural features for Random Forest;
   character-level tokenization for the 1D-CNN).
5. Random Forest and 1D-CNN training with the exact hyperparameters reported
   in the paper (set heuristically, not via automated search — see paper
   Sec. III-C for discussion).
6. Evaluation: Accuracy, Balanced Accuracy, Precision, Recall, Specificity,
   F1-score, MCC, ROC-AUC, PR-AUC, Log Loss, Brier Score, FPR/FNR, plus a
   stratified breakdown by difficulty tier and challenge type, and a 5-seed
   Random Forest stability check.

Developed and tested on Google Colab. To run elsewhere, replace the
`google.colab.drive` mount cell with a local path, and install ExifTool via
your system package manager (`apt-get install libimage-exiftool-perl` on
Debian/Ubuntu, `brew install exiftool` on macOS).

### `supplementary/metadata_generation_templates.csv`

All 108 controlled metadata templates used to generate the dataset, one row
per template, with columns:

| Column | Description |
|---|---|
| `class_name` | `benign` or `suspicious` |
| `split` | `train`, `validation`, or `test` (templates are disjoint across splits) |
| `scenario` | Template identifier |
| `difficulty` | `easy`, `medium`, `hard`, `ambiguous`, `subtle`, `obfuscated`, or `variation` |
| `challenge_type` | e.g. `normal`, `hard_negative`, `direct_payload`, `context_blended` |
| `text_template` | The metadata text template (`{token}`/`{encoded}` are filled at generation time) |

This is the exact template pool referenced in Table [X] of the paper and
underlies both the "easy" examples in Table II and the harder tiers used in
the stratified difficulty analysis.

## Data availability

The generated corpus itself (7,340 image files with embedded metadata) is
**not** redistributed in this repository due to file size. It can be
regenerated deterministically by running the notebook end-to-end against the
publicly available
[TensorFlow flower-photos dataset](https://storage.googleapis.com/download.tensorflow.org/example_images/flower_photos.tgz)
using the templates above and the fixed random seed defined in the notebook.
No naturally occurring malicious files, real personal data, or executable
payloads are included or generated anywhere in this pipeline — all
"suspicious" content is inert, non-executed text.

## Setup

```bash
pip install -r requirements.txt
# ExifTool (system dependency, not pip-installable)
sudo apt-get install libimage-exiftool-perl   # Debian/Ubuntu
```

## License

Code and templates are released under the MIT License (see `LICENSE`). If you
use this repository, please cite the paper above.

## Contact

Yosua Kevan Unggul Budihardjo — yosuakevan@students.undip.ac.id
Dept. of Computer Engineering, Universitas Diponegoro
