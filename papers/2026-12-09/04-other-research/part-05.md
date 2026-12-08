# 📦 其他研究 | 2026年12月09日

> 本类共 **679** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**201-250**（第 5/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

---

### 201. [What Downstream Scores Miss in Point-Cloud Self-Supervised Learning](https://arxiv.org/abs/2612.08992)

**<font color=#1a73e8>作者：</font>** Kohsuke Ide, Ryousuke Yamada, Yue Qiu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Downstream scores are the standard evidence for progress in point-cloud self-supervised learning (SSL). But a score is not a mechanism: it does not explain why a representation improves. We ask three simple questions about the evaluation pipeline: what signal is learned, what geometry is visible, and what the score measures. These questions test whether a gain comes from the pretext objective, from the geometric support available in the input, or from the downstream readout itself. Applied to cross-modal alignment, autoregressive prediction, and masked autoencoding, our diagnostics reveal that downstream scores often fail to identify the source of a gain. For Concerto, coordinate-only signals explain 28.9% of the pretext-loss response but recover only 6.9% of the downstream gain on ScanNet, separating pretext-loss explanation from representation transfer. For masked autoencoding, removing spatially coherent regions hurts much more than removing the same number of random points, showing that the visible geometry, not just the retained fraction, drives the score. For PointGPT, relaxing mask and order assumptions lowers downstream scores by at most 2.78 points on ScanObjectNN and 0.22 points on ShapeNetPart, showing that high scores can persist after weakening the intended autoregressive mechanism. These findings caution against treating downstream gains as self-evident representation progress in point-cloud SSL. We propose a diagnostic protocol that asks not only whether a score improves, but why it improves.

---


### 202. [Automating Meta-Learning by Learning to Map Task Distributions to Initial Weights](https://arxiv.org/abs/2612.09003)

**<font color=#1a73e8>作者：</font>** Yan Weng, Thomas L. Griffiths, Jake C. Snell  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Meta-learning recovers the Bayes-optimal learner for a particular distribution over tasks. However, meta-learning is slow and requires retraining from scratch if we modify that distribution. We present an approach that directly learns a mapping from a task distribution to the Bayes-optimal parameters of the learner (for a neural network, the initial weights of the network). We derive the optimal mapping for linear-Gaussian models and then demonstrate that hypernetworks can learn this mapping from empirical data for both linear and non-linear models. This approach reduces the computational resources required to make adaptive learners: by leveraging the structure of task distributions, we can meta-learn once and then quickly adapt to new settings with a single forward pass through the learned mapping.

---


### 203. [LRFMixer: Efficient Crack Segmentation via Global Modeling and Frequency-Aware Detail Enhancement](https://arxiv.org/abs/2612.09008)

**<font color=#1a73e8>作者：</font>** Lei Zhong, Jiaming Cheng, Yuxuan Xie 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate crack segmentation requires both long-range contextual modeling and fine-grained spatial representations. However, dense global attention introduces substantial computational overhead, while progressive downsampling weakens the spatial details of slender cracks. Moreover, indiscriminate frequency enhancement may amplify irrelevant background textures. To address these challenges, we propose LRFMixer, an efficient dual-path crack segmentation network that integrates stage-wise attention compression with semantic-guided frequency modulation. Specifically, an Efficient Multi-Scale Semantic Modeling (EMSM) path aggregates similar spatial tokens into representative keys and values in shallow stages while preserving all query positions, and employs low-rank projections in deeper stages to reduce projection redundancy. A Semantic-Guided Frequency-Aware Detail Enhancement (SGFDE) path decomposes full-resolution detail features into complementary low- and high-frequency components and independently modulates their contributions using multiscale semantic context before residual fusion. Extensive experiments on DeepCrack, Crack500, CrackMap, and PaveCrack1300 demonstrate that LRFMixer outperforms seven competing methods across all evaluated segmentation metrics, achieving mIoU scores of 93.72%, 80.72%, 82.11%, and 82.18%, respectively. Ablation studies show that SGFDE alone improves mIoU by 1.80 and 2.66 percentage points on DeepCrack and CrackMap, respectively. LRFMixer requires only 2.05 million parameters and 8.94 GFLOPs, representing reductions of 19.29% and 89.25%, respectively, compared with MixerCSeg. These results demonstrate the effectiveness of LRFMixer in balancing segmentation accuracy and computational efficiency. Our code is available at this https URL.

---


### 204. [The Impact of Statistical Diagnosis in Controlling and Monitoring the Progression of Type 2 Diabetes](https://arxiv.org/abs/2612.09017)

**<font color=#1a73e8>作者：</font>** Elmehdi Berber, Adda Boualem, Hisham Kholidy 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Type 2 diabetes (T2D) is one of the most prevalent and fastest-growing chronic diseases worldwide. It requires constant monitoring and smart supervision to avoid severe health problems. This work introduces a data-driven statistical method that enables predictive analytics to improve the diagnosis and monitoring of T2D progression. By integrating advanced statistical modeling, algorithmic feature selection, and predictive inference, the proposed framework can accurately characterize the disease stages and identify relevant risk factors. The new model integrates longitudinal patient information with data-driven statistical learning methods to predict the disease course and individualized care plans. Experimental results on real clinical datasets show higher diagnostic accuracy and robustness than traditional methods. The study results demonstrate the use of data analytics and predictive modeling as an efficient means of intelligent decision support in diabetes care and personalized medicine.

---


### 205. [PAMR: Precedence-Aware Mode Repair for Multimodal Trajectory Forecasting](https://arxiv.org/abs/2612.09020)

**<font color=#1a73e8>作者：</font>** Amirreza M. Shebly, Ehsan Garaaghaji, Doruk Oner  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal trajectory forecasting models generate multiple future hypotheses and are typically evaluated through geometric displacement or endpoint errors. In interactive driving, however, an important source of uncertainty is ordinal: which agent enters a shared conflict zone first. We formalize this uncertainty as a precedence relation over agent--zone entry events and introduce three diagnostics that make it measurable: precedence coverage, order-collapse rate, and bad-winner selection. Across four widely used datasets and multiple forecasting model families, we find that learned $K$-mode predictors fail in all three aspects. First, they often fail to include the ground-truth precedence relation among their predicted modes. Second, their modes frequently collapse to redundant interaction orders despite being geometrically diverse. Third, even when a correct-order mode is present, the selected mode can still realize the wrong precedence. We propose PAMR, a Precedence-Aware Mode Repair pipeline that operates post-hoc on frozen multimodal predictors. PAMR has two stages. PAMR-Warp re-times base modes via a monotonic time-warp to generate precedence-targeted candidates. PAMR-Select then estimates the precedence from agent context and selects an order-consistent mode from the augmented pool of base and refined candidates. Across all four datasets, PAMR improves precedence coverage, lowers order-collapse rate, and reduces bad-winner selection while preserving geometric accuracy. Code will be released upon acceptance.

---


### 206. [NORTH: a training-free Near-identical Object mask Recovery and Tracking Harness improves SAM3 precision on look-alike mice](https://arxiv.org/abs/2612.09021)

**<font color=#1a73e8>作者：</font>** Sunyul Kim, Sunwhi Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Segment Anything Model 3 (SAM3) segments and tracks objects from a text prompt, but near-identical mice, occlusion and glass-wall reflections can produce false objects and identity errors. NORTH (Near-identical Object mask Recovery and Tracking Harness) combines frozen SAM3 with a training-free vision harness. Given the number of mice, the harness controls prompts, re-runs SAM3 when needed, filters masks and keeps identity records. It also links outputs across overlapping video chunks. We evaluated eight two-minute windows per view from one side-view recording of three mice and one top-view recording of five mice. Dense ground truth was made from NORTH proposals through AI-assisted editing and nonblinded human review using tail marks. A false object is an output mask with IoU below 0.1 with every ground-truth mouse. In the side view, versus SAM3, false objects fell from 43.3% to 3.8% of output masks, and frames with a false object fell from 91.1% to 10.0%. Detection accuracy increased from 49.1 to 75.1 and identity precision from 40.5% to 75.5%. A frame is fully matched when every mouse is matched one-to-one at IoU >= 0.5 with no extra output (defined post hoc). Fully matched frames increased from 7.7% to 66.1%, and from 5.5% to 42.8% when identities also had to agree. All six improvements occurred in every side-view window and were significant in both Holm-adjusted paired t and Wilcoxon tests. The cost was more missed mouse-frames (4.0% to 13.0%). Against a per-frame known-count area cap, NORTH also had a lower false-object share (3.8% vs 10.4%; both tests significant). Identity continuity (AssA, identity recall, switches) did not detectably change. No top-view contrast was significant. The area cap alone reproduced most of the detection gain (DetA 72.5 vs 75.1, n.s.).

---


### 207. [Multimodal Deep Feature Generation for the Categorization of Alzheimer's Disease Using MRI and PET Images](https://arxiv.org/abs/2612.09029)

**<font color=#1a73e8>作者：</font>** Metin Sagik, Abdurrahman Gumus, Mehmet Zubeyir Unlu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Alzheimer's disease (AD) is a degenerative brain disease, the most common cause of dementia worldwide, for which early and accurate diagnosis is critical to slow down the progression and improve the outcomes for patients. Most deep learning methods for AD categorization use a single imaging modality, which limits their diagnostic potential. This study aims to develop a multimodal deep learning framework to integrate structural MRI and PET brain images to improve three-class classification of Alzheimer's disease (AD), mild cognitive impairment (MCI), and cognitively normal (CN) subjects. We propose the multimodal deep feature generation (Multimodal-DFG), where an ensemble of three pretrained vision transformer backbones is used to extract deep feature representations from each modality. The per-modality features are concatenated and fused across modalities, and the most informative features are selected using iterative neighborhood component analysis (INCA). The selected features are classified with a MLP classifier. All experiments use the ADNI dataset and are evaluated with 5-fold cross-validation under patient-level splits. We systematically compare frozen feature extraction (FE) with end-to-end fine-tuning (FT). The proposed multimodal fusion with INCA feature selection obtained the best overall results, with a 5-fold average accuracy of 75.50\% (SD 13.03; best of five folds 93.33\%) and a 5-fold mean AUC of 0.9265 under fine-tuning. The proposed configuration outperformed the single-modality INCA baselines, which achieved 68.67\% (MRI-only) and 60.33\% (PET-only). Our results show that multimodal fusion of MRI and PET features, together with INCA-based feature selection, improves the three-class classification of AD compared with using a single modality and is competitive among multimodal feature-fusion methods within a rigorous, leakage-controlled, patient-level 5-fold evaluation.

---


### 208. [Verbind: A Universal Spatial Client and Consent-Gated Runtime for ECMA-430 NLIP Agents](https://arxiv.org/abs/2612.09034)

**<font color=#1a73e8>作者：</font>** Aadvait Hirde, Sagar Samtani  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The growing number of AI agents available for travel, finance, and other high-impact tasks has become a significant coordination concern. Users often copy and forward the results of these agents across separate applications to complete a task that crosses organizations. Proactively connecting agents in one client can encourage users to review what each agent receives. In this study, we adopted the Natural Language Interaction Protocol (NLIP, ECMA-430 to ECMA-434) to design a universal client for automatically connecting independent NLIP agents on a canvas, Verbind. Verbind accounts for the transport and format of each agent to connect independent agents and their results, and only sends the fields approved by the user. Following principles of the NLIP standards, we rigorously evaluated Verbind with protocol unit tests, an end-to-end interoperability suite, and latency benchmarks. The results indicated that Verbind operates with the official nlip_server without modification to its code. We demonstrated the practical utility through a use case by connecting nine vendor agents from a flight disruption.

---


### 209. [Federated Short-Term Trajectory Forecasting for Data-Sparse Vessels in New York Harbor](https://arxiv.org/abs/2612.09035)

**<font color=#1a73e8>作者：</font>** Bekir Sait Ciftler  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Federated learning enables vessels to train a shared trajectory-forecasting model without pooling raw data, often for craft with limited local history. This study evaluates that premise on Automatic Identification System (AIS) data for 969 vessels in New York Harbor (5 min ahead). Pre-specified federated averaging (FedAvg) reduced mean error for vessels with one to three training passages by 35-41 m versus local models, but did not outperform constant-velocity extrapolation (429 m; +10 to +16 m, intervals including zero); that null is driven largely by sailing and pleasure craft. Equal client weighting outperformed constant velocity for these vessels (-25 m) at a fleet-wide per-forecast cost (+39 m); combining it with per-vessel fine-tuning largely resolved that trade-off. A pre-registered eight-week replication reproduced all four Stage 1 outcomes: sample-count FedAvg again failed to reject the null against constant velocity for sparse vessels, while equal weighting, its per-forecast cost, and fine-tuning were confirmed. Client weighting and personalisation, rather than federation itself, determine which vessels benefit.

---


### 210. [Quantum Pseudorandomness of Concatenation-Keyed Permutation-based Functions](https://arxiv.org/abs/2612.09036)

**<font color=#1a73e8>作者：</font>** Min Liang, Fengmei Liu  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Permutation-based design has become the dominant paradigm for modern symmetric primitives, including the NIST standard SHA-3, Ascon, and ChaCha20. We study the quantum pseudorandomness of permutation-based functions in the quantum ideal permutation model with fully quantum access to all oracles.
In quantum ideal permutation model, we prove the quantum pseudorandomness of three permutation-based functions---namely $E^{I}_k(x)=P(k\parallel x)\oplus(k\parallel 0^m)$, $E^{II}_k(x)=P(k\parallel x)\oplus(k\parallel x)$, and $E^{III}_k(x)=\mathrm{trunc}_r(P(k\parallel x))$. These three constructions are, in order, a variant of Even-Mansour cipher, the underlying structure of Salsa/ChaCha20, and the single-round keyed sponge. All these constructions use \emph{concatenation} rather than \emph{XOR} while absorbing the key. In order to achieve the quantum security proof, we propose a decoupling lemma which is useful for proving quantum security of concatenation-keyed constructions. Finally, we settle two minimality questions: $E^{I}_k$ is a minimal QPRP with only one permutation call, and the truncated construction $E^{III}_k(x)$ is the minimal QPRF obtainable from a single permutation call.

---


### 211. [Arrow as Anchor: Inductive-Bias Guided Reaction Parsing for Chemical Diagrams](https://arxiv.org/abs/2612.09038)

**<font color=#1a73e8>作者：</font>** Zezhong Wu, Ruochen Deng, Jianting Tang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Chemical reaction diagram parsing converts diagrams in patents and scientific articles into machine-readable structured reactions, enabling large-scale extraction of chemical knowledge. In complex multi-arrow layouts, entity grounding and role assignment require global spatial reasoning, while long structured decoding is susceptible to omissions and mis-groupings. We exploit an arrow-centric inductive bias: reactants, products, and conditions are typically arranged around arrows, whose types also encode reaction semantics. Our $A^3RP$ (Arrow as Anchor Reaction Parsing) first predicts a structured arrow list and then parses reactions conditioned on this explicit intermediate representation. A cascaded curriculum transfers arrow-conditioned parsing from privileged ground-truth arrow prompts to self-predicted arrows, and sequence-level optimization aligns structured outputs with task metrics. Using 1,240 manually annotated diagrams together with rule-generated synthetic layouts, $A^3RP$ achieves strong in-domain accuracy and public cross-dataset transfer, with its largest benefits on diagrams containing diverse arrow semantics and many reactions. The code repository is available at this https URL.

---


### 212. [GlyphFix: A Mixed-Initiative Workflow for Localized Text Repair in AI-Generated Videos](https://arxiv.org/abs/2612.09040)

**<font color=#1a73e8>作者：</font>** Xiangze Meng, Zheng Wei, Zhe Yan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> AI-generated videos can have illegible or temporally unstable text when the scene remains usable. We present GlyphFix, a mixed-initiative workflow for localized text repair that separates semantic content, spatial behavior, and visual appearance. GlyphFix associates text regions across frames, generates revisable semantic proposals, stabilizes estimated trajectories, and supports bounded appearance editing. A formative study with five video creators informed the workflow; an offline technical characterization examined semantic proposal ranking and spatial processing; and a within-subject study with 16 participants evaluated execution of creator-known repairs. GlyphFix required 27.2% of the mean completion time of participant-selected conventional workflows. An assessment by five raters found high semantic correctness (M=6.00, SD=0.71), repair quality of M=4.60 (SD=1.14), and 80% practical-use acceptability, while visual integration remained limited. Interviews showed automation reduced repetitive frame-level work while redistributing creator control across repair layers. We articulate aesthetic decoupling as selectively preserving evidence from generated artifacts while re-authoring unstable properties.

---


### 213. [R-OPSD: Realizable On-Policy Self-Distillation for Diffusion Models](https://arxiv.org/abs/2612.09044)

**<font color=#1a73e8>作者：</font>** Cheng Wan, Xiaoyan Cong, Zhiqi Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reward fine-tuning of text-to-image models is judged by the reward it optimizes, yet a rising trained reward cannot tell a better image from one that the reward model overrates. Measured with held-out evaluators and against the base model's image from the same noise, the on-policy self-distillation method DiffusionOPSD, which raises the trained reward fastest, hacks its rewards: on SD3.5-M 37-93% of its final images gain on the trained reward and lose on a held-out evaluator, and a 16-pixel lattice appears. We trace this hacking to the target: DiffusionOPSD takes the best reward step in a Euclidean ball in latent space, which prices all directions alike, including those along which the base model's images do not vary. Pricing a step instead by the divergence from the base model that fitting it requires, we show that the best step is the reward's gradient multiplied by the base model's posterior covariance, the first-order prediction of the reward-tilted model. Realizable on-policy self-distillation (R-OPSD) estimates this direction with paired denoising passes of the frozen base model, without backpropagating through it; R-OPSD+ adds a band limit against the lattice and a diversity term. On two backbones and six rewards, R-OPSD and R-OPSD+ hack fewer images than DiffusionOPSD at the same trained reward in 8 and 7 of 10 settings (on PickScore with SD3.5-M: a third fewer for R-OPSD, half as many for R-OPSD+). R-OPSD keeps DiffusionOPSD's trained reward with 16% more time per update, and both score higher on held-out DeQA in nearly every setting.

---


### 214. [Saidzoda-CA-E5-Large: Two Ways to Add Kazakh, Uzbek and Kyrgyz to a Tajik Embedder](https://arxiv.org/abs/2612.09054)

**<font color=#1a73e8>作者：</font>** Tohir Saidzoda, Madina Abdusalomzoda, Nekruz Maxudov 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> To extend a Tajik text embedder to Kazakh, Uzbek and Kyrgyz, one can continue training the Tajik model on the new languages, or train the released base model on all four languages at once. We compare the two on multilingual-e5-large-instruct (560M), starting from our Saidzoda-Tajik-E5-Large: arm A continues the Tajik model on 135,000 Kazakh, Uzbek and Kyrgyz pairs with a quarter of the Tajik pairs and half of the English and Russian replay (214,904 pairs, 430 steps), and arm B trains the base model on the same new pairs with all the Tajik and replay pairs (370,140 pairs, 732 steps). Apart from our own earlier EmbeddingGemma model, we know of no retrieval embedder trained and evaluated for Tajik, Kazakh, Uzbek and Kyrgyz together. We could not distinguish the two arms: their recall@10 intervals overlap on all 14 test sets and differ by at most 0.9 points, and both keep the Tajik scores of the Tajik model; so arm A reaches the same place in fewer steps when a Tajik model already exists. Both arms gain on Uzbek and Kyrgyz Wikipedia test sets built like their training questions, but on Belebele their recall@1 is below that of the Tajik model in Uzbek (86.6 to 83.3) and Kyrgyz (85.7 to 80.6 for arm A), while recall@10 stays within its intervals. Possible causes, none tested, are the title-style Uzbek and Kyrgyz training questions, the smaller Tajik share and the shift to Belebele's news and travel passages. At recall@1 the released BGE-M3 is ahead of both arms on Uzbek and Kyrgyz Belebele by 1.4 to 4.5 points. Of the 194 models with a published MTEB score on these tests, 10 (Kazakh) to 21 (Kyrgyz) score higher than the better arm, and our same-size Tajik E5 model is above both arms in all four. Of 6 Kazakh and 7 Uzbek embedders shared on Hugging Face that we scored, one per language scores higher at recall@1, by 0.3 to 1.6 points, within overlapping recall@10 intervals.

---


### 215. [IoT and Enterprise Architecture Synergy: Driving Industrial Process Optimization](https://arxiv.org/abs/2612.09055)

**<font color=#1a73e8>作者：</font>** Masoud Hayeri Khyavi  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The Internet of Things has emerged as a transformative force, revolutionizing industries by interconnecting devices, data, and processes. In other words, the rapid advancement of the Internet of Things has redefined how industries operate, facilitating the seamless integration of devices, data, and processes. On the other hand, the issue of enterprise architecture is also discussed, which is a comprehensive and integrated approach in line with the organization's strategic planning and macro business policies. This article delves into and focuses on how the Internet of Things and Enterprise Architecture impact industries, and explores the opportunities and challenges presented by this influence, with a specific focus on the Industrial Internet of Things.

---


### 216. [HeteroPhys: Heterogeneous Physical Property Identification from Videos](https://arxiv.org/abs/2612.09069)

**<font color=#1a73e8>作者：</font>** Guhan Zhou, Haihong Wang, Xingyu Liu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recovering physical properties from videos is essential for predicting object dynamics beyond observed interactions, yet direct identification of spatially heterogeneous physical fields remains underexplored. We present HeteroPhys, a framework for recovering heterogeneous physical parameter fields from multi-view videos of deformable objects. HeteroPhys extracts Lagrangian motion and local deformation histories and represents material properties in constitutive coordinates separating volumetric and deviatoric responses. A hierarchical conditional diffusion model reconstructs fields from coarse structure to fine spatial variation, while permutation-invariant fusion integrates evidence from multiple interactions. The predicted dense fields are further refined through differentiable MPM optimization. We construct a benchmark with ground-truth heterogeneous fields across elastic and plasticine materials. Experiments show that HeteroPhys generalizes to unseen geometries, benefits from additional interaction evidence, and remains predictive under unseen interaction conditions.

---


### 217. [DISTINCTA: Separating Distribution Matching from Discovery in Crystal Generation](https://arxiv.org/abs/2612.09074)

**<font color=#1a73e8>作者：</font>** Andrey Okhotin, Dmitry Vetrov, Mikhail Lazarev  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Classical generative metrics (Frechet Inception Distance, kernel MMD, and related feature-space distances) score how well a model matches a target distribution. Discovery needs something else: valid samples that go beyond the training support. We call this tension the generative discovery dilemma: matching and discovery agree on what stability means, but disagree on the pass fraction they reward and on the desired shape of the distribution of crystals that pass those checks, so evaluation must declare the aim. Crystal stability itself has several forms (hull, phonons, finite temperature), yet common yields reduce it to one energy-above-hull bit. DISTINCTA scores the two aims separately as DI-match and DI-disc under a shared multi-probe stability panel and shared set-level comparison: DI-match rewards corpus-like pass rates and shapes, while DI-disc rewards many distinct novel stables. On ten MP-20 checkpoints, plus a two-model Alex-MP-20 case study, matching, discovery, and CHGNet S.U.N. disagree: which generator leads depends on purpose and on how we define crystal similarity.

---


### 218. [Friction Control for Risk-Based Authentication: The Price of the Guarantee in Poisoned Events](https://arxiv.org/abs/2612.09077)

**<font color=#1a73e8>作者：</font>** Zablon Ombiro  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Risk-based authentication challenges a login only when it looks risky. Operators budget for the share of legitimate logins challenged (friction), but a fixed threshold does not hold it when behaviour drifts. Online conformal methods hold it for any score sequence; we ask what that costs in security. On a 1.1% sample of a public login data set, adaptive conformal inference (ACI) held friction at 4.95 to 5.01% against a 5% target, but random challenges gave 5.05%, so friction on target is no evidence of security. The guarantee has a price in poisoned events: a rule that holds friction must raise its threshold after challenged logins that prove legitimate, and an adversary with a few accounts can supply them. The number of events needed is about $\alpha$ times the memory of the rule: 11 for ACI, 25 for a 500-score rolling window and 90 to 468 for monthly recalibration at $\alpha$ = 0.05. With 25 poisoned logins drawn from real account histories, next-day detection of a geo-targeted attacker fell from 0.89 to 0.16 for ACI, and ordinary logins from many accounts raised friction from 5.3% to 18%. We describe bounded adaptive step-up (BAS), an anti-windup version of ACI with a per-account cap and an audit identity; under the same attack it kept detection at 0.74 at friction 4.29 to 4.57%, but it does not help against an adversary with many accounts. The attacks are simulated; no real attack traffic was available. The guarantee is a control loop needing anti-windup and audit, not a certificate.

---


### 219. [FlowSeek: Flowing with Meta-Context for Landmark-Guided Active Search in Distributionally Shifted Underwater Environments](https://arxiv.org/abs/2612.09080)

**<font color=#1a73e8>作者：</font>** Xinyu Wang, Anindya Sarkar, Binglin Ji 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Finding target objects in unknown underwater scenes within a fixed exploration budget requires a robot to reason about both where to look and how to reach the goal using short-range sensing-often in environments that differ significantly from expert-collected training data. We present FlowSeek, a framework comprising a landmark selection module (LSM) and a landmark-conditioned navigation module (LCNM). Given a target specification, the landmark selection module reasons about candidate landmarks by ranking them using a diffusion-derived relevance score that integrates target-relevance uncertainty locally around a landmark, the diffusion model's epistemic uncertainty about the landmark, spatial coverage, and path cost. Conditioned on the selected landmark, LCNM employs a conditional rectified flow model to generate multiple plausible navigation trajectories. We select the optimal path via a multi-criteria feasibility evaluation-incorporating collision risk, path length, smoothness, novelty, and task progress. To mitigate performance degradation under distribution shift, we introduce two online adaptation mechanisms: an explicit observation-guided correction strategy inspired from Doob's h-transform to adjust the velocity field, and an implicit meta-conditioning approach that dynamically adapts the velocity field to the evolving meta-context via an online-updated autoregressive model trained to predict environmental dynamics, ensuring robust navigation under distribution shift. We also incorporate a re-planning and landmark re-selection mechanism triggered by distinct feasibility criteria during each online navigation step. Extensive empirical evaluations and ablations in a standard 3D underwater environment confirm the efficacy of each component of FlowSeek. The code and model checkpoints are publicly available at this https URL.

---


### 220. [Every Hint Is a Hypothesis: Teaching Reasoning Without Imitation](https://arxiv.org/abs/2612.09090)

**<font color=#1a73e8>作者：</font>** Tengjun Huang, Yijie Xu, Fuxiang Zhai 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal reasoning data often contains information unavailable at test time, such as detailed annotations of visual facts and relationships. Supervised and distillation methods turn this information into targets. Conventional reinforcement learning from outcome rewards leaves such information unused and provides little feedback on rarely sampled reasoning paths. We propose HintFork, the first method that uses privileged information to design the student's experiments instead of its targets. At a prefix the student generated, a teacher uses additional facts to propose a short continuation. The student answers both with and without this proposal as its next step, and rewards for the final answers decide whether the proposal gains or loses credit. For any valid proposal, weighting both sides by the student's own probabilities gives an unbiased gradient estimate for the student's expected reward without using teacher probabilities. Sampling answers with and without the proposal estimates the credit for writing the proposal more precisely than a leave-one-out estimate from as many unstratified samples. When all answers are right or all are wrong, the question's reward history still credits the prefix. When one side's answers receive equal rewards, their gradient terms for full responses cancel exactly, provably skipping at least half of the corresponding backward passes per proposal in expectation. Trained on either Geometry3K or MMK12, HintFork outperforms all eleven baselines in both in-domain accuracy and mean accuracy across five out-of-distribution benchmarks, while using fewer training GPU hours than most baselines. Code is available at this https URL.

---


### 221. [Beyond Activation Snapshots: Interpreting Sparse Autoencoder Features through Natural Visual Trajectories](https://arxiv.org/abs/2612.09091)

**<font color=#1a73e8>作者：</font>** Jiayuan Zhang, Quanshi Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Sparse autoencoders (SAEs) help interpret visual representations, but highly activating images often contain multiple correlated attributes, obscuring the meaning of individual features. We propose natural visual trajectories that reveal how image content changes with SAE responses within a shared context. Our key insight is that feature-related changes tend to recur across generations, while unrelated changes vary. We exploit this consistency by searching a pretrained diffusion model for images with different SAE responses. We then use LoRA with SAE response conditioning and paired velocity-difference learning to capture shared visual changes across these images. Spatial guidance further suppresses unrelated changes. The resulting trajectories help identify which visual attributes consistently vary with a feature's response.

---


### 222. [Emptying Input Columns at a Fixed Weight Count: A Pre-Specified Placebo Test in Pruned Transformer Encoders](https://arxiv.org/abs/2612.09092)

**<font color=#1a73e8>作者：</font>** Vishwaksena V. Dingari, Anthony J. Scriffignano, Narahara C. Dingari  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent work treats input columns that a pruner empties, so that no kept weight reads the input ("channel corruption"), as harmful and designs pruning scores to avoid them. We test a narrow form of this claim at a fixed kept-weight count per matrix. One MNLI checkpoint each of DistilBERT, BERT and RoBERTa was pruned to 50-70% sparsity by magnitude or Wanda scores and repaired so that no row or column was empty. An isolate arm then emptied a random 5% of each matrix's input columns, and a placebo removed as many approximately score-matched weights elsewhere; both had a short recovery (96 optimizer steps). Under a rule fixed in a self-timestamped registration (all deviations reported), 8 of 18 model-selector-sparsity configurations had a mean harm above 1 accuracy point with a 95% interval above zero, but no lower bound exceeded 1. An exploratory follow-up showed that the contrast is a bundle: on attention-output and feed-forward-output matrices, emptying a column also strands the upstream row that writes it, about 2% of the kept weights. Reallocating that budget cut the mean harm from 0.98 to 0.17 points, in an arm without its own placebo. A second exploratory follow-up, registered after both studies, applied the arms only to the query, key, value and feed-forward input matrices, where nothing is stranded: averaged over each model's configurations, emptying the chosen columns rather than leaving each its top weight changed accuracy by less than 0.5 points in every model, with no consistent sign; all three estimates were positive, but no interval excluded zero. Because equal kept counts can hide unequal usable counts, we recommend that pruning controls report kept weights in units read by no weight or by one.

---


### 223. [Generative sampling with physics scoring reconstructs non-canonical glue interfaces and predicts degrader resistance](https://arxiv.org/abs/2612.09095)

**<font color=#1a73e8>作者：</font>** Michele Ronco  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Molecular glue degraders eliminate disease-driving proteins by inducing E3 ligase-target contacts, increasingly through non-canonical surfaces lacking recognizable degron motifs. Characterizing such interfaces still depends on solving an experimental ternary structure, and all-atom co-folding has proved unreliable on molecular glues. Here we pair restrained surface sampling in a generative conformational emulator with explicit-solvent atomistic physics to reconstruct non-canonical interfaces, and to predict which substitutions break them, from sequence and drug chemistry alone. Across ten recent multi-E3 complexes, co-folding hallucinates canonical interfaces (ipTM > 0.90 even on misposed or alanine-ablated complexes), whereas minimally restrained generative sampling recovers nine of ten and reaches CAPRI Medium accuracy on eight. On the clinical ALK degrader complex 9XZG it rebuilds the ternary interface to DockQ = 0.776 without experimental coordinates, capturing the induced-fit ALK Y1385 flip to within 0.75 Angstrom. Because generative geometry can neither sense cooperativity nor rank candidate surfaces, explicit-solvent free-energy decomposition supplies the physical filter, reproducing experimental TKI-mutant tolerance (ALK G1202R) and kinome selectivity (ROS1, NTRK1/TRKA). Applied prospectively ahead of Phase 1/2 clinical resistance readouts for TRI-611 (NCT07491497), it predicts that on-target degron resistance arises predominantly by disrupting the induced CRBN-ALK neo-interface (81-94%, consistent under 0.15 M ionic-strength rescoring), prioritizing ALK R1382G and R1382K (FDR < 0.05) alongside suggestive ALK Y1385H, ALK R1360Q, and CRBN D149N.

---


### 224. [Draw Once, Tell the Story: Multi-Shot Video Generation from a Single Character Sketch](https://arxiv.org/abs/2612.09101)

**<font color=#1a73e8>作者：</font>** Arkaprabha Basu, Chaitat Utintu, Yi-Zhe Song  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A storyboard sketch does two jobs: it establishes who a character is, and it specifies where and how that character appears in one shot. Current sketch-guided multi-shot video generation asks for both from every shot: the same character is redrawn per shot, and every redraw can change its identity. Only the first job is irreplaceable: a character that does not yet exist cannot be photographed, and text cannot pin down a specific silhouette or costume. The second can be delegated to the narrative, with a sketch reintroduced only where text is the wrong tool. We therefore generate multi-shot video from a single character sketch and a textual story. With no sketch re-pinning the character at every shot, identity must be carried by generation itself: Scored Canonical Anchoring (SCA) re-anchors the drawn character at every scene cut, Chained Presence Injection (CPI) keeps it present as text-driven keyframes progress an action within a shot, and Adaptive Waypoint Insertion (AWI) gives difficult keyframe transitions extra temporal support. We further introduce ControlSketch-Story, a single-sketch multi-shot benchmark. With one sketch instead of ten, our framework matches a per-shot-sketch baseline built on the same backbones, and improves temporal consistency (+4%) and event completion (+4%) given the same first frame as input.

---


### 225. [Character Box and Segment Combination: Simple and Effective Synthetic Data for Low-Resource Text Recognition](https://arxiv.org/abs/2612.09103)

**<font color=#1a73e8>作者：</font>** Jeonghun Baek, Eunchung Noh, Yusuke Matsui 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Character box combination (CBC) generates pseudo-word images by merging individual character images, providing a simple and efficient way to create synthetic data. While previous studies have confirmed the effectiveness of CBC, it has mainly been validated on text with simple backgrounds. However, in real-world scenarios, text data often has complex backgrounds. This is especially common in low-resource text datasets. Applying CBC to text with complex backgrounds frequently produces images that appear unnatural. This occurs because each character image has its own background, while typical word images have a uniform background at the word level. To address this issue, we propose a method called character segment combination (CSC). Using the segment anything model (SAM), we isolate the character segment from each character image, then combine these segments on a unified word-level background. The combined image by CSC looks more natural than that by CBC. While CSC doesn't always outperform CBC, the union of CBC and CSC, which we call character box and segment combination (CBSC), performs significantly better than CBC alone. Furthermore, while the existing synthetic text generator uses over fifteen types of augmentations, our method uses only three. Using four low-resource text datasets, we demonstrate that our method can quickly generate effective synthetic data.

---


### 226. [Does Glyph Form Date Chinese Bronze Inscriptions? Controlling for Lexicon and Medium](https://arxiv.org/abs/2612.09105)

**<font color=#1a73e8>作者：</font>** Yuhan Shu, Lifeng Han, Ziyi Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Bronze inscriptions are a major written source for early China, and dating them from the form of their script is a specialist skill. We ask whether glyph images date a vessel beyond what its characters already say, and find that the answer depends on what is controlled. We encode 18,448 glyph images with frozen vision models, train linear probes, aggregate glyphs into a vessel-level date by a naive-Bayes rule, and compare with two lexical baselines that see only which characters a vessel carries. Averaged over 10 owner-level splits, form uncontrolled raises vessel-level accuracy over eight periods by +5.4 points. But the images are ink rubbings and hand tracings in a mix that varies by period. Retrained on rubbings alone, form adds +4.6 points over character identity, and nothing within tracings. Yet eight low-level image statistics, mostly the glyph's proportions, add nearly as much (+4.0), and over them the glyph embeddings add only +0.8, positive on 6 of 10 splits, and nothing on characters the database did not truncate. The proportions themselves change with period: glyphs grow taller in late Chunqiu and early Zhanguo, consistent with paleographic descriptions of parts of that script, though expert dates may draw on such cues. Splitting by vessel name rather than by owner inflates the lexical baseline and hides much of the gain. Forms of the same character also drift apart as the gap between periods grows, within rubbings as well as overall, but most variation in form lies between vessels of one period. We release embeddings, image statistics, metadata, splits and scripts. Image-based studies of historical scripts should control for how the images were made, test against low-level image statistics, and keep objects of one owner on one side of the split.

---


### 227. [Formal Libraries Amplify AI Reasoning: A First Empirical Study with CSLib](https://arxiv.org/abs/2612.09110)

**<font color=#1a73e8>作者：</font>** Albert Jiang, Fabrizio Montesi, Xueying Qin  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We investigate the extent to which formal libraries can amplify AI reasoning capabilities independently of advances in the underlying AI models.
Using CSLib, the Lean Computer Science Library, we conduct 240 autonomous formalisation attempts involving three AI systems and ten results from computer science, varying the formalised knowledge available to the systems. Access to CSLib's supporting knowledge yields relative increases of 25% to 58% in proof success rates within 30 minutes and reduces the size of generated formal developments by factors of 3.1 to 3.7 across the three systems. For the FLP impossibility theorem for asynchronous distributed consensus, ten out of twelve attempts succeed with CSLib's supporting knowledge, whereas none succeeds without it within a three-hour budget.
Our findings suggest that formal library development is a complementary avenue for progress in AI reasoning and motivate a research agenda on the software engineering of formal libraries to foster human understanding and amplify AI reasoning.

---


### 228. [An Uncertainty-Aware Decision Framework for Academic Risk Prediction Using Conformal Prediction](https://arxiv.org/abs/2612.09113)

**<font color=#1a73e8>作者：</font>** Anca Muresan, Mihaela Cardei, Ionut Cardei  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Early identification of students at risk is an important yet inherently uncertain decision-making support task. Standard machine learning (ML) models often produce overconfident predictions, which can lead to misallocated resources or missed opportunities for timely intervention. This paper presents an uncertainty-aware decision framework for academic risk prediction that integrates ML models, probability calibration, and Conformal Prediction (CP) to provide statistically reliable predictions with formal coverage guarantees. The framework is evaluated on the Open University Learning Analytics (OULA) dataset, formulating student performance as a temporal four-class classification problem (Inadequate, Deficient, Satisfactory, and Excellent) beginning at only 8% of the semester duration. To improve the reliability of predictive probabilities, we investigate two post-hoc calibration techniques, Temperature Scaling and Dirichlet Calibration, prior to constructing conformal prediction sets. Experimental results demonstrate progressively improved predictive performance throughout the semester. At the earliest checkpoint of day 20 (8% completion), the proposed framework achieves an F1-score of 0.573 for the Inadequate class, increasing to 0.910 by day 140 (54% completion), while the Deficient class improves from 0.372 to 0.749. At a significance level of $\alpha = 0.1$, the framework maintains class-conditional coverage of at least 88% across all performance categories from the very first checkpoint. As additional evidence becomes available, prediction sets transition from larger uncertainty sets to high-confidence singleton predictions, enabling calibrated, uncertainty-aware decision support and providing a principled foundation for human-in-the-loop academic interventions.

---


### 229. [SPECPLC: Hardware-Aware Safety Specification Generation and Validation for Programmable Logic Controllers](https://arxiv.org/abs/2612.09115)

**<font color=#1a73e8>作者：</font>** Samin Y. Chowdhury, Luis Garcia, Mu Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Programmable Logic Controllers (PLCs) operate at the core of industrial control systems, where unsafe outputs can cause physical damage and costly downtime. Detecting unsafe PLC behavior requires safety properties that capture both program semantics and the operating constraints of the underlying hardware. Existing specification generation approaches primarily derive properties from program logic, execution traces, or user-provided requirements, without systematically accounting for hardware-specific operating constraints and their interactions with PLC program semantics. As a result, a PLC program that operates safely on one hardware platform may violate safety constraints on another. We present SPECPLC, a framework for hardware-aware safety specification generation and validation of PLC programs. SPECPLC derives program-level safety properties, integrates vendor-documented hardware profiles through program-hardware semantic mapping, and constructs deployment-specific safety properties. It further translates these properties into executable oracles to discover safety violations through fuzzing under varying inputs, hardware configurations, and execution timings. We evaluate SPECPLC on 190 Structured Text (ST) programs across 14 PLC hardware models. Compared with existing specification generation approaches, SPECPLC achieves high precision and coverage and improves recall by 91.7%, and correctly adapts 74% of hardware-dependent safety properties across deployments. Using the generated executable properties, SPECPLC detected 681 bug-PLC pairs across 14 emulated PLC configurations which is a 21.17% increase over ICSQuartz extended with the same hardware profiles.

---


### 230. [Locality and redundancy: attempts at learning without end-to-end back-propagation](https://arxiv.org/abs/2612.09117)

**<font color=#1a73e8>作者：</font>** Federico Rubbi, Nicola Garau, Nicola Conci 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Training neural networks without end-to-end back-propagation, using layer- or block-local objectives, can reduce memory and suit on-device and federated training. We report five lines of work toward this goal. Together, they suggest that local training has not yet converged on a recipe that matches back-propagation at scale. 1 (1) An information-preserving local objective for MLPs lets each block improve on the previous one. It matches a back-propagation baseline of the same size on MNIST and Fashion-MNIST and outperforms it on CIFAR-10 and CIFAR-100, partly because the baseline lacks normalisation, but this was shown only for small MLPs. (2) Greedily trained vision transformers saturate after three or four blocks: the best local variant reaches 37% on ImageNet-100 versus 60% for end-to-end training. (3) Iteratively refining a label embedding with a shared diffusion denoiser remains at chance accuracy on CIFAR-100, and a weight-shared recurrent self-supervised encoder gains nothing after its first step. (4) Parameter symmetries in contrastive MLPs explain most of the loss incurred when averaging independently initialised models, and a shared asymmetric prior removes it. (5) In federated learning, however, in both server-based and decentralised settings, symmetry matters only at the first merge, and the prior does not improve the final model. Two mechanisms recur: local objectives that are identical across depth produce redundant blocks, and symmetries matter only between models that have not yet been merged. We close with the methodological lessons and directions for future work, in the hope that these experiments help researchers in a field that still has ample room for progress.

---


### 231. [Accelerating Discrete Langevin Samplers via Continuous Intermediates](https://arxiv.org/abs/2612.09123)

**<font color=#1a73e8>作者：</font>** Guangyu Li, Ruqi Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sampling from discrete distributions remains a challenge in machine learning, with traditional Markov Chain Monte Carlo (MCMC) methods such as Gibbs sampling suffering from inefficiency due to single-coordinate updates. Recent gradient-based discrete samplers have improved performance but remain constrained by the original discrete structures, which hinder convergence. To address this issue, we propose a hybrid approach that enables more informed proposals by introducing a continuous exploratory intermediate before the discrete update. This method, called \emph{Discrete Langevin Samplers via Continuous Intermediates} (cDLS), bridges the gap between discrete and continuous sampling and significantly accelerates convergence while maintaining theoretical guarantees. We develop variants of cDLS to ensure broad applicability, including unadjusted and Metropolis-adjusted versions. Experiments on Ising models, restricted Boltzmann machines, deep energy-based models, and Bayesian binary neural networks validate the superior performance of cDLS compared to existing methods. Our results highlight the potential of hybrid continuous-discrete exploration for advancing general discrete sampling.

---


### 232. [Graph-regularized deep tensor decomposition for multi-view clustering of heterogeneous healthcare data](https://arxiv.org/abs/2612.09125)

**<font color=#1a73e8>作者：</font>** Saya Egashira, Meng Zhao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-view clustering has emerged as an important approach for integrating heterogeneous healthcare data and discovering underlying patient subgroups. Tensor decomposition naturally models multidimensional data structures, whereas conventional matrix factorization-based approaches do not explicitly preserve the original feature modes of tensor-valued observations. To integrate structurally heterogeneous data while incorporating hierarchical factorization, we propose a graph-regularized deep tensor decomposition framework for multi-view clustering (GDTD-MVC). GDTD-MVC performs view-specific decomposition and progressively factorizes the participant-mode factors through successive nonnegative factorizations to learn a shared consensus representation. Graph Laplacian regularization preserves local neighborhood structures, while adaptive view weighting accounts for differences in view contributions. An alternating optimization algorithm is developed, and the convergence of its objective values under suitable conditions and its per-iteration computational complexity are analyzed. The proposed method is evaluated through simulation studies and a real-world inflammatory bowel disease multi-omics case study to investigate its clustering performance and representation properties. The simulation results demonstrate the parameter efficiency of tensor feature-mode factorization and the conditional benefits of graph regularization and adaptive view weighting. Overall, the results illustrate the potential of structure-preserving tensor-based representation learning and graph-regularized multi-view integration for analyzing complex multi-view healthcare data.

---


### 233. [A Low-Cost EOG Analog Front End for Saccadic-Velocity Monitoring of Nocturnal Hypoglycemia](https://arxiv.org/abs/2612.09126)

**<font color=#1a73e8>作者：</font>** Pahan Jayarathna, Akila Wijesinghe, Madushan Wickramasinghe 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Nocturnal hypoglycemia (blood glucose below 70 mg/dL during sleep) often goes unnoticed, and existing detection methods such as continuous glucose monitors (CGMs) and fingerprick testing are invasive and costly. Hypoglycemia slows saccadic eye movements, offering a non-invasive alternative. Here we present a design and bench validation of a low-cost electrooculography (EOG) analog front end (AFE) for a wearable saccadic velocity monitor. AFE was built using an INA118 instrumentation amplifier, reference buffer circuit, and a protection diode to convert a bipolar, millivolt-level signal into the 0-3.3 V output. Testing was done using a 10 mV, 1 kHz simulated input, and the output was centered near the 1.56 V reference and stayed inside the ADC window.

---


### 234. [From four electrodes to minutes-ahead forecasts: streaming, transferable and personal EEG models](https://arxiv.org/abs/2612.09130)

**<font color=#1a73e8>作者：</font>** Jesse Rong, Chen Sun  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We describe the winning solution of Track 3 (sleep onset) of the EEG/EMG Foundation Challenge 2026. From a stream of 5-second windows recorded at home with a four-electrode consumer headband, a model must state, at every window, how many seconds remain until the first epoch of N2 sleep. The score is a range-weighted mean absolute error that counts errors close to sleep onset up to ten times more than errors far from it. Our system is a streaming mixture of 74 compact causal networks in six families that read the same EEG through complementary views: raw waveforms, spectrograms and inter-electrode coherence, 413 engineered features, the stage probabilities of our own sleep stager, and ten minutes of context. The families are fused into one predictive distribution, which a time-dependent, cost-aware quantile rule turns into an answer. A calibration-free personalisation layer recognises returning users from 30 s of EEG and blends in networks fine-tuned on their earlier nights; on held-out nights it improves known users by 0.8 s per night at a cost of 0.1 s for new users. Outside data from 12 public sleep datasets (1,882 people; 4,427 countdown episodes, 991 h; 1,798 h of staged nights) entered training only after montage, spectral and amplitude harmonisation and a twin test for each model family. The final package scored 31.59 s on the sealed test set, first of 215 ranked entries, and passed the organizers' reproducibility audit.

---


### 235. [Vision-based reinforcement learning framework for real-time control of extrusion-based bioprinting](https://arxiv.org/abs/2612.09139)

**<font color=#1a73e8>作者：</font>** Usman Haider, Lukasz Szemet, Daniel Kelly 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Real-time control of extrusion-based bioprinting is important for achieving consistent print fidelity, reproducible strand geometry, and reliable construct fabrication. However, maintaining stable extrusion remains challenging because bioink flow can vary with material properties, nozzle geometry, mechanical imperfections, and environmental conditions.} In this work, we propose a segmentation-based reinforcement learning framework that integrates real-time visual perception with autonomous decision-making for closed-loop process control. A lightweight Convolutional Neural Network (CNN) is used to perform semantic segmentation on live video streams, enabling the extraction of deposition width as a compact state representation for reinforcement learning. Control policies are trained in simulation and deployed for real-time inference on embedded hardware. The proposed framework is implemented and validated on an extrusion-based three-dimensional bioprinting system. Hardware validation involved six independent physical prints per experimental condition. We benchmark multiple RL algorithms, including Q-learning, Proximal Policy Optimization (PPO), Twin Delayed Deep Deterministic Policy Gradient (TD3), and Soft Actor-Critic (SAC), and show that SAC achieves the best trade-off between accuracy, stability, and convergence speed. Moreover, in the combined hardware experiments, SAC reduced mean absolute extrusion error by 45.9\% relative to the no-correction baseline, while the largest single-condition reduction was 49.4\% for TD3 under under-extrusion. These results demonstrate the feasibility of embedded vision-based RL closed-loop control for the tested bioprinting system. The proposed RL-based control framework also performs competitively, when compared against traditional proportional and proportional-integral-derivative (PID) controllers in simulation.

---


### 236. [Crosscut Model for Discovery and Insight](https://arxiv.org/abs/2612.09146)

**<font color=#1a73e8>作者：</font>** Ilya A. Shkrob  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In a knowledge graph, discovery can arise by establishing a crosscut between distant branches of knowledge, making previously unrepresented relationships accessible in a new context. We develop a graph-based framework for guiding the search for such connections. Its central quantity is a nonnegative, generally directional pairwise relevance score, estimated by regression-based comparisons or supplied by another operational measure. Graph distance attenuates the modeled accessibility of these relationships, and proposed crosscuts are evaluated by the gain they produce in a graph-level functional. The framework yields results on first links between remote regions, including disconnected ones (insights, in the narrow sense used here, when a positively weighted relation is lifted from remote to accessible), redundancy and complementarity, intermediary interactions, the timing of connections, candidate rankings, and the dependence of these rankings on transferability and relevance profiles. Scores of all candidate first links follow from a single matrix expression and can be screened with a controlled error or pruned exactly. It combines operational relevance scores with structural analysis of how candidate connections change accessibility, providing a basis for AI-guided and autonomous discovery through the systematic generation, evaluation, and prioritization of new connections.

---


### 237. [Verifiability by Typing for Tree Ensembles](https://arxiv.org/abs/2612.09148)

**<font color=#1a73e8>作者：</font>** Stefano Calzavara, Lorenzo Cazzaro, Maxime Cordy  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Robustness verification of tree ensembles is computationally hard, limiting the scalability of exact verification techniques. Recent research addresses this issue by restricting training to produce models that admit efficient verification, but relies on syntactic conditions that may be unnecessarily restrictive. We propose a semantic approach to efficient robustness verification based on a type system for tree ensembles. Types track both the thresholds tested by individual trees and the path conditions under which they are reached, enabling the certification of ensembles that violate previous syntactic restrictions, while still admitting efficient robustness verification. We prove a type safety theorem showing that attacks against well-typed ensembles can be decomposed into attacks against individual trees, and conversely composed from them. This enables the reuse of efficient verification algorithms originally designed for large-spread ensembles. We further present a type inference procedure and integrate it into a training algorithm that automatically learns well-typed ensembles. Experiments with an implementation on top of LightGBM show that our approach improves over prior techniques in terms of accuracy and robustness.

---


### 238. [LoopHR: Efficient High-Resolution Image Generation via Detail-Aware Loop Allocation](https://arxiv.org/abs/2612.09152)

**<font color=#1a73e8>作者：</font>** Chao Liu, Yinhan Zhang, Yi He 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-resolution text-to-image generation aims to synthesize images far beyond the training resolution of a diffusion model from a text prompt alone. Existing training-free methods either run a large backbone on the whole canvas, which leaves its trained token grid and pays quadratic attention at the target size, or fuse predictions over native-resolution windows. The latter keeps every call native, yet suffers from layout inconsistency, because each window sees only its own crop, and content-blind computation, because a clear sky and dense texture receive the same network depth. We observe that a higher resolution mostly adds detail to a fixed layout, and that a lower-resolution image already shows where this detail is needed, which suits a looped transformer: its shared blocks can run a different number of times per window, and extra loops refine texture rather than layout. We thus present LoopHR, a training-free sampler that generates high-resolution images with a compact frozen Looped-DiT, keeping every network call at its native resolution. To resolve layout inconsistency, a time-aligned reference trajectory supplies a shared composition through a resolution cascade, and decaying low-pass guidance holds the windows to it early in sampling while leaving the high frequencies free later. To resolve content-blind computation, detail-aware loop allocation lets flat windows follow the reference and gives the full depth only to windows whose loops have not converged. On Aesthetic-4K, LoopHR achieves a lower Patch-FID at 4K than training-free methods built on FLUX and SDXL backbones over ten times larger, while running faster with less memory.

---


### 239. [Estimating Incremental Data Center Power Demand from Cryptographic Transitions](https://arxiv.org/abs/2612.09172)

**<font color=#1a73e8>作者：</font>** Michael J. Bommarito II  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence is accelerating cryptographic transitions faster than data centers replace hardware, yet national electricity forecasts omit the power cost of cryptographic changes. Most encrypted traffic today relies on built-in hardware circuits, most notably for the bulk-encryption standard AES, inside CPUs, network cards, firewalls, and switches. Retiring a hardware-accelerated algorithm before equipment refreshes pushes that work onto slower, power-hungry software. To size this risk across both connection handshakes and bulk encryption, we build an open before-and-after fleet power model calibrated with vendor hardware specifications and reproducible benchmarks across thirteen x86 and ARM devices. As of December 2026, post-quantum and web-certificate updates target handshakes and signatures while leaving bulk AES intact. In our illustrative scenarios, they raise facility power use by a median of 0.09% for server signing, or 0.15% in a separate case where they disrupt hardware acceleration. At 500 terawatt-hours of U.S. data center electricity use and $70 per megawatt-hour, those medians translate to roughly 0.05 to 0.09 gigawatts, or $30 to $55 million per year. By contrast, we estimate that a future bulk-encryption shock could cause a 1% to 5% increase in aggregate U.S. data center electricity demand, equating to roughly 0.6 to 2.9 gigawatts of continuous demand and $350 million to $1.75 billion per year.

---


### 240. [Echocabulary: Label-Free Text-Queried Localization in Raw Radar](https://arxiv.org/abs/2612.09178)

**<font color=#1a73e8>作者：</font>** Changxu Zhang, Zhaoze Wang, Yangbin Peng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Automotive radar measures range and radial velocity in darkness and adverse weather, yet conventional radar object detection relies on costly annotations for predefined categories. Transferring open-vocabulary semantics from pretrained vision models offers an alternative, but is hindered by ambiguous correspondence between image pixels and coarse radar cells. We introduce LoCaR, a framework for text-queried localization from raw radar without radar annotations or radar-text training pairs. During pretraining, LiDAR bridges camera pixels and radar cells, enabling cell-level aggregation of visual teacher features to supervise a dense radar representation. Geometric and radar-native objectives additionally preserve occupancy and Doppler information. At inference, a factorized query combines semantic similarity with predicted occupancy and motion probabilities, producing dense range-azimuth localization maps from radar alone. On RADIal, LoCaR achieves 0.85 radar-point AP for the "car" query, matching the camera teacher evaluated on the radar grid and outperforming a position-and-reflectivity baseline (0.68). It also localizes unlabeled concepts such as vegetation and guardrails. Radar Doppler further enables motion-qualified queries such as "approaching car" and "receding car", which a single camera frame cannot resolve. On K-Radar, LoCaR extends to a different 4D radar and generalizes from clear-weather training to rain, sleet and snow, retaining text-queried localization even when the camera teacher fails.

---


### 241. [Bit Flips in Edge AI: Effects of Quantization, Kernels, and Accelerators on Neural Network Fault Behavior](https://arxiv.org/abs/2612.09186)

**<font color=#1a73e8>作者：</font>** Reem Shehayib, Xianling Mu, Peter Kogge  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> While we have decades of experience with making conventional computing "fault-tolerant", the same is not true of our growing use of AI-based applications where, by their very nature, the results are "probabilistic". Thus, this paper asks which deployment choices determine how a neural network fails under hardware faults, especially for embedded and edge uses. We use a methodical process to inject bit flips into the stored parameters of MobileNetV2 and ResNet-18, trained on HiRISE Mars imagery, as deployed on four platforms: an x86 CPU, an Arm CPU (Raspberry Pi 5), an NVIDIA GPU (TensorRT), and a Hailo-8 dataflow NPU. Outcomes show that the type and severity of "errors" are a strong function of where the fault occurred and what kind of object it affected. Number representation, toolchain, and kernel algorithm all shape how faults become errors, while the processor's instruction set does not. For example, TensorRT's Winograd kernels double ResNet18's severe-fault rate in FP32. We also show that how faults are sampled can reverse conclusions, and we explain this with an analytical model whose predictions our experiments confirm and that applies to other systems. Together, these results represent a start in the development of best practices for the design of robust, dependable AI systems.

---


### 242. [Touch Is Not Enough: Context-Dependent Interpretation and Prediction of Affective Haptics](https://arxiv.org/abs/2612.09190)

**<font color=#1a73e8>作者：</font>** Qiaoqiao Ren, Yuanbo Hou, Madeline Balaam 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Affective interaction is an embodied and situated process in which emotional meaning emerges through interaction rather than isolated sensory signals. Although affective computing has extensively examined visual and auditory cues, the role of haptic feedback in situational emotional contexts and its differential contribution across affective dimensions remains insufficiently understood. This study examines how situational context shapes the perception of robotic haptic feedback across arousal, valence, and dominance. The findings concern two selected vibration patterns representing anger and comfort. In a controlled experiment, 32 participants viewed video scenarios in which a humanoid robot experienced 6 different contexts, followed by vibrotactile stimulation delivered through a wearable vibration sleeve. Participants rated the robot's perceived emotional state under three conditions: video-only, haptics-only, and combined video and haptics. Findings show dimension specific and asymmetric integration patterns. Perceived valence showed context-dependent haptic differences, while dominance was associated with both situational context and haptic pattern. In contrast, perceived arousal differed consistently between the two patterns while retaining contextual variation. Based on these findings, a dimension-specific affect prediction model is proposed to capture the asymmetric contributions of contextual and haptic signals. The model improves prediction accuracy compared to uniform multimodal fusion approaches, highlighting the importance of context-aware haptic integration in affective human-robot interaction.

---


### 243. [Outbidding and Outbluffing Elite Humans: Mastering Liar's Poker via Self-Play and Reinforcement Learning](https://arxiv.org/abs/2612.09196)

**<font color=#1a73e8>作者：</font>** Richard Dewey, János Botyánszki, Ciamac C. Moallemi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> AI researchers have long focused on poker-like games as a testbed for environments characterized by multi-player dynamics, imperfect information, and reasoning under uncertainty. While recent breakthroughs have matched elite human play at no-limit Texas hold'em (NLTH), the multi-player dynamics are subdued: most hands converge to only two players engaged through multiple rounds of bidding. In this paper, we present Solly, the first AI agent to achieve elite human play in Liar's Poker, a game characterized by continuous multi-player engagement, independent hand distributions, and a unique rebid feature that encourages bluffing. We trained Solly using self-play by extending Regularized Nash Dynamics (R-NaD), a model-free, actor-critic, deep reinforcement learning algorithm with zero test-time compute -- the first demonstration that regularized self-play policy-gradient methods can play competitively with elite humans in imperfect-information games with three or more players. Solly learned advanced bidding strategies, exhibited strong performance against learned best response agents, and played at an elite human-level in heads-up and multi-player Liar's Poker.

---


### 244. [MERLIN: A Benchmark for Adversarial Decision-Making under Imperfect Information](https://arxiv.org/abs/2612.09207)

**<font color=#1a73e8>作者：</font>** Felix Rydell, Mika Cohen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In this initial report, we introduce MERLIN, a reinforcement learning benchmark based on an adversarial, asymmetric, imperfect-information Anti-Submarine Warfare (ASW) wargame created by the British military. We describe the game and our implementation. Moreover, we train two baseline reinforcement learning agents using a PPO method and an Ataraxos-inspired method. We present and discuss the baseline results. The MERLIN environment and training code are available at this https URL

---


### 245. [Geometry-Aware Token Reduction for Zero-Shot Monocular Depth Estimation](https://arxiv.org/abs/2612.09212)

**<font color=#1a73e8>作者：</font>** Jakub Gregorek, Paraskevas Pegios, Balázs Dárius Szakter 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Transformer-based monocular depth estimators are accurate but costly, spending the same amount of computation on every scene regardless of its geometric complexity. While token reduction offers a possible remedy, existing token reduction methods ignore scene geometry. In this work, we propose a geometry-aware token reduction approach specifically tailored to zero-shot monocular depth estimation. We extend frozen transformer-based depth estimators with a lightweight classifier trained to identify planar regions and sky, which allows tokens in these regions to be reduced following a regular pattern. The reduced tokens are then restored through interpolation before they reach the depth head. The approach requires no ground-truth depth and adapts its computation to each image. Across five benchmarks, we reduce the computation of Depth Anything~3 and MoGe-2 by up to $1.36\times$ and $1.19\times$, respectively, while largely preserving accuracy, and by up to $1.58\times$ and $1.31\times$ with sparser patterns. At a matched compute budget, our approach achieves the best accuracy--speed trade-off among the compared methods. Project repository: this https URL

---


### 246. [StareToPair: Secure Group Pairing in Extended Reality Through Multimodal User Interactions](https://arxiv.org/abs/2612.09218)

**<font color=#1a73e8>作者：</font>** Chandrika Mukherjee, Reham Mohamed Aburas, Habiba Farrukh 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> In collaborative extended reality (XR) sessions, co-located users share sensitive content over a wireless network. The headsets meet ad hoc, with no pre-shared secrets or trust infrastructure, so a device cannot tell a participant from a bystander, and an adversary that joins the session can read or manipulate what the group shares. Existing pairing approaches either take longer with every added user or assume the adversary cannot both observe the out-of-band channel, such as a shown gesture or a spoken code, and control the network. We present StareToPair, a system that pairs an entire group of XR headsets at once using only their built-in sensors. One user designates the area where the group stands and performs a single hand gesture, and the others follow it with their eyes. Since an adversary can follow the same public gesture, StareToPair checks where the gaze comes from, not only whether it follows the gesture. Our key insight is that a user's gaze rays following the gesture trace back to that user's eyes, so StareToPair recovers each user's position from their gaze and delivers the group key only to devices whose position matches that of a group member. Because one public gesture serves all users, pairing time barely grows with group size. We evaluate StareToPair on HoloLens 2 with 32 participants. Four users pair simultaneously with 98.3% success in 10.7 s, and participants find StareToPair easy to use. We further evaluate StareToPair's localization accuracy, its pairing success across different users and random gestures, and its scalability to simulated groups of up to 11 users. StareToPair rejects every impersonation attempt by a co-located adversary with its own headset, and we formally verify its resilience to eavesdropping, replay, and impersonation. Our evaluation shows that StareToPair is a fast, scalable, and usable path to secure group collaboration in XR.

---


### 247. [TASC: Sparse Attention for Video Diffusion with User-Specified Speedup Targets](https://arxiv.org/abs/2612.09221)

**<font color=#1a73e8>作者：</font>** Hossein Entezari Zarch, Lingyi Liu, Binh Tang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion Transformers (DiTs) enable high-quality video generation but incur substantial computational costs due to quadratic spatiotemporal attention, particularly at high resolutions and long video durations. Existing sparse attention methods reduce these costs by selectively computing important attention interactions, but their sparsity parameters do not directly translate into predictable runtime speedups, and their budgeting policies may overlook substantial differences in attention characteristics across model components. We present TASC, a speedup-guided adaptive attention budgeting framework that translates user-specified speedup targets into attention computation budgets using a calibrated runtime model and dynamically adjusts sparsity through online calibration. TASC further exploits variations in attention concentration to distribute computation across groups of similar query tokens, allocating larger budgets to those with more concentrated attention distributions. Evaluations across Wan2.1, Wan2.2, and HunyuanVideo on text-to-video and image-to-video generation demonstrate that TASC consistently improves generation fidelity over existing sparse attention methods while requiring fewer exact attention computations, achieving up to 74.4$\times$ attention computation reduction. Across multiple models and resolutions, TASC achieves a mean absolute deviation of only 1.48% from requested speedups and delivers up to 41$\times$ per-iteration speedup over dense attention for 4K video generation. The code will be released upon acceptance.

---


### 248. [Toward Automated UI-Attack Vetting of WebXR Apps](https://arxiv.org/abs/2612.09224)

**<font color=#1a73e8>作者：</font>** Chandrika Mukherjee, Habiba Farrukh, Z. Berkay Celik  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> WebXR lets users interact with immersive 3D environments through the browsers of their head-mounted displays. These environments rely on UI properties such as transparency and object overlap to create realistic immersive experiences. Recent work shows that adversaries can exploit these properties to intercept or forge user input, causing harm such as data theft and financial loss without the user's knowledge. Prior work also detects these attacks at runtime, but only after a user has encountered one. We propose XRVet, an automated pipeline that vets WebXR applications for UI attacks before they reach users. XRVet runs the application with an emulated headset, explores it without knowledge of any attack, and reuses runtime detection policies as offline test oracles. It reports a violation only if replaying the actions that caused it reproduces it. We evaluate XRVet on an open-source WebXR game with three UI attacks from prior work. Its systematic sweep reaches every attack in every run, including one held out during development, and detects every violation without human involvement.

---


### 249. [Imperio Argentina no es un nombre de PER. An analysis of spans in Spanish NER datasets](https://arxiv.org/abs/2612.09226)

**<font color=#1a73e8>作者：</font>** Elena Alvarez-Mellado  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Named entity recognition (NER) systems are usually compared by a single F1 score on a fixed test set. That score says little about what the test set asks of a system: how many test spans were already seen in training, whether they carry consistent labels, and whether new spans resemble training spans. We profile the spans of five Spanish NER datasets (CoNLL-2002, CAPITEL, MultiCoNER I, WikiANN and PharmaCoNER) along these dimensions, using a package that we release and that works on any BIO-encoded dataset. In the two newswire datasets (CAPITEL and CoNLL-2002), about two thirds of the test spans occur in training, almost always with their own label; most spans are single, title-cased tokens; and the two datasets have almost the same profile. These results highlight that Spanish lacks a benchmark for NER that explores adversarial cases and that covers harder examples systematically so that the generalization capacity of models can be truly assessed.

---


### 250. [OmniDiMM: Bridging 1D, 2D, and 3D with Any-to-Any Multimodal Modeling](https://arxiv.org/abs/2612.09231)

**<font color=#1a73e8>作者：</font>** Jason Toskov, Oriol Barbany, Rishubh Singh 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The physical world is spatially three-dimensional, yet existing large-scale multimodal models are often built mostly around 1D, 2D and 2.5D modalities. To move toward a more complete and actionable understanding of physical reality, methods that natively model and generate across 1D, 2D, and 3D modalities are desirable. We present OmniDiMM, an any-to-any foundation model trained on diverse 3D including meshes, Gaussian splats, voxels, and NeRFs; 2D such as images; and 1D modalities like text. We develop tokenizers for diverse 3D modalities, such as triplanes of NeRF weights, UDFs, and 3DGS, that convert them into discrete tokens, which enables multimodal masked modeling for joint training. Out of the box, OmniDiMM can directly perform standard tasks such as novel-view image synthesis and 3D generation from images, where it matches or outperforms existing specialized methods. As an any-to-any model, it can also convert between different 3D representations, such as NeRF weights and UDFs, and generate various 3D modalities from 2D inputs, including DINOv2 features and surface normals. Joint training across 3D modalities also leads to improved transfer performance on downstream tasks such as grasping, classification, and object pose prediction. We scale to 1T tokens across 1M objects and a 1B-parameter model. Pretrained models, training code, and the multimodal dataset are available on the project page at this https URL

---


> [!TIP]
> 当前位于：**201-250**（第 5/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
