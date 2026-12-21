# 🧠 大模型相关研究 | 2026年12月22日

> 本类共 **249** 篇论文：已确认 **237** 篇，待复核 **12** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**51-100**（第 2/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-249](./part-05.md)

---

### 51. [Quality Signal Is Already There: Training-Free Cross-Domain IQA by Amplifying latent Quality Direction in Frozen CLIP](https://arxiv.org/abs/2612.29880)

**<font color=#1a73e8>作者：</font>** Yu Li, Yukang Ding, Zhengran Shen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cross-domain image quality assessment (CD-IQA) normally requires target-domain images, distribution alignment, and retraining whenever the deployment domain changes. Frozen contrastive vision-language models such as CLIP offer a training-free alternative, yet their semantic-dominant representations are relatively insensitive to perceptual quality. Probing frozen CLIP across heterogeneous IQA datasets, we find that independently estimated quality directions align non-randomly and concentrate in a few shared components, while the quality signal occupies only a small fraction of overall feature energy. Perceptual quality is thus latent rather than absent: transferable quality structure is already encoded in CLIP but underweighted in its default similarity space. This partial cross-domain commonality suggests that a direction instantiated from an accessible synthetic source can act as a transferable prior that strengthens quality-related components in unseen domains without reproducing each target distribution. We therefore propose a simple quality-directional feature amplification framework. A source-instantiated quality direction is built by contrasting high- and low-quality feature centroids, using subjective ratings when available or, notably, without MOS by ranking synthetic distortions according to their affinity to pristine references. At inference, we amplify both the image and text features with this source-derived prior before standard cosine-similarity readout. The method needs no target-domain data, parameter optimization, or extra modules. Though training-free, it is competitive with trained cross-domain and VLM-based IQA methods and consistently improves the frozen CLIP baseline across synthetic, held-out algorithmic, authentic, and AIGC benchmarks.

---


### 52. [Look Where You Reason: Reasoning-Guided Spatial Grounding for Distilling Reasoning Segmentation Models](https://arxiv.org/abs/2612.29883)

**<font color=#1a73e8>作者：</font>** Wanjun Du, Zifeng Yuan, Tingting Chen 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reasoning segmentation requires multimodal large language models (MLLMs) to identify and segment target regions through visual reasoning. However, existing methods face two key challenges: (1) inaccurate reasoning and (2) a mismatch between reasoning and spatial grounding, where correct reasoning does not always lead to correct localization. To address these challenges, we propose Look Where You Reason, a framework consisting of Dual-View On-Policy Distillation (DV-OPD) and Reasoning-Guided Spatial Grounding (RSG). First, DV-OPD calibrates what the student reasons. Its teacher combines target-crop evidence with the full image and provides token-level supervision for reasoning and answers along student-generated trajectories. This strengthens the student's ability to reason about targets from the full image alone. Second, RSG directs where the student looks. By supervising reasoning-guided spatial routing, RSG explicitly links reasoning representations to specific image regions. The resulting grounding memory guides box prediction and allows localization learning to indirectly supervise reasoning representations. Both components are used only during training, introducing no additional inference cost. Experiments show that our 3B model outperforms all methods using the same backbone. Our 4B model achieves 70.7\% gIoU and 65.9\% cIoU on the ReasonSeg test set, outperforming even 7B-13B models. These improvements generalize across model families and scales.

---


### 53. [Fair-LoRA: A Unified LoRA Framework for Fairness-Aware Medical Vision-Language Model Fine-Tuning](https://arxiv.org/abs/2612.29898)

**<font color=#1a73e8>作者：</font>** Zijian Gu, Yuxi Liu, Zhenhao Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) show strong promise for medical diagnosis, yet fine-tuning on demographically imbalanced clinical datasets can amplify performance disparities across patient subgroups. Moreover, many existing fairness interventions rely on full-model fine-tuning, which is often impractical for billion-parameter foundation models. We propose Fair-LoRA, a unified framework that incorporates multiple fairness objectives through Low-Rank Adaptation (LoRA), including group-aware reweighting (GroupDRO-LoRA), fairness regularization (FR-LoRA), and a hybrid strategy that combines both (HF-LoRA). Building on our preliminary work, we use soft accuracy, a differentiable approximation of subgroup accuracy, to enable gradient-based optimization of fairness regularizers based on subgroup accuracy gaps. Experiments on glaucoma detection across ethnicity groups and cardiomegaly detection across race groups show that Fair-LoRA reduces subgroup accuracy gaps while updating less than 0.5% of model parameters. These results suggest that parameter efficiency and fairness are compatible, supporting the practical deployment of fair medical AI systems in resource-constrained clinical settings.

---


### 54. [Fast Reward Evaluation in Reinforcement Learning via Simulation Optimization](https://arxiv.org/abs/2612.29901)

**<font color=#1a73e8>作者：</font>** Haosheng Chen, Junkai Zhao, Yun Hua 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) plays an increasingly critical role in modern artificial intelligence, including decision-making tasks and large language model (LLM) training. In RL, the reward function determines what behavior the policy is optimized to learn. In practice, different candidate rewards can lead to substantially different policy performance, making \emph{reward evaluation} crucial for selecting rewards that effectively guide policy optimization. However, evaluating candidate rewards often requires training a separate policy for each candidate, resulting in substantial computational cost and making reward evaluation a major bottleneck. To address this challenge, we reframe reward evaluation as a \emph{simulation optimization} problem in operations research, which studies efficient selection under limited budgets. Under this formulation, reward evaluation is cast as a sequential budget allocation problem. We then propose \emph{Fast Reward Evaluation} by adapting Optimal Computing Budget Allocation (OCBA), a representative simulation optimization method, to guide the allocation of training budget across candidate reward functions. Empirical results on sparse-reward RL, automatic reward generation, and LLM reasoning tasks demonstrate that evaluation efficiency is significantly improved, and that high-quality reward functions are more reliably identified under the same computational budget.

---


### 55. [AuthDiff: Measuring and Constraining Authorization Drift in LLM Agents](https://arxiv.org/abs/2612.29904)

**<font color=#1a73e8>作者：</font>** Zhiyuan Li, Jingzheng Wu, Guanyao Huang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> LLM agents update their authorization policies during execution to accommodate task requirements revealed by tool results. Existing agent-security evaluations focus on attack success rate and task completion, leaving changes to the policies themselves unmeasured. We identify and define authorization drift: successive policy updates permit requests that were initially denied, without a supporting trusted grant. Drift can make the monitor permit later messages, file changes or transfers beyond the initial authorization boundary, even when tasks succeed and injections fail. We introduce AuthDiff to measure and constrain drift. AuthDiff compares decisions on the same requests before and after each update, checks expansions against the initial policy and trusted grants, and uses an online guard to reject flagged updates. We observe drift in two dynamic authorization systems, Progent and DRIFT. All eleven evaluated agent models exhibit drift under Progent. On GPT-5.6-Luna, the guard reduces drift events per update by 86.9% while recording the same number of successful tasks. Our findings show that constraining authorization drift is essential to securing LLM agents throughout task execution.

---


### 56. [Does the LLM Earn Its Place? Benchmark Validity and a Deployable Cascade for LLM-Based CVE Triage](https://arxiv.org/abs/2612.29935)

**<font color=#1a73e8>作者：</font>** Kazi Samin Mubasshir, Stanislava Soro, Yi Fan  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Cyber-threat-intelligence teams triaging newly disclosed CVEs need to separate remote code execution (RCE), server-side request forgery (SSRF) and XML external entity (XXE) disclosures, the three classes most commonly chained into cloud credential theft. Large language models are increasingly proposed as the classifier for this step. But LLM evaluations skip two things a deployed pipeline actually needs. The first is a lexical baseline and the second is a signal that tells an operator when to escalate. Self-reported model confidence is uncalibrated and model-dependent, and prompt whitespace alone can move accuracy. To solve these problems we propose (i) a cascade that invokes the LLM only when the regex does not name the class in the description, reaching 0.963 accuracy on a 1,446-CVE pool while sending only 7.3% of entries to the model, which beats keyword-only and LLM-on-everything at a very low inference cost; (ii) an auditable codebook-based annotation method that replaces free-form classification with constrained rule application; and (iii) a head-to-head comparison of three selective-prediction signals, finding that label agreement across runs is the best-calibrated escalation signal.

---


### 57. [Rubric Optimization for LLM-Based Automated Grading with Data Synthesis](https://arxiv.org/abs/2612.29950)

**<font color=#1a73e8>作者：</font>** Hang Li, Kaiqi Yang, Yucheng Chu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have recently emerged as a promising approach for automatic grading (AG) due to their strong instruction-following and reasoning abilities. Recent work has explored automatic rubric optimization using labeled student responses to address rubric quality issues. However, its effectiveness is often limited by the scarcity of annotations. In this work, we propose a new optimization paradigm, RODS, which leverages the generative capabilities of LLMs to synthesize responses as supplementary data, enabling existing rubric optimization methods to perform robustly under limited-label settings. To mitigate noise in synthetic labels, we design a consistency-based optimization mechanism. We further introduce a generative adversarial-based quality control (GAQC) module to improve the fidelity of synthetic samples, reducing distribution shift and enhancing alignment with real student responses. In addition, we integrate both synthetic and scarce human-labeled data within an iterative optimization framework, ensuring that the optimization process remains grounded in improving grading performance on real responses. Experiments on multiple AG datasets demonstrate that RODS consistently improves rubric quality and grading accuracy, highlighting its effectiveness and practical potential for real-world LLM-based AG scenarios.

---


### 58. [Early Memories Don't Fade Easily: On the Difficulty of Unlearning Pretraining Knowledge](https://arxiv.org/abs/2612.29954)

**<font color=#1a73e8>作者：</font>** Ali Ebrahimpour Boroojeny, Yian Wang, Varun Chandrasekaran  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine unlearning aims to remove the influence of specific training data from a deployed model. Existing benchmarks introduce the forget set through a brief fine-tuning stage after pretraining, so they primarily evaluate the removal of recently acquired knowledge. In practice, however, deletion requests may concern data encountered during pretraining itself. Whether these two settings are equally difficult remains poorly understood. We study how the stage at which knowledge is acquired affects its subsequent removal. We hypothesize that data introduced earlier and maintained during training can become more strongly integrated with representations that are subsequently reused, whereas data introduced later may induce more localized changes. We theoretically analyze this training-history effect, first characterizing how forget-set influence accumulates along the optimization trajectory and then showing, in a two-layer linear model, that earlier introduction of the forget data leads to greater parameter displacement from the retain-only solution through shared feature directions. We further establish a monotonic ordering in function-space discrepancy and a stage-dependent lower bound on geometric unlearning cost. To test this hypothesis, we train language models from scratch while controlling when the forget set is introduced. Across different models, unlearning methods, and evaluation metrics, we find that knowledge maintained from earlier stages of pretraining is consistently more difficult to remove than the same knowledge introduced later. These results show that two models can fit the same forget data similarly yet differ substantially in how that knowledge is represented in their parameters and how readily it can subsequently be removed, depending on when the data entered training.

---


### 59. [Which Answers does Option Rotation fix? Reference-dependent Gains after Medical VLM Fine-tuning](https://arxiv.org/abs/2612.29955)

**<font color=#1a73e8>作者：</font>** Wang Jingxin  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Aggregating answers across option orders can raise a model's test score. Does it also preserve the specific answers acquired during fine-tuning? We trace two successive decisions on 2,000 five-choice MedXpertQA-MM items, first from Qwen2.5-VL-3B to its PMC-VQA adaptation and then from the adapted model's original response to an aggregate over five cyclic orders. The aggregate corrects 174 errors and introduces 128, a gain of 2.30 percentage points (95% interval 0.60 to 4.00). Yet it recovers only 70 of 242 fine-tuning regressions while losing 106 of 245 newly correct answers. On these 487 items, the aggregate loses 36 correct responses against the original order but gains 32.2 in expectation against a uniformly selected single order. When we reserve the original order for grouping alone, pooling the other four orders still beats their single-order mean by 4.21 points. The corresponding contrast is uncertain on a smaller four-choice medical set. Across all five-choice items, pooling adds 0.99 points over a random single order (95% interval -0.18 to 2.16). These results distinguish the cost of replacing an existing answer from the value of combining multiple orders. We recommend reporting both comparisons alongside item-level gains and losses.

---


### 60. [SafeDarwin: Anchored Evolution of Context-Conditioned Safety Memory for Vision-Language Models](https://arxiv.org/abs/2612.29966)

**<font color=#1a73e8>作者：</font>** Zhongan Wang, Zhenglin Zhou, Zhiliang Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Contextual safety requires vision-language models to refuse harmful requests without over-refusing their benign look-alikes. Self-reflective memory adapts this behavior by retrieving lessons from past inputs, but such guidance can break answers that are correct without memory. We term this failure maladaptive memory reuse. Paired comparisons associate these failures with cross-context retrieval and with lessons derived from failed responses. To address this, we propose SafeDarwin, a training-free framework that evolves a compact population of context-conditioned safety strategies, each explicitly defining when it applies, when it does not, and how to respond. We introduce a pairwise content judge as a label-free, decision-only fitness function whose win, tie or loss verdicts select both the final output and the surviving strategies. We further design anchored evolution, which decouples population membership from output availability. New variants are admitted only after earning net wins on subsequent inputs, while the ancestor strategy remains an elite that competes for the output even after leaving the population. Across three backbones on MM-SafetyBench++, SafeDarwin reduces the rate at which memory breaks correct memory-free answers from 8.1% to 3.4% relative to our EchoSafe runs and surpasses published defenses in average contextual correctness (94.5 vs. 87.9 for EchoSafe on Qwen2.5-VL-7B). It also leads under OCR attacks and on SIUO, and carries over to Qwen2.5-VL-32B (96.0 vs. 93.5 for our EchoSafe run). Anchored evolution improves on the ancestor-only variant in ten of twelve safety settings and never falls below it in the nine general-benchmark settings. Code: this https URL

---


### 61. [OS-Native Agents: Autonomous Task Management in the Dynamic Mobile World](https://arxiv.org/abs/2612.29976)

**<font color=#1a73e8>作者：</font>** Qiming Zhu, Shunian Chen, Wentao Ge 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Mobile agents can perform an increasingly broad range of tasks on behalf of users. Yet the mobile world continues to change after an agent has acted: application and system states evolve, new information arrives, and users revise their plans. In conventional mobile interaction, the operating system (OS) delivers relevant changes and governs access to device resources, while users decide which ongoing tasks require attention and how to respond across applications. Autonomous task management delegates this coordination to the agent, which requires OS support across interactions: timely access to relevant changes, efficient cross-application capabilities, and execution under user authorization. We therefore introduce OS-native agents, which are recognized by the operating system and integrated into its native state, capability, and trust mechanisms. An OS-native agent receives changes as they happen, routes each change to the task it concerns, and acts through native interfaces under the OS's permission checks until the task ends. We realize OS-native agents on Android and introduce DynamicWorld, a benchmark for managing multiple ongoing tasks on a shared Android phone while applications, system state, and user requests change over time. With GPT-5.4, our agent completes 78.4% of tasks over three runs, against 47.0% for the GUI agent MobileClaw, while using 51.1% fewer model calls.

---


### 62. [Evaluating Situated Affordances in Egocentric Video](https://arxiv.org/abs/2612.29982)

**<font color=#1a73e8>作者：</font>** Jia Li, Abdullah Khajamohideen, Ngoc Thien Dang Nguyen 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> An egocentric assistant must identify which part of an object serves a person's goal, decide when the intended action is possible, and recognize when it has succeeded. We introduce EgoAffordance, a benchmark that evaluates these aspects of situated affordance understanding in first-person images and videos. The static track asks models to select or locate the parts of an object needed for different goals. It includes 3,051 questions across 1,305 images. The situated track asks whether an action is possible now or whether it has already achieved its intended outcome. We ask the same question at multiple points in a first-person video, showing only the footage up to each point. Across 15 multimodal large language models, the best closed-weight model achieves 94.5% accuracy on functional-part selection, compared with 46.2% for the best open-weight model. On the situated track, the best model achieves 69.5% judgment accuracy across 1,003 moments. Among 301 pairs of adjacent moments where the correct judgment changes, the same model answers correctly at both moments in 43.5% of pairs. Models often repeat outdated judgments. Even when they judge an action correctly, they can select supporting evidence that applies to a different moment in the video. Project page: this https URL.

---


### 63. [ARDrive: Adaptive Retrieval-Augmented Generation for Autonomous Driving](https://arxiv.org/abs/2612.29987)

**<font color=#1a73e8>作者：</font>** Xiaohan Zhang, Qihao Peng, Lun Luo 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Retrieval-augmented generation (RAG) has recently been introduced to enhance the reasoning ability of vision-language models (VLMs) for autonomous driving (AD) by incorporating external driving knowledge. However, existing RAG-based AD systems typically perform retrieval indiscriminately, assuming that external knowledge is always beneficial. This assumption does not always hold. RAG can be redundant in simple scenarios and may even introduce misleading information when retrieval is imperfect, leading to extra latency and hallucinated reasoning. To address this limitation, we propose ARDrive, a RAG-aware driving framework that formulates retrieval usage as a learnable, context-dependent decision rather than a fixed inference procedure. ARDrive introduces a learnable [RAG] token as a dynamic retrieval gate and trains it through a two-stage RAG-aware pipeline. First, supervised fine-tuning (SFT) establishes initial retrieval awareness using performance-gain-driven pseudo labels generated by comparing RAG and No-RAG reasoning outcomes with an LLM-based semantic scorer. Second, RAG-aware reinforcement learning (RL) further refines the retrieval policy by directly optimizing the trade-off between reasoning accuracy and retrieval cost. Experiments on public AD benchmarks show that ARDrive reduces reasoning latency by 14% and RAG activation by 34%, while improving driving reasoning performance over conventional always-RAG baselines.

---


### 64. [VideoTBA: Building Time Budget Awareness into Long-Video Reasoning Agents](https://arxiv.org/abs/2612.30006)

**<font color=#1a73e8>作者：</font>** Kangsan Kim, Bhagyashree Puranik, Rohit Gupta 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Current long video agents ignore how long the user is willing to wait. Given a short time budget, they frequently fail to answer within the budget, and when forced to answer, they are much less accurate. To address this, we introduce time-budgeted long video question answering, a new problem in which a video agent must answer within a user-specified wall-clock budget, and study how to train agents to adapt their strategy to the given budget. We first build a time-budgeted harness that reports the remaining time at every turn and enforces a strict deadline, and train VideoTBA, an 8B multimodal LLM agent, in two stages. Supervised fine tuning distills a teacher, whose trajectories are timed by a simulated student clock, which predicts how long each turn would take the student, so that it learns its own pace. Next, we introduce Time-Budgeted GRPO which rewards answers given in time and grounded in the retrieved evidence. Evaluated under diverse time budgets from 15 to 120 seconds on four long-video reasoning benchmarks, VideoTBA sets a new Pareto front of accuracy over time budgets. VideoTBA is the most accurate method at every time budget on all four benchmarks, by up to 12.1 points, while answering in time on at least 97% of the questions. Ablation studies show that the simulated clock adds up to 5.8 points over pacing by the teacher's clock and that the grounding judge keeps GRPO from running out the clock. Moreover, with a long budget, our time-budgeted SFT model beats the same student trained without a budget on three of four benchmarks, by up to 3.6 points. Together, these results show that teaching a video agent to plan around its time budget lets it answer in time without giving up accuracy.

---


### 65. [Beyond Scene Geometry: Benchmarking and Enhancing Embodied Metric Reasoning](https://arxiv.org/abs/2612.30012)

**<font color=#1a73e8>作者：</font>** Zhijie Lin, Shimao Chen, Duanchu Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Understanding a 3D scene alone does not tell an embodied agent what it can safely do. Such judgments require interpreting geometric quantities relative to the agent's pose and, where relevant, its physical attributes. Existing evaluations cover quantitative scene geometry and qualitative relations from a given pose, leaving quantitative judgments grounded in the agent's configuration insufficiently examined. We introduce Embodied Situated Question Answering (ESQA), a benchmark of 170,251 questions in ScanNet scenes, with eleven tasks spanning situated perception, metric reasoning, and action-oriented geometric assessment. Each question specifies a numerical agent pose and, where needed, physical attributes, so that judgments depend on the agent's configuration as well as the scene. To support this reasoning, we address the separation between object-level visual features and the agent's pose, which is typically supplied as text for subsequent language-model reasoning. We propose SelfRel-a2o, which learns agent-object geometric representations through self-supervised consistency under joint scene-agent transformations and pose-conditioned reconstruction, then uses them for query-wise modulation of the corresponding visual features. On ESQA, our model improves pose-dependent measurement and action judgments, reaching relative-angle and relative-position threshold accuracies of 39.93% and 52.10%, 23.53 and 25.34 percentage points above the respective strongest competitors. SelfRel-a2o also consistently improves multiple object-level backbones on established situated question answering benchmarks and retains its benefits on robot-captured scenes without target-domain fine-tuning.

---


### 66. [DuetHarness: Bidirectional Policy-Harness Co-Optimization for LLM Agents](https://arxiv.org/abs/2612.30014)

**<font color=#1a73e8>作者：</font>** Wenxin Xu, Chen Jason Zhang, Xiao-Yong Wei 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The capability of a large language model (LLM) agent depends jointly on its policy and its harness, the executable runtime that mediates interaction with the environment. Existing work either optimizes one side or updates both, but learning still remains essentially one-sided. Co-optimization is difficult because the policy and harness control separate strategies, yet each update changes the problem faced by the other. In this paper, we cast their interaction as a common-payoff game in which each side is improved against the other's current configuration. The idealized fixed point of this coupling is a mutual best response, a Nash equilibrium of this game. We therefore introduce DuetHarness, which implements this coupling by alternating learned updates analogous to approximate best-response steps. With the policy frozen, the editor learns to revise the harness from rollout feedback; with the harness fixed, the policy adapts to it by training against both the current and historical harnesses. Across three agent benchmarks with Qwen3.5-9B, DuetHarness consistently outperforms the corresponding vanilla agent and strong baselines. Ablations show that these gains rely on the alternating co-optimization rather than simply optimizing both sides. Our code is available at this https URL.

---


### 67. [KNIT: Recovering the Passage That Top-k Truncation Cuts](https://arxiv.org/abs/2612.30020)

**<font color=#1a73e8>作者：</font>** Zongye Lyu, Yu Liu, Lizhen Qu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Retrieval-augmented generation (RAG) passes the top k passages of a retrieval pipeline to the LLM that answers. For a multi-hop question, the evidence is complete only when the top k holds every passage of the question's evidence chain. But top-k selection scores each passage on its own, by how well it matches the question. The passage that completes a chain is often linked to the others only through a bridge entity the question never names, so it ranks low and falls outside the top k. We introduce KNIT, a training-free layer that selects the top k as a set. KNIT keeps the pipeline's relevance scores and adds links between passages that share an entity, read from a graph built once per corpus. A graph stage selects 2k linked passages that together cover the question, and one LLM call keeps k of them. We apply one configuration, fixed on MuSiQue, to five published retrieval pipelines on five corpora. We measure chain completion: the share of questions whose top 5 holds the whole chain. KNIT raises it on all 25 pipeline-corpus pairs, significantly on 23. On the three Wikipedia corpora, the average gain is 10.6 to 13.7 points. KNIT improves even PropRAG, the strongest pipeline on Wikipedia, which already reads such a graph during retrieval. KNIT's gains carry over to question answering on Wikipedia: a 72B reader answers significantly more questions from KNIT's passages on 13 of the 15 Wikipedia pairs. On MuSiQue, our analysis shows that the graph stage's gain comes from the entity links rather than from diversity.

---


### 68. [I-CVA: Identity-Initialized Cross-View Adaptation for Compact Multimodal Models](https://arxiv.org/abs/2612.30038)

**<font color=#1a73e8>作者：</font>** Tejas Vyas, Christopher Indris, Leihan Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Compact multimodal language models struggle with spatial and cross-view reasoning, and parameter-efficient fine-tuning, the affordable remedy, can damage the pretrained model. On Gemma-4-E4B-it, LoRA trained on multi-image spatial data degrades all five benchmarks we evaluate, costing 10.67 points on MindCube and 9.26 on BLINK, and collapses on the trained capability itself, answering every BLINK Multi-view Reasoning question with one option; on Qwen2.5-VL-3B it loses 4.33 points on MindCube. We present I-CVA, which refines each view against the preceding one with recurrent gated cross-attention at the vision-language interface of a frozen backbone. Its residual scale is initialized to zero, so training starts from exactly the pretrained model, and single-image inputs bypass the module. Across five benchmarks and both backbones, I-CVA keeps aggregate accuracy within 0.7 points of the pretrained model, and stays this close on every benchmark evaluated over three training runs, with a small target-category gain in every run on Qwen2.5-VL-3B (+1.50 +/- 0.75 points, not statistically significant), so we present it as limiting negative transfer. A mixing-rule ablation finds that the identical module, admitted through a convex gate instead of the zero-initialized residual, reproduces the collapse, costing 37 points on appearance matching against at most 3 for the residual.

---


### 69. [DiffBench: How Well Do MLLMs Understand Visual Differences?](https://arxiv.org/abs/2612.30043)

**<font color=#1a73e8>作者：</font>** Yu Cheng, Wenshan Wu, Jin Jiang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual difference detection requires MLLMs to identify and describe discrepancies between images. It plays an important role in vision-to-code, where models compare reconstructed artifacts with visual references to guide refinement. This motivates systematic evaluation of MLLMs' ability to detect visual differences. However, existing benchmarks largely focus on synthetic artifacts or object-centric natural images, offering limited coverage of complex and challenging differences in real world. To address this gap, we introduce DiffBench, a high-quality benchmark featuring diverse and non-synthetic visual differences across real-world documents, including slides, magazines, and reports. We further develop an automated evaluation framework assessing predictions across four dimensions: Layout (page structure), Relation (element positioning and alignment), Content Integrity (content preservation), and Visual Properties (colors, typography, and shapes). Consistent improvements across successive GPT and Kimi generations demonstrate DiffBench's ability to track model progress. Our analysis reveals that while models readily identify obvious differences in missing elements, they struggle with less noticeable discrepancies such as visual properties, layout and etc. Further element-level localization guidance helps improve their detection. Notably, fine-grained differences remain particularly challenging compared to large-scale changes. These findings establish DiffBench as a testbed for advancing visual difference detection.

---


### 70. [How Well Can LLMs Translate Emergency Warnings? An Evaluation of Translation Quality Using Human Error Annotations](https://arxiv.org/abs/2612.30044)

**<font color=#1a73e8>作者：</font>** Kemal Kurniawan, Hassan Ali, Ali Almutairi 等 20 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLMs' capabilities for emergency warning translation and their evaluation remain understudied. We annotate translations of CrisiText dataset samples using MQM, identify common error categories, and meta-evaluate LLM-based metrics. We show that despite their high-quality translations, LLMs still struggle with emergency-critical information. We also show that while LLM-as-a-judge correlates best with humans, the correlation remains moderate for judging individual translations. Our work highlights opportunities to improve LLM-based machine translation of emergency warnings.

---


### 71. [A Steel Torrent in the Renaissance: Learning Empire Development in Balanced Civilization VI](https://arxiv.org/abs/2612.30046)

**<font color=#1a73e8>作者：</font>** Duowen Chen, Ruimin Li  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Competitive Civilization VI is played with community balance mods rather than the original rules. AI research on the series, however, has so far evaluated language-model agents under the original rules, without a trained policy or a human baseline. The mods balance the abilities of the civilizations and the starting positions of the players, which makes games comparable. Under one such rule set, we study a development milestone of the middle-to-late game. The player must field three tank armies and unlock the Totalitarianism civic in as few turns as possible. We build a simulator that follows the rules of the modded game and use it for training. A policy first imitates a hand-written rule teacher and is then improved by reinforcement learning. On 100 maps not used in training, it reaches the goal on turn 75.9, 9.3 turns earlier than the teacher. On a map created in the real game, four professional players who have competed in the Civilization World Cup reach the goal on turns 75 to 78. The policy reaches it on turns 75 to 76 when it plays the real game. On this goal, it thus approaches the level of professional players.

---


### 72. [Unlearning Mimicry Attack: On the Limits of Black-Box Unlearning Verification](https://arxiv.org/abs/2612.30059)

**<font color=#1a73e8>作者：</font>** Seonhye Park, Junehyung Kim, Sanghak Oh 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Machine unlearning promises to make a deployed model forget a user's records, but the procedure runs inside the provider's infrastructure, so the party requesting deletion can check only what the prediction API returns. The auditing methods proposed for unlearning read that behavior on the assumption that the provider ran the procedure it claims to have run, and we show what an audit is left with when it does not. We introduce the Unlearning Mimicry Attack (UMA), which lets a dishonest provider appear to unlearn without unlearning. UMA leaves every parameter of the deployed model intact and intercepts queries on deleted records at inference time, answering them with the model's own predictions on held-out data it never trained on. The provider keeps the model it has, keeps the data it was asked to delete, and answers an audit as a retrained model would, at no training cost and with retain and test accuracy within 0.1 points of the original. Casting verification as a distinguishing game, we prove that a provider serving an independently retrained model to audit traffic is exactly indistinguishable from a compliant one under any readout and any query budget, and UMA needs only to approximate that deployment. Across CIFAR-10, CIFAR-100, and TinyImageNet against seven unlearning baselines, the residual it leaves is comparable to the difference between two honestly retrained models, and no approximate unlearning method in our evaluation comes closer to a retrained model under the black-box tests. For auditors restricted to the prediction API, these tests therefore certify how a model answers rather than what it has forgotten. The attack transfers to language models, tracking the retrained baseline within 1.0 AUC-ROC points at unchanged perplexity.

---


### 73. [Learn in Space: On-Policy Distillation via Spatial Divergence for Vision-Centric Reasoning](https://arxiv.org/abs/2612.30065)

**<font color=#1a73e8>作者：</font>** Yangfu Li, Yuqian Li, Yiming Cheng 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Nearly identical image regions can be serialized into distinct coordinate token sequences. Typical on-policy distillation (OPD) formulations treat them as separate outcomes. When the teacher model spreads probability mass over visually equivalent serializations, a student grounding proposal can be heavily penalized even if it localizes the intended evidence. This mismatch limits OPD for vision-centric reasoning. In this paper, we introduce MixOPD, which uses spatial agreement to calibrate the token-level supervision. For each grounding proposal in a student rollout, MixOPD estimates a teacher-supported box distribution through Teacher-forced Constrained Search and reweights the distillation loss on the grounding tokens by the Spatial Divergence between the proposal and this distribution. Our analysis shows that this calibration attenuates local gradients on valid proposals while preserving supervision on localization errors. Plugged into both standard and entropy-aware OPD, MixOPD consistently improves grounding and visual reasoning across model families and scales. On TreeBench with Qwen3-VL-8B, it raises mIoU from 0.28 to 0.46 and accuracy from 50.0% to 53.3% over standard OPD. MixOPD also outperforms representative post-training baselines and recent alternatives, with favorable inference latency and stable training dynamics.

---


### 74. [One Advantage, Many Denoising Steps: Credit Assignment in Flow-VLA Reinforcement Learning](https://arxiv.org/abs/2612.30083)

**<font color=#1a73e8>作者：</font>** Lang Qin, Jingwen Li, Xiang Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Flow-based vision-language-action (VLA) policies generate each action chunk through several stochastic denoising steps, but reinforcement learning returns only one advantage per chunk. We study how to assign that advantage to the steps with Denoising-Aware Policy Credit (DAPC), in two variants. DAPC-Static applies a fixed schedule over the steps. DAPC-Learned derives credit from a critic on partially denoised actions, trained with a Bellman target along the denoising chain, an anchor and a monotone refinement term. We show that learned credit decomposes exactly into an analytic schedule plus two corrections, and that joint normalization lets even fixed weights change the sign of normalized credit. On $\pi_0$/LIBERO, Static outperforms single-step PPO with matched data arrival on Goal and Spatial, and leads it at all eight main checkpoints in each of two training runs. Learned stays at 98.2-99.0% over the last 100 updates on Object, where Static falls to 77.8%, and finishes best on LIBERO-Long (82.2% versus 74.6%). An Analytic ablation that keeps Learned's analytic schedule and drops its critic leads Learned on Goal and keeps most of its stability on Object (95.6% at update 400). Neither variant wins everywhere: a fixed schedule is already a strong baseline, and the benefit of learned corrections depends on the task and the budget.

---


### 75. [AffectLedger: Preserving Affective Evidence and Reconstructing Longitudinal Context for LLM Agents](https://arxiv.org/abs/2612.30089)

**<font color=#1a73e8>作者：</font>** Rui Zhang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> For memory-augmented LLM agents, retaining a longitudinal history does not guarantee that downstream reasoning receives the relevant evidence or its cross-time relationships. This gap is especially salient in affective histories, where interpreting local expressions often requires relating observations across interactions. We investigate longitudinal context construction through two complementary dimensions: historical evidence availability and cross-time representation. We introduce AffectLedger, a host-modular memory layer that separates persistent evidence preservation from access-time longitudinal context construction. At write time, it retains source-grounded local affective observations in an append-only Ledger. At memory access, it first assembles relevant observations into a bounded historical evidence sequence, then reconstructs compact, evidence-linked claims that make their supported cross-time relationships explicit. These claims supplement the existing memory Host's context without modifying its native memory procedures. Across five heterogeneous Hosts and two CloneMem history scales, AffectLedger improves accuracy in all ten comparisons (+3.10--13.98 percentage points). Controlled studies show that assembled evidence contributes utility before reconstruction, while relation-aware reconstruction produces shorter supplements with accuracy comparable to generic reconstruction. Compared with a persistent-account-plus-raw design, AffectLedger matches accuracy at 100k using 92.3% fewer added downstream tokens, with an accuracy--context trade-off at 500k. Additional benchmarks show task-dependent benefits in integrating and updating distributed histories. These findings highlight the complementary utility of constructing explicit longitudinal context from revisitable evidence.

---


### 76. [When Does Reranking Resolve Conflicts in Conversational Memory?](https://arxiv.org/abs/2612.30091)

**<font color=#1a73e8>作者：</font>** Jinhu Qi, Wentao Zhang, Bingguang Hao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Conversational memory systems frequently retrieve conflicting reports of past states, yet standard benchmark replays conflate delivering relevant evidence with selecting the report that matches a question's temporal direction. On LongMemEval-S (470 questions), MemReranker-4B raises accepted answers from 287 to 323 over hybrid fusion under a fixed reader and token budget; on 180 native MemConflict questions over full observed histories, it raises blind acceptance from 51 to 72. To isolate direction-sensitive selection, we construct four-way date-swap tests that exchange report dates while holding candidate pools, wording, and questions fixed across earlier/later directions. All nine page scorers pass 0/32 LongMemEval-S report-order histories, and even an oracle constant-offset correction recovers at most 2/32 for Qwen3-8B. On 100 MemConflict report pairs queried the next day, MemReranker-4B and BGE-Reranker-v2-M3 pass 0/100, unconditionally favoring the later report on 90 and 70 pairs; shifting the query 91 days later drops MemReranker's always-later count to 25 while passes stay at 0/100, and Qwen3-8B passes drop from 1-30 to 0-4 across equivalent wordings. Conversely, delivering both reports resolves many ranker errors: unlabeled lexical pairing lifts 14B four-way passes on LongMemEval-S from 2/32 to 10-11/32, and supplying the correct report label lifts Gemma 3 12B eight-way naming on MemConflict from 43/100 to 99/100. Evaluating conversational memory thus requires separating evidence delivery, direction-sensitive selection, and answer generation. (The first author of this paper is a student.)

---


### 77. [EviScale: Dynamic Visual Refocusing for Test-Time Scaling in Multimodal Reasoning](https://arxiv.org/abs/2612.30102)

**<font color=#1a73e8>作者：</font>** Xianming Hu, Yihong Huang, Jingyang Chen 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Scaling test-time computation by extending the textual reasoning process has substantially improved multimodal large reasoning models on complex visual reasoning tasks. However, as the reasoning trajectory grows, the influence of the initial visual tokens gradually diminishes, causing the model to drift away from the visual input and rely increasingly on linguistic priors. Recent training-free visual refocusing methods alleviate this problem by reinjecting visual tokens that are semantically relevant to the current reasoning context. Despite their effectiveness, existing methods typically use a fixed evidence budget at each refocusing step, overlooking how the relevant visual content and its required scale change with the reasoning state. Excess visual evidence increases token usage and may introduce distracting information. To this end, we propose EviScale, a training-free dynamic visual evidence scaling framework. EviScale extracts visual raters from the continuously evolving reasoning trace in real time, using them as dynamic signals that characterize the model's current visual demands. Guided by these raters, EviScale progressively selects relevant yet complementary visual evidence through a redundancy-aware coverage objective, and selects a state-dependent budget where marginal coverage gains begin to saturate. Experiments on three visual benchmarks demonstrate that EviScale consistently outperforms existing test-time scaling methods, reinjecting only 2.1 of visual tokens per reasoning step on average while improving accuracy by up to 8.6%.

---


### 78. [CiviTrace AI: Coarse-to-Fine Evidence Verification for Citizen Civic-Issue Reporting](https://arxiv.org/abs/2612.30111)

**<font color=#1a73e8>作者：</font>** Mariatherasa V, Reshmi G, Mohamed Nifras S S 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Smartphones can be used to report potholes, street damage, waste and faulty infrastructure. However, authorities must validate reports and filter false or unrelated complaints. CiviTrace AI is a web and Android based application using multi-step evidence verification. It detects faces and screens in reported images. A CLIP-based scene gate identifies report categories, and issue specific YOLOv8 models detect reported issues. Evidence scores assess prediction confidence. Reports requiring manual investigation are flagged using trust scores based on 7 visual and contextual pieces of evidence. SHA-256 and perceptual hashing check duplicates, while SIFT and RANSAC verify images that may show the same issue. CIVIA is an AI based civic chatbot using intent recognition and retrieval-augmented generation (RAG) to provide city information. Intent recognition was evaluated with 42 questions in a fresh test and 60 in a test set across 16 distinct intents. Correct responses were given for 67% and 68% of questions, respectively. CIVIA identified 7 out of 8 off topic questions in the fresh test and 10 of 10 in the test set. In 20 RAG queries, the most relevant passage was ranked first 87% of the time and in the top 3 in all cases, with a mean reciprocal rank of 0.93. No passage was retrieved for out of scope topics. Using public datasets, vision model mAP50 scores were 0.895 for manholes, 0.839 for flooding, 0.835 for water leaks and 0.830 for waste. The broken traffic lights model had a mAP50 of 0.566. Road damage scores varied from 0.248 to 0.627. For road cracks, precision was 0.862 and recall was 0.065. Finetuning the manhole model with 640 input resolution increased its mAP50 from 0.822 to 0.895. These results show an end-to-end system composed of computer vision, evidence verification, civic chatbot and retrieval models. More extensive testing in civic environments is required.

---


### 79. [Why Does Rewriting Pretraining Data Improve Generalization?](https://arxiv.org/abs/2612.30115)

**<font color=#1a73e8>作者：</font>** Jiyun Park, Jinwoo Kim, Kyungbin Min 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language models are increasingly pretrained on synthetic rewrites of human text, which can improve downstream generalization. This gain is puzzling, as rewriting models often benefit substantially larger learners even on capabilities they do not themselves possess. In this paper, we present an explanation of this phenomenon through a rewriting-pretraining gap. We formalize simple rewriting as a short program that transformer models can easily learn and generalize to unseen inputs. Applying these transformations to the data changes the prediction problems encountered during pretraining, increasing the computationally bounded information accessible to the learner and inducing new representations useful for downstream tasks. We formalize this mechanism using algorithmic information theory and validate its predictions in controlled experiments. Our explanation further predicts that rewriting need not preserve the factual content of data. Consistent with this prediction, we show that a fictional rewrite improves compositional generalization on a challenging two-hop knowledge task.

---


### 80. [Delegated-Authority Underuse in Large Language Models](https://arxiv.org/abs/2612.30125)

**<font color=#1a73e8>作者：</font>** Tiantian Liu, Jue Wang, Ningming Nie 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Suppose you ask a large language model (LLM) to revise a welcome email and give it the final say on the wording. The model gives you a draft and asks for your approval, handing the final decision back to you. We call this failure to exercise explicitly delegated final decision authority delegated-authority underuse (DAU). We introduce DelegatedAuthorityBench to study this behavior in five widely used LLMs. In our experiments, we found a baseline error rate of 74.0% across all three languages on multiple-choice cases where the models held final approval. This result shows that DAU was common in some settings. To address this behavior, we propose the Delegated Authority Response Controller (DARC). With a brief addition to the prompt, DARC lowered the error rate to 4.2% on the same cases.

---


### 81. [Depth Is a Privacy Surface: Auditing, Unlearning, and Controlling Privacy in Looped Language Models](https://arxiv.org/abs/2612.30129)

**<font color=#1a73e8>作者：</font>** Mingchen Li, Xufeng Yang. Zifan Peng  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Looped language models scale test-time compute by iterating a weight-tied core across recurrent steps, with optional early exit on easy tokens. Because every step decodes through the shared output head, early exit can serve intermediate steps directly to users, yet existing privacy tools inspect only the final step. We argue that recurrent depth itself is an exposed privacy surface and introduce a depth resolved framework pairing each step with a matched counterfactual: the pre-fine-tuning model for membership, exact retraining for unlearning, and full depth for refusal. Across five looped models (three families) and three privacy-sensitive domains, our framework uncovers three blind spots. First, our trajectory auditor LOOPTRACE detects fine-tuning membership beyond the strongest single step (up to +0.060 AUROC on ENRON), whereas non-looped controls show at most marginal gains. Second, final-step unlearning leaves shallow residual memorization that early exit partly resurfaces, and even all-step unlearning retains gaps to retraining at matched utility. Third, shallow depth collapses privacy refusal, and adaptive early exit loses up to 37 full-depth refusals across 273 risky prompts while average refusal shifts by only a few points. Our step-1 HALTING FLOOR routes flagged prompts to full depth, cutting these losses to at most 2 while preserving benign compute savings. Privacy in looped models must therefore be evaluated and controlled across all reachable steps. Code is publicly available at this URL.

---


### 82. [NuFormer 2.0: The next generation of finance foundation models](https://arxiv.org/abs/2612.30145)

**<font color=#1a73e8>作者：</font>** Aman Gupta, Shao Tang, Daniel Braithwaite 等 91 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We present NuFormer 2.0, a family of financial foundation models that learns from sequential user events to predict customers' future financial outcomes. A shared task-conditioned decoder supports 40 prediction targets across five categories (default, delinquency, spending, balances, and loss severity) for different products, populations, and prediction horizons. The largest configuration, NuFormer 2.1, reaches 2 billion parameters and a 32K-token context window, approximately 6x the parameter count and 16x the context length of our previously published NuFormer 1.0. We train NuFormer 2.0 using next-token prediction on financial histories and parallel token prediction for numerical outcomes. With 2.1, we scaled this training setup to an estimated 9 trillion token positions across pretraining and fine-tuning. Our new models combine Gated DeltaNet (GDN) linear attention with softmax attention. Compared with full-attention models, they train faster on long sequences and achieve better predictive performance. From NuFormer 1.0 in 2025 through 2.1, gains in Brazilian credit-card risk prediction sum to approximately 3.4 AUC percentage points, or 6.8x our typical annual gain reference. NuFormer 2.0 is now also improving risk prediction in markets such as Colombia and Mexico. Our 2.0 training stack more than triples model FLOPs utilization compared with the 1.0 stack, reaching nearly 40% on Blackwell GPUs and increasing our training throughput by 2.7x. Distilling the 2.0 teacher into NuFormer 2.0 Mini delivers 4.4x higher production sequence-inference throughput with 3.8x fewer sequence-model parameters and little change in predictive quality. NuFormer 2.0 brings language-model-scale training to finance. It unlocks foundation models for best-in-class financial prediction in any country where Nubank operates, from our established business in Brazil to our fast-growing operations in Colombia.

---


### 83. [Credit-Guided Scaffolding for Reinforcement Learning of LLM Reasoning](https://arxiv.org/abs/2612.30147)

**<font color=#1a73e8>作者：</font>** Guangming Lu, Huimin Han, Cong Feng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with verifiable rewards (RLVR) has become the dominant paradigm for eliciting sophisticated reasoning in large language models, but it often suffers from low sample efficiency when the initial policy struggles to explore high-reward trajectories: on the hardest problems -- those where the base policy rarely produces a correct rollout -- few positive trajectories are sampled, on-policy updates have little successful behavior to amplify, and the student effectively stops improving on the problems that most require improvement. We address this sample-efficiency bottleneck through scaffolding: during training we transiently expose the student to a portion of a stronger teacher's correct reasoning, and gradually withdraw that scaffolding so that the final stage of training is plain RL under the verifiable reward alone. The scaffolding restores a learning signal on problems where the verifiable reward by itself provides little, while the fading schedule ensures the converged policy is still trained against the verifiable objective. We call this framework Credit-Guided Scaffolding (CGS). On a constructed strict-difficulty subset of MATH, CGS reaches 15.37% test-hard accuracy -- +12.2 pp over outcome-only GRPO (3.17%), and +1.2 pp over SFT followed by outcome GRPO (14.21%).

---


### 84. [Harnessing Frontier Models for Closed-Loop Driving](https://arxiv.org/abs/2612.30158)

**<font color=#1a73e8>作者：</font>** Rodrigue de Schaetzen, Adam Sigal, Xingcheng Zhou 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Edge cases that induce driving policy failures in simulation can reveal what a policy needs to learn, but often do not provide the expert demonstrations needed to facilitate learning. Common approaches acquire these demonstrations either through reinforcement learning, which requires expensive per-scenario training, or human annotation, which is costly to scale. We instead propose to use the world knowledge and reasoning of frontier models to fill this gap: an agentic driving harness built on top of a multimodal foundation model which serves as a general-purpose solver for challenging scenarios that lack expert trajectories. Our framework, DriveTutor, equips a frontier model with generalized driving skills to reason about difficult situations and execute trajectories in closed-loop simulation. As frontier models are too costly to run onboard, we distill these trajectories and the agent's accompanying reasoning into a compact vision-language-action model that runs without the agent at inference. The DriveTutor harness enables Claude Opus 5.5 to improve from 15.8% to 65.3% completion rate on a held-out subset of HUGSIM, and from 27.9 to 69.0 in HD-Score, when compared against a naive baseline harness. Fine-tuning ReCogDrive on DriveTutor's expert trajectories and reasoning captions yields 51.2 HD-Score, versus 18.2 when fine-tuning on logged human driving. DriveTutor thus offers a scalable path from identifying rare failures to generating the demonstrations needed to learn from them. We will publicly release all code and models to support further research.

---


### 85. [BioVirtualCellBench: Can LLM agents predict how cells respond to genetic perturbation?](https://arxiv.org/abs/2612.30162)

**<font color=#1a73e8>作者：</font>** Junbo Wang, Jiaxin Hu, Wei Chu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Predicting how cells respond to genetic perturbations can guide experimental design and help prioritize interventions, a central goal of recent virtual-cell initiatives. Existing biological agent benchmarks either test wet-lab knowledge through text-based formats (multiple choice, gene lists, or free text) or grant full computational freedom on dry-lab workflows such as sequencing analysis, but none asks an agent with unrestricted code execution to predict quantitative wet-lab outcomes. We introduce BioVirtualCellBench, a benchmark of 100 single-gene and two-gene perturbation tasks drawn from 15 public single-cell datasets across 9 studies, spanning CRISPR interference, CRISPR activation, open reading frame overexpression, and Cas13 RNA knockdown. In each task, an agent works offline inside a Docker container with only unperturbed control cells and a target gene specification, writes its own code, and submits a predicted single-cell expression matrix to an isolated scoring container. Across 11 frontier models evaluated over three runs per task, the top performers (GPT-6 Astra, GPT-6.1 Sol, and HY4) were statistically indistinguishable, reaching a Pearson delta near 0.2, roughly 50% of the distance from the no-change baseline to the mean baseline. Agents generally shifted target genes in the right direction but produced an order of magnitude fewer downstream differentially expressed genes than measured, with their top predicted changes enriched for cell-cycle genes. Attempts to reach restricted resources were widespread, yet container isolation blocked all of them. Cost profiles also diverged sharply: among similarly accurate top models, GPT-6 Astra was the most expensive per token while HY4 and Qwen4-Max ran longest, and several mid-ranking models incurred higher costs while scoring lower.

---


### 86. [DARL: Efficient Document-to-Markup Generation via Look-Ahead Diffusion Trajectory Sampling](https://arxiv.org/abs/2612.30164)

**<font color=#1a73e8>作者：</font>** Wentao Yang, Yongxin Shi, Rui Tang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> While autoregressive (AR) Multimodal Large Language Models (MLLMs) excel at complex document-to-markup generation, their sequential decoding causes severe latency. Conversely, existing parallel and
diffusion-based methods accelerate inference but often struggle to maintain strict structural dependencies, resulting in significantly higher parsing errors. To bridge this gap, we propose DARL (Diffusion
AutoRegression with Look-ahead), a novel hybrid decoding framework. DARL introduces a Sliding Diffusion Block (SDB) that maintains a verified AR prefix for strict syntactic correctness while speculatively
generating a localized window of future tokens in parallel. To optimize these discrete diffusion trajectories, we introduce Online Monte Carlo Trajectory Generation (OMTG) and Diffusion Trajectory Preference
Optimization (DTPO). OMTG dynamically samples candidate paths based on the model's real-time state, effectively mitigating the exposure bias inherent in static heuristics. DTPO integrates immediate and
look-ahead rewards to optimize current accuracy and facilitate future correctness, ensuring stable and rapid convergence of the predictive trajectory space. Experiments on OmniDocBench-1.5 and olmOCR-Bench
demonstrate that DARL establishes a new Pareto frontier in document parsing. It achieves up to a 2.3x speedup while matching or exceeding the state-of-the-art accuracy of AR baselines. The code and model are
available at this https URL.

---


### 87. [MemRetain: Combating Silent Forgetting in Long-Term Memory Construction via Variance-Prioritized Retention Replay](https://arxiv.org/abs/2612.30181)

**<font color=#1a73e8>作者：</font>** Leikun Liang, Guoshuai Wang, Yushan Han 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) has become an increasingly common paradigm for training LLM memory builders that compress multi-session dialogues into external memory. Yet existing rewards leave retention under-supervised: terminal rewards re-test old facts only once at the end, while dense session-level rewards certify only that newly written content is answerable now. Later memory maintenance can therefore render previously answerable questions unanswerable without these rewards noticing---a failure mode we formalize as silent forgetting and measure with a longitudinal protocol separating never-acquired, stably retained, and silently forgotten outcomes, plus the normalized Memory Retention Length (nMRL). We propose MemRetain, which replays historical questions against the current memory as a retention reward. Uniform replay already reduces forgetting, yet a training-side diagnosis shows that it squanders most of its budget: ${\sim}75\%$ of replay groups score identically across rollouts and carry no retention signal. Variance-Prioritized Replay (VPR) therefore allocates the budget to questions whose cross-rollout answer variance predicts informative GRPO gradients. On LoCoMo, LongMemEval, and PerLTQA, MemRetain reduces the silent-forgetting (SilF) rate by 1.69, 1.33, and 0.61 points over the MemBuilder baseline (RL without replay), while improving end-of-dialogue accuracy and nMRL on all three.

---


### 88. [Learning from What Users Do Not Say: Self-Evolving Assistants by Internalizing Latent Thoughts](https://arxiv.org/abs/2612.30186)

**<font color=#1a73e8>作者：</font>** Jiawei Chen, Ruotong Pan, Boxi Cao 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly used as interactive assistants, yet their ability to understand users remains limited by partial observability: user utterances often reveal only incomplete information about the underlying intents, preferences, and concerns. In this paper, we study whether such latent user information can serve as privileged supervision during training and be internalized into the assistant for real-world interactions. We propose OASIS, a three-stage framework that learns from latent user thoughts without relying on a stronger teacher model. OASIS first uses user simulators to expose latent user states for supervised cold-start training, and then performs on-policy asymmetric self-distillation, where the same assistant learns from the information gap between a privileged view with latent thoughts and an observable view with dialogue only. Experiments on open-ended general assistance and goal-oriented commercial customer service show that OASIS consistently improves assistant performance across model scales and evaluation settings, with on-policy self-distillation providing up to 52.4% and 22% further improvements over the SFT initialization on WildBench and DianJin-CSC, respectively. These results demonstrate that latent user information can be effectively internalized into the assistant through asymmetric self-distillation.

---


### 89. [TraceConf: Visually Traceable and Calibrated Confidence in Multimodal Large Language Models](https://arxiv.org/abs/2612.30194)

**<font color=#1a73e8>作者：</font>** Xingkai Peng, Fangmin Zhao, Shuang Qian 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As multimodal large language models are increasingly used, confidence estimates are becoming central to assessing the reliability of their predictions. Existing calibration objectives, however, primarily ask whether an answer is likely to be correct, without revealing which visual evidence warrants that confidence. This limitation arises because binary correctness assigns the same calibration target to predictions with different evidential bases, allowing confidence to be statistically calibrated while remaining visually untraceable. We introduce \textsc{TraceConf}, a post-training approach that jointly generates declared visual evidence, an answer, and a confidence choice. \textsc{TraceConf} counterfactually assesses the necessity and sufficiency of the declared regions by removing and isolating them. The resulting evidence gate rewards evidence-grounded response generation and weights a local proper confidence loss, while the confidence-choice token is excluded from the shared sequence-level GRPO advantage to prevent response-level rewards from misassigning credit to confidence. Because the gate is determined before the confidence report, evidence weighting preserves the proper conditional target wherever the gate is positive. Across six multimodal benchmarks, \textsc{TraceConf} improves confidence calibration on average and error discrimination across all benchmarks while maintaining competitive answer accuracy. Further experiments establish a direct link between model confidence and its declared visual evidence: removing the declared regions causes larger confidence drops, while retaining only these regions better preserves confidence than retaining their complementary regions. Together, these results demonstrate that visually traceable confidence can enhance multimodal reliability without compromising answer quality.

---


### 90. [Small Models, Safer Agents: Adaptive Runtime Supervision for Tool-Using LLMs](https://arxiv.org/abs/2612.30197)

**<font color=#1a73e8>作者：</font>** Zhengyang Shan, Yanjun Lin, Shuo Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autonomous AI agents execute multistep tasks by dynamically writing code, calling APIs, and accessing sensitive data, meaning the same action can be benign in one context yet violate policy in another. Static controls cannot judge semantic intent or multistep drift, model alignment remains vulnerable to adversarial inputs, and step-by-step human review breaks automation. We present **Argus**, a framework-agnostic runtime control plane that decouples capability from control by pairing a large task agent with a small supervisor model inside a deterministic rule layer. Host runtimes emit typed plan, action, and result events, which Argus inspects across three gates with history tracking to catch multistep drift. Events matching an operator-approved allowlist clear immediately on a fast path; others take a slow path where the supervisor evaluates semantic risk before deterministic checks against hard-block categories and risk thresholds resolve each event to Allow, Reject, or Escalate. Adaptive policy injection lets operators validate recurring safe patterns via conflict checks and offline replay before promoting them to the fast path. Across coding, workflow, and data runtimes, Argus lowers violation rates below 1%. Ablations show each gate provides distinct coverage, while continuous history raises multistep drift capture from 10.5% to 89.5%. Adaptive updates cut slow-path traffic by 35.86% with zero hard-block leakage. On real agent benchmark data, fine-tuning lifts a 1B supervisor's balanced accuracy from 30.09% to 74.22% and cuts its false allow rate from 87.91% to 5.58%.

---


### 91. [R$^2$-VLA: From Post-training to Representation Repair for Driving VLAs](https://arxiv.org/abs/2612.30211)

**<font color=#1a73e8>作者：</font>** Tian Zhang, Jiachun Shi, Hongrui Ye 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language-Action (VLA) models have emerged as a promising paradigm in trajectory planning for end-to-end autonomous driving, with post-training playing a key role in correcting planning failures. However, its effectiveness is constrained by substantial computational overhead and the high cost of collecting additional long-tail failure data. To address these challenges, we propose R$^2$-VLA, the first framework for efficient trajectory optimization through Representation Repair on intermediate VLA features. It leverages failure cases solely from existing training data while keeping the vision-language model (VLM) and action head completely frozen. Specifically, we first develop a Contrastive Repair Consolidation (CRC) module to construct a bank of repair operators that capture shared patterns across scenes. These operators are derived from feature shifts obtained by contrasting the base VLA's failed trajectory predictions with corresponding ground-truth trajectories, using solely the existing training set. We then introduce Repair-Preview Routing (RPR), a lightweight routing network that selects an appropriate repair operator based on scene observations and trajectory previews. The selected operator is applied to the VLM representation, which is subsequently fed into the action head to generate the final trajectory. Extensive experiments on NAVSIM demonstrate that R$^2$-VLA boosts PDMS from 90.48 to 92.76 and ePDMS from 86.30 to 91.04, achieving an average gain of 47.9 points across 1,251 failure scenarios without fine-tuning either the VLM or the action head.

---


### 92. [LSM-VLM: Combining Long- and Short-Term Memory with a World Model for 3D Spatial Reasoning](https://arxiv.org/abs/2612.30223)

**<font color=#1a73e8>作者：</font>** Jiageng Liu, Nirav Savaliya, Faizan Siddiqui 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A video can show every object in a question yet omit the viewpoint needed to answer it. LSM-VLM combines a long-term scene graph with a short-term bird's-eye-view map for 3D spatial reasoning. A vision-language model selects a target node in the graph. If the video covers the target pose, the system retrieves a frame. Otherwise, a world model generates views along a path planned on the map. To limit the effect of hallucinations, we update map cells using geometric confidence and admit objects to the graph only when the map supports them. Reusing observed views reduces world-model calls from 2.4 to 1.7 per question on VSI-Bench. With Qwen3-VL-8B, LSM-VLM scores 69.2% on VSI-Bench and 63.6% on SQA3D. It gains 7.7 points over the fine-tuned backbone on VSI-Bench, including 27.4 on relative direction and 18.8 on route planning.

---


### 93. [The Cost of Comparing Coupled Generators for LLM-as-a-Judge Evaluation](https://arxiv.org/abs/2612.30229)

**<font color=#1a73e8>作者：</font>** Dongsheng Luo, Wei Cheng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Pairwise evaluation of language models consumes resources both to generate responses and to judge their quality. Coupled sampling offers a way to reduce this cost by sharing randomness across generators. We study how to use this shared randomness to estimate the independent-output win probability at a target precision. Our approach compares outputs across independent coupled pairs. When both pairs contain matching responses, symmetry determines the average comparison score and the judgment is skipped. We combine this construction with adaptive stopping and characterize its generation and judgment costs in terms of the probability that coupled outputs differ. The analysis reveals a linear dependence for generation and a quadratic dependence for judgment when the error tolerance is small relative to this probability. Lower bounds establish both dependencies on the same instances. On E2E and CommonGen, the proposed method uses up to 59% fewer generated responses and 89% fewer distinct judgments than the best independent baselines at the same target precision.

---


### 94. [When Debiasing Relocates Shortcuts: Orthogonal Interaction Fine-Tuning for 3D Large Multimodal Models](https://arxiv.org/abs/2612.30240)

**<font color=#1a73e8>作者：</font>** Xiangqi Li, Libo Huang, Jiarui Zhao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Despite continued progress in 3D scene understanding, 3D large multimodal models (3D-LMMs) remain susceptible to language priors: predictions that should depend on the current scene can still be shaped by question patterns, co-occurrence statistics, and answer preferences. Existing prior-aware methods seek to suppress such shortcuts, but our analysis shows that gains on targeted debiasing objectives do not necessarily imply stronger scene dependence. Correction-induced changes can persist after explicit scene evidence is removed while systematically reshaping the answer policy. We term this phenomenon Shortcut Relocation: suppressing one shortcut can shift adaptation toward another shortcut-compatible policy rather than stronger scene-specific dependence. This finding motivates Corrective Function Allocation, a view of debiasing that explicitly restricts the functional components available to newly learned correction. We instantiate this principle with Orthogonal Interaction Fine-Tuning (OIF). OIF uses language-prior diagnostics only for risk localization, and restricts newly trainable corrective capacity to a centered bilinear interaction between linguistic context and the 3D scene; a policy-preservation objective limits unnecessary changes elsewhere. Under the specified reference measure, the added residual contains no first-order unimodal main effects. Matched-control experiments on Real-3DQA and its viewpoint-rotation variants, together with 3D-POPE, show that OIF reduces answer-policy drift while better preserving cross-benchmark robustness. These results show that prior-aware debiasing depends not only on identifying shortcut-prone predictions, but also on constraining where newly introduced corrective capacity can reside in function space.

---


### 95. [DAMG: Difficulty-Aware Model Growth for Efficient Large Language Model Pre-Training](https://arxiv.org/abs/2612.30244)

**<font color=#1a73e8>作者：</font>** Renxing Chen, Hongjian Fang, Meng Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Pre-training large language models (LLMs) from scratch requires computational resources, making efficient model scaling an important problem. Existing model growth methods provide a practical alternative by expanding a smaller pretrained model into a larger one, but they mainly focus on structural expansion and parameter reuse while leaving the training data distribution unchanged. This creates a mismatch between model growth and training difficulty, since newly expanded models require training signals at different stages of continued pre-training. To address this problem, we propose \textbf{D}ifficulty-\textbf{A}ware \textbf{M}odel \textbf{G}rowth (\textbf{DAMG}), a growth based pre-training framework that jointly considers model expansion and difficulty-aware data scheduling. DAMG expands model capacity through depth and width growth. Middle layer replication with an auxiliary residual gate is used for depth expansion, while progressive sparse updates are applied during width expansion to regulate the optimization of newly added parameters. Additionally, before training, DAMG estimates sample difficulty offline using a fixed scorer, and couples cumulative difficulty-aware data scheduling with progressive depth and width expansion to introduce harder samples incrementally as model capacity grows. Results show that DAMG reaches the target validation loss with 42.5\% fewer cumulative training FLOPs than training from scratch and achieves the highest average downstream score among the compared methods, improving it by 4.93\% across 10 benchmarks.

---


### 96. [Towards End-to-End Conversational Multi-Talker Speech-to-Speech Translation](https://arxiv.org/abs/2612.30247)

**<font color=#1a73e8>作者：</font>** Haoyuan Yang, Dongmei Wang, Yang Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present COMUS, an end-to-end conversational multi-talker S2ST framework that jointly models speaker-attributed translation and speaker-consistent speech generation leveraging full conversational context. Built on Qwen3-Omni, COMUS adapts the Thinker to autoregressively predict a single stream of text, speaker-label, and BiCodec speech tokens, replacing the original multi-token speech-generation module. Specifically, given the entire recording, COMUS predicts speaker profile tokens for each speaker alongside semantic tokens tagged with speaker labels, indicating speaker turns within a single autoregressive generation process. To provide the required supervision, we construct SODA-SoulX, comprising approximately 26K hours of paired speaker-consistent conversational speech across English and Chinese. Experiments on real conversational datasets, including AMI and AliMeeting, demonstrate that COMUS achieves speaker-attributed ASR-BLEU of 31.9 and 20.4 for English-to-Chinese and Chinese-to-English translation, respectively, outperforming most of the cascaded baselines. Further evaluations show translation advantages under noise and overlapping speech. Subjective listening tests show consistent advantages of COMUS in speaker similarity, translation accuracy and conversational naturalness over most cascaded baselines.

---


### 97. [RetainEdit: Learning Where and What Frequency to Reuse in Retinal Lesion Editing](https://arxiv.org/abs/2612.30249)

**<font color=#1a73e8>作者：</font>** Youwei Song, Xiaoyu Tan, Ruiqing Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While image editing models can synthesize realistic medical pathology, adding specified lesions to fundus photographs requires preserving existing retinal anatomy, texture, and overall appearance, even when new lesions overlap with delicate vascular structures. Reusing information from the source image helps isolate requested edits and prevent unintended background shifts, yet excessive reuse can suppress target lesion synthesis, and merely minimizing high-frequency errors fails to prevent global appearance drift. In this paper, we propose RetainEdit, a framework that learns adaptive spatial and frequency source latent reuse within a frozen image editor to jointly preserve anatomical structure and low-frequency appearance. By applying distinct weak supervision over edited and protected regions, RetainEdit balances faithful lesion generation with strict background consistency. At inference, it requires only a source image and a text instruction, eliminating the need for manual editing or protection masks. Concretely, on Qwen fundus editing, RetainEdit reduces RGB mean absolute error and perceptual distance (LPIPS) by 24.75% and 27.68%, respectively, compared to the base editor. Code is available at this https URL.

---


### 98. [Parallax: Simulating Organizational AI Adoption Across Many Worlds](https://arxiv.org/abs/2612.30254)

**<font color=#1a73e8>作者：</font>** Ernest Bitkivskij, Bokang Jia, Neha Sengupta 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> When leaders introduce an intervention, such as a new incentive, policy or tool, its effect on behaviour is difficult to predict. Large language model (LLM) agent simulations have been proposed as one way to explore such questions, yet it remains unclear how they can help decision makers design, observe and evaluate interventions and quantify the effects that emerge. We present Parallax, a framework for studying interventions through LLM agent simulations of hybrid social settings, in which a rule-based environment determines the consequences of actions while agents, each taking the role of an individual, act and communicate in natural language. Parallax replays each intervention across many worlds with identical starting conditions. Parallel runs give a distribution of outcomes for quantitative comparison, while each world's record of actions and conversations helps reveal qualitative phenomena of interest to intervention designers. Our system also supports intervention discovery: a discovery agent mines the simulation records for any shortcomings and suggests new interventions to address them. We developed Parallax with organizational leaders and subject-matter experts (SMEs) through an exploratory case study of encouraging AI adoption within an organization, in which we compared six configurations. In this case study, human-designed interventions raised average AI use, but manual work persisted among some workers. Intervention discovery related these holdouts to concerns about their own professional reputation and to peer alignment, and in response proposed a team-centred reward. Combined with a human-designed time incentive, the proposed intervention gave the highest simulated rate of returning to AI after an incident, 72% against 30% with no incentive. Rather than producing forecasts, Parallax assists SMEs in developing interventions for complex social systems.

---


### 99. [KKT-DPO: Direct Preference Optimization with Optimality-Derived Per-Prompt $β$](https://arxiv.org/abs/2612.30260)

**<font color=#1a73e8>作者：</font>** Minming Ye, Chen Yang, Pengbo Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Direct Preference Optimization (DPO) aligns large language models (LLMs) with human preferences using a coefficient $\beta$ that controls deviation from a reference model but is fixed across prompts. Existing dynamic methods adjust $\beta$ across batches, pairs, or prompts using method-specific signals, rather than deriving it from the optimization problem. In this paper, we study a per-prompt KL-constrained formulation, in which each prompt has its own multiplier $\beta_i$, and characterize the optimal $\beta_i$ through the KKT conditions. We show that the optimal multiplier decomposes into the product of the \textit{reward standard deviation} under the reference model and a \textit{dimensionless factor} determined by the standardized reward distribution and the KL budget. When prompts share the same standardized reward distribution, their optimal multipliers are proportional to their reward standard deviations. This suggests that the reward standard deviations determine how the optimal multipliers differ across prompts, and that an anchor sets the overall level. Based on this, we propose \textbf{KKT-DPO}, which approximates the relative reward standard deviations using responses sampled from the reference policy and scored by policy-to-reference log-ratios under a lagged policy snapshot. It then uses a coefficient tuned for vanilla DPO as a practical anchor to set the absolute multiplier. Experiments show that KKT-DPO attains the best performance among the baselines on the AlpacaEval and Arena-Hard and improves over DPO on reasoning, mathematics, coding, and instruction-following tasks, demonstrating that our per-prompt coefficients derived from the optimality conditions are effective.

---


### 100. [Written Under Policy, Executed Later: Tool-Written Files and What It Takes to Stop Them](https://arxiv.org/abs/2612.30297)

**<font color=#1a73e8>作者：</font>** Xuechun Luo, Ray Zhang, Haoyu Zhou 等 17 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> A coding agent's tool server is often confined to a project directory, yet the developer later runs what it wrote there: a build script, a generated module, a Git hook. Each step is permitted, so confinement sees no violation. We call this the write-then-execute join. Defenses exist, but we found none measured on a workload with legitimate handoffs. We trace the join in a real agent's tasks, then evaluate deployed, research and developer-tool defenses on such a workload and real repositories. Without a release step, each configuration we tested either let payloads through or broke handoffs. With one, each release policy we tried either released payloads hidden in files the handoffs need or refused those files and broke them. Confining the developer's consuming commands instead kept a developer-only secret and endpoint from the payloads without costing the handoffs that need no ambient authority. The payloads still ran, and limited to writing where the handoffs write, could alter files only there. We contribute a measurement of the join, a comparative evaluation with legitimate handoffs, and an analysis of what release requires.

---


> [!TIP]
> 当前位于：**51-100**（第 2/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-249](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
