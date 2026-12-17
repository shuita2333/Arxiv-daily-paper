# 📦 其他研究 | 2026年12月18日

> 本类共 **261** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-261](./part-06.md)

---

### 51. [Surviving the Delay Cliff in Continuous Control RL: When Smooth Open-Loop Smith Prediction Beats Recurrent Policies and Neural Filtering](https://arxiv.org/abs/2612.25689)

**<font color=#1a73e8>作者：</font>** Manu Pareek, Arya Shah, Atul Purohit  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Continuous-control reinforcement learning policies trained without latency can lose most of their return when actions are delayed. Across five MuJoCo locomotion benchmarks, vanilla PPO loses 91% of its return under out-of-distribution delays of three to five steps. Recurrent and action-buffer baselines either generalize poorly to longer delays or sacrifice nominal return. Lightly regularized neural Smith prediction performs well under clean delays but is sensitive to observation noise. We compare open-loop prediction with learned innovation filtering using same-checkpoint and matched-regularization ablations across PPO, TD3, and zero-shot simulator transfer. At a four-step delay and Gaussian observation noise with standard deviation 0.05, matched-regularization open-loop prediction reaches a PPO-normalized interquartile mean return of 0.750, versus 0.380 for lightly regularized open loop. Regularizing policy actions along predictor residuals improves performance under a 25% gravity increase and under delay jitter, with a trade-off in nominal return. Learned filtering shows a narrower benefit: at noise standard deviation 0.10, it raises interquartile mean return from 0.719 to 0.724 on the same residual-coupled checkpoints (one-sided paired Wilcoxon p = 0.040). We derive a directional error-gain bound on action discrepancy and report a negative within-environment association between a rollout-based error-gain proxy and return. The results characterize when regularized open-loop prediction is sufficient and where filtering may help.

---


### 52. [Property-Aware Molecular Representation Learning for Inverse Molecular Design via Conditional Diffusion Prior VAEs](https://arxiv.org/abs/2612.25694)

**<font color=#1a73e8>作者：</font>** Daiki Koge  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Inverse molecular design using molecular generative models aims to generate molecular structures with desired molecular properties. Although existing molecular generative models through latent representation incorporate target property information into conditional generation, the effectiveness of incorporating the target property into latent representation learning remains largely unexplored. Here, we investigate the effectiveness of property-aware molecular latent representation learning for inverse molecular design by introducing a Conditional Diffusion Prior Variational Autoencoder (CDP-VAE). CDP-VAE replaces the conventional Gaussian prior with a property-conditioned diffusion prior and jointly optimizes the encoder, decoder, and conditional prior, thereby encouraging the latent representations to capture property-relevant information about molecular structures. Through comparisons with conventional conditional generative models and ablation models across six physicochemical and bioactivity-related properties, we demonstrate that CDP-VAE improves both conditional generation accuracy and distributional similarity to the test set. Furthermore, probing analyses using Gaussian process regression show that the target property varies more smoothly across the latent space learned by CDP-VAE than across those learned without target property information. These findings highlight the importance of explicitly incorporating target property information into latent representation learning and provide insights into the design of molecular representations for conditional molecular generation.

---


### 53. [CourtNet: From Basketball Broadcast to Tactic Recognition](https://arxiv.org/abs/2612.25695)

**<font color=#1a73e8>作者：</font>** Yirong Hu, Jiayuan Rao, Yu Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing player and ball trajectories from broadcast video provides a spatial representation of basketball games for motion analysis and tactical reasoning. Yet camera changes and occlusions leave incomplete observations of play. In this work, we study two tasks, basketball game state reconstruction (GSR) and tactic recognition, and introduce CourtBench to support their evaluation. Its GSR part pairs broadcast clips with player-ball trajectories across 98 games, while its tactical part assesses recognition of tactics from game states. We propose CourtNet to recover these states and analyze tactical interactions. CourtNet-GSR combines visual reconstruction and trajectory completion to estimate identity-consistent 2D player positions and 3D ball positions, while CourtNet-Tactic uses the recovered trajectories for tactic recognition. For the GSR task, CourtNet-GSR achieves 66.1 GS-HOTA compared with 50.9 for previous baseline. On reconstructed trajectories, CourtNet-Tactic achieves micro-F1 scores of 61.9 for tactical event recognition. Taken together, this work establishes a task-driven foundation for basketball tactical analysis from broadcast video and provides it with strong automatic pipelines.

---


### 54. [K-Morph = K-POS + K-Surf: Korean morphological analysis and generation](https://arxiv.org/abs/2612.25711)

**<font color=#1a73e8>作者：</font>** Jungyeul Park, Won Jun Oh, KyungTae Lim 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present K-Morph, the morphological component of the K-NLP Python library, combining K-POS for morphological analysis and morpheme-level POS tagging with K-Surf for surface generation under the Sejong, KAIST, and Penn Korean annotation schemes. To our knowledge, K-NLP is the first Python library to integrate analysis and generation for all three native representations through a common interface. These schemes differ in morpheme boundaries, grammatical categories, and canonical forms; preserving these distinctions is essential for processing text according to the selected corpus conventions. K-POS constructs analyses through inverse realization rules and a Hangul-letter chart, verifies them by forward generation, and ranks them using contextual features and a fine-tuned Kanana model. K-Surf generates written sentences from tagged or untagged morpheme sequences, using argument evidence and corpus-derived preferences to select lexical realization classes. Exact full-analysis accuracy reaches 94.01\%, 84.67\%, and 89.83\% on Sejong, KAIST, and Penn, respectively. Gold-input generation reaches 99.75\%, 99.74\%, and 98.59\% when supported spelling variants are accepted. The demonstration shows how annotation choices affect morphological analysis and how the resulting representations support text generation and grammatical editing.

---


### 55. [Riemannian Orthogonal Residual Updates with Radial Forgetting for Deep Neural Networks](https://arxiv.org/abs/2612.25721)

**<font color=#1a73e8>作者：</font>** Binghao Ye, Wenjuan Li, Bing Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Residual connections are fundamental to modern deep neural networks, yet their standard additive form merges the module output with the shortcut feature without considering their directional relationship. Repeated accumulation of components parallel to the shortcut feature may introduce directional redundancy and limit the expressive capacity of the network. To address this issue, we propose Riemannian Orthogonal Residual (ROR) with radial forgetting, which jointly regulates newly introduced directions and shortcut information. Specifically, ROR constructs a Riemannian metric from multiscale group-wise magnitude statistics. The metric characterizes feature anisotropy and appropriately defines orthogonality between the module output and the shortcut feature. ROR then retains only the metric-orthogonal component of the module output, enabling each layer to learn richer representations. Furthermore, depth-dependent radial forgetting progressively attenuates the shortcut feature. This preserves training stability while allowing orthogonal updates to induce larger directional changes in deeper layers and reshape the representation more effectively, enhancing the modeling capacity of the network. Our method readily extends to both convolutional and Transformer architectures. Extensive experiments across multiple architectures and datasets demonstrate the effectiveness of our method. For example, on ImageNet-1k, our method achieves 78.33\% top-1 accuracy with ViT-B, outperforming the standard residual connection by 5.06\%.

---


### 56. [Quorum: A Multi-Reference Benchmark for Egocentric Video Captioning](https://arxiv.org/abs/2612.25726)

**<font color=#1a73e8>作者：</font>** Daniel Zhao, Jennifer Chen, Ziyu Li 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Captioned egocentric video has become a major source of training data for robot policies and world models. These captions are now produced by models at scale, so measuring their quality is essential. There is no single correct way to segment or caption a video since event boundaries can be ambiguous, and descriptions can vary in detail. Existing benchmarks typically score against one reference annotation, treating legitimate variation as error. We introduce Quorum, 25 hours of in-the-wild egocentric video from 19 different environments. Ten annotators independently segment and caption each clip from scratch, at two levels of granularity: higher-order goals over all 25 hours, and the hand-object actions that achieve them, over a 10-hour subset. In total, we provide 250 and 100 respective hours of reference annotation from about 7,700 hours of annotation effort. While annotators vary widely over how finely to segment, where to segment, and what content to mention, an audit against the video finds their captions wrong far less often than they differ, so most of this diversity is due to legitimate annotator choice. We introduce segmentation and caption metrics that credit each boundary and each described event by how many annotators agree with it. With a single reference, the choice of annotator changes which of two captions scores higher in a third of cases under our metric. The best models segment goals as well as annotators but fall short in what they describe, misidentifying the action or object two to three times as often. Different models also tend to miss the same events, so scoring models against model-drafted references would likely hide these omissions. To let models be scored against a wide range of human annotation rather than a single or model-drafted reference, we release the multi-reference egocentric video annotations, the evaluation metric, and a leaderboard.

---


### 57. [An evidence-traceable knowledge graph of dengue research cases](https://arxiv.org/abs/2612.25748)

**<font color=#1a73e8>作者：</font>** Xueying Zhang, Yunyi Su, Shuyan Cai 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Transmission assessments of infectious diseases often rely on fragmented epidemiological, laboratory, and vector surveillance evidence with varying certainty. Existing knowledge graphs rarely represent case-level evidence, transmission assessments, and their uncertainties together. We present DRC-KG, a bilingual, evidence-traceable dataset built from 261 dengue research-case articles (138 Chinese from CNKI, 123 English from Web of Science). Using research cases as the organizing unit, we annotated knowledge units from narrative text and 348 tables, mapping them to a domain ontology aligned with BFO, GeoSPARQL, and IDO/IDODEN. We explicitly model transmission relations as identifiable instances retaining reported source-target associations, supporting evidence, and certainty qualifiers from the original studies where available, distinguishing inferred associations from confirmed pathways. DRC-KG contains 213,851 annotation records and 5,082,372 RDF triples, covering 45 countries and regions (1963-2025). Validation yielded 93.91% fact recall, 90.16% fact-level precision, Cohen's $\kappa$ of 0.823, and 96.17% cross-language mapping accuracy. Competency-question tests yielded a 92.5% pass rate using the evidence-aware representation versus 40.0% using simplified SPO. DRC-KG enables evidence-aware retrieval and cross-case comparison.

---


### 58. [PhenoGen: Per-Genotype 4D Plant Generation from Reconstructed Plants](https://arxiv.org/abs/2612.25749)

**<font color=#1a73e8>作者：</font>** Jorge Vazquez, Alejandro Garcia, Zhongjie Ji 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern plant phenotyping focuses on identifying genotypes that optimize yield across different environments. Plant scientists capture plant scans over time and measure traits to assess each genotype, which requires reconstructing the scans to measure traits accurately. However, the available real datasets are limited and lack labels, so synthetic datasets have previously helped fill this gap. But the developmental (4D) labeled data required to tune them is scarce. We introduce PhenoGen, a neuro-symbolic reconstruction approach that obtains procedural descriptors of plants over time, provides a labeled representation of the plant by design, and uses the reconstructed plants to fit a generator per genotype, so new plants of each measured genotype can be generated and grown. PhenoGen reconstructed 1.39 TB of raw data that represent 80 growing plants. We used 60 to fit our generator, and held out the remaining plants for evaluation. We tested our reconstruction on 104 held-out plants from the MaizeField3D dataset, recovering 94% of the leaves (F1 0.916) and measuring leaf length with a median error of 5.4 cm. Our generated plants rank the 20 genotypes on six traits as consistently as one real plant per genotype (Spearman 0.58 vs. 0.51) and preserve the direction of 96% of clear genotype differences, on par with growth curves and learned generators (0.57-0.62), with heritability closest to real plants. They add realistic posture and leaf shape, bringing their scans closer to real plants than other baselines. We also grow each held-out plant again from its first scan. The regrown plant follows its real season as closely as another real plant of its genotype does (0.96 vs. 0.97 in units of real spread). We release the 80-plant 4DMaize dataset in the PhenoFrame representation and our code at this https URL.

---


### 59. [PPOC-LL: Prototype Learning-based Progressive Offset Correction for Landmark Localization in Medical Images](https://arxiv.org/abs/2612.25765)

**<font color=#1a73e8>作者：</font>** Jingxian Xu, Yuhao Huang, Rusi Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate anatomical landmark localization in medical images is essential for quantitative clinical measurements. Although multi-stage refinement offers a promising solution to anatomical ambiguity, achieving accurate and reliable landmark correction with limited computational overhead remains challenging. In this work, we propose PPOC-LL, a prototype learning-based progressive offset correction framework for medical landmark localization. First, we develop a multi-scale dynamic perception strategy that progressively samples landmark-centered patches from shared feature pyramids, enabling coarse-to-fine refinement without repeated global feature extraction. Second, we introduce a similarity-driven prototype learning mechanism that matches local features with learnable landmark-specific prototypes for accurate offset estimation. Third, we incorporate error-aware reliability regularization to encourage consistency between local matching confidence and actual localization errors. Experiments on three datasets demonstrate that PPOC-LL outperforms all evaluated fully supervised methods in terms of mean radial error (MRE), achieving 1.09 mm and 1.43 mm on CE-Test1 and CE-Test2, 7.34 pixels on FHU, and 12.28 pixels on IUGC. These results highlight the effectiveness of PPOC-LL in achieving accurate medical landmark localization while maintaining a compact model architecture.

---


### 60. [HistoRefiner: Environment Reasoning on Cross-Patch Tissue Structures for Histopathology Segmentation Refinement](https://arxiv.org/abs/2612.25778)

**<font color=#1a73e8>作者：</font>** Ying Cao, Bingxue Wang, Yingying Cao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Histopathological tissue segmentation suffers from class confusion due to inter-class similarity and intra-class heterogeneity, while patch-based inference disrupts predicted tissue continuity and limits surrounding tissue context, causing cross-patch inconsistencies. We propose HistoRefiner, a segmenter-agnostic post-hoc framework for structure-level semantic refinement. Specifically, HistoRefiner identifies priority-ordered confusion groups from visual affinity and confusion rates, constructs topology-aware cross-patch structural units through group-specific merging or separation, and refines predictions by combining each unit's intrinsic representation with multi-scale environmental context. Experiments on 11-class pancreatic cancer segmentation demonstrate consistent improvements across six base segmenters on one internal cohort and strong generalization to two external cohorts, with an average Dice gain of 11.77 percentage points on confusable ductal epithelial classes---tumor, pancreatic intraepithelial neoplasia (PanIN), and duct---across the three cohorts. Evaluation on the public TIGER breast cancer benchmark further supports cross-organ applicability.

---


### 61. [Reinforcement Learning for Spatial Decision Making: Methodological Gaps in GIScience and a Research Agenda](https://arxiv.org/abs/2612.25789)

**<font color=#1a73e8>作者：</font>** Ebenezer Afrifa-Yamoah, Stephen Bradshaw, Yaw Kwaafo Awuah-Mensah 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) is increasingly used for spatial decision-making, including navigation, coordination, sensor placement, and resource allocation, but evaluation practices remain underdeveloped. This scoping review synthesises spatial RL research across computer science, robotics, ecology, conservation, water management, forestry, transportation, and GIScience within a common Markov decision process framework. We identify six methodological gaps: spatial state representation, reward specification, evaluation under geographic distribution shift, safety-aware deployment, cross-geography generalisation, and simulation-to-reality transfer. Four small, reproducible simulations (30 independent seeds each) illustrate these gaps; they are didactic and do not rank methods. In one, with the learning algorithm fixed, adding the other agent's position to the state increased two-agent success in a one-lane corridor from 0% to 97%; in another, policies that solved all training configurations of a moving-obstacle task failed partly or completely on held-out rows, depending on state representation. To address the gaps, we propose encoder benchmarks, reward-ablation reporting, a six-step held-out geography protocol, a practitioner flowchart, and a three-level safety maturity framework.

---


### 62. [Lifting with Nothing: Do We Need Complex Architectures for 2D-to-3D Lifting?](https://arxiv.org/abs/2612.25790)

**<font color=#1a73e8>作者：</font>** Irhas Gill, Ravi Garg, Mahalakshmi Sabanayagam 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recovering 3D structure from 2D landmarks without 3D supervision is fundamentally ill-posed. Classical non-rigid reconstruction methods address this ambiguity through explicit structural priors, yet modern neural 2D-to-3D lifting approaches succeed largely without them. This raises a fundamental question: what inductive biases enable neural networks to learn meaningful 3D structure from 2D observations alone? We investigate this question through deep linear networks, showing that depth alone can provide a powerful inductive bias for unsupervised 3D lifting. We relate this behaviour to the spectral properties of both the input 2D landmarks and predicted 3D shapes, connecting the effectiveness of deep linear networks to their implicit low-rank bias. Leveraging these insights, we train a linear model with only 1,785 parameters on Human3.6M and no explicit 3D supervision that outperforms several RGB-based foundation models with billions of parameters, demonstrating exceptional parameter efficiency. We introduce endpoint activated networks, with a retained deep linear core to incorporate limited nonlinearity in improving lifting across more diverse object categories. On PASCAL3D+, these models significantly outperform established nonlinear lifting approaches such as PAUL and even get close to 2DLFM-level performance using a fraction of the parameters. Our findings establish deep linear networks as an effective foundation for parameter-efficient unsupervised 3D lifting, with limited nonlinearity extending their performance when greater expressivity is required.

---


### 63. [Emergent Effective Physics Inside Frozen Neural World Models](https://arxiv.org/abs/2612.25794)

**<font color=#1a73e8>作者：</font>** Teng Cao, Yu Deng, Kristian Kersting  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> If an AI scientist lived inside a frozen world model, what physics would it discover---and could it tell when the simulator was lying? Across five recurrent, Transformer, and diffusion paradigms, we pair an exact Bayesian laboratory with blind scientists. We show that a world model's engineering choices silently become the laws of physics inside its simulated universe. First, finite memory sets a sharp precision floor, while stateless sliding windows carry evicted history through generated pixels---decoupling what is retained from what is usefully forecast. More subtly, imbalanced losses and unscaled diffusion breed silent calibration illusions that hold inside yet shatter in reality; balancing objectives or scaling the sampler rescues transfer whenever uncertainty is learned, whereas deterministic bias resists repair. Most fundamentally, global mixing leaks early signals outside the physical propagation cone that persist across $64\times$ more training data under matched compute. Sparse factorized conduits learn physical wave speed straight from pixels, suppress instantaneous shortcuts, and---under frozen gate swaps---causally rewrite the speed of light discovered by blind scientists.

---


### 64. [CubeSA: Token-Level Sparse Attention for Multimodal Diffusion Transformers](https://arxiv.org/abs/2612.25814)

**<font color=#1a73e8>作者：</font>** Kerry Yi  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Diffusion Transformers (DiTs) with full spatiotemporal attention achieve high-fidelity video and audiovisual generation, yet quadratic cost overlong token sequences dominates inference latency. Because attention weights concentrate on a small fraction of critical tokens, sparse attentionaccelerates generation by skipping negligible query-key pairs. Existing video DiT methods primarily select coarse token blocks; because criticaltokens are scattered across space and time, block selection wastes computation on irrelevant neighbors, misses isolated details, or requires costlyonline permutation. Conversely, selecting individual tokens independently per query yields low arithmetic intensity on GPUs because ungroupedqueries cannot share key-value memory loads, and incurs high per-query scoring cost. We propose CubeSA, a token-level sparse attention frameworkfor pretrained DiTs. CubeSA groups local spatiotemporal queries into cubes sharing a dynamically selected list of individual keys, amortizingkey-value memory traffic and scoring across the cube while evaluating distinct weights per query. Keys are selected online by a low-rank indexercalibrated via layerwise self-distillation without backbone backpropagation. Across joint audiovisual generation, image- and reference-conditionedtasks, and few-step schedules, CubeSA achieves $1.40\text{--}1.63\times$ measured DiT speedups and $+2.7\text{--}5.7$ dB audiovisual PSNR overdynamic BF16 block sparsity, winning 119 of 128 held-out audiovisual clips ($+2.91$ dB, 95% CI $[2.50, 3.31]$).

---


### 65. [Demand-Aware Mixed Resolution Diffusion for Scene Text Image Restoration](https://arxiv.org/abs/2612.25817)

**<font color=#1a73e8>作者：</font>** Hanxing Chi, Zhenyao Wu, Xinyi Wu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Scene Text Image Restoration (STIR) requires faithful background recovery and accurate reconstruction of fine-grained character structures. Text and background exhibit substantially different restoration demands, yet existing diffusion models allocate latent tokens uniformly across the image, limiting representation capacity for structurally complex character regions. To address this issue, we propose Demand-aware Mixed Resolution Diffusion (DMRD), which reallocates latent token density according to spatial restoration demands. DMRD incorporates Overlap-aware Mixed-resolution Attention (OMA) for consistent interaction across heterogeneous token densities and a Coupled Dual-resolution Decoder (CDD) to progressively unify heterogeneous latent representations before image reconstruction, enabling efficient high-fidelity restoration without uniformly increasing token density. Experiments on RealCE, UZ-ST, and WeEdit demonstrate state-of-the-art restoration performance with competitive computational efficiency.

---


### 66. [Turning a disability into an advantage: Zero-effort glycemic authentication for individuals with diabetes](https://arxiv.org/abs/2612.25819)

**<font color=#1a73e8>作者：</font>** Hari Venugopalan, Jun Min Kim, Thomas Screven 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Most research in computer security for people with disabilities focuses on accessibility, making sure that they have the same access to computer systems as people without disabilities. Inevitably, this work results in systems that are almost as secure/usable. Our research asks a different question: Can we make computer systems more secure for people with disabilities then they are for their non-disabled counterparts? Our core hypothesis is that we can take the uniqueness of an individual's disability and turn it into an advantage from a computer security perspective. In this paper, we present Javelin, an authentication system for people living with Type 1 Diabetes. People living with Type 1 Diabetes measure their body's glucose concentration using sensors and inject synthetic insulin using an insulin pump device. These subcutaneous medical devices produce glucose and insulin data that provides a window into human metabolism that usually only the pancreas can observe. Javelin uses this data to generate a fingerprint of the human that we use for authentication. Our results show that this data has enough entropy to identify uniquely all 8.4 million people living with Type 1 Diabetes. We create a model to identify people based on this data that has an accuracy of 93%, while adapting to natural variations in human metabolism, behavior, and often-changing devices. Javelin provides zero-effort authentication by using the medical devices that people already wear automatically, and we demonstrate real-world applicability by integrating Javelin with the Signal app for authentication.

---


### 67. [People selectively humanize AI speakers during speech comprehension](https://arxiv.org/abs/2612.25820)

**<font color=#1a73e8>作者：</font>** Xiaohui Rao, Hanlin Wu, Max S. Dunn 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Listeners often use vocal cues to infer a speaker's identity (e.g., age, gender) and interpret what the speaker says in light of those inferences. As spoken interactions with AI become more common, it remains unclear whether listeners draw on similar expectations when interpreting speech from human and AI speakers and whether they form comparable neural representations of the speakers themselves. To explore this, we recorded electroencephalography from 104 native Mandarin listeners who heard adult- and child-sounding voices describe social and biological experiences congruent or incongruent with the speaker's apparent age. Listeners knew about the source, i.e., which voices were human or AI-generated. Event-related potentials showed comparable congruency effects across sources: social incongruency elicited right frontocentral negativity, and biological incongruency elicited posterior positivity, with no source differences. However, neural patterns reflected the combination of speaker identity and message meaning more strongly for human than for AI speech. More positive societal attitudes toward AI were associated with a smaller human-AI difference. These findings suggest selective humanization: listeners apply expectations about humans to AI speech without necessarily representing speaker and message in the same way as for humans.

---


### 68. [It's the Decoder, Not the Representation: Frozen Generalist Transformers for 3D Medical Segmentation](https://arxiv.org/abs/2612.25821)

**<font color=#1a73e8>作者：</font>** Jayaraman J. Thiagarajan, Rushil Anirudh, Mahima Chaudhary  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In natural images, vision foundation models (FMs) have converged on three observations. A single frozen backbone serves many tasks with light heads, vision transformers (ViTs) perform on par with convolutional networks (CNNs), and a generalist matches domain specialists. 3D medical FMs follow this recipe, but in segmentation the observations have not held. ViT FMs trail CNN FMs, frozen FMs trail nnU-Net trained from scratch, and generalists often trail modality specialists. We show that the decoder rather than the representation is largely responsible. We introduce GRAFF (Grid-Resolved Aggregation of Frozen Features), a decoder for frozen plain ViTs that fuses all tapped depths on one token grid, aggregates context before restoring resolution and reads the shallow depths through per-token linear lifts. It handles tokens of any size and shape and is matched in size to standard decoders. With GRAFF, all three observations hold. On the CNN and the ViT of nnFoundation, which share their corpus and objective, GRAFF reverses the ranking on ten MRI tasks, so that the frozen ViT exceeds the frozen CNN in mean Dice, and closes 47\% to 71\% of the gap to nnU-Net that existing decoders leave. To test whether a stronger representation closes the remaining 3.2 points, we read VoxForge, a recent generalist ViT, with the same decoder, and it comes within 0.4 points of nnU-Net. Read by GRAFF, both frozen generalists outperform modality-specialist FMs on MRI and on CT.

---


### 69. [On Tradies and Durries: Modelling Semantic Shift in New Zealand English Hypocoristics](https://arxiv.org/abs/2612.25822)

**<font color=#1a73e8>作者：</font>** Sidney Wong  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Speaker perception plays a major role in understanding language ideologies and the development of speech communities. However, amidst ongoing digital globalisation, speech communities of non-dominant varieties of English may perceive dominant varieties as a threat to their own linguistic vitality. Focusing on New Zealand English, this study uses hypocoristics as a salient lexical lens to examine whether everyday usage and semantic relations in online communities align with broader perceptions of regional persistence and change. Accordingly, the main contribution of this paper is showing how a salient lexical feature such as hypocoristics can be used to track regional lexical patterns and semantic shifts across georeferenced social media communities. Examining how these dialect-specific forms shift in meaning over time can also inform how researchers build corpora and language technologies for regional varieties.

---


### 70. [RingMo-Embedding: Structured Spatiotemporal Representation Learning for Earth Observation](https://arxiv.org/abs/2612.25836)

**<font color=#1a73e8>作者：</font>** Di Jiang, Chang Ge, Wanxuan Lu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Geospatial embeddings provide reusable representations for Earth observation (EO), but features effective for surface recognition may be insufficient for predicting surface evolution or reconstructing fine spatial structures. Temporal aggregation may entangle persistent properties with gradual, recurring, and rapid changes, while spatial compression can weaken boundary and geometric information. Irregular sampling, missing modalities, and variable observation quality complicate the integration of historical evidence. We present RingMo-Embedding, a unified Earth-state representation learning framework with structured temporal learning and spatial detail preservation. Historical observations are organized into four complementary states: static, trend, periodic, and fast. Distinct temporal inductive biases, quality-aware updates, and future-observation supervision guide state learning from irregular and incomplete multimodal observations. A spatial detail preservation module combines multiscale local features with temporal states through gated fusion and detail-guided upsampling. Together, these mechanisms yield a dense 128-dimensional embedding at 10 m resolution that preserves semantic, spatial, and temporal information. Compared with 13 visual and EO foundation models, RingMo-Embedding achieves the best results on 8 of 15 metrics across classification, segmentation, and forecasting. It also outperforms OlmoEarth v1.3 on 11 of these metrics. Masked-region peak signal-to-noise ratio (PSNR) improves by 4.832 dB over AlphaEarth for 10 m reconstruction and by 6.304 dB over OlmoEarth for 0.75 m reconstruction. Component ablations and state-specific analyses further characterize the complementary roles of temporal states and local spatial information. These results support compact geospatial embeddings as shared representations for discriminative, predictive, and generative EO tasks.

---


### 71. [Avoiding Repeated Optimization in Conformal Inventory Planning](https://arxiv.org/abs/2612.25839)

**<font color=#1a73e8>作者：</font>** Jize Li, Yihua Xu, Jiani He 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Selecting an asymmetric conformal interval for inventory planning can be computationally redundant: a finite calibration pool maps many nominal tail allocations to the same residual ranks, interval paths, and ultimately controller inputs. We formalize when that redundancy can be reused without changing the original finite-grid selection. Endpoint groups candidates after their interval paths are constructed, whereas Rank-first groups complete residual-rank paths before constructing representative endpoints. Neither method treats matching intervals alone as sufficient; a rollout is shared only after the complete controller inputs agree, which preserves decisions and costs under deterministic control. We further certify generalized interval score (GIS) selection with label-specific weights, numerical exclusion bounds, and bitwise equality checks, thereby retaining the minimum, every minimizing label, and the prescribed tie-breaking winner under the stated conditions. In M5 replays, Endpoint reduces controller calls from 390 and 774 to 42, with process speedups of 2.55x and 3.28x; Rank-first is slower because path grouping adds overhead. Certified scoring is faster on the three larger M5 grids, whereas equality reuse is most useful in synthetic zero-penalty full ties. Shared-capacity experiments also show the limit of reuse: distinct supported intervals can produce different allocations. These are computational equivalence results, not new coverage guarantees, and the operational evidence remains simulation-based.

---


### 72. [Initial Inventory Decisions Without Demand History: An Empirical Study of Cross-Product Transfer](https://arxiv.org/abs/2612.25843)

**<font color=#1a73e8>作者：</font>** Yihua Xu, Yan Lyu, Jiani He 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Organizations often must stock a new product before observing its demand. We study how product metadata and histories of other products can support this initial order. Under one cost- and constraint-aware decision rule, we compare global prediction from metadata, complete transfer of demand distributions from similar products, and learned transfer that can weight historical products differently for demand occurrence and positive demand size. The comparison links each representation to the resulting order, inventory cost, and service. Simple global or complete-transfer strategies provide attractive operating points across several settings. Separate occurrence and size weights improve the learned policy most clearly on Online Retail II; on BRAF they reduce cost relative to complete similarity while also reducing service, and an adapted zero-inflated Gamma baseline has a lower cost point estimate. A separate decision-tuning experiment shows how a higher shortage penalty changes the order and its cost-service outcome. The study therefore gives planners a practical way to compare cross-product evidence strategies before a launch.

---


### 73. [DTS2: A Decoupled Two-Stage Semantic Alignment Framework for Nighttime Infrared and Visible Image Fusion](https://arxiv.org/abs/2612.25844)

**<font color=#1a73e8>作者：</font>** Ziyang Liu, Hui Li, Chunyang Cheng 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Constrained by the scarcity of paired low-light and normal-light images in the infrared and visible image fusion domain, existing nighttime image fusion methods often rely on unsupervised strategies, frequently leading to color distortion and detail loss. To address this issue, We propose a Decoupled Two-Stage Semantic Alignment Framework. First, we design a Decoupled Two-Stage Semantic Alignment mechanism (DTS2). In Stage 1, a visible encoder is trained on low-light enhancement datasets to restore details and suppress darkness. In Stage 2, an infrared encoder and a fusion decoder are trained to integrate thermal radiation and complementary features. During inference, these components are cascaded into an end-to-end model, enabling simultaneous enhancement and fusion without paired data. Furthermore, we introduce a Multi-Scale Texture Refinement Module (MSTRM) and a Darkness-Aware Feature Enhancement Module (DAFEM) to improve texture contrast and dark-region details. Extensive experiments demonstrate that our method achieves superior performance, outperforming state-of-the-art algorithms across multiple metrics. The code will be available at \href{this https URL}

---


### 74. [Autonomy Levels of AI in Business Operations](https://arxiv.org/abs/2612.25861)

**<font color=#1a73e8>作者：</font>** Tinglong Dai, Jayashankar M. Swaminathan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Problem definition: A differentiating feature of AI, compared with other information technologies, is that it forces clarity in decision rights: which operational decisions are retained by humans and which are delegated to an AI system. A retained decision is executed only after human approval; a delegated decision is executed and later checked by human verifiers. As more decisions are delegated to AI, this verification can become the scarce resource.
Methodology/results: We model a firm that decides what share of decisions to delegate to AI in each of two linked tasks: task 1 proposes actions (e.g., plans and diagnoses), and task 2 commits resources to them (e.g., orders and treatments). We show that when the same verifiers handle both tasks, more valuable proposals lead the firm to delegate more of task 1. Checking the delegated decisions raises the verification load, so the firm requires approval for more commitments in task 2. When the firm learns by delegating task 1, this learning effect leads it to delegate more of that task, requiring approval for more commitments. More readily verifiable proposals can produce a verification rebound, in which the firm's verification load increases.
Managerial implications: Better AI in one task can call for less autonomy in a linked task. When tasks share verifiers, managers left siloed can grant AI more autonomy than the firm would. A firm should therefore set autonomy for the whole workflow or charge each manager for verifier capacity at its marginal cost. Delegation decisions should weigh how readily AI's output can be verified along with how valuable it is. We also propose six Operations Autonomy Levels, from AI that only reports (level 0) to AI that controls a whole domain (level 5); better AI in task 1 can move a workflow to a lower autonomy level.

---


### 75. [Hyperspectral Image Restoration with Co-Regularization of Frequency-Specialized Diffusion and Adaptive Graph Group Sparsity](https://arxiv.org/abs/2612.25868)

**<font color=#1a73e8>作者：</font>** Yifan Cai, Ting Hu, Zhe Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Combination of handcrafted prior and diffusion model have shown promising prospects for restoring hyperspectral images (HSIs) corrupted by mixed noises, such as Gaussian, stripe, and impulse noise. However, image loss and noise residue remain a challenge. For better noise removal and image preservation, a frequency-specialized diffusion and adaptive graph group sparsity co-regularized HSI restoration method (FSD-AG$^2$S) is proposed under subspace decomposition. Specifically, an efficient frequency-specialized diffusion strategy is proposed by performing frequency-specialized diffusion on all wavelet components of the coefficient tensor of an HSI. In addition, an adaptive graph group sparsity regularizer is designed to characterize spectral continuity inherent in the corresponding subspace matrix, where the $\ell_{2,\log}$ penalty is imposed, for the first time, on a skillfully constructed adaptive graph. Once the parallel diffusion model, as a plug-and-play prior, is integrated into the adaptive group sparsity-regularized denoising model, our FSD-AG$^2$S is established. Inspired by the alternating direction method of multipliers (ADMM) framework, a fast algorithm guided by the parallel pre-diffused prior is schemed to optimize the proposed FSD-AG$^2$S. Extensive experiments on simulated and real-world datasets show that FSD-AG$^2$S achieves superior image restoration and noise removal to state-of-the-art methods.

---


### 76. [Self-Supervised Open-Set Network Intrusion Detection with Hybrid Masked Spatio-Temporal Transformers](https://arxiv.org/abs/2612.25874)

**<font color=#1a73e8>作者：</font>** Fayssal Bendaoud, Akila Chiali  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> This paper proposes HM-STT, a hybrid masked spatio-temporal transformer for flow-based intrusion detection using self-supervised learning. It addresses class imbalance and the detection of previously unseen attacks by learning spatial and temporal traffic patterns. On the standard test split, HM-STT achieves a current-detection PR-AUC of 0.936 and F1-score of 0.855. Unknown risk detection achieves PR-AUC of 0.750 and F1-score of 0.829. On the strict held-out-family benchmark, unknown-risk ranking remains nearly perfect (PR-AUC = 1.000), but the deployed threshold fails to detect unknown attacks (F1 = 0). A relaxed threshold restores F1 to 0.912, indicating that threshold calibration, rather than representation learning, is the main limitation.

---


### 77. [One Map, Many Recipes: Configuration Dependence in Training-Free PCA Localization](https://arxiv.org/abs/2612.25879)

**<font color=#1a73e8>作者：</font>** Ahmet Emin Yetkin, Ahmet Haydar Ornek, Murat Ceylan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Principal component analysis of the last feature map of a frozen network is widely used to obtain object localization maps without training. Although methods of this kind are usually compared by name, they differ in a small number of design choices that are rarely reported: the centering of the channels, the rule by which the sign of the component is fixed, the number of retained components and the feature scale. In this work, these choices are expressed within a single implementation, of which EigenCAM and the HayCAM variants are special cases, and are varied one at a time under a common protocol on seven frozen backbones. It is found that the ranking between methods is determined by the configuration rather than by the method itself: the previously reported EigenCAM-HayCAM ordering is reversed or eliminated depending on the backbone, and a fixed sign convention alone changes mean IoU by -22.8 to +8.4 points. No improvement in localization is obtained on any backbone when more components are retained, and a stronger classifier is not accompanied by a better map. The same sensitivity is observed for the kernel-PCA variant. Multi-scale fusion is also shown to be configuration-dependent: sign-aligned averaging, which performs best on CUB, does not transfer to Pascal VOC, whereas element-wise max fusion is found to be the most consistently positive and threshold-stable operator. It is therefore recommended that the sign rule, centering, layer and threshold be stated explicitly in future reports.

---


### 78. [ReCast: Customizing and Recasting Subjects on the Fly in Streaming Video Generation](https://arxiv.org/abs/2612.25882)

**<font color=#1a73e8>作者：</font>** Wenchuan Wang, Shaojin Wu, Mengqi Huang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reference-guided subject switching replaces the subject of a causal streaming video when a new reference image arrives during generation. A successful switch must replace the subject, preserve the scene, and continue the video. However, changing the subject makes the cached history partially incompatible with the new reference, while that same history remains essential for scene and temporal continuity. Retaining or recaching it thus keeps the previous subject, whereas discarding it loses the scene. We show that the outcome depends not on how much history is removed but on which part, and that the generator's reference attention carries cues to subject locations. We therefore present ReCast, which keeps the causal backbone frozen and trains only lightweight components. Few-Step Conditioning Alignment and reference-conditioned Distribution Matching Distillation calibrate a pretrained reference branch to the few-step backbone. Role Memory reads a location map of each subject from the attention scores with a small head, and Memory-Guided History Routing withholds the previous subject's tokens from subsequent chunks after a reference update. We also introduce SwitchBench, a benchmark for subject switching. Among subject-to-video models of its scale, ReCast attains leading subject fidelity at over 10x lower latency. On SwitchBench, it switches the subject in 87.2% and 83.4% of the cases on two backbones, against at most 11.3% for retaining or recaching, with less than one fifth of the context distortion of discarding it.

---


### 79. [Pre-Q-Day Watch: A Daily Web Tracker for the Post-Quantum Transition After Early AI-Driven Cryptographic Warnings](https://arxiv.org/abs/2612.25886)

**<font color=#1a73e8>作者：</font>** Mengxiao Wang, Nitesh Saxena  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Websites protect their visitors with two uses of classical public-key cryptography (e.g., RSA or discrete-logarithm-based schemes). For confidentiality, a key exchange feeds into the symmetric-key encryption that hides the traffic, and for authentication, certificate authority (CA) signatures establish the server's identity. An attacker can record this traffic today and, if equipped with a powerful quantum computer in the future, will decrypt it later, and an attacker who breaks one CA key that browsers trust can impersonate any website. After reports of AI-assisted advances in cryptanalysis, the U.S. National Security Agency (NSA) urged an immediate move to post-quantum cryptography. We call this day Pre-Q-Day, a precursor to Q-Day, when quantum computers break classical cryptography. Chrome, Edge and Safari then decided to distrust every chain with a CA key on the P-256 curve from 15 March 2027. However, public post-quantum trackers and measurement studies follow only the key exchange, and on-demand checkers test one site at a time, so no public source counts how many websites are on such chains. In this paper, we present Pre-Q-Day Watch, the first academic web tracker of both exposures. Unlike other trackers, it builds each chain as a browser does, examines every CA key on it, and tests the same 15,103 websites daily. This brief reports its design, implementation and validation against headless Chrome, and a preliminary analysis of its data from 7 December to 14 December. By then, 32.3% of reachable sites still used a classical key exchange, and 3,307 sites, including this http URL, were still on such chains, a number that fell by only 4 in the first week. Site owners, CAs and browser vendors can now follow both exposures.

---


### 80. [VC-SAM2-UNet: View-Conditioned SAM2-UNet for Multi-Label Fetal Cardiac Ultrasound Segmentation](https://arxiv.org/abs/2612.25894)

**<font color=#1a73e8>作者：</font>** Ziqi Zhao, Zhenghao Jiang, Camilla Fazi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reliable interpretation of fetal echocardiography depends on specialists accurately identifying cardiac anatomy across standard ultrasound views, often under time pressure and with varying levels of operator skill. Automated segmentation could help standardize this process, enabling faster, more consistent assessment regardless of operator experience. Existing methods operate purely on geometric shape features, without incorporating view-aware information and ignoring perspective variations. To address this limitation, we developed VC-SAM2-UNet, a method consisting of two components: Metadata-FiLM, based on Feature-wise Linear Modulation (FiLM), which injects a four-way view prior into hierarchical features via zero-initialized residual modulation, and Global Selective Dual-Path Bidirectional Feature Pyramid Network (BiFPN), which fuses multiscale, selective hierarchical features. We evaluated VC-SAM2-UNet on a dataset consisting of 893 images split into 70%/10%/20%: 625 for training, 89 for validation, and 179 for testing. VC-SAM2-UNet achieved a Dice Score of 0.8214, representing a 3.06% improvement over the baseline SAM2-UNet. Results show that view context supplies an efficient anatomical prior for multi-view fetal cardiac segmentation, with feature modulation delivering the main stable gain and multiscale fusion offering complementary refinement.

---


### 81. [MVSPro: Multi-View Stereo with Probability Volume Diffusion](https://arxiv.org/abs/2612.25898)

**<font color=#1a73e8>作者：</font>** Rui Yang, Jianfei Jiang, Qiankun Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing learning-based Multi-View Stereo (MVS) methods typically rely on cost volume regularization to suppress matching noise. However, conventional CNN-based regularization is constrained by local receptive field, whereas Transformer-based regularization introduces substantial computational overhead. To address these limitations, we propose MVSPro, an MVS framework with Probability Volume Diffusion (PVD) that performs condition-guided reverse diffusion directly on the compact probability volume. The merits of our method lie in three aspects: (1) The probability volume is much more compact than the cost volume, which naturally introduces less computational cost; (2) A Depth Attention Module (DAM) and a Spatial Attention Module (SAM) decouple context modeling along the depth and spatial dimensions, respectively; and (3) PVD serves as a lightweight plug-in for existing coarse-to-fine MVS methods and consistently improves their performance. Extensive experiments on the DTU dataset and the Tanks-and-Temples benchmark show that MVSPro outperforms existing state-of-the-art methods without monocular vision foundation models while maintaining a superior balance between performance and efficiency.

---


### 82. [Semantic Geometries of Data via Speciation Transitions in Diffusion Models](https://arxiv.org/abs/2612.25919)

**<font color=#1a73e8>作者：</font>** Tatum Middleton, Mert Okyay, Yifan F. Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent studies of speciation transitions show that diffusion models commit to semantic classes within narrow noise windows. Motivated by this phenomenon, we define a "semantic geometry" among classes from pairwise forward--backward transitions, in which an image is noised and then denoised: similar classes exchange at low noise, dissimilar ones at high noise. We theoretically show that this semantic geometry is naturally connected to the spacetime Fisher--Rao metric of diffusion dynamics, a principled but costly-to-compute geometry of the denoising process. On CIFAR-10, semantic geometry yields a reproducible leading hierarchy that is not ultrametric: categories do not nest cleanly, and some classes lie close to several groups at once. This structure persists across disjoint training on data subsets, distinct model architectures and noise schedules, and even the purely memorizing empirical posterior. Our results position forward--backward transitions as an operational probe of the semantic structure of a data distribution, one that is robust against architecture choice and data scarcity.

---


### 83. [Multi-Expert Anatomy-Guided Negotiation (MEAG) for Object Detection in Fetal Echocardiography](https://arxiv.org/abs/2612.25942)

**<font color=#1a73e8>作者：</font>** Yuyuan Bao, Camilla Fazi, Federica Fontanella 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fetal echocardiographic object detection is challenging because cardiac structures vary in size, and smaller structures often exhibit low contrast, ambiguous boundaries, and dense spatial overlap. These conditions affect oriented bounding-box (OBB) candidate generation and selection within each class. We propose Multi-Expert Anatomy-Guided Negotiation (MEAG), an object-detection framework that separates candidate generation from candidate selection. MEAG introduces a dual-expert candidate generator combining the original YOLO26m-OBB path and an added detail path. During training, anatomical policy distillation combines teacher decisions with annotations to provide list-wise supervision for a learned arbitrator. During inference, the arbitrator ranks candidates using detector confidence, rotated geometry, and relative anatomical relations, while an evidence-aware safeguard retains the detector-confidence candidate when replacement evidence is insufficient. MEAG was evaluated on 300 four-chamber fetal echocardiograms with 15 annotated classes and compared with six oriented detection methods. It achieved a mean mAP$_{50}$ of 0.748, a 6.6% relative improvement over YOLO26m-OBB (0.702), and increased the mean AP$_{50}$ across the six difficult structures from 0.442 to 0.531 (+20.1%). These findings show that combining complementary candidates with anatomical arbitration improves fetal echocardiographic object detection, particularly for structures with weak visual evidence.

---


### 84. [Damage Is All You Need: Mechanism-Informed Decision Optimization under Aggregate Observability in ARAM](https://arxiv.org/abs/2612.25950)

**<font color=#1a73e8>作者：</font>** Shixun Ji  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In League of Legends ARAM Mayhem, damage contest players maximize champion damage across three coupled decisions: selecting one champion from an n champion bench, purchasing an ordered Top 3 core item build, and drafting four rounds of roguelike augments under a two reroll budget. Because public portals publish only aggregate statistics rather than per match joint damage logs, standard win rate and pick rate guides favor utility heavy options. We formulate this as decision support under aggregate observability and build a reproducible three stage framework on frozen public telemetry from Patches 26.21 to 26.24. Stage 1 audits multi bench champion selection across n from 2 to 10, achieving a 14.33 percent damage lift over win rate guides at n equals 5 driven primarily by objective alignment. Stage 2 pairs mechanism informed bilinear ridge factorization with aggregate supervised mechanism scoring and Lv8, Lv12, and Lv16 progressive combat itemization. Our bilinear model significantly improves 5 fold cross validation over global means with p equals 5.6 times 10 to the power of negative 7 and lifts unseen augment menu accuracy by 4.47 percentage points. Mechanism scoring spans 99.6 percent semantic coverage and 44.3 percent numerical parameter coverage, achieving R squared equals 0.608 and r equals 0.782 when predicting real Patch 26.24 damage across all 173 champions, while revealing Top 3 build phase transitions in 22.0 percent of champions and 41.4 percent of marksmen. Stage 3 solves 4 round reroll allocation via exact piecewise Bellman dynamic programming and risk seeking exponential utility. Across 69,200 paired games per policy on a unified Pareto consistent objective, our solver reaches 4.85 mean damage Z score and 7.24 CVaR positive at 0.90, outperforming a globally tuned constant threshold at 4.78 and a no reroll baseline at 3.79, and ships with a real time CLI advisor.

---


### 85. [Resource Accounting for AI Verification: A Model of Memory and Link Exhaustion](https://arxiv.org/abs/2612.25954)

**<font color=#1a73e8>作者：</font>** Luca Zanolini, Pascal Berrang, Wayne Tee 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> One approach to verifying how AI compute is used is compute accounting: evidence that a datacenter's accelerators (e.g., GPUs) do only what their operator declares. Cloud customers, decentralised compute networks and parties who sign agreements on AI compute may all want such evidence. Two software-only checks have been proposed. Memory exhaustion times random challenges that an honest accelerator answers by reading its memory, to show that the memory holds only the declared workload. Link exhaustion fills the link into the accelerator with data from the auditor, to leave little bandwidth for bringing in hidden work. The original proposals come without an analysis of their false-positive and false-negative rates.
We give a general model of timed memory challenges covering both checks. For each way an adversary may hold the memory, such as in slower storage, compressed, or recomputed on demand, the model lets a challenge state a lower bound on how long a correct answer takes. We show that, when delays have known bounds, a simple deadline test never rejects an honest operator and is optimal against the worst-case adversary, and that challenges at unpredictable times extend detection to part-time cheating. We then analyse concrete challenges for memory and link exhaustion, giving conditions under which they detect missing memory. On an H100 server, timing on the GPU detected offloading of as little as 1% of the data to host memory; timing from another machine was less reliable. An adversary that recomputed cheaply computable data could sometimes evade detection, so guarantees must depend on the hardware's limits and on stored data that is costly to recompute.

---


### 86. [Fast-SAM3Dv2: 3Dfy Anything in Images Faster with High-Fidelity Reconstruction](https://arxiv.org/abs/2612.25956)

**<font color=#1a73e8>作者：</font>** Mingqiang Wu, Chuanguang Yang, Weilun Feng 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern image-to-3D generation models enable scalable open-world 3D asset creation from complex visual inputs, but their deployment remains challenging due to the high computational costs of iterative generation and high-dimensional 3D refinement. Existing acceleration methods exploit feature redundancy while overlooking structural evolution, extrapolation uncertainty, and spatially non-uniform computation requirements, which can compromise reconstruction quality. To address these limitations, we propose Fast-SAM3Dv2, a training-free acceleration framework for fast and high-fidelity end-to-end image-to-3D generation. Fast-SAM3Dv2 coordinates computation scheduling, cache prediction, and attention allocation through three complementary mechanisms: (1) Temporal-Structural Sensitivity-Aware Cache (TS-Cache), which jointly considers temporal dynamics, feature variations, and occupancy-based structural feedback to determine when to perform full computation or reuse cached states. (2) Evolution-Risk-Aware Damped Extrapolation (ERDE), which estimates evolution risk from trajectory variation, curvature, and prediction horizon to assess extrapolation reliability and adaptively damp predicted increments, mitigating prediction drift and error accumulation. (3) Spectral-Rank Block-Sparse Attention (SRB-Attn), which uses spectral priors extracted from coarse 3D structures to rank spatial blocks and guide probabilistic global attention routing while preserving local interactions. Extensive experiments on SAM3D demonstrate that Fast-SAM3Dv2 achieves up to 3.08x inference speedup while maintaining high-fidelity reconstruction and accurate spatial layouts. Further experiments on models sharing the same architectural paradigm demonstrate consistent gains in efficiency and reconstruction quality, supporting broader applicability. We will release the code at this https URL.

---


### 87. [LENS: Learning an Ensemble of Normality Subspaces for Unsupervised Anomaly Detection](https://arxiv.org/abs/2612.25968)

**<font color=#1a73e8>作者：</font>** Myeongchun Kim, Susik Yoon  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Unsupervised anomaly detection is critical in real-world applications where labels are scarce, and dimensionality reduction has been widely employed. However, compressing data into a latent space may discard diverse aspects of normality, and existing ensemble methods do not explicitly address normality missed by a single space. This paper presents LENS, a boosting-based ensemble framework that focuses subsequent latent spaces on data points with high reconstruction errors. LENS uses contribution-aware filtering to exclude points that dominate individual latent spaces and reliability-aware weighting to suppress points whose contributions are unstable across consecutive spaces. In comprehensive experiments on 57 datasets, LENS achieved higher average detection performance than the compared methods. It also trained in seconds and provided fast, memory-efficient inference by compressing its ensemble into a single interpretable scoring function whose inference cost is independent of ensemble size. The source code and supplementary material are available at this https URL.

---


### 88. [ForceMixer: Interaction-Regulated Token Mixing for Redundant Multi-Channel Time Series](https://arxiv.org/abs/2612.25973)

**<font color=#1a73e8>作者：</font>** Jun Ye, Yuting Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-channel time series such as EEG, ECG, and EMG are commonly modeled by attention-based architectures that tokenize signal segments. Adjacent channels record similar waveforms, and even distant ones capture the same underlying sources, yielding many near-duplicate tokens. As attention averages each token over the others, this redundant majority dominates the mixing and dilutes the discriminative evidence carried by a few channels or brief intervals. To bridge this gap, we propose ForceMixer, an interaction-regulated token mixer inspired by the social force model. It recasts token updating as a particle system under three forces. A drive binds each token to its own evidence, an attraction gathers related tokens, and a repulsion separates near-duplicates, preserving global context without homogenizing local evidence. We further derive a closed-form relaxation that evaluates the interaction field at the initial token state, avoiding an explicit iterative rollout while retaining the $O(N^2)$ asymptotic scaling of attention. Across six multi-channel benchmarks, ForceMixer surpasses convolutional and attention-based models and remains competitive with recent state-of-the-art methods. Representation-level analysis shows that it aggregates related tokens selectively while maintaining higher representational diversity than standard mixing. By regulating token interaction intrinsically, ForceMixer provides an effective and interpretable inductive bias for redundant multi-channel time series.

---


### 89. [Noise Warm-up and Confidence Calibration in Residual Networks](https://arxiv.org/abs/2612.25978)

**<font color=#1a73e8>作者：</font>** Yuzhong Cheng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Noise warm-up can improve calibration after supervised training, yet directly rescaling the initial output head can yield a larger gain. We study finite residual networks trained by population gradient flow, first on noise with uniform class targets and then on the task. Under local smoothness, we expand the expected calibration error in the scale of a bounded, centered, row-exchangeable random head with isotropic second moment. At second order, head contraction and representation displacement contribute separately. In a tanh network initialized with zero branch output matrices and scaled identity inner maps, Gaussian, uniform and Rademacher product laws with matching means and covariances induce the same leading contraction. Assume compact task support, uniform score and posterior margins and a positive feature signal. For a small activation scale, short supervised time and sufficiently small head, all three warm-ups reduce expected error relative to training without warm-up. They increase mean confidence in an underconfident regime while preserving predicted classes almost surely for each head in the support. Relative to direct rescaling by the common contraction factor, representation displacement raises expected error, least for Gaussian noise and most for Rademacher noise. Arbitrarily small smooth perturbations at fixed mean and covariance can further improve on Gaussian warm-up.

---


### 90. [Best Arm Identification via Winner Probability](https://arxiv.org/abs/2612.25988)

**<font color=#1a73e8>作者：</font>** Le Yang, Yao Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study fixed-confidence best-arm identification (BAI) in multi-armed bandits, where the best arm is the one most likely to yield the largest reward in a comparison with one draw per arm. Changing the distribution of an arm that rarely wins can reverse the ranking of the leading arms. We derive a lower bound on the expected sample size for this task and use the associated information rate to design Track-and-Stop-P for reward distributions in regular exponential families with compact parameter sets. The algorithm allocates samples using a local Fisher approximation and stops using a certified lower bound on the full Kullback--Leibler projection. Under regularity conditions, it stops almost surely and identifies the best arm with probability at least $1-\delta$. As $\delta$ tends to zero, its almost-sure sample-size upper bound has leading term $\log(1/\delta)$ divided by the exact information rate attained by the local Fisher allocation. For Gaussian arms, suppose the two leaders have different variances and their winner-probability gap $\Delta$ tends to zero, while the other arms remain separated from first place. At fixed confidence, every valid procedure needs at least on the order of $\Delta^{-2}$ observations in expectation from each arm, even those far from first place. In this regime, the Fisher allocation has a closed form, and the ratio of its information rate to the optimal rate tends to one. In our experiments, two sampling rules based on classical BAI methods sample nonleading arms infrequently and tend to underestimate the gap in winning chances between the leaders. Track-and-Stop-P gives these arms a larger share of samples than either rule and stops earlier on average than uniform sampling.

---


### 91. [Catch the Ghost: The Analysis Integrity Framework for Multi-Layer Verification of AI-Generated Threat Intelligence](https://arxiv.org/abs/2612.25989)

**<font color=#1a73e8>作者：</font>** Fortune Sam Okon, Ahmed Nabil Al-Eryani, Laura Seay 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> AI-generated Cyber Threat Intelligence (CTI) reports are increasingly used in security operations but remain susceptible to fabricated vulnerability identifiers, incorrect threat actor attribution, hallucinated indicators of compromise, and erroneous mapping of adversary techniques. This paper introduces the Analysis Integrity Framework (AIF), a 12-layer post-execution verification system designed to systematically detect and classify errors in AI-generated CTI. AIF integrates field-level fact verification, source reliability grading, cross-source contradiction detection, self-consistency checking, and source lineage enforcement. We present both an open-source implementation and a lightweight, four-layer production implementation, AIF Core, which has processed 304 analyses across 14 analysis types. We evaluate AIF using four real-world open-source intelligence investigations and a reproducible benchmark comprising 28 synthetic CTI reports with 77 injected errors across 15 error classes. The full framework achieves 94.8% recall, 62.4% precision, and an F1 score of 0.753, with 100% recall across 13 of 15 error classes. This work provides a CTI-specific error taxonomy, a deployable multi-layer verification framework, and a reproducible evaluation corpus for improving the reliability and integrity of AI-generated threat intelligence.

---


### 92. [FourSight: Foreseeing and Fixing the Four Sources of Lost Success in Imitation Policies](https://arxiv.org/abs/2612.25992)

**<font color=#1a73e8>作者：</font>** Yuefeng Shi, Han Dong, Ran Zhao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Where does a generative imitation policy lose success? We show that the answer has structure and can be measured on the policy's own states before any training. A new inference noise flips the outcome of 43% of a diffusion policy's episodes; models trained on the same data fall into initialization basins up to 25 points apart; on 5% of StackCube starts all five training seeds fail although the demonstrator solves 96% of them. We split lost success, operationally, into four sources along the life of a policy - Bias in the data, Seed in training, Noise in sampling, Rollout in execution - and measure what each can still return with simulator forks and held-out continuations. The dominant source changes from task to task. FourSight turns this diagnosis into one objective: advantage-weighted maximum likelihood on the student's own states, where the four sources are four candidate generators and advantages are Monte-Carlo estimates from real forks. Budget follows measured headroom per cost with leave-one-out calibration, a gate prevents regression, and deployment stays one network with single-pass inference. With the same base policies and simulation budget as the strongest published method (training the extra seeds costs FourSight 2.2-2.3 times a baseline's GPU time on ManiSkill3), FourSight raises success from 61.6% to 78.0% on Transport and leads the best baseline by +5.4 to +10.9 points on five tasks across RoboMimic, robosuite/MimicGen and ManiSkill3 (+24.2 on peg insertion at four times the budget). On LIBERO-90 with pi0.5 it raises success from 44.0% to 66.5%; its lead over Golden Ticket is not significant at the same budget (+1.5 points) and is +4.1 at twice the budget. With an expert, it lifts peg insertion from 28.2% to 84.4% with 1,130 calls, +17.8 points over ThriftyDAgger-style selection and +13.6 over full DAgger with 10,000 calls.

---


### 93. [CMDiff: Cross Modality Guidance for Guided Thermal Super-Resolution with Diffusion Models](https://arxiv.org/abs/2612.25995)

**<font color=#1a73e8>作者：</font>** Jiangcong Xu, Hui Li, Chunyang Cheng 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Guided Thermal Super-Resolution (GTSR) is a critical task for recovering high-fidelity thermal details by leveraging auxiliary high-resolution visible guidance. However, existing methods often struggle with the modality gap, leading to suboptimal texture transfer or thermal feature distortion. In this paper, we propose a diffusion framework for GTSR that leverages the rich generative priors of a pre-trained diffusion model. Unlike traditional text-to-image pipelines, we introduce a CLIP-based semantic projection layer that extracts global contextual information directly from visible images, replacing text prompts to mitigate modality-mismatched hallucinations. To further inject fine-grained structural details, we design a Latent Enhancement Module that adaptively harmonizes HR visible features with low-resolution thermal features within the latent space. Extensive experiments demonstrate that our approach surpasses state-of-the-art GTSR methods, achieving superior perceptual quality and structural fidelity. Code will be available on this https URL

---


### 94. [Physics-guided neural network for infrared temperature calibration in machine tool feed systems](https://arxiv.org/abs/2612.26001)

**<font color=#1a73e8>作者：</font>** Yicong Hui, Shaoke Wan, Gaoqing Zhao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate temperature monitoring is essential for characterizing thermal behavior and predicting thermal errors in machine tool feed systems. Infrared thermography enables non-contact, spatially resolved measurements, but component-dependent emissivity, inter-region reflected radiation, and viewing angle variations on curved surfaces degrade measurement accuracy. To address these issues, this study proposes a physics-guided U-Net (PG-UNet) for infrared temperature calibration. Its partitioned reflection feature interaction (PRFI) mechanism models radiative coupling among regions using regional feature aggregation, learnable reflection weights, and emissivity modulation. A radiometric decoder further accounts for effective emissivity, reflected radiation, and ball screw viewing angle to retrieve full-field temperatures. A physics-informed loss combines contact measurement supervision, augmented measurement supervision, and radiometric observation consistency to constrain learning under sparse measurements. Experimental results show that PG-UNet achieves an average root mean square error (RMSE) of 0.691 °C and mean absolute error (MAE) of 0.571 °C in temperature calibration. For thermal error prediction, calibrated thermal images yield an average RMSE of 3.09 {\mu}m and MAE of 2.67 {\mu}m, reducing errors by 58.40% and 60.05%, respectively, compared with uncalibrated images. These results demonstrate that PG-UNet improves infrared temperature calibration accuracy and provides reliable temperature inputs for thermal error prediction.

---


### 95. [Structured Cross-Modal Bottleneck for Robust Active Speaker Detection](https://arxiv.org/abs/2612.26002)

**<font color=#1a73e8>作者：</font>** Jisoo Park, Jin Hong, Junseok Kwon  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Active Speaker Detection (ASD) aims to determine if a visible person in a video is speaking by analyzing audio-visual cues. Existing approaches predominantly rely on lip motion as the primary visual feature, leading to a shortcut bias that makes them vulnerable to occlusion, blur, or side-view scenarios. Instead of introducing additional input modalities or increasing model complexity to mitigate this issue, we propose an Information Bottleneck based disentanglement framework that decomposes visual representations into speaker-relevant and speaker-irrelevant components. Our method employs three mutual information objectives specifically designed to align with the multi-modal structure of ASD. Furthermore, a random masking strategy is incorporated to suppress spatially localized shortcut including lips during training. Without requiring additional supervision or input modalities, our method learns robust and generalizable representations. Extensive experiments on AVA-ActiveSpeaker, Columbia, Talkies, WASD, and real-world corruptions show consistent improvements in both standard and occlusion-challenged settings.

---


### 96. [The Resource That Is Not on the List: Human Attention in an Operating System Layer for Agentic AI](https://arxiv.org/abs/2612.26007)

**<font color=#1a73e8>作者：</font>** Taewan Goo, GwonYul JO, TaeHyung Kim  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agentic scientific systems can generate large numbers of hypotheses and candidates, yet people still review the results and decide which to accept, and the reliability of the research rests on that review. Recent agent operating systems already recognize human approval authority, and one lists human review slots as scheduling targets. Turning that recognition into system behavior, however, requires records of the work assigned to people and explicit units for interpreting those records. We therefore argue that human attention should be treated as a measurable, managed resource. To assess how far current research records let these demands be observed, we conducted an exploratory annotation of 46 papers in which an AI system generated hypotheses or candidates, on four items: candidates generated, advanced (and by whom), tested, and whether the success criterion was fixed in advance. Each item was reported in at most 16 of the 46 papers, and only 5 reported a success criterion fixed in advance. Even where counts were reported, the five papers whose counts allowed a success-to-candidate ratio did not share units or populations. The three agent OS proposals we compared provide for approval or authorization of actions but not the load placed on a particular person. This human work should therefore first become measurable and reviewable within the systems where it takes place. To close these gaps, we propose an interface design with five requirements that connect records of human work to explicit management policies. We then present Nexus Open Science (NOS), a research workflow application we built from this design, which implements its recording side; per-person attention accounting has not been verified in it. Measuring the attention demands that agentic systems place on people, and evaluating the policies that use those measurements, remain empirical tasks.

---


### 97. [PGFDet: Native Polar-Domain Geometric Fusion for Underwater RGB-Sonar Object Detection](https://arxiv.org/abs/2612.26023)

**<font color=#1a73e8>作者：</font>** Yi Xu, Ruichao Hou, Tongwei Ren  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Exploiting complementary optical and acoustic cues from RGB cameras and forward-looking sonar is important for underwater object detection in complex marine environments. However, their distinct perspective and polar imaging geometries make cross-view fusion difficult. Existing detectors fuse pre-rendered Cartesian sonar and RGB images without perspective-polar geometry; under severe single-modality degradation, feature-based fusion loses correspondence and fails to exploit the intact view. Although Cartesian sonar images preserve uniform object scales, converting a polar sector into a rectangle introduces empty exterior regions and pre-encoding Cartesian resampling, reducing detection efficiency. We propose the Polar-Domain Geometric Fusion Detector (PGFDet), which extracts multiscale features directly from RGB images and raw polar sonar arrays for dual-view detection. Its bidirectional Geometry-Guided Cross-View Fusion (GCF) module aligns both views using nominal extrinsics and acquisition metadata, with deformable offsets addressing projection ambiguity and extrinsic drift. GCF also applies discrepancy-aware channel-spatial gating to selectively transfer complementary cues while suppressing interference from a degraded modality. After fusion, Sonar Grid Rectification resamples the fused polar features onto a uniform Cartesian grid, restoring consistent scales for multiscale aggregation and box decoding. We further establish the Challenging RGB-Sonar (C-RGBS) benchmark from synchronized unexploded ordnance recordings with 3D-consistent dual-view annotations and simulated degradations across three RGB and two sonar levels, including unseen near-zero visibility. Comparisons against eleven baselines on C-RGBS show that PGFDet improves dual-view detection across different detector architectures under degraded conditions, with pronounced RGB gains under unseen near-zero visibility.

---


### 98. [Micro-Saccadic Response Forensics: Separating Probing Dynamics from Connectome Wiring](https://arxiv.org/abs/2612.26024)

**<font color=#1a73e8>作者：</font>** Abhineet Kumar Pandey, Ming-Ching Chang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fly eyes are never still: small fixational movements keep shifting the image across the retina, and the optic lobe is wired to respond to these shifts. We use the same principle as a forensic measurement. Micro-Saccadic Response Forensics moves a suspect image by exact one-pixel steps, encodes every copy with a cell-type encoder built from the 65-type FlyVis connectome, re-aligns the features and records how much they disagree. Edited regions disagree differently from untouched ones, because blur, noise, resampling and recompression change local feature curvature; for a linear strided encoder we prove that the aligned response is a scaled second derivative of the features. On editing operations never seen in training, independent probing raises pixel F1 from 0.199 to 0.617 over a parameter-matched static control (+0.419, 95% CI [0.357, 0.478]). The fly contributes the probing strategy, not its exact wiring: degree-preserving and graph-free encoders match the measured graph (0.624, 0.627). On real benchmarks, our localizer trained on every image of a 1.2M-image corpus reaches pixel F1 0.607 on eight test sets whose generators it never saw. It leads TruFor retrained on the same images by +0.071 (95% CI [+0.060, +0.083]) and on 6 of the 8 sets, and by +0.050 when both see the identical training stream. In our mixture-trained model the response branch gives a small but consistent gain on generators seen in training (+0.006, 95% CI [+0.002, +0.009]). As a feasibility study, we also train a model of the complete male central brain (43M measured synapses) end to end and audit it layer by layer; it is less accurate than the simple probe.

---


### 99. [Raster or Random? Let the Data Decide](https://arxiv.org/abs/2612.26031)

**<font color=#1a73e8>作者：</font>** Lianghe Shi, GuangChen Li, Huijie Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The choice between autoregressive (AR) and masked diffusion models is one of the most consequential design decisions in generative modeling, and at its core is a difference in generation order: AR models generate tokens in a fixed sequential order, masked diffusion models in random order. Yet this choice is still made by convention and trial and error, because what determines the best order remains unclear. In this work, we show that the answer lies in the dependency structure of the data. We introduce a unified framework that makes order the only variable: a shared causal-attention architecture takes the token order as an explicit input, holds everything else fixed, and decouples the training order from the inference order. This enables a controlled comparison that most prior work, which varies the attention pattern, training objective, and decoding schedule simultaneously, does not make. We complement real data with linear dynamical systems (LDS) and their shuffled counterparts, controlled proxies whose dependencies are aligned or misaligned with the token order. Across modalities, the AR order wins on language and ordinary LDS, whereas random order wins on images and shuffled LDS: the best order is the one matched to the dependency structure of the data. Decoupling training from inference further reveals two distinct mechanisms: during training, order diversity acts as data augmentation on image-like data but not on language; during inference, scattered orders prevent the accumulation of distribution shift along the generation trajectory. An information-theoretic analysis on LDS explains how the augmentation benefit depends on the dependency structure. Together, these results explain why AR models dominate language while diffusion-style models excel on images, and they turn the choice of generation order from an empirical heuristic into a principled design decision for new modalities.

---


### 100. [Before Explicit Patch-Level Correspondence: A Controlled Audit of Aggregation in Cross-View Assembly-State Matching](https://arxiv.org/abs/2612.26035)

**<font color=#1a73e8>作者：</font>** Xinyue Fang, Dong Huang, Aoqian Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Frozen visual encoders can struggle when views differ in room, viewpoint, actor, or appearance, while the decision hinges on a small assembly-state change. Is the discriminative evidence absent from the frozen representation, or does the clip-global descriptor fail to exploit it? On IKEA-Bench D1, we compare clip-global descriptors, patch-derived frame-similarity statistics, a raw-patch composite, and PartMetric under a fixed frozen-image-encoder protocol with product-disjoint evaluation. The frame-centroid variant adds similarities between spatially averaged patch descriptors to the same global features, without explicit patch assignment. With DINOv2-L frozen, the clip-global classifier reaches 58.29% D1 accuracy. A separately fitted classifier given the same global features plus frame-centroid similarity statistics reaches 64.57%, compared with 66.86% for the raw-patch composite. Thus, adding frame-similarity statistics recovers the majority of the point-estimate improvement in this comparison. This is a descriptor-level finding, not an isolated effect of aggregation timing. PartMetric, the supervised configuration introduced here, learns token selection and a local metric from training-only localization and identity annotations. Its additional gain over the raw-patch composite is uncertain on IKEA-Bench D1 and supported on the matched Assembly101 adaptation. The global-to-centroid point-estimate ordering recurs with DINOv2-B and on two disjoint Assembly101 subsets, although the outcome-blind confirmation is statistically uncertain. CLIP and video-to-manual matching do not reproduce the pattern reliably. Overall, the results show that simple patch-derived frame statistics can capture much of the improvement associated with finer-grained descriptors in the studied DINOv2 settings, while also identifying clear limits to this effect.

---


> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-261](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
