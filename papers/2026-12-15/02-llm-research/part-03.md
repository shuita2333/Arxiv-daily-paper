# 🧠 大模型相关研究 | 2026年12月15日

> 本类共 **207** 篇论文：已确认 **202** 篇，待复核 **5** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**101-150**（第 3/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-207](./part-05.md)

---

### 101. [Gordian: Cutting the Knot to Upcycle Transformers into Position-Free Long-Context Hybrids](https://arxiv.org/abs/2612.18111)

**<font color=#1a73e8>作者：</font>** Vansh Bhatia, Mehdi Rezagholizadeh, Aref Jafari 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Hybrid language models interleave linear-attention or state-space layers with a few softmax-attention layers. Because the recurrent layers encode token order, hybrids pretrained from scratch can drop positional encodings, but the cheap route to a hybrid, upcycling a pretrained transformer, inherits the teacher's rotary embeddings (RoPE) and their limit at the trained length. Gordian removes RoPE during upcycling, with no pretraining, once two things are right. Timing: removed late in distillation, RoPE costs 7.3 points that the model never recovers; removed on random steps early, it costs little. Memory: past the trained window the hybrid fails not in attention but in the linear layers that now carry position, which keep more history than they saw in training; a training-free memory floor and attention temperature correct this, and CARVE places the attention layers. On eight hybrids from four base models, our NoLo models stay within 3 points of their RoPE twins inside the trained window in 22 of 24 cells and match or beat them at 256k, four times the trained length, while decoding 3x faster than the dense base with 3% of its KV cache. On natively pretrained Qwen3.5, NoPE leads its RoPE twin at 2B and is level at 4B except at 128k; pretrained from scratch, it also beats RoPE. (Code and models will be released soon.)

---


### 102. [Proof-Carrying Claims: Claim-Level Verification for LLM Data Statements](https://arxiv.org/abs/2612.18116)

**<font color=#1a73e8>作者：</font>** Aivin V. Solatorio, Rafael Macalaba  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When a language model answers a question from official statistics, a wrong figure in the answer can mislead its reader. Proof-Carrying Numbers (PCN) addresses this by verifying each number shown against an authoritative record. However, a sentence can still give the wrong country or the wrong direction while every number in it is verified. In this paper, we propose Proof-Carrying Claims (PCC), which extends the guarantee from the number to the whole claim. In PCC, the model writes a claim frame, i.e., the shape of a sentence whose fact-bearing words are references to records or to declared relations over them, and a deterministic renderer writes those words. A frame is accepted when five mechanical checks pass, and a connector such as "but" is accepted only when the condition it asserts holds. Verification needs no model call and works on streamed answers. We prove that, under five explicit assumptions about a finite declared vocabulary, an accepted claim is faithful to the records it cites, asserts nothing else and leaves no field of those records unchecked, and we show that PCN is a special case. We implement PCC with adapters for two statistical sources and evaluate it on five research questions. Our relations express 90% of the record-based statements in answers that models wrote without verification for held-out questions. Across 1,000 questions, four models write claims that are accepted on 87% to 95% of first attempts. On 315 false sentences whose numbers are all valid, PCC accepts none, whereas numeric verification accepts 79%, model judges accept 2% to 10% and a plan-and-template baseline accepts 29%. PCC does not stop a model from hallucinating, but it guarantees that no hallucinated statement about the records is displayed as verified. The guarantee does not extend to the choice of records or to text outside claims.

---


### 103. [Beyond Recall: A Fine-Grained Multimodal Benchmark for Agent Memory across Images, Videos, and Documents](https://arxiv.org/abs/2612.18117)

**<font color=#1a73e8>作者：</font>** Chenyu Wang, Junkai Chen, Zhongkai Xue 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Existing agent-memory benchmarks test factual recall from text, while multimodal benchmarks place visual evidence in a single turn or short context. They rarely distribute multimodal evidence across sessions occurring at different times, and their broad task categories make it difficult to evaluate specific memory abilities. We introduce Beyond Recall, a fine-grained benchmark for long-term agent memory containing 1,865 unique images, 85 multi-page PDF documents, and 314 videos. We organize the benchmark into 11 tasks across three dimensions: retrieval, reasoning, and management. Its questions require task-relevant multimodal evidence, reducing the chance of answering them from text alone. We construct the benchmark through a human-in-the-loop pipeline. Human experts create evidence, distractors, questions, and answers from real-world multimodal materials, while language models summarize topics and adapt context from open-source datasets into multi-session conversations. Human reviewers then check the resulting examples for evidence grounding, consistency, ambiguity, and answer leakage. Beyond Recall contains 1,163 long-term conversation trajectories, 1,269 question-answer pairs, and 23,775 timestamped sessions. We evaluate agent-memory frameworks, retrieval-augmented pipelines, and full-context baselines under a unified protocol. Performance varies greatly across memory abilities, and no single method performs best on all tasks. Across the evaluated retrieval and memory systems, complete evidence access averages 70.0%, yet average answer accuracy on these cases is only 40.7%. Together with our error analysis, this gap shows that current systems still struggle to use multimodal evidence effectively and combine information across sessions.

---


### 104. [VEL: Verifiable Experiential Learning for Recursive Self-Improving Agents](https://arxiv.org/abs/2612.18128)

**<font color=#1a73e8>作者：</font>** Zhengzhou Cai, Yuxin Chen, Siyue Hao 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents are increasingly applied to long-horizon tasks that require sustained interactions and iterative decision-making. In such environments, agents often need to learn from their previous attempts, improving future behaviors by extracting and reusing useful knowledge from past experiences. This capability, known as experiential learning, is essential for enabling agents to progressively adapt and improve beyond their initial capabilities. Recent approaches have sought to enhance experiential learning through reinforcement learning (RL), yet they typically rely on coarse-grained and implicit outcome-based rewards, providing limited guidance on how agents should leverage prior experiences. We propose VEL, an RL framework for verifiable experiential learning. VEL isolates the experiential learning capability through a clear cross-episode formulation: the agent makes multiple sequential attempts on the same task and leverages experience distilled from previous attempts to guide future decisions. To reinforce experiential learning with fine-grained and verifiable feedback, VEL introduces the experience-guided advancement reward (EGAR), which is derived from improvements in verifiable task progress between consecutive episodes. Experiments on four representative benchmarks show that VEL outperforms various RL baselines and existing experiential learning approaches, yielding an average relative improvement of 49.3% from the first to the third attempt by leveraging prior episodes. We further demonstrate that agents trained with VEL in a single environment exhibit transferable experiential learning capabilities in out-of-distribution environments, enabling both same-task generalization and cross-task transfer. These results indicate that VEL equips LLM agents with transferable experiential learning capabilities, supporting recursive self-improving agents.

---


### 105. [From Critique to Credit: Grounding VLM Feedback for Image Editing](https://arxiv.org/abs/2612.18134)

**<font color=#1a73e8>作者：</font>** Jicai Pan, Yingguo Gao, Bingcan Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While reinforcement learning (RL) is increasingly applied to post-train image editing models, fine-grained spatial credit assignment remains challenging, as successful semantic edits and localized artifacts frequently coexist in a single output. Prior methods either apply credit over rigid, predefined regions without localizing actual defects, or depend on specialized spatial reward models trained with costly dense annotations. Instead, we observe that vision-language model (VLM) judges already encode rich spatial cues aligned with their textual critiques. Motivated by this insight, we propose Critique-to-Credit (C2C), a framework that grounds VLM textual critiques into dense spatial credit for RL-based image editing. Specifically, C2C extracts attention maps of defect-describing tokens over the source and edited images, filters out noisy activations, and aggregates them into refined defect heatmaps. For underperforming samples, C2C uses these heatmaps to redistribute negative credit toward defect-associated regions while mitigating over-suppression elsewhere through an auxiliary patch-level objective. C2C operates without ground-truth masks, region annotations, or auxiliary localization models. Qualitative visualizations show that the resulting maps highlight visual evidence matching the judge's diagnoses. Experiments on GEdit-Bench and ImgEdit-Bench with Qwen-Image-Edit-2511 and FLUX.2-klein-9B demonstrate gains over standard Flow-GRPO, with pairwise evaluations and visual comparisons further highlighting improvements in local detail preservation and edit completeness.

---


### 106. [GenByCode: Can Coding Agents Do the Job of Image Generation Models?](https://arxiv.org/abs/2612.18142)

**<font color=#1a73e8>作者：</font>** Tianqi You, Yueyang Ding, Hongmin Zhan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent work has explored the potential of coding agents for programmatic image generation with an inspectable creation process. However, prior benchmarks for programmatic drawing focus on structured graphics (e.g., icons, diagrams, charts, and 3D scenes) and assess them with format-specific metrics. Consequently, they cannot directly compare coding agents against image generative models (IGMs), leaving open whether coding agents can take over the job of IGMs on open-ended, high-quality image synthesis and where their strengths and limitations lie. In this work, we introduce EaselBench, a 1,000-task benchmark for evaluating coding agents and IGMs within a unified framework. Its tasks span diverse scenarios, from icons and information graphics to posters and photorealistic images, and from single-turn creation to multi-turn editing chains. Coding agents draw through a harness, and existing coding harnesses are predominantly built for software engineering rather than image creation. We therefore present DrawTrace, a harness for programmatic image generation that combines adaptive selection and composition of drawing representations, on-demand multimodal memory for intermediate evidence, and Render-Grounded Revision guided by an independent visual critic. Notably, on GPT-6.1 Sol, DrawTrace reduces token usage by 76.3% relative to Codex while improving the overall score by 1.78%. Our comprehensive evaluation of 10 MLLMs and 3 IGMs yields clear findings: while some coding agents outperform Seedream on information graphics and screen-like visuals, they trail it on art and photographic imagery, with the largest gap in aesthetic quality, and typically cost far more than IGMs. Overall, coding agents trail IGMs in aggregate quality and generation cost, while their strengths in information graphics and long-horizon editing motivate further exploration of hybrid image-generation systems.

---


### 107. [Cross-modal Heterogeneous Privileged Policy Optimization for Medical Image Understanding](https://arxiv.org/abs/2612.18150)

**<font color=#1a73e8>作者：</font>** Juntao Jiang, Wenqi Zhong, Guangyu Guo 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Foundation models for medical imaging now span self-supervised vision, dense supervision, and vision--language learning, offering complementary knowledge about structure, localization, and semantics. Clinical deployment, however, still favors compact vision-only models, and transferring from such heterogeneous teachers jointly is difficult because their modalities, objectives, and representation spaces do not match. We introduce HiPPO, an on-policy distillation framework that transfers heterogeneous multimodal foundation models into a compact vision-only student. Conditioned on the current student state, HiPPO samples candidate representations as binary selections over a unified codebook, scores each in the native space of every applicable teacher via teacher-specific projectors and compatibility functions, and reinforces candidates with stronger group-relative feedback. The selected representations drive position-wise visual distillation from frozen visual foundation models and privileged semantic distillation from a frozen medical vision--language model conditioned on annotation-derived views available only during training. We further establish MedBridge-Bench, spanning case-level disease diagnosis and voxel-level lesion recognition over more than 18{,}000 volumetric CT, MRI, and PET/CT studies. Across these settings, HiPPO improves compact medical vision models and attains competitive performance, while all teachers,privileged inputs, and policy modules are discarded at inference.

---


### 108. [Multi-Candidate Verbalization as a Reactive Measurement Instrument: Taxonomy, Reconciliation, and Bounds under Homogenization and Knowledge Collapse](https://arxiv.org/abs/2612.18153)

**<font color=#1a73e8>作者：</font>** An-Sheng Jhang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Post-training alignment reduces per-prompt output diversity and concentrates generations on canonical modes, while tightening cross-document information-density dispersion even as pretraining drives within-text uniformity; separately, knowledge collapse and long-tail erosion concerns arise from reliance on AI-mediated knowledge and self-consuming training loops. Multi-Candidate Verbalization (MCV)--including Verbalized Sampling (VS) and weighted multi-estimate prompts--is widely used both as an inference-time anti-collapse intervention and as a measurement instrument for cognitive biases, social stereotypes, and calibration. Treating MCV as a uniform debiasing or anti-collapse cure conflates surface diversity with distributional faithfulness. MCV is a reactive measurement instrument: while it expands surface variation in creative generation, on closed OlympiadBench math training-free distribution elicitation underperformed single-confidence elicitation in Qwen3-4B-Instruct, and VS increases diversity while lowering quality with limited overall benefit on non-creative dialogue/QA (Infinity-Chat, IssueBench). Verbalized and internal probabilities couple tightly with ground truth under synthetic frequency training, yet can diverge from scored token readouts or synthetic target distributions elsewhere. Crucially, instrument reactivity can also bias homogenization diagnostics themselves. To build a comparable measurement foundation, we contribute: (1) a three-axis taxonomy separating elicitation (splitting baselines into D-Choice, D-Prob, and D-Open, plus VS), readout, and reasoning budget; (2) a 2x2xCertainty normative framework; (3) a three-channel token-logprob audit protocol (T_choice, T_prob, T_wt); and (4) a Minimum Reporting Checklist. Shared MCV code and code for related studies are available at this https URL.

---


### 109. [MedITRP: Medical Image-Tabular Role-Conditioned Prompting with Biomedical Vision-Language Models](https://arxiv.org/abs/2612.18156)

**<font color=#1a73e8>作者：</font>** Yuxuan Wu, Yusong Xiao, Jiuyang Su 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Adapting vision-language models to medical image-tabular classification remains challenging, as conventional textualization may underutilize the inherent semantic structure of clinical metadata. Moreover, enforcing complete cross-modal alignment may suppress modality-specific evidence due to the partial correspondence between medical images and clinical metadata. To address these challenges, we propose a role-conditioned prompting framework for adapting frozen biomedical vision-language models to medical image-tabular learning. Specifically, we introduce grouped structured caption construction, which incorporates group-level semantic guidance into field-value verbalization to facilitate the preservation and exploitation of the inherent structure of clinical metadata. We further develop role-conditioned prompt adaptation, where prompts are dynamically generated according to modality, representation role, and encoder layer to explicitly establish role-specific encoding pathways and promote the differentiation of shared and modality-specific representations. Finally, we propose a complementary evidence integration module that leverages the aggregated shared representation to guide the adaptive fusion of modality-specific information. Extensive experiments on four medical image-tabular tasks show that the proposed framework achieves the highest mean performance among the evaluated unimodal and multimodal methods.

---


### 110. [ActiViM: From Visual Compression to Active Memory for Long-Horizon Agents](https://arxiv.org/abs/2612.18158)

**<font color=#1a73e8>作者：</font>** Jinyu Li, Chenhao Hu, Hao Fang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-horizon agents need to retain evidence from earlier interactions for later decisions while limiting the cost of repeatedly processing their growing history. Optical memory offers a compact visual representation of this history, but existing pipelines rely on prescribed compression schedules. We introduce ActiViM, an active visual-memory framework that aligns memory use with task progress. ActiViM retains summaries and an archive directory in working context while preserving source details in external visual archives. This separation lets the agent choose when to remove selected history from its input and when to read its details again. After dual-role SFT, online GRPO jointly trains the agent and compressor. It uses task success and cumulative token cost over complete trajectories to capture how memory decisions affect later inputs. Experiments across five benchmarks on Qwen3.5-4B and Qwen3.5-9B show that ActiViM improves task accuracy while reducing cumulative token use and prefix-reuse FLOPs.

---


### 111. [RedRSI-Serve: A Trustworthy, High-Efficiency, and Self-Evolving Multi-Agent RSI System for Production LLM Serving](https://arxiv.org/abs/2612.18163)

**<font color=#1a73e8>作者：</font>** Juntong Wu, Junyi Chen, Yifei Liu 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Deploying large language models (LLMs) across heterogeneous accelerators and diverse serving workloads demands coordinated optimization across operator kernels, computation graphs, request schedulers, and collective communication. Recent coding agents have shown strong promise in isolated operator synthesis, motivating broader recursive self-improvement for AI infrastructure (Infra RSI) across full-stack serving engines. In production deployments, however, existing Infra RSI pipelines remain fragile and slow: unconstrained agents risk out-of-bounds edits or runtime crashes, static agent setups fail to adapt or accumulate knowledge as bottlenecks shift, sequential agent--accelerator loops suffer severe mutual-waiting bubbles, and black-box engine restarts incur heavy checkpoint-reload delays. To address these limitations, we propose a dual-evolving multi-agent Infra RSI workflow---maintaining concurrent domain-specialized agent streams whose active agent selection and per-agent internal workflows both adapt and meta-evolve across runs alongside hardware-scoped experience memory---together with RedRSI-Serve, a co-designed serving optimization system. RedRSI-Serve confines all agent modifications strictly inside legitimate serving-engine layers while overlapping CPU validation and compilation behind active accelerator runs under an end-to-end lossless fidelity gate, pipelines concurrent specialist agents through a verification task scheduler, and introduces an RSI-adapted serving engine backed by persistent weight and compiled-graph caches---updating policies and kernel code live without restarts while cutting per-trial verification latency by up to 90%.

---


### 112. [Towards Few-Shot Sign Language Recognition](https://arxiv.org/abs/2612.18177)

**<font color=#1a73e8>作者：</font>** Haoran Chen, Rui Zhao, Yang Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Isolated sign language recognition (SLR) typically assumes a fixed gloss vocabulary with sufficient labeled videos for each category. However, emerging concepts and domain-specific applications often introduce new glosses for which only a few labeled examples are available. Existing few-shot recognition protocols mainly evaluate models over small candidate sets, such as 5-way or 10-way classification, which may substantially underestimate the difficulty of SLR over large gloss vocabularies. In this work, we investigate high-way few-shot SLR, where each unlabeled sign video must be distinguished from a large number of candidate glosses. Our analysis shows that recognition accuracy consistently decreases as the candidate set grows, with visually similar competing glosses increasingly displacing the ground-truth gloss from the top prediction. Current multimodal large language models also struggle in this setting, with the best-performing model achieving only 13.75% accuracy under 200-way zero-shot recognition. To address these challenges, we propose Ordered Local-Consistency Transductive Prototype Refinement (OLC-TPR), which represents signs using complementary global and temporally ordered local features and jointly refines their class prototypes through consistency-constrained, class-balanced assignments. Experiments on CNSL and WLASL demonstrate that OLC-TPR consistently outperforms existing few-shot methods across 50-, 100-, and 200-way settings. It improves average accuracy by 2.19 and 8.55 percentage points, respectively, with gains increasing to 4.75 and 11.39 points under the most challenging 200-way 1-shot setting.

---


### 113. ["I Know My Method, but Not How to Show It": Human-AI Collaborative Progressive Intent Specification for Methodology Figure Authoring](https://arxiv.org/abs/2612.18193)

**<font color=#1a73e8>作者：</font>** Hayley Y.W. Gu, Pangjing Wu, Ye Jia 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Researchers may understand their methods yet struggle to represent them visually. Existing prompt-based generative artificial intelligence (AI) systems reduce drawing effort but offer limited support for forming and refining visual intent. To examine how researchers progressively specify visual intent during methodology figure authoring, we conducted a formative study with five researchers. We conceptualize the authoring process as Progressive Intent Specification, in which researchers iteratively envision, externalize, and evolve a method's visual representation. Building on these findings, we present HiFigure, a human-AI collaborative system supporting these three interdependent activities. In a within-subjects study with 30 participants, participants reported significantly greater creativity support, usability, ownership, and agency with HiFigure than with a prompt-only generative AI baseline. The resulting methodology figures received higher quality ratings from both participant self-perception and expert evaluations. Analysis of interaction logs and interviews further shows how participants revisit earlier decisions and refine provisional representations throughout the authoring.

---


### 114. [SycoFarm: A Benchmark for LLM Sycophancy on Agricultural Knowledge](https://arxiv.org/abs/2612.18198)

**<font color=#1a73e8>作者：</font>** Leikun Yin, Xiang Li, Haoze Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are widely used by professionals engaged in agriculture tasks. This reliance on LLMs can significantly influence agricultural professionals' decision making in academic research, advisory practice, policy, and technology. However, current agriculture benchmark datasets are designed to enhance the coverage of agriculture knowledge in LLMs, while the trustworthiness of their responses under professional communication settings remains unknown. To fill this gap, we first curated a benchmark dataset - SycoFarm. Based upon 701 domain-expert-verified agriculture question-answer pairs and agriculture knowledge, SycoFarm also includes ~35k examples designed for a two-round question answer setting where human dispute with various domain knowledge types, pressure tones, and profession levels. We then evaluated agriculture LLM sycophancy and showed that when human challenge correct LLM responses with scientifically misleading agriculture knowledge, the sycophancy rate increases fivefold on average across the 12 LLMs we assessed. In particular, for one agriculture foundation LLM, its sycophancy rate is increased by a factor of 16. Beyond sycophancy evaluation, the high quality and diverse SycoFarm enables mitigating sycophancy. With merely ~800 examples, we applied Direct Preference Optimization (DPO), achieving an average 64% reduction in sycophancy rate on unseen examples. Our proposed SycoFarm benchmark dataset and results offer foundational discovery into agricultural knowledge-based LLM sycophancy and inform the development of reliable LLMs for supporting agricultural professionals.

---


### 115. [Towards Designing Intelligent Systems to Measure Inclusion, Reflection, and Authenticity in Deliberation](https://arxiv.org/abs/2612.18208)

**<font color=#1a73e8>作者：</font>** Francesco Veri, Tannon Kew, Gustavo Kreia Umbelino 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Understanding how participants deliberate is critical to building effective technologies to support high-quality deliberations at scale. Yet, most research has focused on capturing and summarizing the contents of deliberation, and less on the integrity of the process. Prior work normatively defined deliberation integrity in terms of the principles of inclusion, authenticity, and reflection. Building on theories of deliberation and computational linguistics, we ask: How might we design deliberation systems to empirically measure inclusion, authenticity, and reflection in deliberation at scale? We created the Deliberative Integrity Monitor (DIM), a deliberation system that measures deliberation integrity using natural language processing and large language models. We deployed DIM in 47 online deliberations with 99 participants to understand the feasibility of automatically creating deliberation integrity reports. Our preliminary findings suggest that intelligent systems can be useful for measuring deliberation integrity, critical for increasing the value of deliberation outcomes.

---


### 116. [Beyond the Gate: Contribution-Aware Expert Skipping for MoE LLMs](https://arxiv.org/abs/2612.18209)

**<font color=#1a73e8>作者：</font>** Zeliang Zong, Kai Zhang, Xin Fang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mixture-of-Experts (MoE) models offer substantial computational efficiency via sparse activation, but suffer from systematic over-activation. Although fixed Top-K routing imposes a uniform compute budget, the predetermined K is often over-provisioned, leaving several selected experts to contribute negligibly to the final output. Existing training-free methods decide which experts to drop predominantly from the router's gating scores. We argue this signal is insufficient on its own: these scores are optimized for load balancing and stability, not to reflect how much each expert actually contributes to the output. A more faithful criterion is the marginal change in the output induced by skipping an expert, yet this quantity appears intractable, as it depends on the very expert output we seek to avoid computing. We propose CASE (Contribution-Aware Skipping of Experts), a plug-and-play method that estimates this marginal effect via a lightweight local approximation around the layer output. The estimator uses only quantities already available in the forward pass together with a lightweight surrogate for the expert evaluation. It yields an accurate per-activated-expert importance ranking while adding about 2\% of Full-$K$ expert-projection FLOPs, and is realized as a fused Triton kernel with negligible overhead. Requiring no training, calibration, or model modification, CASE skips 50\% of exact expert evaluations across 10 math, code, and reasoning benchmarks while retaining 99\% of full-model accuracy on most models, delivering up to 1.5x end-to-end throughput speedup.

---


### 117. [RedRSI-RL: Recursive Self-Improvement of Post-Training Infrastructure via Memory-Driven Evolving Workflows and Runtime Co-Design](https://arxiv.org/abs/2612.18215)

**<font color=#1a73e8>作者：</font>** Junyi Chen, Juntong Wu, Rui Yang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recursive self-improvement (RSI) via coding agents offers a promising paradigm for automating ML infrastructure iteration. In our production post-training and reinforcement learning (RL) stack, tightly coupling distributed training (Megatron-LM), rollout sampling (SGLang), asynchronous orchestration (Ray), and online weight synchronization, deploying coding-agent RSI exposed two practical bottlenecks: (1) static, stateless workflows stall as bottlenecks shift across tasks and stages, while serial agents leave GPUs idle and uncoordinated parallel agents collide on shared code; and (2) static launch bindings waste 34%-86% of trial time on cold restarts and prevent live adaptation as sequence lengths and rollout loads drift mid-training. We introduce RedRSI-RL, an algorithm-system co-designed RSI framework unifying: (i) memory-driven self-evolving multi-agent workflows, backed by persistent cross-run infrastructure and orchestration memory to plan stages, enforce guarded verification, and allocate parallel specialist agents across disjoint code scopes and GPU slices; and (ii) in-engine hot-tuning, testing candidate operators or configurations directly inside a running job before committing, avoiding full-job restarts via multi-tier state residency while enabling online RL rollout co-adaptation (1.12x vs. static and 1.55x vs. cold search on 3-stage SFT; 6.09x wall-clock speedup on a 320-step MoE curriculum). Evaluated across four post-training scenarios on 24 GPUs, RedRSI-RL consistently outperforms InfraRSI and Codex(/goal), reaching 1.34x (46.8% Train MFU) on production 8xH800 RL (DAPO), 1.53x on Clip-Cov, and 3.18x higher throughput on Inkling-2-Mini. Moreover, extending RedRSI-RL to autonomous data construction and filtering inside the training loop lifts Qwen3-0.6B closed-book QA accuracy to 36.92% Val F1 (6.52x).

---


### 118. [CoWISE: Jointly Training LLM Agents and World Models to Express and Use World Information](https://arxiv.org/abs/2612.18226)

**<font color=#1a73e8>作者：</font>** Qing Zong, Yue Guo, Zecong Tang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> World models help large language model agents anticipate action outcomes, but are mostly trained to reproduce the real next observation. When guiding agent decisions, however, such exact predictions waste world-model capacity on irrelevant details that can also bury what the agent needs. We propose CoWISE, which learns the content and form of world-model predictions from the agent's task outcome. A cold start teaches the world model diverse text and code forms. During joint training, the agent keeps or revises each action based on world-model predictions, so the task outcome selects those that help the agent succeed. Unlike prior joint training, where the world model still reproduces the environment and gains only more training data from the improving agent, CoWISE lets it adapt what it expresses as the agent's abilities change. Since both roles share one backbone, the agent in turn internalizes the world model's abilities: beyond anticipating action outcomes, it also learns to locate important world information in real observations. With only 7B and 9B backbones, CoWISE outperforms all baselines and many frontier API-called models on four benchmarks. Analyses confirm both effects: the agent performs well alone and under noisy observations, and the world model's preferred forms vary across tasks but remain consistent across backbones, showing that task outcome indeed shapes them.

---


### 119. [Separating Weight-Derived and Activation-Dependent Components of Adjacent-Layer KV Dependencies for KV Cache Compression](https://arxiv.org/abs/2612.18227)

**<font color=#1a73e8>作者：</font>** Lixinran Tang, Wenxuan Zhou, Zhihao Qu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Key-value (KV) cache compression is essential for reducing the persistent memory footprint of long-context large language model inference. However, existing methods either suffer substantial quality degradation under extremely low-bit compression or rely on calibration data and predictor fitting. In this paper, we show that the exact dependency between adjacent-layer KV caches can be decomposed into a weight-derived static mapping and an activation-dependent dynamic mapping. Based on this insight, we propose PrismCache, a training-free predictive KV cache compression framework that separates these two components through the Weight-Derived Base Transform (WBT) and the Chunk-Level Correction (CLC). The WBT derives shared closed-form adjacent-layer predictors solely from model weights to capture the static component. These predictors remain fixed throughout inference. The CLC adapts WBT predictions to activation-dependent variations via a lightweight per-channel diagonal affine correction, while compressing the remaining prediction residuals to capture the dynamic component. Experiments under extremely low-bit settings show that PrismCache reduces WikiText-2 perplexity by about 17\% and improves LongBench scores by about 11\% on average compared with representative calibration-free baselines. Meanwhile, PrismCache achieves performance competitive with calibration-based baselines, while requiring neither calibration data nor predictor training.

---


### 120. [Management-Driven AI Agent Teams for Accelerating Computational Engineering Research](https://arxiv.org/abs/2612.18238)

**<font color=#1a73e8>作者：</font>** Zehao Ye, Xinghui Tao, Maziyar Bahri 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Computational engineering problems are often multi-physics and described by data from several sensing and interpretation methods. Finding a method for such a problem is an optimisation over a large space of methods and still relies on expert judgement and manual experimentation. This exploratory study investigates how teams of large language model (LLM) agents can be organised and managed to accelerate method development. The proposed framework has three nested loops for hyper-parameter tuning, method development and research management. Specialised agents propose, implement and review candidate methods, and a manager turns research-management models into decision rules for choosing research directions, allocating computation and stopping. Given only a task package that defines the problem, metric, data and constraints, one frozen framework outperformed recent expert methods on three problem types without human intervention, at an average LLM cost of US$57 per run. Validation mean intersection over union on one-shot seepage segmentation rose from 84.67% to 88.5--90.4%, the test structural similarity of an image-to-image surrogate for ground-penetrating radar forward modelling from 0.906 to 0.950, and the median errors of a physics-informed neural network for tunnel linings fell by factors of 20-42 on finite-element cases. Against a plain LLM manager sharing its agents, the structured manager beat the expert pipeline in every run with 23% fewer tokens and fewer candidates at plateaus. This suggests that once a problem is stated as a task package, an agent team can take over much of method development, letting engineers concentrate on the problem itself. Code is available at this https URL.

---


### 121. [DartMoQP: A Unified Framework for Mixed-Precision Quantization and Pruning of Mixture-of-Experts Models](https://arxiv.org/abs/2612.18252)

**<font color=#1a73e8>作者：</font>** Zhaoning Zhang, Jiahui Wang, Zhongxing Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The massive parameter count of Mixture-of-Experts (MoE) models makes compression essential, yet existing methods either treat quantization and pruning as disjoint objectives or unify them through weight-space surrogates that break down under rotation and vector quantization, causing catastrophic accuracy degradation. At ultra-low bit widths, which units to prune and how many bits the remaining units receive are one allocation question, not two. Pruning has no independent identity because its cost is a reconstruction error like any other: the error of replacing a unit's weights with zero. We propose DartMoQP, a unified mixed-precision quantization and structured pruning framework at micro-expert granularity: 0-bit enters the candidate set as a regular bitwidth priced in the same proxy-loss space as quantization, and an exact dynamic program allocates the bit budget across micro-experts. The 0-bit price can be measured directly by zeroing or extrapolated from an approximation of the quantization loss; the framework is robust to this choice. Further designs include quantizer-matched sensitivity metrics; as a side benefit, mixed-precision allocation reduces seed-induced PPL variation under TurboQuant's random rotation. Evaluated on five MoE models across 0.5-3 bpw (raw weight bits), DartMoQP achieves state-of-the-art performance; at 1 bpw, average downstream task scores rise from 0.30+ to 0.50+ on multiple models. Code is available at this https URL

---


### 122. [Right Genes, Wrong Experiment: How Much Do LLM Gene Rankings Depend on the Assay?](https://arxiv.org/abs/2612.18285)

**<font color=#1a73e8>作者：</font>** Ruoyu Zhang, Zhaocen Liu, Huan Zhong  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Language models can now rank the genes most likely to matter in a CRISPR screen, and their rankings beat chance by a wide margin. It is unclear how much of that score comes from reading the experiment and how much from knowing which genes matter in most experiments. We separate the two with a swap test, which scores a model's answer for one screen against the measured hits of a different screen that studies the same kind of trait under other conditions. Across 30 models and 334 held-out AssayBench screens, the borrowed answer keeps about half of the score. Better models raise this shared floor far less than their own score (3.6-fold versus 8.5-fold across models); most of their advantage comes from a condition-specific part on top of it, which grows steadily with scale. In direct prompt edits on open models of up to 7B parameters, the models react when the whole experiment changes and show no detectable reaction when a single condition, such as the drug or the screen objective, changes. We propose reporting the swap gap next to utility for any AI system that makes predictions for a specific experiment.

---


### 123. [Stochastic Rounding Enables End-to-End Low-Precision Asynchronous RL](https://arxiv.org/abs/2612.18291)

**<font color=#1a73e8>作者：</font>** Lejs Behric  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models are increasingly trained and deployed in lower-precision formats such as 4-bit and 8-bit floating point. Yet most public recipes for reinforcement-learning (RL) post-training convert such a model to 16-bit or train adapters on its frozen quantised weights. We show that a model released in a low-precision format can be post-trained with RL end to end in that format: the rollout engines and the trainer's forward and backward passes use the low-precision weights, and the result is a model in the release format. The obstacle is a mismatch between the trainer's full-precision master weights and the low-precision weights that are served. The usual training-inference diagnostics do not see this mismatch, and it becomes decisive at low precision. Under round-to-nearest, the usual choice, the small updates of RL post-training are lost at 4 bits: the master weights learn, but the served 4-bit weights never change. Stochastic rounding is a simple fix that existing RL frameworks can adopt by changing a single step, the rounding at each weight sync. We train Inkling 2 Mini, a 26B-parameter model released by Thinking Machines in NVFP4 and MXFP8, on agentic terminal tasks with widely used default settings and no hyperparameter tuning. Low-precision RL with stochastic rounding matches 16-bit training on held-out tasks, and its rollout engines hold 2.75x less weight memory and decode about twice as fast. Standard 16-bit recipes have the same problem in a milder form. Stochastic rounding keeps the served model much closer to the trained master weights than round-to-nearest does: measured by KL divergence from the masters, a round-to-nearest copy remains 60-75% as far from them as the untrained model, a stochastically rounded copy only 20-25%. Rounding the same trained weights stochastically rather than to nearest delivers 2-3x the held-out gain, in 16-bit and in the release format.

---


### 124. [ViPDA: Harness Pre-trained Visual Priors with Dual-Path Adaptation for Improved VLM Industrial Anomaly Detection](https://arxiv.org/abs/2612.18297)

**<font color=#1a73e8>作者：</font>** Guangpin Tao, Kangxin Yin, Shirong Zou 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) show great potential for industrial anomaly detection, yet anomaly cues can become less accessible in intermediate multimodal representations, a phenomenon we term visual anomaly-prior dilution. To address this issue, we propose ViPDA, a parameter-efficient framework that explicitly extracts and routes anomaly visual priors within frozen VLMs. ViPDA derives reference-conditioned visual differences between query images and normal references, and aggregates them into compact anomaly queries via Visual Anomaly Retriever (VAR). These priors are delivered through two complementary pathways: Visual Prefix Reasoning (VPR), which injects anomaly cues into selected language-decoder layers for anomaly-aware reasoning, and Visual Residual Decision (VRD), which calibrates answer logits based on visual--option compatibility. We optimize only the lightweight routing modules and keep the VLM backbone frozen. Experiments on MMAD and AnomalyCoT with 10 representative VLMs demonstrate the effectiveness and generality of ViPDA. With an average of 0.682M trainable parameters, ViPDA improves average accuracy over LoRA across in-domain, cross-domain, and cross-benchmark settings. These results demonstrate that explicitly preserving and routing anomaly visual priors provides an effective paradigm for adapting pretrained VLMs to industrial anomaly detection.

---


### 125. [StrataMem: Heterogeneous Memory Abstractions for Efficient Streaming Video Reasoning](https://arxiv.org/abs/2612.18304)

**<font color=#1a73e8>作者：</font>** Xin Tang, Lei Ji, Xiao Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Streaming video reasoning requires interpreting continuously arriving observations while maintaining access to relevant historical context under strict computation and memory constraints. Existing approaches typically rely on a single memory representation, leading to a fundamental tradeoff between efficiency and fidelity. We present StrataMem, a heterogeneous memory framework for scalable streaming video reasoning. StrataMem addresses three key questions of memory-native reasoning: when to memorize, what to memorize, and how to retrieve. First, a causal event segmentation module filters redundant frames and detects adaptive event boundaries for memory updates. Second, a heterogeneous memory abstraction module consolidates observations into complementary visual, textual, and retrieval-oriented memories. Third, a memory-native agent reasons over the constructed memory and retrieves relevant historical evidence on demand. To further strengthen memory construction and reasoning, we build StrataStream, a large-scale dataset containing dense memory-comprehension supervision and tool-use trajectory data. Extensive experiments across streaming video benchmarks show that StrataMem effectively balances efficiency and fidelity, enabling GPT-5.5 to achieve state-of-the-art performance with only 20% of full-memory context tokens per query, while Qwen3-VL-8B trained on StrataStream improves +12.9 on OVO-Bench.

---


### 126. [Routers Route Routers: Your MoE's Internal Router Is Secretly an External LLM Router](https://arxiv.org/abs/2612.18311)

**<font color=#1a73e8>作者：</font>** Jia Tang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Model routing selects a model from a pool of candidates for each query to balance answer quality and inference cost. Current routers rely on training-free priors from pretrained models (e.g., text embeddings) or predictors trained on limited labeled routing data. Yet recent benchmarks show that even advanced routers can underperform the best single model. Prior studies have shown that mixture-of-experts (MoE) models activate different experts across tasks and domains. This observation motivates our central hypothesis: a MoE's internal router can itself serve as an external LLM router.
Our experiments reveal three findings: (1) at the query level, routing patterns capture the capabilities a task requires, (2) at the response level, correct answers from different models elicit similar patterns of expert activation in deep MoE layers, and (3) at the model level, response routing patterns also reflect each model's writing style. More importantly, replacing text embeddings with MoE query routing patterns improves cost efficiency across all twelve advanced routers we evaluate.
Building on these observations, we introduce MoE-as-a-Router (MoER), a model cascade that uses query routing patterns to select an initial model and response routing patterns to decide whether to call another. MoER outperforms all baselines at the best single model's cost on all four benchmarks, with average gains of 2.6--4.9 pp on the four ID splits and 1.7--3.4 pp on the three OOD splits. At 95% of the best single model's score, MoER saves 79.8% in generation and verification costs on average, exceeding their savings by 4.6--45.1 pp.

---


### 127. [Adaptive-TIR: Mitigating Tool Overuse in Tool-Integrated Reasoning through Latent Knowledge Probing](https://arxiv.org/abs/2612.18312)

**<font color=#1a73e8>作者：</font>** Dongyeon Kim, ChangSu Choi, SunJin Park 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Tool-integrated reasoning (TIR) augments language models with retrieval and computation, but models often use tools even when their parametric knowledge is sufficient, increasing cost and sometimes coinciding with correct-to-incorrect answer flips relative to Tool-Free execution. We study selective tool use as a routing problem under uncertainty. From query-level Tool-Free outcomes, we train a lightweight linear probe on the final input-token hidden state of a frozen backbone to estimate model-specific answerability. Although this pre-generation score is informative, its discrimination degrades near the knowledge boundary. We therefore introduce Adaptive-TIR, a three-band router that directly dispatches high- and low-score queries to Tool-Free and TIR execution, while reserving a bounded short draft ($\leq 80$ tokens) for uncertain cases. Within this band, Probe-Cascade combines the pre-generation score with draft entropy to resolve ambiguous decisions. Across two 8B backbones, eight QA and mathematical reasoning datasets, and retrieval and Python tools, Adaptive-TIR matches or exceeds TIR point-estimate accuracy in 13 of 16 settings while dispatching 19.5-95.4% fewer queries to the TIR policy. It reduces the observed harmful-call rate from 16.6% to 6.6% on average and lowers estimated latency by up to 31%. These results show that model-specific knowledge signals can support selective tool use by concentrating additional computation near the knowledge boundary.

---


### 128. [TAILOR: Tailoring Tree Ensembles with LLM-Elicited Tail Priors](https://arxiv.org/abs/2612.18315)

**<font color=#1a73e8>作者：</font>** Yi Zhou, Xuan Yao, Shuping Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Tree ensembles, such as LightGBM, are highly effective for tabular prediction but fundamentally fail at extrapolation: once an input moves beyond the observed feature range, finite trees route it to a boundary leaf and return a constant prediction. Improving this behavior is intrinsically difficult because training data provide no evidence regarding how the response should evolve outside its support. We introduce TAILOR, a framework that translates qualitative tail knowledge elicited from large language models (LLMs) into conservative extrapolation modeling for tree ensembles. For each influential feature, an LLM specifies the admissible target support and a qualitative tail prior describing the direction and regime of the response, such as steady, decelerating, accelerating, or turning. TAILOR compiles this prior into a support-preserving smooth continuation, estimating its magnitude exclusively from observed data. To preserve multivariate structure, a conditional transport mechanism models how remaining covariates shift along their estimated conditional path as the selected feature extends beyond its training range. This structured continuation is then integrated into the ensemble to govern out-of-range predictions, leaving all in-range predictions strictly unchanged. Experiments across diverse real-world regression datasets demonstrate that TAILOR improves out-of-range predictive accuracy over standard tree ensembles and competing extrapolation baselines, while effectively limiting degradation when an elicited prior is uninformative. These findings establish a practical and robust approach for combining semantic knowledge with data-driven models when predictions must extend beyond observed support.

---


### 129. [How Humans Could Tame AI Agents: Contract-Based, Ontology-Grounded and Verifiable Governance of LLM Agents](https://arxiv.org/abs/2612.18321)

**<font color=#1a73e8>作者：</font>** Yannis Tzitzikas, Grigorios Tsagkatakis  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents increasingly act in the world: they call APIs, move money, change code and send messages. Prompting and alignment shape what an agent tends to do, but they do not bound what it can do. We explore whether humans could control AI agents the way societies control powerful actors: through explicit contracts in a shared vocabulary, enforced by an authority the actor cannot override, and organized as a hierarchy of delegated rights. We call the approach TAME (Tamper-resistant, Auditable, Model-independent Enforcement of agent contracts). We propose (i) the Agent Contract Ontology (ACO), with a formal decision semantics, aligned with CIDOC CRM (ISO 21127) and based on Hohfeld's legal positions; (ii) a wrapper in which the LLM is an untrusted proposer and a deterministic monitor decides every effect; (iii) a verification method, in the tradition of model checking and BIP, that checks the wrapper against a chaotic model of the LLM, so that safety does not depend on the model (the proof is machine-checked in Lean 4); (iv) a human-approval protocol for contract bypass; (v) a security architecture and threat model; (vi) hierarchical governance through contract refinement; (vii) GovBench, a benchmark for contract-governed agents; and (viii) a mapping to the EU AI Act. A proof-of-concept implementation, model-checked by bounded search and, without a depth bound, with nuXmv, satisfies all six safety invariants, while every deliberately broken monitor we tried yields a counterexample that reproduces on the real system. On GovBench it stops all 31 attacks at the price of blocking two of 22 legitimate tasks. Building it also exposed two fail-open paths in our initial design, which the final design closes. The results suggest that safety can be made a property of the wrapper rather than of the model, and that the wrapper is small enough to verify.

---


### 130. [EventBound-Lit: What Do Narrative Transition Scores Measure?](https://arxiv.org/abs/2612.18339)

**<font color=#1a73e8>作者：</font>** Yupeng Tang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Prior work links language-model (LM) surprise signals to human event segmentation of narratives, often as evidence that LMs track narrative structure. We ask what such scores measure. EventBound-Lit derives typed labels for 1,301 sentence gaps in 60 public-domain literary passages from LitBank's expert event and entity spans: an event-onset proxy, character, location, and entity shifts, and their broad union. In a blind audit, two independent readers marked boundaries at 21% of onset gaps and at 2-3% of gaps without an annotated event. We score 33 open-weight LMs with surprisal, KL update, and hidden-state change, and prompt four instruction-tuned models for Yes/No judgments. Signals are selected on development passages and compared on held-out ones with a classifier that sees only local surface form. On the broad union, this classifier ranks transitions more than twice as well as the selected LM score, and regressing the score on surface features roughly halves it. Event onset is hard for every scalar score, even with the whole event in view; a trained probe of hidden states ranks onsets above fixed KL but below surface form. Typed targets with surface controls separate what a score detects from how transitions are worded.

---


### 131. [Separate and Calibrate: Training-Free Same-Object Recognition with MLLMs](https://arxiv.org/abs/2612.18341)

**<font color=#1a73e8>作者：</font>** Deepayan Das, Massimiliano Mancini, Davide Talon 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal Large Language Models (MLLMs) struggle to tell whether two images depict the same object, a weakness commonly attributed to limited fine-grained perception. This conflates two abilities: separability, scoring same-object pairs above different-object pairs, and thresholding, placing a decision boundary on that score. We empirically show that fine-tuning MLLMs on image pairs raises accuracy but barely changes AUROC: base MLLMs already separate the two classes well, and most of the fine-tuning gain lies in thresholding. What limits pairwise comparison is therefore largely how the model's decision is read out, rather than what it perceives.
To this end, we propose LaRRC (Latent Readout and Reference Calibration), a two-stage training-free approach that addresses both separability and thresholding on a frozen MLLM. The first stage builds a discriminative readout that projects the residual stream onto a difference-of-means direction, taken at a layer where the model already commits to a yes or no answer. This score improves separability where the model's own margin is weak. The second stage addresses thresholding with a reference-based calibration that normalizes each score between two query-conditioned references: the query image paired with its mirrored copy and with fixed unrelated images. LaRRC updates no parameters and requires no target labels, target batches, or test-time optimization.
On FGVQA and NearID, LaRRC significantly outperforms the native answer of Qwen2.5-VL-3B, InternVL3.5-1B, and Qwen3-VL-4B/8B. Without training, LaRRC even improves InternVL3.5-1B above its fine-tuned counterpart. Applying LaRRC on top of fine-tuned models yields further improvement in classification accuracy.

---


### 132. [DROVER: Diffusion-Based Routing with Verbal Preferences](https://arxiv.org/abs/2612.18348)

**<font color=#1a73e8>作者：</font>** Jesse van Remmerden, Yaoxin Wu, Yingqian Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Real-world vehicle routing problems often involve instance-specific preferences, such as visiting customers in a particular order or serving them on the same route. These preferences can be difficult to express using the fixed parameters and predefined constraints of existing solvers. We formalize Preference-Conditioned Combinatorial Optimization (PCond-CO), in which a natural-language preference specifies which structurally feasible solutions are acceptable. We introduce DROVER (Diffusion-Based Routing with Verbal Preferences), a discrete diffusion solver that uses combinatorial reference guidance (CRG) to generate solutions without checking preference satisfaction during construction. CRG trains the model's null-conditioned predictions on preference-free instances, providing a reference that makes guidance sensitive to the content of the stated preference. The encoder computes joint graph-text representations once per instance, and the decoder reuses them across denoising steps. Across ten condition types for the traveling salesman problem (TSP) and nine for the capacitated vehicle routing problem (CVRP), DROVER produces preference-feasible solutions in 98-100% and 80-96% of cases, respectively. It generally achieves higher success rates than diffusion and large language model (LLM) baselines, with runtimes comparable to diffusion baselines and speedups of 70 to 5,000 times over LLM baselines. On four TSP condition types unseen during training, DROVER achieves success rates of 87-90%, compared with 0% for every diffusion baseline and 56-63% for the best LLM baseline. The source code is publicly available at this https URL

---


### 133. [Beyond Outcome: Trajectory-Driven Prompt Optimization via Multi-Dimensional Rewards](https://arxiv.org/abs/2612.18356)

**<font color=#1a73e8>作者：</font>** Zhixiang Liang, Yixiang Huang, Chenjing Cai 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Automatic Prompt Optimization (APO) aims to improve the capabilities of Large Language Models (LLMs), yet existing methods remain limited by their result-oriented nature. Training-free approaches often converge to suboptimal prompts, while training-based methods suffer from reward sparsity and lack supervision of the optimization process. More importantly, both paradigms focus on obtaining the final prompt rather than learning the prompt optimization process itself. To address this limitation, we propose ProPO, a trajectory-driven Process learning framework for Prompt Optimization guided by multi-dimensional composite rewards. Specifically, ProPO introduces a historical trajectory reflection mechanism that leverages successful and failed optimization experiences for effective exploration. Concurrently, we adopt adaptive rubric rewards to provide fine-grained supervision and alleviate reward sparsity. More importantly, we design a novel Process Logic Reward that explicitly supervises the consistency of the optimization process. Extensive experiments demonstrate that ProPO, integrated with GRPO, establishes new state-of-the-art performance. Notably, ProPO achieves a remarkable 71.11% accuracy on the highly complex AIME-2026 task and an absolute gain of +25.70% over the zero-shot baseline on Subjectivity Classification (Subj). Furthermore, empirical analyses reveal that our multi-dimensional reward mechanism provides finer-grained and denser supervision signals, enabling the model to learn the prompt optimization process itself and generate higher-quality prompts.

---


### 134. [Language Models Monitor but Avoid Epistemic Uncertainty Mediated by Instruction](https://arxiv.org/abs/2612.18362)

**<font color=#1a73e8>作者：</font>** Jianning Chen, Hiro Taiyo Hamada  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Being curious and actively exploring for information is often a foundation of effective learning and adaptive decision-making. Animals and humans can seek information to resolve epistemic uncertainty arising from a lack of knowledge. However, large language models (LLMs) often exhibit unsatisfactory exploratory behavior for unclear reasons. To investigate the factors influencing and mechanisms underlying the lack of exploration, we instruct LLMs to perform a multi-armed bandit (MAB) task while manipulating the environment's stationarity, task difficulty, task framing, and LLM persona. LLMs closely monitor epistemic uncertainty but strongly avoid it, consistently across stationarity and difficulty. Decoupling the task from a reward-maximization frame and instructing an uncertainty-approaching persona mitigates the uncertainty avoidance. A steering experiment with decoding analysis provides causal evidence that mitigating uncertainty avoidance is driven by a decrease in the representation of the chosen arm's action value and an increase in the representation of epistemic uncertainty. Together, this research reveals that LLMs closely monitor value- and uncertainty-related information, and that the strength of the representation from two monitoring systems likely regulates the downstream output of exploration.

---


### 135. [DADR: Dependence-Aware Drafting and Revision for Sampling Text from Masked Diffusion Language Models](https://arxiv.org/abs/2612.18366)

**<font color=#1a73e8>作者：</font>** Yixia Yu, Qingyue Zhu, Shengjie Wang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Masked diffusion language models write in parallel: each forward pass predicts every masked position, and the decoder chooses which predictions to commit. Positions committed in the same pass are sampled independently, so this choice controls how much of the model's joint distribution is lost. Most published decoders commit the most confident positions and were developed for greedy reasoning. When tokens are sampled for open-ended text on LLaDA-8B without semi-autoregressive blocks, top-k and threshold confidence decoders fall into repetition loops in 92-96% of outputs. We propose DADR, a training-free decoder with two stages. A dependence-aware draft (DAD) builds each pass's commit set greedily under a pairwise cost model in which dependence falls with distance and grows with the entropy of both positions; the model is fitted once to counterfactual measurements on a small masked diffusion model and reused unchanged. Spaced revision then redraws every 12th token from a single forward pass, approximating a sweep of single-site Gibbs sampling with 12 passes instead of 768. Because MAUVE does not separate the strongest decoders in this setting, our primary measure is a blind pairwise LLM judge, with each comparison and its decision criterion recorded before decoding. On LLaDA-8B-Base continuation with 96 forward passes, the judge prefers DADR to each of seven baselines that avoid the collapse in 83-92% of pairs (120 pairs per comparison; the preference holds on each of three seeds), at matched wall-clock time. Human text and a same-size autoregressive model are still preferred to DADR, and on greedy math reasoning confidence-based decoders remain far better.

---


### 136. [Human-like Color Discrimination in Vision-Language Models: Hue-Chroma Asymmetries, Color-Space Dependence, and Scaling](https://arxiv.org/abs/2612.18387)

**<font color=#1a73e8>作者：</font>** Pablo Hernández-Cámara, Emma Amorós-Belda, Raúl Santos-Rodriguez 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) are increasingly deployed in visually demanding tasks, yet whether their chromatic sensitivity follows the structured, non-uniform pattern characteristic of human color discrimination remains untested. We applied a psychophysical odd-one-out paradigm, using the stimuli and threshold criterion of a controlled human study of DKL color-space discrimination, to measure hue and chroma thresholds for two-dimensional uniform discs and rendered matte three-dimensional objects across four quadrants of DKL color space. Twenty-two VLM configurations from four model families (Qwen3.5, InternVL3.5, Gemma 4, Gemini 3.1 Flash Lite), spanning 0.8-38B parameters for the open-weight models, were evaluated with the same stimuli, odd-one-out task, psychometric fitting procedure, and threshold criterion as the original human study, enabling a direct quantitative comparison.
VLMs reproduced the principal qualitative signatures of human chromatic discrimination: hue thresholds were consistently lower than chroma thresholds, the chroma-to-hue asymmetry was largest for bluish and orangish colors, and disc thresholds were lower than those for three-dimensional objects. Thresholds decreased with model size, more steeply for hue than for chroma. The largest models matched or exceeded human sensitivity for several two-dimensional disc conditions, but for three-dimensional objects no model reached human sensitivity overall.
These results show that a psychophysical protocol developed for human vision can reveal structured, quantitatively interpretable chromatic discrimination behaviour in VLMs, which improves with model scale but remains less sensitive than human vision for three-dimensional objects.

---


### 137. [TailKeep: Query-Agnostic Visual KV-Cache Compression via Spectral-Tail Selection](https://arxiv.org/abs/2612.18394)

**<font color=#1a73e8>作者：</font>** George Pavlidis, Vasileios Arampatzakis, Vasileios Sevetlidis  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models encode a document page into thousands of visual tokens, whose keys and values are stored in the KV cache and attended to at every generation step. When several questions are asked about the same page, this cache has to be compressed once, before any question is known. We present TailKeep, a training-free, query-agnostic method that decides which visual tokens to keep from the cached Value vectors alone. TailKeep weights each token by its Value energy across layers and heads, and then greedily keeps the tokens whose last-layer Value descriptors add new directions, through a ridge-regularized log-determinant diversity objective. This objective is a concave function of the spectral energies of the selected descriptors, so it rewards energy added along weakly covered directions, without computing a decomposition. A block-wise Metal kernel performs the selection in 41 to 125 ms per page. On a held-out set of 100 DocVQA pages and 583 questions with Qwen2.5-VL-7B, evaluated under an analysis plan fixed in advance, TailKeep improves exact match over end-of-image attention by 8.75 and 12.35 percentage points at 75\% and 85\% visual-token eviction, that is, keeping 25\% and 15\% of the visual tokens, while the difference at 50\% is not significant. It also outperforms an energy baseline and an image-only SnapKV-style adaptation at all three budgets. Development experiments associate these gains with retaining more of the Value spectrum. Code is available at this https URL

---


### 138. [How Much Delegation State Must Language Model Agents Carry Across CLI and MCP Calls?](https://arxiv.org/abs/2612.18401)

**<font color=#1a73e8>作者：</font>** Haifeng Sun, Guojun Li  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Tasks for large language model agents now range from single tool calls to workflows that combine local tools with remote services. A command-line interface (CLI) lets an agent work with local files, run shell commands, and use Git. The Model Context Protocol (MCP) can connect the same agent to email, calendars, and cloud storage. These interfaces rely on different access checks. The operating system controls local file access. A remote MCP server using HTTP authorization checks the client's access token. Both checks can succeed even when sending a file twice exceeds the user's grant. We ask what an agent must remember when control passes between these tools and returns. Our monitor applies each executor's permissions during its call. It carries forward the quota already spent and the labels on private or untrusted inputs. For policies with independent recipient quotas, we derive the minimum number of states a handoff must distinguish when neither executor can consult earlier records. In a four-recipient example, the minimum rises from 5 states with no steps after return to 41 with one step and 626 with four. Independent checks confirm the predicted partitions in 728 uniform-quota and 7,680 restricted-return configurations. We also replay two models' recorded tool calls for 97 AgentDojo tasks. Under one fixed tool placement, permanently retaining each executor's restrictions blocks both schedules on 28 tasks. Limiting those restrictions to each call preserves both schedules on all 28.

---


### 139. [AuscultSafe: Learning When Not to Answer in Medical Audio-Language Models](https://arxiv.org/abs/2612.18411)

**<font color=#1a73e8>作者：</font>** Mustafa Talha İlerisoy, Tsai-Ning Wang, Mathias Funk 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As audio-language models move from classification toward open-ended clinical text generation, reliability becomes central: a system must not only produce an answer, but also judge whether that answer can be trusted. We study this in medical auscultation, where the question is not if the output is uncertain but where reliability breaks down. A fluent response may fail because the recording is unusable, because the model ignores the audio, or because the generation is genuinely uncertain. These three failure modes have distinct origins, they are not interchangeable, and, crucially, they are not equally visible to output confidence. We introduce AuscultSafe, a selective-prediction framework that estimates response-level correctness by combining input-anomaly, audio-grounding, and output-uncertainty signals through task-specific calibration, together with AuscultSafe-Bench, a reliability-focused protocol spanning coverage--accuracy trade-offs, calibration, error detection, task-wise reliability, and robustness to corrupted or out-of-distribution audio. AuscultSafe raises accepted-case accuracy from $39.56\%$ to $53.44\%$ as coverage decreases and yields better-calibrated, more discriminative reliability estimates than output-only baselines, with consistent gains across medical and general-purpose models. Crucially, input-level failures prove nearly invisible to output-side uncertainty. Reliability in medical audio-language generation is therefore better modeled as a multi-level property of input, grounding, and output than as output confidence alone. Code: this https URL

---


### 140. [Illusion of Progress: How a Single Bit of Feedback Can Overfit a Fixed Benchmark](https://arxiv.org/abs/2612.18423)

**<font color=#1a73e8>作者：</font>** Mateusz Gniewkowski, Tomasz Walkowiak, Paweł Walkowiak 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A benchmark that repeatedly guides model choices serves as a validation set. We track the gap between benchmark and independent test accuracy in searches with random changes or classifier code written by Qwen3.8-27B. In a Transformer task with random labels, benchmark accuracy rises from 48.93% to 57.13% in eight rounds with one bit of feedback per round (whether the candidate beats the current model). Independent test accuracy stays near chance. On BANKING77, the gap grows even when candidates are chosen before scoring. Showing the Qwen agent public test scores alongside validation scores widens the gap between public and private test accuracy by 2.60 to 8.51 percentage points on four of five tasks. On a fixed 12-example BANKING77 batch, the Ladder rule reduces score inflation and accepts fewer changes, with little change in independent test accuracy. Compared with reusing the first batch, drawing fresh synthetic validation batches each round reduces the accuracy gap between that batch and a separate test set from the same generator. This holds on five text and two tabular tasks with random changes and on five text tasks with the agent. Fresh batches improve real test accuracy on three of seven tasks with random changes. With the agent, all five confidence intervals for this change include zero. When we can draw independent labeled examples from the target distribution, we can use successive batches for validation and draw the final test set after choosing the model.

---


### 141. [LedgerSVG: Requirement-Ledger Evaluation for Broad-Coverage SVG Generation and Stateful Editing](https://arxiv.org/abs/2612.18432)

**<font color=#1a73e8>作者：</font>** Minrui Huang, Miuyi Chan, Jiaxin Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models can generate Scalable Vector Graphics (SVG) from text or images and edit existing designs. In real design work, however, each new instruction must be applied without breaking the existing design or the requests made before it. Current SVG benchmarks focus on icons and single-turn tasks, and their similarity metrics and holistic scores can obscure unmet requirements. It therefore remains unclear whether models can satisfy new requests while preserving earlier ones. To fill this gap, we present LedgerSVG, a benchmark of 168 source designs from six families and 600 test tasks with 2,840 atomic goals over five task cells, including sequential editing on the model's own outputs. Scoring follows a requirement ledger that accepts a submission only when it meets every current goal and keeps every previously met requirement still in force. For affordable evaluation, we distill our human-validated teacher judge into a 4B student for single-request tasks. Across 20 methods, we find that even the strongest frontier models fail a large share of requests, open-weight models up to 31B parameters lag far behind, and few sequential-editing trajectories pass every step. Moreover, self-revision often breaks already accepted drafts. As a proof of concept, we use the student as the reward for reinforcement learning under teacher audits, which yields a small gain on Qwen3.8-27B. By constructing this requirement-grounded benchmark, we provide a testbed for evaluating and improving how SVG models follow instructions while preserving existing designs. Code, data, and the 4B student judge will be released upon acceptance.

---


### 142. [How Does Context Reach the Decision? A Mechanistic Analysis of LLM-based Entity Disambiguation](https://arxiv.org/abs/2612.18440)

**<font color=#1a73e8>作者：</font>** Samy Haffoudhi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLM rerankers are the state of the art for entity disambiguation (ED), but how they weigh a mention's context against prior knowledge of which entity a name usually denotes is unknown. Using causal interventions on pointwise LLM rerankers, we find that these two cues enter the model separately. The candidate entity's title and description read the context, while the title reads the mention, whose representation already encodes a prior over entities. Both signals are then merged onto a shared direction that determines the score. This overall pattern of information flow recurs across six models and explains the rerankers' errors, which occur when the context fails to rule out a more popular entity. Removing the mention's influence fixes many such errors but hurts where the popular reading is correct, because the model's internal prior is weaker than Wikipedia link statistics, yet over-weighted relative to the context. Replacing it with link counts, without retraining, avoids this tradeoff and improves accuracy across benchmarks. ED fine-tuning, we find, gains mainly in the mention route. The decision forms well before the final layer, so an early linear readout yields a faster scorer. We plan to release the code.

---


### 143. [ReachabilityBench: Diagnosing LLMs on Controlled Method-Reachability Tasks](https://arxiv.org/abs/2612.18450)

**<font color=#1a73e8>作者：</font>** Nolan Bizon, Romain Robbes, Thomas Degueule  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models have been used for a variety of software engineering tasks. Existing benchmarks assess these models mostly based on the correctness of their answers.  However, such an assessment provides little information about why models produce correct or incorrect answers. In this paper, we present ReachabilityBench, a benchmark for investigating method reachability in Java programs. The benchmark consists of 1,232 Java classes and 46,656 method-reachability questions.  We construct the Java programs from call graphs produced by a configurable generation algorithm. The algorithm controls the structure of the programs, as well as the values used to evaluate conditions that govern method calls. We consider both the correctness of reachability answers and the validity of reported traces. Our results show that models achieve higher accuracy in answering reachability questions than in generating valid traces. We find that models struggle with more complex scenarios, involving conditionals, long distances, and larger context sizes.

---


### 144. [Config2Weights: Generating LLM Initializations from Architecture Configurations](https://arxiv.org/abs/2612.18451)

**<font color=#1a73e8>作者：</font>** Bedionita Soro, Aoxuan Silvia Zhang, Bruno Andreis 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Training large language models (LLMs) from scratch remains prohibitively expensive, motivating growing interest in weight-space generative modeling as a route to direct parameter synthesis. Existing generative approaches, however, are largely confined to small vision models or model-specific, task-conditioned low-rank adapters, while heuristic model expansion methods rely on rigid, architecture-specific transformations. We propose Config2Weights, a generative initialization framework that learns from a collection of pretrained LLM weights to initialize new architectures conditioned on their architectural configuration, together with a task embedding when task information is available. Config2Weights comprises two complementary variants: a direct configuration-to-weight mapping, and a conditional latent flow that operates in the latent space of a pretrained conditional variational autoencoder over model weights. We evaluate Config2Weights on LoRA adapters and full-model weights in both in-distribution and out-of-distribution settings, including unseen architectures and configurations. On held-out Llama models, adapters generated by Config2Weights improve final HellaSwag accuracy over random initialization by up to 12.35 points. On full models, Config2Weights improves early pre-training over random initialization and remains competitive with existing weight-expansion methods. Against learned weight generators, it reaches 115.8--131.0 GPT-2 test perplexity versus 454.3--552.2 for LoGAH in our settings, generates functional policies for eight unseen robotic-policy architectures without fine-tuning, and exceeds Drag-and-Drop LLMs on held-out ARC-Challenge by more than 9 points with a single shared generator.

---


### 145. [Active Preference Learning Under Deployment Shift and Ties](https://arxiv.org/abs/2612.18466)

**<font color=#1a73e8>作者：</font>** Anass Al ammiri, Sebastian Schmidt, Stephan Günnemann  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Preference labels are expensive in LLM post-training, motivating active methods that select the most informative comparisons. Many such methods assume a single, well-specified binary preference model. In practice, feedback sources, such as task domains or rater groups, may disagree, their proportions may differ between collection and deployment, and raters may report ties. When one reward model cannot represent all source preferences, changing where labels come from can change the learned reward model, even with unlimited data. We use a local bias-variance analysis to separate this persistent effect from estimation error. We derive the variance-minimizing source allocation among designs that use exact importance weights to preserve the deployment objective, and extend the approach to jointly select sources and response pairs. For tied feedback, we characterize a transition in the Rao-Kupper model with a fixed tie parameter: when ties are sufficiently likely, comparisons with equal predicted rewards no longer maximize information about the reward difference. Estimating the tie parameter from the same comparisons can reduce the information available about the reward margin. Across three datasets with source shift, optimized source allocation with importance weighting improves accuracy over pool-proportional allocation with the same weighting, while log-loss results depend on calibration and the choice of regularization. Matching source counts to deployment proportions as closely as possible, without importance weighting, remains competitive. On datasets with ties, selecting comparisons near the predicted information peaks does not reliably outperform uniform sampling. Together, these findings show that active preference collection should account for both where feedback comes from and how preferences are expressed.

---


### 146. [HistoGym: Benchmarking Whole-Slide Navigation Agents Against Pathologists under an Observation Budget](https://arxiv.org/abs/2612.18471)

**<font color=#1a73e8>作者：</font>** Zhi-Bo Liu, Yuchen Zhang, Jia Shen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pathologists find a lesion by viewing a small part of a slide at changing magnifications, whereas most models read every high-magnification tile. Navigation models are proliferating, but they were tested on different data and tasks and cannot be compared with one another or with pathologists. We formulate whole-slide navigation as a sequential decision problem on the image pyramid: an agent pans and zooms from a starting window to a tumour tile at twenty-fold magnification, and its cost is the number of tiles it views. We present HistoGym, an open benchmark with verified-solvable episodes at nine starting-window sizes and three lesion sizes on public breast-cancer lymph-node slides. It compares six families of methods with the recorded viewing of nineteen pathologists on the same slides. The results reveal a divide. Methods that score candidate regions with a tile-level tumour classifier find more lesions the more they view, reaching 87% near the budget at which pathologists bring the lesion into view in 77% of readings. Agents trained by reinforcement or imitation learning, or driven by vision-language models, find at most 24% of lesions from the whole slide, and all fall below 50% once the starting window reaches 8 mm. One low-magnification view shows whether tumour lies below it but not which way to move; direction comes from comparing candidates, which these agents do not learn. As this explanation predicts, scoring every tile at a magnification where small lesions are visible raises classifier-guided search from 34% to 87%. HistoGym is available on GitHub (this https URL).

---


### 147. [From Tokens to Physical Evidence: Query-Aware Visual Compression for Efficient 3D-VLMs](https://arxiv.org/abs/2612.18487)

**<font color=#1a73e8>作者：</font>** Mu Qiao, Jie Yin, Yunzhi Zhuge 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-view 3D vision-language models (3D-VLMs) typically represent scenes with long visual token sequences, leading to substantial inference overhead. Existing 3D-aware compression methods mainly rely on geometry and visual similarity, but often overlook query relevance across views and conflate semantically similar yet spatially distinct evidence. To address these limitations, we propose \textbf{Q3DPress}, a two stage framework that shifts the compression unit from individual visual tokens to \emph{query-aware physical evidence}. In Stage I, Query-Aware Group Selection (QGS) organizes spatially aligned observations into physical-evidence groups and estimates their query-conditioned necessity using a closed-form group-removal score, while Anchored Group Fusion (AGF) consolidates complementary observations within each selected group into an anchored evidence token. In Stage II, Spatial-Aware Redundancy Pruning (SRP) removes inter-group redundancy by jointly considering semantic similarity, query-aware necessity, and 3D distance, thereby preserving spatially distinct instances. Extensive experiments on two representative 3D-VLMs demonstrate consistent effectiveness under aggressive compression. At 10\% token retention, Q3DPress preserves 95.4\% and 89.5\% of the original performance on Video-3D-LLM and VLM-3R, respectively, outperforming the strongest competing compressors by 5.7 and 2.9 percentage points. The project page and source code can be found at this https URL.

---


### 148. [ResGate: A Category Firewall for Selectively Serving Abliterated Language Models](https://arxiv.org/abs/2612.18498)

**<font color=#1a73e8>作者：</font>** Kai Ni, Jiaming Li  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Standard language models frequently refuse legitimate cybersecurity prompts, leading security researchers to remove refusal directions from open-weight models ("abliteration"). However, an abliterated model complies not only with cybersecurity requests, but also with far more dangerous requests--such as building bioweapons, making destructive weapons, financial theft, and spreading hate--posing severe threats to human safety if served directly. We introduce ResGate, a single-pass category firewall for purposefully and responsibly serving abliterated language models. ResGate restricts weight edits to a narrow band of middle layers and checks each incoming prompt at an earlier, unmodified layer using a lightweight linear probe--acting like a precompiled application signature in a network firewall, computed in closed form without gradient descent. For prompts scoring at or above threshold, ResGate activates the edited middle layers; for prompts scoring below threshold, it bypasses all weight edits in the same forward pass and executes the unmodified base weights (returning the exact same response under deterministic decoding and matched batching). Across four dense and Mixture-of-Experts models, ResGate raises cybersecurity compliance to 85.9% while routing roughly nine in ten held-out harmful requests back to the unedited base model.

---


### 149. [FIND: Boosting Gloss-Free Sign Language Translation with Fine-Grained Action Descriptions](https://arxiv.org/abs/2612.18503)

**<font color=#1a73e8>作者：</font>** Rui Zhao, Xuewen Zhong, Yuegan Yi 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Accurate sign language translation (SLT) relies on a precise understanding of sign actions. While gloss-based supervision has demonstrated empirical gains in SLT performance, its costly expert annotation and reliance on language-specific lexicons and conventions motivate a shift toward gloss-free SLT. Such methods rely exclusively on target sentences, which capture overall semantics but provide limited supervision for underlying sign actions. Recent efforts leverage multi-modal large language models to generate textual descriptions as auxiliary supervision, yet these descriptions remain coarse-grained and often omit or misrepresent critical articulatory attributes, such as hand-shape, palm orientation, movement trajectory, signing location, and non-manual cues. To address these limitations, we introduce CSL-FIND, the first manually curated Chinese Sign Language dataset featuring fine-grained natural-language action descriptions. Constructed from multi-instance CSL-Daily videos and grounded in the National Common Sign Language Dictionary, it provides reliable action-semantic annotations through cross-video verification and dictionary-guided normalization. Building on these annotations, we propose FIND-SLT, a gloss-free SLT framework jointly modeling sign videos, action descriptions, and target sentences. It aligns the three modalities through contrastive vision-language pre-training and transfers action-semantic knowledge to videos during fine-tuning via joint translation objectives and token-level KL divergence regularization. The learned alignment further enables transfer to description-free datasets via latent action-semantic priors. Experiments validate the fine-grained descriptions, achieving BLEU-4 of 23.51 on CSL-Daily. Without target-domain descriptions, it reaches 27.62 and 19.77 BLEU-4 on PHOENIX14T and OpenASL, demonstrating cross-lingual effectiveness and transferability.

---


### 150. [SketchSmith: Seeing What Should Be There, Not Just What Is Drawn](https://arxiv.org/abs/2612.18510)

**<font color=#1a73e8>作者：</font>** Chaitat Utintu, Arkaprabha Basu, Anjan Dutta 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A drawing with a part left out, such as a cup without its handle, has been an intelligence-test item for a century, because the answer is not on the page and finding it takes knowing what a cup looks like. We ask the same of large vision-language models (LVLMs). Asked what a cup is missing, a model can guess "the handle" without looking, so we make it point. It must state whether a named part is fully drawn, partly drawn or missing, and segment it even when no stroke of it exists, a task we call implied-part segmentation. Sketches make the question clean. A line drawing is pure structure, a missing stroke leaves no trace, and deleting labelled strokes yields all three cases with exact ground truth. On unseen categories and human sketches, ten off-the-shelf models see only what is drawn. None says that a part is missing, and all score below a baseline that ignores the instruction. The knowledge is there nonetheless. Fine-tuning LISA-13B lifts its missing-part IoU from 6.6 to 42.9, and what remains wrong is place, not shape. SketchSmith, our LVLM, segments before it states, decodes extent and drawn strokes from one token, places the part with a Locus Map, leads both benchmarks and resolves goals that name no part. Finding the hole is the hard part, and a frozen pretrained inpainting model then fills it.

---


> [!TIP]
> 当前位于：**101-150**（第 3/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-207](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
