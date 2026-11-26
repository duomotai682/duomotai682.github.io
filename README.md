# 多模态融合论文索引 · Multimodal Fusion

2024–2026 年多模态融合精选论文。按年份、方向整理，附简短介绍、出版方论文链接与可确认的作者代码。

网页版：[多模态融合论文索引](https://duomotai682.github.io/)

## 2026

### 图像融合

- **CVPR** · 可见光 → 红外表征 · [Missing No More: Dictionary-Guided Cross-Modal Image Fusion under Missing Infrared](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Missing_No_More_Dictionary-Guided_Cross-Modal_Image_Fusion_under_Missing_Infrared_CVPR_2026_paper.html) · [作者代码](https://github.com/harukiv/DCMIF)
  用共享卷积字典和系数域推断处理红外缺失。
- **CVPR** · 红外 + 可见光 · [Customized Fusion: A Closed-Loop Dynamic Network for Adaptive Multi-Task-Aware Infrared-Visible Image Fusion](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Customized_Fusion_A_Closed-Loop_Dynamic_Network_for_Adaptive_Multi-Task-Aware_Infrared-Visible_CVPR_2026_paper.html) · [作者代码](https://github.com/YR0211/CLDyN)
  将下游任务的语义需求反馈给融合网络，针对任务改变融合方式。
- **CVPR** · 红外 + 可见光 · [Beyond Strict Pairing: Arbitrarily Paired Training for High-Performance Infrared and Visible Image Fusion](https://openaccess.thecvf.com/content/CVPR2026/html/Deng_Beyond_Strict_Pairing_Arbitrarily_Paired_Training_for_High-Performance_Infrared_and_CVPR_2026_paper.html)
  研究如何放宽训练图像的严格配对要求。
- **IEEE TIP** · 红外 + 可见光 · [MDbFusion++: A Visible and Infrared Image Fusion Framework Capable for Motion Deblurring](https://ieeexplore.ieee.org/abstract/document/11474733)
  把运动去模糊与融合放进同一框架，利用红外特征辅助恢复可见光细节。
- **CVPR** · 单模态输入 + 补充视觉线索 · [MagicFuse: Single Image Fusion for Visual and Semantic Reinforcement](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_MagicFuse_Single_Image_Fusion_for_Visual_and_Semantic_Reinforcement_CVPR_2026_paper.html) · [作者代码](https://github.com/zhayanping/MagicFuse)
  从单张输入挖掘互补可见光和热辐射线索，用于强化视觉和语义表征。
- **CVPR** · 红外 + 可见光等 · [More Than Meets the Eye: A Unified Image Fusion Framework via Semantic-Pixel Entropy Trade-off for Zero-Shot Generalization](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_More_Than_Meets_the_Eye_A_Unified_Image_Fusion_Framework_CVPR_2026_paper.html) · [作者代码](https://github.com/XiaoW-Liu/DECC)
  权衡语义信息和像素信息，研究仅用红外与可见光训练时向其他融合任务的零样本迁移。
- **IEEE TIP** · 红外 + 可见光 · [RealFusion: Rethinking Infrared and Visible Image Fusion From a Modality-Invariant Perspective](https://ieeexplore.ieee.org/abstract/document/11715956/) · [作者代码](https://github.com/HengshuaiCui/RealFusion)
  从模态不变表征出发建模跨光谱共享信息。
- **IEEE TIP** · 红外 + 可见光、医学及其他图像 · [Interpretable General Image Fusion via Scalable Autoregressive Modeling](https://ieeexplore.ieee.org/abstract/document/11547887)
  通过可扩展的自回归模型统一处理多类图像融合，并研究其可解释性。

### 传感器融合

- **CVPR** · 4D 雷达 + 相机 · [R4Det: 4D Radar-Camera Fusion for High-Performance 3D Object Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_R4Det_4D_Radar-Camera_Fusion_for_High-Performance_3D_Object_Detection_CVPR_2026_paper.html)
  结合跨模态深度估计和时序融合，面向三维目标检测。
- **CVPR** · 激光雷达 + 相机 + 地图先验 · [Scene Reconstruction as Mapping Priors for 3D Detection](https://openaccess.thecvf.com/content/CVPR2026/html/Fu_Scene_Reconstruction_as_Mapping_Priors_for_3D_Detection_CVPR_2026_paper.html)
  将重建的场景信息作为地图先验，与实时传感器特征融合以改善三维检测。

### 医学融合

- **MICCAI** · CT + 活检全切片病理图像（WSI） · [DRGFuse: Alignment-Guided Dual-Layer Reliability-Gated CT–WSI Fusion for Preoperative TRG0 Vs TRG1–3 Prediction in Esophageal Cancer](https://papers.miccai.org/miccai-2026/0304-Paper1899.html) · [开放获取 PDF](https://papers.miccai.org/miccai-2026/paper/1899_paper.pdf)
  用跨模态对齐和双层可靠性门控融合治疗前的 CT 与活检全切片图像，在术前预测食管癌新辅助治疗后的肿瘤退缩分级（TRG0 对 TRG1–3）。
- **MICCAI** · 医学多模态 · [Knowledge-Enhanced Representation Learning with Retrieval-Augmented Multimodal Fusion for Survival Prediction](https://papers.miccai.org/miccai-2026/0538-Paper1405.html)
  考察检索增强和多模态融合如何共同用于生存预测。
- **MICCAI** · 医院多源临床数据 · [Medical Knowledge-Guided Fusion of Holistic Hospital Data for Tumor Survival Analysis](https://papers.miccai.org/miccai-2026/0636-Paper0988.html)
  用医学知识指导医院多源数据的融合，预测肿瘤患者生存。
- **MICCAI** · 临床引导的三模态数据 · [CIGTSurv: Clinical Information Guided Tri-Modal Survival Prediction with Local Prototype Association and Global Feature Alignment](https://papers.miccai.org/miccai-2026/0165-Paper4190.html) · [作者代码](https://github.com/Daijing-ai/CIGT-Surv)
  借助临床信息引导局部原型关联及全局特征对齐，用于生存预测。
- **MICCAI** · 缺失模态的医学数据 · [Evidential Fusion Network for Multimodal Survival Prediction Under Missing Modalities](https://papers.miccai.org/miccai-2026/0355-Paper6476.html)
  用证据融合建模可用模态及其不确定性，研究缺失模态条件下的生存预测。

### 视听与图文融合

- **CVPR** · 图像 + 语言 · [Where Does Vision Meet Language? Understanding and Refining Visual Fusion in MLLMs via Contrastive Attention](https://openaccess.thecvf.com/content/CVPR2026/html/Song_Where_Does_Vision_Meet_Language_Understanding_and_Refining_Visual_Fusion_CVPR_2026_paper.html)
  利用对比注意力分析视觉信息在多模态大语言模型中的融入位置及方式。
- **CVPR** · 音频 + 视频 · [SOUPLE: Enhancing Audio-Visual Localization and Segmentation with Learnable Prompt Contexts](https://openaccess.thecvf.com/content/CVPR2026/html/Nguyen_SOUPLE_Enhancing_Audio-Visual_Localization_and_Segmentation_with_Learnable_Prompt_Contexts_CVPR_2026_paper.html)
  使用可学习的提示上下文协调声音与图像特征，用于声源定位和分割。
- **CVPR** · 音频 + 视频 · [Bootstrap Your Own AV-Proxies: Adaptive Contrastive and Prototype Learning for Audio-Visual Segmentation](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Bootstrap_Your_Own_AV-Proxies_Adaptive_Contrastive_and_Prototype_Learning_for_CVPR_2026_paper.html)
  结合自适应对比学习和原型学习，从音视频中定位发声物体。

## 2025

### 图像融合

- **ICCV** · 红外 + 可见光 · [The Source Image is the Best Attention for Infrared and Visible Image Fusion](https://openaccess.thecvf.com/content/ICCV2025/html/Wang_The_Source_Image_is_the_Best_Attention_for_Infrared_and_ICCV_2025_paper.html)
  利用源图像提供注意力线索，研究热分布对融合的作用。
- **IEEE TIP** · 红外 + 可见光 · [SDSFusion: A Semantic-Aware Infrared and Visible Image Fusion Network for Degraded Scenes](https://ieeexplore.ieee.org/document/11014600/)
  研究退化场景下的语义感知融合。
- **IEEE TIP** · 红外 + 可见光 · [MaeFuse: Transferring Omni Features With Pretrained Masked Autoencoders for Infrared and Visible Image Fusion via Guided Training](https://ieeexplore.ieee.org/document/10893688/)
  借助预训练掩码自编码器迁移特征，并引导融合训练。
- **ICCV** · 红外 + 可见光 + 文本 · [Highlight What You Want: Weakly-Supervised Instance-Level Controllable Infrared-Visible Image Fusion](https://openaccess.thecvf.com/content/ICCV2025/papers/Wang_Highlight_What_You_Want_Weakly-Supervised_Instance-Level_Controllable_Infrared-Visible_Image_Fusion_ICCV_2025_paper.pdf) · [作者代码](https://github.com/GMY628/RIS-Fuse)
  借助弱监督和文本提示定位目标实例，在融合图像中有选择地突出目标。
- **ICCV** · 红外 + 可见光 · [LUT-Fuse: Towards Extremely Fast Infrared and Visible Image Fusion via Distillation to Learnable Look-Up Tables](https://openaccess.thecvf.com/content/ICCV2025/html/Yi_LUT-Fuse_Towards_Extremely_Fast_Infrared_and_Visible_Image_Fusion_via_ICCV_2025_paper.html) · [作者代码](https://github.com/zyb5/LUT-Fuse)
  把融合网络蒸馏到可学习查找表，降低运行时推理开销。
- **CVPR** · 红外 + 可见光 · [DCEvo: Discriminative Cross-Dimensional Evolutionary Learning for Infrared and Visible Image Fusion](https://openaccess.thecvf.com/content/CVPR2025/papers/Liu_DCEvo_Discriminative_Cross-Dimensional_Evolutionary_Learning_for_Infrared_and_Visible_Image_Fusion_CVPR_2025_paper.pdf) · [作者代码](https://github.com/Beate-Suy-Zhang/DCEvo)
  利用跨维度的判别式学习，使融合表征适应视觉内容和下游任务。
- **CVPR** · 多源图像 · [One Model for ALL: Low-Level Task Interaction Is a Key to Task-Agnostic Image Fusion](https://openaccess.thecvf.com/content/CVPR2025/papers/Cheng_One_Model_for_ALL_Low-Level_Task_Interaction_Is_a_Key_CVPR_2025_paper.pdf) · [作者代码](https://github.com/AWCXV/GIFNet)
  将底层视觉任务间的交互用于统一建模，研究同一个模型如何跨融合任务使用。

### 传感器融合

- **ICCV** · 4D 雷达 + 相机 · [CVFusion: Cross-View Fusion of 4D Radar and Camera for 3D Object Detection](https://openaccess.thecvf.com/content/ICCV2025/papers/Zhong_CVFusion_Cross-View_Fusion_of_4D_Radar_and_Camera_for_3D_ICCV_2025_paper.pdf)
  从跨视角组合雷达和相机特征，服务三维目标检测。
- **CVPR** · 激光雷达 + 4D 雷达 · [V2X-R: Cooperative LiDAR-4D Radar Fusion with Denoising Diffusion for 3D Object Detection](https://openaccess.thecvf.com/content/CVPR2025/papers/Huang_V2X-R_Cooperative_LiDAR-4D_Radar_Fusion_with_Denoising_Diffusion_for_3D_CVPR_2025_paper.pdf) · [作者代码](https://github.com/ylwhxht/V2X-R)
  将去噪扩散用于车路协同的跨传感器融合，重点研究恶劣天气下的三维检测。
- **CVPR** · 雷达 + 相机 · [RaCFormer: Towards High-Quality 3D Object Detection via Query-based Radar-Camera Fusion](https://openaccess.thecvf.com/content/CVPR2025/papers/Chu_RaCFormer_Towards_High-Quality_3D_Object_Detection_via_Query-based_Radar-Camera_Fusion_CVPR_2025_paper.pdf) · [作者代码](https://github.com/cxmomo/RaCFormer)
  以三维目标查询为中心，在相机与雷达特征中提取互补观测。
- **CVPR** · 雷达 + 相机 · [RICCARDO: Radar Hit Prediction and Convolution for Camera-Radar 3D Object Detection](https://openaccess.thecvf.com/content/CVPR2025/papers/Long_RICCARDO_Radar_Hit_Prediction_and_Convolution_for_Camera-Radar_3D_Object_CVPR_2025_paper.pdf) · [作者代码](https://github.com/longyunf/riccardo)
  利用雷达回波位置预测和卷积处理改善相机与雷达线索的融合。

### 医学融合

- **MICCAI** · 全切片病理 + 基因组 · [MurreNet: Modeling Holistic Multimodal Interactions Between Histopathology and Genomic Profiles for Survival Prediction](https://papers.miccai.org/miccai-2025/paper/0057_paper.pdf)
  先解耦共享与模态特有表征，再融合用于生存预测。
- **MICCAI** · 切片 + 基因数据 · [Memory-Augmented Incomplete Multimodal Survival Prediction via Cross-Slide and Gene-Attentive Hypergraph Learning](https://papers.miccai.org/miccai-2025/0555-Paper2663.html) · [作者代码](https://github.com/MCPathology/M2Surv)
  将跨切片与基因注意力超图结合，用记忆机制处理数据缺失的生存预测。
- **Nature Communications** · 放射影像 + 病理 + 蛋白基因组 · [Multimodal fusion of radio-pathology and proteogenomics identify integrated glioma subtypes with prognostic and therapeutic opportunities](https://www.nature.com/articles/s41467-025-58675-9)
  整合影像、病理和分子数据，识别与预后及潜在治疗线索有关的胶质瘤亚型。

### 视听与图文融合

- **CVPR** · 音频 + 视频 · [Revisiting Audio-Visual Segmentation with Vision-Centric Transformer](https://openaccess.thecvf.com/content/CVPR2025/html/Huang_Revisiting_Audio-Visual_Segmentation_with_Vision-Centric_Transformer_CVPR_2025_paper.html) · [作者代码](https://github.com/spyflying/VCT_AVS)
  以视觉表征为主组织 Transformer 交互，再借助音频线索判断哪些物体正在发声。
- **ICCV** · 音频 + 视频 + 文本 · [Towards Omnimodal Expressions and Reasoning in Referring Audio-Visual Segmentation](https://openaccess.thecvf.com/content/ICCV2025/papers/Ying_Towards_Omnimodal_Expressions_and_Reasoning_in_Referring_Audio-Visual_Segmentation_ICCV_2025_paper.pdf)
  研究包含多种模态线索的指代表达，推动由语言、声音和画面共同定位目标。

## 2024

### 图像融合

- **CVPR** · 图像 + 文本引导 · [Text-IF: Leveraging Semantic Text Guidance for Degradation-Aware and Interactive Image Fusion](https://openaccess.thecvf.com/content/CVPR2024/html/Yi_Text-IF_Leveraging_Semantic_Text_Guidance_for_Degradation-Aware_and_Interactive_Image_CVPR_2024_paper.html) · [作者代码](https://github.com/XunpengYi/Text-IF)
  用文本语义指导图像退化处理与交互式融合。
- **CVPR** · 事件 + 红外 + 可见光 · [Event-based Visible and Infrared Fusion via Multi-task Collaboration](https://openaccess.thecvf.com/content/CVPR2024/html/Geng_Event-based_Visible_and_Infrared_Fusion_via_Multi-task_Collaboration_CVPR_2024_paper.html)
  联合优化可见光纹理重建、事件引导去模糊与图像融合。
- **CVPR** · 红外 + 可见光等 · [Equivariant Multi-Modality Image Fusion](https://openaccess.thecvf.com/content/CVPR2024/html/Zhao_Equivariant_Multi-Modality_Image_Fusion_CVPR_2024_paper.html) · [作者代码](https://github.com/Zhaozixiang1228/MMIF-EMMA)
  把等变成像约束引入无监督融合，在缺乏标准融合目标的情况下训练。
- **CVPR** · 红外 + 可见光 · [Probing Synergistic High-Order Interaction in Infrared and Visible Image Fusion](https://openaccess.thecvf.com/content/CVPR2024/html/Zheng_Probing_Synergistic_High-Order_Interaction_in_Infrared_and_Visible_Image_Fusion_CVPR_2024_paper.html) · [作者代码](https://github.com/zheng980629/SHIP)
  显式建模多源特征的高阶交互，提取两种模态组合后才出现的信息。

### 传感器融合

- **CVPR** · 激光雷达 + 相机 · [GAFusion: Adaptive Fusing LiDAR and Camera with Multiple Guidance for 3D Object Detection](https://openaccess.thecvf.com/content/CVPR2024/papers/Li_GAFusion_Adaptive_Fusing_LiDAR_and_Camera_with_Multiple_Guidance_for_CVPR_2024_paper.pdf)
  用多种引导信号自适应融合相机和点云特征。
- **CVPR** · 雷达 + 相机 · [RCBEVDet: Radar-camera Fusion in Bird's Eye View for 3D Object Detection](https://openaccess.thecvf.com/content/CVPR2024/html/Lin_RCBEVDet_Radar-camera_Fusion_in_Birds_Eye_View_for_3D_Object_CVPR_2024_paper.html) · [作者代码](https://github.com/VDIGPKU/RCBEVDet)
  在鸟瞰图空间对齐相机和雷达特征，用于三维目标检测。
- **CVPR** · 激光雷达 + 相机 · [IS-Fusion: Instance-Scene Collaborative Fusion for Multimodal 3D Object Detection](https://openaccess.thecvf.com/content/CVPR2024/papers/Yin_IS-Fusion_Instance-Scene_Collaborative_Fusion_for_Multimodal_3D_Object_Detection_CVPR_2024_paper.pdf) · [作者代码](https://github.com/yinjunbo/IS-Fusion)
  结合场景级融合与实例级交互，补足单一融合粒度的不足。
- **ECCV** · 激光雷达 + 相机 · [DVLO: Deep Visual-LiDAR Odometry with Local-to-Global Feature Fusion and Bi-Directional Structure Alignment](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/01652.pdf) · [作者代码](https://github.com/IRMVLab/DVLO)
  通过局部到全局的特征融合和双向结构对齐估计运动。

### 医学融合

- **MICCAI** · 医学多模态 · [Multimodal Cross-Task Interaction for Survival Analysis in Whole Slide Pathological Images](https://papers.miccai.org/miccai-2024/544-Paper1280.html)
  利用跨任务交互研究全切片病理场景下的生存分析。
- **Nature Communications** · 纵向乳腺影像 + 临床信息 · [An explainable longitudinal multi-modal fusion model for predicting neoadjuvant therapy response in women with breast cancer](https://www.nature.com/articles/s41467-024-53450-8) · [作者代码](https://github.com/yawwG/MRP)
  融合治疗前后的纵向多模态数据，研究乳腺癌新辅助治疗反应的可解释预测。

### 视听与图文融合

- **CVPR** · 音频 + 视频 · [Unveiling the Power of Audio-Visual Early Fusion Transformers with Dense Interactions through Masked Modeling](https://openaccess.thecvf.com/content/CVPR2024/html/Mo_Unveiling_the_Power_of_Audio-Visual_Early_Fusion_Transformers_with_Dense_CVPR_2024_paper.html) · [作者代码](https://github.com/stoneMo/DeepAVFusion)
  通过掩码建模训练早期融合 Transformer，研究音频和视觉标记间的密集交互。
- **CVPR** · 音频 + 视频 · [Audio-Visual Segmentation via Unlabeled Frame Exploitation](https://openaccess.thecvf.com/content/CVPR2024/html/Liu_Audio-Visual_Segmentation_via_Unlabeled_Frame_Exploitation_CVPR_2024_paper.html)
  利用未标注视频帧补充训练信号，以定位和分割正在发声的物体。

