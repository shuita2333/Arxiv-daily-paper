# 📦 其他研究 | 2026年12月23日

> 本类共 **655** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**601-650**（第 13/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | **601-650** | [651-655](./part-14.md)

---

### 601. [Beyond solution scores: formally verified mathematics from records of unsuccessful AI searches](https://arxiv.org/abs/2612.35106)

**<font color=#1a73e8>作者：</font>** Jiang Chang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Unsuccessful investigations can lead to important discoveries. Artificial intelligence (AI) now assists research across the sciences. Prominent studies and public benchmarks generally report whether AI met its goals but rarely report what else unsuccessful searches yielded. Here we show that such searches can yield rigorous mathematical discoveries beyond both the original question and the existing literature. We systematically reviewed records of unsuccessful searches on preregistered quantitative problems and of attempts marked unsolved by an independent public benchmark. Completing arguments where necessary, we obtained machine-verified reductions, new upper and lower bounds and general formulae that the original scores missed. In the quantitative Steinitz problem, an unsuccessful search for the exact four-dimensional radius yielded a formula for arbitrary finite point sets. The formula improved the uniform lower bound on the radius of a concentric inscribed ball from inverse quadratic to inverse linear in the dimension. An AI model then generalized the construction to tackle the quantitative Helly problem for volume. With at most $2d$ sets retained in dimension $d$, this improved the upper bound on the $d$th root of the intersection volume ratio to the optimal order of $\sqrt{d}$. Reviewing and verifying unsuccessful searches can thus reveal overlooked discoveries.

---


### 602. [CLS-RSI: Complementary Learning Systems for Recursive Self-Improving Agents](https://arxiv.org/abs/2612.35114)

**<font color=#1a73e8>作者：</font>** Ziyang Zhou, Fangzhou Xie, Ziqi Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recursive self-improving (RSI) agents learn from their own experience by updating either their model weights or, with the model frozen, the prompts, skills and code of their harness. Most harness-level methods keep an edit whenever it raises the benchmark mean, yet an edit learned from a few failures acts on every later input, so it can break answers the agent already got right and fail to transfer to unseen tasks. We introduce CLS-RSI, which follows complementary learning systems (CLS) theory and separates two update speeds: a fast wake stage admits scoped skills and code only if they fix more than they break on paired probes of recent failures and solved tasks, and a slow sleep stage moves a skill into the always-on core only if held-out tasks lose no more than re-evaluation noise. Judged by the criteria of model editing, the fast stage checks efficacy and locality, measured by negative flips from correct to incorrect, while only the slow stage can test generality. Across nine QA, coding and deep-search benchmarks, CLS-RSI outperforms twelve self-improvement methods, including GEPA, ACE, ADAS and MetaHarness, with the best score on six and an average of 77.11 against 68.35 for the strongest. It passes 83.33% of Terminal-Bench 2.0 tasks against 76.67%, leads on DeepSearchQA by 16 points, and is the only method above its initial harness on every transfer benchmark.

---


### 603. [Closer is not always better: evaluating latent predictions for video world models](https://arxiv.org/abs/2612.35131)

**<font color=#1a73e8>作者：</font>** Alessandro Rozza, Davide Mambelli, Juri Taresch 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When does a smaller error in latent space not indicate a better video forecast? We study V-JEPA 2, frozen and fine-tuned, and train DINO-Foresight on each of three video datasets. On Something-Something v2, a constant shared by all videos and V-JEPA 2 have nearly the same relative error under the training loss (0.77 and 0.76). Using the same distance to rank five continuations from videos with similar prefixes, they retrieve the correct one in 9.9% and 87.1% of cases, respectively. The constant also nearly matches the predictor's error in the V-JEPA 2 anticipation setting on Kinetics-400. There, V-JEPA 2 usually selects the same candidate for near and far requests, although on jointly encoded targets even a constant fitted per horizon identifies the requested one in 81% of cases. On Diving48, lower error tracks higher accuracy in retrieving the requested frame across checkpoints in each of two DINO-Foresight training runs, with both metrics averaged over six forecast steps. However, across objectives, adding temporal-margin and variance penalties raises error while improving within-video retrieval for both models, so lower error does not imply better horizon identification. Finally, we estimate full-clip tokens from two frames and give the same estimates to two frozen classifiers. On Something-Something v2, the lowest-error estimate ranks first for a linear head but last for an attentive probe, whose accuracy falls from 38% to 5%. We recommend comparing forecasts with a constant baseline, testing whether they distinguish horizons within a video, and evaluating them with their intended reader.

---


### 604. [Vision-Aided IMU Calibrator: Robust On-body IMU Calibration from a Single Video](https://arxiv.org/abs/2612.35134)

**<font color=#1a73e8>作者：</font>** Dominik Hollidt, Christian Holz  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Inertial motion capture depends on expressing each IMU's orientations and accelerations in a shared world frame and knowing how each sensor is rotated relative to the body segment it is attached to. However, in practice, this requires careful placement and manual calibration routines (T-Pose) that do not scale to arbitrary sensor sets or in-the-wild use. We present VAIC, a visual-inertial calibration method that uses a few seconds of monocular video of arbitrary user motion plus uncalibrated IMU streams to jointly recover (1) each sensor's body location (as a vertex on an SMPL mesh), (2) its sensor-to-body mounting rotation, and (3) the global reference alignment to the world frame. Our method operates without predefined poses, fixed sensor configurations, or pre-calibrated hardware. Instead, we treat calibration as an optimization problem: from video-based SMPL recovery, VAIC searches for the sensor-to-vertex alignment that best explains the measured IMU signals given these vertex kinematics. Evaluated on TotalCapture (13 IMUs), VAIC localizes sensors with 95.9% correct bone assignment and 5.8 cm positional RMSE (97.9% and 5.1 cm when excluding low-excitation motions), and achieves up to 15.5° end-to-end orientation error, which outperforms all classical calibration methods such as T-Pose or walking-based calibration. When sensor positions are known, VAIC improves over T-Pose calibration, reduces body mounting error by 5.3°, and lowers overall body-orientation error. These results suggest a practical path toward plug-and-play inertial motion capture, providing reliable cold-start calibration that can also initialize or complement downstream continuous tracking systems. The code is released at: this https URL

---


### 605. [VAE-Loop: Reducing Reconstruction Drift in Autoencoders via Efficient Inference-Time Scaling](https://arxiv.org/abs/2612.35139)

**<font color=#1a73e8>作者：</font>** Zekai Zhang, Pengfei Xiong, Huishuai Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern autoencoders can reconstruct images and videos with high fidelity, yet details preserved on the first pass can disappear over repeated reconstructions, even without edits. To reduce this reconstruction drift, we introduce VAE-Loop, a framework that scales inference computation while keeping the autoencoder weights fixed. Our central idea is to keep the input encoding fixed as a target while refining the latent representation passed to the decoder. Richardson Latent Refinement (RLR) re-encodes each reconstruction and uses the discrepancy from this target to guide the next update. Since corrections estimated independently at adjacent rounds tend to align, CrossRound Richardson Latent Refinement (RLR-C) carries the correction forward and updates it periodically. Increasing RLR from one to two steps per round lowers final LPIPS on all four image and four video autoencoders tested; after 100 image reconstruction rounds, four steps reduce mean final LPIPS by 81.8% relative to one. With one update every four rounds, RLR-C reduces the encoder and decoder budgets by 58.3% relative to two-step RLR while achieving lower final LPIPS on all four image models.

---


### 606. [Are Feature Discovery Algorithms Geometrically Biased?](https://arxiv.org/abs/2612.35140)

**<font color=#1a73e8>作者：</font>** Se Eun Choi, Paul Breiding  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When feature discovery algorithms in mechanistic interpretability decompose neural activations, does the recovered geometry reflect the structure learned by the network or the geometric preferences of the algorithm? We study this question in synthetic configurations with known features, explore known feature discovery failures, and connect our findings to the condition number of join decompositions by Breiding-Vannieuwenhoven. Our experiments are guided by the geometry of that condition number. Even when the decomposition with respect to the ground-truth features is unique, poorly conditioned feature arrangements can lead to feature splitting and merging, often resulting in smaller reported condition numbers. For a simplified linear encoder, we show that under certain assumptions, the reconstruction loss contains a condition-dependent term. This provides a possible mechanism for favoring well-conditioned arrangements.
Our results show that a well-conditioned recovered feature arrangement does not necessarily imply a well-conditioned underlying one. This calls into question whether learned dictionaries can be used as evidence for the geometry of neural representations. We further show that when features are considered as nonlinear manifolds, decompositions on these feature manifolds can be substantially better conditioned than those in their linear spans.

---


### 607. [PTQ4SAM3D: Post-Training Quantization for 3Dfying Anything Model](https://arxiv.org/abs/2612.35145)

**<font color=#1a73e8>作者：</font>** Wenlun Zhang, Yunshan Zhong, Zihao Ding 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Despite its remarkable 3D object reconstruction capabilities, SAM3D incurs substantial computational costs that hinder practical deployment. Post-Training Quantization (PTQ) offers a promising solution, yet existing methods exhibit considerable performance degradation. Our investigation reveals two distinctive quantization challenges: distributional heterogeneity within the Mixture-of-Transformers architecture and nonuniform geometric sensitivity to quantization errors. To address these challenges, we propose PTQ4SAM3D, an architecture- and geometry-aware PTQ framework. Cross-Stream Reparameterization (CSR) reconciles the distinct scaling requirements of the shape and pose streams and balances heterogeneous query and key distributions through equivalent transformations at no additional inference cost. Geometry-Preserving Reconstruction (GPR) incorporates geometric information into block-wise reconstruction to prioritize boundary feature fidelity and preserve local feature contrasts. Extensive experiments across two datasets demonstrate the consistent superiority of PTQ4SAM3D across varying quantization precisions and baselines. Our GPU acceleration engine further achieves up to 1.72x end-to-end speedup over FP16 inference on the NVIDIA RTX 5090.

---


### 608. [Hydra: Scaling Multi-Agent Reinforcement Learning for Research](https://arxiv.org/abs/2612.35149)

**<font color=#1a73e8>作者：</font>** Arnav Gudibande, Maksim Gaiduk, Jiayu Tang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Open-ended research is the next frontier for reasoning agents. On the live web, agents must navigate ambiguity, weigh conflicting evidence, and deeply investigate under tight cost and latency constraints. This paper introduces Hydra, a scalable asynchronous multi-agent reinforcement learning (RL) system for research. Teams of agents run web searches and parse pages in a code-execution sandbox and coordinate through direct peer messaging. Starting from a 321B-parameter GLM-5.3-Flash base model, Hydra is trained on a web curriculum of open-ended tasks verified directly against retrieved web sources, with large-scale asynchronous RL. Hydra substantially advances the quality-cost Pareto frontier across research benchmarks, including WANDR, DSQA-300, and BrowseComp-300. Independent evaluation from Vals AI also shows generalization to research tasks in unseen domains such as finance and law, with Hydra reaching the Pareto frontier on Legal Research Bench v2, ranking first among open-weight models while providing substantial cost savings. Scaling RL for research additionally reveals key insights that standard text-reasoning recipes miss: (i) a trained low-effort model can outperform the untrained base model at max effort; (ii) a joint latency and tool cost penalty reduces multi-agent runtime and leads to emergent organizational behavior as RL training scales; (iii) pricing web tools and model tokens on one scale while filtering tied rollout groups keeps deep research from being cut short by cost penalties; and (iv) at larger total token budgets, one policy trained across reasoning efforts outperforms a separate policy for each effort.

---


### 609. [Close Encounters: An Empirical Field-Study on Effects of Interventions Mitigating Phubbing Behavior](https://arxiv.org/abs/2612.35157)

**<font color=#1a73e8>作者：</font>** Luca Maxim Meinhardt, Manuela Dragic, Ronja Lehle 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Phubbing, smartphone use during social encounters, is widespread and associated with reduced attention to the partner. Prior work on phubbing interventions has rarely measured effects during actual phone use in the field. We address this with a two-week within-subject field study (N=20) using an application that detects encounters via Bluetooth beacons. In the intervention condition, a pop-up appeared whenever participants used their phones during an encounter. Bayesian models showed that the intervention did not change whether participants picked up their phone, but once they did, they spent less of the encounter on it. Participants also reported lower distraction and higher conversation intimacy, and tended to feel closer to their partner. The intervention thus did not reduce phubbing occurrence but improved the encounter experience. Whether it succeeded, therefore, depends on what is measured, so we argue that such interventions should be judged by both phone use and encounter quality.

---


### 610. [On Validation-Guided Control of Activation-Aware Iterative Unstructured Pruning: An Empirical Study](https://arxiv.org/abs/2612.35161)

**<font color=#1a73e8>作者：</font>** Sara Meftah, Mohamed Reda Hamou  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Iterative unstructured pruning must determine which weights to remove and how much sparsity to introduce without degrading generalization. This study evaluates an iterative pruning procedure combining layer-wise activation-RMS weight scoring with a validation-loss-guided multiplicative controller. At each attempt, a fraction of active weights is pruned independently in convolutional and linear layers, followed by four epochs of Adam fine-tuning. Candidates are accepted when validation cross-entropy does not exceed the dense reference loss by more than 0.005; otherwise, weights and masks are restored and the pruning fraction is halved.
Across five random seeds on CIFAR-10/SmallCNN, CIFAR-100/SmallCNN, and CIFAR-10/ResNet-18, the method retains 37.21%, 45.97%, and 68.53% of prunable weights, with mean test accuracies of 75.21%, 43.46%, and 91.77%, respectively. Matched-budget cubic polynomial schedules achieve higher mean accuracy on both SmallCNN benchmarks, while an unpruned control receiving the same fine-tuning budget performs best on those benchmarks. On ResNet-18, accuracy differences are inconclusive and retained weights vary substantially across seeds (18.44%-100%). Activation-RMS scoring also shows no statistically clear accuracy advantage over magnitude-only scoring. These results highlight the limitations and instability of hard-threshold validation-guided pruning control.

---


### 611. [What Dice Misses: Small-Lesion Loss in Compressed Whole-Body PET/CT Segmentation](https://arxiv.org/abs/2612.35162)

**<font color=#1a73e8>作者：</font>** Marouane Tliba, Taifour Yousra, Mohammed Oussama Benyahia 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Compressed segmentation networks are judged by a global overlap metric and a theoretical compute count, yet in oncologic PET/CT the error that matters clinically is a missed small lesion, which a volume-weighted score barely registers. We compressed a leakage-controlled ResEnc-L nnU-Net teacher to 50% and 30% of its multiply--accumulate operations (MACs) by structured pruning or by compact students trained from scratch, recovered every student with knowledge distillation (KD) under one protocol, and evaluated all models once on a sealed cohort of 304 FDG and PSMA studies (5,309 lesions) under an analysis frozen before the test set was opened. Pruning left Dice essentially unchanged (+0.004, -0.017) while recall for lesions below 1 mL fell by -0.045 and -0.084 (Holm p=0.0055, <0.001); larger lesions were unchanged. We prove that the Dice change caused by missed lesions is bounded by their share of tumour volume, which is 1.8% here although they are 38% of all lesions. Under the short recovery schedule, inherited teacher weights had a far larger effect on small-lesion preservation than the channel-selection criterion (+0.232 vs. -0.003), whereas the same compact architecture trained for the full schedule without KD matched the teacher at half the MACs. Halving the MACs sped the GPU up 1.28 times but a whole study only 1.07 times; peak memory fell by 33%. Compressed PET/CT segmenters should be reported beyond Dice and MACs: by lesion size, error volume, and measured runtime and memory. Code available at: this https URL

---


### 612. [Calibrated Confidence-Aware Fusion Network (CCAFN) for COVID-19 CT Image Classification](https://arxiv.org/abs/2612.35165)

**<font color=#1a73e8>作者：</font>** Tuba Jameel, Fatima Asif, Ayesha Arshad 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The COVID-19 pandemic has created an urgent need for fast and accurate diagnostic systems. While recent advances in deep learning have enabled effective COVID-19 classification from chest CT scans, individual CNNs may lack global contextualization, confidence calibration, and interpretability. This study builds upon the fuzzy rank-based ensemble proposed by Kundu et al., which combines VGG11, WideResNet50-2, and InceptionV3 using a Gompertz-based fusion function. We identify limitations including the use of a fixed empirical Gompertz constant and limited confidence-aware interpretability. We propose the Calibrated Confidence-Aware Fusion Network (CCAFN), which introduces three main improvements. First, an SE block is integrated into WideResNet50-2 for channel-wise feature recalibration. Second, Temperature Scaling is applied to each backbone to obtain calibrated probability outputs. Third, a Fusion MLP learns adaptive weights from the calibrated probabilities and confidence scores of the three backbones. Grad-CAM is additionally applied to each backbone, with the resulting heatmaps aggregated to provide an overall visualization of influential lung regions. The proposed approach was evaluated on the Harvard Dataverse CT and SARS-CoV-2 CT Scan datasets. CCAFN achieved an accuracy of 94.40% with an average confidence of 0.9155 on Harvard Dataverse and 99.19% with an average confidence of 0.9700 on the SARS-CoV-2 dataset. The results demonstrate that CCAFN provides adaptive fusion, calibrated confidence, and improved interpretability while maintaining competitive COVID-19 classification performance.

---


### 613. [EgoWhale: High-Throughput Ego2Robot Data Synthesis](https://arxiv.org/abs/2612.35170)

**<font color=#1a73e8>作者：</font>** Qijun He, Youcheng Fang, Binghua Ren 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Egocentric human-manipulation data has been widely used for robot task training due to its easy collection and large scale. However, the graphical gap between human arms and robots has led to worse training performance. To bridge this gap, a pipeline has been built to convert egocentric human data to synthesized robot data, but this serial execution pipeline cannot efficiently and continuously process the large-scale data stream. To establish a sustainable data processing pipeline and accelerate it, we present EgoWhale, a high-throughput pipeline that combines asynchronous pipeline parallelism with GPU-accelerated execution. EgoWhale runs independent stages concurrently, reuses loaded models across episodes, and batches inverse kinematics queries from multiple episodes on the GPU, achieving much higher throughput while maintaining the quality of the synthesized results. We conduct evaluations on three datasets, and the results show that EgoWhale exceeds 100 FPS in end-to-end throughput on an 8-GPU configuration. Compared with the serial Ego2Robot baseline under matched GPU budgets, EgoWhale typically achieves over 6 times higher throughput with equivalent synthesis quality.

---


### 614. [Engineering Public Health Data Readiness for AI-Enabled Decisions: A Mission-Driven, Decision-Specific and Equity-Aware Framework](https://arxiv.org/abs/2612.35192)

**<font color=#1a73e8>作者：</font>** Nikolay Lipskiy, Stephen V. Flowerday, Dmitrii Kharchevnikov  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Background: Responsible AI adoption and growing expectations for AI democratization underscore the need for equity-aware implementation in public health. Data that appear adequate in aggregate can be insufficient for particular public health decisions and affected populations. Existing dataset-quality, organizational-readiness, and AI-governance assessments do not necessarily establish decision-specific sufficiency. Methods: We introduce Public Health Digital Mission Engineering (PH-DME), a ten-step methodology integrating mission and requirements engineering with selected principles of critical systems thinking. An integrative, standards-informed review of 95 sources informed 68 candidate requirements spanning 24 data-quality characteristics. Boundary critique examines decision purposes, affected populations, and information needs. Readiness is assessed against predefined criteria, separately from AI justification. Results: Four determination values distinguish demonstrated failure from inability to evaluate. Missing evidence cannot justify population exclusion, and favorable findings cannot offset necessary group-specific failures. A documentary source screen yielded 33 of 43 unevaluable observations. In a constructed case, pooled coverage of 94.1% concealed inadequate coverage of 50% among adults aged 65+. Examination of an alternative decision boundary identified additional population and in-formation needs without altering the original readiness findings. Conclusions: PH-DME makes decision-specific public health data readiness explicit, traceable, equity-aware, and open to boundary reconsideration. The demonstrations are formative; independent and operational validation remain outstanding.

---


### 615. [View4D: Synchronized Multi-View Video Generation in the Open World](https://arxiv.org/abs/2612.35197)

**<font color=#1a73e8>作者：</font>** Yunzhi Yan, Zhen Xu, Haotong Lin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present View4D, a generative method that synthesizes synchronized multi-view videos with moving cameras from a single input video. Video generation models have recently evolved toward the new paradigm of world models, yet they typically generate scenes along a single camera trajectory. While recent methods explore multi-view video generation in the open world, they remain limited to static cameras. To achieve multi-view videos with camera movement, we propose a multi-view attention module that incorporates camera poses as relative positional encodings to ensure cross-view consistency. We further design an optional geometry-injection module to seamlessly leverage the 3D structures extracted from the input video. Finally, a hybrid training strategy is introduced to effectively integrate synthetic multi-view videos with real-world images and videos. Extensive experiments demonstrate that View4D significantly outperforms existing state-of-the-art methods, achieving superior geometric consistency and visual fidelity on complex in-the-wild videos. Overall, our work marks a crucial step in advancing generative world models -- transitioning from single-camera trajectories to synchronized 4D observation under continuous camera motion.

---


### 616. [Beyond Knowledge Transfer: Non-Human Embodiment for Environmental Education](https://arxiv.org/abs/2612.35200)

**<font color=#1a73e8>作者：</font>** Htet Htet June Han, Qi Zhen Hwang, Zhao Weidong 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Effective conservation education must communicate ecological facts while also making distant environmental threats personally meaningful. Virtual reality (VR) may support this goal by allowing learners to experience such threats from a non-human perspective, yet it remains unclear whether embodied interactive VR primarily improves factual learning, affective engagement, or both. We present EcoShift VR, a dual-ecosystem experience in which users embody either a Sunda pangolin facing pollution and poaching or a blue shark facing pollution and bycatch. We evaluated EcoShift VR in a controlled 2x2 between-subjects study (N=40) comparing Medium (embodied interactive VR vs. lecture-style informational video) and Ecosystem (terrestrial vs. marine). As the media differed jointly in immersion, embodiment, agency, and interaction, their individual contributions cannot be isolated. All four conditions showed significant within-group factual knowledge gains after Holm--Bonferroni correction across the four paired comparisons, with no significant Medium effect on knowledge gain. Before multiplicity correction, 10 of the 13 Medium effects were statistically significant and favored embodied interactive VR, including nature connectedness, state empathy, perceived environmental awareness, and several curiosity and inquisitiveness this http URL Holm--Bonferroni adjustment across the 13 Medium comparisons, only the three state-empathy subscales (affective, cognitive, and associative) and the post-experience domain-specific curiosity composite remained statistically significant. A secondary within-condition analysis also identified a significant increase in nature connectedness for VR--Marine (p_Holm=.0053), although the overall Medium effect on nature connectedness did not survive correction.

---


### 617. [Utilizing Explainable AI Concepts for Audio Emotion detection](https://arxiv.org/abs/2612.35203)

**<font color=#1a73e8>作者：</font>** Eran Kaufman, Leead Gotlieb, Riva Shalom  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> This paper proposes a novel approach of concept-based explainability for auditory artificial intelligence this http URL conventional methods, our approach provides human-interpretable explanations by identifying explicit voice attributes that are both intuitive prosodic cues and also visually apparent in spectrograms. We demonstrate that our approach achieves definitive results. This interpretable framework offers actionable insights into model-latent decision making processes and can be extended to various speech processing tasks, help debug the system, enhancing transparency and fostering trust in automated systems.

---


### 618. [UniRL: A Unified Framework for Generative Reinforcement Learning](https://arxiv.org/abs/2612.35213)

**<font color=#1a73e8>作者：</font>** UniRL Team  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We present UniRL, a unified programming model and distributed runtime for reinforcement learning across single-stage and composed multimodal generative workflows. UniRL organizes trajectories into stage layers that record decoded outputs, conditioning inputs, rewards, and modality-specific replay states, while tracking parent--child lineage across stages for reward propagation and group-relative credit assignment; explicit stage contracts decouple model adapters from RL algorithms and training stacks for reuse across compatible architectures. Evaluating UniRL across language reasoning, image generation and editing, audio--video diffusion, and composed autoregressive-to-diffusion pipelines demonstrates three unified capabilities. First, under shared execution roles and stage contracts, UniRL improves autoregressive math reasoning via divergence-regularized RL, raises held-out text-to-image preference and compositional alignment, and reuses a single FlowGRPO stack across high-resolution image and joint audio--video models. Second, in composed prompt-rewrite-to-image RL behind a frozen rewriter, lineage-based root and rewrite credit groupings both substantially improve original-prompt preference over the base model and reproduce the group advantages of an explicit ID join without manual table joins. Finally, in distributed execution, reference transport eliminates coordinator payload serialization and colocated memory duplication with millisecond-scale overhead, while microbatched scoring accelerates image-editing rollouts with remote vision--language judges. On native colocated diffusion benchmarks, UniRL further achieves $1.71\times$ the throughput of VeRL-Omni.

---


### 619. [BullsEye: Webcam Eye-Tracking in the Browser with a Hybrid Geometric-Neural Design](https://arxiv.org/abs/2612.35215)

**<font color=#1a73e8>作者：</font>** Maxime Rivest, Christopher Potts, Moritz Sudhof  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Webcam-based eye-trackers are widely used across diverse scientific and industrial contexts, and recent approaches (WebEyeTrack, SaccadeJS) perform accurate gaze estimation while running entirely in the browser. In this paper, we establish a new state of the art for lightweight in-browser eye-tracking with BullsEye, a compact, easy-to-use tool that supports privacy-preserving federated learning. BullsEye uses a hybrid geometric-neural design: explicit 3D geometry components estimate head pose from face landmarks, rotate a virtual camera to level the eyes, and intersect the predicted gaze ray with the screen. The primary learned component is a 5.19M-parameter eye-strip model, initialized from SaccadeJS and fine-tuned on about 20 minutes of video (6,472 frames) from one person. On the MPIIFaceGaze and ETH-XGaze benchmarks, BullsEye outperforms both SaccadeJS and WebEyeTrack at every calibration budget, and most decisively with few targets. It trails UniGaze-B16, but that model has 86M parameters and thus deploys successfully in-browser in only 31% of sessions in our evaluations vs. 100% success for BullsEye. In addition, BullsEye outperforms SaccadeJS in head-to-head calibration experiments, especially in conditions involving head tilt. Federated learning is also effective: for each new user, we train a lightweight LoRA locally in WebAssembly right inside the browser tab, and no video leaves their computer. Aggregating these anonymous LoRAs across participant groups reduces median error on our stress tests from 6.10 to 5.27 cm. We release BullsEye as an open-source, open-weights tool to enable others to collect high-quality eye-tracking data in a privacy-preserving way: this https URL

---


### 620. [Testing the Test Oracles of Enterprise Agents: An Execution-Grounded Audit of EnterpriseOps-Gym](https://arxiv.org/abs/2612.35219)

**<font color=#1a73e8>作者：</font>** Jhih-ci Chao, Win Moe, Aung San Khaing  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Do the SQL checks in EnterpriseOps-Gym capture what enterprise users ask agents to do, and how do errors in those checks affect reported scores? We investigate all 649 public tasks through mechanical screening, human execution and review of recorded traces. We find contradictory assertions, checks that accept duplicate records and expected values that the available tools cannot produce. For each of 475 retained tasks, a worker reached a passing state on the unmodified task. Each worker could inspect assertion names and pass/fail feedback and make up to four submissions per task. A pass establishes that the checks are satisfiable under this protocol. How often these checks accept incomplete or incorrect solutions remains unknown. Using 6,490 saved attempts from ten model configurations, we recompute scores on the retained tasks and separately examine how changing the checks affects individual verdicts. Restricting the task set raises every configuration's pass rate by 1.4-12.0 percentage points. The full and retained rankings agree in the observed data and in 58% of paired task-bootstrap samples. On 19 tasks where the evaluator compares numeric strings with integers, numeric comparison reclassifies 36 of 190 failures as SQL passes. Changes to task instructions or tools require fresh executions.

---


### 621. [Vision Fluxer with Dynamic Global Receptive Field](https://arxiv.org/abs/2612.35230)

**<font color=#1a73e8>作者：</font>** Chenheng Xu, Dan Wu, Ying Nian Wu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A token mixer should provide a global receptive field and input-dependent mixing at tractable cost: convolution, with its local, static kernel, offers neither, and self-attention offers both at a cost quadratic in the number of tokens. Frequency-domain convolution attains a global receptive field at $O(N\log N)$, but its filter is fixed after training. Conditioning the filter pointwise on the input admits two constructions: the filter may be generated in frequency from the spectrum, or in space from the signal and then transformed. A linear generator cannot distinguish the two, and the choice between them has gone unexamined. Here we show that once the generator is nonlinear the two constructions are no longer interchangeable, and adopt the spatial one: Fluxer generates a full-resolution kernel as a pointwise projection of the input, so that the mixing amounts to a bilinear interaction between two nonlinear views of a single feature map. Three separations position Fluxer relative to static spectral filters, local convolution, and frequency-pointwise masks; our experiments bear most on the last: in the same backbone, a frequency-pointwise generator recovers only a small part of the gap between a static filter and Fluxer on ImageNet-1K. As a drop-in backbone, Vision Fluxer (ViF) achieves the most favorable accuracy--compute trade-off among representative single-stream hierarchical backbones on classification, detection, and segmentation, indicating that convolution, once equipped with a dynamic global kernel, constitutes a competitive foundation.

---


### 622. [EVERA: Data-Free Self-Evolution of Unified Multimodal Models through Verifiable Experience](https://arxiv.org/abs/2612.35248)

**<font color=#1a73e8>作者：</font>** Junming Liu, Wentao Wang, Tianyi Tan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Unified multimodal models can learn from tasks, images, and solutions they generate themselves. Many self-evolution methods select these examples using uncertainty or response agreement. A central question is whether training on the selected examples improves performance on independent problems. We introduce EVERA, a data-free self-evolution framework driven by externally verified experience. Starting from a single frozen backbone, EVERA coordinates four roles across three adapters -- a Proposer, a visual Generator, a generative Solver, and a JEV Decision Solver that ranks a finite set of candidate actions in a single forward pass. These roles are optimized jointly and co-evolve through external verification: the Proposer and Generator receive a reward that includes one-step reference risk reduction weighted by proposal novelty, the generative Solver learns from verified outcomes, and a validation gate checks each proposed joint update. After initial alignment, this process builds a self-improving multimodal curriculum from generated tasks and verified outcomes. Across three backbones, EVERA improves multimodal reasoning, code generation, and GUI grounding. On MathVista-mini, LLaDA2.0-Uni gains 8.60 points over Base and leads the strongest matched baseline by 7.60 points. HumanEval gains reach 4.88 points, and GenEval scores rise on all three backbones.

---


### 623. [From Imagining Questions to Imagining Tools: Building Executable World Models for Simulation Question Answering](https://arxiv.org/abs/2612.35255)

**<font color=#1a73e8>作者：</font>** Ashraf Abdul-Muumin, Yuxin Zi, Kaushik Roy  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Simulation question answering (QA) tests which properties of a simulated outcome an agent can predict from partial observations. Which computations should an agent prepare if it can acquire only a few tools before it sees the question? We study question imagination to anticipate demand for tools and tool imagination to extend what the agent can compute. The agent links each proposed tool to an imagined question, implements it as a program, and tests its predictions. Across 990 questions in four environments, selecting the tools most often required in development yields the highest QA accuracy in all twelve model--environment comparisons with fallback available. Of 3,158 proposed tools, 30 pass validation. Among 3,128 rejections, 1,730 final programs run without reported errors yet answer no validation questions. None of the 1,166 proposals initially rejected for insufficient coverage gains admission after revision. Generated tools directly supply four correct answers across two distinct questions. In all four cases, the agent restricted to existing tools also answers correctly with fallback prediction and abstains without it. Thus, final QA accuracy alone can conceal whether an agent constructed and used a predictive rule.

---


### 624. [Reconstruct What Matters: Representation Cleaning for Sparse Autoencoders](https://arxiv.org/abs/2612.35258)

**<font color=#1a73e8>作者：</font>** Robin Hesse, Amin Parchami-Araghi, Umut Kaan Kavaklı 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mechanistic interpretability aims to uncover how deep neural networks (DNNs) represent and process information, for example, by mapping neural representations to semantically meaningful concepts. In this context, sparse autoencoders (SAEs) have emerged as popular tools for learning more monosemantic features by reconstructing neural activations as sparse combinations of features. While the resulting features can be more interpretable, the reconstruction objective does not consider how the downstream model uses the activations to produce its output. The SAE can therefore learn interpretable features that have little relevance for the model's output, limiting their utility for several mechanistic interpretability applications such as identifying concepts that drive decisions or steering model behavior. In this work, we address this mismatch at two levels: (i) the representational level and (ii) the semantic level of the SAE dictionary. Specifically, we first propose CLEAR, a representation cleaning approach that removes components with little influence on downstream computation from the reconstruction target. This allows the SAE to devote its limited capacity to components with greater downstream influence, improving the sparsity-output-reconstruction trade-off. Second, we propose CUT, a semantic reweighting approach that uses each sample's retained magnitude after CLEAR cleaning as a relevance signal, indicating the task relevance of that sample. By emphasizing the reconstruction of samples with greater retained magnitude, we encourage the SAE to learn more task-relevant concepts. Our experiments demonstrate that the combined CLEARCUT improves existing SAEs in both downstream fidelity and the task relevance of the learned concepts.

---


### 625. [Pairwise-Guided Image Stylization with Dual-Path Pairwise Guidance](https://arxiv.org/abs/2612.35264)

**<font color=#1a73e8>作者：</font>** Bingjie Gao, Shuochen Chang, Qingyang Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Exemplar-based style transfer is commonly formulated as a triplet, in which a single reference image must specify the target style while inevitably entangling it with reference content. We present PairStyle, a style-specialized quadruplet framework that instead learns the transformation from a before-after exemplar pair and applies it to a new input image. Built on a pretrained multi-image editing Diffusion Transformer, PairStyle introduces Dual-Path Pair Conditioning: token-level cross-attention transfers fine-grained local style changes, while global style modulation controls holistic color, illumination, and atmosphere. Both paths jointly condition on the ordered exemplar pair and the input image, enabling transformation-aware generation with a fixed, content-agnostic text instruction. We further construct approximately 68K transformation-consistent quadruplets for style change and makeup transfer through video-based and keyword-driven editing with automated alignment and consistency verification. Experiments against triplet style-transfer methods, specialized makeup-transfer methods, and general quadruplet editors demonstrate that PairStyle achieves a strong balance between transformation fidelity and content preservation on both style change and makeup transfer. It also generalizes effectively to the public ImgEdit style-change benchmark without additional fine-tuning. Ablation studies validate the effectiveness of quadruplet supervision and the complementary contributions of the two conditioning paths. Data and code are released at this https URL.

---


### 626. [LoopSync: Kinematics-Aligned Retrieval and Zero-Leakage KV Attention for Persistent Video World Models](https://arxiv.org/abs/2612.35269)

**<font color=#1a73e8>作者：</font>** Shengxi Zhang, Yanpeng Hu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Interactive video world models generate long 3D scenes chunk by chunk from camera or keyboard inputs. However, when the camera turns away and returns, frozen models often forget the scene or snap abruptly between incompatible views. Frame-level diagnosis traces this failure to two coupled causes. Across 5B-14B models, symmetric return turns overshoot by 1.39x to 4.9x, while stale recent keys and high-frequency temporal phase decay crowd out older frames inside attention. Existing pose-indexed memory systems assume accurate camera execution, so forcing recall over camera drift leaks weight into self-attention and triggers single-frame pop-ins at causal-VAE chunk boundaries. We present LoopSync, a training-free, zero-extra-model method that calibrates return motion online from clean VAE latents, rotates high-frequency temporal phase, transfers stale weight without disturbing self-attention, blends newly uncovered edges, and executes via 3-block FlashAttention (Turbo-LSE, saving 9.42 GiB VRAM at 14B). On our primary testbeds, LoopSync raises 5B LOCI WBench-Long revisit success from 49.4% to 58.5% with zero pair-pass losses (47/50 wins on MIND-50). On 14B WorldKV (n=12), it cuts closure drift 5.4x while improving chunk-entry smoothness below unmodified inference (10/12 passing strict continuity checks). Cross-model migrations to Matrix-Game, Orbia, and SANA-WM confirm this two-loop boundary (open-loop injection hurts drifted 5B Matrix-Game-3.0) and isolate mid-return stalls, unmasked seam jumps, and 3D-parallax hard-cuts under active repair.

---


### 627. [Synthetic-to-real machine learning enables retrieval of forest leaf area index from UAV LiDAR](https://arxiv.org/abs/2612.35271)

**<font color=#1a73e8>作者：</font>** Tom Jaksztat, Maximilian Sperlich, Matthias Gassilloud 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Leaf area index (LAI) is a key input for modeling radiative transfer through forest canopies and ecosystem processes such as photosynthesis and transpiration. However, LAI and its vertical profile cannot be measured directly in the field at stand scale. With advances in procedural growth modeling, synthetic mesh models of trees are becoming more realistic and provide the opportunity to quantify the geometry of tree organs programmatically, including the leaf area. Ray-tracing-based LiDAR simulators enable the use of such mesh models to acquire realistic, synthetic LiDAR data with known reference LAI. Here we combine mesh models obtained from The Grove with drone-like LiDAR simulations obtained with the laser scanning simulator HELIOS++ to generate paired LAI labels and point clouds. We use these synthetic data to train machine learning models for direct LAI retrieval and compare them to a parametric gap-fraction baseline for discrete-return UAV LiDAR. This comparison is based on real DJI Zenmuse L2 LiDAR data against a long-term digital hemispherical photo reference in a mixed temperate forest. Without calibration to field LAI, the best-performing machine learning model trained on synthetic data only outperforms the gap-fraction baseline ($R^2_{1:1}=0.77$ vs. $0.59$; $\mathrm{RMSE}_{1:1}=1.20$ vs. $1.60$ LAI units). Calibration to local measurements increases the model performances, and the best trained model still outperforms the calibrated gap-fraction baseline ($R^2_\text{fit}=0.85$ vs. $0.65$; $\mathrm{RMSE}_\text{fit}=0.97$ vs. $1.48$ LAI units). Our results indicate that synthetic data open up promising avenues for training transferable models for robust retrieval of LAI from LiDAR across biomes and sensing systems.

---


### 628. [RoaDSaVe: A Robust Lane Detection Method Based on Validity Borrowing From Reliable Lines](https://arxiv.org/abs/2612.35290)

**<font color=#1a73e8>作者：</font>** Hossein Maghsoumi, Nasser Masoumi, Babak Nadjar Araabi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Lane detection is a critical but challenging task in autonomous driving, especially in complex scenes. In most of the complicated scenes, only a part of the scene is challenged, and the whole road surface is not involved. We believe that perception of the scene's structure and using information of reliable areas to detect lanes in challenging areas is the key to robust lane detection. This paper proposes a novel lane detection method that can provide a reliable system even in complex situations and meet real-time requirements, called RoaDSaVe. The RoaDSaVe method consists of three major modules: scene awareness, physical inference, and validity effectiveness. The scene awareness module takes advantage of an effective combination of shallow and deep features in a neural network, resulting in a more accurate acquisition of spatial and semantic feature maps. Following that, an optimization method is used to obtain the physical parameters of the lane lines based on road and lane semantic labels. The physical inference module creates an adjusted histogram and considers locations with high scores and reliability to be valid lines. In the validity effectiveness module, the potential points are stimulated by the valid lines. If a potential line did not achieve sufficient validity in the previous module, it can still be considered valid if it meets the required score. The experiments on several public datasets show that the RoaDSaVe lane detection method has significant ability in scenes with local challenges and achieves excellent performance compared to the state-of-the-art methods.

---


### 629. [Learning Self-Supervised Multimodal Health Time Series Representations by Selecting from a Library of Shared Dynamical Systems](https://arxiv.org/abs/2612.35302)

**<font color=#1a73e8>作者：</font>** Yenho Chen, Maxwell A. Xu, Christopher Rozell  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multimodal time-series contrastive learning is a promising approach for learning features that track health states across subjects from unlabeled continuous wearable recordings. Many clinical states of interest are defined by their temporal patterns that recur across subjects, or \emph{shared dynamics}. However, existing methods are trained with an unstructured view-matching task that can be solved without modeling these dynamics. As a result, these methods may fail to distinguish closely related states that differ in how they evolve and rely on subject-specific features that transfer poorly. To address this gap, we introduce pretraining with SALSA (Selecting from A Library of Systems Across subjects), a structured contrastive learning task that explicitly models dynamical features shared across subjects. We show that SALSA pretraining improves class separability and label efficiency over existing methods, and that encouraging shared dynamics improves transfer to unseen subjects. SALSA embeddings also transfer to clinical seizure detection, detecting 95\% of tonic-clonic seizures with 12$\times$ fewer false alarms than comparably sensitive baselines in a simulated online evaluation.

---


### 630. [Do World Models Simulate Time Internally?](https://arxiv.org/abs/2612.35304)

**<font color=#1a73e8>作者：</font>** Mark Obozov  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A world model can predict the outcome of an entire plan in one call. Does it simulate the plan step by step? In transformers trained to predict the final orientation of a rotating object, we find evidence for temporal order but can rule out a simple form of simulation. If each layer passed on just the orientation at a particular step, two routes through that orientation at that step would be interchangeable. We test this by copying the activation at that layer from one run into another. Early layers best predict the effects of early changes of plan, and later layers work better for later changes. Yet two routes that agree at the start, at the best matching step and at the end can still give different predictions after the exchange. Even choosing the step separately for each plan and layer leaves about a third of the sensitivity to changes of route unexplained when the destination is fixed.

---


### 631. [Classifying Dark Ships in Sentinel-1 Imagery: How Much Does the Image Add Beyond Length, and Does It Hold in New Waters?](https://arxiv.org/abs/2612.35309)

**<font color=#1a73e8>作者：</font>** Mousa Shaya  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Ships that switch off their AIS transponder ("dark" ships) can only be typed from the image. We ask how much a Sentinel-1 image adds to the one cue that can be measured from it with no AIS at all: ship length. We use 197,701 AIS-matched chips of 16,098 vessels from ten US regions in 2024-2025, plus 2,995 vessels in Danish waters, and test Cargo vs. Tanker. We split by vessel and hold out whole regions. Four results stand out. First, at 10 m pixel spacing most berthed ships cannot be found in the image (22% are found within 50 m of land, 86% beyond 300 m), so we evaluate open water only. Second, exact AIS length is a strong baseline partly because ships are built in series: 98.8% of vessels share their exact length with another vessel, so a length model works partly as a design lookup. Third, when length is known only to about 10 m, as it would be for a dark ship, adding a CNN raises AUC from 81.3 to 92.4 within the training regions and from 76.5 to 85.0 on an untouched New York test. Fourth, this gain is fragile. In the untouched Chesapeake region, where most cargo ships were large vessels at anchor (likely bulk carriers), the image model fell to 65.8 AUC and adding it made the length model worse (-6.3). A post-hoc check suggests the model had learned that stopped ships are usually tankers, which holds in the training regions (54% of stopped ships) but not in the test regions (14%). On higher-resolution Umbra and Capella images the image matches length within one sensor and falls below it across sensors. We recommend held-out regions, per-region reporting and length baselines for any ship-typing claim. Code and data are public.

---


### 632. [Instance Reweighting for Adversarial Training Helps Only Against the Training Attack](https://arxiv.org/abs/2612.35310)

**<font color=#1a73e8>作者：</font>** Giovanni Scodeller, Dario Lazzaro, Emanuele Ledda 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Adversarial training is one of the most effective defenses against adversarial examples, but it is computationally expensive due to the repeated generation of adversarial samples. In practice, efficient yet suboptimal attacks (i.e., PGD) are used during training, motivating approaches that aim to improve AT without increasing its cost. Among these, instance reweighting has gained significant attention. Through a series of experiments across multiple architectures, datasets, and reweighting strategies, we show that: (i) existing instance reweighting methods are often compared under unfair or statistically unsound evaluation protocols, and (ii) their apparent robustness gains typically hold only against the specific attack used during training, failing to generalize to stronger evaluations (i.e., APGD and AutoAttack). These findings indicate that instance reweighting may provide a misleading sense of robustness.

---


### 633. [Automatic Calibration for mm-Wave MIMO-SAR Imaging via Inverse Simulation](https://arxiv.org/abs/2612.35312)

**<font color=#1a73e8>作者：</font>** Mohamed Saleh, Matthias Kahl, Muhammad Sabir Sultan Nawaz 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Millimeter-wave multiple-input multiple-output synthetic aperture radar (MIMO-SAR) systems enable high-resolution non-invasive imaging but require precise system calibration to mitigate hardware-induced phase offsets. Conventional calibration techniques typically rely on a measurement of an idealized scatterer such as a metallic plate as calibration target. The analytical compensation factors applied during calibration require precise prior knowledge of the target's distance, tilt, and scattering behavior, as well as of the transmitters' and receivers' phase centers. These requirements limit reconstruction quality in practice, as such prior knowledge always has limited accuracy. We present an inverse simulation calibration framework that jointly estimates the pose of a calibration target, the system phase offsets, and the phase centers, using a differentiable forward simulation of the target in place of the analytical model. We show that this joint problem is ill-posed unless the system phase is restricted to the form supported by the hardware: the phase contributions of the transmitter and receiver channels add separately. This restriction also allows correcting errors in the assumed pose of the calibration target and in the antenna phase centers, provided that such errors change the round-trip path length in a way that cannot be separated into independent transmitter- and receiver-dependent terms. This condition can be evaluated from the array geometry before any measurement is taken. Experimental validation with a $10\times31$ MIMO-SAR system operating at 235--270~GHz shows that the plate-based auto-calibration improves the focused signal on an extended metallic object by 3.4 dB over a conventional calibration.

---


### 634. [Anticipating Domain Shifts via Geometry-Guided Functional Probing](https://arxiv.org/abs/2612.35338)

**<font color=#1a73e8>作者：</font>** Meng Cao, Jiexi Liu, Songcan Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Domain generalization (DG) aims to learn a model from multiple source domains that remains reliable on unseen target domains. Recent studies have sought flat minima in the loss landscape to enhance robustness to diverse input variations, thereby mitigating domain shift in classification tasks. However, many existing methods rely on generic parameter-space perturbations that are not explicitly guided by the geometry of class decision boundaries and often incur additional computational costs when searching for perturbations. This motivates us to leverage the learned geometry of the classifier's decision boundary to randomly construct diverse predictive variations in anticipation of unseen domain shifts. To this end, we propose Anticipating Shifts via Functional Probing (ASFP), a framework that promotes local flatness along the explored functional directions by jointly optimizing a family of perturbed predictive functions. Specifically, ASFP constructs perturbation directions that evolve with the classifier by randomly combining pairwise differences between its class-weight vectors, enabling structured functional exploration without costly perturbation search. Theoretically, with the SmoothMax objective, we characterize the induced curvature and sensitivity regularization and establish a local bound on loss increases that depends on how well the functional probes cover shift-induced predictive variations. Empirically, we demonstrate through extensive experiments on five benchmarks that ASFP consistently outperforms strong baselines while maintaining low training overhead.

---


### 635. [From AI/machine learning to governed action: a datadriven microservice-based architecture for cognitive agentic digital twins](https://arxiv.org/abs/2612.35342)

**<font color=#1a73e8>作者：</font>** Eric Guiffo Kaigom  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Digital twins (DTs) are increasingly extended with Artificial Intelligence/Machine Learning (AI/ML). A core objective being pursued using these smart DTs is to enable prediction, adaptation, and decision making in societal, industrial, and environmental applications. However, intelligence is still commonly implemented as an added model function instead of an architectural property. As a consequence, the transition from smart capabilities, such as learning and reasoning, to governable action remains insufficiently explored. This paper introduces the Cognitive Agentic Digital Twin (caDT) as an actionable and governed extension of smart DTs. AI/ML capabilities are translated into a six-layer architecture, reusable structures for DT design, and runtime engines based on microservices. Within the proposed architectural framework, in which design patterns are leveraged to organize and deploy AI/ML capabilities in a governed manner, operational grounding, contextual interpretation, and decision composition are kept distinct but connected. Explicit evidence and decision flows are enabled to this end. Action release is qualified through compliance factors: evidence validity, confidence, operational feasibility, and execution permission. The integrated workflow is demonstrated through an application-driven robotic inspection. An assurance-driven ablation across 25 evaluations of candidate actions is conducted. A reduction in the rate of releases of inadmissible actions from 100% to 22.22% is observed. Actionability is reframed by the caDT as a capacity for governed autonomy. An architectural basis is provided for enabling collective intelligence across socio-technical ecosystems.

---


### 636. [ADP: Activation-Driven Neuron Pruning](https://arxiv.org/abs/2612.35343)

**<font color=#1a73e8>作者：</font>** Dario Lazzaro, Antonio Emanuele Cinà, Maura Pintor 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Pruning enables the deployment of deep neural networks on resource-constrained hardware by substantially reducing model size and inference latency. Among existing approaches, sparsity-based pruning shows promise for removing neurons that contribute minimally, but insufficient control can lead to significant performance degradation. To address this limitation, we introduce ADP, an \texttt{A}ctivation-\texttt{D}riven Neuron \texttt{P}runing approach that controls hidden-layer activation patterns to enable reliable neuron removal while maintaining stable performance. ADP operates directly on neuron activations rather than on weight statistics, shaping inactivity patterns through activation-aware fine-tuning. Building on ideas from energy-aware training and activation-manipulation techniques, ADP leverages a differentiable regularization mechanism that can both suppress unnecessary activations and re-stimulate remaining neurons. As a result, ADP induces structured sparsity that can be effectively exploited for pruning, while preserving the expressive capacity of the pruned network. Empirical evaluations on ResNet18 and VGG16 across three datasets show that ADP achieves competitive pruning performance with strong accuracy-compression trade-offs, often matching or surpassing baseline methods in FLOPs reduction or accuracy retention.

---


### 637. [PA-Net: Aligning Periocular Probes to Full-Face Galleries under Severe Occlusion](https://arxiv.org/abs/2612.35353)

**<font color=#1a73e8>作者：</font>** Yoav Sabag, Oren Dinai  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern face recognition systems are optimized to perform strongly on full-face benchmarks but degrade under severe intentional occlusion, where only the periocular region remains visible. Existing masked-face recognition methods mainly address moderate occlusions, such as surgical masks, and often retain substantial facial context. This paper studies a stricter partial-to-full recognition setting in which zero-padded eye-region probes are matched against a gallery of full-face images. We introduce the Periocular Alignment Network (PA-Net), a cross-architecture teacher-student framework that aligns partial-face embeddings with a full-face identity space. A frozen iResNet full-face teacher defines the target embedding distribution, while a Swin-Transformer student encodes zero-padded periocular inputs across progressively reduced ROI ratios. The student is trained using a symmetric cross-domain InfoNCE objective, to match corresponding partial/full-face pairs while separating in-batch non-matching identities. Experiments on large-scale face-recognition data and standard benchmarks demonstrate that PA-Net achieves robust partial-to-full recognition under severe occlusion, reaching 99.6% verification accuracy on LFW using a zero-padded periocular ROI ratio of 0.15. Additional ROI-sweep, demographic, architecture-ablation, alignment-loss, and open-set analyses further support the effectiveness and robustness of the proposed cross-domain alignment framework.

---


### 638. [OmniSpeak: Holistic Speaker Grounding of Who, Where, and When in the Wild](https://arxiv.org/abs/2612.35372)

**<font color=#1a73e8>作者：</font>** Zhongrui Gui, Junyu Xie, Tengda Han 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Active speaker detection (ASD) determines speaking activity from pre-extracted face tracks, while active speaker localization (ASL) additionally locates speakers through a cascaded detection, tracking, and classification pipeline. We present OmniSpeak, a unified framework that jointly localizes visible speakers and predicts their speaking activity directly from full-frame video. Building on the observation that audio-visual synchronization provides spatial cues for speaker localization, we pretrain dense synchronization across image regions. A query-based decoder then enables end-to-end speaker localization and speaking activity prediction. We further introduce MovieTalk, a 21.9-hour feature-film benchmark with frame-level annotations of on-screen speakers and off-screen speech. OmniSpeak outperforms multi-stage pipelines on all six localization benchmarks. A single model trained across datasets also matches or outperforms dataset-specific specialists on six of seven ASD benchmarks. Finally, a simple diarization pipeline built on OmniSpeak achieves the lowest or tied-lowest error on four of five audio-visual diarization benchmarks.

---


### 639. [The Dimension-Free Query Complexity of Exact Gaussian Tilting](https://arxiv.org/abs/2612.35381)

**<font color=#1a73e8>作者：</font>** Roi Vence-Nogueira  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> How much more expensive is exact sampling than sampling with total variation error $0.99$? Can we sample from Gaussian tilted measures at the same cost no matter the dimension?
We prove that drawing an exact sample from the measure proportional to $e^f D\gamma_d$, given only scalar evaluations of $f$, has optimal dimension-free expected query complexity $\Theta(L e^{L^2/8})$ as $L\to\infty$, requiring only that $f$ be $L$-Lipschitz. The same order holds for every fixed total variation error below one. Thus, exact and approximate sampling cost the same up to constant factors, even for arbitrary adaptive algorithms.
At $L=1$, we give an exact sampler using fewer than $164$ evaluations in expectation, in every dimension, without convexity or differentiability. This gives an exact restricted Gaussian oracle whose step size is independent of both dimension and target accuracy. We also establish the optimal deterministic query budget $\Theta(\log(1/\varepsilon))$ at this scale, with a matching lower bound even for smooth, strongly log-concave targets.

---


### 640. [AI readers of medical images share more misses with each other than with human readers](https://arxiv.org/abs/2612.35396)

**<font color=#1a73e8>作者：</font>** Soroosh Tayebi Arasteh, Sven Nebelung, Daniel Truhn  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Two clinicians can independently interpret the same medical image to reduce the risk of missing an abnormality. Screening trials now test artificial intelligence (AI) as one reader. Replacing both clinicians requires knowing whether two AI systems miss the same abnormalities. However, to our knowledge, no medical imaging study has compared shared misses between AI pairs and human-AI pairs. In this study, we used more than 280,000 images from 8 modalities and 34 datasets. We compared 45 AI readers with the existing expert annotations of 7 of these datasets, in chest radiography, head computed tomography, and prostate pathology. We measured shared misses and the proportion of a reader's misses detected by its partner. At matched false positive rates, radiologist-level AI readers caught nearly as many of an annotator's misses as another annotator (median difference at least -0.046 in every dataset). After an AI reader, however, an annotator caught more misses than another AI reader from a different developer or model family in 6 of the 7 datasets (significantly in 3). Two AI readers from different developers or model families shared more misses beyond chance than an AI reader and an annotator in all 7 datasets (significantly in 6). Among 79 controlled chest radiograph models, pairs trained on images from one source shared more misses beyond chance. So one AI system could replace a human reader more readily than a second AI system could replace the other. Researchers could use shared misses to select complementary human and AI readers for clinical evaluation.

---


### 641. [When the Population Prior Is the Ceiling: On the Recoverability of Individual Affective Differences in EEG-fNIRS Continuous Emotion Regression under Small-Cohort Data](https://arxiv.org/abs/2612.35404)

**<font color=#1a73e8>作者：</font>** Jiaxi Yuan, Mingyu Li, Wenjin Qin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study continuous valence-arousal regression from synchronized EEG and fNIRS, under an evaluation protocol that pairs a fixed set of stimulus videos with new subjects. This shared-stimulus setting makes a population stimulus prior - the per-video, per-second average reaction of the training cohort - an admissible and, we find, near-optimal predictor. We adopt a simple decomposition of the per-second label into a stimulus-shared component, a subject-specific component, and within-subject noise, and validate it empirically: a variance decomposition attributes 71%/46% of valence/arousal label variance to the shared stimulus (inter-subject correlation 0.84/0.67), while the systematic individual part is only 7-9%. We then ask whether the neural signal can recover that individual part. Framed as a ladder of increasingly expressive hypotheses - per-second residual, per-subject offset, per-subject affine calibration, and a deep multimodal graph-temporal model - none recovers it under leave-one-subject-out (LOSO) evaluation, and for arousal neural prediction is anti-predictive; against an oracle upper bound the recovered fraction is essentially zero. A learning curve over cohort size (N = 8 to 23) shows the failure does not diminish as subjects are added. Under this protocol and cohort size we observe evidence consistent with an apparent information limit - the calibration does not appear in the cross-subject-generalizable features we extract - rather than a mere shortage of data or model capacity, and we discuss the implications for evaluation and model design.

---


### 642. [linkageaudit: Sampling-based audits of linked data for statistical analysis in R](https://arxiv.org/abs/2612.35426)

**<font color=#1a73e8>作者：</font>** Murat Sariyar  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Linkage rules can match most records accurately and still reverse a statistical conclusion if the records they miss are systematically different. The R package linkageaudit draws a probability sample from the source roster, including records without proposed links. Independent verification yields an interval for the statistic of the fully verified cohort. The same interval shows which linked estimates agree with it within a stated margin. In 1,613 British procurement awards, a strict rule had 99% precision among proposed links, yet the linked group difference was -0.354 percentage points compared with +0.915 after verification. At 1,400 targeted checks, 94 of 100 replays established a positive difference with complete reviews. When an average of 47 outcomes per draw were withheld, 68 replays still supported accuracy within five points for the inclusive rule and all left the direction open. Reusing outcomes for two analyses saved a median of 185 distinct checks compared with separate samples of 1,400 per analysis. A congressional forecast study and simulations show when review can support a provisional decision or establish that it should change.

---


### 643. [You Only Dream Once: Checking Where Imagination Errors Differ in World-Model Planning](https://arxiv.org/abs/2612.35444)

**<font color=#1a73e8>作者：</font>** Bo Yan, Qi Zhang, Ziwen Kan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Planning with a learned world model has become a common way for robots to act: the planner imagines the outcomes of many candidate plans and executes the one with the best imagined score, called the leader. However, imagination is imperfect, and near contact a small imagination error can make the leader fail when executed. A slower but more accurate checker, such as a simulator, a digital twin or a larger world model, can expose such failures, yet its cost allows only a few checks per decision. The planner must therefore decide which candidates to check before knowing which of them can improve on the leader. Existing allocation rules check the candidates that the world model ranks highest, re-imagine them, or rerank them using the world model's own outputs. All of these share the world model's error, and a check can change the decision only where the checked candidate errs differently from the leader. To address this gap, we introduce YODO (You Only Dream Once), a training-free check-allocation algorithm that imagines every candidate once, checks the leader, and gives the remaining checks to candidates from other sources, such as scripts, policies or other planners, whose proposals are produced without the world model's ranking. When these sources compete for checks, YODO orders them by how weakly their errors correlate with the leader's on a few development episodes. Even a script that holds the arm still, which never succeeds on its own, becomes useful: at the steps where holding still beats the leader, the planner executes it instead. Across ten settings and five world models, YODO outperforms random checking, published check-allocation rules and a learned reranker at equal checks, raising average success by 22.7 points over planning without checks. On recorded real-world navigation, its routes also stay closer to the driven routes than those of the official planner.

---


### 644. [$χ_0$: Empirical Laws Guide Atomistic Modeling at Scale](https://arxiv.org/abs/2612.35451)

**<font color=#1a73e8>作者：</font>** Eric Qu, Tobias Kreiman, Kelvin Lee 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Computational modeling underpins advances across physics, chemistry, and materials science, and growing quantum mechanical datasets and compute create an opportunity for more general atomistic models. We show that empirical laws can systematically guide this scaling of resources, informing chemistry-dependent data sampling, compute-optimal model sizes, and hyperparameters, while also predicting how learned physical properties improve with scale. To study these scaling laws and efficiently leverage modern hardware, we develop $\chi_0$, a graph-free model that learns atomic locality from data. With a single set of weights, $\chi_0$ achieves state-of-the-art performance on both experimental and computational evaluations covering molecules, catalysts, and materials. We show that $\chi_0$ deploys practically at scale: distillation produces faster models while retaining accuracy, and less than an hour of fine-tuning adapts the model to higher levels of theory, enabling modeling across electrolytes, catalyst surfaces, and billion-atom systems. As data and compute expand, pairing general architectures with empirical scaling laws offers a principled path to exploring new chemistries and objectives without costly redesign for each task. We hope $\chi_0$ provides a framework for harnessing these growing resources and look forward to working with the community to push the frontier of data-driven chemistry. We open-source our models at this https URL .

---


### 645. [Martel: A Persistent 3D World Generator](https://arxiv.org/abs/2612.35454)

**<font color=#1a73e8>作者：</font>** Martel Team, Zixuan Huang, Shreya Sharma 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In 3D world generation, a conditioning image can be consistent with many possible 3D worlds. Generating a persistent world requires committing to just one of them, so that unseen views are correctly resolved. We introduce Martel, a generative model that turns a single image into an explicit, persistent 3D world. Starting from Atlas, an autoregressive diffusion model trained to generate posed images, we extend the same generative framework to directly model 3D geometry and appearance. A central challenge in scaling native 3D generation is the scarcity of 3D training data. We address this limitation by bringing both 3D assets and RGB-D captures into a common volumetric representation, granting us access to a larger training set than with explicit 3D assets alone. Martel generates worlds hierarchically by first laying out their large-scale structure and then filling in fine-scale detail. From a single image, we demonstrate the generation of scenes spanning 80 m blocks, represented as 3D Gaussians or meshes with physically based rendering (PBR) materials. We also demonstrate layout block tiling allowing us to extend our generations indefinitely. We further demonstrate how these worlds can be controlled, edited, and extended through top-down maps and 3D outpainting.

---


### 646. [Core Literacies in the AI Age: A Curriculum Framework for Ages 6-13](https://arxiv.org/abs/2612.35455)

**<font color=#1a73e8>作者：</font>** Jinsong Chen, Yifan Deng, Xingyu Chen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A learning goal states what pupils should know and be able to do, on the assumption that the work is the pupil's own. Generative artificial intelligence (AI) weakens this assumption, because a summary, explanation, calculation, or draft can now be supplied for almost any school task. This article argues that a learning goal should therefore state the intellectual work that pupils must undertake themselves, the knowledge and evidence on which that work depends, and the support available to them. Developing the capacity for justified judgment is a central aim across the curriculum, grounded in understanding and exercised in reasoning and in constructing and refining a response. A conceptual curriculum framework for ages 6-13 is proposed, informed by a purposive synthesis of developmental and classroom studies. It comprises five core literacies (i.e., language and communication, quantitative and data reasoning, scientific inquiry and explanation, information and technology use, and social, ethical, and civic judgment), three cognitive processes, and four age bands. A literacy is defined by a recurring question and its own standard of evidence, which places the framework between generic competences and disciplinary knowledge. Support is distinguished by whether it gives access to a task, supplies an input or cue, or supplies the intellectual work itself, and 92 learning goals are proposed. The studies give direct age-specific evidence mainly for information use and quantitative reasoning, whereas the timing of independent mastery, the separability of the literacies, and transfer across settings remain open.

---


### 647. [Winter Solstice: A Compact Constant-Sum Winternitz One-Time Signature for Quantum-Secure Blockchains](https://arxiv.org/abs/2612.35465)

**<font color=#1a73e8>作者：</font>** Markus Jakobsson, Chanathip Namprempre, Keir Finlow-Bates  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We describe Winter Solstice, a quantum-secure signature scheme in the Winternitz One-Time Signature (WOTS) family, whose length and verification costs, when optimized based on the security needs associated with blockchain token transfers, approach those of ECDSA. Winter Solstice is based on a collection of technical constructions that provide enough security. For example, while it is imperative to base hash-based signature schemes on well-analyzed hash primitives (such as SHA-256), the security offered by such primitives vastly exceeds the security needs for the application considered: to authenticate and authorize a token transfer. Using a structure in which hash outputs are truncated to a length corresponding to a security parameter, and where public keys are only disclosed at the time of a transfer, we obtain a signature that meets the security needs to protect against forgery for a duration that conservatively exceeds the time between a signature being submitted to the mempool of a blockchain until the slowest plausible network having logged it. Furthermore, if each key pair is only used for one transaction, a practice advocated in the original Bitcoin white paper, additional benefits are obtained: One-time signature schemes result in a simplified structure, which in turn translates to reduced complexity and associated enhanced security. We provide a configuration with 198-byte signatures that would take more than 1.42 years to break by an adversary with a computational power around 1 ZettaHashes per second, an estimate exceeding the current collective hash rate; and a 227-byte version that would take 335 years for an adversary with the same computational power. The name of our scheme pays tribute to Winternitz, on whose initial structures the scheme is based, while also indicating the hope the authors have that it may signal the end of dark days for Bitcoin.

---


### 648. [LoupeAD: Training-Free Matched-Window Retrieval for Few-Shot Industrial Anomaly Detection](https://arxiv.org/abs/2612.35470)

**<font color=#1a73e8>作者：</font>** Kaige Liang, Zhongqi Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Few-shot industrial inspection must localize defects from a handful of normal images, yet frozen-feature detectors such as AnomalyDINO resize the whole image to a fixed input, so a pinhole or broken trace can occupy less than one patch. Upscaling the whole image restores resolution but still encodes each patch in the context of the entire object. We find that local framing matters: nearest-neighbor retrieval separates defects best when query and normal patches are encoded from the same local windows. LoupeAD encodes four overlapping corner windows of each query and reference with a frozen DINOv3-B/16, retrieves cosine nearest neighbors from a shared bank, and refines the stitched map with RGB-guided filtering; one additional crop refines the image score. At comparable encoder FLOPs, the windows raise four-shot pixel average precision (AP) over $896^2$ whole-image retrieval from 59.77% to 62.55% on VisA and cover more defects under 200 pixels on both VisA and MVTec AD. Averaged over 1-8 shots and without training, LoupeAD reaches 61.02% pixel AP and 95.95% image AUROC on VisA-12 and 71.04% and 97.65% on MVTec AD-15. Code, splits, and demo are available at this https URL.

---


### 649. [A general class of adaptive algorithms for approachability, regret and optimization](https://arxiv.org/abs/2612.35471)

**<font color=#1a73e8>作者：</font>** Joon Kwon  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Blackwell's approachability is a general online learning framework that contains regret minimization and many variants as special cases. The basic algorithm in this context is Blackwell's algorithm. Despite its simplicity, it demonstrates remarkable adaptivity to unknown problem characteristics in a parameter-free fashion, and excellent empirical performance. We develop a wide and unifying class of approachability algorithms that share a similar parameter-free and \emph{Blackwell-like adaptive character}, offering a novel theoretical insight into the favorable characteristics of Blackwell's algorithm and its known variants. We then introduce several key innovations to apply Blackwell's algorithm to unconstrained regret minimization. The resulting regret minimizers compete with state-of-the-art bounds and also inherit the stronger \emph{Blackwell-like adaptive character}. In turn, these algorithms are applied to convex optimization, achieving optimal dependence on the distance to the solution, on Lipschitz regularity and on Hölder-smoothness, without prior knowledge. Similarly, application to fixed point problems yields iterations that optimally adapt to the distance to the set of fixed points and to regularity properties analogous to Hölder-smoothness. Beyond those properties, the resulting algorithms bring to convex optimization and fixed point problems the \emph{Blackwell-like adaptive character}, which we argue is stronger, illustrating the potential of using Blackwell's approachability for defining general iterative methods.

---


### 650. [scikit-bayes: Generative and Hybrid Semi-Naive Bayesian Classifiers in Python](https://arxiv.org/abs/2612.35475)

**<font color=#1a73e8>作者：</font>** Pablo Torrijos, Óscar Alcarria, José A. Gámez 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> scikit-bayes provides a range of semi-naive Bayesian network classifiers in Python that conform to the scikit-learn API. They rely on reducing the estimation of all conditionals given attribute parents to Naive Bayes on suitably relabelled data, so that continuous attributes can keep Gaussian conditionals whatever the order. On this basis, scikit-bayes implements the Averaged n-Dependence Estimators (AnDE) of all orders, the Averaged n-Join Estimators (AnJE) that replace their arithmetic mean with a geometric one, the Tree-Augmented Naive Bayes (TAN) and the k-Dependence Bayesian classifier (KDB), each with hybrid versions whose discriminative weights are estimated at up to four levels of specificity. Also included are a Naive Bayes for attributes of mixed types and the discretisation algorithm of Fayyad and Irani. scikit-bayes complies with the scikit-learn test suite for all estimators, is distributed under a BSD-3 licence and is tested on Linux, macOS and Windows. For Naive Bayes, TAN and the AnDE family, the predicted class over 104 datasets agrees with ten other implementations (Java, R, C++ and Python) for over 97% of test instances in the median dataset. As a median, it trains 4 to 51 times faster than seven of these implementations and more than 100 times faster than bayesclass, pyAgrum and pgmpy, and its peak memory stays below 300 MB in 85% of the runs.

---


> [!TIP]
> 当前位于：**601-650**（第 13/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | **601-650** | [651-655](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
