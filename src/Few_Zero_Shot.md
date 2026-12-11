# Few-shot / Zero-shot（少样本 / 零样本计数）

> **定义**：横切范式。Few-shot：仅给少量目标示例（exemplar）即可对新类别 / 新场景计数；Zero-shot：不给示例，仅靠类别名称 / 语义提示对新类别计数。
>
> **收录边界**：以"跨类别 / 跨场景泛化、示例或语义条件计数"为主要贡献才归此；底层用密度图还是检测不作归类依据。若核心贡献只是普通单场景密度回归，归入对应主干 [Density_Map](Density_Map.md) / [Detection_based](Detection_based.md) / [Direct_Regression](Direct_Regression.md)。

## 条目格式

```markdown
- <a name="缩写"></a>**[缩写]** 论文标题（**会议/期刊 年份**）[[论文](论文链接)][[代码](代码链接，无则省略)]![GitHub stars](http://img.shields.io/github/stars/作者/仓库.svg?logo=github&label=Stars)
```

## 论文列表

### Few-shot（少样本）
- <a name="URM"></a>**[URM]** Single Domain Generalization for Few-Shot Counting via Universal Representation Matching (**CVPR,2025**)[[paper](https://openaccess.thecvf.com/content/CVPR2025/papers/Chen_Single_Domain_Generalization_for_Few-Shot_Counting_via_Universal_Representation_Matching_CVPR_2025_paper.pdf)][[code](https://github.com/jbr97/URM)]
- <a name="SAFECount"></a>**[SAFECount]** Few-Shot Object Counting With Similarity-Aware Feature Enhancement (**WACV,2023**)[[paper](https://arxiv.org/abs/2201.08959)] [[code](https://github.com/zhiyuanyou/SAFECount)]![GitHub stars](http://img.shields.io/github/stars/zhiyuanyou/SAFECount.svg?logo=github&label=Stars)
- <a name="FSSA"></a>[**FSAA**]Few-Shot Scene Adaptive Crowd Counting Using Meta-Learning（**WACV,2020**）[[paper](https://arxiv.org/abs/2002.00264)][[code](https://github.com/maheshkkumar/fscc)]![GitHub stars](http://img.shields.io/github/stars/maheshkkumar/fscc.svg?logo=github&label=Stars)

### Zero-shot（零样本）
- <a name="T2ICount"></a>**[T2ICount]** T2ICount: Enhancing Cross-modal Understanding for Zero-Shot Counting (**CVPR，2025**)[[paper](https://openaccess.thecvf.com/content/CVPR2025/papers/Qian_T2ICount_Enhancing_Cross-modal_Understanding_for_Zero-Shot_Counting_CVPR_2025_paper.pdf)][[code](https://github.com/cha15yq/T2ICount)]
- <a name="ZSC"></a>**[ZSC]** Zero-shot Object Counting (**CVPR，2023**)[[paper](https://arxiv.org/abs/2303.02001)][[code](https://github.com/cvlab-stonybrook/zero-shot-counting)]![GitHub stars](http://img.shields.io/github/stars/cvlab-stonybrook/zero-shot-counting.svg?logo=github&label=Stars)
