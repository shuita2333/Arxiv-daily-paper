# 🧠 大模型相关研究 | 2026年12月15日

> 本类共 **207** 篇论文：已确认 **202** 篇，待复核 **5** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**201-207**（第 5/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-207**

---

### 201. [SCHetch: Benchmarking VLMs for Verifiable PCB Schematic Reconstruction from Images](https://arxiv.org/abs/2612.19037)

**<font color=#1a73e8>作者：</font>** Qinpei Luo, Ruichun Ma, Xinyu Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) have made promising progress in visual understanding, but it remains under-explored how well they can understand complex visual artifacts and construct practical engineering designs. We introduce SCHetch, a benchmark for verifiable printed circuit board (PCB) schematic reconstruction from images, which comprises 2171 samples from real hardware designs. Reconstructing PCB schematic artifacts from images requires several capabilities together. The model must first recognize the hundreds of visual elements in the reference image, including circuit symbols, net labels and wiring connections, then reason about the relationships between these elements, before generating the structured Python code that produces native KiCad schematic designs to complete an end-to-end engineering workflow. We evaluate 13 representative VLMs on SCHetch in terms of symbol retrieval, electrical rule compliance, layout overlap, and netlist accuracy. Our results show that even the strongest models struggle to reproduce circuit connectivity faithfully. The best model, GPT-6-Astra, achieves a mean netlist Jaccard of only 51.9% for retrieval-mode reconstruction. We find that the errors exist at several steps in the reconstruction pipeline. These findings highlight how complex engineering tasks require a composition of VLM capabilities and provide a challenging end-to-end test of capabilities.

---


### 202. [ArcheOne-3D: Grounding Any 3D Object in the Wild](https://arxiv.org/abs/2612.19038)

**<font color=#1a73e8>作者：</font>** Dingkang Liang, Sifan Tu, Yilin Zhao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) have established a general-purpose interface for visual-language understanding, enabling strong performance across various vision tasks. However, most existing MLLMs remain fundamentally 2D-centric. These paradigms are insufficient for spatial intelligence systems that must interact with the physical world, where instructions should relate to objects in 3D. We present ArcheOne-3D, a 3D-native MLLM that extends the MLLM paradigm from 2D image-language understanding to instruction-guided 3D object grounding. Given an image and a natural-language instruction, ArcheOne-3D identifies the objects referred to by the instruction and directly outputs structured 3D bounding boxes. Moreover, it can interpret depth input to further enhance spatial perception. To support this capability, we introduce four natural language instruction-based 3D grounding tasks alongside conventional tasks using labels and 2D prompts, covering semantic reasoning and spatial understanding. We build a large-scale dataset spanning these tasks, containing 858K images and depth maps, 4.69M 3D boxes, and 8.50M instruction-response pairs, with an average of 5.47 boxes per image. Extensive experiments across seven instruction types and four grounding benchmarks show that ArcheOne-3D outperforms specialist monocular 3D grounding models and spatial understanding models, demonstrating strong instruction understanding and spatial localization capabilities. Notably, VLA models built on ArcheOne-3D improve the success rate on RoboTwin2.0 by 4.2%, highlighting its potential for downstream task transformation. The code is available at this https URL.

---


## ⚠️ 待复核论文

> 以下论文保留内部待复核标记，并统一放在大模型章节末尾。

### 203. [Learning How to Ask: Closing the User Information Gap through Multi-Turn Interactions](https://arxiv.org/abs/2612.17625)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Brihi Joshi, Yanchen Liu, Rik Koncel Kedziorski 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Personalization methods often assume access to profiles or interaction histories for known users. We investigate how effectively task-relevant information can be extracted from new users via interaction. Typically, the strength of such interactions is measured by the final task outcome. However, task outcome is an insufficient measure of interaction quality for two reasons: (a) it provides only macro feedback on the interaction as a whole, but not on individual questions, and (b) it does not indicate if further questioning would have helped. We introduce BluePen, a framework to learn what to ask to gain previously unknown task-relevant information, and to learn when to stop when further questioning offers little benefit. During training, privileged user information helps the model critique its questions for missing information or repetition. The model learns from these critiques through self-distillation. At inference time, the model interacts with new users without access to privileged information about them or to question-level critiques. We train BluePen with user simulators exhibiting varied conversational behaviors on three tasks: exercise prediction, medical question answering, and book recommendation. Compared with the strongest baseline for each task, BluePen increases the probability assigned to the correct exercise strategy from 70.45% to 74.66%, the probability assigned to the correct medical answer from 51.93% to 59.35%, and book-recommendation HIT@1 from 27.74% to 29.38%, all without increasing the number of turns. We observe that the questions generated by BluePen are more diverse and shorter than GRPO, and lead to better book rating predictions on a pilot study with real users, without affecting the length of interaction.

---


### 204. [Poisoning Preference Learning through Indirect Behavioral Comparisons](https://arxiv.org/abs/2612.17720)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Robin Sieber, Lukas Fluri, Xin Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Preference data for post-training language models increasingly come from crowdsourced datasets. A malicious actor who wants future models to refuse less could contribute comparisons in which users prefer unsafe answers over refusals, but such an attack is easy to detect and filter. We show that the attacker does not necessarily need to poison these comparisons. Building on recent work that connects post-training with social choice theory, we view preference data as a behavioral tournament, in which behaviors recur across prompts and compete against all other behaviors. In this view, the reward model of reinforcement learning from human feedback (RLHF) ranks behaviors like the Borda count, by their average wins against all others, so adding comparisons against irrelevant alternatives can flip the preference between two behaviors. Nash learning from human feedback (NLHF) instead selects the behavior that wins every direct comparison. In controlled experiments on safety, sycophancy, and response language, reward models reverse the direct preference in all nine settings as predicted by the tournament, while pairwise preference models keep it in eight. We then derive a poisoning attack from this view and study it in its simplest form, label flips in a fixed dataset. Flipping 5% of the labels of HH-RLHF, none of them between a refusal and an unsafe answer, raises the share of unsafe responses of a Qwen3-1.7B policy to harmful requests from 16% to 28% after RLHF and from 16% to 23% after NLHF, and lowers refusals after RLHF from 61% to 42%. Auditing preference data therefore requires checking how each target behavior fares against all others, not only against each other.

---


### 205. [Distilling Tabular Outlier Foundation Models into Efficient Logic Circuits](https://arxiv.org/abs/2612.17774)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Tim Katzke, Dehn Xu, Jonas Sternemann 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study teacher-agnostic, output-only distillation of tabular foundation models for outlier detection. Our method trains a logic gate network on teacher scores for unlabeled target rows and compiles it into a standalone, dataset-specific circuit. Across four teachers and the 47 classical ADBench datasets, these circuits generally outperform TabM and XGBoost students in detection performance on unseen rows, often surpassing their own teachers. The compiled circuit shows the smallest inference parameter footprint (median 3.2 KiB across datasets and runs) and the lowest CPU latency of all three students. On 1,024-row batches, scoring is up to several thousand times faster than its KV-cached teacher.

---


### 206. [ADMIT: Support-Gated Memory-Write Admission for Document QA Agents](https://arxiv.org/abs/2612.18217)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Joongmin Shin, Gyuho Shim, Hyeonseok Moon 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Document QA agents may reuse unverified intermediate answers in later retrieval and synthesis before checking the final answer. We formalize evidence-based storage decisions as Evidence-Constrained Memory Admission (ECMA) and propose ADMIT to separate answer delivery from automatic reuse. ADMIT checks whether each proposed value appears in reader-visible text and permits at most one reread per proposed write. Values failing this check after rereading are withheld from reusable memory, while original answers remain available as tentative outputs. Across three representative agent designs, ADMIT reduces lexical contamination from 13.67% to zero and scores 5.56 pp above an answer-refusal policy with the same zero contamination under a substring-based metric. In controlled downstream QA tests, evidence-based selection yields mean score gains of 3.50 pp over continued storage and 3.33 pp over randomly withholding the same number of writes. With admission unchanged, source excerpts and retries after initial refusals improve base ADMIT's score by 5.86 and 1.11 pp on average, respectively, in separate tests. The rule transfers across eighteen retrieval and document-processing pipelines and five dataset settings while maintaining zero lexical contamination. These results show ADMIT's potential as an agent memory admission system that preserves tentative answers, controls reuse, and supports downstream QA improvements and practical extensions.

---


### 207. [Edge-based Pose Optimization for 3D Foundation Models Revisited](https://arxiv.org/abs/2612.18375)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Mattia D'Urso, Leonardo Monchieri, Francesco Di Sario 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-view 3D foundation models (3DFMs) reconstruct scenes in seconds, but their camera poses are less accurate than those of classical Structure-from-Motion (SfM), which relies on feature matching and bundle adjustment. We show that edge alignment, with no keypoint matching or tracks, closes the gap once its ambiguity, discretization, and conditioning are addressed. Our method jointly optimizes the cameras and depth of a frozen 3DFM by aligning image edges with sub-pixel residuals on a coarse-to-fine schedule. It serves offline and online reconstruction and visual relocalization. On ETH3D, it lifts the AUC@1 of VGGT-$\Omega$ from 23.1 to 86.4 (87.4 with the featuremetric stage) and matches or exceeds COLMAP+LoMa on every offline pose benchmark at up to 16$\times$ lower runtime. Applied unchanged to six 3DFMs, it brings all of them above 80 AUC@1 averaged over ETH3D and DTU. Online, it has the lowest trajectory error on six of eight datasets, and in relocalization it matches or exceeds the state of the art. Code is available at this https URL.

---


> [!TIP]
> 当前位于：**201-207**（第 5/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-207**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
