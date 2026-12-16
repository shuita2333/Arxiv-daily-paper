# 🧠 大模型相关研究 | 2026年12月17日

> 本类共 **264** 篇论文：已确认 **236** 篇，待复核 **28** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-264](./part-06.md)

---

### 51. [Mind the Gap: A Diagnostic Study of Hybrid ICD Coding](https://arxiv.org/abs/2612.23415)

**<font color=#1a73e8>作者：</font>** Zhisheng Sa, Leibo Liu, Sanja Lujic 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Automated International Classification of Diseases (ICD) coding balances precision on common codes with coverage of rare and unseen codes. Supervised discriminative classifiers perform well on frequent codes but cannot predict codes outside their training set, whereas large language model (LLM) pipelines can retrieve from a broader codebook but are more expensive and less precise on common codes. We investigate whether a hybrid system resolves this trade-off. We build a two-stage hybrid and use it as a diagnostic instrument to find where the pipeline fails, and why. Oracle ablations on MIMIC-III and MIMIC-IV identify the LLM band verifier as the main bottleneck. Across prompts, the precision of accepted band codes stays at 0.22 to -.25 on MIMIC-III, near the 0.19 base rate: prompts shift the trade-off between false accepts and false rejects without improving separation. Ten prompt variants and a six-fold larger verifier do not fix it in our tests, and retrieval upgrades address a different failure mode. The hybrid trades micro-F1 for long-tail recovery at a cost of about five erroneous codes per correct recovery. Codes outside the classifier's training set become reachable through retrieval, but not accurate: out-of-distribution F1 stays far below deployment grade (0.085 and 0.049 micro-F1 on MIMIC-III and MIMIC-IV respectively). Overall, the results support a discriminative-first deployment strategy: use per-class thresholds for common codes, apply targeted fixes to tail-specific components, and retain a human coder in the loop.

---


### 52. [LEXICON: Making Factors Talk with Language-Grounded Anchors in Stock Return Prediction](https://arxiv.org/abs/2612.23417)

**<font color=#1a73e8>作者：</font>** Namhyoung Kim, Jiwon Park, Yosep Na 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern neural architectures improve cross-sectional stock-return prediction, but their latent representations lack stable financial identities across stocks and dates. We propose LEXICON, an interpretable factor model in which prediction and explanation share one computation path. LEXICON comprises: (i) a frozen anchor dictionary of atomic financial concepts, expressed as natural-language propositions tied to market states observable at prediction time and embedded by a frozen language model; (ii) a temporal-cross-sectional encoder grounded using those observed states; and (iii) balanced Optimal Transport that composes anchors into factors. Each learned factor composition defines the factor's financial meaning and provides the weights used to compute stock-specific loadings. The systematic score thus decomposes exactly into factor- and anchor-level contributions, with a bounded idiosyncratic alpha reported separately. On CSI 300 and S&P 500, LEXICON attains the highest mean RankIC (0.0773 and 0.0128, respectively) among 11 baselines, as well as the highest gross annualized return and Sharpe ratio in both markets. Semantic audits show that anchor alignments agree with observed market states, and ablations and inference-time audits support the predictive roles of state grounding, balanced composition, and anchor identity.

---


### 53. [Aligning Human and Machine Skills for Continual Learning](https://arxiv.org/abs/2612.23431)

**<font color=#1a73e8>作者：</font>** Qishuo Yin, Yikai Wu, Nicholas Roberts 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Humans describe learning in terms of named skills that can be used in combination, while language models learn through high-dimensional parameter updates. Can a solution's loss gradient reveal which skills it uses and help preserve them during later training? We introduce Gradient Skill Decomposition (GSD), a framework for aligning human-defined skills with directions in model parameter space. At a fixed checkpoint, GSD compresses per-example gradients layer by layer, aligns the resulting factors with skill annotations, and maps the learned skill directions back to the parameters used for fine-tuning. On held-out math solutions, mean Jaccard overlap between predicted and annotated skill sets ranges from 64.2% to 87.1% across SmolLM3-3B, Qwen3.5-2B, and MiniCPM5-1B. With a coding-specific skill vocabulary, the same procedure achieves 92.3% mean overlap on MiniCPM5-1B. During continual learning, GSD constrains fine-tuning updates along selected skill directions. Without replay, GSD improves math retention over standard LoRA in all 18 independent model--task settings, with broadly comparable performance on the new tasks. After six successive tasks on MiniCPM5-1B, a fixed math skill basis improves final math accuracy over standard LoRA by 12.5 and 18.0 percentage points in the two task orders. A coding-specific basis also improves final coding accuracy in both orders. Once constructed, the basis can be reused with the same number of adaptation tokens as standard LoRA and only small increases in training time and peak memory. In targeted experiments in both domains, protecting a named skill direction could concentrate retention gains on problems that used that skill.

---


### 54. [Semi-Privileged Critics for Real-World RL](https://arxiv.org/abs/2612.23433)

**<font color=#1a73e8>作者：</font>** Himanshu Gaurav Singh, Fazal Mittu, Pieter Abbeel 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We introduce RL with Semi-Privileged Critics (SPC), which uses a frontier Vision-Language Model not only to assign intermediate rewards, but also to supply asymmetric state conditioning for critic learning in real-world off-policy reinforcement learning. SPC proposes to use frontier VLMs to extract two signals for the critic: (i) binary intermediate rewards upon verified subtask completions, and (ii) text-based high-level state attributes relevant to task-progress that are appended exclusively to the critic input. Intermediate rewards simplify credit assignment by shortening the horizons over which TD learning must bootstrap, while the state attributes simplify value estimation by supplying features that the critic would, otherwise, have to learn in latent space by predicting TD targets from raw observations. We find that this semi-privileged information substantially improves real-world RL. Across a suite of long-horizon, contact-rich manipulation tasks: including loading dishes into a dishrack, extracting credit cards from thin card holders, installing phones into protective cases, cleaning up a table, and unscrewing bottle caps, SPC improves success rates and increases execution throughput by 2.64x on average. Additional details and videos can be found at this https URL

---


### 55. [MANTA: Medical Answers, Natively from Text And images](https://arxiv.org/abs/2612.23439)

**<font color=#1a73e8>作者：</font>** Max Van Puyvelde, Marija Pizurica, Ibrahim Gulluk 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Medical AI systems routinely face decisions over a closed set of answers, such as whether an abnormal finding is present or which diagnosis fits a case. Generative language models, however, answer such questions in free text that must be parsed, and they lack the calibrated confidence needed to handle uncertain cases. We address both limitations with MANTA, a family of multimodal decision models. MANTA takes a case (text, images, or both) with its structured questions and returns a calibrated probability for each answer option in one forward pass, with no text generation. MANTA is trained on 8.5 million decision requests converted from public datasets spanning most medical imaging modalities, physiological signals, and clinical text. We release two open-weight models, MANTA-27B and MANTA-4B, the latter of which runs on a single 16 GB GPU. On held-out test data of its training sources, MANTA-27B and MANTA-4B answer 87.8% and 87.3% of the medical questions correctly, compared with 71.2% for the best general decision model, and their probabilities are well calibrated (expected calibration error 0.021 for MANTA-27B). Both also outperform the frontier language models we compared. To assess its clinical value in practice, we integrated MANTA into ten published agentic medical systems, delegating to it the discrete decisions otherwise made by the language model (such as tool selection and final-answer selection). Without any fine-tuning, MANTA improved nine of the ten systems, reducing language model usage by up to 82% and raising final-answer accuracy by 4 to 37 percentage points. With MANTA, we establish calibrated decision models as a practical enabling technology for medical AI, as standalone predictors across modalities and as decision layers in agentic systems.

---


### 56. [Efficiency or Collapse? Reward Shaping for Token-Efficient Mathematical Reasoning in GRPO Under Sparse Verifiable Rewards](https://arxiv.org/abs/2612.23441)

**<font color=#1a73e8>作者：</font>** Dhanashree Lele  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with verifiable rewards improves the mathematical reasoning of language models, but a reward that only checks whether the final answer is correct gives the model no reason to keep its reasoning short, even though longer reasoning costs more to run. A natural fix is to subtract a length penalty from the reward. In this work we study whether such a penalty makes reasoning shorter without hurting accuracy, and whether it matters which answers are penalized. We train Qwen2.5-0.5B-Instruct with Group Relative Policy Optimization (GRPO) on GSM8K under three rewards that differ only in their length term. The first has no length penalty, the second penalizes every answer, and the third penalizes only correct answers. On 500 GSM8K test problems that were never used in training, the model trained with the penalty on correct answers produced 26% fewer output tokens than the model trained without a penalty (137 vs. 185), and its accuracy was similar (43.4% vs. 42.0% under our predefined strict scoring, and 44.2% vs. 43.8% under lenient scoring). The penalty on every answer failed. Within the first ten training steps the mean completion length fell from 191 to 6 tokens, and the final model averaged only 3 tokens on the test set with no reasoning at all. It never recovered during the observed run, and its reward kept rising while its lenient accuracy fell from 37.2% for the untrained model to 3.0%. The training logs are consistent with a simple explanation based on how GRPO compares samples within a group. Early in training the correctness reward was zero for every sample, so the length term was the only part of the reward that varied. We also find that the measured gain of GRPO over the untrained model depends strongly on answer formatting, since it is 42 points under strict scoring but only 6.6 points under lenient scoring.

---


### 57. [FalseLead: Auditing Research Records for Reliable AI Self-Improvement](https://arxiv.org/abs/2612.23467)

**<font color=#1a73e8>作者：</font>** Xingdi Yuan, Chang Su, Zigeng Xu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Imagine a recursive self-improvement (RSI) system that uses the records of its past experiments to decide what to try next. If those records contain incorrect or unsupported conclusions, the system may pursue unpromising ideas or abandon useful ones. Because these records can grow faster than people can check them, the system needs to be able to check its conclusions against the experimental evidence. We introduce FALSELEAD, a benchmark that evaluates this ability using experimental records from a real language model training project. Domain experts used AI agents to run and document experiments, then consulted these records to decide what to try next. Each of the 33 tasks presents the records as they stood at a particular point in the project. The agent must identify misleading claims and support each finding with evidence available at that time. Among the six systems in our main comparison, Claude Opus 5.5 in Claude Code scores highest, finding an average of 38.9% of the reference problems per run. It also misses nearly two thirds of the errors that the research team later corrected, even though the earlier records contain enough evidence to identify each one. Across the full benchmark, recall rises to 53.7% when we combine Opus's three runs per task, and to 84.6% when we combine all 18 runs from the six systems. Current models still miss many errors in a single audit, but the high combined recall suggests that their complementary findings could provide supervision for training more thorough auditors.

---


### 58. [Note to Self: Grounded Entity Memory for Conversational ASR](https://arxiv.org/abs/2612.23471)

**<font color=#1a73e8>作者：</font>** Shanil Puri, Woojeong Jin, Yashish M. Siriwardena 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Human listeners adapt to a conversation's recurring vocabulary as a call unfolds; ASR systems do not. Conversational ASR is open-world: useful entities are unknown in advance and new ones emerge mid-call. Existing text biasing assumes a pre-specified vocabulary or trusted history within a bounded window, while feeding back a recognizer's own transcripts propagates errors and degrades recognition. We introduce open-vocabulary hypothesis-written memory (HWM), a grounded entity store in the shared text-audio embedding space of a frozen speech-LLM recognizer. HWM writes entities from its own ASR hypotheses as soft tokens; a lightweight retrieval head queries the store with projected audio and injects matching entries to guide decoding. No preknown vocabulary or ground truth is needed, and one mechanism serves both batch and chunk-streaming inference. Because retrieval is keyed by sound, memory adapts the frozen recognizer to the call's vocabulary, with acoustic queries offering suggestive tolerance to spoken variation. On TRADE, HWM achieves lower WER point estimates than the no-context floor in every evaluated cell (p < 0.001 under conversation- or recording-level paired bootstrap across Fisher, AgentCalls, and 15 unseen TEDLIUM talks), yielding 13.1-14.6% relative WER reduction (WERR) in batch and 27.0-29.0% WERR over the streaming floor (recovering 76-84% of the chunking penalty vs. the offline floor) on Fisher, 4.3-6.0% WERR on AgentCalls, and 12.7% batch / 14.6% streaming WERR on clean TEDLIUM. On public frozen Canary-Qwen-2.5B, HWM achieves lower point-estimate WER in all eight evaluated cells (significant in six), retaining roughly half of the read gain on AgentCalls. When one side of a conversation is known, as with a voice agent's turns, a co-trained text adaptor adds further gains.

---


### 59. [SPECTER3: Embeddings for Scientific Search and Patent Retrieval](https://arxiv.org/abs/2612.23488)

**<font color=#1a73e8>作者：</font>** Shriya Atmakuri, Dany Haddad, Varsha Kishore 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Embedding-based retrieval of scientific documents powers literature search, recommendation, and reviewer matching. SPECTER2, released in 2023, is still one of the most popular models for these tasks, although embedding models built on large language models have since moved the field forward. We introduce SPECTER3, a family of embedding models for scientific papers and patents at 270M (small), 0.6B (base/late) and 4B (large) parameters, and SPECTER-Bench, with 11 training tasks, 28 development and 54 test sets sourced from Asta research-assistant usage logs, the Semantic Scholar paper and patent citation graphs, and public datasets. We add BM25 candidates to the mined hard negatives and remove likely false negatives with a learned cross-encoder (training sets) or relabeling with GPT-6.1 (evaluation sets). A recipe ladder including cross-encoder distillation, and ablations on the development sets measure what each training decision contributes. SPECTER3-base gains .065 nDCG@10 over its base model on the trained tasks and .033 on held-out tasks, and is .107 ahead of SPECTER2 overall. Our smaller models are on par with or better than larger general embedders: SPECTER3-base (.828) against Octen-Embedding-4B (.822), and SPECTER3-small (.802) against harrier-0.6B (.792). SPECTER3-large matches its teacher on the trained tasks (.843 vs .839) but lags on held-out tasks (.901 vs .934). In whole-corpus retrieval, SPECTER3-large (recall@100 .838) leads every embedder, and with Matryoshka training and quantization, SPECTER3-base's 1,024-bit binary codes (128 bytes per paper, .802) outperform the float embeddings of the model that serves Semantic Scholar's snippet search API (.774, 4 KB per paper). SPECTER3-late, a multi-vector model trained on the same data, rises from .771 to .824 nDCG@10, level with SPECTER3-base (.828). We release the models, the data, and the associated code.

---


### 60. [Training LLM Agents to Recover from Tool-Response Interruptions](https://arxiv.org/abs/2612.23508)

**<font color=#1a73e8>作者：</font>** Sirui Chen, Yutian Chen, Yuting Luo 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recent advances in large language models (LLMs) have substantially improved agents' ability to solve complex tasks through tool using. However, even an otherwise valid tool-use trajectory can be interrupted by a timeout, malformed response, or inconsistent content. Existing tool-use training methods primarily improve general tool-use capabilities under reliable responses, leaving recovery from such interruptions underexplored. To address this gap, we introduce an operational taxonomy of tool-response interruptions comprising runtime execution, response integrity, and content consistency. Building on this taxonomy, we propose TRIAL, an interruption-aware reinforcement learning (RL) framework that jointly learns recovery from controlled tool-response interruptions and tool use from clean trajectories. Experiments across three model scales on five benchmarks spanning general tool use and recovery from tool-side perturbations show that TRIAL achieves higher average performance than the corresponding base and GRPO baselines. In the recovery-focused evaluation, TRIAL also recovers more often from perturbations and incurs lower additional interaction costs than both baselines. Across seven out-of-domain benchmarks, the TRIAL-trained models also retain general-task performance.

---


### 61. [MemForage: Learning to Forage in Structured Memory via Reinforcement Learning](https://arxiv.org/abs/2612.23512)

**<font color=#1a73e8>作者：</font>** Naen Xu, Wanqing Cui, Yibo Hu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Question answering over long-horizon dialogues is inherently challenging, as it demands tracking information accumulated across thousands of conversational turns. External memory architectures have emerged as the predominant approach to augmenting LLMs, yet they face critical limitations: compression-based memory discards retrieval-critical context, fixed single-turn access policies cannot adapt to question complexity, and sparse terminal rewards provide no per-step feedback to distinguish productive retrieval actions from redundant ones. We observe that the fundamental abstraction for long-horizon memory utilization is not a fixed retrieval workflow driven by LLMs, but an adaptive exploration process in which an autonomous agent iteratively queries memory and decides when gathered evidence is sufficient. We propose MemForage, an end-to-end agent for long-horizon dialogue QA trained through reinforcement learning to learn adaptive multi-turn foraging strategies over structured memory. MemForage couples a hierarchical episodic memory that preserves conversations without destructive compression, a multi-turn adaptive foraging agent whose search depth adjusts to question complexity, and a reward shaping mechanism comprising an abstention penalty, a redundancy penalty, and a consolidation bonus that provides fine-grained credit assignment. Our 7B-parameter MemForage achieves state-of-the-art performance on the LoCoMo benchmark, improving 4.84 F1 and 2.76 accuracy points over the strongest baseline, with the learned strategies transferring zero-shot to LongMemEval. Our work establishes a new paradigm for adaptive memory utilization in long-horizon dialogues.

---


### 62. [Human-as-a-Sensor: Inferring Individual States from Teammates Alone via Latent Group State Modeling](https://arxiv.org/abs/2612.23516)

**<font color=#1a73e8>作者：</font>** Zhaobo Zheng, Navid Salami Pargoo, Kumar Akash 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Can an individual's internal state be inferred in the absence of direct observation? This question is increasingly critical in multimodal interaction settings where privacy constraints, occlusion, or sensor failure render self-centric sensing unreliable or unavailable. In this paper, we introduce a novel task formulation for multimodal interaction analysis, termed human-as-a-sensor, in which the state of a target individual is inferred exclusively from the multimodal behavior of their teammates. We investigate this problem in the context of group collaboration, focusing on the estimation of individual engagement and emergent leadership. To address the inherent challenges of this setting, we propose a Latent Group State Model (LGSM), a structured framework that first encodes teammates' multimodal signals into a shared latent representation capturing group interaction dynamics, and subsequently performs target-conditioned inference. We evaluate the proposed formulation and model on a multimodal dataset of three-person teams. Our results demonstrate that LGSM significantly outperforms conventional machine learning, deep learning, and vision-language model baselines in the others-only setting. Analyses indicate that performance gains are most pronounced in interaction-dense segments, that multimodal fusion plays a critical role in improvements. Rather than substituting direct sensing, the proposed formulation offers a complementary paradigm for privacy-aware and robust multimodal interaction analysis in scenarios where direct observation is infeasible or intentionally restricted.

---


### 63. [How Far Can Associative Learning Take a Pretrained Language Model?](https://arxiv.org/abs/2612.23547)

**<font color=#1a73e8>作者：</font>** Maxwell Fung, Arman Omidvar  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent in-place inference-time training methods on Large Language Models (LLMs) have demonstrated improved long-context reading comprehension and basic fact recall. These inference-time training methods update the MLP's incoming weights as soon as its activations are computed, learning by strengthening associations between concepts in the text, rather than through prediction error. This raises the question: how far can associative learning take an LLM? In this work, we introduce the Hebbian Update, and investigate the extent of new capabilities LLMs can acquire by learning through it. We ran 3 experiments on Qwen2.5-1.5B to investigate this. 1) We invented 512 facts. Qwen performed associative updates as it read each complete fact. Compared to the frozen Qwen accuracy of 0%, the updated model recalled 98.4% of newly assigned facts (504 of 512), storing 32 facts at a time. But can it teach LLMs more complex, generalized behaviors beyond fact memorization? 2) We test this by inventing new math operators, then we attempt to teach it to the LLM. Across nine rule-symbol combinations, accuracy on held-out expressions rose from 3.0% to 66.5% after training on solved examples and to 81.0% after rule-guided training. This shows that LLMs are capable of learning complex, generalized concepts, using inference-time associative updates. 3) Lastly we investigate whether LLMs can recall large bodies of text through only associative learning. Compared to the baseline frozen model which only recalled 1.1% of tokens across the stories, the updated model could perfectly recite 100% of stories starting from their titles. These experiments extend prior work by showing that associative updates can support learning beyond factual recall, achieving performance comparable to AdamW at substantially lower update costs.

---


### 64. [Which Correct Answers Survive Quantisation? Paired Evidence from Ukrainian and English Questions in Small GGUF Language Models](https://arxiv.org/abs/2612.23549)

**<font color=#1a73e8>作者：</font>** Oleksandr Kholodniak  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Small open language models are often run locally in quantised form, and a developer who replaces a full-precision model by a smaller file wants to know which answers will change. This study compares three instruction-tuned models of 3-4 billion parameters (Qwen2.5 3B, Llama 3.2 3B and Gemma 3 4B) at up to six precision levels of the GGUF format on 1,800 Global-MMLU questions asked in both English and Ukrainian, with speed and memory measured on a 16 GB laptop. Accuracy changed little down to 4 bits, and only one of 12 pre-specified language comparisons of the accuracy change was significant. Answers that the 16-bit model gave correctly in both languages were, however, lost more often in Ukrainian: at the default 4-bit level, 18.5% against 5.5% for Qwen2.5, 12.3% against 5.0% for Llama 3.2 and 11.7% against 6.1% for Gemma 3. In a separate exploratory analysis of all questions, standardising answer changes for the gap between the two best-scoring options at full precision reduced the Ukrainian excess at 4 bits from 12.8 to 4.6 percentage points for Qwen2.5 and from 8.1 to 1.0 for Llama 3.2; for Gemma 3 the difference reversed, from 5.4 to -7.2 points. Developers should therefore test quantised models on the target language and on the answers they already rely on, not on aggregate accuracy alone.

---


### 65. [TradingTeam: Programmatic Multi-Agent Orchestration for Financial Decision Making](https://arxiv.org/abs/2612.23566)

**<font color=#1a73e8>作者：</font>** Shaolei Zhang, Shiqi Meng, Ju Fan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autonomous financial trading aims to make market-informed decisions that generate returns, imposing two competing requirements on large language model (LLM)-based agents: adapting to the external market dynamism of each trading day while preserving internal logic fidelity in how specialist analyses are combined. Existing methods either rely on predefined workflows, which limits their adaptability to dynamic market conditions, or employ flexible multi-agent frameworks that lack explicit financial collaboration logic. In this paper, inspired by how human financial teams reach daily decisions, we propose TradingTeam, a multi-agent trading system that jointly addresses external market dynamism and internal logic fidelity through dynamic multi-agent instantiation and programmatic orchestration over a financial intermediate representation (IR). Specifically, at each decision point, a meta agent first instantiates a team of specialists tailored to the current market state from a shared agent pool. An orchestration agent then generates an executable program in the financial IR, whose nodes interleave agent invocations with deterministic operator primitives that encode explicit financial aggregation logic. To keep pace with evolving market conditions, we further introduce a reflection agent that continually updates both the agent pool and the IR primitives based on prior decisions and subsequent market movements. In this way, TradingTeam enables a multi-agent system to emulate how a human financial team dynamically organizes specialists and coordinates their analyses to reach daily trading decisions. Experiments on five widely used trading benchmarks demonstrate that TradingTeam outperforms existing multi-agent trading systems, highlighting its potential for autonomous financial trading.

---


### 66. [VaxCC: Mapping the Evolution of Vaccine Discourse at Internet Scale](https://arxiv.org/abs/2612.23568)

**<font color=#1a73e8>作者：</font>** Sanxing Chen, Zini Yang, Ilse Campos 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Monitoring vaccine discourse at internet scale could help detect emerging narratives and understand shifts in vaccine concerns to inform public health communication. Online vaccine concerns may emerge across many websites and change in wording and framing over time, making it difficult to study at web scale and trace back to supporting evidence. We present VaxCC, a system that utilizes both the representation and reasoning capabilities of LLMs to extract vaccine topics from Common Crawl. From 20B web pages, we obtain 3.9M unique pages containing vaccine concerns in 148 languages and 50.6K topic groups spanning January 2018 through September 2026. We design an interactive dashboard where the users can examine the evolution of topics across time grouped using a validated taxonomy, and zoom in from broad patterns to individual records linked to their original pages. VaxCC quantifies how the global vaccine discourse has evolved over the past few years, with distinct trends visible in different concern families. We evaluate the quality of the labels produced by the system and demonstrate its effectiveness in both identifying emergent dialogue and retrospectively tracking narrative evolution with case studies, such as a new topic on the H3N2 subclade K flu variant appearing in December 2025. A demo is available at this https URL.

---


### 67. [Detecting errors in intent-and-slot extraction by small local language models with single-pass token scores](https://arxiv.org/abs/2612.23581)

**<font color=#1a73e8>作者：</font>** Oleksandr Kholodniak, Oleksandr Prokhorov  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Small local language models can produce valid-looking records that disagree with benchmark annotations. Signals available at inference were compared for selecting such records for review. First, Qwen2.5-3B, Gemma 3 4B and Qwen2.5-7B extracted intents and slots for 1,000 requests from MASSIVE, with one greedy and four sampled replies each. The field score is the negative log-probability of the least probable intent or slot token of the greedy reply. Its area under the receiver operating characteristic curve (AUROC) for detecting wrong records was 0.80-0.83, against 0.60-0.69 for disagreement, the share of samples that differ from the greedy record. A replication, with protocol and decision rule published before its development, test and format calls, ran Qwen2.5-7B and Granite 4.1 3B on the 700 SNIPS test requests and 500 further MASSIVE requests. The field score exceeded disagreement by 0.17-0.20 AUROC in all four comparisons, every 95% interval above zero. There, all four samples repeated the greedy record for 59-71% of wrong records. At 30% review by rank, the field score selected 30-62 more annotation mismatches per 1,000 requests than disagreement, leaving 22-28% errors among accepted records; at 10%, all four intervals of the difference included zero. Summing the field-token scores ranked errors slightly better than taking the worst token. Removing the label before each example answer in the prompt nearly eliminated text around the record on Qwen2.5-3B and Gemma 3 4B. All requests were short and in English; all runs used one machine.

---


### 68. [On-premises machine translation of Japanese medical lecture slides into English: a blinded comparison with cloud-based services and human translation](https://arxiv.org/abs/2612.23587)

**<font color=#1a73e8>作者：</font>** Feng Han, Atsushi Yoshida, Natsuki Sato 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Background: Translating medical lecture slides requires preserving meaning and layout. Cloud services raise concerns about external data transfer. We evaluated an on-premises pipeline for producing editable English drafts. Methods: Six Japanese medical lecture decks (298 slides) were translated using DeepL and a local pipeline combining a large language model, a course-specific glossary and rule-based layout repair. Human translations were available for five decks. Gemini and GPT were evaluated on 60 slides. Blinded raters assessed layout on 120 slides. For Local, DeepL and Human, adequacy and fluency were assessed on 60 segments and post-editing on 40 other segments. Results: Mean adequacy scores were 4.89, 4.70 and 4.74 out of 5, respectively (weighted kappa = 0.14). Mean fluency scores were 4.72, 4.63 and 4.73. The paired local-human fluency difference was -0.02 (95% CI -0.27 to 0.25). The editor revised 1/40, 7/40 and 10/40 segments, respectively. Glossary-term F1 scores were 0.81, 0.70 and 0.72. Only Local received the glossary, derived from human translations of four evaluated decks. In paired within-session comparisons, the updated local pipeline's layout error rate was 14.6 percentage points lower than DeepL's (95% CI 7.4 to 21.9) but 13.9 points higher than Human's (95% CI 9.0 to 19.3) and 9.3 points higher than GPT's (95% CI 2.9 to 15.8). Small text was noted on 18/120 local slides. Gemini and GPT each left 6/60 slides entirely untranslated, compared with 0/120 for Local. Local processing averaged 27 minutes per deck, versus an estimated 5.5 hours for manual translation and revision. Conclusions: The pipeline produced highly rated drafts without external data transfer. Layout and readability still warrant human review. Workload savings remain uncertain because full-deck review time was not measured.

---


### 69. [Residual Geometry as a Diagnostic for Hidden Failure Modes in Fast Language Model Compression](https://arxiv.org/abs/2612.23595)

**<font color=#1a73e8>作者：</font>** Jun-Sik Yoo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Low-bit quantization is usually judged by whether the compressed model still works: perplexity, output KL, downstream accuracy, or layer reconstruction error. These metrics are useful, but they can hide which part of the internal computation was preserved. We study 4-bit language-model compression by decomposing each transformer layer update into a teacher-fixed predictable drift and a drift-subtracted residual. On Llama-3.1-8B with NF4 quantization, moving the quantized residual toward the corresponding full-precision teacher residual reduces teacher-to-model output KL, while removing, shuffling, or randomizing the residual sharply worsens it. The same intervention improves teacher-faithful multiple-choice distributions on PIQA and ARC-Easy. Finally, low-frequency modes of a teacher-residual graph recover part of the oracle correction gain, suggesting that residual-update structure is a useful target for future compression methods.

---


### 70. [VeriMA: Memory-Enhanced LLM Agents for Verilog Code Generation](https://arxiv.org/abs/2612.23601)

**<font color=#1a73e8>作者：</font>** Zhao Yuxin, Zhang Zhiqin, Zhang Ni 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM-based Verilog code generation has shown promise in reducing manual hardware design effort, but current agent-based systems still struggle with complex Register-Transfer Level (RTL) tasks. Simulation feedback is often routed as raw failure information, repairs are weakly grounded in signal behavior, and iterative debugging can revisit ineffective edits. We propose VeriMA, a memory-enhanced multi-agent framework for RTL generation built around route-aware context orchestration, structured evidence feedback, and scope-aware memory. VeriMA routes retrieved candidates, design knowledge, verification results, waveform traces, and previous attempts across the staged agentic workflow. It converts waveform mismatches into semantic evidence for targeted repair and separates loop-local, task-local, and cross-task memory to reduce repetitive ineffective repairs. Experiments show that VeriMA surpasses current methods, achieving a 99.4% syntax pass rate and 97.4% functional pass rate on VerilogEval v2, as well as a 96.0% syntax pass rate and 88.0% functional pass rate on RTLLM v2. We further organize VeriMA as a reusable toolkit that connects the core generation, refinement, waveform-debugging, and memory modules with benchmark-specific loading and evaluation interfaces, enabling evaluation on more realistic RealBench tasks.

---


### 71. [An Empirical Study of the Nuances in Probe Design for Reward Hacking Monitoring in RL](https://arxiv.org/abs/2612.23605)

**<font color=#1a73e8>作者：</font>** Siddharth Gadepalli, Lan Dinh, Arnav Mahajan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Studies have shown that under certain conditions, reinforcement learning based fine-tuning of LLMs with a myopic reward policy can incentivize an LLM to reward hack. A detection probe can be trained to recognize dishonest internal activation drifts, which can then be used to harness the training process. However, a probe applies a penalty based on what it learned from its training examples, making the training source consequential in enforcement. We explore the efficacy of linear and structural probes in a comprehensive suite of GRPO-based RL fine-tuning experiments in the MBPP-Honeypot environment, crossing model family, probe type, placement site, training dataset, and placement depth. Probes were trained on specific datasets and then applied to the reward policy as static hack-detector penalties during fine-tuning. In a 144-run sweep, the 48 runs with probes fitted to the target policy's unprobed task rollouts reached 200 steps with final hack rates of 9.1%-38.5% (these probes are both in-domain and on-policy; this design cannot separate the two), while 50 of the 96 runs using general reward-hacking and diverse deception text broke (47 ended early; 3 reached 200 steps with final hack rates of 63%-77%). For probes trained on off-domain data, the outcome depended on the model and, for reward-hacking-text probes on the Qwen models, on the probe site. Probe training data and the model being fine-tuned accounted for the majority of the differences between runs in which reward hacking was suppressed and runs in which it was not. The structural probe did not suppress reward hacking more frequently than the simple probe; when both failed, the structural probe usually failed later, though not significantly so. Probe design is task specific and requires experimentation and curation.

---


### 72. [Visual In-Context Learning for Ophthalmic Diagnosis](https://arxiv.org/abs/2612.23613)

**<font color=#1a73e8>作者：</font>** Jiaxing Shi, Jianan Wei, Xinrong Zeng 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical image diagnosis typically relies on pre-annotated, task-specific datasets to train or fine-tune models for different clinical needs. This paradigm is cumbersome and technically demanding, particularly in highly heterogeneous medical domains with pronounced long-tailed distributions, such as ophthalmology. Large language models can leverage in-context learning to acquire new concepts from more demonstrative examples without fine-tuning. This motivates us to propose VICOD, a Visual In-Context learning framework for Ophthalmic Diagnosis. VICOD formulates visual in-context learning as sequence modeling over a target sample and support images sampled from a dynamic external cohort, enabling adaptive diagnostic support without parameter updates. By expanding the external cohort, VICOD can flexibly accommodate long-tailed disease categories and previously unseen diseases. Extensive experiments across multiple ophthalmic diagnostic tasks show that VICOD delivers strong performance and improves generalization to long-tailed disease patterns and unseen diseases.

---


### 73. [Dual Teacher On-Policy Correction for Multi-Image Fine-Tuning](https://arxiv.org/abs/2612.23617)

**<font color=#1a73e8>作者：</font>** Yu Li, Yong Liu, Ting Zhu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual storytelling and product presentation rely on coherent image sets that preserve subject identity across diverse scenes and viewpoints. However, independent sampling from single-image generators often leads to identity drift and poor cross-output consistency. To address this issue, we propose an SFT-OPD framework that adapts pretrained image generators to produce multiple outputs through joint denoising. We first learn cross-image dependencies through supervised fine-tuning (SFT) on high-quality real-world image groups. We propose reference dropping to promote information exchange among noisy outputs and select a suitable reference RoPE offset to reduce positional bias while preserving reference fidelity. Despite these gains, multi-image SFT can shift the model away from its pretrained single-image distribution and degrade foundational capabilities. To mitigate this shift, we introduce dual-teacher on-policy distillation (OPD), integrating the generation prior of a frozen single-image base teacher with the consistency knowledge of an evolving multi-image teacher initialized from SFT. The teachers provide noise-dependent supervision on the same student-generated states. Experiments with Qwen-Image-Edit-2511 and Qwen-Image-2.1 on human- and object-reference benchmarks demonstrate improved cross-output consistency while largely preserving the base models' foundational capabilities.

---


### 74. [WAVe: Weight-Aware Visual Adaptation for Vision-Language Models](https://arxiv.org/abs/2612.23630)

**<font color=#1a73e8>作者：</font>** Zhuoqun Zhang, Zhengqin Xu, Junxin Lu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large-scale vision-language models have demonstrated strong cross-modal representation capabilities through large-scale image-text pre-training, yet effectively adapting them to downstream scenarios remains challenging. Existing methods mainly adapt either the feature space through prompt learning or the parameter space through parameter-efficient fine-tuning, leaving feature-to-parameter interaction insufficiently explored. Recent feature-conditioned methods bridge the two spaces, but their homogeneous adaptation assumption overlooks structural heterogeneity across Transformer layers and weight types. In this paper, we empirically identify these heterogeneous behaviors in visually induced parameter updates and formulate vision-language adaptation as a structure-aware parameter modulation problem. We propose WaMod, a visually conditioned weight-aware modulation framework that directly transforms visual representations into structured low-rank updates for the text encoder. To accommodate layer-dependent modulation strengths and weight-type-dependent update directions, we design a weight-aware modulator with a low-rank parameterization jointly indexed by layer and weight type, enabling flexible and fine-grained modulation while keeping the pre-trained backbone weights frozen. Extensive experiments across diverse vision-language benchmarks demonstrate that WaMod achieves a 5.08% relative improvement in overall harmonic mean over the average of the compared methods under base-to-novel generalization, while exhibiting strong generalization across datasets and domain shifts.

---


### 75. [SkillSkepticBench: Auditing Skill Applicability and Precondition Gating via Counterfactual Pairs](https://arxiv.org/abs/2612.23635)

**<font color=#1a73e8>作者：</font>** Haozhe Zhang, Zhen Long, Zining Yin  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Skills (this http URL) often boost pass rates; however, single-environment benchmarks cannot distinguish verified applicability from blind following. We introduce SkillSkepticBench, 35 counterfactual task pairs with byte-identical instructions and skills across applicable ($E_{\mathrm{app}}$) and inapplicable ($E_{\mathrm{inapp}}$) workspaces; Studies 2--3 evaluate DeepSeek-v4.1-Flash and Claude-Haiku-4.5 on 25 unedited pairs. Our pre-registered primary hypothesis---that zero-leakage probing beats execution scaffolding on $E_{\mathrm{inapp}}$---is not confirmed (Haiku $+12.0$ pp, $p_{\mathrm{Holm}} = 0.0625$; DeepSeek $-8.0$ pp, $p_{\mathrm{Holm}} = 0.3335$), and a 1,200-episode concurrency-controlled replication agrees. In pre-specified secondary analyses, standalone $E_{\mathrm{inapp}}$ drops are non-significant; DeepSeek's scaffolding gain ($+16.0$ pp, nominal $p = 0.0039$) recurs upon replication, while Haiku's $+28.0$ pp skill-by-environment interaction (nominal $p = 0.023$) was re-estimated at $+13.3$ pp (non-significant). Study 2's synergy failed to replicate after fixing serialization and budget-reporting bugs, underscoring the need for bug-audited, pre-registered agent ablations.

---


### 76. [RelGraph-Judge: Verifying Inter-Claim Relations for Long-Form Factuality Evaluation](https://arxiv.org/abs/2612.23642)

**<font color=#1a73e8>作者：</font>** Shubo Zhang, Zhengyi Zhao, Binyang Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models generate fluent long-form answers, but these answers often contain factual errors. Most factuality evaluators decompose a response into atomic claims and verify each claim independently against retrieved evidence. This approach detects incorrect facts but misses incorrect connections between facts that are individually supported. We define such an unsupported connection as a relational hallucination. We introduce RelGraph-Judge, a factuality evaluator that represents a response as a typed graph of span-grounded claims and expressed relations, spanning seven verifiable relation types such as causal, temporal, and identity. RelGraph-Judge converts each relation into a self-contained proposition and verifies claim and relation propositions separately, allowing it to distinguish claim errors from relation errors. To control retrieval cost, a graph-guided scheduler prioritizes highly connected units and reuses evidence across related units only when a coverage checker finds sufficient information for the target proposition. Otherwise, the system retrieves new evidence. We evaluate RelGraph-Judge on four complementary factuality benchmarks under a matched backbone, audit its relation predictions on a human-annotated subset of naturally generated responses, and use a separate LongFact set for efficiency analysis. RelGraph-Judge achieves a score MAE of 1.07 points against human F1@K' on FaStFact-Bench and 84.29% pairwise accuracy on RelPerturb. Coverage-constrained evidence reuse cuts search queries by 27.90% over retrieving independently for every unit, while the reported quality differences are not statistically significant. These results indicate that explicit relation verification can improve factuality evaluation while controlling the additional cost.

---


### 77. [Not Done Yet: Preserving Resource Obligations for Opaque Agent Tools](https://arxiv.org/abs/2612.23645)

**<font color=#1a73e8>作者：</font>** Yingzhe Tong, Weifei Zang, Weilai Guo 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Agents increasingly delegate work to external software. A diagnostic tool can deliver exactly the inventory an operator requested while also reading sensitive configuration returned by the same query. We study how a resource owner can constrain such effects when the agent delegates correctly and the tool's implementation is opaque. In Stillbound, the owner grants access to objects, fields, and operations. The tool chooses how to complete the task. A gateway constructs the view the tool may see and the changes it may make. When an operation creates a lasting obligation, the gateway also checks whether earlier requests could still break it. We derive this check for atomic replacement of a resource's tags. An unmodified diagnostic tool produced different authorized views under different owner policies. In a separate forwarding test with two language models, all 24 delivered reports retained the running state and image identity. A protected value reached the receiver in all six endpoint-only reports and in none of the eighteen reports produced with field projection. In migration, a gateway that checked only current access deleted the source version before an earlier write revoked access to the recovery copy. Stillbound kept the source version in that case and allowed immediate retirement when the pending write preserved access.

---


### 78. [Betting on Truth: Shaping LLM Metacognitive Confidence through Game-Theoretic Incentives and Batch Contrast](https://arxiv.org/abs/2612.23649)

**<font color=#1a73e8>作者：</font>** Hang Gao, Dimitris N. Metaxas  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) may possess internal signals correlated with answer correctness, yet these signals are not necessarily expressed faithfully through verbalized confidence. We argue that LLM metacognition should therefore be viewed not only as an intrinsic model capability but also as an elicited behavior shaped by external rules, incentives, and interaction contexts. Motivated by this perspective, we formulate confidence elicitation as a game theoretic mechanism design problem. Building on classical proper scoring principles, we introduce a correctness enhanced Brier payoff as a training free protocol that explicitly communicates the consequences of answer correctness and confidence misreporting. Its normative optimum corresponds to answer specific truthful probability reporting for an ideal expected payoff maximizer. We further introduce Batch contrastive elicitation, which presents multiple questions jointly and provides a local reference set to compare knowledge familiarity, ambiguity, reasoning complexity, and potential error sources. The payoff specification determines what confidence behavior should be rewarded, while batch contrast enriches the context from which confidence is formed. We evaluate these mechanisms on four benchmarks and five open-weight and proprietary LLMs. The results show that explicit scoring incentives and batch contrast improve confidence calibration, correct-versus-incorrect discrimination, and high confidence reliability, with more consistent benefits for stronger models and challenging factual tasks. These findings demonstrate that appropriately designed external mechanisms can help transform latent uncertainty signals into more reliable metacognitive behavior without parameter updates or access to model internals.

---


### 79. [CATAMI-aligned benchmark and vision-language foundation models for benthic image analysis](https://arxiv.org/abs/2612.23650)

**<font color=#1a73e8>作者：</font>** Bingqing Zhang, Yang Li, Brano Kusy 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Benthic surveys collect images faster than experts can annotate them. Closing this gap requires automated annotation under a shared taxonomy such as CATAMI (Collaborative and Automated Tools for Analysis of Marine Imagery), so that records remain comparable. Vision-language models are promising annotators because one model handles many survey tasks. However, these models lack CATAMI grounding, which public datasets cannot supply because of incompatible labels and missing reef-monitoring targets. Here, we introduce Benthic-VLBench, spanning six image-question tasks and 38,146 scene-isolated images from six sources. First, we align five public sources to CATAMI. Second, to add the missing targets, we contribute ReefVitals, expert annotations of coral disease, crown-of-thorns starfish and routine survey points. Fine-tuning four open-weight models on Benthic-VLBench yields BenthicSage. Prompting proprietary models with CATAMI labels cannot replace domain training: BenthicSage models outperform them by 14-51 percentage points on benthic cover, habitat and coral health at a fraction of the inference cost. Across unseen sites, BenthicSage closely tracks survey cover for most major benthic groups, whereas rare growth forms and small fauna remain challenging. These resources give monitoring programmes an extensible benchmark and open annotation models.

---


### 80. [DP-Prefix: Differentially Private Prefix Cache Sharing on LLM Serving Systems](https://arxiv.org/abs/2612.23651)

**<font color=#1a73e8>作者：</font>** Seokjin Hwang, Kiwan Maeng  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Prefix caching allows large language model (LLM) serving systems to reuse key-value (KV) states computed for previous queries, reducing redundant prefill computation. When the prefix cache is shared across users, however, timing differences caused by cache hits can leak information about one user's query to another. Existing defenses either isolate users, forfeiting cross-user reuse, or rely on heuristics without formal privacy guarantees. We present DP-Prefix, a differentially private admission mechanism for shared prefix caches. DP-Prefix builds on sparse histogram mechanisms to bound the information of any individual query or user being leaked through the shared cache state, providing formal query- or user-level differential privacy guarantees. To improve utility under the noisy and limited signals exposed by the admission mechanism, DP-Prefix introduces several optimizations to prefix-cache management. Compared with isolating queries or users (private but inefficient), DP-Prefix improves cache utilization and reduces time-to-first-token (TTFT) by up to $31.61\times$, even under a strong privacy setting of $\varepsilon=1$ and $\delta=N^{-1.1}$ for $N$ queries. Compared with unrestricted prefix sharing (efficient but not private), DP-Prefix keeps, on average, 78% of the cache hits that unrestricted sharing achieves on published traces while providing formal privacy guarantees. We further show that even an attacker with exact knowledge of the prefix-cache state cannot infer private information beyond what is permitted by the differential privacy guarantee.

---


### 81. [Beyond Voting: Learning Internal Correction from Answer Competition](https://arxiv.org/abs/2612.23653)

**<font color=#1a73e8>作者：</font>** Xu Tang, Kun Wang, Haolang Lu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When a large language model is sampled repeatedly for the same question, the resulting outputs can expose a reachable target alongside a recurrent competitor. Such output variation is commonly used for post-hoc voting, verification, or reranking. A question that remains insufficiently explored is whether such output variation also reveals reusable internal answer competition that can support correction from within the model, rather than merely providing candidates for selection. In this work, we propose Mean Branch-Contrast Correction (MBCC), which contrasts a target with a competitor, computes the target-over-competitor gradient of the likelihood margin at the prompt-final post-block residual state, and aggregates these gradients across training examples into a fixed correction direction. For each held-out prompt, MBCC performs a frozen prefill-only intervention with one hooked prompt prefill and one small relative-additive update at each layer of a frozen five-layer window; the ten seeded continuations reuse the resulting intervened prompt cache, with no decoding-step intervention. Experiments across four context-grounded datasets and three models show that MBCC consistently improves Pass@10 and substantially outperforms strictly matched Endpoint Activation Difference (EAD) and Probe-based Residual Steering (PRS) baselines. Further internal analyses show that target and competitor answers form a readable separation in endpoint residuals, while target-over-competitor gradients at the prompt-final post-block residual state provide a more effective signal for intervention. These results show that recurrent model-generated competitors, when paired with task-provided targets, provide a reusable within-task signal for internal correction.

---


### 82. [Evidence-Bottleneck Agent for Psychiatric Diagnosis: Measuring and Restricting What Moves the Decision](https://arxiv.org/abs/2612.23655)

**<font color=#1a73e8>作者：</font>** Jian Sun, Min Hu, Zongjun Zang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models are being studied for psychiatric diagnosis, but accuracy does not reveal what a diagnosis rests on. A patient's account mixes clinical evidence (symptoms and their time course) with self-reported diagnoses, emotional expression and unrelated details. We introduce a placebo-controlled audit that measures the influence of each information type on one scale, pairing every targeted edit with a control edit to remove the effect of editing. Across ten models, a diagnosis named by the patient was the strongest non-clinical influence and often outweighed an individual criterion, whereas emotional expression had little influence once editing was controlled; which symptoms were reported mattered more than how long they had lasted. Instructions, criteria lists and existing diagnostic agents did not remove the self-label influence, because their deciding models still read the whole account. We propose the Evidence-Bottleneck Agent, which extracts typed notes sentence by sentence, links each note to its source and gives the deciding model only the resulting evidence record. On MentalBench, LingxiDiag and E-DAIC, the agent reduced the influence of self-reported diagnoses and irrelevant sentences. Across four readers on MentalBench, the influence of a wrong self-label fell from 1.62--3.60 to 0.00--0.18 log-odds units, while time-course sensitivity and accuracy increased. Two psychiatrists judged more than 91% of the notes accurate and the criterion judgements consistent with their own. Restricting what the deciding model reads was more effective than instructing it what to ignore, and the record lets clinicians check what each diagnosis rests on. The code is publicly available.

---


### 83. [Faithful but Wrong: Romanized Code-Mixed Queries Break Retrieval While Faithfulness Metrics Barely Move](https://arxiv.org/abs/2612.23682)

**<font color=#1a73e8>作者：</font>** Srinivasa Sai Chava  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Hundreds of millions of people type their own languages in Latin script, mixing in English as they go. We ask what this does to retrieval-augmented generation, and find a failure that the faithfulness half of the standard monitoring stack barely registers on the answers it checks. On a 421-query testbed in Tamil, Telugu and Hindi whose romanized forms are fully human-validated, romanizing a query costs more than asking it in a different language altogether: against the strongest retriever tested, English queries beat romanized ones by +0.1426 nDCG@10 ($p = 4.4\times 10^{-17}$), and the pattern holds in all 9 language-by-encoder cells. The damage reaches the answer -- correctness falls 21.6 pp -- but the metrics a production system watches barely move. Lexical groundedness does not change at all (-1.0 pp, $p = 8.2\times 10^{-1}$); under two entailment models faithfulness falls 4.2 and 6.6 pp, making it 5.2x and 3.3x less sensitive than correctness to the same intervention -- though with wide intervals ([2.8, 17.9] and [1.7, 15.1]), so it is the direction that is robust and not the magnitude. We trace this to a specific blindness: among answers actually produced, correctness collapses from 68.5% to 2.3% depending on whether the answer is present in the retrieved context at all, while groundedness moves only from 79.9% to 71.3%. Finally we show the gap is partly repairable -- rank fusion over a query, its rule-based transliteration and an LLM rewrite closes 34.4% of it -- and chart how far native-script retrieval tolerates character noise.

---


### 84. [When Redaction Breaks Debugging: Measuring and Mitigating Diagnostic Information Loss in LLM Agent Traces](https://arxiv.org/abs/2612.23685)

**<font color=#1a73e8>作者：</font>** Chaitanya Anne, Deepthi Sai Anantaneni, Satya Chalavadi  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Debugging an LLM agent means reading traces that hold personal data, and the redaction pipeline decides what the debugger can still see. We compare ten redaction views of agent traces on diagnosis and privacy, using a synthetic support-agent testbed, a trained probe, four LLM judges, Microsoft Presidio, and identity mistakes made by real LLM agents. Identity faults survive redaction only if the view keeps the comparison that defines them. Typed placeholders (<EMAIL>) hid 94-100% of injected identity faults from three judges and all natural identity mistakes in a prespecified held-out study (0 of 79 named, against 35 on full traces). Numbered placeholders (<EMAIL_1>) kept the injected faults but only 15 of the 79 natural ones, because agents told customers apart by partial identifiers ("phone ends in 5349") that placeholders sever. Our main contribution, derived tokens that tie such a fragment to the token of its full value (<PHONE_2.last4>), raised this to 27 of 79 (prespecified primary test, exact McNemar p = 0.0018). The gain requires a detector that catches most full values: in a controlled sweep it held at 85% and 100% recall (+12.7 and +13.9 points) and vanished at 70% and below, and with Presidio it fell to 2.5 points (p = 0.77). The natural mistakes came mostly from one agent (73 of 79). On the privacy side, detector coverage and key scope matter far more than token spelling; Presidio left 56% of traces with a readable identifier. Content-free views also led a judge to accuse correct agents of looping until its brief stated the retry rule. We separate results that follow by construction from those that are measured.

---


### 85. [CA-VAL: Can Language Models Themselves Provide Reliable Step-Level Credit Assignment Signals?](https://arxiv.org/abs/2612.23691)

**<font color=#1a73e8>作者：</font>** Yingguo Gao, Zhitong Dong, Jicai Pan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> While reinforcement learning with verifiable rewards (RLVR) has achieved remarkable success in language model reasoning, it still lacks fine-grained credit assignment. To bridge this gap, recent methods extract self-derived credit signals directly from the policy itself, such as token entropy, on-policy self-distillation (OPSD), and answer-belief probes, as training-free proxies for token- or step-level credit. Yet can signals derived from the model itself genuinely provide reliable credit assignment? To investigate this question, we introduce \textsc{CA-VAL}, a benchmark for systematically evaluating self-derived credit signals at the step level. \textsc{CA-VAL} evaluates each signal along two complementary axes: (i) whether it faithfully captures a step's oracle advantage (its contribution to final-answer success, estimated via independent Monte Carlo rollouts), and (ii) whether it identifies mathematically erroneous reasoning steps. Across $\sim$3,000 candidate steps from $\sim$200 math problems and two models, existing self-derived signals struggle on both fronts. On our primary OLMo-3-7B common evaluation set, even the best signal reaches a within-prefix correlation of only $0.246$ with the Monte Carlo advantage estimate and at most $54.5\%$ balanced accuracy at predicting advantage direction, while specialized credit signals do no better than plain likelihood at catching erroneous steps. Taken together, our findings suggest that the empirical gains of such methods may stem from mechanisms other than accurate credit assignment.

---


### 86. [What's Lost in Leaderboards? Use-Case-Specific Criteria for Preference-Based LLM Leaderboards](https://arxiv.org/abs/2612.23694)

**<font color=#1a73e8>作者：</font>** Rachel M. Kim, Megan Li, Anna Kawakami 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Human preference-based leaderboards have become a central approach for evaluating generative AI (GenAI) models. However, these leaderboards record only which response users prefer while obscuring the reasons why, limiting the interpretability, usefulness, and validity of rankings. In this paper, we investigate the criteria underlying binary preference judgments in leaderboard-like settings across three common large language model (LLM) use cases: searching for specific information, editing provided text, and reflecting on personal relationships. Using an exploratory mixed-methods design combining 24 think-aloud interviews and a survey of 448 LLM users, we derive and validate comprehensive evaluation criteria for each use case. We find that most criteria are unique to specific use cases, rather than shared across use cases. Through a comparative analysis, we find that users surface unique criteria which are neither captured in previous papers nor derivable using computational methods from prior work. Based on our findings, we discuss recommendations for leaderboards conditioned on use cases and exploring alternative methods of eliciting diverse prompts from users in leaderboard interfaces.

---


### 87. [CIFR: Reinforcing Persona Robustness and Fidelity](https://arxiv.org/abs/2612.23695)

**<font color=#1a73e8>作者：</font>** Rui Xu, Yinghui Xu, Libo Wu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Persona prompting, which instructs a large language model (LLM) to answer as a person with a given identity, systematically distorts model behaviour. An irrelevant identity leaks stereotypes into unrelated reasoning, while a relevant identity is often ignored. Prompt-based debiasing is repeatedly shown ineffective, and inference-time methods flatten all persona behaviour, erasing legitimate personalization along with the leak. We argue that the reason is a tension between the requirements themselves: a persona model owes an expertise advantage to a matching identity, robustness to irrelevant attributes, and fidelity to graded ones, yet any procedure that makes a model ignore an identity also erases the expertise signal that makes personas useful. We propose CIFR, a reinforcement-learning method that operationalizes these desiderata as a reward. For each item, CIFR rolls out neutral, irrelevant, and relevant personas, then penalizes decision shift under the irrelevant persona (counterfactual invariance), rewards the correct fidelity ordering across relevant personas of graded expertise, and preserves accuracy. On the Principled-Personas suite, CIFR cuts the irrelevant-persona decision-shift rate from 23.4% to 6.1% and raises fidelity (Kendall's $\tau$) from 0.31 to 0.58, while matching the accuracy of a persona-blind reinforcement-learning control and introducing no new sycophancy.

---


### 88. [Feeding Draft Models Richer Target Features: Sparse Feature Fusion and Slot Mixing for Speculative Decoding](https://arxiv.org/abs/2612.23699)

**<font color=#1a73e8>作者：</font>** Rui Guo, Xiandong Zhao, Tiantian Han 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Block-parallel speculative decoding accelerates large language model inference by drafting multiple tokens in one forward pass and verifying them in parallel, while preserving the target model's output distribution. Despite the computational benefits of eliminating sequential drafting, the resulting one-pass design creates two structural challenges: the drafter must gather rich target context at once without excessive capture and aggregation overhead, and differentiate all mask slots without iterative feedback. In response, we present DFusion, a plug-and-play architecture that co-designs training and serving to address both bottlenecks. SSM (Sparsity-driven Source Mixing) enriches target-feature conditioning and learns sparse source mixtures, which are accumulated directly in the target forward pass to reduce serving overhead. SlotMix introduces signed per-channel slot operators at residual boundaries, enabling efficient differentiation of draft slots. In addition, DFusion can be smoothly integrated into mainstream block-parallel drafter architectures, including DFLASH2, DSpark, and Domino, in a plug-and-play manner. Through a prototype implementation on SGLang and comprehensive experiments with Qwen3-4B on six benchmarks, DFusion improves acceptance length by up to 5.9% and output TPS by up to 13.8% compared with state-of-the-art block-parallel drafters.

---


### 89. [FormalEcon: A Multi-Agent System for Formal Verification and Problem Solving in Economic Theory](https://arxiv.org/abs/2612.23709)

**<font color=#1a73e8>作者：</font>** Ruibo Song, Ce Li, Ethan X. Fang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We propose $\mathtt{FormalEcon}$, a multi-agent AI system built around the Lean proof assistant for verifying published economic theory and solving open-ended theoretical problems without answer keys. Unlike Lean provers designed for fixed-statement mathematics with canonical definitions, economic theory relies on prose conventions that shape the underlying model, adapts definitions across papers, and routinely poses open-ended questions. Guided by a strict separation of roles, $\mathtt{FormalEcon}$ divides statement writing, proving, and independent Lean-backed auditing across specialized large language model agents. Specifically, it records how each formal assumption relates to the source text, checks definition compatibility before reuse, pairs refuted claims with Lean-verified counterexamples and proved companion statements, and routes open-ended questions by question type. Across a graduate microeconomics textbook and four research papers (110 stated results), $\mathtt{FormalEcon}$ proved 86 results as printed, produced counterexamples under the recorded interpretation with proved companion statements for~22, and left 2 unproved. Working without answer keys, it also answered all 213 formalizable parts of 98 doctoral problems (with 14 parts calling only for discussion). We open-source the resulting audited Lean library (3,883 theorems, 1,296 definitions, and 5,721 assumption-record rows) together with the full $\mathtt{FormalEcon}$ codebase. These artifacts give economists a reusable, machine-checked foundation to repair proof gaps without altering theorems, test how conclusions respond to changing assumptions, and transfer results across differing model definitions.

---


### 90. [Do AI Reviewers Ask for More? Experiment Requests and Reviewer Follow-Up in Peer Review](https://arxiv.org/abs/2612.23720)

**<font color=#1a73e8>作者：</font>** Zijun Zhang, Yupei Yang, Yifan Ma 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reviews generated by large language models (LLMs) are increasingly common: a detector labels about one fifth of reviews at the International Conference on Learning Representations (ICLR) 2026 as fully AI-generated. Experiment requests are a review's costliest demand on authors, yet few studies have measured both how many experiments AI-generated reviews request and how reviewers respond once authors run them. We pair AI-generated and human-written reviews of the same paper from ICLR 2024 to 2026. An LLM extracts each experiment request and labels the authors' response; human annotators validate samples. Across 3,000 review pairs from 2026, AI-generated reviews made 1.12 more new-experiment requests per review than human-written reviews. Among AI-edited reviews, only heavily edited ones differed significantly. Four LLMs reviewing some of these papers on their own also made more requests, even under a length limit. In 2026, authors ran more experiments for AI-generated reviews, yet these reviews less often received a follow-up; in 2025, their ratings rose less often after requested experiments were run (27% versus 38%). Overall, AI-generated reviews asked for more experiments, yet the experiments authors ran for them were less often followed up. Policies on LLM use may therefore need to cover the stages after the rebuttal.

---


### 91. [VeriTile: Machine-Checked Verification of Triton Kernels with LLM Agents](https://arxiv.org/abs/2612.23724)

**<font color=#1a73e8>作者：</font>** Zenan Li, Ziran Yang, Mike He 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> GPU kernels implement the core computations of machine learning, and a buggy kernel can silently corrupt training and inference. Testing checks a kernel on only a few inputs, whereas formal verification can prove it correct for all valid inputs. However, verifying real-world kernels is challenging: it requires a faithful formal model of the kernel, a way to handle floating-point arithmetic, and substantial manual proof effort. This paper introduces VeriTile, a framework for verifying kernels written in Triton, a popular Python-based GPU programming language, using the Lean proof assistant. To obtain a faithful model, it embeds Triton in Lean with a formal semantics, so developers can copy a kernel into Lean almost line by line and state its properties as theorems, e.g., correctness against a mathematical specification or equivalence to a reference kernel. To handle floating-point arithmetic, it proves equivalence modulo rewrite rules, where each rule is either proved in Lean or validated by statistical tests and kept as an explicit assumption. To reduce proof effort, we introduce TileProver, which equips LLM agents with reusable lemmas and specialized tactics for generating proofs that Lean checks. To evaluate VeriTile, we also construct VeriTileBench, a benchmark of 518 verification tasks from TritonBench-G, PyTorch and Triton issues, and pretraining workloads. On VeriTileBench, VeriTile formalizes 417 tasks, proves 176 of 177 real-arithmetic correctness goals, and settles 391 of 417 floating-point equivalence goals. The lemma library and tactics improve proof success rates for every LLM and agent harness that we evaluate. VeriTile is a step toward a future in which every GPU kernel, whether written by humans, compilers, or LLMs, comes with a machine-checked guarantee.

---


### 92. [CompJudge: Fine-Grained Comparative Evaluation using Multimodal LLM for Subject-Driven Generation](https://arxiv.org/abs/2612.23734)

**<font color=#1a73e8>作者：</font>** Nam Hyeon-Woo, Wenbin Ouyang, Ciprian Corneanu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Subject-driven generation (SDG) evaluation using multi-modal LLMs (MLLMs) provides better interpretability and stronger alignment with human judgment than traditional embedding-based methods. However, MLLM-as-a-Judge scores are limited in differentiating between error and error-free SDG images. In this paper, we propose CompJudge, which overcomes these limitations by introducing comparative capabilities to MLLM-as-a-Judge and recalibrating scores based on comparison results. To rigorously evaluate the correctness of SDG evaluators, we introduce CompILIAS, a diagnostic benchmark of triplets (reference, identity-preserving image, identity-degraded image) with verified binary ground-truth labels indicating whether the SDG image preserves the reference identity. We demonstrate improvements of SDG evaluation over existing approaches: 8.9pp on CompILIAS and 10.62--15.98pp on the DreamBench++ dataset. These improvements consistently generalize across diverse MLLM backbones and across subject categories.

---


### 93. [REEL: Learning a Video Retriever to Match Event Order and Local Content](https://arxiv.org/abs/2612.23739)

**<font color=#1a73e8>作者：</font>** Seonwoo Choi, Dong-Hee Kim, Juyeon Ko 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A video search query may specify the order of events or describe only local content, rendering it partially relevant to a video. Embedding models built on multimodal large language models (MLLM embedders) compress each query and video into a single global embedding, typically the hidden state at a designated token, and rank videos by the cosine similarity between these embeddings (global similarity). Our diagnosis shows that global similarity struggles with event-order discrimination and partial-relevance retrieval, whereas order and local similarity computed from query token and video segment representations of the same embedder complement it. We propose REEL (REtrieval with Event order and Local content), which trains the embedder to strengthen local similarity, sharpen order similarity with negative queries that reorder the same events, and keep the distribution of global similarity close to that of the original embedder. Lightweight adaptive similarity fusion then combines them according to the query and its candidate videos. For WeMM-Embedding-2B, REEL improves event-order discrimination by up to 19.2 on VideoComp and partial-relevance retrieval by 10.7 in downstream CoM$^2$ temporal grounding mIoU, with consistent gains across different backbones and model sizes.

---


### 94. [Learning Affinities, Optimizing Identities: Minimum Cost Multicut for 3D Object Mapping](https://arxiv.org/abs/2612.23742)

**<font color=#1a73e8>作者：</font>** Yuong Chen, Shaoxuan Yuan, Nikolai Kalischek 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D object mapping---parsing multi-view RGB observations of a static 3D environment into persistent, localized object entities---is central to spatial intelligence. Recent research efforts increasingly train large end-to-end models on curated 3D instance annotations, yet these models often struggle to generalize to unseen environments. Even proprietary frontier vision-language models can miss objects or fail to consistently associate identities across views in cluttered scenes. Instead of relying on monolithic end-to-end learning, we show that the core of this task can be formulated as a structured combinatorial problem. Specifically, given per-frame object masks extracted by off-the-shelf image detectors, we establish consistent identities by framing multi-view association as a Minimum Cost Multicut problem: solving for a globally coherent partition over an undirected graph whose nodes represent individual masks and whose edges are weighted by pairwise affinities. To supply the multicut optimization with unbiased affinity estimates, we introduce a novel transformer model that jointly processes appearance and geometric cues from multi-view 2D observations. Despite being trained solely on synthetic indoor data, this model generalizes reliably to out-of-domain scenes. Optimizing multicut over the predicted affinities achieves significantly better clustering than prior heuristic-based methods. Finally, pairing our identity association method with modern off-the-shelf image detectors achieves state-of-the-art zero-shot performance on downstream 3D instance segmentation and bounding box estimation, even outperforming a frontier VLM-based pipeline. Our results demonstrate that when a task possesses clear mathematical structure, combining learned local perception with principled global optimization offers a compelling alternative to scaling up end-to-end 3D training.

---


### 95. [How Does Generative AI Improve Scientific Research Design? Mechanisms of Human-AI Collaboration](https://arxiv.org/abs/2612.23752)

**<font color=#1a73e8>作者：</font>** Lijie Zhou, Junyu Ji, Peiran Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Although generative artificial intelligence (AI) is increasingly used in scientific research, how it improves research design remains insufficiently understood. This mixed-methods study involved 30 researchers and blinded evaluations by 25 domain experts. Evaluations of 29 paired proposals revealed a significant preference for AI-assisted designs. Drawing on research proposals, human-AI interaction records, interviews, and expert comments, we develop an empirically grounded framework distinguishing representational improvement through articulation from substantive improvement through exploration and refinement. Exploratory comparisons show that senior researchers and participants who disclosed their existing designs to AI received greater overall preference advantages than their respective comparison groups. The career-stage difference was particularly evident for data sources. The disclosure association with overall preference was sensitive to statistical adjustment and permutation testing. These findings advance a process-oriented account of human-AI complementarity by distinguishing knowledge possession, disclosure, and integration. Research organizations should support differentiated collaboration strategies, strengthen researchers' evaluation and integration capabilities, and distinguish presentation improvements from substantive contributions.

---


### 96. [TraceGym: Failure-Driven Environment Synthesis for Training Terminal Agents](https://arxiv.org/abs/2612.23755)

**<font color=#1a73e8>作者：</font>** Dingjie Song, Yutong Dai, Kai Mei 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents are increasingly used to solve tasks in terminal environments, yet they still make frequent mistakes. These failures are a valuable learning signal, because the same kinds of errors, such as declaring success without checking the output, recur across otherwise unrelated tasks. Prior work uses such failures as feedback at inference time, fine-tunes on corrected trajectories, or synthesizes new tasks around the capability that failed. However, none of them makes the agent revisit the situation in which it erred and learn to act correctly there. We introduce TraceGym, a fully automated pipeline that turns an agent's failures into executable training environments, each placing the agent back in a situation where it made a wrong decision so that it can learn the right one. It has three stages. Failure diagnosis distills the agent's errors into failure contracts, reusable specifications of a wrong decision and its correct alternative. Environment synthesis recreates each contract in tasks drawn from a separate training pool, through a minimal change that leaves the task's objective and verifier intact. Training then uses this existing verifier as the only reward, so no new reward design is needed. From failures of Qwen3.6-27B on Terminal-Bench 2.1 and a task pool disjoint from the benchmark, TraceGym produces 225 training environments. Training the same model on these environments, without teacher demonstrations, raises its Terminal-Bench 2.1 success from 48.8% to 56.2%, above the 50.3% of reinforcement learning on the same pool evaluated under the same protocol. On TerminalWorld-Verified, an out-of-distribution benchmark, success rises from 44.5% to 50.0%, and Qwen3.5-4B, a model whose failures were not used, also improves on both benchmarks.

---


### 97. [SMF-Bench: Measuring and Closing the Knowledge Gaps of Large Language Models in Sheet Metal Forming](https://arxiv.org/abs/2612.23759)

**<font color=#1a73e8>作者：</font>** Zahra Sadeghi, Danish Tiro Galebotswe, Naichen Shi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly asked for the domain knowledge that manufacturing process planning requires, yet how much of this knowledge they hold, and how reliably they apply it, has not been measured. We address this question for sheet metal forming, where a wrong blank size, number of draws or die radius leads to torn parts and damaged tools. We introduce SMF-Bench, the first LLM knowledge benchmark for sheet metal forming, with 2,839 questions that are each traced to a page of their source, and use it to assess ten proprietary and open-weight LLMs. The models recall facts well but are much less reliable when they explain a mechanism or judge a process choice. Their reliability improves substantially when the relevant documents are supplied with the question, which also allows locally run open-weight models to approach proprietary ones. Benchmark scores predict performance on process-planning tasks, and the pattern of failures shows where knowledge is missing. The benchmark thus allows an LLM to be assessed and improved before the model is trusted with knowledge-intensive forming decisions.

---


### 98. [FIELD: A Prospective Cross-Sport Benchmark for Language-Model Forecasting and Information Use](https://arxiv.org/abs/2612.23783)

**<font color=#1a73e8>作者：</font>** Yiran Zhao, Lu Zhou, Ruyi Chen 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Forecasting unresolved events requires models to use evolving evidence, express uncertainty, and update beliefs, yet how observable information use and belief updating relate to forecast quality remains unclear. Sports provide a natural testbed for studying these relationships, with scheduled events, verifiable outcomes, and meaningful intermediate states. We introduce FIELD, a dynamic, prospective cross-sport benchmark for early and near-event forecasting of how sporting events unfold and end. FIELD freezes forecasts and observable workflow records before each event, enabling assessment of both predictive quality and information use. We evaluate seven frontier language-model systems on 232 football, basketball, and baseball events. Across sports, forecast performance is strongest for final Outcome, while richer score distributions and trajectories remain harder. We further find that better trajectory forecasts are associated with better outcome forecasts; observable workflow does not reliably track forecast quality; and later forecasts mostly refine probabilities rather than change the leading prediction. A separate STEP study prospectively tests whether these findings can be translated into a structured forecasting procedure, with effects varying substantially across events. A subsequent prospective cohort provides independent evidence for the trajectory--Outcome association and further tests diagnosis-motivated forecasting procedures, illustrating FIELD's role as a continuously usable evaluation and research framework.

---


### 99. [Quantum Range Query for Spatial--Temporal--Semantic Trajectory Data with LLM-Enriched Place Summaries](https://arxiv.org/abs/2612.23792)

**<font color=#1a73e8>作者：</font>** Hao Li, Zhihang Liu, Jinlin Wu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Efficient range querying is fundamental to large-scale trajectory data analysis, yet classical spatial indexes remain constrained by the cost of identifying and retrieving matching records. Emerging quantum algorithms offer new opportunities for accelerating data retrieval, but their application to multidimensional spatial--temporal--semantic trajectory data remains underexplored. This paper introduces Quantum Range Query (QRQ), a hybrid quantum--classical framework that integrates classical spatial indexing with quantum search and LLM-enriched place semantics. QRQ extends three established index structures, namely KD-tree, packed R-tree, and TB-tree, by combining classical geometric pruning with quantum random-access memory (QRAM) and amplitude amplification to prepare matching records in quantum superposition. An additional semantic layer incorporates hierarchical place categories and LLM-generated place summaries to support spatial--temporal--semantic retrieval. Experiments on four urban trajectory datasets from Beijing, Shenzhen, Rome, and San Francisco demonstrate a median $31.2\times$ speedup for spatial--temporal queries, with 105 of 108 configurations outperforming classical baselines under the ideal QRAM model. Semantic QRQ further achieves speedups in 83.4\% of evaluated configurations, although performance varies with semantic selectivity and index structure. Our findings reveal that quantum advantage depends critically on geometric pruning, query selectivity, and the availability of internal-node semantic witnesses. These results establish a foundation for exploring quantum-assisted trajectory databases and more efficient geospatial retrieval, while highlighting the need for practical QRAM implementations and end-to-end validation. QRQ is written C++ and the python implementation is available at this https URL

---


### 100. [In-Context Skill Libraries (ICSL): A Framework Study for Training-Free Skill Learning from Raw Experiences](https://arxiv.org/abs/2612.23799)

**<font color=#1a73e8>作者：</font>** Avishek Biswas, Lukas Judith, Suraj Narayanan Sasikumar  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A well-written agent skill is a self-contained instruction indicating what the ideal action(s) should be given a particular environment state. We propose ICSL (In-Context Skill Libraries), a framework for extracting skill libraries from raw agent rollouts without updating any model weights. Each skill is written in prose for the actor to consult in its prompt: it names a situation, gives an action for it, and carries a lesson about how useful that action is. ICSL constructs these skills from the agent's own successful and failed attempts, reducing the considerable human effort of writing and revising them by hand. We study two skill extractors, namely HT-ICSL (Hierarchical Trajectory ICSL) and RLM-ICSL (Recursive Language Model ICSL). HT-ICSL annotates steps, distills skills from each episode, and aggregates them into a list, whereas RLM-ICSL places the raw rollouts in a Python REPL and lets the model choose what to inspect and how to manage its context before producing candidate skills. Both HT-ICSL and RLM-ICSL produce libraries that outperform the no-skills baselines on TextCraft and ALFWorld; the best skills placed directly in the actor's prompt improve task success by 0.104 on TextCraft and 0.260 on ALFWorld. On HotPotQA, the best library scores 0.825 answer F1, compared with 0.828 without skills. We compare both extractors against two concurrent training-free methods: across the three environments, under both full-library prompting and catalog-based lookup, the stronger ICSL variant leads in five of the six comparisons and ties in the sixth.

---


> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-264](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
