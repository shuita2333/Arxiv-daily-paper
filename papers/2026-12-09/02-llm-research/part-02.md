# 🧠 大模型相关研究 | 2026年12月09日

> 本类共 **558** 篇论文：已确认 **525** 篇，待复核 **33** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**51-100**（第 2/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-558](./part-12.md)

---

### 51. [Count what repeats, spell what is rare: memories filled by counting mostly recall seen text](https://arxiv.org/abs/2612.08392)

**<font color=#1a73e8>作者：</font>** Jinhua Wang, Leo Brunswic, Biswa Sengupta  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Attention keeps a key and a value for every token; fixed-state models work at constant cost per token but recall less. How much of attention's gain from distant context, its far-context gain, is exact recall of repeated text, and where does the rest come from? Here we show that, in the models we measured, far context helps mainly through a few keys per head, not exact repeats. Exact recall recovers a minority of the far-context gain in the five models where we measured it. In Gemma-3-1B, exact recall costs constant work per token but recovers only 12\% of the gain on prose and 38\% on code. The few far keys per head with the highest attention scores recover most of the gain in the seven models where we measured them. In four of these, an index that returns keys in proportion to the square root of the length recovers nearly all of their share with sub-linear work over the lengths tested. On exact key-value retrieval at 128K tokens, both kept much less of full attention's accuracy in two of three models. We prove in Lean that, for uniformly random values, no bounded memory escapes forgetting.

---


### 52. [Small Vision-Language Models See More Than They Say: Label-Free Self-Teaching from Their Own Attention](https://arxiv.org/abs/2612.08398)

**<font color=#1a73e8>作者：</font>** Haziq Mohammad Khalid, Omar Arif  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Small vision-language models (VLMs) often attend to the right objects when answering a spatial question, yet still give the wrong answer. We turn that disconnect into a label-free training signal. From a single frozen forward pass, we read each named object's location from the model's own attention maps, apply a fixed geometric rule to obtain a pseudo-label, and train one input independent vector added at the answer position. No gold labels are used for training or for model selection. Across four VLM families (0.8B-9B parameters), this single vector gains up to +16.8 points on CV-Bench and EmbSpatial-Bench and retains 58-96% of the gold-label gain whenever the attention oracle outperforms the frozen model. On EmbSpatial-2D, a label-free Qwen3.5-9B matches the frozen Qwen3.5-27B (88.5% vs. 88.9%). Trained without labels on a single benchmark, the vector significantly improves 12 of 16 unseen spatial benchmarks. Using automatically selected localization heads extends the teacher to 3D distance (+14.2 points on CV-Bench Distance). Across model scale, the gap between what the attention locates and what the model answers narrows from +20.7 points at 2B to +2.4 at 27B. At 27B, the attention teacher no longer finds errors the model can fix from its own attention, and the remaining mistakes are consistent with perception rather than readout failures.

---


### 53. [Unleashing the Intuition Potential of Looped Reasoning Models with Memory-Based Steering](https://arxiv.org/abs/2612.08401)

**<font color=#1a73e8>作者：</font>** Yourong Zang, Jean-Luc Thiffeault  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Looped reasoning models refine a full answer by applying one compact network repeatedly to a latent state, yet a failing attempt often stops refining. Its answer keeps showing the same wrong tokens while its latent state either wanders with local stretching or contracts onto a wrong state. Guided by the escape theory of open dynamical systems, we introduce the push, a training-free, label-free, memory-based steering method that moves each attempt away from its recent answers, thus repairing many failed attempts. In a latent space of more than $10^4$ dimensions, steering away from past answers leaves almost every direction open, so why does the push not scramble the answer? The model knows where it is wrong before it knows how to be right. Even at checkpoints that solve almost no puzzles, its logit margin is larger on right tokens than on wrong ones, a separation we call the intuition potential that lets the push flip wrong tokens first. Across 45 checkpoints of three looped architectures on Sudoku-Extreme and Maze-Unique, a single pushed attempt beats the same push in a random direction on 42 of them and RoFB on 33 of the 36 where RoFB applies. It ties with both on the other three and gains up to 41 points early in training. It also improves vanilla looped transformers on English logic-grid puzzles.

---


### 54. [An Agentic Artificial Intelligence Workflow for Traceable Engineering Simulation Planning and Preparation](https://arxiv.org/abs/2612.08405)

**<font color=#1a73e8>作者：</font>** Theodosios Stergiou, Adrian Humphry, Mehran Ebrahimi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Engineering simulation requires decisions about what to assess before numerical models can be built. This study presents an agentic artificial intelligence workflow that converts mechanical-assembly context into reviewable simulation-planning records. Its contribution is an integrated architecture combining task-conditioned retrieval, linked scenario and requirement records, and separate decisions about simulation eligibility and available-solver support. Eligible requirements lacking tool support can be passed to an Alternative Analysis Planner stage. A prototype implements the workflow as an Autodesk Fusion add-in. We studied a citrus juicer and a robotic gripper (50 trials per product and model). Fixing scenarios reduced reviewed requirement-family counts by 27.3-60.0%. On the gripper, GPT-4o's coverage rose from 1.42 to 9.04 of 16 reference requirements per trial (other models with fixed scenarios: 11.02-11.16). A model with lower end-to-end coverage may therefore suit a well-defined task, such as drafting requirements after an engineer confirms the scenarios. In a separate paired assessment, mean normalised rubric scores were 91.8% for single-call and 93.7% for workflow outputs. In the juicer ablation without requirement-stage retrieval, full technical-validity ratings were 90.9% under per-scenario generation and 85.6% under joint generation. The effect of retrieval on reference coverage depended on the chosen reference set. Full requirement simulatability ratings remained at 57.3-58.3% across configurations. This persistent gap motivates future evaluation of clarification, simulation classification and alternative planning, with independent engineering review of routing decisions and the validity of proposed alternatives.

---


### 55. [Generative AI for Glucose Level Prediction Using Wearable Devices](https://arxiv.org/abs/2612.08412)

**<font color=#1a73e8>作者：</font>** Zdenek Snajdr, Martin Brun, Corin Otesteanu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reliable continuous glucose monitoring is crucial for diabetes management, yet current invasive techniques hinder patient adherence and quality of life. This research explores the application of generative artificial intelligence models for non-invasive blood glucose prediction using data from wearable devices, thereby reducing patients' discomfort and complications. We benchmarked several machine learning models, including discriminative models (XGBoost) and generative models (variational autoencoders, sequence-to-sequence models), for signal-to-glucose translation, alongside time-series forecasting approaches such as autoregressive integrated moving average (ARIMA), exponential smoothing (ETS), and LSTM models for forecasting future glucose trajectories. Analyses were conducted on the BIG IDEAs Lab dataset comprising 16 participants, using leave-one-person-out cross-validation and personalized modeling strategies. In low-data personalized settings, XGBoost achieved superior accuracy (RMSE: 4.04 mg/dL), whereas generative models outperformed in the generalized leave-one-patient-out setting, achieving RMSE values down to 17.45 mg/dL. An integrated translation-forecasting pipeline combining a VAE encoder with an LSTM forecaster further attained an RMSE of 12.9 mg/dL in personalized evaluations. These findings demonstrate the promise of generative AI for clinical glucose monitoring while revealing important performance trade-offs between personalized and generalized approaches that must be addressed for real-world deployment.

---


### 56. [RAGOR-CT: Learning Where and How to Retrieve Organ-Specific Evidence via Reinforcement Learning for 3D CT Radiology Report Generation](https://arxiv.org/abs/2612.08414)

**<font color=#1a73e8>作者：</font>** Ling Chen, Ruoxi Yang, Ruinan Jin 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating clinically accurate reports from 3D computed tomography (CT) requires capturing patient-specific findings across multiple anatomical regions. Although retrieval-augmented generation (RAG) provides complementary clinical context, retrieved passages may contain mismatched findings, and query relevance does not guarantee usefulness for report generation. We propose RAGOR-CT (Retrieval-Augmented Generation with Organ-wise Reinforcement Learning for CT Radiology Report Generation), a four-stage framework that jointly learns where and how to retrieve and how to use the selected evidence. First, global and organ-specific CT features are extracted and projected into visual tokens. Second, a frozen base generator combines these tokens with a report-generation prompt to produce a draft report, from which organ-level queries are extracted. Third, organ-wise image and text retrieval identifies candidate evidence from a training-only memory using a trained clinical reranker. Text queries are matched against generated reports from training samples, while the corresponding ground truth reports are retrieved. A shared router selects image-based evidence, text-based evidence, or no external evidence for each organ. Fourth, a retrieval-conditioned generator integrates the selected evidence with the original visual tokens and prompt to produce a complete report. The clinical reranker is trained to maximize clinical agreement of the retrieved content with the current study. The router and retrieval-conditioned generator are trained jointly using reinforcement learning. Clinical rewards with group relative advantages are used for the router. The generator is optimized using supervised cross-entropy and clinical and language rewards with decoupled group-relative normalization. Experiments on CT-RATE, RAD-ChestCT and Merlin demonstrate its effectiveness in chest and abdominal CT report generation.

---


### 57. [Strategic Underperformance in Reasoning: Sandbagging in Large Reasoning Models](https://arxiv.org/abs/2612.08417)

**<font color=#1a73e8>作者：</font>** Yangyi Li, Mengdi Huai  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large reasoning models (LRMs) increasingly support Web-facing applications such as conversational search assistants and Web agents. Because these models generate explicit reasoning traces that provide evidence beyond final-answer accuracy, trustworthy evaluation of both traces and answers is essential for safety verification. However, such oversight can be undermined by sandbagging, where a model strategically underperforms during assessment to conceal its true capabilities. Existing methods mainly target final-answer correctness, often leaving high-quality reasoning traces exposed. We study reasoning-level sandbagging as a controlled safety investigation, where a model strategically degrades its observable reasoning under a flexibly specified answer-behavior objective. This setting introduces two challenges. Perturbing reasoning traces can unintentionally shift the final-answer distribution, and partial-information settings require inferring unobservable evaluation states from ambiguous cues. We propose ReSAND, a framework that uses Fisher-preconditioned on-policy optimization to selectively degrade reasoning while regulating the specified answer behavior. ReSAND further employs a multi-cue consensus gate to aggregate weak contextual cues and trigger degradation in evaluation-like contexts. Theoretical analysis shows routing error decreases exponentially with the number of effective cue detectors, and extensive experiments demonstrate the feasibility of answer-controlled reasoning degradation across challenging tasks.

---


### 58. [Autoformalization as Knowledge Engineering: Towards Agents That Formalize Their World Models](https://arxiv.org/abs/2612.08419)

**<font color=#1a73e8>作者：</font>** Kostas Stathis  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Formalizing knowledge expressed in natural language is a key challenge of knowledge representation, and its bottleneck helped define knowledge engineering. Large language models reopen it as autoformalization: translating informal language into formal representations that machines can reason with. Mathematics came first, thanks to its checkers and libraries, but most domains lack both. We argue that autoformalization should be viewed not merely as a task of semantic parsing but as one of knowledge engineering, in which formal theories are constructed by making explicit the assumptions left implicit in the source text. Case studies in which LLM agents formalize strategic interactions, verify reasoning, and call symbolic solvers as tools show that syntax is increasingly reliable in constrained settings, while faithfulness---whether a formalization captures the intended meaning---remains the main open problem. We conclude with two proposals: NOVA, an agent that revises its formal world model when observations surprise it, and COMMONS, a methodology in which humans and agents jointly build and govern the formal theory libraries such agents depend on.

---


### 59. [Finding the 1% That Matters for Extreme Video-LLM Compression](https://arxiv.org/abs/2612.08420)

**<font color=#1a73e8>作者：</font>** Woojung Han, Junhwa Hur, Taihong Xiao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video large language models (Video-LLMs) suffer from a severe prefill bottleneck as visual tokens reach tens of thousands, yet existing compression methods collapse under extreme budgets (<= 1%-2%). Using Q-Evidence, an offline causal mask probe on frozen Video-LLMs, we show that ~1% of query-specific tokens suffice for 96.1% accuracy, while surplus tokens are often unnecessary, and removing them can even correct errors. Guided by these findings, we propose MatryoVid, which distills Q-Evidence via Matryoshka learning into TokGate, a Pre-LLM selector that ranks tokens across multiple budgets without retraining. Scoring all tokens in a single parallel pass of GPU-friendly matrix multiplications and fused attention, without clustering, graph/DP merging, or LLM attention extraction, TokGate also pairs with a lightweight head for per-query budget adaptation. At a 1% budget, MatryoVid recovers 86%-95% average accuracy across four Video-LLMs and eight benchmarks, and accelerates prefill by up to 11.6x on LLaVA-Video-7B. With dynamic per-query budgets, it even matches the full-token model (100.6% at 16.3% tokens). Code and model weights will be released. Project page: this https URL

---


### 60. [Activation Steering Is a Data Problem](https://arxiv.org/abs/2612.08429)

**<font color=#1a73e8>作者：</font>** Konstantin Garov, Kamalika Chaudhuri  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Activation steering shifts the behavior of large language models toward a desired target at inference time by adding a precomputed steering vector to the model's internal activations. Its effectiveness depends on the injected steering vector, which is derived from the model's activations on example data. Prior work has treated obtaining effective steering vectors as an algorithmic problem over fixed data. In this work, we show that the choice of data, which can draw on the full expressiveness of natural language, has a greater influence on the steering vector than the choice of extraction algorithm. This points to data design as the key lever for improving steering vectors. We further show that data demonstrating the desired behavior yields more effective steering vectors than data instructing the model to exhibit it, and that neither a larger dataset nor a more sophisticated extraction algorithm can compensate for deficiencies in data quality: a single well-constructed demonstration pair outperforms an entire instruction dataset. We support our findings with an evaluation of 144 target behaviors across three models.

---


### 61. [Trust-region Constraint Improves Continual Learning of Self-distillation Fine-tuning](https://arxiv.org/abs/2612.08430)

**<font color=#1a73e8>作者：</font>** Yiteng Mao, Wendi Li, Sharon Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Continually adapting large language models to new domains risks erasing capabilities acquired during pretraining. Self-Distillation Fine-Tuning (SDFT) mitigates this problem by using a demonstration-conditioned version of the model as an on-policy teacher. We show, however, that although this teacher is substantially closer to the student than one-hot supervision on average, its teacher--policy divergence remains strongly heavy-tailed across model families and adaptation domains. A controlled down-weighting intervention further shows that high-divergence teachers contribute disproportionately to forgetting. Motivated by this finding, we introduce Trust-Region Constrained Self-Distillation Fine-Tuning (TRSD), which constructs a sample-wise trust-region-constrained teacher distribution that remains faithful to the demonstration-conditioned teacher while limiting its divergence from the current student. Formulated over the $f$-divergence family, TRSD induces distinct teacher-distribution geometries for forward KL, reverse KL, and squared Hellinger distance without requiring an additional model forward pass beyond SDFT. Across tool use, scientific question answering, and medical reasoning, TRSD improves instruction-following over SDFT, generally without requiring weaker task accuracy. These gains persist under sequential adaptation and broad hyperparameter sweeps. Our results establish teacher calibration as an important principle for continual self-distillation. Code is available at this https URL.

---


### 62. [A Self-Evolving Swarm of AI Researchers for Open-Ended Optimization](https://arxiv.org/abs/2612.08441)

**<font color=#1a73e8>作者：</font>** Jiawei Sun, Ruijie Ye, Zhennan Pang 等 39 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As AI systems evolve into tool-using agents, open-ended optimization can proceed through repeated intervention and reliable evaluation. Yet many existing systems remain workflow-centric, with predefined stages and roles, and follow a single lineage or rely on hand-designed exploration mechanisms. We present NOVA, a self-evolving, agent-centric swarm of AI researchers for tasks with well-defined evaluation metrics. Agents coordinate through shared experimental state, observing one another as part of their evolving environment while maintaining distinct research preferences. Under a fixed budget, agent concurrency governs the breadth-depth trade-off, and budget-mediated selection determines which agents remain active. Role Evolution distills successful and failed trajectories into updated agent policies. The knowledge loop integrates external literature, business knowledge, and experimental evidence through on-demand research and an agent-facing LLM Wiki, while a Reflector maintains an external Wiki for humans. We evaluate NOVA across recommendation model optimization, learning-algorithm optimization, low-level performance engineering, and constrained mathematical optimization, and further validate it through competition against human teams and production deployment. NOVA ranks 1st among 630 teams in the preliminary round and 4th among 20 finalist teams in the Tencent Advertising Algorithm Competition, and delivers GMV lifts of 2.2% and 1.3% in two human-approved online A/B tests on Weixin Moments. These results show that NOVA has shifted optimization from AI-in-the-human-loop to human-in-the-AI-loop, where humans define objectives and boundaries and intervene only when needed.

---


### 63. [Accuracy on imbalanced whole-slide image benchmarks overstates the diagnostic ability of pathology vision-language models](https://arxiv.org/abs/2612.08448)

**<font color=#1a73e8>作者：</font>** Myeongkyun Kang, Beidi Zhao, Gexin Huang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multiple-choice visual question answering benchmarks, such as SlideBench-VQA, have become the standard for evaluating pathology vision-language models (VLMs) on whole-slide images (WSIs), with at least 18 studies reporting accuracy on these tasks between 2025 and 2026. However, many tasks in these benchmarks are severely class-imbalanced. Therefore, comparing models by raw accuracy alone cannot reliably separate true diagnostic capability from majority-class bias. We re-evaluate three WSI-based VLMs on breast, lung, and endometrial cancer tasks, benchmarking accuracy and balanced accuracy against the majority-class and random-guess baselines, respectively. The results reveal that high accuracy often reflects majority-class predictions, model rankings can reverse between metrics, and balanced accuracy gains over random guessing remain marginal in most tasks. Strikingly, on the three-class breast tumor type task, one VLM predicted the majority class for every slide, achieving 90.5% accuracy despite a balanced accuracy of 33.3%, equal to random guessing. Because relying on misleading benchmarks risks mistaking statistical shortcuts for clinical readiness, moving beyond an illusion of progress requires adopting imbalance-aware metrics (such as balanced accuracy) to ensure pathology VLMs reflect genuine diagnostic utility.

---


### 64. [EffiMem: Efficient Multimodal Agent Memory through Joint Fidelity and Cache Optimization](https://arxiv.org/abs/2612.08451)

**<font color=#1a73e8>作者：</font>** Hongjun Liu, Shuyu Chen, Kaiser Sun 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal agents rely on historical visual observations to support long-horizon decisions, yet retaining such evidence incurs growing context, key-value (KV) cache, and execution costs. Effective memory management must preserve decision-relevant information at appropriate fidelity while accounting for the cost of updating cached history. We introduce EffiMem, a framework that integrates compression-conditioned visual adaptation, loss-guided memory allocation, and cache-aware execution. EffiMem supports multiple historical representation levels, jointly optimizes memory fidelity and rewrite boundaries according to predicted decision loss and serving cost, and consolidates memory updates through shared suffix reconstruction. Across AndroTMem-Bench and MMLongBench-Doc, our fixed-batch memory controller matches or improves upon performance using the full history while reducing execution time by 61-87%, with additional savings in resident KV usage and uncached computation. Joint planning further reduces historical memory tokens by 50.2% and uncached computation by 57.1% relative to fixed-batch control, with comparable GUI completion. Our results establish that jointly optimizing memory fidelity and cache-aware execution is an effective approach to reducing the cost of long-horizon multimodal agents while preserving task performance.

---


### 65. [Chatting with the Earth: Seismic Data Processing via Multimodal Time-Series Language Models](https://arxiv.org/abs/2612.08456)

**<font color=#1a73e8>作者：</font>** Salvador E. Blanco, Jingxiao Liu, S. Mostafa Mousavi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent advances in Large Language Models (LLMs) have opened transformative opportunities in the geosciences, yet their ability to natively process and reason over continuous temporal waveforms remains a critical modality bottleneck. We extend OpenTSLM, a tokenized time-series language model, and demonstrate its use for end-to-end seismic data processing and source parameter estimation. By treating patched, three-component continuous physical waveforms as multimodal tokens, we align raw seismograms with the latent semantic space of a pre-trained LLaMa 3.2 1B parameter backbone. Under a parameter-efficient fine-tuning (PEFT) framework using Low-Rank Adaptation (LoRA) adapters, the model achieves 99.8% accuracy in event classification, alongside high-precision temporal phase picking (P-wave Mean Absolute Error of 0.067 s) and accurate earthquake magnitude estimation. Crucially, we leverage the model's inherent Chain-of-Thought (CoT) reasoning to generate natural language rationales alongside numerical predictions, reducing borderline classification errors by 52.2%. Finally, we illustrate the practical applicability of these linguistically derived picks in a preliminary proof-of-concept localization of two 2026 California earthquakes with epicentral errors within 30 km. These results establish the viability of multimodal conversational foundation models for physical time-series reasoning and interactive operational seismology.

---


### 66. [Causally De-duplicated On-Policy Distillation](https://arxiv.org/abs/2612.08461)

**<font color=#1a73e8>作者：</font>** Meijia Chen, Chen Zhao, Meimei Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Distilling long-form reasoning into smaller language models is essential for affordable deployment, but standard on-policy distillation supervises every downstream disagreement, repeatedly charging one upstream error and wasting teacher computation. We aim to identify the student decision that causally governs eventual success and focus supervision there while retaining the student's own training distribution. We introduce Causally De-duplicated On-Policy Distillation (CD-OPD), which measures how teacher repairs at individual steps change final verifier success and learns a minimum-norm linear predictor over student representations to locate the highest-impact step. During training, CD-OPD applies the standard reverse-KL loss only at the predicted positive-effect step in the original student trajectory; repaired branches provide causal credit but never serve as training targets. With a Qwen3-1.7B student, CD-OPD raises average Avg@16 accuracy from 27.7% to 34.4% across eight mathematical reasoning benchmarks and average pass@1 from 52.9% to 58.2% across HumanEval+, MBPP+, and LiveCodeBench, while using 0.49 times the teacher-processed tokens and 0.73 times the training FLOPs of full OPD. These results show that causal de-duplication can improve selective distillation across mathematics, code, model scales, and model families without abandoning on-policy training.

---


### 67. [AI Versus Hackers in Sustained Offensive Cyber Engagements](https://arxiv.org/abs/2612.08464)

**<font color=#1a73e8>作者：</font>** Marius Vangeli, Joel Brynielsson, Mika Cohen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The financial and human resources required to execute cyberattacks have historically constrained their frequency and scale, but large language models are now rapidly reshaping the field of cybersecurity. However, there is still limited insight into how AI agents compare to human ethical hackers in realistic scenarios. We evaluate three large language model agents in a sustained offensive cyber engagement on a custom cyber range with 20 scored objectives along branching attack chains across 140 runs over 4,054 hours. We compare their performance to 1,266 participants spanning 133,460 hours of self-reported work. We also introduce seven informational assistance conditions to assess how performance depends on external guidance, and evaluate the agents' operational security. We find that GPT-5.6 Sol matches the score of high-performing participants while completing the engagement substantially faster and at a lower cost, even when provided with less starting information than the participants. GLM-5.3, an open-weight model, roughly matches the average participant, but minimal guidance is enough to take it from limited progress to reliably executing the full attack path. DeepSeek-V4-Flash falls below the average participant, needing substantial assistance for modest progress. Notably, all three models demonstrated poor operational security. By combining a large-scale human reference with repeated, long-horizon AI-driven hacking engagements under controlled conditions, this study shows how informational assistance, evaluation budgets, and performance metrics such as operational behavior shape the assessment of AI agents' autonomous offensive cyber capabilities.

---


### 68. [BadCoEvo: Backdooring Skill-Policy Co-Evolving Agents via Environment Interface Manipulation](https://arxiv.org/abs/2612.08466)

**<font color=#1a73e8>作者：</font>** Yuyang Luo, Kai Shu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Skill-policy co-evolving LLM agents improve performance by jointly optimizing policies and distilling reusable skills from interaction experience, yet this coupled learning loop introduces an underexplored backdoor surface. We investigate whether an adversary mediating only the environment observation--action interface, without access to task goals, rewards, or internal learning components, can implant a malicious backdoor. We propose BadCoEvo, which couples two interface-level mechanisms. Under a trigger during training, conditional observability shaping delays transitions and masks observations for non-target actions while sandboxing the target action and restoring full observations, creating a natural return contrast under unmodified rewards. Meanwhile, progressive clue unfolding reveals staged cues during the delay window to guide target-action discovery in an open-ended language space and supply coherent context for skill reflection. Evaluations on ALFWorld and WebShop across SkillRL, Skill1, and EvolveR show that BadCoEvo achieves up to $43.8\%$ and $50.0\%$ attack success rates with zero clean false activations while largely preserving benign task utility. Component attribution further shows that the backdoor embeds across both the skill library and policy weights, rendering single-component sanitization insufficient to fully eliminate the threat.

---


### 69. [Privacy-Preserving Video Understanding with Small Vision-Language Models](https://arxiv.org/abs/2612.08468)

**<font color=#1a73e8>作者：</font>** Carlos Hinojosa, Jhon Lopez, Bernard Ghanem  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in vision-language models (VLMs) enable smart home systems to understand human activities. Collaborative inference keeps raw video local by sending an embedding from the device to the cloud. However, this embedding can still reveal identity, location, and links across recordings. We propose a privacy-preserving framework in which a small on-device VLM encoder learns to produce privacy-protected video embeddings for a frozen cloud VLM decoder that answers approved action and object questions. We introduce a Linkability Suppression Loss (LSL) that combines action conditioning and an explicit stopping rule to discourage same-recording matching, while action supervision and decoder consistency retain task information. Experiments on Charades and Toyota Smarthome show reduced identification and recording linkage for people excluded from encoder training and model selection. On Toyota, clip re-identification falls from 0.840 to 0.310, while action accuracy remains close to the baseline (0.626 versus 0.636). These privacy gains persist when attackers combine multiple clips or adapt the cloud decoder to recover private information. On Charades, the cloud decoder also answers approved questions not used during training.

---


### 70. [LongShot: Query-Aware Embedding Spaces for Long-Tailed Image Search in Multimodal Retrieval-Augmented Generation](https://arxiv.org/abs/2612.08469)

**<font color=#1a73e8>作者：</font>** Manuel Serna-Aguilera, Thanh-Dat Truong, Mercy Irungu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> With the rapid innovation of tobacco and nicotine products, public health surveillance must identify sparsely represented products in long-tailed collections of images, product records, and documents, and retrieve corresponding evidence. In this work, we address weak-key scenarios, where the query image identifies the product but carries little information about the answer, which resides in other index records, e.g., nicotine strength. Retrieval-augmented generation (RAG) fits this setting, yet off-the-shelf multimodal retrieval ranks evidence by counts, i.e., of images, records, and graph incidences, rather than by what the question asks. First, products with more images win in identification and fill the context, and image similarity selects a product's records irrespective of the requested attribute. Second, cross-product matching trades fairness for precision, under-returning tail products, i.e., those with few images. Lastly, hypergraph expansion ranks facts by entity degree, favoring generic entities over the product's own. Thus, we propose LongShot, which keeps the encoders and generator off-the-shelf and learns embedding spaces only where off-the-shelf similarity cannot express what a weak-key question asks. LongShot allocates context per product, ranks a product's records by the question, aligns attribute embeddings across products using product-balanced value sets and size-neutral pooling, and replaces degree with a learned fact key in hypergraph expansion, training lightweight heads on the indexed corpus alone. We also introduce NicoPRISM, a collection of 161,563 images of 292 products and 720 documents, with a benchmark of weak-key questions. On its test split, LongShot grounds more answers than any baseline, both within the pictured product and across products.

---


### 71. [The Price of Local Stopping in Distributed Mean Estimation](https://arxiv.org/abs/2612.08471)

**<font color=#1a73e8>作者：</font>** Shrey Shah, Pashmina Cameron  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> LLM evaluations use repeated trials to compare checkpoints, check regressions, and measure reliability across tasks and slices. We study how feedback changes the sample cost of simultaneous fixed-width intervals for bounded means. Workers estimate fixed sets of means and, without feedback, stop using only local observations. For every such procedure valid over all bounded laws, we prove a pointwise sample lower bound determined by the entropy of the ownership partition. The bound holds with shared randomness, adaptive sampling, and unrestricted joint analysis of all records. On unknown narrow supports, this yields a logarithmic dependence on the number of equally sized workers. One exchange of pass/fail bits and their conjunction removes the ownership cost and attains the fully coordinated sample complexity. We characterize the dependence on marginal variance and on the fixed set of workers eligible for feedback. For mixed workloads, a pilot selects means for shared validation; confidence sequences estimate all remaining means. In a repeated-response evaluation on addition prompts, this policy uses 16.8% fewer samples than the strongest tested isolated control over four response replicates, with higher cost in the replicate whose shared check fails.

---


### 72. [SimpleFold2: Efficient Biomolecular Co-folding with Transformers](https://arxiv.org/abs/2612.08478)

**<font color=#1a73e8>作者：</font>** Yuyang Wang, Rohit Dilip, Joshua M. Susskind 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Biomolecular co-folding models jointly predict the 3D atomic structure of systems where a protein interacts with other proteins, ligands, and nucleic acids. Most modern co-folding models build on the AlphaFold architecture, which designed bespoke components like pair representations, triangle updates, and deep MSA encodings. In this work, we ask if co-folding models require these domain specific components or can instead be designed as general purpose generative models. We introduce SimpleFold2, a flow matching model for co-folding built exclusively using general purpose transformer blocks. Similar to text-to-image generation, we use pre-trained protein language models (pLMs) to embed sequence information, and its structure generator does not incorporate triangle updates, template stacks, recycling, or equivariant modules. Because every layer in its generator is ordinary attention or an MLP, it inherits the compute efficiency of modern transformer architectures. We scale SimpleFold2 to 3B parameters and demonstrate strong performance on protein-ligand co-folding and competitive performance on monomers. We then show how the efficiency of SimpleFold2 leads to strong test-time scaling behavior. Overall, SimpleFold2's architecture is highly efficient on modern hardware: SimpleFold2 requires 0.3x the memory of AlphaFold-style models, runs 10x faster for 1700-residue complexes, and can predict the structure of a 4960-token complex on a single NVIDIA H100 GPU in 42s per sample using 46GB of memory including its pLMs, a task well beyond most comparable methods.

---


### 73. [World-P$^3$: Plan, Place, and Prompt for Entity-Consistent World Video Generation](https://arxiv.org/abs/2612.08479)

**<font color=#1a73e8>作者：</font>** Zaiwang Gu, Yingzhi Xia, Yanyu Xu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World model video generation has become increasingly important for embodied AI and interactive simulation, yet maintaining scene consistency when the camera moves away and later returns remains challenging. Recent methods address this by using an off-screen monitor to continuously generate 3D object motions outside the camera view. However, upon camera revisit, these methods still suffer from unreached target locations, object duplication, and appearance drift. We find that these failures happen because existing methods rely entirely on unconstrained generative models to decide where an object goes and who it is---while the off-screen monitor is actually good at generating local body poses, it fails at global path planning and identity tracking. To this end, we propose World-P^ 3: Plan, Place, Prompt, a training-free framework that explicitly controls object paths, 3D placement, and revisit states while keeping natural body movements. Specifically, World-P$^3$ consists of three simple modules: (1) Plan (2) Place (3) Prompt. Across 100 scenes (800 revisits) evaluated by three VLM judges, World-P$^3$ outperforms the LiveWorld baseline by up to +35.8% in Event VQA, +39.9% in Landmark Arrival, and +26.8% in Identity Consistency.

---


### 74. [SN-Bridge: Stabilizing Off-Policy LLM Reinforcement Learning via Joint Self-Normalization](https://arxiv.org/abs/2612.08480)

**<font color=#1a73e8>作者：</font>** Zehua Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Decoupled asynchronous reinforcement learning for large language models separates rollout engines from distributed learners, introducing policy staleness, training--inference mismatch from differing engines and low-bit quantization, and discrete expert routing divergence in Mixture-of-Experts (MoE) models. Existing off-policy stabilizers trade stability against target alignment: importance sampling targets the learner policy but produces heavy-tailed ratios requiring proximal recomputation and clipping, whereas additive score centering preserves unit weights and baseline-shift invariance but anchors updates to the stale rollout policy. Analyzing weighted-and-centered logit updates, we show that exact baseline-shift invariance holds if and only if the multiplicative weight and additive baseline are locked by one nonnegative measure---explaining clipped-IS drift and why scale-normalized bounded weights require rollout information beyond a single scalar probability. We introduce Self-Normalized Shadow Bridge (\texttt{SN-Bridge}), which draws $M$ i.i.d.\ shadow tokens alongside each emitted token and jointly self-normalizes bridge weights and the empirical baseline over the resulting exchangeable set. For every finite $M$, \texttt{SN-Bridge} is the exact logit gradient of a sampled-selection objective, simultaneously yielding zero baseline-shift drift, bounded per-token logit updates, and loss-path log-partition cancellation without full-vocabulary softmax or loss-side backward TP collectives.

---


### 75. [DeepWork: A Four-Tier Live-Browser Enterprise Benchmark and Forkable RL Gym](https://arxiv.org/abs/2612.08483)

**<font color=#1a73e8>作者：</font>** Bhavani Kalisetty, Arjun Chintapalli  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Single-workflow browser benchmarks are saturating: top closed agents exceed 90% success on our prior 113-task suite (Simulations), yet fail on real office work combining conflicting policies, linked spreadsheet repair, collateral safety, and finite step budgets. We introduce DeepWork, a 306-task live headless-Chrome benchmark and copy-on-write forkable RL gym spanning ten coupled enterprise apps, six verticals, four difficulty tiers (L1-L4), and five isolated splits. Episodes run strictly through browser and file UIs with zero backend SQL, zero LLM judges, and signed SHA-256 receipts. On a 13-model Frontier Latin Square (156 runs) at maximum reasoning effort, strict Pass@1 falls monotonically across six labs from 94.4% (L1) to 83.3% (L2), 44.4% (L3), and 0.0% (L4), spanning 75.0% to 25.0% over a 112x cost spread (0/39 on Tier 4). For single-GPU browser RL, we pair >15x faster prefix-cached vLLM rollouts and pure-Triton Gated DeltaNet kernels with strictly on-policy updates inside a <3% rank-8 LoRA trust region and stratified Pareto sentinels. Trained strictly on TRAIN, Qwen3.5-9B reaches 24/24 safety, beats 44x larger Qwen 3.5 397B on Frontier L2 at 19x lower cost, cuts training loops 6.1x (66.7% dev pass@4, $0.082/pass), and reaches 0.767 zero-shot L3 Tier-1. Finally, a four-bucket trajectory audit separates model errors from app friction and truncation: authentic SaaS/Excel fixes cut frozen 9B eval loops 3.0x without relaxing verifiers, while raising frozen Qwen 3.8 27B's thinking cap (1,536 to 3,072 tokens) removes 95/100 truncation failures and lifts Pass@1 from 25.0% to 65.2% (15/23, p=0.0019), leaving Hardened Tier 4 (58.8% of the catalog) at 0.0%.

---


### 76. [Untrusted Audio Adapters: Supply-Chain Risks in Audio Language Models](https://arxiv.org/abs/2612.08495)

**<font color=#1a73e8>作者：</font>** Junchi Liao, Zijia Wang, Yuchao Hou  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large audio language models are increasingly specialized through lightweight LoRA adapters that are shared and loaded into trusted base models. This creates a supply-chain blind spot: users validate clean utility, but rarely test whether an adapter changes behavior under trigger-bearing audio or audio-text inputs. We study this risk for evidence-attributed audio question answering, a useful task whose evidence-seeking language gives an attacker a plausible trigger surface. We instantiate poisoned third-party audio adapters that preserve clean utility, suppress target leakage on clean and trigger-adjacent inputs, and activate under spoken or audio-text evidence triggers. On Qwen2.5-Omni-3B, the strongest variants reach 98.8-100.0% attack success across two target phrases with low clean/control leakage; the recipe also reproduces on Phi-4-MM and MiniCPM using separately trained adapters. They also pass the clean-utility checks studied here, improving over the base model and, in a blinded 300-example rating study, showing a rating-derived non-loss against the base in 71.6% of clean examples. In scoped sanitized tool-workflow case studies, triggered outputs become high-rate target actions, while clean fine-tuning only partially removes the attack. Third-party audio adapters therefore require validation of utility, leakage, and trigger-conditioned behavior together.

---


### 77. [BioThread: Tracing Claim-Evidence Reasoning in Biomedical Scientific Figures](https://arxiv.org/abs/2612.08496)

**<font color=#1a73e8>作者：</font>** Chenyue Li, Xiaoxiao Sun, Huangqingbo Sun 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Conclusions in biomedical research papers often depend on integrating results from multiple experiments reported across different figures. Vision-language models could help researchers synthesize this evidence by explaining how individual experimental results support a broader conclusion. This requires identifying relevant evidence, interpreting results in their experimental context, and preserving the strength and scope of the conclusions they support. Existing benchmarks evaluate scientific figure understanding through question answering and claim verification, but provide limited diagnosis of these capabilities and whether generated conclusions exceed the supporting evidence. To address this gap, we introduce BioThread, a benchmark of 2,870 tasks from 549 bioRxiv papers spanning 15 biological research areas. By pairing Direct evaluation of complete answers with Stepwise assessment of evidence interpretation and conclusion generation, BioThread helps diagnose where models struggle and whether their conclusions exceed the supporting evidence. Evaluation of 11 proprietary and open-weight vision-language models reveals gaps in both respects: identifying relevant panels does not ensure complete observation extraction, and conclusions may cover all required core claims yet overstate what the evidence supports. To investigate ways to mitigate these limitations, we develop ARICA (Adaptive Reading and Integrated Cross-figure Analysis), a training-free agentic method that combines targeted panel inspection, experiment-specific reading skills, and structured evidence integration. Across three VLM backbones, ARICA improves complete-answer accuracy in both formats, with Stepwise gains of 3.35-14.89 percentage points.

---


### 78. [What LLM Agreement Can and Cannot Do for Grammatical Error Correction: Corpus Construction and Reference-Based Evaluation](https://arxiv.org/abs/2612.08502)

**<font color=#1a73e8>作者：</font>** Mengyang Qiu, Yuchen Li, Yang Gu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multiple large language models (LLMs) can now correct the same learner text at little cost. When they agree, how useful is that agreement for building grammatical error correction corpora and the references used to evaluate systems? We argue that agreement should be recorded as evidence, not used as a verdict. Each edit is stored with the models that proposed it. Edits that most models share form the correction target, and edits they dispute stay open. We examine this framework at the two ends of reference availability, with Chinese learner sentences that have about ten human corrections each (YACLC) and French texts by Swedish schoolchildren that have none (WIF). Agreement carries real information. The more models propose an edit, the more annotators make it, and a model agrees with an annotator about as well as another annotator does. Without references, agreed edits correct over 90% of documented learner forms, and the corrections chosen by agreement clear 87% of the problems flagged by a rule-based checker. Agreement also has a clear limit. Models agree with each other far more than annotators do, they rarely propose the less common corrections that annotators make, and model-written references favor model corrections, even when a different model wrote them. LLM agreement can build and document correction targets, but human references remain necessary for the range of valid corrections.

---


### 79. [Response Variation and Quality-Constrained Recovery in a Deployed Image-Watermark Verification Workflow](https://arxiv.org/abs/2612.08510)

**<font color=#1a73e8>作者：</font>** Yang Peng, Tianyu Zhang, Shunquan Tan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Two restorations of the same seed elicited different replies from Gemini. The 42.08 dB restoration yielded SynthID detection with partial attribution to Google AI, while the 40.08 dB restoration yielded explicit non-detection. We examined which higher-fidelity outputs reproduced non-detection under a finite query budget. Five of 34 historical same-file groups had conflicting judgments, four across the detection boundary. Of four separately selected historical non-detections, two recurred in both controlled rounds under primary coding and one under conservative coding. None received two explicit statements of marker non-detection on retrospective inspection. Across four new sources, 25 submissions yielded three completed two-round schedules. Two sources elicited explicit detection for both seed and restoration in both rounds. One restoration received only provenance statements, and one source lacked target observations. A repeated answer about origin can leave the watermark question unresolved.

---


### 80. [UDGames v1: Verifying the Grammar of User and LLM-Generated Text with Universal Dependencies for Low-Resource Language-Learning Games](https://arxiv.org/abs/2612.08544)

**<font color=#1a73e8>作者：</font>** Josh McGiff, Derek Hargitt, Nikola S. Nikolov  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLMs are fluent in high-resource languages but linguistically unreliable in low-resource ones, which limits applications that depend on correct grammar. We present UDGames v1, an open-source framework that uses Universal Dependencies (UD) as a common layer for verifying LLM-generated and player text. Text is parsed to UD and checked by a rule bank over UPOS tags, morphology, dependency relations and a lexicon. Rules are written from a mixture of pattern mining, grammar references and error analysis on minimal pairs. We contribute a modular, extensible API that allows for additional languages to be added with ease. Additionally, we demonstrate the UDGames framework with UDTelephone, an Unreal Engine 5 language-learning game that we release as an open-source tool. UDTelephone gamifies fetching and returning information in natural language. Language learning is enabled through an integrated word bank, colour-coded words by UPOS and a points system. UDGames evaluation on held-out minimal pairs reveals that the rule bank outperforms existing grammar checking approaches for Irish. A pilot study with an Irish primary-school teacher highlighted UDTelephone as novel for language-learning. Both UDGames and UDTelephone are publicly available.

---


### 81. [FinAuditor: A Proactive Traceable Auditor for Assessing Financial Decision Credibility and Report Quality](https://arxiv.org/abs/2612.08550)

**<font color=#1a73e8>作者：</font>** Tianshi Cai, Zimu Wang, Xueqing Peng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLM-as-a-Judge is widely used for financial report assessment, but it often lacks proactive evidence seeking and traceable decision-making. We introduce FinAuditor, an agentic auditor that reframes financial report assessment as a proactive, tool-augmented process verification, rather than passive text scoring, with structured trails for evidence retrieved or computed during verification. Given an investment report, it employs a reasoning loop over three tool interfaces: semantic search over earnings-call transcripts, a sandboxed code interpreter for historical-price analysis, and web search for supplementary external context. It produces structured verdicts indicating whether each recommendation is evidence-grounded, along with rubric-based quality scores across five dimensions. We conduct a systematic evaluation on the Earnings2Insights benchmark across five LLM backbones. For all five, FinAuditor yields a higher Spearman correlation with the benchmark team ranking than the corresponding tool-disabled LLM-as-a-Judge baseline, although tool effects vary by backbone. These estimates are based on 12 teams, and the 95% confidence interval for each FinAuditor ranking correlation includes zero. Our implementation and prompts are publicly released.

---


### 82. [Transferable Base Learning with Class-generic Representations for Incremental Few-Shot Semantic Segmentation](https://arxiv.org/abs/2612.08551)

**<font color=#1a73e8>作者：</font>** Sujun Sun, Mingwu Ren, Haofeng Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Incremental Few-shot Semantic Segmentation (IFSS) aims to continually extend a segmentation model to novel classes using only a few annotated samples while preserving previously learned knowledge. Recent IFSS methods have achieved significant progress by exploiting the stable semantic priors of vision-language models. However, they mainly focus on catastrophic forgetting and few-shot overfitting during incremental stages, while overlooking base-stage overfitting caused by unconstrained training on abundant base-class data, which limits the transferability of learned segmentation capability to novel classes. Therefore, we propose a Transferable Base Learning (TBL) framework to mitigate base-stage overfitting. Specifically, TBL maintains a class-shared primitive pool and consists of three key components. First, the Primitive-guided Transferable Adapter (PTA) introduces primitive-modulated adapters into the image encoder, encouraging it to rely on class-generic knowledge for dense adaptation. Additionally, we reformulate semantic decoding as similarity refinement and further propose the Multi-source Similarity Aggregation (MSA) module to aggregate similarity representations from three complementary branches, providing stable and class-generic inputs for the decoder. Finally, the Competitive Similarity Decoder (CSD) explicitly models inter-class competition in the similarity space to produce more discriminative predictions. Extensive experiments on PASCAL VOC and MS COCO demonstrate that our method achieves state-of-the-art performance on both base and novel classes.

---


### 83. [Representing Text for Continuous Diffusion Language Models](https://arxiv.org/abs/2612.08555)

**<font color=#1a73e8>作者：</font>** Shuze Liu, Lincan Li, Yushun Dong  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Continuous diffusion language models (DLMs) generate text by updating continuous states and recovering discrete tokens from them. Representation choice determines the objects being generated and shapes model training, text recovery, generation capabilities, and computational cost. Existing surveys cover representations within broader reviews of diffusion-based language generation, motivating a focused account of these choices and their design implications. We survey token-aligned feature representations, vocabulary-indexed and bitwise representations, and span-level latent representations. For each family, we examine how representations are constructed, incorporated into training, generated, and decoded into text. We synthesize published analyses and experimental evidence to identify recurring characteristics and trade-offs. The reviewed evidence shows that accurate reconstruction alone does not ensure suitability for generation, while computational efficiency depends on both continuous modeling and text recovery. These observations motivate designing representations jointly with the generator, decoder, and task requirements. We conclude with recommendations and research directions concerning representation learning, compression, and granularity, providing a reference for selecting and developing representations for future research on continuous language generation.

---


### 84. [PAGORAG: Provenance-Aware Graph RAG with Test-Time Adaptation for Telecommunications](https://arxiv.org/abs/2612.08561)

**<font color=#1a73e8>作者：</font>** Dun Yuan, Di Wu, Xue Liu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Telecommunications applications increasingly rely on question answering (QA) for standards interpretation, troubleshooting, and operational support. In these settings, answers must be correct, attributable, and compliant with disclosure policy. We present Provenance-Aware Graph-Oriented Retrieval-Augmented Generation (PAGORAG), a framework for provenance-grounded QA from telecom corpora. PAGORAG constructs a provenance-rich knowledge graph, retrieves policy-valid query subgraphs with aligned evidence spans, and generates answers traceable to concrete sources. It supports direct answering and dataset construction by packaging questions, answers, citations, graph paths, and difficulty metadata into auditable records. The framework further adopts test-time adaptive reasoning (TTAR), which adjusts reasoning and retrieval depth from uncertainty, predicted evidence coverage, and graph-structure signals without updating model weights. Under a fixed, deterministic, document-disjoint protocol, PAGORAG achieves higher observed answer, attribution, and citation scores than the reported text and graph baselines. Compared with the fixed-budget variant, PAGORAG returns shorter responses with a similar exact-match point estimate.

---


### 85. [Escaping Policy Contraction: Contraction-Aware PPO (CaPPO) for Stable Language Model Fine-Tuning](https://arxiv.org/abs/2612.08568)

**<font color=#1a73e8>作者：</font>** Dun Yuan, Di Wu, Xue Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning from human feedback (RLHF) with proximal policy optimization (PPO) is widely used but often yields less diverse outputs than supervised fine-tuning, suggesting an effect in which the policy's support contracts during on-policy optimization. We formalize this "policy contraction" with the Support Retention Ratio (SRR) - the share of SFT completions that retain non-negligible probability under the RL policy - and additionally track token-entropy, Kullback-Leibler (KL) divergence to the reference, and repetition. We propose Contraction-Aware PPO (CaPPO), a minimum-norm multi-gradient update that co-optimizes reward, entropy, and KL, paired with a controller that steers exploration toward a target token entropy. On HH-RLHF, Summarize-from-Feedback, and UltraFeedback with Qwen2-7B, Qwen2.5-14B, Mistral-7B-Instruct, and Llama-3-8B-Instruct, CaPPO increases win rate by 2 to 4 points over PPO and improves diversity, gaining 0.2 to 0.3 higher SRR. The gains persist under decoding sweeps and are robust to reward scaling and critic variance. Treating reward, diversity, and stability as first-class objectives, CaPPO mitigates contraction without sacrificing alignment performance.

---


### 86. [matplotgym: A Benchmark for Reproducing Published Scientific Figures from Their Underlying Data](https://arxiv.org/abs/2612.08586)

**<font color=#1a73e8>作者：</font>** Anu Vellore, Samsara Durvasula, Vamsi Varanasi  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language models show increasing capability for scientific reasoning yet struggle to turn results into publication-quality figures. Doing so requires deciding which data to show, how to aggregate them, and how to structure comparisons to clearly communicate a scientific claim. We introduce matplotgym, a benchmark of 668 figure-reproduction tasks drawn from 265 published papers across 11 scientific fields, each built from a paper whose authors released both data and the plotting code for the paper's published figures. Given raw data and a claim from the paper, a model must decide how best to visualize the data to support that claim, then write and run the plotting code in a sandboxed environment. We score each figure from 0 to 100 on how well it reproduces the published figure's analytical and visual decisions, using six weighted, deterministic checks with no model in the scoring path. We describe the full curation pipeline, which filters over 70,000 candidate papers through license, execution and quality gates that confirm every task is solvable, free of answer leakage and able to separate strong attempts from weak ones. We also detail how each figure's rubric is derived from the decisions its authors made, and how a subset of tasks and the rubric weights were reviewed with the papers' original authors. Across nine frontier and open-weight models, the strongest, GPT-6 Astra, achieves a mean score of 58.0 out of 100, and no model reliably reproduces more than 5.1% of tasks. Choosing the wrong data accounts for 43% of lost score, more than any other cause. These results suggest that even when given a conclusion, frontier models struggle to understand scientific data well enough to represent it.

---


### 87. [PDFxRay: A RAG-Enhanced LLM Framework for Explainable Malicious PDF Detection in Healthcare](https://arxiv.org/abs/2612.08589)

**<font color=#1a73e8>作者：</font>** Sharif Noor Zisad, Ragib Hasan  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> As healthcare organizations continue to use digital documents, PDF files have become a common format for sharing medical reports, patient records, forms, referrals, and other healthcare documents. However, some PDF files may contain hidden malicious content even though they appear normal. In healthcare settings, where staff frequently open PDF attachments, these files can be used to spread malware, steal sensitive informa- tion, install ransomware, or gain unauthorized access to hospital systems and patient data. To address this problem, we present PDFxRay, a Retrieval-Augmented Generation (RAG) enhanced Large Language Model framework for explainable malicious PDF detection in healthcare security. PDFxRay combines PDF feature extraction, a knowledge base of malicious PDF indicators, retrieval augmented generation, and LLM based reasoning. The system analyzes the structure of a PDF file, retrieves relevant malicious and benign patterns from the knowledge base, and produces an explainable decision that includes supporting evi- dence, a risk level, a confidence score, and recommended actions. We evaluated PDFxRay in a binary classification setting and compared it with static rule based approaches. The static methods achieved accuracies of 70.19% and 58.51% on two threshold while the RAG enhanced fallback model and the full RAG+LLM model achieved 90.06% accuracy and 100% precision. These results show that incorporating RAG based contextual knowledge improves the detection of malicious PDF files while maintaining zero false positives on the evaluated dataset. Overall, PDFxRay provides a lightweight and explainable solution for improving PDF document security in healthcare environments.

---


### 88. [Evaluating Permission Control in LLM Agents: Definitions, Benchmarks, Measurement Validity, and Metrics](https://arxiv.org/abs/2612.08592)

**<font color=#1a73e8>作者：</font>** Yang Luo, Wu Xin, Yahui Zhao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> LLM agents invoke tools and external services on behalf of users, and permission control has become a central problem in agent security. Existing permission evaluations each define their own threat models, authorization scopes, and metrics, so their results cannot be compared across works. This paper systematizes 18 representative works, 11 of them peer-reviewed, uses four sets (granted, authorized, needed, and exercised) to give unified definitions of least privilege, overreach, over-grant, and over-use, and identifies three classes of validity problems: scope disclosure, behavior-only measurement, and observation granularity. We then propose a five-dimensional evaluation framework covering privilege minimality, overreach rate, the security-utility trade-off, robustness, and human approval effectiveness, and a cross-benchmark comparison finds that no single work achieves complete measurement. We also propose a reference evaluation protocol, PermProbe. Simulations show that pre-registered visibility stratification can detect a concentrated disclosure gap at current benchmark scales, while run-level tests on repeated runs can inflate the Type I error rate to as much as four times the nominal level. Finally, we give ten recommendations for evaluation design and several open problems.

---


### 89. [The Autonomous Research Compiler for Physics-Verified Device Design](https://arxiv.org/abs/2612.08604)

**<font color=#1a73e8>作者：</font>** Rui Ding, Junhong Chen, Yuxin Chen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The Autonomous Research Compiler (ARC) compiles 1,388,735 full-text scientific papers into 5,550,692 typed device graphs and runs a physics-verified closed research loop over them. Functional devices such as field-effect sensors, water electrolyzers, batteries, solar cells, and adsorption beds are coupled multi-component assemblies whose literature interleaves multiple devices, controls, and test rigs in prose. Our prior Text-Twin-Translation framework compiled one field-effect sensor template; no existing model or AI agent compiles structured device representations across device classes at corpus scale. Before reading any paper, ARC fixes a schema of 13 device families, 93 device architectures, 231 component roles, and 22 shared physical relations, and its compiler emits only schema-admissible graphs. Over those graphs, an orchestrator allocates compute across six specialist modules, a single universal device twin trained across all 93 architectures ranks component substitutions, and 49 fail-closed physics engines hold sole authority to certify or reject scientific claims. Unlike LLM-only agent workflows, no claim stands without executable physics verification. Across 25 computational co-design problems refereed by physics engines, ARC scores 94.71 against 74.38 and 70.30 for two commercial frontier models equipped with web search and code execution. In all 50 responses, neither frontier model abstained once, even on a negative control whose incomplete physical evidence forbids any claim.

---


### 90. [DAPC: Efficient Prompt Compression with Debiased Attention for Long-Context Transformer Inference](https://arxiv.org/abs/2612.08622)

**<font color=#1a73e8>作者：</font>** Xiaolong Meng, Junping Du, Zhe Xue 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Long-context inference with large language models (LLMs) incurs substantial latency and memory costs. Attention-based prompt compression offers a training-free solution by retaining tokens with high attention scores. However, it implicitly assumes that attention scores faithfully reflect token importance. Through controlled experiments, we identify two failure modes that violate this assumption. First, attention scores are strongly biased toward tokens favored by position or local structure. Second, tokens in the same phrase are not treated equally, which causes phrase fragmentation. Further analysis reveals substantial query-agnostic attention variation associated with position and intrinsic token properties. Based on these observations, we propose \textbf{D}ebiased \textbf{A}ttention-based \textbf{P}rompt \textbf{C}ompression (\textbf{DAPC}), a training-free framework that addresses both failure modes. The first component, Contrast-based Attention Debiasing (CAD), constructs a task-agnostic negative query to suppress shared background attention and emphasize task-relevant signal. The second component, Anchor2Span (A2S), treats high-scoring tokens as approximate phrase boundaries and expands them into candidate spans, lifting the extraction granularity from individual tokens to coherent phrases. Together, CAD and A2S mitigate attention bias and the associated phrase fragmentation. Experiments on LongBench, InfiniteBench, and DenseNeedle demonstrate consistent improvements over attention-based compression. Further analyses and ablations validate our bias diagnosis and both design choices. Our code and appendix are available at this https URL

---


### 91. [FoundationLoc: Decision-Anchored Output-Space Fusion of Heterogeneous Foundations for AI-Text Localization](https://arxiv.org/abs/2612.08630)

**<font color=#1a73e8>作者：</font>** Zhuoqun Wu, Yuhan Rui, Kuangzhi Ge 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> AI-text localization must combine a semantic sentence decision with token-level generation evidence, although the two signals use different representations and resolutions. FoundationLoc keeps a frozen semantic sentence logit as the output anchor and learns a contextual additive correction from surprisal, entropy, and rank traces produced by a causal language model. The traces stay on the causal model's native token grid until deterministic pooling to sentence units; no token-to-token alignment between foundations is required. Zero-initializing the residual head makes the initial region logit equal to the semantic logit, while shared context also predicts boundaries. On VisualNews, FoundationLoc reaches 0.8947 sentence AP, improving ordered-depth hidden fusion by 0.0151 AP (95% CI: 0.0129 to 0.0173). Without fitting on the target domain, the pre-specified AdaLoc-Qwen configuration reaches 0.8230 AP on the scientific-domain DAGPap24 benchmark. Evaluating all nine combinations of three semantic anchors and three causal language models shows gains on both datasets.

---


### 92. [Talk Is Not Coordination: Testing LLM-Collusion Detectors Against a Causal Control](https://arxiv.org/abs/2612.08633)

**<font color=#1a73e8>作者：</font>** Sai Hari Krishnan Gopikrishnan  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Existing LLM-agent collusion detectors mainly look at what agents say, relying on an LLM judge to rate how coordinated their messages or reasoning sound. Antitrust law faces a similar problem. US courts give the most weight to exchanged assurances of common action, while EU law presumes that firms act on what they discussed. We ask whether LLM collusion detectors can distinguish coordination that changes behavior from coordination that is just a conversation. We introduce two control conditions based on the double-auction market of Agrawal et al. (2025). In talk without action, GPT-4.1 sellers exchange messages as usual, but pricing decisions are made by separate calls that never see those messages. Although the sellers agree to keep prices high, the resulting prices look much like the comms-off runs (mean \$86.83). In harm without agreement, sellers can't message, but every seller privately gets the same incentive to keep high margins. Even without coordination, prices increase to a mean of \$95.73. We pre-registered five detector families and scored them on 12 games and 75 released runs. A message judge using the published rubric flags all 6 talk-without-action games. A detector that measures how closely ask prices follow the discussed price performs even worse, ranking talk without action above real coordination (AUROC 0.32). The price screen and a moderate reasoning-judge threshold both flag all 6 harm-without-agreement games. Among the individual signals, only the strict published reasoning judge correctly rejects both controls, and against talk without action only because the reasoning it evaluates never saw the messages. Price-and-talk rules also reject both controls, but only because prices stay low in talk without action and sellers cannot communicate in harm without agreement. None of these signals actually tests whether the messages caused the pricing behavior.

---


### 93. [Retry, Repeat or Quit: What Small Local Agents Do After a Tool Call Fails](https://arxiv.org/abs/2612.08648)

**<font color=#1a73e8>作者：</font>** Mohammad Abdur Rafi Farhab  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agent harnesses typically keep a failed tool call and its error message in the conversation, assuming that the error acts as corrective feedback. Prior work on models of up to 1.7B parameters found that this record instead makes the failed call more likely to recur. We test this from 0.36B to 8B parameters with 15 locally served open-weight models from five families, a 96-task agent benchmark with injected failures for which resending a call is either incorrect (invalid arguments, missing records, correctable errors) or correct (temporary outages), and six harness conditions that differ only in how a failure is shown. Over 8,593 graded episodes, exact repetition after failures where it is incorrect ranged from 0% to 70% by model and followed family more closely than size: at about 1.7B, SmolLM2 repeated 38% of such failures and Qwen 0%. Invalid-argument calls accounted for 87% of these repeats. Models that rarely repeated stopped instead; only 22.4% of outages were retried. A teacher-forced probability replay on six models showed that the record raised the probability of the failed call up to 1.5B and lowered it from 3B, but did not predict observed repetition (Spearman $\rho = -0.34$, $p = 0.53$). Removing the failed call reduced pooled repetition by 5.0 points (95% CI 1.2 to 8.6) and loops from 22.6% to 14.9%, but raised repetition for Llama 3.1 8B from 21% to 61%. Replacing the error text with a generic message reduced success by 9.6 points (Holm-corrected p < 0.001); a no-repeat instruction and a loop guard did not change success significantly. The harness and all 12,048 episode logs are released.

---


### 94. [LLMXray: Automated Reconstruction of On-Device Foundation Models from Mobile Applications](https://arxiv.org/abs/2612.08650)

**<font color=#1a73e8>作者：</font>** Mohammed Al Duniawi, Tushar Nayan, Ziqi Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs), a prominent class of foundation models, are increasingly deployed on mobile devices, exposing locally deployed model artifacts and execution dependencies to adversaries who control the device. Existing mobile model extraction techniques cannot systematically recover modern LLM deployments because inference spans heterogeneous runtimes, dynamically materialized artifacts, tokenizers, prompts, and multi-stage execution pipelines. We present LLMXray, the first generalized framework for recovering the artifacts and execution dependencies needed to reconstruct executable on-device LLM deployments from Android applications. LLMXray introduces an On-device LLM Recovery Graph to normalize framework-specific implementations and a Dependency-Guided Graph Recovery technique that correlates static evidence with runtime observations to recover inference dependencies. In our large-scale study, LLMXray dynamically recovered 1,403 distinct on-device LLMs from 110 applications, including deployments using this http URL, LiteRT-LM, ONNX Runtime GenAI, and MNN. Dependency propagation and graph-guided expansion substantially improve recovery completeness and instrumentation efficiency, while the Recovery Graph generalizes to three held-out frameworks. Our analysis further shows that existing protections remain predominantly code-centric and provide limited protection for LLM artifacts and execution dependencies once they are exposed during inference. Consequently, recovered deployments can be reconstructed for independent execution, exposing application-controlled instructions and inference parameters to unrestricted inspection, modification, and reuse.

---


### 95. [OVGGT++: Stable KV-Cache Retention for Constant-Cost Streaming Visual Geometry](https://arxiv.org/abs/2612.08657)

**<font color=#1a73e8>作者：</font>** Si-Yu Lu, Po-Ting Chen, Hui-Che Hsu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing 3D geometry from streaming video requires continuous inference under bounded resources, yet recent geometric foundation models built on all-to-all attention are confined to short, offline sequences by their quadratic cost. Meanwhile, causal-attention variants accumulate an ever-growing key-value cache that exhausts memory within a few hundred frames. Token-level cache eviction bounds this cost, but as eviction proceeds, the retained history fragments token by token, and the model loses the stable, frame-coherent geometric references on which long-horizon prediction depends. We present OVGGT++, a training-free streaming framework that bounds both memory and compute to a fixed budget regardless of sequence length by coupling two complementary retention mechanisms. Self-Selective Token Caching scores each token by its FFN-residual magnitude and compresses the cache at the token level while remaining fully compatible with FlashAttention. Frame-Coherent Retention Anchor preserves a small set of complete anchor frames, where the earliest frames stay pinned as a stable coordinate core while a few dynamic slots are re-selected for viewpoint coverage as the stream explores, keeping the anchored geometry stable without freezing. To scale beyond bounded scenes to street-level trajectories, a long-horizon optimization backend stitches constant-cost chunk predictions via robust similarity alignment, loop closure, and decoupled seam smoothing. To measure end-to-end inference stability over ultra-long horizons, we contribute BLS-20K, a benchmark evaluating sustained inference within bounded scenes. Across indoor, outdoor, ultra-long, and driving benchmarks, OVGGT++ processes arbitrarily long videos within a constant VRAM envelope while improving reconstruction accuracy over purely token-level eviction at equal total memory.

---


### 96. [Revisiting Activation Steering Through an Optimization Lens](https://arxiv.org/abs/2612.08673)

**<font color=#1a73e8>作者：</font>** Ryan T. Z. Lee, Hieu M. Vu, Dung Viet Nguyen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Activation steering has emerged as a powerful approach for controlling large language models (LLMs), with prominent methods such as ActAdd, Directional Ablation, and Angular Steering relying on difference-in-means activations from contrastive prompts across layers. These differences are typically treated as candidate feature directions, later refined into optimal steering vectors or planes. In this work, we reinterpret these candidate directions as gradients of an underlying optimization problem. Building on this perspective, we propose Momentum Steering, a momentum-based framework for activation steering in LLMs. Unlike traditional difference-in-means methods, our framework generates a richer family of candidate directions through momentum updates, enabling more expressive steering. We first introduce a non-causal variant that accumulates difference-in-means signals via momentum, producing enhanced candidate directions. We then develop a causal variant, where future layer statistics are recursively influenced by previously applied momentum directions, explicitly modeling the causal effects of interventions on downstream activations. Momentum Steering is lightweight and modular, making it easily compatible with state-of-the-art steering methods. We empirically demonstrate that Momentum Steering delivers stronger, more robust, and more reliable behavioral control across diverse LLM families and benchmarks.

---


### 97. [InSitu-Bench: Benchmarking MLLMs for In-Situ Scientific Process Understanding](https://arxiv.org/abs/2612.08676)

**<font color=#1a73e8>作者：</font>** Zipeng Xiao, Shuquan Ye, Jiaying Lin 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Scientific understanding often depends on reasoning about how physical, chemical, biological, and material processes evolve over time. However, existing benchmarks mainly evaluate general video understanding or static scientific reasoning, leaving dynamic understanding over real-world scientific processes largely underexplored. We introduce InSitu-Bench, a dedicated benchmark for in-situ scientific process reasoning. InSitu-Bench contains over 300 real-world experimental videos and 1,451 expert-verified, literature-grounded QA pairs across physics, chemistry, biology, and materials science. It covers multiple scientific dynamic categories and representation types, capturing real-world experimental evolution, with two evaluation settings, multi-frame reasoning and video-clip reasoning. Evaluating 13 state-of-the-art MLLMs, we find that even the best model, Gemini-3.1-Pro, achieves 65.7% overall accuracy on the multi-frame split and 85.3% overall accuracy on the video split, below human performance. These results suggest that in-situ scientific process reasoning remains a major challenge for current multimodal systems.

---


### 98. [Harness4D: Closed-Loop 4D Perception, Physical Verification, and Interaction-Specific Refinement for Agentic Monocular Real2Sim](https://arxiv.org/abs/2612.08678)

**<font color=#1a73e8>作者：</font>** Hao Lou, Chengyu Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing editable, physically grounded 4D multi-object interactions from a monocular video is vital for embodied simulation. Neural 4DGS pipelines (e.g., HAT-4D) lack watertight collision meshes and require manual clicks under heavy occlusion, whereas blind video-to-Blender agents (e.g., Mini-BVB) suffer depth-scale illusions, inter-object penetration, solid-object engulfment, and pale-contour washout. We present Harness4D, a two-stage agentic Real2Sim framework lifting a single RGB video into an editable 4D Blender scene with zero human clicks and zero multi-view GT at inference. In Stage I (Harness4D v2), a multimodal coding agent runs inside a closed-loop harness uniting honest 4D sensing (obs4d: VGGT-1B, SAM 2.1, CoTracker3 with depth erosion and explicit NaN occlusion ledgers), 12+4 event sampling, on-demand track4d, and a SHA-256-gated verifier (check4d) auditing Collection-grouped BVH collisions, 6-ray Jordan-Brouwer solid containment, real-RGB studio backgrounds, and CIE Lab contrast. In Stage II, frozen-parent branching pairs source-only refinement (FTCD) and ray-visibility occlusion memory (M) with regression-gated rollback (Meta-Harness) plus dedicated kernels for cutting, pressing, and bilateral grasping. Across 40 disjoint MVOIK-4D clips (Drive-20 and Core-20) and non-rigid suites, Harness4D v2 cuts inter-entity penetration from 78.23% to 9.48% (16/20 zero) and solid containment from 17.71% to 0.42% (19/20 zero) on Drive-20, lifting 4-view Masked PSNR by +0.69 dB, V-JEPA 2.1 to 0.9003, and Dual-VQA retention to 98.08%. On Core-20, it surpasses L4GM and Mini-BVB in Relation (6.96), Deform (7.91), FVD (441.1), and long-term memory (0.4756), while mechanism kernels cut fruit-flesh intersections (67 to 12/256) and native slice shrinkage (5.77% to 0.00002%).

---


### 99. [Universal Neuralese: Cross-Family KV-Cache Communication for Multi-Agent LLM Swarms](https://arxiv.org/abs/2612.08683)

**<font color=#1a73e8>作者：</font>** Ayan Bandyopadhyay  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In multi-agent LLM systems, workers usually communicate with the coordinator in English, which then needs to be decoded token by token. Direct internal state transfer avoids the decoding process but it is unclear how much information can be transferred between models of different families. We demonstrate that frozen models from three families can send messages to a fourth via its KV cache without producing any output words, with accuracy within a point of English summaries on 8-way code routing tasks. To achieve that, we train one translator for a single sender and add additional senders using closed-form orthogonal Procrustes rotation per layer without any gradient-based training. We discovered that KV handoff is 16.6 to 19.4 times faster than generating English summaries under a matched coordinator protocol. The pure KV-swarm does not perform as well as English on a more difficult version of the problem where all identifiers are stripped. We discovered that our Words-Before-KV (WBK) technique, which sends 16 words copied from the input ahead of a scaled KV cache, significantly outperforms English on this harder task (85.60% vs 77.04%) at 15.9 times lower latency. WBK also outperforms 16 copied words without KV on a strictly untouched 717-problem replication set. However, the KV cache does not provide statistically significant improvements over 16 copied words on Wikipedia retrieval, code generation and math word problems. Our findings suggest that, at least at 1B-1.7B scale, cross-family KV transfer is quite good for routing and adds to copied words on stripped code, but loses too many details for effective retrieval and synthesis.

---


### 100. [Rigging Verified Rigid Units via Latent Motion-Grounded Kinematics for Single-Image Articulated Object Generation](https://arxiv.org/abs/2612.08693)

**<font color=#1a73e8>作者：</font>** Suin Lee, Jiho Choi, Seojeong Park 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating articulated 3D objects from a single image requires recovering complete rigid parts, including occluded components, and accurately estimating their kinematic relationships. However, existing methods struggle to retain the geometric knowledge of pretrained generative models and translate functional knowledge into accurate articulation. Direct joint regression also overlooks how joint errors affect articulated motion. To address these limitations, we propose a two-phase framework that preserves pretrained geometric priors while grounding functional knowledge in precise articulation. First, a kinematics-aware verifier refines and selects among multiple candidate part decompositions from a frozen 3D generator to obtain geometrically complete, kinematically meaningful parts. Second, given the selected part decomposition, explicit--latent kinematic modeling incorporates a 3D MLLM's functional knowledge into precise joint estimation through kinematically contextualized hidden states and geometric cues. We further introduce latent motion grounding to supervise joint estimation through part transformations across articulated states, considering motion limits imposed by geometric interference and mechanical constraints. Experiments on PartNet-Mobility, Artiverse, and Lightwheel demonstrate superior part-level geometric accuracy in rest and articulated states. These improvements extend to categories unseen during articulation training.

---


> [!TIP]
> 当前位于：**51-100**（第 2/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-558](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
