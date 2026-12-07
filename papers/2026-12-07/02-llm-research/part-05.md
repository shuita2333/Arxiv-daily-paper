# 🧠 大模型相关研究 | 2026年12月07日

> 本类共 **274** 篇论文：已确认 **254** 篇，待复核 **20** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-274](./part-06.md)

---

### 201. [PunctumOmni: An Evidence-Centric Audiovisual Question Answering Dataset for Temporally Grounded Omni-MLLMs](https://arxiv.org/abs/2612.05855)

**<font color=#1a73e8>作者：</font>** Abduljalil Radman, Iram Fatima Aulakh, Ines Riahi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Correct answers alone do not establish whether omni-modal large language models (omni-MLLMs) identify the audiovisual evidence supporting their predictions. We introduce PunctumOmni, a dataset constructed entirely with open-weight models that provides explicit supervision for temporal evidence grounding and answer prediction, together with PunctumOmni-Bench, a human-reviewed benchmark that jointly challenges both capabilities. Using the PunctumOmni dataset, we also develop PunctumOmni models through supervised fine-tuning (SFT) of Qwen2.5-Omni, Qwen3-Omni, and MiniCPM-o-4.5, and reinforcement learning (RL) of Qwen2.5-Omni, improving temporal evidence grounding and joint answer--evidence performance. On PunctumOmni-Bench, our Qwen2.5-Omni-based PunctumOmni model trained with SFT followed by RL achieves 38.02% mIoU, improving temporal evidence grounding by 29.93 percentage points over the base model and surpassing Gemini-2.5-Pro and Gemini-3.5-Flash by 13.41 and 5.27 percentage points, respectively. Extensive evaluations on external benchmarks demonstrate temporal grounding transfer and gains in answer accuracy. PunctumOmni-Bench remains challenging, with the best evaluated model achieving only 38.02% mIoU.

---


### 202. [GenesisPi: Bidirectional Attention and Multi-Teacher Distillation for Embodied Spatial Reasoning](https://arxiv.org/abs/2612.05871)

**<font color=#1a73e8>作者：</font>** Fan Yang, Yipu Wang, Han Wang 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Embodied spatial reasoning requires vision-language models to interleave language with visual grounding primitives such as points, boxes, and trajectories. Autoregressive decoding produces these primitives one coordinate at a time, so each coordinate is committed before the rest of its primitive has been modeled and decoding steps grow with primitive length. Recent methods let these coordinates attend to each other by editing the attention mask. Hybrid backbones such as Qwen3.5, however, interleave gated linear-attention layers with full attention at a 3:1 ratio, and the linear-attention layers carry a recurrent state rather than an attention matrix, so mask editing leaves three quarters of the layers causal. We present GenesisPi, 4B, 9B, and 27B embodied spatial reasoning models built on Qwen3.5. Its Primitive Bidirectional Attention (PBA) edits the mask in full-attention layers and, in Gated DeltaNet layers, rewrites the query of each coordinate position so that it exactly reads the state at the end of its primitive, with no additional parameters or extra recurrent pass. All coordinates of a primitive are then predicted in one parallel step. To unify tasks with different output formats, Spatial Multi-Teacher On-Policy Distillation (Spatial MOPD) first transfers localization knowledge from a grounding teacher through a forward-KL warm-up, then distills task-specialized teachers into one student on its own rollouts. For the 4B model, PBA reduces generation time from 320 ms with autoregressive coordinate decoding to 110 ms (2.9 times) while improving ScanRefer and RefSpatial-Bench by 4.4 and 7.0 points, and extending bidirectionality to linear-attention layers adds 1.3 and 3.5 points over mask editing alone. GenesisPi-27B averages 79.0 across ten spatial understanding and reasoning benchmarks, 6.1 points above GPT 6 Astra.

---


### 203. [MedDM-Bench: Multimodal Evaluation of Decision Models in Medicine](https://arxiv.org/abs/2612.05872)

**<font color=#1a73e8>作者：</font>** Yunhao Bai, Zhongwei Qiu, Guangyu Guo 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Decision models map inputs and predefined options directly to probabilities in a single pass, offering sub-second responses for time-critical clinical care. Yet existing benchmarks largely evaluate disconnected tasks on isolated text or images, obscuring whether single-pass scoring sustains calibrated probabilities across linked encounters and how visual evidence propagates to risk estimates. We introduce MedDM-Bench, linking chest radiographs and clinical records within explicit time windows across 7,515 emergency and inpatient encounters (10,021 records) and 14 finding, risk, and visit-attribute tasks. Auditing three decision models against six general and medical generative vision-language models (VLMs) yields three key insights: (1) Deployed latency and raw scale vs. calibrated discrimination: under official APIs, the leading decision model delivers $10\times$ lower direct-query latency, highest AUROC point estimates on 6/8 radiographic findings, and lower raw Brier error on all 4/4 balanced risk cohorts, whereas the top generative VLM attains higher risk AUROC and lower Brier error after patient-grouped calibration (holding under 5% prior-odds sensitivity); (2) Reader vs. downstream dependence: modular text-mediated pipelines show that while direct image encoding leads on finding detection (7/8 point estimates), downstream model choice---largely constant scale offsets---dominates probability variance in clinical risk prediction; and (3) Fragility under missing visual content and report conflict: blank gray images trigger opposite certainty shifts between JEV-1.14 and GPT-6.1-sol, unmarked conflicting reports invert non-device finding AUROC below 0.50, and answer confidence filters review errors far more reliably than stated sufficiency.

---


### 204. [Cutivis: Multimodal Decision Making for Dermatological Disease Recognition and Diagnostic Support](https://arxiv.org/abs/2612.05874)

**<font color=#1a73e8>作者：</font>** Shuming Jiang, Hao Xie, Xiandong Li 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Skin diseases are common, and patients often assess skin lesions themselves before deciding whether to seek medical care. We frame this initial assessment as a set of closed-ended questions about a dermatological photograph, each requiring an answer together with an associated confidence. In this work, we present Cutivis, the first decision model specialized for dermatology. It is obtained by further post-training JEV-27B-VL, a decision model built on the Qwen3.8-27B backbone. For each user-submitted image-based query, Cutivis computes a probability distribution over the candidate answers in a single causal forward pass. We evaluate Cutivis on six question types built from Derm1M: three in a multiple-choice format and three in a yes/no format. Extensive experiments demonstrate that our Cutivis achieves the highest overall accuracy in both formats and the best calibration across all reported calibration metrics. Moreover, under an answer-or-defer rule, Cutivis answers only the 50% of multiple-choice questions for which its predictions have the highest confidence, achieving 98.96% accuracy on this subset. For the remaining questions, it recommends clinical consultation. These findings suggest that confidence-guided responses could support dermatological triage and help patients with mild skin conditions assess and manage their symptoms.

---


### 205. [CARE: Clinically Aligned Retrieval Evidence for Consistent Radiology Report Generation](https://arxiv.org/abs/2612.05878)

**<font color=#1a73e8>作者：</font>** Jintao Zhu, Yi Gu, Jiaxin Ma  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Automatic radiology report generation has the potential to assist radiologists by providing preliminary clinical descriptions. Despite recent progress in medical vision-language models, generated reports often contain factual inconsistencies and repetitive templated findings, indicating weak grounding to image evidence. Retrieval-augmented generation (RAG) improves grounding by conditioning on prior reports; however, existing end-to-end optimization suffers from representation inconsistency, as actively updated query representations diverge from stale historical keys. This mismatch destabilizes the retrieval space and disrupts supervision. We propose CARE (Clinically Aligned Retrieval Evidence), a multimodal framework introducing temporally coherent retrieval supervision. CARE maintains a shared memory queue populated by a slowly evolving momentum key encoder to ensure a stable representation space. We further introduce a disease-aware alignment objective that enforces diagnostic agreement between input images and retrieved reports to guide generation. Trained on IU-Xray and evaluated on the unseen MIMIC-CXR-RRG dataset, CARE significantly improves report quality. It nearly doubles clinical entity extraction performance in training-free adaptation settings and substantially reduces repetitive report collapse across multiple backbones. The source code is available at: this https URL

---


### 206. [Who Stole My Gravity? Probing Frontier Models Beyond Conventional Play](https://arxiv.org/abs/2612.05882)

**<font color=#1a73e8>作者：</font>** Mingyu Zhang, Yan Li, Yanjie Chen 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As frontier models become increasingly capable agents, how far can they adapt through interaction when task demands or world dynamics change? Existing benchmarks reveal both progress and limitations, but scores on familiar tasks alone do not distinguish strategy reuse from adaptation through interaction. To probe this distinction, we introduce CounterPlay, an interaction benchmark of 615 tasks across 108 video games. Its diagnostic subset pairs changes to mechanics, goals, and constraints within visually and operationally complex games. Here, matched comparisons connect performance changes to task conditions, available feedback, and response time, providing a basis for diagnosing failures. Among six frontier models, GPT-6 Astra leads overall, yet even the strongest models remain far below human performance in counterfactual adaptation, rapid reaction, and long-term memory. Yet these gaps conceal retained abilities: with prior context available, leading models follow early requirements despite intervening tasks. Moreover, slowdown, feedback-retaining retries, and exploration-refined code recover some initial failures. Together, these findings make capability boundaries testable under changing conditions, connecting failure diagnosis to concrete targets for improving interactive intelligence.

---


### 207. [How Much of a Weight-Space Edit's Gain Does an Inference Configuration Recover? A Preregistered Check on Qwen3.5-0.8B](https://arxiv.org/abs/2612.05890)

**<font color=#1a73e8>作者：</font>** Theodore O. Cochran  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> MIT CSAIL researchers reported in November 2026 that GPT-6 Astra, editing 131,072 weights of the small reasoning model Qwen3.5-0.8B without training, raised its MATH-500 accuracy from 7.9 to 48.1 percent in thinking mode. The authors attribute the gain to repairing reasoning loops. Their evaluation did not report the model with thinking off, which is its default mode. We preregistered and ran that comparison. Both of the authors' thinking-on scores reproduced. Under the model card's non-thinking benchmark configuration, the unedited model reached 43.4 percent, recovering 82 percent of the accuracy gap between the unedited and edited thinking-on configurations. The edited thinking-on configuration kept a 7.85-point advantage over it, beyond the preregistered 5-point margin, while generating 5.9 times as many tokens per answer. With thinking off, edited and unedited models were statistically equivalent within that margin. On MATH-500, the edit's measured benefit is concentrated in the tested thinking-enabled configuration. Most of the reported improvement can be approached without modifying weights, by a change of inference configuration.

---


### 208. [Diagnosing State Validity in Agent-Generated Code](https://arxiv.org/abs/2612.05893)

**<font color=#1a73e8>作者：</font>** Abhishek Kaushik, Jordan Feldstein, Dalila Pîrvu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In exact search and optimization, programs must decide which partial solutions to represent, update, and retain. An incorrect decision can remove information needed to reach the optimum, even when the program passes every hidden test. We examine fifteen programs written by coding agents for seven exact optimization tasks. Each passed every hidden test and received full verifier reward, yet each is incorrect on a valid input.
We establish each error independently of the task's reference solution, using a proof, an exhaustive oracle, or a permitted plan checked by a simulator derived from the task statement. We then investigate whether the error arises from how the program represents, updates, or retains its working state. Eight programs show evidence of a specific state defect: in six, changing the implicated retention or transition decision restores an independently established comparison value on the input that exposed the error; in two, we exhibit merged or omitted histories without a restoring edit. Five more return the correct answer when switched from an approximate fallback to their own exact branch, without locating the error within the fallback. One fails on an input that activates its fallback, with no edit tested, and one remains unlocalized. No edit establishes global correctness.
Some hidden suites never reached the decisions implicated in these failures; others reached them without exposing an incorrect answer. These cases establish concrete false-positive verifier outcomes, not their prevalence or any effect on training. These failures suggest that evaluations should test not only whether a program produces the correct output, but also whether its state representation, updates, and retention decisions preserve the information required for later decisions.

---


### 209. [Counterfactual First-Success Injection for Text-to-Image Diffusion RL](https://arxiv.org/abs/2612.05897)

**<font color=#1a73e8>作者：</font>** Hayeon Jeong, Jong-Seok Lee, Cho-Jui Hsieh  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Group-relative reinforcement learning (RL) has been widely used to post-train text-to-image models. These methods sample multiple images for one prompt and learn from differences in their rewards. For text-image alignment, the reward often comes from a vision-language model (VLM) judge that checks each requirement of the prompt. However, when no image satisfies a requirement, that requirement provides no learning signal, and the model rarely produces a first satisfying image on its own. We observe that the model itself can satisfy many such requirements when it samples with guidance whose negative prompt is a counterfactual partner that differs from the prompt only in the failed requirement. We therefore propose Counterfactual First-Success Injection (CoFI). When no image satisfies a requirement, CoFI generates additional images using the partner as the negative prompt and injects only those that satisfy the requirement into the group. CoFI trains on these images with DiffusionNFT, replaying them when the same failure recurs and giving full credit to images that satisfy every requirement. From the prompt alone and without guidance, the trained model satisfies held-out requirements of this kind on 43.9% of images, compared with 39.8% for DiffusionNFT. Its images also satisfy more of the prompt's requirements, with similar image quality. It outscores DiffusionNFT on GenEval, DPG-Bench and Arena-T2I Hard, whose prompts it never trained on.

---


### 210. [Where Did This Come From, and Why? Giving Agents the Computation and Intent Behind Every Output with marimo-lens](https://arxiv.org/abs/2612.05904)

**<font color=#1a73e8>作者：</font>** Péter Ferenc Gyarmati, Trevor Manz, Dominik Moritz 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Analysts delegate data work to coding agents and ask for changes by pointing at an output, such as a chart bar or a report number. Yet current tools pass the agent only that output, often as a screenshot, and leave out how it was computed and why. Without the earlier requests behind the computation, the agent can satisfy a new request but silently undo an earlier one. Drawing on 7,293 Observable notebook histories, we therefore introduce Lens, which builds and navigates an extended provenance graph, the Lens graph, spanning view, computation, and intent. With Lens, analysts point at outputs through its interface, and agents call Lens tools to read the computation and earlier requests behind them, then point back. We implement Lens in marimo-lens for marimo, a reactive Python notebook. In three experiments on public team notebooks, we found that every agent with marimo-lens located the computation behind a pointed output more accurately and reported earlier requests on it, with far fewer input tokens for agents that cannot read images. When a new request conflicted with an earlier one, agents with marimo-lens undid the earlier change far less often. We release marimo-lens as open source and report its early use.

---


### 211. [More Than One Way to Crack an Egg: Manner-Conditioned Egocentric Video Generation of Everyday Actions](https://arxiv.org/abs/2612.05906)

**<font color=#1a73e8>作者：</font>** Prajwal Gatti, Simon Jenni, Fabian Caba Heilbron 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Two people rarely perform the same action the same way. One may use a different grasp, hand, tool, or speed, yet reach the same outcome. We call these different ways of performing an action 'manners'. In contrast, current video generators often default to a single common manner when generating daily actions. We introduce manner-conditioned generation, the task of envisaging an action in a desired manner within a given scene. As manners are often hard to describe but easy to demonstrate, we specify each with a few reference videos showing it. To obtain these examples, we automatically discover manners in unscripted egocentric videos, where people act as they habitually would, yielding 610 manners across 50 everyday actions in the HD-EPIC dataset. To control the manner at generation time, we propose manner inversion, which learns a few text-space token embeddings from the reference videos on a frozen video generator. We find that manner is set in the earliest denoising steps, so we learn and apply these manner tokens at high noise levels. We also introduce a tractable benchmark of three contrasting manners per action, over 10 actions. We compute manner accuracy using an MLLM judge that matches each generated video to its manner and vice versa. Our method achieves a manner accuracy of 0.56, surpassing motion transfer (0.44) and text prompting (0.38) baselines, while preserving scene consistency and realism.

---


### 212. [On the role of Learning Rate in a Mixture-of-Experts ResNets](https://arxiv.org/abs/2612.05919)

**<font color=#1a73e8>作者：</font>** Mateusz Pyla, Stanisław Jastrzębski, Igor Podolak  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Increasing the learning rate (LR) tends to improve generalisation and robustness. We investigate the role of step size for Mixture of Experts (MoE) models - an increasingly popular paradigm in modern deep learning. Apart from standard learning dynamics, the MoE layers make explicit, in spectable decision for every input. In this work, we analyze mostly MoE ResNets on CIFAR dataset. We observe that larger LR induces route independence for models with equal training error and load balanced. These are particularly visible at the distribution shift cases. We provide geometry-based rationale supporting this phenomenon. We show that the effect is noticeable across various settings with multiple control experiments offering comprehensive empirical benchmarking.

---


### 213. [ESTA-Mem: Compiling Multi-Agent Trajectories into Auditable Memory for High-Resolution Visual Reasoning](https://arxiv.org/abs/2612.05939)

**<font color=#1a73e8>作者：</font>** Ziwei Yan, Yunkai Dang, Tianyu Ding 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Cognitive science shows that human visual memory binds observations to their sources for reliable decisions. In recent years, multimodal large language models (MLLMs) have approached human visual reasoning ability, but processing high-resolution images remains challenging. Existing agent methods enhance the visual perception ability of MLLMs, and multi-agent systems further improve complex reasoning by splitting tasks and assigning them to specialized roles. However, as multi-agent interactions increase, the shared history grows longer without clear links between visual findings and reasoning conclusions. Inspired by cognitive science, we propose ESTA-Mem, an Event-Sourced, Typed, and Auditable Memory system that integrates interaction history into an evolving task state. Linked structures explicitly bind candidate answers to corresponding observations and verification records, while a memory agent proposes updates. Each agent receives these relations through a view tailored to its role, avoiding repeated reconstruction from mixed histories. This clarifies the current task state and next steps for each agent, making memory an active driver of multi-agent visual reasoning. We test our method on five high-resolution benchmarks. ESTA-Mem improves the baseline by 2.6 and 4.2 percentage points on V$^\star$ and TreeBench, respectively, and outperforms the compared memory methods. Results show that memory organization itself matters, improving visual reasoning without stronger models or longer reasoning.

---


### 214. [TraceMetis: Towards Agent Comprehensibility](https://arxiv.org/abs/2612.05953)

**<font color=#1a73e8>作者：</font>** Zhao Zhang, Chao Peng, Peijie Dong 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents now carry out tasks that span hundreds of steps over hours or days, and people increasingly review such runs only at milestones or after they finish. To trust a run, a reviewer must tell which subgoals the agent pursued, which attempts failed, why it changed approach, and what caveats qualify its result; we call this property agent comprehensibility. The trace of a run records every action, yet it answers none of these questions directly: it interleaves actions from different goals, scatters actions serving the same goal across the log, and provides no grouping between a single action and the whole run. Following evidence that people understand purposeful activity as a hierarchy of goals, we reorganize the trace into a goal tree, which attaches each action to the goal it served and each goal to the larger goal it served, up to the user's task, and states for every goal what it set out to do and what it produced. We present TraceMetis, which reconstructs goal trees from unmodified logs of agents such as WorkBuddy, Claude Code, Codex, Cursor, Pi, and Antigravity, and updates them while the agent runs. Because the purpose of an action often becomes clear only from later actions, TraceMetis revises the tree with an LLM as each batch arrives and checks every revision with code. A web viewer draws child goals inside their parents, marks only exceptions such as failures, and links every statement to the raw actions behind it. In a blind pairwise study, 14 agent users compared trees built by six LLMs on 142 of their own sessions. They judged 78.7% of the trees helpful for understanding the run, rising to 86.8% for sessions longer than 450 actions. Trees from GPT-6.1 Sol, Gemini 4 Carbon, and Claude Opus 5.5 were preferred in about 73% of comparisons against the other three LLMs, and preferred trees tended to have more goals and levels.

---


### 215. [HypOC: Hypothetical Output Conditioned Prompting for Ranking-Based Classification](https://arxiv.org/abs/2612.05954)

**<font color=#1a73e8>作者：</font>** Benoît Ronval, Pierre Dupont, Siegfried Nijssen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Selecting a limited number of instances from a large set of candidate texts is challenging. Approaches based on LLMs have weaknesses for such tasks: LLMs are not interpretable, an important requirement when the decisions impact humans; LLMs may display sycophancy, where the LLM is overly positive to seek human approval; and LLMs may be sensitive to prompt injection. In this paper, we introduce the HypOC method to evaluate and classify texts in this setting. The approach conditions an LLM on the possible outcomes, running them independently, before relying on external, simple classification models, enabling interpretability and limiting sycophancy. HypOC relies on ranking to produce the final selection, as rankings are often used in these tasks and help in providing interpretable decisions. As a primary test case, we use the evaluation of submissions to AI conferences. HypOC achieves strong performance on metrics for the paper selection task, outperforming standard LLM approaches and simpler versions of our framework, while being interpretable and sycophancy-aware.

---


### 216. [Tracing Perceptual Transfer in Vision-Language Models via Model Merging](https://arxiv.org/abs/2612.05958)

**<font color=#1a73e8>作者：</font>** Jiashu Li, Tianyu Gao, Qinglong Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Despite recent progress in visual mathematical reasoning, perception remains a major bottleneck for Vision-Language Models (VLMs). However, it remains unclear where perceptual transfer occurs within the visual hierarchy of VLMs and how its representational and functional effects vary across layers. To investigate this question, we use model merging as a tool and apply it to the perception modules of VLMs, while keeping the language model frozen, allowing us to understand how perceptual transfer occurs across layers. Across multiple VLMs, this intervention yields gains on several visual mathematical reasoning benchmarks (MathVista, MathVerse, MathVision), providing evidence that perceptual capabilities can be transferred without modifying the LLM. To understand where these gains arise, we further analyze perceptual transfer across the visual hierarchy. Layer-wise probing shows that primitive geometric attributes become linearly accessible relatively early in the visual hierarchy, whereas relation-sensitive information becomes more prominent in intermediate layers. We further perform backward and forward layer replacement to examine the functional effects of perceptual transfer. Removing merged parameters from intermediate layers causes the largest performance degradation, while inserting them into the base model yields the largest performance gains in the same layers. Together, these complementary analyses reveal a non-uniform layer-wise organization of perceptual transfer, with relation-sensitive information and its strongest functional effects concentrated in middle layers. These findings provide a layer-wise account of how perceptual knowledge is represented and transferred within VLMs, offering insights for targeted perception-side adaptation.

---


### 217. [RLVR Makes Agents Win More, but Not Necessarily Reason More Reliably](https://arxiv.org/abs/2612.06002)

**<font color=#1a73e8>作者：</font>** Wenhao Lu, Josua Spisak, Jae Hee Lee 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning from verifiable rewards (RLVR) can substantially improve the task performance of language and vision-language agents. Yet outcome gains do not reveal the quality of an agent's visible reasoning. In interactive settings, this concern extends across turns as observations and action outcomes accumulate, making it important to assess how reliably an agent maintains a running account of the ongoing interaction, especially when its traces are used for human understanding or auditor oversight. To address this need, we systematically evaluate reasoning traces from interactive agents throughout RLVR, with reasoning trace reliability as a multidimensional target operationalized by three rubrics: grounding in the current observation, coherence between reasoning and the selected action, and temporal consistency with interaction history. Empirical results show that task performance and trace reliability may improve together across training, yet within a fixed checkpoint, traces from higher-performing trajectories are often not materially more reliable. Reliability also tends to decline toward later interaction turns, even in trajectories that ultimately succeed. Qualitative trace audits further show that agents often carry stale or unsupported task-state beliefs into later-turn reasoning after failed actions. Together, these analyses clarify the limits of RLVR in producing reasoning that remains reliable throughout an interaction, even when it appears plausible, and identify where multi-turn oversight and efforts to recover trace reliability should focus.

---


### 218. [LayersAsFrames: Image Layer Decomposition as Video Generation](https://arxiv.org/abs/2612.06004)

**<font color=#1a73e8>作者：</font>** Raghudeep Gadde, Manushree Vasu, Varun Jampani 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image layer decomposition unlocks fine-grained editability from flattened visuals by recovering an ordered stack of editable RGBA layers. Existing generative methods achieve this by heavily retrofitting image diffusion models with dedicated RGBA autoencoders, custom layer-axis modifications, and large proprietary datasets. Instead, we uncover a simpler, more natural foundation in pretrained image-to-video (I2V) diffusion models, whose innate priors for occlusion, amodal completion, and variable-length sequence generation align directly with layer decomposition. LayersAsFrames reformulates layer decomposition as I2V generation, treating the input composite as the first frame and its depth-ordered layers as subsequent frames. To preserve frozen RGB video autoencoders without modification, we render each RGBA layer over black and white backgrounds, recovering color and transparency analytically without training a dedicated RGBA autoencoder. We train using LoRA on only 19.3K public Crello designs across Wan2.2 and LTX-2.5 and achieve the best IoU@5 and lowest L1 on Crello (second only to proprietary LiWi at IoU@0), outperform all baselines in zero-shot IoU@0 on LICA and PrismLayersPro, and run 4.2-7.8x faster than Qwen-Image-Layered. On textile color separation, fine-tuning on only 150 artworks outperforms prior methods in L1 and PSNR.

---


### 219. [Laplacian Flows for Policy Learning](https://arxiv.org/abs/2612.06006)

**<font color=#1a73e8>作者：</font>** Xingrui Gu, Chuyi Jiang, Luckeciano Carvalho Melo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern AI systems improve task performance through local policy updates, yet gains on the current training objective can come at the expense of previously acquired behaviours, a risk that conservative single-step updates alone do not eliminate. To guide adaptation with a reference to accumulated experience, we draw on geometric measure theory and model historical policies as samples from an experience-induced, locally low-dimensional manifold in Wasserstein space. We introduce Policy Laplacian Trace (PLT), an evolving trajectory map that uses geometric relations among relevant historical policies to regularise subsequent updates. Unlike Wasserstein constraints imposed only between successive iterates, PLT relates each candidate update to multiple historical policies. A history-induced graph Dirichlet energy translates these geometric relations into a Laplacian-type correction to the task-driven update, bringing trajectory-level geometric context into local optimisation. Learning shapes the map, while its evolving graph geometry guides subsequent policy updates. We instantiate PLT in reinforcement learning and language-model training, using a scalable semantic-transport proxy for the latter. Experiments with PPO and MAPPO on Atari, MuJoCo, and StarCraft II show improvements in final performance and sample efficiency. Controlled language-model stress tests show gains in robustness to contradictory evidence, long-range factual recall, and few-shot generalisation. On the recall task, Qwen3-4B improves weighted token accuracy by 4.83%, with a 3.56% increase in median training-step time under the tested configuration. This feedback between policy evolution and its geometric map suggests a potential role for experience-induced geometry in recursive learning.

---


### 220. [DriveZip: Geometry- and Semantics-Guided Visual Token Compression for Driving Vision-Language-Action Models](https://arxiv.org/abs/2612.06007)

**<font color=#1a73e8>作者：</font>** Lin Sha, Qinghai Miao, Min Huang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-resolution images and multi-view, multi-frame observations impose substantial inference costs on vision-language-action models for autonomous driving. Reducing these costs through visual token compression requires preserving planning-relevant information about traffic participants and drivable space, which involves two coupled decisions: how to select representative tokens and how to assign and aggregate source patches around them. To address this challenge, we introduce DriveZip, a geometry- and semantics-guided compression framework that operates within the vision transformer to reduce computation in subsequent visual blocks and the language model. For representative selection, DriveZip combines predicted actor and road support with visual diversity to prioritize driving-relevant regions while maintaining visual coverage. To construct informative representations around the selected tokens, it complements image-plane proximity with predicted relative depth for patch grouping and learns aggregation weights under the trajectory planning objective. At 10% post-compression token retention, DriveZip achieves the lowest average collision rates among the evaluated compression methods on both nuScenes planners. On NAVSIM, it achieves a Predictive Driver Model Score of 87.55, exceeding the strongest compression baseline by 3.28 points and retaining 95.2% of the uncompressed planner's score. On the evaluated NeuroNCAP rollouts, DriveZip obtains mean and macro scores of 2.22 and 2.07, compared with 2.14 and 2.02 for the uncompressed planner. Alongside these planning results, DriveZip delivers end-to-end speedups of $1.32$--$1.64\times$ across four inference configurations, including $1.40\times$ under SGLang compared with $1.18\times$ for the fastest compression baseline.

---


### 221. [CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows](https://arxiv.org/abs/2612.06015)

**<font color=#1a73e8>作者：</font>** Jiale Liu, Guanguan Ke, Shaokun Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents show strong promise for automating mechanical part development, from reading drawings and standards to computer-aided design and physics simulation. However, existing benchmarks remain fragmented, mostly testing single-turn shape generation without structural physics or relying on model-based judges. We introduce CADAgentBench, an agentic benchmark for end-to-end mechanical engineering workflows across closed-ended reconstruction and open-ended structural design optimization. Each task provides an interactive sandbox with 3D rendering and an in-loop solver, while an isolated rule-based verifier grades true-scale geometry and unseen load checks. We ground 200 public tasks in real industrial parts and published standards, perturbing dimensions to limit reliance on prior knowledge and verifying task solvability. We benchmark 11 frontier LLM agents, finding that the strongest achieves 75.0% overall and different model families lead two different tracks. Trajectory analysis further reveals that dense drawings remain hard despite 3D rendering, whereas design agents overfit in-loop checks and fail the final judge. These findings provide practical guidance for the broader research community.

---


### 222. [CAMP: Selection-Free Test-Time Out-of-Distribution Detection with Vision-Language Models](https://arxiv.org/abs/2612.06022)

**<font color=#1a73e8>作者：</font>** Hyunwoo Park, Saerin Lim, Seoung Bum Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Out-of-distribution (OOD) detection, which identifies test samples outside the in-distribution (ID) classes, is essential for reliable open-world deployment. Pretrained vision-language models enable zero-shot OOD detection using ID class names, and test-time methods further adapt the detector using an unlabeled test stream. However, existing test-time methods typically update their memories or proxies using only high-confidence samples. This selection bias overrepresents easy samples and excludes ambiguous ones, potentially limiting detection performance. To address this issue, we propose covariance-adjusted mean-difference projection (CAMP). Our key observation is that OOD samples shift the stream mean away from the ID mean toward the OOD feature region. CAMP computes the stream mean with equal weights and estimates the ID mean with confidence weights, both from all recent samples. It then adjusts their difference with the ID covariance to suppress variation within the known classes. Finally, each sample is scored by its projection onto this adjusted direction. CAMP requires no additional training or sample selection. Under the ideal condition, its score can be interpreted as a least-squares linear approximation of the density ratio between the stream and ID distributions. Across benchmarks built on ImageNet-1K, CIFAR-10, and CIFAR-100, CAMP achieved the best average performance in six of seven settings against zero-shot and test-time methods. On the ImageNet-1K benchmark, its false positive rate at a 95% true positive rate was 5.30%, compared with 9.98% for the strongest competing method. Further analyses showed that using all samples, rather than only confidently classified ones, improves CAMP's detection performance.

---


### 223. [A Two-Stage LLM-Driven Generalized Framework for Joint Order-Rack Optimization in RMFS](https://arxiv.org/abs/2612.06025)

**<font color=#1a73e8>作者：</font>** Hao Chen, Jiayuan Li, Jiyu Yao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In Robotic Mobile Fulfillment Systems (RMFS), joint optimization of order assignment and rack selection (JOARS) is critical to picking efficiency. However, dynamic order volumes and workstation capacities give rise to distinct picking demand scenarios, while most existing methods are designed for a specific scenario and lack generalizability. To address this limitation, this paper proposes a two-stage LLM-driven generalized framework for JOARS. The first stage adaptively generates initial assignment solutions for both full-orders and partial-orders assignment scenarios through an agentic reasoning process. The second stage deterministically verifies candidate solutions, attempts LLM-based repair when violations are detected, and improves only verified solutions. Experiments on 50 test cases grouped into 10 configurations across two scenarios show that every final output passed deterministic verification.

---


### 224. [Multi-Hop Attention Graph Sampling for Masked Diffusion LLMs](https://arxiv.org/abs/2612.06029)

**<font color=#1a73e8>作者：</font>** Harel Mendelman, Shaked Brody, Roi Ronen 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Masked Diffusion LLMs can accelerate language generation through parallel decoding, but unmasking incompatible token combinations can degrade quality. Recent attention-based dependency-aware samplers construct a graph where the masked positions are nodes and the edges correspond to direct attention map weights. Though achieving impressive acceleration, these consider only direct or single-hop relations in the graph, disregarding multi-hop connectivity. We introduce GRID -- Graph Resistance Independent Decoding -- a training-free sampler that replaces the direct-edge coupling score with effective resistance, a parameter-free connectivity measure that aggregates both direct and indirect routes between masked positions. To analyze how samplers perform on complex multi-hop graph structures, we introduce Dep-Bench, a controlled benchmark with five datasets spanning four graph structures and known dependencies at varying depths. On Dep-Bench, GRID's advantage over direct-edge methods grows consistently with depth. On ParallelBench, a public benchmark focused on parallel decoding, GRID achieves up to 2x decoding-step speedup over the fastest competing sampler, for a given quality threshold of 95% of the category-level top-1 score. Finally, across 16 leading model and LLM reasoning benchmark combinations, GRID achieves 3-10x speedup over top-1 decoding and 7-11% improvement over the fastest competing sampler, at comparable accuracy. The combined results validate that multi-hop connectivity is a valuable and underutilized signal for dependency-aware parallel decoding.

---


### 225. [Multilingual classification across the Alzheimer's disease continuum comparing linguistic features with fine-tuned language models](https://arxiv.org/abs/2612.06063)

**<font color=#1a73e8>作者：</font>** Yonghua Huang, Ercong Nie, Hong Jiang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Speech and language provide scalable, non-invasive signals of cognitive change across the Alzheimer's disease (AD) continuum, but how such information is best represented computationally in multilingual settings remains unclear. We pooled 1,019 picture-description transcripts in English, Chinese, and Greek and compared three approaches for three-group classification of healthy controls (HC), mild cognitive impairment (MCI), and probable AD (pAD): a feature-based machine-learning pipeline combining lexical-morphosyntactic, semantic, and LLM-as-a-judge discourse features; conventional fine-tuning of multilingual pretrained language models; and prompt-based fine-tuning. The feature-based model using all feature families achieved a macro-F1 of 0.568. The highest observed scores for vanilla and prompt-based fine-tuning were 0.700 (XLM-RoBERTa-base) and 0.705 (multilingual BERT), respectively. The 0.005 difference is descriptive. The findings characterize prediction within a pooled multilingual benchmark. Exploratory analyses showed that feature associations and held-out-language performance varied across languages and corpora.

---


### 226. [EVA-Reason: Learning Adaptive Evidence Acquisition for Neuroimaging Reasoning](https://arxiv.org/abs/2612.06066)

**<font color=#1a73e8>作者：</font>** Mohammad H. Abbasi, Gustavo Chau Loo Kung, Ehsan Adeli  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Strong multimodal models often struggle to answer difficult neuroimaging questions directly from MRI. We show that these failures are not simply explained by a lack of predictive signal: on the same controlled task, an end-to-end CNN reaches 0.962 balanced accuracy and a Qwen2.5-VL post-projector linear probe reaches 0.897, while direct generation is at chance (0.333) and rises only to 0.743 after language-side fine-tuning. We then evaluate nine frontier and open-weight multimodal models with and without quantitative measurement tools. On the hardest questions (L3), Tool-OFF accuracy ranges from 36.4% to 56.4%; four frontier models improve significantly with tools, reaching 75.6% to 80.0%, while other models improve little or degrade, showing that tool access alone is insufficient. We introduce EVA-Reason, a framework for learning adaptive evidence acquisition in neuroimaging. We construct multi-step evidence-seeking trajectories using Claude Sonnet 4.6 and Gemini 2.5 Pro and use them to fine-tune a 3B VLM. On held-out questions drawn from NeuroQA, under normalized exact-match scoring, EVA-Reason achieves 96.4% overall accuracy and 89.3% L3 accuracy. A matched static control supplied upfront with a prespecified relevant-evidence set reaches 94.6/88.9%; EVA-Reason reaches the same L3 accuracy without any prespecified mapping, exceeds a trained one-shot selector by 6.7 L3 points, and transfers without retraining to question forms absent from training (71.3% vs. 39.6% for answer-only supervision). Under zero-shot exact match, EVA-Reason reaches 89.3% L3 versus 80.0/79.6/79.1% for Sonnet 5/Gemini 2.5 Pro/GPT-5.5; with three demonstrations and option-prefix scoring, the gaps to Sonnet 5 and GPT-5.5 are not significant. EVA-Reason requires no frontier-model calls at inference and runs locally on a single GPU.

---


### 227. [Scaling Neural Network Verification with Distributed $αβ$-CROWN](https://arxiv.org/abs/2612.06067)

**<font color=#1a73e8>作者：</font>** Lei Huang, Yifei Li, Xuanle Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Neural network verification provides formal guarantees on model behavior, yet hard verification problems still take hours to days because state-of-the-art verifiers cannot make effective use of the many GPUs available today. The core components in neural network verifiers, including bound propagation and branch-and-bound, are challenging for scaling: bound propagation produces linear bounds far larger than the network itself, and branch-and-bound explores a search tree that is unpredictable and revealed only at runtime. We present Distributed $\alpha\beta$-CROWN, which parallelizes bound propagation across GPUs by bounding objectives, keeps the memory of $\alpha$-CROWN's slope optimization bounded across its dependent bound passes, and scales branch-and-bound with a global search frontier that decouples the order of domains from their data. On 32 NVIDIA B200 GPUs, Distributed $\alpha\beta$-CROWN certifies Lyapunov neural controllers about $30\times$ faster, reducing verification time from up to two days to 90 minutes, and accelerates CROWN bound computation on VGGNet by about $27\times$. With eight GPUs, parallel $\alpha$-CROWN certifies five new VGGNet robustness properties on which $\alpha$-CROWN runs out of memory on one GPU. On 24 L40S GPUs, parallel CROWN accelerates bound computation on a 450M-parameter vision-language-action model by $20\times$, certifying that the actions of SmolVLA stay within $2\times10^{-3}$ of their nominal values under $\ell_\infty$ perturbations of radius $10^{-4}$ to the robot state.

---


### 228. [HealthOpsBench: Administrative Work in Outpatient Neurology](https://arxiv.org/abs/2612.06078)

**<font color=#1a73e8>作者：</font>** Umang Malik, Sohil Bhagat, Mayank Kumar 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agent benchmarks in healthcare have focused largely on clinical work, yet much of what lets a practice treat and bill its patients is administrative. We introduce HealthOpsBench, 40 administrative tasks from US outpatient neurology built from de-identified records of real practices: 6 prior authorizations by fax, 13 by payer portal, 12 claim decisions and 9 referral intakes. To finish a task, an agent must find and reconcile evidence across visit notes, administrative notes, scanned documents and billing history, then deliver the output the next person needs, such as a payer form ready for submission or a justified decision to file or hold a claim. Agents work through a file system, a FHIR-compatible server, and a simulated EHR and payer portal that they operate by computer use. Six frontier models each made three attempts on every task. Gemini 4 Neon had the highest combined completion rate (46.7%), followed by Claude Opus 5.5 (42.1%), but no model led everywhere: Neon was strongest at finding the evidence that matters, Opus at resolving conflicting records and GPT-6.2 Astra on the tasks that require computer use. In an ablation that replaces the EHR screens with API access to the same charts, the models weakest at computer use improved the most, but other failures remained and the best completion rate on these tasks reached 56%.

---


### 229. [PQCMigrate-Bench: Can LLM Agents perform Real-World Post-Quantum Cryptographic Migrations?](https://arxiv.org/abs/2612.06106)

**<font color=#1a73e8>作者：</font>** Krishna Upadhyay, Daniel Liu, A.B. Siddique 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Software that relies on public-key cryptography must migrate to post-quantum cryptography (PQC). Migration requires changes to how software generates and encodes keys, which algorithms it offers to peers, and how it derives shared secrets and produces signatures. Because systems upgrade at different times, migrated software must remain compatible with peers that still use classical algorithms. We present PQCMigrate-Bench, a benchmark of 22 tasks built from real-world PQC changes in 17 open-source repositories spanning nine programming languages. The tasks include bindings to existing PQC libraries, extensions of protocols and key formats, and protocol redesigns. We evaluate GLM 5.3 Flash and GPT-6.2 Sol under a ReAct-style agentic setup, with hidden tests for grading. GLM 5.3 Flash resolved 50% of the tasks and GPT-6.2 Sol resolved 55%. Each migration task involves several components, such as key generation, key encoding, encapsulation, and protocol handshakes. For error analysis, we evaluate each component separately. GPT-6.2 Sol passed all tests for 67% of the components and GLM 5.3 Flash passed for 57%, and most of this difference lies in key encapsulation and decapsulation. We release the benchmark and agentic harness for future research.

---


### 230. [RSPrune: Removal-Sensitivity-Guided Visual Token Pruning for Ultra-High-Resolution Remote Sensing MLLMs](https://arxiv.org/abs/2612.06109)

**<font color=#1a73e8>作者：</font>** Sihang Zhao, Chengjie Jiang, Jing Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Processing ultra-high-resolution remote sensing images with multimodal large language models incurs substantial computational overhead due to long visual token sequences. Existing pruning methods typically remove visual tokens after the vision encoder, reducing the cost of downstream reasoning while leaving the visual encoding stage intact. Pruning at an intermediate vision encoder layer could further reduce this cost, but removing tokens at this stage may disrupt subsequent feature interactions. To investigate this issue, we conduct a layer-wise group-removal analysis and make three observations: (1) text-vision relevance alone can overlook visual groups whose removal substantially affects subsequent feature encoding; (2) these removal-sensitive groups often correspond to task-relevant visual regions; and (3) their relative removal sensitivity is consistent across layers. Motivated by these findings, we propose RSPrune, a training-free method for removal-sensitivity-guided visual token pruning at an intermediate ViT layer. RSPrune simulates group removal to estimate query-conditioned removal sensitivity, which guides token selection. We further formulate fixed-budget selection as a spatially constrained evidence coverage problem that jointly preserves semantic relevance and removal-sensitive contextual information. Compared with unpruned Qwen3-VL-8B, RSPrune improves average accuracy across three datasets from 41.6% to 47.1%. On XLRS-Bench, it prunes 80% of visual tokens, achieving a 6.43x inference speedup and reducing FLOPs by 55.8% relative to the same baseline.

---


### 231. [Emergent Symbols or Reasoning Shortcuts?](https://arxiv.org/abs/2612.06114)

**<font color=#1a73e8>作者：</font>** Xin Zhang, Victor S. Sheng  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Can large language models truly form symbolic representations on their own during reasoning? Recent research provides a positive answer on a simple task. A model continues "cat dog cat sun moon" with "sun" and "cat dog dog sun moon" with "moon". Internally, a variable recording whether each token is A or B in an ABA or ABB pattern is considered an emergent symbol. It is unclear whether the network reads the role from the pattern or from the token itself, the latter being a known reasoning shortcut in neuro-symbolic learning. We prove when the training data cannot distinguish between these two approaches, for example, when "cat" and "sun" always appear as A, and "dog" and "moon" always appear as B. Even the common test of swapping all token roles can be fooled by a false solution. Semantic loss, fixed symbolic programs, and training with swapped internal states cannot completely eliminate these solutions, but adding training prompts with various role swaps or using an architecture that only considers which tokens are equal can eliminate them. In experiments with fixed roles and a large vocabulary, a 6-layer transformer trained from scratch initially reads the pattern, then, while maintaining training accuracy, switches to remembering the role of each token. This demonstrates the known transience of in-context learning, while standard interventions on this variable remain successful. With the same training amount, 12-layer transformers mostly keep reading the pattern. Pre-trained Gemma 2 and Llama 3.1 still read the pattern after fine-tuning with fixed roles.

---


### 232. [Drift Monitor: Calling a Smarter Model Only When a Cheaper Agent Drifts](https://arxiv.org/abs/2612.06122)

**<font color=#1a73e8>作者：</font>** William Bird  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Cheaper language-model agents are capable but drift more: they wander from what the user asked while still producing plausible work. Asking a smarter model to review every step costs more than the agent, so the cheap agent usually runs unwatched. We fine-tune a 3.35B open model, tiny-aya-global, to read an agent session from outside and emit one digit for how far the work has drifted from the request. Its digit probabilities give a 0-100 score; above a threshold, a stronger advisor model is called. Training data pairs each of 16 drift patterns with a near-identical on-course twin that differs only in what the user authorised, rendered at six levels of visibility, plus 1,902 recorded real sessions, 90,365 rows in all. On 770 held-out real sessions, AUROC rises from 0.552 to 0.960 and false alarms on clean steps fall from 100% to 5.4%. Given the same prompt, two frontier models raise 5-6 times more false alarms at equal recall. On a live agent (256 sessions, 6 of 16 tasks unseen), the monitor-gated advisor removes every unrequested file the agent left behind (2.48 per session to 0) and raises task checks passing from 84% to 99%, using 29% of the advisor calls of per-turn review on drifting sessions and 2% on clean ones. We report where it fails: deletions, agents that refuse correction, and drift inside a requested file.

---


### 233. [PlanSimArt: Image-Grounded Structural Planning with a Multimodal Large Language Model for Simulation-Ready Articulated Asset Generation](https://arxiv.org/abs/2612.06124)

**<font color=#1a73e8>作者：</font>** Xiaoye Wang, Yang Miao, Runyi Yang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Simulation-ready articulated assets require more than visible surfaces: part decomposition, kinematic structure, and physical properties must all be inferred from a single partial view. We observe that an object's structure can be specified far more coarsely than its geometry, and propose PlanSimArt, which first plans an articulated object and then decodes its geometry under that plan. A multimodal large language model produces an explicit structural plan, comprising part semantics, 3D part layouts, image-space part grounding, joint parameters, and physical attributes. A query-based decoder aggregates contextual representations from the full multimodal conversation with dense image features, enabling parallel prediction of whole-object geometry codes. Since an accurate plan can become a shortcut that allows the geometry decoder to bypass visual evidence, we introduce structural-context corruption during training and supervise decoded shapes with input silhouettes, keeping geometry grounded in visual evidence. The planned layout and decoded shape then condition part synthesis and kinematic assembly, yielding assets directly exportable to URDF and MJCF. On 1,310 objects from PhysXNet and PhysX-Mobility, PlanSimArt achieves the best geometric fidelity and 3D part-layout accuracy among existing methods while remaining competitive in physical-attribute prediction, with roughly $5\times$ less training compute and a $20\times$ faster structured-prediction stage than the strongest prior approach. Its image-space grounding further enables a fully automatic pipeline with negligible loss in quality, and the generated assets support robotic manipulation in reconstructed scenes.

---


### 234. [Celeritas: Architecture-Aware FHE Kernel Generation Across Diverse GPUs](https://arxiv.org/abs/2612.06132)

**<font color=#1a73e8>作者：</font>** Siddharth Jayashankar, Michael B. Sullivan, Simon Langowski 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> GPUs have emerged as the preferred platform for FHE acceleration. However, modern GPU architectures differ in memory bandwidth, arithmetic throughput, and native instruction support. Consequently, optimizations tuned for one GPU are often suboptimal, or even counterproductive, on another. This problem is compounded by aggressive kernel fusion, which produces diverse call shapes that favor different execution strategies. To address these challenges, we present Celeritas, a code-generation framework that specializes CKKS kernels to the target GPU and fused kernel shape. Guided by an architectural analysis of FHE bottlenecks, Celeritas adapts algorithms and implementations to each GPU's limiting resource, tailoring traffic- or instruction-reducing optimizations to the target GPU's hardware balance. Additionally, Celeritas leverages Tensor Cores in various formats, and implements kernel variants that specialize work mapping and tiling strategies to kernel dimensions. On the NVIDIA B300 GPU, Celeritas runs CKKS bootstrapping in 6.6 ms, 2.0x faster than Cerium, and in 3.8 ms with multi-GPU scaling. Applications run 1.8-2.2x faster: on eight B300s, ResNet-50 classifies an encrypted ImageNet image in 0.89 s, encrypted BERT-Base runs in 4.5 s, and Llama3-8B prefill runs in 22 s. Celeritas on a next-generation VR200 GPU bootstraps in 4.4 ms, and four VR200s roughly match the speed of eight B300s.

---


### 235. [S$^2$Mem: From Sparse Cues to Decision-Relevant Memory in Vision-Language-Action Models](https://arxiv.org/abs/2612.06133)

**<font color=#1a73e8>作者：</font>** Jiahang Bai, Leyang Wang, Zixuan Huang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Memory-augmented Vision-Language-Action (VLA) models hold strong promise for long-horizon robotic manipulation, yet their effectiveness remains limited by dual sparsity: (1) decisive visual cues are fleeting during execution, and (2) most demonstrated actions are predictable from the current view alone, causing standard action fine-tuning to erode historical readout and action reliance. To tackle this dual-sparsity challenge, we propose S$^2$Mem, a memory framework that enables VLA policies to retain, interpret, and actively act upon past visual evidence. Specifically, S$^2$Mem addresses this challenge through three key designs: (1) Multi-Scale Event Memory, which combines a recent visual window, discrete cosine transform (DCT)-encoded proprioceptive history, and a dynamic keyframe bank to retain critical frames at eviction using visual cues and retrospective motion; (2) Representation-Preserving Adaptation, which constrains Vision-Language Model (VLM) updates via Low-Rank Adaptation (LoRA) while fully adapting the action expert to preserve historical readout without auxiliary visual question answering (VQA) or subtask text supervision; and (3) Masked Past-Event Reconstruction, which trains memory queries to recover frozen DINOv2 features of masked historical events to compensate for sparse action supervision. Among the compared methods, S$^2$Mem achieves state-of-the-art performance, with success rates of 96.3% on RoboTwin-MeM, where it outperforms EventVLA by 21.1 percentage points (pp), as well as 85.3% on RMBench (+17.5 pp) and 80.9% across seven real-world settings on two bimanual platforms (+41.4 pp). Furthermore, counterfactual visual-history interventions yield 92.0% target-switch accuracy, confirming closed-loop reliance on past visual evidence.

---


### 236. [StageGate-RSI: Stage-Decoupled Attribution and Statistically Gated Recursive Self-Improvement for Agentic Vulnerability Discovery](https://arxiv.org/abs/2612.06134)

**<font color=#1a73e8>作者：</font>** Jingyang Lu, Jingwei Zhang, Jialin Yu 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autonomous vulnerability discovery agents powered by large language models (LLMs) hold promise for auditing production codebases, yet enabling them to recursively self-improve (RSI) from their own execution trajectories faces three obstacles: (i) historical benchmark contamination that leaks ground-truth labels or inverts pre/post-fix polarity; (ii) a post-fix specificity collapse, where end-to-end agents achieve high pre-fix recall (74.84%-76.96%) but near-random post-fix specificity (39.22%-43.12%); and (iii) high-variance stochastic optimization, where a 14%-15% per-sample trajectory flip rate causes naive reflective evolution to overfit validation noise or trade recall for specificity. We introduce StageGate-RSI, a framework for evaluating and recursively self-improving such agents. First, we construct two zero-leakage paired benchmarks (PairVuln-Multi, 203 commit pairs; PairVuln-Single, 1,241 commit pairs) via a five-stage automated curation pipeline. Second, we decouple Stage-1 hypothesis generation from Stage-2 agentic verification using Teacher-Forced Hypothesis Cards. Third, we design a seven-slot RSI outer loop featuring four-quadrant contrastive pair reflection and a pre-registered multi-gate statistical defense protocol. Stage-decoupled attribution reveals that 56.9% of end-to-end post-fix false positives on PairVuln-Single stem from Stage-1 post-fix topic shift; pre-fix hypothesis forcing lifts post-fix specificity by 32.36 percentage points to 75.48% and paired accuracy by 14.25 points to 73.23%. Under location-only cards, about 70% of Stage-2 post-fix false alarms pivot to unrelated secondary code smells. Finally, our gated RSI outer loop neutralizes the Winner's Curse and threshold shifts, achieving a confirmed 2.26 percentage point search gain and a 1.83 point held-out validation gain (6.67 points specificity) via section-bounded base rubric evolution.

---


### 237. [Signals, Not Verdicts: Stateful Runtime Protection for Tool-Using Agents](https://arxiv.org/abs/2612.06137)

**<font color=#1a73e8>作者：</font>** Tiancheng Zhu, Mingjie Chen, Mingxue Zhang 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Tool-using agents run multi-step workflows under varying risk tolerances, yet existing monitors couple context handling with verdict generation: growing or truncated transcripts drop early constraints and raise false alarms, while slow autoregressive decoding hardcodes one blocking policy. We present PrismGuard, a runtime protection framework built around structured risk signals rather than monolithic verdicts. A State Tracker incrementally summarizes confirmed history into two isolated, verdict-free fields: Task Intent (user goals and restrictions) and Execution Environment (action progress and source-tagged observations), keeping pending tool arguments literal. A question-conditioned Signal Guard reads this state, the pending call, and typed safety questions in one forward pass, scoring all legal answer options in parallel with zero decoded tokens. Deterministic rules combine these signals, letting operators tune blocking strictness or append questions for unseen domains without retraining. Across four offline action-safety benchmarks, PrismGuard reaches up to 91.02% F1 and outperforms baselines by up to 10.60 F1 points on multi-step STAC attacks, while generative state compression cuts false-positive rates (FPR) on every benchmark by up to 22.95 percentage points over fixed truncation. On unseen contextual privacy risks (PrivacyLens), appending three questions to the frozen TS-Bench Guard yields 75.13% F1 at 10.73% FPR, outperforming prompt-adapted baselines by 3.89 to 49.75 F1 points with 57.63 points lower FPR than persistent security memory. In closed-loop deployments with host replanning, the same frozen Guard cuts Qwen3.6 attack success from 36.58% to 8.26% on AgentDojo and 36.36% to 15.19% on AgentDyn, retaining 89.41% AgentDojo benign utility at 138.7 ms mean Guard wait time, 5.2x to 115x faster than baselines.

---


### 238. [USC AIHub: Design and Empirical Characterization of Shared Generative AI Infrastructure for Higher Education](https://arxiv.org/abs/2612.06141)

**<font color=#1a73e8>作者：</font>** Nathan Elger, Jun Zhou, Ben Torkian 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Universities face growing demand for generative AI while managing constraints in GPU capacity, service governance, and model integration. We present USC AIHub, a university-hosted generative AI service integrating Open WebUI, LiteLLM, Ollama, and vLLM on a server equipped with four NVIDIA H100 GPUs. We characterize the platform through four representative workload families: academic question answering, agentic programming, retrieval-augmented generation (RAG), and multimodal image understanding, complemented by a concurrent inference benchmark.
On 1,500 MMLU requests across five models, Nemotron achieves 92.7\% end-to-end task success, while GPT-OSS-20B achieves 91.3% with a median latency of 0.62 seconds. Direct GPT-OSS-20B generation passes 92.1% of HumanEval tasks, outperforming the evaluated Codex configurations while requiring substantially less runtime and fewer reported tokens in the first Codex run. RAG improves task success from 93.9% to 99.0% on knowledge-covered SciQ questions and from 14.6% to 53.1% on recent institutional-document questions under provisional AI-assisted grading. Both evaluated multimodal models correctly answer all 360 controlled synthetic visual questions and appropriately abstain when visual evidence is unavailable and abstention is permitted. A local vLLM benchmark demonstrates a 16.8-fold increase in output-token throughput across concurrency limits of 1--64, accompanied by increased first-token latency. This backend-only test excludes gateway overhead.
These results characterize the capabilities and limitations of shared university AI infrastructure and highlight workload-dependent trade-offs among correctness, response coverage, retrieval effectiveness, and inference efficiency. The study provides an empirical foundation for institutional AI service deployment and future capacity planning.

---


### 239. [MedLean: A Modest Step Toward Reviving Formal Medical Verification as a Safety World Model in the Era of MLLMs](https://arxiv.org/abs/2612.06157)

**<font color=#1a73e8>作者：</font>** Zhihao Tang, Chao Li, Jun Zhao  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Formal medical verification encodes clinical guidelines into mathematical logic to audit care plans, yet traditional tools stalled under heavy coding burdens, manual record extraction, and opaque outputs. Conversely, multimodal and large language models (MLLMs and LLMs) excel at clinical text processing but still release contraindicated therapies under missing tests and omit mandatory clinical duties. We investigate whether formal medical verification can be revived alongside MLLMs as their interactive safety world model. Focusing on oncology, we introduce MedLean, a two-stage Lean 4 framework comprising an offline compiler and Z3 full-space auditor (MedLean-Compiler) over four NCCN and CSCO guidelines (1,861 executable rules) and an online verification kernel proved across 23 machine-checked theorems (MedLean-Verifier). Static auditing uncovers 362 binary negative-default leaks alongside genuine published-guideline contradictions. Across 428 multi-cancer cases with DeepSeek-V4.1-Flash and GPT-6.2-Astra, MedLean drives high-risk releases to 0% and lifts whole-plan certification to 98.4% and 100%. Binary rule engines actively degrade mandatory-duty completion below unverified LLMs, and safety-first models achieve full base certification partly through conservative omission unless paired with consultation-target accountability.

---


### 240. [NetHack+: A Configurable Environment for Long-Horizon Agent Research](https://arxiv.org/abs/2612.06161)

**<font color=#1a73e8>作者：</font>** Jonathan Liu, Alex L. Zhang, Seth Karten  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> NetHack remains a challenging benchmark for long-horizon decision-making despite extensive research employing reinforcement learning, imitation learning, and language-model agents. A substantial difficulty in NetHack derives from the lack of infrastructure surrounding the game. As a result, we present NetHack+, an upgraded game engine with 17 settings for varying game difficulty, 2.1x the throughput of the NetHack Learning Environment (NLE) at 64 games per thread, and integrations into Gym and Prime Intellect's Verifiers. We accomplish this by refactoring NLE to allow saving and restoring game state, configurable game mechanics, and custom observation and action interfaces embedded in modern LLM harnesses (Prime Agent and Claude Code). We also package a new metric BAL$_{min}$ to reward balanced progression in dungeon depth and experience, motivated by successful human runs and designed to limit rewards for agents that descend without gaining experience. Experimentally, interface improvements and continual harness optimization yield modest gains in BAL$_{min}$, reaching approximately 1.5x baseline performance. To demonstrate the utility of checkpointing, we introduce Prime-Agent-Explore (PAE), an orchestrator-based search algorithm that selects saved checkpoints and guides subsequent exploration. Using 30 attempts with full vision, PAE reaches 11.4% BAL$_{min}$ and 34.7% BAL$_{max}$, improving over the single-life baseline by 8.6x and 3.5x, respectively, and exceeding the best of k independent lives with the same number of attempts by 1.6-2.8x. With fog-of-war, PAE reaches 6.0% BAL$_{min}$ and 30.9% BAL$_{max}$, against 4.0% and 13.2% for the strongest single-life entry on the BALROG leaderboard (GPT-6 Astra). We also evaluate PAE on MiniHack, Crafter, and TextWorld, where it improves over a single attempt on all three and reaches the highest reported score on TextWorld.

---


### 241. [Waiting for Gödel: Do Self-Improving Agents Improve at Improving?](https://arxiv.org/abs/2612.06167)

**<font color=#1a73e8>作者：</font>** Anja Surina, Thomas Foster, Louis Kirsch 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recursive self-improvement (RSI) is a feedback loop in which improvements to a system also make it better at producing further improvements. As AI models contribute to the research and engineering behind their successors, measuring the strength of this feedback becomes increasingly important. Attempting to detect RSI by looking for accelerating benchmark performance can be misleading - benchmark improvements do not necessarily isolate changes in a system's ability to produce further improvements. We distinguish two roles of a self-improving agent: the editor making a modification and the target being modified. By comparing initial and self-modified agents as editors of the same targets, we can quantify a model's capability to recursively self-improve. We apply our evaluation method to the self-modification of agent harnesses across five models and three benchmarks. Our results show that self-modification improves validation task performance across all models, but evolved editors do not consistently produce better edits than their initial counterparts, even with explicit selection for editor advantage. They do, however, generate fewer tokens per edit. We revisit apparently conflicting evidence from prior work and find that a simple prompt change substantially narrows the reported advantage of evolved editors. By isolating changes in improving ability, our methodology can inform efforts to understand and steer recursive self-improvement.

---


### 242. [FastLVU: Fast Long-Video Understanding via Parametric Memory Retrieval](https://arxiv.org/abs/2612.06169)

**<font color=#1a73e8>作者：</font>** Chuiyun Wu, Pengfei Chen, Lingxi Xie 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long-video question answering requires locating sparse visual evidence, but repeatedly processing long visual contexts is costly. We present FastLVU, a framework for efficient frame selection through reusable parametric memory. A recurrent hypernetwork constructs query-independent local and global memories with linear-complexity state updates. These memories are built without per-video gradient optimization and reused across questions. For each question, a parameter decoder generates chunk-specific LoRA updates, enabling a frozen vision-language backbone to rank video segments by question likelihood with text-only inputs. The frozen base model then answers from 64 retrieved original frames, retaining access to fine-grained visual evidence. We evaluate FastLVU across three backbones and four benchmarks. With Qwen3-VL-4B, it achieves state-of-the-art QA accuracy among the compared frame-selection methods on all four benchmarks, including 56.9% on LVBench. On a single A800 with 76 questions from five LVBench videos, FastLVU reduces amortized per-query time from 100.5 to 9.8 seconds, a 10.3x speedup, and peak GPU memory from 64.9 to 13.4 GiB relative to full-context recomputation. The same memories also support video-level filtering for question answering over a video library.

---


### 243. [Style or Signature? Emoji Fingerprints of AI Coding Agents in Pull Requests](https://arxiv.org/abs/2612.06172)

**<font color=#1a73e8>作者：</font>** Zainb Maged Arafa Zahran, Fatma Yousuf Mohamed Abu Al Wafa, Wafaa Mohamed Elsayed Ahmed 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI coding agents now open millions of pull requests (PRs) on GitHub, and their descriptions often contain emoji. If each agent uses emoji in its own way, emoji could act as a fingerprint that reveals which agent wrote a PR. However, many of these emoji come from templates: footers, title prefixes and other text that the tool or its configuration adds to many PRs, rather than text the agent writes for that PR. A fingerprint built on templates would reflect the tool's signature, not the agent's style. We examine this distinction on AIDev, a corpus of 7.69M PRs from six AI coding agents, using a strict detector of Unicode emoji and GitHub shortcodes (ASCII emoticons excluded) and a frequency-based filter that separates template text from composed text. Of all PRs, 41% contain an emoji, but only 8.4% still do once templates are removed: about four in five emoji-bearing PRs contain template emoji only. Title templates matter most for Google's Jules, whose titles often open with a fixed emoji persona prefix. The emoji that agents do compose still differ across agents in density, position and range, and on their own identify the agent well above chance in repositories unseen during training (macro-F1 0.62 vs. 0.17 for chance). The emoji fingerprint of AI coding agents is therefore mostly signature, but an agent-specific style remains. Studies that use PR text to describe or identify agents should remove templates first, since templates inflate the differences between agents.

---


### 244. [What a Full Patch Can Tell Us About a Sparse Transcoder: Native readout responses from local slopes to donor replacement](https://arxiv.org/abs/2612.06206)

**<font color=#1a73e8>作者：</font>** Rafał Wrona  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In Gemma-3-270M we replaced one MLP input of a recipient prompt with that of its donor and measured the change in a pronoun logit margin. A public sparse transcoder predicted that change with relative RMS error 0.101. For small edits toward the same donor, its fixed-mask derivative had a readout correlation of 0.449 with the native derivative. We varied the edit size in 29 signal-qualified model-layer-readout cells from five FP32 checkpoints, keeping layer, prompts and downstream computation fixed. At 5% of the donor displacement the native first-order (Taylor) prediction had lower error in every cell. At the donor endpoint the transcoder beat Taylor in 25, but Taylor is a weak comparator there (median error 0.942, close to that of predicting no change). Four evaluations of the native Jacobian along the edit path (IG4) had lower error than the transcoder in all 23 cells where we measured them, and a ridge map fitted on FIT records did in 13 of 29. We also compared the transcoder with native MLP neurons, keeping as many per endpoint as it has active gated features on average. The result depends on how the neurons are centered. With a general-text center the transcoder won in all four cells selected as endpoint successes, two by small margins. With a center from unlabelled task prompts, native neurons won in two of five cells and three differences were unresolved.

---


### 245. [On the use and limitations of large language models in historical scholarship](https://arxiv.org/abs/2612.06215)

**<font color=#1a73e8>作者：</font>** Holle Meding, Aurel Daugs  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The integration of LLMs into historical research raises methodological and epistemological challenges. This analysis addresses five key issues: (1) hallucinations, (2) chrono-insensitivity, (3) informational presentism and Anglocentrism, (4) human alignment and content moderation, and (5) opacity. Against this backdrop, we demonstrate the potential of LLMs for Named Entity Recognition (NER) through a case study of GDR memory discourse and advocate a critical, use-specific engagement with LLMs.

---


### 246. [QAPT: Question-Aware Path Tracing for Vision-Language Models](https://arxiv.org/abs/2612.06237)

**<font color=#1a73e8>作者：</font>** Jiahui Fan, Matthias Nießner  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) are widely applied and evaluated on rendered images inside embodied-AI or agentic loops, where they serve as a reward or critic model. Recently, physically based path tracing (PT) is increasingly adopted in such pipelines for higher-fidelity rendering, but at considerable sampling cost, especially for difficult light transports. We observe that a visually satisfying full rendering is not always necessary for a VLM to answer the question, and not all pixels and samples contribute equally to the answer accuracy. We propose QAPT, a question-aware PT pipeline that allocates samples with emphasis on the regions and path components that are most relevant to the question. We first introduce a relevance module that predicts the significance of each pixel and path component to the question, and a budget module that predicts the sampling budget. We allocate the samples according to the question relevance. After that, our renderings allow for a fine-tuned sample-aware VLM that ignores regions without useful samples to answer the question more efficiently and accurately. In evaluations on our controlled synthetic VQA dataset, QAPT achieves higher VLM accuracy than rendering and VLM acceleration baselines, using only 0.8 samples per pixel per frame on average. QAPT enables PT with VLM in the loop at an interactive frame rate ($\sim$10 frames per second) on an NVIDIA RTX 4090 GPU, with $\sim$+20/54 p.p. success rates and $\sim$1.6-2.8$\times$ end-to-end speedup, compared to other rendering baselines in two agentic scenarios.

---


### 247. [Take It with a Grain of Salt: When Watermarking Undermines Uncertainty Quantification for LLMs](https://arxiv.org/abs/2612.06243)

**<font color=#1a73e8>作者：</font>** Mohit Singh Chauhan, Dylan Bouchard  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Uncertainty quantification (UQ) methods detect hallucinations by assigning each LLM response a confidence score based on its token probabilities, self-consistency among sampled responses, or the model's self-assessment. Regulation increasingly requires watermarking of LLM-generated text, which changes how the model selects tokens and thereby alters the signals that UQ methods rely on. We evaluate UQ on watermarked LLMs and find that its performance can drop considerably when confidence scores are computed from watermarked token probabilities or from repeated generations that share the same watermark key, two settings that users of commercial APIs may face. Under SynthID and GumbelSoft, mean AUROC over models and datasets decreases by 0.05--0.09 for token-probability-based scorers and by 0.10--0.15 for self-consistency scorers. To recover the performance of self-consistency scorers, the conventional approach when token probabilities are unavailable, we propose \emph{echoed-salt generation}, a black-box method that prompts the model to begin each sampled response with a distinct random string and discards the string before scoring. Across four watermarking schemes, five open-weight LLMs and four short-form datasets, echoed-salt generation restores the AUROC of self-consistency scorers to within 0.01 of standard sampling without a watermark and recovers most of the lost AUROC on two commercial LLMs.

---


### 248. [PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following with Uniform Evaluation Verifiers](https://arxiv.org/abs/2612.06258)

**<font color=#1a73e8>作者：</font>** Sara Rosenthal, Siva Sankalp Patel, Kshitij Fadnis 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Instruction-following (IF) is a popular task for evaluating Large Language Models (LLMs). IF benchmarks use different constraint vocabularies (e.g. answer in under 100 words) and scorers, making their scores difficult to compare. We analyze 11 IF benchmarks to identify gaps in what they test and instantiate a shared suite of 78 constraint types from the instructions for comparison on a common scale. Reasoning directives and in-context examples are rare, while unsolvable instructions are nearly absent. To address these gaps, we introduce PLAIDEval, a benchmark of 1,450 items in five splits: Base, Reason, ICL, Agentic, and Unsolvable. A synthetic pipeline generates each instruction together with its verifiers and a hardening filter selects the final items. On the 1,300 items outside Unsolvable, the best frontier model scores .37 and the best local model scores .25 STRICT (items passing all verifiers), compared with .70-.95 on existing benchmarks, and models fail most on the gap splits. We release the benchmark and verifiers under the Apache 2.0 license at this https URL.

---


### 249. [IPE: Inverse Physics Engine for Video](https://arxiv.org/abs/2612.06280)

**<font color=#1a73e8>作者：</font>** Nuo Chen, Bangya Liu, Jian Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present IPE (Inverse Physics Engine), a feed-forward network that recovers pixel-aligned dense maps of motion-governing physical properties directly from real videos without fitting a simulator to each scene. While static visual cues merely bound an attribute within a plausible interval, pinpointing its exact value requires analyzing how that attribute shapes object dynamics across frames. Accordingly, IPE formulates estimation via Bayesian fusion in a shared latent space, computing the per-cell product of an appearance prior and a kinematic likelihood to yield a dense posterior. To ensure the kinematic likelihood extracts physical properties exclusively from motion, we introduce counterfactual mid-training, which adapts a pretrained video generator on counterfactual groups of simulated clips sharing an identical initial frame while varying a single attribute. Because both the appearance prior and the kinematic likelihood predict their own variance, the resulting posterior naturally weights each cue by its precision and handles scenes both with and without physical interaction. IPE outperforms the strongest closed-source baseline GPT-6 Astra across most real-world video benchmarks.

---


### 250. [FireAnt: Efficient on-device agentic phone control](https://arxiv.org/abs/2612.06285)

**<font color=#1a73e8>作者：</font>** Amir Jalalirad, Tribhuvanesh Orekondy, Aleix Torres-Camps 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Most work on autonomous phone control treats efficiency as a question of agent design alone: shrink or speed up the policy while leaving the environment it acts in - almost always a real, GUI-first application, driven through screenshots and a vision-language backbone - untouched. This default is not incidental: public benchmarks that control include the controlling of real apps don't offer workarounds when those apps only expose GUI as interfacing option. As a result, the strongest available agents for that interface are large vision-language models (LVMs). Attempts at increasing system efficiency start from LVMs as starting point, rather than as a property of the system as a whole. We argue efficiency is instead an end-to-end property of the environment and the agent together, and should be designed for jointly from the outset. We instantiate this view with an API-first framework for agentic phone control, called FireAnt: target applications are mocked as lightweight FastAPI servers rather than full GUI stacks, giving a cheap, scalable substrate for data generation and training; the agent plans and acts exclusively over these structured APIs, never over pixels; and a Portable Action Layer reconciles the interface differences between this mocked training-time environment and the real, on-device target environment, so the same policy deploys to either without retraining. Our harness is also flexible and enables different common agentic functionalities (like context management or safety). Training with the mock environments and the Portable Action Layer, the resulting policy Pareto-dominates the GUI-grounded and frontier general-purpose baselines in success rate versus efficiency on both MobileWorld and MobileGym++, and we show it enables efficient control of real phone applications under the memory and latency constraints of on-device deployment.

---


> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-274](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
