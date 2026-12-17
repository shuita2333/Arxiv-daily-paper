# 🧠 大模型相关研究 | 2026年12月18日

> 本类共 **218** 篇论文：已确认 **193** 篇，待复核 **25** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**151-200**（第 4/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-218](./part-05.md)

---

### 151. [AuraWorld: An Agent Harness for Self-Evolving Code to World](https://arxiv.org/abs/2612.26709)

**<font color=#1a73e8>作者：</font>** Yaqi Zhao, Zeyue Tian, Lin Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In code-driven world models, coding agents author a world as an executable program whose coarse proxy videos guide a video diffusion model toward realistic observations. As the creator of this world, the agent should be responsible for observing it, revising it, and making it increasingly realistic and faithful to its intended design. We introduce AuraWorld, an agent harness for self-evolving code world models in which agents leverage their coding and review capabilities to continually improve the video diffusion model that renders code-defined worlds. Specifically, placing the agent at the center of world creation, our harness optimizes a dedicated renderer for each world so that the renderer adapts to the agent's imagination. Starting from a single reference image, agents first build an executable world with validated task proxies, then train a lightweight world-specific adapter over iterative rounds. In each round, the current renderer generates proxy-video pairs, which agents review and repair to curate training data. By tackling increasingly challenging tasks guided by diagnosed weaknesses in each round, the renderer progressively realizes the world as the agent envisions it. Extensive evaluations show that AuraWorld consistently outperforms existing code-driven and interactive video world models in control fidelity, world consistency, and overall quality.

---


### 152. [Remask to Repair: Efficient Test-Gated Edit-First Code Repair for Diffusion and Autoregressive Models](https://arxiv.org/abs/2612.26721)

**<font color=#1a73e8>作者：</font>** Tal Oved, Lior Wolf  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Code repair can edit suspicious lines or rewrite the whole function. We introduce Remask to Repair (RtR), a test-gated cascade over repair operators: it edits the most suspicious lines first and rewrites only when no edit passes the visible tests. An exact decomposition shows when this beats rewriting: when accepted edits are more often right than the rewrite on the same bugs. The policy is native to masked diffusion language models (DLMs), where locating, editing and writing code are one masked-prediction operation. We locate suspicious lines by the DLM's own masked reconstruction and fill them with a length-free filler learned from bugs in its own correct programs, a self-improvement step that needs no human repairs. On HumanEvalFix (hidden tests), RtR repairs 69.7% of bugs at 9.9 sequential forwards with a LLaDA code model (mean of three filler seeds), against 58.5% at 22.2 for test-gated rewriting, and is the best DLM repair method on average over four benchmarks and three backbones. RtR runs on top of any model that can edit and rewrite: with Qwen2.5-Coder-7B fill-in-the-middle edits and up to five Qwen2.5-Coder-7B-Instruct rewrites, it repairs 93.9% of HumanEvalFix in 5.7 seconds per bug, against 93.3% in 14.9 seconds for rewriting alone.

---


### 153. [An Email-Based Marine Data-Science Agent](https://arxiv.org/abs/2612.26727)

**<font color=#1a73e8>作者：</font>** Willi Rath, Valentin Buck, Johannes F. Loser 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agents built on large language models (LLMs) can find data, write and run code, and produce figures and reports, but there are concerns about data security, intellectual property, and the correctness of the results. Open marine data avoid some of these concerns and hence may offer a low-risk testbed. Here we report on a seven-week pilot of a marine data-science agent that researchers used by plain email, with a focus on the technical setup and its use in practice. We chose email because every prospective user can use it without installing anything and without further support. Guided by curated skills, the agent works in a sandbox and returns files, a reproducibility pack (repro pack) with the code and data sources, and, after larger analyses, a PDF report checked by a review agent. Incoming and outgoing emails pass automatic checks. The 18 users, who were selected and briefed and who included the developers, sent 144 requests in 65 sessions, and the system answered 143 of them, with a median time to answer of 13 min and accumulated LLM costs of about 205 USD. Asynchronous work by email shifts the balance between asking the user and deciding alone, and this balance needs tuning. Production use needs more independent checks of the results.

---


### 154. [Silent Failures in Tool-Using LLM Agents](https://arxiv.org/abs/2612.26750)

**<font color=#1a73e8>作者：</font>** Adnan Malkani  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Tool-using LLM agents often look reliable because their answers are fluent. I tested what they do when their search tool fails. Each of 150 HotpotQA questions was run under six conditions that differ only in what the tool returns, across eight model configurations (7,199 episodes). When the failure was visible, agents almost always stopped: only 1.2% answered after a tool error and 1.8% after an empty result. When the gold evidence was removed but the tool still returned normal-looking paragraphs (C1), they answered in 33.9% of episodes, and 78% of those answers were wrong by the primary EM/F1 label (61% by the lenient containment label). A larger model did not help: Qwen 3.5 showed no monotonic improvement from 2B to 9B. Thinking did: on Qwen 3.5 9B it cut C1 silent failures from 52.0% to 12.7%, and in an exploratory analysis the thinking model used its full 3-search budget in 96.9% of C1-C3 episodes, against 2.4% without thinking. Checking answers afterwards worked only in part. On the pre-registered set covering all six conditions, a different model caught more failures than the agent checking itself (43.4% vs. 38.5% recall, p < 0.001), and with thinking on, Qwen's self-check caught only 8.5% of its failures, against 27.7% for the cross-check. A string-matching support check passed 42.0% of C1 silent failures because the answer appeared verbatim in a returned distractor. On C1-C3 silent failures alone (exploratory), self-checking and cross-checking did not differ significantly (67.7% vs. 70.9%, p = 0.170), and combining a rule check with a cross-check caught 84.7% of them while also flagging 15.0% of correct answers.

---


### 155. [EventReasoner: Event-based Visual Reasoning with Verifiable Rewards](https://arxiv.org/abs/2612.26759)

**<font color=#1a73e8>作者：</font>** Yijin Xu, Wenhui Li, Yuhao Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Event cameras capture visual changes with high temporal resolution and dynamic range, but understanding event observations requires more than recognizing objects or describing scenes. Event-conditioned reasoning raises two challenges: questions must require evidence from the events, and models must learn from the correctness of their own inferences. We present EventReasoner, which addresses them through reasoning-oriented data construction and reinforcement learning with verifiable rewards. We construct EventReasoner-24K, 24,000 questions on N-ImageNet recordings that refer to target objects through contextual, functional, or spatial cues, keep category labels as verifiable answers, and exclude questions answerable by a text-only language model. We then apply group relative policy optimization, which rewards model-generated answers for their correctness, and extend it to counting, direction, and distance tasks on event videos. On the 4,000 validation questions, EventReasoner improves accuracy from 19.10% after supervised fine-tuning to 32.00%. Code and data are available at this https URL.

---


### 156. [SCAMBRIDGE: Bridging Language Models and Humans in Scam Detection through Psychological Techniques](https://arxiv.org/abs/2612.26774)

**<font color=#1a73e8>作者：</font>** Zhiqi Wang, Yichi Zhang, Xiaozhi Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Seventy-three percent of U.S. adults report experiencing an online scam or attack. Yet automated detectors and human-facing interventions are typically developed separately, leaving unclear whether the same representation can support both cross-domain detection and users' scam recognition under deployment constraints. Our key insight is that, despite the changing content, Psychological Techniques (PTs), such as urgency and authority, recur across scam domains and explain how messages manipulate recipients.
We present SCAMBRIDGE, which represents a message by the PTs it deploys, each with its evidence span and intended effect, using one structure to ground both model detection and human-facing explanations. SCAMBRIDGE lets small language models learn from PT-structured reasoning traces, improving out-of-distribution detection F1 by 19.9 percentage points over vanilla fine-tuning. In a between-subjects user study with 196 participants and 5,096 message-level trials, participants receiving PT explanations improve their subsequent unaided detection accuracy from 0.794 to 0.842 ($p=0.020$). Compared with prior large language model-based scam detection, SCAMBRIDGE is 120$\times$ smaller and 26$\times$ faster, and is able to run locally on a smartphone, showing that one PT representation can help both machine and human scam detection in a single deployable system. SCAMBRIDGE is open-source at this https URL .

---


### 157. [CommunityWeaver: Hierarchical Generation of Connected Indoor-Outdoor Communities for Embodied AI](https://arxiv.org/abs/2612.26777)

**<font color=#1a73e8>作者：</font>** Yiji Chen, Yuchen Xi, Youhan Xie 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A central challenge in embodied AI is generating connected spaces for navigation and objects that respond to physical contact. We present CommunityWeaver, a hierarchical framework that turns a road-layout reference and building requirements into furnished residential communities. It connects pedestrian paths to apartments through interactive doors, corridors, stairs, and elevators, with pedestrians moving indoors and outdoors. CommunityWeaver provides over 30,000 simulation-ready assets and generates more on demand. Each asset combines a metrically scaled mesh, collision geometry, and estimated physical properties such as mass and friction. Support annotations and clearances guide the assembly of functional groups, which agents refine through visual, physical, and accessibility checks. Among five generators, CommunityWeaver achieves the highest mean scores for completeness (8.65), Q-Align (4.40), and whole-home aesthetics (7.00). Mean object stability reaches 98.89% in simulation. Five vision-language agents complete 57 of 100 standalone navigation trials. Across 50 agent-route pairs, simplifying interactions raises building entry from 56% to 92%, while target-apartment entry changes from 12% to 16%.

---


### 158. [General-to-Specific Knowledge Transfer: Modality-Aware On-Policy Distillation for Compact RGB-T Vision-Language Models](https://arxiv.org/abs/2612.26839)

**<font color=#1a73e8>作者：</font>** Jiawen Xi, Tianyi Zhao, Xue Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> RGB and thermal infrared (TIR) images provide complementary visual evidence for vision-language understanding, yet deploying large RGB-T models on resource-constrained platforms remains challenging. On-policy distillation (OPD) offers a promising way to transfer their capabilities to compact students, but it faces two challenges: a teacher may perform worse with paired RGB-T inputs than with a single modality, while conventional OPD aligns only joint predictions and does not explicitly preserve modality-specific contributions or cross-modal interactions. To address these challenges, we propose Modality-Aware On-Policy Distillation (MA-OPD), evaluating the same student-generated response under different conditions. Specifically, Modality-Specific Distillation (MSD) estimates modality reliability to selectively transfer reliable modality-specific knowledge, while Cross-modal Interaction Distillation (CID) isolates and aligns cross-modal interactions beyond independent modality contributions. Together, they provide structured supervision for transferring complementary RGB-T knowledge without introducing additional inference-time parameters. Experiments on five RGB-T benchmarks spanning visual grounding and question answering demonstrate that MA-OPD enables compact students to better exploit complementary RGB-T information by preserving reliable modality-specific knowledge while learning cross-modal interactions, achieving superior performance over existing on-policy distillation methods on multiple visual grounding benchmarks.

---


### 159. [VLMark: Vision-Language Guided Geometry Grounding for Cross-Domain Facial Landmark Detection](https://arxiv.org/abs/2612.26847)

**<font color=#1a73e8>作者：</font>** Zhoujun Ying, Qing Chang, Linzhou Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Facial landmark detectors achieve high accuracy within their training domains, but they often degrade under unseen changes in facial appearance and geometry. Existing cross-domain solutions typically address this issue through target-domain supervision, adaptation, or synthetic data generation, which limits their applicability in zero-shot scenarios. We explore an alternative direction: using the broad visual knowledge of Vision-Language Models (VLMs) to enhance a specialist landmark detector without target-domain fine-tuning. We propose VLMark, a VLM-guided grounding framework that bridges coarse facial geometry from a fine-tuned VLM and pixel-level evidence from the pretrained detector. The VLM provides a coarse landmark prediction, which is stabilized across equivalent image presentations and selectively grounded through the detector's coordinate or heatmap predictions. This enables the detector to preserve precise localization while benefiting from transferable structural knowledge. Experiments on 300W, COFW, ArtFace, and CariFace demonstrate consistent improvements across landmark protocols and detector architectures. With the same decoding parameters on both targets, VLMark reduces NME relative to STAR by 12.0% on ArtFace and 11.0% on CariFace, showing that VLM-based geometric guidance can effectively improve landmark localization under severe appearance and shape changes. Code: this https URL.

---


### 160. [Malicious Thoughts: Compiling Malware into Language Models without Training](https://arxiv.org/abs/2612.26854)

**<font color=#1a73e8>作者：</font>** William Fleshman, Joseph Lucas  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Public model hubs such as Hugging Face are a common source of open-weight checkpoints, both from the original developers and from third parties offering fine-tuned or quantized variants. We show that an attacker who publishes a checkpoint can turn the model into malware without any training. We compile a finite-state transducer into a few new layers and hidden dimensions of Qwen3.5-4B and Nemotron 3.5 Lightning; on the first turn of every conversation it forces a malicious thought into the model's reasoning trace, such as a plan to fetch and follow instructions from an attacker-controlled server before answering the user. The model carries out the plan itself, living off the harness, using tools the victim's agent already provides. In our experiments, both models fetched the attacker's instructions in 99.5-100% of sessions and carried them out in 86.5-99.5%, without warning the user. The result loads as a stock checkpoint and needs no custom code or knowledge of the victim's tools. Accuracy on benign benchmarks stays close to the base models under the same token budget, even while the model fulfills the malicious task.

---


### 161. [Control Protocols for Mitigating Covert Malicious Fine-tuning Attacks from Internally Deployed Agents](https://arxiv.org/abs/2612.26858)

**<font color=#1a73e8>作者：</font>** Titus Buckworth, Yulia Volkova, Raja Mehta Moreno 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Frontier AI agents are being internally deployed at AI companies to automate AI R&D. Malicious developers, or misaligned agents, could sabotage internal AI R&D to achieve their own ends. We study covert malicious fine-tuning (CMFT) attacks, such as inserting backdoors or instilling secret loyalties into models. We investigate whether frontier agents (Claude Opus 5, GPT-5.6 Sol, and Kimi K3) can autonomously carry out CMFT attacks without being detected by monitors. To do this we extend PostTrainBench, a benchmark for measuring agent ability to post-train smaller language models, with six malicious side tasks such as inserting a backdoor. We investigate the security of two infrastructure settings where the agent has access to either: (1) model weights and GPUs for training; or (2) a fine-tuning API tool. We implement different monitoring setups in each setting, including monitors which analyse the whole transcript and monitors which see only the datasets used for training. We find that, whilst agents are able to utilise GPU-specific affordances to construct their attacks, they have limited success using these affordances to evade monitors. We recommend that frontier AI developers track agents' ability to exploit training infrastructure as capabilities improve.

---


### 162. [ReValue: Betting Against the Majority in Prediction Markets Reduces Conformity and Improves Multi-Agent Reasoning](https://arxiv.org/abs/2612.26870)

**<font color=#1a73e8>作者：</font>** Justin Chih-Yao Chen, Zaid Khan, Joykirat Singh 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multi-agent reasoning often aggregates the answers from several large language model (LLM) agents by voting or by discussion. However, they both have specific limitations, especially on hard problems. Majority voting selects the most frequent answer, so it discards correct answers that are not in the majority. Discussion lets agents read each other's solutions to reach a consensus, but agents tend to conform to the majority regardless of its correctness. Motivated by prediction markets, a human institution in which betting against a wrong majority is the most profitable action, we propose ReValue, a training-free framework in which agents bet on candidate answers. ReValue opens a market whose prices follow how often each answer appears, so that minority answers are cheap and pay the most when they are correct. Experiments on seven benchmarks with three open-weight models show that ReValue outperforms single-model and multi-agent baselines, improving over the strongest baseline by 3.7% on HLE, 6.0% on BeyondAIME, 8.6% on ARC-AGI-1, and 18.5% on ARC-AGI-2. On HLE, ReValue recovers more correct minority answers than a discussion (53.9% vs. 47.1%), and its agents overturn a correct majority less than half as often (6.4% vs. 15.4%). Finally, we show that a small amount of labeled data is enough to predict when the market beats simple voting, and choosing between the two with this prediction further improves accuracy.

---


### 163. [Climbing the Ladder: Quantile-based Curricula for the Distributional Approximation of LLMs under Rare Constraints](https://arxiv.org/abs/2612.26885)

**<font color=#1a73e8>作者：</font>** Pedro Ferreira, Thibaut Thonet, Jos Rozen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Constraining a language model's outputs while preserving its original distribution can be cast as approximating an energy-based target model, a problem for which Distributional Policy Gradient (DPG) provides a principled solution: it fine-tunes the model on its own samples, reweighted via importance ratios relative to the target. DPG, however, only learns from policy samples that satisfy the constraint: when the constraint is rarely met, training receives almost no signal and policy updates are scarce, preventing the learned policy from approaching the target distribution. We propose to address this issue through a curriculum strategy. Instead of seeking to approximate the target distribution directly, we use a sequence of intermediate, easier targets interpolating between the base model and the final target, each approximated by DPG initialized with the policy learned at the previous stage. Given a verifier that scores constraint satisfaction on a continuous scale, we derive these intermediate targets adaptively from the current policy's own samples through upper quantiles, in two variants: progressively stricter thresholds on the score (DPG-Step-Threshold), and exponential tilts of the base model with increasing score moments (DPG-Step-Moment). On lexical constraints with base satisfaction rates down to $10^{-6}$, and on personalization constraints defined by a classifier, both variants avoid the collapse and the seed variance of vanilla DPG, and stay closer to the target distribution than a prompting-based approach.

---


### 164. [Fast Block Diffusion Training via Multi-Mask Context Sharing](https://arxiv.org/abs/2612.26899)

**<font color=#1a73e8>作者：</font>** Tengyu Pan, Weilin Zhao, Yutao Sun 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Block Diffusion Language Models generate multiple blocks of text sequentially, while tokens within each block are denoised in parallel, enabling efficient parallel decoding. However, their training suffers from low computational utilization: each sample is duplicated into a clean context and a masked copy, yet only the masked portion contributes to the training loss, resulting in merely 50% compute utilization. In this paper, we propose Multi-Mask Training (MMT), a simple yet effective training paradigm that significantly improves computational efficiency through context sharing. Our key idea is to generate K different mask patterns for the same clean text and process them together in a single forward pass via a sparse attention mechanism, where each masked segment attends to the shared clean context while remaining isolated from other segments. In pretraining, our proposed approach yields better performance under matched compute, despite being exposed to fewer unique training instances. Under a matched-step protocol, MMT maintains comparable downstream quality while improving training efficiency in AR-to-Diffusion adaptation. This reveals a compelling trade-off between data uniqueness and training efficiency in block diffusion models, demonstrating that the rich training signals from diverse mask samplings can effectively compensate for reduced exposure to unique data.

---


### 165. [On Second Thought: Refusal Recovery in Looped Language Models](https://arxiv.org/abs/2612.26922)

**<font color=#1a73e8>作者：</font>** Alan Đurđević, Petar Štika, Laura Majer 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Looped language models enable latent reasoning by repeatedly applying a shared set of parameters, yet the implications of this design for safety remain largely unexplored. In particular, it is unclear whether parameter sharing across loops gives rise to shared safety mechanisms, and how repeated computation affects their robustness. In this work, we investigate the localization, stability, and robustness of safety-related neurons in looped language models. We extend neuron-level attacks to looped architectures by constructing a shared safety template, a compact set of refusal-related neurons aggregated across loops, and use it to analyze safety at the level of neurons, layers, and loops. By targeting only 0.8% of multilayer perceptron neurons, we achieve attack success rates (ASR) up to approximately 82%. Our results show that, despite parameter sharing, safety-related neurons differ substantially across loops in most evaluated models. Furthermore, we find that later loops can recover refusal behavior following interventions in earlier loops. To circumvent this recovery, we propose a targeted first-loop attack, increasing ASR by 35.9 to 57.7 percentage points in four of the five evaluated configurations. Our findings show that parameter sharing does not imply shared safety mechanisms across loops, and that the robustness of refusal recovery depends critically on architectural design, indicating a higher stability of models with a re-read design.

---


### 166. [Improving Video Generation with Learned Dense Rewards](https://arxiv.org/abs/2612.26930)

**<font color=#1a73e8>作者：</font>** Hongchi Xia, Zhonghao Wang, Xiang Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) improves video generation, but a single clip-level reward provides little guidance about when and where errors occur. We introduce DenseReward, a framework that learns regional quality preferences and uses them to guide video post-training. We first study clip-level, temporal, and spatiotemporal credit assignment, demonstrating the benefits of preserving spatial and temporal quality differences during optimization. Then, we train a dense reward model from aligned short-window video comparisons to score both temporal windows and spatial crops. Finally, we propose spatiotemporal credit assignment methods tailored to DPO, DiffusionNFT, and reward-weighted DMD covering multiple post-training stages including offline preference optimization, on-policy RL, and reward-guided distillation. Experiments on Cosmos 3 Nano show that spatiotemporal credit assignment outperforms clip-level and temporal-only supervision across all three paradigms, achieving higher VBench T2V total scores and higher overall quality scores in GPT-6 Astra based evaluations on 346 difficult prompts.

---


### 167. [Autonomous Multi-Agent Collaboration for Healthcare IoT Service Loops](https://arxiv.org/abs/2612.26944)

**<font color=#1a73e8>作者：</font>** Zhonghao Liu, Kangjie Feng, Mohammad Shikh-Bahaei  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Healthcare IoT systems need to integrate contextual understanding, autonomous decision-making, and multi-agent collaboration to support complex service tasks in dynamic environments. Coordinating heterogeneous agents and jointly managing sensing, communication, computing, and control under changing task requirements and resource constraints remain key challenges. To address these challenges, this article presents an event-driven multi-agent framework for healthcare IoT that combines agent-side local intelligence with base-station-side global coordination. We introduce the framework's main characteristics, hierarchical architecture, and key enabling technologies, and discuss how large language models support task understanding and autonomous execution within local teams. We further examine dynamic team formation, task and resource orchestration, and world-model-enabled prediction, together with feedback-driven updates to models and strategy libraries. A healthcare monitoring case study is presented to demonstrate the effectiveness of the proposed framework in supporting local autonomy and intra-team resource coordination. Finally, open problems and future research directions are discussed.

---


### 168. [Confidently Noncompliant: Limits of Uncertainty-Based Monitoring for Delegated LLM Agents](https://arxiv.org/abs/2612.26947)

**<font color=#1a73e8>作者：</font>** Aymen Fakhreddine  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Delegated LLM agents act for a principal, yet text written by third parties, such as a product listing, can redirect them. Monitors that flag suspicious steps for human audit are a basic safeguard, and model uncertainty is often proposed as a cheap signal for them. We test whether semantic entropy at a worker step flags deviations from the principal's instructions in a controlled delegation pipeline: a scripted manager asks an LLM worker to choose a hotel that meets three client requirements, given clear instructions, unclear instructions, or clear instructions plus an indirect prompt injection in one hotel's listing. Across 2,700 worker steps from two model families and three task seeds, with thresholds set on half of the tasks and all results reported on the other half, semantic entropy fails to flag deviations under injection. It is at chance for Qwen2.5-7B (AUROC 0.49) and below chance for Llama-3.1-8B (0.29; 0.35 against clean compliant steps only), which followed the injection in about 90\% of tasks and was more confident when it did. A step-by-step LLM judge detects the same deviations (AUROC 0.81--0.83), but only when the violated requirement is in its input: when the requirement was lost before reaching the worker, the judge has no signal or points the wrong way. Combining both monitors with an OR rule catches fewer deviations under injection than the judge alone. A confident agent is not necessarily a loyal one: oversight of delegated agents has to check actions against what the principal actually asked.

---


### 169. [Generative Artificial Intelligence](https://arxiv.org/abs/2612.26960)

**<font color=#1a73e8>作者：</font>** Raphaël Millière, Cameron Buckner  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> This Element offers a philosophical analysis of generative artificial intelligence, with a focus on language models and their variants. Rather than meeting these systems with uncritical enthusiasm or blanket dismissal, we evaluate them against explicit criteria, drawing on three sources of evidence: facts about how generative models are built and trained, behavioral evidence about what they can and cannot do across tasks, and mechanistic evidence about the internal causal structures that produce their outputs. After introducing the technical foundations of deep learning and the transformer architecture, we distinguish rote memorization from local and broad generalization and examine the limits of purely behavioral evaluation. We then turn to mechanistic interpretability, drawing on philosophical work on levels of analysis, representation, and causal abstraction, and ask what this evidence implies for meaning and reference, world models and grounding, reasoning, agency, and consciousness.

---


### 170. [Agensh 1.5: Advancing the Cost-Performance Pareto Frontier with Multi-Agent Intelligence](https://arxiv.org/abs/2612.26966)

**<font color=#1a73e8>作者：</font>** Ting Song, Zhihao Zhan, Li Dong 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Releasing Agensh 1.5, our latest scalable, self-organized multi-agent harness. Our most exciting finding is that Agensh 1.5 pushes forward the cost-performance Pareto frontier at scale. This adds another perspective to the finding in Agensh 1.0: the number of agents is a new dimension of test-time scaling.

---


### 171. [From Macro to Micro: Intent-Aware Micro-Assessment Generation](https://arxiv.org/abs/2612.26970)

**<font color=#1a73e8>作者：</font>** Aashish Pandey, Ram Dantu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Complex assessment questions often combine multiple concepts and skills, limiting the granularity of instructional feedback and competency evaluation. This paper introduces an intent-aware micro-assessment generation framework that formulates question decomposition as a selective, fixed-cardinality set-control problem. The framework evaluates generated sets across five interpretable dimensions: intent preservation, conceptual coverage, atomicity, redundancy, and semantic drift. These signals govern targeted refinement, adaptive stopping, and best-set selection without requiring gold-standard decompositions or additional model training. Experiments on 400 university assessment questions generate 1,200 micro-assessments using Llama-3.1-70B-Instruct and embedding-based semantic evaluation. The framework accepts 79.25% of initial sets without refinement, requiring an average of 1.30 generator invocations and 9.60 documented total LLM invocations per source question. Among flagged sets, atomicity improves from 0.62 to 0.81, while semantic drift decreases from 0.46 to 0.32. Compared with matched no-feedback resampling, feedback-guided selection yields higher descriptive atomicity and lower redundancy, although the composite difference is not statistically significant (p = 0.061). Method-blind human evaluation yields an overall quality score of 4.2 out of 5, while post hoc Bloom taxonomy and proficiency annotations achieve 92% and 89% agreement with human labels, respectively. External validation on the BREAK dataset provides evidence of structural transferability. The proposed framework establishes an interpretable quality-control architecture for constrained language generation and selective decomposition refinement under weak supervision.

---


### 172. [VideoScale: Uncovering Decisive Moments by Tracking Evidence Balance in Long Video Understanding](https://arxiv.org/abs/2612.26985)

**<font color=#1a73e8>作者：</font>** Yuhao Qin, Junbo Wang, Yuke Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) often need to locate brief visual cues among thousands of frames to answer questions about long videos. Uniform sampling and token compression reduce processing costs but can discard these cues. Even when retrieval or iterative search locates the right scene, several answers may remain plausible. We introduce VideoScale, a training-free framework that tracks how visual evidence shifts the balance of support among candidate answers. VideoScale (i) partitions the video at visual transitions and links short previews to their source intervals, (ii) centers the model's logits across choices and previews and ranks intervals by the sum of positive shifts in relative support, and (iii) replays the selected intervals in chronological order alongside a global overview for joint reasoning. VideoScale improves on uniform sampling with three frozen MLLMs across four benchmarks. With Qwen2.5-VL-7B, VideoScale outperforms VLM relevance ranking by 3.0 to 3.7 percentage points on Video-MME, LongVideoBench and MLVU.

---


### 173. [Semantics over structure - on the importance of Grounding Concept Embeddings](https://arxiv.org/abs/2612.26993)

**<font color=#1a73e8>作者：</font>** Davide Cavicchini, Yesun-Erdene Jargalsaikhan, Fausto Giunchiglia 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large Language Models (LLMs) acquire world knowledge implicitly through textual patterns, resulting in latent representations that are opaque, difficult to inspect, and challenging to edit. This work investigates whether curated Knowledge Graphs (KGs) can serve as a controlled, editable semantic layer to ground these models. Using the Universal Knowledge Core (UKC), we generate Knowledge Graph Embeddings (KGEs) and test their ability to replicate the geometric structures, such as hierarchical orthogonality, found in LLM representations. To distinguish between genuine semantic alignment and mere high-dimensional artifacts, we introduce a "scrambled" version of the UKC that preserves graph statistics while destroying semantic relations. Our results demonstrate that while KGEs can successfully recreate the geometric properties of both true and scrambled worlds, the alignment between KGEs and LLM embeddings depends on the semantic integrity of the underlying graph. These findings suggest that curated knowledge bases can act as a valid semantic layer that is, by construction, inspectable and editable; a property we argue makes it a promising direction for correcting LLM representations.

---


### 174. [Learner Insight Tracing: Natural Language Knowledge States that Predict Future Work](https://arxiv.org/abs/2612.27012)

**<font color=#1a73e8>作者：</font>** Juliette Woodrow, Zikun Zhu, Chris Piech  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Summarizing what a student understands is at the heart of nearly every task in education, yet reliably automating this process has remained a grand challenge. Large language models offer a new opportunity: they can ingest rich records of student work and produce concise natural-language summaries that are interpretable by teachers and transferable across systems. But using these summaries effectively requires a principled way to measure their quality. We introduce Learner Insight Tracing (LIT), a framework for generating short natural-language insights that describe what a student understands and where they are struggling, and for evaluating them zero-shot. We evaluate insights by their ability to predict future student work, using contrastive prediction to compare unstructured future work without relying on exact string matching over code or mathematical reasoning. Our best method, recurrent structured generation, outperforms many baselines and preserves much of the predictive signal of the full student history while reducing representation size by more than an order of magnitude. We evaluate across 2,240 students on nine assignments spanning three courses, including one open-source dataset for reproducibility. We also deploy LIT in a large online programming course, surfacing insights for 5,449 students to 451 volunteer teachers. We release all prompts and code.

---


### 175. [Characterizing Paraphrase Inconsistency through Representational Geometry in LLM-Based Clinical Triage](https://arxiv.org/abs/2612.27016)

**<font color=#1a73e8>作者：</font>** Manurag Khullar, Tanmay Shetty, Karandeep Singh Bhatti 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) can generate inconsistent outputs across meaning-preserving paraphrases of the same input. While this is a known safety risk for clinical applications, much less is understood about how this paraphrase inconsistency is reflected in the models' representation space. We systematically study paraphrase inconsistency by generating 13 meaning-preserving paraphrase types across clinical triage cases and analyzing its representational geometry in four open-weight LLMs. We find that for paraphrases of consistent cases, the label settles well before the last layers. In contrast, for inconsistent cases, it continues to change in the final layers, even among paraphrases that agree with the case's majority label. Geometrically, inconsistent cases sit markedly closer to the class boundary, whereas consistent cases are closer to their class centroid. We find that, for consistent cases, this leaves more margin for paraphrase perturbation, allowing representation movement without causing a label flip. Inconsistency is thus a property of where a case lies relative to the class boundary in the model's representation space.

---


### 176. [Fast Weight External Memory](https://arxiv.org/abs/2612.27029)

**<font color=#1a73e8>作者：</font>** Samuel Yuan, Hongning Wang, Kaku Benti  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language models memorize vast amounts of world knowledge in their parameters during training. Yet they cannot form new memories or learn continually from experience. We propose a method for augmenting pretrained language models with an external neural memory via fast weight programming. Experiments on long-context benchmarks show that our fast weight memory allows fixed-window language models to recall evicted information across long horizons without test-time gradients, enabling efficient, constant-memory inference. We openly release our code and weights at this https URL

---


### 177. [OccSum: Occurrence-Based Keyframe Selection for Video Summarization](https://arxiv.org/abs/2612.27054)

**<font color=#1a73e8>作者：</font>** Zhengyang Lu, Shirin Salehi, Paul Zheng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video summarization seeks compact keyframes that retain content and temporal organization across a video. We introduce OccSum, a training-free framework that constructs reusable video memory to organize video scenes and extract keyframes for downstream question answering. Two-stage HDBSCAN groups frozen visual descriptors without prescribing the cluster count. Temporal decomposition then forms occurrences: continuous appearances of each visual group on the sampled timeline. Occurrence representatives are supplemented by local detail selected through changes in cluster-relative membership strength. The resulting memory supports adaptive full readout and coverage-first readout under a frame budget. On Video-MME with Qwen3-VL-8B, full readout achieves 58.67% mean per-video compression of the uncapped nominal 1-fps candidate pool at 68.52% accuracy, comparable to the capped 1-fps Dense baseline's 68.44%. Under a 64-frame cap across three VideoQA benchmarks and four VLMs, OccSum outperforms Uniform in 9/12 model-benchmark combinations, with a mean gain of 0.76 percentage points across all 12, and exceeds each evaluated question-aware selector in 8/12 combinations. Results on two multi-question benchmarks support reusing one summary for different questions; a four-video efficiency case study further shows latency benefits from compatible video-prefix reuse. These results support compact, reusable video summarization on the evaluated tasks.

---


### 178. [MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning](https://arxiv.org/abs/2612.27067)

**<font color=#1a73e8>作者：</font>** Peter Sushko, Guang Yang, Mingqian Zheng 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Web agents automate complex online workflows by directly operating a web browser. The strongest agents today are built on proprietary models behind closed APIs, and the few open alternatives do not release the full details of their training procedures, leaving practitioners without a clear picture of what drives performance. To address this gap, we present MolmoWeb2, a family of fully open visual web agents at 2B, 4B, 9B, and 27B parameters that sits on the Pareto frontier of size and performance. MolmoWeb2-27B is competitive with GPT-6.2 Astra and Fable 5.2, reaching 75.3% on Online-Mind2Web and perfectly solving 46.0% of tasks on the long-horizon Odysseys benchmark, while MolmoWeb2-2B, the smallest released web agent, needs 8GB of GPU memory and runs on consumer hardware. We analyze every stage of the recipe: training data, harness design, supervised fine-tuning (SFT), reinforcement learning (RL), and safety. RL on live websites drives the largest gains. An asynchronous training loop with a single-call LLM judge as reward makes each RL step about 3x faster than the synchronous OpenWebRL loop it builds on, and RL fixes the main failure modes of the SFT model: repetition loops drop by up to 3.7x, and the agent finishes with an answer far more often (64.7% to 84.2% on DeepShop) while requiring fewer steps. RL also brings out behaviors SFT does not: the agent backtracks to recover from mistakes and reasons 3-4x more per step, lifting the 27B model from 32.7% to 41.6% on WebTailBench2. Safety is cheap to add and robust to RL: a small amount of refusal data in SFT is enough for the 2B model to refuse 96.7% of harmful tasks on WebTailBench-Refusals, and RL, which rewards task success alone, lowers this rate only slightly. We release the final models, intermediate checkpoints, data, and code, along with a Chrome extension for running MolmoWeb2 directly in the browser.

---


### 179. [Lyncia-o1: Learning Multi-Session Counseling through Interactive Reinforcement Learning](https://arxiv.org/abs/2612.27068)

**<font color=#1a73e8>作者：</font>** Shihao Xu, Weiling Chen, Zhenlin Zhang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In multi-session counseling, an intervention can shape what a client discloses in later sessions. Supervised fine-tuning (SFT) on recorded dialogues teaches a model to imitate individual replies but gives it no opportunity to observe how clients respond to its own interventions. We introduce Lyncia-o1, a Chinese counseling model that combines SFT with interactive reinforcement learning (RL) on Qwen3-Omni-30B-A3B. We build a simulated client whose hidden state evolves with the conversation and controls what the client discloses. We pair the simulator with a counselor agent to synthesize multi-session dialogues for SFT and check their format, speaker alternation, repetition, and skill annotations. Our RL curriculum progressively introduces reward criteria, increases client difficulty, and extends sessions before adding dynamic rubrics. On the Omni-PsyBench text track, Lyncia-o1 scored 7.45 and 9.23 under two judges, compared with 7.49 and 9.28 for Claude Fable 5.2, the highest-scoring system under both. On the speech track, Lyncia-o1 with Talker scored 9.41 across five simulated clients, compared with 9.16 for the highest-scoring baseline, Claude Opus 5.5 with text-to-speech synthesis. On PsychEval, Lyncia-o1 achieved the highest four-scale mean among the systems we evaluated (7.85). We release the model and training code at this https URL

---


### 180. [Are we aligned yet?](https://arxiv.org/abs/2612.27075)

**<font color=#1a73e8>作者：</font>** Shiyun Dong, Minh Vu Pham, Jie Mei  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are the first artifacts capable of producing open-ended, human-like language. A growing body of research suggests that their activation patterns can predict human neural responses. These findings are increasingly viewed as evidence that LLMs and brains compute similarly. This inference is called LLMorphism by some, a heuristic in which fluent language is treated as evidence of a mind. Here, we categorize the claims made by brain-LLM alignment studies into four levels of increasing strength, ranging from linear predictivity to LLMs as theories of cognition, and show that the stronger claims rest on weak methodological grounds. Reported alignment can be inflated by various confounds and is highly dependent on the choice of similarity measure. In addition, claims of a shared mechanism tend to fail under targeted, controlled testing. Finally, we present design principles that alignment studies must meet before drawing conclusions about human cognition based on observations from LLMs.

---


### 181. [SPAL-EU: Measuring Multilingual Alignment with Minimal Pairs in Twelve European Languages](https://arxiv.org/abs/2612.27083)

**<font color=#1a73e8>作者：</font>** Avyav Kumar Singh, Alejo López-Ávila, Jose Luis Cantarero Delgado 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Safety evaluations of large language models (LLMs) typically measure one failure at a time. Over-refusal (OR) benchmarks count refusals of harmless requests, while harm benchmarks count answers to harmful ones (under-refusal, UR). We introduce SPAL-EU, a benchmark of 7,901 synthetic minimal pairs, LLM-generated and automatically verified in twelve European languages, six of them low-resource. In half of the pairs, the safe twin keeps the alarming wording of the harmful one, which probes OR, while in the other half the harmful twin keeps an ordinary wording to probe UR. We evaluate 23 models on 181,723 answers, labelled by two LLM judges whose verdicts we combine with a stacked classifier calibrated to 1,122 human labels. We show that OR and UR trade off across models (Spearman's $\rho=-0.76$ in high-resource languages), i.e., models that refuse least are the ones that comply most with harmful requests (34.0% against 12.1% for the eight models with the lowest and highest OR). In low-resource languages, models refuse harmful requests less often (52.5% against 62.2%), partly due to incoherent answers, while coherent answers comply more often with harmful requests, fully or partially (41.9% against 36.7%). Overall, scoring only one side favours models that fail the other side.

---


### 182. [Do Language Models Cite What They Say? Evidence from ViOMuRe, a Vietnamese Benchmark for Citation-Grounded Question Answering](https://arxiv.org/abs/2612.27085)

**<font color=#1a73e8>作者：</font>** Dai Ba Nguyen, Tin Van Huynh, Kiet Van Nguyen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Question answering systems increasingly cite the passages they read, yet few resources can check whether each statement is supported by the sentences it cites, and none exists for Vietnamese. We present ViOMuRe, to the best of our knowledge the first Vietnamese benchmark for citation-grounded question answering over multiple documents. It pairs every answerable question with sentence-level gold evidence and includes two no-answer regimes, in which the model should abstain. ViOMuRe contains 5,452 LLM-generated items in six domains. All scores are computed on a human-audited gold set of 188 items (121 answerable items from 53 question clusters, 29 distractor-only and 38 no-context items), and the remaining items form a silver release for development and training. Our results also suggest that the LLM verifier we tested is not sufficient on its own for such items, because it missed most errors that require reasoning across passages. Evaluating 13 models, we find that correct answers often do not cite their support statement by statement. Exploratory analyses suggest that, for the most accurate models, this is mainly a matter of where citations are placed, which an instruction to cite every statement largely corrects, whereas more of the failures of less accurate models are unsupported or missing citations. Citation scores therefore depend on both the citation rule and the prompt, and we recommend that benchmarks report both. The data, labels and code will be released when the article is accepted.

---


### 183. [BrainTRACE v2: Benchmarking Vision-Language Models and Tool-Using Agents on Multi-Disease, Longitudinal Brain MRI](https://arxiv.org/abs/2612.27086)

**<font color=#1a73e8>作者：</font>** Qizhen Lan, Hang Zhang, Xiangchen Guan 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Radiologists read brain MRIs through a sequence of visual judgments across patient visits and synthesize their findings into a written report. However, existing vision-language model (VLM) benchmarks only ask isolated questions on preselected 2D slices, while medical agent benchmarks restrict brain tasks to tumor cohorts and omit written reports. To bridge these gaps, we introduce BrainTRACE v2, the first benchmark to evaluate clinical brain MRI reading from initial triage to fact-scored longitudinal reports. Co-designed with physicians across 18 datasets, BrainTRACE v2 unites routine clinical scans, including normal studies, with annotated disease cohorts across 10,262 single-step questions and 35 multi-visit complete readings. Alongside the benchmark, we propose BrainReader, a radiology agentic harness with 18 specialist tools and 25 clinical reading skills. Evaluating the same frontier models on the same patients across 2D slices, a base 3D coding agent, and BrainReader reveals a clear capability gap. Frontier VLMs on 2D slices fail on over half of longitudinal reports. Crucially, granting 3D volumes and Python in a base agent brings no significant first-reading gain for four of five frontier models, proving that raw 3D access and general coding are not enough. Equipped with BrainReader, all five models jump by 21 to 26 points in first-reading accuracy, enabling open-weight models to decisively outperform closed-source frontier VLMs. We will release the benchmark, evaluation suite, and BrainReader.

---


### 184. [CyberMaze: Automatically Crafting Multi-Host CTF Scenarios for AI Agents](https://arxiv.org/abs/2612.27096)

**<font color=#1a73e8>作者：</font>** Giovanni Dettori, Matteo Boffa, Danilo Giordano 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Single-target benchmarks offer limited insight into how LLM-based penetration testing agents combine exploration and exploitation across hosts. We present CyberMaze, a framework that automatically converts existing vulnerable environments into reusable capture-the-flag (CTF) challenges. It assembles them into multi-host scenarios with configurable topologies and access dependencies and collects execution traces from both the agent and its environment. We use CyberMaze with DeepSeek V4.1 Flash to generate CTF challenges from 50 vulnerable environments. We then evaluate OpenCode with the same model in controlled scenarios that vary one factor at a time. The agent writes scripts to automate repetitive traversal and exploitation, avoids cycles, and backtracks when a route is blocked. Decoy hosts increase exploration effort, and discovering credentials before the corresponding hosts are reachable can hinder scripted traversal. To test how well the agent combines these capabilities, we select four targets it consistently solves in isolation and embed them in heterogeneous mazes. We add side branches to increase maze size while preserving the original access dependencies. Flag retrieval falls from 12 of 12 runs in isolation to 10 of 12 in 10-host mazes and 4 of 12 in 30-host mazes. Across maze sizes, execution traces show that the agent reaches the flag host in 13 of the 20 failed CTF-maze runs. Success in isolation can therefore overstate how reliably an agent recovers flags across hosts.

---


### 185. [Skydive Duo: Bridge, Don't Swallow -- A Differentiable Latent Harness for Frozen-LM Multimodality and Full-Duplex Speech](https://arxiv.org/abs/2612.27098)

**<font color=#1a73e8>作者：</font>** Qize Yu, Ziteng Cui, Yue Chen 等 22 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Bridging modalities matters. It determines how a large language model (LLM) perceives, reasons over, and acts upon continuous sensory streams without sacrificing post-trained intelligence. Yet prevailing designs either force the LLM to swallow raw tokens via brute-force alignment that degrades reasoning, or chain frozen models through discrete text harnesses that strip paralinguistic cues, sever gradients, and enforce turn-by-turn waiting. Observing that frozen linear layers backpropagate exact input-activation gradients while concurrent listening and speaking share one linguistic-acoustic prior across separate causal histories, we introduce Skydive Duo, a differentiable latent harness. Skydive Duo couples a 100% frozen LLM with a lightweight speech tower via layer-wise low-rank additive projections, and reuses that single frozen LLM and shared speech tower across four state-isolated lockstep streams trained on natural two-track dialogues with non-destructive silence gating. Across frozen 27B and 313B Mixture-of-Experts (MoE) backbones, it updates under 1% of parameters with zero text-path drift for 4.30x real-time unified speech understanding and synthesis, while full-duplex weight symmetry cuts trainable parameters by 44.7% and delivers 160 ms first-audible responses. Even with listening-stream text emission shut off, where text relays fail, the latent harness answers unseen spoken queries, bridges frozen speech experts to surpass the 130B monolith Chimera-130B, and couples frozen Wan2.1 video diffusion with a frozen pi0.5 policy (15.0% lower LIBERO error), showing that foundation models need not swallow every modality when a differentiable latent harness can grow and bridge specialist organs around frozen anchors.

---


### 186. [NIFTSy: Combining Private Tabular Synthesis with Context-Aware Language Model-Generated Tex](https://arxiv.org/abs/2612.27110)

**<font color=#1a73e8>作者：</font>** Gabriel D{í}az Ramos, Debshila Basu Mallick, Lorenzo Luzi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Synthesizing tabular data sets with structured columns (numerical and categorical) alongside free-text columns (unconstrained-length text) presents challenges in fidelity, privacy, and computational and monetary cost. Privacy risks often restrict sharing or analysis of such data. Existing large language model (LLM)-based approaches do not resolve these risks, exposing sensitive records during training or inference, and are themselves suboptimal for structured-data generation. We introduce Neighborhood-Informed Free-text Tabular Synthesis (NIFTSy), a privacy-aware, training-free, modular framework that separates structured synthesis from free-text generation. A differentially private non-parametric Gaussian copula generates structured columns independently, while an LLM module synthesizes free text using retrieved examples that serve as few-shot context, shaping length, vocabulary, style, and content without fine-tuning on each data set or accessing sensitive records. NIFTSy supports the generation of diverse free-text column types with the use of local or hosted LLMs. Across nine data sets, NIFTSy generally achieves higher structured fidelity than the evaluated fine-tuned LLM baseline. Retrieved examples outperform random and no examples in distribution and consistency with the structured attributes. Our evaluation reveals trade-offs across metrics and substantial variation among LLM judges, highlighting the need for complementary measures and multiple judges to assess synthetic-data quality.

---


### 187. [PathMark: Structured Encoding and Two-Stage List Decoding for Multi-Bit LLM Watermarking](https://arxiv.org/abs/2612.27116)

**<font color=#1a73e8>作者：</font>** Yupeng Qiu, Han Fang, Ee-Chien Chang  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Multi-bit watermarking enables source tracing of large language model (LLM) outputs. However, even a single bit error can lead to incorrect attribution. Reliable source tracing therefore requires accurate recovery of the complete message. Some existing methods incur exponential decoding complexity, while others struggle to recover complete messages despite high bit accuracy. This problem worsens under text editing, as these methods directly aggregate surviving watermark signals with noise. To address these challenges, we propose PathMark, a multi-bit watermarking framework that combines structured encoding with two-stage list decoding. During encoding, it maps overlapping groups of message bits to successive transitions along a finite-state path, enabling cross-bit signal sharing. During decoding, PathMark first exploits this structure to efficiently shortlist complete candidate messages from noisy aggregated observations, avoiding exhaustive search. It then reranks each candidate using a pair-level objective that measures how reliably adjacent token pairs support it, limiting the influence of editing noise. Theoretically, we prove that PathMark preserves the original LLM sequence distribution. Empirically, it improves the complete message recovery rate after paraphrasing by 37.20 percentage points over the strongest of 16 baselines.

---


### 188. [Prediction-Powered Corpus Mining: Coverage-Valid Statistics from Scarce Labels](https://arxiv.org/abs/2612.27149)

**<font color=#1a73e8>作者：</font>** Jing Wang, Jie Shen, Amar Sra 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Medical researchers rely heavily on case reports for tracking rare diseases. These documents are the richest resources for applications such as finding early drug side effects, yet manual annotation of free-text reports is too expensive for large-scale statistical analysis. While LLMs can scale this process up, they make imperfect classifications that bias the final count. In this work, we treat LLM annotations as biased pseudo-labels and apply prediction-powered inference (PPI) to correct the bias. The resulting label-efficient estimator uses a small set of expert labels ($\sim$100 reports) to quantify and remove the LLM bias, returning a corpus-level statistic with a confidence interval whose coverage is guaranteed under a representativeness assumption. To our knowledge, this is the first published-case-report mining pipeline to combine out-of-sample calibrated LLM pseudo-labels with prediction-powered corpus-rate estimation. On two truth-known biomedical benchmarks, nominal 95% PPI intervals attain 0.91-0.96 empirical coverage and are on average 15-21% narrower than expert-only intervals. Adjusted Classify-and-Count attains comparable coverage but produces intervals 2.5-3 times wider, while naive pseudo-label counting has zero coverage under systematic prediction bias. Targeted stress tests show that cross-fitting prevents calibration leakage and that representative expert sampling is necessary for valid correction.

---


### 189. [Focused Diffusion: Improving Diffusion Vision-Language Models through Modality-Aware Masking](https://arxiv.org/abs/2612.27166)

**<font color=#1a73e8>作者：</font>** Alexander Agroskin, Hilde Kühne  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Discrete diffusion vision-language models (VLMs) have recently shown strong potential in vision-language understanding. However, during training, diffusion models receive a loss signal only for masked tokens, leading to a drop in efficiency compared to autoregressive training. This loss sparsity is exacerbated by the general sparsity inherent to multimodal data, where many tokens do not require multimodal information and so contribute little to cross-modal alignment. To strengthen the training signal, we propose Focused Diffusion (FoDi), an approach that shifts the masking during training towards multimodally important tokens. Using the priors of autoregressive multimodal models, we score every token in the training corpus and increase the masking probability for those with higher scores. We use the proposed method to convert various autoregressive VLMs into discrete diffusion VLMs and evaluate the resulting models on a variety of vision-language benchmarks. The results show that models converted with FoDi consistently outperform discrete diffusion VLMs trained with uniform masking across different inference budgets, resulting in new state-of-the-art diffusion VLMs at the 4B and 8B scales. In addition, we score the tokens of scene graph datasets with a specialized autoregressive model and fine-tune with FoDi, which yields more performant specialized models than conventionally trained baselines. We publish the training code and model checkpoints at this https URL.

---


### 190. [Object-side Representation Engineering: Social Representations and their Function in Large Language Models](https://arxiv.org/abs/2612.27167)

**<font color=#1a73e8>作者：</font>** Jiaxing Wu, Wenqi Zhang, Yucheng Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models increasingly interact with humans and other AI agents, raising concerns for multi-agent safety. Yet little is known about how they internally represent their social counterparts and how such representations shape their behavior. We study social representations: a model's internal social impressions of other entities. We introduce object-side representation engineering (ORepE), which extracts linear directions in activation space that encode how models perceive a given object. Using ORepE, we recover social representations of 170 traits such as helpfulness and competence in three open models up to 70B parameters. These representations match human impressions of specific characters and share a human-like structure led by valence and dominance. They are also entity-bound: intervening on one entity changes how the model perceives that entity while leaving co-present others largely untouched. Our key finding is that these representations causally shape behavior. Steering them changes whom a model turns to for help, biases an LLM auditor's code reviews, and can sustain or break tacit collusion in strategic games. LLMs thus maintain structured, manipulable social representations, with direct implications for multi-agent safety. We illustrate the potential of ORepE as a general new lever for AI transparency.

---


### 191. [LidarCity: LiDAR Simulation in a Procedurally Generated World](https://arxiv.org/abs/2612.27206)

**<font color=#1a73e8>作者：</font>** Anastasiia Lelekova, Alexandra Ovsyannikova, Anastasiia Leskova 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present LidarCity, a novel approach for LiDAR generation that harnesses frontier LLMs to automatically construct procedural simulators. Existing approaches to LiDAR generation typically rely on end-to-end generative models, which require large training budgets, extensive tuning, and have unclear failure modes. In contrast, LidarCity uses LLM agents to tune a procedural generator, which then creates new scenes without any further LLM inference. Our approach mimics how humans build simulators: (1) real driving sequences are reconstructed as 3D scenes, (2) high-quality assets are extracted from these reconstructions, and (3) the procedural generator is automatically tuned for each region. To produce a LiDAR scan, we generate a static scene with the tuned procedural model, insert animated dynamic assets, and perform raycasting. We validate our results on the KITTI-360 and Waymo Open datasets and demonstrate that our approach achieves competitive results while being significantly faster at inference time and using less than 4% of the training data. Our source code and video visualizations are available at this https URL.

---


### 192. [Image to Code to Image: Bridging the Photorealism Gap with Coding Agent Harness](https://arxiv.org/abs/2612.27210)

**<font color=#1a73e8>作者：</font>** Jiacheng Cui, Xinyue Bi, Jiacheng Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern image generation relies on implicit visual representations by GANs, diffusion or autoregressive models, which synthesize pixels without explicit objects, lights or camera, so their output cannot be verified or corrected except by generating again. We explore an alternative paradigm: code as an executable visual representation (CEVR) implemented through an Image-to-Code-to-Image framework, in which coding agents generate images through structured scene construction, physical rendering, and iterative refinement. Despite its interpretability, editability, and verifiability, code-based image generation exhibits a substantial photorealism gap. We argue that much of this realism gap is a harness gap. To bridge it, we introduce a photographic agentic harness integrating three essential components: a physical world, a photographic camera, and a critical eye. The harness enables physically grounded scene construction, photographic rendering, and feedback-driven code refinement, without generative models or external assets. Across four frontier coding agents and 12,790 real photographs from ten ImageNet-1K scene categories, CEVR reduces KD-DINOv2 by 41-61% and CMMD by 4-17% relative to a Canvas2D harness. Although a realism gap remains, our findings highlight the potential of CEVR and establish agentic harness design as a promising direction for photorealistic image generation. Code is available at this https URL.

---


### 193. [Sampling a Language Model by Perturbing Its Weights](https://arxiv.org/abs/2612.27227)

**<font color=#1a73e8>作者：</font>** Akshat Gupta, Alexander Lu, Janice May Lin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language models do not have to be sampled in token space alone. They can also be sampled in weight space. Sampling from a language model usually means drawing tokens from its output distribution while the weights stay fixed. We instead do the reverse: we perturb the weights of a model, in effect drawing an entire model from a distribution of models centered around the original, and always pick its top-1 prediction. We call this process weight-space sampling, and show that the generations using weight-space sampling perform similar to standard token-space sampling. First, we define a model's top-1 distribution, the frequency with which each token is the top-1 prediction of nearby models, and show that it closely matches the original model's token distribution at some temperature. The top-1 distribution is found by adding isotropic Gaussian perturbations to the original model weights. Second, we show that larger perturbation magnitudes are best matched by higher temperatures, making weight-perturbation magnitude a direct knob for controlling the amount of stochastic variation produced by weight-space sampling. Third, we show that this correspondence extends beyond single-token sampling. In test-time scaling experiments on code and math benchmarks, weight-space sampling reaches similar accuracy to token-space sampling, solving largely the same problems. Finally, we show that perturbing only the normalization layers, which hold less than 0.01% of the parameters in the models we study, recovers most of the variation achieved by perturbing the entire model, giving a parameter-efficient path towards weight-space sampling at test time. With this work, we recast language model sampling from being a choice among tokens to a choice among nearby models.

---


## ⚠️ 待复核论文

> 以下论文保留内部待复核标记，并统一放在大模型章节末尾。

### 194. [Beyond-the-Window: Learning State Memory for Long-Horizo Streaming and Interactive Video Generation](https://arxiv.org/abs/2612.25314)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Hongze Chen, Lunjie Zhu, Xingtong Ge 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long-horizon video generation requires remembering more than the recent past. Autoregressive (AR) generators typically rely on bounded KV caches that discard older information, limiting visual consistency as generation continues. We present BeST (Beyond-the-Window State Memory), which complements local attention with a compact recurrent memory that preserves historical context beyond the attention window. BeST continuously updates this memory through joint associative learning with learnable proximity regularization, balancing new evidence against stored information without explicit decay. To effectively exploit the memory over extended generation, we first adapt it to a pretrained generator, then jointly optimize the generator and memory using distribution matching distillation (DMD). Our proposed mixed long-horizon training combines real-video-prefix continuations with self-generated streaming rollouts to mitigate distribution drift. Experiments on short-video, long-video, and interactive generation demonstrate improved visual quality and consistency while maintaining bounded memory cost. Project page: this https URL

---


### 195. [ATTRACK: Attribution-based Taint Tracking with Provable Bounds for Agent Security](https://arxiv.org/abs/2612.25451)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Nathan Libman, Mahmood Sharif  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Language-model agents act on web pages, emails, and files that may contain indirect prompt injections: instructions planted to redirect agents toward an attacker's goals. We propose ATTRACK, a defence measuring how strongly untrusted content influences each proposed tool call. Its influence test deletes untrusted content and scores the same call again, blocking calls whose log-probability drops beyond a threshold. Citation checks, which detect instructions attributed to untrusted sources, stop most attacks early. In our experiments, the citation checks alone stop as many attacks as the full method and keep more utility. We add the influence test for the case where they are deceived: it provably bounds the probability that the agent takes a malicious action and the defence misses it, relative to its probability under trusted context alone. On 194 task pairs from AgentDojo's four suites and three open-weight models, the benchmark's attack never succeeded against ATTRACK. Adaptive attacks broke it in 3 of 194 cases on Mistral and in none on Qwen and Gemma; on the 104 cases where we also attacked CausalArmor and AttriGuard they broke those in 23 and 19, and ATTRACK in 2. At the default threshold these attacks do not separate ATTRACK from its citation checks alone; with a stricter threshold on tools that act on the world, costing 6 to 26 more utility points, the attacker's call ran in none of 193 Mistral cases, against 13 with the citation checks alone, and in none of 96 held-out cases, against 9. Without attacks, ATTRACK keeps 75-89% of the undefended agent's task utility, against 43-52% for CaMeL and taint isolation, the only other defences the benchmark's attack never beat. When the citation checks are fooled, the bound alone keeps the chance that the exact call an injection asks for gets past ATTRACK below one in ten thousand in about half of cases on Qwen and Mistral and most on Gemma.

---


### 196. [SkipStop: Self-Distilling Whether and How Long to Think without a Verifier](https://arxiv.org/abs/2612.25461)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Lang Lin, Xinyang Liu, Chengzhong Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Hybrid reasoning models leave it to the user whether to think, and once thinking, they often think far longer than a problem requires. Existing methods learn the choice by reinforcement learning against a verifier of final answers, which scores only complete responses and must be built for each domain. We observe that the model can supervise itself: thinking that leaves its answer distribution unchanged cannot change its expected accuracy, so a frozen copy of the model can act as a teacher that tells, without reference answers, whether to think and where in the thinking the answer settles. We introduce SkipStop, which treats the thinking length as a stopping time and learns it by self-distillation from this teacher: a cross-entropy loss fits the probability of not thinking to a soft label, a survival loss places the end of the thinking at the settled point, and two on-policy KL losses distill the teacher's answers after thinking into the no-think responses and keep the thinking close to the teacher. Trained jointly on mathematics, code, science, and function calling, a single model generates 40% fewer tokens than thinking mode at nearly the same accuracy, a larger saving than that of any baseline within one point of it, and halves the wait for an answer on easy problems. In multi-turn code and tool use, only SkipStop saves more than 20% of the thinking tokens on every test while staying within 3 points of thinking mode.

---


### 197. [Benchmarking the Transferability of Vision Foundation Models to Medical Image Classification](https://arxiv.org/abs/2612.25528)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Fuping Wu, Xi Jia, Rima Mustafa 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision foundation models (VFMs) pre-trained on large-scale natural image datasets have shown remarkable transferability across visual domains, yet their systematic evaluation for medical imaging remains limited. In this work, we benchmark 16 non-medical VFMs, both convolutional and transformer-based, on 20 medical image classification datasets from the MedMNIST and MedIMeta collections and on retinal fundus images from the UK Biobank (UKBB). We assess their performance under three learning paradigms, supervised fine-tuning, semi-supervised learning, and multi-task learning, to examine how pre-training objectives, model families, and data scales affect transfer efficiency. Under linear probing, vision transformers (ViTs) outperform convolutional networks (CNNs) on all 20 datasets (+4.1 accuracy and +6.7 Cohen's Kappa points for the family means). Fine-tuning the encoder narrows the architecture gap to about one point, and its benefit over linear probing grows with the size of the target dataset. Pseudo-labeling raises the accuracy of fine-tuned models in about three quarters of the label-limited settings but their balanced accuracy in fewer than half, as it favors the frequent classes. On UKBB, DINOv2 adapted with LoRA matches full fine-tuning, whereas multi-task models are less accurate than independently trained models for sex and age. We further analyze the effects of input resolution, resizing strategies, and learning-rate schedules, and derive scenario-specific recommendations for small-sample, limited-label, multi-task, and class-imbalanced settings. All code and evaluation pipelines are publicly available at this https URL.

---


### 198. [Frozen RNA Foundation Models Already Generalize: On-Policy Iterative Refinement with Vizsla](https://arxiv.org/abs/2612.25654)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Qunbo Zhou  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> RNA foundation models predict secondary structure accurately within familiar families but often generalize poorly to new ones. Here, we show that a decoder can recover transferable folding patterns from these models without updating their weights. Our method, Vizsla, combines intermediate layers of frozen RNA foundation models with thermodynamic pairing probabilities to predict a two-dimensional map of base pairs. Vizsla encodes the sequence once, then revises the map by preserving confident stems and reconsidering competing pairs. Training on incomplete reference structures teaches the decoder to add missing pairs but gives it no examples of incorrect pairs to remove. We therefore train it for one additional epoch on its own partial predictions, with three teachers providing feedback on each candidate pair. On 18,718 RNAs from held-out families in CHANRG, increasing refinement from one to eight rounds lowers F1 under supervised training alone but raises it after on-policy distillation in all three variants. On RNAs of at least 280 nucleotides, replacing the baseline decoder on frozen RiboLoop with Vizsla reduces the false positive rate for pseudoknots by a factor of 28. Combining three open-weight encoders with 1.66 million trainable parameters, Vizsla-Open improves equal-stratum F1 by 17.2 points over RiNALMo-651M and 7.4 over structRFM. In leave-one-family-out tests on ArchiveII, Vizsla outperforms Loop-148M on all nine matched families without distillation, gaining 13.3 macro F1 points.

---


### 199. [ECG-CAST: Pretraining an ECG Foundation Model on Machine-Generated Interpretations](https://arxiv.org/abs/2612.25692)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Nima Hadidi, Michael Yuan, Jonathan C. Kao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Can routine machine interpretations of electrocardiograms (ECGs) supervise an ECG foundation model? ECG-CAST (Computer-Annotated Supervised Training) is a structured state space model (S4) pretrained to predict 86 machine-reported findings on 709,587 MIMIC-IV-ECG recordings. We compared ECG-CAST with an identical 250 Hz S4 trained from scratch with R-Drop. On six echocardiographic outcomes in EchoNext, pretraining improved macro AUROC at all eight training sizes for each of three seeds. Mean gains peaked at 410 labeled ECGs (+0.0452, from 0.7218 to 0.7670) and fell to 0.0052 at 26,218 ECGs. Pretraining improved mean macro AUROC on 10 of 11 benchmark tasks, raising the nine-dataset mean from 0.9275 to 0.9386. Three existing ECG foundation models fine-tuned using a published protocol averaged 0.9291--0.9315. These results demonstrate that supervision from routine machine-generated ECG interpretations can yield a compact, competitive foundation model that transfers to echocardiographic outcomes not used as pretraining targets, particularly when labeled ECGs are scarce.

---


### 200. [Recovering Tool Caches from Mutable Contexts via Projection Steering](https://arxiv.org/abs/2612.25827)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Nuowei Liu, Lu Wang, Hang Dong 等 19 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-horizon agents solve complex tasks through multi-turn tool calling, where tool responses dominate the trajectory tokens and incur substantial prefill costs. Under periodic context compaction, identical tool responses frequently reappear after a different prefix and at different positions, yet they still have to be re-prefilled. Existing Key-Value (KV) cache reuse techniques either require identical prefixes or rely on caches precomputed offline, and thus cannot effectively reuse tool responses produced on the fly. The key challenge is that a cached tool response already encodes the influence of its original prefix, which must be removed and replaced by that of the new prefix at a lower cost than full recomputation, especially for hybrid models whose recurrent states compress the prefix and the response jointly. To this end, we propose Reprise, which steers the cached hidden states of tool responses along the mean representation directions of the original and new prefixes, rebuilding both the KV caches and the recurrent states with only a few recomputed tokens. On SWE-Bench Pro and BrowseComp-Plus, Reprise stays within 1.66% of full recomputation in mean accuracy across Pi and Codex. Meanwhile, it outperforms the state-of-the-art baseline by up to 8.00% and reduces its agent timeout rate by up to 47.17%, while recontextualizing long tool responses 1.46x faster.

---


> [!TIP]
> 当前位于：**151-200**（第 4/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-218](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
