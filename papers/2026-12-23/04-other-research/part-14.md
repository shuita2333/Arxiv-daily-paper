# 📦 其他研究 | 2026年12月23日

> 本类共 **655** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**651-655**（第 14/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | **651-655**

---

### 651. [DMap: Efficient Dense Matching and Bundle Adjustment for Accurate 3D Reconstruction](https://arxiv.org/abs/2612.35478)

**<font color=#1a73e8>作者：</font>** Xudong Jiang, Philipp Lindenberger, Paul-Edouard Sarlin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deep 3D models provide remarkable global robustness, but direct regression acts as an information bottleneck that discards sub-pixel geometric constraints. Conversely, classical optimization achieves sub-pixel precision but fails to scale to dense correspondences and relies on heuristic, discrete track building. We present DMap, a framework that bridges frozen foundation representations with efficient dense optimization. First, DMap extracts dense multi-view correspondences from the latent features of a frozen multi-view backbone, amortizing per-view representation computation so that per-pair decoding reduces to lightweight coarse feature matching and local convolutional refinement. Second, we resolve the efficiency bottleneck of dense bundle adjustment by exploiting a regular view graph over regular 2D pixel grids rather than irregular point tracks. By anchoring tracks to source rays, dense warps enter the optimization directly without keypoint quantization or track merging, and millions of depth variables are marginalized in parallel within milliseconds. DMap achieves state-of-the-art accuracy across unordered (ETH3D, Texture-Poor) and sequential (TUM RGB-D, ETH3D-SLAM) benchmarks, improving relative-pose AUC@$1^\circ$ to 88.6% on ETH3D. Code will be available at this https URL.

---


### 652. [GenDynA: Generating 4D Surface Dynamics for Static Avatars from Video Diffusion Priors](https://arxiv.org/abs/2612.35497)

**<font color=#1a73e8>作者：</font>** Heming Zhu, Jianchun Chen, Daoye Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Creating photorealistic animatable avatars with natural clothing dynamics typically requires calibrated multi-view studio capture of the subject performing diverse motions, which severely limits their large-scale this http URL generalizable avatar creation and monocular avatar capture methods reduce this cost, yet recovering detailed motion-dependent clothing deformations remains challenging, especially for loose garments and large movements. We present GenDynA, which learns a dynamic and animatable avatar from a static textured template reconstructed from rest-pose images, without additional subject-specific performance capture. Our key idea is to gather spatially and temporally consistent 4D performances of the target character across diverse motions, entirely from video-generation models. Given a template character in a rest pose, we combine a motion-driven video diffusion model with a view-interpolation video diffusion model to synthesize identity-preserving videos of diverse motions across many viewpoints with synchronized poses. Since the generated videos are not perfectly 3D-consistent, we register the template mesh to the generated performances using correspondence-guided coarse alignment and normal-based surface refinement to recover a spatially and temporally consistent surface. The tracked 4D human sequences then serve as supervision for our neural animatable avatar, which learns highly detailed motion-dependent geometry. Finally, we use a neural deferred renderer to synthesize photorealistic images of the tracked avatar. Experiments show that our method captures highly dynamic clothing, including challenging outfits such as dresses, and outperforms existing single-shot avatar creation baselines.

---


### 653. [Driving-LRM: 4D Large Reconstruction Model for Driving Scenes](https://arxiv.org/abs/2612.35513)

**<font color=#1a73e8>作者：</font>** Junge Zhang, Yanqi Jia, Runze Liao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-fidelity driving simulation is essential for advancing autonomous driving systems in perception, planning, and policy learning. As simulation becomes a scalable alternative to real-world data collection, photorealistic and spatio-temporally consistent rendering is critical for bridging the sim-to-real gap. However, achieving such realism is challenging due to complex motion dynamics, diverse scene appearances, and sparse sensor observations in real-world driving data. To address these, we propose Driving-LRM, a 4D large reconstruction model for driving scenes built around a Spatio-Temporal BEV decoder that lifts multi-view tokens into per-timestep voxel volumes and refines patch-centric queries with multi-scale temporal and frame-level spatial cross-attention. By leveraging feed-forward reconstruction, Driving-LRM converts real-world video sequences into reliable and temporally coherent 3D representations, providing a strong foundation for high-fidelity driving simulation and autonomous driving development. Project website: this https URL

---


### 654. [States Before Pixels: Large-scale Text-to-Video Generation in Representation Space](https://arxiv.org/abs/2612.35523)

**<font color=#1a73e8>作者：</font>** Tianxing Wu, Yuanzheng Ci, Kaixin Ding 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video representations learned by vision foundation models encode scene semantics and dynamics as spatiotemporal world states beyond pixel appearance. While representation autoencoders have shown promise for image generation, representation-space video generation remains largely underexplored, with the higher dimensionality of video representations posing additional challenges. In this paper, we demonstrate that native video representations can serve as effective modeling targets for large-scale, open-domain text-to-video generation. Our approach, WorldFlow, separates world-state modeling from visual rendering: a text-conditioned flow model first generates latent world states directly in native V-JEPA space, and a second-stage flow model then renders these states into high-quality videos in VAE space. This design retains the learned semantic structure of pretrained video representations as the basis for generation, while allowing fine visual details to be synthesized in a space designed for reconstruction. To enable effective diffusion-transformer denoising in this high-dimensional representation space, we systematically study its geometry and prediction parameterization. We find that by conducting Riemannian flow matching on the native representation manifold with $v$-prediction, high-dimensional video representations can be effectively modeled without introducing additional compression. Extensive experiments demonstrate that WorldFlow achieves high-quality text-to-video generation. Beyond RGB, the same generated world states can be readily rendered into well-aligned multimodal outputs such as depth, optical flow, segmentation, and human pose. These results demonstrate the feasibility of generating unified world states containing appearance, semantics, geometry, and dynamics within a shared representation.

---


### 655. [Atlas: Persistent Spatial Memory for Map-Grounded World Generation](https://arxiv.org/abs/2612.35528)

**<font color=#1a73e8>作者：</font>** Alexander Pondaven, Jenny Seidenschwarz, Sirish Srinivasan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent developments in video world modeling allow for interactive exploration of generated environments. However, those models struggle to maintain a consistent memory of the world: when returning to a previously explored area, they generate a different world from the one observed before. Retrieving past frames only partially solves this issue as its cost grows with generation length rather than world size, and stored frames become stale as the world changes. We propose Atlas to learn an implicit, map-grounded world memory. Atlas jointly generates the first-person view and an abstract top-down map of the world, conditioned on an expandable memory that spans the explored world. Because the model generates its own map, memory cells can be tied to map locations, so the memory is read and updated recurrently by location rather than by time. On Minecraft villages, Atlas outperforms baselines based on frame retrieval, 3D world states and latent registers, restoring the identity of the mob seen before in 77% of returns within the map, against at most 21% for the baselines. We further show that Atlas extends to dynamic scenes, updating its memory as the world changes. Anchored to the map, the same memory can also be shared between multiple characters.

---


> [!TIP]
> 当前位于：**651-655**（第 14/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | **651-655**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
