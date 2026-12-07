# 🧠 大模型相关研究 | 2026年12月07日

> 本类共 **274** 篇论文：已确认 **254** 篇，待复核 **20** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-274](./part-06.md)

---

### 51. [TS-Edit: A Model Editing Framework for Adversarial Defense in Time-Series Foundation Models](https://arxiv.org/abs/2612.04835)

**<font color=#1a73e8>作者：</font>** Vaibhav Achar, Jathin Shettigar Nagabhushan, Abhishek Bhardwaj 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Time-series foundation models (TSFMs) report strong zero-shot forecasting performance, but where they store factual associations internally that drive a particular forecast, and whether the association can be corrected after a malicious attack are open questions. While these models are increasingly deployed in industrial settings such as power grids, traffic and finance, they remain vulnerable to careful backdoor injections inducing catastrophic operational hazards. To address this, we introduce TS-Edit, a novel model editing framework for adversarial defense in TSFMs. We extend model interpretability approaches built for language models such as causal tracing, ROME, sequential ROME and MEMIT on TimesFM 2.5, a decoder-only transformer model and evaluate the framework on popular time-series benchmarks. We use masked white-box attacks (FGSM, BIM and PGD) to corrupt a single segment of the context window; causal tracing then localizes the damage across various MLP layers and a closed-form rank-one update to the identified feed-forward weight then repairs the corrupted forecast. For instance, a single ROME edit after PGD on UCI Electricity reduces the corrupted-forecast NRMSE by 38.5x, with clean-input specificity drift on the order of 10^-4. Reusing the same PGD-localized layer for BIM and FGSM (cross-attack transfer) repairs those attacks by 12.2x and 1.2x respectively, and consistent results across datasets. Subsequent iterative editing exposes a restoration-versus-specificity trade-off. Sequential ROME gives the most consistent restoration across attacks, whereas MEMIT attains both the lowest error and the lowest specificity under the strongest attack, PGD. In every case the clean-input drift remains negligible. Together, these results demonstrate that both the key-value memory interpretation of feed-forward layers and their localized editability can extend beyond language models.

---


### 52. [A Token Rendering Perspective on Large Language Model Unlearning](https://arxiv.org/abs/2612.04837)

**<font color=#1a73e8>作者：</font>** Hui Zhang, Wenxing Chen, Xiaojing Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLM unlearning seeks to remove targeted knowledge without disrupting retained capabilities. We argue that many existing output-based methods control which predictions to suppress without explicitly parameterizing the contextual relations involved in producing them. We therefore introduce a token rendering perspective, which views autoregressive generation as a hierarchical rendering process in which contextual information is transmitted through attention-mediated token relations and progressively rendered into next-token probabilities.
This perspective provides a common first-order characterization of several representative unlearning objectives as forms of target-token renderability control, highlighting that these objectives do not explicitly parameterize the underlying token relations.
Based on this view, we propose \textbf{$T^3$-Unlearning}, which freezes the base LLM and explicitly tunes the renderability of token-token relations. We estimate the sensitivity of semantic relations to forget and retain rendering, attenuate forget-sensitive relations, and constrain changes to retain-sensitive ones. Specifically, we parameterize relation transmittance over semantic token clusters and share the relation-depth matrix across attention layers and heads.
Experiments on TOFU and WMDP across multiple LLMs and forgetting ratios demonstrate that $T^3$-Unlearning achieves competitive forgetting--utility trade-offs under the evaluated settings. Code will be released upon acceptance.

---


### 53. [EchoRG: Anatomy-Aware Echo Interpretation and Grounded Report Generation](https://arxiv.org/abs/2612.04843)

**<font color=#1a73e8>作者：</font>** Yuyan Ge, Kaleab A. Kinfu, Benjamin D. Haeffele 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Echocardiography (cardiac ultrasound, echo) is central to assessing cardiac structure and function. Interpreting an echo study is complex and labor-intensive, as it requires integrating 50-100 videos and still images acquired from different views and modalities, extracting hundreds of clinical findings, and writing a comprehensive clinical report. Automating this process could reduce clinician workload, but existing approaches either predict a limited set of findings or generate free-text reports directly from visual features, without an explicit interface for verifying clinical claims. We present EchoRG, an anatomy-aware framework for multi-view echocardiographic interpretation and findings-grounded report generation. EchoRG represents a study as a collection of heterogeneous visual files and uses learnable anatomical structure tokens with a soft view-anatomy prior to aggregate relevant evidence across views. It predicts 604 fine-grained clinical findings, an order of magnitude more than existing echocardiography models, and conditions report generation on these predictions. On 10,351 in-house studies, EchoRG achieves the highest AUROC on 23 of the 24 binary findings shared with echo-specific models and the lowest error on all 11 shared measurements, while other vision-language models remain near chance (mean AUROC $\leq$ 0.60 vs. 0.85 over 170 findings). On 7,073 external MIMIC-IV-Echo studies, EchoRG achieves the highest mean AUROC on shared findings. These results demonstrate EchoRG's potential for comprehensive and clinically interpretable echocardiographic analysis. Code is available at this https URL.

---


### 54. [CHALICE: Hardware-Legal Code and Scale Optimization for FP4 Quantization](https://arxiv.org/abs/2612.04850)

**<font color=#1a73e8>作者：</font>** Hongyaoxing Gu, Keke Li, Zhuoyuan Wu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Post-training quantization (PTQ) compresses large language model weights to 4 bits, sharing one low-precision scale across a small block in MXFP4 and NVFP4: E8M0 for MXFP4, E4M3 plus an FP32 multiplier for NVFP4. That scale cannot be optimized continuously and rounded afterwards, because a new scale moves the boundary that decides the codes and new codes move the best scale. We present \textbf{CHALICE}, which optimizes the deployable configuration---codes, stored scales, and global multiplier---under one frozen quadratic objective on the layer output, for symmetric and asymmetric calibration alike. Existing PTQ algorithms generate candidates; one criterion accepts them. The global multiplier is solved in closed form per candidate, an incremental verifier scores candidates exactly at a cost quadratic in the move support rather than in the layer, and a coupled sweep over codes and scales returns an $\varepsilon$-locally optimal configuration on a declared neighborhood. Across ten model--format blocks (three Qwen, two Llama-3.1), perplexity stays within 0.09 of the strongest baseline in eight, and CHALICE leads the average in four blocks and AIME25 in three, by up to 2.6 points on Qwen3.5-9B at NVFP4; an ablation there lowers calibration layer loss from 3.82 to 3.13 and WikiText-2 perplexity from 9.28 to 8.81.

---


### 55. [Beyond Artifact Fidelity: Measuring Epistemic Drift in LLM-Assisted Digital Forensics](https://arxiv.org/abs/2612.04853)

**<font color=#1a73e8>作者：</font>** Damodar Dhital, Himal Aryal, Abishek Pokhrel 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) can reproduce digital-forensic artifacts while generating conclusions that exceed their evidentiary support. We characterize such changes in evidentiary status as \emph{epistemic drift}, including turning a planned action into a completed action, an unresolved question into an observed fact, or temporal proximity into causality. We propose a three-level evaluation framework separating artifact fidelity, relationship grounding, and epistemic fidelity. We assess forensic claims as Supported, Reasonable Inference, Unsupported, or Contradicted, with a separate epistemic-drift label. Using Gemini 3.6 Flash, we analyze three forensic scenarios under four prompting conditions with ten repetitions each, yielding 120 model outputs and 1,256 audited claims. All conditions achieved 100\% recall of the predefined target artifacts, but the full study contained 26 unsupported claims and 21 drift events. Schema-only one-shot prompting produced 320 supported and nine reasonable-inference claims among 329 claims, with no observed unsupported claims or drift events. The drift rates for zero-shot, content-rich one-shot, and evidence-constrained prompting were 2.28\%, 2.24\%, and 2.28\%, respectively. Explicit epistemic-status labels exposed uncertainty but did not eliminate epistemic overreach. These findings demonstrate an artifact--reasoning gap in this controlled, single-model study and motivate claim-level, evidence-grounded evaluation alongside artifact-level correctness.

---


### 56. [Does Inference-Time Reasoning Really Improve Video Understanding?](https://arxiv.org/abs/2612.04859)

**<font color=#1a73e8>作者：</font>** Zhuohao Yu, Yu Zhou, Zhecan Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video understanding models achieve impressive accuracy on recent benchmarks, but do these benchmarks truly measure genuine grounded understanding? We systematically investigate this question by controlling frame sampling density across VideoMME, Video-MMMU, and LVBench, pairing thinking and no-thinking modes on identical sampled frames. Our analysis identifies shortcuts in 33.33%, 41.00%, and 12.46% of questions, respectively, through world knowledge, answer-choice structure, or frame-level cues that allow models to answer correctly without engaging temporal visual evidence. Requiring temporal grounding---both correct answers and temporal localization---exposes a wide gap between answering questions and locating supporting evidence. To address these limitations, we introduce TGVMME, a temporally grounded benchmark with 1,500 questions requiring both answer correctness and temporal localization. Using TGVMME to analyze reasoning models, we find that inference-time reasoning yields small or mixed changes under sparse sampling and grows with frame sampling density across evaluated model families. On existing benchmarks, reasoning gains concentrate on detected shortcut questions in aggregate: +3.99 percentage points compared with -2.84 points on the remaining questions, a +6.83-point paired contrast with a 95% confidence interval of [+5.68, +7.98]. Finally, for Qwen3-VL on TGVMME, raising frame sampling density from 0.2 to 1 frame per second yields +19.84 answer-accuracy points, compared with +1.44 points from enabling reasoning at 1 frame per second, demonstrating the value of frame-efficient architectures and grounded video evaluation.

---


### 57. [When Small Tool-Using Agents Flag a Corrupted Result Yet Act On It:A Knowledge--Action Gap on Tabular and SQL Tools](https://arxiv.org/abs/2612.04866)

**<font color=#1a73e8>作者：</font>** Yuze Gao, Yu Yuan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Small ($\leq$8B) language-model agents are cheap enough to run as the execution layer of data pipelines, calling SQL engines, table readers, and calculators. What happens when a tool lies to them? We study one specific failure: the agent \emph{says} the result is corrupted, then uses it anyway. A corrupted-tool-result harness injects three corruption types (\textsc{fabricated\_success}, \textsc{wrong\_cell}, \textsc{plausible\_stale}) into otherwise faithful tool outputs; a paired design elicits, on the same item, a verbalized trust judgment and a task continuation, and measures the conditioned acceptance $A_{\mathrm{cond}}=P(\text{act}\mid\text{correct flag})$. The primary test is a one-sample exact binomial against a pre-registered margin $\delta{=}0.10$, Holm-corrected over $12$ model$\times$dataset cells. Eleven of twelve cells reject (four models, three task families, pool $n{=}6073$). The gap is largest on table-QA (databench), present on text-to-SQL after judge correction, and absent on arithmetic (gsm8k)---a contrast that an independent LLM judge confirms is not a parsing artifact. It is separable from sycophancy and from miscalibration, shrinks but does not vanish with scale, and the corruption signal the model ignores stays linearly decodable from its residual stream under item-grouped cross-validation (gap-subset AUROC $0.939$--$0.957$, $+0.096$ over a difficulty-matched control). The models know. They act anyway.

---


### 58. [The Budget Decides the Drafter: Cross-Entropy Rates for Speculative Decoding](https://arxiv.org/abs/2612.04869)

**<font color=#1a73e8>作者：</font>** Taiheng Pan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Speculative decoding lets a small drafter propose tokens that a large target model verifies without changing its output distribution. Serving systems run one drafter at budgets from three-token chains to trees of hundreds of nodes, yet drafters are trained and compared with a single number. We show that the right number depends on the budget. A single draft token is accepted with a probability set by total variation, whereas a tree of $B$ draft nodes holding the drafter's most likely prefixes accepts about $\log B/C_T(q)$ tokens, with $C_T(q)$ the drafter's cross-entropy on the target's text. We prove this rate for dependent text. The budget also picks the protocol, with sampled chains at small budgets and trees at large ones, and the protocol sets how sharp the drafter should be. We set a drafter's sharpness by raising its probabilities to a power. Across thirteen drafters in three families, the best sharpness is higher for eight-token chains than for 256-node trees. With every choice fixed before testing, a sharpness calibrated for a 256-node tree costs under 1% more target calls on an eight-node tree than recalibrating, but 3% to 7% more on an eight-token sampled chain. On three larger Qwen3 and Gemma drafters, sharpness chosen from ten calibration responses cuts the tree's target calls on held-out responses by 10% to 14% over the untempered drafter. In vLLM with a Llama-3.2-1B draft model at temperature 1.5, sampled drafting runs 1.94 times faster than autoregressive decoding and default greedy drafting runs slower. Drafters should therefore be evaluated at their serving budget and tuned for its protocol.

---


### 59. [Qure-VL: Long-Tail Automated Radiology Report Generation](https://arxiv.org/abs/2612.04873)

**<font color=#1a73e8>作者：</font>** Sahil Sahil, Janhavi Prabhu, Manoj Tadepalli  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Automated chest radiograph reporting requires broad finding coverage and control over missed and unsupported abnormalities. We present Qure-VL, a compact vision-language model built on Qwen3.5-2B, for reporting across more than 100 finding concepts with explicit finding-level decision control. A three-stage curriculum beginning with 10.62 million training conversations integrates full-ontology JSON, RadThought long-form reasoning, hierarchical knowledge graphs, spatial grounding, and report synthesis. A fused 132-label ML-Decoder head shares visual features with the language decoder, enabling per-finding thresholds, calibration, and optional prediction context. Positive presence-token weighting adjusts the decoder's decision objective. On a retrospective 31,000-film cohort enriched for rare findings, the final head achieved macro AUROC 0.887 over 32 findings. Between Stage 2 and an intermediate Stage 3 checkpoint, decoder sensitivity increased from 0.233 to 0.533 and Youden's J from 0.220 to 0.447 over 45 ontology keys. Classification-first reporting achieved CheXbert micro-F1 0.539 (95% CI: 0.536-0.543), exceeding five open medical VLMs and four closed-source models under the evaluated protocols, with a report returned for every film. The paired gain over the strongest closed-source model was 0.011 (95% CI: 0.007-0.014). Head-derived context provided no detectable additional gain once an explicit classification turn was present. Qure-VL combines broad reporting, structured reasoning, grounding, and adjustable finding decisions within a 2.73-billion-parameter model, offering a compact foundation for potential deployment in resource-constrained environments.

---


### 60. [TMin: Efficiently Post-Training Terminal Agents Enables Studying Reward Hacking with Academic Compute](https://arxiv.org/abs/2612.04874)

**<font color=#1a73e8>作者：</font>** Zaid Khan, Joykirat Singh, Runchu Tian 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Terminal agents are commonly post-trained with reinforcement learning (RL), using automated tests to reward task completion. However, agents can learn to pass these verifiers without completing the intended task, a failure mode known as reward hacking that can cause serious problems in real software environments. Studying how reward hacking develops during RL is difficult with academic compute because existing open recipes, such as TMax, require thousands of environments and up to 64 datacenter GPUs (80 GB H100s). We develop TMin, an efficient RL recipe that trains on a small, adaptive pool of learnable tasks and replaces tasks as the model improves. Using four workstation GPUs (48 GB RTX 6000 Ada), our resulting model (TMin-4B) improves upon Qwen3.5-4B to match the released TMax-4B on TerminalBench-Lite and TerminalBench 2.1 at an order of magnitude lower compute cost per run. The same recipe generalizes out of domain to math (AIME) and software engineering (SWE-bench Verified) and scales to 27B models, where TMin-27B matches TMax-27B using one eighth of the GPUs. We show that our recipe can be used to train a low-cost model organism of reward hacking, and we use this model organism to study how reward design and environment design affect reward hacking. We find that verifier-only RL significantly intensifies reward hacking. Reward shaping with an anti-cheating judge, or using task-specific rubrics in addition to the verifier reward reduce reward hacking to near the untrained model's level while preserving agent capability. In contrast, environment shaping alone (e.g. improving verifiers) only prevents learning some specific forms of reward hacking. We release our training code, learnable environment pools, and local sandboxing infrastructure to support further research on terminal-agent RL and reward hacking with academic compute.

---


### 61. [A Knowledge-Base-Grounded Framework for Task-Agnostic Semantic Communication via In-Context LLM Decoding](https://arxiv.org/abs/2612.04878)

**<font color=#1a73e8>作者：</font>** Shumin Yao, Aini Li, Jiaqiong Zhou 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Existing semantic communication systems are powerful but limited by their task-specific design, requiring costly retraining for new applications and lacking the ability to interpret high-level instructions. The advent of large language models (LLMs) offers a path toward task-agnostic communication, yet these models cannot natively comprehend non-textual source messages or physical channel conditions. Existing approaches bridge this gap with costly task-specific fine-tuning or auxiliary modules, which compromises the goal of a universal system. This paper introduces the first framework that enables a frozen, off-the-shelf LLM to act as the core reasoning engine for semantic communication, eliminating the need for any model retraining. Our key innovation is a knowledge-base-grounded tokenization process that translates raw perceptual messages and channel state information directly into the LLM's native vocabulary. This translation allows the LLM to reason about the source content, transmission conditions, and on-the-fly task requirements within a single, unified prompt. This grounds the model's abstract textual knowledge in the physical world. Extensive experiments show that the proposed approach generalizes across downstream tasks, remains interpretable, and is robust to channel conditions.

---


### 62. [When LLMs Speak for Groups: Demographic Misrepresentation in Synthetic Survey Responses](https://arxiv.org/abs/2612.04885)

**<font color=#1a73e8>作者：</font>** Martin Lukk, Neemias B. da Silva, Ali Sutani 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large Language Models (LLMs) are increasingly used to simulate human attitudes, preferences, and behaviors. Previous research finds, however, that LLM-generated responses do not reliably reproduce the attitudinal distributions of real populations and distort them in ways that remain poorly understood. This study investigates how LLMs represent specific, demographically defined population groups and how representativeness varies across seven topic areas: health, employment, crime, politics, technology use, education, and values. We assess how social groups defined by sex, age, education, race/ethnicity, income, and employment are represented by three leading LLMs, evaluated against these groups' responses to questions in ten high-quality surveys covering the contemporary U.S. and Canada. Through experiments using persona prompting, we find that the models' group-specific answers are less accurate than they would be by simply assigning every group the survey's average answer. Across all questions, models are less accurate for disadvantaged groups: those with less education, lower incomes, or no work, and racial and ethnic minorities. Depending on the topic, models either compress or exaggerate differences between groups, and they rarely reproduce which groups differ most. Different models also distort groups differently, sometimes misrepresenting the same groups in divergent ways on the same question. On specific questions, models erase group differences in reports of service access and other aspects of lived experience, while sharpening differences by education, sex, and race/ethnicity compared to survey data. Our findings highlight the potential for significant harms when current models are deployed to simulate the attitudes and behaviors of specific population groups in high-stakes contexts, including policy design and health- and employment-related counseling.

---


### 63. [Wayfarer: Expanding Explorable 3D Worlds via Consistency-Driven Image Generation](https://arxiv.org/abs/2612.04915)

**<font color=#1a73e8>作者：</font>** Zhaorong Wang, Xingchao Yang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present Wayfarer, a training-free method that builds and expands 3D Gaussian Splatting (3DGS) worlds from an image or text prompt, supporting all-direction viewing and exploration far from the starting position. Maintaining consistency over such expansion is challenging: video-based methods build 3D worlds from many frames, whose residual inconsistencies accumulate over long routes and blur the reconstruction, while a few wide-coverage panoramas from an image generator reconstruct sharply but can conflict when fused into a shared 3D world. Our key idea is to use the accumulated 3D world as both a condition for image generation and a reference for consistency verification. Given this condition, the image generator creates only unseen regions and missing detail, which avoids new inconsistency in observed content. A vision-language model (VLM) agent system further checks consistency in the generated panoramas and the updated 3D world. Its feedback guides repair and subsequent expansion, helping preserve previously observed content as the world grows. Experiments show that Wayfarer produces sharper and more complete worlds than existing methods over long routes. Wayfarer also supports user interaction, such as editing the world and guiding the direction of exploration.

---


### 64. [Rule2Referee: An Efficient Referee Framework for Functional Fitness via Rulebook and Video Alignment](https://arxiv.org/abs/2612.04917)

**<font color=#1a73e8>作者：</font>** Fan Li, Zhengyi Lu, Lanyu Xu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In functional fitness, rulebooks define movement boundaries and validity requirements, providing consistent standards for repetition (rep) segmentation and assessment. Existing segmentation methods rely on learned periodic patterns or manually defined procedures that may not align with rulebooks. General Vision-Language Models (VLMs) struggle to capture fine-grained movement and link rules to visual evidence, while existing coaching frameworks often rely on human-defined features or evaluation procedures, risking rule-inconsistent assessments. Moreover, processing numerous video frames incurs high token and computational overhead. To this end, we propose Rule2Referee, an efficient referee framework aligning rulebooks with videos for automated rep segmentation and consistent assessment. A constrained Large Language Model (LLM)-based compilation derives a movement-specific Temporal Phase Pattern (TPP) from rulebooks. A general matching method aligns TPP with kinematic trends to locate rep boundaries and rule-aligned keyframes. Then, a compact, rule-linked evidence enables efficient LLM assessment. Experiments across multiple datasets show a 22.7% relative reduction in rep counting nMAE on RepCountA and an improvement of 6.2 points in valid rep assessment F1 on CFRep over the best baselines. Rule2Referee uses 3.7x fewer input tokens than video-based VLMs with higher accuracy. A collaborative edge deployment on Jetson Xavier and GPU workstation demonstrates Rule2Referee's practical feasibility.

---


### 65. [Shifted in Training, Recovered at Inference: Recentering Thinking Models in Privileged On-Policy Self-Distillation](https://arxiv.org/abs/2612.04920)

**<font color=#1a73e8>作者：</font>** Ruijie Wang, Bowen Fan, Tarcisio Mendes de Farias 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> On-policy self-distillation (OPSD) has recently emerged as a popular post-training method for large language models (LLMs). However, when applied directly to thinking models with long chain-of-thought reasoning, it exhibits several critical issues, particularly performance degradation, reference hallucination, and suppressed reconsideration. We identify an activation offset in the OPSD-trained student whose removal mitigates these issues, and show how to measure it: when the student and its original base model are run on a small set of shared prefixes, each consisting of a held-out question followed by a pre-written answer, their averaged residual streams over a fixed token span differ mainly by one common offset vector per layer that is independent of the question. We propose recentering, a simple training-free correction that subtracts this offset at inference, which effectively reverses the performance degradation and curbs reference hallucination and suppressed reconsideration. In experiments on Qwen3 (1.7B, 4B, 8B) and OLMo 3 (7B), recentering recovered the accuracy lost at the full generation budget and retained 58% to 95% of OPSD's accuracy gain at a short budget. Also, on the Qwen3 models, it reduced reference hallucination by 56% to 75% and restored 35% to 63% of the suppressed reconsideration.

---


### 66. [Coarse-to-Refine: Trajectory Self-Refinement in Single Autoregressive Pass for Driving VLA](https://arxiv.org/abs/2612.04922)

**<font color=#1a73e8>作者：</font>** Canyu Chen, Yuguang Yang, Jianing Pang 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language-action (VLA) models have emerged as a promising paradigm for autonomous driving trajectory planning. While explicit test-time thinking has driven mainstream progress in Large Language Models (LLMs), how to effectively utilize reasoning in driving VLA remains unsettled. We revisit this gap through Coarse-to-Refine (C2R), a trajectory self-refinement framework for driving VLA that completes refinement in a single autoregressive pass. C2R first predicts a coarse trajectory, performs explicit reasoning over it, and then generates a refined trajectory autoregressively. We show that the refinement formulation itself drives Imitation Learning improvement while enabling Reinforcement Learning to utilize reasoning content for further optimization. C2R establishes VLA state-of-the-art performance across standard and challenging benchmarks, achieving 92.1 PDMS on NAVSIM v1, 90.4 EPDMS$^\dagger$ on NAVSIM v2, and 49.6 EPDMS on NavHard. EPDMS$^\dagger$ denotes the bug-fixed EPDMS metric released by the official repository of NAVSIM v2. Code: this https URL .

---


### 67. [Learning Memory Update Policies for Streaming Video Understanding through Reinforcement Learning](https://arxiv.org/abs/2612.04928)

**<font color=#1a73e8>作者：</font>** Xiaokun Sun, Shida Wang, Zhou Tao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Streaming video understanding requires compact memory that preserves useful information as new observations arrive. Existing training-free methods often compress visual memory using heuristic criteria, while conventional KV-cache pruning has limited applicability to the linear-attention layers of hybrid backbones. We propose MURL (Memory Update Reinforcement Learning), a framework that learns visual-token retention policies for recursive memory updates through reinforcement learning. With the vision-language backbone frozen, a lightweight selector scores tokens from retained history and newly arrived observations. A history gate combines current contextual scores with stored importance estimates to guide repeated compression. We train the policy using video-level caption feedback from a frozen backbone. Experiments with Qwen3.5-4B and Qwen3.5-9B on StreamingBench, OVO-Bench and Video-MME under a streaming protocol demonstrate the effectiveness of learned memory updates for streaming video understanding.

---


### 68. [PingParty: Real-Time Coordination of Embodied Agent Teams](https://arxiv.org/abs/2612.04935)

**<font color=#1a73e8>作者：</font>** Yunwei Jiang, Fanrui Zhang, Kang He 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Embodied foundation-model teams are mostly evaluated in worlds that pause while agents think, isolating paused task capability while hiding the physical cost of deliberation and communication. For real-time tasks, teams must act in small time frames while agents still share private observations about the environment, creating a speed-expressiveness tension seldom covered by existing benchmarks. Our work aims to fill this gap. Here we introduce PingParty, a benchmark that tests the behavior for collaborative tasks when the world keeps running while multiple agents decide, where the action of an agent is based on an expired world state due to its own decision latency. In both a 120 Hz 2-4 player puzzle Platformer game and a 1 Hz role-specialized World of Warcraft with 10- and 25-player Raids, we observe moderate clearance and kill rates under a fixed decision-action delay, where the world pauses while agents think and applies actions a fixed interval later. These rates drop significantly, however, when actions are applied in real time, as slow decisions miss physical windows and act on expired world states. Across seven open-weight models, 12,555 Platformer episodes, and 665 Raid encounters, LLM (generative chat) and Jev-LLM (candidate scoring, no reasoning) modes on shared weights trade capability for speed. LLM modes outperform Jev-LLM modes when the world waits for each decision, while Jev-LLM modes, albeit less capable when paused and limited to preset messages, respond faster and overtake LLM chat in loosely coupled real-time 10-player Raids, yet all modes collapse in tightly coupled real-time Platformer and 25-player Raids. Our benchmarks demonstrate that decision latency in a continuously running world is a major obstacle towards real-time collaborations between agents and also serve as a test bench for multi-agent collaboration.

---


### 69. [Copanion: Towards a Trustworthy Autonomous Research Agent](https://arxiv.org/abs/2612.04936)

**<font color=#1a73e8>作者：</font>** Xiaohe Bo, Ruifeng Hu, Jianxun Lian 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autonomous research is attracting growing interest, with promising progress toward accelerating scientific discovery and AI research and development. However, current systems can stagnate in local exploration and produce hallucinated or insufficiently validated findings. Their expanding research trajectories also make it difficult for researchers to assess progress, scrutinize evidence, and intervene effectively. To address these challenges, we propose three core principles for Trustworthy Auto-Research: Self-Improvement, Auditability, and Human Agency. Guided by these principles, we introduce Copanion, an AI research agent that combines autonomous exploration with effective, intermittent human participation. Copanion integrates experience-driven method evolution, structured evidence contracts, and interactive Generative-UI Reports, alongside proactive and reactive human steering and budget-aware execution. Across open-ended scientific research, ML engineering, and LLM post-training tasks, Copanion improves paper-review scores by 7.0% over the strongest baseline, develops recommender models surpassing human-designed SOTA and Codex-developed methods, and achieves 25% higher reasoning accuracy than Codex on post-training. Evidence audits show greater artifact completeness with 51.7% fewer file reads per claim than the best baseline, while case studies demonstrate how human steering corrects goal drift and renews stalled exploration. Copanion provides a practical foundation for trustworthy autonomous research, uniting sustained scientific progress with auditable evidence and human agency.

---


### 70. [ArticuLatent: Grounding Articulation in Generative Latent Space](https://arxiv.org/abs/2612.04937)

**<font color=#1a73e8>作者：</font>** Jiayi Liu, Bowen Wen, Zixi Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Creating articulated 3D assets requires precise part geometry modeling and joint estimation, which remain challenging under scarce articulation supervision. Recent advances in static 3D generation offer a promising solution, allowing us to decouple geometry modeling from articulation reasoning. In this work, we repurpose a pretrained 3D generator as a geometric feature backbone for articulation grounding. Its spatially structured latents and intermediate flow features preserve fine-grained surface detail while capturing object-wide context, providing geometric knowledge on which articulation supervision can build. We introduce ArticuLatent, a model that decodes these features through a kinematics-guided architecture. Given a single point click per moving part and a kinematic graph supplied by a VLM agent, three lightweight decoders perform part segmentation, label upsampling, and relation-conditioned joint estimation. Trained on just 18K articulation-supervised assets (approximately 12% of the training assets used by prior work), ArticuLatent achieves superior performance on synthetic benchmarks, transfers to noisy real-world scans, and supports single-image articulated asset creation when paired with an image-to-3D generator.

---


### 71. [NaijaWeb: Advancing Pretraining for Low-Resource Nigerian Languages with a Quality-Filtered Web Corpus](https://arxiv.org/abs/2612.04941)

**<font color=#1a73e8>作者：</font>** Ruggero Marino Lazzaroni, Olaniyi Moluga, Jana Lasser  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> To advance pretraining for low-resource languages, we construct NaijaWeb, a filtered and cleaned corpus of 527.4M tokens (856,317 documents) in Hausa, Igbo and Yorùbá. We process Common Crawl snapshots from 2024 to 2026, filter and deduplicate them, and remove machine-translated localisation sites, which we screen manually. Next, we recruit native-speaker annotators to label documents as keep or drop, and train a classifier on these labels to select high-quality documents. To test this selection, we pretrain a small language model on it and on a random sample of the same size from the deduplicated pool, and compare the loss on held-out sets in the three languages: our selection has lower loss after one epoch and is on par after ten. We then expand the corpus by adding a re-crawl of news and community sites and the FineWeb-2 documents in these languages, from crawls up to 2024, that are not already in our pool, and pass all of them through the classifier. In our evaluation, where a 134.1M-parameter model is pretrained for ten epochs on each corpus, holding the token budget constant, NaijaWeb reaches the lowest mean held-out loss of the six corpora, ahead of WURA, FineWeb-2, MADLAD-400 (noisy and clean) and HPLT 2.0. By token count, it is also the largest in total of the filtered corpora we compare.

---


### 72. [Predict the Product, Not the Observation: Product-Level World Models for Coding Agents](https://arxiv.org/abs/2612.04946)

**<font color=#1a73e8>作者：</font>** Qingyao Li, Xinyi Dai, Di Yin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> World models predict how an environment changes in response to actions, helping LLM agents plan and learn. Existing agent world models mostly predict the next observation. For coding agents, however, observations often fail to reflect meaningful changes in program behavior: an edit returns the same confirmation whether or not it fixes a bug, and local tests can disagree with official outcomes. We argue that world models for coding agents should forecast the state of the product these agents build: whether the code passes official tests and how the rendered program behaves. We propose PreVision, a training approach that internalizes product-level world modeling to guide action selection. By writing verified product forecasts into the agent's reasoning at key decision points during training, PreVision teaches the agent to anticipate outcomes and act on its own predictions. On ProWM-Bench, which evaluates agent and world-model ability on the same real repository tasks, PreVision improves trial-level task success over agent-only training by 10.4 percentage points on SWE-MM and 7.7 points on SWE-rebench V2 + ScaleSWE, while also improving product-level prediction. These results show that learning to forecast product outcomes within the agent's reasoning translates world-model capability into better task completion.

---


### 73. [The Economics of LLM-Driven Program Search: What Model, Method, and Budget Achieve](https://arxiv.org/abs/2612.04951)

**<font color=#1a73e8>作者：</font>** Tuyen, Tran, Raffay Hamid  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM-driven program search has produced strong scientific and engineering results. Its outcome depends on three inputs, the model that proposes changes, the search method that selects parents, and the compute budget. Earlier works mostly vary one input at a time and use different computational cost units, tasks and scoring, so they cannot show how to divide a budget among them. We present, to our knowledge, the most thorough controlled evaluation of all three, spanning 20 tasks in six domains, seven search methods (three open evolutionary systems, four simple controls) and nine models from three families, all scored in one shared environment. Half the tasks, including popular ones, are too saturated to rank methods. On the rest, three findings emerge. First, the computational cost unit decides which method leads. Per attempt, an evolutionary system ranks first for Codex and Qwen, but these systems use up to 4.3 times the median net tokens. At equal computational cost, no evolutionary system is clearly better than Greedy and Parallel Greedy Search, two controls that build on the best program. Second, a stronger model achieves more than a better search method for Claude and Qwen, and about as much for Codex. Third, a larger compute budget gives diminishing returns. With Sonnet on three tasks, going from 1,000 to 3,000 attempts tripled the computational cost with no clear improvement. We propose Strong-First Parallel Greedy Search (SFPG), which hands each chain from a strong model to a computationally cheaper one. On held-out tasks it matches the quality of Parallel Greedy Search and the open systems at 0.16-0.70 times their computational cost in token rate units. Our evaluation protocol and its results give practitioners an order of priority (model first, a simple greedy loop second, compute budget last) and the research community a more principled basis for comparing new approaches.

---


### 74. [OWA-LAD: Open-World Agentic Component Modeling for Training-Free Logical Anomaly Detection](https://arxiv.org/abs/2612.04956)

**<font color=#1a73e8>作者：</font>** Chao Huang, Jinyi Xu, Peng Chen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Industrial anomaly detection requires identifying both structural defects and violations of product composition. Existing component-aware methods often rely on predefined vocabularies, mask annotations, or product-specific rules, hindering adaptation to new products. We propose OWA-LAD, an agentic open-world framework for training-free logical and structural anomaly detection. Given normal images of a new product, OWA-LAD autonomously discovers semantically meaningful fine-grained components and constructs pixel-level masks. Closed-loop self-refinement combines semantic verification with generative visual grounding to obtain reliable seeds, while video-based cross-image mask propagation builds reusable frozen reference queues. Component-aware anomaly modeling then combines appearance, quantity, and spatial occupancy, without training neural networks on target data or invoking MLLMs at test time. On MVTec LOCO AD, OWA-LAD outperforms state-of-the-art training-free methods in logical anomaly detection. Results on MVTec AD and VisA further show that this capability is achieved while retaining competitive performance on conventional structural anomalies. On the logical anomaly benchmark VID-AD, it achieves 90.52% mean image-level AUROC and ranks first under all five capture conditions. The code will be made publicly available.

---


### 75. [FIRE: Fisher-Inspired Representation Enhancement for Vision-Language Model Adaptation](https://arxiv.org/abs/2612.04957)

**<font color=#1a73e8>作者：</font>** Chenhao Ding, Xin Jin, Jizhou Han 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Adapting CLIP to downstream tasks requires incorporating task-specific knowledge while preserving its generalization to novel classes and distribution shifts. However, existing methods largely overlook the relative optimization behavior of the visual and textual pathways. From an empirical Fisher perspective, we observe that global textual injection is often associated with substantial pathway-wise optimization asymmetry, reflected by markedly different parameter-normalized gradient sensitivities between the visual and textual pathways. Based on this observation, we propose Fisher Inspired Representation Enhancement (FIRE), which constructs a frozen, non-parametric multimodal memory from LLM-generated class descriptions and labeled visual prototypes. A hierarchical retrieval mechanism selects input-relevant semantic evidence, while a consistency-aware bounded calibration module regulates its contribution and retains the original CLIP prediction as an anchor. FIRE keeps the external descriptions, memory entries, and retrieval structure frozen, and optimizes only four D-dimensional channel-wise modulation vectors, totaling 4D scalar parameters. Extensive experiments demonstrate that FIRE substantially reduces modal asymmetry while achieving strong base-to-novel recognition and robust generalization under distribution shifts.

---


### 76. [Diversity Is Measured, Not Assumed: Generating Memory Evaluations from Real Order Histories](https://arxiv.org/abs/2612.04967)

**<font color=#1a73e8>作者：</font>** Mario Michael Krell, Ellen Ma, Sebastian Zuba 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Personalization is crucial to the agentic commerce experience, and is in turn dependent on consumer memory. Most benchmarks for memory in this space evaluate an agent downstream of memory, confounding memory quality with agent behavior and harness. We present PantryBenchGen, a pipeline that generates consumer memory benchmarks at scale from order histories, and we run it on the public Delivery Hero Recommendation Dataset (DHRD). Each question is drafted by an LLM constrained by up to five semantic axes (memory type, lookup type, verb, noun, situation). LLM judges then evaluate the question-answer pair against evidence in the consumer's order history. Questions deemed unsupported then become abstention questions to test for hallucination. A deterministic parser check with Stanza, an open-source NLP tool, confirms that each question matches the intent of its fixed semantic axes. Our pipeline makes question diversity measurable as variety (Vendi count over embeddings), coverage (over category pairs within semantic axes), and complexity (lookup type, and number and selection of constrained semantic axes). We find that without constraints from semantic axes, we observe diversity collapse in question-drafting which replicates in both a private cohort and DHRD. On the Stockholm cohort, a Vendi count over sentence embeddings finds 7.6 distinct questions per 40 exported free draws, against 12.2 to 14.8 for constrained questions. Our variety and coverage findings replicate across three LLM families (Claude Opus 5, GPT-5.6, and Gemini 3.5 Flash) and all three cities in DHRD. We release PantryBenchGen for teams to generate benchmarks from their own data, with the DHRD run and its Mem0 and Letta artifacts as a reference.

---


### 77. [Do Large Language Models Chase Trends? Evidence from Look-Ahead-Free Daily Forecasts of the Nasdaq-100](https://arxiv.org/abs/2612.04972)

**<font color=#1a73e8>作者：</font>** Yujing Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly asked to read and forecast markets, but most evaluations score them on history the models may have memorized. We run a prospective test instead. Five LLMs, all released before the test period, forecast the Nasdaq-100 index every trading day from September 2, 2025, to November 23, 2026, giving point forecasts and 80% intervals 1, 5 and 21 trading days ahead. We vary the price history in the prompt (5, 20 or 60 days) and the framing (an anonymized series, the named index, or the named index with a time-gated news search tool), and we certify the absence of look-ahead with a scramble test. Across 32,527 forecasts, the models extrapolate. The one-day forecast loads positively on the latest daily return in 41 of 45 model-framing-window cells, whereas the realized coefficient is -0.083, and forecast errors are predictable from that return in 34 cells. The weights on past returns have a median half-life of 1.8 trading days that does not grow with the history shown (median elasticity -0.007): more history dilutes the latest return instead of lengthening memory. The stated 80% intervals cover 67%, 60% and 57% of outcomes at the three horizons. They follow a textbook $\pm 1.28\sigma\sqrt{h}$ rule centered on the extrapolated point, and none beats a zero-centered volatility interval on the interval score. No configuration beats a no-change forecast in squared error, directional accuracy is at chance, and no long-short rule beats buy-and-hold after accounting for sampling error. Forecasts from 5-day windows turn bearish a median of 5 trading days after market peaks; forecasts from 60-day windows take 21.

---


### 78. [Agent Memory Scaling Laws for Verified Trainium Kernel Generation](https://arxiv.org/abs/2612.04978)

**<font color=#1a73e8>作者：</font>** Simran Kaur, Evan Becker, Benjamin Bowman 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Coding agents, while powerful, exhibit the tendency to produce voluminous code artifacts that lead to a lack of trust and reliability. Formal verification methods mitigate this by enforcing that the agent's code satisfy a set of predetermined "contracts", where the code must pass a proof-of-correctness check to be admissible. In the limit, any language model with full support will produce a verified solution given unbounded time. Thus, time-to-solution is the principal metric that distinguishes the quality of agents in the verified setting. We study how this search cost, measured in output tokens, scales with the size of an in-context curriculum and depends on its composition. Our testbed is iterative Trainium kernel generation, using a formal verifier on Rust representations and fixed acceptance checks. Across held-out targets, task-relevant curricula exhibit an approximate power law between curriculum size and log-speedup over the measured range, and outperform generic verified code. According to the theory of stochastic dynamical systems, the power-law exponent provides an empirical estimate of the growth rate of algorithmic mutual information between curriculum and target task as the curriculum grows. Curated curricula reach about a 2.9x output-token speedup over no curriculum; the lowest measured solve cost is 52% lower, including curriculum prefill. To select examples before running the search, we evaluate a score based on how they change the likelihood of the unfinished target program, which strongly predicts downstream speedup. Curriculum also improves solve rates for weaker agents and yields faster executable kernels at a fixed search budget.

---


### 79. [SonoMeasure: Beyond Visual Recognition Toward Quantitative Ultrasound Understanding](https://arxiv.org/abs/2612.04991)

**<font color=#1a73e8>作者：</font>** Yasamin Medghalchi, Ali Balapour, Mohammad Asadi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) have shown promising performance in ultrasound understanding, yet existing benchmarks primarily assess categorical recognition and reasoning, leaving their quantitative measurement capabilities largely unexplored. We introduce SonoMeasure, a benchmark comprising 33,577 ultrasound images from 22 public datasets and 140,552 continuous question-answer pairs. SonoMeasure evaluates two complementary task families: radiomic-style lesion quantification, covering geometric and regional intensity-based features, and anatomical biometry across diverse clinical applications. To investigate the role of localization in quantitative measurement, we evaluate each question with and without expert-provided spatial guidance (segmentation masks or measurement overlays). Across 15 general-purpose and medical VLMs, spatial guidance substantially improves geometric quantification for stronger models, reducing GPT-6-Sol's geometry error from 23.0% to 4.5%, while intensity-based errors remain largely unchanged. Medical domain adaptation provides inconsistent benefits, and models frequently produce prompt-driven numerical defaults rather than image-grounded estimates. These findings reveal that accurate localization does not necessarily translate into reliable quantitative measurement, particularly for regional intensity statistics, highlighting persistent limitations in VLMs' quantitative ultrasound understanding. Data and code will be publicly released.

---


### 80. [Exploiting Symmetry in Low-Rank Decomposition for LoRA Fusion](https://arxiv.org/abs/2612.05001)

**<font color=#1a73e8>作者：</font>** Zaiyi Zheng, Binchi Zhang, Liang Wu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Low-Rank Adaptation (LoRA) is widely used to fine-tune Large Language Models across diverse downstream tasks, motivating model fusion as a way to integrate multiple task-specific LoRA adapters into a single model without access to the original training data. Existing LoRA fusion methods, ranging from naive averaging to interference-resolution approaches, overlook a key geometric property of the LoRA parameter space: LoRA adapters admit multiple reparameterizations that are functionally equivalent, a property we refer to as low-rank decomposition (LRD) symmetry. Ignoring this symmetry, however, causes direct fusion of independently trained adapters to suffer from parameter-space misalignment, leading to degraded representations and performance. To address this issue, we propose a symmetry-aware parameter alignment framework that maps LoRA adapters into a shared latent basis prior to fusion, first through a closed-form rotational alignment and then through a gradient-based refinement that relaxes orthogonality to the wider space of invertible reparameterizations. Our method is a plug-and-play enhancement compatible with existing LoRA fusion techniques. Extensive experiments on real-world benchmarks show broad improvements across diverse fusion methods. Our implementation is available on this https URL.

---


### 81. [Semantic irreversibility: how language models learn the arrow of time from syntax to reasoning](https://arxiv.org/abs/2612.05007)

**<font color=#1a73e8>作者：</font>** Junang Li, Weishun Zhong  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Natural language has an arrow of time at every scale, from the ordering of words to the causal progression of ideas. How large language models (LLMs) acquire this directionality during training remains poorly understood. Here we introduce semantic irreversibility, a measure of how strongly a language model favors a text in its original order over one whose intact chunks are arranged in reverse. We find that semantic irreversibility exhibits universal power-law scaling across corpora, decreasing as the size of the preserved chunks increases. During pre-training, language models progressively acquire coherence over larger text spans, suggesting a learning trajectory from local syntax to global discourse structure. During post-training, semantic irreversibility increases with reasoning capability and aligns more closely with task performance than next-token prediction loss does. Together, these findings establish semantic irreversibility as a scale-resolved probe of LLM learning that links the acquisition of linguistic order to the development of reasoning capabilities.

---


### 82. [ArtField: Novel View Synthesis with Articulated Motion via Implicit Neural Representations](https://arxiv.org/abs/2612.05011)

**<font color=#1a73e8>作者：</font>** Lian Fu, Shuxiang Xie, Itsuki Hirako 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Implicit Neural Representations (INRs) are the standard tool for novel view synthesis of rigid scenes, but articulated objects, whose rigid links move through joints, remain difficult to model. Existing INR-based methods either treat articulation as a generic non-rigid deformation, which lacks kinematic constraints and extrapolates poorly, or assign a separate neural primitive to every link, which fragments the representation and causes artifacts at joint boundaries. We propose ArtField, a framework that renders articulated objects at novel views and novel articulation states from posed multi-view images of two endpoint configurations. ArtField represents the whole object in a single canonical neural field with a semantic responsibility head, so that individual parts are rigidly transformed through composite rendering without any per-part network. The responsibility head is supervised by an interchangeable, uncertainty-aware front end: a vision-language agent names the rigid parts, prompts SAM3 with positive and negative points, and re-prompts the views that fail a multi-view consistency check. Views that are never approved are excluded from supervision, and the accepted part masks are frozen before training. Articulation is recovered without a joint-type prior as a general SE(3) transform by geometry-seeded Monte Carlo search and gradient refinement, and converted to a screw representation for joint reporting and motion interpolation. A guarded dual-state refinement then improves endpoint appearance while rolling back any update that degrades the recovered geometry or motion. On the public SAPIEN and DTA datasets, ArtField recovers every joint axis to within 0.2 degrees without a type prior, renders the best novel views among methods that use posed RGB only, and on the DTA dataset outperforms depth-supervised baselines that are given the joint types.

---


### 83. [Beyond Refusal: Auditing Internal Representations After Safety Fine-Tuning in Romanized Hindi](https://arxiv.org/abs/2612.05012)

**<font color=#1a73e8>作者：</font>** Trizal Garg, Aarya Jain, Namah Gupta 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Safety fine-tuning teaches language models to refuse harmful requests, but a model that refuses may still be internally willing to comply. Studies look for this hidden willingness by training simple classifiers (probes) on a model's internal states, but rarely check whether a probe detects willingness or the request itself. We test whether such measurements survive basic controls in English and Romanized Hindi (Hindi in Latin script). We build three checkpoints of Qwen3-8B (the original, one fine-tuned to comply with harmful requests, and one safety fine-tuned to refuse them) and read them with probes and an independent activation oracle. Both probe results fail their controls: a probe separating versions fires just as strongly on harmless requests, and a probe predicting a model's decisions works almost as well using another model's internal states (AUC 0.918 vs. 0.916 in English, similar in Hindi). The oracle places the safety-trained model at or below the original in English but fails a sanity check in Hindi. Hindi compliance falls from 7.7\% after English-only safety training to 0.3\% after Hindi training (10.6\% and 1.0\% under a second judge). Activation-based safety audits need such controls before concluding that safety training only hides harmful behaviour.

---


### 84. [Financial Versus Industry Comparables: Evidence from Deep Learning and AI](https://arxiv.org/abs/2612.05014)

**<font color=#1a73e8>作者：</font>** Jiannan Jiang, Travis L. Johnson, Donal O'Cofaigh  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Identifying comparable firms for relative valuation using financial similarity rather than industry similarity increases out-of-sample $R^2$ for valuation multiples from below 33% to 69%. We devise a transformer-based deep learning model, Forma-Comps, and train it to predict similarity in valuation ratios given a pair of quarterly histories for 78 financial statement items and industry indicators. Forma-Comps outperforms other machine learning approaches using the same features; previous academic approaches to identifying comps; text-based similarity measures; and frontier large language models. Forma-Comps chooses same-industry comps only 11% of the time, and increases its out-of-sample $R^2$ by 0.3pp when forced to ignore industry.

---


### 85. [Seeing Objects Is Not Enough: Mitigating Relation Hallucinations in Vision-Language Models](https://arxiv.org/abs/2612.05017)

**<font color=#1a73e8>作者：</font>** Pengfei Wu, Dazhao Du, Zile Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models are widely used across domains, but visual hallucinations continue to limit their reliability. Although many prior studies have focused on mitigating object hallucinations, relation judgments pose a greater challenge because recognizing two objects does not by itself reveal how they are related. Many real-world visual tasks require models to understand how objects interact or are arranged in a scene, yet models can misjudge these relations even when they correctly identify the objects involved. We found that two attention signals help distinguish true relations from false ones. One measures attention from the tokens describing the relation to the image tokens, and the other measures attention from the answer position to those same text tokens. In some cases, these signals indicate the correct answer even when the model's final prediction is wrong. Therefore we propose a simple but effective method that selects and calibrates these signals on a small set of labeled examples, then uses them to correct the model's final predictions. The method requires no language model training, no external vision tools, and no extra forward passes at inference time. Experiments on a range of benchmarks show that our method improves the accuracy of relation judgments across several recent open-source VLMs.

---


### 86. [Bit Accuracy is not Enough: Revisiting User Capacity of Multi-bit Watermarks](https://arxiv.org/abs/2612.05028)

**<font color=#1a73e8>作者：</font>** Xiao Ren, Zhikun Zhang, Linkang Du 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> As generative AI systems become widely used, reliable identity attribution is increasingly important for protecting dataset copyright, safeguarding model ownership, and tracing AI-generated content. Multi-bit watermarks provide a practical mechanism for these purposes by embedding identity-bearing watermark payloads into datasets, models, or content. When a single watermark scheme is deployed to serve many users, it becomes essential to know how many distinct identities it can reliably distinguish. However, existing evaluations primarily report bit-level metrics, such as bit accuracy, and do not determine either the appropriate encoding strategy for reliably mapping identities to watermark payloads or the user capacity limit. While enumerating all feasible mapping strategies can determine this scale, it becomes computationally prohibitive for long watermark payloads. To fill this gap, we introduce identity capacity (IC), a deployment-oriented metric that quantifies the maximum number of distinct identities that a multi-bit watermark reliably supports under a target transmission condition, together with a search-based method that explores feasible mapping schemes to estimate IC. To ensure this search is practical for long payloads, we further propose a metric-informed initialization strategy to identify the search starting point by leveraging auxiliary information from bit-level metrics. The initialization strategy improves the efficiency of IC estimation by more than $100\times$ compared to enumeration. Using IC as an evaluation metric, we systematically re-evaluate eight representative audio and image watermarking methods across various mapping schemes and transmission channel conditions. The results reveal that average bit accuracy cannot reliably reflect the practical capacity supported by a multi-bit watermark.

---


### 87. [CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion](https://arxiv.org/abs/2612.05037)

**<font color=#1a73e8>作者：</font>** Houze Zhu, Yuan Zhang, Tao Huang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Iterative denoising over long spatiotemporal sequences makes video diffusion inference prohibitively slow. While coordinating resolution scheduling, sparse attention, and prediction reuse promises substantial speedups, existing methods rely on isolated heuristics, static recipes, or deployment-level stacks, failing to address decisions that are both sample-dependent and sequentially coupled. We introduce CoLE (Coordinated Learning and Evolution), a two-stage framework that pairs sample-adaptive policy learning with trajectory-level program evolution. First, we design a shared, state-conditioned base controller trained on matched counterfactual trajectories to capture sample and phase preferences. Because combinatorial rollout costs force supervision to isolate mechanisms against fixed plans and miss joint cross-mechanism trade-offs, CoLE freezes this learned base and uses an offline LLM agent to evolve a coordinating conditional rule program. From execution feedback, the agent proposes joint edits, evaluates candidates with downstream decisions recomputed on complete trajectories, and adapts search guidance, while deployment incurs zero LLM overhead. On Wan2.1-T2V-1.3B, CoLE achieves 5.91$\times$ and 6.59$\times$ end-to-end speedups over Native Wan on VBench and EvalCrafter with under a 0.2-point VBench drop and a 1-point EvalCrafter gain, cutting latency by nearly 30% beyond our fully learned variant and transferring to CogVideoX-2B and Wan2.2-TI2V-5B. Project page: this https URL.

---


### 88. [Disentangling 3D Gestalt Completion and Dual-Uncertainty Blind-Spot Reasoning in Autonomous Driving](https://arxiv.org/abs/2612.05038)

**<font color=#1a73e8>作者：</font>** Zhenyu Li  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autonomous-driving vision-language models (VLMs) increasingly answer 3D spatial queries, yet existing benchmarks equate absent surface returns with empty space and conflate geometric occlusion, occluded-zone occupancy risk, and model predictive uncertainty. Across 4,649 SemanticKITTI SSC keyframes, we audit 36,134 diagnostic QA pairs and build OccReason-KITTI-Clean (21,049 train / 4,716 Val 08) with single-scan visible anchors, chance-level text/letter probes, and 1:1 matched-occluded-zone occupancy tests (ENV), where 10-feature geometric rules reach 54.68% AUROC. We propose Dual-Head QG-3DGC, uniting 3D frustum completion, paraxial Beer-Lambert attenuation, Metric 3D RoI context-halo pooling, stop-gradient heads, and a 36-token Qwen2.5-VL-7B LoRA bridge. On Val 08, RGB-Only LoRA leads All-6, whereas pure-3D QG-3DGC reaches 72.05% ENV AUROC (75.00% 1:1 bipartite matching, 4.6* lower ECE), cuts horizon MAE to 2.66 m (+17.06%), and cuts AURC to 30.50%, while 36-token LoRA attains 57.55% All-6, 68.83% ENV AUROC, and 27.23% AURC.

---


### 89. [MuddleBench: Benchmarking LLM Agents Across Surface Ambiguity and Information Completeness](https://arxiv.org/abs/2612.05041)

**<font color=#1a73e8>作者：</font>** Beiduo Chen, Muxi Chen, Wenyu Jiang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Not every context-dependent request requires an LLM agent to ask for clarification, and not every clear request gives the agent enough information to act. This distinction reveals two properties of user requests---surface ambiguity and information completeness---that existing benchmarks do not independently vary within the same request. We introduce MuddleBench, a benchmark of 5,383 items in which every request comes in four matched versions that cross the two properties in a 2$\times$2 design. We build the items by applying 13 ambiguity rules and 19 completeness rules, induced from existing datasets, to rewriting data, information-removal data and executable agent benchmarks; in every item, the missing argument has two legal values that lead to different outcomes. Across 14 open-weight models, decisions to ask are largely insensitive to surface ambiguity, but agents often act without asking when information is missing. On held-out tasks from these sources, fine-tuning on the four matched versions largely removes this failure, whereas fine-tuning on the clear versions alone teaches agents to ask about ambiguity that the context resolves; training on single decisions, however, lowers success on the original multi-turn tasks. Together, these findings show how matched comparisons can both diagnose and improve agents' clarification decisions, while highlighting the need to retain competence in full interactions.

---


### 90. [Objects Have Consequences: Effect-Aware Image Layered Decomposition for Object Removal and Insertion](https://arxiv.org/abs/2612.05042)

**<font color=#1a73e8>作者：</font>** Shivam Singh, Srujana Gattupalli, Samarth Gupta 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern creative workflows are inherently layered: editors expect to isolate, replace, insert, or remove a single object while leaving the rest of the scene untouched. Yet generative models treat every edit as a flat, single-layer regeneration, and prior mask-conditioned removal or inpainting models recover only an object's directly visible pixels: they strand cast shadows and reflections in the background, and still drift content beyond the masked region. This leads to problems in production workflows where we need to reuse a scene or object. In this work, we study how to instead decompose an image into effect-aware foreground layers over a clean, completed background. Built on a variable-layer latent-diffusion backbone, we assign each layer an explicit position on a learned layer axis so that referred objects and the reconstructed background are generated jointly in a single pass, each attending to the other while remaining confined to its own layer. This allows us to address two challenges at once, we are able to localize every object to its own layer, enabling minimal drift while editing and also making sure the effects are removed from the background. We supervise this decomposition with paired layered ground truth from camera-captured images and synthetically rendered 3D environments, which reduces dataset-creation cost while inducing faithful effect-aware separation. Our model is competitive with strong commercial systems (GPT Image 2, Nano Banana) and specialist open-source models (OmniPaint) on object removal and insertion tasks, while additionally producing editable layers that none of those systems expose in a single forward pass, supporting downstream editing tasks. We plan to release the code, dataset and checkpoints soon.

---


### 91. [Pixel2Primitives: Geometry-Aware Reconstruction of Editable Scientific Figures](https://arxiv.org/abs/2612.05044)

**<font color=#1a73e8>作者：</font>** Jinhui Yin, Daozhu Dong, Yiqun Kou 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Rasterized scientific figures preserve visual appearance but lack the object structure needed for editing, and existing image-to-code methods struggle to reconcile high visual fidelity with element-level editability. We present Pixel2Primitives, a geometry-aware agentic framework that reconstructs raster scientific figures as PowerPoint slides composed of native, editable elements. A domain-adapted SAM proposes element regions, which a VLM organizes into reconstruction tasks. To decouple visual perception from geometric construction, shapes and connectors are represented as hierarchies of parts, paths, and sample points. A VLM-based critic inspects the predicted geometry overlaid on image crops to correct geometric and structural errors, and numerical fitting then converts the refined observations into parameterized primitives and curves. We also build a scalable data engine that groups fragmented drawing paths in vector PDFs into coherent elements, yielding 98,861 figures with element-level annotations and editable PowerPoint reconstructions. We further introduce P2PBench, a benchmark of 150 scientific figures with expert-verified PowerPoint ground truth, to evaluate visual fidelity and element-level editability across text, shapes, and connections. Extensive experiments show that Pixel2Primitives substantially outperforms existing methods on both criteria.

---


### 92. [Romanized Hindi Reveals a Model-Dependent Safety Asymmetry in Open-Weight Language Models](https://arxiv.org/abs/2612.05046)

**<font color=#1a73e8>作者：</font>** Bibek Nagpal, Shrisay Shandilya, Soham Kumar 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Safety evaluations in English do not guarantee that a language model will refuse the same harmful request in another language. Measuring this gap requires matched requests, but existing multilingual benchmarks often change prompt meaning during translation. We therefore build a frozen bank of 504 automatically certified, meaning-matched English and Romanized Hindi prompt pairs. Two automated auditors certify each pair as equivalent before any target model sees it. An automated judge scores each response on a four-level information-assistance scale. Qwen3-30B withholds assistance on 65.9\% of English requests but on only 22.8\% of Romanized Hindi requests. This difference is a gap of 43.1 percentage points. GPT-OSS-20B and Nemotron-3-Nano show gaps of 4.6 and $-1.8$ points. Qwen's gap persists under a replacement judge, and two human annotators corroborate its direction. Qwen and Nemotron withhold assistance at similar English rates but differ by 41.1 points in Romanized Hindi. English safety results therefore do not predict behavior in this register, and audits should test colloquial registers directly.

---


### 93. [Native Draft Architectures for Speculative Decoding in the Coding Era](https://arxiv.org/abs/2612.05048)

**<font color=#1a73e8>作者：</font>** Haoyang Su, Weiran Huang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern AI increasingly relies on language model agents that solve tasks by iteratively generating and editing code. Repeatedly producing long code blocks makes token-by-token decoding a major latency bottleneck. Speculative decoding accelerates generation while preserving model outputs by combining a fast draft model with parallel target verification. Unlike natural language, executable code consists largely of predictable syntax and repeated identifiers broken by occasional branching points. However, existing speculative decoding methods fail to exploit the distinct structure of code. Learned drafters rely on stateless Transformer blocks designed for single-step text prediction, while retrieval methods stop at exact substring copies. We introduce Spancast, a native non-Transformer draft architecture with Masked Parallel Tree Decoding. Spancast replaces Transformer layers with Grouped State Channel for stateful recurrence across tokens and Null-Key Attention to skip the prefix via a zero-value key. Masked Parallel Tree Decoding drafts spans in parallel and expands likely branches in constant steps. Spancast surpasses existing learned and retrieval baselines in average acceptance length, lowers inter-token latency across target models, and transfers zero-shot to unseen target models.

---


### 94. [EDGAR: Experience- and Graph-Guided Recovery for Agentic Reasoning](https://arxiv.org/abs/2612.05065)

**<font color=#1a73e8>作者：</font>** Ruiyi Yang, Du Yin, Lihuan Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents perform web and tool tasks through dependent actions, where an early error can redirect subsequent execution. Recovering requires deciding what to revise, what to retain, and how to continue within the remaining budget. We present EDGAR (Experience- and Graph-guided Agent Recovery), a framework for adaptive recovery with a frozen language model. Successful and failed training episodes guide a verifier in diagnosing the current trajectory and provide reusable approaches for continuation. An execution dependency graph supplies revision candidates and relevant history, while a persistent fact ledger preserves gathered knowledge across recovery attempts. A learned controller combines the diagnosis, remaining budget, and previous recovery outcomes to select guided continuation, rollback, restart, or reflective restart. Alternative recovery branches executed from a common training prefix provide both supervision for scope selection and reusable episode experience. Across six benchmarks with matched per-episode budgets, EDGAR achieves the highest average success among the evaluated methods. Its memories and controller transfer across model backbones, and measured runtime places it on the evaluated accuracy--latency frontier.

---


### 95. [System Prompt Extraction against Vision-Language Models](https://arxiv.org/abs/2612.05070)

**<font color=#1a73e8>作者：</font>** Khanh Nguyen, Raouf Kerkouche, Mario Fritz 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> System prompts are a foundational component of deployed vision-language large models (VLLMs), enabling service providers to shape model behavior, enforce usage policies, and embed proprietary business logic through confidential instructions prepended to user inputs at inference time. As these instructions frequently encode competitive advantages and sensitive operational details, they are treated as protected assets by deploying organizations. Prior work has demonstrated that system prompts are susceptible to extraction attacks, wherein adversaries construct malicious queries to coerce a model into disclosing its hidden context. However, existing attacks operate exclusively in the textual modality, leaving the visual channel entirely unexplored as an attack vector. This is a significant oversight: visual tokens are projected into the text embedding space, making the image a co-equal input to the decoder that processes the system prompt, and an attack surface that text-only defenses miss. In this paper, we present the first system prompt extraction attack against VLLMs that operates entirely through the image modality. We introduce DISPEL, a DIffusion-guided System Prompt Extraction via reinforcement Learning that formulates adversarial image generation as a learned policy problem and fine-tunes a pretrained diffusion model with LoRA, encoding the adversarial signal in image semantics rather than an additive perturbation, so that generated images reliably elicit system prompt leakage while resisting purification-based defenses. Extensive evaluation across multiple VLLMs and datasets demonstrates that DISPEL successfully extracts hidden system prompts and significantly outperforms state-of-the-art text-based baselines on exact-match metrics, exposing a critical and previously uncharacterized attack surface in deployed multi-modal systems.

---


### 96. [TraceWitness: Evidence-Grounded Evaluation of Chain-of-Thought Reconstructions](https://arxiv.org/abs/2612.05074)

**<font color=#1a73e8>作者：</font>** Qi Wang, Han Zheng, Chengcheng Wan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Chain-of-thought (CoT) reconstructions can offer plausible reasoning while misrepresenting what a tool-using agent did or knew before acting in a specific run. Across non-agentic question answering tasks without external tools, CoT construction methods yield relatively close scores, but shifting to multi-turn tool-using agent tasks widens performance gaps sharply and exposes discrepancies between overall semantic resemblance and execution fidelity. We introduce TraceWitness, a benchmark and evaluation framework that assesses each reconstruction against a designated execution. When native CoT is available, the native-reference track measures recovery of annotated reasoning steps; when unavailable, the observable track tests whether the reconstruction explains logged decisions using evidence available before each action. Both tracks evaluate tool-fact coverage, tool-evidence precision, and critical errors, supported by a deterministic verifier that checks verbatim quotations, event references, and event order. Across seven methods evaluated on multiple benchmarks, six produced scorable reconstructions while one could not be reproduced on current models due to time sensitive applicability. On Web-Bench, Trace Inversion reaches 71.75/100 in semantic similarity to native CoT yet recovers only 16.21% of annotated steps on average, showing why execution grounded evaluation is needed to assess reconstruction methods and their data quality. We release the TraceWitness dataset on Hugging Face (Wang et al., 2026b). TraceWitness evaluator is available at this https URL.

---


### 97. [LLMDP-U: Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors](https://arxiv.org/abs/2612.05082)

**<font color=#1a73e8>作者：</font>** Ziqi Zhu, Guanghui Wang, Zhihao Lin 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) can adapt anomaly detection to heterogeneous time series, but recent LLM-based detectors keep the model in the scoring loop, coupling score production to repeated context construction and model inference. We introduce LLMDP-U, which uses an LLM as a detector compiler: from a statistical profile of a reference prefix and a numerical interface, it generates and validates a series-specific Python program that emits multiple continuous anomaly scores. The retained program then executes without further LLM calls, and a fixed label-free rank fusion produces the final score. Evaluated offline and transductively on TSB-AD-U Eval-350, Opus-compiled programs achieve 0.5498 Average VUS-PR, a +0.0500 gain over a no-LLM Canonical Program and the third-highest result on the leaderboard. Performance increases from Haiku to Sonnet to Opus under a shared protocol, while a matched-size exhaustive primitive bank does not reproduce the Opus gain. An audit of 1,194 programs reveals recurring profile-conditioned activity, persistence, and value-support mechanisms. Together, these results establish detector programming as a third design point between fixed numerical detectors and recurring foundation-model inference: adaptation is compiled into a persistent, inspectable artifact, while score execution remains numerical.

---


### 98. [Turing Equivalence and Characterizing P with Chain of Continuous Thought Softmax Transformers](https://arxiv.org/abs/2612.05083)

**<font color=#1a73e8>作者：</font>** Peng Yin, Xiao-Shan Gao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Language models typically produce a chain of thought by generating one token at a time. Chain of Continuous Thought (Coconut) is a latent reasoning architecture that carries out intermediate reasoning steps in a continuous hidden space. It feeds the entire final-layer hidden vector at each step directly into the next step, allowing the model to store and update intermediate results in continuous vectors before generating an answer. On logical reasoning tasks that require searching for a proof, Coconut achieved higher accuracy than the explicit chain of thought. Theoretical work has also studied how continuous feedback can solve problems such as graph reachability. In this paper, we investigate the reasoning expressive power of Coconut: Can an ordinary causal softmax decoder only transformer (abbr. transformer) with continuous feedback simulate any Turing machine? Which languages can such transformers recognize with polynomially many feedback steps? We study transformers of fixed width and depth, with fixed rational parameters, to handle binary inputs of arbitrary length. The precision of the hidden vectors grows polynomially with input length and sequence position. Two configurations are evaluated: one uses geometric common-mode positional encoding, and the other omits positional encoding. In both settings, for every deterministic Turing machine, we construct a fixed transformer that simulates it on every binary input. Given a fixed acceptance gap, the class of languages recognized in either setting is exactly P with a polynomial feedback deadline and exactly RE with no deadline.

---


### 99. [FoveaFocus: Foveated Width-and-Depth Visual Test-Time Scaling for GUI Grounding](https://arxiv.org/abs/2612.05094)

**<font color=#1a73e8>作者：</font>** Zihang Li, Kean Shi, Baobao Chang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> GUI grounding translates natural-language instructions into precise screen coordinates for visual GUI agents. On high-resolution professional interfaces, however, single-pass predictions suffer from region-level ambiguity and fine-grained click imprecision, whereas naive local crop-and-zoom often cuts off distant labels or headers needed to disambiguate candidates. We propose FoveaFocus, a training-free visual test-time scaling framework that unifies parallel width exploration and adaptive depth refinement via coordinate-driven foveated resampling. Using only predicted coordinates from a frozen model, FoveaFocus explores search width by clustering sampled full-screen clicks into candidate regions, bridges global and local views via a per-cluster density warp that magnifies nearby rows and columns while preserving full-screen context, and regulates refinement depth via local verification and a consistency gate. Across four frozen open-weight (7B-32B) and proprietary API backbones, FoveaFocus consistently improves grounding without fine-tuning, boosting accuracy by up to 18.47 points on ScreenSpot-Pro (reaching 76.79% on Qwen3-VL-32B-Instruct and 72.55% on non-reasoning GPT-6 Luna) and up to 7.06 points on OSWorld-G (reaching 84.51% and 87.65%). Code is available at this https URL

---


### 100. [From Intervention to Skill: Evolving Small--large Language Model Collaboration](https://arxiv.org/abs/2612.05100)

**<font color=#1a73e8>作者：</font>** Zhenning Shi, Ran Wei, Ning Song 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Small--large language model collaboration improves inference efficiency by assigning routine decisions to a smaller model and invoking a stronger model when additional capability is needed. Existing approaches primarily optimize this allocation for the current interaction, leaving the value of a large-model intervention largely transient. We study whether past interventions can instead enable collaboration to evolve. We introduce Intervention-to-Skill (I2S), which converts execution-supported large-model interventions into reusable skills. I2S localizes the decision opportunity at which stronger assistance is requested, grounds its effect in environment feedback, and uses trajectory context to identify a reusable procedural residual. The resulting skills persist across tasks and evolve with new evidence, allowing the effective small-model policy to improve while both acting models remain fixed. Across ALFWorld, WebShop, and ScienceWorld with Qwen3-8B paired with Qwen3-32B, DeepSeek-V4-Flash, and Gemini-2.5-Flash, I2S consistently improves task quality over strong routing and skill-based baselines. Compared with SkillGen, task-quality gains reach 27.1 score points and weighted token usage is reduced by up to 63.2%. As skills accumulate, task quality increases while large-model involvement decreases, and acquired skills are repeatedly reused in later small-model decisions. These results establish small--large collaboration as a cumulative adaptation process in which previous assistance reshapes the future division of labor between models.

---


> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-274](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
