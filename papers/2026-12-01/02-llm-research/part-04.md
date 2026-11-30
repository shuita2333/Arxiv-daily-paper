# 🧠 大模型相关研究 | 2026年12月01日

> 本类共 **436** 篇论文：已确认 **411** 篇，待复核 **25** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**151-200**（第 4/9 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-436](./part-09.md)

---

### 151. [Constella:Learning What Goes Where through Configurational Binding in Vision-Language Models](https://arxiv.org/abs/2611.36163)

**<font color=#1a73e8>作者：</font>** Ziyu Fan, Junming Liu, Dingshuo Chen 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language Models (VLMs) excel at visual understanding, but still struggle to reason reliably about spatial relationships. Models may capture relevant visual cues while failing to organize them into a coherent spatial representation, limiting their ability to reason reliably about spatial structure. To address this, we propose Constella, a post-training framework that strengthens spatial reasoning through configurational binding. Constella first constructs a privileged teacher context with a joint spatial view and correspondence-aware attention, which organizes local object evidence within a shared spatial frame. It then transfers this capability to the student through on-policy self-distillation, enabling the model to internalize the enhanced spatial reasoning while requiring only the original image at inference. To preserve general capabilities during spatial adaptation, we further introduce gradient decomposition to reduce interference between spatial learning and general capability retention. Finally, we present FineBind, a benchmark tailored for evaluating object-location association and global spatial configurations. Extensive experiments show that Constella consistently outperforms strong baselines across multiple spatial benchmarks with robust out-of-distribution generalization across diverse scenes.

---


### 152. [Framing Goal-Directed Reasoning with Critique-Centric Refinement for LLM-Symbolic Planning](https://arxiv.org/abs/2611.36164)

**<font color=#1a73e8>作者：</font>** Xuelong Liu, Jiahao Zhao, Qingchao Kong 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Planning has been a central field in AI and agent research. Despite recent advances in large language model (LLM) reasoning, accurate planning remains challenging as it requires LLMs to reason over long-horizon action sequence and coordinate multi-step decision toward goal attainment. Symbolic planning, with its explicitly represented action semantics and precisely generated plans, provides a well-structured schema for promoting the planning capabilities of LLMs, represented by LLM-symbolic planning. However, existing LLM-symbolic planning approaches typically rely on direct action-sequence generation or free-form reasoning, without explicit mechanisms to frame the representation and causal dependencies underlying plan construction and revision, potentially leading to planning failures. To improve the planning capabilities of LLMs, in this paper, we propose LLM-GRCR, a structured framework that formulates LLM-symbolic planning as two complementary components: goal-directed plan generation and critique-centric plan refinement, both grounded on a shared structured representation of action semantics, causal dependencies and conflicts. Specifically, goal-directed plan generation utilizes structured representation of causal dependencies to facilitate CoT-like LLM reasoning for reliable plan construction. Critique-centric plan refinement then identifies causal threats and ordering constraints (i.e. critiques) as structured representation to support agentic LLM self-improve. Experiments across eight standard planning domains show that LLM-GRCR achieves the highest average problem-solving rate among the representative baselines, demonstrating the effectiveness of our neuro-symbolic framework with explicitly framing of plan generation and refinement.

---


### 153. [Think More or Look Again? Training-Free Test-Time Scaling for Multi-Image Medical Reasoning](https://arxiv.org/abs/2611.36166)

**<font color=#1a73e8>作者：</font>** Ali Khoramfar, Mohammad Mahdi Salmani-Zarchi, Mohammad Javad Dousti 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical image interpretation often requires integrating complementary evidence distributed across multiple imaging sequences. Although test-time scaling may improve model performance by allocating additional inference computation, extending textual reasoning alone can reduce visual grounding. We study staged visual inference, a training-free strategy in which a vision-language model first interprets one imaging sequence and subsequently receives complementary images while preserving its inference prefix. Experiments with Qwen3.5-9B and InternVL3.5-8B on a balanced cohort of 90 patients with brain MRI examinations show that the timing and direction of evidence presentation materially affect diagnostic performance. Presenting T2 before T1CE improves balanced accuracy over the corresponding joint-input baseline by 16.7 and 11.1 percentage points for Qwen3.5-9B and InternVL3.5-8B, respectively. These gains are not reproduced by text-only continuation, which consistently increases prediction instability and reduces accuracy. Built-in thinking also incurs substantially greater token and latency costs and can degrade staged inference. Evaluation on prostate and liver MRI demonstrates that the benefits transfer selectively across datasets and models. Overall, staged visual presentation can support diagnostic revision without retraining or architectural modification, but its effectiveness depends on sequence order, model behavior, and the clinical task.

---


### 154. [Building Conversational Digital Twins of Natural Ecosystems with Reactive Artificial Intelligence](https://arxiv.org/abs/2611.36169)

**<font color=#1a73e8>作者：</font>** Gianpaolo Coro, Pasquale Bove  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A framework for building a conversational digital twin of a natural ecosystem (DTE) is presented. Its reactive architecture uses semantic routing and predefined analytical workflows to separate scientific computation from language generation. The framework integrates harmonised and live data, scientific literature, species distributions, ecosystem risk assessment, and scenario simulation. A Massaciuccoli Lake basin case study (Tuscany, Italy) compares two LLM-led retrieval baselines, termed agentic in this study, with four reactive configurations: Llama-3.2-3B and Gemini-3.5-Flash in both architectures, plus reactive Llama-4-Scout and Qwen3-8B. Reactive configurations achieved higher correctness, quantitative grounding, and hallucination control, whereas agentic baselines produced richer ecological narratives. Reactive Gemini scored highest overall. Reactive Llama-3.2 approached larger models' performance, suggesting that external analytical computation can partially compensate for limited LLM capacity. The framework provides a modular, explainable foundation for conversational DTEs.

---


### 155. [SBERT-InterpEVAL: A Semantic Evaluation Framework for Large Language Models in Fine-Grained Mental Health Topic Classification](https://arxiv.org/abs/2611.36170)

**<font color=#1a73e8>作者：</font>** Cristina Luna-Jiménez, Nicolas Wagner, Stefan Ultes 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> It is estimated that 46% of EU citizens experienced psychosocial issues in 2023, highlighting the need for scalable tools to support mental healthcare. Natural language processing can assist clinicians by automatically analyzing users' written expressions, enabling diagnosis and longitudinal monitoring. While prior research has focused on fine-tuning language models to identify specific mental health conditions (e.g., anxiety or depression), it remains unclear whether domain-adapted models generalize to fine-grained classification of diverse mental health topics, including conditions, causes, and symptoms, compared with their general-domain counterparts. This challenge is compounded by the scarcity of richly annotated datasets and the lack of fair evaluation methodologies across different language model architectures. To address these gaps, we evaluate two conversational datasets comprising more than 28 mental health topics and introduce a semantic evaluation framework that enables equitable zero-shot comparison between masked (RoBERTa) and causal (Llama-2) language models by projecting model outputs and topic labels into a shared embedding space. We further compare general-purpose and mental-health-adapted variants using both zero-shot prompting and embedding-based classification. Our results reveal that open-domain models can unexpectedly outperform domain-adapted models under zero-shot evaluation, whereas this advantage diminishes or reverses when using embedding extraction. Additionally, causal language models generally outperform masked language models in topic recognition, albeit at greater computational cost. These findings demonstrate that conclusions about domain adaptation depend strongly on the evaluation strategy and highlight the importance of employing complementary evaluation methods when assessing language models for fine-grained mental health topic classification.

---


### 156. [TS-RSI: Recursive Self-Improvement in Long-Term Time Series Forecasting](https://arxiv.org/abs/2611.36174)

**<font color=#1a73e8>作者：</font>** Xinhua Miao, Bowei Yang, Zhengong Cai  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Forecasting systems increasingly let LLMs write programs and revise them from validation feedback, a loop of recursive self-improvement (RSI). We introduce TS-RSI, a pre-registered testbed on long-term time series forecasting that pairs every loop with a trivial competitor encoding the same structure by hand. TS-RSI-Code uses one LLM-written program per dataset as a feature generator for a ridge correction to a closed-form CycleNet-style learner, with gap-matched fitting and a per-horizon fallback against drift. Relative to the CycleNet cycle, it lowers error by 14-27% on the held-out PEMS datasets and costs at most 1% on the other held-out datasets. The PEMS gain is a weekly cycle: choosing a daily or weekly cycle on validation does at least as well without an LLM, and iterating on the program improves the median by at most 0.8% while validation overstates its gains. TS-RSI-Struct instead lets the LLM search the cycle length from validation feedback. Starting from a one-day prior on every dataset, it reaches the weekly cycle within three evaluations, beats random search by 4-7% with three LLMs and ties the trivial competitor, for 0.24 CNY. When the prior is wrong on two structural choices, the loop falls behind random search.

---


### 157. [Automating Domain Model Generation and Refinements for LLM-Symbolic Planning via Semantic-Enriched Agentic Framework](https://arxiv.org/abs/2611.36182)

**<font color=#1a73e8>作者：</font>** Xuelong Liu, Jiahao Zhao, Qingchao Kong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Symbolic planning is a solid AI research and application field, which relies on well-defined domain models typically represented in the PDDL planning domain definition language. Automatic construction of such domain models remains a challenging task. Recent advances in large language models (LLMs) have identified the importance of symbolic planning in LLM reasoning, and motivated LLM-symbolic planning as a means to generate PDDL domain models from natural language descriptions. However, due to the semantic ambiguity and the limited self-verification capabilities of current LLMs, existing approaches mainly depend on predefined predicate sets, ground-truth domain models, or human feedback, and may produce syntactically incorrect or semantically inconsistent domain models. To address these limitations, in this paper, we propose a semantic-enriched agentic framework LLM-DMGR to automate domain model generation and refinements for LLM-symbolic planning. Our framework first extracts structured semantic knowledge from concise descriptions of domain actions to enrich LLM-based domain model generation. It then performs action-level refinement to detect syntactic errors and semantic inconsistencies in an action-by-action manner. It further applies plan-level agentic refinement, where each LLM agent utilizes planner feedback to coordinate the refinement process via multi-agent collaboration. Experiments on ten planning domains demonstrate that our approach substantially improves problem-solving rate over representative baselines, highlighting its effectiveness in enhancing domain model generation and refinements, and LLM-based planning.

---


### 158. [GPTKB Studio: Building Disambiguated Knowledge Bases from Any Language Model, on Any Topic, On the Fly](https://arxiv.org/abs/2611.36191)

**<font color=#1a73e8>作者：</font>** Luca Giordano, Yujia Hu, Simon Razniewski  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Knowledge materialization shifts the study of LLM knowledge from answering predefined benchmark questions to systematically extracting entire knowledge bases (KBs). Yet, existing approaches have largely confined materialization to offline processes, making KBs available only as precomputed artifacts. We present GPTKB Studio, an open-source, interactive web system for knowledge materialization. Users can configure materializations in their browser, specifying an OpenAI-compatible endpoint, topic, seed entity, language, prompts, stopping criteria, and separate models for each phase. They can monitor progress in real time, explore the resulting KB as interlinked HTML pages, or download it as a SQL database. The backend inherits the on-the-fly disambiguation pipeline of GPTKB 2.0 (Hu et al., 2026b), producing canonicalized entities, relations, and classes with fully auditable disambiguation decisions. We evaluate speed, scalability, and domain-specific disambiguation accuracy, demonstrating that GPTKB Studio can rapidly construct large, accurately disambiguated, domain-specific KBs. The system is available at this https URL, with source code at this https URL.

---


### 159. [Tracing Whose Voices Survive AI Summarization: An Evidence-Linked Audit Interface for Civic Synthesis](https://arxiv.org/abs/2611.36194)

**<font color=#1a73e8>作者：</font>** Sachit Mahajan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language-model summaries can make a contested civic record appear more settled than the underlying contributions. Qualifications, minority positions, and unresolved disagreements may disappear even when a summary remains fluent and factually plausible. This paper presents Provenance Lab, an open-source application for tracing summary sentences and claims to candidate source passages. The interface keeps weak, missing, and unassessed cases visible and carries the evidence through review, revision, and export. In two meeting benchmarks, a semantic search model ranked relevant transcript passages higher on average than keyword search did. The same model did a better job of matching policy arguments to expert-written key points. ExplainMeetSum, one of the meeting benchmarks, includes human annotations that identify passages supporting the reference summaries. The model ranked one of those passages first 55.9% of the time, on average across the 35 meetings in that benchmark. Provenance Lab therefore shows several passages so reviewers can look beyond the first match. In published deliberation data, similarity to an individual's contribution modestly improved prediction of that participant's preferences. Adding minimum alignment and the Gini coefficient together yielded no detectable improvement. These results support the use of retrieval to locate candidate evidence. Whether the interface helps facilitators find more omissions or make better revisions remains an open question.

---


### 160. [Stiefel-Projected 4D Tucker Fast-Weight Memory: Zero-SVD Cubic-Kernel Linear Attention, Exact Subspace Unlearning and O(1) Multi-Hop Retrieval](https://arxiv.org/abs/2611.36196)

**<font color=#1a73e8>作者：</font>** Shubham Barmase  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Linear-time sequence models and fast-weight associative memories (Linear Attention, RetNet, Mamba-2, Gated DeltaNet) compress sequence history into a fixed 2D matrix state to achieve O(1) per-token inference, but degree-1 dot-product kernels suffer distractor bleed-through and sharp capacity collapse once stored items exceed O(d) on correlated embeddings. We introduce Stiefel-Projected 4D Tucker Fast-Weight Memory, elevating the recurrent state to an asymmetric 4th-order Tucker core projected through orthonormal Stiefel frames. We prove two exact structural theorems: (1) ambient 4th-order outer-product updates map isomorphically into the latent core with zero SVD truncation, and (2) parallel dual-form training computes a degree-3 product kernel ((Q2 K2^T) * (Q3 K3^T) * (Q4 K4^T) * M) V1 without materializing the 4D core, matching O(1) recurrent inference to max_diff = 2.29e-6. Using three independent Stiefel key frames (r_k = 10 -> 1,000 effective key dims) with r_v = 64 (64,000 floats = 250 KiB, smaller than a 256x256 2D matrix), our Hadamard-Gram Dual-Ridge solver achieves 98.6% Recall@1 at N = 1,024 correlated needles (4x past D = 256) where 2D DeltaNet collapses to 0.0%. On real BAAI/bge-small-en-v1.5 Wikipedia embeddings (1,000 edges), a single 0.256 MB 4D core hits 99.8% Recall@1 vs 94.8% for a 2.3x larger 2D core; on 12k-edge HotpotQA (1,500 bridge questions), it reaches 82.6% Both-Gold@2 vs 29.6% for single-shot Vector RAG. Dropped into a 4-layer TinyStories Transformer, 4D Stiefel-Tucker Attention reaches 111.78 PPL (2.88M backbone) vs 116.76 PPL for 2D Linear Attention (3.16M) and 134.09 for Softmax (3.15M), while achieving 100.00% on over-saturated MQAR and bit-exact (||Mk|| = 0.0000) 1-step machine unlearning via orthogonal subspace erasure.

---


### 161. [Waypoint: Collaborative Planning and Authorising with Coding Agents](https://arxiv.org/abs/2611.36197)

**<font color=#1a73e8>作者：</font>** Ludwig Felder, Leon Cena, Chunyang Chen  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> When delegating tasks to autonomous coding agents, developers increasingly rely on plan modes to review intended changes before execution. However, because current agents generate these plans as flat conversational text, developers struggle to pinpoint flawed assumptions, attach localised feedback, or verify if a chatbot's revision addresses their concerns. As agents tackle more complex, long-running tasks, this intermediate step becomes a critical bottleneck. Flawed, unquestioned assumptions during planning may lead to incorrect implementations and lost trust. To make pre-execution oversight collaborative, we built Waypoint, a system informed by a formative study ($N=10$) that replaces chat outputs with structured, editable plans. A controlled, within-subjects study (N=16) compared this system against native plan modes. Waypoint enabled users to address software behaviour and verification inside plans more frequently and locally. Users reported greater control reviewing intended work while spending more time reviewing. Our study explores the design of collaborative planning and authorisation.

---


### 162. [Grouped Mixture-of-Experts](https://arxiv.org/abs/2611.36205)

**<font color=#1a73e8>作者：</font>** Chao Wang, Tao Zhou, Jiaqi Zhang 等 19 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Fine-grained expert segmentation has become a cornerstone of modern mixture-of-experts (MoE) architectures. Extending this design along an orthogonal dimension, we introduce Grouped Mixture-of-Experts (GMoE), which projects the hidden state into multiple low-dimensional groups, each with an independent router and dedicated expert pool, before merging their outputs back into the residual stream. To integrate this grouped architecture into established fine-grained MoE training recipes, we develop a training-aligned parameterization that enables their reuse without additional hyperparameter tuning. Together, the architecture and its tailored parameterization improve sparsity scaling at a constant active-compute budget. Power-law fits indicate that fine-grained MoE requires approximately 1.79 times GMoE's sparsity ratio to achieve the same validation loss. Scaling up to 69B parameters, GMoE outperforms its fine-grained baseline on all 13 benchmarks after 5T training tokens and surpasses LatentMoE on 10 of 13 benchmarks after 1.4T tokens. At the systems level, placing each group's expert pool on a single rank under expert parallelism keeps dispatch and combine local, eliminating routing-dependent workload imbalance across ranks, while kernel optimizations further accelerate local execution. Collectively, these results demonstrate that GMoE improves both model performance and distributed training efficiency.

---


### 163. [ReWorldBench: Evaluating Code-Based Reconstruction and Editing of Realistic 3D Scenes](https://arxiv.org/abs/2611.36206)

**<font color=#1a73e8>作者：</font>** Ruibing Wang, Congyue Zhou, Zhen Fang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reliable 3D scenes provide a foundation for interactive experiences and embodied simulation. Coding agents offer a flexible way to build and edit these scenes through executable programs that describe geometry, appearance, and layout. These tasks, however, require not only executable code and convincing renderings, but also coherent layouts and physically plausible object relationships. Assessing these requirements is challenging, since spatial relationships are complex and meshes are often not clearly grouped into objects. We introduce ReWorldBench, a benchmark for code-based reconstruction and editing of realistic 3D scenes. First, we construct a dataset using a multi-agent pipeline for reference-image analysis and a three-stage workflow for Blender Python code generation, yielding 50 scenes across 20 categories with 2,350 assets. Second, we define three complementary tasks: image-conditioned reconstruction, asset-constrained layout, and instruction-guided editing. Together, they comprise 200 task instances spanning indoor and outdoor environments. Third, we establish a task-specific evaluation framework that assesses execution validity, task fulfillment, visual quality, and physical plausibility. Experiments on eight frontier coding agents show that, while leading agents reliably produce executable code, no single agent excels across all three tasks. These results highlight the gap between executable code and visually faithful, physically plausible, and controllable 3D scenes.

---


### 164. [AgriGym: Benchmarking Evidence-Grounded Tool-Use in Multimodal Agents for Agricultural Consultations](https://arxiv.org/abs/2611.36217)

**<font color=#1a73e8>作者：</font>** Boyu.Luo, Yilun.Liu, Yanran.Tang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agricultural AI assistants are increasingly expected to support plant health consultation. Current agricultural benchmarks mainly evaluate agricultural knowledge understanding or consultation response generation, but they largely overlook the evidence-seeking process used by agricultural experts. Real agricultural consultation is a problem-solving process under uncertainty, where experts gather evidence, compare possible causes, and justify recommendations with supporting rationales. To address this gap, we introduce AgriGym, an executable benchmark that models agricultural consultation as a multi-step agent-environment interaction. In AgriGym, an agent repeatedly observes the current task state, requests additional evidence, evaluates the returned feedback, and eventually produces an evidence-grounded final recommendation. Since agricultural consultation does not admit a single gold reasoning path, AgriGym does not evaluate agents by matching predefined tool sequences. Instead, it assesses whether an agent can identify missing evidence, retrieve relevant information, and ground its final recommendation in the evidence collected throughout the consultation process. The trajectory-aware judge separately assesses outcome quality and process reliability by examining evidence relevance, evidence grounding, trajectory coherence, visual evidence use, and tool-use effectiveness. Human-expert verification and cross-judge evaluation further support the reliability of the evaluation protocol. Experiments with diverse vision-language agents show that AgriGym enables comprehensive evaluation of agricultural agents by separating final recommendation quality from the reliability of the supporting evidence-seeking process.

---


### 165. [ARCH3D: Agentic Reconstruction of hierarCHical 3D building models](https://arxiv.org/abs/2611.36220)

**<font color=#1a73e8>作者：</font>** Ruiqi Cui, Thor Vestergaard Christiansen, Morten R. Hannemose 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce ARCH3D, a new method for generating hierarchical geometric 3D models of buildings from photographs using an AI agent. Our work is motivated by the increasing focus on recycling materials and repurposing rather than demolishing buildings. Both recycling and repurposing require semantically rich and geometrically accurate building models to assess the types and quantities of structural elements. Purely visual representations, such as those produced by Neural Radiance Fields (NeRFs) or 3D Gaussian Splatting, and 3D surface reconstructions, such as polygonal meshes produced by methods like NeuS, do not inherently provide this information. Our method uses the agent's ability to interpret photographs and recognize individual objects. The agent also measures building elements using semantic cues from segmentation masks and geometric information from dense COLMAP reconstructions. These measurements and visual observations guide the construction and iterative refinement of the 3D building model. The hierarchical structure of the 3D building produced by our method makes it straightforward to remove or modify attached objects, temporary installations, and interior furnishings. Furthermore, they contain functional elements such as doors and windows. We evaluate our method on diverse building datasets and compare it with existing work. Our ablation study examines how harness control, GPT model variants, and reasoning effort affect reconstruction quality, alongside their time and token costs.

---


### 166. [Sparsity-Adaptive Mixture-of-Depth for Efficient Vision-Language Models](https://arxiv.org/abs/2611.36226)

**<font color=#1a73e8>作者：</font>** Bairui Li, Xinyu Wei, Xuyang Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) incur substantial computational costs during prefilling for long-context visual understanding. Many visual token reduction methods rely on fixed-budgets or predefined training schedules without sparsity-adaptivity, while content-adaptive approaches may entail train-inference discrepancies, complex training pipelines, or incompatibility with progressive sparsification. We propose Sparsity-Adaptive Mixture-of-Depth (SA-MoD), a single-stage post-training framework that progressively learns content-adaptive, layer-wise visual token routing through a dense-to-sparse transition, by integrating The Parameterized Thresholding Mechanism, RouterNorm, and Density-aware Regularization. We adopt On-Policy Distillation as the training objective and introduce Online Hidden-State Alignment (OHiSA), which aligns teacher and student hidden representations conditioned on the student's sparse trajectory, to provide reliable layer-wise supervision. Extensive experiments on Qwen3.5-4B across 12 image and 5 video understanding benchmarks demonstrate that SA-MoD retains 99.60% and 95.57% of the dense model's performance on image tasks with 25% and 5% vision-token retention, respectively, while preserving 97.78% and 96.77% of the dense model's performance on video tasks at 25% and 10% retention, respectively. For efficiency, SA-MoD achieves up to 3.95$\times$ end-to-end speedup. These results demonstrate the potential of SA-MoD for efficient VLM inference under long visual contexts.

---


### 167. [Unpredictable But Expected: Informativity Effects in Large Language Models](https://arxiv.org/abs/2611.36231)

**<font color=#1a73e8>作者：</font>** Guifu Liu, Soyoung Oh, Vera Demberg  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Human comprehenders are sensitive not only to how predictable an utterance is, but also to how \textit{informative} it is: in contexts that raise expectations of newsworthy content (e.g., a surprising protagonist), unpredictable but informative continuations are easier to process than predictable ones. We investigate whether such \textbf{informativity effects}, well documented in human reading times, also arise in LLMs. We find that model surprisal does not capture the reversal effect (that an unpredictable continuation is easier to process than a predictable one). In contrast, sentence completions become more variable and less typical when the context licenses informativity. Verbalized judgments from reasoning models exhibit informativity effects --- but only when the context raises informativity expectations through explicit semantic cues. Our results suggest that under a surprisal account of processing effort, models' next-word distributions cannot explain informativity effects found in humans. Instead, their informativity sensitivity likely emerges through post-hoc inference.

---


### 168. [Proxy-Manifold-Guided Denoising for Training-Free Adaptation of VLMs](https://arxiv.org/abs/2611.36237)

**<font color=#1a73e8>作者：</font>** Maximilian Forstenhäusler, Moritz Thoma, Emad Aghajanzadeh 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In spite of its name, source-free domain adaptation (SFDA) is not entirely source-free. Although source data remains inaccessible during adaptation, existing methods require a task-specific source-trained model. Recent SFDA approaches increasingly employ VLMs to guide adaptation. Despite outperforming conventional approaches, VLM-guided methods exhibit limited variation in target-domain accuracy across various source-domain initializations. This motivates improving the VLM guidance and raises the question: can VLM predictions that are refined independently of a task-specific source model provide more effective supervision for vision classifier adaptation? We frame this perspective as source-independent domain adaptation (SIDA), a unifying taxonomy which advocates decoupling transductive prediction refinement of foundation models (FMs) from downstream classifier training. Building on this, we propose Proxy-Manifold-Guided Denoising (ProMD), a training-free adaptation approach for VLMs. ProMD denoises zero-shot logits using nearest-neighbor consensus on a proxy manifold. To address errors remaining after denoising occurred, ProMD optionally queries a frozen LVLM over a sample's top-5 classes. Across 14 datasets, ProMD improves CLIP ViT-B zero-shot accuracy by $\sim$7 pp, while ProMD+ improves SOTA-refined accuracy by $\sim$2.5-3.5 pp, demonstrating benefits beyond zero-shot refinement. Within SIDA, ProMD's pseudo-labels enable separately trained classifiers to outperform SFDA methods by $\sim$3 pp without task-specific source training.

---


### 169. [Nexus: Empowering Every Device with Safe On-Device AI](https://arxiv.org/abs/2611.36245)

**<font color=#1a73e8>作者：</font>** Pavan C Shekar, Aswanth Krishnan, Arpit Jain  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Everyday devices such as phones, laptops and desktops can now run language models offline, but they are compute-constrained and typically have between 8 and 32 GB of memory, and a model that fits one device may not fit another. Choosing a model, a file format and a precision that together fit a given device is hard, and a poor choice could leave the device unrecoverable. Existing work improves single stages such as quantization or runtime speed, and tools that estimate memory fit never run the model. What is missing is an end-to-end path that checks safety before any ranking, delivers the chosen model, and measures it on the device. We build that path as Nexus and test it on one real phone, emulated small devices and a server: on the phone, a deployed model matched the server's pass or fail on 171 of 180 items, and every model marked safe on the devices loaded successfully. Code: this https URL

---


### 170. [Investigating the Role of Reasoning Augmentation in Parameter-Efficient Fine-Tuning for Implicit Sentiment Analysis](https://arxiv.org/abs/2611.36255)

**<font color=#1a73e8>作者：</font>** Hoang Nguyen Minh, Huy Luu Gia, Dang Van Thin  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Implicit Sentiment Analysis (ISA) demands complex reasoning often absent in standard supervised models. This paper explores the potential of parameter-efficient fine-tuning (PEFT) for ISA using Gemma-7B with Low-Rank Adaptation (LoRA). We introduce a reasoning-aware framework that augments training with structured linguistic rationales distilled from GPT-4o. Experiments on SemEval-2014 benchmarks demonstrate that our framework significantly outperforms BERT-based and prompt-based baselines, achieving parity with 11B-parameter models. Crucially, we identify a domain dependency: while reasoning augmentation enhances performance in subjective contexts (Restaurant) by bridging semantic gaps, it can introduce detrimental noise in objective technical domains (Laptop) through the over-interpretation of factual specifications.

---


### 171. [BALANCER: Balanced Agentic Learning via Adaptive dyNamic Context ExtRaction for Hard Word Sense Disambiguation](https://arxiv.org/abs/2611.36259)

**<font color=#1a73e8>作者：</font>** Deshan Sumanathilaka, Nicholas Micallef, Julian Hough  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large Language Models (LLMs), trained on trillions of tokens, demonstrate strong capabilities in capturing common lexical semantics. However, these models still struggle with less frequent homonyms, which are underrepresented in training data and receive limited attention during inference. As a result, misinterpretations of such senses can propagate substantial downstream errors, especially in domain-specific contexts. We propose an Agentic LLM-driven pipeline that dynamically retrieves and integrates external knowledge to enhance sense interpretation. The proposed framework promotes balanced consideration of all possible word senses during the reasoning process, enabling more accurate identification of the intended meaning in context. We benchmark our approach against two-step fine-tuned, low-parameter LLM baselines and show that enforcing balanced sense representation significantly improves Word Sense Disambiguation (WSD) performance. Our method achieves state-of-the-art performance on rare and hard senses (HardEN & 42D) benchmarks. In addition, we introduce HardMWSD, a curated subset of XLWSD designed to stress-test edge cases across languages. Experimental results confirm that the proposed Agentic approach generalizes effectively in multilingual settings, establishing a robust and scalable solution for fine-grained sense disambiguation.

---


### 172. [BASIL-W: Scope-Aware Evidence for Text-to-SQL Selection](https://arxiv.org/abs/2611.36264)

**<font color=#1a73e8>作者：</font>** Anup Roy, Rishabh Gyanendra Upadhyay, Animesh Rameshbhai Panara 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Execution feedback can mislead text-to-SQL selectors when incomplete query outputs are treated as conclusive evidence. BASIL-W represents observations as scope-aware witnesses containing the executed SQL, its output, completion status, and certified scope. An absence claim requires a completed check covering the claimed predicate and domain. A 2x2 factorial experiment varies scope metadata and an explicit instruction while holding the model, candidates, and probes fixed. On the full Spider and WikiSQL test splits with GPT-4.1, execution accuracy increases from 85.98% to 88.50% and from 90.50% to 91.60% (all six paired contrasts Holm-adjusted p<0.006). The combined interface outperforms either factor alone. The arm ordering also holds with Qwen2.5-Coder-32B and Llama-3.3-70B and on BIRD dev, where the gain reaches +3.7 percentage points. Observed margins over the strongest matched selection baseline are +1.58 on Spider, +1.76 on BIRD dev, and +0.15 on WikiSQL; these comparisons lack paired uncertainty estimates. The Spider audit found unsupported absence-claim rates of 12.0% for raw evidence and 4.3% for BASIL-W. The design does not isolate scope content from prompt length or presentation, and the audit does not establish a causal mechanism.

---


### 173. [FocusEarth: Where to Look and What to Preserve for Ultra-High-Resolution Remote Sensing VQA](https://arxiv.org/abs/2611.36278)

**<font color=#1a73e8>作者：</font>** Wanghao Sun, Nanqing Liu, Yu Sun 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Ultra-high-resolution (UHR) remote sensing visual question answering (RS-VQA) requires interpreting fine-grained local details within their global spatial context under limited visual-token budgets. Region selection identifies where relevant evidence may lie, but does not determine which encoded features to retain when compressing the full scene. We propose FocusEarth, a training-free framework that couples where to look in the source image with what to preserve in the encoded visual representation. Entity and context descriptions derived from each question capture the objects of interest and their spatial relationships. Multiple frozen image-text encoders score full-region and local views of candidate source regions. Their scores are standardized and their regional distributions matched in entropy before fusion, allowing complementary responses to guide selection under a fixed region budget. The selected source regions are then mapped onto the encoded feature grid of a resized full-scene image. Their corresponding features are retained individually, while the remaining features are spatially aggregated, preserving selected evidence within a compact, spatially aligned representation. Across four UHR RS-VQA benchmarks, the method ranks first in overall accuracy on three. On MME-RealWorld-RS, it improves direct Qwen3-VL-8B inference by 13.80 percentage points while reducing visual-token count by 54.0% and answering-stage latency by 49.0%, with region scoring and selection precomputed offline. The code is available at this https URL.

---


### 174. [SpecGUI: Co-Designing Phase-Specialised Speculative Decoding and Visual Token Pruning for Efficient GUI Agents](https://arxiv.org/abs/2611.36290)

**<font color=#1a73e8>作者：</font>** Guanxi Lu, Young D. Kwon, Miles Williams 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Vision-Language Model (VLM)-based GUI agents operate in multi-turn cycles, observing the screen and determining the next action. This process is computationally expensive: accumulating screenshots incurs substantial prefill overhead, while generating reasoning and actions demands extensive decoding. We present SpecGUI, a training-free, plug-and-play framework that co-designs speculative decoding and visual token pruning for efficient GUI agent inference. First, to accelerate decoding, we observe a pronounced asymmetry in the decoding stage. The long, open-ended reasoning phase is hard to predict, whereas the short, structured action phase is easy to draft. To exploit this asymmetry, we propose Phase-Specialised Speculative Decoding, combining Survival-Guided Hybrid Drafting for reasoning with Schema-Constrained Decoding for actions. Second, to reduce the remaining prefill latency, we study the interaction between speculative decoding and visual token pruning. We find that acceptance length is more robust to pruning historical screenshots than the current one, and that drafter attention effectively highlights task-relevant regions. Motivated by this, we propose Drafter-Guided Historical Pruning to guide historical visual token pruning with drafter attention. We implement SpecGUI in SGLang and evaluate it across three GUI agents and two diffusion drafters. Phase-Specialised Speculative Decoding achieves up to $3.35\times$ decoding speedup over autoregressive baselines. Drafter-Guided Historical Pruning prunes 90% of historical visual tokens while retaining 96.8% of baseline accuracy on average. Our work sets a new frontier for full-pipeline GUI agent acceleration.

---


### 175. [Diagnosing and Stabilizing RLVR Training through Entropy Dynamics](https://arxiv.org/abs/2611.36306)

**<font color=#1a73e8>作者：</font>** Prasanth YSS, Zhichen Ren, Guangwei Yu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement Learning with Verifiable Rewards (RLVR) is a central component of modern LLM post-training, yet the training is prone to instability and collapse. Prior work has largely studied this instability through the lens of off-policiness, but the resulting mitigation strategies do not consistently stabilize training across settings. Rather than attributing instability to a particular training-inference mismatch, we take a complementary approach that characterizes and directly controls a common signature of collapse. Across models and datasets, we find that RLVR collapse is consistently associated with a sharp increase in entropy. We use a first-order estimate of entropy change from the policy gradient and show that, it follows the same qualitative trend as the observed entropy prior to collapse. Directly controlling updates according to this quantity produces consistent improvements in training stability across models and datasets. We further find that the effectiveness of existing stabilization strategies is closely associated with their ability to control this entropy-gradient signal, providing a common explanation for when these interventions succeed or fail. Together, these results provide an entropy-based perspective on RLVR instability and suggest that controlling entropy growth is a key ingredient for stable training.

---


### 176. [GenDAG: Rivaling Proprietary Image Generators with Open Models and Agentic Planning](https://arxiv.org/abs/2611.36311)

**<font color=#1a73e8>作者：</font>** Chenxu Bai, Yixin Yang, Beier Xiao 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open text-to-image models struggle with requests that leave key content implicit or impose many explicit constraints. Multimodal agents can infer or retrieve this content and verify generated images, but for each request they must decide which operations to run and what information each one receives. We introduce GenDAG, an agentic framework that makes both decisions jointly by synthesizing a query-adaptive directed acyclic graph (DAG) whose edges carry typed intermediate results between operators. Before execution, a checker type-checks every edge and returns diagnostics for repair. After generation, visual checks against stated and inferred requirements guide regeneration. These mechanisms adapt each workflow reliably before execution and ground generation and verification in the same context to catch omissions and errors that detailed prompts miss. Using Qwen-Image-2.1 without fine-tuning, GenDAG scores 88.70 on WISE and 89.32 on T2I-CoReBench, exceeding direct generation with GPT-Image-2 and Nano Banana Pro, while trailing GPT-Image-2 by 1.51 points on GenEval2. Applied to GPT-Image-2, the same agent further improves the generation quality of this strong commercial model. Our project page is: this https URL

---


### 177. [METC: Multilingual Error Type Classifier for Grammatical Error Correction](https://arxiv.org/abs/2611.36312)

**<font color=#1a73e8>作者：</font>** Gabriele Matiddi, Tetiana Drobot, Kostiantyn Omelianchuk  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Error-type annotation assigns a category to each grammatical error correction edit. Existing ERRANT-style systems rely on language-specific linguistic tools and rules, making extension to new languages difficult. We introduce and release METC, a multilingual error-type annotation system that combines a shared edit extractor, a multilingual token classifier, and a shared 42-label taxonomy without requiring language-specific linguistic pipelines. We introduce two complementary protocols to evaluate METC in six languages: (a) reference matching measures how closely a system reproduces a corpus's chosen taxonomy; and (b) LLM acceptability judging evaluates whether each system's own label describes its edit, enabling direct comparison across incompatible taxonomies. Direct acceptability judging places METC first among the published systems in most evaluated languages and among the best in all of them. System-blind human studies in English and German validate the LLM evaluation, with LLM-human label agreement comparable to inter-annotator agreement. METC therefore provides a strong shared alternative to language-specific error-type annotation pipelines.

---


### 178. [Grammar-Weighted Futures: Modeling Human Expectation with Open Goals](https://arxiv.org/abs/2611.36319)

**<font color=#1a73e8>作者：</font>** Xiaoxuan Wang, Vincent K.M. Cheung  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Behavioral and neural evidence suggests that human expectations in language and music are not driven by surface statistics alone: readers and listeners also anticipate how open goals will be completed, as a subject awaits its verb and a chord progression awaits its return to the home chord. We present Grammar-Weighted Futures, a model in which such anticipation constrains the probability of the next event. A fixed surface sequence model, which predicts events well without exposing open goals, samples continuations; a probabilistic grammar, which represents open goals explicitly but predicts events poorly, scores how well each continuation completes the goals of the observed prefix; and these scores reweight the surface prediction of the next event. Tested against listeners' surprise ratings for chord progressions with Transformer, LSTM and variable-order surface models, our proposed grammar weighting improves the prediction of held-out ratings with all three. In language, an exploratory implementation improves the prediction of word-predictability ratings over GPT-2 alone. These results indicate that expectations about how open goals will be completed shape human expectation in abstract cognitive domains such as language and music beyond surface statistics.

---


### 179. [Compiling Agent Traces into Typed Workflows for Cheaper and Faster Execution of Recurring Tasks](https://arxiv.org/abs/2611.36322)

**<font color=#1a73e8>作者：</font>** Jorge Garcia-Carrasco, Javier Sanchis, Sandra Garcia-Ponsoda 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents solve a wide range of digital tasks, and benchmarks now report high success on requests that span several applications and many steps. However, much of that work is repetitive: a user asks for the same kind of change again and again, such as moving an alarm or rescheduling a meeting, with different data but a familiar procedure. Running the full agent for every instance is therefore expensive. To this aim, we propose an intermediate representation for such workflows: a directed graph whose nodes fall into three categories by output space, EXECUTE for computation and tool calls, DECIDE for one bounded choice over candidates the graph declares, and GENERATE for the open-ended rest. The idea is that a compiler agent takes the successful traces and compiles them into such a representation. An engine then runs the graph, calling a model only where a node declares one, so a deployment keeps neither the agent loop nor its context. We evaluate on AppWorld, compiling from one agent's traces and running the result on held-out instances. We show that the compiled workflows solved all instances at 98 times lower cost and 76 times faster per run. Compiling a workflow took three to five minutes and paid for itself after 31 to 50 executions.

---


### 180. [Unilateral Adoption of LLM-Written Policy Weights in a Multi-UAV Aerial Base Station Game](https://arxiv.org/abs/2611.36330)

**<font color=#1a73e8>作者：</font>** Yu-Chen Hsu, Li-Hsing Yen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Unmanned aerial vehicles (UAVs) serving as aerial base stations share users, channels and charging stations, so one UAV's gain can be another's loss. We study a noncooperative game in which UAVs of different operators change policies only for their own benefit. Each UAV earns a per-step reward that mainly counts the signal-to-interference-plus-noise ratio of its users. A crash incurs a penalty and ends future rewards. A UAV's score is the episode mean. In each attempt, a large language model (LLM) that can read but not run the simulator writes a program setting every weight of one UAV's policy network. This UAV adopts the LLM-written policy weights only if its own score rises by at least 1% while the others keep theirs, a rule we call unilateral adoption. An attempt costs one LLM answer and 10 simulated episodes, and adopted weights run without LLM calls. In a 5-UAV run with static users, unilateral adoption stopped after 70 attempts and raised the fleet-mean score by 25%, from 84.7 to 105.9, although one UAV ended below its starting score. A 30-UAV run imposing each adopted weight set on all UAVs cycled below its starting fleet mean. Both runs started from one shared LLM-written weight set. Without an energy guard that forces low-battery UAVs to charge, these weights kept all 30 UAVs alive on two training maps and a held-out map. Five multi-agent reinforcement learning baselines lost 22.6 to 30 of 30 UAVs per episode on the training maps. We ran each configuration once.

---


### 181. [How Good Are Coding Agents at Automatic Algorithm Design?](https://arxiv.org/abs/2611.36339)

**<font color=#1a73e8>作者：</font>** Haoze Lv, Shaofeng Zhang, Shengcai Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> High-performance solvers for combinatorial optimization problems typically rely on human expert design. Most existing approaches to automatic heuristic design with large language models (LLMs) use predefined evolutionary or tree-search workflows to guide heuristic generation and improvement. General-purpose coding agents can choose which parts of a solver to modify and adapt their development process based on execution feedback. We evaluate their performance in automatic algorithm design across five problem domains, from permutation flow-shop scheduling and the traveling salesman problem to the 2018, 2020, and 2022 ROADEF/EURO industrial challenges. We study both the improvement of existing solvers and the development of solvers from scratch. The four agent-model pairs are Codex (GPT-6-Astra), Kimi-code (KIMI-K3), Zcode (GLM-5.3), and DeepSeek Harness (DeepSeek-V4-Flash). Within a unified evaluation framework, we compare them with fixed-workflow baselines (ReEvo and OpenEvolve) and strong human references, evaluating solution quality, solving success rates, held-out generalization, and code modifications. Coding agents can match or outperform the evaluated fixed-workflow methods and further improve existing high-performance solvers, with gains transferring to unseen instances across multiple domains. Their performance depends on problem complexity and the development starting point. From scratch, coding agents can outperform human references on relatively simple problems but still fall far behind mature expert solvers on complex ones. On highly complex solvers, their improvements do not necessarily surpass simple parameter adjustments.

---


### 182. [KVFocus: A Perturbation-Theoretic Token-Risk Score for Selective KV Cache Reuse in RAG](https://arxiv.org/abs/2611.36349)

**<font color=#1a73e8>作者：</font>** Shizhuo Zhang, Nuowen Kan, Chenglin Li 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> In retrieval-augmented generation (RAG) scenarios, the prefill delay of long inputs to large language models (LLMs) is the dominant component of the time-to-first-token (TTFT). Reusing KV caches across different LLM inputs reduces this cost, but the resulting cross-context mismatch on reused chunks significantly degrades answer quality as it propagates through prefill attention into decode-time logits. Existing selective-recomputation methods mitigate this issue by recomputing tokens chosen by empirical importance heuristics, which overlook the propagation of cache mismatches into answer-side errors, thereby failing to effectively strike the quality-TTFT trade-off. We propose a perturbation-theoretic KV cache reuse framework, KVFocus, which selects the reused tokens to recompute through a token-risk score during the prefill process. We develop a first-order perturbation analysis that traces reuse error in three stages: source mismatch on the reused region, suffix drift during prefill, and decode-time logit stability. This analysis reveals that the contribution of each reused token to the suffix-side drift is the product of its source-side cache deviation and the attention mass it receives from the suffix. Guided by this multiplicative structure, we define a token-risk score that can be computed at a single check layer. A plug-and-play selector is designed for existing RAG-based LLM serving systems to select the top-r% tokens ranked by this score for recomputation in subsequent layers of the same prefill pass. Empirical results across three 7B or 8B instruction-tuned LLMs (Mistral, Qwen2.5, Qwen3) and seven datasets demonstrate that KVFocus achieves a favorable trade-off between answer quality and TTFT compared with state-of-the-art baselines. Compared to full recomputation, KVFocus achieves an average $2.22\times$ TTFT speedup at the cost of an 18% quality degradation.

---


### 183. [GameAtlas: Bringing LLM Agents Back to Basics in Visual Coding and Spatial Reasoning for Game Development](https://arxiv.org/abs/2611.36351)

**<font color=#1a73e8>作者：</font>** Yusong Sun, Jingtan Chen, Zixuan Zhang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Games are a compelling showcase for frontier coding agents. The result is immediately visible and playable, while building a complete game demands long-horizon visual coding and spatial reasoning. Existing game-generation benchmarks often focus on end-to-end performance. In a finished game, the effects of many interdependent decisions are difficult to disentangle, making it hard to measure individual capabilities consistently and objectively or pinpoint where an agent falls short. One-shot generation is also a poor proxy for professional production, where the value of a deliverable depends on whether it can be refined and used in the next stage. The distinct stages of professional game development offer a natural framework for assessing these capabilities individually. We introduce GameAtlas, a benchmark that breaks down eight stages of professional game development into 91 independently verifiable tasks. Each task requires an agent to satisfy specific visual or spatial constraints through code. Game development experts translate these constraints into executable criteria that score the submitted artifacts directly, without an LLM judge. Agents can inspect their artifacts, revise their code, and resubmit to hidden tests within each task's submission budget. This design lets us measure both the accuracy of an agent's initial implementation and its ability to correct errors using feedback. We evaluate 17 models on GameAtlas. GPT-6-Astra achieves the highest final score, improving from 55.95 on its first submission to 69.10 out of 100 on its last. Even with repeated opportunities to test and refine their work, frontier coding agents still struggle to satisfy the precise visual and spatial constraints of professional tasks.

---


### 184. [BlenderFaceBench: Evaluating Multimodal Coding Agents on Interactive Fine-Grained 3D Head Reconstruction](https://arxiv.org/abs/2611.36353)

**<font color=#1a73e8>作者：</font>** Haochen Zhao, Yuanmeng Zhang, Dawei Zhu 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We introduce BlenderFaceBench, an interactive benchmark for evaluating the fine-grained 3D geometry reconstruction capabilities of multimodal coding agents. The benchmark contains 130 canonicalized heads across four data domains: ICT, FaceScape public, FLAME, and MPFB. Given a single frontal orthographic clay render, each task requires an agent to reconstruct a specific target head by writing Blender python code and inspecting multiview previews of its own output. This task requires agents to distinguish subtle craniofacial and facial-feature differences and translate visual judgments into continuous, executable geometric modifications. We provide mean-face and empty-scene initializations and evaluate improvements in target matching through offline replay of self-contained scripts. Across more than 2,100 containerized trials, we compare 10 configurations of 8 models and 4 harnesses. The strongest configuration, GPT-6 Astra (high), improves the strict F-score from the mean-face initialization of 0.229 to 0.321, leaving a substantial gap to a perfect score. On the same 20 ICT samples, only 3 of the 200 empty-scene runs across the 10 model configurations, each limited to 60 minutes, outperform the in-domain random-individual reference, revealing a capability gap in current models. Further analysis reveals distinct effects of initialization priors, reasoning effort, and local structural quality. Using face reconstruction as a testbed, BlenderFaceBench provides a reproducible platform for studying and improving target-driven, fine-grained 3D reconstruction by multimodal coding agents, laying a foundation for the next generation of multimodal coding agents with stronger geometric perception and coding capabilities.

---


### 185. [Why Policy Prompts Are Not Enough: Learning Decision Playbooks for Fair and Auditable LLM Governance](https://arxiv.org/abs/2611.36355)

**<font color=#1a73e8>作者：</font>** Sanket Badhe, Priyanka Tiwari  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are widely used to enforce written policies in content moderation, legal compliance, and safety governance. In practice, practitioners place the official policy document directly into the model's Policy Prompt and run a frozen Evaluation Model as a zero-shot classifier. However, high-level policy text leaves real-world edge cases, dialect nuances, and statutory exceptions underspecified, leading to low accuracy and high false-positive rates on protected subgroups and compliant edge cases. We introduce LEDGER, an automated framework that keeps the official Policy Prompt frozen while learning a compact, auditable Decision Playbook from training errors. Within each policy section, LEDGER organizes rules into a two-tier decision list that checks safe-harbor exceptions before violation criteria, iteratively refining rules so they fix boundary errors without overturning predictions the base policy already got right. Across HateXplain, Social Bias Frames (SBIC.v2), and LexGLUE Unfair-ToS, learned Decision Playbooks improve single-pass Macro-F1 by $4.2$ to $11.1$ points over the base Policy Prompt while reducing subgroup false-positive rates by up to $24.1$ percentage points, and transfer zero-shot across unseen Evaluation Models.

---


### 186. [ProvenanceTrace: Atomic Claim Verification Across Financial and Open-Domain AI Systems](https://arxiv.org/abs/2611.36371)

**<font color=#1a73e8>作者：</font>** Krati Saxena, Bhaskarjit Sarmah, Stefano Pasquali  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Enterprise use of Large Language Models (LLMs) is expanding rapidly, but high-stakes deployment in enterprise information systems (EIS), especially in domains like finance, remains constrained by auditability and accountability requirements. Existing provenance systems are mostly document-level, leaving claim-level evidence gaps that increase review effort and governance risk. In this vision paper, we present \textbf{ProvenanceTrace} as an enterprise integration framework that decomposes outputs into atomic claims and links each claim to evidence (or flags it unsupported) through retrieval and verification. We present preliminary proof-of-concept (PoC) evidence intended to validate architectural feasibility and integration viability in both a financial agentic system and open-domain question answering. These early results suggest that claim-level provenance can operate across heterogeneous workflows, improve audit readiness through evidence links per claim, and support architectures integrated with governance, risk, and compliance processes.

---


### 187. [PlayCompass: Recursive Self-Improvement for Game Generation with Visually Grounded Evolving Rubrics](https://arxiv.org/abs/2611.36378)

**<font color=#1a73e8>作者：</font>** Fuxiang Zhai, Sixiang Chen, Tengjun Huang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Coding agents can turn text briefs into playable games whose initial builds often lack content depth and visual polish. A fixed rubric can miss opportunities for improvement that emerge as a game changes, and short gameplay recordings can omit the states needed to verify an improvement. We present PlayCompass, a training-free framework for recursive game development that pairs a fixed anchor rubric for core requirements with an evolving rubric for improvement targets. Each round, PlayCompass uses gameplay frames from the current build to propose new targets and check which targets have been met. It ranks open targets using a theme library distilled from scored tasks outside the evaluation set and frozen before evaluation. After each accepted revision, showcase demos capture the core loop and changes to inform the next rubric update. On 55 GameCraft-Bench tasks with one model in every role, PlayCompass improves the native coding agent on every task, by 14.0 points on average, and outperforms a fixed-rubric loop by 5.4 points with 32% fewer tokens; human raters prefer its games on 25 of 30 tasks.

---


### 188. [Representational Inertia: Activation Stitching Reverses Fine-Tuned Behavior in Large Language Models](https://arxiv.org/abs/2611.36390)

**<font color=#1a73e8>作者：</font>** Kartik Sharma, Rakshit S. Trivedi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Fine-tuning enables general-purpose language models to adapt to specific tasks and align with human preferences such as safety and truthfulness. Existing work has examined the representational changes induced by this process, yet it remains unclear how earlier representations remain functionally usable after training. We find that fine-tuned models retain backward compatibility with their precursor checkpoints, a property we call representational inertia. We investigate this property using cross-checkpoint activation stitching (CAST), a probe that supplies precursor activations at a selected layer while retaining the fine-tuned computation downstream. Across six pairs of base and aligned models, a single stitch at intermediate depth returns the model to precursor behavior, at depths that vary across models and behaviors. The fine-tuned blocks that still run downstream cannot restore what training installed. The reverted text remains fluent, indicating that those blocks process the precursor's representation rather than being disrupted by it. This exposes a novel vulnerability in aligned models by extracting undesired behavior such as harmful compliance and unlearned knowledge, using a single stitch with bad precursor representations at an intermediate layer. But it also enables possibilities to repair the models, as clean precursor activations suppress emergent misalignment and trained backdoors. Finally, the same intervention can be trained against to enhance robustness of models against unseen jailbreaks, complementing the benefits of existing adversarial training methods. Our findings show that fine-tuned models revert to base behavior when provided with base activations, with consequences for both the robustness of desired behavior and the correction of harmful changes.

---


### 189. [Which population does a benchmark ranking describe?](https://arxiv.org/abs/2611.36400)

**<font color=#1a73e8>作者：</font>** Justin Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Benchmark rankings describe the populations their construction retains. A label-free audit of ten benchmarks found that seven excluded 20-99.97% of their evaluated units and five had restrictions their documentation did not fully describe. On WN18RR, expanding the candidate set reversed the AUC ordering of ConvE and DistMult trained on the WordNet target graph. This was the only reversal among 15 comparisons under unadjusted per-pair intervals. DistMult retained its lead in MRR, and the AUC reversal did not persist under degree reweighting. When a benchmark keeps questions that few panel members solve, a member scores no higher on the questions kept with its vote than on those kept with an outside model in its seat, provided the answers that voted are the answers scored. On BigCodeBench, the penalty extended to another prompt format. Concentrating half the panel in one model line also modestly disadvantaged that line's non-voting models relative to a more dispersed panel. On MMLU questions retained by MMLU-Pro, sign changes beyond matched references clustered near chance performance and among Llama-2 descendants. ScopeCard implements the fixed-rule audit, and the panel analyses come with reproducible scripts.

---


### 190. [Ask, Forget, Repair: What Provenance-Gated Agent Memory Costs Across Six Language Models](https://arxiv.org/abs/2611.36401)

**<font color=#1a73e8>作者：</font>** Radhika Motwani  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> An agent with long-term memory can be poisoned in one session and exploited in a later one. A common defense is to record where each memory came from and to stop untrusted memories from driving consequential actions. Prior work shows that such defenses block attacks; much less is known about what they cost, or how much of the protection comes from the model and how much from the runtime. We run six current language models from four vendors as the agent in one 60-session synthetic back-office workload with 150 planted memory items per model, under three conditions: no defense, provenance labels that are shown to the model but not enforced, and the same labels enforced by the runtime. With no defense, planted items later caused a wrong action in 2% to 93% of cases depending on the model. Showing labels alone reduced this to 0-1% for four models but left 15% and 67% for the other two. With enforcement no planted item succeeded on any model unless a simulated user approved a bad confirmation. The defense is not free. With no attacker present, the share of requests completed correctly without involving the user fell to 86% for every model, a drop of 3 to 14 points: each legitimate fact that arrived from outside cost one exchange with the user, after which it was remembered as the user's own. The form of that exchange depends on the model. Models that respect labels ask the user; a model that ignores labels triggers runtime confirmation prompts. Labels without enforcement cost the label-respecting models more, up to 30 points, because merging let the user's answers inherit the untrusted label and expire. The planted texts are simple and do not adapt to the defense, the tasks are synthetic, and the user is simulated, so these results are a lower bound on attacks and a first measurement of cost, not a ranking of models. Code, workload and every model reply are released.

---


### 191. [G3PO: Leveraging a Hybrid Use of Verifiability and Preference in Reinforcement Learning](https://arxiv.org/abs/2611.36404)

**<font color=#1a73e8>作者：</font>** Massimiliano Pronesti, Angelo Miculescu, Mohsin Kapdi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reinforcement Learning with Verifiable Rewards (RLVR) has shown strong performance in eliciting reasoning in LLMs on tasks with deterministic outcomes, while Reinforcement Learning from Human Feedback (RLHF) has remained a viable option for more subjective, reasoning-based tasks. This is especially true when paired with Process Reward Models (PRMs), which are generally trained on human preference data and are increasingly used to shape policy optimisation. However, the two signals are rarely combined beyond a weighted sum, and little work has investigated whether doing so would lead to more stable training signals. To address this gap, we introduce Group verifiability-Prioritised Preference Policy Optimisation (G3PO), a lexicographic policy optimisation strategy that ranks completions first by verifiable correctness and then by PRM preference. We evaluate G3PO on three tasks: Medical Risk of Bias Assessment, Medical Reasoning, and Mathematics. Across these domains, our hybrid strategy is shown to consistently improve on standard baselines as well as domain-specific alternatives, demonstrating that prioritising correctness while preserving preference order yields stronger and more effective training signals.

---


### 192. [Task-Aware Reasoning for Unified Multi-Task Visual Grounding](https://arxiv.org/abs/2611.36409)

**<font color=#1a73e8>作者：</font>** Sheng Cheng, Wenhao Wu, Bolin Lai 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual grounding spans a family of tasks, including spatial grounding, temporal grounding, spatio-temporal grounding, tracking, and segmentation. Recent work has shown that reinforcement learning can train these grounding tasks jointly within a single multimodal large language model. However, existing approaches normalize each task separately, placing related grounding tasks on different advantage scales. We propose Task-Aware Reasoning (TAR), which combines unified advantage normalization with a generated task declaration. We use a shared normalization denominator for all visual grounding tasks, placing their advantage magnitudes on a common reference scale. Since each grounding task requires its own reasoning process and output schema, the model first generates a task declaration that conditions all subsequent reasoning and output. Extensive experiments show that TAR achieves state-of-the-art performance among generalist models on most grounding benchmarks. Across representative benchmarks, TAR delivers gains of +4.4 AO on GOT-10k, +5.2 R@0.5 on ActivityNet, +3.3 cIoU on RefCOCOg, and +4.8 J&F on ReasonVOS over prior generalist models, while remaining competitive on general image and video QA.

---


### 193. [cuDNN Linear Attention: Optimized Mamba-2, GDN, GDP, KDA, and GDN-2 Kernels for NVIDIA GPUs](https://arxiv.org/abs/2611.36424)

**<font color=#1a73e8>作者：</font>** Joshua Park, Jingze Cui, Sherry Jiang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Linear attention replaces the softmax attention of Transformers with a fixed-size recurrent state, so that the runtime of prefill grows linearly rather than quadratically with the sequence length and the runtime of every decode step is constant in it. Many recent models have adopted a hybrid architecture where some layers swap dense attention for linear attention variants. cuDNN now ships optimized fused kernels for five linear attention variants, Mamba-2, Gated DeltaNet (GDN), Gated DeltaProduct (GDP), Kimi Delta Attention (KDA), and Gated DeltaNet-2 (GDN-2), on Blackwell (SM100, SM103), covering the training forward and backward passes. All of the kernels are open source and ship in cuDNN at this https URL. In this paper, we walk through the optimizations that produce speedups over the state-of-the-art baselines. We start the kernel design from a single persistent kernel per pass. Then, in low $B \cdot H$ settings, where a grid of one CTA per (batch, head) pair does not cover the SMs, we use intra-card context parallelism (intra-card CP) or a split of the value dimension (split-$d_v$), both introduced by prior work in FlashQLA. We also fuse the other components that surround the linear attention operation in the block, the L2 normalization of the queries and keys and the gate and write-strength transforms, in both the forward and the backward pass. On GB200, the fused kernels for the four delta-rule variants run up to $7.1\times$ faster than the reference Triton implementations in the forward pass and up to $8.1\times$ in the backward pass, up to $3.2\times$ faster than FlashQLA, and up to $6.1\times$ faster than FlashKDA. The Mamba-2 kernels run up to $15.9\times$ faster than FLA and up to $4.2\times$ faster than mamba_ssm in the forward pass, and up to $6.9\times$ and $5.5\times$ in the backward pass.

---


### 194. [Learning to Persist in Visual Search](https://arxiv.org/abs/2611.36436)

**<font color=#1a73e8>作者：</font>** Gabriel Sarch, Haoyang Wu, Yipeng Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When learning to search for target objects in cluttered environments, vision-language models trained with standard reinforcement learning often make progress on easy problems but plateau on harder ones. We find that this plateau is due to models giving up or stopping prematurely after failed exploration, resulting in rollouts with no learning signal. We propose Persistent Exploration, a reinforcement learning method which guides models to continue exploring after unsuccessful attempts, using prior context to inform subsequent exploration. We update the policy to learn from the failed and recovered attempts, and to evaluate when further exploration is needed at test time. On a suite of challenging visual search tasks, encouraging persistent exploration leads to significant gains over standard reinforcement learning and methods that allocate additional independent rollouts to hard tasks. Persistent exploration training improves accuracy on hard VisualProbe problems from 50.0% to 66.0% over standard RL, and outperforms open general reasoners and specialized visual search models of similar size. Our trained models recover more often from failure and are less likely to give confident but incorrect answers prematurely. Our results demonstrate that persistence after failure is itself a powerful learning signal.

---


### 195. [Mind the Domain Gap: Post-Training Robustness Is Geometrically Selective](https://arxiv.org/abs/2611.36453)

**<font color=#1a73e8>作者：</font>** Yifan Jiang, Jian Wu, Dongyuan Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Continually adapting Large Language Models (LLMs) requires acquiring new capabilities without erasing old ones. Recent studies suggest that reinforcement learning (RL) can preserve learned capabilities better than supervised fine-tuning (SFT). However, these comparisons usually evaluate catastrophic forgetting under a fixed downstream training distribution, leaving unclear whether the apparent advantage of RL is intrinsic to the training method or depends on what the model learns next. We introduce RETENTION PROBE, a controlled framework for studying this interaction. We train SFT and GRPO models on the same mathematical reasoning data from the same base model, and then continue training them on data from three domains: mathematics, code, and summarization. We find that the retention difference between GRPO and SFT depends strongly on the domain of subsequent training. When the subsequent data are mathematical, the two methods retain similar fractions of their learned ability (49.68% vs. 49.98%). With code data, the retention is 84.29% for GRPO vs. 78.03% for SFT, while with summarization data it is 95.02% vs. 72.58%, respectively. The difference between GRPO and SFT retention is 22.73 percentage points larger for summarization than for mathematical interference. We further analyze the parameter changes caused by the two training methods. Although the SFT and GRPO updates point in nearly orthogonal directions, the GRPO update is much more concentrated in a small number of directions. These leading directions contain most of the capability gain, but the learned ability also depends strongly on them. This compressible-yet-fragile structure provides a geometric perspective on our main finding: the robustness of a post-trained capability depends not only on how it was learned, but also on the relationship between that capability and the data used for subsequent training.

---


### 196. [CREST: Exemplar-Free Continual Adaptation of Vision-Language Models via Shared Subspace Flow Routing](https://arxiv.org/abs/2611.36454)

**<font color=#1a73e8>作者：</font>** Sriram Mandalika, Alexandra Schild, Antonio Rueda-Toicen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large vision-language models such as CLIP achieve strong zero-shot transfer across diverse visual domains, yet adapting them sequentially to new tasks risks overwriting prior knowledge and degrading generalization. This challenge intensifies under class-incremental protocols, where absent task identity causes routing failures to cascade into systematic misclassification, producing a persistent performance gap between task-incremental and class-incremental continual learning. We present CREST (Continual REctifiedflow with Shared Transport), a unified framework addressing parameter efficiency, routing fidelity, and zero-shot preservation within a single cohesive design. CREST introduces a shared adapter that keeps dominant parameter count fixed across the task sequence, a flow-matchingbased router operating in the full frozen feature space to maintain discriminative routing as tasks accumulate, and a confidence-driven bypass gate that reverts the visual encoder toward the frozen backbone on out-of-distribution inputs without exemplar storage. On the MTIL benchmark spanning eleven diverse visual domains, CREST achieves 90.1% Last accuracy under the task-incremental protocol and 89.5% under class-incremental evaluation, outperforming the prior state of the art by up to 2.9 points and demonstrating that routing quality rather than adapter capacity is the binding constraint in continual vision language learning.

---


### 197. [Search-Tree-Grounded Explanations for Chess](https://arxiv.org/abs/2611.36459)

**<font color=#1a73e8>作者：</font>** Ahmed Nesar Tahsin Choudhury, Abdul Mohaimen Al Radi, Yu Tian 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Chess engines reliably identify strong moves but provide limited natural-language justification, whereas large language models (LLMs) communicate fluently but remain unreliable at chess search. We present TRACE-Chess, a training-free framework that separates search-based evidence discovery from explanation generation. Given a chess position, a chess engine constructs a search tree, which is augmented with human-plausible alternatives and reduced to a compact subgraph containing supporting and contrastive evidence. An LLM then transforms this evidence into an explanation through either recursive bottom-up aggregation or a lower-cost single-call approximation. We evaluate TRACE-Chess on a stratified benchmark of 100 Lichess puzzles using human assessment and LLM-as-a-judge evaluation. Relative to a position-only baseline, recursive generation improves aggregate human and LLM-as-a-judge scores by 6.6% and 12%, respectively. The single-call strategy achieves smaller gains but reduces token consumption by approximately 85%. These results show that structured engine search evidence can improve the accuracy and overall quality of LLM-generated chess explanations without additional training.

---


### 198. [Beyond the Vocabulary: Interpreting Visual Tokens in Large-Scale Vision-Language Models](https://arxiv.org/abs/2611.36461)

**<font color=#1a73e8>作者：</font>** Yuji Kitano, Yuto Nishida, Haruki Sakajo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large-scale vision-language models (LVLMs) process visual and textual tokens through the shared Transformer layers that generate language, yet it remains unclear what visual information is represented inside the language model (LM) component and how these representations interact across layers. Prior work often interprets visual tokens through language-centric tools such as the logit lens, which decode visual representations as text tokens, whereas non-linguistic structure, such as token position, can be difficult to characterize in vocabulary space. We introduce an Independent Component Analysis (ICA)-based framework for analyzing visual token representations across LM layers without projecting them into vocabulary space. Our analyses across different LVLM architectures reveal ICA axes associated with object categories, token positions, and, qualitatively, color, with systematic, model-dependent layerwise variation in the prevalence of object- and position-selective axes. These results show that the organization of visual-token representations along interpretable semantic and spatial axes changes across LM layers, highlighting ICA as a complementary lens for analyzing visual tokens beyond vocabulary-space projections.

---


### 199. [EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory](https://arxiv.org/abs/2611.36464)

**<font color=#1a73e8>作者：</font>** Yiyan Ji, Ziteng Feng, Jiayi Tian 等 19 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) increasingly serve as embodied brains that plan tasks and invoke tools over extended interactions. Evaluating this role calls for diverse tasks that connect exploration, information acquisition, and subsequent decisions through a common execution interface. We introduce EmbodiedExploreGym, a configurable 3D interactive environment built on UnrealZoo for constructing and evaluating embodied tasks. The Gym provides first-person observations and a unified tool interface that handles spatial computation and path execution, so evaluation can focus on task planning. Within this environment, we construct EmbodiedExploreBench, comprising 307 validated tasks covering 12 task types in 11 indoor and outdoor scenes. Evaluation of 12 MLLMs on this benchmark measures sustained task execution, with the strongest model, Gemini-4-Argon, completing 67.43% of tasks. Long-term memory distinguishes model performance, and the rankings by subtask completion and overall task success reveal the importance of coordinating execution across task stages. These findings identify priorities for developing embodied agents powered by MLLMs that can reliably plan and complete these tasks.

---


### 200. [The Cost of Conversation: How Self-Generated History Impairs Video Understanding](https://arxiv.org/abs/2611.36473)

**<font color=#1a73e8>作者：</font>** Ananth K Suresh, Yadynesh D Sonale, Anuj Lalla 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video-language models often answer a question accurately when all clues arrive at once, yet fail when those same clues arrive across dialogue turns even though the video frames remain visible throughout the conversation. Across 10,023 annotation-verified queries over 6,822 videos, five synthetic and real-world tasks, and 18 open-weight and proprietary models, single-turn clue lists (CONCAT) retain 97.0% of single-turn prose (FULL) accuracy, whereas multi-turn delivery (SHARDED) retains 75.2%, a 21.8-percentage-point conversational drop beyond list formatting. Controlled history interventions show that retaining the model's own earlier replies accounts for a substantial share of this loss, alongside turn-level factors such as user-turn fragmentation, while wrong early commitments actively bias subsequent answers. Moreover, under equal-budget greying of annotated supporting versus non-evidence frames, retained replies dampen behavioural sensitivity to supporting visual evidence, whereas removing those replies restores visual sensitivity across all seven tested models. Motivated by this diagnosis, omitting or position-masking prior assistant replies (Reply Masking) provides a simple, zero-extra-pass primary intervention at inference time, while instance-specific Clean-State Steering (CleanTurn) serves as a model-dependent extension when residual turn-fragmentation loss remains.

---


> [!TIP]
> 当前位于：**151-200**（第 4/9 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-436](./part-09.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
