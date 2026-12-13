# 🧠 大模型相关研究 | 2026年12月14日

> 本类共 **242** 篇论文：已确认 **223** 篇，待复核 **19** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**51-100**（第 2/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-242](./part-05.md)

---

### 51. [On the Robustness of Small Language Models for Smishing Detection Against Adversarial Text Perturbations](https://arxiv.org/abs/2612.15995)

**<font color=#1a73e8>作者：</font>** Seyed Mohammad Sanjari, Mir Mehedi A. Pritom, Maanak Gupta  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Small language models (SLMs) are promising for on-device smishing (SMS phishing) detection, yet their robustness to realistic text perturbations remains understudied. We evaluate six open-weight, instruction-tuned SLMs (3-10B parameters) on a near-balanced corpus of 2,107 SMS messages, examining prediction robustness, prompt-configuration sensitivity, and explanation reliability. Our black-box framework applies character-, word-, sentence-, and multi-level perturbations, retaining only variants that satisfy a semantic-similarity threshold. We evaluate each model under four prompt configurations varying role framing and output mode. Our results reveal attack-specific failure modes. Among retained variants, sentence-level paraphrasing yields the highest observed evasion rate, whereas character-level perturbations primarily cause legitimate messages to be misclassified as smishing, which is a failure mode not captured by attack success rate alone. Predictions are generally stable across prompt configurations, but requesting explanations or adding expert framing can alter labels, with model-dependent and sometimes opposing effects. For one model, rationale generation itself depends on prompt framing. When both clean and perturbed predictions are correct, rationales for true clean-perturbed pairs are more similar than rationales for unrelated clean messages with the same predicted label, indicating that explanations retain message-specific information. Overall, the robustness of SLM-based smishing detection depends on both perturbation type and prompt configuration, with substantial variation across models. We release our perturbation pipeline, prompt templates, and evaluation code to support reproducibility.

---


### 52. [Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models](https://arxiv.org/abs/2612.15996)

**<font color=#1a73e8>作者：</font>** Sohyun An, Jieyu Lin, Anxhelo Diko 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language-Action (VLA) models benefit from complementary camera views that mitigate occlusions and limited visibility in robotic manipulation. However, conventional multi-view processing increases visual encoding costs and introduces numerous visual tokens into the large Vision-Language Model (VLM), substantially increasing computation during training and inference. We propose \textbf{Edge-Expert VLA (EE-VLA)}, an efficient and scalable framework that preserves the host VLA's original vision--language pathway while assigning lightweight visual experts to additional cameras. Each expert extracts a single compact token that directly conditions action generation, reducing visual encoding and action-side costs while bypassing the large VLM. These decoupled experts can operate in parallel with the host VLA's vision--language processing or be deployed near their respective cameras to further reduce central computational load. Across three manipulation benchmarks using GR00T N1.7 and $\pi_{0.5}$ models, EE-VLA achieves comparable or improved performance over conventional full multi-view processing. On RoboCasa-GR1-Tabletop-Tasks, five-camera EE-VLA achieves 66.3\% success rate with GR00T N1.7, compared with 66.1\% for conventional processing and 51.2\% for the single-camera baseline. With $\pi_{0.5}$, EE-VLA achieves 59.2\% versus 45.2\% for conventional processing. Scaling from one to five cameras increases inference FLOPs by only 25.0\% with EE-VLA, compared with 214.5\% conventionally, while also reducing training costs and inference latency. Further analyses reveal how complementary viewpoints improve robustness to camera disruptions and policy learning efficiency, and characterize the contribution of individual views to action prediction. Overall, EE-VLA provides a scalable approach to leveraging multi-view perception in VLA models with substantially reduced computational overhead.

---


### 53. [CoMeL: Core Entity-Driven Medical Knowledge Extraction with Large Language Models](https://arxiv.org/abs/2612.16005)

**<font color=#1a73e8>作者：</font>** Linkun Feng, Youwei Luo, Bijiang Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Constructing medical knowledge graphs (KGs) from textual corpora is important for clinical applications. However, existing methods present two major limitations: (1) heavy reliance on manual annotation and (2) insufficient capabilities in identifying complex medical relationships without specific training. In this paper, we propose CoMeL, a training-free framework that integrates the semantic understanding of large language models (LLMs) with core entity-driven subgraph expansion for medical knowledge extraction and validation. Specifically, CoMeL performs entity-based iterative node expansion through multi-path relation retrieval, adopts a progressive evaluation framework with ambiguous relation disambiguation, semantic consistency checking, and entity type validation to enhance factual accuracy, and collaboratively utilizes LLMs with clustering for knowledge fusion. Experiments on three public medical datasets and a curated pediatric corpus show that CoMeL improves the average F1-score by 5.82\% over baseline models for relation extraction, with a larger 11.51\% gain on datasets with multiple relation types, validating its effectiveness in medical knowledge extraction. Our code and data are published anonymously at this https URL

---


### 54. [DR-Detect: Distributionally Robust Optimization for Machine-Generated Text Detection](https://arxiv.org/abs/2612.16010)

**<font color=#1a73e8>作者：</font>** Zhe Luo, Di Wu, Xuezheng Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The growing use of large language models to create social media content highlights the need for machine-generated text detectors that remain effective across varying distributions. However, existing training-based detectors often struggle to generalize beyond their training distribution, with substantial performance drops under distribution shift. To address this limitation, we propose DR-Detect, a detection method based on Constrained Distributionally Robust Optimization (CDRO). CDRO models the worst-case risks for human-written and machine-generated text within separate KL uncertainty sets to formulate a constrained robust risk minimization objective. We optimize this objective by combining KL-constrained inner maximization with primal--dual updates to improve generalization and robustness under distribution shift. To evaluate generalization under such shifts, we construct M3GT-Bench, which spans four languages, six domains, and eight model families, with generation, polishing, and rewriting tasks evaluated across five text-length settings and four types of attack. Experiments on M3GT-Bench demonstrate improved generalization across diverse distribution shifts, with DR-Detect achieving an absolute improvement of 14.3% in average TPR@5% over the strongest baseline.

---


### 55. [When Should Voice Assistant Step Back? Exploring Risk-Adaptive AI Voice Assistance with Older Adults in Mobile Banking](https://arxiv.org/abs/2612.16012)

**<font color=#1a73e8>作者：</font>** Yuxiang Li, Liang Luo, Yu Gu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly shaping voice-based assistance, yet how they should support older adults in consequential mobile-banking transactions remains unclear. While conversational AI may reduce interaction barriers, fluent and proactive assistance can also obscure transaction states and blur the boundary between support and authorization. We conducted a design-probe study with 12 older adults using SafeVoice, an LLM-based voice assistant for mobile banking. Participants completed a simulated transfer, reflected on assistant behavior, and reconfigured preferred assistance through design cards. Analysis revealed tensions between supportive assistance and financial agency, voice convenience and transaction inspectability, and social warmth and professional restraint. Participants expected AI behavior to shift from brief orientation to verification support and greater restraint near final authorization. Based on these findings, we conceptualize this shift as risk-adaptive conduct and provide design considerations for consequential voice assistance. While situated in mobile banking, our insights extend to broader applications of voice-based AI.

---


### 56. [CMRC: Consistent Multi-level Representation Calibration for Cross-Domain Zero-Shot Anomaly Detection](https://arxiv.org/abs/2612.16016)

**<font color=#1a73e8>作者：</font>** Hangxu Fang, Gui Wang, Jinjian Wu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Zero-shot anomaly detection requires detecting anomalies in unseen target domains using only source-domain training data. While vision-language models provide a strong foundation, existing methods do not sufficiently address the systematic scale drift of decision signals across the pixel, image, and semantic levels under domain shift, which makes source-derived thresholds less reliable even when threshold-free metrics remain strong. To improve the effectiveness of transferring source-domain thresholds to unseen target domains, we propose Consistent Multi-Level Representation Calibration (CMRC) to enhance the cross-domain stability of multi-level representations. At the pixel level, a spectral representation calibrator suppresses frequency noise from domain shift by treating the patch token spectrum as a calibration target rather than a discriminative cue. At the image level, a dual-tier prototype reference memory provides a transferable normal reference using a shared global prototype bank and per-class residual banks. At the semantic level, a semantic retrieval prompt calibrator adapts class-conditioned prompts through learned offsets and retrieval-based interpolation for unseen categories. Experiments on 15 industrial and medical benchmarks demonstrate strong cross-domain detection performance and improved transferability of source-derived decision thresholds without target-domain recalibration.

---


### 57. [Stand Alone, Improve Together: Distributed Error-Aware Collaborative Inference for Edge Large Language Models](https://arxiv.org/abs/2612.16026)

**<font color=#1a73e8>作者：</font>** Feiye Ye, Ningning Ding  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models are increasingly expected to run on edge and personal devices, where low-bit quantization enables local inference under constrained resource budgets. However, aggressive quantization degrades accuracy, and recovering this loss often places extra compensation computation back on the same constrained device. Collaborative inference with external devices offers a promising auxiliary path, but existing methods typically split the critical forward path or keep quantization-error recovery on the constrained device. To address such blocking and overhead limitations, we propose Distributed Error-Aware Collaborative Inference (DEAC), a collaborative inference framework that derives asynchronous auxiliary compensation from quantization errors to recover accuracy. The main device runs the quantized model without waiting, while auxiliary devices compute correction signals for later-layer injection. Concretely, DEAC builds first-order MLP corrections from quantization errors, selects layers with large error impact under auxiliary resource budgets, and learns cross-layer mappings that adapt asynchronous corrections to later injection points. Experiments on low-bit quantized language models show that DEAC reduces perplexity by 33.9% on WikiText-2 and 34.6% on C4, and improves average zero-shot accuracy by 6.49% over raw quantized models.

---


### 58. [CreSTAL: An In Silico Reinforcement Learning Environment for Targeted Materials Editing](https://arxiv.org/abs/2612.16035)

**<font color=#1a73e8>作者：</font>** Jordan Madison, Amandeep Gupta, Piyush Jha 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We present CreSTAL, an in silico reinforcement learning environment for training language models to edit crystalline materials toward desired properties, together with an open dataset of 2.61 million computed edit evaluations. The environment connects structured proposals to composition checks, learned-force relaxation, and property prediction, recording the outcomes used to construct scalar rewards. We study supervised fine-tuning followed by single-edit RL for four open language models, evaluating successive editing on 1,000 held-out materials with a $1.4 \pm 0.05$ eV band-gap target. Qwen3-4B improves from 111 to 148 target hits, while other models show smaller gains or declines. Two Qwen reward variants reach 156 and 157 hits, compared with 143 for CDVAE latent-space optimization. The released resource contains raw and curated candidate views, starting structures, historical demonstrations, and training-ready conversations. Together, CreSTAL and its dataset provide infrastructure for studying property-directed materials-editing policies and their rewards.

---


### 59. [GUIDE: Error-Guided Masking for Diffusion Refinement of Autoregressive Drafts](https://arxiv.org/abs/2612.16051)

**<font color=#1a73e8>作者：</font>** Vedanth Ramanathan, Shiva Soundappan, Shyamak Singh  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A mistake early in a language model's worked math solution can carry through to the final answer. Speculative Refinement (SpecRef), our state-of-the-art baseline, hides parts of the draft so a diffusion model can fill them in and repair the solution. It edits every draft and hides most of each one, which gives the editor room to make repairs and puts correct answers at risk. This raises two questions: which tokens should the editor rewrite, and which drafts should it edit at all? On development drafts, giving the editor room to revise steps that depended on the first error led to more repairs. We introduce GUIDE, which keeps the same drafter and editor and uses a language model judge to answer both questions. GUIDE leaves a draft unchanged when the judge finds no usable wrong line, and otherwise rewrites from that line to the end. On all 1,319 GSM8K test problems, GUIDE reached 62.3% accuracy versus 55.0% for SpecRef and 51.6% for entropy at the same token count on each draft. GUIDE broke 26 correct drafts versus 112 for SpecRef. Learned line routers and a draft gate also reduced breaks relative to SpecRef without calling the judge at inference. On code, we test how selective masking affects programs that already pass their tests.

---


### 60. [A Four-Layer Neurosymbolic Hyperontology Architecture for Local Retrieval-Augmented Generation: Integrating Syntactic n-Grams, Soft Cosine Similarity, Meaning-Text Lexical Functions, and Arithmetic Congruence Indexing](https://arxiv.org/abs/2612.16054)

**<font color=#1a73e8>作者：</font>** Christian Efraín Maldonado-Sifuentes, Olga Kolesnikova, Grigori Sidorov 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Retrieval-Augmented Generation (RAG) with local language models faces a structural trade-off: flat lexical chunking preserves surface wording on single-document lookup but loses n-ary clinical co-occurrence and cross-study synthesis, whereas pairwise knowledge graphs fragment multi-argument mechanisms and conflate opposite polarities. We present a Four-Layer Neurosymbolic Hyperontology Architecture (auto-hyperontology v0.5.0) governed by a formal Orthogonality Invariant partitioning four symbolic representational tiers (not neural network layers): (i) Layer 1, dependency-based syntactic n-grams (sn-grams) serialized via bifurcated bracket-and-comma metalanguage and scored with a Positive Semi-Definite (PSD) Soft Cosine Measure; (ii) Layer 2, canonicalization via 65 Simple Standard Meaning-Text Theory (MTT) Lexical Functions (LFs) with bilingual support-verb promotion, polarity tagging, and symbolic-domain bypass; (iii) Layer 3, attributed n-ary hyperedges with polarity-preserving canonical merging; and (iv) Layer 4, lossless Chinese Remainder Theorem (CRT) congruence keys over coprime moduli (997, 97, 31, 13), prime-jump traversal, normalized scoring R_lambda, and token-budgeted attribute pruning. We evaluate on PubMedQA across two teacher compilers (qwen38flash and medgemma2:26b) and run a five-system ablation across standard PubMedQA, multi-hop synthesis, and adversarial refusal using independent model families (Teacher: medgemma2:26b, Student: intuyt:macro, Blind Judge: qwen3:30b-a3b). On standard PubMedQA, the full four-layer model achieves ~94% Faithfulness, ~96% Correctness, and 100% Decision Accuracy, outperforming BM25 (~82%/82%/83%) and v0.4.0 (~76%/77%/100%) while collapsing 95% bootstrap CIs from +/-25% to +/-3%, reaching 91.7% multi-hop correctness (+10.0 pts over BM25) and Pareto-dominating v0.4.0 and the cosine-only (S=I) ablation at ~96% composite quality.

---


### 61. [Point or Abstain: A Benchmark and Training-Free Method for Part Grounding with LVLMs](https://arxiv.org/abs/2612.16058)

**<font color=#1a73e8>作者：</font>** Yelin Heo, Jin Hyun Kim, Sungeun Hong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Part grounding requires locating specific object parts while recognizing when they cannot be visually grounded. Even when an object is visible, its queried part may be absent, occluded, or outside the image. However, existing part-pointing benchmarks primarily evaluate localizable parts, with limited assessment of part-level ungroundability. We introduce Open-Presence Part Grounding, requiring models to localize visually groundable parts and abstain otherwise. To support this task, we construct PartCan from PACO-LVIS, with human-verified part-ungroundability cases and matched test triplets spanning Part Groundability (PG), Object Ungroundability (OU), and Part Ungroundability (PU), sharing a common object-part query and a point-annotated support image. We further propose PAGER, a training-free method that builds on attention-correspondence-based point localization and combines an LVLM's Yes/No logit margin with candidate-level visual evidence for groundability-aware abstention. Evaluation on PartCan-Matched reveals substantial rejection gaps between object-absence and part-ungroundability, reaching 53.25 percentage points for SAMTok. Compared with POP + Margin Gate, PAGER improves positive pointing accuracy by 10.25 percentage points and the combined pointing-and-rejection score by 5.88 percentage points on PartCan-Matched using Qwen2.5-VL-7B.

---


### 62. [ShotFix: Agentic Tree Search for Multi-Shot Video Generation](https://arxiv.org/abs/2612.16083)

**<font color=#1a73e8>作者：</font>** Hyomin Kim, Seohwan Yun, Ye Rin Kim 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video generation agents decompose a script into shots and generate each shot with off-the-shelf image and video models, yet a single pass often fails to follow the script: requested objects are omitted, actions are left incomplete, and characters drift from their reference images. The same failure in the clip generated for a shot may stem from different inputs, such as the prompt, the reference images, or the keyframe, and the clip alone does not reveal which input is responsible. Existing approaches to correcting these failures either resample without revising the inputs, or revise the inputs but carry a single candidate from one round to the next. Since it is unknown in advance which correction will resolve a failure, several corrections have to be tried and their results kept. We present ShotFix, a training-free multi-agent framework that corrects each shot by a tree search over corrections. The search is carried out by four VLM-based agents, which evaluate clips, propose corrections, select which corrections to run, and connect the finalized shots. In specific, an Evaluator reports the failures of each clip. A Proposer expands a failed clip into several corrections, each revising a different input that may be at fault. Instead of running every correction, a Selector reasons over the global record of the tree to decide which ones to run. Finally, a Connector carries newly introduced objects, places, and lasting state changes to the following shots. Experiments on 30 multi-shot scripts show that ShotFix outperforms existing video generation agents in script following, cross-shot consistency, and motion quality.

---


### 63. [APRO-MoE: Adaptive Precision Offloading for Efficient SSD-backed MoE Serving](https://arxiv.org/abs/2612.16084)

**<font color=#1a73e8>作者：</font>** Wei Xiong, Jie Zhang, Zitao Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When the expert weights of a mixture-of-experts (MoE) model exceed the combined capacity of CPU and GPU memory, uniformly lowering their precision can degrade model quality, while loading whole experts from SSD on demand can stall inference. The latter problem is particularly pronounced during prefill and concurrent decoding, when a single forward pass may activate more experts than memory can hold. We present APRO-MoE, an adaptive precision offloading system for local MoE inference. Its nested weight representation keeps an executable low-precision base for every expert in memory, so only precision upgrades require SSD reads, and only the missing refinement data are fetched. We design a policy that uses recent routing history to select experts for higher precision by accumulated gating weight and gives frequently invoked experts within that set priority on the GPU. Our CPU and GPU kernels operate on the nested representation, increasing parallelism for small batches and reusing reconstructed weights across tokens in larger batches. On Qwen3.5-122B-A10B and Qwen3.5-397B-A17B, APRO-MoE delivers $10.0$--$20.9\times$ the request-level prefill throughput and $2.1$--$2.6\times$ the single-request decode rate of the fastest evaluated SSD offloading baseline for each metric and setting. At 16 concurrent requests, its aggregate output throughput reaches $19.75\times$ and $9.86\times$ that of the fastest evaluated baseline on the two models, respectively. On MMLU and HellaSwag, APRO-MoE's scores are within 0.3 percentage points of the uniform high-precision baseline in our quality evaluation setting.

---


### 64. [ExperienceReaderBench: Diagnosing Whether Language Models Can Apply Supplied Experience](https://arxiv.org/abs/2612.16090)

**<font color=#1a73e8>作者：</font>** Heng Lu, Gang Liu, Hengtao Wu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language agents are expected to adapt to local procedures by reusing recorded experience instead of being retrained. When such an agent errs, end-to-end scores cannot tell whether it lacked the right experience or failed to use it. We study the second case: given relevant experience, does a model take the action it implies? Experience often records cases rather than rules, so the model must infer the rule and judge whether it applies. ExperienceReaderBench (ERB) contains 384 pairs of situations from 128 fictional teams that differ in one detail, such as who sent a request, and need different actions under a local rule; without memory, no run solves more than 4.2% of pairs. Giving the same rules as cases, explicit rules, principles or summaries to fourteen models, we find that following a rule does not imply inferring it: GPT-5.2 solves 78.9% of pairs given the rule but 34.6% given the cases (32.3% at its highest reasoning effort), and models that follow rules equally well differ by up to 38 points with facts and principles. With the relevant cases selected the best models solve over 90%, but none exceeds 82.6% with team-wide principles or 65.6% with a team summary, and labeling a rule as verified policy rather than experience changes accuracy by up to 20 points.

---


### 65. [MSK-CRAFT: Benchmarking Tool-Using Agents for Structured Musculoskeletal Radiograph Assessment](https://arxiv.org/abs/2612.16092)

**<font color=#1a73e8>作者：</font>** Songxiao Yang, Pengyu Dai, Haolin Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Plain radiography is widely used for musculoskeletal (MSK) assessment, including inflammatory joint-damage scoring, skeletal-maturity estimation, fracture characterization, and bone tumor evaluation. Unlike coarse abnormality recognition, these tasks require structured assessments that may combine localized findings, quantitative or ordinal estimates, multi-image comparison, and uncertainty-aware refusal. However, existing MSK imaging benchmarks mainly evaluate isolated prediction tasks, while current medical-agent benchmarks do not directly test whether agents can orchestrate imperfect image-analysis tools to produce standardized and auditable radiographic assessments. We introduce MSK-CRAFT, to our knowledge the first agent benchmark for structured MSK radiograph assessment using upper-extremity radiographs as a controlled MSK setting. MSK-CRAFT contains 18,351 question-answer pairs spanning five top-level tasks, 23 subtasks, and 27 raw question types, across five granularity levels (G0-G4), covering rheumatoid arthritis assessment using Sharp/van der Heijde (SvdH) scoring, bone-age assessment, fracture and bone tumor evaluation, and out-of-scope handling, with support for longitudinal and bilateral comparison. It provides 48 typed MCP-compatible tools with reliability information and a trace-grounded protocol for evaluating final accuracy, routing, tool use, calibration, refusal, and efficiency. Experiments on 574 expert-selected questions demonstrate the benefits of combining specialist perception with agent-mediated tool use, improving answer accuracy from 0.36 to 0.54 with the same Qwen3-VL backbone. Across ten tool-using agents, accuracy ranges from 0.47 to 0.58, with expected calibration error (ECE) values between 0.20 and 0.38. Further analysis identifies persistent limitations in evidence integration and case-level synthesis, even when agents have access to specialist tools.

---


### 66. [Teaching Masked Diffusion Language Models to Say Nothing](https://arxiv.org/abs/2612.16095)

**<font color=#1a73e8>作者：</font>** Jacob Devasier  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Masked diffusion language models (MDLMs) must fill every supplied mask position, even when the target text does not require every position to be filled. Without the ability to abstain from filling unnecessary positions, MDLMs fail almost completely at structured template infilling. Recent work addresses variable-length generation via special <expand> and <delete> tokens to resize the sequence, but dynamic resizing requires sequential edits and struggles when many sparse slots must be filled simultaneously. To address this, we keep the template fixed and introduce Token Abstention Training (TAT), which teaches MDLMs to fill unused mask positions with a dedicated null token (<|null|>). TAT achieves 100% schema compliance while filling entire templates in a single diffusion step, approaching a size-equivalent autoregressive model at 3.8x the throughput. Out-of-domain and cross-task transfer experiments demonstrate that TAT generalizes abstention capabilities across tasks and MDLMs. Code and data are available at this https URL

---


### 67. [CUPA: Direct Uplift Learning with LLM Counterfactual Profiles for Advertiser Rebate Allocation](https://arxiv.org/abs/2612.16098)

**<font color=#1a73e8>作者：</font>** Ke Chen, Kai Wang, Boning Xu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Online platforms widely use incentives to influence user decisions, making uplift modeling key to identifying individuals whose behavior is most likely to change under an intervention. Existing studies mainly focus on consumer-facing promotions such as coupons, discounts, and cashback. In contrast, we study a less-explored advertiser-side incentive setting, where an advertising platform encourages advertisers to adopt budget-increase recommendations through pop-up reminders and conditional rebates on advertising expenditure. The resulting decision requires identifying advertisers whose adoption is genuinely increased by the incentive, rather than those who would adopt naturally, despite sparse outcomes and absent counterfactual feedback. We propose CUPA, an LLM-augmented uplift learning framework. CUPA introduces a direct post-incentive response-uplift decomposition, which jointly predicts the adoption probability under incentive and the conditional average treatment effect through separate response and uplift heads. This parameterization makes uplift an explicit learning target rather than a noisy difference between independently estimated potential outcomes. To supervise the otherwise unobserved uplift, we use an LLM to reason about each advertiser under incentivized and non-incentivized scenarios and construct paired counterfactual response profiles. We further refine the LLM-induced pairwise preferences using factual residuals from a cross-fitted doubly robust score, producing dense yet behaviorally grounded supervision for the uplift head. We evaluate CUPA on 1,074,601 industrial advertiser-incentive records and further validate it on IHDP, a semi-synthetic benchmark with ground-truth treatment effects. CUPA consistently outperforms baselines on industrial uplift prioritization and achieves the best treatment-effect estimation and ranking among compared methods on IHDP.

---


### 68. [Don't Waste Tokens: Relaxed Resampling Speculative Decoding (RRSD) for Autoregressive Image Generation](https://arxiv.org/abs/2612.16102)

**<font color=#1a73e8>作者：</font>** Juhyung Ha, Yu Wang, Frangil M Ramirez 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Speculative decoding accelerates autoregressive image generation by verifying several proposed tokens in a single forward pass. At the first rejection, standard speculative decoding commits a replacement and ends the pass because predictions for later positions were computed using the rejected token. We introduce Relaxed Resampling Speculative Decoding (RRSD), which uses visual token similarity to decide when verification can continue. RRSD draws replacement candidates from the target distribution and commits the first one sufficiently similar to the rejected token in the visual codebook. It then verifies later proposals using the predictions from the same pass, relaxing exact sampling from the target distribution. We evaluate RRSD with both self-speculative and draft-based decoding. On MS-COCO, self-speculative RRSD achieves speedups of 6.06$\times$ on LlamaGen-XL and 6.25$\times$ on Lumina-mGPT over standard autoregressive decoding. On LlamaGen-XL, all four image quality scores improve even though the target model assigns lower likelihood to the generated tokens. On Lumina-mGPT, prompt alignment and aesthetic quality remain comparable to autoregressive decoding, while preference scores decline.

---


### 69. [Language Denoising Objectives Extend the Value of Limited Data](https://arxiv.org/abs/2612.16107)

**<font color=#1a73e8>作者：</font>** Justin Lovelace, Christian Belardi, Srivatsa Kundurthy 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Causal language modeling (CLM) became the dominant pretraining objective when high-quality training data was abundant relative to compute. Now that compute outpaces the supply of unique data, modern training recipes routinely repeat data, and under repetition CLM is prone to overfitting. In this work, we propose to supplement CLM with denoising objectives, such as span masking, which resample corruptions on every pass to resist overfitting. Through a scaling study across model sizes, unique data budgets, and repetition counts, we show that supplementing CLM with denoising objectives reduces overfitting by nearly half at a negligible cost in single-epoch training. Models can therefore train for more epochs on the same data and reach lower loss than with CLM alone. These gains carry over to downstream math reasoning when a small domain corpus is repeated during pretraining or midtraining. Supplementing CLM with denoising is a drop-in change that extends the value of limited data.

---


### 70. [Towards Trustworthy Change Captioning: A Semantic-Guided Framework for Hallucination Suppression in Remote Sensing Images](https://arxiv.org/abs/2612.16118)

**<font color=#1a73e8>作者：</font>** Zhongxiang Xie, Shuangxi Miao, Pinzhou Guan 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Remote sensing image change captioning (RSICC) aims to describe bi-temporal changes with natural language, but its reliability is often compromised by object hallucination and insufficient direction-aware modeling. Existing methods may generate visually plausible but non-existent entities due to ambiguous overhead imagery, while symmetric change operators provide limited cues for distinguishing appeared from disappeared objects. To address these issues, we propose TrustCC, a reliability-oriented framework that enhances semantic grounding and asymmetric change perception for trustworthy change captioning. Specifically, TrustCC mines scene-level semantic priors from bi-temporal images via a vision-language foundation model (VLM) and grounds them into visual features to alleviate semantic ambiguity. It further introduces a semantic-guided asymmetric change perception operator that decomposes temporal differences into "addition" and "removal" streams for more explicit transition modeling. A visual-semantic fusion decoder then adaptively integrates cross-modal contexts for caption generation. Crucially, we adapt Caption Hallucination Assessment with Image Relevance (CHAIR) to the RSICC evaluation protocol for reference-based object hallucination assessment, complementing conventional captioning metrics. Extensive experiments on LEVIR-CC and WHU-CDC demonstrate that TrustCC achieves competitive scores of 79.79 and 88.91 on the unified captioning metric $S_m^*$, while reducing instance-level $\mathrm{CHAIR}_i$ to 8.72% and 10.87%, respectively. Code and weights will be available at this https URL after a possible publication.

---


### 71. [EpiParamAgent: Automating Systematic Reviews of Epidemiological Parameters](https://arxiv.org/abs/2612.16120)

**<font color=#1a73e8>作者：</font>** Haoyang Yan, Zengyang Shao, Yuan Bai 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Timely estimates of epidemiological parameters, such as serial interval and reproduction number, are critical for informing public health decisions, particularly during disease outbreaks. However, systematic reviews used to synthesize these parameters remain labor-intensive and time-consuming. Here, we developed EpiParamAgent, a large language model (LLM)-based agent that automates the systematic review workflow from a user-specified Boolean query to final parameter estimation, without human intervention. Evaluated on 22 published systematic reviews of COVID-19 and mpox, collectively comprising 12,758 records, EpiParamAgent completed each review workflow within hours, while producing parameter estimates that closely matched those reported in the source reviews. For COVID-19, the mean absolute errors were 0.19 days for serial interval, 0.47 for reproduction number, and 0.54 percentage points for fatality rate; the corresponding errors for mpox were 1.20 days, 0.02, and 1.54 percentage points, respectively. EpiParamAgent identified most studies included in the source reviews while substantially reducing screening workload, and parameter estimates improved further when it was supplied with the source-review study sets. Together, these findings indicate that LLM-based agents could enable timely, continuously updated evidence synthesis while allowing experts to focus on domain-specific judgment, interpretation, and validation.

---


### 72. [Glial-MoE: Learnable expert maintenance for continual mixture-of-experts](https://arxiv.org/abs/2612.16137)

**<font color=#1a73e8>作者：</font>** Haosen Wu, Chenghao Huang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When a domain returns, can a controller preserve useful experts by changing how they are updated? We train controllers by trying alternative actions at copies of the same optimizer checkpoint on identical future examples. In a four-expert digit classifier, matching states to outcomes mainly helped a protection-and-reset controller avoid actions worse than ordinary updates. With Split and Merge available, changing who made later decisions reversed the average ranking of two first actions. A three-action controller beat tuned SGD by 0.89 percentage points at equal update count, then fell behind by 0.70 points when ordinary updates received comparable CPU time. In a pretrained sparse language model, we tried all nine ways to apply ordinary, half-sized or zero updates to the busiest final-block expert adapters during two intervening domains. Choosing the path that best retained the first domain on the scoring documents gained 0.000340 nats per token there, but worsened both incoming domains on average. Paths selected on separate documents showed no clear retention gain. When both incoming domains had to match or beat ordinary AdamW on the same stream, even hindsight selection prevented only 0.000008 nats per token of the old domain's measured loss increase on average. Measuring retention before a domain returns reveals both how much damage the available actions can prevent and what that protection costs new learning.

---


### 73. [Film2World: Reconstructing Worlds from Edited Films through Semantic and Geometric Reasoning](https://arxiv.org/abs/2612.16144)

**<font color=#1a73e8>作者：</font>** Yijiang Liu, Jie Fan, Takehiko Nagakura  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Film editing breaks continuous camera motion, visual overlap, and complete scene coverage, making conventional 3D reconstruction difficult. However, films do not skip information at random. Through shot selection, editing, and narrative, they deliberately organize limited observations, allowing viewers to understand space and events even without the full image. Reconstructing this space requires semantic interpretation alongside geometric inference.
We present Film2World, a framework in which semantic world modeling and geometric reconstruction guide each other to build a shared world of scene geometry, human motion, and cameras from films. A vision-language model (VLM) builds an initial programmable world through rendering and comparison, using per-shot camera trajectories and intrinsics from geometric reconstruction. Two complementary paths connect this world with image evidence. The object-based path uses shared object identities to select shots for incremental joint reconstruction and verify their alignment. The setting-based path binds structural directions in the images to the shared world, providing constraints on camera orientation. These geometric measurements restrict subsequent VLM refinement to unconstrained camera degrees of freedom, preserving measured intra-group camera relationships by construction. Aligned point clouds provide observed detail, while incremental video inpainting fills gaps and integrates the 3D points into the shared world. Evaluation against film observations and real filming locations demonstrates coherent recovery of geometry and spatial relationships.

---


### 74. [Adaptive Memory-Augmented Large Multimodal Model for Unified Video Segmentation and Understanding](https://arxiv.org/abs/2612.16148)

**<font color=#1a73e8>作者：</font>** Jingfeng Gou, Zhengyuan Cao, Chengrui Lu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models exhibit powerful open-ended reasoning for images and short videos. Yet for video segmentation and understanding, existing approaches mostly depend on instant observations or implicit temporal propagation within the backbone, failing to explicitly and efficiently leverage task-related historical visual cues. The limitation is aggravated under difficult conditions such as appearance shifts, occlusion, rapid motion and distracting objects. To mitigate this issue, we present an adaptive memory-augmented multimodal large model for video segmentation and understanding. We store previous observations in an object-centric memory bank and adopt a task-conditioned sparse retrieval scheme, which selectively fetches the most pertinent object-level historical features guided by current instructions and segmentation goals, eliminating costly dense attention over full history. Further, an adaptive gated fusion module dynamically adjusts the weight of retrieved historical information to filter out irrelevant content and prevent noise buildup. For better performance without hurting base-model robustness, we generalize query-driven temporal evidence usage for diverse tasks: object-centric memory retrieval for segmentation and adaptive visual resource allocation for video understanding. This plug-and-play memory component can be seamlessly embedded into general multimodal video systems. Comprehensive evaluations yield steady improvements over competitive baselines on various video segmentation and understanding benchmarks, with prominent boosts for hard cases suffering from occlusion, appearance variation and severe distractors. Our code is available at this https URL.

---


### 75. [A novel Toulmin knowledge graph framework for addressing ill-posed problems in geology: controlled experimental evaluation](https://arxiv.org/abs/2612.16149)

**<font color=#1a73e8>作者：</font>** Yixin Wu, Haipeng Li, Jin Ning  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Sedimentological interpretations are argumentative: a paper asserts that a facies association records a particular process, supports the assertion with field, core or experimental evidence, and often disagrees with earlier work. Literature search returns passages, not arguments, and a general-purpose language model asked the same question answers fluently while silently inventing or misattributing the underlying evidence, a failure mode familiar from hallucination studies (Ji et al., 2023). We build, from 47 sedimentology and stratigraphy documents, a knowledge base that stores both entity-level knowledge (15,961 entities, 24,765 relations) and an argument layer of 1,470 Toulmin-style claims with 2,144 evidence spans, of which 97.5% are matched verbatim to the source text, plus 1,805 cross-paper stance judgements (292 supporting, 44 contradictory). We then evaluate six retrieval conditions that differ only in what is placed in the context window: no context, text chunks, chunks plus graph, chunks plus graph plus claims, chunks plus claims, and an oracle that receives the evidence known to be relevant. Forty cross-paper questions in five categories are answered by a locally served 27B model and scored blind by an independent LLM judge whose re-rating correlation is r = 0.94. Closed-book answers contain at least one factual error in 75% of cases despite near-identical length and coverage. Adding a graph raises the score from 7.00 to 7.90 (of 15) and adding the claim layer to 8.75, halving the error rate to 35%. The oracle reaches 12.85, so the remaining gap is one of evidence recall rather than reasoning. We release the code, the prompts and the derived claim records, and we discuss what these results imply for evidence synthesis in sedimentology.

---


### 76. [Heads-Up Agentic Interactions: Opportunities and Challenges](https://arxiv.org/abs/2612.16150)

**<font color=#1a73e8>作者：</font>** Shengdong Zhao, Hai-Ning Liang, Haiming Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Large language models are moving from question-answering systems toward agents that plan, call tools, and execute tasks over extended periods. Building on recent work that decomposes human-AI collaboration into specification, process, and evaluation alignment, we describe three recurring human actions in delegated work: specifying a goal, monitoring progress, and evaluating output. We refer to this pattern as the Specify-Monitor-Evaluate (S-M-E) cycle. When users coordinate multiple concurrent agents, the cycle creates an intermittent rhythm of attention, with high involvement at the beginning and end of a task and lighter monitoring during autonomous execution. The interaction problem is therefore not only how to control an agent, but how to support repeated specification, monitoring, and evaluation without drawing users away from ongoing physical activity. We argue that optical see-through smart glasses are a promising platform for this problem because they combine persistent availability with situated presentation in the physical world. We identify three research challenges for heads-up agentic interaction: low-friction specification, glanceable but information-rich monitoring, and precise correction.

---


### 77. [Designing participatory AI for pregnancy information seeking across personal networks and social media](https://arxiv.org/abs/2612.16152)

**<font color=#1a73e8>作者：</font>** Nastaran Jadidi, Megan Genetti, Vineet Pandey  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Pregnancy involves ongoing, stage-specific information needs that existing models of health information seeking do not fully represent, and the information ecosystem pregnant people navigate continues to evolve as new sources such as generative AI emerge. To understand how pregnant people in the United States navigate this landscape, we interviewed 14 participants who were pregnant or had been pregnant within the previous six months. Participants valued offloading the cognitive effort of information seeking, receiving personalized information, and being directed to sources they could verify themselves. They drew on partners, family, and peers with relevant professional or lived expertise, used AI for immediate and tailored responses, and turned to TikTok as an accessible starting point for discovering experiences and topics. Building on these findings, we present two design scenarios: an AI-mediated system that coordinates a pregnant person's trusted social network and synthesizes contributions with attribution and explicit conflict, and a participatory evidence synthesis approach that situates social media health claims within a broader evidence landscape and escalates contested questions to institutional experts.

---


### 78. [AutoMind-DCAD: Precise Geometric Question Answering on Engineering Drawings with DXF-Native Geometric Understanding](https://arxiv.org/abs/2612.16158)

**<font color=#1a73e8>作者：</font>** Shuiqing Liu, Ying Jiang, Yang Yang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models struggle to recover precise geometry from rasterized engineering drawings. We introduce AutoMind-DCAD, which combines rendered drawings with their native Drawing Exchange Format (DXF) representations for geometric question answering. DXF entities are serialized into compact geo tokens using base-1000 numeric encoding. These tokens enter the backbone's input sequence, while a bidirectional GeoEncoder supplies geometric memory through zero-initialized gated cross-attention. An eight-stage curriculum progressively develops numerical decoding, entity retrieval, and cross-modal grounding. We also construct the DeepGeoCAD benchmark from 904 real drawings, with color-anchored geometric questions and programmatically computed answers. On its 290-question held-out geometric test set, AutoMind-DCAD achieves 82.1% accuracy, compared with 79.0% for a raw-DXF text baseline fine-tuned on the same backbone and data, and 67.2% for zero-shot Qwen3.8-Max.

---


### 79. [Can we intervene in a Deep Learning Weather Prediction Model? --- Opportunities and Perspectives](https://arxiv.org/abs/2612.16160)

**<font color=#1a73e8>作者：</font>** Philine L. Bommer, Marlene Kretschmer, Anna Hedström 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep learning weather prediction (DLWP) models achieve competitive global skill compared to numerical weather prediction, yet their opacity limits verification of underlying physical dynamics. Explainable AI techniques, such as Integrated Gradients, approximate input-output sensitivities or partial gradients without revealing internal concepts or enabling internal model adaptation. In contrast, mechanistic interpretability research on large language models uses linear probes to read out internal concepts and mechanistic interventions to steer predictions directly. In DLWP, such methods could validate whether the model learned physical dynamics and enable targeted forecast corrections without retraining or post-processing, but their application remains largely unexplored. Here, we apply linear probing to the DLWP model Aurora, followed by four mechanistic interventions: vanilla steering, multi-layer steering, and MERA steering, alongside probe-initialized low-rank adaptation (Probe-LoRA). We study two cases: (A) assessing the dynamical response to interventions in the El~Niño-Southern Oscillation (ENSO) activations, and (B) correcting forecast biases in tropical cyclone (TC) maximum sustained winds. For ENSO, vanilla additive steering both intensifies and reverses predicted El~Niño and La~Niña phases across all studied events, eliciting canonical teleconnection patterns that validate Aurora's learned dynamics. For TC maximum sustained winds, Probe-LoRA reduces mean wind speed error by $24\%$ pooled and up to $35\%$ in individual basins. Statistical post-processing yields lower scalar wind errors, but unlike mechanistic interventions, it does not maintain physical consistency across forecast variables. To support broader use and further research, we release all methods in the open-source Mechanistic Interpretability and Steering Toolkit for Intelligent Climate (MISTIC).

---


### 80. [Seeing but Not Speaking: Most Token-Mass Interference in Budget-Bounded Video Question Answering Is a Decoding Artifact](https://arxiv.org/abs/2612.16174)

**<font color=#1a73e8>作者：</font>** Aman Verma, Anupam Rawat  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Budget-bounded video QA methods are often compared at a matched frame count, but the per-frame pixel budget can change visual-token consumption by 4.2x for one answerer; token counts at matched resolution also vary by nearly an order of magnitude across tokenizer families. We measure this confound and find that, at a matched token budget, the split between frame count and resolution, rather than the selector, drives accuracy. Across six Qwen checkpoints (2-8B), three other model families, and seven benchmarks, we map where visual-token mass helps and hurts. A controlled decomposition suggests that reducing tokens in non-evidence frames can improve accuracy by up to 0.28, while increasing evidence-frame resolution contributes almost nothing. This asymmetry is largely an artifact of answer readout, not visual interference: reading the answer at the model's actual emission position rather than using free generation removes 83% of the effect (bootstrap 95% CI [0.689, 1.000], n=1,055). On gold spans, the token-mass impact falls from +0.132 (p=6.2e-11) to +0.022 (p=0.054, paired). The residual is bounded above, not absent. Under high token mass, one susceptible checkpoint produces a near-constant generated answer (92% one letter, chance accuracy), while its discriminative knowledge remains recoverable at zero cost. A label-free diagnostic distinguishes it from five unaffected sibling checkpoints (0.970 vs. 0.222-0.284). A LoRA update to 0.12% of weights also repairs it, but two thirds of the gain concerns generation rather than capability. We contribute a control and detector, tested on one checkpoint with five negative-control siblings. Since generative readout is the field's default, other reported long-context visual degradations may share this confound; we have not tested published results and offer this as a hypothesis that the released protocol makes inexpensive to test.

---


### 81. [Retaining Truth while Correcting Errors: Pareto-Frontier Communication Topologies for LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2612.16188)

**<font color=#1a73e8>作者：</font>** Qingquan Zhang, Biao Liu, Zheng Tan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Large language model-based multi-agent systems (LLM-MAS) improve reasoning through structured exchanges of answers, critiques, and revisions, with communication topologies determining how information flows among agents. Final-answer accuracy remains the ultimate task objective, but it is a coarse signal for topology discovery: topologies with similar accuracy can differ in their tendencies to preserve correct upstream group decisions and recover from erroneous ones during inter-agent communication, revealing complementary strengths that accuracy alone obscures. To quantify these behaviors along LLM-MAS communication trajectories, we introduce two fine-grained process metrics: Truth Retention (TR) and Error Correction (EC). Bi-objective optimization over TR and EC yields an empirical Pareto-frontier set of communication directed acyclic graphs (DAGs) with distinct retention--correction profiles. We theoretically show that selecting from a complementary DAG set can yield higher final accuracy than any individual topology. We then introduce four paradigms for using these complementary topologies under increasing observation and computation budgets. Experiments on 12 datasets demonstrate state-of-the-art performance, with our best strategy improving overall accuracy by up to 36.4% over general baselines. These findings demonstrate the utility of TR and EC as fine-grained process signals for identifying complementary communication topologies, whose diversity can improve final-answer accuracy.

---


### 82. [Splat2View: Learning Viewpoint Utility Fields for 3D Gaussian Splatting](https://arxiv.org/abs/2612.16209)

**<font color=#1a73e8>作者：</font>** Kyumin Kim, Dohae Lee, Hanul Baek 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We propose Splat2View, which models viewpoint utility in a reconstructed 3D Gaussian Splatting (3DGS) scene as a continuous Viewpoint Utility Field (VUF). VUF combines view-dependent rendering reliability and object representativeness, extending 3DGS into a viewability-aware representation. Given an optimized 3DGS and a target specification, Splat2View infers the VUF in a feed-forward manner without requiring the training images or camera poses used for reconstruction. TraceNet predicts training-time observation traces from optimized Gaussian attributes to estimate rendering reliability, while IconNet distills the viewpoint preference of a vision--language model into a directional Gaussian representation to estimate object representativeness. Once constructed, the VUF can be queried efficiently across viewpoints without repeated RGB rendering or image-based model evaluation. Across our evaluation benchmarks, Splat2View achieves a better balance between rendering quality and object representativeness than geometric and image-based methods for optimal view selection, while maintaining competitive visual quality with substantially lower memory cost than image-based methods for camera trajectory generation. Human evaluation further shows strong agreement between VUF-selected viewpoints and user preferences. These results demonstrate that the VUF effectively models viewpoint utility by integrating rendering reliability and object representativeness, and can serve as a reusable viewpoint representation for diverse camera optimization problems.

---


### 83. [IRSTD-Agent: From Visual Perception to Interactive Cognition of Infrared Small Targets](https://arxiv.org/abs/2612.16212)

**<font color=#1a73e8>作者：</font>** Yimin Fu, Songbo Wang, Baicheng Pan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Infrared small target detection (IRSTD) aims to accurately identify targets embedded in complex backgrounds from infrared images. However, existing IRSTD methods typically remain confined to perceiving target locations and morphology from visual inputs, with limited capability for semantic interpretation of the detected targets. Moreover, current perception paradigms generally follow a static output formulation, but fail to support adaptive analysis and reasoning in response to diverse task requirements. To overcome these problems, we propose IRSTD-Agent, a novel agentic IRSTD framework that extends conventional visual perception toward interactive cognition of infrared small targets. Specifically, IRSTD-Agent employs a joint perception module to provide reliable visual-linguistic observations that support reasoning and planning by a pretrained large language model (LLM) controller and subsequent action execution. First, we adopt a structured reference generation strategy to enrich existing IRSTD datasets with concise captions concerning target attributes and background context. Building upon this, we design a reciprocal multi-task learning scheme to facilitate coordinated training of the detection and captioning branches for joint perception of infrared small targets. Moreover, a deformable spatio-temporal attention mechanism is introduced to further enhance target-background discriminability through adaptive aggregation of target-discriminative information. At inference time, task-adaptive interpretation and analysis of the targets can be conducted through interactive user instructions, enabling deeper cognition beyond static perception. Extensive experiments demonstrate that the proposed agentic IRSTD framework achieves leading performance on both detection and captioning tasks, while effectively enabling interactive cognition of the detected targets under diverse task requirements.

---


### 84. [Early Hallucination Detection in Small Language Models via Confidence Trajectories](https://arxiv.org/abs/2612.16213)

**<font color=#1a73e8>作者：</font>** Mina Mikhael, Vadim Borisov  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Small Language Models (SLMs) under 7 billion parameters are attractive for low-latency and cost-sensitive applications. However, their tendency towards hallucinations presents itself as a downside. This makes hallucination detection for SLMs important, and because these models usually operate in low-latency settings, detectors must operate under the same constraints. We study whether the model's token-level confidence trajectory can provide a compact signal for detecting factual hallucinations, including before a response is complete. We also present Trajectory of Evolution of Confidence across Tokens (TrajECT), a method that uses a compact feature set, can score partial responses efficiently, and remains competitive with richer hallucination detection methods. TrajECT represents each response as the token-wise evolution of entropy, maximum probability, and entropy change, then scores the sequence with a small recurrent model to predict whether the response contains a factual hallucination. Across closed-book responses from six question-answering datasets, its leave-one-dataset-out area under the receiver operating characteristic curve (AUROC) is competitive with feature-rich white-box hallucination detectors. Across two hallucination failure modes, TrajECT is also a top performer in cross-failure-mode transfer among learned detectors. Because its recurrent encoder is unidirectional, TrajECT updates its score in constant time per generated token. These results identify confidence trajectories as a compact, cross-dataset signal for early factual hallucination detection in small language models.

---


### 85. [Enhancing Reinforcement Learning for Autonomous Driving with Outcome-Related Reward Shaping](https://arxiv.org/abs/2612.16215)

**<font color=#1a73e8>作者：</font>** Siyuan Chen, Lei Ma  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Designing effective reward functions for autonomous driving remains a major challenge since high-level human driving concepts are difficult to translate into precise numerical signals. While current approaches attempt to address this using expert-designed rewards or semantic signals from language models, these approximations often fail to align with the actual physical outcomes of the driving task. To address this, we propose a reward shaping method utilizing empirical environment outcomes as the evaluation target. Our approach introduces Outcome-Derived State Evaluation (ODSE), a state evaluator learned from reference trajectories by using trajectory-level terminal outcomes as supervised targets for visited states. By integrating these evaluations through the potential-difference formulation of Potential-Based Reward Shaping (PBRS), we derive a dense shaping signal that improves sample efficiency while deliberately adding an explicitly characterized outcome term to the learning objective. Evaluations on the VLM-RL benchmark show that our method outperforms state-of-the-art reward models, thereby demonstrating that outcome-related signals can successfully enhance training effectiveness and establish a more robust driving strategy across diverse scenarios.

---


### 86. [WordPin: Putting Words Back on the Page for VLM-Based Document OCR](https://arxiv.org/abs/2612.16237)

**<font color=#1a73e8>作者：</font>** Jaeyeon Kang, Kibeom Hong  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> VLM-based OCR systems transcribe documents into clean, layout-aware text, but the resulting transcript is unanchored, as word locations are discarded during generation. Many uses of a transcript, including verification, redaction, and evidence highlighting, require the position of every word on the page. We formulate the recovery of these positions as text-as-query grounding, in which each transcript word serves as a query that localizes its own box. The central difficulty of this formulation is repetition, as a document repeats many words and identical words share both their text and their glyphs, so their scores are nearly tied. We present WordPin, a single VLM-agnostic model that grounds a whole page in one forward pass and breaks these ties by exploiting each word's surrounding context at three widening scopes. Local context lets each query absorb its transcript neighbors, a page-adjacency walk (PAW) propagates placements between neighboring words along a learned reading-order map, and a training-free adjacency-guided assignment (AGA) settles each remaining duplicate by preferring one-to-one assignments in which consecutive words land on adjacent boxes. Across five document domains, WordPin attains 98.2% word accuracy, remains within half a point of that on repeated words, and grounds a page 320x faster than prompting the VLM directly.

---


### 87. [State-Grouped Task Memory and Repeated Reads in LLM Agents for Batch Verification](https://arxiv.org/abs/2612.16239)

**<font color=#1a73e8>作者：</font>** Zehua Zhang, Han Zhang, Shiyuan Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When a language-model agent clears recent tool history, it may reread candidate pages it already scanned. We compare checklists with entries in ID order and state counts to checklists with the same facts under state headings. In 96 Claude Haiku 5.5 continuations on 12 synthetic invoice and ticket batches, we scripted shared scan prefixes and cleared history after two or four pages. Grouping reduced mean exact rereads of cleared pages over the next 20 tool calls from 10.21 to 4.73 per run (paired difference -5.48, descriptive 95% interval [-6.85,-4.06]). Almost all of the difference came after the first call. By call 160, 43/48 grouped and 30/48 count-augmented runs had finished cleanly. Most additional completions came from invoice batches.

---


### 88. [BRepAssemblyLLM: Reasoning over BReps for Executable CAD Assembly](https://arxiv.org/abs/2612.16240)

**<font color=#1a73e8>作者：</font>** Haopeng Sun, Sheng Jin, Wentao Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> CAD assembly requires identifying which faces or edges mate and determining how to position one part relative to the other. We introduce BRepAssemblyLLM, to our knowledge the first geometry-conditioned large language model (LLM) framework to predict both the mating-entity indices and the rigid transform from two native boundary representations (BReps). Our Topology-Aware BRep Encoder aggregates features from incident faces and edges, allowing the LLM to distinguish similar mating candidates by their surrounding geometry. The LLM selects one entity from each part, and their local frames provide the reference for predicting the relative pose. Our three-stage training strategy combines BRep--text alignment, supervised mating-entity selection, and CAD-guided group relative policy optimization (GRPO) over complete assembly actions, rewarding surface contact and penalizing interpenetration for valid placements of correctly matched entities. On the Fusion360 Gallery benchmark, BRepAssemblyLLM achieves state-of-the-art performance in pairwise CAD assembly, with 89.61% top-1 connectivity accuracy and a mean pose Chamfer distance of 0.0321. The code will be released.

---


### 89. [KVCC: Compiling KV Cache Optimizations into Production Inference Engines](https://arxiv.org/abs/2612.16243)

**<font color=#1a73e8>作者：</font>** Yuyang Huang, Yuhan Liu, Rui Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> KV cache optimizations, i.e., methods that modify the shape, data type, or content of the KV cache of LLMs, show large throughput gains and latency reductions in their research prototypes, yet they rarely make their way into production serving engines (e.g., vLLM, SGLang). The reason is twofold. First, researchers face a steep learning curve to rewrite the methods with the engine internals. Second, each optimization injects additional logic into the serving engines; accepting careless designs for it causes maintenance overhead and slowdown.
To close this gap, our key insight is that, despite their diversity, KV cache optimizations can be composed from one small set of fundamental operations, each of which can be implemented once for each serving engine as a plugin, without changes to its source code. We build KVCC, the first complete system (DSL, compiler, and runtime) that compiles PyTorch-like code written for KV cache optimizations into programs that run in unmodified serving engines. KVCC separates the development complexity of KV cache optimizations from that of the serving engines: engines focus on extreme system performance on each model and hardware, while KV cache optimizations keep exploring optimization algorithms. We implement KVCC on vLLM and SGLang, and evaluate it with 14 methods on a wide range of workloads and model architectures. Compared with the methods' hand-written integrations in these engines, KVCC matches or exceeds their throughput with 22-631x fewer lines of code. KVCC also helps KV cache optimizations with no prior hand-written integration achieve up to 3.3x higher output throughput.

---


### 90. [Linguistic and Orientation Anchoring: Diagnosing VLM Failures in Fine-Grained Visual Matching](https://arxiv.org/abs/2612.16273)

**<font color=#1a73e8>作者：</font>** Shuyue Feng, Cedric Caremel, Shintaro Shiba 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) excel across many multimodal tasks but still struggle with fine-grained visual comparison. Prior work attributes this weakness to linguistic anchoring: models map visual tokens to interpretable linguistic representations and reason in the linguistic space, potentially overlooking details that are difficult to verbalize. We first analyze frontier proprietary VLMs on paired matching. We select these latest and most capable models to determine whether the problem persists at the current capability frontier. Even without useful semantic labels, they continue to verbalize local structures, and random rotations and scaling cause substantial accuracy drops, revealing a failure mode we call orientation anchoring. Because proprietary models do not expose their weights or intermediate states, however, they cannot support mechanistic interpretability analysis. We therefore turn to the open-source Qwen and Gemma models for controlled fine-tuning and internal analysis. Fine-tuning on only 1,000 synthetic rotated pairs largely mitigates orientation anchoring and generalizes to unseen complexity levels and shape families, indicating that it is a learned shortcut. Visual-representation probing and logit-lens analysis further reveal two distinct adaptations: fine-tuned Qwen preserves fine-grained information from the original visual representation while remaining linguistically interpretable, whereas Gemma achieves comparable performance without preserving the original visual correspondence and with weaker linguistic separability.

---


### 91. [Validation of Moremi Asabia Agent on the Ethio-CXR Dataset: A Radiologist-Reviewed Diagnostic Accuracy Study](https://arxiv.org/abs/2612.16282)

**<font color=#1a73e8>作者：</font>** Osman Tanko, Joshua Opare-Boateng, Kibrom Haftu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Chest radiographs guide everyday clinical decisions for heart and lung disease, but timely expert interpretation is difficult to access across most health systems worldwide. Multimodal vision-language models can now generate complete narrative reports, but systems developed predominantly on Western hospital data often misinterpret radiographs from regions with different disease patterns, varied imaging equipment, and high rates of healed tuberculosis. Moremi AI is an African-developed multimodal health AI platform; its Asabia module uses vision-language modeling with structured anatomical verification for radiograph interpretation. In this study, we conducted an independent clinical validation of Moremi Asabia using digital chest radiographs from the multicenter Ethio-CXR dataset (Ethiopia) curated by the Tiru-Rad diagnostics research team. Two senior radiologists evaluated generated narrative reports against ground-truth labels across 19 cardiopulmonary findings, with diagnostic accuracy quantified using 95% Wilson score confidence intervals. In the primary clinical radiologist validation, Moremi Asabia demonstrated strong diagnostic agreement with senior radiologists, achieving a pooled diagnostic concordance of 91.2% (92.0% for Reviewer 1, 90.3% for Reviewer 2). For the critical distinction between normal and abnormal radiographs, the model achieved a binary diagnostic accuracy of 96.0% (95% CI: [93.1%, 97.7%]), clinical sensitivity of 93.9% (95% CI: [88.0%, 97.0%]), specificity of 97.3% (95% CI: [93.8%, 98.8%]), and a positive predictive value of 95.6% (95% CI: [90.1%, 98.1%]). An exploratory analysis on enhanced Asabia Beta achieved a 96.7% detection rate across 300 scans.

---


### 92. [Efficient Three-Party Function Secret Sharing for Secure Transformer Inference](https://arxiv.org/abs/2612.16294)

**<font color=#1a73e8>作者：</font>** Yizhen Jiang, Lin Liu, Zhuotao Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Deploying Large Language Models (LLMs) in regulated domains requires secure inference protocols to prevent the leakage of sensitive prompts and proprietary weights. However, the cryptographic overhead remains prohibitive at the Transformer scale. While Function Secret Sharing (FSS) reduces online costs in two-party computation (2PC), scaling it to three-party computation (3PC) faces structural bottlenecks. Existing constructions duplicate tree states, lack native Distributed Comparison Functions (DCF) and require costly share conversions for 3PC pipelines. Bypassing these limitations (e.g., Mosformer) triggers severe preprocessing on large models. In this paper, we propose an optimized 3PC FSS scheme under the semi-honest(3+1) model that preserves the single-traversal tree structure. Our design natively supports both Distributed Point Functions(DPF) and DCF, and directly outputs additive shares for Replicated Secret Sharing. It yields a 3-round comparison protocol and efficient nonlinear operators for end-to-end Secure Transformer Inference (STI). Evaluations on STI workloads (BERT, GPT2, and Llama2-7B) demonstrate superior efficiency against both 2PC and 3PC baselines. Compared to the 2PC state-of-the-art, SIGMA, we achieve up to a 2.3x online speedup. Crucially, on the 7-billion parameter Llama2 model,our framework avoids multi-terabyte preprocessing explosions by completing the offline phase 85.2x faster and reducing offline communication by 193.9x. Within 3PC settings, our design resolves severe online-offline performance imbalances observed in prior architectures. Compared to PUMA, which lacks an offline phase, we accelerate online inference by up to 14.4x and reduce online communication by up to 115x. Conversely, against Mosformer, which relies heavily on preprocessing, we decrease offline runtime by 92.5x, while maintaining comparable online efficiency and inference accuracy.

---


### 93. [RoCA: Recover-or-Calibrate Ambiguity-Aware Decoding for Hallucination Mitigation in Large Vision-Language Models](https://arxiv.org/abs/2612.16296)

**<font color=#1a73e8>作者：</font>** Jingyu Zhong, Ronghua Shang, Weitong Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large vision-language models (LVLMs) often hallucinate visually unsupported objects when image evidence is ambiguous. Existing training-free decoding methods enhance visual evidence or suppress contextual priors, but give limited consideration to whether additional observation can resolve the ambiguity. Our controlled analyses show that objects with comparable initial ambiguity can exhibit markedly different recovery gains under local re-observation. This finding suggests that decoding interventions should account for both current ambiguity and the benefit of further observation. Motivated by these findings, we propose Recover-or-Calibrate Ambiguity-Aware Decoding (RoCA), a training-free framework that explicitly models recoverability to jointly control visual evidence recovery and contrastive calibration. RoCA first contrasts global and candidate local predictions against a shared region-masked counterfactual reference to assess the relative visual support. Building on this formulation, RoCA estimates recoverability from entropy reduction across candidate local views and checks the selected view for stability under a mild perturbation. Further, we derive the intervention strength via both the estimated recoverability and the current ambiguity: local visual features are injected at decoder layers where global and local predictions increasingly diverge, while contrastive correction is scaled by the estimated ambiguity left unresolved. Across three LVLMs, RoCA improves POPE accuracy averaged across three splits by 1.97-5.51 percentage points over vanilla decoding, reduces CHAIR_S scores by 3.6-10.4 points, and achieves the highest overall MME scores among the compared methods. The code will be made publicly available upon acceptance.

---


### 94. [Scale or Scrutiny? Evaluating a Conversational Fact-Checking Assistant with LLM Simulators and Professional Fact-Checkers](https://arxiv.org/abs/2612.16303)

**<font color=#1a73e8>作者：</font>** Ivan Vykopal, Michal Gregor, Marián Šimko  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Conversational AI assistants can support professional fact-checkers by retrieving source-attributed evidence across multi-turn dialogues, but high-stakes use requires evaluation that is both thorough and scalable, which neither costly human studies nor single-turn automated tests provide alone. We present the first evaluation of a conversational fact-checking assistant that pairs multilingual LLM simulation (1,000 conversations in ten languages) with a study involving six professional fact-checkers. Credibility filtering and re-ranking of web evidence nearly eliminate claims grounded in disinformation sources while preserving credible groundedness, making it a practical safety intervention. Simulated fact-checkers asked longer, less targeted questions than experts (38.9 vs.\ 15.7 words), and failure modes experts identified, such as contextual narrowness, conversation drift, and cross-turn inconsistency, did not emerge in simulation; as the settings also differ in claim source and database state, we treat this gap as indicative. Simulation suits scalable iteration, but expert review remains essential before deployment.

---


### 95. [Into the Continuum: Efficient Semi-Continuous Diffusion LLMs](https://arxiv.org/abs/2612.16310)

**<font color=#1a73e8>作者：</font>** Xinyang Zhou, Zigeng Chen, Qi Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Continuous diffusion language models refine partially resolved token representations across denoising steps, but learning this generation mechanism typically requires substantial training. We present Semi-Continuous Diffusion Language Model (SC-dLLM), the first low-data conversion of pretrained autoregressive (AR) LLMs to blockwise continuous-state generation. Joint endpoint reconstruction and interior denoising adapt the same predictor to MASK inputs, continuous states, and clean-token context. SC-dLLM starts each block from discrete masks, refines unresolved predictions through stochastic continuous states, and commits confident predictions to discrete tokens. This semi-continuous process lets unresolved positions retain and revise partial denoising states while completed tokens provide context for further generation. The 7B conversion uses approximately 1.1B additional training tokens, about $1/41$ of ELF's OpenWebText training budget. Across seven benchmarks spanning code generation, mathematics, instruction following, and knowledge-intensive QA, our 1.5B and 7B models achieve overall scores of 46.8 and 63.89, outperforming their AR initializers, AR fine-tuning controls, Fast-dLLM v2, and Fast-dLLM v2-FT. On HumanEval Plus and MBPP Plus, the 7B model outperforms Fast-dLLM v2 by 1.83 and 8.47 points while achieving 1.27$\times$ and 1.14$\times$ throughput, respectively. Code: this https URL & Model: this https URL

---


### 96. [JoyAI-Retail-VL: E-Commerce Native Multimodal Foundation Models](https://arxiv.org/abs/2612.16321)

**<font color=#1a73e8>作者：</font>** Sule Bai, Ximan Liu, Shi-Yu Tian 等 24 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models are core infrastructure for online retail, powering visual search, shopping assistance, content moderation, and quality inspection. Real-world e-commerce requires both strong general capabilities for noisy open-world scenes and deep domain expertise for shoppers, merchants, and platforms, yet strict latency and cost constraints make hundred-billion-parameter models impractical at scale. We introduce JoyAI-Retail-VL, a retail multimodal model family balancing domain mastery, general capability, and efficiency: a flagship 27B Dense, an efficient 35B-A3B MoE, and a compact 4B Dense model for low-latency, high-concurrency serving. We build JoyAI-Retail-VL across data, training, and infrastructure. For data, we cover heterogeneous scenarios via a three-level capability-to-task hierarchy, curated and validated proprietary e-commerce data, and realistic noise augmentation. For training, to tackle imbalanced task difficulty and cross-business consolidation conflicts, we design a progressive recipe of domain-adaptive mid-training, iterative supervised fine-tuning, reinforcement learning, and multi-business on-policy distillation to incorporate new capabilities while preserving existing ones. For infrastructure, we boost multimodal training throughput via asynchronous workload decoupling and dynamic sequence packing while adapting to domestic AI accelerators. On our in-house e-commerce benchmark, JoyAI-Retail-VLBench (11 categories, 59 test sets, 13,109 questions), JoyAI-Retail-VL-27B ranks first overall in both thinking and non-thinking modes. All three sizes outperform size-matched open-weight baselines on general benchmarks and downstream e-commerce fine-tuning tasks. JoyAI-Retail-VL is deployed across tens of business units and hundreds of teams, handling billions of requests on its shared serving platform.

---


### 97. [Beyond Isolated Speedups: Agentic Co-Optimization for VLM Inference](https://arxiv.org/abs/2612.16326)

**<font color=#1a73e8>作者：</font>** Xinqing Li, Xu Zhang, Xindong Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language model (VLM) inference can be accelerated through visual-token reduction, structured pruning, quantization, and runtime optimization. However, optimizations effective in isolation may violate quality constraints or fail to deliver end-to-end (E2E) speedups when combined. Architectural heterogeneity, dependencies, and costly evaluation complicate joint optimization. We introduce Agent4FastVLM, a skill-centric agentic framework for quality-constrained VLM compression and deployment. The agent inspects model interfaces, adapts and repairs optimization skills, and accumulates validated adaptations and execution evidence across architectures. Evidence-Guided Stagewise Search (ESS) screens candidates using quality, compatibility, and hardware evidence, reducing search costs through task-level early rejection and verified artifact reuse. When independently qualified optimizations violate quality constraints after composition, Composition-Aware Paired Recovery (CPR) jointly restores FFN capacity and visual tokens using composition-level quality feedback. Closed-Loop Deployment Refinement (CDR) then refines runtime and key-value (KV) cache settings through hardware measurements and full-suite quality validation. Ablations demonstrate improved search efficiency and quality recovery, while standalone and naive-composition comparisons expose the limits of isolated speedups. Across seven VLM families and three GPU architectures, Agent4FastVLM achieves up to $7.82\times$ E2E speedup while satisfying a 95% mean quality-retention constraint across five benchmarks. The code will be released.

---


### 98. [Changing Only the Final Selection Rule in Prompt Search: A Descriptive Study and a Preregistered Replication](https://arxiv.org/abs/2612.16329)

**<font color=#1a73e8>作者：</font>** Bowen Xu, Jiaying Li, Boyu Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Automatic prompt optimisers end by returning one candidate from a pool of scored candidates. On an imbalanced classification task this last step decides how the minority class is treated. We compared two rules for selecting the final prompt from each completed search, validation accuracy and balanced validation accuracy, applied to the same pool, and compared the two picks of each search on the same test rows. Both studies use GEPA with one proposer and two related 1.7B models, Qwen3-1.7B-Longevity and its base model Qwen3-1.7B. Study L (24 searches per model, one imbalanced LongevityBench task) is descriptive, because two binding deviations changed the executed software after its freeze. In it the two rules returned different text in 43 of 48 searches, and 43 of 48 searches met the registered good-change endpoint (higher minority recall, balanced accuracy not lower by more than 0.05). Study R is a preregistered confirmatory replication on a binary question about medical abstracts; in its recorded workflow the public test split was first fetched after the searches and both picks had been registered. Its pooled tests did not reach the registered threshold: 33 of 56 control searches met the good-change endpoint and 33 of 56 lowered majority recall, against 36 needed for each, so neither hypothesis was rejected. Under the registered rule both misses are inconclusive, and the registered substantive-replication field is NO. The tuned model met both registered per-model criteria: its two picks differed in 27 of 28 searches, with a mean change in minority recall of 0.162 (95% interval 0.138 to 0.185). In the base model the two rules chose the same candidate in 22 of 28 searches. Descriptively, in every search of study L and every control search of study R whose picks differed, minority recall rose and majority recall fell. Neither study shows that the balanced pick discriminates better.

---


### 99. [TrussOrbit: Edge-Orbit Sequence Modeling for Truss Metamaterial Inverse Design](https://arxiv.org/abs/2612.16335)

**<font color=#1a73e8>作者：</font>** Jingyu Wu, Qibiao Li, Tengyu Luo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Inverse design of periodic truss metamaterials maps a target mechanical response to diverse, physically valid unit-cell topologies. Existing sequence representations repeat symmetry-equivalent elements, whereas paired supervision overlooks multiple valid structures matching the same stiffness target. We present TrussOrbit, a structural language model conditioned on nine effective-stiffness components for periodic truss metamaterial inverse design. Its Edge Orbit Truss Representation (EOTR) encodes node geometry and strut connectivity through Pmmm symmetry orbits, shortening autoregressive sequences and lowering invalid generation. A unified data pipeline consolidates four public sources into 1.49 million canonical structures relabeled under a common finite-element protocol. Setwise Marginal Credit Optimization (SMCO) assigns sequence-level marginal credit across fixed-size candidate groups using stiffness-matching and binary validity feedback. On the unified benchmark, TrussOrbit covers 100% of the canonical dataset, accelerates single-pass generation by more than sixfold over the fastest external baseline, and achieves leading stiffness-matching accuracy and structural validity among compared models under the same inference-time budget. Ablations confirm that EOTR and SMCO jointly improve structural validity and stiffness-matching accuracy over supervised fine-tuning. The code will be made publicly available upon acceptance.

---


### 100. [From Change Captions to Semantic Tags: Multi-Task Change Understanding in Remote Sensing](https://arxiv.org/abs/2612.16338)

**<font color=#1a73e8>作者：</font>** Asim Kaymak, Enes Ozelbas, Ali Can Karaca  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Remote sensing change captions describe temporal differences in natural language, but variations in terminology make their semantic content difficult to compare across datasets. We develop a language-model-assisted caption-to-tag procedure that extracts evidence from reference captions and applies two taxonomy mappings to produce multi-label targets for objects, attributes, and events, with masks for unavailable attributes. The resulting LEVIR-C2T, SECOND-C2T, and WHU-C2T datasets are combined into a unified dataset (LSW-C2T) while preserving their original data splits. Across 15 pretrained visual backbones, we compare independent classifiers with a shared multi-task model that predicts tags directly from image pairs without captions at inference. Task sharing yielded average Macro-F1 gains of 0.56--0.83 percentage points on the individual datasets but no average gain on LSW-C2T. Cross-dataset transfer incurred substantial losses, and unified training improved 9 of 18 task--dataset comparisons. The findings are subject to limitations arising from automatically derived targets, test-based model selection, and single-seed evaluation. The derived datasets provide a common basis for evaluating semantic change tagging, and the unified dataset extends label coverage across the included sources. The dataset and source code will be made publicly available upon journal publication at this https URL.

---


> [!TIP]
> 当前位于：**51-100**（第 2/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-242](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
