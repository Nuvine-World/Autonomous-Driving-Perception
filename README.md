# Multi-Source Information Fusion for Autonomous Driving Perception: A Comprehensive Survey of Architectures, Algorithms, and Applications

> A comprehensive survey of multi-sensor fusion techniques for autonomous driving perception, covering sensor modalities, fusion architectures, deep learning methods, localization, robustness, cooperative perception, and safety frameworks.

## About This Repository

This repository accompanies the thesis paper **"Multi-Source Information Fusion for Autonomous Driving Perception: A Comprehensive Survey of Architectures, Algorithms, and Applications**. It organizes all cited references by thematic section to facilitate navigation of the literature.

![Multi-Source Information Fusion for Autonomous Driving Perception](figs/real_world_scenario_mimic_visio.jpg)

## Table of Contents

- [Section II – Sensor Modalities & Complementary Failure Profiles](#section-ii--sensor-modalities--complementary-failure-profiles)
- [Section III – Fusion Architecture: Integration Stage](#section-iii--fusion-architecture-integration-stage)
- [Section IV – Fusion Architecture: Computational Topology](#section-iv--fusion-architecture-computational-topology)
- [Section V – Fusion Architecture: Temporal Synchronization](#section-v--fusion-architecture-temporal-synchronization)
- [Section VI – Spatial Calibration](#section-vi--spatial-calibration)
- [Section VII – Classical Probabilistic Fusion Algorithms](#section-vii--classical-probabilistic-fusion-algorithms)
- [Section VIII – Deep Learning Fusion Algorithms](#section-viii--deep-learning-fusion-algorithms)
- [Section IX – Localization & Mapping](#section-ix--localization--mapping)
- [Section X – Behavioral Prediction](#section-x--behavioral-prediction)
- [Section XI – Robustness & Uncertainty Quantification](#section-xi--robustness--uncertainty-quantification)
- [Section XII – Sim-to-Real Transfer](#section-xii--sim-to-real-transfer)
- [Section XIII – Cooperative V2X Perception](#section-xiii--cooperative-v2x-perception)
- [Section XIV – Adverse-Condition Operation](#section-xiv--adverse-condition-operation)
- [Section XV – Benchmarking Infrastructure](#section-xv--benchmarking-infrastructure)
- [Section XVI – Safety, Explainability & Regulatory Frameworks](#section-xvi--safety-explainability--regulatory-frameworks)
- [Citation Statistics](#citation-statistics)

---

## Section II – Sensor Modalities & Complementary Failure Profiles

| # | Title | Authors | Year | Link |
|---|-------|---------|------|------|
| 1 | An overview of autonomous vehicles sensors and their vulnerability to weather conditions | Vargas, Jorge; Alsweiss, Suleiman; Toker, Onur; Razdan, Rahul; Santos, Joshua | 2021 | [Sensors](https://doi.org/10.3390/s21165397) |
| 2 | Sensor and sensor fusion technology in autonomous vehicles: A review | Yeong, De Jong; Velasco-Hernandez, Gustavo; Barry, John; Walsh, Joseph | 2021 | [Sensors](https://doi.org/10.3390/s21062140) |
| 3 | Sensor technologies for intelligent transportation systems | Guerrero-Ibáñez, J.; Zeadally, S.; Contreras-Castillo, J. | 2018 | [MDPI](https://www.mdpi.com/1424-8220/18/4/1212) |
| 4 | Perception technologies for autonomous transportation: A comparative analysis of LiDAR, radar, camera, and sonar | Soltanirad, M.; Baghersad, M. | 2025 | [rosa](https://rosap.ntl.bts.gov/view/dot/87734) |
| 6 | Radars for Autonomous Driving: A Review of Deep Learning Methods and Challenges | Srivastav, Arvind; Mandal, Soumyajit | 2023 | [IEEE Access](https://doi.org/10.1109/ACCESS.2023.3312382) |
| 7 | Radars for Autonomous Driving: A Review of Deep Learning Methods and Challenges (arXiv) | Srivastav, Arvind; Mandal, Soumyajit | 2023 | [arXiv](https://arxiv.org/abs/2306.09304) |
| 8 | Deep Learning for LiDAR Point Clouds in Autonomous Driving: A Review | Li, Ying; Ma, Lingfei; Zhong, Zilong; Liu, Fei; Chapman, Michael A.; Cao, Dongpu; Li, Jonathan | 2021 | [IEEE Trans. Neural Networks and Learning Systems](https://doi.org/10.1109/TNNLS.2020.3015992) |
| 9 | Deep Learning for LiDAR Point Cloud Classification in Remote Sensing | Diab, Ahmed; Kashef, Rasha; Shaker, Ahmed | 2022 | [Sensors](https://doi.org/10.3390/s22207868) |
| 10 | Coherent detection-based photonic radar for autonomous vehicles under diverse weather conditions | Chaudhary, Sushank et al. | 2021 | [PLoS ONE](https://doi.org/10.1371/journal.pone.0259438) |
| 11 | Photonic Sensor for Multiple Targets Detection under Adverse Weather Conditions in Autonomous Vehicles | Sharma, Abhishek et al. | 2022 | [Journal of Sensor and Actuator Networks](https://doi.org/10.3390/jsan11040060) |
| 12 | Theoretical Precision Limits of LiDAR in Turbulent Channels | Zhang, Tianzhu; Yan, Zhongji; Pang, Anning; Dang, Anhong | 2025 | [IEEE Photonics Technology Letters](https://doi.org/10.1109/LPT.2025.3596633) |
| 13 | Radar-Camera Fusion for Object Detection and Semantic Segmentation in Autonomous Driving: A Comprehensive Review | Yao, Shanliang et al. | 2024 | [IEEE Transactions on Intelligent Vehicles](https://doi.org/10.1109/TIV.2023.3307157) |
| 14 | Radar and Camera Fusion for Object Detection and Tracking: A Comprehensive Survey | Shi, Kun et al. | 2025 | [IEEE Communications Surveys and Tutorials](https://doi.org/10.1109/COMST.2025.3599596) |
| 15 | A survey of deep learning-based 3D object detection methods for autonomous driving across different sensor modalities | Valverde, Miguel, Alexandra Moutinho, and João-Vitor Zacchi | 2025 | [MDPI](https://www.mdpi.com/1424-8220/25/17/5264) |
| 16 | Multi-sensor information fusion for environmental perception in autonomous vehicles | Yan, B.; Liu, Q.; Wang, Y. | 2025 | [Journal of Intelligent and Connected Vehicles](https://www.sciopen.com/article/pdf/10.26599/JICV.2023.9210049.pdf) |
| 17 |  A Review of Environmental Perception Technology Based on Multi-Sensor Information Fusion in Autonomous Driving | Yang, Boquan and Li, Jixiong and Zeng, Ting | 2025 | [MDPI](https://doi.org/10.3390/wevj16010020) |
| 18 | A survey on sensor failures in autonomous vehicles: Challenges and solutions | Matos, F.; Bernardino, J.; Durães, J.; Cunha, J. | 2024 | [Sensors](https://doi.org/10.3390/s24165108) |
| 19 | LiDAR- and Radar-Based Robust Vehicle Localization with Confidence Estimation of Matching Results | Yanase, Ryo et al. | 2022 | [Sensors](https://doi.org/10.3390/s22093545) |

---

---
