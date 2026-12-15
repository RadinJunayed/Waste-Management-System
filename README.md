# Plastic Waste Management System
### Self-Supervised Learning and Semi-Supervised Learning (Pseudo-Labeling) for Non-Biodegradable Waste Detection

## Project Overview

Plastic and other non-biodegradable waste pose significant environmental challenges, particularly when waste accumulates in landfills, waterways, and public spaces. Automated waste detection can support more efficient waste monitoring, identification, and management.

This project investigates deep learning-based object detection for identifying different categories of non-biodegradable waste. It explores three learning approaches — **Bootstrap Your Own Latent (BYOL), DINO- Self-Distillation with NO labels, and Pseudo-Labeling** — combined with three YOLO detector architectures: **YOLOv10, YOLOv11, and YOLOv12**.

The project consists of nine experimental pipelines designed to investigate how different feature-learning and label-utilization strategies affect waste detection performance.

Rather than relying exclusively on conventional supervised training, the experiments explore ways to learn useful visual representations from images and make better use of limited labeled data.

## Project Objectives

- Develop an object detection pipeline for identifying non-biodegradable waste.
- Investigate self-supervised feature learning using BYOL and DINO approaches.
- Explore teacher–student learning through pseudo-label generation.
- Compare YOLOv10, YOLOv11, and YOLOv12 within the three experimental approaches.
- Evaluate detection performance using standard object detection metrics.
- Investigate the potential of label-efficient learning for environmental monitoring applications.

## Dataset

### UGV-NBWASTE: An Oriented Non-Biodegradable Waste Dataset in Bangladesh

This project is based on the **UGV-NBWASTE** dataset, introduced in the research article *“UGV-NBWASTE: An oriented dataset for non-biodegradable waste in Bangladesh”*, published in *Data in Brief* (2025).

The dataset was collected in the Barisal district of Bangladesh. Images were captured using smartphones in different indoor and outdoor environments, including waste found on the ground, floating in water, and partially buried in mud.

The dataset contains **3,600 original images** across eight non-biodegradable waste categories, with 450 original images per category.

### Dataset Classes

| Class | Waste Category |
|---|---|
| 1 | Plastic Bottle |
| 2 | Hard Plastic |
| 3 | Mask |
| 4 | Medicine Packet |
| 5 | Packet |
| 6 | Polythene |
| 7 | Cocksheet (Styrofoam) |
| 8 | Plastic Sandal |

## Methodology

The project investigates three approaches to learning visual representations and training object detectors.

### 1. BYOL – Bootstrap Your Own Latent

BYOL is a self-supervised learning method that learns visual representations without requiring manually assigned class labels during its pretraining stage.

The implementation uses two networks:

- **Online Network:** Learns representations from augmented image views.
- **Target Network:** Provides target representations through an exponentially moving average (EMA) of the online network.

Two different augmented views of an image are processed through the networks. Projection and prediction heads are used to align the learned representations.

For this project, the YOLO backbone and feature maps are used as the visual encoder rather than introducing a separate image-classification backbone.

After self-supervised pretraining, the learned backbone weights are transferred into the corresponding YOLO detector for object detection fine-tuning.

**BYOL experiments:**

- BYOL + YOLOv10
- BYOL + YOLOv11
- BYOL + YOLOv12

### 2. DINO- self-DIstillation with NO labels

DINO uses a teacher–student self-distillation framework to learn meaningful visual representations from unlabeled images.

The implementation adapts this learning approach to YOLO backbones.

A multi-crop strategy generates different views of each image:

- Two global views at 224 × 224 resolution.
- Eight local views at 96 × 96 resolution.

The student network learns to match the teacher's output representations across different image views. The teacher is updated using an EMA mechanism, while the DINO loss incorporates temperature scheduling and centering.

A projection head maps the extracted backbone features into a representation space for self-distillation.

The pretrained YOLO backbone is subsequently transferred into the corresponding detection model for supervised fine-tuning.

**DINO experiments:**

- DINO + YOLOv10
- DINO + YOLOv11
- DINO + YOLOv12

### 3. PseudoStack – Teacher–Student Pseudo-Labeling

PseudoStack explores a teacher–student learning strategy to reduce dependence on manually labeled training images.

The training pipeline is divided into several stages:

**Stage 1 – Labeled and Unlabeled Data Preparation**

The training images are divided into two groups:

- 20% labeled training data.
- 80% unlabeled training data.

The validation and test sets are kept separate from this training-data partition.

**Stage 2 – Teacher Model Training**

A YOLO detector is trained using the labeled portion of the training dataset.

The teacher model learns to detect and classify the waste categories using the available ground-truth annotations.

**Stage 3 – Pseudo-Label Generation**

The trained teacher model predicts objects in the unlabeled training images.

Predictions with a confidence score of at least 0.70 are retained as pseudo-labels.

**Stage 4 – Combined Dataset Preparation**

The original labeled images and the pseudo-labeled images are combined to create an expanded training dataset.

**Stage 5 – Student Model Training**

A student YOLO detector is trained using the combined dataset, allowing it to learn from both manually labeled and automatically generated annotations.

**Stage 6 – Evaluation**

The teacher and student models are evaluated to examine the effect of pseudo-labeling on detection performance.

**PseudoStack experiments:**

- PseudoStack + YOLOv10
- PseudoStack + YOLOv11
- PseudoStack + YOLOv12

## Experimental Comparison

The project contains nine experimental configurations:

| Learning Approach | YOLOv10 | YOLOv11 | YOLOv12 |
|---|:---:|:---:|:---:|
| BYOL | ✓ | ✓ | ✓ |
| DINO-style SSL | ✓ | ✓ | ✓ |
| PseudoStack | ✓ | ✓ | ✓ |

This experimental structure provides a basis for investigating how different learning strategies interact with different YOLO architectures.

## Training Configuration

The following configurations are taken from the current notebooks. Individual experiments have some differences.

| Configuration | BYOL | DINO SSL | PseudoStack |
|---|---|---|---|
| SSL input resolution | 160 × 160 | 224 × 224 global / 96 × 96 local | Not applicable |
| SSL pretraining epochs | 75–100 | 75 | Not applicable |
| SSL batch size | 8 | 16 | Not applicable |
| Optimizer | AdamW | AdamW | YOLO training configuration |
| Learning rate | 0.001 | 0.0005 | YOLO default configuration |
| Weight decay | 0.0001 | 0.05 | YOLO default configuration |
| Detection image size | 640 × 640 | 640 × 640 | 640 × 640 |
| Detection training epochs | 75–100 | 75 | 75 |
| Detection batch size | 8 | 8 | 16 |
| Pseudo-label threshold | Not applicable | Not applicable | 0.70 |

The BYOL and DINO approaches use their respective self-supervised objectives before detector fine-tuning. PseudoStack uses teacher-generated annotations instead of a separate self-supervised pretraining stage.

## Evaluation Metrics

The models are evaluated using standard object detection metrics:

| Metric | Description |
|---|---|
| Precision | Proportion of predicted detections that are correct. |
| Recall | Proportion of ground-truth objects successfully detected. |
| mAP@0.50 | Mean Average Precision at an IoU threshold of 0.50. |
| mAP@0.50:0.95 | Mean Average Precision averaged across IoU thresholds from 0.50 to 0.95. |

## Experimental Results

The following tables report the evaluation metrics recorded in the experimental notebooks.

### 1. BYOL-Based Detection Results

| Model | Precision | Recall | mAP@0.50 | mAP@0.50:0.95 |
|---|---:|---:|---:|---:|
| BYOL + YOLOv10 | 0.7070 | 0.5984 | 0.6613 | 0.3730 |
| BYOL + YOLOv11 | 0.7380 | 0.6770 | 0.7514 | 0.4405 |
| BYOL + YOLOv12 | **0.7570** | 0.6230 | 0.7156 | 0.4181 |

**Observation:** BYOL + YOLOv11 achieved the highest mAP@0.50 and mAP@0.50:0.95 among the three BYOL experiments. BYOL + YOLOv12 achieved the highest precision.

### 2. DINO-Based Detection Results

| Model | Precision | Recall | mAP@0.50 | mAP@0.50:0.95 |
|---|---:|---:|---:|---:|
| DINO + YOLOv10 | 0.7330 | 0.6380 | 0.7169 | 0.4321 |
| DINO + YOLOv11 | 0.7380 | 0.6770 | **0.7514** | **0.4405** |
| DINO + YOLOv12 | **0.7570** | 0.6230 | 0.7156 | 0.4181 |

**Observation:** DINO + YOLOv11 recorded the highest mAP@0.50 and mAP@0.50:0.95 in the DINO experiments. DINO + YOLOv12 achieved the highest precision.

### 3. PseudoStack Teacher–Student Results

| YOLO Architecture | Model | Precision | Recall | mAP@0.50 | mAP@0.50:0.95 |
|---|---|---:|---:|---:|---:|
| YOLOv10 | Teacher | 0.7381 | **0.6419** | **0.7032** | 0.4046 |
| YOLOv10 | Student | **0.7663** | 0.5854 | 0.6672 | 0.3984 |
| YOLOv11 | Teacher | 0.7821 | 0.5982 | 0.6972 | 0.4362 |
| YOLOv11 | Student | **0.7836** | **0.6744** | **0.7380** | **0.4588** |
| YOLOv12 | Teacher | 0.7015 | **0.6186** | 0.6588 | 0.3712 |
| YOLOv12 | Student | **0.7581** | 0.5590 | **0.6670** | **0.4119** |

**Observation:**

- **YOLOv10:** The teacher achieved higher recall and mAP, while the student achieved higher precision.
- **YOLOv11:** The student outperformed the teacher across all four reported metrics.
- **YOLOv12:** The student improved precision and both mAP metrics, but recall decreased.

The strongest PseudoStack result was obtained by the YOLOv11 student, with an mAP@0.50 of **0.7380** and mAP@0.50:0.95 of **0.4588**.

**Important:** Evaluation visualizations and prediction samples are also included in the notebooks.

## License

The code and documentation in this repository are provided under the MIT License.
