# 📦 其他研究 | 2026年12月09日

> 本类共 **679** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**651-679**（第 14/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | **651-679**

---

### 651. [Video Forensic Self-Descriptions: Leveraging Temporally Distributed Forensic Microstructures for Zero-Shot Detection of AI-Generated Videos](https://arxiv.org/abs/2612.11557)

**<font color=#1a73e8>作者：</font>** Aref Azizpour, Tai D. Nguyen, Matthew C. Stamm  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> AI-generated videos are becoming increasingly realistic, yet most detection methods focus on spatial artifacts within individual frames and require synthetic training data from known generators, causing them to fail on unseen generators. We identify two previously unexplored temporally distributed forensic microstructures that reveal whether a video was AI-generated. These traces arise from how a video's visual field and motion evolve over time, capturing subtle deviations that generators introduce when approximating real-world temporal dynamics. To expose them, we train two simple predictors on real videos only, modeling visual evolution (VE-FSD) and motion evolution (ME-FSD), and analyze their prediction residuals. We then fit 3D spatio-temporal autoregressive models to these residuals, producing compact descriptors called Video Forensic Self-Descriptions (VFSD). VFSDs of real videos naturally cluster together and separate from AI-generated ones, enabling both zero-shot detection without synthetic training data and source attribution. Experiments across multiple datasets and 35 generators demonstrate that VFSD achieves state-of-the-art performance on both tasks.

---


### 652. [Emergent-Signal Detection and Novel-Candidate Generation for Pharmacovigilance](https://arxiv.org/abs/2612.11576)

**<font color=#1a73e8>作者：</font>** Mehdi Sadeqi  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Machine learning (ML) signal detection for pharmacovigilance is typically evaluated using features computed from each drug-event pair's complete reporting history, including reports filed after the pair was confirmed on the drug's label. This standard practice introduces systematic noise: post-confirmation reports inflate count-based features while diluting disproportionality ratios, biasing comparisons between the two method families in opposite directions. We introduce pre-confirmation evaluation: all tabular features are computed exclusively from reports filed before each pair's label-effective year. A two-branch model (768-dim BGE text embeddings + 69 tabular features, late-fused by averaging), trained under this protocol on 0.94M FAERS pairs (2012-2025) with strict temporal validation, achieves ROC-AUC 0.931+/-0.005, matching or exceeding untruncated features (on 239,158 shared test pairs: 0.931 vs 0.926, Recall@10% 0.761 vs 0.716). The model detects emerging signals at 27-33x the recall of PRR, ASH, BCPNN, and NB-EBGM at matched workload on DailyMed-verified ground truth (44-49x on the broader proxy population). No combination of ML with any disproportionality statistic improves on ML alone across 36 strategy-method-seed comparisons. Retraining without disproportionality features leaves accuracy unchanged, ruling out feature overlap. The model also flags novel signal candidates among unconfirmed pairs (41.2% confirmed among flagged vs 1.5% unflagged), with independent validation left to future work.

---


### 653. [Inference-Time Self-Aligned Drift for Few-Step Flow Matching](https://arxiv.org/abs/2612.11580)

**<font color=#1a73e8>作者：</font>** Shigui Li, Jian Xu, Wei Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Flow Matching (FM) provides an efficient formulation for continuous-time generative modeling through deterministic transport. However, coarse ordinary differential equation (ODE) inference can suppress variation in the generated distribution when sampling is reduced to only a few steps. Stochastic differential equation (SDE) sampling offers a source of random fluctuations, but simply adding isotropic noise to a coarse update cannot generally restore the lost covariance. To improve few-step generation, we propose Self-Aligned Drift (SADrift), an inference-time framework that combines a velocity-history drift correction with local stochastic refinement. Specifically, SADrift forms the drift from the difference between the current velocity and a moving average of past predictions, and integrates it with Gaussian fluctuations through an exact local Ornstein--Uhlenbeck transition whose noise scale is calibrated from the model's response to previous sampling perturbations. For linear FM, we quantify the covariance omitted by a population Euler step and relate it to velocity changes along the flow. By accounting for stochastic history and calibration bias, we derive conditions for reducing the leading local covariance error. The refinement requires no retraining, external guidance models, or additional neural function evaluations (NFE). On ImageNet-256 with pretrained SiT-XL/2, SADrift reduces Euler FID from 8.35 to 3.82 at 10 NFE and achieves FID 2.00 with Heun2 at 20 steps. It also improves VBench temporal consistency scores on few-step video generation with a distilled Wan2.1 pipeline.

---


### 654. [Mobile 3-D Facial Phenotyping for Severe Obstructive Sleep Apnea: Prediction Model Development and Repeatability Assessment](https://arxiv.org/abs/2612.11585)

**<font color=#1a73e8>作者：</font>** Cheney Tsai, Ethan Ma, Yung-Chang Ma 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Mobile depth cameras provide a practical approach to craniofacial phenotyping for obstructive sleep apnea (OSA) screening research. We developed an integrated facial and clinical prediction system for severe OSA (apnea-hypopnea index [AHI] >30 events/h) and evaluated its deployed multiview inputs in a separate repeat-scan audit. The retrospective development matrix included 255 patients with linked polysomnography. Complete-system AUROC averaged 0.811 across 15 patient-level random splits and reached 0.778 in a PSG/report-date-forward development comparison. In a matched sensitivity analysis, discrimination was comparable to a retrained clinical stack across random splits (0.824 versus 0.829), with a higher AUROC in the later-period assessment (0.787 versus 0.745; exploratory paired 95% interval for the difference, -0.042 to +0.129). The later group informed development, and incremental discrimination remains exploratory. In the repeat-scan audit of 10 people and 153 scans, all 12 audit-matched deployed multiview inputs passed exploratory point-estimate screens, and one passed both confidence-limit gates. These results support the technical feasibility of integrating mobile 3-D facial measurements with clinical predictors for severe-OSA discrimination and provide a quantitative foundation for independent evaluation of incremental value and repeat-acquisition performance.

---


### 655. [EgoIDK: Benchmarking Abstention under Missing Visual Evidence in Egocentric Videos](https://arxiv.org/abs/2612.11598)

**<font color=#1a73e8>作者：</font>** Davide Berasi, Luca Zanella, Yongqin Xian 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video question answering typically assumes that every question can be answered. However, egocentric videos often violate this assumption: wearable cameras leave relevant details out of frame, occluded, or blurred, so a reliable assistant must abstain rather than guess. Yet existing benchmarks ignore such naturally unanswerable cases, and instead construct unanswerability through false premises or synthetic manipulations. We identify an overlooked source of naturally missing evidence in the #unsure tags that Ego4D narrators used to mark visual details they could not identify. Using this signal, we introduce EgoIDK, a benchmark of 490 videos with human-verified questions about real events, balanced between answerable and unanswerable cases, and annotated with reasons for unanswerability. Across 18 multimodal models, the best open model abstains on fewer than half of unanswerable questions, and even the strongest proprietary model answers nearly one in four. In contrast, models easily reject false premises, highlighting how existing benchmarks overestimate abstention. Neither model scale, reasoning, nor larger input budget closes the gap, leaving abstention under missing visual evidence an open challenge. The benchmark and code are public.

---


### 656. [Can Ocean Dynamics Unlock Near Real-Time Underwater Acoustic Communications?](https://arxiv.org/abs/2612.11612)

**<font color=#1a73e8>作者：</font>** Paulo E. Santos, Zachary Cooper-Baldock, Nabil Humphrey  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Underwater acoustic communication (UWAC) fails most often not in the modem but in the medium. Links are planned blind to the dynamic ocean structure that governs acoustic propagation. We argue that reliable communications in littoral waters demands a shift from reactive channel estimation to channel planning according to environmental predictions---inferring the channel from the physical state of the ocean before transmission. We present TIDE ACOMMs (Turbulence Inference with Data-driven Engine for Acoustic Communications), a machine learning framework in which a conditional generative architecture is used to map sparse, noisy observations to physically consistent three-dimensional fields of temperature, salinity, currents, and sound-speed structure in the surrounding waters. We claim that this information can be used to optimise UWAC. Preliminary internal benchmarks indicate that this method achieves high-resolution ($>128^3$) volumetric reconstruction at 35\,Hz inference within a $\sim$6\,GB memory footprint. This is fast and light enough for deployed, edge-based decision loops. Coupled to a decision layer that optimises modulation, coding, frequency, depth, timing, and routing under calibrated uncertainty, this transforms UWAC from a reactive vulnerability into an environmentally adaptive capability, with long-term implications for maritime autonomy, seabed infrastructure, and undersea defensive advantages.

---


### 657. [Exact Prefix Counts and Conditional Collision Costs for 39-Step SHA-256](https://arxiv.org/abs/2612.11613)

**<font color=#1a73e8>作者：</font>** Sebastian R. Wain  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We study two-block collisions for SHA-256 reduced to 39 steps from the standard initial value. Extending the joint message-word pinning method of Gong et al., we fix W_{16} and W_{17} via Dual-Q_0 inversion while allowing an inner state word (a_2) to vary alongside outer a_0 trials. Under the uniform chaining-value model, we derive the exact expected number of eligible prefixes for a fixed differential path with full root enumeration and characterize the distribution of their continuations. We also derive first-collision bounds for single-path variants.
We pack candidates from several related paths into shared cache lines. On a 10-core Apple M1 Max CPU using 48.01 GiB of precomputed table payload, our implementation processes 121.8 million prefix trials per second. We verified all 3,182 reported prefix hits through step 17. Combining this throughput with modeled root retention and tail probability gives a conditional estimate of 2^{87.68} scalar 39-step compression equivalents per expected collision on that platform. The estimate amortizes table construction and excludes the cost of checking rare continuations.

---


### 658. [When Knowledge Goes Stale: Evaluating and Repairing Externalized Knowledge in GUI Agents under Environment Drift](https://arxiv.org/abs/2612.11614)

**<font color=#1a73e8>作者：</font>** Jinmyeong An, Solee Im, Seonjeong Hwang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Memory-augmented web agents reuse knowledge from past trajectories, but changes to interfaces and workflows can make this knowledge stale and misleading. We introduce WebArena-Drift, a controlled diagnostic benchmark that changes UI elements and workflow transitions while preserving task feasibility. Accordingly, we investigate three questions: (1) whether interface and workflow drift renders pre-drift memories stale; (2) how drift affects the utility of these memories for GUI agents; and (3) whether targeted memory repair can mitigate any resulting loss in utility. To address the third question, we further propose MemoryRepair, which selectively updates memories implicated in failed executions by re-exploring their source tasks, with updates applied to subsequent tasks. Our experiments show that roughly one quarter of pre-drift memory entries are judged stale after drift, alongside a decline in the performance gains from using memory. Furthermore, MemoryRepair reduces the proportion of stale entries and yields greater post-drift task-success gains than the unrepaired memories. These findings motivate memory validation and maintenance alongside memory accumulation in changing web environments.

---


### 659. [Interpretable Multimodal Data Fusion via Optimal Transport Alignment and Feature Graph Embedding](https://arxiv.org/abs/2612.11624)

**<font color=#1a73e8>作者：</font>** Tiantian Yang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Integrating heterogeneous modalities can improve prediction by combining complementary information, but unequal feature dimensions and complex dependencies complicate the construction of informative and interpretable representations. We propose the Optimal Transport Feature Graph Network (OT-FGNet), an interpretable multimodal data fusion framework for prediction from heterogeneous modalities measured on matched subjects. The framework uses normalized feature-level optimal transport to align non-reference modalities to a common reference, constructs a joint directed weighted feature graph using XGBoost, and learns a graph-embedded feature representation, followed by a residual deep feedforward network for prediction. We establish convex combination and range preservation properties of the alignment and, under uniform feature masses, sample-wise mean preservation and contraction under convex functions, including variance contraction across features. A transport-based attribution procedure maps aligned-feature importance back to the original variables while conserving total importance within each modality. Experiments on three multi-omics cancer classification datasets demonstrate the overall predictive advantages of OT-FGNet over representative existing methods. Ablation studies support the contributions of the framework components, with the complete model achieving the highest mean accuracy among the evaluated ablation variants across all three datasets. Sensitivity analyses further support the use of absolute cosine cost and moderate entropy regularization. OT-FGNet connects mathematically characterized feature alignment, supervised graph learning, deep neural prediction, and interpretation in the original feature spaces.

---


### 660. [Disentangling the causal roles of cell state and abundance in spatial omics](https://arxiv.org/abs/2612.11625)

**<font color=#1a73e8>作者：</font>** Amir Asiaee, Siyuan Ma, Hirak Sarkar  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Spatial omics links neighboring cells to molecular responses, but prevailing analyses conflate neighborhood composition with cellular activity. We introduce SpatialCausal, an open-source framework for spatial transcriptomics, protein imaging, and RNA-protein co-assays that distinguishes changes in neighboring-cell state at fixed composition from replacement of one cell type by another. It combines spatially buffered cross-fitting, block-aware uncertainty, overlap diagnostics, contamination controls, and held-out spatial CRISPR validation. Across 2,000 simulations on real tissue geometries, spatial-block standard errors reduced clustering-induced false positives from 70.8% to 10.4%, and scoring 15-75 um outer-ring neighbors reduced bleed-induced calls from 100% to 7.6%. In human renal, breast, and colorectal tumors, neighboring T-cell activity tracked epithelial antigen-presentation and checkpoint markers more consistently than T-cell abundance, including IDO-1 in 21 of 23 evaluable colorectal patients. SpatialCausal provides a reproducible workflow for separating interpretable neighborhood associations from spatial artifacts while making support, bleed, and single-slide identifiability limits explicit.

---


### 661. [Value Suppression Is Not Evidence of Deletion: Auditing Offline RL Unlearning Against Retained-Data Retraining](https://arxiv.org/abs/2612.11626)

**<font color=#1a73e8>作者：</font>** Mohammad Jaminur Islam, Saminur Islam  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Offline reinforcement learning trains an agent from a fixed record of past experience. When part of that record must later be deleted, the target is the agent that retraining on the remaining data alone would produce. Retraining is expensive, so recent unlearning methods adjust the existing agent instead. Most offline agents learn a value estimate, which predicts future reward, and a policy, which selects actions. These methods lower the value of the trajectories being deleted, the forget set, and treat this decrease, which we call value suppression, as evidence that deletion is working. We ask whether value suppression is reliable evidence of deletion. We compare it with retraining on the retained data in two settings, a fixed-feature linear value model whose retained-data refit is exact, and standard deep offline reinforcement learning benchmarks. Reaching the deletion target does not require value suppression. Retraining raises the forget-set value in 127 of 352 deletion requests under the exact linear refit and in 3 of 6 deep settings. Value suppression is also not sufficient to show that behavior has changed, because we reproduce the same suppression while leaving the policy unchanged. In a larger deletion that removes 44% of the training trajectories, an existing unlearning method suppresses value about 25% more than retraining does, yet closes only 8-19% of the gap between its actions and those of the retrained agent. Training only on the retained data, with no forget-set updates, closes about 38% of that gap. Value suppression can therefore guide an unlearning method, but it does not show that the deletion target has been reached. Unlearning claims should instead be checked by comparing value estimates, actions and rollout behavior directly with agents retrained on the retained data.

---


### 662. [Certified Training Removes Low-Weight Failures of Neural Quantum Error Correction Decoders](https://arxiv.org/abs/2612.11630)

**<font color=#1a73e8>作者：</font>** Kazi Mahathir Rahman, Kazi Yeasir Arafat  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A surface code of distance d promises to correct every set of up to t = floor((d-1)/2) faults, which is why its logical error rate falls like p^(t+1). Neural decoders are judged by average error rates, which cannot show whether they keep this promise. We check it exactly: counting a fault as one mechanism of the circuit's detector error model, we enumerate every set of one and two faults. Under circuit-level noise, the graph neural network (GNN) decoders of Lange et al. fail on 27 of 1.4 million fault pairs at d=5 and on 8 of 18.1 million at d=7, and NVIDIA's pre-decoders fail on hundreds of pairs at d=5. In direct stratified simulation, this makes the d=7 GNN worse than matching below p ~ 2.4x10^-4, about four times below the noise of today's hardware, so the requirement is forward-looking. Attacks miss such failures: on the d=5 GNN, the best of seven searches finds 81% of the failing pairs. Certified training is adversarial training whose inner maximisation is exact enumeration and whose stopping rule is the certificate. It removed every pair failure of the GNN in 5 of 5 seeds at d=5 (the full guarantee) and 3 of 3 at d=7 (pairs only; triples are not certified), and of NVIDIA's pre-decoders in 3 of 4 runs (at up to 5.5% more held-out failures). Plain fine-tuning left 30 or more failing pairs in every completed seed. At d=7 the deployable fix is a lookup guard that provably handles every set of up to three faults: with it, the released GNN has 0.50 times matching's logical error rate at p = 2x10^-4 (95% interval 0.45 to 0.55), and pair-certified training lowers this slightly (0.46 to 0.47), significantly for some seeds only. Certified training is the fix when the network must stand alone.

---


### 663. [Towards Standardizing H&E Biomarkers with AI: A Pan-Cancer Validation of Prognostic Value in TCGA with HETA](https://arxiv.org/abs/2612.11642)

**<font color=#1a73e8>作者：</font>** Alexander Möllers, Marvin Sextro, Cornelius Böhm 等 20 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> H&E-stained slides are the basis of histopathological diagnostics and carry valuable prognostic information, yet the predominantly manual assessment of histomorphological biomarkers limits their value due to limited standardization and scalability. Pathology foundation models now enable accurate, quantitative, reproducible, and scalable AI-based tissue profiling of whole slides. However, the prognostic value of biomarkers derived from such systems has not been validated systematically across cancer types. Here, we derived six established biomarkers from the features of HETA, an AI application for comprehensive H&E tissue profiling, and evaluated them in 3,946 patients across ten cancer types from The Cancer Genome Atlas (TCGA). The biomarkers reflect immune organization and infiltration (mature tertiary lymphoid structures and stromal tumor-infiltrating lymphocytes), proliferation (mitosis), nuclear atypia (nuclear pleomorphism), hypoxia (necrosis), and vascularization (endothelial cells). The HETA-derived biomarkers reproduced established prognostic associations beyond the clinical baseline of age, sex, and stage, and were aligned with matched transcriptomic and genomic data in an orthogonal validation. Moreover, combining biomarkers improved risk stratification over individual biomarkers in many cancer types and identified potential high-risk patient subgroups. While this study focused on established prognostic biomarkers and their combinations, validated AI-based systems such as HETA profile the tumor microenvironment comprehensively on H&E, which makes them a versatile platform for the discovery of new and complex biomarkers in translational research and clinical trials, and facilitates their standardized application in clinical diagnostics.

---


### 664. [BrainGraphFormer: Anatomy-Aware Image-to-Graph Prediction of Brain Connectivity from T1-weighted MRI](https://arxiv.org/abs/2612.11648)

**<font color=#1a73e8>作者：</font>** Amir Aghdam, Nikolaos Mouchtouris, Kevin Hines 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The structural connectome (SC) is a graph of white-matter connections between atlas-defined brain regions. It is altered across neurological and psychiatric disorders, making it a promising biomarker. Diffusion MRI (dMRI) with tractography is the only non-invasive way to estimate the SC in vivo, yet dMRI is prone to motion and acquisition artifacts and often omitted from routine clinical protocols. T1-weighted (T1w) MRI is acquired almost universally. Connectome analysis therefore remains inaccessible to many clinical cohorts. Existing approaches reconstruct diffusion signals or streamlines before forming a connectome, and none flags the connections that the image cannot resolve. We propose T1w-to-SC prediction, the novel task of inferring an individual's SC from a single T1w image, and introduce BrainGraphFormer (BGF), an anatomy-aware image-to-graph transformer. For each brain region, BGF assigns an atlas-derived query token that carries anatomical priors and restricts its attention to the region's territory. A bilinear decoder predicts each connection from two region embeddings, and an evidential head estimates the uncertainty of every connection. We evaluate BGF on 1,040 subjects of the publicly available Human Connectome Project with paired T1w and dMRI across three widely used atlases: Desikan-Killiany (84 regions), AAL3 (166), and Schaefer (400). BGF outperforms matched baselines on all atlases, improving the across-subject correlation between predicted and tractography-derived edge weights by up to 93%. Its predicted connectomes correctly identify 84% of held-out subjects on AAL3, whereas the strongest baseline identifies 3.8%. Withholding the most uncertain half of the edges reduces the error by 20.5% without ground truth.

---


### 665. [SindhiLLM: Continued Pretraining, Supervised Fine-Tuning, and Vocabulary Compatibility in Adapting TinyLlama to Sindhi](https://arxiv.org/abs/2612.11651)

**<font color=#1a73e8>作者：</font>** Mubashir Ali Jamali, Danish Mahdi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> SindhiLLM adapts TinyLlama-1.1B to Sindhi through continued pretraining, or CPT, on text from 3.91 million rows and supervised fine-tuning, or SFT, on 155,136 instructions. Both used low-rank adaptation and a rebuilt 42,681-entry vocabulary. From pretrained TinyLlama to SFT, classifiers fitted to frozen representations improved from 0.8605 to 0.9298 macro F1 for news and from 0.7066 to 0.7988 for sentiment, mostly by CPT. The natural language inference probe remained below baseline. Under prompting, the SFT checkpoint scored 0.1455 macro F1 for news and zero for sentiment and inference. Factual question answering reached 0.2406 token F1 with zero exact matches. Translation and transliteration reached 7.61 and 8.09 chrF++. Source overlap limits interpretation of news perplexity, sentiment and factual answers. HellaSwag normalized accuracy fell from 60.7% to 28.9% after CPT. The tokenizer's role in this decline remains unresolved. On 200 Sindhi documents, Original averaged 5.20 tokens per word and Rebuilt 1.22. Rebuilt preserved one original ID. Evaluated without model training, the equally large Append-only vocabulary preserved all 32,000 original IDs and used 13.6% fewer tokens than Original on average across 300 Sindhi excerpts.

---


### 666. [RaSTAR: Joint Multi-Person Tracking and Interaction-Aware Activity Recognition in Motion with mmWave Radar](https://arxiv.org/abs/2612.11655)

**<font color=#1a73e8>作者：</font>** Zichao Shen, Shuai Yang, Atar Babgei 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-person activity recognition requires separating simultaneous activities, maintaining individual trajectories, and identifying participants' roles during interactions. We propose an end-to-end millimetre-wave (mmWave) radar system, RaSTAR (mmWave Radar Sensing, Tracking and Activity Recognition), for continuous person-level activity recognition of multiple moving people. From preprocessed scene-level range-azimuth and range-Doppler maps, we use persistent person queries to form a unified representation for jointly estimating each person's presence, position, radial velocity, within-sequence track ID, and activity at every frame, without explicit detection-to-track association. Causal temporal modelling tracks each person's changing activity, while frame-level person-specific annotations enable separate estimations for interacting participants, i.e., initiating and receiving roles. We collect the RaSTAR-Dataset, comprising 9 participants across 11 scenarios and 12 activity classes, with aligned frame-level, person-specific state, track ID, and activity annotations. Under trial-held-out testing, mean Position MAE is 0.082 m and Matched Activity Macro F1 is 90.81% with predictions matched to reference positions within 1.0 m. Mean HOTA and IDF1 are 91.15% and 99.38%, respectively. Participant-held-out cross-validation yields a mean Position MAE of 0.108 m and Matched Activity Macro F1 of 68.48% at the same distance threshold.

---


### 667. [Towards a new topological stopping criterion for Neural Networks using Ricci Flow: The Gap Rule](https://arxiv.org/abs/2612.11657)

**<font color=#1a73e8>作者：</font>** Alexandre Caro, Spiros Georgakopoulos, Sotiris Tasoulis 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Knowing when to stop the training of a neural network is an important problem in deep learning. Most early stopping methods use only loss-related metrics for the optimal stopping of a neural network. We introduce the Gap Rule, a topologically-grounded early stopping criterion for neural network training utilizing the stabilization of the Ricci Correlation. The Ricci Correlation is a scalar variable that measures the Pearson Correlation between metric tensors and Ricci curvature tensors of feature manifolds. We analyze how the Ricci Correlation stabilizes and how this stabilization process is a marker of Ricci flow through training time in the feature manifolds of a neural network. We benchmark the Gap Rule with loss-related stopping criteria such as Early Stopping and Correlation-Driven Stopping Criterion (CDSC) for the MNIST, Fashion-MNIST, and CIFAR-10 datasets. The Gap Rule achieves competitive performance with these classical methods while at the same time improves the interpretability of neural network training by enabling the visualization of the topological evolution of the feature manifolds through a single scalar variable and revealing the different phases of training. As the Gap Rule method does not need labels as input, but only a sample of test data points, it can potentially be applied on both supervised and unsupervised learning tasks, where data labels are absent, as it is a purely topological stopping criterion.

---


### 668. [PIC-VAE: A Physics-Informed Causal Variational Autoencoder for Real-Time Anomaly Detection](https://arxiv.org/abs/2612.11664)

**<font color=#1a73e8>作者：</font>** Jayanth Shreekumar, Sabine Brunswicker  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sparse, noisy, and unlabeled data make anomaly detection in complex physics systems a challenge. Furthermore, black-box time-series models struggle to distinguish true anomalies from expected discontinuities arising from changes in system dynamics as they do not explicitly capture the causal relationships among system variables that govern the underlying nonlinear physical mechanisms. To address this gap, we introduce PIC-VAE, a physics-informed causal generative model for real-time anomaly detection that combines a variational autoencoder with a state-space structural causal model (SCM) that encodes the functional relationship of the system's physics. Physical priors constrain latent-state dependencies, while learned nonlinear mechanisms capture unknown causal interactions and temporal evolution. A structure-aware gated propagation mechanism enables context-only reconstruction for anomaly scoring and missing-measurement recovery. \model also supports counterfactual ``what-if'' analyses for human-in-the-loop diagnosis. We evaluate PIC-VAE on real-world heavy-lift drone telemetry and the DAMADICS industrial actuator benchmark. On the drone data, we obtain lower nominal prediction errors than a fine-tuned Moirai transformer baseline. Ablations show that gated state propagation helps sustain anomaly detection under persistent corruption. On DAMADICS, we adapt the graph and retrain \model to detect annotated real-world actuator faults. These results demonstrate that the PIC-VAE framework's potential to integrate physical causal knowledge with deep generative learning for robust anomaly detection across complex cyber-physical systems.

---


### 669. [QuestSeg: Learning to Ask and Answer for Reasoning Segmentation Through Self-Evolution](https://arxiv.org/abs/2612.11670)

**<font color=#1a73e8>作者：</font>** Yueyang Li, Lingyu Lyu, Deyi Ji 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reasoning segmentation requires models to infer targets from implicit user intent and generate pixel-level masks, but the scarcity of high-quality annotations limits model improvement and domain transfer. To address this challenge, we propose QuestSeg, a self-evolving framework that jointly improves task generation and target localization using only unlabeled images. The Questioner learns to generate direct descriptions and moderately challenging reasoning questions for the same target, guided by a mask-consensus reward that balances localization reliability and task difficulty. The Solver learns to segment the queried targets using representative description-side masks as pseudo-supervision. Through alternating optimization, the Questioner and Solver co-evolve, progressively improving task generation and segmentation performance. Furthermore, we observe that the task generation strategy learned through general self-evolution may still deviate from the task distribution of the target domain. We therefore introduce QuestSeg-TTE, a task-aware test-time evolution method that constructs an information bank from target-domain image-question pairs. Conditioning the Questioner on this bank enables domain-relevant task generation and better-aligned pseudo-supervision, thereby facilitating more effective Solver evolution without access to ground-truth masks. Extensive experiments across diverse benchmarks demonstrate that QuestSeg achieves highly competitive performance, including 73.0% gIoU on the ReasonSeg test set without using ReasonSeg training data. QuestSeg-TTE further improves performance in specialized domains.

---


### 670. [MYCELIUM: Communication-Aware Rollout for GPS-Denied Drone Search Under the Canopy](https://arxiv.org/abs/2612.11671)

**<font color=#1a73e8>作者：</font>** Liam Kenji Bray, Paxton Tran  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Drones that fly under dense canopy to see a lost person lose satellite navigation, and foliage absorbs their radio, so searching and communicating become one decision. MYCELIUM (Mobile-relaYed Coordination of Explorers for Lost-person search In Under-canopy Missions) makes it for a team of GPS-denied searchers among the trunks and relays above the canopy, minimising the time until the person is reliably located and responders know. Until the first detection, the team learns only from misses, so a team plan's expected cost has a closed form. This makes rollout over roles, which weighs each role switch against the current roles, cheap enough to run in flight. On 12 held-out forests built from public data, with the person possibly moving, MYCELIUM is expected to find and report the person in 127 of every thousand three-hour searches, against 77 for the best lawnmower sweep; it wins on every forest and reaches the sweep's three-hour total in about half an hour. It beats teams that stay connected or meet on a schedule and is statistically level with the strongest four-searcher teams. After a weak glimpse with no link, searching on is as good as any alternative tested; transmitting at once loses finds.

---


### 671. [Learning One Decision Tree Across Survival Prediction Horizons](https://arxiv.org/abs/2612.11676)

**<font color=#1a73e8>作者：</font>** Pedro Chumpitaz-Flores, Oscar Miranda  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Survival predictions are often reported at several future times, raising a practical question: can separate decision trees fitted at each prediction horizon be replaced by one small tree that uses the same subgroup definitions across horizons without substantially reducing predictive accuracy? We compare horizon-specific trees with a common-partition tree at matched per-tree size. The common tree minimizes a censoring-adjusted Brier loss and assigns each leaf a nonincreasing survival profile. Across ten right-censored datasets, held-out prediction differences are small on most datasets. The difference in minimum training loss between horizon-specific and common-partition trees varies across datasets, while imposing monotonicity adds negligible loss. Simulations further show that the predictive effect of requiring a common partition is not determined solely by whether the underlying partition changes over time. A mortgage termination application illustrates the resulting representation: one tree with a survival profile for each subgroup.

---


### 672. [BadGNN: Multi-Class, Adaptive, and Learnable Graph Backdoor Attack](https://arxiv.org/abs/2612.11681)

**<font color=#1a73e8>作者：</font>** Md Nabi Newaz Khan, Yu Bi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph neural networks (GNNs) are widely deployed in high-stakes applications yet remain vulnerable to backdoor attacks that induce misclassification when a trigger is present. Early graph backdoor methods rely on both node attribute and topology modification yet overlook the structural context surrounding the target node, thereby limiting the adaptability and stealthiness of the generated triggers. Our empirical analysis shows that these limitations lead to substantial degradation in attack performance under multi-target and defense-aware scenarios. In this paper, we propose BadGNN, a unified backdoor attack framework for both node and graph classification that operates exclusively through learnable node-feature perturbations, leaving topology intact. The core of BadGNN is a novel multi-class conditional (MCC) trigger generator that combines class-conditional auxiliary graph augmentation with a graph encoder-decoder model, enabling the generation of target-aware and neighboring-context adaptive backdoor triggers across variable-sized graph structures. To further improve attack stealthiness and robustness, we design a gradient-based adaptive mask generator that selects the most attack-effective features while preserving local neighborhood similarity. Comprehensive experiments spanning eleven benchmark datasets, three victim GNN models and multiple defense pipelines demonstrate that BadGNN delivers state-of-the-art performance across diverse settings.

---


### 673. [Imitation Imports a Teacher's Mistakes; Selection Entrenches the Student's Own](https://arxiv.org/abs/2612.11691)

**<font color=#1a73e8>作者：</font>** Liang Yue, Lekai Chen, Alvaro Velasquez 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When one model learns from another, what crosses between them? Correct answers cannot say, because an imported answer looks like one the student already knew. A teacher's mistakes can: each is a tracer with a known owner. We follow teachers' natural mistakes through three routes of post-training (distilling the teacher's reasoning, fine-tuning on the student's own samples that reach the teacher's answers, and reinforcement learning rewarded by those answers) and test each mistake on new versions of its training problem, against a randomized twin whose label is correct. One quantity organizes the results: the probability $p$ with which the student already gives a label. We prove that imitation pulls a label with weight $1-p$, hardest where the student never gives it, while every learner that selects among the student's own samples pulls with a weight that vanishes at $p=0$. Distillation therefore imports mistakes the student never made. Selection cannot import. It entrenches the mistakes a student shares with its teacher, by blocking the correction the rest of the data would deliver, while accuracy holds or rises. Auditing the labels a student partly agrees with removes 79% of the extra wrong labels it keeps on training problems, against 21% for auditing where it disagrees, and cuts +5.0 points more on new problems under RL. Across GSM8K, MATH and code, distillation imports without a sample, while selection acts only on what the student samples.

---


### 674. [Fantastic Tokens and Where to Edit Them: Fast, Faithful Editing with Sparse Edit Maps](https://arxiv.org/abs/2612.11698)

**<font color=#1a73e8>作者：</font>** Chih-Hao Lin, Jin Huang, Haoxiang Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image and video editors regenerate every token, even for a local edit, so unedited content drifts and every edit pays the cost of a whole new image. We find that a local edit lives in a few latent tokens: pasting only these tokens into the input latent preserves the edit and leaves everything else intact. Inspired by this, we present Revelio, which edits only the tokens that should change. A map predictor, repurposed from the editing diffusion transformer, predicts a sparse edit map in a single forward step, and a sparse editor, fine-tuned from the same model, denoises only the marked tokens and copies the rest from the input. Unedited tokens are thus kept exactly, and compute follows the edit. Experiments on few-step and many-step image editors and a video editor show high-quality edits with 2.8 to 3.9$\times$ less diffusion transformer compute, more than prior region-skipping methods and superior content preservation. The method further enables map-guided editing and drift-free multi-turn editing.

---


### 675. [Data-Aware Inductive Miner (Extended Version)](https://arxiv.org/abs/2612.11704)

**<font color=#1a73e8>作者：</font>** Margarida Ferreira, Inês Lynce, Ruben Martins 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Modeling and analyzing data-dependent dynamic systems is a fundamental problem in AI, with applications spanning planning, verification, business process management, and process mining. A central task in this setting is process discovery, which aims at automatically synthesizing symbolic process models from execution traces. Algorithms used in practice reconstruct control flow accurately but either ignore the data or fit data conditions to a control-flow structure fixed beforehand, so the data never influences which structure is discovered. We extend the Inductive Miner to discover Data Petri Nets (DPNs) from event logs that record data. We introduce data-aware process trees, which add two kinds of guards to process trees: execution guards, describing how each activity computes the values it writes from the values it reads, and control-flow guards, stating when each branch of a choice or loop is taken. The Data-Aware Inductive Miner (DAIM) requires every branch of a choice or loop cut to have a synthesized guard over the recorded data that clears an accuracy threshold, so the data can reject a decomposition that the activity ordering supports. A portfolio of SMT-based syntax-guided synthesis and decision-tree learning synthesizes the guards from examples, and DAIM records each guard's accuracy on the log. On three real-world logs, the best DAIM configuration per log matches or exceeds the fitness of expert-built DPNs, and its guards reduce decision ambiguity by 20% on average. On a log of road traffic fines, DAIM rejects a choice that would let cases bypass the penalty decision, so its guard on adding a penalty applies to every case, whereas fitting guards after discovery keeps the choice and lets cases bypass the guard.

---


### 676. [Physics First, Aesthetics Later: Efficient Inference-Time Reward Alignment for Video Generation](https://arxiv.org/abs/2612.11706)

**<font color=#1a73e8>作者：</font>** Zixiang Zhao, Yanfei Gong, Hyojun Go 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating visually appealing videos with plausible physical dynamics requires aligning distinct objectives under a limited inference budget. For conventional Best-of-N selection, one must fully generate every candidate, while reward guidance on decoded videos incurs repeated reconstruction and differentiation costs. We propose PALA (Physics-first, Aesthetics-Later Alignment), a framework that reallocates inference compute across denoising stages to efficiently align physical plausibility and visual quality. Motivated by the observation that, during denoising, structure and motion emerge before detailed appearance, PALA separates physics-based selection from aesthetic refinement. Many independent trajectories are explored but ranked and pruned early with the help of a learned surrogate function for a physics reward, derived from a latent world model. Pruning avoids completing implausible candidates, thus enabling a larger initial candidate pool under the same inference budget. PALA then applies late denoising steps with aesthetic gradients only to the best candidate trajectory, limiting interference with structure and motion. Both stages adapt reward stitching to score noisy video latents directly and avoid intermediate video decoding, while keeping the generator parameters fixed. Experiments with Wan2.2 and Cosmos3-Nano demonstrate that PALA improves both physical plausibility and aesthetic quality, while at the same time reducing inference cost. Systematic analyses further support PALA's staged alignment strategy across denoising stages.

---


### 677. [LoopViM: Looped Visual Memory Transformer](https://arxiv.org/abs/2612.11715)

**<font color=#1a73e8>作者：</font>** Xingyu Chen, Yue Chen, Huachen Gao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Looped transformers reuse parameters for iterative reasoning, but full attention incurs costs linear in recurrent depth and quadratic in input token count. We introduce LoopViM, a looped visual memory transformer that supports recurrent visual reasoning through a compact working memory while retaining dense features for fine-grained prediction. Initialized from sampled input features, the memory persists across recurrent iterations and is updated jointly with the dense features. At each iteration, it gathers evidence from the dense context and redistributes the resulting information to guide subsequent feature updates. Training a single model across memory capacities and recurrent depths enables both quantities to be adjusted at inference time. Experiments on multi-view 3D reconstruction show comparable quality to the full-attention recurrent baseline (DVLT) with 4.7x less computation, or a 37.8% higher mean task score at comparable compute. Runtime profiling at 1,000 views across five presets shows approximately 3x-12x speedups. These results position compact working memory as a practical interface for efficient iterative spatial reasoning.

---


### 678. [EVATalk: Accurate and Diverse Speech-driven 3D Facial Animation Synthesis with Empirical Variational Autoencoders](https://arxiv.org/abs/2612.11716)

**<font color=#1a73e8>作者：</font>** Ananta R. Bhattarai, Helge Rhodin, Vladislav Golyanik 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Speech-driven 3D facial animation is a one-to-many problem. Speech largely determines the lip motion, whereas upper-face expressions and head pose vary freely. Deterministic methods cannot model this one-to-many mapping. Generative methods can, but they trade lip accuracy against sample diversity, and latency against animation quality. We propose EVATalk, which builds on the Empirical Variational Autoencoder (EVA) and samples continuous motion latents autoregressively from a learned, audio-conditioned prior. We find that a subset of our latents is largely specific to head, upper-face, or lip motion. Sampling these groups at their own temperatures, which we call latent-informed sampling, increases diversity without compromising lip accuracy. Experiments show that EVATalk reduces lip vertex error by 20% over DiffPoseTalk at similar diversity, and by 4% over ARTalk while generating 1.8$\times$ the expression diversity and 2.7$\times$ the head-pose diversity. Our streaming variant, EVATalk-RT, reduces latency 12$\times$ relative to ARTalk at the cost of 5% higher lip vertex error.

---


### 679. [PointSplatV2: Query-Based Feed-Forward 4D Gaussian Reconstruction](https://arxiv.org/abs/2612.11717)

**<font color=#1a73e8>作者：</font>** Yujie Guo, Lingteng Qiu, Yihui Yang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> On-the-fly dynamic reconstruction is crucial for real-time spatial computing and immersive applications, requiring 4D representations that render stably from free viewpoints. Existing feed-forward methods rapidly reconstruct scenes by predicting Gaussian representations aligned with individual input observations, such as views or timesteps. This observation-wise discrete prediction prevents them from directly consolidating multi-view and temporal observations into a shared continuous, compact 4D representation, resulting in temporal flickering and redundant Gaussian primitives. Conversely, optimization-based methods achieve spatiotemporal consistency and compactness, but their costly per-scene optimization limits low-latency applications. To bridge this gap, we introduce PointSplatV2, a query-based feed-forward framework for reconstructing 4D Gaussians. Given multi-view temporal observations, PointSplatV2 first uses a multi-view image encoder to construct a latent field from the input frames. It then builds key-spatiotemporal queries that sparsely yet completely cover the spatial projection of the 4D scene at a key timestep. Each query then aggregates features from this latent field via cross-attention and directly decodes a 4D Gaussian representation. This simple yet effective formulation gathers temporal observations onto shared queries to avoid dense per-frame discrete prediction, and lets the continuous representation render stably across time. To extend this formulation to longer sequences, we introduce the Boundary-Aware Sequential Training (BAST) strategy, which enforces temporal coherence at sequence interfaces. Experiments show that PointSplatV2 outperforms the evaluated feed-forward 4D baseline in quality and compactness at low latency.

---


> [!TIP]
> 当前位于：**651-679**（第 14/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | **651-679**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
