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
| 3 | Sensor technologies for intelligent transportation systems | Guerrero-Ibáñez, J.; Zeadally, S.; Contreras-Castillo, J. | 2018 | [https://scholar.google.com/scholar?q=Sensor+technologies+for+intelligent+transportation+systems+Guerrero-Ibanez+2018](https://scholar.google.com/scholar?q=Sensor+technologies+for+intelligent+transportation+systems+Guerrero-Ibanez+2018) |
| 4 | Perception technologies for autonomous transportation: A comparative analysis of LiDAR, radar, camera, and sonar | Soltanirad, M.; Baghersad, M. | 2025 | [https://scholar.google.com/scholar?q=Perception+technologies+autonomous+transportation+LiDAR+radar+camera+sonar+2025](https://scholar.google.com/scholar?q=Perception+technologies+autonomous+transportation+LiDAR+radar+camera+sonar+2025) |
| 5 | Sensors for autonomous vehicles: A survey | Mao, Jiaqiang and others | 2021 | [https://scholar.google.com/scholar?q=Sensors+for+autonomous+vehicles+survey+Mao+2021](https://scholar.google.com/scholar?q=Sensors+for+autonomous+vehicles+survey+Mao+2021) |
| 6 | Radars for Autonomous Driving: A Review of Deep Learning Methods and Challenges | Srivastav, Arvind; Mandal, Soumyajit | 2023 | [IEEE Access](https://doi.org/10.1109/ACCESS.2023.3312382) |
| 7 | Radars for Autonomous Driving: A Review of Deep Learning Methods and Challenges (arXiv) | Srivastav, Arvind; Mandal, Soumyajit | 2023 | [arXiv](https://arxiv.org/abs/2306.09304) |
| 8 | Deep Learning for LiDAR Point Clouds in Autonomous Driving: A Review | Li, Ying; Ma, Lingfei; Zhong, Zilong; Liu, Fei; Chapman, Michael A.; Cao, Dongpu; Li, Jonathan | 2021 | [IEEE Trans. Neural Networks and Learning Systems](https://doi.org/10.1109/TNNLS.2020.3015992) |
| 9 | Deep Learning for LiDAR Point Cloud Classification in Remote Sensing | Diab, Ahmed; Kashef, Rasha; Shaker, Ahmed | 2022 | [Sensors](https://doi.org/10.3390/s22207868) |
| 10 | Coherent detection-based photonic radar for autonomous vehicles under diverse weather conditions | Chaudhary, Sushank et al. | 2021 | [PLoS ONE](https://doi.org/10.1371/journal.pone.0259438) |
| 11 | Photonic Sensor for Multiple Targets Detection under Adverse Weather Conditions in Autonomous Vehicles | Sharma, Abhishek et al. | 2022 | [Journal of Sensor and Actuator Networks](https://doi.org/10.3390/jsan11040060) |
| 12 | Theoretical Precision Limits of LiDAR in Turbulent Channels | Zhang, Tianzhu; Yan, Zhongji; Pang, Anning; Dang, Anhong | 2025 | [IEEE Photonics Technology Letters](https://doi.org/10.1109/LPT.2025.3596633) |
| 13 | Radar-Camera Fusion for Object Detection and Semantic Segmentation in Autonomous Driving: A Comprehensive Review | Yao, Shanliang et al. | 2024 | [IEEE Transactions on Intelligent Vehicles](https://doi.org/10.1109/TIV.2023.3307157) |
| 14 | Radar and Camera Fusion for Object Detection and Tracking: A Comprehensive Survey | Shi, Kun et al. | 2025 | [IEEE Communications Surveys and Tutorials](https://doi.org/10.1109/COMST.2025.3599596) |
| 15 | A survey of deep learning-based 3D object detection methods for autonomous driving across different sensor modalities | Valverde, M.; Moutinho, A.; Zacchi, J.-V. | 2025 | [https://scholar.google.com/scholar?q=survey+deep+learning+3D+object+detection+sensor+modalities+2025+Valverde](https://scholar.google.com/scholar?q=survey+deep+learning+3D+object+detection+sensor+modalities+2025+Valverde) |
| 16 | Multi-sensor information fusion for environmental perception in autonomous vehicles | Yan, B.; Liu, Q.; Wang, Y. | 2025 | [https://scholar.google.com/scholar?q=Multi-sensor+information+fusion+environmental+perception+autonomous+vehicles+2025+Yan](https://scholar.google.com/scholar?q=Multi-sensor+information+fusion+environmental+perception+autonomous+vehicles+2025+Yan) |
| 17 | A review of environmental perception technology based on multi-sensor information fusion in autonomous driving | Yang, B.; Li, J.; Zeng, T. | 2025 | [https://scholar.google.com/scholar?q=review+environmental+perception+multi-sensor+information+fusion+autonomous+driving+2025+Yang](https://scholar.google.com/scholar?q=review+environmental+perception+multi-sensor+information+fusion+autonomous+driving+2025+Yang) |
| 18 | A survey on sensor failures in autonomous vehicles: Challenges and solutions | Matos, F.; Bernardino, J.; Durães, J.; Cunha, J. | 2024 | [https://scholar.google.com/scholar?q=survey+sensor+failures+autonomous+vehicles+challenges+solutions+2024](https://scholar.google.com/scholar?q=survey+sensor+failures+autonomous+vehicles+challenges+solutions+2024) |
| 19 | LiDAR- and Radar-Based Robust Vehicle Localization with Confidence Estimation of Matching Results | Yanase, Ryo et al. | 2022 | [Sensors](https://doi.org/10.3390/s22093545) |

---

## Section III – Fusion Architecture: Integration Stage

| # | Title | Authors | Year | Link |
|---|-------|---------|------|------|
| 1 | Optimal Sensor Data Fusion Architecture for Object Detection in Adverse Weather Conditions | Pfeuffer, Andreas; Dietmayer, Klaus | 2018 | [arXiv](http://arxiv.org/abs/1807.02323) |
| 2 | Real-time hybrid multi-sensor fusion framework for perception in autonomous vehicles | Jahromi, Babak Shahian; Tulabandhula, Theja; Cetin, Sabri | 2019 | [Sensors](https://doi.org/10.3390/s19204357) |
| 3 | Multi-Sensor Fusion in Automated Driving: A Survey | Wang, Zhangjing; Wu, Yu; Niu, Qingqing | 2020 | [IEEE Access](https://doi.org/10.1109/ACCESS.2019.2962554) |
| 4 | Multi-sensor fusion in automated driving: A survey | Huang, Keli; Shi, Botian; Li, Xiang; Li, Xin; Huang, Siyuan; Li, Yikang | 2024 | [https://scholar.google.com/scholar?q=Multi-modal+Sensor+Fusion+Auto+Driving+Perception+Survey+Huang+2024](https://scholar.google.com/scholar?q=Multi-modal+Sensor+Fusion+Auto+Driving+Perception+Survey+Huang+2024) |
| 5 | Multi-Sensor Fusion and Cooperative Perception for Autonomous Driving: A Review | Xiang, Chao et al. | 2023 | [IEEE Intelligent Transportation Systems Magazine](https://doi.org/10.1109/MITS.2023.3283864) |
| 6 | Deep Multi-Modal Object Detection and Semantic Segmentation for Autonomous Driving: Datasets, Methods, and Challenges | Feng, Di et al. | 2021 | [IEEE Transactions on Intelligent Transportation Systems](https://doi.org/10.1109/TITS.2020.2972974) |
| 7 | Integrating Multi-Modal Sensors: A Review of Fusion Techniques for Intelligent Vehicles | Wei, Chuheng; Qin, Ziye; Zhang, Ziyan; Wu, Guoyuan; Barth, Matthew J. | 2025 | [IEEE Intelligent Vehicles Symposium](https://doi.org/10.1109/IV64158.2025.11097396) |
| 8 | A Review of Multi-Sensor Fusion in Autonomous Driving | Qian, Hui; Wang, Mingchen; Zhu, Maotao; Wang, Hai | 2025 | [Sensors](https://doi.org/10.3390/s25196033) |
| 9 | Research Progress on Multi-Modal Fusion Object Detection Algorithms for Autonomous Driving: A Review | Shi, Peicheng; Yang, Li; Dong, Xinlong; Qi, Heng; Yang, Aixi | 2025 | [Computers, Materials and Continua](https://doi.org/10.32604/cmc.2025.063205) |
| 10 | A Survey of the Multi-Sensor Fusion Object Detection Task in Autonomous Driving | Wang, Hai; Liu, Junhao; Dong, Haoran; Shao, Zheng | 2025 | [Sensors](https://doi.org/10.3390/s25092794) |
| 11 | Emerging Trends in Autonomous Vehicle Perception: Multimodal Fusion for 3D Object Detection | Alaba, Simegnew Yihunie; Gurbuz, Ali C.; Ball, John E. | 2024 | [World Electric Vehicle Journal](https://doi.org/10.3390/wevj15010020) |
| 12 | Survey on Image and Point-Cloud Fusion-Based Object Detection in Autonomous Vehicles | Peng, Ying et al. | 2022 | [IEEE Transactions on Intelligent Transportation Systems](https://doi.org/10.1109/TITS.2022.3206235) |
| 13 | Multimodal Sensor Fusion in Autonomous Driving: A Deep Learning-Based Visual Perception Framework | Abdullah, Hadi et al. | 2025 | [Kashf Journal of Multidisciplinary Research](https://doi.org/10.71146/kjmr490) |
| 14 | A Multi-Sensor Fusion System for Moving Object Detection and Tracking in Urban Driving Environments | Cho, Hyunggi; Seo, Young-Woo; Kumar, BVK Vijaya; Rajkumar, Ragunathan | 2014 | [https://scholar.google.com/scholar?q=Multi-Sensor+Fusion+System+Moving+Object+Detection+Tracking+Urban+Driving+Cho+2014](https://scholar.google.com/scholar?q=Multi-Sensor+Fusion+System+Moving+Object+Detection+Tracking+Urban+Driving+Cho+2014) |
| 15 | Sensor Fusion Methodology for Vehicle Detection | García, Fernando; Martín, David; De La Escalera, Arturo; Armingol, José María | 2017 | [IEEE Intelligent Transportation Systems Magazine](https://doi.org/10.1109/MITS.2016.2620398) |
| 16 | Multi-modal 3D object detection in autonomous driving: A survey and taxonomy | Wang, Li; Zhang, Xinyu; Song, Ziying; Bi, Jun | 2023 | [https://scholar.google.com/scholar?q=Multi-modal+3D+object+detection+autonomous+driving+survey+taxonomy+Wang+2023](https://scholar.google.com/scholar?q=Multi-modal+3D+object+detection+autonomous+driving+survey+taxonomy+Wang+2023) |
| 17 | Multi-modal sensor fusion for autonomous driving: A survey | Huang, Zhangjing and others | 2024 | [https://scholar.google.com/scholar?q=Multi-modal+sensor+fusion+autonomous+driving+survey+2024](https://scholar.google.com/scholar?q=Multi-modal+sensor+fusion+autonomous+driving+survey+2024) |
| 18 | Sensor Fusion Models in Autonomous Systems: A Review | Mittal, Sangeeta; Gupta, Chetna; Gupta, Varun | 2026 | [Computers, Materials and Continua](https://doi.org/10.32604/cmc.2025.071599) |
| 19 | End-to-End Autonomous Driving: Challenges and Frontiers | Chen, Li et al. | 2024 | [IEEE Trans. Pattern Anal. Mach. Intell.](https://doi.org/10.1109/TPAMI.2024.3435937) |
| 20 | A Survey of Autonomous Driving from a Deep Learning Perspective | Zhao, Jingyuan et al. | 2025 | [ACM Comput. Surv.](https://doi.org/10.1145/3729420) |
| 21 | A Survey of Autonomous Driving: Common Practices and Emerging Technologies | Yurtsever, Ekim; Lambert, Jacob; Carballo, Alexander; Takeda, Kazuya | 2020 | [IEEE Access](https://doi.org/10.1109/ACCESS.2020.2983149) |
| 22 | Transformer-Based Sensor Fusion for Autonomous Vehicles: A Comprehensive Review | Abdulmaksoud, Ahmed; Ahmed, Ryan | 2025 | [IEEE Access](https://doi.org/10.1109/ACCESS.2025.3545032) |
| 23 | A comprehensive survey on multi-sensor information processing and fusion for BEV perception in autonomous vehicles | Ping, Peng et al. | 2026 | [Information Fusion](https://doi.org/10.1016/j.inffus.2025.103653) |
| 24 | Deep Learning Sensor Fusion for Autonomous Vehicle Perception and Localization: A Review | Fayyad, Jamil; Jaradat, Mohammad A.; Gruyer, Dominique; Najjaran, Homayoun | 2020 | [Sensors](https://doi.org/10.3390/s20154220) |
| 25 | A survey on multimodal fusion for autonomous driving | Xiang, C.; Wang, L.; Liu, Y.; Wu, Q. | 2023 | [https://scholar.google.com/scholar?q=survey+multimodal+fusion+autonomous+driving+Xiang+2023](https://scholar.google.com/scholar?q=survey+multimodal+fusion+autonomous+driving+Xiang+2023) |
| 26 | Multisensor decision-level fusion network based on attention mechanism | Xu, C.; Zhao, H.; Xie, H.; Gao, B. | 2024 | [https://scholar.google.com/scholar?q=Multisensor+decision-level+fusion+network+attention+mechanism+2024](https://scholar.google.com/scholar?q=Multisensor+decision-level+fusion+network+attention+mechanism+2024) |
| 27 | Multi-modal fusion for autonomous driving perception: Methods and challenges | Wang, Y.; Chen, L.; Zhang, J. | 2024 | [https://scholar.google.com/scholar?q=Multi-modal+fusion+autonomous+driving+perception+methods+challenges+2024+Wang](https://scholar.google.com/scholar?q=Multi-modal+fusion+autonomous+driving+perception+methods+challenges+2024+Wang) |
| 28 | Fusion techniques of frame and event cameras in autonomous driving: A review | Shi, Peijun; Chow, Chee-Onn; Wong, Wei Ru | 2026 | [Information Fusion](https://doi.org/10.1016/j.inffus.2025.103697) |
| 29 | A survey on imitation learning techniques for end-to-end autonomous vehicles | Le Mero, Luca; Yi, Dewei; Dianati, Mehrdad; Mouzakitis, Alexandros | 2022 | [https://scholar.google.com/scholar?q=survey+imitation+learning+end-to-end+autonomous+vehicles+2022](https://scholar.google.com/scholar?q=survey+imitation+learning+end-to-end+autonomous+vehicles+2022) |
| 30 | Multi-sensor data fusion algorithms for intelligent transportation systems | Ma, X. and others | 2025 | [https://scholar.google.com/scholar?q=Multi-sensor+data+fusion+algorithms+intelligent+transportation+systems+2025](https://scholar.google.com/scholar?q=Multi-sensor+data+fusion+algorithms+intelligent+transportation+systems+2025) |
| 31 | Review of data fusion methods for real-time and multi-sensor traffic flow analysis | Kashinath, Sarvesh A. et al. | 2021 | [https://scholar.google.com/scholar?q=Review+data+fusion+methods+real-time+multi-sensor+traffic+flow+analysis+2021](https://scholar.google.com/scholar?q=Review+data+fusion+methods+real-time+multi-sensor+traffic+flow+analysis+2021) |
| 32 | Multi-Sensor Fusion Core: A Real Time FPGA Based Sensor Fusion Architecture for Autonomous Vehicles | Anh, Ngo Duc et al. | 2026 | [https://scholar.google.com/scholar?q=Multi-Sensor+Fusion+Core+FPGA+Sensor+Fusion+Autonomous+Vehicles+2026](https://scholar.google.com/scholar?q=Multi-Sensor+Fusion+Core+FPGA+Sensor+Fusion+Autonomous+Vehicles+2026) |

---

## Section IV – Fusion Architecture: Computational Topology

| # | Title | Authors | Year | Link |
|---|-------|---------|------|------|
| 1 | Hierarchical Perception Enhancement for Different Levels of Autonomous Driving: A Review | Zha, Yuanyuan; Shangguan, Wei; Chai, Linguo; Chen, Jingjing | 2024 | [IEEE Sensors Journal](https://doi.org/10.1109/JSEN.2024.3388503) |
| 2 | Multiagent Information Fusion for Connected Driving: A Review | Klupacs, James et al. | 2022 | [IEEE Access](https://doi.org/10.1109/ACCESS.2022.3197665) |
| 3 | Multiagent Information Fusion for Connected Driving: A Review (extended) | Klupacs, James et al. | 2022 | [IEEE Access](https://doi.org/10.1109/ACCESS.2022.3197847) |
| 4 | Intelligent Multi Sensor Fusion System for Advanced Situation Awareness in Urban Environments | Hummel, Georg et al. | 2012 | [https://scholar.google.com/scholar?q=Intelligent+Multi+Sensor+Fusion+System+Advanced+Situation+Awareness+Urban+Environments+2012](https://scholar.google.com/scholar?q=Intelligent+Multi+Sensor+System+Fusion+Advanced+Situation+Awareness+Urban+2012) |
| 5 | Deep LiDAR-Radar-Visual Fusion for Object Detection in Urban Environments | Xiao, Yuhan et al. | 2023 | [Remote Sensing](https://doi.org/10.3390/rs15184433) |
| 6 | Adaptive Feature Attention Module for Robust Visual–LiDAR Fusion-Based Object Detection in Adverse Weather Conditions | Kim, Taek Lim; Arshad, Saba; Park, Tae Hyoung | 2023 | [Remote Sensing](https://doi.org/10.3390/rs15163992) |
| 7 | Multimodal 3D object detection via adaptive feature fusion | Jiang, J.; Zhang, L.; Chen, H. | 2025 | [https://scholar.google.com/scholar?q=Multimodal+3D+object+detection+adaptive+feature+fusion+2025](https://scholar.google.com/scholar?q=Multimodal+3D+object+detection+adaptive+feature+fusion+2025) |
| 8 | FDSNet: Adaptive multi-modal sensor fusion with feature disagreement score for 3D object detection | Mohammed, A.; Al-Maadeed, S.; Bouridane, A. | 2025 | [https://scholar.google.com/scholar?q=FDSNet+multi-modal+sensor+fusion+feature+disagreement+3D+object+detection+2025](https://scholar.google.com/scholar?q=FDSNet+multi-modal+sensor+fusion+feature+disagreement+3D+object+detection+2025) |
| 9 | Adaptive Multimodal Fusion for Object Detection in Changing Environments | Mees, Oier; Eitel, Andreas; Burgard, Wolfram | 2019 | [https://doi.org/10.1109/IROS.2016.7759048](https://doi.org/10.1109/IROS.2016.7759048) |
| 10 | MHP-DETR: A Vehicle Detection System Based on Multi-modal Attention and Hypergraph Fusion for Complex Weather Conditions | Liu, Huan; Cheng, Xiaodong; Wang, Cong | 2025 | [IEEE Sensors Journal](https://doi.org/10.1109/JSEN.2025.3608212) |
| 11 | Deep learning and multi-modal fusion for real-time multi-object tracking: Algorithms, challenges, datasets, and comparative study | Wang, Xuan et al. | 2024 | [Information Fusion](https://doi.org/10.1016/j.inffus.2024.102247) |

---

## Section V – Fusion Architecture: Temporal Synchronization

| # | Title | Authors | Year | Link |
|---|-------|---------|------|------|
| 1 | Unified temporal and spatial calibration for multi-sensor systems | Furgale, Paul; Rehder, Joern; Siegwart, Roland | 2013 | [IEEE/RSJ IROS](https://doi.org/10.1109/IROS.2013.6696514) |
| 2 | Precise Synchronization Between LiDAR and Multiple Cameras for Autonomous Driving: An Adaptive Approach | Gurumadaiah, Ajay Kumar et al. | 2025 | [IEEE Transactions on Intelligent Vehicles](https://doi.org/10.1109/TIV.2024.3444780) |
| 3 | A Method of Time Alignment in BEV Features for Multimodal Fusion Object Detection of Intelligent Vehicles | Lin, Chen; He, Zhicheng; Qiu, Yu; Huang, Yuanyi | 2025 | [IEEE Transactions on Intelligent Transportation Systems](https://doi.org/10.1109/TITS.2025.3557131) |
| 4 | Latency-Aware Collaborative Perception | Lei, Zixing et al. | 2022 | [ECCV](https://doi.org/10.1007/978-3-031-19824-3_19) |
| 5 | From Perception to Computation: Revisiting Delay Optimization for Connected Autonomous Vehicles | Liu, Tianen et al. | 2025 | [ACM Comput. Surv.](https://doi.org/10.1145/3718361) |
| 6 | Extrinsic and Temporal Calibration of Automotive Radar and 3D LiDAR | Lee, Chia-Le; Hsueh, Yu-Han; Wang, Chieh-Chih; Lin, Wen-Chieh | 2020 | [IEEE/RSJ IROS](https://doi.org/10.1109/IROS45743.2020.9341715) |
| 7 | Extrinsic and Temporal Calibration of Automotive Radar and 3-D LiDAR in Factory and On-Road Calibration Settings | Lee, Chia-Le et al. | 2023 | [IEEE Open Journal of Intelligent Transportation Systems](https://doi.org/10.1109/OJITS.2023.3312660) |
| 8 | V2XPnP: Vehicle-to-Everything Spatio-Temporal Fusion for Multi-Agent Perception and Prediction | Zhou, Zewei et al. | 2025 | [arXiv](http://arxiv.org/abs/2412.01812) |
| 9 | Accurate and automatic spatiotemporal calibration for multi-modal sensor system based on continuous-time optimization | Li, Shengyu et al. | 2025 | [Information Fusion](https://doi.org/10.1016/j.inffus.2025.103071) |

---

## Section VI – Spatial Calibration

| # | Title | Authors | Year | Link |
|---|-------|---------|------|------|
| 1 | Automatic camera and range sensor calibration using a single shot | Geiger, Andreas; Moosmann, Frank; Car, Ömer; Schuster, Bernhard | 2012 | [IEEE ICRA](https://doi.org/10.1109/ICRA.2012.6224570) |
| 2 | A flexible new technique for camera calibration | Zhang, Z. | 2000 | [IEEE Transactions on Pattern Analysis and Machine Intelligence](https://doi.org/10.1109/34.888718) |
| 3 | Map-based precision vehicle localization in urban environments | Levinson, Jesse; Thrun, Sebastian | 2007 | [https://scholar.google.com/scholar?q=Map-based+precision+vehicle+localization+urban+environments+Levinson+2007](https://scholar.google.com/scholar?q=Map-based+precision+vehicle+localization+urban+environments+Levinson+2007) |
| 4 | LiDAR-camera calibration using 3D-3D point correspondences | Dhall, Ankit; Chelani, Kunal; Radhakrishnan, Venkateswaran; Krishna, K Madhava | 2017 | [https://scholar.google.com/scholar?q=LiDAR-camera+calibration+3D-3D+point+correspondences+2017](https://scholar.google.com/scholar?q=LiDAR-camera+calibration+3D-3D+point+correspondences+2017) |
| 5 | Calibration of automotive radar sensors | Schneider, Marc | 2009 | [https://scholar.google.com/scholar?q=Calibration+automotive+radar+sensors+Schneider+2009](https://scholar.google.com/scholar?q=Calibration+automotive+radar+sensors+Schneider+2009) |
| 6 | Closed-form solution of absolute orientation using unit quaternions | Horn, Berthold KP | 1987 | [https://scholar.google.com/scholar?q=Closed-form+solution+absolute+orientation+unit+quaternions+Horn+1987](https://scholar.google.com/scholar?q=Closed-form+solution+absolute+orientation+unit+quaternions+Horn+1987) |
| 7 | A new technique for fully autonomous and efficient 3D robotics hand/eye calibration | Tsai, R.Y.; Lenz, R.K. | 1989 | [IEEE Transactions on Robotics and Automation](https://doi.org/10.1109/70.34770) |
| 8 | Automatic extrinsic calibration of vision and lidar by maximizing mutual information | Pandey, Gaurav; McBride, James R; Savarese, Silvio; Eustice, Ryan M | 2015 | [https://scholar.google.com/scholar?q=Automatic+extrinsic+calibration+vision+lidar+mutual+information+2015](https://scholar.google.com/scholar?q=Automatic+extrinsic+calibration+vision+lidar+mutual+information+2015) |
| 9 | Towards 3D lidar point cloud registration improvement using optimal neighborhood knowledge | Gressin, Adrien et al. | 2013 | [https://scholar.google.com/scholar?q=3D+lidar+point+cloud+registration+improvement+optimal+neighborhood+2013](https://scholar.google.com/scholar?q=3D+lidar+point+cloud+registration+improvement+optimal+neighborhood+2013) |
| 10 | External Extrinsic Calibration of Multi-Modal Imaging Sensors: A Review | Liu, Zhien et al. | 2023 | [IEEE Access](https://doi.org/10.1109/ACCESS.2023.3322229) |
| 11 | LiDAR–camera calibration method based on ranging statistical characteristics and improved RANSAC algorithm | Xu, Xiaobin et al. | 2021 | [https://doi.org/10.1016/j.robot.2021.103776](https://doi.org/10.1016/j.robot.2021.103776) |
| 12 | Self calibration of multiple LIDARs and cameras on autonomous vehicles | Pereira, Marcelo; Silva, David; Santos, Vitor; Dias, Paulo | 2016 | [https://doi.org/10.1016/j.robot.2016.05.010](https://doi.org/10.1016/j.robot.2016.05.010) |
| 13 | Automatic Online Calibration of Cameras and Lasers | Levinson, Jesse; Thrun, Sebastian | 2013 | [https://scholar.google.com/scholar?q=Automatic+Online+Calibration+Cameras+Lasers+Levinson+2013](https://scholar.google.com/scholar?q=Automatic+Online+Calibration+Cameras+Lasers+Levinson+2013) |
| 14 | Automatic extrinsic calibration for lidar-stereo vehicle sensor setups | Guindel, Carlos et al. | 2017 | [IEEE ITSC](https://doi.org/10.1109/ITSC.2017.8317829) |
| 15 | SensorX2car: Sensors-to-car calibration for autonomous driving in road scenarios | Yan, Guohang and others | 2023 | [https://scholar.google.com/scholar?q=SensorX2car+Sensors-to-car+calibration+autonomous+driving+2023](https://scholar.google.com/scholar?q=SensorX2car+Sensors-to-car+calibration+autonomous+driving+2023) |
| 16 | Online Camera LiDAR Fusion and Object Detection on Hybrid Data for Autonomous Driving | Banerjee, Koyel et al. | 2018 | [https://doi.org/10.1109/IVS.2018.8500699](https://doi.org/10.1109/IVS.2018.8500699) |

---

## Section VII – Classical Probabilistic Fusion Algorithms

| # | Title | Authors | Year | Link |
|---|-------|---------|------|------|
| 1 | A new approach to linear filtering and prediction problems | Kalman, Rudolph E | 1960 | [https://scholar.google.com/scholar?q=new+approach+linear+filtering+prediction+problems+Kalman+1960](https://scholar.google.com/scholar?q=new+approach+linear+filtering+prediction+problems+Kalman+1960) |
| 2 | New extension of the Kalman filter to nonlinear systems | Julier, Simon J; Uhlmann, Jeffrey K | 1997 | [https://scholar.google.com/scholar?q=New+extension+Kalman+filter+nonlinear+systems+Julier+1997](https://scholar.google.com/scholar?q=New+extension+Kalman+filter+nonlinear+systems+Julier+1997) |
| 3 | Sensor fusion based on fuzzy Kalman filtering for autonomous robot vehicle | Sasiadek, J.Z.; Wang, Q. | 1999 | [https://scholar.google.com/scholar?q=Sensor+fusion+fuzzy+Kalman+filtering+autonomous+robot+1999+Sasiadek](https://scholar.google.com/scholar?q=Sensor+fusion+fuzzy+Kalman+filtering+autonomous+robot+1999+Sasiadek) |
| 4 | Dempster Shafer neural network algorithm for land vehicle navigation application | Aggarwal, Priyanka et al. | 2013 | [https://scholar.google.com/scholar?q=Dempster+Shafer+neural+network+algorithm+land+vehicle+navigation+2013](https://scholar.google.com/scholar?q=Dempster+Shafer+neural+network+algorithm+land+vehicle+navigation+2013) |
| 5 | A Localization Based on Unscented Kalman Filter and Particle Filter Localization Algorithms | Ullah, Inam et al. | 2020 | [IEEE Access](https://doi.org/10.1109/ACCESS.2019.2961740) |
| 6 | Particle Filtering for State Estimation in Nonlinear Industrial Systems | Rigatos, Gerasimos G. | 2009 | [IEEE Transactions on Instrumentation and Measurement](https://doi.org/10.1109/TIM.2009.2021212) |
| 7 | Extended Kalman and Particle Filtering for sensor fusion in mobile robot localization | Rigatos, Gerasimos G. | 2010 | [Mathematics and Computers in Simulation](https://doi.org/10.1016/j.matcom.2010.05.003) |
| 8 | Error State Extended Kalman Filter Multi-Sensor Fusion for Unmanned Aerial Vehicle Localization | Marković, Lovro et al. | 2022 | [https://doi.org/10.1109/ICUAS54217.2022.9836124](https://doi.org/10.1109/ICUAS54217.2022.9836124) |
| 9 | The interacting multiple model algorithm for systems with Markovian switching coefficients | Blom, H.A.P.; Bar-Shalom, Y. | 1988 | [IEEE Transactions on Automatic Control](https://doi.org/10.1109/9.1299) |
| 10 | Upper and Lower Probabilities Induced by a Multivalued Mapping | Dempster, Arthur P. | 1967 | [The Annals of Mathematical Statistics](https://doi.org/10.1214/aoms/1177698950) |
| 11 | On the Dempster-Shafer framework and new combination rules | Yager, Ronald R. | 1987 | [Information Sciences](https://doi.org/10.1016/0020-0255(87)90007-7) |
| 12 | A Kalman Filter-Based Sensor Fusion Approach for Autonomous Vehicle Perception | Wang, Y.; Li, Y.; Cheng, J. | 2020 | [https://scholar.google.com/scholar?q=Kalman+Filter+Sensor+Fusion+Autonomous+Vehicle+Perception+Wang+2020](https://scholar.google.com/scholar?q=Kalman+Filter+Sensor+Fusion+Autonomous+Vehicle+Perception+Wang+2020) |
| 13 | Self-Driving Car Location Estimation Based on a Particle-Aided Unscented Kalman Filter | Lin, Ming; Yoon, Jaewoo; Kim, Byeongwoo | 2020 | [Sensors](https://doi.org/10.3390/s20092544) |
| 14 | Evaluation of Localization by Extended Kalman Filter, Unscented Kalman Filter, and Particle Filter-Based Techniques | Ullah, Inam et al. | 2020 | [https://doi.org/10.1155/2020/9862181](https://doi.org/10.1155/2020/9862181) |
| 15 | Fuzzy adaptive Kalman filtering for INS/GPS data fusion | Sasiadek, J.Z.; Wang, Q.; Zeremba, M.B. | 2000 | [https://doi.org/10.1109/ISIC.2000.882920](https://doi.org/10.1109/ISIC.2000.882920) |
| 16 | Comparison of DST-based fusion method with Kalman filter algorithm | Boualem, Adda and others | 2025 | [https://scholar.google.com/scholar?q=Comparison+DST-based+fusion+Kalman+filter+2025+Boualem](https://scholar.google.com/scholar?q=Comparison+DST-based+fusion+Kalman+filter+2025+Boualem) |
| 17 | Evidence-Based Data Fusion for Robust Autonomous Vehicle Perception | Boualem, Adda; Dahmani, Youcef; Maatoug, Abdelkrim | 2025 | [IEEE ICC](https://doi.org/10.1109/ICC52391.2025.11161854) |
| 18 | Advances in Multi-Source Navigation Data Fusion Processing Methods | Ma, Xiaping; Zhou, Peimin; He, Xiaoxing | 2025 | [Mathematics](https://doi.org/10.3390/math13091485) |
| 19 | An Improved Unscented Particle Filter with Global Sampling Strategy | Zhao, Yi-zheng | 2014 | [Journal of Computational Engineering](https://doi.org/10.1155/2014/175820) |
| 20 | Particle Filter for Vehicle State Estimation in Urban Environments | Tehrani, M. Hossein; Smita, S. | 2010 | [https://scholar.google.com/scholar?q=Particle+Filter+Vehicle+State+Estimation+Urban+Environments+2010](https://scholar.google.com/scholar?q=Particle+Filter+Vehicle+State+Estimation+Urban+Environments+2010) |

---

## Section VIII – Deep Learning Fusion Algorithms

| # | Title | Authors | Year | Link |
|---|-------|---------|------|------|
| 1 | PointNet: Deep Learning on Point Sets for 3D Classification and Segmentation | Qi, Charles R.; Su, Hao; Kaichun, Mo; Guibas, Leonidas J. | 2017 | [IEEE CVPR](https://doi.org/10.1109/CVPR.2017.16) |
| 2 | PointNet++: Deep hierarchical feature learning on point sets in a metric space | Qi, Charles R.; Yi, Li; Su, Hao; Guibas, Leonidas J. | 2017 | [https://scholar.google.com/scholar?q=PointNet%2B%2B+deep+hierarchical+feature+learning+point+sets+2017](https://scholar.google.com/scholar?q=PointNet%2B%2B+deep+hierarchical+feature+learning+point+sets+2017) |
| 3 | VoxelNet: End-to-End Learning for Point Cloud Based 3D Object Detection | Zhou, Yin; Tuzel, Oncel | 2018 | [IEEE CVPR](https://doi.org/10.1109/CVPR.2018.00472) |
| 4 | PointPillars: Fast Encoders for Object Detection From Point Clouds | Lang, Alex H. et al. | 2019 | [IEEE CVPR](https://doi.org/10.1109/CVPR.2019.01298) |
| 5 | Multi-modal fusion transformer for end-to-end autonomous driving | Prakash, Aditya; Chitta, Kashyap; Geiger, Andreas | 2021 | [https://scholar.google.com/scholar?q=Multi-modal+fusion+transformer+end-to-end+autonomous+driving+2021+Prakash](https://scholar.google.com/scholar?q=Multi-modal+fusion+transformer+end-to-end+autonomous+driving+2021+Prakash) |
| 6 | TransFusion: Robust LiDAR-Camera Fusion for 3D Object Detection with Transformers | Bai, Xuyang et al. | 2022 | [IEEE CVPR](https://doi.org/10.1109/CVPR52688.2022.00116) |
| 7 | DeepFusion: Lidar-Camera Deep Fusion for Multi-Modal 3D Object Detection | Li, Yingwei et al. | 2022 | [IEEE CVPR](https://doi.org/10.1109/CVPR52688.2022.01667) |
| 8 | BEVFusion: Multi-Task Multi-Sensor Fusion with Unified Bird's-Eye View Representation | Liu, Zhijian et al. | 2023 | [IEEE ICRA](https://doi.org/10.1109/ICRA48891.2023.10160968) |
| 9 | CenterFusion: Center-based Radar and Camera Fusion for 3D Object Detection | Nabati, Ramin; Qi, Hairong | 2021 | [IEEE WACV](https://doi.org/10.1109/WACV48630.2021.00157) |
| 10 | GRIF Net: Gated Region of Interest Fusion Network for Robust 3D Object Detection from Radar Point Cloud and Monocular Image | Kim, Youngseok; Choi, Jun Won; Kum, Dongsuk | 2020 | [IEEE/RSJ IROS](https://doi.org/10.1109/IROS45743.2020.9341177) |
| 11 | PointPainting: Sequential Fusion for 3D Object Detection | Vora, Sourabh et al. | 2020 | [IEEE CVPR](https://doi.org/10.1109/CVPR42600.2020.00466) |
| 12 | Frustum PointNets for 3D Object Detection from RGB-D Data | Qi, Charles R. et al. | 2018 | [IEEE CVPR](https://doi.org/10.1109/CVPR.2018.00102) |
| 13 | PointFusion: Deep sensor fusion for 3D bounding box estimation | Xu, Danfei; Anguelov, Dragomir; Jain, Ashesh | 2018 | [https://scholar.google.com/scholar?q=PointFusion+Deep+sensor+fusion+3D+bounding+box+estimation+2018](https://scholar.google.com/scholar?q=PointFusion+Deep+sensor+fusion+3D+bounding+box+estimation+2018) |
| 14 | Deep Continuous Fusion for Multi-sensor 3D Object Detection | Liang, Ming; Yang, Bin; Wang, Shenlong; Urtasun, Raquel | 2018 | [https://scholar.google.com/scholar?q=Deep+Continuous+Fusion+Multi-sensor+3D+Object+Detection+ECCV+2018](https://scholar.google.com/scholar?q=Deep+Continuous+Fusion+Multi-sensor+3D+Object+Detection+ECCV+2018) |
| 15 | EPNet: Enhancing Point Features with Image Semantics for 3D Object Detection | Huang, Tengteng et al. | 2020 | [ECCV](https://doi.org/10.1007/978-3-030-58555-6_3) |
| 16 | CLOCs: Camera-LiDAR Object Candidates Fusion for 3D Object Detection | Pang, Su; Morris, Daniel; Radha, Hayder | 2020 | [https://doi.org/10.1109/IROS45743.2020.9341791](https://doi.org/10.1109/IROS45743.2020.9341791) |
| 17 | Multi-view 3D Object Detection Network for Autonomous Driving | Chen, Xiaozhi et al. | 2017 | [IEEE CVPR](https://doi.org/10.1109/CVPR.2017.691) |
| 18 | Joint 3D Proposal Generation and Object Detection from View Aggregation (AVOD) | Ku, Jason et al. | 2018 | [IEEE/RSJ IROS](https://doi.org/10.1109/IROS.2018.8594049) |
| 19 | Multi-Task Multi-Sensor Fusion for 3D Object Detection | Liang, Ming et al. | 2019 | [IEEE CVPR](https://doi.org/10.1109/CVPR.2019.00752) |
| 20 | 3D-CVF: Generating Joint Camera and LiDAR Features Using Cross-view Spatial Feature Fusion for 3D Object Detection | Yoo, Jin Hyeok et al. | 2020 | [ECCV](https://doi.org/10.1007/978-3-030-58583-9_43) |
| 21 | FusionPainting: Multimodal Fusion with Adaptive Attention for 3D Object Detection | Xu, Shaoqing et al. | 2021 | [IEEE ITSC](https://doi.org/10.1109/ITSC48978.2021.9564951) |
| 22 | Dense Voxel Fusion for 3D Object Detection | Mahmoud, Anas; Hu, Jordan S. K.; Waslander, Steven L. | 2023 | [IEEE WACV](https://doi.org/10.1109/WACV56688.2023.00073) |
| 23 | CRN: Camera radar net for accurate, robust, efficient 3D perception | Kim, Youngseok and others | 2023 | [https://scholar.google.com/scholar?q=CRN+Camera+radar+net+accurate+robust+efficient+3D+perception+2023](https://scholar.google.com/scholar?q=CRN+Camera+radar+net+accurate+robust+efficient+3D+perception+2023) |
| 24 | TransCAR: Transformer-Based Camera-and-Radar Fusion for 3D Object Detection | Pang, Su; Morris, Daniel; Radha, Hayder | 2023 | [IEEE/RSJ IROS](https://doi.org/10.1109/IROS55552.2023.10341793) |
| 25 | DETR3D: 3D object detection from multi-view images via 3D-to-2D queries | Wang, Yue and others | 2021 | [https://scholar.google.com/scholar?q=DETR3D+3D+object+detection+multi-view+images+3D-to-2D+queries+2021](https://scholar.google.com/scholar?q=DETR3D+3D+object+detection+multi-view+images+3D-to-2D+queries+2021) |
| 26 | Lift, Splat, Shoot: Encoding Images from Arbitrary Camera Rigs by Implicitly Unprojecting to 3D | Philion, Jonah; Fidler, Sanja | 2020 | [https://scholar.google.com/scholar?q=Lift+Splat+Shoot+Encoding+Images+Arbitrary+Camera+Rigs+2020](https://scholar.google.com/scholar?q=Lift+Splat+Shoot+Encoding+Images+Arbitrary+Camera+Rigs+2020) |
| 27 | MVX-Net: Multimodal VoxelNet for 3D Object Detection | Sindagi, Vishwanath A.; Zhou, Yin; Tuzel, Oncel | 2019 | [IEEE ICRA](https://doi.org/10.1109/ICRA.2019.8794195) |
| 28 | A Novel Multi-Sensor Fusion Based Object Detection and Recognition Algorithm for Intelligent Assisted Driving | Liu, Tianbi et al. | 2021 | [IEEE Access](https://doi.org/10.1109/ACCESS.2021.3083503) |
| 29 | Deep learning for object detection and scene perception in self-driving cars: Survey, challenges, and open issues | Gupta, Abhishek et al. | 2021 | [Array](https://doi.org/10.1016/j.array.2021.100057) |
| 30 | Dense 3D Reconstruction of Building Scenes by AI-Based Camera–Lidar Fusion and Odometry | Trzeciak, Maciej; Brilakis, Ioannis | 2023 | [Journal of Computing in Civil Engineering](https://doi.org/10.1061/JCCEE5.CPENG-4909) |
| 31 | You Only Look Once: Unified, Real-Time Object Detection | Redmon, Joseph et al. | 2016 | [IEEE CVPR](https://doi.org/10.1109/CVPR.2016.91) |
| 32 | SSD: Single Shot MultiBox Detector | Liu, Wei et al. | 2016 | [https://scholar.google.com/scholar?q=SSD+Single+Shot+MultiBox+Detector+ECCV+2016](https://scholar.google.com/scholar?q=SSD+Single+Shot+MultiBox+Detector+ECCV+2016) |
| 33 | Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks | Ren, Shaoqing et al. | 2017 | [IEEE Trans. Pattern Anal. Mach. Intell.](https://doi.org/10.1109/TPAMI.2016.2577031) |
| 34 | U-Net: Convolutional networks for biomedical image segmentation | Ronneberger, Olaf; Fischer, Philipp; Brox, Thomas | 2015 | [https://scholar.google.com/scholar?q=U-Net+Convolutional+networks+biomedical+image+segmentation+2015](https://scholar.google.com/scholar?q=U-Net+Convolutional+networks+biomedical+image+segmentation+2015) |
| 35 | YOLOv4: Optimal speed and accuracy of object detection | Bochkovskiy, Alexey; Wang, Chien-Yao; Liao, Hong-Yuan Mark | 2020 | [https://scholar.google.com/scholar?q=YOLOv4+Optimal+speed+accuracy+object+detection+2020](https://scholar.google.com/scholar?q=YOLOv4+Optimal+speed+accuracy+object+detection+2020) |
| 36 | RCQFusion: Radar and Camera Sensor Fusion with Joint Quantization for Robust Object Detection | Lyu, Nana et al. | 2025 | [IEEE Transactions on Instrumentation and Measurement](https://doi.org/10.1109/TIM.2025.3618738) |
| 37 | MixedFusion: An Efficient Multimodal Data Fusion Framework for 3-D Object Detection and Tracking | Zhang, Cheng et al. | 2025 | [IEEE Trans. Neural Networks and Learning Systems](https://doi.org/10.1109/TNNLS.2023.3325527) |
| 38 | Cerberus: Accurate Real-Time Object Detection System under Adverse Weather Conditions via Multi-modal Fusion | Xing, Ling et al. | 2025 | [IEEE Internet of Things Journal](https://doi.org/10.1109/JIOT.2025.3616153) |
| 39 | A Transformer-Based Multimodal Object Detection System for Real-World Applications | Ikram, Sunnia et al. | 2025 | [IEEE Access](https://doi.org/10.1109/ACCESS.2025.3539569) |
| 40 | Efficient multimodal object detection via coordinate attention fusion for adverse environmental conditions | Zeng, Xiangjin et al. | 2025 | [Digital Signal Processing](https://doi.org/10.1016/j.dsp.2024.104873) |
| 41 | Developing 3-D Object Detection for Autonomous Driving: A Review | Wang, Yujing et al. | 2025 | [https://scholar.google.com/scholar?q=Developments+3D+object+detection+autonomous+driving+review+2025](https://scholar.google.com/scholar?q=Developments+3D+object+detection+autonomous+driving+review+2025) |
| 42 | A Survey of Deep Learning Applications to Autonomous Vehicle Control | Kuutti, Sampo et al. | 2021 | [IEEE Transactions on Intelligent Transportation Systems](https://doi.org/10.1109/TITS.2019.2962338) |
| 43 | UA-Fusion: Uncertainty-Aware Multimodal Data Fusion Framework for 3-D Object Detection | Shao, Zheng et al. | 2025 | [IEEE Transactions on Instrumentation and Measurement](https://doi.org/10.1109/TIM.2025.3548184) |
| 44 | FogFusion: Robust 3D object detection based on camera-LiDAR fusion for autonomous driving in foggy weather | Zhang, Bingli et al. | 2025 | [https://doi.org/10.1177/09544070251327229](https://doi.org/10.1177/09544070251327229) |

---

## Section IX – Localization & Mapping

| # | Title | Authors | Year | Link |
|---|-------|---------|------|------|
| 1 | GNSS/IMU/LiDAR fusion for vehicle localization in urban driving environments within a consensus framework | Gao, Letian; Xia, Xin; Zheng, Zhaoliang; Ma, Jiaqi | 2023 | [Mechanical Systems and Signal Processing](https://doi.org/10.1016/j.ymssp.2023.110862) |
| 2 | Multisensor Fusion for Vehicle-to-Vehicle Cooperative Localization With Object Detection and Point Cloud Matching | Gao, Letian; Xiang, Hao; Xia, Xin; Ma, Jiaqi | 2024 | [IEEE Sensors Journal](https://doi.org/10.1109/JSEN.2024.3365718) |
| 3 | Simultaneous Localization and Mapping: A Survey of Current Trends in Autonomous Driving | Bresson, Guillaume et al. | 2017 | [IEEE Transactions on Intelligent Vehicles](https://doi.org/10.1109/TIV.2017.2749181) |
| 4 | LiDAR-Based Sensor Fusion SLAM and Localization for Autonomous Driving Vehicles in Complex Scenarios | Dai, Kai et al. | 2023 | [Journal of Imaging](https://doi.org/10.3390/jimaging9020052) |
| 5 | Simultaneous localization and mapping (SLAM) for autonomous driving: Concept and analysis | Zheng, Shuyang et al. | 2023 | [https://scholar.google.com/scholar?q=Simultaneous+localization+mapping+SLAM+autonomous+driving+concept+analysis+2023](https://scholar.google.com/scholar?q=Simultaneous+localization+mapping+SLAM+autonomous+driving+concept+analysis+2023) |
| 6 | SLAM algorithms based on multi-sensor information fusion | Tao, Yu; Chen, Xin | 2021 | [https://scholar.google.com/scholar?q=SLAM+algorithms+multi-sensor+information+fusion+2021](https://scholar.google.com/scholar?q=SLAM+algorithms+multi-sensor+information+fusion+2021) |
| 7 | DLR-SLAM: Dynamic localization and reconstruction in dynamic environments using deep learning | Islam, Qadeer; Kim, Dohyung; Lee, Sungjin | 2025 | [https://scholar.google.com/scholar?q=DLR-SLAM+Dynamic+localization+reconstruction+deep+learning+2025](https://scholar.google.com/scholar?q=DLR-SLAM+Dynamic+localization+reconstruction+deep+learning+2025) |
| 8 | A Comprehensive Survey on High-Definition Map Generation and Maintenance | Asrat, Kaleab Taye; Cho, Hyung-Ju | 2024 | [ISPRS International Journal of Geo-Information](https://doi.org/10.3390/ijgi13070232) |
| 9 | A Survey on Map-Based Localization Techniques for Autonomous Vehicles | Chalvatzaras, Athanasios et al. | 2023 | [IEEE Transactions on Intelligent Vehicles](https://doi.org/10.1109/TIV.2022.3192102) |
| 10 | Visual simultaneous localization and mapping (VSLAM): A survey | Bala, Aya; Ismail, Adil; Ibrahim, Rachid; Smirani, Sana | 2022 | [https://scholar.google.com/scholar?q=Visual+simultaneous+localization+mapping+VSLAM+survey+2022](https://scholar.google.com/scholar?q=Visual+simultaneous+localization+mapping+VSLAM+survey+2022) |
| 11 | GPS-IMU Sensor Fusion for Reliable Autonomous Vehicle Position Estimation | Alaba, Simegnew Yihunie | 2024 | [https://api.semanticscholar.org/CorpusID:269761883](https://api.semanticscholar.org/CorpusID:269761883) |
| 12 | GNSS-IMU sensor fusion for autonomous vehicle navigation using UKF | Alaba, Simegnew Yihunie and others | 2024 | [https://scholar.google.com/scholar?q=GNSS-IMU+sensor+fusion+autonomous+vehicle+navigation+UKF+2024](https://scholar.google.com/scholar?q=GNSS-IMU+sensor+fusion+autonomous+vehicle+navigation+UKF+2024) |
| 13 | Multi-sensor fusion localization based on a light map for autonomous driving | Xia, Xin et al. | 2023 | [https://scholar.google.com/scholar?q=Multi-sensor+fusion+localization+light+map+autonomous+driving+2023+Xia](https://scholar.google.com/scholar?q=Multi-sensor+fusion+localization+light+map+autonomous+driving+2023+Xia) |
| 14 | Map-based localization method for autonomous vehicles using 3D-LIDAR | Wang, Levon; Zhang, Yi; Wang, Jun | 2017 | [https://scholar.google.com/scholar?q=Map-based+localization+autonomous+vehicles+3D-LIDAR+2017](https://scholar.google.com/scholar?q=Map-based+localization+autonomous+vehicles+3D-LIDAR+2017) |
| 15 | Probabilistic Semantic Mapping for Urban Autonomous Driving Applications | Paz, David et al. | 2020 | [https://scholar.google.com/scholar?q=Probabilistic+Semantic+Mapping+Urban+Autonomous+Driving+2020](https://scholar.google.com/scholar?q=Probabilistic+Semantic+Mapping+Urban+Autonomous+Driving+2020) |
| 16 | A comprehensive survey on multi-sensor information processing and fusion for BEV perception | Ping, Peng et al. | 2026 | [Information Fusion](https://doi.org/10.1016/j.inffus.2025.103653) |
| 17 | Integration of Multi-Sensor Fusion and Decision-Making Architecture for Autonomous Vehicles in Multi-Object Traffic Conditions | Nguyen, Hai Ngoc et al. | 2025 | [Sensors](https://doi.org/10.3390/s25227083) |
| 18 | A Comprehensive Review on Autonomous Navigation | Nahavandi, Saeid et al. | 2025 | [ACM Comput. Surv.](https://doi.org/10.1145/3727642) |

---

## Section X – Behavioral Prediction

| # | Title | Authors | Year | Link |
|---|-------|---------|------|------|
| 1 | Social LSTM: Human Trajectory Prediction in Crowded Spaces | Alahi, Alexandre et al. | 2016 | [IEEE CVPR](https://doi.org/10.1109/CVPR.2016.110) |
| 2 | Social GAN: Socially acceptable trajectories with generative adversarial networks | Gupta, Agrim et al. | 2018 | [https://scholar.google.com/scholar?q=Social+GAN+Socially+acceptable+trajectories+generative+adversarial+networks+2018](https://scholar.google.com/scholar?q=Social+GAN+Socially+acceptable+trajectories+generative+adversarial+networks+2018) |
| 3 | Convolutional Social Pooling for Vehicle Trajectory Prediction | Deo, Nachiket; Trivedi, Mohan M. | 2018 | [IEEE CVPRW](https://doi.org/10.1109/CVPRW.2018.00196) |
| 4 | V2VNet: Vehicle-to-Vehicle Communication for Joint Perception and Prediction | Wang, Tsun-Hsuan et al. | 2020 | [https://scholar.google.com/scholar?q=V2VNet+Vehicle-to-Vehicle+Communication+Joint+Perception+Prediction+ECCV+2020](https://scholar.google.com/scholar?q=V2VNet+Vehicle-to-Vehicle+Communication+Joint+Perception+Prediction+ECCV+2020) |
| 5 | EvolveGraph: Multi-agent trajectory prediction with dynamic relational reasoning | Li, Jiachen et al. | 2020 | [https://scholar.google.com/scholar?q=EvolveGraph+Multi-agent+trajectory+prediction+dynamic+relational+reasoning+2020](https://scholar.google.com/scholar?q=EvolveGraph+Multi-agent+trajectory+prediction+dynamic+relational+reasoning+2020) |
| 6 | Trajectron++: Dynamically-feasible trajectory forecasting with heterogeneous data | Salzmann, Tim et al. | 2020 | [https://scholar.google.com/scholar?q=Trajectron%2B%2B+Dynamically-feasible+trajectory+forecasting+heterogeneous+data+2020](https://scholar.google.com/scholar?q=Trajectron%2B%2B+Dynamically-feasible+trajectory+forecasting+heterogeneous+data+2020) |
| 7 | Stochastic Trajectory Prediction via Motion Indeterminacy Diffusion | Gu, Tianpei et al. | 2022 | [IEEE CVPR](https://doi.org/10.1109/CVPR52688.2022.01660) |
| 8 | Wayformer: Motion forecasting via simple and efficient attention networks | Nayakanti, Nigamaa et al. | 2023 | [https://scholar.google.com/scholar?q=Wayformer+Motion+forecasting+simple+efficient+attention+networks+2023](https://scholar.google.com/scholar?q=Wayformer+Motion+forecasting+simple+efficient+attention+networks+2023) |
| 9 | Query-centric trajectory prediction | Zhou, Zikang et al. | 2023 | [https://scholar.google.com/scholar?q=Query-centric+trajectory+prediction+CVPR+2023](https://scholar.google.com/scholar?q=Query-centric+trajectory+prediction+CVPR+2023) |
| 10 | A Survey on Motion Prediction of Pedestrians and Vehicles for Autonomous Driving | Gulzar, Mahir; Muhammad, Yar; Muhammad, Naveed | 2021 | [IEEE Access](https://doi.org/10.1109/ACCESS.2021.3118224) |
| 11 | A Review of Deep Learning-Based Vehicle Motion Prediction for Autonomous Driving | Huang, Renbo et al. | 2023 | [Sustainability](https://doi.org/10.3390/su152014716) |
| 12 | Behavioral Intention Prediction in Driving Scenes: A Survey | Fang, Jianwu et al. | 2024 | [IEEE Transactions on Intelligent Transportation Systems](https://doi.org/10.1109/TITS.2024.3374342) |
| 13 | Deep learning-based motion prediction leveraging autonomous driving datasets | Barrios, Francisco Alberto et al. | 2024 | [https://scholar.google.com/scholar?q=Deep+learning+motion+prediction+autonomous+driving+datasets+2024](https://scholar.google.com/scholar?q=Deep+learning+motion+prediction+autonomous+driving+datasets+2024) |
| 14 | Use of social interaction and intention to improve motion prediction within automated vehicle framework: A review | Benrachou, Djihed El et al. | 2022 | [https://scholar.google.com/scholar?q=social+interaction+intention+motion+prediction+automated+vehicle+2022](https://scholar.google.com/scholar?q=social+interaction+intention+motion+prediction+automated+vehicle+2022) |
| 15 | Vehicle trajectory prediction works, yet so what? | Bharilya, Vibhav; Kumar, Nikhil | 2024 | [https://scholar.google.com/scholar?q=Vehicle+trajectory+prediction+works+yet+so+what+2024](https://scholar.google.com/scholar?q=Vehicle+trajectory+prediction+works+yet+so+what+2024) |
| 16 | Interaction-Aware Decision-Making for Autonomous Vehicles | Chen, Yongli et al. | 2023 | [IEEE Transactions on Transportation Electrification](https://doi.org/10.1109/TTE.2023.3240454) |
| 17 | A comprehensive review of deep learning techniques for interaction-aware trajectory prediction in urban autonomous driving | Gomes, Iago Pachêco; Wolf, Denis Fernando | 2025 | [Neurocomputing](https://doi.org/10.1016/j.neucom.2025.131014) |
| 18 | Trajectory prediction methods for autonomous driving: A survey | Xing, Haoran and others | 2024 | [https://scholar.google.com/scholar?q=Trajectory+prediction+methods+autonomous+driving+survey+2024](https://scholar.google.com/scholar?q=Trajectory+prediction+methods+autonomous+driving+survey+2024) |
| 19 | Comparative analysis of trajectory forecasting models for autonomous driving | Raina, Sahil and others | 2025 | [https://scholar.google.com/scholar?q=Comparative+analysis+trajectory+forecasting+autonomous+driving+2025](https://scholar.google.com/scholar?q=Comparative+analysis+trajectory+forecasting+autonomous+driving+2025) |
| 20 | Trajectory prediction for autonomous driving: A comprehensive survey | Madjid Abdel, N. and others | 2025 | [https://scholar.google.com/scholar?q=Trajectory+prediction+autonomous+driving+comprehensive+survey+2025](https://scholar.google.com/scholar?q=Trajectory+prediction+autonomous+driving+comprehensive+survey+2025) |
| 21 | CooperRisk: A Driving Risk Quantification Pipeline with Multi-Agent Cooperative Perception and Prediction | Lei, Mingyue et al. | 2025 | [IEEE/RSJ IROS](https://doi.org/10.1109/IROS60139.2025.11246231) |
| 22 | MMTraP: Multi-Sensor Multi-Agent Trajectory Prediction in BEV | Sharma, Sushil et al. | 2025 | [IEEE Open Journal of Vehicular Technology](https://doi.org/10.1109/OJVT.2025.3574385) |
| 23 | Adaptive Multi-Agent Trajectory Prediction with Hierarchical Graph-Based Environment Fusion | Tian, Shihan et al. | 2024 | [https://doi.org/10.1109/MSN63567.2024.00137](https://doi.org/10.1109/MSN63567.2024.00137) |
| 24 | Diffusion Models for Intelligent Transportation Systems: A Survey | Peng, Mingxing et al. | 2025 | [IEEE Transactions on Intelligent Transportation Systems](https://doi.org/10.1109/TITS.2025.3613178) |

---

## Section XI – Robustness & Uncertainty Quantification

| # | Title | Authors | Year | Link |
|---|-------|---------|------|------|
| 1 | Seeing Through Fog Without Seeing Fog: Deep Multimodal Sensor Fusion in Unseen Adverse Weather | Bijelic, Mario et al. | 2020 | [https://scholar.google.com/scholar?q=Seeing+Through+Fog+Without+Seeing+Fog+Deep+Multimodal+Sensor+Fusion+2020](https://scholar.google.com/scholar?q=Seeing+Through+Fog+Without+Seeing+Fog+Deep+Multimodal+Sensor+Fusion+2020) |
| 2 | Robust-FusionNet: Deep Multimodal Sensor Fusion for 3-D Object Detection Under Severe Weather Conditions | Zhang, Cheng et al. | 2022 | [IEEE Transactions on Instrumentation and Measurement](https://doi.org/10.1109/TIM.2022.3191724) |
| 3 | UA-Fusion: Uncertainty-Aware Multimodal Data Fusion Framework for 3-D Object Detection | Shao, Zheng et al. | 2025 | [IEEE Transactions on Instrumentation and Measurement](https://doi.org/10.1109/TIM.2025.3548184) |
| 4 | Uncertainty quantification for safe and reliable autonomous vehicles: A review | Wang, Kai et al. | 2025 | [https://scholar.google.com/scholar?q=Uncertainty+quantification+safe+reliable+autonomous+vehicles+review+2025](https://scholar.google.com/scholar?q=Uncertainty+quantification+safe+reliable+autonomous+vehicles+review+2025) |
| 5 | Benchmarking robustness of AI-enabled multi-sensor fusion systems | Gao, Xiang et al. | 2023 | [https://scholar.google.com/scholar?q=Benchmarking+robustness+AI-enabled+multi-sensor+fusion+systems+2023](https://scholar.google.com/scholar?q=Benchmarking+robustness+AI-enabled+multi-sensor+fusion+systems+2023) |
| 6 | Anomaly Detection in Connected and Autonomous Vehicles: A Survey | Baccari, Sihem et al. | 2024 | [IEEE Access](https://doi.org/10.1109/ACCESS.2024.3361829) |
| 7 | Multi-sensor fault detection, identification, isolation and health forecasting for autonomous vehicles | Safavi, Saeed et al. | 2021 | [https://scholar.google.com/scholar?q=Multi-sensor+fault+detection+identification+isolation+health+forecasting+autonomous+vehicles+2021](https://scholar.google.com/scholar?q=Multi-sensor+fault+detection+identification+isolation+health+forecasting+autonomous+vehicles+2021) |
| 8 | A fault diagnosis framework for autonomous vehicles with sensor self-diagnosis | Min, Haitao et al. | 2023 | [https://scholar.google.com/scholar?q=fault+diagnosis+framework+autonomous+vehicles+sensor+self-diagnosis+2023](https://scholar.google.com/scholar?q=fault+diagnosis+framework+autonomous+vehicles+sensor+self-diagnosis+2023) |
| 9 | Fault detection and diagnosis in autonomous vehicles: A comprehensive survey | Mahmood, Amjad | 2025 | [https://scholar.google.com/scholar?q=Fault+detection+diagnosis+autonomous+vehicles+comprehensive+survey+2025](https://scholar.google.com/scholar?q=Fault+detection+diagnosis+autonomous+vehicles+comprehensive+survey+2025) |
| 10 | Scalable fail-degraded systems for autonomous vehicles: A survey | Hossam, Ahmed et al. | 2025 | [https://scholar.google.com/scholar?q=Scalable+fail-degraded+systems+autonomous+vehicles+survey+2025](https://scholar.google.com/scholar?q=Scalable+fail-degraded+systems+autonomous+vehicles+survey+2025) |
| 11 | Fault tolerance and fallback strategies in connected and automated vehicles | Rodríguez-Arozamena, M. et al. | 2025 | [https://scholar.google.com/scholar?q=Fault+tolerance+fallback+strategies+connected+automated+vehicles+2025](https://scholar.google.com/scholar?q=Fault+tolerance+fallback+strategies+connected+automated+vehicles+2025) |
| 12 | Resilient electrical/electronic architectures for automated driving: A survey | Kahlert, Marcus et al. | 2024 | [https://scholar.google.com/scholar?q=Resilient+electrical+electronic+architectures+automated+driving+survey+2024](https://scholar.google.com/scholar?q=Resilient+electrical+electronic+architectures+automated+driving+survey+2024) |
| 13 | Robust Physical-World Attacks on Deep Learning Visual Classification | Eykholt, Kevin et al. | 2018 | [IEEE CVPR](https://doi.org/10.1109/CVPR.2018.00175) |
| 14 | Deep Neural Networks are Easily Fooled: High Confidence Predictions for Unrecognizable Images | Nguyen, Anh; Yosinski, Jason; Clune, Jeff | 2015 | [IEEE CVPR](https://doi.org/10.1109/CVPR.2015.7298640) |
| 15 | AdvHat: Real-World Adversarial Attack on ArcFace Face ID System | Komkov, Stepan; Petiushko, Aleksandr | 2021 | [https://doi.org/10.1109/ICPR48806.2021.9412236](https://doi.org/10.1109/ICPR48806.2021.9412236) |
| 16 | Physically Realizable Adversarial Examples for LiDAR Object Detection | Tu, James et al. | 2021 | [https://doi.org/10.1109/ICCV48922.2021.00765](https://doi.org/10.1109/ICCV48922.2021.00765) |
| 17 | Adversarial Attacks and Defenses in Deep Learning | Ren, Kui et al. | 2020 | [Engineering](https://doi.org/10.1016/j.eng.2019.12.012) |
| 18 | Why deep-learning AIs are so easy to fool | Heaven, Douglas | 2019 | [Nature](https://doi.org/10.1038/d41586-019-03013-5) |
| 19 | Toward ensuring safety for autonomous driving perception | Sun, Changsheng et al. | 2024 | [https://scholar.google.com/scholar?q=Toward+ensuring+safety+autonomous+driving+perception+2024](https://scholar.google.com/scholar?q=Toward+ensuring+safety+autonomous+driving+perception+2024) |
| 20 | Object Detection in Adverse Weather for Autonomous Vehicles Based on Sensor Fusion and Incremental Learning | Su, Huiping et al. | 2024 | [IEEE Transactions on Instrumentation and Measurement](https://doi.org/10.1109/TIM.2024.3472860) |
| 21 | Fault injection framework for autonomous vehicles using CARLA and Autoware | Mato, F. et al. | 2025 | [https://scholar.google.com/scholar?q=Fault+injection+framework+autonomous+vehicles+CARLA+Autoware+2025](https://scholar.google.com/scholar?q=Fault+injection+framework+autonomous+vehicles+CARLA+Autoware+2025) |
| 22 | A Novel Multiobject Tracking Framework Based on Multisensor Data Fusion for Autonomous Driving in Adverse Weather Environments | Han, Liuyang et al. | 2025 | [IEEE Sensors Journal](https://doi.org/10.1109/JSEN.2025.3550506) |

---

## Section XII – Sim-to-Real Transfer

| # | Title | Authors | Year | Link |
|---|-------|---------|------|------|
| 1 | The OpenCDA Open-Source Ecosystem for Cooperative Driving Automation Research | Xu, Runsheng et al. | 2023 | [IEEE Transactions on Intelligent Vehicles](https://doi.org/10.1109/TIV.2023.3244948) |
| 2 | How Simulation Helps Autonomous Driving: A Survey of Sim2real, Digital Twins, and Parallel Intelligence | Hu, Xuemin et al. | 2024 | [IEEE Transactions on Intelligent Vehicles](https://doi.org/10.1109/TIV.2023.3312777) |
| 3 | Sim-to-real transfer in robotics: Addressing the gap between simulation and real-world performance | Chukwurah, Nnamdi et al. | 2024 | [https://scholar.google.com/scholar?q=Sim-to-real+transfer+robotics+simulation+real-world+performance+2024](https://scholar.google.com/scholar?q=Sim-to-real+transfer+robotics+simulation+real-world+performance+2024) |
| 4 | Sim-to-real transfer and reality gap modeling in model predictive control for autonomous driving | García Daza, Ivan et al. | 2023 | [https://scholar.google.com/scholar?q=Sim-to-real+transfer+reality+gap+model+predictive+control+autonomous+driving+2023](https://scholar.google.com/scholar?q=Sim-to-real+transfer+reality+gap+model+predictive+control+autonomous+driving+2023) |
| 5 | Mind the gap! A study on the transferability of virtual versus physical-world testing of autonomous driving systems | Stocco, Andrea et al. | 2023 | [https://scholar.google.com/scholar?q=Mind+gap+transferability+virtual+physical+testing+autonomous+driving+2023](https://scholar.google.com/scholar?q=Mind+gap+transferability+virtual+physical+testing+autonomous+driving+2023) |
| 6 | On the quality of sim2real image translation for driving | Lambertenghi, Carlo S.; Stocco, Andrea | 2024 | [https://scholar.google.com/scholar?q=quality+sim2real+image+translation+driving+2024](https://scholar.google.com/scholar?q=quality+sim2real+image+translation+driving+2024) |
| 7 | Parallel learning: Overview and perspective for computational learning across syn2real and sim2real | Miao, Qiguang et al. | 2023 | [https://scholar.google.com/scholar?q=Parallel+learning+overview+syn2real+sim2real+2023](https://scholar.google.com/scholar?q=Parallel+learning+overview+syn2real+sim2real+2023) |
| 8 | Sim2Real transfer learning for object detection and segmentation using StyleGAN-based data augmentation | Ulhas, Sriram Sravan et al. | 2024 | [https://scholar.google.com/scholar?q=Sim2Real+transfer+learning+object+detection+StyleGAN+data+augmentation+2024](https://scholar.google.com/scholar?q=Sim2Real+transfer+learning+object+detection+StyleGAN+data+augmentation+2024) |
| 9 | Domain Adaptive Object Detection for Autonomous Driving under Foggy Weather | Li, Jinlong et al. | 2023 | [IEEE WACV](https://doi.org/10.1109/WACV56688.2023.00068) |
| 10 | Digital twin technology for intelligent vehicles and transportation systems: A state-of-the-art review | Gu, Xiaolin et al. | 2026 | [https://scholar.google.com/scholar?q=Digital+twin+technology+intelligent+vehicles+transportation+systems+2026](https://scholar.google.com/scholar?q=Digital+twin+technology+intelligent+vehicles+transportation+systems+2026) |
| 11 | CDA.AI for OpenCDA: AI pathways for cooperative driving automation research | Han, Xu et al. | 2025 | [Artificial Intelligence for Transportation](https://doi.org/10.1016/j.ait.2025.100002) |
| 12 | A survey of foundation models for autonomous driving | Gao, Haoyong; Liang, Xiaomin; Ding, Zhigang | 2025 | [https://scholar.google.com/scholar?q=survey+foundation+models+autonomous+driving+2025](https://scholar.google.com/scholar?q=survey+foundation+models+autonomous+driving+2025) |

---

## Section XIII – Cooperative V2X Perception

| # | Title | Authors | Year | Link |
|---|-------|---------|------|------|
| 1 | OPV2V: An Open Benchmark Dataset and Fusion Pipeline for Perception with Vehicle-to-Vehicle Communication | Xu, Runsheng et al. | 2022 | [IEEE ICRA](https://doi.org/10.1109/ICRA46639.2022.9812038) |
| 2 | V2X-ViT: Vehicle-to-Everything Cooperative Perception with Vision Transformer | Xu, Runsheng et al. | 2022 | [ECCV](https://doi.org/10.1007/978-3-031-19842-7_7) |
| 3 | V2XP-ASG: Generating Adversarial Scenes for Vehicle-to-Everything Perception | Xiang, Hao et al. | 2023 | [IEEE ICRA](https://doi.org/10.1109/ICRA48891.2023.10161384) |
| 4 | HYDRO-3D: Hybrid Object Detection and Tracking for Cooperative Perception Using 3D LiDAR | Meng, Zonglin et al. | 2023 | [IEEE Transactions on Intelligent Vehicles](https://doi.org/10.1109/TIV.2023.3282567) |
| 5 | Cooper: Cooperative Perception for Connected Autonomous Vehicles Based on 3D Point Clouds | Chen, Qi et al. | 2019 | [https://doi.org/10.1109/ICDCS.2019.00058](https://doi.org/10.1109/ICDCS.2019.00058) |
| 6 | F-Cooper: Feature Based Cooperative Perception for Autonomous Vehicle Edge Computing System Using 3D Point Clouds | Chen, Q. et al. | 2019 | [https://scholar.google.com/scholar?q=F-Cooper+Feature+Based+Cooperative+Perception+Autonomous+Vehicle+Edge+Computing+2019](https://scholar.google.com/scholar?q=F-Cooper+Feature+Based+Cooperative+Perception+Autonomous+Vehicle+Edge+Computing+2019) |
| 7 | V2VNet: Vehicle-to-Vehicle Communication for Joint Perception and Prediction | Wang, Tsun-Hsuan et al. | 2020 | [ECCV](https://scholar.google.com/scholar?q=V2VNet+Vehicle-to-Vehicle+Communication+Joint+Perception+Prediction+ECCV+2020) |
| 8 | Keypoints-Based Deep Feature Fusion for Cooperative Vehicle Detection of Autonomous Driving | Yuan, Yunshuang; Cheng, Hao; Sester, Monika | 2022 | [IEEE Robotics and Automation Letters](https://doi.org/10.1109/LRA.2022.3143299) |
| 9 | Cooperative LIDAR Object Detection via Feature Sharing in Deep Networks | Marvasti, Ehsan Emad et al. | 2020 | [https://doi.org/10.1109/VTC2020-Fall49728.2020.9348723](https://doi.org/10.1109/VTC2020-Fall49728.2020.9348723) |
| 10 | V2X-Sim: Multi-Agent Collaborative Perception Dataset and Benchmark for Autonomous Driving | Li, Yiming et al. | 2022 | [https://doi.org/10.1109/LRA.2022.3192802](https://doi.org/10.1109/LRA.2022.3192802) |
| 11 | CooperFuse: A Real-Time Cooperative Perception Fusion Framework | Zheng, Zhaoliang et al. | 2024 | [IEEE Intelligent Vehicles Symposium](https://doi.org/10.1109/IV55156.2024.10588758) |
| 12 | CooPre: Cooperative Pretraining for V2X Cooperative Perception | Zhao, Seth Z. et al. | 2025 | [IEEE/RSJ IROS](https://doi.org/10.1109/IROS60139.2025.11246787) |
| 13 | V2XPnP: Vehicle-to-Everything Spatio-Temporal Fusion for Multi-Agent Perception and Prediction | Zhou, Zewei et al. | 2025 | [arXiv](http://arxiv.org/abs/2412.01812) |
| 14 | HM-ViT: Hetero-modal Vehicle-to-Vehicle Cooperative Perception with Vision Transformer | Xiang, Hao; Xu, Runsheng; Ma, Jiaqi | 2023 | [https://github.com/XHwind/HM-ViT](https://github.com/XHwind/HM-ViT) |
| 15 | Analyzing Infrastructure LiDAR Placement with Realistic LiDAR Simulation Library | Cai, Xinyu et al. | 2025 | [https://doi.org/10.1109/ICRA48891.2023.10161027](https://doi.org/10.1109/ICRA48891.2023.10161027) |
| 16 | Infrastructure-Based Object Detection and Tracking for Cooperative Driving Automation: A Survey | Bai, Zhengwei et al. | 2022 | [https://doi.org/10.1109/IV51971.2022.9827461](https://doi.org/10.1109/IV51971.2022.9827461) |
| 17 | DAIR-V2X: A large-scale dataset for vehicle-infrastructure cooperative 3D object detection | Yu, Haibao et al. | 2022 | [https://scholar.google.com/scholar?q=DAIR-V2X+large-scale+dataset+vehicle-infrastructure+cooperative+3D+object+detection+2022](https://scholar.google.com/scholar?q=DAIR-V2X+large-scale+dataset+vehicle-infrastructure+cooperative+3D+object+detection+2022) |
| 18 | V2I based environment perception for autonomous vehicles at intersections | Duan, Xuting et al. | 2021 | [https://doi.org/10.23919/JCC.2021.07.001](https://doi.org/10.23919/JCC.2021.07.001) |
| 19 | π-Learner: A Lifelong Roadside Learning Framework for Infrastructure Augmented Autonomous Driving | Zhang, Kunai et al. | 2022 | [https://doi.org/10.1109/MC.2022.3150308](https://doi.org/10.1109/MC.2022.3150308) |
| 20 | Cooperative Perception Technology of Autonomous Driving in the Internet of Vehicles Environment: A Review | Cui, Guangzhen et al. | 2022 | [Sensors](https://doi.org/10.3390/s22155535) |
| 21 | A review on cooperative perception and control supported infrastructure-vehicle system | Yu, Guizhen et al. | 2022 | [https://scholar.google.com/scholar?q=review+cooperative+perception+control+infrastructure-vehicle+system+2022](https://scholar.google.com/scholar?q=review+cooperative+perception+control+infrastructure-vehicle+system+2022) |
| 22 | Exploring shared perception and control in cooperative vehicle-intersection systems: A review | Yazdani Bejarbaneh, Erfan et al. | 2024 | [https://scholar.google.com/scholar?q=Exploring+shared+perception+control+cooperative+vehicle-intersection+2024](https://scholar.google.com/scholar?q=Exploring+shared+perception+control+cooperative+vehicle-intersection+2024) |
| 23 | Enhancements of V2X communication in support of cooperative autonomous driving | Hobert, Laurens et al. | 2015 | [IEEE Communications Magazine](https://doi.org/10.1109/MCOM.2015.7355568) |
| 24 | Review on V2X, I2X, and P2X Communications and Their Applications: A Comprehensive Analysis over Time | Lozano Domínguez, José Manuel; Mateo Sanguino, Tomás Jesús | 2019 | [Sensors](https://doi.org/10.3390/s19122756) |
| 25 | Analysis of periodic broadcast message for DSRC systems under high-density vehicle environments | Song, Yoo S.; Lee, Shin K. | 2017 | [https://doi.org/10.1109/ICTC.2017.8190839](https://doi.org/10.1109/ICTC.2017.8190839) |
| 26 | Enhanced 5G V2X Services Using Sidelink Device-to-Device Communications | Bonjorn, N. et al. | 2018 | [https://scholar.google.com/scholar?q=Enhanced+5G+V2X+Services+Sidelink+Device-to-Device+Communications+2018](https://scholar.google.com/scholar?q=Enhanced+5G+V2X+Services+Sidelink+Device-to-Device+Communications+2018) |
| 27 | Road side unit deployment: A density-based approach | Barrachina, Javier et al. | 2013 | [IEEE Intelligent Transportation Systems Magazine](https://doi.org/10.1109/MITS.2013.2253159) |
| 28 | Roadside Unit Deployment in Internet of Vehicles Systems: A Survey | Guerna, Abderrahim; Bitam, Salim; Calafate, Carlos T. | 2022 | [Sensors](https://doi.org/10.3390/s22093190) |
| 29 | Intelligent Roadside Unit Deployment in Vehicular Network | Xu, Xiangyu et al. | 2021 | [IEEE EIT](https://doi.org/10.1109/EIT51626.2021.9491873) |
| 30 | Smart Cities V2I Cloud based Infrastructure using Road Side Units | Omar, Tamer et al. | 2021 | [https://doi.org/10.5220/0010469402700277](https://doi.org/10.5220/0010469402700277) |
| 31 | Design and field experimentation of a cooperative ITS architecture based on distributed RSUs | Moreno, Asier et al. | 2016 | [Sensors](https://doi.org/10.3390/s16071147) |
| 32 | MTRCP: Multimodal Two-Level Fusion Architecture for Roadside Cooperative Perception | Xiang, Chao et al. | 2025 | [IEEE Intelligent Transportation Systems Magazine](https://doi.org/10.1109/MITS.2025.3565617) |
| 33 | Infrastructure assisted autonomous driving: Research, challenges, and opportunities | George, R. et al. | 2025 | [https://scholar.google.com/scholar?q=Infrastructure+assisted+autonomous+driving+research+challenges+2025](https://scholar.google.com/scholar?q=Infrastructure+assisted+autonomous+driving+research+challenges+2025) |
| 34 | Vehicle-to-everything cooperative perception for autonomous driving | Huang, T. et al. | 2025 | [https://scholar.google.com/scholar?q=Vehicle-to-everything+cooperative+perception+autonomous+driving+2025](https://scholar.google.com/scholar?q=Vehicle-to-everything+cooperative+perception+autonomous+driving+2025) |
| 35 | Cooperative perception for automated driving: A survey of algorithms | Wei, Chuheng and others | 2025 | [https://scholar.google.com/scholar?q=Cooperative+perception+automated+driving+survey+algorithms+2025](https://scholar.google.com/scholar?q=Cooperative+perception+automated+driving+survey+algorithms+2025) |
| 36 | On the Integration of Enabling Wireless Technologies and Sensor Fusion for Next-Generation Connected and Autonomous Vehicles | Butt, Faran Awais et al. | 2022 | [IEEE Access](https://doi.org/10.1109/ACCESS.2022.3145972) |
| 37 | Securing Vehicle-to-Everything (V2X) Communication Platforms | Hasan, Monowar et al. | 2020 | [IEEE Transactions on Intelligent Vehicles](https://doi.org/10.1109/TIV.2020.2994706) |
| 38 | A survey on cooperative perception in autonomous driving | Xiang, Chao and others | 2023 | [https://scholar.google.com/scholar?q=survey+cooperative+perception+autonomous+driving+2023+Xiang](https://scholar.google.com/scholar?q=survey+cooperative+perception+autonomous+driving+2023+Xiang) |
| 39 | V2V4Real: A Real-world Large-scale Dataset for Vehicle-to-Vehicle Cooperative Perception | Xu, Runsheng et al. | 2023 | [https://thudair.baai.ac.cn/index](https://thudair.baai.ac.cn/index) |
| 40 | Reliability-Aware Joint Optimization for Cooperative Vehicular Communication and Computing | Han, Xu et al. | 2021 | [IEEE Transactions on Intelligent Transportation Systems](https://doi.org/10.1109/TITS.2020.3038558) |
| 41 | Traffic Regulation-aware Path Planning with Regulation Databases and Vision-Language Models | Han, Xu et al. | 2025 | [arXiv](http://arxiv.org/abs/2503.09024) |

---

## Section XIV – Adverse-Condition Operation

| # | Title | Authors | Year | Link |
|---|-------|---------|------|------|
| 1 | A Neural network approach to visibility range estimation under foggy weather conditions | Chaabani, Hazar et al. | 2017 | [Procedia Computer Science](https://doi.org/10.1016/j.procs.2017.08.304) |
| 2 | Estimating meteorological visibility range under foggy weather conditions: A deep learning approach | Chaabani, Hazar et al. | 2018 | [Procedia Computer Science](https://doi.org/10.1016/j.procs.2018.10.139) |
| 3 | Image-Based Visibility Estimation Algorithm for Intelligent Transportation Systems | Yang, Li et al. | 2018 | [IEEE Access](https://doi.org/10.1109/ACCESS.2018.2884225) |
| 4 | Visibility Estimation Based on Weakly Supervised Learning under Discrete Label Distribution | Yan, Qing et al. | 2023 | [Sensors](https://doi.org/10.3390/s23239390) |
| 5 | Survey on LiDAR Perception in Adverse Weather Conditions | Dreissig, Mariella et al. | 2023 | [https://doi.org/10.1109/IV55152.2023.10186539](https://doi.org/10.1109/IV55152.2023.10186539) |
| 6 | Deep Camera–Radar Fusion with an Attention Framework for Autonomous Vehicle Vision in Foggy Weather Conditions | Ogunrinde, Isaac; Bernadin, Shonda | 2023 | [Sensors](https://doi.org/10.3390/s23146255) |
| 7 | TransFusion: Multi-Modal Robust Fusion for 3D Object Detection in Foggy Weather Based on Spatial Vision Transformer | Zhang, Cheng et al. | 2024 | [IEEE Transactions on Intelligent Transportation Systems](https://doi.org/10.1109/TITS.2024.3420432) |
| 8 | Vehicle Detection in Adverse Weather: A Multi-Head Attention Approach with Multimodal Fusion | Tabassum, Nujhat; El-Sharkawy, Mohamed | 2024 | [Journal of Low Power Electronics and Applications](https://doi.org/10.3390/jlpea14020023) |
| 9 | Yolov4-based hybrid feature enhancement network with robust object detection under adverse weather conditions | Patil, Shankar M. et al. | 2024 | [Signal, Image and Video Processing](https://doi.org/10.1007/s11760-024-03068-6) |
| 10 | Object Detection in Adverse Weather for Autonomous Vehicles Based on Sensor Fusion and Incremental Learning | Su, Huiping et al. | 2024 | [IEEE Transactions on Instrumentation and Measurement](https://doi.org/10.1109/TIM.2024.3472860) |
| 11 | ContextualFusion: Context-Based Multi-Sensor Fusion for 3D Object Detection in Adverse Operating Conditions | Sural, Shounak et al. | 2024 | [https://doi.org/10.1109/IV55156.2024.10588584](https://doi.org/10.1109/IV55156.2024.10588584) |
| 12 | Object Detection in Autonomous Vehicles under Adverse Weather: A Review of Traditional and Deep Learning Approaches | Tahir, Noor Ul Ain et al. | 2024 | [Algorithms](https://doi.org/10.3390/a17030103) |
| 13 | Lightweight Thermal Super-Resolution and Object Detection for Robust Perception in Adverse Weather Conditions | Shyam, Pranjay; Yoo, HyunJin | 2024 | [https://doi.org/10.1109/WACV57701.2024.00730](https://doi.org/10.1109/WACV57701.2024.00730) |
| 14 | Improving Autonomous Vehicle Cognitive Robustness in Extreme Weather With Deep Learning and Thermal Camera Fusion | Nawaz, Mehmood et al. | 2025 | [IEEE Open Journal of Vehicular Technology](https://doi.org/10.1109/OJVT.2025.3529495) |
| 15 | The impact of adverse weather conditions on autonomous vehicles | Zang, S. et al. | 2019 | [https://scholar.google.com/scholar?q=impact+adverse+weather+conditions+autonomous+vehicles+2019+Zang](https://scholar.google.com/scholar?q=impact+adverse+weather+conditions+autonomous+vehicles+2019+Zang) |
| 16 | Perception and sensing for autonomous vehicles under adverse weather conditions: A survey | Zhang, Y.; Carballo, A.; Yang, H.; Takeda, K. | 2023 | [https://scholar.google.com/scholar?q=Perception+sensing+autonomous+vehicles+adverse+weather+conditions+survey+2023](https://scholar.google.com/scholar?q=Perception+sensing+autonomous+vehicles+adverse+weather+conditions+survey+2023) |
| 17 | The perception system of intelligent ground vehicles in all weather conditions: A systematic literature review | Mohammed, A. S. et al. | 2020 | [https://scholar.google.com/scholar?q=perception+system+intelligent+ground+vehicles+all+weather+conditions+systematic+review+2020](https://scholar.google.com/scholar?q=perception+system+intelligent+ground+vehicles+all+weather+conditions+systematic+review+2020) |
| 18 | How Do Weather Events Affect Roads? | Federal Highway Administration | 2025 | [https://ops.fhwa.dot.gov/weather/roadimpact.htm](https://ops.fhwa.dot.gov/weather/roadimpact.htm) |
| 19 | Recommendation ITU-R P.838-3: Specific Attenuation Model for Rain for Use in Prediction Methods | ITU | 2005 | [https://scholar.google.com/scholar?q=ITU-R+P.838-3+Specific+Attenuation+Model+Rain+2005](https://scholar.google.com/scholar?q=ITU-R+P.838-3+Specific+Attenuation+Model+Rain+2005) |
| 20 | Recommendation ITU-R P.840: Attenuation Due to Clouds and Fog | ITU | 2019 | [https://scholar.google.com/scholar?q=ITU-R+P.840+Attenuation+Due+Clouds+Fog+2019](https://scholar.google.com/scholar?q=ITU-R+P.840+Attenuation+Due+Clouds+Fog+2019) |
| 21 | Fog attenuation prediction for optical and infrared waves | Naboulsi, M. A.; Sizun, H.; de Fornel, F. | 2004 | [https://scholar.google.com/scholar?q=Fog+attenuation+prediction+optical+infrared+waves+2004](https://scholar.google.com/scholar?q=Fog+attenuation+prediction+optical+infrared+waves+2004) |
| 22 | FogFusion: Robust 3D object detection based on camera-LiDAR fusion for autonomous driving in foggy weather | Zhang, Bingli et al. | 2025 | [https://doi.org/10.1177/09544070251327229](https://doi.org/10.1177/09544070251327229) |
| 23 | Enhancing Object Detection in Adverse Weather Conditions through Entropy and Guided Multimodal Fusion | Zhang, Zhenrong | 2024 | [https://link.springer.com/conference/accv](https://link.springer.com/conference/accv) |
| 24 | Evaluating connected vehicle-based weather responsive management strategies using weather-sensitive microscopic simulation | Jiang, Qinhua et al. | 2023 | [https://doi.org/10.1080/15472450.2021.1990052](https://doi.org/10.1080/15472450.2021.1990052) |
| 25 | A A Novel Multiobject Tracking Framework Based on Multisensor Data Fusion for Autonomous Driving in Adverse Weather Environments | Han, Liuyang et al. | 2025 | [IEEE Sensors Journal](https://doi.org/10.1109/JSEN.2025.3550506) |

---

## Section XV – Benchmarking Infrastructure

| # | Title | Authors | Year | Link |
|---|-------|---------|------|------|
| 1 | Are we ready for autonomous driving? The KITTI vision benchmark suite | Geiger, Andreas; Lenz, Philip; Urtasun, Raquel | 2012 | [IEEE CVPR](https://doi.org/10.1109/CVPR.2012.6248074) |
| 2 | nuScenes: A Multimodal Dataset for Autonomous Driving | Caesar, Holger et al. | 2020 | [IEEE CVPR](https://doi.org/10.1109/CVPR42600.2020.01164) |
| 3 | Scalability in Perception for Autonomous Driving: Waymo Open Dataset | Sun, Pei et al. | 2020 | [IEEE CVPR](https://doi.org/10.1109/CVPR42600.2020.00252) |
| 4 | Argoverse: 3D Tracking and Forecasting With Rich Maps | Chang, Ming-Fang et al. | 2019 | [IEEE CVPR](https://doi.org/10.1109/CVPR.2019.00895) |
| 5 | Argoverse 2: Next generation datasets for self-driving perception and forecasting | Wilson, Benjamin et al. | 2023 | [https://scholar.google.com/scholar?q=Argoverse+2+Next+generation+datasets+self-driving+perception+forecasting+2023](https://scholar.google.com/scholar?q=Argoverse+2+Next+generation+datasets+self-driving+perception+forecasting+2023) |
| 6 | MS-COCO: Common objects in context | Lin, Tsung-Yi et al. | 2014 | [https://scholar.google.com/scholar?q=MS-COCO+Common+objects+context+ECCV+2014](https://scholar.google.com/scholar?q=MS-COCO+Common+objects+context+ECCV+2014) |
| 7 | The Pascal visual object classes (VOC) challenge | Everingham, Mark et al. | 2010 | [https://scholar.google.com/scholar?q=Pascal+visual+object+classes+VOC+challenge+2010](https://scholar.google.com/scholar?q=Pascal+visual+object+classes+VOC+challenge+2010) |
| 8 | K-Radar: 4D radar object detection for autonomous driving in various weather conditions | Paek, Dong-Hee et al. | 2022 | [https://scholar.google.com/scholar?q=K-Radar+4D+radar+object+detection+autonomous+driving+weather+conditions+2022](https://scholar.google.com/scholar?q=K-Radar+4D+radar+object+detection+autonomous+driving+weather+conditions+2022) |
| 9 | Multi-class road user detection with 3+1D radar in the View-of-Delft dataset | Palffy, Andras et al. | 2022 | [https://scholar.google.com/scholar?q=Multi-class+road+user+detection+radar+View-of-Delft+dataset+2022](https://scholar.google.com/scholar?q=Multi-class+road+user+detection+radar+View-of-Delft+dataset+2022) |
| 10 | RadarScenes: A real-world radar point cloud data set for automotive applications | Schumann, Ole et al. | 2021 | [https://scholar.google.com/scholar?q=RadarScenes+real-world+radar+point+cloud+data+set+automotive+2021](https://scholar.google.com/scholar?q=RadarScenes+real-world+radar+point+cloud+data+set+automotive+2021) |
| 11 | Boreas: A multi-season autonomous driving dataset | Burnett, Keenan et al. | 2023 | [https://scholar.google.com/scholar?q=Boreas+multi-season+autonomous+driving+dataset+2023](https://scholar.google.com/scholar?q=Boreas+multi-season+autonomous+driving+dataset+2023) |
| 12 | BDD100K: A diverse driving dataset for heterogeneous multitask learning | Yu, Fisher et al. | 2020 | [https://scholar.google.com/scholar?q=BDD100K+diverse+driving+dataset+heterogeneous+multitask+learning+2020](https://scholar.google.com/scholar?q=BDD100K+diverse+driving+dataset+heterogeneous+multitask+learning+2020) |
| 13 | One million scenes for autonomous driving: ONCE dataset | Mao, Jiageng et al. | 2021 | [https://scholar.google.com/scholar?q=One+million+scenes+autonomous+driving+ONCE+dataset+2021](https://scholar.google.com/scholar?q=One+million+scenes+autonomous+driving+ONCE+dataset+2021) |
| 14 | The ApolloScape dataset for autonomous driving | Huang, Xinyu et al. | 2019 | [https://scholar.google.com/scholar?q=ApolloScape+dataset+autonomous+driving+2019](https://scholar.google.com/scholar?q=ApolloScape+dataset+autonomous+driving+2019) |
| 15 | V2X-Sim: Multi-Agent Collaborative Perception Dataset and Benchmark for Autonomous Driving | Li, Yiming et al. | 2022 | [https://doi.org/10.1109/LRA.2022.3192802](https://doi.org/10.1109/LRA.2022.3192802) |
| 16 | DAIR-V2X: A large-scale dataset for vehicle-infrastructure cooperative 3D object detection | Yu, Haibao et al. | 2022 | [https://scholar.google.com/scholar?q=DAIR-V2X+large-scale+dataset+vehicle-infrastructure+cooperative+2022](https://scholar.google.com/scholar?q=DAIR-V2X+large-scale+dataset+vehicle-infrastructure+cooperative+2022) |
| 17 | Edge YOLO: Real-Time Intelligent Object Detection System Based on Edge-Cloud Cooperation in Autonomous Vehicles | Liang, Siyuan et al. | 2022 | [IEEE Transactions on Intelligent Transportation Systems](https://doi.org/10.1109/TITS.2022.3158253) |
| 18 | Object detection algorithm for autonomous driving: Design and real-time performance analysis of AttenRetina model | Liu, Gang et al. | 2025 | [Alexandria Engineering Journal](https://doi.org/10.1016/j.aej.2025.02.063) |
| 19 | Enhancing Real-time Inference Performance for Time-Critical Software-Defined Vehicles | Sumaiya et al. | 2024 | [https://doi.org/10.1109/MOST60774.2024.00019](https://doi.org/10.1109/MOST60774.2024.00019) |

---

## Section XVI – Safety, Explainability & Regulatory Frameworks

| # | Title | Authors | Year | Link |
|---|-------|---------|------|------|
| 1 | ISO 26262:2018 Road Vehicles — Functional Safety | International Organization for Standardization | 2018 | [https://www.iso.org/standard/68383.html](https://www.iso.org/standard/68383.html) |
| 2 | ISO 21448:2022 Road Vehicles — Safety of the Intended Functionality (SOTIF) | International Organization for Standardization | 2022 | [https://www.iso.org/standard/77490.html](https://www.iso.org/standard/77490.html) |
| 3 | Regulation (EU) 2024/1689 — Artificial Intelligence Act | European Parliament and Council of the European Union | 2024 | [https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689) |
| 4 | IEEE 7001-2021: IEEE Standard for Transparency of Autonomous Systems | IEEE Standards Association | 2022 | [https://ieeexplore.ieee.org/document/9726144](https://ieeexplore.ieee.org/document/9726144) |
| 5 | IEEE P7001: A Proposed Standard on Transparency | Winfield, Alan F.T. et al. | 2021 | [Frontiers in Robotics and AI](https://doi.org/10.3389/frobt.2021.665729) |
| 6 | Explainable Artificial Intelligence for Autonomous Driving: A Comprehensive Overview and Field Guide | Atakishiyev, Shahin et al. | 2024 | [IEEE Access](https://doi.org/10.1109/ACCESS.2024.3431437) |
| 7 | Why did the AI make that decision? Towards an explainable artificial intelligence (XAI) for autonomous driving systems | Dong, Jiqian et al. | 2023 | [Transportation Research Part C](https://doi.org/10.1016/j.trc.2023.104358) |
| 8 | Exploring the Unseen: A Survey of Multi-Sensor Fusion and the Role of Explainable AI (XAI) in Autonomous Vehicles | Yeong, De Jong; Panduru, Krishna; Walsh, Joseph | 2025 | [Sensors](https://doi.org/10.3390/s25030856) |
| 9 | The EU AI Act and the Wager on Trustworthy AI | Bellogín, Alejandro et al. | 2024 | [Communications of the ACM](https://doi.org/10.1145/3665322) |
| 10 | The Moral Machine experiment | Awad, Edmond et al. | 2018 | [Nature](https://doi.org/10.1038/s41586-018-0637-6) |
| 11 | Public Opinion on Automated Driving: Results of an International Questionnaire Among 5000 Respondents | Kyriakidis, Miltos et al. | 2015 | [https://doi.org/10.1016/j.trf.2015.04.014](https://doi.org/10.1016/j.trf.2015.04.014) |
| 12 | A Unified Safety Framework for Automated Vehicle Development: Integrating ISO 26262, SOTIF, and UL 4600 | Wang, Zhen and others | 2025 | [https://www.sciencedirect.com/science/article/pii/S259019822500510X](https://www.sciencedirect.com/science/article/pii/S259019822500510X) |
| 13 | What Is ISO 26262 Functional Safety Standard? | Taller, Hanna | 2024 | [https://www.ptc.com/en/blogs/alm/what-is-iso-26262](https://www.ptc.com/en/blogs/alm/what-is-iso-26262) |
| 14 | Why SOTIF (ISO/PAS 21448) Is Key For Safety in Autonomous Driving | Perforce Software | 2021 | [https://www.perforce.com/blog/qac/sotif-iso-pas-21448-autonomous-driving](https://www.perforce.com/blog/qac/sotif-iso-pas-21448-autonomous-driving) |
| 15 | Rethinking Autonomous Vehicle Functional Safety Standards: An Analysis of SOTIF and ISO 26262 | Automotive IQ | 2019 | [https://www.automotive-iq.com/autonomous-drive/articles/rethinking-autonomous-vehicle-functional-safety-standards-an-analysis-of-sotif-and-iso-26262](https://www.automotive-iq.com/autonomous-drive/articles/rethinking-autonomous-vehicle-functional-safety-standards-an-analysis-of-sotif-and-iso-26262) |
| 16 | AI Safety Protocols: Ensuring Safety in Road Vehicles | Kavitha (MulticoreWare) | 2024 | [https://multicorewareinc.com/ai-safety-protocols-ensuring-safety-in-road-vehicles/](https://multicorewareinc.com/ai-safety-protocols-ensuring-safety-in-road-vehicles/) |
| 17 | AI Act and the Automotive Industry — Where Does the Road Lead? | Taylor Wessing LLP | 2025 | [https://www.taylorwessing.com/en/insights-and-events/insights/2025/03/ai-act-and-the-automotive-industry](https://www.taylorwessing.com/en/insights-and-events/insights/2025/03/ai-act-and-the-automotive-industry) |
| 18 | How to Prepare for the European Artificial Intelligence Act: A 12-Commandments Guide for Manufacturers | Bird & Bird | 2024 | [https://www.twobirds.com/en/insights/2024/belgium/how-to-prepare-for-the-european-artificial-intelligence-act](https://www.twobirds.com/en/insights/2024/belgium/how-to-prepare-for-the-european-artificial-intelligence-act) |
| 19 | The EU AI Act and the Automotive Sector — Why Are Product Conformity Regimes Relevant to High-Risk AI Systems? | Squire Patton Boggs | 2024 | [https://www.squirepattonboggs.com/insights/publications/the-eu-ai-act-and-the-automotive-sector/](https://www.squirepattonboggs.com/insights/publications/the-eu-ai-act-and-the-automotive-sector/) |
| 20 | EU AI Act Explained: How Europe's New AI Regulations Will Affect Autonomous Transport | Heidenvall, Magnus (Volvo) | 2025 | [https://www.volvoautonomoussolutions.com/en-en/news-and-insights/stories/2025/nov/eu-ai-act-explained-how-europe-s-new-ai-regulations-will-affect-autonomous-transport.html](https://www.volvoautonomoussolutions.com/en-en/news-and-insights/stories/2025/nov/eu-ai-act-explained-how-europe-s-new-ai-regulations-will-affect-autonomous-transport.html) |
| 21 | Sensor fusion for enhanced autonomous vehicle navigation | Alaba, S.Y. and others | 2024 | [https://scholar.google.com/scholar?q=Sensor+fusion+enhanced+autonomous+vehicle+navigation+Alaba+2024](https://scholar.google.com/scholar?q=Sensor+fusion+enhanced+autonomous+vehicle+navigation+Alaba+2024) |

---
