# Datasets（数据集收集）

> 计数任务常用公开数据集汇总。只收录**公开可获取**的数据集，链接必须真实可达，不编造下载地址。
> 下表数据集由首批 5 篇论文实验提取，规模 / 划分均按各篇原文口径；下载链接待核验后补。

## 收录标准

- **公开可获取**：注明是否公开直接下载、是否需要注册 / 邮件申请 / 签协议。
- **标注类型 Annotation**：Point（中心点）/ Box（检测框）/ Region-level（区域计数，弱监督）/ Image-level（仅图级总数），可组合，必须标清。
- **规模 Scale**：写清口径（多少张图像 / 多少标注个体），不写笼统的"大规模"。
- **划分 Split**：写明训练 / 测试划分方式；无公开划分则注明。
- 跨对象数据集在 Subject 栏写多个对象。

## 数据集总表

| Dataset | Subject 对象 | Scene 场景 | Scale 规模 | Annotation 标注 | Split 划分 | Link |
| --- | --- | --- | --- | --- | --- | --- |
| WorldExpo'10 | People | 多场景监控（108 场景） | 3980 标注图像 / 1132 视频序列 / 108 场景 | Point | 103 场景训练 / 5 场景测试 | [[Homepage](http://www.ee.cuhk.edu.hk/~xgwang/expo.html)] |
| Mall | People | 商场室内监控 | 2000 帧 | Point | 800 训练 / 1200 测试 | [[Homepage](http://personal.ie.cuhk.edu.hk/~ccloy/downloads_mall_dataset.html)]  |
| Shanghai Tech Part A | People | 密集人群街头 | 300 训练 / 182 测试图像，241,677 标注，平均 501 人 | Point | 300 训练 / 182 测试 |  [[Homepage](https://github.com/desenzhou/ShanghaiTechDataset)]  |
| Shanghai Tech Part B | People | 稀疏街头 | 原文未详述图像数（稀疏街道场景） | Point | 原文未详述 |  [[Homepage](https://github.com/desenzhou/ShanghaiTechDataset)] |
| Fudan-ShanghaiTech (FDST) | People | 13台监控摄像头的100个视频序列 | 训练集 9,000 帧 (60视频) / 测试集 6,000 帧 (40视频) | Point | 60 视频训练 / 40 视频测试 |  [[Homepage](https://github.com/sweetyy83/Lstn_fdst_dataset)] [[Download](https://pan.baidu.com/share/init?surl=NNaJ1vtsxCPJUjDNhZ1sHA) (pwd:**sgt1**)]  |
| UCF-QNRF | People | 稀疏 + 密集混合 | 1,251,642 标注，单图最多 12,865 标注 | Point | 原文未详述 | [[Homepage](https://www.crcv.ucf.edu/data/ucf-qnrf/)] [[Download](https://drive.google.com/open?id=1fLZdOsOXlv2muNB_bXEW6t-IS9MRziL6)] |
| UCSD | People | 室外监控 | 2000 帧，238×158，11–46 人 | Point | 800 训练 / 1200 测试 | [[Homepage](http://www.svcl.ucsd.edu/projects/peoplecnt/ )] |
| UCF_CC_50 | People | 密集人群静态图 | 50 张灰度图，94–4543 人 | Point | 5 折交叉验证 | [[Homepage](http://crcv.ucf.edu/data/ucf-cc-50/)] |
|Beijing BRT| People | 北京快速公交站台监控 (含光照变化) | 1,280张图像 (640×360), 单图1~64人 | 头部中心点 (Point) | Train / Val / Test (按时间顺序划分) |   [[Homepage](https://github.com/XMU-smartdsp/Beijing-BRT-dataset)] |
| Bacterial cell dataset | 细菌细胞 | 显微镜 | 5 个子集（不同训练样本数） | Point | 按子集划分 | [[Download](https://zenodo.org/records/23389427)] |
| Synthetic cells（合成荧光显微镜细胞） | Cells | 荧光显微镜 | 200 张，171±64 细胞 | Region-level（弱监督） | 100 训练 / 100 测试 | [[Page](https://bbbc.broadinstitute.org/image_sets)]|
| Pedestrian（室外监控行人） | People | 室外监控视频 | 2000 张，29±9 人 | Region-level（弱监督） | 5 帧稀疏标注训练，其余评测 | [[Page](http://www.svcl.ucsd.edu/projects/anomaly/dataset.html)] |
| Malaria（疟疾血涂片红细胞） | Cells | 显微镜血涂片 | 78 张，90±84 红细胞 | Region-level（弱监督） | 5 图训练 / 其余测试 | [[Page](https://bbbc.broadinstitute.org/BBBC041)] [[Download](https://data.broadinstitute.org/bbbc/BBBC041/malaria.zip)] |
| TRONCOS | 车辆 (Vehicle) | 高速公路及城市交通拥堵监控 | 1,244张图像, 46,796辆车 | 车辆中心点 (Point) + ROI | 官方提供 Train / Val / Test (常用5折) | [[Page](https://gram.web.uah.es/data/datasets/trancos/)] |
| FSC-147 | 多类别通用目标（147 类，人 / 动物 / 车辆 / 日常物品等） | 网络图像，多类别多样场景 | 6,135 张图像 / 147 类；单图 7–3,701 个目标（平均 56） | Point（目标中心点）+ Box（3 张 exemplar 框） | 训练 89 类 / 验证 29 类 / 测试 29 类（类别互斥，3-shot）；作者另设 4 折交叉验证（36/37/37/37 类，2033/1761/1239/1113 图），1-shot 与 3-shot | [[Homepage](https://github.com/cvlab-stonybrook/LearningToCountEverything)] [[Download](https://drive.google.com/file/d/1ymDYrGs9DSRicfZbSCDiOu0ikGDh5k6S/view?usp=sharing)] |
| FSC-147-S | 多类别通用目标（**非主导类别**） | 网络图像，多类别多样场景（FSC-147 子集） | **196 张图像**；每图至少含 2 个不同类别；标注目标平均 **4.6** 个实例（非主导），主导类别平均 **49.4** 个实例 | Point（重新标注，针对非主导类别） | **评估子集**（196 张图像，无独立训练/验证划分；用于测试时评估文本敏感性） | [[Homepage](https://github.com/cha15yq/T2ICount/blob/main/FSC-147-S.json)] |
| FSCD-LVIS | 多类别通用目标（**377 类**，源自 LVIS，涵盖人、动物、车辆、日常物品等长尾类别） | 复杂真实场景，每图包含**多个类别**且每类有多个实例，存在遮挡、尺寸/形状差异大等情况 | **6,196 张图像 / 377 类**（原始论文表格记为 372 类 / 6,195 张，统计口径略有差异）；单图目标数覆盖 **20 至 70+** 的宽范围 | **Point（目标中心点）** + **Box**；训练集每张图随机提供 **3 个 exemplar 边界框**；由于源自 LVIS，底层具备所有目标的框标注，但 FSCD 设定下的训练监督以点标注和 exemplar 框为主 | 训练 **4,000** / 验证 **1,181** / 测试 **1,014**；另设 **unseen test set**，确保测试类别在训练中未出现，用于评估对未见类别的泛化能力 | [[Homepage](https://github.com/VinAIResearch/Counting-DETR)] [[Download](https://drive.google.com/drive/folders/14qzZaV4S8EBUj3yEkgrDQC7iErHxSPjl?usp=sharing)] |
| CARPK | 车辆 (Vehicle) | 无人机俯视停车场（4 个停车场，约 40m 高度） | 1,448 张图像 / 89,777 辆车 | Box（每车边界框，左上+右下点） | 3 个停车场训练 / 1 个停车场测试（按场景划分）；支持图从训练集采样 5 张 | [[Homepage](https://lafi.github.io/LPN/)] |
| PUCPR+ | 车辆 (Vehicle) | 教学楼高层俯视停车场 | 125 张图像 / 16,916 辆车 | Box（每车边界框） | 原文未详述；支持图从训练集采样 5 张 | [[Homepage](https://lafi.github.io/LPN/)] |



### 字段说明

- **Subject**：人 / 鸟 / 鱼 / 昆虫 / 海洋哺乳动物 / 红外相机兽类 / 细胞微生物等，可多个。
- **Scene**：监控 / 航拍 / 水下 / 红外相机 / 显微镜 / 野外地面等。
- **Scale**：图像数 / 标注个体数，注明单位。
- **Annotation**：Point / Box / Region-level / Image-level，可组合。
- **Split**：官方 train/test 划分；无则写 `未公开`。
- **Paper**：使用该数据集的来源论文（见下方条目，锚点跳转）；
- **Link**：下载页 / 项目主页，待核验补全。

## 来源论文（条目格式）
- <a name="URM"></a>**[URM]** Single Domain Generalization for Few-Shot Counting via Universal Representation Matching (**CVPR,2025**)[[paper](https://openaccess.thecvf.com/content/CVPR2025/papers/Chen_Single_Domain_Generalization_for_Few-Shot_Counting_via_Universal_Representation_Matching_CVPR_2025_paper.pdf)][[code](https://github.com/jbr97/URM)]
- <a name="T2ICount"></a>**[T2ICount]** T2ICount: Enhancing Cross-modal Understanding for Zero-Shot Counting (**CVPR，2025**)[[paper](https://openaccess.thecvf.com/content/CVPR2025/papers/Qian_T2ICount_Enhancing_Cross-modal_Understanding_for_Zero-Shot_Counting_CVPR_2025_paper.pdf)][[code](https://github.com/cha15yq/T2ICount)]
- <a name="ZSC"></a>**[ZSC]** Zero-shot Object Counting (**CVPR，2023**)[[paper](https://arxiv.org/abs/2303.02001)][[code](https://github.com/cvlab-stonybrook/zero-shot-counting)]![GitHub stars](http://img.shields.io/github/stars/cvlab-stonybrook/zero-shot-counting.svg?logo=github&label=Stars)
- <a name="SAFECount"></a>**[SAFECount]** Few-Shot Object Counting With Similarity-Aware Feature Enhancement (**WACV，2023**)[[paper](https://arxiv.org/abs/2201.08959)] [[code](https://github.com/zhiyuanyou/SAFECount)]![GitHub stars](http://img.shields.io/github/stars/zhiyuanyou/SAFECount.svg?logo=github&label=Stars)
- <a name="CHS-Net"></a>**[CHS-Net]** Cross-head Supervision for Crowd Counting with Noisy Annotations (**ICASSP,2023**)[[paper](https://arxiv.org/abs/2303.09245)] [[code](https://github.com/RaccoonDML/CHSNet)]![GitHub stars](http://img.shields.io/github/stars/RaccoonDML/CHSNet.svg?logo=github&label=Stars)
- <a name="EDC"></a>[**EDC**]Learning Error-Driven Curriculum for Crowd Counting(**ICPR,2020**)[[paper]](https://arxiv.org/pdf/2007.09676)[[code]](https://github.com/FDU-VTS/TutorNet_Crowd_Counting) ![GitHub stars](https://img.shields.io/github/stars/FDU-VTS/TutorNet_Crowd_Counting.svg?style=social&label=Stars)
- <a name="Stacked-Pool"></a>[**Stacked-Pool**]Stacked Pooling For Boosting Scale Invariance Of Crowd Counting(**ICASSP,2020**)[[paper]](https://siyuhuang.github.io/papers/ICASSP-2020-STACKED%20POOLING%20FOR%20BOOSTING%20SCALE%20INVARIANCE%20OF%20CROWD%20COUNTING.pdf)[[arxiv]](https://arxiv.org/abs/1808.07456)[[code]](https://github.com/siyuhuang/crowdcount-stackpool)
- <a name="FSCC"></a>**[FSCC]** Few-Shot Scene Adaptive Crowd Counting Using Meta-Learning（**WACV，2020**）[[paper]](https://arxiv.org/abs/2002.00264)[[code]](https://github.com/maheshkkumar/fscc)
- <a name="DeepCount"></a>[**DeepCount**]Deep Density-aware Count Regressor(**ECAI，2020**)[[paper]](https://arxiv.org/abs/1908.03314)[[code]](https://github.com/GeorgeChenZJ/deepcount)
- <a name="M-SFANet"></a>[**M-SFANet**]Encoder-Decoder Based Convolutional Neural Networks with Multi-Scale-Aware Modules for Crowd Counting（**ICPR,2020**）[[paper]](https://arxiv.org/abs/2003.05586)[[code]](https://github.com/Pongpisit-Thanasutives/Variations-of-SFANet-for-Crowd-Counting)
- <a name="FCNCC"></a>[**FCNCC**]Fully Convolutional Crowd Counting On Highly Congested Scenes(**VISAPP,2017**)[[paper]](https://arxiv.org/abs/1612.00220)
- <a name="CS-SLR"></a>**[CS-SLR]** Cost-Sensitive Sparse Linear Regression for Crowd Counting with Imbalanced Training Data（**ICME 2016**）[[paper]](https://web.pkusz.edu.cn/adsp/files/2015/10/Cost-Sensitive-Sparse-Linear-Regression-For-Crowd-Counting-With-Imbalanced-Training-Data.pdf)
- <a name="DE-VOC"></a>**[DE-VOC]** Fast Visual Object Counting via Example-based Density Estimation（**ICIP 2016**）[[paper](https://web.pkusz.edu.cn/adsp/files/2015/10/Fast-Visual-Object-Counting-via-Example-based-Density-Estimation.pdf)]
- <a name="crowdnet"></a>**[CrowdNet]** CrowdNet: A Deep Convolutional Network for Dense Crowd Counting（**ACMMM 2016**）[[paper](https://arxiv.org/abs/1608.06197)]
- <a name="GP-WS"></a>**[GP-WS]** Gaussian Process Density Counting from Weak Supervision（**ECCV 2016**）[[paper](https://doi.org/10.1007/978-3-319-46448-0_22)]
- <a name="MSCNN"></a>[**MSCNN**]Multi-scale Convolution Neural Networks for Crowd Counting(**ICIP 2016**)[[paper]](https://arxiv.org/abs/1702.02359)[[code]](https://github.com/Ling-Bao/mscnn)
- <a name="MCNN"></a>[**MCNN**] Single-Image Crowd Counting via Multi-Column Convolutional Neural Network(**CVPR,2016**)[[paper]](https://www.semanticscholar.org/paper/Single-Image-Crowd-Counting-via-Multi-Column-Neural-Zhang-Zhou/2dc3b3eff8ded8914c8b536d05ee713ff0cdf3cd?p2df)
- <a name="Hydra-CNN"></a>[**Hydra-CNN**]Towards perspective-free object counting with deep learning (**ECCV,2016**)[[paper]](http://agamenon.tsc.uah.es/Investigacion/gram/publications/eccv2016-onoro.pdf) [[code]](https://github.com/gramuah/ccnn)


## 按对象速查

- People（人 / 人群）：WorldExpo'10、Mall、UCSD、UCF_CC_50、Pedestrian、Shanghai Tech PartA、Shanghai Tech PartB、UCF-QNRF、Fudan-ShanghaiTech (FDST)、Beijing BRT
- Cells & Microorganisms（细胞 / 微生物 / 浮游生物）：Bacterial cell dataset、Synthetic cells、Malaria
- Birds（鸟类）：（待补充）
- Fish（鱼群）：（待补充）
- Insects（昆虫）：（待补充）
- Marine mammals（海洋哺乳动物）：（待补充）
- Camera-trap mammals（红外相机兽类）：（待补充）
- Other（其他）：TRONCOS(车辆)、CARPK(车辆)、PUCPR+(车辆)、FSC-147(多类别通用目标（147 类，人 / 动物 / 车辆 / 日常物品等）)、FSC-147-S(多类别通用目标(非主导类别))、FSCD-LVIS
