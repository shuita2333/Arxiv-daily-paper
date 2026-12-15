# 🧠 大模型相关研究 | 2026年12月16日

> 本类共 **486** 篇论文：已确认 **455** 篇，待复核 **31** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**151-200**（第 4/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-486](./part-10.md)

---

### 151. [U-tagging: Estimating & Communicating Claim-Level Uncertainty in Language Models via Markup](https://arxiv.org/abs/2612.20219)

**<font color=#1a73e8>作者：</font>** Dennis Ulmer, Rochelle Choenni, Ivan Titov  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The tendency of large language model (LLM) chatbots to produce authoritative but incorrect statements has motivated research into quantifying and communicating their uncertainty. Recent works focus on linguistic means, either through epistemic markers (e.g. very likely, it might be the case that) or numbers (e.g. 100 %, confidence: 5/10). While intuitive, their interpretation differs between users based on personal, cultural, and conversational context, and teaching them to LLMs can be challenging. We propose a new framework, uncertainty tags (or simply, u-tags), that encodes the reliability of an LLM's response in markup. U-tags can be added without affecting the target model, express claim-based reliability, and can be rendered ad hoc to the user, enabling personalization. We show that choosing u-tags consistent with model beliefs enables application to long-response tasks, and that it places tags more appropriately and consistently than baselines across four tested datasets and four white or black-box models. We also analyze cost-performance trade-offs of different u-tagging methods, and in a human user study, we further demonstrate that rendered u-tags and additional explanations can increase user confidence in distinguishing correct and incorrect claims.

---


### 152. [More Than Meets the Eye: When Text Overrides Correct Visual Answers in Multimodal LLMs](https://arxiv.org/abs/2612.20239)

**<font color=#1a73e8>作者：</font>** Pinqiao Wang, Daiqing Qi, Wenhao Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A multimodal large language model (MLLM) can answer a question correctly from an image and then change its answer to the one given in a misleading note. We identify this phenomenon as Visual Overwrite. We then introduce EyeWitness to measure overwrites by pairing image-only and conflict responses for each of 12 models on 1,000 open-ended questions. A misleading note overwrites 15-77% of correct image-only answers across eight open models. When we compare questions that each model answers correctly with both the clear and blurred images, mild blur raises the mean overwrite rate from 41% to 55%. Verified edits that change the answer supported by the image reveal overwrites in both directions. Even on questions with an overwrite, adding the image generally shifts candidate scores toward the correct answer in seven of eight open models. In three models, activation patching most often restores a higher first-token logit for the correct answer than for the decoy when applied in late decoder layers. When the image-only answer is available as a candidate, contrast with a degraded image ranks the correct answer first on 64-99% of overwrite cases. Without that candidate, contrastive decoding still recovers 20-48% on three models. EyeWitness makes robustness to misleading text a measurable target for multimodal model development. Its paired tests can show whether training or decoding changes reduce overwrites and preserve gains from accurate notes.

---


### 153. [BHASHAVEDA: Benchmarking Cultural Knowledge and Contextual Understanding Across Languages](https://arxiv.org/abs/2612.20240)

**<font color=#1a73e8>作者：</font>** Arpan Phukan, Gopendra Vikram Singh, Avinash Kumar 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models and vision-language models are increasingly deployed across culturally diverse settings, yet their ability to interpret fine-grained regional practices remains limited and uneven. We introduce BHASHAVEDA, a platform for assessment of reasoning across multilingual perspectives and cultural heritage, for evaluating whether models can move beyond cultural recall to produce evidence-supported, community-sensitive reasoning. BHASHAVEDA contains 1,782 human-curated scenarios and 21,384 language-specific instances of question-answer pairs drawn from videos, transcripts, regional websites, reference pages, and cultural articles spanning English, Hindi, Bengali, Assamese, mixed Hindi-English, and Urdu-influenced Hindi. Each scenario is paired with three complementary questions that converge on the same cultural interpretation while probing context recognition and the significance of specific cultural elements. A fourth manually supervised question targets cultural knowledge that a reference model omits, flattens, hallucinates, or answers only after substantial human correction. These questions are organized into four intervention levels, from directly answerable cases to questions, answers, and rationales authored entirely by human annotators using verified local knowledge. The benchmark covers eight cultural dimensions, including festivals, ritual food, clothing, folklore, performance, kinship, ecology, and misconception correction, while explicitly representing regional and intra-community variation. Across evaluated models, scenario grounding substantially improves answer similarity, but the gains do not eliminate unsupported claims, low cultural-entity recovery, or inconsistencies across complementary questions.

---


### 154. [From ICL to SFT: Rethinking Workload-Adapted Enterprise NL-to-SQL with Fine-Tuned SLMs](https://arxiv.org/abs/2612.20252)

**<font color=#1a73e8>作者：</font>** Ayush Agarwal, Ashish Talreja, Manasi Patwardhan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large Language Models (LLMs) have significantly advanced natural language to SQL (NL-to-SQL) capabilities, enabling intuitive database interfaces. Enterprise databases present a unique setting in that they contain rich logs of historical NL-SQL queries, commonly referred to as the database workload that could be leveraged to boost the NL-to-SQL capabilities of LLMs. However, due to limited availability of labeled workload data, In-Context Learning (ICL) with proprietary LLMs has emerged as the dominant approach in the literature. In this work, we challenge this reliance on ICL by exploring the efficacy of fine-tuning open-source, task-aware Small Language Models (SLMs) directly on the available workload. Our findings demonstrate that Vanilla Supervised Fine-Tuning (SFT) with SLMs over workload, with and without augmentation of LLM-generated synthetic data, matches few-shot ICL with an LLM while reducing inference latency substantially. We thus propose a compelling, robust, and efficient alternative to proprietary LLMs for workload-adapted NL-to-SQL task.

---


### 155. [Towards Generalizable Medical Vision-Language Models for Pathology Classification via Reinforcement Learning](https://arxiv.org/abs/2612.20265)

**<font color=#1a73e8>作者：</font>** Ahmet Salih Yaman, Yaşar Utku Alçalar, Yingxue Zhou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) have demonstrated strong visual reasoning capabilities and are increasingly adopted for medical imaging, including MRI. However, pathology recognition with medical VLMs is commonly trained and evaluated using multiple-choice questions (MCQs), leaving their generalization beyond predefined answer choices unclear. On a fastMRI+ derived knee and brain MRI benchmark, we show that an MCQ-trained VLM achieves 96% accuracy in the standard MCQ setting, but performance drops to 57% when answer choices are shuffled and falls below 7% when the model must identify the pathology from the full curated vocabulary, revealing limited generalization beyond the MCQ setting. To address this limitation, we propose a two-stage training framework over the full pathology vocabulary. We first perform parameter-efficient supervised fine-tuning, followed by Group Relative Policy Optimization (GRPO) to further improve generalization, yielding substantial gains in full-vocabulary (FV) accuracy and robustness to answer-option order. We further extend the framework with Rank-DDx, which generates a ranked top-3 differential using rank-wise credit assignment and substantially improves top-3 recall while preserving top-1 accuracy. Our results highlight the importance of moving beyond MCQ-based training toward more generalizable and clinically meaningful pathology recognition with medical VLMs. Code will be released.

---


### 156. [Learning Libraries of Scheduling Heuristics with Verifiable Rewards](https://arxiv.org/abs/2612.20271)

**<font color=#1a73e8>作者：</font>** Saif Punjwani, Zhiting Zhu, Wael Boukhobza 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> NP-hard problems are expensive to solve exactly at scale, so practitioners resort to heuristics, hand-written rules that execute quickly and give acceptable approximate answers. Workload scheduling is one such case. If a system receives more requests than it can serve, the rule chooses the next request, and experts rewrite the rule when the workload or goals change. Since a priority rule is a concise expression, and a simulator can score it precisely on recorded traces, those scores can serve as verifiable rewards to teach a language model to write such rules. But no rule will work well across all traffic patterns and service targets, so our goal is a library of complementary heuristics. We introduce RuleForge, a framework for building this library. On each round, we ask a writer model to write rules given scheduling goals the current library misses, test the candidates in a simulator, and retain those that most improve the library. We train the writer with a Shapley-value reward we call library credit, which rates each candidate by what it contributes over the current library across all training goals (giving duplicates zero credit and dividing joint gains among samples). A separate selector model learns which rule to use in each window of a workload, and we repeat the process several times to build a small library. For the same simulator budget or GPU time, RuleForge beats thirteen LLM-driven baselines on overloaded LLM inference scheduling and all eleven LLM-driven baselines tested on four classical NP-hard problems (job-shop and flow-shop scheduling, bin packing, and the traveling salesman problem). We attribute most of RuleForge's gain over CALM's reward to library credit. Using two public GPU cluster traces, RuleForge rules beat replays of documented policies of eight production schedulers in meeting more goals, while deciding within microseconds.

---


### 157. [Second Opinion or Confidence Score? A Budget-Matched Test of Multi-Vendor LLM Panels for Auditing Medical Benchmark Labels](https://arxiv.org/abs/2612.20284)

**<font color=#1a73e8>作者：</font>** Tae-Eun Song, Moon-Soo Lee  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Objective: Panels of large language models (LLMs) from different vendors are used to choose benchmark labels for expert re-checking. We asked whether a second vendor finds more doubtful labels than simpler single-model lists when the number of items a person reviews is fixed. Methods: Pre-registered tests on 1,273 MedQA exam questions whose keys US physicians re-rated (193 disputed by at least two, counting missing-information reports) compared panels of Claude Opus 5.5 and a GPT-family model with repeat Opus runs, panels with Claude Sonnet 5.5 and an Opus list ranked by stated confidence. A larger non-medical test used 25,000 IMDB reviews with 725 crowd-confirmed label errors. Results: In the first MedQA test, among 62 reviewed questions, the panel found 23 disputed questions and two Claude runs 18 (exploratory 95% CI -1 to 12). Among disputed questions the first Claude run missed, GPT added 8 and the second run 1 (difference 7, CI 2 to 13; 5, CI 0 to 11, excluding "none" answers). With ten runs, Opus-GPT panels averaged 22.5 disputed questions, two Opus runs 19.7 and Opus-Sonnet panels 23.3. Neither pre-registered difference excluded zero, one GPT run alone found 21.4 (post hoc), and none of the ten runs flagged 159 of the 193. Confidence-ranked Opus lists averaged 25.9 (8.3 more than random fill, 97.5% CI 2.5 to 15.7). On IMDB they found 449.6 errors among 2,500, random fill 268.4 and the panel 289.8. Conclusion: A second vendor added slightly more disputed keys than a repeat run, with uncertain differences, did not clearly differ from a second model of the same vendor, and found fewer than a confidence-ranked list (clearly only among IMDB's crowd-rated candidates); no run flagged most disputed keys. Compare panels with single-model lists at equal budget before adoption; model disagreement cannot replace expert review.

---


### 158. [Why Do Language Models Walk Away from Profitable Coordination?](https://arxiv.org/abs/2612.20286)

**<font color=#1a73e8>作者：</font>** Jingmin An, Qian Wang, Fang Fang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> In human conventions and classic stag-hunt dilemmas, groups often forfeit mutually profitable cooperation whenever outcome probabilities stay unspoken and a modest sure fallback sits within reach. Instruction-tuned language models fall into the same trap. Across five open-weight model families, placing a small fixed payout beside five concept choices with undisclosed odds triggers collective withdrawal: four families abstain on 75.83%--99.17% of trials and forfeit fourfold coordination gains. Strategic distrust misses the cause. Word-aligned minimal pairs show zero partner reluctance under stated odds; unspoken probabilities drive solitary or partner-compounded retreat even when elicited match beliefs favor entry. In discourse, a single concessive connective overturns identical payoff arithmetic into abstention, and remaining entrants default to first-mention order. Attention layers write this pre-verbal hesitation into an orthogonalized late-layer caution direction whose calibrated editing shifts exit bidirectionally, unlocks cross-order focal consensus on Muse-Glimmer-30B, and lifts collective welfare when paired agents enter together. Across six languages, caution representations align on native propositional content and act causally at the turn-final prompt token. Epistemic caution built for safe solitary deferral thus homogenizes across multi-agent populations into a self-locking stag-hunt trap. Silent abstention freezes shared common ground.

---


### 159. [How Much of the Validation Gain of an LLM Machine-Learning Loop Is Real? Evidence from Known Data-Generating Processes](https://arxiv.org/abs/2612.20287)

**<font color=#1a73e8>作者：</font>** Raimondas Lencevicius  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In an LLM research loop, a language model repeatedly edits a training script, and the loop keeps each edit that improves a validation score. Because every decision reuses the same validation set, part of the reported gain may be overfitting rather than real improvement. This matters because users act on that gain. Audits that rescore it on another finite test set carry noise of their own, which limits how precisely they can say how much of the gain is real. We build tabular tasks from hidden, fully known data-generating processes. In these tasks, the exact probability of each label is known for every input, so the true quality of every model a loop submits is computed from these probabilities, out of the loop's sight. In 360 loops of one proposer on 12 tasks, most of the validation gain was real. Even with only 200 validation rows, 88% of it was true gain. Yet most kept edits did not truly improve the model beyond a small threshold fixed in advance. Overfitting grew in a small set of longer loops. With thousands of validation rows, none of the stricter acceptance rules we scored offline clearly beat a simple rule that keeps an edit only if its validation gain exceeds one standard error. With 200 rows, several rules kept a smaller share of edits that did not truly improve. Other loops never saw the validation score and kept edits by cross-validation on their training rows instead. With 200 validation rows, they still reached on average at least 70% of the true gain of loops that saw every score. We contribute the instrument and these measurements. To our knowledge, they include the first comparison of the acceptance rules used in LLM machine-learning research loops against true risk computed from the exact probability of each label, for the predictive models those loops train, at equal acceptance rates.

---


### 160. [How Language Models Use Tools: A Counterfactual Study](https://arxiv.org/abs/2612.20295)

**<font color=#1a73e8>作者：</font>** Rishabh Patil  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When a language model calls a symbolic tool and answers correctly, the final answer does not show how the tool was used. Calling might help on its own, the model might ignore the output, or it might copy or check it. We separate these accounts by saving each first call and replaying real, empty, wrong, and model-simulated outputs across six configurations of four open models on multiplication and retrieval. First, empty calls do not help: no configuration gains materially on facts, five lose on arithmetic, and the one exception reflects a token limit alone. Second, models follow wrong outputs: without thinking they adopt 96% to 100% of subtle wrong products, and Qwen3-8B with thinking adopts 40 of 40 at 12 total digits despite solving 91.7% alone. Third, checking aligns with cost: two thinking models recompute only on small products, models resist known wrong facts, and second arithmetic calls test agreement, not truth.

---


### 161. [NexTron: Next-Generation Training Engine for Frontier Models](https://arxiv.org/abs/2612.20313)

**<font color=#1a73e8>作者：</font>** Zhengqing Yuan, Jiahao Li, Qin Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The cost of advancing frontier intelligence depends as much on software as on hardware. We present NexTron, Physion Labs' GPU-agnostic training engine, which introduces a new paradigm for model training by breaking the traditional dependence of model scale and training efficiency on GPU memory capacity through a RAM-centric architecture: persistent model states reside in host RAM, while GPU high-bandwidth memory (HBM) holds only the working set of computation. This separation enables larger batches, less recomputation, and longer contexts, while the runtime overlaps data movement and state updates with GPU execution. Across 14 open dense and Mixture-of-Experts (MoE) models spanning 4B to 2.8T parameters on 8 to 224 NVIDIA H100 GPUs, NexTron achieves up to 54.9% Model FLOPs Utilization (MFU) in BF16, scales MoE pre-training to 224 GPUs at 97.5% of linear throughput, and enables full-parameter training of the 2.8T-parameter Kimi-K3.1-Pro at a million-token context length. On the same models, NexTron achieves 1.13--6.6$\times$ the per-GPU throughput of NVIDIA's fastest published Megatron Bridge runs, including one using FP8 matrix multiplications, and 3.35--21.4$\times$ that of Megatron Core and DeepSpeed ZeRO-3. On eight AMD Instinct MI325X GPUs, the same engine achieves 45.6% MFU, up to 4.44$\times$ the throughput of ROCm + Megatron, and 1.22--1.67$\times$ its own throughput on eight NVIDIA H200 GPUs. In online reinforcement learning, NexTron achieves 1.3--3.3$\times$ the GRPO iteration throughput of veRL and Miles on Qwen3.8-27B using the same 16 GPUs, with GRPO and vLLM rollouts demonstrated across eight models on up to 96 GPUs. Within the same hardware budget, NexTron enables the training of far larger models while extracting substantially more computational performance from existing GPUs.

---


### 162. [ReCoIL: Recognition-Control Inertia in Looped Language Models](https://arxiv.org/abs/2612.20316)

**<font color=#1a73e8>作者：</font>** Wang Rui  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Does a model act on what it recognises? In looped language models it often does not: the trace states that a premise is missing, then keeps computing toward an answer. We call this recognition-control inertia: as the trace repeats a direction it acquires a behavioural inertia, so every position on the prefix carries higher probability for continuing the commitment than for abstaining. Recognition stays local and surfaces early, while control is distributed across the accumulated prefix, so token-level divergence computed there degenerates into local agreement or a correction that decays along the chain. Looped models are the natural setting: a single set of weights generates the long traces inertia needs, and depth varies compute without touching parameters.
The same structure also makes the inertia actionable. Pre-Commitment Distillation (PCD) moves supervision ahead of the inertia: it cuts the student's own prefix at the first repeated n-gram, splices on the teacher's refusal tail, and trains with response-only cross-entropy and EOS-weighted termination. Probing Ouro-2.6B-Thinking confirms the mechanism. At the commitment point the teacher itself continues the answer while abstention stays negligible, and no local structural intervention recovers an abstention signal. Applied before that point, supervision takes effect: the adapter abstains cleanly on long-trace items, stops instead of looping, and carries over to held-out benchmarks where the base rambles. The effect is depth-modulated, which makes the depth knob a control on when to intervene, and a cut-position ablation shows that the cut position buys calibration as well: removing the student prefix raises abstention but degrades answerable-item behaviour, whereas cutting inside the student's own trace keeps both.

---


### 163. [Scaling up humour understanding? Frontier LLMs increasingly reproduce professional comedians' structural sensitivity to joke variants](https://arxiv.org/abs/2612.20317)

**<font color=#1a73e8>作者：</font>** Ori Amir, Christian F. Hempelmann, Willibald Ruch  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> There is ongoing debate in the literature about the extent to which large language models (LLMs) understand verbal humour. Much prior work has relied on prompting LLMs to explain jokes or generate humorous content, yielding mixed evidence of comprehension versus surface-level pattern matching. We introduce a novel methodology that sidesteps explicit explanation: we assess whether LLMs' implicit similarity judgements between anchor jokes and systematic variants align with human judgements, using the General Theory of Verbal Humour (GTVH) framework (Attardo & Raskin, 1991). Models rated anchor-variant pairs (1-4 scale) across six Knowledge Resources (Language, Narrative Strategy, Target, Situation, Logical Mechanism, Script Opposition) in three joke families. We compared 13 frontier LLMs (from OpenAI, Anthropic, xAI, Google, Qwen) against two published human benchmarks: professional comedians (Cain et al., 2024) and non-expert controls (Ruch et al., 1993). State-of-the-art models achieved high alignment with comedians (Spearman $\rho$ = 0.94-0.97), substantially outperforming earlier generations ($\rho \approx$ 0.76). Generational analysis revealed strong improvement in comedian alignment ($\beta$ = 0.09, p < 0.001), with early models recapitulating the shallower similarity judgement pattern of controls. Given the particular snapshot of models available in early 2026, the generational effect is only present when alignment is measured against comedians rather than controls. These findings suggest that the newer models' design, training, or scale increasingly captures the model of hierarchical structure of verbal humour as understood by expert humans.

---


### 164. [Generation in the Limit as a Criterion of Scientific Success](https://arxiv.org/abs/2612.20321)

**<font color=#1a73e8>作者：</font>** Brett Mullins  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generative models are judged to be learning, rather than reproducing their training data, when their outputs are valid and novel; Kleinberg and Mullainathan's generation in the limit idealizes this standard for the task of learning a formal language. We ask what it amounts to as a criterion of success for generative AI in science. In the topological framework of formal learning theory, generation is dual to the well-studied criterion of identification in the limit: identification seeks conjectures at least as strong as the true answer, generation seeks verifiable predictions at least as weak. Novelty in generation admits two readings: a prediction may be merely unobserved, or not entailed by the evidence. Only the second, logical novelty, commits a generator to predictions the evidence does not guarantee, and unlike the first it is insensitive to how evidence is labeled. Logical generation and identification are independent in general; however, on binary (yes/no) questions the former implies the latter.

---


### 165. [Why Use Rollouts Only Once? Encore: Efficient On-Policy Distillation with Anchored Rollout Reuse](https://arxiv.org/abs/2612.20324)

**<font color=#1a73e8>作者：</font>** Yu Fei, Simin Fan, Genglin Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> On-policy distillation (OPD) is an effective way to transfer the capabilities of a large language model to a smaller one: the student model is trained on its own rollouts, with the teacher scoring every token. Existing OPD methods sample a fresh batch of rollouts for every update and use it only once. As a result, sampling and teacher scoring take most of the training time. Does a rollout have to be discarded \emph{only} after one update? We propose Encore, a drop-in speed-up for OPD that reuses each batch for several passes. Since each reused pass moves the student further from the rollouts it trains on, Encore clips the importance ratio between the current student and the one that sampled the batch, as in PPO, to keep the two close. Across OPD and several of its variants on two 1.7B students, Encore with 2 to 8 passes trains up to 4.4x faster and matches the accuracy of single-pass training on three math benchmarks. Simply repeating the standard update on the same batch overshoots instead: the response length swings and accuracy degrades. We then investigate why OPD tolerates reuse so well, and find that its gradients agree across batches (cosine 0.98 at the start of training, and well above RL throughout), so another pass over a batch does much of the work of a fresh one. In RL with a verifiable reward, this agreement is missing, and Encore loses half or more of the gain of single-pass training. Our findings motivate a closer study of the learning dynamics of OPD and RL, and more effective use of model rollouts.

---


### 166. [Transformers Learn to Optimize In-Context Harnesses](https://arxiv.org/abs/2612.20328)

**<font color=#1a73e8>作者：</font>** Wei Huang, Mingyuan Bai, Atsushi Nitanda 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Automated harness optimization improves frozen language models by revising the program around the model from execution feedback. Can a Transformer learn such a revision rule? We study in-context harnesses (ICHs): the harness is the set of demonstrations placed before each query of a frozen in-context learner, the executor. A Transformer proposer writes each new context from the previous contexts and their execution traces, and the context it proposes is executed next, so its trace feeds the following round. For a pretrained linear-attention executor for linear regression, we prove two results. First, a one-layer linear-attention proposer can be trained in this closed loop one round at a time: gradient flow on its query and key weights converges globally and exponentially in every round, using only recorded traces, and the trained loop attains the accelerated Chebyshev rate in the number of evaluations without being told the spectrum. Second, trained layers added to every round read how earlier revisions changed the executor's predictions and adapt each harness to its task without further evaluations. Under a spectral condition on these observed effects, enough depth brings the expected loss close to that of the best harness in the evaluated span of each task, and the loop keeps the accelerated rate. As a consequence, harness optimization corrects the bias of the frozen executor under covariate shift, which more demonstrations do not remove, at a cost in evaluations only. Controlled experiments support these results.

---


### 167. [CogFaith: Counterfactual Auditing of LLM Rationales for Cognitive Screening from Language](https://arxiv.org/abs/2612.20329)

**<font color=#1a73e8>作者：</font>** Xuan Zhang, Guiling Wang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly explored for language-based cognitive screening from picture-description speech, such as the classic Cookie Theft task, and can provide natural-language rationales alongside their predictions. In clinical and caregiving settings, these rationales are not incidental: they may shape how clinicians interpret a cognitive change or plan follow-up care, so whether a model's stated reasons actually reflect its underlying judgment is a practical safety concern, not just an interpretability curiosity. We introduce CogFaith, a counterfactual framework for auditing the behavioral faithfulness of LLM-generated rationales. For each transcript, the target LLM produces a prediction and free-form reasons with cited evidence; the reasons are mapped to cognitive-linguistic categories, the cited evidence is locally removed, and the same model re-evaluates the edited transcript. We evaluate four LLMs on 100 PROCESS-2 transcripts (50 healthy controls, 50 dementia). Of 124 valid counterfactual interventions, 29.8\% changed the original prediction, compared with 0/32 cosmetic placebo edits and 11/124 (8.9\%) length-matched deletion placebo edits. Non-flipped targeted edits also produced small confidence shifts away from impairment across all four models. In 16.4\% of testable rationales, the cited evidence did not even contain the claimed phenomenon. These results indicate partial behavioral faithfulness: self-cited evidence influences model behavior, but plausible rationales do not always determine the final judgment.

---


### 168. [From Language to Weights: Models Can Inspect And Control Their Own Learning](https://arxiv.org/abs/2612.20352)

**<font color=#1a73e8>作者：</font>** Linas Nasvytis, Barak Widawsky, Usha Bhalla 等 17 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language models can learn from their own experience using reward signals, but reward alone does not reveal what strategies a model has learned: it may acquire exploits alongside useful skills. We study how models can improve task performance while inspecting and controlling which strategies they consolidate into their own weights. We first show that models can learn strategies as modular, individually tested natural-language insights and consolidate them through insight distillation: fine-tuning on solutions generated using those insights. Insight distillation preserves in-context performance gains almost exactly, outperforming rejection-sampled fine-tuning (R-SFT) on all 12 task-model pairs and tuned GRPO on 10 of 12 at matched rollout budgets. We then show that models can inspect and control their learning: they can identify and remove insights before distillation, reducing performance gains on a specified skill while preserving gains on others. They can also identify and remove harmful insights, reducing the transfer of hacking behaviors into their weights. Leveraging this ability, we introduce CORE Alignment, in which models learn their own alignment principles in natural language alongside task-solving insights. Models judge their attempts as honest or hacking, then contrast them to write principles that discourage hacking. Both insights and principles guide the solutions used for distillation. This substantially reduces reward hacking relative to insight distillation alone and improves honest task performance over the base model in all 12 task-model pairs. In contrast, GRPO trained on the same reward learns to hack in most pairs and achieves a lower honest success rate than CORE Alignment in 11 of 12 settings. These findings show how learning in natural language can give models transparent control over their learning, connecting capabilities and alignment in one learning process.

---


### 169. [MSP: From Weight-Space Programming to Model-Space Programming for Zero-Gradient Repair of Foundation Models](https://arxiv.org/abs/2612.20369)

**<font color=#1a73e8>作者：</font>** Dengzhe Hou, Kazunori D Yamada  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Foundation models often fail on domain invariants such as molecular chirality, and fine-tuning on scarce data risks forgetting. We introduce Model-Space Programming (MSP), a zero-gradient repair paradigm that extends Weight-Space Programming so that a single patch can jointly modify a model's weights and architecture, or abstain when evidence is insufficient. On MSP-Bench v1, a 23-task benchmark, fixed-architecture baselines solved none of the 11 architecture and joint tasks, while coding agents passed up to 28 of 33 runs. In case studies, agents' architecture edits lifted Uni-Mol chirality AUROC from chance to above 0.87 and recovered overlapping cells in Cellpose-SAM, where fixed-architecture baselines failed. These results show that a model's input representation and output space bound what weight editing can repair. MSP makes the architecture an editable target for zero-gradient repair, and MSP-Bench offers a common protocol to test when joint edits are needed and whether they preserve normal behavior.

---


### 170. [RhetoriFact: Dissociating Truth Discrimination from Equivalence Recognition in Evidence-Grounded LLM Judges](https://arxiv.org/abs/2612.20370)

**<font color=#1a73e8>作者：</font>** Juan Xu, Yicheng Liu, Kaitao Song  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM judges are widely used for fact-checking and preference ranking, yet it remains unclear whether rhetorical style still sways them once explicit evidence is provided. We address this by separating pairwise evaluation into two behavioral regimes: truth discrimination (separating supported from contradicted claims) and equivalence recognition (declaring a tie between equally supported claims). Using RhetoriFact---2,445 validated WiCE claim quadruples in a $2\times2$ factorial design (Truth/Falsehood $\times$ Neutral/Rhetorical framing)---we evaluate eight frontier LLMs across 280,000+ bidirectional comparisons, ungrounded controls, and multi-sentence syntheses. We uncover a sharp asymmetry: oracle evidence causally secures truth discrimination, collapsing rhetorical falsehood wins from $8.7\%\text{--}28.6\%$ (ungrounded) to $\le 0.4\%$, yet equivalence recognition fails on $22.2\%\text{--}94.7\%$ of identical pairs ($11.4\%\text{--}77.8\%$ excluding position flips), with rhetorical truths winning $54.6\%\text{--}85.3\%$ of decisive verdicts. First-token logprobs, claim-scoped prompts, and Chain-of-Thought ablations show that parity failures stem from systematic probability shifts with no universal prompt-level fix. Thus, evidence grounding protects fact-checking against false rhetoric, but does not prevent stylistic gaming among accurate responses.

---


### 171. [Right Name, Wrong Address: VLMs Look Up Knowledge by What They See, Not What They Say](https://arxiv.org/abs/2612.20371)

**<font color=#1a73e8>作者：</font>** Zhiyun Shi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Fine-tuned to give an image a new name, vision-language models (VLMs) say it every time, yet Qwen3-VL-4B answers only 16.7% of follow-up questions about the entity, and 72.7% once that name is placed at the start of its answer. Standard metrics score the name, not the knowledge. VLMs look up knowledge by what they see, not what they say: retrieval runs through the address, a mid-layer representation of the perceived entity, while the name is read out downstream. In unedited models, transplanting another entity's mid-layer image states transfers its facts, while silencing the name does not remove them. Existing editors rewrite the name, leaving the image at its old address, and standard locality on unrelated inputs misses name spillover onto look-alikes. ReAddress moves the address without name supervision, then reads the name out of it, reaching 55.9% on Qwen3-VL-4B follow-up questions and beating every weight-editing baseline there and on Gemma-3-4B.

---


### 172. [QwenPaw-Data 2.0: An Agentic Data System for Reliable and Adaptive Enterprise Analytics](https://arxiv.org/abs/2612.20375)

**<font color=#1a73e8>作者：</font>** Bolin Ding, Ling Ding, Zhihao Ding 等 24 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Enterprise analytics requires systems to track changing business definitions, resolve intent through interaction, and improve analytical methods across tasks. We present QwenPaw-Data 2.0, a manageable and evolvable agentic data system that coordinates enterprise knowledge, reusable methods, execution evidence, and reviewed task experience. Its design follows three principles: data-native operation, intent resolution, and human-harness co-evolution. An ontology-based databridge links business concepts and computational definitions to physical data and user context. Skill-hub organizes reusable methods, host executes plans and retains traceable artifacts, and self-judge checks results against agreed requirements and supporting evidence. A proposed recursive self-improvement framework uses shared evaluation, scoped review, and versioned release to govern changes across tasks. On UCB DataAgentBench, QwenPaw-Data achieves general-track pass@1 of 90.33% with a closed-weight model and 82.01% with an open-weight model, leading both reported comparisons. On BIRD-INTERACT, it ranks first overall on all three Lite metrics and second overall on Full. On DAComp-DA, the base system exceeds the strongest reported baseline by 11.54 percentage points. Reusing experience raises its score from 62.38% to 63.16%. On MIT KramaBench, which covers 104 data-lake-to-insight challenges across 1,700 files from 24 sources, experience reuse improves the score from 68.32 to 76.82 with the same Qwen3.7-Max model. This exceeds the human-expert reference of 76.75 and leads the strongest competing system by 3.12 points. These results show that reviewed task experience can improve performance across complete analytical pipelines.

---


### 173. [SuiChat-CN: A Chinese Dataset for Suicide Risk Assessment in Public Telegram Group Chats](https://arxiv.org/abs/2612.20388)

**<font color=#1a73e8>作者：</font>** Qing Xia, Jiaqi Zhu, Mingxuan Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Mental health issues, particularly suicide, remain a major global public health challenge, causing about 720,000 deaths annually and making effective risk detection urgently needed. While prior work has focused on social media posts, suicide-related discussions are increasingly moving to Telegram group chats, where fragmented and multi-party conversations render monitoring difficult. Chinese, one of the world's most widely used languages, also lacks a dedicated group-chat resource for this task. To fill this gap, we develop SuiChat-CN, a Chinese dataset for suicide risk assessment with 7,032 chat segments across five risk levels. We collect public Chinese suicide-related group chats, extract and validate signal words, construct segments through bidirectional context expansion, and annotate each segment through a human-LLM collaborative process. Based on SuiChat-CN, we analyze the characteristics of signal words and evaluate both PLMs and LLMs. Experimental results show that fine-tuned LLMs achieve the best overall performance, while PLMs remain useful under resource-constrained conditions, suggesting that different model families have complementary values. Ablation studies confirm that both signal words and conversational context, as highlighted by SuiChat-CN, are important for risk detection. SuiChat-CN provides a benchmark for supporting early warning in group-chat settings.

---


### 174. [SHORE: Parallel Decoding of Masked Diffusion LLMs under Spatial Uncertainty](https://arxiv.org/abs/2612.20394)

**<font color=#1a73e8>作者：</font>** Junzhao Huang, Tai Yu, Yiming Zhou 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Masked diffusion large language models (dLLMs) generate tokens in parallel by iteratively unmasking a response canvas within a fixed forward-pass budget. Abandoning left-to-right order introduces spatial uncertainty over where a response ends and which masked slots can be committed together. Ranking slots independently can cause premature truncation and same-pass repetition, whereas fixed blocks restrict lookahead and static positional schedules remain sensitive to canvas length. We propose SHORE, a training-free decoder that addresses both global boundary and local positional uncertainty without extra forward passes. Globally, change-point horizon pacing separates active content from tail padding, scales per-pass quotas by entropy, and reopens premature stops within budget. Locally, readout-aligned footprint repulsion spaces out uncertain near-duplicates without delaying confident adjacent tokens. At 64 passes, SHORE improves mean accuracy over the strongest baseline across four math and code benchmarks by 14.77 percentage points on LLaDA-8B and 17.54 on Dream-7B. It remains robust across the tested canvas lengths, transfers directly to Chinese math, and adapts to base models through a structural stopping rule. On a matched timing panel, 32-pass SHORE with horizon-guided dual KV caching achieves lower latency and higher pooled accuracy than 64-pass cached semi-autoregressive decoding. Our code is available at this https URL.

---


### 175. [When Fewer Experts Generate More Tokens: Routing Gain and Stopping in Reasoning MoEs](https://arxiv.org/abs/2612.20396)

**<font color=#1a73e8>作者：</font>** Yongqin Zeng, Sicheng Pan, Jiale Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reducing the number of active experts in a reasoning mixture-of-experts model can make decoding faster but answering slower. On Qwen3-30B-A3B, switching from eight experts to four increases fixed-length throughput by 6% at batch size 32 with 512-token prompts. Yet the model generates 15% more tokens per MATH-500 problem and takes longer to finish the batch. Across 3,168 sampled GPQA responses, the fraction that have ended their thinking segment by token 8,192 falls from 56.4% to 41.0%. At two experts, renormalizing the surviving weights also suppresses the closing delimiter at positions where the full model emitted it. Restoring either the magnitude or the direction of the expert output partially reverses this effect. When continuing unfinished GPQA traces, restoring direction alone yields a completion rate close to that of full routing but 26.3 percentage points lower accuracy. Keeping the original weights at four experts yields speedups of 1.26 to 1.32 on MATH-500, GPQA and multilingual reading comprehension, though the data do not establish that accuracy is preserved. In two MATH-500 replay experiments, shorter outputs account for 55-66% of the log speedup. Evaluating expert reduction therefore requires measuring both the workload a model generates and the correct answers it delivers.

---


### 176. [How Much Can Stealthy Insiders Degrade a Team of LLM Agents?](https://arxiv.org/abs/2612.20397)

**<font color=#1a73e8>作者：</font>** Harishankar Manoharan, Fabio Pasqualetti  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Teams of LLM agents solve tasks cooperatively, which allows compromised or misaligned agents to degrade the outcome of a team through the messages that they send. We study how much such agents, called insiders, can degrade the outcome while remaining stealthy for a monitor. We measure stealth by the divergence between the runs of the team with and without insiders. We prove that, for a small divergence, the largest degradation is approximately the square root of twice the product of the divergence and the influence of the insiders, which measures how much the outcome varies with the messages that honest agents send in the positions of the insiders. The influence depends only on the honest team, and it can be estimated from honest runs. We also characterize the optimal policy of the insiders and the gain of collusion, and we derive a monitor that requires no knowledge of the policy of the insiders. Experiments with a team of agents that run open-weight LLMs to triage security alerts support our results.

---


### 177. [CircuitPERTURB: certifying circuit claims in LLMs beyond their prompt set](https://arxiv.org/abs/2612.20402)

**<font color=#1a73e8>作者：</font>** Lang Liu, Minghui Lu, Xin Heng  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Mechanistic interpretability explains LLM behavior through circuit claims, such as ``attention head 9.9 matters more than head 10.0''. Existing techniques give each component one importance score, measured on one prompt set. Yet on an LLM's real traffic, a different component can matter more. CircuitPERTURB checks a claim on every traffic mix the request logs allow. It certifies the claim, or abstains and names what to log next. With perturbation theory from quantum physics, it predicts how the pairing of clean and corrupted prompts changes a component's importance. At 7 billion parameters, its median error is 0.2--3%. We run 19 studies on dense and mixture-of-experts LLMs and vision transformers, with random, adversarial and real ChatGPT task mixes. On random and single-task mixes, activation and attribution patching name the wrong component in 16--75% of cases. Overall, CircuitPERTURB answers 87% of checkable cases, and only 0.3% are wrong.

---


### 178. [Harnessing VLM for Enhanced Face Clustering on Connection Discovery](https://arxiv.org/abs/2612.20409)

**<font color=#1a73e8>作者：</font>** Ming Cheung  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Face clustering remains a fundamental yet challenging task in computer vision, often suffering from errors such as false merges due to variations in pose, lighting, occlusion, and expression. Without properly clustered faces, applications, such as connection discovery from social event images, are not possible. This paper explores the novel application of Vision Large Language Models (VLMs), such as models from the series of Gemma and Qwen, to enhance face clustering performance through detecting ill-formed face clusters. A dataset is built from real usecases of face clusters from event images, including ill-formed clusters after clustering and pro-processes are applied, to simulate real applications. Based on the datasets, a detailed analysis is conducted to uncover the reasoning capabilities, in terms of the accuracy and runtime in detecting ill-formed faces clusters from properly formed ones. Qwen3VL:30b demonstrates the best performance in most tasks with a reasonable runtime, comparing to Qwen3VL smaller models and Gemma 4 models. In Qwen3VL series, a larger models would have a shorter run time than small models, due to the length in the reasoning. The reasoning is also analyzed, showing that different models focus on different parts, such as faces, eyes and lips, based on the tasks. This work paves the way for more reliable face clustering systems in practical applications.

---


### 179. [Cell Cache (C$^2$): Unlocking Updates in Compressed Memory](https://arxiv.org/abs/2612.20420)

**<font color=#1a73e8>作者：</font>** Shouyi Liu, Yihong Dong, Xiaokang Yang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Long-context and streaming models increasingly rely on001 compressed memory to avoid an ever-growing key-value002 cache, folding each incoming token into one of a fixed set of003 slots. However, the merge that keeps such memory compact004 also makes the stored content hard to update. In this paper,005 we identify two reasons why merge-based memories resist006 updates: the order of writes is lost, and each new write is007 diluted by the tokens previously accumulated in the same008 slot. Formally, commutative summation makes a slot invari-009 ant to the order of writes, and scale-invariant normalization010 limits each write to an O(1/M) change in a slot holding M011 tokens. Motivated by these findings, we propose Cell Cache012 (C2), a training-free memory that organizes each slot into013 a few addressable cells, each holding a key, a value, and a014 last-write time. A write whose key matches a cell overwrites015 that cell with a gain independent of M, and the remain-016 ing cells are left unchanged. We evaluate C2 on text with017 a frozen KVM-350M and on streaming video with a frozen018 Qwen2.5-VL-7B. On text, C2 raises the accuracy after four019 consecutive corrections from 7.0% to 95.3%, whereas dou-020 bling the number of slots yields 2.3%. C2 also preserves021 retention and language modeling quality while using one-022 twentieth of the storage of a per-slot delta-rule memory. On023 streaming video, C2 raises the update accuracy on held-out024 synthetic streams from 21.9% to 97.4% and improves the025 accuracy on RTV-Bench by 5.5 points over a merge-based026 memory. These results indicate that compressed memory027 can be made updatable by changing the write rule rather028 than the memory capacity.

---


### 180. [MIGPruner: Exploring Adaptive Visual Token Allocation via Marginal Information Gain for Efficient MLLMs](https://arxiv.org/abs/2612.20431)

**<font color=#1a73e8>作者：</font>** Liupeng Li, Zhongbo Cao, Zhenyu Lu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) encode images into hundreds or thousands of visual tokens, incurring substantial computational and memory overhead. Pruning visual tokens before the LLM reduces cost across the entire language backbone, yet static budgets struggle with varying visual complexity, and aggressive early pruning risks discarding task-relevant evidence. Conversely, pruning in shallow LLM layers can leverage textual context, but remains unreliable when cross-modal semantics are still insufficient and attention scores suffer from positional bias. To address these limitations, we propose MIGPruner, a training-free progressive visual token pruning framework guided by marginal information gain. Before the LLM, Visual Marginal Information Gain (VMIG) partitions tokens into salient and non-salient pools and scores candidates by jointly accounting for saliency and marginal information gain relative to the selected set, using residual-gain stopping to adaptively determine both the sample-level token budget and pool allocation. Inside the LLM, Semantic Emergence Gain (SEG) combines cross-layer attention increases with absolute attention relevance at a semantic-emergence layer, enabling task-aware pruning with attenuated positional effects. The resulting scores are further reused at a deeper layer for additional contraction without extra importance estimation. Experiments on three representative MLLMs and six benchmarks demonstrate consistent advantages across compression settings. MIGPruner retains 96.1% of the unpruned average performance with only 32 visual tokens on LLaVA-1.5-7B, while retaining 160 tokens on LLaVA-NeXT-7B reduces latency and TFLOPs by 38.4% and 83.4%, respectively.

---


### 181. [What to Measure When Allocating Precision in MoE Models](https://arxiv.org/abs/2612.20436)

**<font color=#1a73e8>作者：</font>** Tianyun Yang, Congliang Chen, Tian Ding 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mixed-precision quantization reduces memory in mixture-of-experts (MoE) models, but directly evaluating every precision assignment is intractable. Existing methods therefore sum single-module output distortions to score an allocation. While this additive scoring accurately ranks allocations in dense models, it can fail in MoE models---even when each expert's distortion is measured exactly under standard routing. Surprisingly, freezing the original routing during single-expert measurement predicts joint distortion far better. To understand why and determine what signal should guide allocation, we introduce an analytical framework for MoE quantization distortion. Specifically, we decompose joint distortion exactly into fixed-route distortion along the original routing path and a signed routing residual from changes in expert selection. This decomposition reveals two findings. First, routing residuals of individual experts exhibit strong negative interactions and largely cancel among experts, so including them in an additive score can degrade allocation rankings. Second, at low precision, the fixed-route component dominates joint distortion and closely preserves its ranking across allocations, making it a reliable scoring target. Building on these findings, we design a two-stage allocator: it first initializes allocations by minimizing summed single-expert fixed-route sensitivities (efficiently approximated via Fisher information), and then jointly refines them to correct remaining interactions and approximation errors. Across Qwen3-30B-A3B, Qwen3.5-35B-A3B, and GPT-OSS-20B, our method quantizes experts to 2 bits on average with a mean accuracy drop under 3 percentage points. On Qwen3-30B-A3B, H100 serving reaches 2.47x FP16 (1.56x FP8) throughput and cuts FP16 memory by 79.7%.

---


### 182. [InfraMaint: Can Coding Agents Maintain Low-Resource AI Infrastructure?](https://arxiv.org/abs/2612.20437)

**<font color=#1a73e8>作者：</font>** Jiawei Liu, Can Chen, Zhuo Li 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Coding agents have progressed rapidly on GPU-based AI infrastructure, yet their effectiveness on low-resource accelerators such as NPUs remains unclear. Existing benchmarks mostly evaluate isolated kernels or mature GPU repositories, leaving real-world maintenance on these platforms largely unevaluated. Therefore, we introduce InfraMaint, a repository-level benchmark in the Ascend NPU ecosystem comprising 157 verified tasks across nine repositories and four stack layers. Across eight configurations, agents resolve only 29.0\% of instances on average, with the strongest reaching 34.4\%. Diagnostic analysis reveals sharp cross-layer localization deficits, where supplying oracle edit locations raises resolution by 8.8 percentage points yet still leaves 62.2\% of runs unresolved. Further failure analysis traces these persistent errors to on-device NPU semantics, dispersed multi-file edits, platform build and runtime constraints, and search-heavy exploration. Our evaluation framework and agent runner are publicly available at this https URL.

---


### 183. [Scaling Fleet-Wide Network Configuration Review with a Deployed Multi-Agent LLM Rule-Authoring System](https://arxiv.org/abs/2612.20439)

**<font color=#1a73e8>作者：</font>** Yao Zhang, Hugo Tinoco, Said van de Klundert 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Every configuration change that reaches a network device in Amazon's fulfillment centers and logistics facilities is released only after review. Network development engineers either review the diff manually, or encode a known-safe pattern once as a rule in CRAFT, a production engine that then auto-reviews every future matching diff. Authoring one rule code review took at least 30 to 60 minutes of expert effort, often more, and coverage plateaued at that price. Our deployed system authors one in about ten minutes from a single click and never merges: two human bar raisers, engineers outside the authoring path, approve its output. Over the 22 weeks since deployment, rule code reviews per week more than tripled. At least 51% of those rule code reviews and at least 74% of the increase carry the system's signature, both floors because the signature under-detects, and at least 71% of the engineers who authored any rule used the system. Auto-review coverage nearly doubled over the same window and exceeded the internal business target. What remains is the human review of each authored rule, and gating it on a reviewing agent's prediction of human change requests does not clear the bar we fixed before any review ran. A gate had to clear at least 17 of the 81 rule code reviews, one in five, and never one of the nine a human demanded a change on: a gate that clears fewer does not repay the risk of ever clearing a defective rule. Each review ran in two independent contexts, with and without a review checklist, and in neither does the best threshold that leaves all nine to a human clear more than 10. The reviewing agent's yes-or-no answer flags nearly every change, a sensitivity of 0.88 on the reviews a human asked a change on against a specificity of 0.20: an unusable gate. We learned this from backtesting on the historical record, and that result retired a roadmap item that had looked obvious.

---


### 184. [The Cost of Pruning Looped Language Models](https://arxiv.org/abs/2612.20448)

**<font color=#1a73e8>作者：</font>** Aakash Kumar Nain, Ayush Thakur, Anmol Sharma  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Looped language models apply a shared block of layers several times, keeping parameter count small but increasing inference cost. Weight sharing allows two pruning options: running fewer loops (loop removal) or skipping layers in only some loops (layer pruning). We compare both without recovery training at equal saved computation (the share of skipped layer runs, each a single pass through one layer). Loop removal costs far less than layer pruning. We study two families trained to loop (Ouro-1.4B/2.6B and Huginn-0125) and Qwen3-4B/8B, both standard and with a loop added without training. We select layers to prune using fixed schedules and three criteria: block influence, perplexity (PPL), and Taylor+. At 25% saved computation, loop removal lowers the mean score over seven benchmarks by 0.1 to 1.4 points, versus 14 to 42 points for layer pruning in almost all cases. The performance loss from layer pruning depends on which loops are pruned and whether the loop settles (each pass changing the state less than the last). In Ouro, whose loop does not settle, this loss accumulates across loops; in Huginn, whose loop settles, it comes mainly from pruning the final loops. The main exception follows this pattern: PPL pruning in Huginn loses almost nothing because it prunes only in early loops; at 50% saved computation, its selections fill whole early loops, effectively reproducing loop removal. Models trained to loop are no more sensitive to layer pruning than standard models: at 25% saved computation, the best criterion loses 17.8 to 19.3 points in both Ouro and standard Qwen3. Finally, we test post-pruning recovery with LoopCD, a contrastive decoding method that lets looped models match full-depth performance with fewer loops. It partly recovers the loss from loop removal in Ouro, but does not reduce the cost of layer pruning in any model.

---


### 185. [MO3: Reward-Triggered Expert Supervision during Reasoning Reinforcement Learning](https://arxiv.org/abs/2612.20453)

**<font color=#1a73e8>作者：</font>** Meiru Ye, Xiti Zhao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with verifiable rewards learns from the responses a policy can currently generate. Expert solutions offer complementary supervision, but deciding when to use them is distinct from deciding whether to use them. We study MO3, a sequential implementation of mixed online and offline optimization that applies a supervised update on the current problem after an on-policy group-relative update when the sampled correct count does not exceed a threshold. The expert step changes model parameters without advancing the reinforcement-learning optimizer state. In an exploratory Qwen2.5-Math-7B study with 16 training problems, two rollout seeds, and a reused 15-problem development panel, broadening the trigger from at most four to at most six correct responses out of eight increases sampled response accuracy from 75.00% to 78.33%. The latter result exceeds pure reinforcement learning by 3.33 percentage points and fixed demonstration warm-up by 1.67 points, using an average of five expert steps versus eight for warm-up. These small, development-selected differences do not establish statistical significance or isolate intervention timing. We formalize the trigger and its limits, report the complete paired pilot, and specify a frozen follow-up with a retrospective control matched on demonstration content, order, and count. The evidence motivates testing supervision in partially successful states, while leaving broader generalization and causal attribution unresolved.

---


### 186. [AttestMoE: Adaptive and Efficient Attestation Framework for Mixture-of-Experts LLMs](https://arxiv.org/abs/2612.20456)

**<font color=#1a73e8>作者：</font>** Ruisi Zhang, Yifei Zhao, Mengxin Zheng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Co-designing mixture-of-experts large language models (MoE-LLMs) with GPU-equipped edge platforms can improve inference efficiency. However, it also raises intellectual property (IP) risks, as unauthorized models may be deployed on these vendor-optimized devices. This paper presents AttestMoE, an attestation framework that protects vendors' IP through periodic watermark verification. AttestMoE's novelty lies in its optimization-based adaptive signature insertion to embed robust watermarks into each expert without degrading model fidelity, together with a system-algorithm co-design for efficient and secure on-device attestation. Results demonstrate that AttestMoE preserves model quality across MoE-LLMs, achieves 100% attestation pass rates on benign models, efficiently verifies model origins with 2.7-20.3 times higher inference throughput than TEE-based secure inference, and detects model replacement attacks.

---


### 187. [Who Selects? Covert Policy Steering through Rollout Selection in Decentralized GRPO](https://arxiv.org/abs/2612.20458)

**<font color=#1a73e8>作者：</font>** Yike Zhang, Zuodong Xiang, Yu Sun 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Decentralized reinforcement-learning post-training lets untrusted workers generate rollouts for a shared language model. Recent protocols bind each rollout to a public seed, allowing validators to check submitted outputs by replaying them. Some protocols still let workers choose which genuine rollouts to submit because training on informative subsets can improve efficiency. We show that workers can use this choice to make target writing patterns more frequent while passing rollout checks. We define feature exposure as a measure of association with GRPO advantages and derive its maximum for fixed reward counts. With one adversarial worker out of four, the attack preserved each group's reward counts, matched the mean rollout length of the honest subset from the same pool to within 3%, and caused no additional rejections. On Qwen2.5-0.5B, one target pattern appeared in 94-100% of held-out answers across five attack runs, compared with 0-2% under honest training. On Gemma-3-1B, two other patterns gained 23-81 percentage points across five runs. The effects replicated on a separate set of questions. We compare designs that remove workers' choice within a group by fixing the group in advance or applying a public rule after workers commit to or upload their pools. At the same budget in generated tokens, training on fixed groups performed similarly to training on groups selected by honest workers, within our measurement precision. Workers can still withhold whole groups. We estimate that withholding produces 3-49% of the exposure shift from within-group selection. With assigned prompts, validators can see which groups are missing.

---


### 188. [Towards Edit-Adapted LLMs: Learning to Use Edited Knowledge for Multi-Hop Reasoning](https://arxiv.org/abs/2612.20468)

**<font color=#1a73e8>作者：</font>** Zilu Dong, Xiangqing Shen, Jianfei Yu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Knowledge editing writes new knowledge into a language model through local parameter modifications, but direct-edit success does not guarantee that the model can use this knowledge in dependent multi-hop questions. We propose Edit-Adaptation Training, which uses a single training run to learn adaptation parameters reusable across subsequent knowledge updates. During training, we temporarily apply different parameter edits and supervise the edited model on multi-hop questions that depend on the current updates. We train on the Wikidata-derived Multihop Trainset and evaluate two base models with six parameter editors on the full MQuAKE-CF-3k-v2 benchmark. Edit-Adaptation Training improves Multi-hop Accuracy in all 12 combinations; for Qwen2.5-1.5B + ROME, it increases accuracy from 9.67% to 53.24% while preserving Direct Edit. The learned ability also transfers to unseen relation combinations and knowledge updates from different sources while largely preserving general capabilities. These results show that a single run of Edit-Adaptation Training enables models to use knowledge written by subsequent parameter edits more reliably in multi-hop reasoning.

---


### 189. [Policy-Gated Verifiable Inference for GraphRAG](https://arxiv.org/abs/2612.20492)

**<font color=#1a73e8>作者：</font>** AmirAli Hosseini Abrishami, Sadegh Dorri Nogoorani  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Deploying retrieval-augmented generation (RAG) in high-risk, audit-critical environments requires verifiable evidence provenance and immutable state. Standard textual citations provide surface-level attribution but fail to cryptographically bind responses to query-time retrieval state or guarantee temporal integrity. We present a GraphRAG architecture that pairs each served response with a digitally signed Verifiable Inference Receipt. Canonically serialized receipts capture retrieval state (queries, chunk digests, traversed subgraphs) and governance outputs: claim-entity bindings and the ternary decision (allow, qualify, abstain) of Candor, a versioned policy engine whose active version is bound into the receipt. Receipts are committed to an append-only Merkle log, enabling third-party auditors with only the public key to verify log inclusion and message integrity. We evaluated the architecture over 4,080 layer-wise ablation runs per model across six regulatory corpora and two hosted LLMs. The evaluations show that receipt generation incurs minimal performance variance of at most 0.007 relative to baseline graph and policy operations, yet adds verifiability to all responses. A three-judge rescoring and a measured comparison with a signed-citation baseline support these findings.

---


### 190. [GLaD: Global Latent Diffusion for Flexible Reasoning](https://arxiv.org/abs/2612.20502)

**<font color=#1a73e8>作者：</font>** Anika Misra, David Jurgens  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Long chain-of-thought reasoning improves LLM performance but requires slow, expensive inference, since tokens are generated one-by-one. Furthermore, autoregressive methods impose sequential generation on reasoning tasks that need not follow a linear order. Recent latent diffusion methods explore reasoning in a continuous space, but reasoning steps are still generated sequentially. We propose GLaD (Global Latent Diffusion), which learns to compress entire reasoning chains of up to 5,000 tokens into a small number of latent blocks (2 to 14), and then generate these latent representations in parallel with a diffusion model. GLaD also incorporates hierarchical configurations, inspired by top-down, coarse-to-fine reasoning. On Llama-3.1-8B, GLaD demonstrates not only estimated inference speedups of up to 165x, but also improved reasoning performance on most configurations compared to an autoregressive chain-of-thought baseline. These results demonstrate the potential of global latent diffusion to improve both reasoning accuracy and efficiency.

---


### 191. [Learning Coordination from Drift in LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2612.20517)

**<font color=#1a73e8>作者：</font>** Sangeun Park, Guhyeon Kang, Minhae Kwon  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM)-based multi-agent systems have shown strong collaborative capabilities through communication, planning, and role specialization. However, improving individual decisions does not necessarily ensure stable team behavior over long-horizon interactions. Under partial observability, locally plausible decisions can become mutually incompatible over time, resulting in conflicting sub-goals, redundant work, and progress-free execution loops. We refer to these recurring failures as coordination drift. We propose DriCo, which uses coordination drift to learn and revise a shared team-level context. DriCo trains a coordinator to prefer contexts that induce compatible and non-redundant sub-goals. During execution, it selectively updates the context and affected agents' sub-goals when drift emerges. The resulting context guides LLM-based planners and Q-guided actors for hierarchical agent-level execution. We further introduce LLM-Overcooked with diverse layouts and recipes for evaluating long-horizon coordination. Experiments show that DriCo improves performance while reducing unresolved conflicts, redundant sub-goals, and execution loops. These results demonstrate the benefit of learning and revising shared coordination context from observable coordination failures.

---


### 192. [Anytime-Valid Off-Policy Evaluation for Large Language Models](https://arxiv.org/abs/2612.20518)

**<font color=#1a73e8>作者：</font>** Hongfu Gao, Dingzi Guo, Yiming Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurate evaluation of whether a candidate model or configuration outperforms the current one is central to deploying large language models (LLMs). Such evaluation typically relies on logged deployment data, which are collected adaptively and are costly to obtain, while practitioners monitor the results continuously. In this paper, we propose Martingale Empirical Likelihood for Off-Policy Evaluation (MEL-OPE), a principled and efficient framework for anytime-valid inference on the candidate's value from such data. MEL-OPE builds doubly robust scores from earlier episodes and combines them with calibration moments through predictable empirical-likelihood $e$-processes to construct confidence sequences. Theoretically, we show that the confidence sequence remains valid under adaptive logging and optional stopping, even when the action-value estimates are not consistent. Its log $e$-process is asymptotically equivalent to the classical profile empirical likelihood ratio after a logarithmic correction. The variance constant in its width equals the semiparametric efficiency bound of the limiting behavior policy when the calibration features capture the action-value error. Experiments demonstrate that MEL-OPE maintains coverage while producing narrower confidence sequences than baselines.

---


### 193. [Marc: Preserving Adaptive Updates with Limited Optimizer State](https://arxiv.org/abs/2612.20521)

**<font color=#1a73e8>作者：</font>** Kai Hu, Syed Sadaqat Ali Shah, Hua Huang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> How much adaptivity can an optimizer preserve under a limited memory budget? We study this question by retaining dense momentum and compressing the squared errors of gradient predictions. For arbitrary linear compression operators, we characterize which innovation energies can be recovered exactly from the compressed state. Under local scale variation, we establish matching minimax lower and upper bounds over continuous encoders and measurable decoders, showing that the leading-order approximation error is governed by the first omitted eigenvalue. These results yield a family of normalized adaptive updates and identify conditions under which its row-and-column instance, Marc, attains the local minimax bound. Marc requires only $mn+m+n$ recurrent scalars for an $m \times n$ parameter matrix. Across 72 matrix-checkpoint pairs, residual compression reduces mean relative full-update error by 15.3% compared with direct scale compression under a fixed innovation gain. In three paired 105M GPT runs, Marc achieves lower validation loss than a locally optimal inverse-square alternative at the base learning rate. On Pythia-1B, Marc reduces peak GPU memory allocation by 22.0%, from 17.10 to 13.34 GiB, while achieving validation perplexity of 16.447 compared with 16.441 for AdamW. Code is available at this https URL

---


### 194. [Look Then Write: How Attention Heads Turn Temporal Evidence into Decisions in Vision-Language Models](https://arxiv.org/abs/2612.20531)

**<font color=#1a73e8>作者：</font>** Qirui Chen, Jie Zhao, Si Chen 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models increasingly power visual agents, video search, and multimodal assistants. These downstream tasks rely on a basic ability to recognize temporal order, yet a model can attend directly to the right event and still make the wrong judgment. Explaining such decisions therefore requires tracing both where a model looks and how that evidence becomes an answer. To separate these stages, we construct counterfactual video pairs that reverse temporal order while keeping the same sampled frames, intervening independently on each attention head's query-key (QK) read and output-value (OV) write pathways. Across three vision-language models with distinct temporal encodings and two temporal benchmarks, this decomposition reveals separate look and write head populations whose causal roles persist on held-out videos. Moreover, these populations act in sequence: when look heads are perturbed, restoring mixed values at strictly later write heads recovers more answer margin than same-layer random controls, while injecting look-induced shifts at those heads into clean runs directly weakens correct answers. Finally, fixed write directions steer held-out decisions across the boundary, yet action and option-swapping controls show that they act in displayed-option coordinates rather than encoding the earlier event alone. Together, these findings show that temporal decisions unfold in order, as models first locate evidence and then carry it forward to write the final answer.

---


### 195. [ARM-RSPA: Augmented Reality Meeting with Real-Time Summarization and Playback Assistant](https://arxiv.org/abs/2612.20534)

**<font color=#1a73e8>作者：</font>** Yu-Hsiang Chen, Xing-You Chen, Hsing-Yuan Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Augmented Reality (AR) meetings enable immersive collaboration but impose high cognitive load because speech, visual context, and 3D spatial interactions this http URL- time summarization combined with spatial playback can improve understanding in synchronous AR collaboration. We propose ARM-RSPA, an AR meeting system that integrates Whisper, CLIP, LLaVA-Next, retrieval-augmented gener- ation, and an application-specific multi-agent orchestration pipeline. The system synchronizes user-specific views, records interaction events, retrieves relevant meeting segments from user queries, and reconstructs 3D object manipula- tions for contextual playback. A controlled user study (N=11) compared ARM-RSPA with traditional video meetings and AR-only meetings. ARM-RSPA significantly improved information recall (p <0.05) and usability while reducing cognitive load measured through the NASA Task Load Index (NASA-TLX). The results show that integrating multimodal summarization with spatial playback can mitigate the split-attention effect in AR meetings and provide an effective external memory mechanism for reviewing collaborative 3D interactions.

---


### 196. [BioScout: Agentic Evidence Navigation for Biomedical Knowledge Graph Link Prediction](https://arxiv.org/abs/2612.20542)

**<font color=#1a73e8>作者：</font>** Pengcheng Wu, Jiahua Rao, Yuedong Yang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Link prediction over biomedical knowledge graphs (KGs) supports drug repurposing, drug-drug interaction prediction, and target discovery. Compared with general KGs, biomedical KGs involve specialized relation semantics, with query-relevant evidence often sparse and distributed across multiple hops. Large language models (LLMs) can leverage biomedical knowledge and entity semantics but cannot process a full KG, requiring a compact, query-specific evidence subgraph. Most methods either fix evidence before prediction, preventing refinement during reasoning, or generate post-hoc explanations that cannot inform prediction. Here, we introduce BioScout, an agentic framework that integrates multi-turn evidence acquisition from query-relevant KG regions with relation prediction within a single trajectory. We further design two complementary tools for biomedical KGs that expose relation-diverse connecting paths and type-matched structural analogies. The agent is trained in three stages comprising biomedical knowledge adaptation, KG interaction behavior cloning, and agentic policy optimization. Experiments on three public biomedical benchmarks show that BioScout outperforms all baselines, while a single checkpoint consistently outperforms same-scale LLM baselines across heterogeneous relation-prediction tasks on PrimeKG. Ablations and evidence interventions further validate the training pipeline and confirm that predictions depend on query-relevant graph evidence.

---


### 197. [Fisher-Hessian Based Mixed-Format Quantization](https://arxiv.org/abs/2612.20546)

**<font color=#1a73e8>作者：</font>** Yutong Liu, Wen Li, Cairong Zhao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large Language Models (LLMs) achieve remarkable performance but remain challenging to deploy due to their massive parameter scale. While 4-bit quantization offers a promising solution, existing methods typically adopt a single-format (e.g., INT4) paradigm, which is suboptimal under heterogeneous weight distributions. In this work, we identify that uniform INT4 format and non-uniform FP4 exhibit complementary representational properties, and that enforcing a single format leads to a representation mismatch that is not effectively addressed by existing this http URL address this issue, we propose Fisher-Hessian Based Mixed-Format Quantization (FH-MFQ), a framework that adaptively selects quantization formats at the channel level. Our method is based on a novel Fisher-weighted Hessian formulation that captures both parameter importance and inter-parameter dependencies, providing a principled criterion for format selection. Notably, FH-MFQ can be seamlessly integrated into existing quantization pipelines as a plug-and-play module, further enhancing their this http URL on LLaMA-2 and LLaMA-3 demonstrate that FH-MFQ consistently outperforms INT4, FP4, and recent mixed-format methods across perplexity and zero-shot tasks, achieving up to 1.19 perplexity improvement on WikiText2. Our code will be available upon acceptance.

---


### 198. [SENS: Self-Evolving LLM via OPD for Needs-Driven Synthesis](https://arxiv.org/abs/2612.20551)

**<font color=#1a73e8>作者：</font>** Yanfei Zhang, Xu Lin, Gengsheng Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sustained LLM self-evolution depends on continually generating training data suited to the model's current state rather than relying on static corpora or manually escalating surface complexity. We introduce SENS (Self-Evolution via Needs-Driven Synthesis), which uses a model's post-RL copy to expose capability gaps via token-level KL divergence, synthesizes targeted problems within a fixed pipeline, and iterates self-evolution via on-policy distillation (OPD) and reinforcement learning (RL). Starting from a base model forked into student and teacher copies, SENS performs one cold-start RL update on 1,024 external math problems and then operates entirely without external problem banks under a fixed finite-integer interpreter. Each round trains a synthesizer to amplify teacher-student conditional divergence, transfers preferences via OPD, re-selects RL problems by combining divergence with verifiable accuracy advantage, and runs GRPO from a student copy to form the next teacher. Over nine self-generated rounds on Qwen3-4B, SENS raises the six-benchmark math average by 24.28 percentage points above the cold-start teacher to 68.05% (AIME2024: 28.96% to 60.42%), transferring across mathematical structures to geometry and continuous math (45.33% of AIME net gain) and zero-shot to coding. Mechanistic analysis explains why this loop works: same-architecture teachers allow small-budget synthetic OPD to reliably absorb policy preferences, outcome-advantage re-selection isolates residual gaps even when average token distributions are close, and each RL round introduces new update directions rather than repeating prior extrapolation.

---


### 199. [Steer, Don't Retrain: Test-Time Aesthetic Refinement of Frozen Vision-Language Layout Generators](https://arxiv.org/abs/2612.20557)

**<font color=#1a73e8>作者：</font>** Chirag Sehgal, Nikitha SR, Aradhya Neeraj Mathur 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large vision-language models (VLMs) have emerged as powerful graphic layout generators, yet they frequently produce unpresentable designs with failures including misalignment, content overlap, and disproportionate aspect ratios. We introduce TesTAR (Test-Time Aesthetic Refinement), a lightweight optimisation framework that steers a frozen pre-trained layout generator toward higher-quality outputs purely by modifying its input representation. At the core of TesTAR is JADE (Judge for Aesthetic Design Evaluation), a specialized aesthetic scoring model that provides guidance during inference. Specifically, TesTAR injects directional noise into a targeted set of visual canvas patches and optimizes this perturbation via policy gradients derived from JADE's evaluation of intermediate visual renders. This optimization loop refines the generated layouts without updating a single parameter of the underlying generator. Across Crello, CGL, and WebUI benchmarks, TesTAR consistently outperforms state-of-the-art layout generation baselines in win-rate across multiple backbone models as judged by frontier VLMs along with JADE. Furthermore, controlled human evaluations demonstrate that JADE possesses a nuanced understanding of design aesthetics, outperforming proprietary multimodal models and serving as an effective reward signal for steering diverse VLMs.

---


### 200. [Do Linear Layers Really Remember? Disentangling Recurrent Memory from Softmax Free-Riding in Hybrid LLMs](https://arxiv.org/abs/2612.20573)

**<font color=#1a73e8>作者：</font>** Qi Lu, Shiyan Tong, Shujie Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Hybrid language models interleave recurrent linear layers with few softmax layers, cutting key-value (KV) cache memory by three quarters to preserve long-context accuracy. Yet existing standard evaluations leave one question untested: whether linear layers support standalone prefix retrieval or rely on retained softmax caches. Evaluating causal prefix isolation across eight distilled 75%-hybrid Qwen3-4B models and pretrained Qwen3.5-4B and Granite-4.0-H-Micro shows every model drops to zero standalone exact recall when softmax prefix caches are masked despite strong intact-cache accuracy. We attribute this to softmax free-riding in 75%-linear hybrids, alongside coupled path dependence in 90%-linear Granite and correlated-key cross-talk. To address this, we introduce the Covariance-Whitened Key Delta Network (CW-KDN), which allocates an online precision state across U-shaped intake and hub layers via a chunk-parallel Cholesky-Woodbury solver with cross-chunk adjoints and bounded step sizes, and Full-KV-to-Recurrent Disentangled Distillation (FK2R), which masks softmax prefixes under selective-plasticity dual-horizon anchoring. Under matched distillation, CW-KDN beats baselines at one quarter KV cache while cutting 64K memory and prefill latency below native attention. After FK2R, CW-KDN unlocks 85.2% 16-fact recall and 87.5% prefix with 75.0% 7-digit 8K RULER transfer while lifting perplexity, MMLU, and GSM8K. Our code is available at this https URL.

---


> [!TIP]
> 当前位于：**151-200**（第 4/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-486](./part-10.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
