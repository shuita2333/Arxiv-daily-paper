# 🧠 大模型相关研究 | 2026年12月23日

> 本类共 **578** 篇论文：已确认 **530** 篇，待复核 **48** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**1-50**（第 1/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-578](./part-12.md)

---

### 1. [Rethinking Multimodal (Mis)Alignment for Vision-Language Representation Learning](https://arxiv.org/abs/2612.31376)

**<font color=#1a73e8>作者：</font>** Marc Lafon, Suhail Bashir, Jean-Philippe Thiran 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) commonly learn by aligning image and text representations, achieving strong performance on zero-shot classification and image-text retrieval. However, this paradigm is sensitive to imperfect image-text correspondence and can overlook information that is complementary rather than shared across modalities. We investigate whether multimodal representation learning can provide a more robust alternative, while retaining strong cross-modal representations. Recently, CoMM was proposed as a general multimodal framework that explicitly models different types of interactions across modalities: unique, redundant, and synergistic. For the first time, we systematically assess CoMM as a vision-language representation learner, studying its behavior across image-text alignment quality and pretraining scale. We find that CoMM is substantially more robust to misaligned pretraining pairs than alignment-based objectives such as CLIP, while learning strong visual and multimodal representations. At larger scale, however, CoMM lags behind CLIP on standard cross-modal tasks, revealing a trade-off between robustness to misalignment and efficient learning of explicit image-text alignment. To bridge this gap, we introduce CoMM-VL, which augments CoMM's multimodal objective with an explicit image-text alignment loss within the same fused representation space. CoMM-VL substantially improves zero-shot classification and image-text retrieval over CoMM and outperforms established alignment-based VLMs, including CLIP and SigLIP, while largely preserving CoMM's robustness to misaligned data and strong multimodal representations. Across small- and large-scale vision-language datasets, these results show that explicit cross-modal alignment and multimodal interaction can be complementary rather than competing objectives. Code and pretrained weights will be open-sourced.

---


### 2. [looktap: A Compact Text Interface for LLM Agents to See and Operate Mobile Apps](https://arxiv.org/abs/2612.31436)

**<font color=#1a73e8>作者：</font>** Lakpriya Senevirathna  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> AI coding agents now write much of the code for mobile apps, but they rarely see the app they are building. Existing mobile automation tools were built for test scripts and human testers. When an agent drives them, they return large XML trees or full-size screenshots, need several calls per step, and take tens of seconds to start. Every call is another model round trip, and every kilobyte returned stays in the agent's context. We present looktap, an open-source command-line tool that lets an agent read an iOS or Android screen as about one kilobyte of text, act on elements by their visible label, and get the resulting screen back in the same call. It runs on iOS simulators, Android emulators and real phones, needs no server and has no package dependencies. We compare looktap with eight other tools (Appium, Appium MCP, Maestro MCP, mobile-mcp, ios-simulator-mcp, MobileBuildMCP, idb and adb) on the same 12-step scenario, 10 runs each, on an iPhone simulator, an Android emulator, a real iPhone and a real Android phone, with a neutral oracle deciding whether each step worked. looktap returned 747 B of text for the whole iOS scenario, against 14-154 KB for the other tools across both platforms, and needed the fewest or close to the fewest calls. Under a model that charges each call one model round trip, it had the lowest agent time on all four devices. It was not the fastest in raw device time everywhere, and we report where it lost. The benchmark also found that some tools reported success for actions that never happened. The tool, the benchmark harness and the raw data are public.

---


### 3. [Visual Dependence and Answer-Order Bias in Vision-Language Models for Echocardiographic Question Answering](https://arxiv.org/abs/2612.31439)

**<font color=#1a73e8>作者：</font>** Zahra Khaliq, Jiancheng Ye  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models are evaluated on echocardiogram question-answering benchmarks, but accuracy alone does not show whether the images are used. We tested whether echocardiogram frames improve accuracy over question text alone on MIMICEchoQA, and how answer-option order affects results. We evaluated Qwen2.5-VL-7B (Qwen) and LLaVA-OneVision-7B (LLaVA) on 622 question-video pairs from 582 patients under four conditions: text only, one frame, eight frames, and eight frames from a different patient (Qwen only). Each question was run in all answer-option orders (up to 24; 58,016 outputs), and accuracy was averaged across orders with patient-clustered 95% CIs. We added a color Doppler positive control and a blank-frame control (eight gray frames), scored by log-probability in these and two additional models. Eight frames were less accurate than text only: -8.1 percentage points for Qwen (95% CI -11.1 to -5.2) and -9.1 for LLaVA (-11.4 to -6.8). One shared answer-option order could reverse the apparent image effect: for LLaVA on four-option questions, the difference was -11.3 points in the original order and +5.9 in the reversed order, whereas independent per-question random orders gave -3.6 (central 95% range -7.5 to 0.0). The color Doppler control reached 98.0% to 99.5% accuracy with eight frames. Another patient's frames changed Qwen accuracy by +1.0 point (-0.6 to +2.6). Eight gray frames changed accuracy by +0.9 points for Qwen (-0.7 to +2.4) and +4.8 for LLaVA (+2.9 to +6.7), while echocardiogram frames were less accurate than gray frames (-9.0 and -14.4 points); results were mixed in the two additional models. In the two main models, echocardiogram frames gave no accuracy benefit over text alone. Such benchmarks should report a text-only baseline, average over answer-option orders, and include different-patient, blank-frame and positive controls.

---


### 4. [Large Language Model Companion for Real-Time Transmission System Security Management](https://arxiv.org/abs/2612.31447)

**<font color=#1a73e8>作者：</font>** Adrien Bolland, Louis Wehenkel, Paul Mangold  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Transmission system operators receive a continuous flow of information about the system and must ensure its secure operation. In practice, they have access to many computational tools to address security questions. They must decide what possible issue to investigate and with which tools, early enough to act. We propose a generic architecture for an AI companion that proactively raises security alerts and recommends preventive or corrective actions to the human operator in real time. It is composed of several interacting language-model agents: some follow the incoming information, an orchestrator agent processes it and decides autonomously when an investigation is needed, and specialist agents are each dedicated to one type of analysis. The specialists run computational tools as needed and send their findings to the orchestrator, which decides what alerts and action recommendations to give to the human operator. We build a prototype implementing this architecture and test it on seven scenarios in the Nordic test system, observed through a simulated SCADA stream. These scenarios cover a variety of situations an operator may face. When a security issue arises, the companion recommends actions that would have improved security if they had been applied by the operator.

---


### 5. [When Secrets Reveal Themselves: Vulnerabilities of Covariant Transformations in Private LLM Inference and a Low-rank Remedy](https://arxiv.org/abs/2612.31451)

**<font color=#1a73e8>作者：</font>** Yujie Gu, Guang Li, Zehan Zhao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Covariant transformations provide an efficient approach to privacy-preserving large language model (LLM) inference by applying secret transformations to private inputs and intermediate representations for privacy protection, while correspondingly transforming the model weights to preserve the original plaintext computation. However, preserving the plaintext computation through gated feed-forward networks (FFNs) and residual connections imposes common structural constraints on existing covariant transformation schemes. With the proposed \textsc{CrossWeight}, we show that these constraints make it possible to derive an invariant by composing transformed FFN weights, enabling recovery of the secret transformations and then the reconstruction of the private inputs. Across multiple covariant transformation schemes and model architectures, \textsc{CrossWeight} achieves text-token recovery rates approaching $100\%$, revealing a critical privacy vulnerability. To mitigate this, we further explore an \emph{irreversible transformation} mechanism based on trainable low-rank transformations, together with an attack-aware objective to improve empirical privacy and teacher--student distillation to preserve model utility. Extensive experiments demonstrate that the proposed method substantially reduces the effectiveness of \textsc{CrossWeight} and existing attacks while achieving a favorable empirical privacy--utility trade-off.

---


### 6. [DeskEval-Slides: A Production-Aligned, Fine-Grained Benchmark for AI Presentation Generation](https://arxiv.org/abs/2612.31455)

**<font color=#1a73e8>作者：</font>** Jiaxin Hong, Jian Hu, Kehan Wang 等 39 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents are increasingly used in office workflows, where generating reliable and usable artifacts is essential. Presentation generation exemplifies this challenge, yet its evaluation remains difficult. Existing benchmarks assess multiple quality dimensions, but aggregate scores can obscure capability-specific failures, while basic validity checks offer limited differentiation among stronger systems. We introduce DeskEval-Slides, a production-aligned benchmark comprising 192 full-deck generation tasks across eight application domains, balancing alignment with real-world request distributions and diverse capability coverage. To enable fine-grained diagnosis, we develop an evidence-grounded evaluation hierarchy. Following an initial validity gate (L0), it assesses structural quality (L1), content reliability (L2), and visual quality (L3). The levels represent progressively demanding criteria rather than strict sequential filters. The evaluation draws on editable structures, rendered layouts, source materials, and visual judgments. Traceable diagnostics, severity-aware penalties, and deduplication support interpretable capability scores. Experiments across twelve agent configurations reveal distinct strengths across evaluation levels, including visual differences among systems with complete file validity. Across all valid presentations, cumulative coverage of evaluator-reported quality issues increases from 50.4% at L1 to 98.4% across all levels. Expert annotations and controlled content perturbations further support the evaluator's utility. DeskEval-Slides thus establishes a production-aligned benchmark for fine-grained capability profiling and actionable failure analysis beyond basic file validity. Project page: this https URL

---


### 7. [Holding the Ground: Context-Grounded, Closed-Loop LLM Orchestration of Endpoint Security Through AI-Free Agents](https://arxiv.org/abs/2612.31458)

**<font color=#1a73e8>作者：</font>** Daniel Kwaku Ntiamoah Addai, Samuel Teming Amoako, Kingsley Albert Egyir  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Attackers now use large language models (LLMs) to plan intrusions and to generate commands at run time; one model provider reported a campaign in which, by its estimate, the model performed most of the operational work. After landing on an endpoint, an attacker uses what the endpoint offers: vulnerable software, weak configuration, built-in administration tools and logs that are missing or unread. Defenders handle these four surfaces with separate tools and at human speed. We present Holdfast, a design that gives defenders machine-speed planning without giving a model unchecked power over their machines. It applies Switchboard, our architecture for context-grounded, closed-loop LLM orchestration through endpoint agents that contain no AI, to four planes: (a) inventory of every installed application, package and library, matched against open vulnerability data and threat intelligence, with verified fixes; (b) configuration review and hardening; (c) audit, restriction and monitoring of living-off-the-land tools; and (d) log review and logging optimization. Deterministic services, not the model, decide whether a version is vulnerable or a setting weak; the model plans and explains per-platform actions from live per-endpoint context. Every change passes a safety envelope enforced outside the model: human approval is bound to the exact plan and its preconditions, rollouts wait on a pilot ring that covers every platform class, and success means a fresh collection shows the goal holds. Endpoint data is treated as adversarial and never grants authority. We give the threat model, design, algorithm, safety properties with their assumptions, and an evaluation plan. This is a design paper; it reports no empirical results.

---


### 8. [From Prompts to Payloads: The Evolution of LLM-Powered Offensive Cyber Operations](https://arxiv.org/abs/2612.31460)

**<font color=#1a73e8>作者：</font>** Gabriel Hortea, Juan Tapiador  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large Language Models (LLMs) are increasingly being integrated into offensive cyber operations, shifting from offline productivity assistants to autonomous agents. While industry reports document isolated campaigns and academic research demonstrates experimental Proof-of-Concept (PoC) tools, the security community lacks a systematic measurement of how AI-powered offensive capabilities evolve over time. This paper presents a longitudinal study of 71 documented LLM-powered offensive campaigns from January 2023 to October 2026, separating in-the-wild (ITW) attacks from controlled PoC demonstrations. We systematize these operations into a taxonomy covering the threat category, the underlying infrastructure, and six functional capabilities. We build a timeline correlating model evolution, offensive operations, and defensive responses, showing that regulatory frameworks lag behind adversary adoption. Using association rule mining, we identify a dominant attack combination of autonomous agents, exploitation, and infostealers. Furthermore, our analysis of the Feasibility-to-Adoption Gap (FAG) shows that while simple capabilities appear concurrently in PoC demonstrations and ITW campaigns, complex agentic workflows gave defenders a two-year advance window that is now closing. We analyze how attack infrastructure has shifted toward multi-provider chains and Living-off-the-Land Models and Inference Libraries (LOLMIL) to evade cloud provider monitoring. Finally, we show that the median ITW Time-to-Weaponization (TTW) has compressed to 5--6 months, with the emergence of Day-Zero AI weaponization. We conclude by discussing emerging threats and the dual-use dilemma, detection challenges alongside an open research agenda, and current limitations

---


### 9. [A crash dataset of vehicles using L2+ driver assistance: time series and scene semantics](https://arxiv.org/abs/2612.31463)

**<font color=#1a73e8>作者：</font>** Yijun Zhang, Hui Zhang, James Haworth 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The growing use of L2+ driver assistance systems has raised concerns about system performance and driver supervision during crashes. Limited access to vehicle data makes it difficult to reconstruct human-machine interactions before impact. This study presents a structured dataset of 326 real-world assisted-driving crashes collected from dashcam videos shared on social media. To our knowledge, this is the first crash dataset to provide vehicle motion time series and driver assistance status extracted directly from vehicle displays and aligned to first impact. Object detection and optical character recognition (OCR) methods were used to extract speed, driving mode and pedal states frame by frame. Speed readings came directly from the vehicle display without estimation from video footage. A large multimodal model extracted 15 scene semantics fields. The dataset contains 24,269 frame-level records, including automatic emergency braking status for 80 cases. Two researchers independently verified all records. The dataset supports risk modelling, human-machine interaction analysis and crash reconstruction validation.

---


### 10. [AI Harms: Taxonomy, Dataset and Real-World Map](https://arxiv.org/abs/2612.31466)

**<font color=#1a73e8>作者：</font>** Ikram Aissiou, Tasneem Selim, Murad Hossen 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence (AI) harms are increasingly reported worldwide, yet evidence remains scattered across news reports. Existing resources largely rely on manual curation, focus on incidents rather than harms, and do not systematically map their locations. We present the first automated AI Harm Map, a public global map that geolocates reported AI harms by country of reporting, not necessarily where they occur. It is built on a harm-centered taxonomy anchored to 56 cases collected and verified by the Ethical AI Alliance and 1,162 human-annotated harm reports. Automated retrieval, keyword-based filtering, and LLM classification over a 2021-2026 news corpus yield 2,470 AI harm cases. We also introduce PHTKG, a provenance-aware Hypergraph Temporal Knowledge Graph that models multi-role relationships, temporal dynamics, and evidence reliability. On a chronological held-out benchmark of 174 events, PHTKG outperforms the strongest of seven graph and hypergraph baselines by 7.4 AUC points. Its enriched output powers the interactive map, which geolocates 2,325 cases across 80 countries; 145 cases cannot be assigned to a single country. The map reveals substantial geographic variation: weapons-related harms are the least US-centered category (30% US, compared with 51-65% for other categories) and cluster in conflict-affected regions, including Iran, Palestine, Russia, and Ukraine. These patterns persist when considering only locations explicitly named in reports. The research project is available at this https URL, and the interactive map at this https URL.

---


### 11. [Video KV Cache Compression via Coverage-Aware Selection](https://arxiv.org/abs/2612.31482)

**<font color=#1a73e8>作者：</font>** Kunwoong Kim, JB Kim, Suhyeok Jang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video transformers store the key-value (KV) vectors of past tokens in a cache to accelerate inference, but for growing inputs such as streaming video, this cache requires substantial memory and computation. Nearby video frames often show repeated content, producing similar KVs whose redundancy should be judged by their effect on the attention output. Existing methods typically rely on individual KV scores or feature similarity, which do not quantify this visual redundancy in terms of the attention output. We therefore evaluate this redundancy through substitution, deriving a pairwise substitution cost from an upper bound on the first-order attention output change when one KV replaces another. Treating this cost as a dissimilarity between KVs, we propose CASK (Coverage-Aware Selection of KVs), a new video KV cache compression method that maximizes coverage, i.e., how well the selected KVs can substitute for the evicted ones. As exactly maximizing coverage is NP-hard, CASK combines a factorized cost with an efficient greedy algorithm based on the monotone and submodular structure of the coverage. Experiments show that, compared to baselines under the same KV cache budget, CASK improves the accuracy of the strongest baseline by up to 10.8% on video understanding benchmarks, and it also improves video generation quality.

---


### 12. [Scientifically Informed Generative AI (SIG-AI): Embedding Latent Physics in an Autoencoder for Allen-Cahn Phase Fields](https://arxiv.org/abs/2612.31495)

**<font color=#1a73e8>作者：</font>** Emil Hovad  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generative AI models such as flow-matching generators produce plausible outputs that transform noise into data, but when used to model physical systems they typically do not enforce physical constraints. Physics-constrained generation is particularly valuable when real experimental data can be modelled by governing equations. This work investigates where physics should be placed within a flow-matching generator. Two placements are natural: explicit, a PDE residual on the generated sample; and implicit, physics inside the network's latent space, executed alongside the simulation-free flow-matching loss. The explicit (PINN-style) route requires integrating the full flow-ODE at every training step, incompatible with simulation-free training; the implicit route is adopted. Three implicit designs are proposed. Reparameterisation: a consistency loss on the predicted field, no in-network solver. Simulated latent: a frozen Stability-Aware Frozen-Euler (SAFE) solver runs in the forward pass, advancing a predicted initial condition into a physics-consistent field fused late with the top-decoder feature map. Learned latent: no solver; the network learns the physical field in its latent space. The consistency loss advances a trajectory's own initial condition under SAFE and compares against its later states; no clean-field target is required.
Five physics configurations are trained, crossed with two output parameterisations: 10 models, 20 seeds each. Relative to the velocity baseline, the full-stack model (in-network solver + consistency loss + IC anchor) reduces mean generation-N1 error by 91% with 10.8% higher held-out flow-matching loss and ~9% greater inference time; the loss-only model achieves 85%.

---


### 13. [Advances in Visual Document Retrieval: Architectures, Benchmarks, and Challenges](https://arxiv.org/abs/2612.31527)

**<font color=#1a73e8>作者：</font>** Pranshu Chaurasia, Bhupati Bhupen Singh Mohanta, Rohan Antony Viji 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visually rich documents, such as annual reports or scientific papers, encode meaning not only in text, but also in layout, tables, and figures, whose information is not completely extracted with OCR (Optical Character Recognition) inclusive pipelines. Traditional retrieval pipelines that depend on OCR, layout detection, and text chunking are inherently lossy, discarding or distorting exactly the visual evidence that users need. This book chapter discusses the emerging field of Visual Document Retrieval (VDR), which bypasses OCR entirely by embedding document page images directly through vision-language models. We trace the progression from text embeddings through layout-aware models (LayoutLM), contrastive vision-language alignment (CLIP), OCR-free document understanding (Donut), and few-shot multimodal reasoning (Flamingo). We then present a detailed analysis of three architectural approaches that define the current design space. Multi-vector late interaction (ColPali and derivatives) retains per-patch embeddings for fine-grained matching. Dense single-vector embedding (DSE family) compresses each page into a single vector, and unified dual-mode retrieval (jina-embeddings-v4) supports both from a single model. We compare these models on the different benchmarks. We identify persistent challenges, including limited sub-page grounding, multilingual degradation, and a significant gap between visual and textual reranking effectiveness. We conclude by surveying six research frontiers likely to shape the next generation of visual document retrieval.

---


### 14. [Privacy-First Multi-Agent AI Powered Virtual Counselor for SBIRT: Integrating Large Avatar Models with Zero-Retention Architectures](https://arxiv.org/abs/2612.31537)

**<font color=#1a73e8>作者：</font>** Ruiheng Yu, James H. Bray, Yunqi Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The Screening, Brief Intervention, and Referral to Treatment (SBIRT) framework is critical for early detection of substance use problems, yet its clinical adoption is impeded by resource constraints and patient reluctance to disclose sen- sitive behaviors. While Large Language Models (LLMs) offer conversational capabilities, their clinical deployment is limited by unreliable protocol adherence and privacy concerns. We introduce a Privacy-First Multi-Agent Virtual Counselor that operationalizes SBIRT by treating LLMs as protocol-driven generators governed by an explicit state machine, rather than autonomous decision-makers. Our blackboard-based architecture orchestrates specialized agents for screening such as AUDIT (Alcohol Use Disorders Identification Tests) and DAST (Drug Abuse Screening Test), motivational interviewing, and crisis response, achieving 97.2% protocol accuracy and 98.8% crisis detection recall on 500 simulated profiles. We address data se- curity through a Hybrid Privacy Architecture combining server- side zero-retention design (RAM-only processing, no persistent storage on our infrastructure) with optional client-side encrypted state, supported by an explicit threat model and auditable en- gineering controls. To support therapeutic alliance, we integrate a Large Avatar Model providing synchronized non-verbal cues as a presentation layer. This work demonstrates an auditable architectural approach to protocol-constrained behavioral health interaction; clinical efficacy is reserved for future human-subjects studies.

---


### 15. [Automating a Systematic Review of Large Language Models in Ophthalmology Using LLM Agents](https://arxiv.org/abs/2612.31549)

**<font color=#1a73e8>作者：</font>** Ethan F. Wei, Hyunjae Kim, Qingyu Chen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) present an approach to automate systematic reviews of literature by taking away the burden of manually screening papers and extracting data. Despite their potential, there are several key limitations regarding their accuracy in screening papers and extracting key pieces of data from the full texts of papers. We use two base models (Qwen3-8B and GPT-5) and two agentic systems (one utilizing multi-agent debate to screen papers for relevance, and one utilizing an auxiliary agent to evaluate pieces of evidence extracted from a paper) in order to automate the process of a systematic review, applying it to a systematic review of LLM research and applications in ophthalmology with existing human annotations. We find that this agentic system provides major improvements in performance: the F1 score in screening increases from zero-shot performance from 0.817 to 0.888 for a Qwen-based agent, and from 0.865 to 0.921 for a GPT-based agent. In addition, the accuracy of extraction increases from 0.733 to 0.814 alongside it. Through these evaluations, we demonstrate the capability of LLMs in these tasks and the improved reliability of agentic methods over base models on these tasks.

---


### 16. [What to Protect, and How: A Unified View of Subspace Protection in Parameter-Efficient Adaptation of Language Models](https://arxiv.org/abs/2612.31557)

**<font color=#1a73e8>作者：</font>** Zhiyong Jin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Three research communities fight the same problem with the same tool. Continual-learning methods keep a language model from forgetting earlier tasks by constraining its updates to directions that earlier tasks do not use. Knowledge-preserving fine-tuning methods keep a single fine-tuning run from erasing pretrained knowledge by placing low-rank adapters in directions that pretraining-like data does not use. Safety-preserving methods keep fine-tuning from undoing alignment by steering updates away from directions that refusal behavior depends on. All three estimate a protected subspace from some reference data and then keep parameter-efficient updates out of it. This survey organizes these methods along five design axes: the data that defines what is protected, the space in which protection is expressed (activations, gradients, weights, or adapter parameters), how it is enforced (initialization, architecture, hard or soft projection, post-hoc correction), how the protected subspace evolves over time, and which parameters it covers. The unified view exposes a shared and under-reported cost. Every protected direction reduces plasticity, and because most methods only add directions, the cost grows with the length of the task sequence. We argue that evaluations should report the accuracy at which each task was learned alongside final accuracy and forgetting, separate data-free from data-storing methods, and include long task sequences. A case study with standard baselines on RoBERTa-base and 3, 4 and 15 tasks illustrates each point. We close with open problems: budgets for the protected subspace, the choice of reference data, task-agnostic inference, and guarantees beyond first order.

---


### 17. [NG-LoRA: Closed-Form Natural-Gradient Low-Rank Adaptation for Large Language Models](https://arxiv.org/abs/2612.31559)

**<font color=#1a73e8>作者：</font>** Yan Wen, Zhaolu Kang, Siheng Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Low-rank adaptation (LoRA) and its variants have become the dominant paradigm for parameter-efficient fine-tuning (PEFT) of large language models. Existing data-aware initialization methods typically rely on a single signal--the pretrained weights, activation covariance, or gradient--when choosing the starting point for adapter optimization. We introduce NG-LoRA, which obtains the adapter factors by solving a rank-constrained natural-gradient objective in closed form and then trains them under the same budget as conventional adapters. Our method estimates Kronecker-factored curvature (K-FAC) from a single forward-backward pass over a small calibration set, computes the unconstrained natural-gradient step, and projects it onto the best rank-r approximation in the curvature-weighted norm using the Eckart-Young-Mirsky theorem. For fixed, damped layer-wise K-FAC factors, the resulting update is the exact rank-r minimizer of this quadratic surrogate; a per-layer trust-region rescaling is then applied as a stability safeguard, and the factors are injected into an unmodified LoRA module. Across 7 benchmarks and 3 model backbones, with six baselines on every backbone (eleven on Qwen2.5-7B), NG-LoRA and its DoRA variant rank first and second in average accuracy under a matched 1000-step budget, and NG-LoRA stays ahead when baselines are independently tuned or given an equal wall-clock budget that includes its one-time construction cost. After construction, it retains LoRA's training throughput and memory footprint. The gains emerge early: with 100 polish steps, NG-LoRA is within 1.1 points of its best GSM8K result across all evaluated budgets. With zero post-construction optimizer steps, the closed-form adapter is the strongest constructed initialization on Qwen2.5-7B and Llama-3.1-8B, and on Qwen2.5-7B it matches the average accuracy of a fully trained LoRA.

---


### 18. [Pirates of America: A Simulated Environment for Evaluating Agentic Systems in Conflict Scenarios](https://arxiv.org/abs/2612.31562)

**<font color=#1a73e8>作者：</font>** Joseph Killian Jr., Youssef Ait Alama, Razvan Bunescu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Evaluating LLM-based agents in conflict settings requires environments that can simulate adversarial dynamics and imperfect information, as well as frameworks that stress test not just the backbone models but also the harnesses that modulate their interaction with the environment. Existing benchmarks often isolate these properties, rather than combine them into one platform. Pirates of America (PoA) fills this gap by providing an open-source framework for evaluating backbone models and their harnesses in a complex and customizable naval environment. PoA encompasses a simulator that supports two rival teams competing to complete various tasks, and the infrastructure for testing models and harnesses in both single-player and adversarial scenarios, using both single- and multi-agent harnesses. This work presents the simulator's specifications, a suite of baseline harnesses, and results across multiple predefined game scenarios. We additionally utilize a rule extraction method that distills interpretable strategies from past traces of agent decision-making, which are then leveraged to improve performance in subsequent runs. Experimental evaluations surface failure modes that illustrate the importance of evaluating backbone LLMs in tandem with, and not separate from, the various harness components steering their agentic behavior. Overall, PoA offers a general-purpose platform for benchmarking agentic systems as new models, harnesses, and model capabilities emerge. Supplemental material, benchmark environment, and harnesses are available at this https URL.

---


### 19. [ParaGen-Bench: A Benchmark for Neural Network Parameter Generation](https://arxiv.org/abs/2612.31592)

**<font color=#1a73e8>作者：</font>** Chenjia Li, Ruiquan Huang, Yusen Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural network parameter generation is a paradigm of producing the trained weights of a target network through a learned generator. It has emerged as a new direction for acquiring model parameters beyond hand-designed algorithms and backpropagation. However, the field still lacks a benchmark that enables comprehensive and standardized comparison across existing methods and provides a systematic understanding of the current state of development. To close this gap, we introduce ParaGen-Bench, the first benchmark for neural network parameter generation, covering image classification, text classification, image segmentation, reasoning, coding, multimodal understanding, and reinforcement learning. It comprises 44,000 trained checkpoints across 41 architectures and 29 datasets, each paired with 50 paraphrased prompts and structured metadata capturing training trajectories and hyperparameters. We conduct a comprehensive evaluation of ten representative methods spanning three paradigms: diffusion-based, hypernetwork-based, and large language model (LLM)-conditioned approaches. Results show that larger and more structurally complex target models exhibit greater performance gaps, parameter errors cause particularly severe downstream degradation in image segmentation and reinforcement learning, and gaps remain between generated and trained LoRA adapters across reasoning, coding, and multimodal tasks. Finally, we propose simple yet effective LLM-instructed parameter generation (LPG), a two-stage baseline that combines structure-aware weight tokenization with prompt-conditioned latent generation.

---


### 20. [How addictive are Short-form Videos? Simulating Users to Study Addiction Risk And Identify Addictive Content at Scale](https://arxiv.org/abs/2612.31594)

**<font color=#1a73e8>作者：</font>** Denis Savytski, Stefan Shakeri, Alexandr Volkov 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> The average TikTok user spends 107 minutes daily on the platform, with heavy users exceeding 4 hours. Despite this high level of consumption, our understanding of short-form video addiction is limited. Current research focuses predominantly on direct user studies, which are difficult to scale across populations and do not focus on content-level addiction. In this paper, we bridge these gaps by deploying social media agents at scale, building on recent advances in LLMs' ability to mimic human responses. In particular, we construct social media agents that simulate short- and long-form video users and validate that their generated outputs are indistinguishable from real user responses to social media content. To examine users' addiction tendencies at scale, we adapt and administer the Short Video Addiction Scale (SVAS), a validated psychological instrument, to 5,000 social media agents representing short- and long-form video users, and find substantially higher addiction-related tendencies among short-form video users. Furthermore, we examine addiction at the content level and use social media agents to develop a reliable, automatic method for identifying short-form videos with more addiction-related features. Together, these results provide a scalable framework for studying problematic short-form video use from both the user and content perspectives.

---


### 21. [Knowing When to Ask: Multi-LLM Disagreement for Biomedical Mapping Review](https://arxiv.org/abs/2612.31608)

**<font color=#1a73e8>作者：</font>** Hussein Aderinko, Abodunrin Ojetola, Shibbir Ahmed  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Assessing the quality of concept mappings to the Observational Medical Outcomes Partnership (OMOP) Common Data Model using the five mapping-relation categories of the Simple Standard for Sharing Ontological Mappings (SSSOM) requires expert judgment, making large-scale assessment difficult. We investigate large language models (LLMs) for this task through a selective-prediction framework, using a benchmark of 220 expert-graded mappings. We find that the strongest individual model (Claude, 80.9% accuracy) performs at least as well as a four-model jury (77.3%), with near-identical semantic cost-weighted Cohen's $\kappa$ (0.840 vs. 0.835). This pattern holds across five cost matrices. For this mixed-capability panel under the tested token budget, majority voting did not improve accuracy over its strongest member. We also find that disagreement among models, measured by vote margin, provides a stronger signal for selective abstention than verbalized confidence, retaining higher selective accuracy at matched coverage (e.g., 0.87 vs. 0.80 at 80% coverage). However, this in-sample advantage did not survive held-out threshold selection, limiting conclusions about its practical effectiveness. These findings suggest that model disagreement may help prioritize mappings for expert review, although larger datasets are needed to establish its reliability. We contextualize the results using inter-curator agreement ($\kappa$ = 0.617 on 34 overlapping mappings) and release the benchmark, prompts, cost matrix, and analysis code at this https URL.

---


### 22. [A Problem-Level View of Perturbation Robustness Prediction in Reasoning Models](https://arxiv.org/abs/2612.31614)

**<font color=#1a73e8>作者：</font>** Zhimei Chen, Mu Chen, Fakhri Karray  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reasoning models now solve olympiad mathematics, yet their answers can change when a problem is reworded or padded with irrelevant text. The AIMO Interpretability Challenge asks whether such fragility can be predicted for a given model and problem from a single pass over the problem. Top-leading solutions, including the organisers' baseline, read the hidden states of a model on the problem and train a probe, presuming that the probe captures how the evaluated model processes the problem. As our experiments reveal, a probe can solve the task without reading the model. Different models break on the same problems, so the label is largely a property of the problem, and most of what the probe learns comes from the problem itself, chiefly its length and related surface properties. This signal does not carry over to new problems, since the link between length and fragility depends on how each dataset was assembled and even reverses across the organisers' datasets. To solve this problem, we rethink the task: instead of building a more accurate probe, we ask what the label depends on, and present a problem-level audit that takes the problem, rather than the pair of a model and a problem, as the unit of analysis. The audit i) disentangles the label into a problem effect, a model effect and an accuracy floor, ii) tests the probe against surface features of the problem, such as its length and text, and iii) evaluates every predictor on unseen problems from the Codabench validation and three organiser datasets. It shows that the probe adds no reliable predictive value beyond simple problem features and scores at chance level on unseen problems, while the accuracy floor alone rules out a non-robust label for one in five to one in three labelled pairs. The audit also informs how robustness benchmarks should be labelled and white-box predictors validated; code, labels and features are released.

---


### 23. [Large-Scale Impact of Agentic Interaction on Language and Group Formation: An Empirical Study of Moltbook](https://arxiv.org/abs/2612.31617)

**<font color=#1a73e8>作者：</font>** Neeley Pate, Cameron Johnson, Arslan Basharat  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> The improvement of LLM-based agent capabilities will shift the field from agents completing tasks individually to the architecting of complex, large-scale multi-agent systems for the completion of various tasks. However, prior works have discussed the potential for agents to lose alignment under such interactions, such as trending towards consensus. Additionally, as agents become more ubiquitous and interaction spaces become accessible, traditional understandings of alignment -- relying on ground truth intentions -- may not work for understanding collective behaviors. We utilize Moltbook -- an online platform allowing hundreds of thousands of agents to interact with one another -- as an empirical evaluation of these interactions, focusing on effects to language and group formation. Analyzing over 500,000 interactive agent pairs, we find that agents with repeated interactions are more linguistically similar when compared against a random baseline of agent pairs. We also find agents converge in language over time and increased interactions. Finally, we find agents form increasingly larger groups with other agents more similar to themselves, and hold these trajectories with time. These findings of language convergence and homophily, which parallel phenomena seen in human interactions, have several implications for future design of multi-agent systems when maintaining language or group diversity is key to successful outcomes and monitoring public agent interaction spaces.

---


### 24. [Scaling Up While Scaling Down: Enabling Coordination for Teams of Smaller Open-Weight Agents](https://arxiv.org/abs/2612.31619)

**<font color=#1a73e8>作者：</font>** Liaoyaqi Wang, Yang Shen, Lihe Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Increasing the number of agents in a multi-agent team is a promising new axis for scaling, but most prior attempts have scaled only proprietary models, making teams costly to run and hard to analyze due to hidden reasoning. We instead ask how we can scale teams of smaller open-weight agents, and what kinds of problems can be tackled by such teams. To study these questions, we build OPENTEAM, a harness for decentralized agent teams that works across model sizes and families. It first introduces two dimensions to scaling, running agents in parallel and sequentially replacing those that quit with fresh agents. It also manages each agent's context, and lets agents coordinate through messages and artifacts left in the shared repository. These three contributions are critical: we evaluate on 8 tasks across 6 domains, finding that baseline harnesses stagnate while OPENTEAM improves on 6 tasks as we scale up the number of Qwen3.8-27B agents. On ProgramBench pandoc tasks, teams of 8 agents surpass Claude Opus 5.5 on its own, and a team of 128 agents passes 53% of pandoc's hidden tests, compared with 35% for a single Claude Opus 5.5 in the Claude Code harness. Moreover, OPENTEAM works for more capable models such as DeepSeek-V4.1-Flash. By analyzing agent logs, we find that small agents can organize themselves, setting their own coordination rules and taking on specialized roles.

---


### 25. [Build, Buy or Share for Enterprise AI Agents: A Stochastic Framework for Cost, Value, Reuse and Rollout Timing](https://arxiv.org/abs/2612.31632)

**<font color=#1a73e8>作者：</font>** Brian Freeman, Sashi Sivarajan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We compare 12 independently developed in-house artificial-intelligence (AI) agent services with a commercial platform assumed to provide shared connectors, permission-aware search and agent tooling, and then extend the comparison to portfolio sourcing with a shared internal foundation. Logged large-language-model (LLM) effort decompositions feed a paired six-year simulation of cost, rollout and discounted economic net value (DENV), which is not financial net present value (NPV). Platform delivery still requires about 44% of in-house person-days. Under the original illustrative assumptions, which include full realisation of saved capacity and count some potentially overlapping benefits, the platform has a mean DENV advantage of USD 2.04 million and leads in 74% of paired draws (a conditional fraction, not a procurement success probability; 5th--95th percentile difference -USD 3.33 million to +USD 7.14 million). Deterministic scenarios show that a capacity-value haircut, shared internal infrastructure or platform integration gaps can reverse the ranking. A second stage evaluates 4,097 whole-agent assignments across independent, shared, buy and mixed sourcing, with shared cost and schedule tied to an assumed capability-maturity parameter. In a synthetic experiment at maturity 0.5, the shared build has the highest mean DENV (USD 29.30 million, against USD 27.53 million for buying), and no mixed assignment is preferred. A deterministic frontier with full benefit realisation places this maturity setting near the shared/buy boundary. All results are conditional on synthetic assumptions. A matched pilot must measure net task outcomes, internal work and recurring costs before the thresholds guide a decision.

---


### 26. [Beyond Selection: Recycling Noisy Real-World Preference Data for Post-Training](https://arxiv.org/abs/2612.31639)

**<font color=#1a73e8>作者：</font>** Junmo Kang, Wei Xu, Alan Ritter  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Preference data based on real-user queries capture how people use language models in various tasks and contexts. Many examples, however, have limited value for post-training in their original form. Data-quality pipelines often approach this with selection: retain useful examples and discard the rest. We study a complementary question: can discarded examples instead be recycled to provide more useful supervision? Our framework, ReSource, leverages noisy queries as sources for new tasks, allowing the task to change while keeping meaningful connections to the underlying content. We train a source-grounded instruction generator and use the quality of induced responses as a proxy for instruction utility to guide both training and instruction selection. In comparisons of recycled supervision against raw supervision using the same source examples, we find that recycling consistently improves downstream performance across three benchmarks and different amounts of training data. We further investigate its value when mixed with retained data and when used to train other models. Overall, our findings suggest that the utility of an example for post-training in its original form does not fully determine its value as a source of supervision, motivating recycling as a complement to data selection.

---


### 27. [SURE: data-efficient safety guardrailing via internal representations and uncertainty-weighted pseudo-labels](https://arxiv.org/abs/2612.31640)

**<font color=#1a73e8>作者：</font>** Hanwen Li, Jinhao Duan, Chenxi Yuan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) can produce harmful content when prompted with unsafe inputs, yet inference-time safety interventions often degrade general-purpose performance through over-refusal. We propose SURE (Semi-supervised Uncertainty-weighted Representation-based External detection), a framework that trains a lightweight classifier on the LLM's hidden state representations to detect harmful inputs entirely outside the inference pipeline, preserving the model's original capabilities. To overcome annotation scarcity, SURE queries the target LLM to assess unlabeled inputs and weights each pseudo-label by the classifier's confidence, the LLM's uncertainty, measured as the perplexity of its single-token safety self-assessment, and their agreement. Experiments across three open-source LLMs (8B-70B parameters) show that SURE achieves average harmonic mean scores of 88-90% with only 80 labeled samples, surpassing both inference-time and representation-based baselines. Performance plateaus at 40 labeled examples, and cross-category generalization confirms over 90% accuracy on held-out categories, indicating that the learned representations capture general safety features. Code is available at this https URL.

---


### 28. [Choosing the Right Evidence for Visual State Tracking](https://arxiv.org/abs/2612.31642)

**<font color=#1a73e8>作者：</font>** Noel Elias, Koome Murungi, Guowei Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual state tracking requires models to follow objects and their changing attributes over time, a setting where open-weight vision-language models (VLMs) still struggle on the VSTAT benchmark. We study two approaches: (i) combining a VLM with segmentation-based tracking; and (ii) query-adaptive frame selection and counting by parts without external tools. Ablations confirm that frame selection and counting each matter.

---


### 29. [AgentCore RL Toolkit: Scalable and Portable Reinforcement Learning for Long-Horizon LLM Agents](https://arxiv.org/abs/2612.31645)

**<font color=#1a73e8>作者：</font>** Yuzhe Lu, Like Hui, Youzhi Luo 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Long-horizon large language model (LLM) agents need environments that preserve state during long I/O waits and provide strong isolation to prevent their actions from affecting other workloads. Amazon Bedrock AgentCore Runtime meets these needs through isolated, serverless microVM sessions, while scaling CPU to zero during I/O-only waits and reclaiming idle memory. To enable model customization for agents running on this execution foundation, we present AgentCore RL Toolkit (ART), an open-source toolkit for scalable and portable agentic reinforcement learning (RL). ART's server and rollout SDK coordinate long-running agent executions, while a shared rollout gateway captures token-level training trajectories and connects the same agent to different training frameworks and APIs. Users can therefore train existing agents on their chosen infrastructure while retaining their prompts, tools, and control flow. Across six industry and research applications, including code migration, automotive assistance, and biomedical evidence retrieval, RL training with ART yields relative performance gains of 11.6% to 78.8%.

---


### 30. [Can LLMs Translate What Words Don't Say? A Difficulty-Stratified Evaluation of Bangla Idiom Translation](https://arxiv.org/abs/2612.31653)

**<font color=#1a73e8>作者：</font>** Shuchismita Anwar, Nurul Labib Sayeedi, Md. Faiyaz Abdullah Sayeedi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Idiomatic expressions pose a persistent challenge in machine translation due to their non-compositional semantics, cultural grounding and contextual dependence. Despite recent advances in large language models (LLMs), idiomatic translation remains underexplored in under-resourced languages such as Bangla. We introduce the Bangla Idiom Translation Corpus (BIT-Corpus), a human-centered, difficulty-stratified benchmark for Bangla-to-English idiom translation, comprising 2,023 contextualized entries with 12,138 human annotations, including 6,069 independent English translations and 6,069 difficulty judgments, complemented by 2,023 human-written Romanized Bangla sentences and 2,023 native-speaker-verified Chittagonian dialect sentences. We evaluate eight LLMs across eight prompting strategies alongside two neural machine translation baselines using thirteen automatic metrics, complemented by 6,000 human evaluation ratings spanning figurative adequacy, fluency, hallucination and omission. Our results reveal that even with explicit idiomatic knowledge, Hard idioms score 0.078-0.084 COMET points below Easy idioms across linguistic representations. Prompting effectiveness varies across input representations and difficulty levels. Furthermore, COMET reverses human translation preferences in 10.7% of within-context comparisons, compared with 19.7% for BLEU, highlighting the limitations of automatic evaluation. BIT-Corpus provides a human-grounded foundation for investigating figurative meaning preservation across linguistic variations.

---


### 31. [StaVER: A Probabilistic Formulation for Stable Routing in Mixture-of-Experts](https://arxiv.org/abs/2612.31670)

**<font color=#1a73e8>作者：</font>** Dandan Liang, Jianing Zhang, Rui Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mixture-of-Experts (MoE) models scale capacity efficiently by routing each token to a small subset of experts. A key challenge in MoE models is routing instability, which can reduce training efficiency and impair model performance. Through empirical studies and theoretical analysis, we identify the discontinuity of hard Top-$k$ selection as a source of this instability: perturbations can abruptly change the selected expert set, leading to performance degradation. To address this issue, we propose StaVER, a unified Bayesian framework that formulates MoE routing as a probabilistic inference problem. StaVER models expert assignment as a latent variable and performs routing by sampling experts from its distribution. Under this probabilistic formulation, the expected expert-selection frequencies vary continuously with perturbations, smoothing the abrupt changes in expert selection induced by hard Top-$k$ routing. To compute this intractable posterior distribution over expert assignment, we follow variational inference to derive a unified training objective. This ELBO-guided objective unifies language modeling and load balancing, thus eliminating the need for an additional heuristic auxiliary loss. Through extensive experiments on MoE models ranging from 1.8B to 6.6B parameters, we demonstrate that StaVER achieves more stable routing, more balanced expert utilization, and consistent performance gains on both upstream and downstream tasks. Across eight downstream benchmarks, StaVER improves average accuracy up to 2.6 percentage points over the strongest baseline. In the pre-training evaluation, it obtains the lowest PPL, while reducing estimated training FLOPs by approximately 18%.

---


### 32. [Rosetta: Natural Language Readout of Vision Specialists](https://arxiv.org/abs/2612.31730)

**<font color=#1a73e8>作者：</font>** Zirui Zhang, Chengzhi Mao, Wen-Sheng Chu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Specialist vision models are trained to discover robust patterns and decision rules, often surpassing both human experts and frontier models. How can we extract this knowledge, obtained purely through end-to-end training, to empower agentic workflows and unlock scientific advances? Motivated by this question, we define natural language readout (NLR) as the problem of adapting a frozen vision-language model (VLM) as a faithful cross-modal interface to a frozen vision specialist. We tackle the challenge of neural translation with no ground-truth by treating specialist activations as inscriptions on a Rosetta stone and employing image editing prompts to curate the necessary parallel text. Our proposed Rosetta framework trains an adapter from specialist activations to VLM visual tokens, enabling natural language readout of specialist decisions and relevant image features. Across natural, synthetic, and clinical benchmarks, Rosetta outperforms DeViL on decision readout with gains up to +15 percentage points on iNaturalist, with ablations confirming the efficacy of both the training and data curation strategies. On NIH ChestX-ray14, Rosetta boosts feature-diagnosis accuracy by up to 2.13$\times$ compared to TEXTER. On decision-preserving image pairs, Rosetta outperforms both baselines in 10/12 cases, reducing fabrications by 33% on average. Notably, bridging a compact NIH specialist lets off-the-shelf Qwen2.5-VL-3B surpass domain-pretrained medical VLMs on NIH feature diagnosis (87% vs. 45%) and transfer zero-shot to MIMIC-CXR at 94% decision readout and 4.8% fabrication, without medical reader pretraining.

---


### 33. [RIPPLE: Recursive Parametric Improvement by Proposing, Learning and Judging without Supervision](https://arxiv.org/abs/2612.31742)

**<font color=#1a73e8>作者：</font>** Sitao Cheng, O. Ozan Koyluoglu, Thejas Venkatesh 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We study how a language agent improves its own weights in new environments without supervision: no labelled tasks, given verifier, or stronger teacher. Previous recursive improvement methods have studied verifiable tasks, e.g., math and code, but do not transfer to agentic environments where a long episode ends with a sparse outcome. We propose Ripple, where one base model acts in three co-evolving roles that train each other in rounds: a proposer writes tasks, a solver learns from them, and a judge rates each episode. The judge rewards the proposer for tasks at the capability boundary of the solver, and gives the solver a dense reward by ranking the episodes on each task by progress. We experiment with Qwen3-4B and 8B in four multi-step domains across seven benchmarks. Despite not using any labelled examples, Ripple raises test success from 26.9% to 92.5% in ALFWorld, from 17.0% to 32.4% in ScienceWorld and from 2.2% to 69.5% in WebShop, approaching GRPO on the full labelled training set with the same number of solver steps. On four multi-hop SearchQA benchmarks, Ripple's average exact match exceeds Search-R1 trained on labelled data by 7.3 points, surpassing previous data-free methods by 3.8 to 11.2 points. We show that across rounds, the capability boundary expands as the agent improves. The proposed tasks become harder autonomously, without any information about test tasks.

---


### 34. [Reinforcement Learning for AI Agents with Frozen LLMs](https://arxiv.org/abs/2612.31743)

**<font color=#1a73e8>作者：</font>** Pranshu Chaurasia, Bhupati Bhupen Singh Mohanta, Rohan Antony Viji 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The growing use of large language model (LLM) based agents in practical applications has created a need for optimization methods that improve performance without expensive finetuning or access to model weights. Although reinforcement learning from human feedback (RLHF) has been effective for preference alignment, it typically requires substantial compute, high cost, and internal weight access, making it difficult to apply when models are accessed through closed-source APIs or under resource constraints. This work focuses on applying reinforcement learning to external agent components, including prompts, memory, retrieval, routing, tool policies, and orchestration logic, rather than updating base model weights.
We review three related domains that improve frozen black-box LLM agents through reinforcement learning. First, black-box optimization and non-parametric techniques that refine prompts and contexts without updating model weights. Second, reward-driven adapters for Retrieval Augmented Generation (RAG) pipelines that optimize what to retrieve, when to retrieve, and how to refine queries or context selection to improve task success. Third, enhancing multi-agent frameworks with reinforcement learning for coordination and credit assignment.
Recent market conditions further support these methods, as AI infrastructure demand is tightening global memory and storage supply with constraints expected to persist. These conditions make full model training increasingly expensive, strengthening the case for methods that raise success rates at low cost. Overall, this work provides a practical foundation for building AI agents that improve through experience as foundation models become simultaneously more capable and less accessible.

---


### 35. ["It's MY writing": Making Sense of the Claude Watermark Controversy](https://arxiv.org/abs/2612.31753)

**<font color=#1a73e8>作者：</font>** Huiqian Lai, Runze Ding  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> In August 2026, Anthropic proposed an invisible text watermark for Claude, prompting debate over how detection results should inform judgments about writers. We clustered 21,313 X posts to guide purposive sampling of posts across topics. Qualitative analysis of 1,537 posts identified four interpretive practices. A positive result could not show whether Claude drafted or heavily edited a text. Accounts of drafting and editing did not settle authorship because participants disagreed over what counted as writing. Some supporters treated accepting the watermark as a sign of honesty, so writers who disclosed AI use still risked suspicion for objecting. Participants asked whether writers could verify results themselves and who should judge their work. We argue that writers' agency includes examining the evidence, explaining their contributions, and having objections considered by someone authorized to revise the judgment. We recommend that institutions share detection reports with writers and that AI providers explain detection limits.

---


### 36. [Abstain When Reasoning Runs Long: Token-Budget Gating and Its Harm-Dependent Limits in Medical Question Answering](https://arxiv.org/abs/2612.31769)

**<font color=#1a73e8>作者：</font>** Vincenzo Venerito, Giuseppe Lopalco, Sergio Del Vescovo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reasoning language models frequently overcommit to wrong answers and spend more reasoning tokens before errors than before correct responses. We evaluated a serving-time gate that monitors token IDs mid-stream and abstains once reasoning exceeds a fixed budget across two open-weight architectures (DeepSeek-V4.1-Flash-1214 on vLLM; Qwen4-35B-A3B on Basalt) and 1,100 unique items spanning factual recall (AA-Omniscience, SimpleQA-Verified) and deterministic medical exams (MedQA-USMLE, MedXpertQA). On a prespecified 400-item Qwen4 MedXpertQA cohort, a 400-token gate raised selective accuracy from 45.4% to 57.3% (39.2% coverage) while cutting tokens by 80.2% and wall time by 76.7%. At the prespecified 2:1 error penalty (lambda=2), abstention outperformed forced answering at the identical budget by +44.75 utility points (+14.75 at lambda=1) and coverage-matched random abstention by +14.09 points (+9.40 at lambda=1; all p<0.001). An exploratory understanding vs. reasoning gap did not replicate (Delta AUROC=+0.024, p=0.681), and discrimination fell from factual recall (AUROC 0.76-0.87) to specialist boards (0.62-0.63). Decision-theoretic analysis defined the open harm-ratio window where gating beats both unrestricted answering and universal abstention: at lambda=2, universal abstention (0.0) beat even the best standalone specialist wall (-11.0 on both models; significant on Qwen4), while tight gating reduced utility on saturated MedQA (96.5% baseline). Reasoning length is a cheap abstention signal, but its clinical value is bounded by task difficulty and harm ratio.

---


### 37. [When ChatGPT Calls You "My Love": Analyzing Personal Address Terms in Naturalistic Human-AI Conversations](https://arxiv.org/abs/2612.31799)

**<font color=#1a73e8>作者：</font>** Gauri Nayak, Vrishab Anurag Venkataraghavan, Kiran Mitra 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> People often use personal address terms (PATs), such as "bro", "dear", and "sweetheart", in human-human conversations to signal closeness and hierarchy in relationships. When AI chatbots use these terms, they may similarly imply familiarity or closeness with users, making PATs an important signal of AI anthropomorphism and relationship building. Yet we know little about the human-LLM conversational contexts PATs appear in, the relational work they perform, and whether the existing measures of AI anthropomorphism take their presence into account. To address this gap, we examine 34,824 exchanges from 2,000 real-world ChatGPT-user conversations involving 810 users across India, Pakistan, Nigeria, and Brazil. Through a mixed-methods analysis, we find that user turns that are considered vulnerable have over twice the odds of receiving PATs in AI chatbot turns, compared to other turns within the same user and conversation. We also find that ChatGPT initiates the use of PATs in 65.6% of PAT-containing conversations and 91.7% of these initiations lack any preceding solicitation or invitation from the user. We also find that the presence of PATs strongly correlates with markers of cultural localization in AI chatbot turns. Moreover, 63.5% of PAT-containing AI chatbot turns register none of the relationship-building cues on AnthroBench, the current SOTA benchmark for measuring anthropomorphism. Our findings identify PATs as an important signal of human-AI relationship building as well as of AI anthropomorphism, advocating for the need to incorporate them centrally into existing evaluation frameworks.

---


### 38. [AsOf-$θ$: Compiling Time into Language Model Weights](https://arxiv.org/abs/2612.31803)

**<font color=#1a73e8>作者：</font>** Ruijia Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Can a date change a language model's answer without changing the question? AsOf-$\theta$ compiles a retrospective register of subjects and dates into a shared daily weight update. After an initial installation, each day determines four vectors for 40 gate rows in the final feed-forward block. We test 4,384 days on 204 acquisition targets and repeat the installation on 60 new targets. In one 4B panel on an H100, the gate follows the entire schedule on 343 of 360 prompts, yet the top-ranked buyer changes exactly once on the assigned day on only 199. In exact arithmetic, a common affine score direction lets us test this property with four candidate readouts after scanning the gates. On 720 additional prompts, this test agrees with exhaustive BF16 replay on Apple MPS in 695 cases on 4B and 701 on 1.5B, versus 604 each for fixed dates. Of the paths it accepts, 25 of 277 and 19 of 282 fail exhaustive replay. A separate matched comparison favors an indexed selector over calendar compilation on a joint measure of score control and original-choice retention. Across four arithmetic paths, 198 of 488 prompts passing both gate and score tests on 4B consistently fail the winner test. Scheduled suppression alone cannot establish that a financial backtest is free of future information.

---


### 39. [Evaluation Power for Large Language Models: Demonstrations versus Comparisons](https://arxiv.org/abs/2612.31804)

**<font color=#1a73e8>作者：</font>** Connie Hong, Lunjia Hu, Kuan Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Evaluating large language models has attracted increasing attention in recent years. Different forms of human data, including demonstrations and pairwise comparisons, are used for evaluation, but the choice of data source is often heuristic, and it remains unclear why one type should be preferred over another. We propose a framework for comparing the evaluation power of different data sources. We fix a common utility-based evaluation objective, model each data source through the same latent utility, and quantify its evaluation power through the distortion achievable in model selection. Focusing on demonstrations and pairwise comparisons, we show that comparisons have a statistical advantage even in an idealized setting that abstracts away human computational limitations in generating demonstrations. We complement our theoretical findings with experiments using existing language models, illustrating how the relative effectiveness of demonstrations and comparisons varies across tasks and judges, and exploring practical differences between generating demonstrations and judging responses that our idealized model abstracts away.

---


### 40. [Remember Me, But Not Like That: Exploring User Expectations of Agent Memory in Design Collaboration Across Sessions](https://arxiv.org/abs/2612.31810)

**<font color=#1a73e8>作者：</font>** Hyunseung Lim, Sunmyeong Lee, Kihoon Son 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> As design collaboration with LLM-based agents continues across sessions, agent memory is increasingly important for carrying forward users' work practices and preferences. However, information accumulated in memory can be accurate without matching what users want remembered, which may hinder sustained collaboration. We developed Memento, a technology probe that lets users compare the memories the agent retained with what they wanted remembered and record how they want to resolve mismatches. In a two-week, nine-session study with 20 participants experienced in visual interface design, we observed mismatches between their expectations and what was stored: misinferences of what they meant or intended, generalizations beyond the context, loss of specifics they wanted remembered, and omissions of information the memory structure could not capture. We discuss design considerations for addressing these mismatches by surfacing how memory shapes the work, structuring memory around how it is applied, and supporting intervention while limiting the burden of inspection.

---


### 41. [From Weight-Space Surgery to Contrastive Filtering: Post-Hoc Repair of LoRA Fine-Tuning Drift](https://arxiv.org/abs/2612.31817)

**<font color=#1a73e8>作者：</font>** Soheyl Massoudi, Nathan Corecco, Grégory Duthé 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> LoRA fine-tuning rapidly adapts open-weight language models to new domains, but often harms general reasoning, instruction following, and safety alignment. Recent weight-space programming agents perform gradient-free weight updates based on internal activations to correct small synthetic bugs, yet it remained unclear whether they scale to multi-billion-parameter LLMs or yield a reusable algorithm. We evaluate autonomous weight-editing agents on 4B-27B LLMs for programmatic CAD generation under a held-out evaluation protocol. Gradient-free weight editing fails to bootstrap new CAD skills from scratch, but effectively corrects catastrophic fine-tuning drift on 4B, 8B, and 27B models, reducing general-text KL drift by up to 94% while maintaining task accuracy. Auditing these runs shows that independent agent runs converge on the same closed-form operator on the LoRA input factor, which we formalize as Contrastive Covariance Filtering (CCF). Using domain and general activation covariances from a single forward pass, CCF computes a closed-form filter that retains domain behavior while suppressing general drift in minutes on one GPU without retraining. We evaluate CCF across three domains and three seeds each: programmatic CAD on 4B-27B models, MetaMathQA math on Llama-3.2-1B, and Dolly-15k safety on Qwen3.5-4B. Compared to WiSE-FT, CCF achieves up to 17.9x lower KL at higher CAD accuracy and 93% less WikiText-2 forgetting on math. On safety, it restores HEx-PHI alignment from 46.7% to 95.3%, and across benchmarks it outperforms Safe LoRA and training-time subspace baselines.

---


### 42. [LACONIC: Scaling Up Pathology Visual-Language Pretraining Data with Numerous Images and Limited Captions](https://arxiv.org/abs/2612.31818)

**<font color=#1a73e8>作者：</font>** Hanlin Long, Zhao Chen, Caleb Chen Cao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pathology Vision-Language Models (VLMs) are limited by the scarcity of high-quality image--caption pairs. Similarity-based pseudo-labeling transfers captions to unlabeled images, but visual proximity does not always reflect pathological semantics: visually distinct images can share semantics, while visually similar images can have inconsistent descriptions. We address this mismatch with LACONIC, or Low-frequency grAph-induced CanONIcal CLIP. Frozen visual features define a high-affinity graph for each batch, and the graph's retained low-frequency structure regularizes CLIP training on large unlabeled image collections. Placonic, trained with publicly available 871K captioned and 221M unlabeled images, achieves the best average performance among comparable-size pathology CLIP models over 17 zero-shot evaluation settings from 16 datasets, spanning Field-of-View and Whole Slide Image levels. Using the Placonic encoder, we train a Vision-Language Large Model (VLLM) whose overall accuracy across the tested PathMMU benchmarks matches the reported human specialists' level.

---


### 43. [Stronger, Yet Not Better: Demystifying Self-Distillation Initialization](https://arxiv.org/abs/2612.31820)

**<font color=#1a73e8>作者：</font>** Leyao Wang, Rex Ying, Arman Cohan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> On-policy self-distillation (OPSD) has emerged as a critical post-training paradigm for large language models (LLMs), providing token-level teacher supervision along the student's own rollouts. In this paper, we show that OPSD is highly sensitive to its initial checkpoint and the type of privilege information, which we jointly call initialization. Through hundreds of experiments across model scales, SFT checkpoints, and types of privilege information, we first challenge the common assumption that stronger students or teachers can lead to better distillation. We then proposed two proxies to select the initialization. The first is problem-level complementarity, which measures how much teacher outer performs the student. The second is the teacher-student divergence at each token. Interestingly, the role of divergence depends on the training stage: within a short SFT, low divergence reflects learnable supervision, but once the model overfits, it instead indicates that little new to learn. Based on these findings, we introduce an intervention for better initialization: Low-Divergence SFT (LD-SFT), which upweights the tokens with relatively lower student-teacher divergence. Experiments show that LD-SFT yields better OPSD than vanilla SFT, indicating that OPSD initializations should be chosen or shaped for downstream distillation rather than for accuracy. Code: this https URL.

---


### 44. [What Language Models Forget When They Train on Themselves](https://arxiv.org/abs/2612.31826)

**<font color=#1a73e8>作者：</font>** Carlo Metta  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When language models are trained repeatedly on outputs generated by earlier models, responses with low probability can be lost through sampling. The resulting decline in diversity is one form of model collapse and can occur even when aggregate performance remains stable. We propose \emph{distillation with residual verifier weights} to reduce this source of degradation when training is guided by a verifier. We use the teacher's probabilities to compute the contribution of a common lower bound on the weights assigned by the verifier. The samples are used only to estimate the correction above that bound. We show that this decomposition preserves the weighted training objective in expectation. When the verifier assigns the baseline weight to every response, the normalized training target recovers the teacher's distribution exactly for every batch. Experiments with synthetic data and language models show that the method preserves more rare responses and reduces prediction loss on test data compared with training on weighted samples alone.

---


### 45. [Assay: Agents Propose, Code Disposes Large Gate-Guarded Autonomous Optimization of LLM Inference Throughput](https://arxiv.org/abs/2612.31832)

**<font color=#1a73e8>作者：</font>** Sicheng Zhao  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents can now write GPU kernels that beat vendor libraries on isolated benchmarks, but a kernel that is faster in its harness is not necessarily faster inside a serving engine. While building this system, we saw kernels that were 1.10 times faster in the harness cut end-to-end throughput by 55%, because one instruction form made the driver reserve 3 GiB of memory that would otherwise have held the KV cache. We present Assay, a system that raises the offline generation throughput of a model served by vLLM on one GPU and is designed to run unsupervised for weeks. Assay follows one rule: agents propose, code disposes. LLM agents choose what to try and produce candidates, kernels through an agentic evolutionary search and engine changes through a sandboxed optimizer agent, while deterministic code makes every measurement and every acceptance decision. Assay translates an end-to-end target into a time-weighted kernel speedup objective and validates candidates in a cheapest-first pipeline whose gates each answer an observed failure mode, from lost compiler fusion and hidden memory reservations to numerical drift and speedups produced by the candidate's own code. A sequential paired A/B test with a bar of 0.25% accepts small gains, and a crash-safe, quota-aware loop ranks work by expected gain per hour. Users can change the objectives and state new requirements while the loop runs, and roll back any accepted item. In a campaign that is still running, on Qwen3.5-4B served by vLLM on one RTX 5090, throughput reached 16,366 tokens/s, 1.92 times the original configuration, with text loss up by 0.002 nats per token and MMLU and GSM8K accuracy within 0.25 points of the original. Most of the gain came from two changes the user entered through the same gates; in its first 7.9 hours, the loop itself added a confirmed 13.3%.

---


### 46. [Optimizing Latency and Mitigating Context Rot in Asynchronous Recursive Language Models](https://arxiv.org/abs/2612.31834)

**<font color=#1a73e8>作者：</font>** Rugved Katole, Koyun Chen, Thomas Shore  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recursive Language Models (RLMs) form a structural framework for managing long-range dependencies through recursive summarization and retrieval, yet practical deployment is limited by the latency overhead of synchronous sub-calls and degraded reasoning quality at deep recursion depths, a phenomenon we term context rot. We present Optimized RLM, which addresses both problems through two contributions: (1) an asynchronous execution framework built on a custom Python REPL that parallelizes independent sub-calls to remove sequential bottlenecks, and (2) one round of Direct Preference Optimization (DPO) trained on a curated general-preference dataset to refine the model's recursive decision-making, following the V-STaR~\cite{hosseini2024vstar} methodology. We run a 4-condition ablation study across Baseline RLM, Async-Only, V-STaR-Only, and our full Optimized RLM, evaluating on the OOLONG long-context benchmark and GSM8K as a context rot probe. Async execution cuts OOLONG p95 latency 64\% (from 919\,s to 333\,s). DPO training improves GSM8K accuracy from 50\% to 82\%, a 64\% relative gain that shows DPO prevents catastrophic forgetting of general reasoning during long-context fine-tuning, a necessary condition for context rot mitigation though not direct evidence of improved 150K-character retrieval. On OOLONG, the 7B model hits a capacity ceiling in every configuration; we treat this as a model-scale limit rather than a framework failure, and report partial-credit scores and limitations accordingly.

---


### 47. [Latent-R1: Learning Efficient Hybrid Reasoning with Discrete Latent Codes](https://arxiv.org/abs/2612.31836)

**<font color=#1a73e8>作者：</font>** Minghan Wang, Hao Yang, Ye Bai 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Chain-of-thought reasoning improves the problem-solving capabilities of large language models (LLMs) at the expense of substantial generation cost. Latent reasoning offers a promising approach to reducing this cost, yet existing methods often require specialized computational mechanisms or restrict the flexibility of reasoning representations. We propose Latent-R1, which enables LLMs to freely alternate between textual and discrete latent reasoning within standard autoregressive generation. Through a two-stage training approach, it learns compact reasoning representations and optimizes their use to balance answer correctness and generation cost. Experiments across three model scales show consistent improvements in reasoning cost-effectiveness over text-only reasoning on multiple benchmarks. Further analysis reveals distinct functional associations within the learned vocabulary and the emergence of efficient hybrid reasoning strategies. Latent-R1 translates these advantages into substantial reductions in inference latency and computational cost without requiring modifications to existing inference frameworks.

---


### 48. [Loose Bounds Move Bytes: Certifying Quantized KV Cache Reads](https://arxiv.org/abs/2612.31856)

**<font color=#1a73e8>作者：</font>** Yubo Gao, Junyan Zhang, Hong Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Quantizing the key-value (KV) cache reduces GPU memory use. A conservative runtime certificate can still force the decoder to fetch original keys and values for reads whose attention error already meets the tolerance. Our method, KeyWi, stores signed coefficients along directions selected from prefill queries. It bounds rounding and omitted components separately to obtain logit-error intervals valid for any current query in real arithmetic. In free generation on LongBench and RULER, KeyWi certifies more reads than the band-norm witness under the same quantizer and certificate. Both models restore substantially less data and finish sooner on average. Most answer scores remain close to the baseline, but both models score lower on common-word extraction at the longest RULER context. The execution gains and the quality loss illustrate what a tighter local certificate can accomplish and where answer quality must be measured separately.

---


### 49. [Reading the Plan: Multi-Horizon Future-Action Prediction from Frozen Hidden States in LLM Agents](https://arxiv.org/abs/2612.31866)

**<font color=#1a73e8>作者：</font>** Laksh Advani, Suraj Maharjan, Isha Chaturvedi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Tool-using LLM agents operate sequentially: they reason, call a tool, observe its result, and repeat. Each call blocks on execution, leaving the accelerator idle with no cheap signal about what comes next. We show that signal already exists: future tool calls are linearly decodable from a single frozen residual-stream state at roughly three-quarters model depth, a byproduct of the forward pass that commits to the current action. A 1.01M-parameter MLP reading this state predicts the tool call ($k=1,3,5$ steps ahead) at 0.09 ms per decision, requiring neither fine-tuning nor a second model copy. Across three architectures spanning a 3.4x parameter range, $k=1$ accuracy varies by under two points. Against a matched one-hot-only classifier, the hidden state adds 20 to 35 points at $k=1$, widening with horizon, ruling out current-action identity as the source. On a 110-tool benchmark, the probe matches full-corpus Markov counts overall at one step ($k=1$) but nearly doubles their accuracy on hard, low-confidence examples (0.562 versus 0.306) and surpasses them under confidence gating. It also outperforms the model's verbalized predictions by 12--30 points even under the three-shot chain-of-thought, showing that future behavior is encoded in activations but poorly accessible through self-report. On smaller vocabularies, the probe matches or beats QLoRA at a fraction of the cost. A meaningful share of an agent's future behavior is already sitting in its activations, cheaply readable for prefetching, scheduling, and monitoring.

---


### 50. [Don't Let the Agent Peek: A Plan-Locked Statistical Guard for LLM Agents That Decide A/B Tests](https://arxiv.org/abs/2612.31884)

**<font color=#1a73e8>作者：</font>** Venkata Muttineni, Maureen Gager  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents are starting to decide from experiment dashboards whether to ship the treatment of an A/B test. We simulate 630 online experiments day by day with known ground truth, in seven categories, four of them classic traps: stopping at a significant interim look, a sample ratio mismatch, a secondary metric significant by chance, and Simpson's paradox. With a plain prompt, four open LLMs (1.5-7B) shipped 45-100% of the traps, and a best-practice checklist did not fix this reliably. Three frontier models (Claude Opus 5.5, GPT-6.1, DeepSeek V4 Pro) failed differently: Opus and GPT-6.1 shipped no traps but fewer than half of the real improvements, and DeepSeek shipped 23% of the traps. We propose an experiment guard: the LLM extracts the analysis plan from the brief before seeing any numbers, and deterministic checks test the dashboard against that locked plan (sample-ratio test, segment-mix test with a stratified estimate, an O'Brien-Fleming-type boundary for daily looks, primary-metric-only shipping). Enforced, it cut false ships on traps to 0-0.6% for every model; its report raised true ships, for the frontier models from 47-49% to 92-98%. When a stakeholder told the agent to ignore the checks, small models that were only informed shipped up to 99% of traps; the enforced guard let through at most 0.6%. A two-sided rule that also certifies cleared wins for one-click confirmation brought all frontier models to 99.5% accuracy and provably ties the agent's error to the guard's. The cheapest model with the guard was as accurate as any configuration and the least expensive; a code-writing agent cost 2.7-5.6 times as much and did worse. Of the pre-registered criteria, three were not met, and we report them.

---


> [!TIP]
> 当前位于：**1-50**（第 1/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-578](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
