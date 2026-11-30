# 📦 其他研究 | 2026年12月01日

> 本类共 **485** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**151-200**（第 4/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-485](./part-10.md)

---

### 151. [Mirror Stress Test of TotalSegmentator and CADS: Position Dependence and Left-Right Labeling in CT Organ Segmentation](https://arxiv.org/abs/2611.35838)

**<font color=#1a73e8>作者：</font>** Ehsan Rassekh  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Whole-body CT segmentation tools such as TotalSegmentator label more than one hundred structures, including pairs such as the left and the right kidney. Models of this kind are usually trained without left-right mirroring, because mirrored training images would make the left and right labels ambiguous. This work asks what such a model relies on: the appearance of an organ or its position in the image. A mirror stress test is proposed that needs no ground truth. Each CT scan is mirrored along its left-right axis, segmented, mirrored back and compared with the prediction on the original scan. TotalSegmentator is tested on 180 scans, and CADS, a second model trained by a different group on a much larger dataset, on 120 of the same scans, taken from three public Medical Segmentation Decathlon CT collections. For paired structures, the label follows the side of the image in both models: among the voxels found in both runs, the share carrying the swapped label is 1.000 for the kidneys and the lower lung lobes. For unpaired organs, the mean Dice between the two predictions is 0.00 for the spleen, the inferior vena cava and the gallbladder, and 0.33-0.40 for the liver, for both models and in all three collections. The two models fail on the same scans: the per-scan liver Dice of the two models has a correlation of 0.83. A full-resolution check and a confirmatory rule, fixed before the Pancreas run, lead to the same conclusion. Both models rely strongly on position, and their output should not be trusted on patients with mirrored anatomy without a check.

---


### 152. [TraceDiffusion: Traceable Image Generation for Auditable Private Data Sharing](https://arxiv.org/abs/2611.35844)

**<font color=#1a73e8>作者：</font>** Mischa Dombrowski, Felix Nützel, Jiayi Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vast repositories of images are locked behind closed doors or are freely accessible online, but unclear sharing policies and copyright restrictions increasingly limit their use for model training. Synthetic generation promises a compliant alternative, yet diffusion models risk silently reproducing the identities of individuals present in their training data. Existing approaches either assume that privacy is not compromised or use post hoc sample filtering. We define traceability, a per-sample certificate anchoring every generated image to a named training source, and introduce TraceDiffusion to instantiate it via two adversarially disentangled encoders and a guidance scheme that steers generation away from a source identity while preserving its class attributes. An independent memorization detector that compares every sample with the entire training set confirms the effect of this guidance. On CelebA, 96.9% of the identity-conditioned reconstructions match their source identity, but only 1.3% of the guided samples do, while matches to any other training identity (5.6%) stay at the false-alarm level of real unseen images (5.4%). On MIMIC-CXR the source patient is left as reliably (95.0% to 0.1%). We further show that disentangling input encoders leads to disentangled output generations: the class-conditioned model achieves near-chance identity retrieval (1.1%) while the identity-conditioned model reaches above 62%, confirming clean separation of the two information streams. On CelebA, traceability costs only 0.12 pp of AUC-ROC in downstream classification, five to ten times less than for the baselines. Code will be made available upon publication.

---


### 153. [Slow Cleanup, Fast Extraction: Persistent Permissions and Fund Activity during Recovery from Ethereum Authorization Incidents](https://arxiv.org/abs/2611.35851)

**<font color=#1a73e8>作者：</font>** Zhang Sheng, Yiran Huang, Shen Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Ethereum users authorize applications to transfer tokens on their behalf. These approvals can expose later deposits when application vulnerabilities are exploited. We investigate when remediation justifies ending emergency monitoring of existing approvals. We track 403 approval relationships across six incidents for 30 days after disclosure and validate the analysis on two additional protocols. Linking remediation, approval histories, and transaction order distinguishes spending under retained permissions from spending under later allowance settings. In Unibot, half the sampled approvals were explicitly cleared by approximately 5 hours and 35 minutes after disclosure. Before allowance clearing, two repurchases by one wallet were followed by repeat extractions after 60 and 84 seconds, respectively. In Multichain, incoming funds were transferred out using an existing approval within one block (a batch of transactions). The account's token balance was zero at both block boundaries. Retrospectively, verified entry-point closure evidence reduced decisions to retain approvals across four checkpoints from 1,023 to 176. With only evidence confirmed available at the decision time, the count remained 1,023. These findings support continuing, ending, or reassessing monitoring of the original incident path. Our open-source toolkit reconstructs permission histories and fund activity and reproduces monitoring decisions, helping responders identify permissions requiring attention.

---


### 154. [Latent Distribution Modeling for Source Localization under Training-Inference Observation Mismatch](https://arxiv.org/abs/2611.35853)

**<font color=#1a73e8>作者：</font>** Dongpeng Hou, Junqing Zhao, Chao Gao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Source localization seeks to infer the origins of network propagation processes, with applications to tracing misinformation in social networks. Recent discriminative methods exploit temporal propagation sequences to directly predict source probabilities, but models trained on such sequential observations typically require temporal propagation sequences to remain available during inference. However, in practice, although complete sequences can be used for offline training, collection delays often restrict timely inference to the use of a single observed snapshot. The resulting observation mismatch induces a distributional shift between dynamics-enriched training representations and snapshot-based inference representations, degrading source localization performance. To address this challenge, we propose Temporally Guided Latent Refinement (TGLR). During training, node features are encoded into latent distributions, and temporal dynamics guide residual refinement of the resulting distributions. A latent diffusion model is then trained to broaden the resulting latent distribution and capture its structure. During inference, test-time adaptation uses the trained diffusion model as a distributional prior to adapt snapshot-based latent representations toward the dynamics-enriched distribution. We also construct Twitter25, a real-world dataset incorporating quoting interactions, to evaluate source localization on richer propagation structures. Extensive experiments across thirteen simulated and real-world propagation settings demonstrate the effectiveness of TGLR under the training-inference observation mismatch, with an average relative F1 improvement of 3.1% over baseline methods. The code and datasets are available at this https URL.

---


### 155. [SocialMirror: Body Behavior Recognition in Adults with Intellectual and Developmental Disabilities](https://arxiv.org/abs/2611.35869)

**<font color=#1a73e8>作者：</font>** Simona Mastroberardino, Qi Ai, Maristella Matera 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> AI systems for human behavior recognition are typically trained on datasets representing predominantly neurotypical populations, limiting their inclusivity and applicability in care settings. At the same time, in daycare centers, educators for individuals with intellectual and developmental disabilities (IDD) face continuous monitoring demands, making it difficult to detect subtle non-verbal cues of distress or potential harm. To address this gap, we present SocialMirror, an empirical study and multi-view body-behavior dataset collected in a naturalistic daycare setting involving individuals with intellectual and developmental disabilities (IDD) over 4 days, capturing activities of 13 participants with IDD using two camera views. Through a co-design process with educators, we developed an annotation codebook capturing both individual behaviors (e.g., closed posture, repetitive actions) and relational cues (e.g., affective interactions). The dataset consists of skeleton-based representations segmented into 2-second windows, from the two camera views and 3D reconstruction, yielding approximately 232 minutes of aggregated annotated behaviour duration. We evaluate skeleton-based baselines on a four-class individual-level recognition task and a binary pair-level relational recognition task. Our findings highlight four challenges and we draw on these findings to formulate methodological lessons for inclusive affective computing.

---


### 156. [When Gradient Disagreement Improves Prediction in Looped Networks](https://arxiv.org/abs/2611.35881)

**<font color=#1a73e8>作者：</font>** Xinyu Tian, Xiaotong Shen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In looped neural networks, the gradient of shared parameters sums contributions from repeated block applications, obscuring information about their disagreement. We investigate when this information can improve prediction and introduce LoopAda, an adaptive optimizer that retains the summed gradient, pools squared gradient contributions to estimate second moments for the shared parameters, and selects step sizes using the minibatch loss. An exact moment decomposition characterizes how gradient dispersion changes the update direction. For smooth looped predictors fitted by least squares, we establish sufficient conditions under which LoopAda attains lower expected excess prediction risk after the initial full-sample update than Adam at its best fixed scalar rate. The analysis accommodates approximation error. In an explicit regression model, we establish a uniform separation in prediction risk over a finite range of iterates and a bounded range of constant Adam learning rates. This separation persists under small smooth perturbations of the shared block. Experiments on simulated and real data show that LoopAda can achieve lower prediction error than Adam.

---


### 157. [Spatiotemporal Message Flow Adapter for Generalizable Face Forgery Detection](https://arxiv.org/abs/2611.35885)

**<font color=#1a73e8>作者：</font>** Kairui Shang, Xiang Wang, Jiaran Zhou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Adapting CLIP has emerged as a promising direction for generalizable face forgery detection. Recent methods typically design spatial adapters to identify forgery traces within individual frames or temporal adapters to detect inconsistencies across frames. As this line is still in its early stages, how to jointly model spatiotemporal cues with CLIP remains an open challenge. In this paper, we propose the Spatiotemporal Message Flow Adapter (STFlow), a framework that integrates spatial and temporal forgery evidence through bidirectional message flow between CLIP and its adapters. Our method contains three key designs: 1) a Spatial Adapter that uses two groups of learnable queries to provide precise guidance toward facial components and capture diverse forgery traces. 2) a Temporal Adapter that captures inter-frame inconsistencies by applying self-attention along the temporal dimension. 3) a Bidirectional Message Flow mechanism that allows both adapters to exchange information with CLIP and thereby enables indirect communication between adapters. We evaluate our method on five widely used datasets and compare it with recent representative detectors. Experimental results demonstrate its effectiveness in improving generalization. We have released the code at this https URL.

---


### 158. [Scent for Vent: Exploring Traditional Chinese Medicine Scents on Driving Fatigue in Autonomous Vehicles](https://arxiv.org/abs/2611.35887)

**<font color=#1a73e8>作者：</font>** Liang Luo, Nengyue Su, Yu Gu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Driving fatigue poses a critical threat to driving safety, especially in autonomous driving. While scent modulation alleviates it effectively, Traditional Chinese Medicine (TCM) scents, which are associated with emotions, have not yet been studied in this context. This study explores TCM scents' impact on driving fatigue via two experiments: Study 1 maps emotion-related TCM scents onto an arousal-valence space, empirically confirming their emotional influence; Study 2 uses a simulator to evaluate Argy Wormwood and Tangerine Peel across alertness, driving performance, and acceptance. Results show Argy Wormwood, with potent alertness but low comfort, suits short-term warnings; Tangerine Peel, moderately alerting but comfortable, fits long-term use. To the best of our knowledge, we are the first to quantify the TCM scents' emotional impact and their application in driving fatigue mitigation, these findings offer a novel, non-intrusive approach to designing in-car interactive environments aimed at improving driver well-being and road safety.

---


### 159. [Where They Appear Tells Who They Are: Book-Level Character Clustering in Manga](https://arxiv.org/abs/2611.35895)

**<font color=#1a73e8>作者：</font>** Siyuan Feng, Katsuhiko Hayashi, Hidetaka Kamigaito  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Grouping all appearances of the same character throughout a manga volume is a basic step toward story understanding. We study this task, book-level manga character clustering, in which the number of characters is not known in advance. Visual similarity alone is an unreliable cue: the same character may look substantially different across pages, while different characters may look alike. We observe that a character who has appeared recently is likely to appear again nearby, so where characters appear across pages and panels provides identity evidence beyond appearance. We propose presence-aware agglomeration, a trainable clustering method that progressively merges instances into groups, scoring each merge by visual similarity and group-level relative presence, which measures whether one group appears where the other is relatively active and is updated as groups grow. On Manga109, our method achieves the best clustering performance at both the book and page levels. It also improves clustering when transferred to another manga dataset without retraining and when combined with general-purpose visual encoders. Code will be made publicly available.

---


### 160. [Why Does Deepfake Detection Fail in the Real World? A Comprehensive Study and Dataset](https://arxiv.org/abs/2611.35896)

**<font color=#1a73e8>作者：</font>** Yuzhou Yang, Haoyue Wang, Chunyang Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The rapid evolution of deepfake technologies, particularly with the emergence of advanced AIGC models, erodes digital trust and is even weaponized for fraud and harassment. Although state-of-the-art detectors report high detection accuracy, they often fail in many real-world scenarios. This failure stems from a fundamental disconnect between controlled laboratory datasets and the ``in-the-wild'' characteristics of online content. To dissect this failure, we conduct a comprehensive study of real-world deepfakes. We present {DeepFake-MIX}, a comprehensive and challenging benchmark curated from 50,000+ video clips. The dataset uniquely incorporates: 1) content from major social platforms (TikTok, YouTube, etc.) with native disturbances, and 2) a diverse ecosystem of 26 AIGC-driven forgery techniques. Our evaluations reveal that current detectors, despite achieving near-perfect scores on existing datasets like FF++ (99.6\%). See their performance plummet heavily on DeepFake-MIX's collection of trending deepfakes from the real world, exposing critical vulnerabilities. Moreover, we study the detectors' behavior with different factors, e.g., occlusions, lighting, head positions and motions, etc. Our findings may provide the research community with a crucial diagnostic framework and a public dataset to build and validate the next generation of deepfake detectors that are robust to real-world challenges, which is a critical step towards mitigating the adverse social impacts of malicious AI-generated content.

---


### 161. [ClockRace: Temporal Graph Prediction from Addressed Time-Referenced Records](https://arxiv.org/abs/2611.35910)

**<font color=#1a73e8>作者：</font>** Tero Keski-Valkama  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Temporal graph benchmarks reward models that keep the right evidence about who interacted with whom, and when. We present ClockRace, a family of temporal graph predictors whose state is a set of sparse records addressed by the entities, pairs and relations that later queries name. Each record holds a few numerical history values and a time reference. An interaction updates only the records it addresses, and a query brings the records of its source and its candidates to the query time. Candidate-specific causes read these records, a small learned map turns each read into a hazard, and the prediction is the race among the candidates: the probability that a candidate's clock fires first, which is a softmax over log-hazards. On link, heterogeneous and knowledge-graph tasks, training draws each race's competitors from the training data by the rule the benchmark uses to sample its negatives. On 14 datasets of TGB and TGB 2.0, covering node affinity, link prediction, and heterogeneous and knowledge-graph forecasting, the mean test score over five seeds exceeds the best posted test score on each of these leaderboards, as read on 24 November 2026, and every seed exceeds it. Margins range from +0.002 MRR on tkgl-polecat to +0.46 MRR on thgl-myket. The models use no per-node embeddings, train 2,039 to 81,178 parameters, and run on one CPU thread per seed, or one GPU for the 1.2-million-entity tkgl-wikidata.

---


### 162. [HDBox3D: Box-Guided High-Resolution Processing for Efficient Interactive 3D Segmentation](https://arxiv.org/abs/2611.35925)

**<font color=#1a73e8>作者：</font>** Yuhi Chiba, Hiroshi Ishikawa  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interactive 3D point cloud instance segmentation enables users to iteratively refine object masks through corrective feedback. Existing methods repeatedly process the entire scene at every interaction, even though only a limited region around the target object is typically relevant. To address this inefficiency, we introduce FastBox3D, which constructs a localized interaction region from the previous mask and the latest feedback, substantially improving efficiency while maintaining segmentation accuracy. Building on this computational saving, we further propose HDBox3D, which extracts higher-resolution features within the localized region to improve segmentation quality while retaining much of the efficiency gain over the base model. In addition, we introduce Voxel Size Alignment (VSA) to mitigate the performance degradation due to the differences in point density between the training and target domains. VSA adjusts the voxel size according to the relative point spacing of the two domains, producing voxel representations at inference time that better match those observed during training. Overall, our approach achieves state-of-the-art or competitive performance across all four evaluated datasets: ScanNet, S3DIS, KITTI-360, and ScanNet++.

---


### 163. [TriDiT: Accelerating Video Editing via Dynamic Source Token Compression](https://arxiv.org/abs/2611.35927)

**<font color=#1a73e8>作者：</font>** Han Wu, Songhua Liu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Source-conditioned video editing repeatedly processes long source-token sequences across denoising steps and transformer layers, incurring substantial computational overhead. We propose TriDiT, a dynamic source-token compression framework for efficient video editing. TriDiT formulates representative selection as a budget-constrained, demand-weighted facility-location problem, combining local content complexity, predicted attention importance, and irreplaceability. The resulting sparse coverage objective is monotone submodular, enabling exact lazy-greedy selection with a $1-1/e$ approximation guarantee. With a default source-token retention ratio of 20%, TriDiT aggregates tokens into representatives while preserving per-position residuals. Compressed source states are processed within each layer group; at group boundaries, residual-based recovery approximately reconstructs all source positions before re-selection. This reduces source-side projection, attention, and feed-forward computation while retaining the full target layout. On MiniMax-H3-Base-Ref2VA, standalone TriDiT achieves a $2.49\times$ DiT-stage speedup with a small reduction in editing quality. Combined with Spark-H3 sparse attention and SpotEdit regional feature reuse, it achieves a $3.61\times$ DiT-stage speedup over the Dense baseline under the same seven-step inference configuration. Evaluations on UniVideo, UNIC, and Wan-VACE further demonstrate applicability across different source-conditioning interfaces.

---


### 164. [VideoBanana: Agentic Multi-Turn Conversational Video Editing](https://arxiv.org/abs/2611.35928)

**<font color=#1a73e8>作者：</font>** Jiayi Zhang, Xiangbo Gao, Vardhan Dongre 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video editing is often multi-turn and conversational. Within one session, a user gives instruction after instruction, and each result should reflect all of them so far. Each instruction depends on the conversation history, so it can revise or undo an earlier edit. Instruction-guided video editors, however, are built for a single request on the source video, and existing video editing benchmarks score each request on its own. We therefore introduce ChatVE-Bench, a benchmark of multi-turn, conversational video editing. Its 144 sessions of 5 to 8 turns add follow-up edits, revise earlier edits, undo any earlier step, and redo undone edits. Every turn is scored with a checklist built from the expected state of the session. On ChatVE-Bench, editors used turn-by-turn edit their own outputs again and again. After a few generations, their video quality falls, and so does the accuracy of new edits. They can undo only by issuing another edit, which often fails to restore what the undone edit replaced. We then propose VideoBanana, an agent that treats such editing as tracking the goal of the conversation over a tree of verifier-scored checkpoints. At every turn, it restates the full goal as atomic intents and chooses the entry video from any earlier checkpoint, so undo becomes backtracking and every output stays within a few generations of the source. It writes editor instructions for the intents that entry does not yet satisfy, executes them with a single-turn editing agent, and verifies the output against the goal. With the same editor, VideoBanana raises final-turn editing accuracy from 50.6 to 85.3 and content preservation from 60.3 to 76.2 over editing turn by turn. It undoes reliably and largely keeps video quality close to the source at every turn. We will release ChatVE-Bench, its evaluation code, and VideoBanana at this https URL.

---


### 165. [MAP: Remapping Runtime Intent in Database-Backed Model Context Protocol (MCP) Servers](https://arxiv.org/abs/2611.35948)

**<font color=#1a73e8>作者：</font>** Boyang Ma, XueLong Dai, Minghui Xu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Agentic systems increasingly delegate database access to Model Context Protocol (MCP) servers that execute model-directed Structured Query Language (SQL) using long-lived credentials. Although the database can authenticate the credential, it cannot determine whether an operation matches the issuing process's role. We study 254 public database MCP servers, covering 93.4% of the SQL-backed subset in two ecosystem corpora. We find that 81.5% request authority beyond the operation classes evident in their implementations, while 18.1% expose hardcoded credentials. An executable attack demonstrates how adversarial context can convert this excess authority into a destructive yet authenticated database operation. We present MAP (MCP-Aware Privilege Enforcement), which makes operational intent an independently enforced runtime invariant. MAP binds deployment-defined privilege ceilings to MCP server processes, attributes outgoing database operations to their issuers, and blocks out-of-role execution before it reaches the database, without modifying MCP servers or database engines. Across 123 operational servers, MAP preserves legitimate database behavior while enforcing process-scoped privilege boundaries. It adds 28$\mu$s mean query latency and reduces median throughput by 13.6%. Process-bound runtime enforcement can thus provide a practical security boundary for database access in agentic systems.

---


### 166. [A Case for Axis-Decoupled, Channel-Primary Vision Transformers without Auxiliary Modules](https://arxiv.org/abs/2611.35949)

**<font color=#1a73e8>作者：</font>** Aon Safdar, Mohamed Saadeldin  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Self-attention in Vision Transformers (ViTs) mixes information along the spatial-token axis, an operator quadratic in token count with weak locality priors, leaving high-resolution stages expensive and small-data training fragile. The dominant response keeps spatial attention as the primary mixer and adds machinery around it: hierarchical tokenization, convolutional stems and Q/K/V, or secondary channel branches. Even channel-aware models typically change only the axis while inheriting that spatial-first pipeline. We ask how far a deliberately simple alternative can go by making content-adaptive mixing 'channel-primary and co-designing the stage around it instead of grafting channel attention onto a spatial backbone. We introduce an axis-decoupling lens that views a stage through four design dimensions and assigns its two jobs to purpose-matched operators: depthwise convolutions extract spatial structure, while single-head self-attention over channel tokens mixes information adaptively, providing global context at linear spatial cost, without auxiliary modules. Trained from scratch, ADViT leads three evaluated from-scratch benchmarks, gaining +5.9 on CIFAR-100 and +4.6 on Tiny-ImageNet over larger spatial-attention ViTs; on ImageNet-1K it comes within 0.8 points of the strongest channel-aware ViTs at 40% fewer parameters, with the best accuracy-efficiency trade-off on ADE20K. We offer the lens and this evidence as a case for channel-primary mixing as first-class backbone design.

---


### 167. [Speech-based Person Retrieval](https://arxiv.org/abs/2611.35952)

**<font color=#1a73e8>作者：</font>** Ji Yucheng, Li Yang, Tang Yueqiao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While image-based person re-identification (ReID) and text-based person retrieval (TBPR) have achieved remarkable progress, acquiring target images or well-formed textual queries remains impractical in many real-world deployment scenarios. To bridge this gap, we introduce Speech-based Person Retrieval (\textbf{SPR}), a practical yet underexplored task that retrieves target pedestrians directly from spoken descriptions. First, we construct \textbf{Speech-PEDES}, the first large-scale benchmark for SPR. Curated through rigorous quality control, it comprises 37,128 images and 74,282 spoken descriptions across 12,003 identities, recorded by 912 speakers from 13 countries and regions. Second, we propose Progressive Speech-Person Alignment (\textbf{Pro-SPA}), designed to handle acoustic variability and modality discrepancies. Specifically, Pro-SPA integrates Identity-aware Speech Adaptation (ISA) to learn speaker-invariant global semantics, Local Speech-Segment Alignment (LSSA) to associate fine-grained appearance cues without explicit word-level segmentation, and Dual-Granularity Score Calibration (DGSC) to refine retrieval rankings. Extensive experiments validate the effectiveness of our method. Overall, we establish a standardized pipeline across data, modeling, and evaluation to serve as a reproducible baseline for future SPR research. The code and the Speech-PEDES dataset are publicly available.

---


### 168. [DexHLM: An Egocentric Dexterous Human Loco-Manipulation Dataset for Humanoids with Tactile Prediction](https://arxiv.org/abs/2611.35954)

**<font color=#1a73e8>作者：</font>** Zhenyu Wei, Haoyang Luo, Chixuan Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Humanoid whole-body loco-manipulation requires scalable and physically reliable demonstrations, yet existing human-object interaction (HOI) datasets lack direct contact supervision and egocentric observability, often resulting in physically inconsistent interactions. We present DexHLM, a multimodal egocentric HOI benchmark for humanoid whole-body dexterous manipulation, featuring synchronized tactile sensing, egocentric RGB-D, body motion, object trajectories, and hand motion across diverse spatial layouts and long-horizon activities. To improve physical consistency, we introduce a tactile-guided refinement pipeline that leverages measured pressure to correct hand-object interactions while preserving global motion fidelity. We further establish an Egocentric HOI Recovery method for tactile-guided reconstruction from first-person observations, along with an egocentric tactile prediction model that supplies contact evidence at recovery time. Together, our work provides a scalable and physically grounded foundation for learning humanoid whole-body dexterous interaction, pointing toward low-cost egocentric data collection for embodied intelligence.

---


### 169. [IrisMix: Compositional Makeup Transfer and Editing with Layered Diffusion](https://arxiv.org/abs/2611.35956)

**<font color=#1a73e8>作者：</font>** Chia-Ming Lee, Ming-Ching Chang, Xin Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Makeup design involves combining references, refining individual parts, and revisiting earlier choices. Diffusion-based makeup transfer produces realistic results, but its flattened outputs keep no explicit makeup, so subsequent revisions may require another generation pass that can alter identity and accepted regions. We introduce IrisMix, which couples explicit makeup layers for editing with diffusion rendering for appearance adaptation. One diffusion transformer with dual LoRAs first decomposes each reference into a bare face and reusable color and coverage layers by triangulation matting. After layers from one or more references are aligned and composed on the source face that receives the makeup, the same transformer renders the composite, correcting compositing artifacts and adapting the appearance to facial geometry and scene illumination. Because occluders are layers too, glasses can be lifted off before transfer and restored afterwards. The rendered result is an editable layer over the source face, so color, strength and selected regions can be adjusted without resampling. When a change needs another render, IrisMix recomposes cached layers on the source face instead of editing previous outputs. To train the decomposer and renderer, we construct LayerBeauty, which pairs portraits with explicit compositing layers: bare-first synthesis gives independent bare targets for everyday makeup, and makeup-first synthesis keeps intricate artistic designs. The decomposer beats layered and non-layered methods; composing its layers alone preserves identity best on three transfer benchmarks, and rendering further improves design fidelity. IrisMix decomposes and renders a full look in under 4 s, and over repeated edits it drifts far less in never-edited regions, enabling interactive and personalized makeup design.

---


### 170. [SLUSH: Spatially Consistent 3D Lung Shape Reconstruction from Unaligned 2D Clinical X-Ray](https://arxiv.org/abs/2611.35961)

**<font color=#1a73e8>作者：</font>** Martin Rath, Fabian Bongratz, Christian Wachinger  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing 3D anatomical structures from routine 2D X-rays has high potential to improve access to precise volumetric and shape-based assessments for treatment planning and diagnosis. However, real-world translation of existing methods is constrained by the widespread use of synthetic projections for development and testing. Critically, such synthetic datasets are perfectly aligned by construction, whereas real-world radiographs exhibit substantial variations in acquisition geometry due to imperfect positioning and imaging procedures. To address this gap, we propose SLUSH (Spatially consistent LUng SHape reconstruction), a framework for 3D shape reconstruction from unaligned bi-planar X-rays. A dedicated pose-estimation head predicts the acquisition geometry (i.e., the extrinsic X-ray parameters) before performing template-based reconstruction guided by deep image features. In contrast to prior work, SLUSH is trained on imperfect, separately acquired X-ray-CT pairs, reflecting routine clinical acquisition conditions and enabling scalable training on routinely acquired retrospective data. To enable evaluation under realistic acquisition variability, we introduce LIDC-RealPairs, a processed subset of the LIDC-IDRI dataset with real bi-planar X-ray-CT pairs. On bilateral lung shape reconstruction, SLUSH significantly improves over the state of the art, reducing surface reconstruction errors by 30.6% on LIDC-RealPairs and by 20.7% on an independent in-house dataset. We further demonstrate the utility of the reconstructed shapes for downstream 3D nodule localization using only bi-planar radiographs as input. Code and benchmark is available at: this https URL.

---


### 171. [Towards an environmental balance for nature](https://arxiv.org/abs/2611.35969)

**<font color=#1a73e8>作者：</font>** Jiali Li, Guowangchen Liu, Aiqing Zhu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Human activities are reshaping environmental systems by altering the flows and transformations of matter and energy. Steering these changes towards sustainability requires more than defining environmental thresholds and tracking indicators. It requires understanding which desirable environmental states can persist, what processes and relations sustain them and through which pathways systems can reach these states. Here we propose a computable first-principles state-path framework for environmental balance, linking natural processes and human activities to the emergence and dynamic maintenance of environmental states. By integrating physical principles with environmental data and artificial intelligence, this framework could make environmental states, their underlying balance relations and the pathways connecting them quantitatively tractable. Building it will require a foundation theory for understanding human-nature relations, charting pathways towards sustainable states and translating environmental goals into the technological capabilities needed to achieve them.

---


### 172. [Where to Cut? Adaptive Thresholds for Density-Ratio Few-Shot Segmentation](https://arxiv.org/abs/2611.35977)

**<font color=#1a73e8>作者：</font>** Rafael Sterzinger, Robert Sablatnig  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A deployed system meets new parts, objects, and domains faster than they can be labeled and trained for. Naturally, few-shot segmentation lends itself as a solution: the target is specified at inference time from a few annotated images instead. Since the emergence of vision foundation models, frozen features carry this setting untrained, leaving one question: how to turn them into a mask. INSID3 partitions the query, fixing the mask's granularity before the support is seen; FROST drops the partition and scores every token by a density ratio, reaching the resolution of the feature grid, only to fix the decision at the Bayes zero of an equal class prior. We measure what that constant costs: on an unchanged score field, the best per-episode cut is worth 14 mIoU more at one shot, and the margin grows with the support - a threshold calibrated on the support does not transfer to the query. We therefore read the cut from the query itself: a valley separator on the histogram of the score's positive part, corrected by shrinkage, with no threshold constant to tune. Across nine benchmarks spanning semantic, part, and personalized segmentation, we lead on all, reaching 58.6 mIoU (+3.9) at one shot; over FROST, the gains are largest where its equal-prior assumption is furthest off (+10.6 COCO-20$^i$, +10.0 LVIS-92$^i$). At five shots, we reach 66.0 mIoU (+2.3) and lead from one to ten shots; adaptive thresholding alone accounts for +7.2 / +8.5 of the gain.

---


### 173. [NibbleFlow: Sign-Exponent-Mantissa Refinement for 4-Bit Optical Flow](https://arxiv.org/abs/2611.35978)

**<font color=#1a73e8>作者：</font>** Xiao'ao Song, Chahat Deep Singh  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate optical flow relies on iterative refinement, yet the edge accelerators that small robots and other devices on batteries carry execute only static integer graphs and often leave just 4 bits per weight. Under this constraint, iterative networks lose much of their accuracy, and the networks designed for these chips are far less accurate to begin with. We trace this loss to a single layer, the linear output of the update block. Refinement needs steps whose sizes differ by more than a factor of one hundred, but a linear output represents them like a fixed point number. The rounding error of its weights therefore adds the same error to every update, however small, and this error accumulates over the iterations. We introduce SEM, an output layer that instead predicts each flow update as a floating point number with a Sign, an Exponent and a Mantissa. A rounding error then perturbs each update only in proportion to its size, while every output remains bounded and easy to quantize. Replacing only the output layer of existing networks such as RAFT-small and RAPIDFlow preserves their floating point accuracy and removes up to 86% of the error that 4-bit weights add. Built around SEM, NibbleFlow has only 0.51M parameters and runs on a Hailo-8 with most of its weights in 4 bits. It loses less than one pixel of EPE to its floating point version and cuts the Sintel error of the best deployable baseline by up to 45%, with 5.4 times fewer parameters.

---


### 174. [Task-Conditioned 3D U-Nets via Hypernetworks for Data-Scarce Medical Segmentation](https://arxiv.org/abs/2611.35983)

**<font color=#1a73e8>作者：</font>** Luca Hagen, Johanna P. Müller, Moritz Gmeiner 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training 3D segmentation models typically requires extensive expert annotation, which is costly and often unavailable for rare or low-prevalence pathologies. We propose a hypernetwork-based framework that amortises the prediction of parameters for compact 3D U-Nets, enabling task-specific specialisation from as little as a single annotated volume. By learning shared anatomical structure, such as coarse shape, scale, and spatial organisation, across organs and imaging modalities, the hypernetwork generates task-conditioned network parameters, allowing controlled adaptation to previously unseen but anatomically related targets without full retraining. We evaluate the proposed approach on the CT TotalSegmentator and Medical Segmentation Decathlon benchmarks. The method achieves strong one-shot performance for anatomically homogeneous structures (e.g., liver, spleen, atrium) and demonstrates stable few-shot adaptation for more heterogeneous or low-contrast targets (e.g., tumours, prostate). In regimes with two to four annotated volumes, hypernetwork-generated U-Nets consistently outperform pretrained baselines and substantially reduce the performance gap to fully supervised models while using minimal annotation. These results indicate that weight prediction serves as an effective task-informed prior for data-scarce 3D medical image segmentation.

---


### 175. [Quantile-Based Sequential Learning and Optimization](https://arxiv.org/abs/2611.35987)

**<font color=#1a73e8>作者：</font>** Nele Bertling, Kevin Tierney, Michael Römer  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Predict-then-optimize problems arise in resource allocation, production planning, and scheduling, where uncertain parameters must be predicted from contextual information before a decision is made. Unlike uncertainty in objective coefficients, uncertainty in the constraints can render solutions infeasible, and the cost of correcting must be accounted for. Integrated learning and optimization (ILO) methods address this by embedding the optimization problem into the training process, which requires repeated optimization and problem-specific differentiable approximations of the otherwise non-differentiable decision loss. This paper proposes a Quantile-based Sequential Learning and Optimization (QSLO) approach that predicts a conditional quantile of the uncertain parameters and uses the quantile level as a single control parameter for the feasibility vs. (post-hoc) regret trade-off, which, unlike a mean prediction, can be adjusted as correction costs change. Compared against ODECE, a state-of-the-art feasibility-aware ILO method, QSLO significantly outperforms it on two multi-dimensional knapsack variants with uncertain weights or capacities and performs comparably on a brass alloy production problem with uncertain ore quantities, while training one to almost three orders of magnitude faster when the inner optimization is expensive. These results indicate that choosing a suitable quantile and a model that fits the data is sufficient for a competitive trade-off, without the differentiable learning pipelines advocated in the ILO literature.

---


### 176. [Structure Meets Attributes: A Sparse Graph Kernel Built from Neighborhood Pairs and Paths](https://arxiv.org/abs/2611.35991)

**<font color=#1a73e8>作者：</font>** Cosmina Simionescu, Fabrizio Costa  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph learning methods often require extensive tuning, while incorporating continuous node attributes into graph kernels can be computationally expensive. To tackle these issues we introduce the Neighborhood Subgraph Pairwise Path Kernel (NSPPK), which maps graphs with continuous node attributes into high-dimensional sparse feature vectors. NSPPK encodes graph structure through hashed pairs of rooted subgraphs augmented with shortest-path connectors, and incorporates continuous attributes through structure-dependent aggregation. This avoids attribute discretization and allows graph similarities to be computed as inner products between explicit feature vectors. Graph vectorization is deterministic, requires no training, and can be performed independently across graphs in parallel. With fixed structural parameters and bounded local adjacency sizes, its computational complexity is linear in the number of nodes. We examine the kernel's discriminative properties and sensitivity to structural and attribute perturbations. Across six graph classification benchmarks, NSPPK achieves the best average accuracy rank among the evaluated graph kernels, without dataset-specific structural parameter tuning. Used as a vectorization method with XGBoost, it achieves higher mean classification accuracy than the evaluated neural baselines on five of the six datasets. Further experiments on QM9 and MolPCBA assess vectorization efficiency and applicability to larger molecular datasets. These results show that explicit sparse graph kernels can provide an effective alternative to learned graph embeddings for attributed graph classification.

---


### 177. [Exploring the Temporal Design of Olfactory-Auditory Takeover Reminders in SAE Level 3 Automated Driving](https://arxiv.org/abs/2611.35994)

**<font color=#1a73e8>作者：</font>** Jiuyi Wang, Liang Luo, Yu Gu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Conditional automated driving requires drivers to resume control after monitoring. We examine olfactory-auditory takeover reminders as a temporal evidence problem: software cueing, manual actuation, odor arrival, and perceptual detection need not coincide. We developed a CARLA-based instrument and conducted an exploratory study using three arrangements: audio only, a scent-release cue aligned with the auditory takeover request (TOR), and an earlier scent-release cue. Technical interruptions left 33 analyzable TOR trials from 18 participants. Retrospective odor detection was reported in 8/13 aligned observations but only 2/8 earlier-cue observations, while odor arrival and perceptual onset were unmeasured. Behavioral, safety, and subjective measures showed divergent patterns. We contribute an event-level temporal representation, a five-step evidence-accounting workflow, and replication requirements for latency-bearing multimodal channels. Behavioral and interview patterns are treated as hypothesis-generating rather than evidence for optimal timing, perceptual ordering, or cognitive mechanisms.

---


### 178. [CoE-Agent: Co-Evolving Patient-Doctor Agents via Interactive Policy Graph Optimization for Clinical Decision Making](https://arxiv.org/abs/2611.35995)

**<font color=#1a73e8>作者：</font>** Guolin Huang, Wenting Chen, Linlin Shen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Clinical Decision Making (CDM) requires integrating heterogeneous information across sequential diagnostic stages while interacting with patients whose behaviors are often non-stationary and unreliable. However, existing medical agents are typically trained against cooperative patient simulators and tackle each clinical task in isolation, making them fragile to dynamic patient behaviors and unable to capture inter-task dependencies essential for globally coherent decision-making. To address these issues, we propose CoE-Agent, a co-evolving patient-doctor agentic framework that learns globally coherent CDM strategies via interactive policy graph optimization. First, Dynamic Patient-Doctor Co-Evolutionary Learning pairs a Dynamic Patient Agent, which maintains an evolving cognition state to simulate non-stationary behaviors, with an Interactive Policy Graph-Based Doctor Agent that generates DAG-structured policy graphs unifying interactions, tool invocations, and reasoning steps. The doctor agent is then optimized via Interactive Policy Graph Optimization (IPGO), which jointly enforces structural validity and task-aligned correctness through reinforcement learning. Second, Cross-Task Policy Graph Consolidation and Unified Model Learning prunes low-value nodes, aggregates high-value nodes across tasks while filtering redundancy, and distills a unified policy planner with task-specific decision models for globally coherent decision-making. Experiments on MedChain and ClinicalBench show that CoE-Agent surpasses state-of-the-art baselines by 11.13% and 23.63% in average score, while achieving up to 19.5$\times$ faster inference. The source code is available at this https URL.

---


### 179. [Identity-Conditioned Video Retrieval from Reference Photos and Descriptions](https://arxiv.org/abs/2611.36000)

**<font color=#1a73e8>作者：</font>** Anas Filali Razzouki, Killian Steunou, Khalil Guetari 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Retrieving video shots in which specific people, identified by reference photos, perform particular actions requires jointly reasoning about identity and action. While existing person-centric retrieval benchmarks focus on single-person queries, retrieving interactions between multiple referenced people remains largely unexplored. We introduce CAST (Character-Aware Shot reTrieval), a benchmark for identity-conditioned video retrieval in which queries combine reference photographs with natural-language descriptions of actions or interactions. Built from LSMDC v2, CAST comprises 10,727 training queries and 783 test queries, including 195 multi-person queries, over a gallery of 5,210 test shots. Its hard negatives share either the queried identities or the described action, challenging models to account for both. We further investigate how multimodal embedding models can be adapted to this task by distilling a task-specific reranker and incorporating facial identity supervision during training. The resulting models retrieve shots through precomputed gallery embeddings without explicit face matching at inference. CAST-8B achieves 49.7% mAP, outperforming the strongest face-based baseline by 13.3 percentage points, while CAST-2B achieves 43.3% mAP at 66 ms per query, 1.7x faster than this baseline. Our training more than doubles the mAP of the zero-shot embedding models. On the ITCPR composed person retrieval benchmark, our framework achieves state-of-the-art R@1 and mAP with reranking. We will publicly release the benchmark, associated data, and trained models.

---


### 180. [Measurement-Triggered Channel Memories for Irregularly Sampled Clinical and Wearable Time Series](https://arxiv.org/abs/2611.36001)

**<font color=#1a73e8>作者：</font>** Tero Keski-Valkama  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Irregularly sampled multivariate time series record each channel at its own times, and whether and when a channel is measured carries information. We classify such records with a small model that processes the record as a sequence of measurement events. Every channel owns a slot that is written only when that channel is measured; it keeps exact running statistics of the channel, a decaying value vector and the time of its last measurement. Each measurement is compared with learned thresholds in its own channel's units before any cross-channel mixing, and a shared temporal state of decaying and rotating modes is carried over the actual elapsed time between measurements. On the five standard splits of the P19 sepsis benchmark, the model reaches a test AUPRC of 63.9 +/- 3.9, the highest published under this protocol (next: 62.3), and an AUROC of 91.6 +/- 2.2, equal to the best published value under this protocol, with 62,681 parameters trained on one CPU thread. Paired over the same splits, removing the temporal state and the decaying value vectors from the readout costs AUPRC on every split (6.7 points on average), and the model leads gradient-boosted trees fitted to the same per-channel statistics by 2.1 +/- 1.8 AUPRC points, on four of five splits (p = .063); an independent rerun on a second host leads them on all five (+2.6 +/- 1.4, p = .014). Those trees score AUROC 91.4 and AUPRC 61.8; among published five-split results only two deep models exceed them, each on one of the two metrics, which makes them a baseline the field should report. On PAMAP2 activity recognition the model reaches 97.8 +/- 0.7 accuracy with 46,316 parameters, behind the best published 98.3; on P12 mortality it reaches 87.1 AUROC, behind the best published 88.5. All results are research benchmark results on public retrospective data.

---


### 181. [Bayesian Active Clustering with Oracle Noise](https://arxiv.org/abs/2611.36003)

**<font color=#1a73e8>作者：</font>** Anri Patron, Collin Leiber, Kai Puolamäki  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Active clustering methods query an oracle for pairwise similarity constraints (must/cannot-links) and use the answers to steer the clustering toward the partition aligned with their domain knowledge. Existing methods assume noise-free oracle answers or a known error rate, fix the number of clusters in advance, or ignore the distance information. We propose Bayesian Active Clustering with Oracle Noise (BACON), a Bayesian active clustering method that combines a nearest-neighbor distance-dependent Chinese restaurant process prior with a noisy-oracle likelihood. The number of clusters and the oracle's error rate are inferred jointly with the partition, so erroneous answers can be overridden by later evidence. Queries are selected by expected information gain, which reduces to uncertainty sampling on posterior predictive must-link probabilities. On 16 datasets across tabular, text, and image data with error rates up to 20%, BACON achieves the best average rank against the state of the art.

---


### 182. [TESSAL: Chain Tensor-Sketched Deep Analytic Continual Learning](https://arxiv.org/abs/2611.36006)

**<font color=#1a73e8>作者：</font>** Owen Whitaker, Meilin Chen, Arjun Subramanian 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Analytic class-incremental learning (ACIL) achieves exact equivalence to full-replay training---absolute memorization---by maintaining additive second-order sufficient statistics over frozen pre-trained features. Yet this guarantee has remained restricted to single-layer linear heads: extending exact sufficient statistics to depth-$L$ nonlinear networks causes the moment tensor to scale as $O((d{+}1)^{2L})$, reaching hundreds of terabytes even at $L{=}2$. We show that deep analytic continual learning can be realized in strictly polynomial space and wall-clock seconds without storing exemplars or optimizing synthetic surrogates. Our key insight is to pair \emph{input-coupled multilinear} heads---decoupled-gate MLPs, GaLU, and $\Pi$-Nets---with a recursive left-to-right \emph{Chain TensorSketch} that compresses the $L$-fold outer product into additive $O(m^2)$ sufficient statistics in a single streaming pass, independent of both sample count $N$ and depth $L$. On the model side, we prove that contracting the exponentially large parameter tensor through the exact same sketch requires \emph{zero parameter-side FFTs}, collapsing to $L{-}1$ sparse shift-and-hash steps. Theoretically, Chain TensorSketch reduces depth variance from flat sketching's $O(3^L/m)$ blow-up to linear $O(L/m)$, induces a non-negative implicit functional tensor-norm regularizer, and admits exact closed-form final-layer elimination via Variable Projection with inverse-free Envelope gradients. Across seven ViT-B/16 benchmarks and three million-scale streams past the $N^*{\approx}130k$ storage crossover (ImageNet-1K, Places365, iNat21), TESSAL outperforms shallow analytic heads by $+1.4$--$3.0$ pts at matched $0.40\,GB$ state while matching or surpassing $10\times$--$21\times$ larger full replay in under $30$ seconds.

---


### 183. [Avatar-Based Conversational AI Assistants in Engineering Education: Towards Process Automation in Chemical Engineering](https://arxiv.org/abs/2611.36007)

**<font color=#1a73e8>作者：</font>** Fiammetta Caccavale, Carina L. Gargalo, Magdalena Skowyra 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The rapid adoption of conversational artificial intelligence (AI), i.e., technologies such as chatbots and virtual agents that allow users to interact with computers using natural language, in higher education is reshaping established teaching models and student support systems. Although enthusiasm for these tools has spread between teachers and students, critical gaps remain regarding the measurable impact of these tools on student retention and academic performance. This study investigates the pedagogical efficacy of replacing traditional human instructors with AI-driven avatars in a specialized audit role-play exercise. We evaluate student performance and perceptions across three distinct environments: a human-led, text-based chatbot, and an avatar-based interface. Our findings demonstrate that all three modalities achieve statistically comparable academic outcomes. Despite this parity in high-level success, qualitative analysis reveals marked divergences in user experience; while students identified higher levels of "authentic immersion" and effective, although complex, information-gathering in human-led settings, they expressed a stronger preference for the future integration of AI and avatar-based tools despite concerns regarding algorithmic hallucinations and structural execution. The results indicate that while AI-driven tools successfully match traditional benchmarks, their implementation requires a fundamental redesign of instructional scaffolding, including enhanced prompt engineering training and carefully defined learning objectives. Beyond the classroom, this research highlights the broader applicability of conversational AI for professional training, onboarding, and automation within the process and pharmaceutical industries. This work provides a scalable framework for the responsible, human-centric deployment of AI technologies in both educational and industrial contexts.

---


### 184. [Auditable Machine: AI Auditing for Pre-teens](https://arxiv.org/abs/2611.36017)

**<font color=#1a73e8>作者：</font>** Luis Morales-Navarro, Luke Connelly, Yasmin B. Kafai 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Over the past five years, several efforts have been made to engage young people in AI auditing learning activities. These efforts show that auditing can support teenage learners to systematically evaluate AI systems they engage with in their everyday lives. However, making auditing age appropriate for pre-teens remains a challenge. In addition, school restrictions, privacy issues, and the non-deterministic nature of generative models and their rapid development make it difficult to implement such activities in classrooms. In this paper we introduce Auditable Machine, an auditable web-based tool designed for pre-teens to investigate the behaviors of an image generator. The system has constrained inputs, predictable child-safe outputs, and behaviors that are intriguing but not emotionally charged. We conducted a learning activity in a school and science center with a total of 44 participants, ages 10-13 years, in North America and Scandinavia to evaluate how the tool might support them in investigating system behaviors. This paper contributes an exemplar auditing tool for pre-teens; pre-teens' emergent strategies when auditing using the tool; and design recommendations for auditing activities.

---


### 185. [Principled Data Generation for MetaBBO via Active Task Selection](https://arxiv.org/abs/2611.36019)

**<font color=#1a73e8>作者：</font>** Rong-Xi Tan, Jia-Ting Li, Ming Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Meta-Black-Box Optimization (MetaBBO) aims to acquire generalized optimization strategies by training on extensive sets of functions. While traditional approaches predominantly rely on fixed benchmarks, recent efforts have shifted towards maximizing landscape diversity to broaden training distribution coverage. However, we identify a critical Diversity-Quality Gap: Simply increasing landscape variety often yields tasks that are misaligned with the agent's evolving capabilities. To address this, we propose Hierarchical Active Task Selection (HATS), a principled framework that constructs an automated curriculum based on the agent's potential for improvement. HATS introduces a regret-based utility metric measuring the performance gap between the current policy and a reference optimizer to guide a bi-level selection process. Specifically, it combines a multi-armed bandit for dynamic function class weighting with an active sampler for parameter replay. Experiments demonstrate that HATS significantly outperforms diversity-driven baselines and achieves superior generalization on real-world tasks with fewer training steps, highlighting the value of quality-based data generation in MetaBBO.

---


### 186. [Beyond Realism: Evaluating Generative Data Through Downstream Tasks and Distributional Diagnostics](https://arxiv.org/abs/2611.36020)

**<font color=#1a73e8>作者：</font>** Cosmina Simionescu, Fabrizio Costa  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Evaluating generative data is difficult because resemblance to real data does not guarantee downstream value, different metrics can favor different generators, and finite samples make those comparisons uncertain. We propose GUIDE (Generative Utility and Indistinguishability Diagnostic Evaluation), a protocol for evaluating generated datasets through downstream tasks. GUIDE assesses whether generated samples (1) preserve predictive signal, (2) improve performance beyond an equally sized addition of real data, (3) can be distinguished from real samples, and (4) mix locally with real samples within task classes. This diagnostic view distinguishes predictive redundancy from distributional resemblance. We derive conditional finite-sample bounds to motivate metric-specific acceptance screens and compare generators while accounting for evaluation uncertainty. In controlled perturbation experiments, we test GUIDE against pre-specified failure hypotheses. As the share of training-set copies increases, local similarity rises while augmentation gains decline. This divergence shows that greater resemblance to real data does not necessarily mean greater value for downstream learning. We also demonstrate full or partial applications of GUIDE to graph, image, and text generators.

---


### 187. [Error-Guided Bellman Calibration for Semi-Offline Value Estimation](https://arxiv.org/abs/2611.36021)

**<font color=#1a73e8>作者：</font>** Tetsuro Morimura  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study semi-offline value estimation, where a small on-policy sample supplements a large off-policy dataset. This regime is common in recommender systems and pre-deployment A/B testing, and the challenge is to use the limited on-policy data to correct systematic bias in a given value predictor. Recent work on Bellman calibration (BC) gives a post-hoc, model-agnostic correction along the predicted value. We propose Error-Guided Bellman Calibration (GBC), which trains an error model on the on-policy sample and calibrates the predictor along this learned error axis. We bound the refinement term, which measures the part of the prediction error that calibration along this axis cannot remove, in terms of the accuracy of the error model. Under low-dimensional structure and an assumed error-model rate, we show that this bound adapts to the intrinsic dimension rather than the state dimension, and we give a finite-sample bound in which this structure enters only through the refinement term. On a synthetic MDP, a customer relationship management simulator, and D4RL tasks, GBC reliably reduces the error of the given predictor and consistently improves on BC.

---


### 188. [Simple Endpoint Reward Finetuning](https://arxiv.org/abs/2611.36026)

**<font color=#1a73e8>作者：</font>** Romeo Passaro, Francesco M. Ruscio, Ishan Nath 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reward fine-tuning adapts pretrained diffusion and flow models to meet downstream objectives by optimizing a specified reward. Rewards are evaluated on generated samples, while fine-tuning must improve the dynamics at intermediate noisy states. Propagating reward gradients backward through sampling trajectories provides a training signal at these states, but incurs substantial computational cost. Existing first-order alternatives reduce this cost through approximations, often using few-step sample predictions and evaluating reward gradients off-policy. To address these limitations, we introduce SIMPLE ENDPOINT REWARD FINETUNING (SERF), a simple regression objective that turns endpoint reward gradients into training targets at noisy states. SERF generates a sample, computes its reward gradient, and independently re-noises the sample to obtain intermediate training states, where the model's velocity is regressed toward the reference velocity shifted by the endpoint reward gradient. We motivate this simple objective through stochastic optimal control, replacing costly gradient transport with a principled approximation to the true reward gradient direction. Each endpoint reward gradient can supervise multiple independently re-noised states, decoupling endpoint generation from optimization. When post-training Stable Diffusion 3.5 Medium on PickScore and HPSv2.1, SERF achieves favorable trade-offs among reward improvement, image quality, and output diversity compared with existing methods. SERF is shown to be highly efficient, substantially improving training efficiency relative to other first-order finetuning methods while remaining effective with as few as five sampling steps per training rollout.

---


### 189. [Fisher-Rao Geodesic Attention: Spherical and Hyperbolic Attention from Information Geometry](https://arxiv.org/abs/2611.36027)

**<font color=#1a73e8>作者：</font>** Eduardo Quiñelen Rojas, Miguel Contreras Torrejon  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We propose attention in which queries and keys are probability distributions and the score is their exact Fisher-Rao geodesic distance. Once the family is chosen, invariance under sufficient statistics fixes the metric up to scale: categorical tokens give a spherical kernel, isotropic Gaussian tokens a hyperbolic one, and Euclidean distance attention is the flat Gaussian location family. The Gaussian kernel is hyperbolic distance attention in half-space coordinates; its exact distance costs one matrix multiplication plus an elementwise arccosh (2.3-2.8x a dot-product module on CPU). On Dyck-2 with matched parameters and a fixed budget, accuracy beyond the training length ranks dot-product 85.8% < spherical 86.6% < hyperbolic 88.4%, with the same margin within it, so the kernel learns nested structure better rather than extrapolating separately; the contrast holds over 20 paired seeds (+2.10 pp, 95% CI 1.74-2.46), is larger in one 19M-parameter configuration (+4.7 pp, 3 seeds) and persists with rotary positions (+1.82 pp, n=20, pre-registered). With Gaussian tokens fixed, it beats Wasserstein-Bures and KL kernels, and a variant without per-token scales keeps most of the gain: the evidence points to the geodesic kernel, not yet separating curvature from slow score growth. With untrained absolute positions, a norm-capped variant degrades less than dot-product attention beyond the training length on code and English prose (pre-registered), but not on Spanish clinical text; these small models are near character-bigram quality. Pre-registered probes find second-layer query scales narrowing and key scales widening with nesting depth, a decodable code whose removal from the query scales costs 0.15 pp beyond the training length (0.41 pp within it). A reimplementation of curvature-adaptive routing (CAT) shows no significant difference. Negative results are reported alongside the positive ones.

---


### 190. [Do Feature Attributions Need Generative Flows? A Theoretical and Empirical Reality Check](https://arxiv.org/abs/2611.36030)

**<font color=#1a73e8>作者：</font>** Emre Kavak, Christian Wachinger  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Integrated Gradients (IG) rests on a principled axiomatic foundation, yet its standard black-baseline straight-line formulation suffers from baseline blindness and out-of-distribution artifacts. Recent work replaces simple IG with curved trajectories from diffusion and flow-matching models, reporting strong gains while altering multiple design factors at once. Through a baseline--path decomposition, a systematic analysis of recent methods, and controlled experiments, we debunk the claim that generative paths benefit IG. Our framework separates baseline selection from path geometry, showing that exact Euclidean quadratic optimal-transport flows collapse to straight lines and that recent generative explainers confound baseline shifts with curved trajectories. Across vision benchmarks, architectures, and generative backends, neither curved generative paths nor input-specific baseline pairings (couplings) consistently improve attribution quality; instead, a simple generator-free Gaussian baseline matches or outperforms heavy generative flows at zero generator cost, and averaging straight lines over independent Gaussian baselines (Expected Gaussian IG) achieves the strongest performance overall. Our results demonstrate that generative attribution pipelines must be ablated sequentially, separating baseline distribution, input-specific pairing, and trajectory curvature, against straight-line and random-baseline controls before attributing gains to learned manifolds or flows. Our code is available at this https URL.

---


### 191. [CHORD: Learned Chunk-Conditioned Watermarking for Autoregressive Image Generation](https://arxiv.org/abs/2611.36032)

**<font color=#1a73e8>作者：</font>** Zheyu Fu, Leyi Pan, Ruchang Yao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autoregressive (AR) image generators sample discrete vector-quantized (VQ) tokens, where watermarks bias logits toward a greenlist and verify images by scoring re-encoded tokens. Yet content-preserving edits alter 10% to 96% of recovered tokens. This token drift creates a dilemma: hashing preceding token IDs is brittle as any change randomizes downstream greenlists, whereas a fixed global greenlist survives edits but leaves frequency biases that let attackers infer and remove it. How can greenlists vary with context for secrecy yet remain recoverable after edits?
To resolve this dilemma, we propose CHORD, summarizing each preceding token chunk by its normalized mean codebook embedding rather than discrete IDs. A lightweight network smoothly maps this summary to vocabulary biases while decorrelating greenlists across contexts. Since edits mostly replace tokens with nearby codebook neighbors, recomputed greenlists stay stable after editing yet vary across images.
On LlamaGen-B, CHORD keeps high post-edit greenlist overlap while exact chunk hashing drops to chance, matching global KGW on aligned edits and beating one-token KGW by 0.175 mean AUROC on rotation and cropping. With 500 queried images, frequency removal collapses global KGW to 0.015 AUROC, whereas CHORD retains 0.943 and holds context-clustering inference near chance (0.536 accuracy). CHORD thus resists both edits and rule extraction while surpassing existing AR watermarks on diffusion regeneration and most geometric attacks across LlamaGen-B and LlamaGen-L at comparable quality. Code: this https URL

---


### 192. [From Story to Staging: 3D Figures, Camera, and Light References Learned from Film](https://arxiv.org/abs/2611.36037)

**<font color=#1a73e8>作者：</font>** Yunge Wen, George Xi Wang, Chengze Li  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Composing multi-person scenes requires translating narrative relationships, actions, and emotions into spatial arrangements, poses, camera viewpoints, and lighting. Existing generation methods either offer limited geometric control or require artists to specify layouts manually. We study text-to-staging, the task of generating editable 3D compositions directly from short narrative briefs. We present ArtStage, a two-stage framework that connects narrative understanding with geometric generation through interpretable staging labels. A text model predicts individual poses, pairwise relationships, camera framing, and lighting labels. A conditional flow-matching model then generates SMPL bodies, camera parameters, and lighting descriptors. We train both stages on 67,679 film stills with reconstructed stagings and narrative briefs. On held-out test stills, ArtStage achieves 62.4% label agreement, outperforming direct text-to-3D generation (57.8%) and retrieval (50.4%). Its outputs are preferred by a vision-language judge and nine expert illustrators. The labels also enable targeted edits while largely preserving the remaining composition.

---


### 193. [SVD-Fusion CAM: Spatially Resolved Gradient Weighting and Resolution-Aware Fusion for Class Activation Maps](https://arxiv.org/abs/2611.36040)

**<font color=#1a73e8>作者：</font>** Newsha Shahbodaghkhan, Maryam Amirmazlaghani, Mohammad Rahmati 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Gradient-based Class Activation Mapping (CAM) methods such as Grad-CAM weight each feature map by the spatial average of its gradient. We show that this average is a projection onto a fixed spatial direction, the uniform vector, and we prove that the resulting weights incur a larger first-order attribution error than any rank-one estimate of the gradient matrix, with equality only when the gradient is spatially flat. SVD-Fusion CAM replaces the fixed direction with the dominant direction estimated by a singular value decomposition of the joint spatial-channel gradient matrix, and keeps the low-rank reconstruction as a spatial weight map rather than a scalar. The map minimises the first-order attribution error among all rank-k weightings, contains Grad-CAM and HiResCAM as the two limiting cases, and is invariant to the sign ambiguity of singular vectors. We further treat the choice of explained layers as a design decision in its own right: because a map cannot resolve detail finer than one feature-map cell, the number of cells a target occupies bounds the attainable precision, which yields a layer-selection criterion and predicts that multi-scale fusion helps in proportion to how small the target is. Experiments on BRISC 2025 brain MRI and PASCAL VOC 2012 against eight baselines confirm this prediction. On brain MRI the method improves localisation lift by 14.4% and pointing-game accuracy by 71% over HiResCAM, the strongest baseline, with large paired effect sizes; on the larger objects of VOC it remains the best method in lift and pointing game with a smaller margin. The method adds one thin SVD to a single backward pass, a 3% overhead over Grad-CAM.

---


### 194. [From Class-Centric to Joint Class-Property Modeling in CLIP-Based Continual Learning](https://arxiv.org/abs/2611.36047)

**<font color=#1a73e8>作者：</font>** Zhiming Xu, Huiyu Yi, Baile Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Although CLIP-based continual learning has achieved promising performance, existing methods primarily focus on continual class prediction from inputs, largely overlooking the explicit prediction of properties that characterize objects at different granularities. Such properties provide complementary cues for class discrimination, but exploiting them in continual learning requires reliable property prediction and effective preservation of previously acquired property knowledge as new classes arrive. We propose Separated Training with Reliability-Aware Interaction for Dual Estimation (STRIDE), a framework that jointly performs classification and property prediction in continual learning. STRIDE introduces a property prediction pathway that models object properties from global and local features. Property-derived evidence both refines the representations used for base classification and feeds a separate property-to-class classifier, producing complementary class logits that combine with the base logits for final prediction. To reduce interference between pathway establishment and property-guided classification, STRIDE adopts two-stage learning: Stage A independently establishes the classification and property prediction pathways, while Stage B optimizes property-guided representation enhancement and property-to-class prediction. Extensive experiments across multiple continual learning benchmarks demonstrate that STRIDE achieves superior classification performance while maintaining strong property prediction performance.

---


### 195. [Aligned, yet distinct: Shared--Private Factorization of Multimodal Representations with Formal Guarantees](https://arxiv.org/abs/2611.36054)

**<font color=#1a73e8>作者：</font>** Huyen Vo, María Martínez-García, Jonas Fischer 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Factorizing multimodal representations into shared and private (i.e., modality-specific) information requires capturing all and only cross-modal invariant information in the shared component, while preserving the remainder in private components. We introduce FAnchor, an end-to-end framework that achieves this factorization using lightweight adapters on pretrained embeddings and two complementary objectives. First, AnchorNCE aligns shared representations to a common anchor defined by their arithmetic mean, scaling linearly with the number of modalities. Importantly, it formally guarantees block-identifiability of the shared information, and allows for a fine-grained control of private-to-shared leakage with a single hyperparameter. Second, the private representations are optimized using a Matryoshka-like reconstruction loss with two terms: one that prioritizes reconstruction from the shared anchor alone, and another that refines the reconstruction by capturing modality-specific information in the private representations. Across controlled and real-world benchmarks, FAnchor achieves competitive or superior information preservation--leakage trade-offs over state-of-the-art methods, while improving robustness by nearly halving the retrieval rate of adversarial samples on RoCOCO.

---


### 196. [CORE: Cayley-Parameterized Rotating Embeddings for Object Discovery](https://arxiv.org/abs/2611.36056)

**<font color=#1a73e8>作者：</font>** Despoina Touska, Pascal Cerfontaine  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Inspired by the brain's use of neural synchrony for object binding, synchrony-based neural networks provide a promising framework for Object-Centric Learning (OCL). Recent architectures such as Rotating Features (RF) extend synchrony-based representations beyond 2D complex-valued activations by modeling features as \(n\)-dimensional vectors on a hypersphere. However, RF induces phase shifts through additive latent biases. From a geometric perspective, these biases correspond to translations in feature space, which can alter feature magnitudes and entangle phase-based object affiliation with magnitude-based semantic strength. We propose CORE (Cayley-Orthogonal Rotating Embeddings), a geometry-preserving extension of RF that replaces additive biases with learned orthogonal transformations along the rotation dimension. CORE uses a rank-2 Cayley parameterization to learn per-channel phase updates that preserve feature norms. By rotating features directly in the rotation space, CORE enables object-affiliation updates without altering semantic magnitude, providing a principled orthogonal mechanism for unsupervised object discovery. Evaluations on both synthetic and real-image datasets validate the effectiveness of this approach.

---


### 197. [GeoDINO: A Unified Geometry-Aware Framework for Multimodal Remote Sensing Semantic Segmentation Across Domains](https://arxiv.org/abs/2611.36058)

**<font color=#1a73e8>作者：</font>** Shufan Cheng, Huatao Shang, Liang Yin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Optical imagery and digital surface models (DSMs) provide complementary appearance and geometric cues for remote sensing semantic segmentation. In practice, pixel-wise labels are costly and cover only a few regions, so segmentation trained on labeled regions has to be accurate both on these regions and on new regions without labels. However, existing multimodal segmentation methods, including recent foundation-model-based ones, focus mainly on in-domain accuracy and pay less attention to generalization across domains, whereas domain generalization (DG) methods target cross-domain generalization but are designed mainly for single-modal optical imagery. To this end, we propose GeoDINO, a unified geometry-aware and parameter-efficient framework that learns from a single labeled source domain and remains accurate both in-domain and on unseen target domains. GeoDINO uses DSM geometry to guide a frozen DINOv3 encoder: GeoPrior derives pairwise structural relations from the DSM, and geometry-aware low-rank adaptation (GeoLoRA) injects them as an attention bias into the optical branch during parameter-efficient fine-tuning (PEFT). A deformable sparse cross-attention (DeSCA) module then selects which cross-modal interactions are fused, and a multimodal masked image modeling (mmMIM) objective with random single-modality masking trains the model under incomplete observations. On five in-domain tasks on ISPRS Vaihingen, ISPRS Potsdam, and MMHunan, GeoDINO improves mean intersection over union (mIoU) by 1.20% on average over existing single-modal and multimodal segmentation methods. On eight cross-domain tasks covering region shift, spectral shift, and their combination, it improves mIoU by 1.23% on average over source-only domain-adaptation architectures, single-modal remote sensing DG models, and same-framework PEFT variants.

---


### 198. [pyconformal: Exact and Fast Conformal Prediction for Tabular Data and Time Series](https://arxiv.org/abs/2611.36063)

**<font color=#1a73e8>作者：</font>** Valery Manokhin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Conformal prediction is used for its guarantee: if calibration and test data are exchangeable, a 90% split-conformal interval covers at least 90% of the time, for any model and any calibration size. That guarantee belongs to an exact procedure, and software loses it through small choices. We audited thirteen Python and R packages on data where the guarantee must hold, reading five conformal libraries module by module, and found about thirty faults. Two forecasting libraries cover 63% at a 90% target with their default of two calibration windows. One library's prediction sets cover 45% when rows are predicted one at a time. Two implementations of adaptive conformal inference clip the working level and lose the guarantee that defines the method. The basic split-conformal routines of the main libraries met their level in every test. We present pyconformal, an MIT-licensed package that implements about thirty conformal methods for regression, classification, probability calibration, predictive distributions, time series and panel data behind one interface. Every method is tested against its definition, against reference code where it exists, and against its guarantee. The package also contains algorithmic improvements: an exact Venn-Abers kernel in integer arithmetic, rank trees for online methods, closed forms for conformal predictive distributions, CV+ in 3 megabytes where MAPIE needs 3 gigabytes, and a repaired rule for conformal interquantile regression. With identical output, Venn-Abers calibration on a million points takes 0.37 seconds against 75 in the reference implementation, and conformal predictive intervals for a million test points take 0.01 seconds against 79 in crepes. We describe the design, the algorithms and what each gains in time and memory, the verification method, the audit and the benchmarks.

---


### 199. [Improved Regret in Adversarial MDPs via Model-Free Self-Normalized Policy Optimization](https://arxiv.org/abs/2611.36067)

**<font color=#1a73e8>作者：</font>** Orin Levy, Aviv Rosenberg, Alon Cohen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study episodic adversarial Markov decision processes (AMDPs) with unknown transitions and bandit feedback. For tabular AMDPs with $S$ states, $A$ actions, horizon $H$ and $K$ episodes, a regret bound with the optimal $\sqrt S$ dependence was obtained only very recently, by an algorithm that uses transition confidence sets. We introduce SN-PO, a simpler, model-free algorithm with better bounds. Each state keeps its action distribution fixed over a block of episodes whose length is inversely proportional to its visitation frequency, and then divides its accumulated returns by the number of visits it received. SN-PO has regret $\widetilde O(H^{7/4}\sqrt{SAK})$ with high probability, improving the previous $\widetilde O(H^{5/2}\sqrt{SAK}+H^4S^2A)$ in the horizon and removing the additive term, with $O(SA)$ memory and $O(HA)$ amortized runtime per episode. SN-PO also gives the first bound with $\sqrt S$ dependence under aggregate feedback with unknown transitions, $\widetilde O(H^{11/4}\sqrt{SAK})$, and when applied to $d$-dimensional linear AMDPs, it improves the best bound for efficient algorithms to $\widetilde O((d^{3/2}H^{11/4}+d^{7/4}H^{9/4})\sqrt{K})$.

---


### 200. [The Target Betrays the Trigger: Defending Multivariate Time-Series Forecasters Against Backdoor Attacks](https://arxiv.org/abs/2611.36079)

**<font color=#1a73e8>作者：</font>** Chibueze Peace Obioma, Youcheng Sun, Edoardo Manino 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Training-data backdoors make multivariate time-series forecasters produce attacker-chosen futures whenever the input contains a trigger, while preserving ordinary forecasting accuracy. Existing defences assume clean reference data, class labels, attack knowledge, or a trained model, none of which a forecasting-data trainer may have. We observe that the attacker must supply training supervision from which the victim can learn the trigger-dependent forecast. In the published attacks we study, this supervision leaves target-side evidence that exceeds phase-matched natural dynamics, and it continues to do so when an adaptive attacker diversifies individual target shapes. \textsc{SafeTime} tests candidate target intervals against same-phase natural references and relabels the targets of suspicious channels before victim training. It requires no clean data, reference model, trigger or target specification, poisoning labels, or attacked-channel list. Experiments across five datasets, six forecasting architectures, and four published attacks show that \textsc{SafeTime} reduces implanted effects (attack success with the trigger minus without it) of up to 0.998 to at most 0.096, while lowering clean forecasting error in most configurations. Under a budgeted adaptive white-box search, full multichannel fixed-goal and outcome-goal poisons retain implanted effects of 0.73 to 0.95 before defence, but only 0.003 to 0.015 after relabelling and retraining.

---


> [!TIP]
> 当前位于：**151-200**（第 4/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-485](./part-10.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
