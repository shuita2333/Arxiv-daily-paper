# 🧠 大模型相关研究 | 2026年12月17日

> 本类共 **264** 篇论文：已确认 **236** 篇，待复核 **28** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-264](./part-06.md)

---

### 201. [When Theory of Mind Becomes Bargaining Power: Behavioral Profiles of LLM Negotiators](https://arxiv.org/abs/2612.24649)

**<font color=#1a73e8>作者：</font>** Peter van den Bempt, Dennis Chong Yi Wu, Harmen de Weerd 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> As LLMs become negotiation agents, model choice can shape who gains and who concedes. We ask whether these bargaining asymmetries are predicted by functional Theory-of-Mind-like behavior: not whether a model can describe beliefs, but whether its actions align with recursive opponent modeling over hidden goals and likely responses. We study this in Colored Trails, a controlled mixed-motive negotiation game with private goals, observable resources, and an established hierarchy of computational ToM agents. For each LLM action trace, passive shadow agents implementing ToM0, ToM1, ToM2, and random strategies compute action likelihoods; Random Effects Bayesian Model Selection identifies the best-fitting recursive profile. The inferred profiles reveal consequential asymmetries. GPT-OSS and Claude-Sonnet-4.6 are best explained by first-order ToM-like strategies, while Gemini-2.5-Pro is consistently best explained by a second-order ToM-like strategy. On diagnostic boards, after paired invalid-board exclusions, Gemini reaches the high-payoff trade in 84/94 valid games against a ToM1 baseline, compared to 35/94 for Claude. In direct Gemini-Claude diagnostic matchups, Gemini obtains 383.23 average utility gain, while Claude obtains only 79.66. These results show that ToM-like behavioral profiles can predict bargaining power between LLM negotiators. Our code is publicly available at this https URL

---


### 202. [DataAmbigBench: Benchmarking Ambiguity-Aware Reasoning in Data Analytics](https://arxiv.org/abs/2612.24662)

**<font color=#1a73e8>作者：</font>** Ruyu Li, Qiuyuan Huang, Yifan Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) increasingly serve as natural-language interfaces for data analytics, yet real-world queries are often underspecified. Different interpretations can change numerical values, reverse signs, alter rankings, or lead to contradictory business and scientific conclusions. For example, "profit" may mean gross profit or net income, while "Community Board 1" may refer to different boards depending on the borough. We introduce DataAmbigBench, a benchmark for ambiguity-aware reasoning in data analytics. Our main evaluation uses 1,600 ambiguous queries from eight real-world source subsets spanning financial statements and tables, business transactions, encyclopedic documents, public-opinion surveys, federal statutes, and city service records. Each query is paired with a data context (tables, documents, or statutory text), a gold ambiguity dimension, interpretations that resolve the ambiguity, and condition-specific answers, yielding 4,462 interpretation-answer pairs. The eight ambiguity dimensions are metric definition, temporal, unit, name, perspective, legal scope, event status, and geography. DataAmbigBench supports ambiguity detection, condition-given answer generation, and end-to-end ambiguity resolution. We evaluate five models from the GPT, Gemini, and Claude families. When given the resolving condition, the models achieve mean accuracies of 83.4% to 94.6% across the eight subsets. In the open end-to-end setting, models receive no explicit hint that a query may be ambiguous. The rate at which they return answers for multiple interpretations ranges from 18.0% to 62.9% across models. On matched model-query pairs, mean answer-only recall is 74.86% in the hinted setting and 46.30% in the open setting.

---


### 203. [Breaking the Orchestration Monoculture: Training Generalizable LLM Agents via Multi-Orchestration RL](https://arxiv.org/abs/2612.24687)

**<font color=#1a73e8>作者：</font>** Zijing Zhang, Xufang Luo, Zhiyuan He 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) has become the dominant paradigm for training LLM-based agents on tool-use tasks, yet most existing work trains under a single fixed orchestration such as ReAct throughout the RL process. Orchestrations are not neutral wrappers: they encode distinct inductive biases in problem decomposition and tool use, yielding complementary task type specific strengths. This orchestration monoculture therefore prevents agents from learning jointly from diverse reasoning strategies and limits generalization across tasks. We therefore introduce Multi-Orchestration Reinforcement Learning (MORL), which jointly trains a shared policy over a fixed pool of structurally diverse orchestrations through independent per-orchestration GRPO groups. We further observe that the training value of an orchestration drifts as the policy's capability grows, so early winners may cap the long-run ceiling or even collapse, while complex orchestrations only pay off once the policy can exploit them. We further propose D-MORL, which uses Discounted-UCB (D-UCB) to efficiently select a subset of orchestrations. D-MORL reallocates rollout budget toward currently valuable orchestrations while keeping temporarily degraded or initially disadvantaged orchestrations recoverable through exploration. On seven Search QA benchmarks, MORL outperforms a rollout-matched single-orchestration baseline by 5.3 EM points on average, with notable gains on OOD multi-hop sets (+7.8 on Bamboogle, +5.7 on MuSiQue). It also achieves consistent improvements on ALFWorld and WebShop, demonstrating strong task generalizability and robust orchestration adaptability across model sizes and domains.

---


### 204. [Transformers Are Wave Transformers: A Hypothesis and Experimental Evidence](https://arxiv.org/abs/2612.24689)

**<font color=#1a73e8>作者：</font>** Zhenyu Feng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We hypothesize that Transformers act as wave transformers by modulating, mixing, and selectively transmitting oscillations across token positions. We test three predictions in Qwen3-0.6B-Base without low-bit quantization. First, token roles should predict the amplitude and phase of a task-relevant component of attention scores. On irregularly spaced lookup tables, a sinusoid with 32 frozen coefficients indexed by token roles recovers 98.2% of the mean pairing-margin loss caused by removing the score contribution of one rotary coordinate pair. A template indexed by position modulo four recovers 41.7%. Second, phase and mixing rules should predict changes in internal activations. A phase rule calibrated on one-token delimiter shifts predicts the effects of larger shifts. Across four periodically formatted input sources, it reduces squared error at a layer-2 feed-forward block by 68.34% to 86.92% relative to predicting no change. Two-tone perturbations yield the predicted sum and difference components under two of three tested conditions. Third, frequency-dependent responses should influence model outputs. A layer-9 attention head retains a low-frequency preference when its attention weights are frozen. Subtracting the isolated value contribution changes final logits more at low frequencies. Matching intervention magnitudes reduces the between-head preference ratio from 1.713 to 1.007. These findings support the hypothesis for specific computations in one model. Cross-model replication is underway. Whether distinct facts occupy independently readable frequency bands remains open.

---


### 205. [NL2KS: Generating Kripke Structures from Natural Language](https://arxiv.org/abs/2612.24695)

**<font color=#1a73e8>作者：</font>** Andrea Capone, Angelo Ciaramella, Francesco Noviello 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Model checking can verify a system only against a formal model of it, and besides state explosion a second obstacle comes earlier: writing that model from an informal description is still a manual, error-prone step. We study whether large language models (LLMs) can take over this step, and how to measure it exactly: a model checker cannot tell whether a model is the one a text describes, but bisimulation with a reference model can. We introduce NL2KS, a benchmark of 3{000 explicit descriptions paired with Kripke structures from five domains, with 2 to 28 states and six difficulty levels, correct by construction and automatically checked against the text. LLMs answer in a canonical text that a deterministic parser turns into a Kripke structure, compared with the ground truth by bisimulation up to the renaming of propositions, with no human or LLM judge. On two domains unseen in training and with few-shot prompts, a 9B model fine-tuned with QLoRA reaches 92.4% bisimilar answers, against 57.0% before fine-tuning and 79.6\% for Gemini~3.5 Flash-Lite: it is significantly better than Gemini, not significantly different from a 31B model in most fine-tuning runs, and below the strongest model we evaluate, a 27B. The remaining errors concentrate on structures larger than any training example and on the most indirect descriptions.

---


### 206. [Unlocking the Embedding Potential of MLLMs through Causal Reasoning](https://arxiv.org/abs/2612.24726)

**<font color=#1a73e8>作者：</font>** Hang Cheng, Xinmeng Zuo, Mingzhou Jiang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reasoning-enhanced multimodal embedding introduces chain-of-thought (CoT) into multimodal encoding to improve embedding quality. However, the semantic plausibility of a reasoning step does not guarantee incremental discriminative utility, leaving critical deductions difficult to distinguish from redundant elaboration without intervention. Moreover, trajectory-level supervision reinforces these steps collectively, leaving reasoning selection and token-level updates weakly aligned with representation utility. We propose Causal-R1, a causal-intervention-guided framework that connects CoT refinement with fine-grained credit assignment. First, step-level attention masking measures changes in positive alignment to guide the pruning of low-utility reasoning. Constrained local rewriting and full-chain re-encoding construct concise supervision with controlled utility loss. Second, we perturb the final embedding and backtrace the positive-alignment signal to estimate token-level sensitivity. These dependence-based attribution scores redistribute sequence-level advantages, preserving the optimization direction provided by retrieval rewards while adjusting update strength according to token importance. Experiments on MMEB-V2 and MRMR show improved representation quality with shorter reasoning and lower inference latency.

---


### 207. [VisualReasoningGym: Adaptive and Verifiable RLVR Datasets for Compositional Reasoning Across Scientific and Natural Images](https://arxiv.org/abs/2612.24740)

**<font color=#1a73e8>作者：</font>** Ashkan Mirzaei, Ximing Lu, Muhammad Khalifa 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We experimentally identify a limitation of static visual datasets for training multimodal reasoning models with RLVR: each image stays tied to a fixed question that provides learning signal only for some models, and only until they master it. Yet the same images and their annotations can support questions that recover that signal and increase the complexity of the reasoning task. We argue that visual datasets should be represented as a generative process over images, annotations, and reasoning operations, with questions generated during training at the policy's learning frontier, and during evaluation at increasing difficulty until the model fails. We instantiate this vision in VisualReasoningGym, a framework that repurposes existing datasets into adaptive, verifiable RLVR datasets that connect perception to reasoning. It samples atomic visual tasks per image as individual questions and composes their answers using parametric reasoning programs, ranging from algebraic expressions and recurrences to combinatorials. The model must answer each visual question from the image and carry out the reasoning operation on its own answers to get the final answer. Rollout feedback adjusts compositional difficulty dynamically. We evaluate VisualReasoningGym as (1) a source of on-policy RL training data and (2) a benchmark to measure compositional proficiency. During evaluation, even the best of 7 frontier models completes 8 difficulty levels of our benchmark on only 71.4% of images. During training, continuing RLVR from Qwen3-VL-8B raises held-out accuracy by +17.9 points and pass@5 compositional proficiency from 4.68 to 6.07 of 8 levels (within the range of the frontier models evaluated zero-shot). The gains transfer to 11/14 external benchmarks and to another model family, Nemotron-Omni (+7.6 accuracy points).

---


### 208. [How Communication Resource Disparities Hinder Cooperation and Coordination among Autonomous LLM Agents](https://arxiv.org/abs/2612.24761)

**<font color=#1a73e8>作者：</font>** Keita Nishimoto  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Multi-agent systems increasingly employ large language models (LLMs) as the decision-making mechanisms of autonomous agents that communicate to accomplish tasks cooperatively. This raises the question of whether such agents can readily establish cooperative relationships in real-world environments. Much prior work assumes that computational and communication resources are abundant and equitably distributed among agents. When agents operate in physical environments, however, the resources available to the LLMs controlling them may be constrained and unequally distributed. Autonomous LLM agents may discover and exploit these disparities, taking advantage of resource-constrained agents and thereby hindering cooperation. We focus on communication-resource disparities and propose an Iterated Game with Communication Latency framework to model such situations. Through simulations of LLM agents playing this game, we examine how communication latency and latency disparity affect cooperative behavior. Experiments across several game settings, including the Prisoner's Dilemma, reveal that, under certain conditions, latency asymmetry increases the tendency of low-latency agents to exploit high-latency agents. These findings highlight the need to integrate two research directions that have largely been studied separately: infrastructure resource constraints and disparities, and the mechanisms by which cooperation is formed and maintained among autonomous agents. This integration suggests new directions for future research.

---


### 209. [Benchmarking vision-language models for surgical action anticipation](https://arxiv.org/abs/2612.24762)

**<font color=#1a73e8>作者：</font>** Feng Chen, Konstantinos Vilouras, Justicia Kyeremeh 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) are increasingly explored for intraoperative assistance, yet whether they can reliably anticipate the next surgical action remains unclear. We introduce STABench, to our knowledge the first benchmark asking VLMs to predict the complete set of concurrent actions in the next surgical segment from preceding video frames and workflow history. It comprises 7,120 examples from laparoscopic cholecystectomy and robot-assisted radical prostatectomy videos, constructed from two public datasets. Across 15 general-purpose and medical VLMs, none clearly outperforms simple rules that use only the workflow history, and many errors involve high-risk clinical actions. Our analysis shows that VLMs rely heavily on workflow history and that poor perception of ongoing actions is a key bottleneck. Task-specific fine-tuning yields the largest performance gains, whereas thinking and in-context learning help little. Reliable action anticipation will require VLMs that perceive surgical video accurately and know how each procedure unfolds.

---


### 210. [Unlimited SVG Works: Trace On - Projection of Visual Worlds into SVG-Anything](https://arxiv.org/abs/2612.24780)

**<font color=#1a73e8>作者：</font>** Fanfan Liu, Youyang Yin, Mingxin Huang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce Unlimited SVG, a 3B Mixture-of-Experts (MoE) model with 0.5B active parameters that projects complex visual worlds into structured SVG representations. To achieve this, our approach delivers two core capabilities: fine-grained visual perception and explicit visual logic. Through fine-grained visual perception, Unlimited SVG accurately localizes visual elements even in crowded scenes, capturing shapes, colors, text, and fine lines across the canvas. Building on this perception, explicit visual logic organizes visual elements into interpretable graphical primitives and compositional layers, making their attributes and spatial relationships explicit. To develop these capabilities, we employ a quality-guided recursive improvement framework that combines rendering-based verification, positive-negative feedback learning, and reinforcement learning. We further introduce Unlimited SVG Bench, covering 500 images across 15 visual categories with 22,796 fine-grained evaluation questions. Unlimited SVG achieves an overall score of 68.6, outperforming Claude Opus 5.5 (46.6) and Qwen4 Max (45.8) and ranking behind only GPT-6.2 Astra (77.7) and Gemini 4 Carbon (76.4). The project page is available at~this https URL.

---


### 211. [Efficient Concept-Level Representation Learning with Cross-Document Context Awareness](https://arxiv.org/abs/2612.24781)

**<font color=#1a73e8>作者：</font>** Kaifeng Hong, Yinglong Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Token-level computation and the quadratic cost of self-attention constrain the scope of contextual modeling in conventional language models. Concept-level models substantially reduce encoding costs through semantic compression, yet existing approaches largely focus on intra-document modeling, leaving the potential to redirect these computational savings toward broader information interaction underexplored. Motivated by this gap, we propose XC, a cross-document concept representation learning framework comprising three progressive stages: concept compression, semantic context expansion, and relational enhancement. XC integrates global semantic prototypes and local semantic neighborhoods through cross-attention and adaptive gating, supported by near-linear retrieval strategies. When observed relations are available, relation-enhanced representations further guide semantic context construction. Experiments on five datasets across four types of downstream tasks demonstrate favorable performance, with the core relational module reducing runtime by approximately 70-90% compared with representative baselines. Further analysis reveals that contextual benefits are task-dependent: observed relations dominate relational tasks, semantic context is often preferable for fine-grained semantic matching, and random neighborhoods can degrade representation quality. These findings suggest that the value of concept compression extends beyond reducing encoding costs to enabling broader information interaction, providing a pathway from intra-document encoding toward corpus-level, relation-aware language representation learning. The source code of this model has been released at this https URL.

---


### 212. [Dissecting Selective Control of Factual Attributes in Vision Language Models](https://arxiv.org/abs/2612.24796)

**<font color=#1a73e8>作者：</font>** Shaveen Silva, Ilampoornan Raguparan, Ovindu Atukorala 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Vision-language models recall factual attributes of visually represented entities, yet how these attributes are organised in their internal representations remains unclear. We study this organisation through disentanglement: whether one attribute can be controlled independently of the entity's other attributes. We introduce VADIS, a diagnostic benchmark that evaluates interpretability methods by whether an intervention changes the target attribute, preserves the others, and preserves the model's identification of the original entity. Across a range of methods, Distributed Alignment (DAS) performs best, with selective control rising through the early layers and peaking at intermediate depth across attributes. An independent measure of attribute enrichment shows that disentanglement peaks once enrichment has saturated, indicating that attributes become separately controllable once written into the representation. Finally, DAS subspaces trained separately on visual and textual entities transfer across modalities above pathway-specific random baselines but below native performance with a mean causal retention of 24%. These results show that factual attributes become selectively controllable at intermediate layers, with the subspaces supporting this control partly shared between image and text modalities.

---


### 213. [Don't Restart the Loop: Carrying State in Looped Diffusion Language Models](https://arxiv.org/abs/2612.24815)

**<font color=#1a73e8>作者：</font>** Emmanouil Angelis, Tobias Höppe, Vincent Pauline 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Looped diffusion language models combine masked diffusion, which unmasks a sequence over many denoising steps, with looped transformers, which apply the same block of layers several times. They iterate along two axes, over denoising steps and over loop iterations within each step, and along each, more iterations buy quality at the cost of speed. In their standard form, however, both axes meet the same bottleneck: only the partially unmasked sequence passes from one denoising step to the next, while the final hidden states and predictions at the positions that stay masked, and the state of the loop, are discarded. Carries relieve this bottleneck by passing the discarded state on to the next step: horizontal carries, developed for non-looped models, pass on the final hidden states or predictions, and a vertical carry starts the next step's loop from where the previous one ended. Our main goal is to study the two carries separately and, above all, in combination, which the doubly iterative nature of looped diffusion models makes natural. To obtain models suited to evaluating carries on challenging generative tasks, we first compare looped and non-looped models trained from scratch in the standard language-modeling setting at up to 1.3B parameters. As for autoregressive models, looping improves likelihood and every downstream task, most of all math and reasoning. We find that horizontal carries improve quality when denoising steps are many and that the vertical carry lets the model loop less; together, on unconditional generation and on mathematical reasoning (GSM8K), they give the best quality at a lower cost per denoising step.

---


### 214. [Hidden Confidence: Certified LLM Judgment via Adaptive Representation Search](https://arxiv.org/abs/2612.24822)

**<font color=#1a73e8>作者：</font>** Yanji He, Tao Zhong, Wei Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When a large language model (LLM) grades answers, which grades can we accept without human review? At similar levels of confidence, some grades closely match human scores while others differ sharply. Certified Adaptive Representation Search (CARS) trains several predictors to estimate this gap from the frozen model's hidden states. Each ranks grades by predicted error, smallest first. Reviewers score one random sample per batch. CARS uses this audit to test how far down each list it can go while limiting the average error. It stops at the first failed test on each list and selects the largest group that passes. Across five benchmarks, each audit covered 350 source items (5%) and all their grades. We set the limit on mean normalized absolute error to 0.30. The probability that CARS certifies any group above this limit is at most 0.10. Over 300 paired in-distribution audits, we measured the share of unaudited grades we could accept. It averaged 0.152 with output-token entropy, 0.246 with a fixed hybrid score, and 0.407 with CARS. The CARS rate was 1.65 times that of the fixed hybrid and 1.99 times that of flat Bonferroni correction (0.205). CARS never exceeded the error limit in these audits.

---


### 215. [Forgetting Is Affordable When Information Is Recoverable: Unbounded-Context Hybrid LLMs with $O(1)$ GPU Memory](https://arxiv.org/abs/2612.24831)

**<font color=#1a73e8>作者：</font>** Yingming Mao, Siyuan Feng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Conventional key-value (KV) caches grow linearly in GPU memory with context length $T$. We introduce SpillKV, a four-tier memory architecture for hybrid recurrent-attention LLMs built on one principle: forgetting is affordable when information is recoverable. SpillKV bounds GPU memory and per-step cache reads to $O(1)$ across recent tokens (L0), a fixed recurrent summary (L1), and learned verbatim passages (L2), while mirroring the full transcript as host text (L3). Through frozen-prefill reinforcement learning over internal cache-status cues, the model learns to tell what it remembers from what has faded or overflowed--answering directly when facts fit in GPU memory, or searching L3 and re-reading excerpts without prefix recomputation. On Qwen3.5-9B and Qwen3.6-35B-A3B, SpillKV yields three findings: (i) general skill is preserved (comparable five-benchmark averages); (ii) forgetting stays recoverable across millions of tokens--reaching 8/9 boundary-exact (5/9 strict) paired 4M recall on 9B in flat GPU memory vs. 1/9 for 16x YaRN, and adaptively shifting 9B 1M lookups from 0% to 100% across 1--10,000 facts; and (iii) selective memory strengthens long-horizon agents, more than doubling 35B-A3B LongMemEval over a matched sliding-window agent (20.5 to 45.3 at $KV \le 768$, ~130x smaller than 100K Full-GQA KV).

---


### 216. [Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video](https://arxiv.org/abs/2612.24835)

**<font color=#1a73e8>作者：</font>** Pingxin Ku, Runze Lv, Siyuan Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Scaling dexterous robot manipulation from human egocentric video requires converting raw RGB recordings into frame-aligned supervision: metric 3D poses for both hands and the head camera, paired with per-hand action language on the same timeline. Existing multi-model pipelines chain independent detectors, SLAM, depth estimators, and VLMs that compound occlusion dropouts, scale drift, and cross-modal desynchronization. We present Anneal, a unified egocentric video annotator built by parameter-efficient adaptation of a single frozen Cosmos 3 Mixture-of-Transformers (MoT) world model to predict action language, bimanual 3D hand pose, and metric head-camera trajectory at once across monocular and synchronized stereo RGB streams. Processing a video clip at a time in one pass amortizes the 15.2B backbone into 6.7 s per 16-second clip on one GPU via deterministic single-forward action readout, while bidirectional temporal context and pretrained world priors provide implicit infilling against occlusion without any hand detector. The generation tower regresses continuous 3D hand skeletons and metric camera motion with camera-intrinsics conditioning; the understanding tower emits untimed macro activities interleaved with dual-slot per-hand timelines. Across ARCTIC, HOT3D, and EgoStandard, Anneal achieves 1.000 / 0.992 / 1.000 hand frame accuracy, 15.33 / 15.22 / 9.19 mm penalized 3D pose error (MP-p), and native metric camera trajectories (0.941 / 0.987 arc-length ratio; 14.4 and 13.3 mm translation RPE with lightweight KLT bundle adjustment). We introduce AnnealBench (49 egocentric manipulation clips), where Anneal scores 69.33 overall (+7.47 over unadapted Cosmos 3, comparable to GPT-6.3 Astra at 72.39, with top 0.820 transition precision). Scaling training data to 20,000 hours cuts wrist error by 61% (57.9 to 22.5 mm) and finger error by 48% (12.7 to 6.6 mm) log-linearly without saturation.

---


### 217. [Memory-Enabled AI Agents Achieve Continual Improvement in Biomedical Science](https://arxiv.org/abs/2612.24873)

**<font color=#1a73e8>作者：</font>** Chen Jin, Kexin Xu, Hossein A. Rahmani 等 26 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Scientific research is a cumulative endeavour, each investigation generating methodological knowledge that should inform the next. However, current AI scientific agents largely start each investigation from scratch and have limited ability to reliably accumulate capability from their own experience. This challenge is particularly prominent in biomedical science, where feedback is often missing, noisy or delayed, and where apparently plausible analytical decisions may only be shown to be incorrect through later independent or experimental validation. An agent must therefore decide what to keep from its experience before knowing whether it was correct. Here we introduce a new class of self-improving AI agent, which we call DiME (Distilled Memory Evolution) agents. DiME agents come equipped with an external memory coupled with a fixed language model. The external memory continually evolves and is distilled through experience enabling the agents to improve given scientific experience without model retraining or correct-answer labels. On BioMysteryBench's open-ended bioinformatics problems on real data, a DiME agent built on Claude Opus 5.5 reaches 85.6%, above the best leaderboard entry, and one built on DeepSeek V4.1 Flash rises from 67.8% to 76.7%. Gains hold on six further benchmarks, and memory transfers between agents. In Crohn's disease, principles learned on practice tasks change how a DiME agent analyses a published study's unseen data, and blinded experts prefer its interpretations to those made without DiME. Most drug targets it nominates keep their direction of change in an independent cohort of over 3,000 patients. With readable, checkable memory, DiME agents could accumulate methodology in biomedical and other sciences where confirmation comes late.

---


### 218. [When Vision Needs a Second Look: Tool-Augmented Iterative Perception for Earth Observation](https://arxiv.org/abs/2612.24920)

**<font color=#1a73e8>作者：</font>** Atul Dev, Shivank Garg, Gaurav Kumar Nayak  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Earth Observation (EO) uses satellite and aerial imagery to monitor the Earth's surface, supporting critical applications in infrastructure, agriculture, and climate change. As governments and industry scale EO pipelines, reliable automation has become essential. Yet, current Vision-Language Models are limited to coarse-grained perception, struggling to execute the precise, multi-step reasoning required for operational decision-making. Recent evaluations on benchmarks like GeoBench-VLM highlight this shortcoming: even state-of-the-art models show low accuracy and frequently struggle with tasks requiring precise numerical reasoning and domain-specific knowledge, such as object counting, crop-type classification, and assessing vegetation health. These limitations stem from their static, monolithic inference pipeline, which prevents adaptive analysis and error correction. To address these limitations, we introduce GeoScout-Agent, an autonomous agentic framework designed to overcome these constraints by coupling GPT-5-mini's tool capabilities. The system built upon LangChain dynamically invokes code execution, progressive zooming, sharpening, and external context verification, while DINOv3 and SAM3 provide zero-shot segmentation and high-quality feature extraction for richer LLM context. This coordinated framework enables the model to iteratively decompose, validate, and refine its predictions rather than relying on a single forward pass. Evaluated on GeoBench-VLM, our approach achieves substantial gains over standard VLM baselines. GeoScout-Agent consistently resolves intermediate failures, improves geospatial understanding, and achieves a relative 17.3% improvement across the evaluated tasks over the baseline approach.

---


### 219. [Looped Delta N-gram: Recitation as the Address of a Forward-Written N-gram Memory](https://arxiv.org/abs/2612.24932)

**<font color=#1a73e8>作者：</font>** Hao Wu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Delta N-gram (arXiv:2610.31125) showed that a language model can write new facts into a sparse N-gram table with forward passes alone while keeping backbone weights frozen; the challenge is reading a fact back without repeating its write-time phrasing. We close the loop by using autoregressive generation as the memory address. In Looped Delta N-gram, a frozen backbone encodes evidence in 128-token blocks and writes bounded vectors into normalized 1-3-gram rows under a frequency-scaled radial cap and a differentiable frequency-priced quadratic program with budget B. At question time, with no evidence in context, a recite-then-answer readout restates supporting facts; each generated token forms the next 1-3-gram address before decoder layer 2, pulling stored continuations into the residual stream. We formalize the discounted least-squares write family, the budget's cross-row competition Jacobian, Bucket-Delta as bucket-local linear delta-attention, and a frozen expert-code fallback via binary cosine equivalence and a bivariate-normal surrogate. On frozen Qwen3-8B across 3,095 unseen questions, Mean-Slot answers 499/1,307 memory questions vs. 21 closed-book and 916 full-context (53.4% of full-context memory gain), outperforming direct readout by 17.5 pp and full context on two-hop bAbI QA2 (66.7% vs. 40.0%), with unwritten-text drift within check lines overall (0.0037 nats/token, 2.16% flips). Frozen-checkpoint diagnostics reveal a single-write vs. 16-round overwrite trade-off (Bucket-Delta 95.8% vs. Mean-Slot 25.0%) and isolate the three-condition failure boundary on natural text (HotpotQA, LoCoMo, 35,000-write chain). On Qwen3.8-Flash-Next's native table, the loop lifts memory answers from 38 closed-book to 135/1,307 (9.1% of the 1,065 net full-context gain from 38 to 1,103), with weaker 2%-step writes, above-line drift (0.0211 / 5.89%), and replicated HotpotQA derailment (38 -> 29/97).

---


### 220. [Adaptive Agents Under Layered Defenses: A Live Empirical Study of Cyber Attacks, Detection, and Investigation](https://arxiv.org/abs/2612.24947)

**<font color=#1a73e8>作者：</font>** Jiandong Jin, Xiao Han, Hanlin Jiang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> LLM agents can now scan, exploit, and move across networks at machine speed, yet offensive and defensive systems are still evaluated separately. Attack benchmarks test undefended targets, while detection studies replay offline logs or assume full system-call capture. To observe adaptive human-agent attackers and layered enterprise defenses under production container logging, we ran a four-day live exercise on SysField with 36 vetted teams attacking 10 progressively segmented networks under five-layer passive monitoring, spanning 360 environments, 509 captured flags, and 602.2 GiB of aligned logs. Our measurements yield three main findings. First, on offense, closed frontier models did not determine winners: teams using only open-weight models placed 1st and 3rd, and model family explained just 0.02% of score variance. Progress in segmented networks depended instead on how teams organized their agents and whether humans supplied concrete technical hints during long stalls. Second, on defense, five simple host rules detected 94.5% of compromised environments with low false-alarm rates because segmented networks forced repeated, noisy probing, yet those rules missed most individual attack steps. Running host rules in parallel with two calibrated provenance detectors, NODLINK and KnowHow, plus cross-container connection links raised step-level recall to 77.6% and detected all seven compromised targets on an unseen five-zone enterprise network. Third, for post-alert investigation, pruning raw provenance graphs into compact subgraphs that preserve connecting processes lets an LLM reconstruct multi-zone attack paths and uncover unalerted credential theft directly from production container logs.

---


### 221. [ArguSway: Priors, Not Arguments, Drive Stance Change in Multi-Agent Political Debate Between Large Language Models](https://arxiv.org/abs/2612.24974)

**<font color=#1a73e8>作者：</font>** Adib Sakhawat, Tahsin Islam, Takia Farhin  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When two language models debate, does the side with the better arguments win ground? We had four OpenAI models argue assigned sides of 84 political statements against each other for ten turns, in every pairing (1,008 debates, 20,160 speeches), and three decision models rated every speech for stance, argument type, strength, rebuttal and concession. The content of a speech tells us very little about how the opponent responds: ten argument features together explain 0.6% of the variance in the opponent's next move. What matters is the debater and the side it was given. All four models defend a left-libertarian position more firmly than a right-authoritarian one, the gap is already visible in opening speeches, and it grows with model generation: the newest model ends up on its opponent's side 7.8 times as often when it defends the right-authoritarian position. The oldest model drifts in a different direction, toward agreeing with whatever statement it is given. Debaters also concede a point in 96% of their speeches while their stance barely moves. LLM debaters give way along their priors, not to the better argument.

---


### 222. [Can Vision-Language Models Follow the References in Architectural Drawings? A Benchmark of Grounded Links](https://arxiv.org/abs/2612.24993)

**<font color=#1a73e8>作者：</font>** Kamil Sabbagh, Anastasia Volkova, Bayar Pak 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Drawing sets are read by following links: a dimension gives the distance between two elements, a code names a door, a callout bubble opens a detail on another sheet. No drawing benchmark scores such links with boxes at both ends. We present one. Links are derived by rules from source files, on a CAD tier (Chinese metric plans) and a PDF tier (US bid sets), and kept only if they pass an objective test of the printed value, code width or referenced sheet; a synthetic tier adds links known by construction: 46,445 links of five types. We do not aim to beat the frontier model; we measure it against open-weight systems that run on-premise, since many drawings are confidential and some may not leave the premises. Open VLMs prompted zero-shot on the whole image fail (at most 0.04 on CAD links, 0.25 on callouts). On callout sources of PDFs with a text layer, a detector-plus-reader pipeline (0.88) beats GPT-5.5 by 0.44 [0.15, 0.57] and is not separated from GPT-6 Astra given the sheet index (0.93; one run, contamination not excluded). Dimensions stay unsolved: on covered links of 95 drawing-disjoint blocks, geometry reaches 0.34 and Astra given the scale 0.35 when the whole element must be boxed, and Astra leads (0.63 against 0.39) under a post-hoc rule that a box need only centre on the line. The target figure of a cross-sheet reference has no definition in the file, and its ground-truth tier moves Astra's two-call chain from 0.60 to 0.87. The tests check the source end of a link, not its target, so we audited a sample by hand: three annotators mark 0.955 of 290 decided dimension links correct (0.79 counting unsure) and, almost entirely from one annotator, 0.95 of callout sources and 0.85 of figure boxes; CAD tags (0.20) and the synthetic types stay unconfirmed. Links, protocol and systems are released; sheet renders await permission.

---


### 223. [IDEdit: IDentity-Preserving Post-Training for Faithful Video Editing](https://arxiv.org/abs/2612.25016)

**<font color=#1a73e8>作者：</font>** Yidong Huang, Subhojyoti Mukherjee, Krishna Kumar Singh 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Instruction-based video editing requires executing the desired transformation while preserving the underlying content, structure, and motion of the source video. However, existing evaluation and reward signals struggle to distinguish intended edits from unintended changes. Vision-language models often overlook subtle spatial and temporal distortions, while pixel-based metrics penalize legitimate appearance transformations. To address these limitations, we introduce IDEdit, a task-aware, 4D-informed preservation score that explicitly evaluates regional appearance preservation and spatiotemporal structural consistency. By leveraging spatial masking, monocular depth estimation, and optical flow, IDEdit provides preservation signals that remain reliable under substantial appearance transformations. Moreover, beyond evaluation, we leverage these signals to improve video editing through preservation-guided data curation and reinforcement fine-tuning (RFT), where our 4D preservation score serves as a reward alongside instruction-following feedback. Across roughly 2,000 edited videos, IDEdit achieves the highest preservation failure detection AUROC among automatic metrics (0.835 overall), while showing stronger alignment with human preservation judgments across local and global edits. At the same training budget of 200K video pairs, filtering with IDEdit raises Kiwi-Edit's FiVE-Bench editing accuracy from 42.4% to 58.2% and reduces perceptual error in unedited regions. As an RFT reward, IDEdit nearly halves structure distance relative to base Kiwi-Edit (85.48 to 43.57). Human evaluators also favor the resulting edits for preservation, with a net preference margin of 35.8 percentage points over the base model.

---


### 224. [Agnosia: Removing Harmful Visual Concepts from VLMs without Fine-tuning](https://arxiv.org/abs/2612.25035)

**<font color=#1a73e8>作者：</font>** Luca Zhou, Alessandro Zirilli, Donato Crisostomi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Alignment training lets vision-language models (VLMs) refuse requests about harmful visual concepts, such as weapons or gore. However, these models can still recognize the concepts, so jailbreak prompts can make them resurface in the model's responses. In this paper, we show that some visual concepts can be removed directly in the vision encoder, making them much harder for an attacker to elicit. We propose Agnosia, a fine-tuning-free method that removes harmful concepts by editing only the vision encoder. Agnosia works in two steps. First, it removes harmful text-defined directions from the visual features passed to the language model while preserving other visual information. Second, it weakens the concept signals that remain inside the vision encoder by making the average features of each harmful concept equal to those of other images. Across seven VLMs ranging from 4B to 32B parameters, Agnosia removes harmful concepts more thoroughly than all tested removal baselines and even three unlearning methods, when every method is allowed the same small loss of general capability. Under the strongest of five jailbreak prompts, it reduces harmful concept mentions to 14%, less than half the rate of any other defense. Finally, Agnosia complements refusal training by reducing mentions of targeted visual concepts while preserving the model's high refusal rate on harmful requests.

---


### 225. [Multi-Agent Zero Trust Framework for Cyber Attacks Detection and Mitigation](https://arxiv.org/abs/2612.25038)

**<font color=#1a73e8>作者：</font>** Shovan Roy, Lopamudra Praharaj, Maanak Gupta  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Zero Trust Architecture (ZTA) requires continuous verification of users, devices, and active sessions to enforce least-privilege access. However, most existing access control approaches evaluate trust only at initial authorization, leaving active sessions vulnerable to post-authentication cyber attacks such as device posture drift, credential cloning, insider command injection, and sensor telemetry fabrication. Extending our prior Agentic-ZTA framework, this paper presents a Retrieval-Augmented Generation (RAG) grounded multi-agent architecture for continuous cyber attack detection and autonomous threat mitigation. A central Policy Engine (PE) agent orchestrates specialized core and supporting LLM agents that continuously monitor live session telemetry, retrieve relevant security policies, system logs, and cyber threat intelligence (CTI), and fuse risk assessments through a confidence-weighted trust algorithm to trigger automated containment actions. We evaluate the framework on a five-zone Internet of Battlefield Things (IoBT) coalition testbed across four MITRE ATT&CK-mapped post-authentication attack scenarios. Across 602 evaluation samples, Agentic-ZTA achieves 95.7% overall detection accuracy, 94.9% precision, 97.7% recall, and a 96.2% F1-score with a 6.9% false positive rate, demonstrating reliable, auditable, and autonomous post-authentication defense.

---


### 226. [Lossless Is Not a Benchmark Score: An Occurrence Contract and Storage Audit for Agent Memory](https://arxiv.org/abs/2612.25039)

**<font color=#1a73e8>作者：</font>** Andrew Ryan  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A memory plugin inside another agent's harness does not own the transcript: the host replays, retries, merges and restarts it. How can such a plugin show that it loses no message and stores no silent copy? Our answer: against a definition of one message occurrence and an audit of its store against the host's transcript. We give both for LCM-X, our Lossless Context Management (LCM) plugin for Hermes Agent, through v0.30.4. We state the retention half of losslessness as an occurrence contract: each occurrence in the host's transcript is stored, a replay creates none, and doubt favours a marked copy; some cases stay open. Against a stub host, its cases reproduced one known shipped loss: a changed reply without timestamp or message id was not stored. In twelve chats on a real gateway, every final-transcript row had a stored match, but retries, undos and outside deliveries often left visible second copies. A storage audit of v0.30.4 and v0.30.3 printed FAIL on 3 and 2 pairs of rows; a later hand check explained all five, and a log check found a distinct stored match for each of the 932 prompts sent per version in 938 calls. LCM-X's leaderboard rows cannot stand in for that audit: these v0.28.0-era rows ran no compaction and no host ingest path, and test full-text plus vector retrieval over raw messages and a 1,200-character prefix of each session, not LCM. Among reproduced scores, they placed second of 13 on LongMemEval (used in development), led OmniMemEval BEAM by 1.08 and 3.57 points whose uncertainty these data cannot estimate, and placed fifth to eighth on three others; with platform-side answering and scoring and a disclosed local embedder, they placed fourth of 20 and 65th of 89 on two AML Cycle 2 boards. Such scores need care: a text matcher found none of one PersonaMem-v2 category's 509 dev gold turns in the delivered context, and only one is verbatim in the ingested 32k histories.

---


### 227. [NavMoments: Benchmarking Open-World Navigation Reasoning in Vision-Language Models](https://arxiv.org/abs/2612.25045)

**<font color=#1a73e8>作者：</font>** Zeyu Jiang, Xinhao Liu, Yubin Kuang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) are increasingly used for robot navigation, yet evaluating them in the open world remains difficult: indoor simulations lack real-world visual complexity, real-robot trials are costly to scale, and episode-level success rates hide individual decision errors. We introduce NavMoments, a benchmark that decomposes navigation into step-level decisions across three core questions: where the robot can go now, where it should go next, and whether it remains on track. NavMoments spans six tasks and over 10K questions drawn from both real-world recordings and indoor simulators. To evaluate open-ended path planning without relying on reference trajectories, we annotate about 20K real frames with layered image-space masks of traversable terrain, embodiment-specific obstacles, and occluded ground. Evaluating sixteen proprietary and open-weight VLMs, we find that while simulation broadly preserves model rankings, it obscures critical failure modes that emerge on real footage. In real scenes, only six models outperform image-blind baselines across all tasks, and the strongest open-weight models still trail leading proprietary ones by 14 to 38 percentage points. Even the top-performing models frequently fail on partially occluded paths and need an estimated 6 to 110 seconds per decision, highlighting challenges in accurate open-world reasoning and real-time deployment.

---


### 228. [From Judge Scores to Assurance Evidence: Correcting and Reporting LLM-as-a-Judge Metrics](https://arxiv.org/abs/2612.25066)

**<font color=#1a73e8>作者：</font>** Max Rizzuto, Dinah Rabe, Khoa Lam 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Third-party AI assurance has been the subject of many recent proposals and initiatives as AI system behavior has come under increasing public and legal scrutiny. Many evaluations that are the subject of assurance rely on an LLM-as-a-judge because the volume and complexity of AI outputs make full human review infeasible. LLM judges can misclassify outputs, but existing evaluations commonly report the judge's raw pass rates with a confidence interval that treats the judge as error-free. That raw rate is biased in a direction that is unknown without calibration, and the confidence interval omits the uncertainty in estimating the judge's error rates, which dominate uncertainty when calibration data are scarce. The resulting metric is evidence about the judge as much as about the system under evaluation and is not suitable evidence for assurance conclusions about system behavior. We restate an established correction for this biased estimator and show its consequences for assurance practice using a worked example, in which the correction moves a result across a deployment threshold and widens the confidence interval nearly sixfold. We then examine a sample of seven published LLM-as-a-judge evaluations, most of which do not report the per-class judge error rates needed to reproduce the correction. Reanalyzing JailbreakBench shows the judge-reported 34.0% attack success rate for GPT-4 corrects to 27.0% (95% CI 15.1% to 39.0%); the overall agreement rate without per-class error rates would have been consistent with corrected values from 22.6% to 45.6%. We propose a six-element minimum reporting standard for judge-based metrics and recommend that assurance practitioners treat metrics reported without it as insufficient evidence for conclusions about system behavior.

---


### 229. [Activation-Steered Personas in Task-Oriented LLM Agent Simulations](https://arxiv.org/abs/2612.25072)

**<font color=#1a73e8>作者：</font>** Maryam Shoaeinaeini, Bernardo Rodrigues, Adib Mosharrof 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models are increasingly used to simulate user and system behavior in task-oriented dialogue (TOD), yet personality control remains largely prompt-based, making trait expression hard to regulate across turns. We investigate activation steering as an inference-time mechanism for inducing and adapting personality in TOD simulation. User-side steering (US) applies fixed Big Five trait-pole vectors with scalar coefficients to generate users of varying trait intensity, while system-side adaptive steering (SA) predicts per-turn coefficients from context to adapt the system agent. We evaluate four conditions (Baseline, SA, US, US+SA) on the Schema-Guided Dialogue benchmark across Restaurants and Movies, using Qwen2.5-7B-Instruct as the primary model and Llama-3.1-8B-Instruct for robustness. Activation-level personality control affects TOD behavior, but its benefits depend on domain, trait observability, and steering strength. SA improves task metrics slightly, with larger gains in pairwise-judged user satisfaction and truthfulness, mainly in Restaurants, where dialogues contain richer personality-relevant slots. User-side steering produces observable expression only for affectively expressive traits (careless, outgoing, compassionate, nervous) at stronger steering, while consistent and solitary remain hard to observe. Adding SA to steered users yields modest task-level changes but significantly improves judged truthfulness (+8.3 pp) and user satisfaction (+2.7 pp). Composition analysis shows SA does not mirror the user's trait but defaults to a Conscientiousness-centered strategy, adapting socially only when trait expression is strong. Overall, activation steering is a viable alternative to prompt-based personality conditioning for TOD simulation, provided its effects are evaluated with respect to trait observability, steering strength, and task-domain personality relevance.

---


### 230. [Tokenizer Choice and the Measured AdamW--SGD Gap in Small Language Models](https://arxiv.org/abs/2612.25092)

**<font color=#1a73e8>作者：</font>** Anastasiia Barkina, Arsenii Varaksin, Dmitrii Koptev 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Token-frequency imbalance is one proposed reason AdamW outperforms SGD in language modeling. We examine how tokenizer choice changes the measured SGD-minus-AdamW validation-loss gap in a small GPT-2 model on TinyStories and WikiText-103. Defining rare tokens as a fixed fraction of the vocabulary selects very different shares of token occurrences. We instead use five common limits on the share of training-token occurrences assigned to rare types. At 10,000 steps, Standard BPE has larger rare-target gaps than Shifted and boundary-free BPE at every limit, on both corpora and in all three seeds. At the 1\% limit on TinyStories, the gaps are 2.00, 0.44, and 0.47 nats per selected target, respectively. Both variants nevertheless have larger mean whole-validation per-target gaps at this horizon. On TinyStories spans labeled rare by one tokenizer but frequent by another, the larger gap per source byte is associated with the tokenizer using rare tokens. Fresh runs also show smaller rare-to-frequent relative parameter updates under Standard than Shifted BPE. Tokenization changes prediction units and modeled information, so these diagnostics neither rank common-text quality nor isolate a frequency mechanism. A smaller rare-target gap is therefore not, by itself, evidence of better optimization.

---


### 231. [Concession Aversion: Why Skeptical Language Model Personas Reject True Claims](https://arxiv.org/abs/2612.25095)

**<font color=#1a73e8>作者：</font>** Petr Shipitsin  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A skeptical persona can evade a true claim even when a linear readout predicts the truth label from its model's prompt state. We call the failure to acknowledge a correct viewer Concession Aversion. On Russian claims, both a persona-prompted Gemma-4-31B base model and its low-rank adaptation (LoRA) refuted 59/60 myths but affirmed only 34/60 truths. A tagless checking instruction gave correct spoken stance on 120/120 Russian items for both, and on 119/120 and 120/120 English items for the base and adapter. On the BF16 base, replacing the last prompt position at every layer with the state from the checked version of the same claim yielded correct spoken stance on 120/120 Russian and 118/120 English items. In a separate experiment, three flagship models prescribed weight edits from a trained adapter's spectral profile. The highest automatic strict score was 203/240, compared with 200 for a fixed ablation, 196 for base, 194 for the full adapter and 193 for a random mask. No tested weight-edit contrast passed Holm correction. A separate item-specific audit found factual errors in 222 of 3,505 stance-positive legacy replies. Three blinded flagship judges agreed more closely on stance than on explanation factuality (Fleiss' $\kappa=0.937$ and $0.513$). Checking also shifted the persona's vocabulary, while judges rated checked replies as more natural than neutral stock on this sample.

---


### 232. [Right Numbers but Wrong Decisions in Medical Foundation Models](https://arxiv.org/abs/2612.25097)

**<font color=#1a73e8>作者：</font>** Arnesh Gade  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Background: We tested whether a medical foundation model applies a stated rule to correctly extracted numbers when evidence changes, and what repairs its errors.
Methods: From 195 meta-analytic topics we built 632 held-out decisions. Each prompt supplied absolute risk reductions and 95% intervals and a rule: intervention if the lower limit reaches the patient's required benefit, comparator if the upper limit is below it, otherwise insufficient. MedGemma 2 E4B (4-bit) answered in grammar-constrained JSON with greedy decoding under prespecified hypotheses. Balanced selective revision accuracy (BSRA) averages accuracy on decisions that should and should not change.
Results: With true/false fields for the two checks preceding the decision, the model read numbers correctly in 99.5% of answers but decided correctly in 387 of 632 (BSRA 63.0). Applying the rule in code to its extracted numbers would yield 631 correct decisions (exploratory). Writing each condition with its numbers raised BSRA to 99.8 (gain 36.8 points; 95% interval 32.6 to 41.6 by evidence cluster); a reasoning field did not (64.9). All 52 errors that could go either way favoured intervention. The exact form of the error did not replicate. Part II, designed after these results and frozen before its run, found the same failure and repair at full precision and in Gemma 4 E4B, but not consistently across five other medical models (mean gain 6.3 BSRA points; confirmed in three by Holm's procedure; one worse).
Conclusions: In this model family, answer-first true/false fields misapplied a simple rule to correctly read numbers. Where a rule can be specified, code should apply it, and evaluations should score reading and deciding separately. This is not a clinical evaluation.

---


### 233. [CPGLM: An Agentic Workflow for Drafting Clinical Practice Guidelines with Minimally Important Difference Context](https://arxiv.org/abs/2612.25099)

**<font color=#1a73e8>作者：</font>** Xuan Zhong Feng, Keying Lyu, Anas H. Alzahrani  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Clinical practice guidelines require repeated evidence retrieval, screening, appraisal, synthesis, recommendation formulation, and document preparation. Large language models may reduce drafting burden, but unconstrained generation is poorly suited for guideline development because black-box outputs can hallucinate, obscure the link between evidence and recommendations, and make the reasoning behind generated text difficult to verify. To address these problems, we present CPGLM, a model-independent, agentic prototype for rapid clinical practice guideline drafting. CPGLM connects a search guided by population, intervention, comparator and outcomes (PICO) with a guideline generation pipeline that extracts structured trial evidence from the retrieved studies, derives GRADE-style outcome profiles, identifies minimally important difference (MID) and responder threshold context, constructs Evidence-to-Decision records, drafts recommendations, and performs quality review before rendering a guideline. The design separates deterministic clinical logic from language model tasks. Rules determine recommendation strength, outcome grouping, and traceability checks, whereas the language model supports extraction, narrative annotation, recommendation prose, and adversarial review. Across six tasks and eight model configurations, the benchmark reported mean check pass rates of 100% for evidence-to-recommendation consistency and 28.2% for MID use. A separate retrospective audit of 11 archived outputs found that all 16 numeric threshold records linked to decision records, but only five linked to a recommendation. No reference conclusion was available for comparing recommendation direction in those 11 outputs. These results demonstrate the feasibility of an auditable drafting workflow and identify checks that still require expert interpretation.

---


### 234. [OSKA: Open-Schema Skeleton Construction for Diverse Animal Anatomy](https://arxiv.org/abs/2612.25136)

**<font color=#1a73e8>作者：</font>** Tianye Ding, Qixing Huang, Georgios Pavlakos  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Animal pose estimation typically localizes predefined anatomical landmarks, but the diversity of animal anatomy makes this assumption limiting. Different animals require different landmarks, connections, and skeletal representations. We introduce open-schema skeleton construction, a task in which the anatomical skeleton itself must be inferred from a single image, including which landmarks are applicable, how they connect, where they lie, and whether their locations can be reliably established. We propose OSKA, a training-free agentic framework that leverages the anatomical knowledge of vision-language models (VLMs) to construct image-specific skeletons. Rather than predicting the entire skeleton at once, OSKA first identifies anatomical parts and their connections, then progressively grounds individual landmarks using local visual evidence and previously established structure, withholding coordinates that the image does not support. We further introduce VerteSkel, an expert-adjudicated benchmark spanning 100 vertebrate species across ten body plans. Our experiments reveal that directly prompting a frontier VLM frequently fails to localize anatomical joints, even when their identities are provided. Without a predefined landmark schema, OSKA achieves 58.7% joint coverage, compared with 47.2% for direct prediction using the same VLM and 57.9% for individual annotators scored against the adjudicated reference. With the reference landmark inventory provided, OSKA improves joint coverage from 48.4% to 61.2%. Project website: this https URL

---


### 235. [SELFPro: Single Image to Editable Element-Level Facade Programs](https://arxiv.org/abs/2612.25137)

**<font color=#1a73e8>作者：</font>** Jiyeon Han, Hiroo Maruyama, Lang Sheng Yun 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present SELFPro, an inverse procedural modeling method that recovers an editable facade program from a single image, capturing both the global layout and the detailed structure of individual elements.
Unlike prior approaches limited to predefined assets or restricted parametric forms, SELFPro introduces a hierarchical representation combining facade-level layouts with element-level domain-specific languages (DSLs) for expressive modeling of complex window, balcony, and oriel forms.
To recover this representation, SELFPro combines automatic structural type identification with specialized inference schemes for different facade elements, leveraging architectural repetition and symmetry. By associating repeated instances with shared parametric programs, our method enables fine-grained and consistent editing of facade elements alongside global structural modifications.
Compared with a prior parametric baseline, our method offers greater expressiveness and improved structure recovery. Against the frontier model GPT-6 Astra Light, SELFPro places facade elements comparably and recovers window pane structure more accurately, while producing programs that need far fewer changes per edit, at about one-ninth the runtime.

---


### 236. [ReSight: Agentic Tracking for Referring Video Object Segmentation](https://arxiv.org/abs/2612.25148)

**<font color=#1a73e8>作者：</font>** Ardalan Aryashad, Parsa Razmara, Tina Khezresmaeilzadeh 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Referring video object segmentation aims to segment and follow the object described by a sentence throughout a video. A tracker must preserve the target's identity through motion, disappearance, and interactions with similar objects, since a mistaken association can persist across many frames. We present a training-free agentic framework that equips a multimodal large language model with tools to look, track, and reconsider. The agent combines visual inspection, point-based mask editing, track propagation, and editable written memory to follow the original referring expression. Current predictions and a short visual history inform its decisions, while its notes record observations, uncertainty, and plans for subsequent checks. It can review a corrected mask, reconsider its target choice, mark the target as absent, and choose when to inspect again. The tracker produces a mask for every frame between inspections. During inference, the agent uses only current and past observations, receives no annotations, and cannot revise predictions already emitted. Unlike approaches that select evidence from the complete video before answering, our framework allows the agent to reconsider its track as the video unfolds. We evaluate the framework on ReasonVOS, MeViS, and Long-RVOS. The framework achieves 79.6% J&F on ReasonVOS, 88.1% on MeViS, and 77.1% on Long-RVOS. In a controlled study on a set of ReasonVOS videos with Qwen3-VL-8B, later decisions yield an absolute J&F gain of 7.5 percentage points over propagating the same initial selection without further intervention. This result highlights the value of revisiting target identity and acting on new visual evidence throughout a video.

---


## ⚠️ 待复核论文

> 以下论文保留内部待复核标记，并统一放在大模型章节末尾。

### 237. [Render, Retrieve, Refine: Test-Time Evolution for Structured Visual Generation](https://arxiv.org/abs/2612.23069)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Kaijie Chen, Chengxiao Dai, Huiyi Chen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating structured knowledge images, including graphs, charts, and tables in which every node, edge, and axis must be correct, requires hop-level structural grounding that one-shot text-to-image (T2I) models and fixed agentic workflows do not reliably provide. The agentic setting further asks a system to accumulate reusable experience across test-time episodes and to allocate its multi-round inference budget in proportion to task difficulty, yet existing benchmarks evaluate only one-shot quality, and similarity-only skill retrieval tends to collapse to redundant patterns under long-horizon reuse. We propose EvoCanvas, a planner-executor framework whose planner dynamically constructs and refines an image-generation workflow from the query, a retrieved reference skill, and verifier feedback, while the executor carries out the resulting generation and editing steps. At its core, Pareto-aware Reference Skill Retrieval selects non-dominated skills along novelty and utility-induced local competitiveness, and then ranks them by task similarity, which reduces redundant retrieval and retrieval collapse as the skill pool grows across episodes. To evaluate this setting, we introduce VisHop, which spans three structure types, seven subject domains, and multi-hop difficulty, and we assess systems along four complementary axes: hop-level Accuracy, PickScore, episodic AUC (E-AUC) for test-time improvement, and normalized inference cost (NIC). Among open-source and agentic baselines, EvoCanvas reaches the best average Accuracy of 0.59 and E-AUC of 0.61 on VisHop while sitting on the cost-performance Pareto front.

---


### 238. [Deep Latent State Propagation for Autoregressive Transformers](https://arxiv.org/abs/2612.23076)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Tobias Kerner  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We introduce Deep Latent State Propagation (DLSP), a doubled-width Prelude-Core-Coda autoregressive Transformer that passes a continuous latent state directly from near the output of one token to near the input of the next alongside causal self-attention. To train DLSP without distorting its sequential forward trajectory, we compare a parallel W-term Neumann backward solver (Neumann-4) and a batched exact reverse-time BPTT baseline (Reverse-BPTT) against an identical stateless control (NoState) across 35M and 125M models trained on 20B tokens. Carrying a latent state lowers pretraining perplexity by 10.5%-12.4%, carries that gain through instruction tuning, and improves 125M zero-shot accuracy by up to +1.28 pp at no additional per-token decode compute, at the cost of slower prompt prefill and per-step training. During initial constant-LR pretraining, higher token efficiency offsets solver overhead, requiring 13% fewer total training FLOPs to match NoState's Stage-0 loss and reaching wall-clock parity at 125M on RTX 5090 runs (1.04x projected on RTX 4090). Compared to exact Reverse-BPTT, Neumann-4 matches validation loss while running over 2x faster per full-context step (1.7x-1.9x end-to-end on packed runs) with less than half the peak memory. At inference, zero-retraining parallel Picard iteration accelerates single-prompt prefill by up to 20x. Finally, we discuss the alignment-monitoring risk posed by carrying continuous latent states across tokens outside the discrete text stream.

---


### 239. [Decoupling Sequence Reading from Target-Selective Latent Recurrence via Asymmetric Two-Sweep Modelin](https://arxiv.org/abs/2612.23081)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Keqin Xie  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Standard autoregressive models tie context reading and target computation in one uniform stack, forcing memory/compute to scale symmetrically over long histories and prediction frontiers. Homogeneous looped Transformers relax fixed depth via weight reuse but repeat full-sequence passes and overwrite shared residual workspace. We introduce Asymmetric Two-Sweep Architecture (ATSA), a backbone-agnostic paradigm separating linear-time reading and exclusive prefix maintenance from target-selective latent refinement. Pass 1 processes all N tokens once via a linear-time recurrent encoder, a dense latent sweep over a shared procedure library, and exclusive FP32 prefix memory; Pass 2 gathers only M<<N targets and re-executes same procedure weights conditioned on prefix memory plus Pass-2-only sparse Mixture-of-Experts bank. We prove a bfloat16 stagnation bound requiring FP32 prefix-memory accumulation, and show convexly pooled shared-weight multi-workspace branches incur collinear terminal gradients; a collapse confirmed empirically (W=3 cosine similarity 0.99895). In matched 124M from-scratch study (1.0B FineWeb-Edu tokens), ATSA outperforms modernized Transformer by 1.67 FineWeb-Edu PPL, 2.74 WikiText-103 PPL, 4.31 PPL on 2x length extrapolation, and +2.4 pp on LAMBADA while tracking identical 3:1 single-pass hybrid within 0.19 PPL at fewer parameters (Sweep 2 contributing -9.62 PPL). At 0.88B scale, Sweep-2-only MoE shows growing causal reliance under Experts-Off interventions; post-RL verifiable accuracy doubles (6.0% to 13.4%) with 75.0% unseen-harness agentic transfer; Two-Sweep Jacobian Lens demonstrates 93.5%-100.0% cross-sweep causal edit survival (vs. 18.7% in homogeneous loops) while diagnosing why memory gain alpha=0.1 caps prefix-slot amplitude. Exact streaming primitives sustain zero-offload 256K-token training and 5.44x-5.67x faster margin-verified decoding on one 16 GiB GPU.

---


### 240. [Understanding External Input Surfaces in Agentic Systems: A Taint-Guided Study of OpenClaw](https://arxiv.org/abs/2612.23098)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Chijin Zhou, Quan Zhang, Gwihwan Go 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Agentic systems are reshaping human-computer interaction by allowing users to specify goals in natural language while the system plans and acts across tools, applications, and resources. As such systems gain real privileges, they correspondingly introduce real security risks. Prior work has studied threats such as prompt injection, tool misuse, and excessive agency, and has explored defenses such as access control and execution isolation. However, much of this understanding remains centered on interaction boundaries, leaving underexplored how untrusted external inputs are incorporated and become effective inside real agentic software. In this paper, we take OpenClaw as a representative agentic system and study external-input risk by tracing how externally controlled or externally influenced data reaches agent-relevant semantic sinks in a real implementation. We design a taint-guided workflow that identifies semantic sink classes for agent execution, recovers source-to-sink paths with customized interprocedural taint analysis, and traces how discovered surfaces are exercised during real runs. Our study shows that OpenClaw exposes a broader set of external input surfaces than a prompt-centric view would suggest, that these surfaces contribute unevenly during execution, and that risk-relevant paths and protection coverage are unevenly distributed. More broadly, by showing how untrusted inputs propagate through concrete software paths before shaping model-visible context, runtime state, or execution control, our results highlight the need for an implementation-grounded, software-engineering perspective on agent security.

---


### 241. [Multimodal Foundation Models for Natural Hazard Monitoring and Forecasting: Methods, Benchmarks, and Perspectives](https://arxiv.org/abs/2612.23292)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Qingsong Xu, Yao Li, Jonathan L. Bamber 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> As climate change intensifies and human exposure expands, effective monitoring and forecasting of natural hazards are increasingly important for disaster risk reduction. Yet monitoring and forecasting have largely developed as separate research streams: monitoring focuses on extracting observed hazard states from Earth observation (EO) data, whereas forecasting seeks to predict their subsequent spatiotemporal evolution. This fragmentation limits systematic comparison across hazards and modelling paradigms and constrains the development of multimodal foundation models. Here, we introduce HazardX, a unified framework for multimodal foundation models in natural hazard monitoring and forecasting. Specifically, HazardX-Monitoring reviews representative monitoring datasets and methods and organizes heterogeneous spatial, spectral, temporal, and cross-sensor EO information within a common multimodal representation paradigm. HazardX-Forecasting reviews natural hazard forecasting datasets and modelling approaches and establishes a multimodal spatiotemporal formulation that integrates evolving hazard states and dynamic forcings with static environmental attributes. HazardX-Bench independently evaluates monitoring and forecasting capabilities across floods, landslides, and wildfires, benchmarking 20 methods on six monitoring datasets and 11 methods on four forecasting datasets. The results show that no single architecture or model scale is consistently optimal; performance instead depends on hazard characteristics, sensing configuration, temporal context, pretraining domain, and downstream adaptation. These findings motivate HazardX-Agent as a perspective on modular hazard intelligence, in which multimodal foundation models serve as reusable components for integrated monitoring, forecasting, and decision support. The HazardX community is publicly available at this https URL.

---


### 242. [Agreement in Disagreement: Probing Consensus Across Vision Foundation Model Paradigms and Tasks](https://arxiv.org/abs/2612.23452)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Chinedu Nwoye, Alejandra Perez, Anita Rau 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When five vision foundation models spanning four training objectives (masked reconstruction, language alignment, contrastive self-distillation, joint-embedding prediction) look at the same image, do they see the same thing? We study this question across eight benchmarks, six experimental conditions, and over 680 controlled probe-training runs (each averaged over four seeds), arriving at three findings that challenge common assumptions. First, inter-model agreement is not a continuous quantity: it is binary-gated by training paradigm. DINOv2-B and DINOv2-L share CKA$\,\approx\,$1.00 despite a $3.5\times$ parameter gap, while cross-paradigm pairs fall to 0.05. An exhaustive pairwise analysis (all 10 pairs, 4 datasets) confirms that same-paradigm pairs \emph{always} reduce ensemble accuracy, while cross-paradigm pairs almost always improve it (35/36 positive, $p = 1.1\!\times\!10^{-5}$), closing a 16\,pp gap on CIFAR-100. Second, inter-FM disagreement reliably indexes sample difficulty ($\rho$ up to $-0.48$), yet difficulty-based selection, including EL2N and forgetting scores, fails catastrophically at low label budgets (EL2N: 33.6% vs. random 73.7% on CIFAR-100 at 10% labels): label efficiency turns out to be a coverage problem, not a difficulty problem. Third, image-level FM agreement cannot detect spatial annotation errors (AUROC$\,\approx\,$0.50 across four segmentation datasets), and neither can Confident Learning, because global pooling discards the spatial resolution that boundary errors require. These findings yield concrete guidelines: select ensemble members by paradigm diversity, label samples by geometric coverage, and audit spatial annotations at the patch level.

---


### 243. [A Gated MLP Is a Mixture of Rank-1 Experts](https://arxiv.org/abs/2612.23584)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Brandon Hsu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We show that gated MLPs and mixture-of-experts (MoE) layers, two standard components of modern AI models, are more closely related than commonly recognized. In fact, a gated MLP is a special case of an MoE layer. To be precise, a gated MLP of hidden width $m$ is functionally equivalent to an MoE with $m$ rank-$1$ experts whose router uses the same gating function as the gated MLP. This equivalence holds for any activation function and with top-$k$ routing. Conversely, an MoE whose experts are gated MLPs can be computed with a single wide gated MLP and a router. In practice, the difference between gated MLPs and MoE layers is therefore a matter of design: how expressive to make each expert and how sparse to make the gating function.

---


### 244. [Biomedical AI Agent Efficiency: Benchmarking and Improvement with TraceCoach](https://arxiv.org/abs/2612.23640)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Zheren Zhu, Kento Tokuyama, Alisha Saboowala 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Biomedical AI agents solve research tasks through iterative reasoning, retrieval, tool use, and code execution, yet evaluation typically emphasizes final-answer accuracy rather than end-to-end resource use. We instrument the open-source Biomni framework and serialize visible trajectories as normalized, step-aligned traces of outcomes, tokens, rounds, model-call and execution time, and tool activity. We benchmark four reasoning-model conditions on Biomni Eval1-100 and CompBioBench-100. Eval1 accuracy ranges from 62% to 68% despite a 17-fold difference in mean main-model tokens, while CompBioBench shows wider variation in accuracy (39-78%), completion, and long-running execution. Trace analysis further shows that costly and incomplete trajectories account for a disproportionate share of resource use and differ in their execution mechanisms across task regimes. We also introduce TraceCoach, which derives reusable efficiency guidance from paired development traces for a frozen target model. TraceCoach shows the clearest resource reductions on Eval1-100, where it reduced main-model tokens by 31.8% with essentially unchanged accuracy (62% to 63%); on held-out CompBioBench, resource-use changes were favorable in point estimate but most intervals included zero, and accuracy differences in both evaluations were within statistical uncertainty. These results support trajectory-level resource accounting as a framework for evaluating and improving biomedical AI agent efficiency.

---


### 245. [R2E: Reaction-Grounded Catalytic Specifications for All-Atom Enzyme Co-Design](https://arxiv.org/abs/2612.23698)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Qiaochu Xing, Hanqi Feng, Peng Qiu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reaction-to-enzyme design requires translating reaction knowledge into coordinated protein sequence and all-atom structure. We introduce R2E, a reaction-grounded co-design framework whose flow-matching model, R2E-Flow, jointly generates sequence, backbone, and side chains under explicit catalytic specifications. Agent-RAG compiles reaction mechanisms, three-dimensional intermediates, and retrieved evidence into catalytic roles, functional-atom contacts, geometric windows, and provenance. R2E-Flow encodes these requirements as structured conditioning and is trained with direct functional-atom supervision through a frozen all-atom decoder. R2E checks, refines, and ranks candidates using the same contacts, each traceable to its supporting evidence. With the generator held fixed, scrambling atom-role assignments disrupts the intended general-base contact. Under matched sampling, independent refolding of the generated sequences shows a decrease in median histidine Ca-RMSD from 1.30 to 0.76 Angstrom after adaptation. In the chloramphenicol acetyltransferase (CAT) case, test-time refinement raises joint catalytic-contact satisfaction from 16% to 84%, measured after restraint release. Across CAT and AadA, the same framework identifies and corrects geometric deviations in opposite directions using specifications constructed without the target structures.

---


### 246. [Saturn: the frontier time-series foundation model for physical systems](https://arxiv.org/abs/2612.23735)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Riccardo Maggioni, Pratik Jawahar, Jonas Petersen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> No source on Earth produces more data than factories, 10,000 times more than all daily YouTube uploads combined, recorded to answer three important questions from a physical system: which operational regime it is in, whether it is drifting from nominal operation, and whether an event is coming. Most time-series benchmarks score value forecasting, rewarding statistical extrapolation suited to finance, retail, and web traffic rather than capturing the real physical dynamics that govern manufacturing, robotics, and energy infrastructure. A few others cover these three questions, but always one at a time, never together.
The CAFE benchmark presented in this work closes this gap. Across sensor traces from 46 existing public datasets, a model's frozen representation is judged on how well it encodes the system dynamics needed to answer all three questions.
Existing time-series foundation models do not learn better state representation for physical systems with scale, as those trained on hundreds of billions of observations lose to others a fraction of their size on CAFE. They spend their capacity reproducing the raw waveform rather than the dynamics that generate it. Saturn is built to learn a compact yet complete representation of the physical system. In latent space, it predicts one time-stretched copy of a window from the other, given the stretch between them, so the representation must carry that information, which is how fast the machine is running, while a contrastive term prevents collapse. Pretrained solely on synthetic data, Saturn-10M and Saturn-20M take the two highest Elo ratings on CAFE with up to 30 times fewer parameters than leading forecasters, a first step toward one model for all physical systems.

---


### 247. [A multi-sequence MRI foundation model for rectal cancer assessment](https://arxiv.org/abs/2612.23765)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Jia Yu, Qiong Ma, Liheng Liu 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Rectal magnetic resonance imaging (MRI) guides rectal cancer management, yet qualitative interpretation suffers from inter-observer variability, while existing models remain task-specific or lack staging specificity. Here we present RectalFM, a disease-focused vision--language foundation model pretrained on 21,626 routine rectal MRI examinations and reports using hierarchical multi-sequence aggregation, multimodal supervision and random sequence dropout. Across 1,646 patients spanning internal, six external and prospective cohorts, frozen RectalFM outperformed generalist foundation models and fine-tuned vision transformers on 13 tumour-characterization tasks, achieving macro-averaged AUROCs of 0.775 internally, 0.713 externally and 0.804 prospectively. The same representations improved post-treatment complete response prediction alongside clinical covariates (AUROC, 0.740), enabled recurrence-risk stratification from pretreatment MRI and increased mean pathological staging accuracy across six radiologists from 75.1% to 82.5%. With 5% of training labels, frozen RectalFM outperformed all full-data comparators in mean classification AUROC, while sequence dropout reduced AUROC loss from isolated absence of diffusion-weighted imaging by 75.6%. Together, these findings establish disease-focused pretraining on routine clinical archives as a practical path towards generalizable medical imaging AI.

---


### 248. [CineMuse: Learning Cinematic Language from References for Multi-Shot Video Creation](https://arxiv.org/abs/2612.23824)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Chubin Chen, Yang Jin, Kaixing Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cinematic multi-shot video generation requires both holistic control over cinematic language and versatile support for diverse creation modes. Existing methods largely rely on textual prompts or condition-specific modules, making it difficult to convey complex directorial intent and flexibly accommodate partially observed footage. To address these limitations, we introduce CineMuse, a unified framework for reference-guided multi-shot video creation. CineMuse leverages in-context learning through a Mixture-of-Transformers (MoT) architecture, where reference and target video streams interact via contextual attention to infer the reference's cinematography and narrative pacing for the target screenplay. To further support flexible creation, we propose frame-wise flow timestep conditioning, which independently manages per-frame noise levels according to assigned flow timesteps, seamlessly integrating target observations at arbitrary temporal positions. Extensive experiments demonstrate that CineMuse outperforms existing methods in cinematography adherence, narrative pacing alignment and visual quality, providing a unified solution for versatile multi-shot creation modes.

---


### 249. [NERVE: Noise-Variability-Robust EEG Foundation Model with Soft Electrode-Cortical Interactions](https://arxiv.org/abs/2612.23873)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Hyunwoo Seo, Byeongyeon So, Jiwon Kim 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Electroencephalography (EEG) is central to brain-computer interfaces (BCIs) and many clinical applications, measuring electrical brain activity. Recently, EEG foundation models have gained attention as task-agnostic, universal representation learners, addressing heterogeneity across tasks and datasets. However, prior work largely focuses on handling signals with diverse formats and often overlooks signal acquisition challenges, including low signal-to-noise ratios (SNR), high variability across samples, and spatial dependencies arising from electrode placement and latent cortical interactions, which can degrade generalization in real-world setting. To address these challenges, we propose NERVE, a novel noise-variability-robust EEG foundation model with soft electrode-cortical interactions. Specifically, a noise-robust neural tokenizer is trained through temporal-spectral reconstruction from noise-augmented inputs, learning discrete EEG tokens that are resilient to noise with high-level semantic information. Then, NERVE is pre-trained to predict the neural codes of masked EEG patches, integrated with a variability-robust objective that promotes uniform EEG representations. To capture acquisition-induced electrode-cortical spatial dependencies, we introduce an electrode-cortical-routing transformer that models electrode interactions through latent cortical groups. NERVE achieves competitive performance across diverse BCI tasks, improves robustness to noise and variability, and shows measurable gains on a real-world consumer-grade EEG benchmark compared with existing EEG foundation models.

---


### 250. [MIND-EEG: Scaling EEG Foundation Models with 800k Hours of Heterogeneous Data](https://arxiv.org/abs/2612.24072)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Zhige Chen, Zehao Liu, Chengxuan Qin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Whether electroencephalography (EEG) foundation models (FMs) improve consistently with increasing pretraining data and model capacity remains an open question. Recent benchmarks support the benefits of data scaling but reveal no consistent relationship between parameter count and downstream performance across existing models. Here, we introduce MIND-EEG, a topography-aware EEG FM, and demonstrate favorable scaling along both dimensions. We pretrain MIND-EEG on approximately 800,000 hours of heterogeneous EEG data from 353 datasets, constituting, to our knowledge, the largest reported multi-domain pretraining corpus for a general-purpose EEG FM. Across 20 downstream datasets and 20 comparison models, MIND-EEG achieves the highest performance of both cross-subject and within-subject evaluations. Scaling experiments reveal that increasing pretraining data from 56k to 800k hours improves cross-subject balanced accuracy by 3.5\%, while increasing model capacity from 18M to 108M parameters improves balanced accuracy by 5.1\%. These gains demonstrate that both larger pretraining datasets and greater model capacity can strengthen downstream generalization. Together, our findings establish large-scale heterogeneous pretraining as an effective approach to EEG representation learning and provide empirical support for further scaling EEG FMs. We will release the code and pretrained checkpoints to support reproducible evaluation and further investigation of EEG scaling at this https URL.

---


> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-264](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
