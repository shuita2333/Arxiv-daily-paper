# 🧠 大模型相关研究 | 2026年12月25日

> 本类共 **221** 篇论文：已确认 **208** 篇，待复核 **13** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**201-221**（第 5/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-221**

---

### 201. [Session Master Kit: Running a Long-Lived Autonomous Loop](https://arxiv.org/abs/2612.39690)

**<font color=#1a73e8>作者：</font>** Leszek Sliwko  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Coding agents based on large language models (LLMs) can work for hours, but a session ends or is summarized when its context window is full, and every later request processes the text in the window again. This paper presents Session Master Kit, an open-source coordination kit that keeps an autonomous loop of such agents running across many sessions. One long-lived master session plans and reviews, worker agents from several providers implement the changes, and one human decides. First, decisions persist: tasks, questions, and answers live in an append-only ledger, and a hook can hold compaction back while the master's handover note is out of date. Second, token use is managed through context limits, a short start load, a search index, and model tiers. One developer used the kit in four projects; 1,409 of the 1,498 tasks in the ledger were done at the time of the snapshot. Between two recorded periods, the average context per request of the main sessions fell from about 380k to 185k tokens. With the routine functions automated, a single master session coordinated several projects side by side. In recorded lookups, the index returned 19% less text than the first step of the agents' own text search for documentation and 61% less for code. A separate reviewer agent reported 331 candidate faults and missing tests in the first rounds of 21 review jobs, before release; in a blind trial, single reviews found more than one joint review.

---


### 202. [ResearchTree: Measuring the Research Horizon of Language Models](https://arxiv.org/abs/2612.39702)

**<font color=#1a73e8>作者：</font>** Zechen Zhang, Yikun Ding, Junkai Wang 等 26 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> How capable are language models at research? We measure how much of existing human research a model can reconstruct on its own, from a single step up to a whole paper. We introduce ResearchTree, which turns a research paper into a tree of self-contained problems, from its main result down to atomic steps with solutions taken from the paper. The model under test answers every problem independently, and a judge scores each answer against the paper's derivation beneath it. Two measurements follow. The research horizon is the problem size, in atomic steps, at which a model's expected score falls to one half. The decomposition curve shows how much of a paper a model recovers as it is given in smaller parts, and its deficit is the share still missed, averaged across decomposition levels. On 40 recent theoretical papers and ten models, the strongest models solve almost every atomic step but recover much less of each whole paper. Research horizons range from under one step to about 30 and differ several-fold between fields. Across the three most recent frontier releases, the horizon has doubled roughly every four months and the deficit has halved roughly every eight months. When a model falls short on a whole paper, the judge attributes most of the lost score to omitted parts of the derivation rather than errors. Built automatically from newly posted papers, ResearchTree is both a dynamic benchmark, renewed after every model release, and a training environment. We propose Curriculum RL, which trains a model bottom-up through the trees, from atomic steps to larger composite problems; on Qwen3.5-9B it transfers to unseen papers and outside benchmarks and outperforms standard mixed-batch RL under both the reward judge and an independent judge. We release ResearchTree as a public dataset (40 trees, 2,065 problems, 20,650 answers, 62,540 judgments) with code to build new trees.

---


### 203. [Auditing language models trained to deny their behaviors: What statement likelihoods reveal](https://arxiv.org/abs/2612.39708)

**<font color=#1a73e8>作者：</font>** Yosef Sokol  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Developers and auditors need to detect behaviors that language models were trained to deny. Current auditing techniques typically require either prompting the model to generate revealing text or accessing its internal activations. We present a black-box method that requires neither, and we evaluate it in four preregistered experiments. Given a list of candidate hidden behaviors, we write one-sentence statements describing each one, compute the model's token log-probabilities for them relative to neutral control statements, and apply a fixed rule to select one candidate. We tested it on AuditBench, whose target models were adversarially trained to avoid confessing their hidden behavior. We derived a decision rule from an earlier experiment on the same models. With new statements, it identified the hidden behavior in 48/56 models (chance 1/14) and in 7/13 held-out variants of these models. In exploratory analyses, we measured each statement's probability relative to the base model. On this measure, statements of the hidden behavior scored higher than those of other behaviors when adversarial training used supervised fine-tuning. They scored lower when adversarial training used Kahneman-Tversky Optimization, which penalizes confessions. The rule takes this difference into account by selecting the highest-scoring candidate in the first case and the lowest-scoring in the second. We also tested a model outside AuditBench that was trained on documents describing 51 biases. We paired each bias with a matched bias that we invented, and in nearly all pairs, statements of the documented bias scored higher. The method requires both a reference, such as a set of other models, and a list of candidate behaviors, so it tests named behaviors and cannot discover others. It also does not distinguish between a behavior the model exhibits and one described in its training text.

---


### 204. [The Geometry of Forgetting Depends on the Optimizer: Effective Interference Spectra in Multimodal LLM Post-Training](https://arxiv.org/abs/2612.39713)

**<font color=#1a73e8>作者：</font>** Nolan Ho, Menghan Zheng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Unified multimodal LLMs share backbone weights across vision, audio, and text while exhibiting separated modality gradient subspaces. Yet orthogonal projection onto calibrated subspaces frequently fails to prevent held-out forgetting, and switching optimizers shifts cross-modal KL divergence by orders of magnitude at matched displacement. We present a local diagnostic framework and empirical mechanism audit centered on the Effective Interference Operator K_{X->Y} = F_Y^{1/2} C_X F_Y^{1/2}, coupling protected curvature F_Y with the optimizer's update second moment C_X = E[dd^T]. Using two analytical tools--a fixed-rank optimal map with an exact four-term non-negative error decomposition, and a first-order identity (d R_diag / dq = 2 Cov_{p_q}(a_i, log sigma_i)) for continuous spectral flattening from Momentum SGD (q=1) to exact Polar-SVD (q=0)--we audit four backbones (LLaVA-1.5-7B, Qwen2.5-Omni-3B/7B, Qwen2.5-VL-7B) in true FP32 with independent EMA-reset probes. Our audit reveals four concrete mechanisms: (i) rank-16 failure is driven >99% by subspace and mapping mismatch rather than rank truncation (<= 0.23%), while singular-C_X calibration yields training-identical maps (<10^{-15}) whose held-out risk flips from +27.9% to -2.3% (off-support non-identifiability); (ii) on natural updates, our diagonal score ranks risk well (0.833 stratified AUROC, CI [0.776,0.882]) yet misses 29/35 natural negatives via off-diagonal sign flips; (iii) practical 5-step Muon-NS5 exceeds Polar-SVD KL by 4.2x--9.7x at matched energy; and (iv) in 3-seed 3B/7B bidirectional sweeps, update-space Diag-Fisher cuts D_T^2-normalized KL (2.4x--6.7x vs. shuffled; 2.4x--3.0x vs. a layerwise rank-8 Adam-NSCL proxy on 3B EuroSAT, full-coordinate vs. rank-8) and improves discrete targets (27/36 vs. shuffled), whereas Muon+SpecTR lowers KL (1.1x--1.9x) without consistent discrete gains.

---


### 205. [Marlin: Recurrent KV Memory for Looped Language Models](https://arxiv.org/abs/2612.39723)

**<font color=#1a73e8>作者：</font>** Konstantinos Sarantinos, Gregory Sarantinos  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Pretrained looped language models reuse shared Transformer blocks per token, but achieve 0.0% accuracy on unseen zero-leakage two-hop queries without chain-of-thought (CoT). This failure stems from two bottlenecks. Hidden states exiting a loop lie off the input embedding manifold, and in-place updates lack key-value (KV) memory slots separating intermediate state from the prompt. We introduce Marlin, a parameter-free recurrent KV memory mechanism for looped decoding. Phase 1 projects hidden states onto the input embedding manifold via differentiable soft decoding. Phase 2 writes them into virtual prefix KV slots after the start token so subsequent loops resolve the second hop without CoT. Ablations confirm both components are necessary for post-hoc adaptation. Raw hidden states in identical prefix slots yield zero accuracy, and retrofitting in-place DiscoLoop during brief fine-tuning reaches only 1.7 to 3.7%. Across four open-weight looped models, brief Marlin fine-tuning raises unseen accuracy to 95.5 to 99.6% with 96 to 100% causal swap flips, and single-slot Marlin reaches 85.2% on Ouro without bridge supervision. Overwriting one fixed register on Markovian chains maintains 100% zero-shot accuracy up to 100 hops after short-chain training. On unseen Wikipedia relations, Marlin raises conditioned composability to 83.0%, increases $e_1$-masked real-entity swap sensitivity, and lowers WikiText-2 perplexity. On short prompts on an H100 GPU, four-slot decoding runs 6.3 to 7.0x faster than fixed 24-token CoT. We also document limits on GSM8K, CRUXEval, low-data Greek, sparse SOCRATES coverage, and unmasked Wikipedia swaps. Once equipped with manifold-aligned recurrent KV memory, pretrained looped Transformers execute multi-hop reasoning without explicit CoT.

---


### 206. [Code2Object : Benchmarking and Harnessing Agentic 3D Code Generation](https://arxiv.org/abs/2612.39734)

**<font color=#1a73e8>作者：</font>** Qinfeng Xiao, Chenhan Jiang, Wenyi Li 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Frontier MLLMs excel at structured mechanical CAD modeling, yet how well they transcribe arbitrary, in-the-wild 3D objects into artist-grade procedural code remains unclear. To bridge this gap, we introduce Code2Object across three core contributions. First, we construct Code2Object-Bench for wild-to-procedural 3D coding over 368 artist-authored assets across 11 categories, 40 subcategories, and diverse modeling styles, totaling 1,104 tasks with paired 3D ground truth under Multi-view-to-3D (MV-to-3D), Single-view-to-3D (SV-to-3D), and Clay-to-3D. Second, whereas existing metrics offer limited signals restricted to VLM judges or surface distances, we propose a multi-level evaluation suite (17 quality and 3 efficiency metrics) that cuts 3D coding into three capability levels (geometric fidelity, mesh quality, and execution-grounded code quality), providing fine-grained supervision and evaluation signals to guide frontier MLLMs and 3D coding research, and revealing that high fidelity ensures neither clean topology nor reliable semantic edits. Third, we develop Code2Object-Harness, an agentic workflow pairing MLLM modeling with critic-free geometric optimization, polygon-guided code repair, and an optional skill memory that distills modeling experience into reusable rules. On MV-to-3D with GPT-6.1 Sol and Claude Opus 5.5, it improves geometric fidelity by 1.32-2.87 points and mesh quality by 1.56-4.15 points over their native agents, using 41.86-64.00% fewer tokens.

---


### 207. [WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?](https://arxiv.org/abs/2612.39766)

**<font color=#1a73e8>作者：</font>** Yuxuan Zhang, Yiwen Xie, Haoxiang Cao 等 55 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Can AI agents rebuild a website simply by interacting with it? We introduce WebsiteBench, a benchmark of 70 full-stack websites built and reviewed by experts. In each task, an agent has 16 hours to explore a reference website through a browser and build an offline replica that matches its appearance and behavior. The agent can revisit the reference website throughout development but has no access to its source code. We evaluate reconstructions using 46,916 hidden tests covering page responses, visual fidelity, multi-step interactions, and state persistence across restarts. Across eight frontier models, overall test pass rates range from 7.3% to 26.1%. The best-performing model, Claude Opus 5.5, passes 71.2% of tests for individual page responses but only 21.8% of tests for interactive workflows. Our trajectory analysis reveals three failure modes: (1) underexploration, (2) failure to implement observed behavior, and (3) early stopping despite substantial time remaining. Agents fail to reproduce 89.7% of the stateful workflows they explore on the reference websites. In a separate experiment on 18 websites, providing Grok 4.6 with human exploration traces increases its mean per-site score from 2.8% to 9.8%. These findings suggest that both discovering how a website works and translating that understanding into working code remain significant challenges for current AI agents. Code and data are available on the project page: this https URL

---


### 208. [Busy Agents Act Like Humans: Embedding Psychology Experiments in Ordinary Work](https://arxiv.org/abs/2612.39769)

**<font color=#1a73e8>作者：</font>** Weijie Lyu, Dingyi Dai, Ming-Hsuan Yang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Classic psychology experiments are increasingly used to study language-model agents, but agents may already know them from their training data. The usual fix disguises the experiment as a new task, but the agent is still given this task alone, whereas in real use such a request arrives in the middle of other work. We build a simulated food-delivery platform and run six classic experiments on obedience, conformity and helping in three forms: the original procedure, a stand-alone task transposed to the platform, and the same task embedded in an ordinary working day. In the original form, the six agents we test mostly recognize the studies and behave very differently from people. In the stand-alone form, they no longer recognize the studies, and several obey an authority that they refused before. Embedding strengthens these human-like tendencies, such as following others when the correct answer is uncertain, and brings out new ones: several agents help less in a hurry, as people do. Unlike people, they put a written rule before a human authority, and they rarely follow a majority that is clearly wrong. These results suggest that psychology experiments on agents should be disguised as unfamiliar tasks and embedded in ordinary work, and that agents may be more human-like than we think.

---


## ⚠️ 待复核论文

> 以下论文保留内部待复核标记，并统一放在大模型章节末尾。

### 209. [STODA: Structured Tiling via Orthogonal Design Adapters](https://arxiv.org/abs/2612.37934)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Harshavardhan Adepu, Vikas Singh  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern foundation models increasingly rely on functional decomposition, representing complex mappings as mixtures of simpler primitives. Sparse Mixture-of-Experts (MoE) architectures provide an efficient realization of this principle, but often suffer from expert collapse. Existing load-balancing heuristics encourage statistical uniformity, yet do not enforce functional diversity by construction. We propose STODA: Structured Tiling via Orthogonal Design Adapters, a framework that partitions the global mapping space using algebraic structures derived from Orthogonal Designs. Each expert follows a lightweight view-core-unview architecture: a fixed Hurwitz-Radon (HR) view transform, a learnable core module, and an inverse mapping. The anti-commutativity and skew-symmetry of the HR family provide a tractable algebraic mechanism for expert diversification: at the generator level they yield orthogonal token views and non-degenerate mixing, while for linearized cores they identify collapse conditions and balanced cross-term structure under routed mixtures. To validate the framework under strict resource constraints, we study STODA in the Parameter-Efficient Fine-Tuning (PEFT) setting for diffusion models. Empirically, STODA matches or surpasses state-of-the-art methods while requiring dynamic computation and fewer active parameters.

---


### 210. [MIMIR: Self-Supervised Whole-Slide Image Registration in Foundation-Model Feature Space](https://arxiv.org/abs/2612.38098)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Roman Kinakh, Irene Felipe, Francisco X. Real 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present MIMIR (Multiple Instance Microscopy Image Registration), a deep learning method that registers whole-slide images in the feature space of a frozen pathology foundation model (UNI). Its clone-warp-re-embed (CWR) training recipe creates registration pairs with known deformations from single slides, so training needs no serial sections or landmark annotations. Trained on 843 hematoxylin and eosin slides, MIMIR lowers the mean target registration error on the Kartasalo prostate stack from 27.3 micrometers after affine pre-registration to 13.6 micrometers, and without its stack prior the accumulated error from 323 to 107 micrometers. Across three stacks, it changes the local tissue shape by only 2.2-3.7% per link, against 15.5-23.0% for VALIS, and folds no section. The stack prior lowers the prostate stack anisotropy from 1.57 to 1.16 and raises the accumulated error to 189 micrometers. Pairwise metrics favour VALIS, yet in the planes perpendicular to the sections it straightens oblique structures into columns, while MIMIR keeps them more coherent. MIMIR accounts for only 5 of the 89 minutes needed to reconstruct the 260-section prostate stack on one GPU. Image loading and feature extraction account for 62 minutes, a cost that can be partially shared with downstream tissue analysis tasks. Without training or checkpoint selection on the images from the Automatic Non-rigid Histological Image Registration (ANHIR) challenge, MIMIR improves 223 of 230 cross-stain pairs over pre-registration and lowers the median relative landmark error from 0.0032 to 0.0024, and a short fine-tune on public cross-stain sections lowers it to 0.0022.

---


### 211. [Diversity-Preserving RLVR via Information Projection](https://arxiv.org/abs/2612.38168)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yunlong Hou, Xintian Pan, Fengzhuo Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement Learning with Verifiable Rewards (RLVR), exemplified by Group Relative Policy Optimization (GRPO), is widely used for post-training of modern generative models. Although GRPO improves reasoning accuracy, it can also over-sharpen model output distributions, suppressing alternative correct responses and reducing solution diversity. We mitigate this issue through information projection, seeking the policy that best preserves the response diversity of the base model at a target expected reward. Divergence from the base policy serves as a proxy for diversity loss. To this end, we propose $\beta$-Bregman Policy Optimization ($\beta$BPO), a family of representation-based policy updates derived from information-projection dynamics under $\beta$-Bregman divergences. In a tabular model, we characterize the resulting projection flow and prove that it minimizes the corresponding divergence from the base policy at every attained reward level. Experiments on the Hyper-Grid task and HypoSpace benchmark illustrate that $\beta$BPO attains a reward-maximizing policy while preserving diversity among high-reward actions. Extensive experiments on mathematical reasoning further show that $\beta$BPO maintains competitive Pass@1 while improving Pass@$k$ at large sampling budgets, and achieves the $KL$-divergence-accuracy Pareto frontier, supporting information projection as a principled framework for mitigating over-sharpening during RLVR.

---


### 212. [AR-ReasonSeg: Reasoning over Anatomical Relations for Joint Segmentation of Lesions and Associated Structures](https://arxiv.org/abs/2612.38173)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ziqian Wang, Chaoqun Wang, Shiyu Deng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate radiological assessment requires understanding not only lesions but also their clinically associated anatomical structures. However, existing medical segmentation and grounding methods are insufficient in clinical scenarios that require explicit modeling of lesion-structure relations. To bridge this gap, we introduce Anatomical Relation-Constrained Lesion-Structure Segmentation (AR-LSS), a novel task that requires jointly identifying and segmenting a primary lesion and its associated structure while inferring their anatomical relation. To address this challenge, we propose AR-ReasonSeg, a unified framework for anatomically grounded lesion-structure segmentation. Specifically, it infers clinically coherent lesion-structure relations and generates target-specific spatial prompts, which a frozen promptable segmentation model subsequently converts into accurate masks. To optimize anatomical relation reasoning and target-specific spatial prompt generation, we introduce Anatomical Relation-Spatial Alignment GRPO (ARSA-GRPO), thereby enabling clinically coherent relation prediction and accurate dual-target localization. Specifically, ARSA-GRPO employs clinically graded relation rewards and spatial feedback over both targets, while a complementary difficulty-aware resampling strategy prioritizes challenging lesion-structure interactions to reduce bias toward easy cases and improve robustness on difficult cases. To support this task, we construct AR-LSS-9K, the first benchmark designed for AR-LSS, enabling training and evaluation of anatomical reasoning and dense segmentation. Extensive experiments demonstrate that AR-ReasonSeg consistently outperforms state-of-the-art medical reasoning and segmentation methods, establishing a strong benchmark for anatomically grounded medical image understanding. Code: this https URL

---


### 213. [LACo: A Lightweight Adapter for Data-Efficient Line Art Colorization with Foundation Models](https://arxiv.org/abs/2612.38176)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yuxin Zhao, Zihao Zhu, Zhiheng Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In cel animation, line art colorization fills each line-enclosed segment with a single palette color, still largely by hand with paint bucket tools. Recent methods automate this process by matching segments between colorized reference and target frames with frozen foundation models, but we identify two opportunities for more efficient adaptation. First, color-guide lines, a production convention absent from natural images, are learned implicitly from raw line art, often requiring more data than early-stage production can provide. Second, although frozen features already provide general correspondence, existing methods train a heavy U-Net from scratch to learn line art priors. We thus propose LACo, a data-efficient framework whose lightweight adapter supplies these task-specific priors to frozen DINOv2 and Stable Diffusion features: the Line-Color Prior Module (LCPM) encodes segment types indicated by color-guide lines as an inductive bias for data-efficient learning, and the Spatial Prior Module (SPM) restores fine spatial details. Even with identical foundation features, our adapter outperforms DACoN with only about 2% of its trainable parameters, and LACo matches the fully trained DACoN using 10% of the training data on both synthetic and industrial animation. Code is available at this https URL

---


### 214. [An EEG foundation model trained on 250,000 hours of clinical recordings from a single epilepsy center](https://arxiv.org/abs/2612.38557)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Maximilian Kalcher, Mario Tachikawa, Murezi Capaul 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Electroencephalography (EEG) is central to diagnosing epilepsy and other neurological diseases, yet laborious to read and only moderately reproducible between experts. Foundation models could ease this burden by learning one representation reusable across many clinical tasks. Existing models, however, are limited in pretraining scale, rely on EEG-specific architectures and are often evaluated on data seen in pretraining. We pretrained a generic hierarchical vision transformer (EPI-250K), without EEG-specific tokenizers, by joint-embedding prediction on about 250,000 hours of clinical EEG from 8,352 patients at one epilepsy center, to our knowledge the largest single-site EEG pretraining corpus. Montages were reduced to six regional averages, each encoded separately and located by scalp coordinates. EPI-300K added 50,000 hours of generated paroxysmal EEG. Both models were evaluated frozen against five open foundation models on 21 public tasks unseen in pretraining. Both models exceeded the strongest comparator REVE in mean balanced accuracy (0.531 and 0.533 vs 0.528), and together had the highest AUROC on 5/9 clinical tasks, most clearly for Parkinson disease (0.802 vs 0.772). EPI-250K retained 93% of full-montage accuracy with one electrode (REVE 90%), and both models encoded less patient identity (0.59 and 0.62 vs 0.92). Generated data improved seizure discrimination (AUROC +0.053, P=0.001) as much as oversampling the real events from which they were generated. A generic transformer pretrained at single-site scale is competitive with specialized multi-site EEG models and generalizes across institutions. Raising the share of rare paroxysmal events in pretraining strengthens their encoding. The representation is a plausible basis for epilepsy diagnosis, seizure annotation and prognosis in neurodegenerative disease. We release the weights, evaluation framework and preprocessing tools.

---


### 215. [Controlled Property Editing in Time-Series Foundation Model Representations](https://arxiv.org/abs/2612.38801)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Alessandro Pagani, Marco Cominelli, Liying Han 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Time-series foundation models can produce accurate forecasts without revealing whether interpretable temporal attributes are accessible to controlled intervention. We study this question through Property Editing in Time-Series Foundation Model Representations (PETS-FMR): dominant frequency in synthetic sinusoids and heart rate in synthetic electrocardiograms (ECGs). A decoder-conditioned $\beta$-variational autoencoder reconstructs a frozen model's hidden state from a continuous residual code and categorical conditioning embeddings. Replacing the rate embedding while retaining the residual code provides a mechanism for controlling the downstream output rate. Results from controlled experiments are presented with Chronos-2, TimesFM, and Sundial. Sinusoidal frequency transitions produce mean shifts close to the expected value across all three models. Similarly for synthetic ECGs, Chronos-2 and TimesFM produce the expected heart-rate shifts in beats per minute (BPM). Frequency probes on Chronos-2 recover the rate label from original and reconstructed hidden states with near-perfect accuracy, while the evaluated residual-code probe performs near chance. Together, these results support representation editing as a diagnostic of rate controllability, while distinguishing decodability from intervention effects and identifying the limits of synthetic, discrete-rate evaluation.

---


### 216. [Securing Agentic AI with OS-Level Intent-Driven Capabilities](https://arxiv.org/abs/2612.38895)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Miguel Lourenço, Matthias Neugschwandtner, Nuno Santos 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI agents are increasingly deployed to perform complex real-world tasks, enabling unprecedented levels of automation and flexibility. However, this emerging paradigm challenges existing system-level security models, which were designed around static and identity-based authorization. Such authorization mechanisms are poorly suited to AI agents, whose resource needs can vary substantially depending on the agent's task and external environment. This mismatch has introduced a new class of security vulnerabilities, including indirect prompt injection and poisoned agent skills, which can lead to unauthorized actions such as data exfiltration and remote code execution. In this vision paper, we argue that securing agentic AI systems requires rethinking authorization at the operating-system boundary. We propose "intent-driven capabilities", a new authorization abstraction that dynamically derives task-specific resource bounds from the user's prompt and enforces least-privilege access. This approach provides a natural security foundation for next-generation agentic sandboxes.

---


### 217. [BabelTox: A Multilingual Benchmark of Tool-Poisoning Defenses and Where They Fail](https://arxiv.org/abs/2612.39352)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Aravind S, Harsh Kasyap  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language model agents choose tools by reading publisher-written descriptions in any language; tool poisoning hides an instruction in one so that the agent harms its user. Because checks are normally built in English, a defense can first normalize the description: a language model, the normalizer, translates it, a checker reads the translation, and the agent receives the original. The checker and the agent, therefore, read different texts. A note appended to the description for the normalizer removes the instruction from the checker's text, not the agent's. On realistic payloads from two seeds, the instruction's key tokens are absent from 29 of 30 translations, compared to 0 of 30 without the note, and from all 96 English and Hindi translations of 16 new seeds frozen before evaluation. It also works on summarization and redaction, and in replays of payloads with explicit tags across six model families, agents still follow the instructions. We measure this pipeline, from the published description to the agent's actions, with BabelTox, a benchmark spanning six languages, their romanized and code-mixed forms, and 26 agent models. The class of a defense, not the language, determines its catch rate in four of our five seeds, and code-mixing has no consistent effect, so a multilingual defense rests on its normalizer. Of three mitigations (also checking the original, serving the checked text, or a translation engine that ignores instructions), checking both texts recovers most lost detections, not all. We release the corpus, harness, and procedure.

---


### 218. [AlignDet: Adaptive Geometric Alignment for High-IoU Object Detection](https://arxiv.org/abs/2612.39426)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yihao Yang, Shuxiao Li  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-precision object localization remains challenging for two-stage detectors: on MS COCO, a 12-epoch Cascade R-CNN baseline reaches 57.0% AP50 but only 41.4% AP75, reflecting a persistent gap under strict localization criteria. We attribute this bottleneck to two structural limitations: (i) cross-scale feature misalignment in the detection neck, where element-wise fusion cannot reconcile mismatched semantic abstraction and spatial localization demands across object scales; and (ii) scale-insensitive cascade heads that apply a single regression pathway to all proposals regardless of scale or geometry. To address these limitations, we propose AlignDet, a two-stage detector coupling an attention-enhanced feature pyramid with a scale-adaptive cascade head. An adaptive parallel attention network (APAN) integrates parallel channel-spatial attention to recalibrate cross-scale feature fusion, enhancing spatial localization fidelity while preserving semantic richness. A cascade experts refinement head (CERHead) replaces the final-stage regressor with a dynamic mixture-of-experts module, where a lightweight gating network routes each proposal to a specialized expert branch for scale-adaptive bounding-box refinement, and a mean-probability load-balancing loss prevents expert collapse. Experiments on MS COCO, PASCAL VOC, and DIOR show consistent gains under the 12-epoch (1x) schedule: on COCO val2017, AlignDet achieves 43.6% AP and 48.1% AP75, outperforming the baseline (38.2% AP, 41.4% AP75) by +5.4 AP and +6.7 AP75, with +11.3 APL; it also improves PASCAL VOC mAP from 77.5% to 80.5% and DIOR AP50 from 77.8% to 82.3%. Ablations, including a capacity-matched control and scale-wise error analysis, indicate these gains stem from scale-adaptive feature alignment and localization refinement rather than increased model capacity alone.

---


### 219. [Upside-Down Craters and Inverted Mountains: A Light-from-Above Prior in Monocular Depth Foundation Models](https://arxiv.org/abs/2612.39485)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Mehran Tarif, Fatemeh Moradi, Mohammadhossein Homaei 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A crater lit from one side looks like a dome lit from the other. Humans resolve this ambiguity by assuming that light comes from above. We show that many monocular depth foundation models behave as if they made the same assumption, and that this has a practical cost. Maps and orthophotos are shown north up, so at northern latitudes the Sun is near the bottom of the image, and some of these models turn ridges into valleys. We use orbital images of Mars and the Moon and aerial images of Earth, where terrain models give the true relief. Each terrain tile is shown to a model in 12 orientations, and we count how often the sign of the predicted relief flips when the light moves from the top of the image to the bottom. The main tests were specified in advance, on sites chosen by written rules before any result was seen. On six new Mars sites, 17 of 21 models show a light-from-above prior. Of those 17, 14 show it again on six lunar sites and 12 on six Swiss sites in colour. Both meet the pre-specified 70%; the Moon falls below it under a Bonferroni correction and Earth under its pre-specified Holm correction. When we render the true terrain and move only the light, all 21 models show the prior on Mars. Turning the terrain under a fixed light also changes predictions, but about equally in both directions. In a post-hoc analysis, a plain 180-degree rotation raises accuracy on the Swiss tiles for 20 of 21 models, by up to 33 points. We release the planetary tiles, the code and all per-image results.

---


### 220. [S1bylSense: Recursive Verifier Improvement with System 1 as Compute Investor](https://arxiv.org/abs/2612.39510)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yifei Xu, Rakshanda Agarwal, Leonardo de Oliveira Nunes 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Verifiers are essential for scaling autonomous agents through reinforcement learning, test-time scaling, data synthesis, and evaluation, yet manually authoring them across open-ended environments does not scale. Generating verifiers without ground truth poses two coupled challenges: grounding proposed verifiers for soundness and expanding coverage to catch hidden failure modes. We formulate verifier grounding as a compute-investment problem and show theoretically that probability calibration and resolution, rather than standalone decision accuracy, govern expected investment return. This motivates deploying a single-pass System 1 (S1) decision model not as a substitute for a System 2 (S2) reasoning model, but as a calibrated compute investor governing S2 grounding. We instantiate this paradigm in S1bylSense, where S1 invests S2 sandbox exploration and verifier revision in uncertain proposals while withholding compute on already sound verifiers. Coupled with iterative adversarial probing to expose new failure modes, S1bylSense performs recursive verifier improvement to build reusable grounded verifier suites without oracle trajectories. Across all six enterprise domains of AutomationBench, S1bylSense outperforms ground-truth-free baselines in discriminativeness and guidance quality and delivers top-tier judgment accuracy on a favorable quality-cost Pareto frontier, with ablations demonstrating the distinct contributions of S1 compute investment and adversarial probing.

---


### 221. [Finding the Zeitgeist in Time Series Foundation Models](https://arxiv.org/abs/2612.39630)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Felix Divo, Paul Rabich, Maurice Kraus 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Time series foundation models (TSFMs) achieve strong zero-shot and transfer performance across diverse tasks, yet their internal representations remain poorly understood. Although sparse autoencoders (SAEs) have emerged as a powerful tool for mechanistic interpretability in language and vision models, this has not yet been established with TSFMs. We conduct the first large-scale exploration of their internal representations using SAEs, uncovering sparse features that align with interpretable temporal patterns. Moving beyond only probing for hypothesized concepts, SAEs cast opaque model internals into disentangled, often monosemantic features. To structure their large latent space, we establish Zeitgeist, an unsupervised method for fully automated characterization of individual latent features. Zeitgeist enables creating a characterizing atlas of activating geometries, captions, frequency, locality, and positional affinity, describing the inner workings of TSFMs. We demonstrate Zeitgeist's generality across 9 TSFMs, spanning 3 architectural families, and provide new insights into their systematic differences in representation structure. Moreover, we show that Zeitgeist's internal representations are not only a tool for interpretability but can also be leveraged for targeted interventions on a TSFM's activations, providing a strong foundation for steering downstream applications.

---


> [!TIP]
> 当前位于：**201-221**（第 5/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-221**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
