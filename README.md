# MPID: Merged Public Insulator Dataset for UAV-Based Power Line Inspection

**An open-source multi-type insulator dataset containing 4,807 real-world UAV images and 7,850 annotated instances of glass, porcelain, and composite insulators for power line inspection, object detection, and computer vision research.**

<p align="center">
  <a href="https://zenodo.org/records/14604384">
    <img src="https://zenodo.org/badge/DOI/10.5281/zenodo.14604384.svg" alt="DOI">
  </a>
  <img src="https://img.shields.io/badge/Images-4%2C807-blue" alt="Images">
  <img src="https://img.shields.io/badge/Annotations-7%2C850-green" alt="Annotations">
  <img src="https://img.shields.io/badge/Classes-3-orange" alt="Classes">
  <img src="https://img.shields.io/badge/Format-YOLOv7-red" alt="Format">
  <img src="https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey" alt="License">
</p>

---

## 1. Introduction

MPID stands for **Merged Public Insulator Dataset**. It is an open-source dataset of real-world multi-type insulators collected from UAV-based inspections of high-voltage power transmission lines.

The objective of MPID is to address the lack of diverse public datasets that adequately represent real-world power line inspection scenarios.

MPID combines images from multiple publicly available datasets, covering different:

- Insulator types and conditions.
- Geographical regions and acquisition environments.
- Weather conditions, seasons, and lighting.
- Camera viewpoints, angles, and shooting distances.

The dataset includes three major insulator categories: **glass, porcelain, and composite insulators**. It contains both normal and anomalous insulators, depending on the original image sources.

### Dataset Samples

<p align="center">
  <img src="https://user-images.githubusercontent.com/82882383/208925684-d332c0db-d1b1-4e36-af5b-6e6e7bb2a3b9.png" alt="MPID dataset samples" width="85%">
</p>

## 2. Dataset Statistics

MPID contains **4,807 images and 7,850 annotated insulator instances**.

| Insulator Type | Images | Annotated Instances |
|---|---:|---:|
| Glass | 1,612 | 3,773 |
| Porcelain | 2,549 | 3,172 |
| Composite | 646 | 905 |
| **Total** | **4,807** | **7,850** |

## 3. Original Datasets and References

MPID was constructed by merging several publicly available datasets and image collections related to insulator detection and power line inspection.

The main sources include:

| Original Dataset / Source | Description | Link |
|---|---|---|
| **CPLID** | Chinese power line insulator dataset | [GitHub](https://github.com/InsulatorData/InsulatorDataSet) |
| **IDID** | Insulator Defect Image Dataset | [Dataset Ninja](https://datasetninja.com/insulator-defect-detection) · [IEEE DataPort](https://ieee-dataport.org/competitions/insulator-defect-detection) |
| **STN-PLAD** | Power line asset detection in high-resolution UAV images | [IEEE Xplore](https://doi.org/10.1109/SIBGRAPI54419.2021.00037) |
| **Pylon Components Dataset** | Power transmission infrastructure components | [Zenodo](https://zenodo.org/records/4573988) |
| **SUT110k Polygon** | Insulator image collection | [Roboflow](https://universe.roboflow.com/qlkt-tvvnb/su110kv_polygon/dataset/1) |
| **Dataset Insulators Neering** | Insulator image collection | [Roboflow](https://universe.roboflow.com/pierouc-gmail-com/dataset-insulators-neering/dataset/1) |
| **Insulator-2** | Insulator image collection | [Roboflow](https://universe.roboflow.com/akhilnits-gmail-com/insulator-2/dataset/4) |
| **Insulator-full** | Insulator image collection | [Roboflow](https://universe.roboflow.com/wx-rycls/aza-6fucl) |

*These links refer to original public resources used during dataset construction. Dataset Ninja is a discovery and documentation reference for IDID, not its original hosting institution.*

## 4. Dataset Construction and Annotation

After collecting the images, we performed the following steps:

1. **Image filtering:** Removal of irrelevant images and unsuitable samples.
2. **Insulator annotation:** Labeling of previously unlabeled images using pretrained object detection models (semi-automatic annotation).
3. **Manual verification:** Correction of bounding boxes to improve annotation accuracy and consistency.
4. **Class verification:** Checking that each insulator is assigned to the appropriate category.
5. **Dataset export:** Exporting the final annotations in YOLO format using Roboflow.

The resulting dataset provides a unified collection of real-world multi-type insulator images for UAV-based power line inspection.

## 5. Download and Organization

The complete dataset is available through the following links:

- **[Google Drive – Download MPID](https://drive.google.com/drive/folders/1HfByI7MaTWUkrbozej27tye3aAKKJQMy?usp=sharing)**
- **[Zenodo – MPID Dataset](https://doi.org/10.5281/zenodo.14604384)**

The dataset is organized into three folders, one for each insulator type:

```text
MPID/
├── glass/
│   ├── images/
│   └── labels/
├── porcelain/
│   ├── images/
│   └── labels/
└── composite/
    ├── images/
    └── labels/
```

Each folder contains the corresponding images and annotations in YOLO format.

**Annotation format: YOLOv7**

## 6. Research Applications

MPID can be used for research on:

- Multi-class insulator detection.
- UAV-based power line inspection.
- Glass, porcelain, and composite insulator recognition.
- Object detection and multi-scale feature learning.
- Cross-dataset evaluation and domain generalization.
- Intelligent electrical infrastructure monitoring.

## 7. Related Research Projects

Explore other open-source projects related to UAV-based power line inspection:

- [MPID](https://github.com/phd-benel/MPID) – Merged multi-type insulator dataset.
- [IDID_Weather](https://github.com/phd-benel/weather_powerline_insulator) – Insulator detection under adverse weather conditions.
- [PowerLine-MTYOLO](https://github.com/phd-benel/PowerLine-MTYOLO) – Multitask YOLO for cable segmentation and broken strand detection.
- [VPMBGI](https://github.com/phd-benel/VPMBGI) – Vietnamese public merged dataset of broken glass insulators.

## 8. Citation

If you use MPID in your research, please cite the:

```bibtex
@article{aitelhaj2025apfyolov8,
  author    = {Aitelhaj, Rita and Benelmostafa, Badr-Eddine and Medromi, Hicham},
  title     = {{APF-YOLOV8}: Enhancing Multiscale Detection and Intra-Class Variance Handling for {UAV}-Based Insulator Power Line Inspections},
  journal   = {F1000Research},
  year      = {2025},
  volume    = {14},
  pages     = {141},
  doi       = {10.12688/f1000research.160650.2},
  note      = {Version 2; peer review: 2 approved}
}
```

Please also acknowledge the original dataset sources and their authors when applicable.

## 9. License

The MPID dataset is distributed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.

[View CC BY 4.0 License](https://creativecommons.org/licenses/by/4.0/).

Please respect the original licensing and attribution requirements of the integrated datasets.

---

## MPID 数据集简介（中文）

**MPID（Merged Public Insulator Dataset，融合式公开绝缘子数据集）** 是一个面向无人机输电线路巡检的开放式计算机视觉数据集。

该数据集包含 **4,807 张图像和 7,850 个标注实例**，涵盖三种主要绝缘子类型：

- 玻璃绝缘子（Glass Insulators）
- 陶瓷绝缘子（Porcelain Insulators）
- 复合绝缘子（Composite Insulators）

MPID 整合了多个公开绝缘子数据集，覆盖不同的拍摄角度、距离、天气及光照条件，可用于绝缘子检测、目标检测、深度学习和智能电力巡检研究。

**数据集下载：**
- [GitHub Repository](https://github.com/phd-benel/MPID)
- [Zenodo Dataset](https://doi.org/10.5281/zenodo.14604384)

欢迎全球研究人员使用 MPID 开展相关研究，并在学术论文中引用该数据集。

---

## Contact

For questions, suggestions, or research collaborations, please open an issue in this repository.

**GitHub:** https://github.com/phd-benel/MPID

**Dataset DOI:** https://doi.org/10.5281/zenodo.14604384
