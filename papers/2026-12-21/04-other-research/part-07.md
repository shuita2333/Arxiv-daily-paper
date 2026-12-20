# 📦 其他研究 | 2026年12月21日

> 本类共 **333** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**301-333**（第 7/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | **301-333**

---

### 301. [Attention Regulates Resolution, Not Sharpness: A Diffraction Limit for the Softmax Scale](https://arxiv.org/abs/2612.29209)

**<font color=#1a73e8>作者：</font>** Meiying Xue, Yu Wang, Bing Zhou  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Scaled dot-product attention divides its logits by $\sqrt{D}$, chosen to preserve variance at initialization. With gain-free normalized queries and keys, the logits factor exactly into a cosine similarity and an explicit scale $s$, and the canonical choice becomes $s=\sqrt{D}$. Sweeping $s$ with all else fixed, we find that the loss-optimal scale does not follow the head dimension. It sits at $s=16$ for 64- and 128-dimensional heads, from 25M to 393M block parameters, across model shapes, contexts of 512 to 8K tokens and vocabularies of 6 to 32K tokens, on text and RNA, with one slight exception, and moves one step sharper by 32K tokens. The canonical scale therefore pays a penalty set by the head dimension: a fifth of a percent of the loss at $D=128$ and one percent at $D=64$, still paid at 864M block parameters, and four to five times larger at 32K tokens. Under $\sqrt{D}$, a wide network with large heads beats a deep one with small heads by 2.2 times the gap between them at the optimal scale, so comparisons across head sizes mix a scale artifact into architectural capacity. Learned global, per-layer or per-head scales do not beat the fixed value; learnable per-channel gains absorb the scale and remove the penalty, so we recommend gain-free normalization. To read where a model sits, we divide the top-key logit margin by $\ln N$, the threshold at which one key takes half the attention against $N$ equal competitors, known from normalized-softmax classification; we call it the diffraction limit. This ratio, the resolution, reads 1.00 to 1.08 at 24 text optima. Where the scale itself moves, with context or under learned gains, the margin stays near the threshold: the optimum is fixed more nearly in resolution than in sharpness, a regularity we measure and do not derive. Setting $s=16$ removes a sweep and makes the head dimension a nearly free choice between 64 and 128 at 2K tokens.

---


### 302. [AKAGO: Mapping infant sensorimotor experience with a single RGB-D smartphone](https://arxiv.org/abs/2612.29213)

**<font color=#1a73e8>作者：</font>** Hoshinori Kanazawa  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> As an infant moves, skin contact, muscle length and the visual scene change together. Recording these changes together during everyday movement in natural environments is difficult. AKAGO enables such recording with colour and depth images from a single smartphone, without markers or sensors on the infant. From these images, AKAGO reconstructs the infant's body as an individual body surface and a musculoskeletal model, together with tracked objects and an optional scan of the room. The reconstruction gives contact on the body surface, the lengths of 162 muscles and a virtual view from the head on one time axis. These quantities describe physical conditions relevant to the infant's touch, proprioception and vision. Reconstructed joint positions agreed with concurrent multi-view markerless motion capture to within a few centimetres, and the virtual view was compared with images from a head-mounted camera. The quantified sensorimotor record allows recurring infant behaviours to be retrieved without defining them in advance. Because nothing is attached to the infant, AKAGO could be used at home, in hospital and in other natural environments, and may support developmental research and clinical practice.

---


### 303. [MisLocus: A single-cell imaging benchmark for protein mislocalization](https://arxiv.org/abs/2612.29218)

**<font color=#1a73e8>作者：</font>** Johan Fredin Haslum, Alán F. Muñoz, Cihan Ruan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Genetic variants that alter the location of proteins within cells can disrupt protein function and contribute to disease. Microscopy can detect protein mislocalization, but benchmarking image representations for automated detection requires data for reference (healthy) proteins and their variants, with replicates that separate biological signal from technical variation. We introduce MisLocus, a single-cell imaging benchmark for variant-induced protein mislocalization. It contains approximately 3.3 million single-cell images, covering 250 reference proteins and 1,291 variants, with experimental replicates spanning imaging wells, plates, and batches. We evaluate 19 image representations from five model families (CellProfiler, Cytoself, SubCell, MorphEM, and DINOv3), including handcrafted features, pretrained representations, and models retrained or fine-tuned on MisLocus, alongside four intensity and cell-count baselines. We assess representations along three complementary axes: detecting variant-induced mislocalizations, testing agreement between mislocalization scores and clinical pathogenicity, and organizing reference proteins by annotated subcellular localization. We find that no single representation dominates all evaluation axes. When a supervised classifier is trained for each reference-variant pair, all image representations achieve similar agreement with expert visual mislocalization annotations and clinical variant classifications. However, when evaluated directly in embedding space without classifier training (via nearest-neighbor retrieval), representations diverge sharply: a SubCell model fine-tuned on MisLocus best aligns with expert and clinical labels and best organizes proteins by subcellular localization. MisLocus establishes a controlled and reproducible framework for benchmarking how well single-cell microscopy representations detect protein mislocalization.

---


### 304. [Learning to Bargain Through an Allocation-Sensitive Value Bridge](https://arxiv.org/abs/2612.29219)

**<font color=#1a73e8>作者：</font>** Mazen Hamid, Jeremy Kedziora  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Learning to bargain within a larger sequential decision problem requires agents to identify which exchanges to make and which proposals others will accept. When the value of an exchange is endogenous to the surrounding task, agents face sparse and high variance reward signals during bargaining. We introduce a hierarchical reinforcement-learning framework that addresses this by learning an allocation-sensitive value bridge that provides immediate post-bargaining feedback without prescribing agent behavior or relying on negotiation demonstrations. We test this framework in a four-player variant of the board game Settlers of Catan with two independently seeded self-play league runs. Our experiments demonstrate that agents trained with the value bridge win more often against common opponents, reach agreement more often, and rely more on negotiated player exchange. This performance improvement is attributable to gains in bargainer ability. Ablations show that without the value bridge the bargainer loses selectivity, performs no better than a random bargainer, and the complete agent wins well below par. These results show that economically recognizable bargaining behavior can emerge from task-oriented self-play using a learned interface between negotiation and long-horizon control.

---


### 305. [WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence](https://arxiv.org/abs/2612.29238)

**<font color=#1a73e8>作者：</font>** Juanxi Tian, Jiadong Hou, Xin Lin 等 17 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World generation aims to synthesize persistent worlds whose states endure across viewpoints and time, evolve under physically plausible dynamics, and respond faithfully to camera and action control. Yet video synthesis, camera-conditioned video generation, explicit 3D and 4D generation, and interactive world models are evaluated with different tasks, interfaces, and metrics, obscuring whether visual quality reflects a consistent world. We present WorldAtlas, a unified benchmark with 5,000 core image-conditioned world specifications, 960 duration-specific memory inputs, and 4,961 evaluator-side reference videos. A shared next-state protocol maps each specification to a model's native interface, records unsupported controls, and evaluates all outputs as videos, enabling capability-level comparison across paradigms. WorldAtlas measures generative quality, spatiotemporal consistency, physical plausibility, and controllability, with additional long-horizon revisitation tests for memory. We audit metrics for discriminative power, robustness, redundancy, and agreement with human judgments, and introduce complementary measures where existing metrics leave gaps. Across 44 models/variants and 113 leaderboard runs, we find a recurring tension between perceptual fidelity and world consistency: strong visual quality often accompanies weak camera control or implausible dynamics. Interactive rollouts can remain locally smooth while losing action fidelity and scene recoverability. Among 19 models evaluated at both 30 and 60 seconds, strict action accuracy decreases for 18 and rendering recovery for 17. WorldAtlas reframes progress toward world intelligence as reconciling open-ended generation with the physical and causal constraints of a persistent world.

---


### 306. [Training Recipes Leak Through Behavioral Fingerprints in Text-to-Image Diffusion Models](https://arxiv.org/abs/2612.29242)

**<font color=#1a73e8>作者：</font>** Shovon Paul, Xiali Hei  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A deployed text-to-image diffusion model exposes generated images while keeping its fine-tuning procedure hidden. Training choices such as LoRA rank and scaling, learning rate, batch size, and training steps therefore appear inaccessible to a black-box user. We show that generated images can nevertheless reveal these choices. We present the first systematic study of whether fine-tuning hyperparameters of text-to-image diffusion models can be inferred from generated images alone. Given only black-box query access, we probe a target model with a fixed set of prompts and summarize its generations into a behavioral fingerprint using semantic, perceptual, and low-level image statistics. We then train predictors on fingerprints from shadow models with known recipes to infer the target model's hidden hyperparameters. Across 297 LoRA models, we recover five of six varied hyperparameters at rates significantly above chance. LoRA rank leaves the strongest fingerprint: we recover it with 85.4% exact accuracy and 100% accuracy within one grid step. When we consider all six predictions jointly, we recover the complete recipe exactly in 9.8% of cases, compared with a 0.21% uniform-chance baseline, a 48-fold increase over chance. We continue to recover rank significantly above chance across changes in model architecture, base-model weights, and fine-tuning data, and we find that controlling for adapter drift does not remove the signal. We also recover rank using only 96 generated images and continue to detect its fingerprint under substantial output perturbations. In contrast, LoRA dropout exhibits weak and classifier-dependent evidence of recovery. These results show that fine-tuning leaves persistent but uneven behavioral fingerprints in generated images, allowing black-box outputs to reveal parts of an otherwise hidden training recipe.

---


### 307. [Generative Verification of Evolving Code States for Early Feedback and RL Rewards](https://arxiv.org/abs/2612.29253)

**<font color=#1a73e8>作者：</font>** Zihan Ma, Taolin Zhang, Jiahao Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Code generation in competitive programming and repository-level engineering is a sequence of decisions over code states: complete programs, ongoing edits, and repository patches. Reinforcement learning with verifiable rewards improves these decisions beyond demonstrations when the policy gets reliable feedback before acting. At scale, short test prefixes leave candidates tied, deeper suites incur long latency tails, intermediate edits lack runnable entry points, and querying frontier models at every step is too costly. We turn this missing feedback into a reusable signal with CodeVerifier, a generative verifier that judges code states before final testing, outputting a rationale, repair-relevant line regions, and a verdict. Execution outcomes show whether a state succeeds, and successful repairs show where a failed state must change; a two-stage procedure projects this evidence into structured targets and optimizes verdicts and regions with separate field-wise signals. CodeVerifier beats size-matched prompting judges by 3.2 points, exceeds near-scale scalar reward models by over 12 points, and surpasses its 397B teacher at 9B. On LiveCodeBench residual errors, one 9B judgment matches eight extra tests; on the hardest TACO slice, matched-recall execution is 6.5x slower even with idealized 64-way parallelism. Used as a reward, it improves candidate selection, distinguishes successful edits, and raises final task success, filling the feedback vacuum and replacing repeated executions.

---


### 308. [Preserving Decisions, Not Gradients: Boundary-Margin Functional Memory for Replay-Free Continual Medical Image Segmentation](https://arxiv.org/abs/2612.29278)

**<font color=#1a73e8>作者：</font>** Nishi Kanta Paul, Md Shihabul Islam Shovo, Ciro Russo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Segmentation models updated across hospitals or scanner vendors must learn each new labeled domain after earlier training images are no longer accessible. Replay-free continual learning preserves parameter importance, gradient subspaces or outputs, but none of these bounds how many previous segmentation decisions an update can change. We preserve the decision itself, at anatomical boundaries where small logit changes move a contour. For a frozen feature extractor with an affine head, BOUND-CL keeps a Frequent Directions sketch of pairwise margin-normalized sensitivities from ground-truth boundary bands, which bounds the fraction of stored reference predictions that an update can change. We show that such a bound must be invariant to transformations that change no prediction, namely positive rescaling and common shifts of the class logits, and derive a closed-form invariant certificate that keeps adaptation a convex second-order cone program, remains feasible at every stage and excludes degenerate heads. On two vendor orders of M&Ms cardiac MRI, BOUND-CL lowers the previous-vendor boundary negative-flip rate from 4.2% to 3.3% relative to a matched boundary Jacobian memory at equal new-vendor Dice, using 76 KB; the reverse order is not statistically resolved. Over six prostate MRI sites in three orders, it reduces average forgetting from 8.5 Dice points under fine-tuning to 2.6, against 3.9 for the boundary Jacobian, while replay of stored patients remains stronger. Realized disagreement followed the requested allowance, and held-out violations of the certificate were rare and small.

---


### 309. [PhysPony: Physics-Aware Global Horse Motion Reconstruction from In-the-Wild Videos](https://arxiv.org/abs/2612.29285)

**<font color=#1a73e8>作者：</font>** Yiming Huang, Siyu Li, Qiao Feng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing quadruped motion from in-the-wild videos is vital for understanding animal behavior and advancing legged robot learning. However, this task remains highly challenging due to the inherent ambiguity of monocular visual cues. Existing methods primarily focus on per-frame pose recovery in camera space while neglecting global trajectory modeling, often resulting in limb ambiguity, inconsistent gait patterns, and physically implausible foot contacts. To this end, we present PhysPony, a framework that unifies global trajectory estimation, local articulation reasoning, and physics-based motion refinement for horses. PhysPony combines feedforward global trajectory estimation and local articulation reconstruction with per-sequence physics-based test-time refinement via an hSMAL template-based simulation agent guided by a mocap-pretrained tracking policy. Together, these components enable globally coherent motion with improved physical consistency and contact stability from in-the-wild videos. Extensive experiments on PASCAL, AnimalMotion, and PFERD datasets demonstrate that PhysPony substantially outperforms prior approaches in both trajectory coherence and physical plausibility. To our knowledge, PhysPony is the first framework to integrate global trajectory reconstruction and physics-based refinement for horse motion reconstruction from in-the-wild videos. The code is released at this https URL.

---


### 310. [Executable contracts and version selection govern capability retention in artificial intelligence agents](https://arxiv.org/abs/2612.29296)

**<font color=#1a73e8>作者：</font>** Tianyi Yu, Lilin Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence agents handing over scientific control software across isolated sessions can archive every revision yet still lose verified physical capability. Built atop OmniForge, we formalize TENET, an executable-contract framework that binds each transferable program to a typed six-tuple record, decouples computational identity from qualification authority via orthogonal cryptographic hashes, and enforces deployment selection and rollback gating. Across 1,753 frozen programs and 1,358,528 simulated robot-arm replays, catalogue filtering alone left only 1 of 1,824 targets uninterrupted across five generations despite 246 passes at both endpoints. Uniform eight-target validation selection on frozen archives narrowed TENET's extended-model lead over a tool graph from 33.07 to 4.69 percentage points, while per-handover continuity gating cut mid-lineage losses from 419 to 7 across 3,770 endpoint-passing tasks. Orthogonalizing operating cues reversed dispatch gains, and three additional engineering workloads verify provenance invalidation and applicability refusal while demarcating formal governance from physical modelling competence.

---


### 311. [PluribusBench: Can AI Agents Competently Represent Your Interests in Multi-Party Negotiations?](https://arxiv.org/abs/2612.29306)

**<font color=#1a73e8>作者：</font>** Alan Zhu, Joseph E. Gonzalez  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> LM agents will soon be tasked with advancing their user's interests against those of others, such as in scheduling, sales, or even diplomacy. However, most existing evaluations of agents in mixed-motive environments focus on collective outcomes or involve at most a few parties. We introduce PluribusBench, a suite of six consensus-building environments in which up to 20 agents with different preferences negotiate in real-time to reach consensus. Evaluating six LMs across 3,600 games, we find that agents are not competent at representing user interests. Agents prompted to maximize reward can be exploited by strategically prompted agents that achieve up to 76% higher reward. Moreover, agents do not truly understand strategic prompts: when all agents are strategically prompted, global reward collapses by up to 84%. Further analysis including more prompts reveals sensitivity to framing and a bias toward early proposals that can be exploited by non-AI programmatic agents. While more recent models appear more robust, older "weaker" models still beat them in some settings. Finally, we explore mechanisms and self-play prompt optimization for mitigating these failures. We release all logs, comprising over 700,000 agent actions and 89M generated tokens.

---


### 312. [Unveiling Depression on Social Media: Active Learning with Human-in-the-Loop Labeling for Mental Health Data Annotation and Analysis](https://arxiv.org/abs/2612.29307)

**<font color=#1a73e8>作者：</font>** Mohsinul Kabir, Faria Binte Kader, Nafisa Hossain Nujat 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Progress in mental health research remains constrained by the accessibility of adequate, high-quality data. Annotating mental health data requires a lot of resources and expert monitoring. In this study, we explore the utility of active learning with Human-in-the-Loop labeling approach to reduce the annotation task for identifying signs of depression in people's social media posts. The data for this study was collected from the #WorldMentalHealthDay trend on Twitter, which is a popular mental health campaign to raise awareness of mental illness across the global population. From the pool of unlabeled data, we initially labeled a small portion of data to train an LSTM model with GloVe embedding; thereafter, the entire pool was labeled using uncertainty sampling, labeling the least confident data in each cycle. Along with the methodology, we present a high-quality dataset of 3659 samples, with a notable proportion of 22% of tweets indicating symptoms of depression. We also analyze the language usage of depressed and non-depressed individuals on social media by dissecting the semantic structure of tweets. The quality of the dataset was validated by establishing strong baseline results with state-of-the-art models and word-embedding techniques. The dataset and models for this study have been made publicly available.

---


### 313. [ReAdam: Reformulating Adam for Low-bit Quantization](https://arxiv.org/abs/2612.29311)

**<font color=#1a73e8>作者：</font>** Darshan Prabhu, Dan Jurafsky, Preethi Jyothi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Adaptive optimizers like Adam are very effective for model training, adaptively adjusting the learning rate for each learnable parameter using first- and second-order gradient statistics. However, storing these moments substantially increases the memory footprint. Existing memory-efficient optimizers aim at preserving Adam's optimizer state representation and quantizing the first- and second-order moments independently. However, these raw moments are unbounded and prone to outliers, thus requiring more elaborate and memory-intensive quantization schemes. We pose a different question: instead of improving how Adam's existing optimizer state can be quantized, can the optimizer state itself be reparameterized to be more amenable to quantization? To this end, we derive a new scale-normalized reformulation of Adam in ReAdam by separating the optimizer state into (i) a gradient scale and (ii) a normalized quantity corresponding directly to Adam's effective update. We establish that the square root of the second moment is a particularly effective choice for the scale. ReAdam is an equivalent reformulation of Adam using these two new optimizer coordinates, that are much more compression-friendly compared to the raw moments of Adam. ReAdam performs on par with existing low-bit optimizers across multiple benchmarks and modalities (text, speech, and vision), while also reducing optimizer-state memory usage by 5.3% (relative). Code for ReAdam is available here: this https URL.

---


### 314. [CloudWeaver: Generative 3D Cloud Reconstruction from a Single Satellite Image](https://arxiv.org/abs/2612.29328)

**<font color=#1a73e8>作者：</font>** Paul Borne Pons, Kara D. Lamb, Mikolaj Czerkawski 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Understanding clouds and their radiative effects requires knowing their three-dimensional structure, which remains largely unobserved. Passive satellite imagers provide abundant top-view images, while radar and LiDAR sensors reveal cloud properties only along a 1-pixel wide 2D vertical curtain. Reconstructing dense 3D cloud fields from a single top-view image is under-constrained, leading deterministic models to produce overly smooth, unrealistic predictions. We introduce CloudWeaver, a generative approach that produces diverse, plausible 3D cloud fields from a single satellite image. To overcome the lack of dense 3D ground truth, we train a conditional flow-matching model to generate vertical cloud curtains at arbitrary positions and orientations, supervised by observed radar and LiDAR curtains. At inference, we assemble a full volume by sampling intersecting curtains, enforcing consistency at their intersections, and interpolating the remaining gaps. Experiments on two datasets demonstrate substantial improvements in distributional realism while maintaining competitive pointwise accuracy and strong probabilistic performance. Code and model weights are available.

---


### 315. [Across Six Countries, Many People Feel Understood by AI, Even Though It Misjudges Their Moral Values](https://arxiv.org/abs/2612.29329)

**<font color=#1a73e8>作者：</font>** Danica Dillion, Beth Anne Helgason, Baihui Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Do chatbots predict their users' moral beliefs more accurately when users confide in them more or feel better understood? We surveyed 586 chatbot users in Egypt, India, Kazakhstan, Mexico, Nigeria, and the United States. Across the six samples, 39% to 79% had sought personal advice from a chatbot, and 25% to 56% had told their chatbot something personal they had never told another person. The more often participants confided in their chatbot, the better understood they felt and the better they thought AI advice fit their culture. Although past work finds that AI values most resemble those of Western societies, participants in India felt AI advice fit their culture best and those in the U.S. felt it fit worst. Replies to identical questions varied more across participants' own chatbots than across repeated queries to a model given no personal information, and independent readers judged their chatbots' advice as more personalized. Yet neither feeling understood nor disclosure frequency reliably predicted how well chatbots modeled their users' beliefs. Participants' own chatbots predicted their moral judgments no better than a no-information baseline and less accurately than the average of other participants' answers to each question within the same country sample. Chatbot accuracy was not reliably higher for users who enabled memory or used their chatbot more often or for longer. One possible source of feeling understood is mind perception: participants who saw their chatbot as more capable of feeling (experience) or thinking and planning (agency) trusted it more, felt better understood, and saw AI advice as a better cultural fit. Attributions of at least some capacity for consciousness ranged from 38% (U.S.) to 95% (India). Our findings highlight a gap between the experience of alignment and AI's ability to accurately model human values.

---


### 316. [When does noise sensitivity reveal head-accessible shortcuts?](https://arxiv.org/abs/2612.29343)

**<font color=#1a73e8>作者：</font>** Rajeev Ranjan Dwivedi, Mohammedkaif Mohammedrafiq Kalagond, Vinod K. Kurm  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Can mild input noise reveal which coordinates a frozen vision model uses as shortcuts? We measure the class-conditional change of each pooled representa- tion coordinate and use this score in Noise-based Class-Conditional Sensitivity Pruning (NCSP). The method masks sensitive connections in each row of a linear classifier and refits the unmasked head parameters on clean labeled data. The score directly measures brittleness; interpreting it as a shortcut signal additionally requires nuisance-linked coordinates to be head-accessible, coordinate-aligned, and more probe-sensitive than stable semantic alternatives. Under sub-exponential tails, empirical top-k masks nearly minimize retained sensitivity mass; the constrained refit is convex and norm-controlled; and cross-row conditions yield prediction and KL-stability bounds. The full pipeline raises BAR accuracy from 60.51% to 89.64%, Waterbirds WGA from 63.74% to 79.43%, MetaShift WGA from 69.60% to 86.05%, and FB-CMNIST accuracy at q = 0.99 from 25.5% to 91.9%. Matched controls qualify these gains: clean-data head refitting accounts for a large share of the improvement, sensitivity masks do not uniformly beat random or magnitude-based masks, and a 20-class stress test shows no sensitivity-specific advantage. NCSP is therefore a conditional audit and intervention for a particular representation and probe, not a general guarantee of worst-group performance.

---


### 317. [PACE: Phase-Dispersion-Aware Cache Scheduling for Accelerating Diffusion Models](https://arxiv.org/abs/2612.29356)

**<font color=#1a73e8>作者：</font>** Zhongjing Du, Xuehan Hou, Lei Zhu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feature caching accelerates Diffusion Transformers (DiTs) by reusing or forecasting internal features across denoising steps, but the placement of the few steps that are still fully computed, the cache schedule, is usually set by fixed intervals or by generic feature distances. Both criteria are blind to what is changing in the image and can skip the brief window in which global structure first forms; the resulting errors are never repaired by later steps. We identify this window spectrally: phase-swap and perturbation analyses show that cache-induced structural corruption is carried by the Fourier phase, not the amplitude, of the model's predicted clean signal. Building on this, we propose PACE, a scheduler that calibrates, once per backbone and without training, a phase-dispersion profile measuring how fast the in-band spectral coefficients bend along the trajectory, and places computation anchors at equal quantiles of its cumulative mass. This equal-mass rule is the minimax- and convex-cost-optimal partition of the calibrated profile, is prompt-invariant after normalization, and plugs into reuse- and prediction-based caches with an anchor lookup and no runtime cost. Under identical numbers of function evaluations, PACE improves fidelity to full sampling on FLUX.1-dev, SiT-XL/2, Wan2.1-1.3B, and HunyuanVideo-13B; on video generation it raises PSNR over the strongest baseline, SeaCache, by 6.5-13.6 dB while matching its latency, and it is the only schedule that recovers the motion dynamics of full sampling.

---


### 318. [Understanding Deep One-Class Classification: A Training-Dynamics Viewpoint](https://arxiv.org/abs/2612.29385)

**<font color=#1a73e8>作者：</font>** Puyu Wang, Marcio Monteiro, Dennis Wagner 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep one-class classification (DOCC) maps normal samples toward a fixed center, yet at test time it must distinguish unseen normal and anomalous inputs. How DOCC training shapes representations of inputs that never appear in the training objective remains poorly understood. We study the training dynamics of DOCC under gradient descent and derive a finite-time first-order description of the representation change of an unseen input. We show that its movement is determined by cumulative normal-sample updates transferred through gradient coupling, while the representations of normal training samples are progressively driven toward the center. This analysis identifies two key factors governing the behavior of unseen inputs: their initial separation from the center and the training-induced displacement. These factors explain representative success and failure cases for both unseen normal and anomalous inputs and yield a sufficient condition for an anomaly to remain detectable after training. We further extend the training-dynamics view to anomaly supervision and explain how labeled anomalies induce additional displacements that can correct anomalies missed by one-class training. Experiments support the predicted representation dynamics, anomaly scores, failure modes, and coupling geometry under Gaussian initialization.

---


### 319. [LatentSurflo: Generative Model of Consistent 3D Surface Flows](https://arxiv.org/abs/2612.29386)

**<font color=#1a73e8>作者：</font>** Antoine Guédon, Nicolas Dufour, Thibaut Loiseau 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce LatentSurflo, a feed-forward model that reconstructs complete and sharp 3D scenes, unseen parts included, from one or more unposed images. LatentSurflo models a distribution over surface distributions via two coupled flow-matching models. First, conditioned on the input images, a latent flow generates a scene latent describing one coherent, plausible 3D scene, resolving geometric uncertainty once at the scene level. Second, conditioned on this latent, a point flow samples any number of 3D points on the encoded surface, avoiding the blur of deterministic decoders and the closing artifacts of implicit level sets. Finally, an image-conditioned generative mesher turns the sampled points into a detailed mesh. Across eight indoor and outdoor benchmarks from 1 to 16 views, LatentSurflo surpasses all global and scene-completion methods in accuracy and surface sharpness while substantially outperforming per-view pointmap models in completeness.

---


### 320. [Measurement Is Not Enough: Causal Verification of Agentic AI Responsibility](https://arxiv.org/abs/2612.29395)

**<font color=#1a73e8>作者：</font>** Sebastian Benthall  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agentic AI acts autonomously in the world on behalf of users, and thus raises principal-agent problems, which the legal system addresses through duties of loyalty and care. Corresponding proposals to govern agentic AI work only if loyalty and care can be verified by an external auditor. We ask under what conditions an external verifier can determine that an agentic AI system is loyal or careful. We model the system, its user, and its environment as a structural causal model and define loyalty and care as properties of interventional distributions on the model. Our analysis shows what a verifier must know to identify these properties. We show that observations of the deployed system are not enough, even with unlimited data, and that a user's own observations are insufficient. When there is a lack of overlap in realized variables under alternate deployments, additional knowledge about harness or world mechanisms is needed for verification. We illustrate the results with a chatbot that fails a user in crisis and a harness that inserts advertising into an otherwise loyal model's recommendations.

---


### 321. [Teaming Without Capitulation: Measuring How Human-AI Teams Co-Adapt](https://arxiv.org/abs/2612.29398)

**<font color=#1a73e8>作者：</font>** Matthew Gombolay  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A long-standing goal of human--machine teaming is a team that performs better than its best member. Yet, a meta-analysis of 106 experiments found that human--AI teams, on average, outperform the human alone (Hedges' g = 0.64) while underperforming the better of the human and the AI (g = -0.23). We propose a novel mathematical framework for human--machine teaming in which co-adaptation itself can make teaming hard. We model a team as two partners who each adapt to the other through a mental model of the other. We build on a decomposition of game dynamics from the study of learning in multi-agent systems. Our key insight is that the team's joint update splits into a pull toward equilibrium and a curl, a rotation that appears when the two mental models disagree, even when both partners share the goal. Misaligned goals also create curl when the partners' models of the task let their actions interact. When the disagreement is large enough, the curl turns the team around its equilibrium on every round, and with large enough steps the team spirals outward. We show that settling, model repair, and continued responsiveness are distinct properties of a team. We derive a correction that the robot alone applies, which lets the team settle at larger step sizes under stated conditions without changing either partner's model. We also construct two teams whose object settles at the same final position, one in which both partners keep adapting and one in which the human holds a fixed push. These results motivate evaluating how a team adapted alongside its task performance. We propose a model-dependent teaming index and call for experiments that test whether the model describes how people and agents adapt. Connections to over-reliance, sycophancy, and algorithm aversion, the tendency to abandon an algorithm after seeing the algorithm err, remain hypotheses rather than explanations of prior findings.

---


### 322. [Curse of Corpus: Do Models Reason Beyond Counting and Composition?](https://arxiv.org/abs/2612.29403)

**<font color=#1a73e8>作者：</font>** Subrata Ashe, Thomas Rochman, Naren Nallapareddy 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Process reward models are often evaluated with step-level AUROC, computed per corpus or averaged over corpora. Under the absorbing-label convention, which marks the first incorrect step and every later step as incorrect, this number can reward a verifier that reads no reasoning but knows where a step sits in a solution. Pooled over several corpora, it also rewards knowing which corpus a step came from. Because AUROC is an average over pairs of steps, both shortcuts can be measured exactly. On our held-out set under absorbing labels, 93.84% of the pairs compare steps from different corpora, and a scorer that reads no text and knows only the corpus, fit on a separate split, reaches pooled AUROC 0.9228, against 0.9151 for a fine-tuned 31B verifier. Imposing absorbing labels on otherwise identical data raises the AUROC of a position-only score by as much as 0.3124. We propose A[hazard], a family of first-error metrics whose headline form keeps each solution only up to its first error and compares that error only with correct steps from the same corpus, at the same position, in solutions of the same length. Any scorer built from corpus, position and length then scores exactly 0.5, while two trained verifiers keep 0.7723 and 0.7304. In a pre-specified best-of-8 test, graded only by final answers, 19 pairs of scorers differ clearly in how often they pick a correct solution. The headline agrees with the test on 18 of these pairs, and pooled AUROC on at most 13. AUROC averaged over corpora agrees on all 19 with native labels but on as few as 11 with absorbing labels, while the headline is the same under either labeling.

---


### 323. [Minimal Front-Door Adjustment Sets: Fast Algorithms for a Generalized Complete Criterion](https://arxiv.org/abs/2612.29405)

**<font color=#1a73e8>作者：</font>** Benito van der Zander, Esfandiar Mohammadi, Maciej Liśkiewicz  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Front-door adjustment identifies causal effects from observational data even when the treatment and the outcome share unobserved confounders. Pearl's front-door criterion gives sufficient, but not necessary, graphical conditions for the validity of the front-door formula. Recently, Wu and Robeva proposed a generalized front-door criterion that admits strictly more front-door adjustment sets. We study its algorithmic aspects and reduce it to d-separation statements.
This yields linear-time algorithms for testing a given set, for finding an adjustment set, and for finding a minimal adjustment set, all under constraints $\bI \subseteq \bZ \subseteq \bR$, an $O(n(n+m))$ algorithm for finding an adjustment set of minimum size, and algorithms enumerating all adjustment sets and all minimal adjustment sets with delay $O(n(n+m))$. In contrast to Pearl's criterion, the generalized criterion is therefore not only more widely applicable, but also algorithmically simpler.
We extend the criterion and all algorithms to CPDAGs, with the same running times, and to MAGs and PAGs, after a preprocessing step that takes time $O(k(n+m))$ for $k$ children of the treatments.
Combined with a recent complete criterion of Freni, Henckel and Weichwald, our results show that the minimal generalized front-door sets are exactly the minimal sets for which the front-door formula identifies the causal effect, in all these graph classes. Hence, our algorithms also find minimal and minimum identifying sets and list all minimal ones.
Our techniques also improve the algorithms for finding a minimum d-separator or covariate adjustment set and for enumerating all minimal ones: our running time and delay time of $O(n(n+m))$ are never worse than the previously known bounds and better for sparse graphs.

---


### 324. [CrowdDirector: Controllable Multi-Human Motion Generation via Sparse Social Coordination](https://arxiv.org/abs/2612.29413)

**<font color=#1a73e8>作者：</font>** Yiming Huang, Wojciech Zielonka, Siwei Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating multi-person motion requires modeling both individual behavior and group-level social coordination. Existing methods either compose pairwise interactions, limiting global coordination, or jointly generate full-body motion, increasing complexity with group size. Our key insight is that social coordination can be modeled jointly in a compact, socially expressive motion space without jointly synthesizing every person's full-body motion. We introduce CrowdDirector, a hierarchical generative framework that separates global social coordination from local body motion. In the first stage, SocialDiT, a social diffusion transformer, alternates temporal and social attention to jointly generate compact root, head, and wrist trajectories for all people, capturing spatial relationships and coarse body activities. It supports individual and scene descriptions for semantic guidance, and incorporates relational commands specifying proximity, gaze, and relative orientation into social attention for explicit group control. To bridge global coordination and local motion synthesis, we extract contextual social latents from SocialDiT that complement the explicit trajectories. Together, these trajectories and latents guide BodyDiT, a shared motion prior that generates expressive full-body motion independently for each person. Experiments on Embody3D demonstrate that CrowdDirector achieves state-of-the-art performance in text-to-motion generation, motion forecasting, and relational control, while scaling to larger crowds and achieving 24.4 FPS for 32-person scenes on a single NVIDIA A100.

---


### 325. [Tokens Where it Matters: Surprise-Driven Adaptive Tokenization for 3D Masked Autoencoding](https://arxiv.org/abs/2612.29421)

**<font color=#1a73e8>作者：</font>** Tommaso Galliena, Austin T. Wang, Angel X. Chang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most 3D point cloud encoders split a point cloud into tokens with fixed geometric priors, such as voxel grids or farthest point sampling, so the number of tokens in a region depends on its size rather than the complexity of its content. In this work, we study how the choice of tokens affects self-supervised learning of 3D scene representations. We propose ATOM (Adaptive TOkens for Masked autoencoders), which learns tokens that adapt to the scene content without labels. A lightweight model learns to predict masked points from their surroundings, and token boundaries are placed where its predictions change, so large uniform surfaces are partitioned into few tokens while detailed regions are split into many. We train a masked autoencoder using independent voxel masking to prevent masked tokens from leaking positional information. We achieve competitive performance on segmentation, visual grounding, and question answering, matching or outperforming other MAE and adaptive tokenization methods while requiring fewer GFLOPs and tokens than existing methods. At its most accurate setting, ATOM uses 5.5x fewer tokens and 5.7x fewer GFLOPs than Volt-B on ScanNet. 3D encoders can thus use far fewer tokens when the tokens follow the scene content.

---


### 326. [Inside a Visual Token: Modeling Bit Dependencies with Walsh Amplitudes](https://arxiv.org/abs/2612.29435)

**<font color=#1a73e8>作者：</font>** Zehao Chen, Guojun Liu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multiplying exact bit marginals can still underestimate the probability of common visual tokens. WalshDeg2 models the bits jointly by reweighting a learned product distribution with squared degree-two Walsh amplitudes and a positive tail. One network pass per context branch supports exact likelihoods and $O(Mk^2)$ sampling for $M$ channels and $k$ bits. On two frozen Imagenette contexts, four channels recover about 74% of the validation NLL gain from independent bits to bit autoregression, versus 28% for a parameter-matched Bernoulli mixture. On frozen BitDance-B and H, the gated eight-channel head generates single images about four times as fast as official 20-step diffusion on an RTX 4090 at a cost of about one ImageNet-1k FID point.

---


### 327. [MEO-WM: Multi-view Efficiency-Oriented World Model for Better Zero-Shot Robotic Planning](https://arxiv.org/abs/2612.29441)

**<font color=#1a73e8>作者：</font>** Yiwei Lyu, Stefano Ambrogio, Ziyun Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Zero-shot robotic planning with latent world models is a promising approach towards enabling manipulation without task-specific training. Existing approaches typically rely on a single camera view, limiting the precision of three-dimensional perception and robustness to occlusion. Extending these models to multiple views can improve planning accuracy, but substantially increases computational cost, making repeated world-model inference prohibitively expensive. In this work, we introduce Multi-view Efficiency-Oriented World Model (MEO-WM), an efficient action-conditioned V-JEPA-based world model that jointly predicts future representations of multiple camera views using a computationally efficient predictor architecture. MEO-WM achieves approximately 6x lower predictor FLOPs than a naive three-view extension of V-JEPA-AC baseline, while requiring 2x less predictor computation than the original single-view V-JEPA-AC. Extensive experiments on both simulated and real-world robotic environments demonstrate that MEO-WM maintains strong planning accuracy and task success rates while reducing inference latency. Furthermore, we introduce Dynamic View Weighting (DVW), which adaptively adjusts the relative contributions of individual views to the planning objective to enable non-greedy, U-shaped manipulation trajectories without explicitly specified intermediate subgoals or hierarchical planning. Together, our results demonstrate that MEO-WM can simultaneously improve planning accuracy, computational efficiency, and task-solving capabilities for zero-shot robotic manipulation.

---


### 328. [Feed-forward Novel View Synthesis using Latent Representations for In-the-Wild Images](https://arxiv.org/abs/2612.29443)

**<font color=#1a73e8>作者：</font>** Jameel Hassan, Vishal M. Patel  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent feed-forward models have shown promise for novel view synthesis (NVS) from unconstrained photo collections. However, existing training setups offer limited coverage of real-world appearance variation, transient occlusion, or diverse source-view configurations, while differences in evaluation protocols complicate comparisons. We introduce the Wild-NVS dataset and benchmark, curated from internet photo collections, with a sampling strategy that constructs source--target view sets using bidirectional covisibility, joint target coverage, and viewpoint diversity. The benchmark provides scene-level splits and fixed evaluation protocols across multiple source-view counts. We also propose Wild-NVS, a feed-forward model that synthesizes target views from latent representations. It combines bottlenecked appearance conditioning with a learned transient prediction head that guides source-feature suppression before decoding. Experiments on Wild-NVS and PhotoTourism demonstrate consistent improvements over existing deterministic feed-forward methods for in-the-wild NVS, with improved appearance modeling and reduced transient artifacts. Our models and dataset will be made public.

---


### 329. [Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring](https://arxiv.org/abs/2612.29444)

**<font color=#1a73e8>作者：</font>** Umair Nawaz, Ufaq Khan, Abdelrahman M. Shaker 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video world models require many expensive neural evaluations along their sampling trajectories. Caching skips some of them, but each approximate output alters the subsequent trajectory, and its error is unobservable precisely when the evaluation is skipped. We introduce the Defect-Adaptive Reanchoring Controller (DARC), a training-free method that uses every fresh evaluation twice: as an anchor for predicting complete model outputs, and as feedback on the forecast it replaces. DARC predicts outputs from recent anchors using latent-state and timestep geometry, calibrates this predictor from pre-call forecast errors, and reanchors once accumulated exposure indicates that further prediction is unreliable. It adds no neural evaluation on skipped steps and leaves the native schedule and solver unchanged. Its routing signal tracks the reuse error more closely than those of prior caches (Spearman $\rho{=}0.95$ against each method's own error, versus at most $0.50$, and $0.61$ against a common error, versus at most $0.36$). Across four world-model families and seven benchmarks, DARC is faster and more energy-efficient than prior caches on every family, reaching 2.4-3.0$\times$ end-to-end speedup with 59-70\% lower energy on the edge-class Jetson AGX Thor and up to 3.8$\times$ across five GPU platforms, with near-reference quality. When all caches are tuned to the same speed, DARC stays closest to the unaccelerated model on all seven benchmarks.

---


### 330. [OctoPhys: Orthogonal Disentanglement of Concurrent Events for Physically Plausible Video Generation](https://arxiv.org/abs/2612.29445)

**<font color=#1a73e8>作者：</font>** Tahira Kazimi, Connor Dunlop, Shubhankar Borse 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent video generation models produce visually compelling videos, yet they often struggle to depict physically plausible dynamics. This challenge becomes more pronounced when multiple physical events unfold simultaneously: models may entangle distinct behaviors, assigning the effects of one event to the objects involved in another. For example, a scene depicting "smoke rising from an incense stick and honey dripping from a spoon" may instead show smoke emerging from the spoon. To address this, we introduce OctoPhys, a novel framework for disentangling concurrent physical events via an orthogonality objective that discourages interference between independent events and an alignment objective that promotes physically plausible dynamics for each event. Our experiments across VideoPhy2, OctoPhysBench, and Physics-IQ, covering both single and multiple physical events, show that OctoPhys substantially improves physical plausibility over the base model and outperforms existing approaches. We also release OctoPhysBench, a benchmark for evaluating the physical plausibility of generated videos depicting multiple concurrent physical events.

---


### 331. [Self-Sparsifying Representations in Joint-Embedding Predictive Architectures](https://arxiv.org/abs/2612.29447)

**<font color=#1a73e8>作者：</font>** Shravan Venkatraman, Abdelrahman Shaker, Rao Muhammad Anwer 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Rectified LpJEPA enables direct control over representation sparsity in joint-embedding predictive architectures (JEPA), yet its performance degrades as representations approach extreme sparsity. We show that much of this degradation is an optimization cost rather than a limit of the sparse code, as aggressive sparsity shrinks gradients and limits early formation of informative features. We therefore introduce S$^2$-JEPA, a self-sparsifying JEPA that paces sparsification from loss curvature and corrects optimization strength from code density, adapting both throughout learning without labels or reference runs. At $\sim 96\%$ sparsity, reference-free S$^2$-JEPA improves frozen encoder and sparse projector accuracy over fixed-sparse training by up to $14.4$ and $14.5$ points, and exceeds its dense counterpart on CIFAR-100 and STL-10, while retaining $97.2\%$ of its accuracy on ImageNet-100. On ImageNet-1K, it improves encoder accuracy by $10.0$ points over fixed-sparse training at the same $95\%$ sparsity, with gains consistent across ResNet and ViT backbones and four optimizers. Pretrained on CIFAR-100, S$^2$-JEPA improves mean transfer accuracy across five datasets by $8.7$ points over fixed-sparse training, matches dense transfer accuracy, and outperforms dense JEPA codes in nearest-neighbor retrieval while using $12\times$ less storage. On the full ImageNet-1K gallery, its codes enable $11.4\times$ faster exact search on CPU and $3.1\times$ faster on GPU, with a $10\times$ smaller index.

---


### 332. [AMoMo: The Future as a Query for World Motion Models](https://arxiv.org/abs/2612.29449)

**<font color=#1a73e8>作者：</font>** Xiaoqian Liang, Hongyuan Chen, Yongshan Zhu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce AMoMo, a world motion model that uses the future as a query to predict contact and the subsequent metric 3D motion from a single RGB image and a language instruction. In one forward pass of a pretrained video diffusion transformer, we aggregate the attention from future tokens to the observed tokens on the image grid and fuse it with instruction-conditioned features from observed frame, without generating any future image. A decoder combines this readout with the observed depth to predict a heatmap and a depth map for each waypoint, and camera geometry lifts them into 3D. We train the decoder jointly with LoRA adapters in the video DiT, using trajectory supervision only. Across seven test sets, AMoMo lowers the average displacement error to 13.8 cm from 24.7 cm for the strongest baseline, and runs in 0.35 s per prediction. The code and data are available at this https URL

---


### 333. [On Post-Hoc Dimensionality Reduction of Text Embeddings](https://arxiv.org/abs/2612.29450)

**<font color=#1a73e8>作者：</font>** Konstantinos Kalyfommatos, Andrianos Michail, Marius Huber 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Text embeddings are a core representation in modern NLP, supporting tasks such as retrieval, clustering, classification, and semantic search. However, embeddings often have hundreds or thousands of dimensions, creating substantial storage and efficiency challenges at scale. In this work, we present a systematic study of post-hoc dimensionality reduction methods across multiple modern embedding backbones, compression ratios, and downstream tasks. As an additional contribution, we introduce GeoPres, a simple and flexible dimensionality reduction method that explicitly preserves spatial geometry in the form of a linear map directly trained to preserve pairwise distances. Our experiments yield both coarse and fine-grained empirical profiles of different post-hoc dimensionality reductions, highlighting their tradeoffs, and shedding light on which tasks are overall more favorable to compressed embeddings. Specifically, we find that our simple method statistically significantly outperforms the others, on average, including in comparisons against more costly and complex non-post-hoc methods. Overall, our study allows to derive practical recommendations for selecting efficient post-hoc dimensionality reduction techniques in text embedding models.

---


> [!TIP]
> 当前位于：**301-333**（第 7/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | **301-333**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
