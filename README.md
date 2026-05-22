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

## Section III – Fusion Architecture: Integration Stage

| # | Title | Authors | Year | Link |
|---|-------|---------|------|------|
| 1 | Optimal Sensor Data Fusion Architecture for Object Detection in Adverse Weather Conditions | Pfeuffer, Andreas; Dietmayer, Klaus | 2018 | [arXiv](http://arxiv.org/abs/1807.02323) |
| 2 | Real-time hybrid multi-sensor fusion framework for perception in autonomous vehicles | Jahromi, Babak Shahian; Tulabandhula, Theja; Cetin, Sabri | 2019 | [Sensors](https://doi.org/10.3390/s19204357) |
| 3 | Multi-Sensor Fusion in Automated Driving: A Survey | Wang, Zhangjing; Wu, Yu; Niu, Qingqing | 2020 | [IEEE Access](https://doi.org/10.1109/ACCESS.2019.2962554) |
| 5 | Multi-Sensor Fusion and Cooperative Perception for Autonomous Driving: A Review | Xiang, Chao et al. | 2023 | [IEEE Intelligent Transportation Systems Magazine](https://doi.org/10.1109/MITS.2023.3283864) |
| 6 | Deep Multi-Modal Object Detection and Semantic Segmentation for Autonomous Driving: Datasets, Methods, and Challenges | Feng, Di et al. | 2021 | [IEEE Transactions on Intelligent Transportation Systems](https://doi.org/10.1109/TITS.2020.2972974) |
| 7 | Integrating Multi-Modal Sensors: A Review of Fusion Techniques for Intelligent Vehicles | Wei, Chuheng; Qin, Ziye; Zhang, Ziyan; Wu, Guoyuan; Barth, Matthew J. | 2025 | [IEEE Intelligent Vehicles Symposium](https://doi.org/10.1109/IV64158.2025.11097396) |
| 8 | A Review of Multi-Sensor Fusion in Autonomous Driving | Qian, Hui; Wang, Mingchen; Zhu, Maotao; Wang, Hai | 2025 | [Sensors](https://doi.org/10.3390/s25196033) |
| 9 | Research Progress on Multi-Modal Fusion Object Detection Algorithms for Autonomous Driving: A Review | Shi, Peicheng; Yang, Li; Dong, Xinlong; Qi, Heng; Yang, Aixi | 2025 | [Computers, Materials and Continua](https://doi.org/10.32604/cmc.2025.063205) |
| 10 | A Survey of the Multi-Sensor Fusion Object Detection Task in Autonomous Driving | Wang, Hai; Liu, Junhao; Dong, Haoran; Shao, Zheng | 2025 | [Sensors](https://doi.org/10.3390/s25092794) |
| 11 | Emerging Trends in Autonomous Vehicle Perception: Multimodal Fusion for 3D Object Detection | Alaba, Simegnew Yihunie; Gurbuz, Ali C.; Ball, John E. | 2024 | [World Electric Vehicle Journal](https://doi.org/10.3390/wevj15010020) |
| 12 | Survey on Image and Point-Cloud Fusion-Based Object Detection in Autonomous Vehicles | Peng, Ying et al. | 2022 | [IEEE Transactions on Intelligent Transportation Systems](https://doi.org/10.1109/TITS.2022.3206235) |
| 13 | Multimodal Sensor Fusion in Autonomous Driving: A Deep Learning-Based Visual Perception Framework | Abdullah, Hadi et al. | 2025 | [Kashf Journal of Multidisciplinary Research](https://doi.org/10.71146/kjmr490) |
| 14 | A Multi-Sensor Fusion System for Moving Object Detection and Tracking in Urban Driving Environments | Cho, Hyunggi; Seo, Young-Woo; Kumar, BVK Vijaya; Rajkumar, Ragunathan | 2014 | [IEEE Xplore](https://doi.org/10.1109/ICRA.2014.6907100) |
| 15 | Sensor Fusion Methodology for Vehicle Detection | García, Fernando; Martín, David; De La Escalera, Arturo; Armingol, José María | 2017 | [IEEE Intelligent Transportation Systems Magazine](https://doi.org/10.1109/MITS.2016.2620398) |
| 16 | Multi-modal 3D object detection in autonomous driving: A survey and taxonomy | Wang, Li; Zhang, Xinyu; Song, Ziying; Bi, Jun | 2023 | [IEEE Xplore](https://doi.org/10.1109/TIV.2023.3264658) |
| 17 | Multi-modal sensor fusion for autonomous driving: A survey | Huang, Zhangjing and others | 2024 | [arXive](https://arxiv.org/pdf/2202.02703) |
| 18 | Sensor Fusion Models in Autonomous Systems: A Review | Mittal, Sangeeta; Gupta, Chetna; Gupta, Varun | 2026 | [Computers, Materials and Continua](https://doi.org/10.32604/cmc.2025.071599) |
| 19 | End-to-End Autonomous Driving: Challenges and Frontiers | Chen, Li et al. | 2024 | [IEEE Trans. Pattern Anal. Mach. Intell.](https://doi.org/10.1109/TPAMI.2024.3435937) |
| 20 | A Survey of Autonomous Driving from a Deep Learning Perspective | Zhao, Jingyuan et al. | 2025 | [ACM Comput. Surv.](https://doi.org/10.1145/3729420) |
| 21 | A Survey of Autonomous Driving: Common Practices and Emerging Technologies | Yurtsever, Ekim; Lambert, Jacob; Carballo, Alexander; Takeda, Kazuya | 2020 | [IEEE Access](https://doi.org/10.1109/ACCESS.2020.2983149) |
| 22 | Transformer-Based Sensor Fusion for Autonomous Vehicles: A Comprehensive Review | Abdulmaksoud, Ahmed; Ahmed, Ryan | 2025 | [IEEE Access](https://doi.org/10.1109/ACCESS.2025.3545032) |
| 23 | A comprehensive survey on multi-sensor information processing and fusion for BEV perception in autonomous vehicles | Ping, Peng et al. | 2026 | [Information Fusion](https://doi.org/10.1016/j.inffus.2025.103653) |
| 24 | Deep Learning Sensor Fusion for Autonomous Vehicle Perception and Localization: A Review | Fayyad, Jamil; Jaradat, Mohammad A.; Gruyer, Dominique; Najjaran, Homayoun | 2020 | [Sensors](https://doi.org/10.3390/s20154220) |
| 25 | Multi-Sensor Fusion and Cooperative Perception for Autonomous Driving: A Review | Xiang, Chao and Feng, Chen and Xie, Xiaopo and Shi, Botian and Lu, Hao and Lv, Yisheng and Yang, Mingchuan and Niu, Zhendong | 2023 | [IEEE Xplore](https://doi.org/10.1109/MITS.2023.3283864) |
| 26 | Multisensor decision-level fusion network based on attention mechanism | Xu, Xu, Chengcheng and Zhao, Haiyan and Xie, Hongbin and Gao, Bingzhao | 2024 | [IEEE Xplore](10.1109/JSEN.2024.3442951) |
| 28 | Fusion techniques of frame and event cameras in autonomous driving: A review | Shi, Peijun; Chow, Chee-Onn; Wong, Wei Ru | 2026 | [Information Fusion](https://doi.org/10.1016/j.inffus.2025.103697) |
| 29 | A survey on imitation learning techniques for end-to-end autonomous vehicles | Le Mero, Luca; Yi, Dewei; Dianati, Mehrdad; Mouzakitis, Alexandros | 2022 | [IEEE Xplore](https://doi.org/10.1109/TITS.2022.3144867) |
| 31 | Review of data fusion methods for real-time and multi-sensor traffic flow analysis | Kashinath, Sarvesh A. et al. | 2021 | [IEEE Xplore](https://doi.org/10.1109/ACCESS.2021.3069770) |
| 32 | Multi-Sensor Fusion Core: A Real Time FPGA Based Sensor Fusion Architecture for Autonomous Vehicles | Ngo Duc Anh, Tran Ngoc Thinh, Huynh Phuc Nghi, Long Tan Le | 2026 | [ACM](https://doi.org/10.1007/978-981-95-4963-4_33) |

---
