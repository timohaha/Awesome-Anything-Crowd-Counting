# Metrics（常用评价指标）

> 计数任务常用评价指标定义。公式为标准定义；**具体以各论文采用口径为准**，不同论文个别指标定义可能不同，引用时注明。
> 首批 5 篇论文实际使用的指标已在各指标下标注，条目见文末[使用论文条目库](#使用论文条目库)。



## 一、计数回归指标（计数回归主干最常用；其中 MAE / MSE 为三大主干通用）

### MAE（Mean Absolute Error，平均绝对误差）
- 公式：`MAE = (1/N) Σ |yᵢ − ŷᵢ|`
- 方向：**越低越好**。
- 说明：计数任务第一主指标，反映平均计数偏差，对异常误差不敏感。**三大主干通用**。
- 本批使用：[FSCC](#fscc)、[CS-SLR](#cs-slr)、[FE-VOC](#fe-voc)、[CrowdNet](#crowdnet)、[GP-WS](#gp-ws)、[DeepCount](deepcount)、[Stacked-Pool](#stacked-pool)、[M-SFANet](#m-sfanet)、[FCNCC](#fcncc)、[Hydra-CNN](#hydra-cnn)、[MCNN](#mcnn) 、[EDC](#EDC)、[CHS-Net](#chs-net)、[SAFECount](#safecount)、[T2ICount](#t2icount)、[ZSC](#zsc)、[URM](#urm)。
  
### MSE（Mean Squared Error，均方误差）/ RMSE（均方根误差）
- 公式：`MSE = (1/N) Σ (yᵢ − ŷᵢ)²`；`RMSE = √MSE`
- 方向：**越低越好**。
- 说明：对大误差平方放大，惩罚高估 / 低估较多的样本，常与 MAE 并列报告。**三大主干通用**。
- 本批使用：MSE —— [CS-SLR](#cs-slr)、[CHS-Net](#chs-net)；RMSE —— [FSCC](#fscc)、[DeepCount](deepcount)、[MSCNN](#mscnn)、[Stacked-Pool](#stacked-pool)、[M-SFANet](#m-sfanet)、[FCNCC](#fcncc)、[MCNN](#mcnn) 、[EDC](#EDC)、[SAFECount](#safecount)、[T2ICount](#t2icount)、[ZSC](#zsc)、[URM](#urm)。

### NAE / SRE（归一化绝对误差 / 平方相对误差）
- 公式： `NAE = (1/N) Σ |yᵢ − ŷᵢ| / yᵢ`、`SRE = √[ (1/N) Σ (yᵢ − ŷᵢ)² / yᵢ ]`
- 方向：**越低越好**。
- 说明：与 MAE / RMSE 对每个样本“一视同仁”不同，NAE / SRE 以真实计数 `yᵢ` 为分母进行归一化，**低密度样本的误差会被放大**，能更敏感地反映模型在“目标较少”场景下的相对偏差。两者常作为 MAE、MSE 之外的额外指标并列报告；**主要用于计数回归主干，非三大主干通用**；引用时注意个别论文的归一化口径可能略有差异。
- 本批使用：[ZSC](#zsc)。

### MDE / 平均偏差（Mean Deviation Error）
- 公式：`MDE = (1/N) Σ |δᵢ − δᵢ^w| / δᵢ`（各论文归一化口径略有差异）
- 方向：**越低越好**。
- 说明：按真实数量归一化的偏差；**各论文口径略有差异**，引用时核对定义。
- 本批使用：[FSCC](#fscc)、[CS-SLR](#cs-slr)、[Hydra-CNN](#hydra-cnn) 。


## 二、检测 / 定位计数指标

### Precision / Recall / F1

- 说明：检测框或中心点按 IOU / 距离阈值匹配后计算。
- Precision = TP / (TP + FP)；Recall = TP / (TP + FN)；`F1 = 2·P·R / (P+R)`。
- 方向：**越高越好**。
- 本批使用：（首批 5 篇未使用，待补充）。

### AP（Average Precision，点定位平均精度）

- 说明：点标注按匹配距离阈值统计的平均精度。
- 方向：**越高越好**。
- 本批使用：（待补充）。

## 三、视频时序计数指标

### MOTA（Multiple Object Tracking Accuracy）

- 说明：用于检测 + 跟踪去重的视频计数，衡量跨帧跟踪与计数一致性。
- 方向：**越高越好**。
- 本批使用：（待补充）。

## 四、空间分布评估指标（针对密集/车辆计数场景）

#### GAME (Grid Average Mean Absolute Error, 网格平均绝对误差)

- 公式：`GAME(L) = (1/N) Σᵢ ( Σₗ₌₁^(4^L) | Cᵢ,ₗ - Ĉᵢ,ₗ | )`
- 方向：**越低越好**
- 说明：将图像划分为 `4^L` 个非重叠子网格（GAME(0) 即整图，等价于 MAE；GAME(1) 为 4 宫格；GAME(2) 为 16 宫格等），计算各子区域绝对误差之和。它惩罚“总数猜对，但局部位置分布猜错”的情况，评估模型对空间密度的预测能力。
- 本批使用：[M-SFANet](#m-sfanet)、[Hydra-CNN](#hydra-cnn) 。

<a name="使用论文条目库"></a>

## 使用论文条目库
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



## 待补充

- 其他指标按论文实际使用补充，补充时写清：全称、公式、方向、适用场景、使用论文。
