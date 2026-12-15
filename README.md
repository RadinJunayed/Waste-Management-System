# Plastic Waste Management System

Research project comparing three learning approaches with YOLO object-detection models.

## Experiments

| Method | Variants |
|---|---|
| BYOL | YOLOv10, YOLOv11, YOLOv12 |
| DINO-style SSL | YOLOv10, YOLOv11, YOLOv12 |
| PseudoStack | YOLOv10, YOLOv11, YOLOv12 |

The nine notebooks are intentionally not included. Upload them from your computer into the matching folders.

Suggested filenames:
- `notebooks/BYOL/BYOL_YOLOv10.ipynb`
- `notebooks/BYOL/BYOL_YOLOv11.ipynb`
- `notebooks/BYOL/BYOL_YOLOv12.ipynb`
- `notebooks/DINO/DINO_YOLOv10.ipynb`
- `notebooks/DINO/DINO_YOLOv11.ipynb`
- `notebooks/DINO/DINO_YOLOv12.ipynb`
- `notebooks/PseudoStack/PseudoStack_YOLOv10.ipynb`
- `notebooks/PseudoStack/PseudoStack_YOLOv11.ipynb`
- `notebooks/PseudoStack/PseudoStack_YOLOv12.ipynb`

## Dataset

The intended common dataset is UGV-NBWASTE:
- [Mendeley Data](https://data.mendeley.com/datasets/fv28xxn4f3/3)
- [Data in Brief article](https://doi.org/10.1016/j.dib.2025.111559)
- [ScienceDirect article](https://www.sciencedirect.com/science/article/pii/S2352340925002914)
- [Roboflow project](https://universe.roboflow.com/ugv-nbwaste/ugv-nbwaste)

Dataset files are not included. Download the dataset from its source and comply with its current license and attribution requirements.

## Structure

```text
Plastic-Waste-Management-System/
├── notebooks/
│   ├── BYOL/
│   ├── DINO/
│   └── PseudoStack/
├── README.md
├── RESEARCH_NOTES.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Setup

The notebooks were developed for a GPU-enabled notebook environment. Review each notebook's installation cells and adjust package versions to match its runtime.

Store your Roboflow key in an environment variable named `ROBOFLOW_API_KEY`. Never commit API keys or other credentials.

Read [RESEARCH_NOTES.md](RESEARCH_NOTES.md) before comparing experiment results. Confirm that dataset version, annotations, splits, and evaluation settings are consistent.
