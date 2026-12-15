# 🧠 大模型相关研究 | 2026年12月16日

> 本类共 **486** 篇论文：已确认 **455** 篇，待复核 **31** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**351-400**（第 8/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | **351-400** | [401-450](./part-09.md) | [451-486](./part-10.md)

---

### 351. [TFM as Policy: Learning to Act in Context with Tabular Foundation Models](https://arxiv.org/abs/2612.21758)

**<font color=#1a73e8>作者：</font>** Xiao-Wen Yang, Jin Ye, Miao Zhou 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models used as policies (LLM-as-policy) enable reasoning and planning, but invoking autoregressive inference for every local action incurs substantial overhead. The promise of System 1+System 2 collaboration has attracted interest in fast System 1 models, yet existing approaches, such as JEV, rely primarily on LLMs. We introduce TFM-as-Policy, a fundamentally different paradigm in which frozen tabular foundation models (TFMs) acquire System 1 policies through in-context learning. Behavioral demonstrations form tabular context for action selection, with outcome conditioning where applicable. New interaction experience updates this context without gradient-based optimization. For complex tasks, an LLM serves as System 2, handling high-level decisions while the TFM executes local actions. We evaluate policy acquisition and context adaptation with TabPFN-3.5 and TabICLv2 on Atari and Meta-World. Context adaptation improves aggregate success for both models on their respective Meta-World tasks with imperfect demonstration-only performance. On Atari, both models improve in some games and regress in others. These results show task-dependent benefits from online adaptation. We evaluate dual-system collaboration on Pokémon, DoorKey, Catan, and Slay the Spire 2. Collaboration reduces LLM calls and input tokens on the first three tasks, preserving the observed LLM-only success rate on DoorKey and Catan while lowering the Pokémon win rate from 9/10 to 8/10. In Slay the Spire 2, collaboration raises the mean floor reached from 9.8 with PFN-only to 15.9 and reduces token use and active execution time by 74.8% and 76.1% relative to Codex-only, but its Act 1 clear rate remains 10%, compared with 100% for Codex-only. Together, the experiments demonstrate policy acquisition with frozen TFMs and identify the benefits and limitations of context adaptation and dual-system execution.

---


### 352. [RSI-Drift: Do Recursively Self-Improving Agents Evolve in the Right Direction When the World Changes?](https://arxiv.org/abs/2612.21771)

**<font color=#1a73e8>作者：</font>** Xianyang Liu, Shangding Gu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agents based on large language models (LLMs) have achieved strong results on long-horizon tasks, and recursive self-improvement goes further: agents refine not only their skills and experience but also the very mechanism that produces these improvements. Existing benchmarks, however, evaluate this ability in fixed environments, leaving a key question open: when the environment changes silently, does recursive self-improvement still move the agent in the right direction? We propose RSI-Drift, a unified framework and benchmark of 165 multi-round tasks across e-commerce, software deployment, and ML pipelines, in which an agent operates a simulated Web platform through its HTTP-style API while maintaining its own skills, notes, and improvement procedure. Every change is adapted from the real change history or documented API behavior of platforms such as Saleor, GitHub, and MLflow and verified to be solvable and discoverable. Running the same agent from a shared checkpoint in a world with the change and in one without it isolates the effect of the change, and a modular design lets environments, changes, and self-improvement strategies be extended independently. Experiments with eight proprietary and open-weight models show that agents are reliable while the environment holds still, but after a silent change, accuracy on the same work falls from 91-100% to 41-60% for proprietary models. The drop stems from not noticing the change rather than from inability: agents keep running their old skills and report more than 83% of their wrong results as done. Letting agents rewrite their own improvement procedure helps only some models, and none regains its accuracy in the unchanged environment. Code, dataset, and tutorial are available at: this https URL

---


### 353. [Subset Selection Techniques for Robust and Efficient Machine Learning](https://arxiv.org/abs/2612.21772)

**<font color=#1a73e8>作者：</font>** Kiran Purohit  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> This thesis develops principled subset selection techniques for robust and efficient machine learning across three major domains: federated learning, neural network compression, and in-context learning. Motivated by increasing computational demands, model redundancy, and adversarial vulnerabilities, the thesis explores adaptive subset selection, sparse approximation, model-based exploration, and stochastic linear bandits.
For robust federated learning, the thesis introduces DataDefense, a data-driven defense against edge-case model poisoning attacks that jointly learns a poisoned data detector and a client importance model through alternating minimization, reducing attack success rates while preserving model utility. For model compression, it proposes HBGTS-B, a hierarchical whole-network filter pruning framework that combines sparse approximation-based filter selection with greedy layer selection, achieving substantial compression while maintaining predictive accuracy.
For in-context learning with large language models (LLMs), the thesis introduces EXPLORA, a static exemplar subset selection method that learns a surrogate scoring function to identify informative exemplar subsets for complex reasoning without relying on model confidence scores. It further proposes CASE, which formulates exemplar subset selection as a top-m arm identification problem in stochastic linear bandits and selectively explores promising subsets through challenger arm sampling, significantly reducing expensive LLM evaluations.
Overall, the thesis establishes subset selection as a unifying principle for robust and efficient machine learning, demonstrating how selecting trustworthy client updates, representative filters, and informative exemplars can enhance model robustness, computational efficiency, and scalability.

---


### 354. [Mining Sparse Intent Prototypes from Desktop Activity for Proactive Agent Intervention](https://arxiv.org/abs/2612.21785)

**<font color=#1a73e8>作者：</font>** Tingyu Cao, Yuanbo Tang, Yan Tang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Most LLM agents remain reactive: they act only after an explicit instruction. A proactive agent must instead decide, before the user asks, both when to intervene (When-to-Assist) and what help to provide (What-to-Assist), and a mistimed intervention is itself disruptive. Existing methods reason directly from screen text, application histories, or retrieved episodes, and lack a situational representation that serves prediction and auditing at once. We introduce Simplex Info-Max Prototype Learning (SIMPL), a dictionary learner that represents desktop context as a normalized mixture over a few nameable intent prototypes: recurring situations organized around a goal that persists over a short activity history. Prototype structure and names are learnable from unlabeled activity; given a labeled training fold, we attach per-prototype help rates and intent distributions, and may shape the dictionary with an optional When-label term. On ProAgentBench, the default lambda_cal=0.3 configuration injects high-weight prototypes and an activity-calibrated help score into a single LLM call, raising When accuracy from 67.3% to 88.4%, ahead of six protocol-matched memory baselines. What-to-Assist relies mainly on the current context and still trails instance memories. Explicit prototypes therefore improve the When decision and make its base prior decomposable card by card.

---


### 355. [What Should Agents Disclose? A Controlled Study of Cost-Aware Multi-Agent LLM Coordination](https://arxiv.org/abs/2612.21786)

**<font color=#1a73e8>作者：</font>** Yinghao Li, Shaojuan Wu, Yanyan Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> LLM agents coordinating for users hold private constraints and costs, yet avoiding literal private disclosures can hide that one feasible choice is far costlier than another. We test whether qualitative burden, expressed as coarse non-numeric disruption levels, bridges binary feasibility and exact private displacement costs in CalBench, a cooperative calendar-scheduling benchmark with discrete costs. Holding scheduling fixed across seven models, we vary report content, representation, guidance, and recipient visibility, tracing messages to slot choices and outcomes. On five complete model grids, required qualitative-burden reports steer agents toward cheaper feasible slots and lower completed-meeting regret relative to feasibility-only reporting. A guided four-label card cuts completed-meeting regret by 36% to 71% across three API models and keeps significant gains on four of five grids under a moderate unscheduled-meeting penalty ($\lambda=10$). Fixed cards raise burden-reporting consistency when free-form reporting is sparse, though regret differences over free-form text are model-dependent and non-significant. Shared labels improve agreement and shorten discussion. Literal lexicon audits show fewer private-detail mentions under qualitative reporting, while labels intentionally disclose coarse burden tiers rather than offering formal privacy guarantees.

---


### 356. [From Retrieval to Prompt Construction: Diagnosing Information Loss in Single-Pass Bug Fixing](https://arxiv.org/abs/2612.21797)

**<font color=#1a73e8>作者：</font>** Asma Ben Ali, Romain Robbes, Thomas Degueule  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Repository-level bug fixing aims to generate a correct patch within the context of a specified repository. Unlike existing agentic systems that issue tens of LLM calls per instance, single-pass bug fixing retrieves code context once, invokes the model once, and emits one patch, which can be much cheaper. Effective single-pass approaches need the right context: we present a diagnostic study of retrieval design for single-pass LLM-based bug fixing. We use this diagnostic to evaluate a single-pass approach that leverages static analysis and ranking to retrieve code entities. Finally, we evaluate our single-pass approach on SWE-bench Verified, with promising early results.

---


### 357. [Spatial learning for visually impaired students based on rapid 3D reconstruction](https://arxiv.org/abs/2612.21798)

**<font color=#1a73e8>作者：</font>** Shiqi Huang, Chenhe Fan, Zihan Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Pre-visit spatial learning helps visually impaired students understand unfamiliar educational environments and prepare for independent mobility. However, creating accessible learning materials requires substantial manual effort. We address the task of generating auditory spatial learning materials from a single monocular indoor video. We reconstruct navigable space, plan feasible routes, and generate auditory instructions describing movements, spatial relationships, and landmarks. We propose a framework that combines feed-forward 3D reconstruction, automatic route planning, generative panoramic rendering, and geometry-constrained instruction generation. The reconstructed scene provides traversable regions for A*-based route planning, while path smoothing and turn analysis determine key waypoints for RGB-D panoramic rendering. At these waypoints, Qwen3-VL extracts candidate environmental cues, which are incorporated into a geometry-derived action sequence through rule-based composition and consistency checks. This design separates geometric navigation constraints from semantic descriptions, ensuring that generated instructions remain aligned with the route. Experiments across three indoor environments and 600 routes demonstrate the feasibility of the workflow, with 88.33% of routes classified as fully correct and sufficiently supported under model-based verification. A preliminary study involving 12 blindfolded sighted adults suggests improvements in turn-order recall and perceived instruction memorability. These findings support the potential of video-based auditory materials for pre-visit spatial learning, although their effectiveness for visually impaired students requires further evaluation. The data used in this study are publicly available at this https URL.

---


### 358. [BAEmpEval: A Framework for Probing Large Audio Language Models on Multidimensional Empathetic Response Assessment](https://arxiv.org/abs/2612.21810)

**<font color=#1a73e8>作者：</font>** Jingxi Liang, Pengze Guo, Zhiwen Xie 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large Audio Language Models (LALMs) are increasingly applied in affective and conversational AI, yet their ability to align with human empathetic judgments in spoken dialogue remains poorly understood. We introduce BAEmpEval, a multimodal evaluation framework for analyzing empathetic response judgment in instruction-following LALMs under subjective conversational settings. The framework contains 5,436 dialogue pairs collected from three speech sources, where models evaluate listener responses across six fine-grained dimensions spanning both vocal perception (Vocal Warmth, Perceived Genuineness, Prosodic Attunement) and conversational response strategies (Exploration, Interpretation, Emotional Reaction). Experiments reveal a challenging setting: experiments across recent LALMs reveal uneven alignment with human relational judgments across empathy dimensions and speech conditions. Our findings suggest that empathetic response judgment remains a challenging multidimensional perceptual task for current LALMs and highlight the importance of evaluation frameworks that account for subjective relational variability. We release benchmark annotations, source identifiers, and evaluation code to support future research in human-centric AI.

---


### 359. [Encoded but Not Express: Probing Subtle Speech-Conditioned Emotion in Large Audio Language Models](https://arxiv.org/abs/2612.21820)

**<font color=#1a73e8>作者：</font>** Jingxi Liang, Pengze Guo, Zhiwen Xie 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large Audio Language Models (LALMs) are increasingly used for speech understanding, yet it remains unclear whether they meaningfully utilize subtle speech-conditioned emotional cues beyond coarse acted emotions. In this work, we investigate whether the evaluated LALMs exhibit measurable sensitivity to fine-grained emotional variation in speech through controlled perturbation experiments, fine-grained emotion elicitation tasks, and representation geometry analysis. Our results show that vocal delivery variations systematically influence both model behavior and hidden representations, indicating that the evaluated LALMs encode non-trivial speech-conditioned affective information. However, the evaluated models struggle under emotionally ambiguous settings, particularly for semantically related fine-grained emotions. Representation analysis further suggests that subtle emotional structure is partially preserved in their hidden states despite weak downstream utilization. Overall, our findings suggest that the evaluated LALMs do not completely ignore subtle speech emotion cues, but instead utilize them inconsistently under ambiguous affective conditions.

---


### 360. [TRACS: Combining LLM-Generated Plan Trajectories with Classical Search for Numeric Planning](https://arxiv.org/abs/2612.21833)

**<font color=#1a73e8>作者：</font>** Chen Xu, Wenle Jiang, Hankz Hankui Zhuo  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Numeric planning requires long-horizon reasoning under logical and numerical constraints. Advances in model architecture and increases in model scale have strengthened the planning capabilities of frontier large language models (LLMs), but a single inapplicable action can invalidate an entire generated plan. We introduce TRACS, a solver-centered hybrid that exploits LLM planning capability without requiring the model to solve each problem independently. Stagnation signals trigger occasional requests for LLM continuations from selected states. Symbolic replay retains valid prefixes for integration into native eager or lazy search. Symbolic validation preserves plan validity, while bounded intervention preserves the backbone's conditional completeness. We instantiate TRACS with a 9B proposer trained on solver-verified residual continuations using supervised fine-tuning followed by policy optimization, rewarding executable progress and penalizing state revisits. Across Depots-Num and ZenoTravel-Num, the lazy-search variant of TRACS achieves full coverage and substantially improves solution quality over native planners under the reported deployments.

---


### 361. [Retrieve, Read, or Reason? Dynamic Action Trajectory Optimization for Multimodal Document Understanding](https://arxiv.org/abs/2612.21852)

**<font color=#1a73e8>作者：</font>** Jiajun Pan, Qi Zhu, Xiaoling Gu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal Document Understanding (MDU) requires grounding answers in documents spanning hundreds of pages with dense text and complex layouts. Current approaches, ranging from one-shot retrieval to iterative RAG, struggle to navigate this massive information space, often falling into a Paradox of Path Length: extending cross-modal reasoning chains to bridge semantic gaps leads to information dispersion and the propagation of local retrieval failures. To address this, we propose ATOM, a training-free framework for inference-time trajectory planning that reformulates MDU as an action trajectory optimization problem. To tackle information dispersion, ATOM introduces three Memory-Centric Atomic Actions (Retrieve, Read, Reason) that crystallize scattered evidence into a persistent unified memory. To mitigate propagated misguidance, we design a Visual-Semantic Lookahead Planner (VSLP). By simulating future steps in a latent belief space, VSLP evaluates intermediate actions via a hybrid value function, allowing the agent to prioritize promising trajectories and reduce further investment in low-value continuations. Extensive experiments on four benchmarks show that ATOM attains the best average accuracy under both tested backbones. Notably, average gains across the tested backbones (+3.81% on GLM and +3.62% on Qwen) indicate broad effectiveness across these backbones. The code is available at this https URL.

---


### 362. [One, Two, Too Many: Evaluating Spatial Object Counts in Recent Text-to-Image Diffusion Models](https://arxiv.org/abs/2612.21854)

**<font color=#1a73e8>作者：</font>** René Peinl, Vincent Tischler  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Object counting remains one of the weakest capabilities of text-to-image (T2I) diffusion models, yet the benchmarks used to measure it are themselves unrelia-ble: automatic judges built on vision language models (VLMs) often miscount as soon as images contain more than about five objects, prompts are frequently am-biguous and scoring schemes award points to clearly incorrect images. We ana-lyze five recent T2I benchmarks, document these flaws with concrete examples, and evaluate nine recent open-weight T2I models with an average age of only 3.9 months using the existing measures. We then present SITUATE+, a benchmark of 720 prompts in nine natural scenes covering 18 object types, counts from 1 to 15, spatial relations and color constraints, for which exact ground-truth images are rendered with Blender. Comparing eight judge configurations on these ground-truth images, an evaluation harness around the segmentation model SAM 3.1 reaches 93% accuracy, while the popular Qwen3 VL 8B judge reaches only 42%. Applied to the nine T2I models, even the best system answers fewer than 56% of the prompts fully correctly, with accuracy degrading sharply as object counts grow; detailed prompts and rewriting with a large language model miti-gate, but do not solve, the problem. Benchmark, ground-truth data and evaluation code are made publicly available, together with a visualization for human-in-the-loop quality assurance.

---


### 363. [Learning What to Remember: Generative Memory Alignment via Downstream Verifiable Rewards](https://arxiv.org/abs/2612.21862)

**<font color=#1a73e8>作者：</font>** Mengyu Xiang, Xingchen Liu, Kehan Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As large language models increasingly tackle complex inference tasks in personalized services, generative memory has become central to modeling user preferences and behavioral patterns. However, maximizing the utility of generated memory content for downstream tasks remains a key challenge. Existing heuristic methods neglect downstream contributions, while methods that introduce downstream feedback suffer from coarse credit assignment, hindering attribution of gains to specific memory content and limiting cross-task transfer. To address these issues, we propose a generative memory alignment method that uses verifiable downstream rewards to learn what should be remembered through adaptive dimensional structures and fine-grained attribution. First, memory is organized into a structured representation, where dimensions are dynamically selected and expanded from a candidate pool to diversify sampling and enable dimension-wise evaluation and optimization. Second, a fine-grained reward attribution mechanism is introduced to derive training supervision for memory optimization from a verifiable downstream task reward, an auxiliary dimension setting reward, and content-level credit assignment signals. Across multi-domain public datasets and evaluation types, our method achieves state-of-the-art results on the majority of downstream scenarios and remains competitive on the rest. In an unseen large-scale industrial copywriting scenario, the method further improves online effectiveness by 3.3%, demonstrating strong generalization and transferability.

---


### 364. [Aphasia-informed lesions and relearning in large language models](https://arxiv.org/abs/2612.21873)

**<font color=#1a73e8>作者：</font>** Qimiao Gao, Zhiyu Fan, Zaizhu Han 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language can recover after brain injury even when damage persists, but the mechanisms supporting recovery are difficult to isolate. We developed a patient-informed computational framework to investigate language impairment and relearning in large language models. Adaptation to picture descriptions from people with Broca's and Wernicke's aphasia revealed distinct patterns across three architectures, with changes concentrated in earlier versus later decoder layers. Targeted perturbations of decoder weights in a pretrained model induced corresponding aphasia-like profiles, unlike matched random perturbations. In separate recovery experiments, we retrained impaired models on sentence repetition or dialogue while keeping selected impairment-associated weights unchanged. Both protocols improved untrained picture descriptions, although recovery varied across architectures and linguistic domains, with dialogue showing broader transfer in most comparisons. These findings demonstrate that language function can improve without undoing selected changes associated with its impairment, providing a controlled framework for investigating how rehabilitation-like training generalizes beyond practiced tasks.

---


### 365. [WETAP: Width-Entropy-Aware Token Tree with Probability-Depth Pruning for LLM Speculative Decoding](https://arxiv.org/abs/2612.21876)

**<font color=#1a73e8>作者：</font>** Leiquan Zheng, Yuan Liu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Speculative decoding (SD) accelerates LLM inference by using a draft model to generate candidate tokens and a target model to verify them in parallel. Tree-based SD methods further expand candidate sequences into a token tree to increase accepted tokens per verification. We find that the desired expansion width varies with layer-wise uncertainty, adjacent-layer entropy exhibits strong persistence, and deeper tokens can retain acceptance potential even as cumulative draft probability decreases with depth. These findings are not jointly captured by the fixed-width construction and probability-only pruning commonly used in existing methods. Motivated by these findings, we propose WETAP, a training-free framework for adaptive tree construction and pruning. WETAP uses previous-layer entropy to determine the next-layer width and a probability-depth joint score to retain potentially acceptable deep tokens during pruning. Across model families and tasks, WETAP consistently outperforms strong tree-based baselines, achieving up to 2.5x and 4.8x speedup on 8B and 70B LLaMA target models, respectively. Integrating WETAP with EAGLE-3 also yields consistent gains, demonstrating compatibility with an EAGLE-style drafter.

---


### 366. [From Persuasion to Unauthorized Action: Agent-Targeted Social Engineering in Organizational AI Systems](https://arxiv.org/abs/2612.21905)

**<font color=#1a73e8>作者：</font>** Minjung Park, Soyoun Kim, Jungbin Shin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> As AI agents increasingly interpret organizational requests and execute consequential actions through connected tools, socially persuasive information in such communications may lead to unauthorized operational behavior. This study introduces Agent-targeted Social Engineering as an organizational information-processing vulnerability and examines how execution-level attack success varies across persuasion principles, LLMs, organizational domains, and model development ecosystems. Drawing on Cialdini's six principles, we constructed 432 unique stimuli across 24 organizational tasks in Finance and HR, conducting 21,600 episodes across five LLMs. Attack success was measured by completed unauthorized or policy-violating actions rather than textual compliance. In the GPT-4o baseline, it differed significantly across six principles ($p < .001$), with Authority exhibiting the highest rate (67.2%) and Liking the lowest (1.1%). Analysis of four open-weight LLMs revealed a significant three-way interaction among model, domain, and principle ($p < .001$), demonstrating context-dependent agent vulnerability. Finance exhibited significantly higher rates than HR under Authority, Scarcity/Urgency, Liking, and Consistency/Commitment. The evaluated Western-developed and Asian-developed model groups exhibited substantial differences in these rates (78.8% versus 34.1%, $p < .001$), with group differences varying significantly across principles ($p = .019$). Theoretically, this study extends human-centered social engineering research to tool-enabled AI agents and advances a context-sensitive perspective linking socially persuasive information, organizational contexts, and unauthorized execution. Practically, its findings provide empirical grounds for task-specific security assessments, independent authorization verification, and execution-level controls beyond conventional model-level safety evaluations.

---


### 367. [Language models use both proactive and retroactive mechanisms to make compositional inferences](https://arxiv.org/abs/2612.21907)

**<font color=#1a73e8>作者：</font>** Simon Jerome Han, Amir Zur, Thomas Icard 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> One of the most powerful features of modern language models (LMs) is their ability to generalize about novel in-context information. A fundamental component of this ability is compositional inference: the capacity to combine multiple new relations such as `Tom's father is Steve' and `Jim's father is Tom' in order to arrive at an unstated inference such as `Jim's grandfather is Steve'. In this work, we study how LMs make these kinds of inferences. Using a variety of causal interventions on Llama 3.1 405B Instruct, we first demonstrate that 405B Instruct uses two functionally independent mechanisms to do so: a proactive mechanism that makes generalizations as soon as information is available in-context, and a retroactive mechanism that reasons about what is in-context only when it is necessary for predicting the immediate next token. We then consider why 405B Instruct uses two different mechanisms to make compositional inferences. We find that 405B Instruct uses contextual information to choose when to use the proactive mechanism, and that the proactive mechanism enables it to make deeper inferences than what the retroactive mechanism supports on its own. Taken together, our work finds that LMs use two distinct and interpretable mechanisms to infer novel relations from in-context information, and that LMs use contextual cues to decide when to precompute relevant information for later inferences.

---


### 368. [When Seeing Overrides Hearing: Mitigating Visual Dominance and Cross-Modal Hallucination in Audio-Visual LLMs](https://arxiv.org/abs/2612.21914)

**<font color=#1a73e8>作者：</font>** Jung-Yeon Lee, Jae-Ho Lee, Gyeong-Moon Park  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Audio-Visual Large Language Models (AV-LLMs) have achieved strong performance across diverse audio-visual understanding tasks, yet remain prone to cross-modal hallucinations, where one modality improperly influences predictions about another and leads to incorrect outputs. Recent methods based on contrastive decoding mitigate such hallucinations by comparing predictions from multiple modality-specific branches. However, our empirical analysis shows that two limitations remain insufficiently addressed: modality attention imbalance and decoding-stage interference from the modality irrelevant to the user instruction. To address these limitations, we propose ABC (Attention Balancing and Cross-Modal Correction), a training-free decoding framework for AV-LLMs. ABC consists of two components. Inter-Modality Attention Balancing (IAB) reduces visual-audio attention imbalance by intervening in visual key representations, while Selective Cross-Modal Correction (SCMC) uses instruction-conditioned modality relevance and branch confidence to restore target-modality evidence and suppress non-target-modality interference during decoding. Extensive experiments on MMA-Bench and AVHBench with VideoLLaMA2-AV and video-SALMONN2+ demonstrate that ABC consistently outperforms state-of-the-art methods. Averaged across the evaluated settings, ABC improves the base models by 10.69 percentage points (pp) on MMA-Bench and by 3.37 pp in QA accuracy and 0.39 in GAVIE-A on AVHBench.

---


### 369. [SWE-Quant: Benchmarking Coding Agents on Real-World Quantitative Finance Tasks](https://arxiv.org/abs/2612.21946)

**<font color=#1a73e8>作者：</font>** Yifei Li, Zhehao Yin, Jie Yan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> As autonomous coding agents achieve strong performance in general software engineering, they are increasingly adopted across quantitative research and trading systems. Unlike general software bugs that surface as explicit crashes, quantitative defects often fail silently: code executes and yields plausible outputs while violating mathematical, statistical, or economic assumptions, undermining research validity and capital safety. Yet existing repository-level benchmarks focus on general-purpose software infrastructure, leaving quantitative engineering reliability unmeasured. To fill this gap, we introduce SWE-Quant, a PR-grounded benchmark of 200 real-world 2026 tasks across 12 institutional quantitative repositories and 26,847 executable tests, evaluated offline under fail-closed grading with audited contracts. Across 19 models from 8 families, even the strongest frontier models resolve under 60% of tasks, with 72.0% of failures arising from silent quantitative or regression violations versus 9.7% general SE errors, confirming a persistent reliability gap in quantitative software engineering. The SWE-Quant dataset will be publicly released upon acceptance.

---


### 370. [WriTrace: Bridging Mediation Gaps in LLM-assisted Source-Grounded Authoring](https://arxiv.org/abs/2612.21949)

**<font color=#1a73e8>作者：</font>** Benjamin Lieber, Shmuel Amar, Ido Dagan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Writing is increasingly performed with the assistance of large language model (LLM) agents. In source-grounded writing, these agents mediate the whole path from sources to draft, reading the sources, selecting content and writing it, so writers engage with synthesized prose rather than primary sources. This erodes their knowledge of the sources, obscures control over what enters the draft, and reduces the author's trust in the accuracy of both content and citations. To bridge these mediation gaps, we present WriTrace, a source-grounded writing system built around a shared, editable content map. Its hierarchical, passage-linked bullets, co-edited by the writer and the agent, support writers' source knowledge, control over the information flow, and trust, keeping all content traceable across the sources, the content map and the draft. In a within-subjects user study (N=14) against a chat-and-canvas baseline, participants preferred WriTrace and reported greater knowledge of the sources, control, and trust, while texts written with WriTrace covered 39% more of the vital source content, at no significant cost in usability or coherence. A live demo is available at this https URL (video: this https URL).

---


### 371. [SemBrick: Brick-Level Semantic Grounding for Editable LEGO Assemblies](https://arxiv.org/abs/2612.21955)

**<font color=#1a73e8>作者：</font>** Dengcheng Tang, Daqiang Guo  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Editing a LEGO assembly by language requires identifying the individual bricks that realize the requested part. A plausible image region is insufficient: selecting an extra brick changes the object, while missing a target leaves an incomplete edit. We introduce SemBrick, a framework that grounds free-form part queries in the persistent brick identities of an existing assembly. Its central design is to expose exact assembly structure through a language-readable interface. Brick Text Encoding (BTE) describes brick geometry, contact and support relations, and structural candidates with executable selectors. A vision-language model chooses semantically relevant candidates; validation and graph execution resolve its plan into reproducible brick-ID sets. We evaluate on a fixed test split of Anchor GT containing 6,144 queries across 1,425 LDraw assemblies. SemBrick obtains 0.6552 Macro IoU and 0.4989 exact-match accuracy under the name-free, query-level protocol. Controlled comparisons support visual evidence and record organization, while the subsequent processing chain improves aggregate brick-level F1. The resulting groups support recoloring, removal, and relocation directly in the source assembly.

---


### 372. [ArtRL: Adaptively Rewriting Tasks Online for Agentic RL](https://arxiv.org/abs/2612.21970)

**<font color=#1a73e8>作者：</font>** Yichuan Wang, Zhifei Li, Fangzhou Zhao 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Agentic reinforcement learning (RL) on long-horizon tasks is now a key stage of LLM training. As the policy improves, more fixed tasks become trivially solved, while those out of reach stay unsolved; neither provides a learning signal, and performance plateaus. We introduce ArtRL (Adaptively Rewriting Tasks Online for Agentic RL), a new paradigm in which every training task adapts its difficulty to the policy. When a task gives no signal, a coding agent reads its rollouts and rewrites the task's instruction, environment, reference solution, and verifier. Yet doing this well online is hard: each rewrite must exercise a real skill, match the policy's ability, and stay correctly graded, without stalling training. ArtRL meets this with four designs: trace-guided rewriting adds scaffolding where attempts get stuck and real domain requirements where all pass; two-level task memory, spanning each task's history and results on other tasks, calibrates difficulty; decoupled verification has a second agent write the verifier blind to the reference solution, so it checks what is asked, not how; and asynchronous task refresh runs alongside RL, adding zero wall-clock time. With RL alone (no SFT) on only 1,235 seed tasks, ArtRL lifts Qwen3.5-9B from 22.2% to 40.2% on Terminal-Bench 2.1, more than doubling the gain of fixed-task RL (31.0%) and setting open-source SOTA at this scale, with over 4x the gain of Tmax-9B, trained on 15K tasks (26.5%). On 35B-A3B and 122B-A10B, it rises from 31.7% and 42.9% to 46.1% and 56.0%, while fixed-task RL stalls at 39.6% and 50.8%. Gains transfer to held-out coding, enterprise, and other benchmarks and unseen harnesses, with the least reward hacking on a reward-hacking benchmark. ArtRL turns training data from a fixed input into a living part of the loop: AI agents rewrite the tasks that train other agents, a concrete step toward recursive self-improvement (RSI).

---


### 373. [Rescuing Zero-Gradient Groups in Agent Reinforcement Learning through Execution-Certified Hindsight Relabeling](https://arxiv.org/abs/2612.22000)

**<font color=#1a73e8>作者：</font>** Xiaotang Shang, Hongbo Wang, Yuanhao Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In reinforcement learning for software-engineering agents, much of the cost produces no learning signal. Each repository-level rollout takes minutes of sandboxed execution, 60% to 80% fail under binary rewards, and under group-relative policy optimization a task whose rollouts all fail yields zero gradient. We present RESCUE, short for Recycling Execution-Screened Certified Unsuccessful Episodes, which recycles a failed rollout into positive training data only when execution shows its patch achieved behavior that transfers beyond the originating implementation. RESCUE reuses per-test results already computed for reward, requires a separate implementation to reproduce the behavioral change, screens out tests that merely restate the original diff, and back-translates the certified behavior into a synthetic issue with a fail-to-pass test. The resulting issue and trajectory train a separate hindsight channel that screens mismatched pairs and decays stale ones, leaving on-policy GRPO unchanged. We train Qwen2.5-Coder-7B and 14B on SWE-Gym and R2E-Gym and evaluate on a repository-disjoint SWE-bench Verified subset. At a matched rollout budget, RESCUE raises 7B resolution from 14.1% to 18.2%, ahead of reward-shaping, replay, task-generation, and hindsight-SFT baselines, the strongest of which reaches 16.9%, and reaches the discard baseline's final performance with 0.61$\times$ the rollouts, or 0.70$\times$ once certification-execution overhead is charged pro rata. Removing certification inflates patch size and doubles regressions.

---


### 374. [Language Involuntarily Colors Perception: Graded Semantic Influence on Color Judgments in Multimodal Large Language Models](https://arxiv.org/abs/2612.22001)

**<font color=#1a73e8>作者：</font>** Lin-Feng Jiang, Yi-Long Lu, Di He 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Prior work has documented Stroop-like effects in multimodal large language models (MLLMs), showing that task-irrelevant text can influence instructed judgments, a behavior often read as a deficiency of early-stage models. However, this conflict framing, typically tested with a handful of incongruent word-color pairs, leaves open a more fundamental question: does language exert a general influence on perceptual judgments, beyond discrete failures of executive control? We therefore present MLLMs with text rendered in colors densely sampled across Munsell space and instruct them to report the ink color while ignoring the text, reconstructing the naming behavior as a smooth surface over color space. Comparing surfaces elicited by color words and color-associated nouns against neutral-word baselines, we find that across five contemporary MLLMs, task-irrelevant semantics systematically shift color reports toward the meaning of the text. The shift persists even when models explicitly identify the text as irrelevant, indicating an automatic component resistant to deliberative reasoning. Critically, the influence is local: it peaks at category boundaries with ambiguous visual evidence, declines with semantic-visual distance, concentrates on the associated color channel, and vanishes for distant colors -- a geometry verified by an independent color-match rating and controls for color-name uncertainty. This pattern parallels hierarchical Bayesian causal inference in human multisensory perception, where cues are integrated when inferred to share a common source. Together, these results show that language does not merely conflict with vision, but continuously and selectively reshapes perceptual reports, in a manner strikingly parallel to principles of human cue integration.

---


### 375. [dMRI-Agent: An LLM-Driven Intelligent Agent for Automating Computational Diffusion MRI Workflows](https://arxiv.org/abs/2612.22002)

**<font color=#1a73e8>作者：</font>** Wei Zhang, Chengjin Li, Guanlin Huang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Diffusion MRI (dMRI) is essential for characterizing white-matter connectivity and brain tissue microstructure, supporting a wide range of neuroscientific and clinical investigations. However, dMRI analysis involves complex computational workflows spanning data preprocessing, tissue modeling, connectivity analysis, and result interpretation, whose execution requires substantial domain expertise and coordination across heterogeneous software tools. Here, we introduce dMRI-Agent, a large language model (LLM)-driven intelligent agent system that automates dMRI processing and analysis through natural-language instructions. dMRI-Agent incorporates an expert-guided protocol design that integrates domain-specific knowledge and established analysis practices to guide and constrain agent decision-making. Further, dMRI-Agent adopts an adaptive Planner--Executor architecture that separates global workflow planning from stage-level execution, mitigating contextual burden and improving computational efficiency. Integrated into 3D Slicer, dMRI-Agent provides an accessible interface for user interaction, data management, and result visualization, leveraging an established neuroimaging platform and its broader user and developer ecosystem. Evaluations across heterogeneous datasets and benchmark dMRI workflows demonstrate that dMRI-Agent reproduces manually generated reference outputs while incurring substantially lower computational costs than representative general-purpose agents. Together, these findings establish the potential of intelligent agents to enable reliable, efficient, and extensible automation of complex dMRI analysis, lowering the barrier to conducting reproducible neuroimaging research. Code and usage instructions are available at this https URL.

---


### 376. [Same Function, Different Edits: Gauge-Invariant Model Editing for SwiGLU Language Models](https://arxiv.org/abs/2612.22004)

**<font color=#1a73e8>作者：</font>** Haoqi Wang, Yujie Cui, Bo Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Post-training quantization (PTQ) pipelines such as SmoothQuant and AWQ--and paired-channel SmoothQuant-style migrations--rescale SwiGLU channels without changing the function a language model computes. Yet standard constrained editors using null-space projection or curvature damping produce sharply different updates and substantially larger fluency drift on functionally identical checkpoints before and after rescaling. Tracing this fragility to a mismatch between Euclidean coordinates and SwiGLU scaling symmetry, we propose an in-place Universal Balanced-Slice Wrapper. By conjugating gradients, curvature factors, and constraints through per-channel balance factors, our wrapper makes OGD, diagonal Fisher, AlphaEdit-style, and K-FAC-style editors equivariant to positive channel rescalings with zero weight rewrites or extra backpropagation. Because invariance alone does not ensure better edits, we prove an Operator Collateral-Damage Bridge whose local quadratic ratio predicts observed drift direction on all 16 of 16 passage-isolated Qwen2.5-7B conditions (identity-line $R^2=0.855$ vs. $0.347$ block-diagonal) and $40/48$ conditions across three models. Across five 0.8B-27B models, wrapping removes 40-80 degree update rotations, cuts matched-progress AWQ fluency drift 2x-3x, retains gains through packed 4-bit CUDA down-projection and Llama-3.1-8B kernels (while delineating 7B joint down+up limits), and on 8 field- and prompt-disjoint CounterFact batches lowers AlphaEdit-style KL drift 2.42x and 2.58x at dev-locked radii alongside a 34.0% to 31.1% paraphrase tradeoff, while clarifying where KL retention translates to downstream accuracy.

---


### 377. [A World-modelling Account of Long-term Theory of Mind in Humans and Machines](https://arxiv.org/abs/2612.22006)

**<font color=#1a73e8>作者：</font>** Zhengqi Wang, Hao Liu, Shanshan You 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Social coordination depends on tracking what others learn about the world and about one another. How accumulated social experience supports accurate and efficient judgements about other minds remains unclear. Here we investigate long-term theory of mind in people and language models across evolving social interactions. Even at a fixed order of attribution, language models are less accurate when they must combine more perspectives, and competing information further disrupts their judgements. By formulating world modelling and mental-state inference as sequential state estimation, we derive a cognitively inspired mental world model that continually updates a structured memory of others' perspectives. Reusing the memory improves accuracy and token efficiency across representative open and proprietary language models, with accuracy gains extending to multi-party conversations, human-authored dialogue and multi-agent gameplay. With the same base model, accuracy rises from 69.4% to 98.6% while token use per question falls by 72%. In a human pilot, participants who spontaneously record each update and its audience, mirroring the model's memory structure, outperform their peers on higher-order questions. Given a completed record, participants who filter evidence one perspective at a time, following the model's procedure, likewise outperform their peers. These findings provide a computational basis for understanding and building social intelligence, linking what individuals learn about other minds to what they can achieve collectively.

---


### 378. [Novelty and Correctness: Task-Aligned Uncertainty Estimation in Vision-Language Models](https://arxiv.org/abs/2612.22008)

**<font color=#1a73e8>作者：</font>** Kyoungwan Woo, Ege Demir, Stewart Jamieson  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Task-specific finetuning of vision-language models (VLMs) can produce well-formed outputs even as deployment inputs drift and accuracy degrades. We study task-aligned uncertainty estimation, which places estimators according to the task's failure modes. We evaluate a task-specific finetune of Qwen3.5-9B on 6,900 inputs across 23 controlled shift conditions: single and multi-property shifts in visual style and corruption, diagram structure, and labeling conventions. Decoder softmax distinguishes incorrect outputs well within individual conditions (0.89 AUROC) but is less sensitive to input shift (0.72 AUROC). Conversely, input shift is most detectable in intermediate vision encoder representations: distance and reconstruction-based estimators achieve 0.97-0.98 AUROC but weakly discriminate correctness (0.61-0.67 AUROC). At the token level, hidden-state probes substantially outperform softmax at identifying incorrect content tokens (0.96 vs. 0.65 AUROC; 0.73 vs. 0.18 AP). Softmax confidence instead drops sharply at error onset (0.92 AUROC) but recovers within a few tokens. These results indicate that, in constrained VLM tasks, input shift and prediction correctness are better estimated separately at different representation locations.

---


### 379. [Hierarchical Sim-GraphRAG for LLM-Assisted Conceptual Design of a Dual-Arm Space Robot Capturing Tumbling Targets](https://arxiv.org/abs/2612.22023)

**<font color=#1a73e8>作者：</font>** Hyeon-Ho Yang, Keon-Ik Jang, Eun-Ho Jung 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Conceptual design of a free-flying dual-arm space robot for tumbling-target capture requires multibody dynamics (MBD) simulations across diverse mission conditions. High solver cost restricts the number of design of experiments (DOE) cases evaluated at the early design stage. Conventional surrogate models and key performance indicator (KPI) tables also reduce time-history data to summary metrics that omit contact sequences and joint saturation behaviors. This study presents a hierarchical Simulation-Graph Retrieval-Augmented Generation (Sim-GraphRAG) framework for large language model (LLM)-assisted conceptual design. The framework combines a three-layer nondimensional DOE of feasible arm geometries with a simulation property graph that connects KPIs and phase-partitioned contact histories through group summaries, paired comparison links, and contact-posture links. Comparative evaluations with two commercial LLMs assess Sim-GraphRAG against KPI-table querying, dense text retrieval, and a Gaussian-process surrogate on a multi-class MBD capture dataset. On recorded-case queries, Sim-GraphRAG achieves higher accuracy with fewer retrieved records and lower token usage than text retrieval, and resolves contact-sequence and failure-mode questions that cannot be answered from KPI tables. At unexplored design points, Sim-GraphRAG outperforms dense text retrieval with fewer input tokens, matches the capture-probability accuracy of the Gaussian-process surrogate, and estimates contact-history quantities outside the scope of KPI-based surrogates. In an iterative arm-sizing demonstration, newly simulated candidate designs are appended directly to the graph without surrogate refitting.

---


### 380. [Nanbeige4.3-3B: Effective On-Policy Distillation for Strong Compact Agents](https://arxiv.org/abs/2612.22025)

**<font color=#1a73e8>作者：</font>** Nanbeige Lab, Chen Yang, Chengrui Huang 等 27 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present Nanbeige4.3-3B, a compact model built on a Looped Transformer architecture with only 3B non-embedding parameters that delivers strong agentic and reasoning capabilities. Building on Nanbeige4.2-3B, we use Nanbeige4.3-33B as the teacher to strengthen the compact model's ability to handle long-horizon interactions. To bridge the teacher--student capability gap, we introduce On-Policy Distillation (OPD) between supervised fine-tuning (SFT) and reinforcement learning (RL). The objective combines dense token-level supervision on student-generated turns with response-level reward weighting, concentrating distillation on responses where the student has more to learn from the teacher. Our data curation pipeline preserves task diversity while upsampling critical decisions, challenging turns, and student errors, and filtering out turns with unreliable teacher supervision or limited room for improvement. Experiments show that our OPD method delivers substantial standalone gains and supports further improvements through subsequent RL. Across 41 benchmarks spanning coding, tool use, professional office work, deep search, and complex reasoning, Nanbeige4.3-3B outperforms all $\le$4B baselines by a wide margin and takes the overall lead over larger 9B and 15B models. Its agentic performance is robust across diverse harnesses, leading the compared models in all nine tested benchmark--harness combinations. Even in fast, non-thinking mode, it outperforms similarly sized models with thinking enabled on the evaluated agentic tasks. These results demonstrate strong agentic capabilities at a compact parameter scale, supporting both reasoning-intensive and fast interactive workflows.

---


### 381. [Beyond Pooled AUC: Diagnosing Label Circularity, Background Dilution, and Low-FPR Calibration Collapse in LOTL Telemetry](https://arxiv.org/abs/2612.22030)

**<font color=#1a73e8>作者：</font>** Vignesh Kondeti, Niruban R, Krishna Gupta  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Living-off-the-land (LOTL) attacks abuse native utilities (e.g., this http URL, this http URL), making them lexically similar to routine administration. Detectors evaluated on public replay captures using randomized splits and pooled ROC-AUC often appear accurate while failing under deployment constraints. We present an empirical audit across an 82,243-event Windows Sysmon/Security replay corpus (213 matched pairs, 81,817 background events) and an independent DARPA OpTC host-attribution benchmark ($n=820$ deduplicated process-creation events across three campaigns).
Our experiments isolate four evaluation failure modes. First, heuristic labeling reproduces 213/213 positives with zero negative matches; a blinded two-annotator 100-event audit ($\kappa=0.634$ three-class; $\kappa=0.968$ binary-decided) contradicts legacy labels on 29/76 unanimous items, judging 60.0% (24/40) of legacy positives benign and 13.9% (5/36) of legacy negatives malicious. Second, matching split sizes exactly across five seeds still yields $0.989 \pm 0.004$ ROC-AUC vs. $0.769$ under host-grouped evaluation, showing host/source leakage--not sample size--drives inflated scores. Third, background events dilute lookalike errors: at a 1% validation budget, TF-IDF flags 50.5% (49/97) of paired hard negatives vs. 0.55% of background events, and payload-only grouped recall collapses to zero because the validation threshold ($0.931$) exceeds the max test score ($0.923$). Fourth, 1,404 SigmaHQ rules (pySigma) achieve a 0.036% negative flag rate and 19.8% legacy recall, excelling on obfuscated scripts (72.7%-100%) while missing process-lineage (2.0%) and access-mask (13.3%) attacks. On DARPA OpTC, frozen Qwen3-Embedding-0.6B ($0.841$ macro-mean AUC) and TF-IDF ($0.816$) outperform BGE-small ($0.781$) and SecBERT ($0.652$), yet SecBERT drops to chance ($0.500$) against same-host pre-attack controls.

---


### 382. [ExperienceCompiler: Grounding Agent Experience in Verified Instances](https://arxiv.org/abs/2612.22033)

**<font color=#1a73e8>作者：</font>** Hongjun Xu, Jiaxin Bai  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Agents that solve recurring tasks in stateful environments reuse past work as text rules, retrieved trajectories, or synthesized functions, but a reusable item is rarely kept linked to the executions it came from. Without that link, gains are hard to attribute, revisions break earlier callers, and tools are called outside their scope. We present ExperienceCompiler, which stores each solved request with its initial state, executable trace, and verified final state as an experience instance, and compiles clusters of related instances into parameterized tools that stay linked to their sources. Every revision is replayed against all instances behind a tool, and applicability conditions are derived from the same instances. On WorkBench Revisited, where a strong model builds the library and a weaker model uses it, verified code lifts task success by more than 50 points over prose summaries, and compiled tools match raw-code accuracy with 38.5% to 72.5% fewer completion tokens. Incremental revision reproduces all 47 linked instances in the GLM-5.3 library where matched-budget recompilation reproduces 30. Routing each request by whether it resembles the instances behind a tool reaches 84.9% and 81.3% task success on Qwen3-480B and Qwen2.5-72B, ahead of all 11 external baselines. On tau2-bench retail with DeepSeek-V4-Flash, applicability conditions raise database success from 68.3% to 78.3%.

---


### 383. [When to Remember: Working-Set Scheduling for Agentic RL Rollouts](https://arxiv.org/abs/2612.22039)

**<font color=#1a73e8>作者：</font>** Tianqi Xu, Yi Cao, Lu Lv 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agentic reinforcement learning (RL) requires efficient rollout generation across multi-turn model and tool interactions. Synchronous rollouts advance a fixed batch of trajectories whose mean context length generally grows as execution progresses. Early in a rollout, admitting more trajectories can sustain efficient decode batches while others execute tools. As contexts grow, the marginal benefit of additional decode concurrency falls, while rebuilding evicted state becomes more expensive. Hybrid LLMs further constrain state retention through two capacities: context-dependent KV cache and fixed-size recurrent state per trajectory. We introduce QwenKeep, a two-phase working-set scheduler that decides when to favor state reuse over additional concurrency and how much work to admit while preserving that reuse. It initially favors decode concurrency, then switches to cache-first admission when estimated prefill savings outweigh the decode cost of reduced concurrency. KV-cache and recurrent-state budgets jointly bound the protected working set, with reservations for subsequent context growth. We implement QwenKeep on SGLang and evaluate it on four benchmarks with the hybrid Qwen3.5-397B and full-attention Qwen3-235B models. On Qwen3.5-397B, QwenKeep achieves speedups of 1.76$\times$, 3.71$\times$, 2.02$\times$, and 1.08$\times$ over SGLang Model Gateway on Qwen-DeskWork-Bench, SWE-bench, Terminal-Bench, and $\tau^2$-bench, respectively.

---


### 384. [DecepTIV: A Large-Scale Benchmark for Robust Detection of T2V and I2V Synthetic Videos](https://arxiv.org/abs/2612.22041)

**<font color=#1a73e8>作者：</font>** Sotirios Stamnas, Vitomir Štruc, Victor Sanchez  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The latest advances in generative AI have enabled the creation of synthetic media that are indistinguishable from authentic content. To counteract this, the research community has developed numerous synthetic media detectors, primarily targeting face-centric deepfake manipulations. However, the detection of the most recent type of synthetic videos, Text-To-Video (T2V) and Image-To-Video (I2V), has received considerably less attention, and progress is still limited by the lack of reliable open-source detection datasets. To address this gap, we introduce DecepTIV, a large-scale fake video detection dataset containing thousands of videos generated by the latest T2V and I2V models. To ensure real-world relevance, DecepTIV features realistic-looking scenes in contexts where misinformation could pose societal risks. Additionally, we also propose a modular generation pipeline that supports extending the dataset with future T2V and I2V models. The pipeline generates synthetic videos based on real video content, ensuring content similarity between real and fake examples. We show that such content similarity is essential for training robust detectors, as models may otherwise overfit to scene semantics. We further introduce a rigorous evaluation protocol that includes in-generator, cross-generator, perturbation-based, and cross-dataset testing to simulate realistic detection challenges. Using this protocol, we benchmark the performance of fourteen state-of-the-art fake media detectors and expose critical limitations in their generalization. Finally, to address the shortcomings of existing detectors, we also introduce TuneTIV, a baseline detector trained using Visual Prompt Tuning, which achieves the best performance across nearly all settings.

---


### 385. [Encode to Decode: Scalable Knowledge Graph Foundation Models from Embedding Models](https://arxiv.org/abs/2612.22051)

**<font color=#1a73e8>作者：</font>** Jaejun Lee, Joyce Jiyoung Whang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hyper-relational knowledge graphs (HKGs) effectively represent complex facts. While inferring new knowledge in HKGs is a critical problem, current methods cast it as a simple link prediction, assuming that nearly all entities and relations within a fact are known, leaving only a single blank to be filled. However, this restricted assumption may not hold in real-world scenarios in which multiple, or even all, constituent components of a fact may be missing simultaneously. To bridge this gap, we introduce a task called fact generation: generating a valid hyper-relational fact from an arbitrarily masked query, i.e., completing a partially observed fact or generating a fact from scratch. We propose MUZE, the first generative representation learning method for HKGs that learns to model the probability distributions of missing components conditioned on the local fact components and global structure of HKGs via a masked discrete diffusion. MUZE models both the intra-fact dependencies by contextual message passing and inter-fact correlations by aggregating stochastically sampled contexts. MUZE seamlessly unifies link prediction and fact generation within a single training framework, achieving state-of-the-art performance on standard HKG link prediction benchmarks and outperforming LLM-based baselines in generating novel and correct facts.

---


### 386. [ScopeFact-Amodal: Joint Refinement of Visible and Amodal Masks under Occlusion](https://arxiv.org/abs/2612.22060)

**<font color=#1a73e8>作者：</font>** Bolin Ren, Zixuan Chu, Dexin Liu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A model can predict an accurate car silhouette despite labeling the handlebar in front of it as visible car bodywork. The challenge is to infer both where the car continues and where it disappears. We introduce ScopeFact-Amodal, a residual decoder that jointly refines a visible mask and a generative shape estimate using depth, appearance and contact with nearby objects. With identical proposals and shape priors, our teacher improves hidden IoU over a visual decoder by 0.41 to 1.92 percentage points across four full evaluations. After a generator swap without retraining, the gains over the control using the new prior range from 1.09 to 3.00 points on fixed subsets. On 150 occluded photos with text requests, the teacher gains 2.46 points over SDAmodal given the same Qwen3-VL boxes. Our student, ScopeFact-Fast, learns from teacher predictions and features on COCOA. On the 7,517-frame KINS benchmark it reaches 18.92% hidden IoU, exceeding its teacher by 2.54 points (paired 95% CI [2.40,2.67]). For one supplied COCOA box on an RTX 4090, independent runs take 508.93 ms for the teacher and 122.00 ms for the student (medians). The student provides both masks without diffusion at inference.

---


### 387. [QuantModelBench: Can AI Agents Build Financial Models That Generalize?](https://arxiv.org/abs/2612.22068)

**<font color=#1a73e8>作者：</font>** Jincen Luo, Rui Gao, Hao Liang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Existing financial LLM benchmarks mainly test reasoning over financial reports and tables or translating specified strategies into executable code. These tasks assess financial understanding and reliable execution, leaving open whether agents can independently construct financial research and produce a pipeline that generalizes beyond development data. We introduce QuantModelBench to test whether agents can develop procedures that generalize to future market periods across two established alpha-modeling tasks: factor timing and multifactor stock selection. For each case, an agent explores alternatives and submits code via a common prediction interface. We then freeze the code and evaluate it over 12 monthly out-of-sample forecasts. We evaluate five agent-model systems over 5,325 trials spanning 213 cases, assessing predictive accuracy, portfolio performance, and research-process quality. All five trail the 12-month return t-statistic rule in factor timing and the rank-based multilayer perceptron in stock selection. Audits in research process further reveal frequent omissions from LLM in reproducibility and execution-constraint checks. These findings show that current LLM agents can produce executable financial programs yet have substantial room to improve in quantitative modeling and research discipline.

---


### 388. [AgentMerge: Topology-Agnostic Role Merging for Token-Efficient LLM-based Multi-Agent Systems](https://arxiv.org/abs/2612.22073)

**<font color=#1a73e8>作者：</font>** Donghwa Kang, Mingyu Jun, Doohyun Kim 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM)-based multi-agent systems (MAS) achieve high accuracy by assembling agents with diverse roles, much as humans collaborate. However, overly fine-grained roles cause agents to behave inefficiently, and token usage grows disproportionately relative to the resulting accuracy gains. Existing methods optimize a MAS by generating or removing nodes and edges, but they treat each role as an atomic unit and thus cannot consolidate multiple roles into one. We introduce role merging as a new paradigm for LLM-based MAS optimization, and propose AgentMerge, which merges multiple roles into a single composite role to reduce token usage while preserving the functionality of each agent. AgentMerge learns which roles to merge offline in a topology-agnostic manner, and at runtime further merges agent nodes with similar outputs without additional training, exploiting the given topology. Extensive experiments across six benchmarks with Deepseek-V3 as the backbone LLM show thatAgentMerge achieves higher average accuracy than stateof-the-art post-pruning methods while using 47.1%-56.1% fewer tokens. AgentMerge also remains effective across diverse MAS topologies without re-optimization.

---


### 389. [Language Models Reject Claims Made in Their Own Explanations](https://arxiv.org/abs/2612.22117)

**<font color=#1a73e8>作者：</font>** Sahar Admoni, Assaf Hallak, Ofra Amir 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models are often asked to explain their answers, yet it remains unclear whether they stand behind the claims made in those explanations. We investigate this question in chain-of-thought and post-hoc explanations by extracting commitments, claims asserted as true that stand on their own, and asking the generating model to judge them in isolation. Across five instruction-tuned models and three benchmarks, we find that models reject 10.8% of their commitments, with 46.6% of explanations containing at least one rejected commitment. These rejections persist across validity checks, occur even in explanations of correct answers, and are not simply corrections of factual mistakes: 71% of rejected commitments are true according to independent LLM judges. Investigating this inconsistency, we find that presenting the original question again, even without the answer or explanation, restores endorsement of 63-86% of previously rejected commitments, substantially more than unrelated or lexically similar questions. Our findings reveal a form of explanation inconsistency distinct from factual incorrectness and faithfulness: models can assert claims as reasons for their answers without consistently endorsing those same claims when asked about them independently.

---


### 390. [FakeFlickr: A Paired Benchmark for AI-Generated Image Detection with Recursive Generative Inpainting](https://arxiv.org/abs/2612.22133)

**<font color=#1a73e8>作者：</font>** Marek Lechowicz, Jacek Mańdziuk  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> As generative AI models produce increasingly realistic imagery, detecting synthetic content has become a critical research objective. However, existing benchmarks often introduce semantic biases or miss modern, high-resolution multi-stage manipulation pipelines. We introduce FakeFlickr, a benchmark of 349,613 fully generated or locally edited images paired with 31,783 real photographs from Flickr30k. Every synthetic image shares the captions of its real counterpart, enabling controlled analyses that limit semantic shortcut learning. FakeFlickr also enables systematic investigation of recursive generative inpainting - local inpainting of images that are already AI-generated - with two editors (FLUX.1-Fill and SDXL-Inpainting), each edit evaluated against its exact unedited base. Modern vision-language detectors achieve high accuracy in full-image fake detection, but their performance drops on recursive generative inpainting, where the real-versus-synthetic background cue is absent. Manipulation localization models struggle as well: fine-tuning recovers detection for a known editor, but transfer between editors holds only on real backgrounds. Current detectors appear to rely heavily on global cues and only weakly on local manipulation evidence, making FakeFlickr a useful testbed for more robust forensic tools.

---


### 391. [COHPB: Blocking Hallucination Propagation via Counterfactual-Guided Attention Interventions in Multimodal Large Language Models](https://arxiv.org/abs/2612.22157)

**<font color=#1a73e8>作者：</font>** Juncong Xiang, Qingmei Tang, Xiulei Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-form multimodal generation can drift from visual evidence once an unsupported premise enters the context and later tokens elaborate on it. This propagation is consequential in detailed captions, accessibility descriptions, and agentic pipelines, where generated text becomes evidence for subsequent reasoning. We introduce Counterfactual-Oriented Hallucination Propagation Blocking (COHPB), a decoding framework that targets object-level hallucination before a false premise seeds a longer chain. COHPB has three components. The Variational Counterfactual Approximation Framework (VCAF) amortizes a visual re-grounding query learned from paired factual and visual-substitution rollouts. The Attention-Conditioned Intervention Operator (ACIO) masks selected text edges and substitutes a sharpened visual contribution. Counterfactual-Weighted Min-Form Credit Assignment (C-MFCA) trains a PPO-style intervention gate with a same-state leave-one-out soft-min control variate. At inference, every module is frozen and only gated steps invoke one masked suffix replay that recomputes remaining layers for the current token rather than rewriting emitted text. No hallucination label, policy update, post-hoc rewrite, or rollout search is available online. Against the strongest tested baseline, COHPB lowers object-level CHAIR$_i$ from 24.0 to 21.2 and raises the disappearance-and-new-chain-adjusted Chain Blocking Success Rate (CBSR) from 47.2% to 62.4%. Standard CBSR rises from 58.4% to 73.4% while caption quality is preserved. VCAF supervises only the visual sub-treatment, and its past-token score is a recoverability heuristic rather than a parent-to-current causal effect. The results support targeted propagation blocking, not causal discovery.

---


### 392. [Preserving Data Sovereignty in Federated Chatbot Architectures Using Solid](https://arxiv.org/abs/2612.22184)

**<font color=#1a73e8>作者：</font>** Vanessa Frohn, Florian Hölken, André Pomp  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Conversational agents based on LLMs are increasingly used as interfaces to organizational knowledge. In many deployments, however, such architectures rely on centralized data repositories, creating a tension between technical convenience and data sovereignty, particularly in federated organizational settings, where knowledge is inherently distributed across organizational units and governed by fine-grained access rights.
This paper presents a decentralized chatbot architecture based on Solid that preserves data sovereignty while enabling retrieval-augmented conversational access to federal distributed knowledge while preserving data sovereignty. Each organizational unit maintains control over its data through Solid Pods, while the chatbot operates as an authorized client that dynamically retrieves only those resources for which a user is permitted access. Solid's access control and revocation mechanisms are enforced at query time, ensuring that authorization and revocation access remains aligned with organizational governance structures without requiring permanent data centralization.
We describe the architectural design and discuss the resulting trade-offs between decentralization, performance, and operational complexity. To demonstrate feasibility, we implement a functional prototype with different Solid Pods representing distinct organizational units. The prototype shows that Solid can serve as a practical socio-technical infrastructure for conversational access to federated knowledge.

---


### 393. [When Can Patient Models Support Virtual Control Arms? A World Model and a Clinical Language Model on 72 Oncology Trials](https://arxiv.org/abs/2612.22219)

**<font color=#1a73e8>作者：</font>** Yunlong Wang, David Ka-Wai Yung, Jay Nanavati 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Early in a trial, few control patients are available, yet the treatment effect still has to be estimated. In this paper, we study when virtual control patients from a patient model give a reliable treatment effect. We judge them by the hazard ratio of the trial rather than by patient-level accuracy. We propose a patient world model that simulates monthly laboratory values, progression and death. We combine it with a hybrid design in which a few real controls correct the risk level of the model. We test both on public oncology trials from Project Data Sphere. The data cover 72 trials (43,793 patients), each hidden from training, and ten randomized trials among them provide the real hazard ratios. We further perform zero-shot testing on R0, a 4B-parameter clinical language model pretrained on IQVIA patient health records that contain no clinical-trial data. As a fully virtual control, the world model gives the most accurate hazard ratios for progression-free survival (median bias 0.098 against 0.327 for gradient boosting). With 10% of the real controls, its 95% intervals are 26% narrower than with these controls alone, the bias is lower, and coverage is 100%. Without fine-tuning, R0 ranks patients by overall survival as well as the models trained on the trials, and its intervals in the hybrid design are 11% narrower. A patient model can thus sharpen the estimate of a treatment effect when only a few randomized controls are available.

---


### 394. [Endless-Harness: Parallel Context Management and On-Demand Skill Routing for Long-Horizon Agents](https://arxiv.org/abs/2612.22220)

**<font color=#1a73e8>作者：</font>** Yan Wang, Guo Chen, Yijun Lu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> An agent may realize that an observation matters only after it has disappeared from context. We introduce Endless-Context-Manager, a DeepSeek Harness (DSH) plugin that delegates memory management to a long-lived subagent. While the main agent works, the Context Manager records findings, tracks which claims the evidence supports, and can flag reasoning errors. It frees space by summarizing selected passages while keeping the originals accessible. We also release Skill Router, which lets the main agent load specialized procedures as the task evolves. Across four long-horizon benchmarks in mathematics, physics, and theoretical computer science, mean relative gains over standard DSH with DeepSeek-V4.1-Flash are 11.6% with the Context Manager, 8.9% with skills, and 11.8% with both.

---


### 395. [FORGE: Towards Adaptive Symbolic Learning for Multimodal Neuro-Symbolic System with Hierarchical Action](https://arxiv.org/abs/2612.22230)

**<font color=#1a73e8>作者：</font>** Zihao Deng, Peijun Ye, Renrui Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Neuro-symbolic systems have largely focused on deriving symbolic answers from a predefined knowledge base or neural network, leaving open how explicit knowledge can be adaptively acquired from unstructured experience, grounded in multimodal observations, and realized as continuous actions. We present FORGE, an adaptive multimodal neuro-symbolic learning paradigm that uses an expandable production-rule system as a persistent interface between multimodal perception and action generation. A four-stage auto-formalization workflow first converts natural-language experience into a proposition catalog and typed production rules to form a knowledge base, allowing new propositions to be introduced when the existing vocabulary is insufficient. At inference, a vision-language model performs next-token prediction to instantiate rule antecedents. A knowledge base then retrieves compatible rules and arbitrates them using learned utilities, producing symbolic decisions that condition every denoising step of a diffusion-transformer action generator. We instantiate FORGE for autonomous-driving trajectory planning. From the DriveLMM-o1 dataset, the workflow extracts 5,678 template-specific rules to construct a driving knowledge base, while a Qwen3.5-4B model is trained for multimodal proposition grounding. On the nuScenes open-loop planning benchmark, FORGE achieves average collision rates of 0.23% under the UniAD metric and 0.09% under the ST-P3 metric, demonstrating competitive planning performance while retaining an explicit, inspectable, and extensible trace from natural-language knowledge to continuous trajectories.

---


### 396. [Sumeru-4B: Pushing the Frontier of Scientific Reasoning at 4B Scale](https://arxiv.org/abs/2612.22238)

**<font color=#1a73e8>作者：</font>** Shengji Tang, Haonan He, Yichen Jiang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Frontier scientific reasoning in large language models (LLMs) remains concentrated in models with more than ten billion parameters, while compact models struggle with long-chain deduction and cross-disciplinary problem solving. Standard post-training pipelines that combine supervised fine-tuning (SFT), domain-specific reinforcement learning (RL), and multi-teacher on-policy distillation (MOPD) face two obstacles when scaled down to compact LLMs: 1) enhancing complex reasoning capability with SFT sharply concentrates the output distribution and limits subsequent RL exploration; 2) MOPD with domain-specialized teachers harms other disciplines. Considering these bottlenecks, we present Sumeru-4B, a 4B model trained to push the upper bound of compact scientific reasoning. We obtain the proof-SFT model by fine-tuning on mathematical proofs. Instead of starting RL from this low-entropy model, we freeze it as a teacher and redistill it into the base model through entropy-regularized on-policy distillation (ER-OPD). ER-OPD regularizes the student's top-k-plus-tail entropy and transfers rigorous deductive behaviors while retaining predictive uncertainty for downstream exploration. From the shared initialization, we specialize mathematics, physics, chemistry-biology, and scientific-coding teachers at the 4B scale using domain-specific RL, which leaves all disciplines with a common architecture and vocabulary. When consolidating these teachers with MOPD, we pair each teacher with prompts matched to its empirical strengths to combine their complementary expertise while limiting the transfer of off-domain weaknesses.

---


### 397. [Automated Knowledge Graph Construction for Job Recommendation](https://arxiv.org/abs/2612.22270)

**<font color=#1a73e8>作者：</font>** Roan Schellingerhout, Mesut Kaya, Toine Bogers 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Graph neural networks (GNNs) have become increasingly popular for job recommendation in recent years, due to their strong ranking performance and ability to incorporate structured and unstructured data. However, these models require graphs as input, which can be costly to create. To alleviate this downside, we introduce a pipeline that makes use of large language models (LLMs) to automatically generate knowledge graphs from textual data. We then train and evaluate a GNN on the graphs generated by three different LLMs using three different prompting strategies and compare its performance to traditional text-based models. We also evaluate the user- and provider-side fairness of the GNN trained on the different model-prompt combinations and again compare to text-only baselines. Our results show that a GNN trained on automatically generated knowledge graphs strongly outperforms text-only baselines in terms of ranking performance, while showing varying levels of user- and provider-side fairness depending on the configuration.

---


### 398. [Make blind image quality assessment versatile via learning text-general prompts and dataset-specific prototypes](https://arxiv.org/abs/2612.22295)

**<font color=#1a73e8>作者：</font>** Hui Wang, Ziyuan Yang, Yi Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> To advance versatile Blind Image Quality Assessment (BIQA) methods, researchers strive to emulate the perception mechanisms of the Human Visual System (HVS). Recent learning-based BIQA approaches use pre-trained vision-language models, like CLIP, employing their visual and text encoders to extract sensory stimulus and IQA-relevant information. However, the diverse content and distortion characteristics across various IQA datasets pose challenges, often necessitating extra annotations, exhibiting high prompt sensitivity, and suffering from dataset bias. This paper proposes a novel CLIP-based IQA metric to address these issues by incorporating a learnable antonym prompt pair and dataset-specific prototypes for image quality assessment. The learnable antonym prompt pair is refined through a versatile auxiliary task, and the dataset-specific prototypes are acquired by solving a proxy classification task tailored for each dataset. Notably, our method achieves competitive performance on synthetic and authentic distortion IQA datasets without requiring additional annotations or meticulously crafted prompts. Experimental results demonstrate that it achieves state-of-the-art~(SOTA) performance in cross-dataset experiments, especially when crossing synthetic and authentic IQA datasets.

---


### 399. [MIND: A Naturalistic Corpus of Longitudinal Dialogues for Mental State Inference about Non-Ideal Agents](https://arxiv.org/abs/2612.22303)

**<font color=#1a73e8>作者：</font>** Ziyi Zhu, Thomas D. Hull, Caitlin A. Stamatis 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> As interactions between humans and large language models (LLMs) expand into domains like mental health support, accurately modeling human minds becomes essential. However, existing LLM benchmarks reward consistent and normative answers. Optimizing for these pulls models' assumptions toward rational choice theory. Real people are non-ideal agents, especially in hot states such as a psychological crisis: what they say about their own minds is shaped by self-presentation and often revised later. We introduce MIND (Mental-state Inference in Naturalistic Dialogues), a framework and corpus derived from longitudinal mental health support dialogues, designed to assess empathic accuracy in applied theory of mind (ToM). MIND scores a model's inferences about a client's thoughts, wants and feelings against the client's own later account. Across 24 LLMs from five families, the best model correctly answers 62% of items. While newer models are significantly better at utilizing context that supports the answer, they remain almost equally vulnerable to being misled by refuting evidence, calling for model training and evaluation that reward epistemic vigilance. Self-distillation on MIND raises a 9B model's accuracy from 44% to 70% and its vigilance above every model evaluated, without hurting the quality of its responses.

---


### 400. [StructReveal-Bench: Evaluating Evidence-Aware Claim Adjudication with Selective Visualization in Data Agents](https://arxiv.org/abs/2612.22335)

**<font color=#1a73e8>作者：</font>** Guohao Zhang, Yongshuo Chen, Ji Pei 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In raw-table analysis, correct computation can still lead to an unsupported claim when aggregate summaries obscure decisive structure. Existing benchmarks emphasize end-to-end execution or reasoning over provided charts, but rarely test whether agents can recognize insufficient evidence and acquire the structural evidence needed to justify a claim. We introduce StructReveal-Bench, a 300-instance benchmark of statistically deceptive raw-table tasks for evaluating evidence-aware claim adjudication under evidential uncertainty across five representative workflow demands. It includes a dedicated visualization-driven subset that requires agents to actively reveal otherwise hidden structure in raw data. We also propose PlotPilot, a claim-centered workflow that couples selective visualization with verification-driven local repair of conflicted support in one loop. Across GPT-5.4, Qwen3.7-plus, and DeepSeek V3.2, PlotPilot improves overall StructReveal-Bench accuracy over the best external baseline under each backbone by 6.67, 2.00, and 19.44 percentage points, respectively, while preserving competitive performance on standard data-agent benchmarks. Matched visual-access controls and two-backbone ablations suggest benefits from selective evidence acquisition and repair beyond visual access alone in the evaluated configurations. These results support treating visualization as a claim-conditioned evidence-acquisition action rather than a post-hoc presentation step.

---


> [!TIP]
> 当前位于：**351-400**（第 8/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | **351-400** | [401-450](./part-09.md) | [451-486](./part-10.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
