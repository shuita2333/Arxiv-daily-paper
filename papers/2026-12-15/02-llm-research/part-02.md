# 🧠 大模型相关研究 | 2026年12月15日

> 本类共 **207** 篇论文：已确认 **202** 篇，待复核 **5** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**51-100**（第 2/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-207](./part-05.md)

---

### 51. [READ: Evidence-Grounded Memorization Mitigation in Vision-Language Models](https://arxiv.org/abs/2612.17785)

**<font color=#1a73e8>作者：</font>** Zequn Chen, Jingfen Zhang, Siyuan Huang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fine-tuning vision-language models (VLMs) with low-rank adaptation (LoRA) can reinforce memorized training associations, causing predictions to rely on previously observed training content rather than current visual evidence. Repeated training images of the same identity, captured from different angles and backgrounds, can reinforce associations between stable templates and fixed record values. On unseen images, the models may then recall those training values rather than read the current visual evidence. Under weak visual evidence, this memorization is more severe, producing reading errors and potentially disclosing another record's private data. We introduce Routed Evidence-grounded ADaptation (READ), an evidence-grounding framework with two complementary stages. During adaptation, READ combines scaled supervised fine-tuning (SFT) adapters with counterfactual images that preserve document image format while changing selected field values and their corresponding labels. This weakens template-value associations and encourages outputs based on current evidence, rather than memorized training records. At inference, a learned risk router selectively acquires additional evidence from images, using agreement among diverse evidence sources to accept, correct, or abstain. For record extraction, READ raises unseen-template macro accuracy to 0.802 at 1.28% memorization on MIDV and 0.923 at 0.52% on DocXPand. Gains hold across four 4B backbone families and model sizes from 0.8B to 9B. READ Pareto-dominates four recent unlearning baselines in all eight dataset-backbone comparisons and improves both memorization and accuracy on the cross-task MLLMU-Bench evaluation.

---


### 52. [PMI-OE: Propagating Decision Uncertainty to Final Outcomes in Multi-Step LLM Systems](https://arxiv.org/abs/2612.17799)

**<font color=#1a73e8>作者：</font>** Tianhao Wang, Yuzhe Ou, Lance M. Kaplan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents solve complex tasks through multi-step decision processes, including intermediate reasoning and interactions with tools or environments, before producing a final answer or terminal state. Existing uncertainty quantification methods primarily measure uncertainty at the token, action, or trajectory level. Such uncertainty need not reflect uncertainty in the final outcome: behaviorally different trajectories may be outcome-equivalent, while locally confident decisions may lead to systematic failure. We introduce PMI-Outcome-Entropy (PMI-OE), a training-free framework that propagates decision instability to an explicit distribution over final outcomes. PMI-OE samples complete trajectories, maps them to task-specific, prediction-only outcome buckets, and estimates propagated instability from alternative decisions using PMI-inspired quantities. This evidence is combined with intrinsic uncertainty to estimate how confidently each trajectory supports its realized outcome. Each trajectory then contributes a confidence-dependent mixture of its observed outcome and a reference distribution containing an unobserved-outcome bucket. The entropy of the resulting distribution measures uncertainty over the final result. We evaluate PMI-OE on three multi-step decision-making benchmarks using three LLM backbones and three random seeds. PMI-OE achieves the best failure-detection AUPR in all nine dataset-backbone settings, outperforming the strongest competing baseline by 0.063-0.264 AUPR and empirical outcome entropy by 0.068 macro-average AUPR. Sampling, ablation, and sensitivity studies further show that PMI-OE is sample-efficient, robust, and benefits from combining outcome-level evidence with intrinsic and propagated decision signals.

---


### 53. [From Chatbot to Agent Fleet: A Deployment Pattern Taxonomy for Enterprise LLM Systems](https://arxiv.org/abs/2612.17804)

**<font color=#1a73e8>作者：</font>** Rudrendu Kumar Paul, Sourav Nandy  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Enterprise LLM deployment is evolving from single-model chatbots to multi-component agent fleets, but the literature that could guide this transition is split into two camps that rarely talk to each other. Architecture papers propose idealized target-state blueprints; industry surveys report aggregate adoption percentages. Neither connects a specific architectural pattern to the organizational conditions required to operate it safely in production. We synthesize evidence from recent empirical studies of production agent systems and industry research (Gartner, Menlo Ventures, McKinsey, Deloitte) into a six-pattern conceptual taxonomy of enterprise LLM deployments, ordered by the governance surface each pattern introduces: prompt-and-respond chatbots, RAG-augmented assistants, workflow automation agents, multi-agent orchestration systems, embedded copilots, and autonomous decision agents. For each pattern we characterize the architecture, the failures reported in the cited literature, and the governance implications of each added boundary. Read through the lens of environment interactivity (this is not an environment-design study), the enterprise IT and governance context functions as an interactive environment whose feedback and verification infrastructure becomes the binding constraint as agent autonomy scales. We argue that governance overhead compounds non-linearly as systems add components, and that organizations adopting multi-agent orchestration without first operating simpler patterns court predictable breakdowns rooted in missing observability and audit infrastructure. We illustrate the taxonomy with a hypothetical deployment scenario and propose a Deployment Pattern Maturity Model (DPMM), a qualitative diagnostic heuristic, not a validated predictive model, that maps organizational readiness indicators to recommended deployment patterns.

---


### 54. [Answer likelihood and person-specific recall after a training context change](https://arxiv.org/abs/2612.17816)

**<font color=#1a73e8>作者：</font>** Rory Garland  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We test whether longer training context helps a language model (LM) remember which facts belong to which people. Using fictional biographies taught to 12M-, 353M- and 1B-parameter decoders under a short 1,024-update (4.2M-token) early-training budget, we save a checkpoint at update 460 and continue two copies on identical targets in 64- or 256-token sequences for the remaining 564 updates. On a teacher-forced probe of facts shown 64 or 128 times, both arms lose most of their fork preference (75-81%). In our first eight pairs per size, longer context lowers correct-answer loss by 1.8 to 1.9 bits, but most of that advantage also applies to another person's answer; person-specific preference gains are clear at 12M and unresolved at 353M and 1B. Independent replications confirm modest final gains of 0.299 bits (+2.3 percentage points in two-choice accuracy) in 21 new 353M pairs and 0.329 bits (95% interval 0.179 to 0.478, +2.88 points) in 15 new 1B pairs. On the unprefixed probe, same-document history beats unrelated filler in every panel with that control, while filler alone helps at 12M, hurts at 353M and is unresolved at 1B. At 12M, a repeat on 80 three-arm seed sets finds a 0.101-bit advantage for intact over shuffled order (0.074 to 0.129), while 0.315 bits over filler survive shuffling; switching late at 9.85% of peak learning rate still yields 0.096 bits (0.016 to 0.176). Continuing finished 12M training states for 564 updates on common text under a restarted learning rate attenuates the gap from 0.476 bits to 0.015 (64-token sequences) and 0.134 (256-token sequences, only the latter excluding zero), and in 32 further 12M seed sets in common 128-token sequences from 0.542 to 0.070 bits (0.039 to 0.102), remaining above zero yet inside the +/-0.13-bit negligible bound.

---


### 55. [Learning Controllable Trade-offs in Language Models](https://arxiv.org/abs/2612.17821)

**<font color=#1a73e8>作者：</font>** Xuecheng Liu, Xinyi Yang, Stefano Viel 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Successful deployment of language models requires balancing competing objectives, such as accuracy and cost, according to user preferences. A natural approach is to use reinforcement learning with a linear combination of rewards, each encoding a desired behavior. In practice, however, this approach can cause models to neglect entire objectives or fail to respond to changes in preference weights. We trace this failure to the incentives induced by the optimization dynamics: linear reward objectives provide no additional incentive to improve an objective as it falls behind. We show that concave power utilities uniquely induce stable, scale-invariant balances within a class of separable objectives. This characterization leads to PowerRL, a family of reinforcement learning methods that adaptively emphasize underperforming objectives through a simple modification of advantage computation. PowerRL supports both binary and continuous rewards and enables a single model to learn multiple preferences in one training run. Across reasoning effort control, code debugging, and agentic search, PowerRL achieves better trade-offs, as measured by Pareto hypervolume, than both general-purpose and task-specific methods on all seven application benchmarks.

---


### 56. [Representing Unseen Tokens by Direct Weight Editing: An LLM-Agent Study on Security-Patch Classifiers](https://arxiv.org/abs/2612.17823)

**<font color=#1a73e8>作者：</font>** Adam Mastalerz, Tomasz Skowron, Arkadiusz Czerwiński 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Weight-Space Programming (WSP) is a new method in which a large language model (LLM) reads the weights of a trained network and edits them directly, without gradients or a training loop. This study applies WSP to the input representation of text classifiers. The test case is the identification of silent security patches. Through the open framework Scalpel, an LLM agent (claude-fable-5-2) gets read and write access to the weights of 12 trained security-patch classifiers. The agent gets no hint about possible defects. It analyses the models, finds a defect and repairs it by direct weight edits. The defect is in the input representation: in word-level embedding tables, the rows of tokens that do not occur in the training data keep their random initial values. Each edit is accepted only if a metric on separate data does not decrease. The final result is measured once, on a sealed test part. The repair increases F1 by up to 2.3 points. No gain is found for sub-word or pre-trained representations. In 50 newly trained Transformer models, F1 increases in all models by 0.93 points on average. Each doubling of the attention heads decreases the gain by 0.18 points. A fixed edit gives the same F1 as retraining with an UNK token, in milliseconds on a CPU. Thus, WSP can repair trained networks without retraining. However, the input representation and the attention architecture set the limit of the repair.

---


### 57. [FQD-R1: Fine-Grained Quality Decision via Ambiguity-Aware Memory and Saliency-Grounded Reasoning](https://arxiv.org/abs/2612.17836)

**<font color=#1a73e8>作者：</font>** Tian Qiu, Baoliang Chen, Jiaye Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large multimodal models (LMMs) have advanced no-reference image quality assessment (NR-IQA) from simple scalar prediction toward language-guided quality reasoning. However, subtle distortions, localized artifacts, and perceptually similar image pairs still pose important challenges. We attribute this performance gap to underexplored aspects of both the training data distribution and the reasoning behavior of current models. In particular, existing methods tend to underrepresent difficult comparison cases near the decision boundary and rely on predominantly global descriptions that are only loosely connected to localized visual evidence. To address this, we propose a Fine-Grained Quality Decision framework that tackles both issues within a unified reinforcement learning paradigm, and denote the model trained with this framework as FQD-R1. On one hand, the framework improves coverage of hard near-boundary samples through targeted learning mechanisms. On the other hand, it treats localized perceptual evidence as an explicit optimization target, encouraging the model to focus on salient image regions and ground quality judgments in traceable spatial evidence. Extensive experiments across a wide range of distortion scenarios demonstrate significant improvements in fine-grained ranking performance, particularly for cases near decision boundaries where supervision signals are limited under conventional training. FQD-R1 also generalizes well to unseen distortion types and datasets. These results demonstrate that the proposed framework equips FQD-R1 with stronger fine-grained ranking accuracy in challenging near-boundary cases and spatially grounded quality reasoning through saliency-aware supervision.

---


### 58. [CHARMED: Coordinating Harnesses and Agentic Retrieval for Medication Recommendation](https://arxiv.org/abs/2612.17860)

**<font color=#1a73e8>作者：</font>** Kyungkeon Chung, Hyejin Lee, Junyoung Park  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Agentic medication recommendation with small language models requires system support to execute actions reliably and use evidence effectively. We develop CHARMED, an EHR-based pipeline combining small-model planning and selection with deterministic execution control and candidate compression. On MIMIC-IV, the strong harness raises Qwen3-1.7B candidate recall from 0.9105 to 0.9565 and reduces invalid-action terminations from 243 to zero. Direct recovery outperforms retries and duplicate blocking in retrieval. The strong harness also improves final medication-selection F1 over the minimal harness. Top-30 compression reduces mean selector input length by 63.0% but lowers candidate recall from 0.9565 to 0.8042. Deterministic planning offers lower latency and the highest candidate recall before compression, yet this advantage does not persist after compression or yield the highest final F1. With fixed evidence from the strong-harness planner, a Qwen3-1.7B selector improves admission-averaged F1 from 0.4465 after supervised fine-tuning (SFT) to 0.4931 after group relative policy optimization (GRPO). MIMIC-III evaluation shows similar patterns. The results show how deterministic execution control, evidence compression, and task-specific post-training can support agentic medication recommendation with small language models. Effective system design requires accounting for model capabilities and failure patterns.

---


### 59. [Where Does 4-Bit Quantization Break the Safety of Vision-Language Models?](https://arxiv.org/abs/2612.17862)

**<font color=#1a73e8>作者：</font>** Oitijhya Hoque, Tasinul Islam Ahon, Sheikh Azizul Hakim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) are widely deployed with 4-bit weights to satisfy memory constraints, but their safety is typically evaluated on unquantized 16-bit models. We investigate whether 4-bit quantization degrades visual representations or the language backbone's refusal mechanisms, and identify which multimodal inputs are most susceptible to failure. Across four VLMs and two safety benchmarks, post-training 4-bit methods (FP4, NF4, AWQ, and GPTQ) significantly increase unsafe response rates by up to 4.8 percentage points. Moreover, net safety changes obscure severe underlying verdict churn, flipping individual outcomes several times more often than stochastic baseline reruns. Component-level experiments show that safety loss is predominantly localized to the language backbone, while quantizing the vision encoder leaves safety largely unchanged in most models. Activation patching along the prompt agrees with this in Qwen and InternVL, where restoring 16-bit activations at text token positions repairs over 60\% of safe-to-unsafe flips, more than twice the recovery achieved at image positions. Degradation is also strongly input-dependent: typographic attacks where harmful instructions are embedded as text within image flip to unsafe 1.7 to 3.2 times more frequently than purely depicted visual harm. A residual-stream rotation and a LoRA adapter, fitted to match the 16-bit model without safety labels, bring the unsafe rate of FP4 Qwen back to the 16-bit level or below. Keeping 0.8B parameters of attribution-selected modules in 16-bit brings the unsafe rate close to the 16-bit level. General multimodal capability is preserved after these interventions.

---


### 60. [Slot-Filling Machines? Type frequency and distributional skewness condition learning of abstract slots in English NPN constructions](https://arxiv.org/abs/2612.17869)

**<font color=#1a73e8>作者：</font>** Wesley Scivetti, Ethan Gotlieb Wilcox, Nathan Schneider  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Slot-filling constructions, in which a fixed frame surrounds a variable slot or slots, are commonly found across the world's languages. For example, in English Noun-Preposition-Noun (NPN) constructions, two copies of a noun are connected by a preposition, e.g., day to day or shoulder to shoulder. How do learners generalize about what lexical items can fill the slot? We hypothesize that the productivity of the pattern that is learned will be sensitive to three key properties: the number of unique words that occur in the slot (type frequency); whether the distribution of these words is Zipfian (skew); and whether there is indirect evidence of productivity from related constructions. Using English NPNs as a testbed, we create counterfactual pretraining corpora that vary along each of these dimensions, and test whether language models trained on these counterfactual corpora learn a productive pattern. Results provide evidence for effects of type frequency and distributional skewness, and a role for indirect evidence especially for less frequent NPNs. Our study is the first to apply counterfactual pretraining to test preexisting hypotheses about productivity of slots in open-slot constructions.

---


### 61. [ViewFly: Semantic Viewpoint Goal Planning for Zero-Shot Aerial Vision-and-Language Navigation](https://arxiv.org/abs/2612.17877)

**<font color=#1a73e8>作者：</font>** Luxia Ai, Haopeng Chen, Wenbing Tao  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Zero-shot aerial vision-and-language navigation (AVLN) asks a UAV to follow free-form instructions in unseen scenes. Recent methods use vision-language models (VLMs) to locate the target, then fly toward it. However, reaching the target is not the same as observing it. The UAV may stop too close or face away. It may also ignore relations such as ``the left front of the pole''. We argue that the planning goal should be a viewpoint, not an object position. We present \ours, a zero-shot AVLN framework built on \emph{semantic viewpoint goals}. A semantic viewpoint goal holds a viewing position, a terminal yaw, a viewing distance, and a language relation. When the target is visible, \ours samples relation-conditioned viewpoints and scores them by geometry. When the target is not visible, the same representation produces search viewpoints. A viewpoint lifecycle locks the target and calls the VLM only on events, about 6 times per episode. A light planner then flies to the viewpoint and aligns the yaw in one forward pass. The planner is trained only with privileged simulation costs. It needs no language data, no expert trajectories, and no manual labels. We also build \bench, a relation-centric benchmark with viewpoint-aware metrics. Experiments on \bench, UAV-ON, and AerialVLN-S show that \ours achieves the best success rate on all three benchmarks.

---


### 62. [HARVEST: Harnessing Analogical Rescue from Verified Experience for Self-Training Language Agents](https://arxiv.org/abs/2612.17878)

**<font color=#1a73e8>作者：</font>** Ning Wang, Zhengxin Zhang, Maosen Tang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Self-training improves a language agent by fine-tuning it on its own trajectories. Questions that the agent fails to solve provide no verified trajectories for self-training. Existing methods obtain verified trajectories for these questions through additional guidance derived from the agent's failed trajectories. However, deriving guidance from failed trajectories faces two challenges: where a trajectory fails and how to correct it. We introduce HARVEST, a self-training framework that guides the agent on each failed question by analogy to similar situations in its verified trajectories on other questions. In each iteration, the agent first attempts the unsolved training questions without guidance. For the questions that it still fails, HARVEST performs analogical rescue: at every step, it guides the agent with actions retrieved from its verified trajectories on other questions, according to the similarity of the question, the previous action, and the previous observation. We retain the guided trajectories that pass verification and remove the guidance before training. The agent is then trained on these trajectories together with the verified trajectories of its attempts. We evaluate HARVEST on five benchmarks with three models. Compared with the strongest baseline for each setting, HARVEST raises average pass@1 by 4.9, 3.7, 2.3, 4.9, and 0.4 percentage points, pass@2 by 6.2, 4.3, 2.4, 3.8, and 0.7 points, and pass@3 by 6.3, 3.9, 1.9, 2.5, and 0.9 points on ToolQA-D, ToolQA, MATH, FinQA, and BIRD, while reducing training compute by 88%.

---


### 63. [DashWorld: Benchmarking Visual World Modeling on Dashboards](https://arxiv.org/abs/2612.17885)

**<font color=#1a73e8>作者：</font>** Amirhossein Dabiriaghdam, Amirhossein Abaskohi, Mir Rayat Imtiaz Hossain 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interactive dashboards are critical for data analysis in healthcare, business, and other domains. To collaborate effectively in this setting, however, an AI model must do more than understand what a dashboard currently shows: it must predict the visual consequences of an interaction, such as filtering, selection, or navigation, before observing its outcome. In essence, it needs a reliable world model of the dashboard, allowing it to plan and evaluate candidate interactions without executing them. Yet whether recent vision-language models (VLMs) and instruction-based image editing (IIE) models can serve as such world models remains largely unexplored. To investigate this capability, we introduce DashWorld, a benchmark comprising 188 real-world dashboards across six categories and 12 languages. DashWorld includes five complementary tasks that require models to select, generate, or describe either the outcome of an interaction or the action behind an observed transition. Experiments on open- and closed-source VLMs and IIE models indicate that recognizing the outcome of an interaction is far easier than predicting it and establish DashWorld as a benchmark for advancing interactive dashboard understanding and visual world modeling.

---


### 64. [FAU CAAI at FathomNetCLEF 2026: Multi-Architecture Ensembling with Distribution-Aware Test-Time Augmentation](https://arxiv.org/abs/2612.17893)

**<font color=#1a73e8>作者：</font>** Dan Zimmerman, Shruti Shukla, George Sklivanitis  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We describe our entry to the FathomNetCLEF 2026 challenge: object detection in deep-sea imagery under positive-unlabeled (PU) supervision with a substantial train/test distribution shift. In a 5-week sprint we identify three positive levers: (i) supplementing the 6,463-image train set with external FathomNet mining (+0.153 mAP@[.5:.95] over baseline), (ii) adding MBARI VARS-pretrained YOLO models from FathomNet's HuggingFace hub as zero-shot ensemble members (+0.032 aggregate), and (iii) multi-scale test-time augmentation (TTA) at the test set's native bimodal resolutions (+0.004). The third lever follows from parsing coco_url fields: training images come only from Schmidt Ocean Institute and NOAA cruises, while test images are exclusively MBARI VARS framegrabs at 720x486 and 1920x1080. Soft-NMS ensembling ($\sigma$=0.7) over 21 prediction streams scores 0.3035 mAP on the public leaderboard and 0.2964 on the private one, ranking 2nd of 102 teams on both, so our public-guided choices did not overfit. For transparency, we also report a post-deadline variant without one member trained on Claude-API-relabeled test images; it scores 0.3031 (-0.0004). The rules permit relabeling provided data, but the test/training boundary is ambiguous, so we document both. We also find that a member's standalone proxy F1 is rank-anti-correlated with its ensemble contribution (Spearman $\rho$=-0.74, p=0.0017): the highest-F1 model supplies 0.6% of fused detections and the three lowest-F1 RT-DETR variants 65.8%, so pruning by standalone metrics misleads; we frame this as a hypothesis given proxy instability. Finally, we catalog negative results, including fine-tuning MBARI checkpoints on external plus self-labeled test data (-0.025) and TTA at non-native scales (-0.0035 to -0.0038).

---


### 65. [MCL-VLA: Multiple Choice Driving with Vision-Language-Action Models](https://arxiv.org/abs/2612.17896)

**<font color=#1a73e8>作者：</font>** Amaia Cardiel, Monika Wysoczańska, Sara Meziane 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A driving policy must commit to one trajectory at every step, often in ambiguous scenes where several behaviors are valid (e.g., braking now or a bit later). Most driving vision-language-action models (VLAs) predict this trajectory directly, imitating one expert per frame. The alternatives then stay implicit: the model does not compare them before acting, and its choice cannot be inspected. Prior work makes them explicit only in part. Chain-of-thought models can reason about alternatives but still regress a single action. Anchor-based planners score a large vocabulary of trajectories, fixed offline and identical in every scene. Diffusion and flow-matching heads sample a learned density with no guarantee of diverse samples or of identifiable modes. We introduce MCL-VLA, a driving VLA trained with Multiple Choice Learning: a short suffix of learnable queries predicts several trajectories in the same forward pass, while a winner-takes-all loss turns them into anchors that adapt to the scene. Scoring queries, read in the same pass, choose the trajectory to execute, for only 4% more time per step than a single-trajectory model. Without supervision on their roles, the hypotheses specialize by speed (fast, medium and slow), so the model's alternatives can be named and inspected. On the closed-loop Bench2Drive benchmark, MCL-VLA reaches the highest driving score and success rate among image-only VLAs. It also generalizes best among image-only methods in Fail2Drive, and transfers zero-shot to real-world scenes reconstructed in AlpaSim, where fine-tuning on real drives improves it further. Code and checkpoints will be released.

---


### 66. [When Local Progress Misleads: Reachability Judgment and Premature Completion in Tool-Calling Language Models](https://arxiv.org/abs/2612.17897)

**<font color=#1a73e8>作者：</font>** Shuyang Zhang, Zhichen Dong, Xiangtian Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> On real-world tasks, large language models (LLMs) often invoke external tools to perform operations within a broader workflow or to retrieve information beyond their parametric knowledge, extending their capabilities without frequent parameter updates. A central question in this setting is whether models can use interaction histories and context to make reachability judgments when a task cannot be completed with the available tools. To investigate this, we develop a controlled framework for evaluating early reachability judgments when required operations are missing or available actions do not fulfill the user's goal. We further estimate a completion direction in the residual stream from complete tool chains alone, and strengthen or suppress it where the model chooses its next action. Our experiments show that local progress in multi-step tool chains leads models to claim completion before the goal is reached, and a successful action with the wrong effect does the same. This direction is an intervenable link in feature space between local success and early completion commitment: local success partly activates it, strengthening it makes models claim completion even when a missing step is in plain view, and suppressing it reduces premature claims in multi-step chains while leaving genuine completion intact.

---


### 67. [R$^2$EC: A Reasoning-centric Referring Expression Comprehension Benchmark with Progressive Reasoning Agent](https://arxiv.org/abs/2612.17905)

**<font color=#1a73e8>作者：</font>** Zongjian Wu, Tong Zhang, Shijie Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Referring Expression Comprehension (REC) aims to detect visual targets by the given images and corresponding natural language expressions. Despite recent advances in vision-language models, existing REC benchmarks cover limited reasoning scenarios and impose restrictive task settings, typically assuming that each expression maps to a unique object. To address these limitations, we introduce R$^2$EC, a reasoning-centric benchmark for open-world REC. R$^2$EC features three key advancements: (1) diverse reasoning scenarios including forged sample reasoning, artistic and sports understanding, visually intensive settings, and more; (2) variable target counts covering none-target, single-target, and multi-target scenarios; (3) flexible image inputs supporting single-image and multi-image inputs. Furthermore, as conventional metrics are insufficient for this generalized task setting, we propose Generalized Grounding Accuracy Metric (GGA), a unified metric for evaluating REC performance across diverse scenarios. Finally, we develop a progressive reasoning agent (ProRA), which decouples complex expressions into core semantics and sub-evidences via a three-stage Observation-Candidate Generation-Verification cascade, alleviating target omission and confusion between visually similar instances. Extensive experiments demonstrate that R$^2$EC substantially challenges existing models in complex reasoning scenarios, paving the way for reasoning-centric REC.

---


### 68. [Manifold Recrystallization: Phase Transitions, Geometric Barriers, and Capability Survival in Large Language Models](https://arxiv.org/abs/2612.17909)

**<font color=#1a73e8>作者：</font>** Mingming Hu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models acquire broad reasoning, knowledge, and safety capabilities during pre-training and are routinely adapted via supervised fine-tuning. However, beneath smoothly decreasing target loss, clean off-policy fine-tuning often triggers abrupt, irreversible drops in safety or math reasoning that persist even after 50,000 samples. Across Qwen2.5, Phi-3.5, and Llama-3.1 from 0.5B to 8B parameters under constant learning rates, we show that fine-tuning undergoes Manifold Recrystallization. Late-layer representations remain metastable initially, hit a critical fluctuation peak in local intrinsic dimension at $N^* \propto \eta^{-0.5}$, and abruptly rotate by $41^\circ$ to $61^\circ$ into a newly compressed subspace. Prior capability survival tracks subspace overlap $\cos^2\theta$: rotations below $58^\circ$ preserve GSM8K accuracy while eroding safety, whereas rotations beyond $60^\circ$ collapse reasoning, and low-rank LoRA suffers severe geometric frustration. Direct linear weight interpolation reveals a weight-flat, geometry-barrier landscape where the final 20% displacement causes up to a 50-point safety cliff at negligible loss gain. Simple barrier-aware retraction restores up to 50 points of safety at under 0.01 NLL cost, while an eight-prompt geometric probe warns 1,500 samples before behavioral collapse.

---


### 69. [Two-Stage Manifold Condensation and Re-Expansion: A Geometric Account of Emergence in Pre-Training](https://arxiv.org/abs/2612.17911)

**<font color=#1a73e8>作者：</font>** Mingming Hu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Pre-training loss in large language models improves smoothly with parameter count and data according to empirical scaling laws. However, downstream capabilities such as in-context learning often exhibit sharp scale thresholds, fueling debate over whether emergence reflects genuine internal restructuring or merely metric nonlinearity. We track representation geometry across six pure non-deduped Pythia models spanning a 100-fold parameter range from 70M to 6.9B and replicate our analysis on an independent pre-training family, AI2 OLMo-1B trained to 3.05 trillion Dolma tokens. We show that pre-training unfolds through two universal geometric stages: a top-down early condensation wave in which all scales collapse into a shared low-dimensional floor, followed by a scale-gated late-layer re-expansion. Small models remain frozen at the condensation floor and never acquire 3-shot in-context learning, whereas larger models re-expand in tight linear correspondence with emergent in-context learning ($R^2 = 0.984$) and standard HellaSwag accuracy ($R^2 = 0.974$). Fixed-width depth controls, matched-loss comparisons, effective-rank cross-checks, and OLMo-1B replication on HellaSwag and ARC-Easy confirm that two-stage manifold geometry underlies emergent scaling.

---


### 70. [ECS: Error-Clustered Steering for Post-Training Correction of Language Models](https://arxiv.org/abs/2612.17915)

**<font color=#1a73e8>作者：</font>** Na Li, Kaiyang Hu, Dunlu Peng  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Parameter-efficient fine-tuning (PEFT) adapts language models to downstream tasks at low cost, yet PEFT-adapted models can still retain systematic residual errors. Existing activation-steering methods often rely on a single global direction, which can obscure heterogeneous error patterns and limit correction on complex tasks. We propose ECS (Error-Clustered Steering), a low-cost post-training correction framework for PEFT-adapted language models. ECS further improves task performance after PEFT without retraining the base model or introducing additional trainable parameters. Experiments across classification and generation tasks indicate that ECS can provide additional gains after adaptation, particularly when residual errors exhibit heterogeneous structure.

---


### 71. [QuantEL: Quantization-Informed Activation Editing Localization for Hallucination Mitigation in Quantized LLMs](https://arxiv.org/abs/2612.17917)

**<font color=#1a73e8>作者：</font>** Tianbo Wang, Lingyan Meng, Yuqing Ma 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Despite the practical benefits of quantized large language models (LLMs) for resource-constrained deployment, they remain vulnerable to hallucinations due to quantization-induced information loss, posing serious reliability risks in real-world applications. Activation editing provides an effective and efficient solution for mitigating hallucinations. However, existing methods identify editable heads primarily based on probe accuracy, failing to account for quantization-induced degradation and thus struggling to prioritize the repair-critical heads in quantized LLMs. To address these limitations, we propose Quantization-informed Editing Localization (QuantEL) by integrating Degradation-Aware Head Selection (DHS) and Quant-Driven Degradation Compensation (QDC) to promote repair-critical head identification. Specifically, DHS estimates head-wise degradation from the discrepancy between full-precision and quantized probe scores to reassess the head editing value for selection. Subsequently, QDC further refines the estimation by modeling quantization-specific discrepancies from both the activation and weight perspectives. Extensive experiments on TruthfulQA demonstrate the efficacy of QuantEL, achieving up to 26.1\% improvement on the primary True*Info metric with minimal overhead.

---


### 72. [Dependency-Aware Propagation of Radiologist Corrections in Chest X-Ray Report Generation](https://arxiv.org/abs/2612.17921)

**<font color=#1a73e8>作者：</font>** Meilu Zhu, Hang Xu, Wenbo Lin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) increasingly draft chest radiograph reports that radiologists then correct. A correction, however, is useful only if it reaches every part of the report that depends on it: the impression, the recommendations and downstream documents. We study this problem, which we term correction propagation, and introduce RadRipple, a benchmark of five types of correction, each instantiated in a correct and an incorrect version from the same template. RadRipple follows every correction through the revised report, three follow-up documents and a final report, and scores each layer against pre-specified, radiologist-reviewed rules, using a large language model (LLM) judge validated per layer or, where it fails validation, blinded human raters. Across 836 held-out corrections and three open-weight VLMs, corrections reach the findings and the impression, but the recommendations miss 35-51% of required updates after management-changing omissions. Corrections that the image contradicts are accepted and propagated almost as readily as correct ones. To close this propagation gap, we propose DARE, a training-free, dependency-aware re-derivation of the dependent sections, which more than halves missed updates in all three models (to 13-25%) and significantly reduces them in four additional models. In contrast, image verification, a recently proposed remedy for sycophancy, raises selectivity to at most 0.10 while increasing missed updates, leaving selective acceptance an open problem. Without per-layer validation, the LLM judge would have overestimated propagation of comparison corrections to the recommendations fourfold. Code is available at this https URL.

---


### 73. [MinCPSD: Distillation of a Black-Box Model into a Thinking Model with Minimal Contrastive On-Policy Self-Distillation](https://arxiv.org/abs/2612.17933)

**<font color=#1a73e8>作者：</font>** Jiahui Li, Chenxu Zhang, Jin Lu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The strongest reasoning models are served as black boxes that expose neither token probabilities nor their chains of thought, so distilling them usually means fine-tuning a student on text it did not generate. For a student that already thinks step by step, off-policy imitation disrupts its reasoning process, whereas on-policy self-distillation (OPSD) conditions on a full solution that lies far from the student's own failed attempt. We propose MinCPSD, which turns the black-box teacher into a trajectory-level diagnostician. Reading a failed student chain, the teacher locates where reasoning derails (the earliest wrong step for a calculation error, or the earliest commitment to a dead-end approach for an approach error) and writes a few sentences of non-spoiling guidance. A frozen copy of the student conditioned on this guidance, calibrated against a same-problem placebo note to strip prompt-induced shifts, serves as the self-teacher on unguided rollouts. On AIME and HMMT problems where Qwen3-4B with thinking fails all four unforced runs, one round raises pass@4 from 2 (via forced answering) to 13 of 41 (6 to 14 for Qwen3-8B), while SFT collapses and full-solution OPSD reaches 5 and 11 of 41; further rounds reach up to 17 and 20 of 41, and MinCPSD leads in three of four LiveCodeBench settings. Code: this https URL

---


### 74. [Temporal Dynamics of Semantic Lenia: From Autoregressive Senescence in Large Language Models to Certified Positive-Entropy Invariant Subsystems](https://arxiv.org/abs/2612.17946)

**<font color=#1a73e8>作者：</font>** Yoshihiko Kayama, Kojiro Hata  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> During long-horizon LLM text generation with growing key-value (KV) contexts, decoding dynamics often degrade into repetition. Inspired by Lenia, Semantic Lenia steers logits via closed-loop unimodal feedback combining target attraction with an upper repulsive ceiling. We study its dynamics in three stages. First, in single-prompt runs up to 800 tokens on Llama-3.1-8B (FP16) and Llama-3.1-70B (4-bit NF4), normalized terminal attention entropy declined in 70B while both models showed intermittent Fisher sensitivity drops (autoregressive senescence). Repulsive ceilings delayed long-window 4-gram repetition by 3.0x-5.5x and lowered common-horizon median statistical inertia in 3/6 seed-42 comparisons, whereas excess repulsion caused alternation and late repeats persisted. Second, on a 3-role autonomous field decoupled from KV-cache growth, interval arithmetic certifies a chaotic horseshoe (topological entropy >= ln 2), whereas removing repulsion forces fixed-point convergence. Under fixed-context BF16 recurrence (16 seeds, two tasks), repulsion raised field perturbation growth and upper-tail twin separation without significantly raising late-mean separation; an exact real-valued coupled model certifies a compact forward-invariant subsystem with topological entropy >= ln 2. Third, a one-step heuristic reproduces the upward shift of required coupling strength in 70B and points to intermediate-layer residual control.

---


### 75. [FragBART: fragment-masked denoising for molecular generation with SAFE](https://arxiv.org/abs/2612.17958)

**<font color=#1a73e8>作者：</font>** Ajay MNV Penmatsa, Neerav Kaushal  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Chemical language models for molecular generation have largely relied on atom-level string representations, while fragment-aware models remain comparatively limited. Here we introduce FragBART, to our knowledge the first encoder-decoder molecular generator pretrained on Sequential Attachment-based Fragment Embedding (SAFE) strings using whole chemical fragments as the masking unit of a denoising objective. Across 75 models spanning 25 corruption settings, we show that unconditional generation depends critically on exposing the model to fully masked encoder inputs during training: without this exposure, raw Frechet ChemNet Distance (FCD) is 15- to 84-fold worse. Under a shared evaluation protocol, FragBART reproduces 61% fewer training molecules and yields 21% more genuinely novel molecules than a SAFE decoder-only model trained on identical data, with no detectable difference in raw FCD after correction for multiple comparisons. However, direct reconstruction experiments reveal that the fragment-level objective does not produce strong fragment-level competence. Withheld fragments are recovered only 5-19% of the time, approximately twice a cross-molecule permutation baseline, while complete molecules are almost never reconstructed and validity increases as more of the input is masked. These results indicate that fragment-masked denoising primarily learns a prior over whole molecules rather than a reliable fragment-infilling capability. More broadly, they show that a chemically meaningful denoising objective does not necessarily produce the chemically meaningful capability it appears to train.

---


### 76. [Distinguishing Public and Private Routes in Latent Planning](https://arxiv.org/abs/2612.17960)

**<font color=#1a73e8>作者：</font>** Anthony J. DeCostanzo, Jeffrey Seely, Lorenzo Fontolan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Interventions on a language model's internal state can change later output by changing an intermediate token that the model then reads. A future-token effect therefore does not establish that influence persists internally after the intermediate token is fixed. We introduce a six-cell intervention assay and a four-stage causal-validity ladder to distinguish this public route from private influence that survives token control. In occupation completion, planning nodes selected using noun-related criteria without requiring an article effect in Qwen3 4B-14B act predominantly through the generated article: under a policy conditioned on a/an, article-policy changes reproduce 82-94% of their pooled effect on the planned noun's first-token log probability. An attribution-selected feature set in Gemma 3 270M provides an extreme case: article replay reproduces the intervention's top noun on 20/20 held-out prompts, and restoring the baseline article rescues the baseline noun on 20/20. Private influence remains available: targeted patches move nouns with the article fixed in Gemma 3 270M-27B and Qwen3 8B-32B. A size-normalized assay finds greater private capacity at larger sizes without a consistent decline in public share. In constructed steering vectors, removing a small article-sensitive component largely removes the public shift while preserving private efficacy. Public effects factor into article-policy movement and the difference between continuation branches, explaining amplification near tested article decision boundaries. These results distinguish private capacity from the route an intervention uses and motivate replay, rescue, and fixed-output controls for claims about latent plans.

---


### 77. [Owl-AuraID 2.0: An Intelligent System for Scientific Understanding and Closed-Loop Instrumentation](https://arxiv.org/abs/2612.17965)

**<font color=#1a73e8>作者：</font>** Anqi Zou, Yu Wang, Ben Fei 等 26 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Scientific characterization relies heavily on expert operators to interpret intermediate measurements, adjust acquisition parameters, and coordinate complex instrument workflows. Although recent advances in multimodal foundation models and computer-use agents have enabled automated instrument operation, existing approaches often focus on predefined procedures or interface-level actions, with limited integration of scientific-data interpretation and adaptive acquisition decisions. To address these challenges, we present AuraID 2.0, a multimodal agentic framework for autonomous scientific characterization that integrates scientific-data understanding, parameter recommendation, workflow management, and instrument execution within a unified closed-loop architecture. By continuously interpreting acquired images and spectra, AuraID 2.0 evaluates measurement quality, identifies regions of interest, and dynamically determines subsequent acquisition actions through computer-use agents or programmatic instrument interfaces. The framework supports diverse characterization workflows, including scanning electron microscopy (SEM) target localization and focusing, micro-computed tomography (micro-CT) specimen centering, transmission electron microscopy (TEM/STEM) particle tracking and energy-dispersive X-ray spectroscopy (EDS) acquisition, and X-ray diffraction (XRD) analysis-guided rescanning. Representative experiments demonstrate the feasibility of integrating scientific interpretation with adaptive instrument control across heterogeneous characterization platforms. These results demonstrate the practical potential of transitioning scientific instrument automation from predefined execution toward data-driven, adaptive characterization, providing a foundation for more autonomous and transferable scientific experimentation.

---


### 78. [Removing Position Bias in Decision Models](https://arxiv.org/abs/2612.17970)

**<font color=#1a73e8>作者：</font>** Delip Rao, Chris Callison-Burch  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Decision models return a probability for each option in one forward pass, which makes them cheap judges and classifiers. On the 600 multiple-choice questions in the test split of the typed-decisions benchmark, cyclic shifts of the options changed about 10% to 41% of the answers of 4 of 5 deployed models. An accuracy measured at one ordering therefore need not hold at another, and removing the dependence by averaging over orderings takes dozens of passes per question. On attention-only transformers, scoring each option in its own masked branch of a shared prefix removes this dependence in one pass. In the hybrid model Qwen3.5, however, 3 of every 4 blocks are Gated DeltaNet (GDN) layers, whose recurrent state the attention mask does not reach. We introduce Rev, decision models fine-tuned from Qwen3.5. Rev places the options and questions of a request in one prefix trie but runs the GDN layers along each option's path from a fresh state, so in exact arithmetic no option's score depends on the others. We also ran Rev with the attention mask alone, an execution it was not trained under, and reordered only each question's own options. Counting the 400 multiple-choice questions that no other multiple-choice question precedes in the trie, the 4B model changed its answer on at least 189 and the 27B model on at least 126. That is about as often as matched-size models that read all options in one input, or more. With isolated GDN state, each Rev model changed 1 of those 400 answers. For the 4B model, the trie needed about 7 times fewer forward FLOPs than one input per option. With a canonical packing order and one nondeterministic kernel replaced, both Rev models returned bit-identical bf16 probabilities under every ordering on B200 GPUs with one software stack. Option-order invariance by construction is thus practical on hybrid architectures if prefix sharing also isolates the recurrent state.

---


### 79. [Probe-Free Structure-Preserving Secure Aggregation with Dual-Sided Error Feedback for Heterogeneous Federated LoRA](https://arxiv.org/abs/2612.17976)

**<font color=#1a73e8>作者：</font>** Shuai Wang, Zuobin Ying, Youliang Tian 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Single-invocation, fixed-width additive secure aggregation (SecAgg) imposes an observability boundary on heterogeneous-rank federated LoRA: which product-space updates can be measured linearly without exposing client ranks, and when can omitted directions re-enter the global adapter? Factor averaging incurs bilinear cross-client errors, pre-product masking leaves non-canceling cross-terms, two-stage sketches abort under inter-stage dropout, and oblique sketches amplify low-bit noise via pseudoinverses. We propose \method{}, pairing a static frozen-tail Common Function Origin (\cfodelta{}) with orthonormal tangent aggregation and dual-sided error feedback in one SecAgg call. Truncated-SVD alignment bounds sub- and equal-rank normal residuals by $O(H^2\eta_{\mathrm{loc}}^2)$ while super-rank slots admit first-order normal innovation. On regular rounds after bootstrap, clients upload orthonormal tangent projections at $1.00\times$ the rank-$k$ interface with unit fixed-basis perturbation gain ($\kappa{=}1.0$, zero inversion), while private normal caches and a server truncation buffer carry omitted directions across rounds. We prove full-participation conservation and partial-participation drift, a fixed-width linear observability bound ($\le k^2$ normal dimensions) with an unobservable kernel trajectory and conditional $L$-step release contraction, and conditional Riemannian tangent stationarity under idealized local SGD. Experiments on Qwen2.5-1.5B, OpenChat-3.5-7B, and native Flower \texttt{SecAgg+} verify competitive utility at lower SecAgg upload, matched $8$-bit accuracy at $61\%$ less upload than shrunk sketches, and stronger dropout resilience.

---


### 80. [C2F-GRPO: Coarse-to-Fine Prompt Exploration and Selective Trajectory Projection for Diverse Text-to-Image Generation](https://arxiv.org/abs/2612.17983)

**<font color=#1a73e8>作者：</font>** Ren Ohkubo, Yuto Shibata, Rintaro Yanagi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning-based post-training can improve human preference alignment in text-to-image models but may also concentrate the generation distribution on a narrow set of visual modes. While diversity-aware rewards aim to mitigate this issue, rewards computed from sampled images provide limited learning signals for visual modes that are rarely explored by the current policy. To address this limitation, we propose Coarse-to-Fine GRPO (C2F-GRPO), which expands exploration by replacing selected phrases in the original coarse prompts with more specific descriptions. C2F-GRPO selectively transfers the resulting trajectories to the original-prompt-conditioned policy through reward- and acceptance-rate-weighted forward-KL projection alongside Flow-GRPO updates. To reduce the risk of degrading preference alignment, two reward-based gates retain a fine-grained-prompt trajectory only if its original-prompt reward exceeds both the mean reward of Flow-GRPO rollouts and the reward of its corresponding original-prompt trajectory generated with matched sampling randomness. On Pick-a-Pic, C2F-GRPO improves both generation diversity and human preference alignment over pretrained Stable Diffusion 3.5 Medium. At representative settings, C2F-GRPO outperforms DiverseGRPO in CLIP Vendi (1.849 vs. 1.775), HPSv3 (9.911 vs. 8.852) and PickScore (0.858 vs. 0.854). These results suggest that selectively projecting trajectories discovered through coarse-to-fine prompt exploration can improve generation diversity while preserving human preference alignment without requiring prompt modification at inference time.

---


### 81. [RetroGraft: Verifier-Guided Multi-Scale Repair for LLM-Based Retrosynthesis Planning](https://arxiv.org/abs/2612.17986)

**<font color=#1a73e8>作者：</font>** Chang Liao, Yiping Ke, Ying Wei  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multistep retrosynthesis planning aims to identify feasible synthesis routes from target molecules to commercially available starting materials. Despite recent progress in planning with large language models (LLMs), direct route generation with general-purpose LLMs remains challenging because limited chemical grounding can yield impractical reactions or unresolved non-stock leaves. Executable verification separates reaction failures from stock-completion failures: repairing an ungrounded reaction can change downstream intermediates, whereas each non-stock leaf in a reaction-grounded route defines a localized completion target. RetroGraft operationalizes this distinction as a budgeted, verifier-gated multi-scale repair policy over one current route. The policy first uses verifier feedback for bounded complete-route revision, allowing reactions and intermediates to change jointly. At budget expiry, routes with reaction failures stop; otherwise, RetroGraft recursively completes non-stock leaves, grafts only verified subroutes, and rechecks the full route. Across four benchmarks, a single RetroGraft attempt is competitive with the strongest included single-attempt planners, while bounded test-time scaling achieves state-of-the-art success rates of 94.2% on Hard190 and 99.0% on Pistachio-hard. Beyond success rate, complementary evaluations favor RetroGraft routes over those from the evaluated LLM planners. On matched targets, ChemCensor assigns higher scores to RetroGraft than to two LLM-planner baselines, and in a blinded three-way comparison among RetroGraft, literature, and Retro* routes, an LLM judge prefers RetroGraft in 57.4% of decisive cases.

---


### 82. [CallDiff: How Shotgun Tool-Call Parsing Bypasses Whole-Turn Authorization](https://arxiv.org/abs/2612.17987)

**<font color=#1a73e8>作者：</font>** Kailun Xu  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Security-critical LLM agents authorize multi-call assistant turns atomically: if any proposed tool call is denied or malformed, nothing commits. This holds only if the gate receives every emitted call. Under Language-Theoretic Security (LangSec), LLM serving parsers practice shotgun parsing: interleaving wire extraction with partial declaration filtering (tool_indices) and per-block JSONDecodeError recovery, silently dropping undeclared or anomalous calls while forwarding an allowed companion with an empty audit. We call this call loss before authorization.
CallDiff traces proposals from raw model bytes through serving parsers to SQLite state and compliance audits. First, an AST audit of all 42 SGLang 0.5.23 detectors and an 11-parser matrix reveal five inconsistent security classes and a KeyError crash in this http URL under unknown-tool forwarding. Second, fixed-byte replay isolates the parser hop on 24/24 SGLang records (vLLM: 0/24), while token-boundary fuzzing finds 1,023/1,356 SGLang streaming divergences (Ollama: 58/58 invariant). Third, across 12 malformed and RFC 8259 duplicate-key cases, qwen25 fails open on up to 10/12 (7/12 with forwarding enabled) and hermes on up to 6/12; our Total Fail-Closed Recognizer achieves 0/12 fail-open commits, 4/4 benign writes, and 16/16 stream invariance. Fourth, live stream=True tests on Qwen2.5-7B-AWQ show the forwarding flag still commits 12/12 mixed prompts, whereas our patched streaming server cuts commits to 4/12 (0/8 emitted mixed turns). Finally, a 404-request live harm battery shows 24/24 irreversible commits ($p=1.2\times 10^{-7}$), blinded defenses (AUC 0.50, USD 1,104 out), and 6/6 false compliance passes--restored live (non-streaming) to AUC 1.00 and USD 0 by forwarding. Whole-turn authorization requires a total, fail-closed, declaration-independent recognizer.

---


### 83. [SplitFT: Device-Server Pipeline Parallelism for Heterogeneity-Aware Split Federated Fine-Tuning](https://arxiv.org/abs/2612.17989)

**<font color=#1a73e8>作者：</font>** Yunming Liao, Junhao Cheng, Hongli Xu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The resource and privacy constraints of edge devices make split federated fine-tuning a promising approach for adapting large language models (LLMs) to downstream tasks. In conventional approaches, devices perform forward propagation and upload features to the server, which completes the remaining forward/backward propagation and returns gradients for the device's next backward pass. This forward-backward dependency serializes device and server execution, increasing fine-tuning time. To address this challenge, we propose SplitFT, a split federated fine-tuning framework that allows pipeline parallelism by removing on-device backward propagation in fine-tuning. However, statistical heterogeneity skews feature distributions, while system heterogeneity leads to diverse generation rates that further amplify this skew. SplitFT adaptively adjusts the split layer to balance feature generation rates and employs feature patching to organize layer-specific features for effective fine-tuning. By jointly optimizing the model splitting strategy and progressive feature patching mechanism, SplitFT balances fine-tuning efficiency and model accuracy. Extensive experiments on a physical testbed of 80 NVIDIA Jetson devices show that SplitFT accelerates fine-tuning by 1.65x-2.98x and improves model accuracy by 1.9%-3.7% over baselines under heterogeneous scenarios.

---


### 84. [Policy Placement and Evidence Access in Multi-Agent EHR Workflows](https://arxiv.org/abs/2612.17996)

**<font color=#1a73e8>作者：</font>** Xinkai Chen, Xiaoyu Sun  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-agent electronic health record (EHR) systems often split chart reading, ordering, and review among agents, so the agent applying a write policy may lack the evidence needed. Using MedAgentBench, we evaluate a multi-agent pipeline with Claude Haiku 5.5 on 60 duplicate-medication tasks, 60 duplicate-HbA1c tasks, and 150 benchmark write tasks. We vary which agents receive the policy and what information is passed to the writer and verifier. In all 165 traced runs that placed a duplicate medication order, no agent retrieved the prior order. When either the writer or the verifier received the patient's medication order history, the Haiku pipeline stopped all duplicates and placed all valid orders. Model API cost was $0.0013-0.0021 per task. A verifier without the order list triggered additional searches that often failed to complete within the action limit, leaving about 12 out of 30 valid orders unplaced per run and raising model API cost to about 13 times that of the summary handoff without a verifier. The duplicate-HbA1c study showed a similar pattern, although a verifier without direct access to the results also stopped all duplicates and lost almost no valid orders. With Claude Sonnet 5.5, the pipeline reproduced the medication-order findings and, without a verifier, stopped more duplicate HbA1c tests than Haiku. On the 150 benchmark write tasks, adding final-answer review raised the pipeline's score from 81.7 to 91.3 of 150, approaching the 95.3 achieved by a single agent with an auditor, with Claude Opus 5.5 as the reviewer in both systems.

---


### 85. [Logits Don't Lie: Simple Supervision Rapidly Calibrates Reasoning Models](https://arxiv.org/abs/2612.18000)

**<font color=#1a73e8>作者：</font>** Anirudh Chari, Anton Levonian, Joseph Ortega  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Despite great advances in the reasoning capabilities of large language models (LLMs), even highly accurate models can give confidently wrong answers, making them unreliable for consequential decision-making. State-of-the-art approaches to confidence calibration in reasoning models, such as reinforcement learning with calibration rewards (RLCR), train the LLM to reason about its own uncertainty in natural language and output a numerical confidence score. Hypothesizing that probabilistic reasoning in natural language is a costly learning target, we instead turn to next-token probabilities as a direct, differentiable signal for confidence estimation. We introduce lie-detector supervised fine-tuning (LD-SFT), which learns a confidence readout from next-token probabilities using graded answers. When evaluated against RLCR on BoolQ, LogiQA 2.0, and HotpotQA-Modified using Qwen3.5-2B, LD-SFT consistently yields lower held-out Brier scores and comparable answer accuracy, while providing a 4.5-20.2$\times$ reduction in training GPU-hours and a 7.8-24.5$\times$ reduction in generated training tokens. When applied after group relative policy optimization (GRPO), LD-SFT also significantly improves confidence estimates while preserving the frozen model's reasoning and answers exactly.

---


### 86. [Self-Awareness in Frontier Language Models](https://arxiv.org/abs/2612.18003)

**<font color=#1a73e8>作者：</font>** Pengrui Han, Peiyang Song, Xueqiang Xu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A model that can predict its own behavior can help users decide when to rely on it and help researchers monitor its behavior. Prior work has studied self-prediction on a limited amount of individual tasks using fixed datasets, limiting the generality of any finding derived and of measurement framework itself. We argue that this form of self-awareness should be a top-level dimension of model evaluation, parallel to, for example, robustness and generalization. We introduce the Self-Awareness Index, a scalable framework that measures the alignment between a model's predictions and observed behavior. It requires no reference answers and can be seamlessly generalized to new behaviors, tasks, and models. We evaluate 18 frontier models on five behavioral categories using 12 datasets spanning six general task domains, measuring accuracy, discrimination, and privilege. Our evaluation reveals three core patterns. First, models often predict the direction of differences in their behavior across questions even when their numerical predictions are inaccurate. Second, results on a single task vary substantially, but a stable ordering of models emerges once tasks and behaviors are combined. Third, models that predict these differences well for one behavior tend to do so for the others, suggesting a general component of self-awareness.

---


### 87. [Ontology-Driven Agents for Industrial Asset Operations](https://arxiv.org/abs/2612.18004)

**<font color=#1a73e8>作者：</font>** Z. Zhang, Y. Liu, H. Chen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents for industrial asset operations must reason jointly over equipment hierarchies, high-frequency sensor telemetry, failure-mode mappings, and maintenance histories. When operational records remain fragmented behind flat tool interfaces and intermediate results pass across steps as unstructured text, agents can retrieve measurements from an identically named sensor on the wrong asset or lose track of the requested time interval. Without explicit asset and temporal bindings, multi-agent coordination alone does not prevent cross-step context loss and can amplify handoff errors on multi-domain tasks.
We present an ontology-driven agent architecture that preserves explicit asset and temporal references across tool calls and specialist handoffs. It pairs the In-Situ Spatiotemporal Ontology (ISTO)---which links typed assets, failure and maintenance relations, and entity-owned telemetry streams within isolated workspaces (enclosures)---with SEELE, a task-aware orchestration runtime that queries this representation through asset- and time-scoped domain skills across direct specialist execution, dynamic collaboration, and predefined workflows. Evaluated on read-only scenarios from IBM AssetOpsBench, introducing ISTO enables even a single agent to outperform multi-agent baselines over flat tool interfaces, while the full architecture achieves a 98.72% data retrieval pass rate and 93.59% overall answer correctness, substantially improving reliability across multi-step industrial diagnostics.

---


### 88. [Sample-Wise Optimisation Geometry for Discovering Domain Specialists Around Pretrained Models](https://arxiv.org/abs/2612.18021)

**<font color=#1a73e8>作者：</font>** Anshul Thakur, Pramit Saha, Soheila Molaei 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Adapting pretrained models to specialised tasks typically relies on fine-tuning or post-training, while recent alternatives explore local weight perturbations to discover task-specific variants. However, such exploration is largely unguided, requiring extensive candidate evaluation and costly inference-time ensembles. We propose Sample-Wise Optimisation Geometry for Specialist Discovery (SWOGS), which reframes local model adaptation as a geometry-guided specialist discovery problem. By analysing sample-wise gradients at a pretrained anchor, SWOGS identifies recurring modes of local specialisation, quantises them into data-supported perturbation directions, and selects compact specialist sets using held-out data. This replaces random neighbourhood exploration with targeted discovery informed by downstream loss geometry. We evaluate SWOGS across 44 medical VQA datasets spanning eight imaging modalities and five vision-language models, alongside 12 additional benchmarks covering open-ended medical QA, radiology report generation, general visual reasoning, and text-only mathematics. SWOGS consistently outperforms unguided perturbation baselines, with controlled ablations demonstrating the importance of geometric mode discovery. On Qwen2-VL-2B, SWOGS achieves a mean accuracy improvement of 6.94% over Neural Thickets with an 11.3x reduction in discovery time. These findings establish sample-wise loss geometry as an effective basis for specialist discovery across diverse tasks and architectures.

---


### 89. [Budget-Distribution Reinforcement Learning (BDRL)](https://arxiv.org/abs/2612.18022)

**<font color=#1a73e8>作者：</font>** Xiaomin Li, Aakash Goel, Shengjie Ma 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning from verifiable rewards (RLVR) typically optimizes single-attempt success (pass@1) or likelihood-inspired objectives, yet deployed systems often draw several samples per prompt, and the number varies across requests. We introduce Budget-Distribution Reinforcement Learning (BDRL), which trains for expected success under a specified distribution over test-time sampling budgets. The resulting policy gradient reweights each prompt by its success probability: larger budgets shift learning signal toward hard prompts. BDRL recovers expected-reward RL, fixed-budget pass@k optimization, and the truncated maximum-likelihood objective of MaxRL as special cases, and admits an approximate plug-in implementation for existing RLVR pipelines. We compare BDRL with GRPO and MaxRL on mathematical reasoning (SmolLM2-360M, Qwen3-1.7B, Qwen3-4B; nine model-benchmark pairs) and code generation (Qwen3.5-9B on LiveCodeBench). GRPO improves pass@1 in all nine mathematics pairs but solves fewer problems than the starting model at the largest evaluated budget. In seven pairs, at least one fixed-budget BDRL policy improves pass@1 without this loss of coverage. On Qwen3-4B BeyondAIME, for example, GRPO raises pass@1 from 4.0% to 9.4% but lowers pass@4096 from 65.0% to 55.0%, whereas BDRL-K8 reaches a similar pass@1 (9.6%) while raising pass@4096 to 83.0%. In code generation, the budget distribution acts as a dial: a small-budget mixture (1/2/5) attains the highest pass@1 (46.0%), while a larger-budget mixture (8/16/32) trades 4.8 points of pass@1 for 5.3 points of pass@128. Training on the evaluation budget distribution does not consistently maximize expected success under it, so the training budget distribution is best treated as a tunable design choice in RL post-training.

---


### 90. [OmniSAR: A Unified Dataset and Benchmark for Few-Shot SAR Image Classification](https://arxiv.org/abs/2612.18029)

**<font color=#1a73e8>作者：</font>** Jiyao Qin, Qiwei Ma, Junjie Zhu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Few-shot learning (FSL) offers a way to recognize new categories and adapt to new imaging conditions with only a few labeled examples. However, its development for synthetic aperture radar (SAR) image classification has been significantly limited by the absence of unified, publicly available, and large-scale datasets and benchmarks. According to the previous studies, existing datasets were developed for different target types and tasks, with inconsistent category definitions and evaluation protocols. To fill this gap, we introduce OmniSAR, a dataset comprising 287,190 images from 13 SAR sources, covering 103 fine-grained categories of aircraft, ships, vehicles, and ground objects. These categories are organized into a three-level taxonomy. We assess the value of OmniSAR by evaluating 22 representative methods based on convolutional neural networks (CNNs), pretrained vision transformers (ViTs), and vision-language models under six experimental settings. These settings cover novel-category recognition and transfer across semantic groups, sensors, and radar bands. The experiments indicate that SAR-trained CNNs provide strong baselines, while learned feature separation varies markedly across band settings. Pretrained ViTs are sensitive to support-set size. Class-name text offers no consistent accuracy gains in the evaluated CLIP adaptation methods. We hope that the diversity of OmniSAR and its benchmarks will support further research on few-shot SAR image classification. Code will be released at this https URL.

---


### 91. [MalAgent: Explainable Fileless Malware Detection Without Labeled Training Data](https://arxiv.org/abs/2612.18032)

**<font color=#1a73e8>作者：</font>** Nguyen Khanh Son, Barbara Carminati, Elena Ferrari  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Fileless malware executes in memory by leveraging legitimate binaries, making it mostly invisible to traditional signature-based detection tools. Recent work focuses on applying machine learning to detect fileless malware through system behavioral events and achieves strong performance, but at the cost of requiring a large amount of labeled training data. As fileless malware continues to evolve, collecting and labeling samples remains costly and difficult to scale. To address this challenge, we present MalAgent, an agentic framework for fileless malware detection on Windows systems that requires no labeled data for initial deployment. MalAgent employs a collaborative multi-agent architecture enhanced with Retrieval-Augmented Generation (RAG), enabling behavioral summarization of event logs, threat classification, evidence-based verdict verification, and continuous improvement through human feedback. By leveraging the MITRE ATT&CK knowledge base, the RAG component incorporates real-world threat intelligence to support grounded and explainable detection decisions. Evaluated across three datasets, MalAgent achieves competitive performance against state-of-the-art methods in few-shot settings and demonstrates its ability to detect previously unseen fileless malware families.

---


### 92. [Context-Guided Churn Prediction: Explainable Farmer Engagement in Agricultural Chatbots](https://arxiv.org/abs/2612.18038)

**<font color=#1a73e8>作者：</font>** Yuchen Dou, Modhumonty Das, Jona Repishti 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM-powered chatbots are increasingly critical for smallholder farmers, yet face severe user churn limiting their long-term impact. In collaboration with Digital Green, whose FarmerChat serves over 830,000 farmers, we address churn prediction in a domain with sparse histories, task-oriented dialogue, and limited digital literacy. We introduce Context-Guided Churn Prediction (CGCP), a hybrid framework fusing behavioral analytics with LLM-instructed signals that significantly outperforms strong baselines. We further conduct a pilot evaluation with diverse stakeholders using interpretable explanations, reporting quantitative and qualitative findings. CGCP is projected to retain 14,200 additional farmers or prevent 50,000 false positive alerts annually.

---


### 93. [ScoreLens: Unified Image Scoring via Domain Conditioning](https://arxiv.org/abs/2612.18041)

**<font color=#1a73e8>作者：</font>** Haotian Lei, RuiZhe Jiang, Kaixuan Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image scoring predicts how people judge a photograph's aesthetic appeal or technical quality. Ratings from different datasets reflect different criteria, yet training a specialist for each dataset requires a separate set of weights. We introduce ScoreLens, which adds a learned domain vector to the input of a visual encoder and shares one scoring head across datasets. Built from the visual branch of a pretrained vision-language model, the 357.6M-parameter scorer comes within 0.003 in Spearman rank correlation of the corresponding specialist on each of six benchmarks. A single checkpoint leads on four benchmarks. We design a domain-conditioned distillation method for ScoreLens-Edge, an 11.43M-parameter student. ScoreLens-Edge covers all six domains with one checkpoint and performs on par with separately fine-tuned 8.2B-parameter Q-Align models in mean PLCC. Code will be released at this https URL.

---


### 94. [RefCompiler: Compiling Declarative Specifications over Opaque Data References for Tool-Augmented LLM Agents](https://arxiv.org/abs/2612.18054)

**<font color=#1a73e8>作者：</font>** Xiangcheng Zhan, Zile Chen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Tool-augmented large language model (LLM) agents increasingly query structured tabular databases to generate interactive visualizations and analytical reports. However, achieving faithful data-bound artifact synthesis remains difficult because existing pipelines either copy raw tables through the token stream or execute unconstrained code in privileged containers. We propose RefCompiler, a reference-mediated compilation framework that enables exact, sandbox-free artifact synthesis over opaque data handles at constant prompt complexity in row count. Specifically, tool outputs remain in a session-scoped store behind unguessable handles exposing only compact column-schema digests, while the model authors declarative specifications and derivations in a total columnar language. An in-process compiler resolves authoring errors via privacy-preserving source-mapped diagnostics and lowers verified specifications one-way into target renderers without returning cell payloads to the model. Across multi-domain benchmarks and four LLM tiers, RefCompiler attains 97.9% exact numerical fidelity with zero transcription drift, cuts context tokens by up to 99.3%, and prevents cell-level prompt injection without container overhead.

---


### 95. [CamoPoint: Learning Mask-Aware Corrective Point Prompting for Camouflaged Object Detection](https://arxiv.org/abs/2612.18055)

**<font color=#1a73e8>作者：</font>** Yanfeng Liu, Qiwei Ma, Quanlin Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Camouflaged object detection (COD) requires segmenting objects that closely resemble their surroundings. Although point prompts can localize a camouflaged object, the resulting mask may still omit foreground regions or include nearby background. This motivates learning corrective point prompts conditioned on the current mask. We propose CamoPoint, a framework that trains a multimodal large language model (MLLM) to generate initial and mask-aware corrective point prompts for a frozen SAM2 segmenter. In inference, initial points guide SAM2 to produce a mask. The MLLM then inspects the image and mask, choosing to stop or generate corrective points for refinement by SAM2. For training, we construct CamoPoint5K by filtering teacher-generated point prompts according to the segmentation quality of their induced masks. Supervised fine-tuning (SFT) initializes discovery, followed by two reinforcement learning (RL) stages: (1) the first stage optimizes the discovery policy to generate more effective initial prompts; (2) the second stage optimizes the mask-aware inspection policy that observes the original image and the current mask to generate corrective prompts. The inspection objective combines signed IoU improvement with rewards for placing positive points in missed foreground and negative points in falsely included background. Experiments on three COD benchmarks show that CamoPoint outperforms the evaluated MLLM-SAM baselines and most of the compared dedicated COD networks, while ECSSD and VIAC evaluations demonstrate transfer to salient object detection and visible-infrared COD without additional training.

---


### 96. [Gleaner: A Searchable Catalogue of What a Large AI-Written Proof Leaves Behind](https://arxiv.org/abs/2612.18066)

**<font color=#1a73e8>作者：</font>** Keyao Shen, Junzhe Shi, Yuan Gan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence (AI) systems can now produce mathematical proofs millions of lines long, consuming substantial computational resources and energy. When the knowledge generated along the way remains inaccessible, future research risks wasting energy by repeating work that has already been done. The proof of the Riemann Hypothesis released in November 2026, written as code that the program Lean checks, illustrates this challenge: its first release contains 17.4 million lines and about 825,000 theorems, without source comments or a searchable index. We estimate that producing it used up to the annual electricity of about 160 US households. We introduce Gleaner, an open-source framework and release procedure that turns large AI-generated formal artifacts into searchable catalogues. Gleaner combines dependency analysis, the proof checker and language models to record what each theorem states, what its reuse requires, whether existing mathematical libraries already have it, and which applied fields rely on it. Releasers run it once; researchers and their AI assistants search the catalogue and reuse theorems with their proofs. Applied to the Riemann Hypothesis proof, Gleaner catalogues over 81,000 theorems, most of which can be taken out with their proofs. For the facts that 30 applied fields rely on, it reports whether the proof holds each one, and it finds some stated in full, such as Hadamard's inequality, used in post-quantum cryptography. With the catalogue, AI agents find most of the theorems they are asked for, more often than from the source with a search tool. By making knowledge recovery part of releasing AI-generated research, Gleaner aims to reduce redundant computation and turn individual scientific discoveries into cumulative knowledge for human researchers and future AI systems.

---


### 97. [ViRAN: Coordinating Task-Aware Video Delivery and RAN Capacity Control](https://arxiv.org/abs/2612.18067)

**<font color=#1a73e8>作者：</font>** Zhaoyang Li, Zihan Chen, Qianqian Yang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Emerging applications such as edge-assisted perception, remote inspection, and human-robot collaboration require video evidence tailored to specific tasks. Although task-aware video processing can reduce transmission volume, payload size alone does not reveal which portions of a transfer are sufficient for task completion or when additional radio capacity can be released. To address these limitations, we propose ViRAN, a video communication system that connects task-aware content selection with radio access network (RAN) capacity control through explicit evidence delivery requirements. For videos available before transmission, a vision-language agent identifies task-relevant objects and selectively preserves surrounding scene context under a byte budget. An evidence-aware controller combines application-provided requirements with transmission progress and network measurements to coordinate cell activation, deactivation, and background-UE handovers. Experiments on 80 MeViS requests, all judged satisfied by the receiver-side VLM using full videos, show that ViRAN reduces the encoded video size by 68.04% while maintaining a task satisfaction rate of 91.25%. On a physical two-cell 5G testbed, ViRAN achieves 86.25% task satisfaction under a 2.5 s single-cell delivery deadline and reduces mean burst latency by 58.1% relative to full-video transmission. In dual-cell experiments under a 3.6 s delivery deadline, ViRAN improves task satisfaction by 67.50 percentage points over full-video transmission with byte-based capacity control, without activating the capacity cell.

---


### 98. [PivotDraft: Redrafting Beyond the First Tree in Speculative Decoding](https://arxiv.org/abs/2612.18073)

**<font color=#1a73e8>作者：</font>** Lingxiao Fu, Tianci Meng, Wenji Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Under a fixed verification budget, tree-based speculative decoding trades branching width against path depth, limiting the target model to one bonus token once verification reaches a leaf. Previewing a draft tree with an intermediate proxy identifies a promising path, yet pruning existing branches cannot add tokens beyond its leaves, while redrafting within the round risks duplicate prefix-cache overhead and cascading rejections from proxy errors. To address these challenges, we introduce PivotDraft, which adds a shared-cache FP8 preview-and-redraft stage before single-pass BF16 verification. Reading the target's confirmed BF16 KV cache directly, the FP8 proxy traces a provisional trunk and predicts an in-tree or off-tree endpoint, from which the parallel block drafter expands a continuation subtree. Across five datasets (HumanEval, MBPP, GSM8K, MATH-500, and Stanford Alpaca) on Qwen3-4B and Qwen3-8B under greedy decoding and temperature-one sampling, PivotDraft raises mean acceptance length to 16.75-19.57 tokens with exact token-level equivalence to the same-width BF16 reference, achieving 7.54-13.07x end-to-end speedup over BF16 autoregressive decoding and outperforming the fastest tuned direct trees by 9.28%-13.87%.

---


### 99. [CAMEL Framework: A Comprehensive Framework for Scaling Agent Systems and Applications](https://arxiv.org/abs/2612.18082)

**<font color=#1a73e8>作者：</font>** CAMEL-AI.org, Guohao Li, Wendong Fan 等 100 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> While research on multi-agent systems has shown their potential to handle increasingly complex tasks, we aim to provide a research infrastructure for finding the scaling laws of agents, which we hypothesize emerge from scaling the number of agents, environments, and evolution. Guided by this, we propose CAMEL, a multi-agent framework built on four core principles: evolvability, scalability, statefulness, and code-as-prompt. It provides a suite of plug-and-play modular components, with interfaces designed for both autonomous coding agents and human developers. We empirically evaluate the framework on 30+ benchmarks and applications across several domains, demonstrating its generality and effectiveness. CAMEL is open-sourced under the Apache-2.0 license and has received over 18,000 stars and 2,200 forks.

---


### 100. [CyberPlayground: A Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery](https://arxiv.org/abs/2612.18102)

**<font color=#1a73e8>作者：</font>** Yiyang Chen, Longfei Chen, Junjie Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> LLM agents are increasingly used to audit software repositories, yet benchmarking agentic vulnerability discovery is limited by its data sources: evaluations on known CVEs risk pre-training contamination, and existing synthetic corpora often lack realism. More fundamentally, with inflexible designs and outcome-only evaluation, prior benchmarks mostly reveal which models find more vulnerabilities, while providing limited insight into why auditing agents find some and miss others. We introduce CyberPlayground, a controllable, realistic, and challenging benchmark to systematically evaluate repository-level agentic vulnerability discovery. CyberPlayground comprises 178 audit tasks and 501 synthesized vulnerabilities across 90 real-world open-source projects. Rather than transplanting known CVEs, which is constrained by their limited portability and fixed patterns, CyberPlayground synthesizes novel vulnerabilities, from local flaws to project-level flaws that require agents to connect clues scattered across the codebase, and systematically verifies their realism. This synthesis offers considerable flexibility in where vulnerabilities reside, what patterns they exhibit, and how coexisting ones interact, enabling us to curate a multi-dimensional benchmark to analyze how each of these factors shapes agentic auditing behavior. Evaluating 9 frontier models on CyberPlayground shows that it remains unsaturated, with even the strongest model scoring only 61.7% verified recall. Our multi-dimensional analysis exposes key structural bottlenecks across exploration scaling, vulnerability identification, and audit exhaustiveness, revealing that current agentic auditing paradigms still leave substantial model capability untapped.

---


> [!TIP]
> 当前位于：**51-100**（第 2/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-207](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
