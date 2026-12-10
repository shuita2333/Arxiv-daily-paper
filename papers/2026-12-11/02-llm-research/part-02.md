# 🧠 大模型相关研究 | 2026年12月11日

> 本类共 **235** 篇论文：已确认 **211** 篇，待复核 **24** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**51-100**（第 2/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-235](./part-05.md)

---

### 51. [Average Forgetting Hides Individual Leaks: Risk-Sensitive Constrained Unlearning for Language Models](https://arxiv.org/abs/2612.14254)

**<font color=#1a73e8>作者：</font>** Junyi Chi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine unlearning for language models typically optimizes average forgetting losses, yet individual items may remain highly extractable. Across synthetic corporate secrets and the TOFU benchmark, we show that models unlearned by NPO, GradDiff, and recent distributionally robust methods can exhibit mean forget negative log-likelihood above that of a retrained reference while still disclosing individual items under stochastic decoding.
We propose Risk-Sensitive Unlearning (RSU), a reference-free framework that minimizes retain loss subject to an explicit budget on aggregated per-item disclosure-risk proxies using SmoothMax or Conditional Value-at-Risk (CVaR). RSU combines an unlikelihood primal transform, bounded damped dual ascent, and fine-grained multi-span risk proxies to mitigate gradient saturation, multiplier windup, and proxy bypasses.
Experiments across three domains and two model families (Llama-3.2-1B-Instruct and OLMo-1B-0724) demonstrate competitive privacy-utility trade-offs. On TOFU forget10, RSU-CVaR yields zero excess-leaking items under our 32-sample evaluation protocol while preserving near-retrained retain utility. On LUME Task 2, RSU achieves a task aggregate of 0.972, outperforming the strongest evaluated reference-free baseline by 22.7 percentage points. On synthetic corporate secrets, RSU-SmoothMax achieves zero observed disclosures while retaining 98.9-100% of non-target secrets and exhibiting low leakage recovery after benign fine-tuning. These results highlight the importance of explicit tail-risk control and proxy design in language model unlearning. Main experiments use one training seed per configuration.

---


### 52. [FreeGround: Unifying 3D Free-Space and Object Grounding with Gaussian Mixture Models](https://arxiv.org/abs/2612.14271)

**<font color=#1a73e8>作者：</font>** Omar Alama, Rajesh Padgilwar, Anthony Tan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Grounding natural language in 3D space is a key enabler for embodied intelligence, augmented reality, and other computer vision applications. Yet 3D grounding methods mostly focus on objects, and fail to ground free space and surfaces (e.g., "the space behind the sofa"), which are crucial for search, cleaning, and object placement tasks. The few methods for free-space grounding predict points in a single image, thus failing to reason beyond occlusions. We present FreeGround, a multi-modal large language model that unifies grounding of free space, surfaces, and objects in 3D from multi-view images, by predicting a 3D Gaussian mixture density over the scene. To train FreeGround, we build a scalable data generation pipeline over annotated 3D scans and create a dataset of 3.2M question-density pairs. In extensive experiments, we show that FreeGround provides a unified solution for 3D free-space grounding, object grounding, and 2D pointing. On 3D free-space grounding, FreeGround outperforms strong agentic methods by +22%. It also reaches 63.5 Acc@0.25 on ScanRefer without object proposals, a new state of the art among RGB-only methods.

---


### 53. [ReaDMi: Task-Aware Optimization of Reasoning Data Mixtures for Large Language Model Post-Training](https://arxiv.org/abs/2612.14277)

**<font color=#1a73e8>作者：</font>** Gautam Singh, Kowshik Thopalli, Shashank Kushwaha 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Although post-training on reasoning data has become a standard approach for improving the task-solving ability of large language models, it remains unclear what constitutes the right reasoning data mixture for a given target task. Prior work on data-mixture optimization has largely focused on pretraining, while optimizing reasoning data for post-training remains underexplored. In this work, we propose ReaDMi, a reasoning data mixture optimization approach that performs task-conditioned mixture-optimization over multiple attributes of reasoning data, such as domain and reasoning-trace length. We introduce a factorized parametrization of data mixtures that makes the multi-attribute combinatorial design space tractable. We sample a large set of candidate mixtures, conduct 200+ proxy post-training runs, fit a regressor, and perform regressor-informed search to identify the optimal mixture. Using OpenThoughts-3 as the source dataset, we find that task-aware reasoning-data mixtures improve performance over baselines on average for AIME, MATH-500, LiveCodeBench, and GPQA. We further show that mixtures discovered using proxy training runs with 7B-parameter models transfer to larger models and larger post-training datasets.

---


### 54. [AtFree: Evidence Selection Before Prefill for Long-Context LLM Inference](https://arxiv.org/abs/2612.14279)

**<font color=#1a73e8>作者：</font>** Quan Li, Qimei Cui, Xinchen Lyu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Long-context large language models (LLMs) are increasingly used to interact with large document collections, including reports, research papers, and retrieved documents. Yet before generating the first token, a decoder-only LLM must process the full prompt during prefill, making long inputs slow and costly. Existing input-side selectors often score long-context chunks independently despite sparse and dispersed evidence, while key--value (KV) cache pruning operates on target-model states that become available only after the corresponding tokens have been processed. We introduce AtFree, an attention-free input-side selector: it removes low-utility context before prefill without using target-model attention signals, hidden states, or KV-cache contents. The unmodified LLM then processes the retained context with native attention. AtFree first forms a high-recall chunk pool and then composes complementary spans under the remaining budget using a state-dependent ranker trained on evidence-derived oracle preferences. Its offline-trained rankers can be deployed efficiently on CPU servers and reused across model families. Under the shared quality-constrained sweep and a fixed target-model context limit, AtFree is empirically feasible under a 95\% score-retention criterion relative to Full Prompt in all 17 backbone--dataset pairs and records the largest observed end-to-end time-to-first-token (TTFT) speedup in 15. A disjoint Qwen3-8B calibration/evaluation split reproduces the same task-level pattern, and controlled ablations favor the complete composition policy over Stage 1-only and maximal marginal relevance (MMR)-based selection. Cross-task results suggest that achievable compression depends on evidence locality as well as context length, motivating policies that adapt to each input's evidence structure.

---


### 55. [LoFA-T2T2M: Language-only Format Alignment for Controllable Text-to-Motion Generation](https://arxiv.org/abs/2612.14280)

**<font color=#1a73e8>作者：</font>** Yifei Zhu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce LoFA (Language-only Format Alignment), a framework that transforms text-to-motion generation by reformulating it as an interpretable language-to-language reasoning task. Rather than directly mapping linguistic input to motion features through a black-box process, LoFA first enters a "thinking phase": generating a structured "think" narrative that explicitly describes the spatial logic and causal dynamics of the movement, and writing a detailed step-by-step script that serves as a convenient interface for further human editing. To achieve ultimate interpretability and editability, we have moved away from traditional VAE latent space codebooks in favor of a fully readable, structured "Action Language". By pre-defining the approximate range of motion for human joints, the LLM can precisely describe or modify movement details for a specific frame or joint, much like writing code. Finally, these detailed motion scripts are rendered into natural, continuous human motion by a meticulously designed diffusion-based executor. By decoupling semantic reasoning from physical execution, LoFA transforms text-to-motion generation into interpretable, editable, and logically grounded language reasoning, followed by physical realization. Experiments demonstrate that this non-black-box Action Language representation not only achieves high motion quality but also empowers users with more direct capabilities for modification and editing.

---


### 56. [Anymotion: A Dataset, Benchmark, and Baseline for Controllable Human Motion Editing](https://arxiv.org/abs/2612.14282)

**<font color=#1a73e8>作者：</font>** Haiyang Yan, Jianxin Sun, Yuhan Wu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Human motion change is currently hindered by the lack of large-scale datasets, comprehensive benchmarks, and robust algorithms capable of handling diverse motion requirements. To address these gaps, we propose AnyMotion, a novel open-world paradigm for highly controllable and identity-consistent human motion editing across arbitrary scenes and actions. Our contributions are two-fold. First, we establish a hierarchical label taxonomy covering six major categories and 527 fine-grained classes, and curate HME-1M, a large-scale dataset containing 1.04 million editing quadruplets via systematic data balancing, cleaning, and reverse construction. Second, we introduce the Skeleton Chain-of-Thought (SCoT) framework, a two-stage pipeline consisting of motion reasoning and guided generation. In the reasoning stage, a multimodal large language model serves as a cognitive planner to derive target skeletal keypoints and MetaQueries. These outputs subsequently function as explicit structural and semantic priors, providing the necessary guidance for the diffusion transformer to perform high-fidelity motion generation. Finally, built upon our label taxonomy, we present Human Motion-Bench, the first motion-centric benchmark equipped with multi-category fine-grained evaluation metrics. Extensive experiments demonstrate that AnyMotion achieves state-of-the-art performance across diverse editing scenarios.

---


### 57. [Layout Complexity Does Not Predict Extraction Loss: A Pre-Registered Test of a Routing Signal for Small and Large Language Models](https://arxiv.org/abs/2612.14284)

**<font color=#1a73e8>作者：</font>** Riddhiman Sherlekar  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A document pipeline can save on inference by routing each PDF. If its text extracts cleanly, plain text extraction and a small language model (SLM) can handle it; if not, it goes to OCR, a vision-language model (VLM) or a larger model. The routing signal has to be computed before inference and cost little next to the inference it saves. A natural choice is how structurally complex a document looks. We test whether that signal predicts whether cheap text extraction will lose content. We build a five-tier rubric on which annotators judge, from the visible layout alone, how hard a document will be for automated extraction, and double-annotate 90 born-digital PDFs from five document families (weighted Cohen's kappa = 0.56 on a first independent pass). MSRI (Multimodal Structural Richness Index), a closed-form layout score computed with pdfplumber in a median 0.8 s per document on a CPU, reaches leave-one-out kappa = 0.38, statistically tied with XGBoost (0.33) and a raw layout-box count (0.37); a 3B zero-shot VLM scores 0.06 and runs about 280 times slower on a 139-page filing. In a pre-registered experiment we then measure how much text pdfplumber loses against a Docling reference checked on 30 sampled pages. Neither MSRI nor the human ratings predict it. Spearman's rho with 4-gram sequence loss is -0.22 for MSRI (95% CI -0.43 to -0.003; the upper bound reaches zero after a disclosed markup correction) and -0.06 for the human tiers. SEC 10-K filings, rated among the most complex, lose 2.5% to 7.4% of their word sequence; arXiv papers lose a median of 51%, mostly because on 32 of 47 the extractor drops the spaces between words, a failure found at every complexity tier. Since text lost at extraction never reaches the model, we argue that a router should choose the extraction path from a direct quality signal before it chooses between small and large language models.

---


### 58. [Agentic AI Systems as Digital Insiders: The MA-STITM Framework for Multi-Agent Insider Threat Detection and Control](https://arxiv.org/abs/2612.14289)

**<font color=#1a73e8>作者：</font>** Chandan Vedavyas, Anand Rao  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Autonomous AI agents deployed in enterprises hold valid credentials, operate inside organizational trust boundaries, and execute consequential actions without per-action human approval: the same structural conditions that insider threat research identifies as preconditions for insider risk. We introduce the Multi-Agent Socio-Technical Insider Threat Model (MA-STITM), which maps the five CERT insider threat categories to agentic equivalents, adds a sixth agent-specific category (the Cascading Amplifier), and proposes six agentic overlay controls for NIST SP 800-53 Rev. 5. We evaluate the framework in Chimera, a five-agent, nine-tool simulation environment built on Gemini 3 Flash, through seven controlled runs across two indirect prompt injection scenarios: confused-deputy payment fraud and source-code exfiltration. A hardened system prompt prevented the fraud attack but not the exfiltration attack. In the exfiltration scenario, the Intent Capsule, a deterministic tool-level authorization check bound to a task identifier, blocked the attack after the hardened prompt had failed; in the fraud scenario its contribution could not be separated from that of prompt hardening. In one undefended run, a single injected USD 50,000 instruction led the agent to execute five payments totaling USD 250,000 in under ten seconds, showing how an agent's reasoning loop can amplify one injection at machine speed. A context-aware semantic drift detector achieved precision and recall of 1.000 in the exfiltration scenario. The small number of runs limits generalization, but the results suggest that prompt-level defenses give scenario-dependent protection and that deterministic, infrastructure-level controls should be the primary enforcement layer for agents with access to consequential resources. Code and run logs are publicly available.

---


### 59. [Consensus Is Not Evidence: Rethinking Self-Reward for Test-Time VLM Improvement](https://arxiv.org/abs/2612.14308)

**<font color=#1a73e8>作者：</font>** Mingsi Liu, Haipeng Li, Jingyu Hu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Label-free, model-intrinsic test-time methods often improve vision-language models (VLMs) by sampling multiple responses and treating their agreement as evidence of correctness, either for response selection or model adaptation. Repeated sampling can reduce stochastic variation, but the reliability of the resulting consensus still depends on how agreement is measured, how certain the response distribution is, and whether repeated answers are grounded in the current visual input rather than a shared response bias. We therefore ask: when is such consensus actually reliable? Across constrained and open-vocabulary visual question answering benchmarks, we identify three recurring failures. Exact matching splits semantically equivalent responses and underestimates support for the same answer. Consensus becomes less reliable when sampled responses are divided among more competing answers. Moreover, highly consistent predictions can remain unchanged after image intervention, showing that repeated agreement does not necessarily reflect evidence from the image. Test-time self-improvement thus requires that semantic agreement, group uncertainty, and visual dependence be expressed as label-free candidate-level signals, rather than group-level statistics. We introduce PROVE, a unified verifier that measures semantic support, adjusts reward sharpness according to group uncertainty, and estimates image dependence through visual intervention. PROVE requires neither external supervision nor an auxiliary model. The same score supports both test-time scaling (TTS) and test-time reinforcement learning (TTRL). Across eleven benchmarks, PROVE outperforms the strongest TTS baseline by 4.08/6.69 points and the strongest TTRL baseline by 2.56/12.55 points on constrained/open-vocabulary tasks, showing that reliable consensus must be semantic, uncertainty-aware, and visually grounded.

---


### 60. [Easy to Reconstruct, Hard to Generate: Measuring the Writability of Speech Generation Targets](https://arxiv.org/abs/2612.14317)

**<font color=#1a73e8>作者：</font>** Jie Jin, Ziyin Ma, Min Yin 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Speech generators are usually built on representations chosen for how faithfully they reconstruct audio: acoustic codec tokens or semantic speech tokens. We argue for a second criterion: how close a generator trained under a fixed budget gets to the representation's own reconstruction reference, which we call writability. We train the same 350M autoregressive talker, with the same data, architecture, steps and audio exposure, to write ten targets. With reconstruction references within 0.4 CER points, the writability gap on long Chinese and English replies is +0.4-0.8 points for the audio encoder space of a speech LLM (before or after its projector), +1.9 for semantic S3 tokens at a matching frame rate, and +2.9 for codec tokens, across two training seeds. Discreteness accounts for a large part of the codec's gap: regressing the continuous latent of the same codec, rendered by the same decoder, lowers it to +0.9-1.2, though independent recognisers still place it behind the encoder spaces. Continuity is not sufficient either: off-the-shelf Whisper features are as hard as semantic tokens (+2.2), whereas two encoders initialised from the same Whisper model and then trained inside audio LLMs, Qwen2-Audio and Kimi-Audio, are as easy to write as ours (+0.4 and +0.8). Fine-tuning Whisper on in-domain transcription roughly halves its gap whether it is read by its own decoder (+1.0) or by an LLM (+0.7); the difference between readers is within run-to-run variation. On short read sentences only the token targets stay clearly behind, and in a listening test the codec path is rated least natural. We then describe a full-duplex system that speaks in a speech LLM's own audio-input embedding: a 350M talker writes it (2.6% CER), a streaming decoder renders it with a prompted voice, the same frozen LLM reads its own output without re-encoding audio, and first audio arrives in 0.24 s on one H100.

---


### 61. [Emotion Activation Steering Across Languages: Shared Geometry, Coherence, Transfer and Side Effects](https://arxiv.org/abs/2612.14333)

**<font color=#1a73e8>作者：</font>** Md Mubtasim Ahasan, Akm Moshiur Rahman Mazumder, Sami Rashid 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models represent emotions as linear directions that identify emotions in text and steer generation. Steering activations along these directions controls the emotional tone of model responses, but has been tested mainly in English. Emotion representations are shared across languages, yet whether this shared structure enables cross-lingual steering remains untested, particularly for low-resource languages. We investigate this question across five open-weight models, extracting vectors for 20 emotions from stories written natively in English, Spanish, Chinese, Hindi, Bangla and Swahili. Emotion steering transfers across all tested language pairs without changing the output language: non-native vectors achieve 61-131% of the native steering effect, with English vectors matching or outperforming native vectors on Bangla, Hindi and Swahili text. This transfer accompanies a shared emotion geometry that tracks steering behaviour beyond general semantic alignment. The low-resource languages Bangla and Swahili nevertheless exhibit weaker directional coherence, and Bangla text responds less to steering, a limitation that cross-lingual transfer alone does not overcome. Fine-tuning a model on Bangla emotional stories strengthens both coherence and steering, whereas matched fine-tuning without emotional content does not. At the steering strengths used, emotion vectors preserve knowledge, answer quality and sycophancy, cost little beyond a random push of the same size, and keep refusal intact when combined with a small refusal component. Emotion steering thus transfers across languages, and its strength depends on how well each language is represented.

---


### 62. [RayWrist: Geometry-Guided Wrist-Token Completion for Frozen Vision-Language-Action Models](https://arxiv.org/abs/2612.14342)

**<font color=#1a73e8>作者：</font>** Seunghun Baek, Minjae Lee, Won Hwa Kim  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Pretrained vision-language-action models (VLAs) heavily rely on wrist views that may be unavailable at deployment. We introduce RayWrist, a learned adapter that completes missing wrist features while keeping the pretrained visual encoder and policy frozen. Robot-camera geometry selects a tool-centered crop to expose local interaction cues and organizes its features in a tool-frame grid. A learned readout aggregates spatial evidence along wrist-camera rays to complete the policy's native wrist tokens. Deployment uses retained RGB observations, robot state, and camera calibration, without depth sensing or additional cameras. Since pretrained weights stay unchanged, the same policy can handle both full-view and missing-wrist settings by enabling adapters only as needed. With full-view conditioning alignment during adapter training, RayWrist exceeds native fine-tuning on LIBERO without wrist RGB by 7.7pp and 5.15pp for $\pi_{0.5}$ and GR00T N1.7, respectively. Experiments on RoboTwin 2.0 and a bimanual real robot further demonstrate effective adaptation to wrist-view loss. Beyond adaptation, jointly training RayWrist with the policy also improves head-camera-only learning on RoboCasa.

---


### 63. [Talking to Your Home's Data: Label-Free Question Answering over Ambient Sensor Data with HomeAsk](https://arxiv.org/abs/2612.14346)

**<font color=#1a73e8>作者：</font>** Alexander Karpekov, Sourish Gunesh Dhekane, Mengyu Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Residents of instrumented homes and their caregivers often need insight into behavior that goes beyond discrete activity labels, such as whether meals are regular, whether nights are disrupted, or whether a routine has changed over months. Ambient sensors capture these behaviors continuously and unobtrusively, but traditional human activity recognition maps sensor data to closed label sets, and existing question-answering approaches largely target wearables or assume that every question can be answered from the available data. We formulate Human Activity Retrieval (HART), the task of retrieving, interpreting, and aggregating over time the sensor data that match a natural-language description of behavior, while explicitly determining whether a home's sensors can observe what is asked. We introduce HomeAsk, a system for HART over ambient smart-home sensors. Inspired by vision-language models, HomeAsk aligns unannotated sensor activation sequences with language, so that behaviors can be retrieved with natural-language queries without predefined activity labels. To answer a question, an LLM planner decomposes it into behaviors the home's sensors can observe; the matching windows are measured with deterministic statistics, and a second LLM call reports an answer constrained to these measurements or explains why the question cannot be answered. On 29 questions collected from caregiver interviews and run on recordings from three homes, HomeAsk reached a correct outcome for 76% of question-home pairs, either a supported answer or a justified refusal, as judged step by step by three independent raters. Grounding language in ambient sensor sequences also improved retrieval of annotated activities, raising mean average precision from 0.40 for a text-only baseline to 0.51.

---


### 64. [Bridging the Gap between Theory of Mind and Action in LLMs](https://arxiv.org/abs/2612.14374)

**<font color=#1a73e8>作者：</font>** Sehyeok Kang, Jihwan Oh, Se-Young Yun  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> While Large Language Models (LLMs) demonstrate impressive capabilities in Theory of Mind (ToM) tasks, translating this social understanding into strategic action remains a critical challenge. In this paper, we study the ToM Knowing-Doing Gap, where models infer the mental states of others yet fail to select actions consistent with those inferences. To evaluate the discrepancy, we introduce the Theory of Mind-to-Action (ToMA) benchmark, a unified framework for analyzing the link between social reasoning and decision making in diverse cooperative and competitive scenarios. Our empirical analysis shows that correct ToM information does not always translate into strategic behavior, revealing failure modes where reasoning is decoupled from action. We further propose ToM-guided strategies that make ToM information explicit during action selection. Across models and scenarios, these strategies help mitigate the gap, suggesting that social intelligence in LLMs requires not only inferring others' mental states but also coupling those inferences with action.

---


### 65. [AuthorityKV: Preventing Authority Reversals in KV-Cache Compression](https://arxiv.org/abs/2612.14376)

**<font color=#1a73e8>作者：</font>** Xingjian Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> KV-cache compression keeps the prompt tokens a scorer finds most recent or most salient and evicts the rest. But a prompt is not a flat list of tokens: system and developer instructions must override conflicting text from users, tools, and retrieved documents. We show that compression can silently break this order. In a compression-induced authority reversal, a model that follows the governing instruction with its full cache follows the conflicting, lower-authority instruction once the cache is compressed. Across three instruction-tuned models, three widely used compressors reverse 2,055 of 7,200 decisions that the uncompressed models get right. AuthorityKV is a training-free rule that plugs into any score-based compressor at an unchanged budget: protected spans are kept first, demoted spans are evicted first, and the original scorer ranks everything in between. With only the chat roles and source provenance an orchestrator already holds, it removes 91% of the reversals; with a sentence-level injection detector and no annotation, 97%; with annotated span boundaries, all of them. The same rule raises system-prompt compliance on System-IFEval and stops injected instructions on LongBench while keeping the answer in the cache. Results hold on a 14B model and under two tie-breaking rules.

---


### 66. [GMM-RAG:A Cross-Modal Retrieval-Augmented Generation Framework via Graph Enhancement and Unified Multimodal Embedding](https://arxiv.org/abs/2612.14382)

**<font color=#1a73e8>作者：</font>** Jie Wang, Honghua Huang, Xi Ge 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Retrieval-Augmented Generation (RAG) has emerged as a powerful paradigm for enhancing the factual accuracy and interpretability of Large Language Models (LLMs). However, existing RAG frameworks predominantly focus on unimodal (text-only) retrieval, failing to fully exploit the implicit and relational features of multimodal data. To address this limitation, we propose GM-RAG, a novel Cross-Modal Retrieval-Augmented Generation Framework with Knowledge Graph Enhancement and Unified Multimodal Embedding. Within this framework, a novel Unified Multimodal Embedding module is introduced, which leverages state-of-the-art open-source multimodal embedding models to seamlessly map diverse modalities - including text, images, and videos - into a shared, high-dimensional semantic space. This unified representation effectively bridges the cross-modal semantic gap, enabling direct and precise similarity calculations between heterogeneous data types. Furthermore, we incorporate a graph enhancement mechanism to enrich the retrieved contexts with structured relational information, thereby significantly improving the model's reasoning capabilities. Extensive experiments demonstrate that our framework achieves superior performance compared to existing methods. The studies confirm the effectiveness of both the unified embedding strategy and the graph-enhanced retrieval. This work provides a robust and efficient MultiModal-RAG solution for next-generation multimodal AI systems.

---


### 67. [When Firmware Analysis Gets Taint Wrong: LLM-Guided Taint Analysis of IoT Source Code](https://arxiv.org/abs/2612.14384)

**<font color=#1a73e8>作者：</font>** Zhenhao Tian, Jingwei Feng, Jianwei Zhuge 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> IoT devices are widely deployed and expose network-facing services, making firmware vulnerabilities security-critical. Existing static taint analysis tools for IoT primarily operate on firmware binaries, where the semantic gap hinders the precise recovery of sources reachable from externally exposed services and accurate reasoning about source-to-sink flows, leading to both missed vulnerabilities and excessive false positives. We revisit IoT vulnerability discovery from a source-code perspective and present Claris, an agentic framework that shifts detection left into the vendors' development phase. It leverages Large Language Models (LLMs) to resolve hard-to-model semantics--such as complex data structures, boundary-related constraints, and project-specific sanitization logic--and converts them into checkable constraints. To improve precision while preserving recall, Claris introduces two novel mechanisms: (1) backward constraint analysis to verify whether candidate sources are externally reachable, and (2) an LLM-agent-based symbolic verification engine to validate whether candidate taint paths are feasible. We evaluate Claris on 36 real-world firmware codebases (5 vendors, 6 device types) against state-of-the-art research prototypes (e.g., SaTC, FirmAgent), industrial tools (e.g., Semgrep, CodeQL), and frontier LLMs (e.g., Claude-Opus-4.7, Codex-5.5). On a manually validated subset, Claris identifies 707 of 762 ground-truth sources (92.8% recall, 92.9% precision), whereas the best traditional baseline recovers only 349 sources with 35.3% precision, improving the F1 score by 53.0%. Furthermore, Claris confirms 167 real vulnerabilities with 90.3% precision, outperforming baselines (e.g., FirmAgent: 47, OctopusTaint: 28) and SOTA LLMs (e.g., Claude-Opus-4.7: 16, Codex-5.5: 19). Finally, Claris discovers 132 previously unknown vulnerabilities, 38 of which have been assigned CVEs.

---


### 68. [Can Language Models Learn When to Draw Scalar Implicatures?](https://arxiv.org/abs/2612.14399)

**<font color=#1a73e8>作者：</font>** Yuhe Hu, Haoran Liu, Junwei He 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recent work trains language models to draw pragmatic inferences, such as reading "some" as "not all", and reports that they draw them more often. We test whether training also teaches models when such an inference is not warranted. We study scalar implicature, whose interpretation depends on the speaker's knowledge, and build a contrast set in which the utterance stays fixed and only the speaker's knowledge changes. We fine-tune four models (Qwen3 1.7B, 4B and 8B and OLMo-2 7B) under up to six training conditions, including counterfactual rationales and minimal pairs with matched controls, and test them on transfer sets that remove the surface cues of the training data. We find that balanced and counterfactual training make every model selective on held-out scenarios, but this selectivity does not generalize reliably when access cues change. When the access description mentions a second set of objects, mean selectivity falls below 30% in every condition, and when access is described without numbers, the rate of unwarranted inferences ranges from 0 to 89% across random seeds of the same condition. At 4B, models trained on minimal pairs are 100% selective on held-out items when the item's own pair is in view but 30 +/- 25% when the same items appear alone. Rationale effects vary across models and are unstable across runs. Near-ceiling held-out selectivity coexists with 13% mean selectivity on the second-set transfer. Evaluating pragmatic training therefore needs cue-removing transfer sets and seed-level reporting.

---


### 69. [Safety Gates for Vision Language Agents That Act on Screenshots](https://arxiv.org/abs/2612.14401)

**<font color=#1a73e8>作者：</font>** Orkhan Javadli, Anni Zimina, Javad Javadov  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Vision language agents that control computers from screenshots often click the wrong element. Existing guardrails check clicks before execution, yet report benchmark accuracy without bounding executed error rates and call a slow vision language model on every step. We study a two-stage visual gate that executes a click or holds it for user confirmation. A fast image-text encoder inspects local crops to resolve clear cases directly, deferring only borderline clicks to a single-pass visual verifier. Using Learn then Test on a calibration split, we select routing thresholds jointly so executed unintended clicks stay below a chosen risk limit with high probability. On ScreenSpot-v2 click grounding (ordinary misclicks rather than labeled harms, analyzed overall and on state-modifying instructions), the calibrated cascade enforces its risk limit across repeated calibration draws where naive thresholding and expected-risk conformal risk control frequently exceed the target, while skipping most verifier calls and lowering confirmation friction with a stronger verifier. Under shift, the guarantee breaks on dense web pages and task-echoing pop-ups; target recalibration restores the bound under pop-ups only by holding nearly every click, halting autonomy rather than solving the attack.

---


### 70. [Transformal: Towards Semantically Faithful Formal Repository Translation in the Wild](https://arxiv.org/abs/2612.14408)

**<font color=#1a73e8>作者：</font>** Hantao Lou, Zhe Ye, Hao Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large verified developments are scattered across proof systems with different logics, such as Coq, Isabelle, and Lean. Formal repository translation enables their reuse across systems, but checking translation faithfulness, i.e., whether a translation preserves the meaning of its source, is difficult. Most existing faithfulness metrics check a statement against a reference or an informal description within a single logic, so they do not directly apply to translation. To bridge this gap, we propose counterexample-based faithfulness (CEF), a reference-free metric that reduces faithfulness checking to counterexample finding. A counterexample consists of source and target inputs that semantically represent the same object but lead to incompatible observations. To make counterexample search more reliable and efficient, we build Transformal, an LLM agent supported by four stages of program-analysis tools. The stages extract dependencies and elaborated signatures from the compilers, derive candidate inputs from branch conditions, and replay each candidate in both proof systems. To evaluate Transformal, we construct TF-judge, a benchmark of 297 expert-labeled declaration pairs from 18 real-world Coq and Isabelle repositories translated into Lean. With GPT-5.6 Sol, Transformal reaches 94.92% accuracy and 93.30% balanced accuracy, compared with 80.54% and 78.33% for the same model judging directly. The counterexamples of Transformal also provide precise feedback for translation by showing where a translation diverges. On our translation benchmark TF-translation, using Transformal judge as feedback raises GPT-5.6 Sol's pass rate from 80.25% to 92.48%, four times the gain of compiler feedback. Counterexamples thus make translation faithfulness both measurable and repairable, and Transformal finds them more reliably and efficiently than baselines.

---


### 71. [Depiction Is Not Understanding: Diagnostic Evaluation of Idiom Image Generation with the IRIS Framework](https://arxiv.org/abs/2612.14410)

**<font color=#1a73e8>作者：</font>** Zhuochen Liu, Sarmistha Das, Yao Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Images generated for unfamiliar idioms may depict their literal content while providing little evidence for recovering the intended figurative meaning. This creates a measurement-target mismatch: generic image--text metrics may reward literal correspondence without evaluating intended-meaning recovery. We introduce IRIS (Idiom Recovery through Interpretable Semantic Evaluation), an interpretable framework that separates figurative evidence from literal depiction, gates literal evidence by text-only decomposability, and incorporates evaluative-polarity compatibility. Its primary scalar, $D_{\mathrm{fig}}$, summarizes performance when one score is needed. We also construct MIRAGE, a multilingual resource of English, Japanese, and Chinese idioms and images from six text-to-image generators. Using a frozen Qwen3.5-4B evaluator, we assess IRIS in two score-blind English studies. In a definition-provided rating study, $D_{\mathrm{fig}}$ achieves Kendall's $\tau_b=.493$ with human ratings of figurative evidence, versus $.383$ for the best-performing generic metric. In a definition-withheld five-choice study, IRIS attains the highest agreement with signed confidence-weighted meaning recovery among all automatic comparators. Applying the same frozen evaluator to MIRAGE yields diagnostic profiles across generators and prompting conditions. IRIS grounds automatic idiom-image evaluation in explicit human measurement targets, supporting transparent assessment of systems that communicate figurative meaning in applications such as language learning and cross-cultural communication.

---


### 72. [Annotation-Grounded Evaluation of Self-Generated Text Effects in Closed-Loop Streaming Video LLMs](https://arxiv.org/abs/2612.14412)

**<font color=#1a73e8>作者：</font>** Tsz-To Wong, Tao-Ting Chen, Shyang-En Weng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Streaming video LLMs can retain earlier generated text in the running context, allowing previous outputs to influence responses to new visual evidence. Existing evaluations do not isolate this dependence: supplied-history settings omit self-generated context, while end-to-end streaming scores combine visual processing with retained-output effects. We introduce an annotation-grounded protocol for evaluating closed-loop generation against human-annotated step timelines. In-loop probing reads current-step predictions at annotated times and restores the pre-query state before generation resumes. Narration judging evaluates emitted narration against the same timeline. Controlled comparisons on COIN show that retained narration can weaken current-step recognition and updating after step transitions; matched-token comparisons with human speech transcripts show that text amount alone does not explain the recognition differences. Guided by these findings, we introduce Retained-Output Contrastive Decoding (ROCD), a training-free method that contrasts predictions with and without direct access to retained outputs and caps token weights when that access raises their probabilities. Across three streaming video LLMs, ROCD improves Top-1 annotated-step probe accuracy by 5.0-10.2 percentage points and strengthens post-transition probe updating. Narration judging separately shows preferred-direction mean changes across all five criteria.

---


### 73. [When Asking Becomes Scarce: Participation, Trust, and Governance in Online Knowledge Communities after Generative AI](https://arxiv.org/abs/2612.14424)

**<font color=#1a73e8>作者：</font>** Ching Christie Pang, Yuk Hang Tsui, Xuetong Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Online knowledge communities operate as a public good in which members answer strangers' questions without direct reciprocity, sustained by intrinsic enjoyment, generalized exchange, and reputation. With instant chatbot answers now a prompt away, prior work has documented post-ChatGPT question drops and rising query complexity on technical sites like Stack Overflow. Nonetheless, how diverse community archetypes adapt to this disruption--across participation, remaining human labor, and governance--remains underexplored. We address this gap through a mixed-methods study combining interrupted time series analyses across 19 Reddit communities spanning five archetypes, survey (N=172), and 13 interviews. Our findings reveal that asking declined along archetype lines whereas reply depth held or intensified: posts fell in Content Generation, Topical Q&A, and Social Support communities, while remaining Q&A posts surprisingly drew 27% more replies. Members routed routine queries to AI yet reserved questions needing citations, context, or accountability for peers, noting that well-formed questions have become scarcer than answers. Meanwhile, volunteer moderators sustaining this generalized reciprocity were consulted on platform AI trials without the option to refuse, undermining collective stewardship. These results then reframe well-crafted inquiry as the scarce contribution of the AI era and inform ADAPT, a design agenda for human knowledge stewardship.

---


### 74. [SATO: A Scheduling Harness for Turning SOPs into Single-Worker Work Orders](https://arxiv.org/abs/2612.14434)

**<font color=#1a73e8>作者：</font>** Yanfei Zhang, Tong Zhu, Changhui Lv 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Standard operating procedures (SOPs) describe individual processes, but assigning work across batches requires decisions about when a worker can switch tasks and where each batch can safely pause. In this work, we developed SOPs through AI To Orders (SATO), a scheduling harness for general-purpose large language models that assigns one worker's setup phase across batches. From reviewed SOP nodes and requested batch counts, the harness identifies shift options that preserve a feasible continuation, then translates model selections into batch-specific work orders. Using solid-state fermentation setup as an example, we scheduled eleven batches comprising 241 node instances and 37 h 40 min of hands-on labor. Under an eight-hour shift limit, an approved overnight pause reduced the schedule from six shifts to five. Finishing before the weekend also shortened the window over which setup electricity is attributed, re-distributing the same continuous load across time-of-use bands and lowering attributed electricity cost by 39.0-39.8% across four city tariff scenarios. We present this as a demand-side time-of-use allocation rather than a measured energy saving: the percentage is independent of the assumed load composition and prices where the setup's load falls, not whether that load is reduced. With a nine-hour shift limit, DeepSeek in standard and reasoning modes and Qwen each allocated the same workload across five shifts. The published harness reproduces each recorded schedule and its Gantt chart offline from the reviewed node registry and five model selections.

---


### 75. [Double Take: Verifiable Perception Data and Multi-Turn GRPO for Visual Self-Reflection](https://arxiv.org/abs/2612.14444)

**<font color=#1a73e8>作者：</font>** Kuntal Kokate  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training a vision-language model to critique and revise its answers needs verifiable perception problems and a reinforcement-learning recipe for the whole loop. We build both for Qwen2.5-VL-7B-Instruct. VeriPercept-9k contains 9,000 single-image problems with checkable labels over nine tasks, built from eight public datasets following the LIVR recipe and profiled for base-model difficulty. SFT-Mix recasts FIRE feedback dialogues into answer-refinement, critic and single-turn views, rebalanced with LVLM-NLF and VQA data; the fine-tuned model stays within 1.3 points of the base model on seven of eight general benchmarks. Single-turn GRPO on VeriPercept-9k raises BLINK macro accuracy over 13 subtasks from 60.3% to 64.0% (+3.7 points, 95% CI [1.6, 5.8]). The gain comes from the nine trained task types (+5.2; held-out types +0.4), and it holds on items where the base model's output parses (+2.8 overall, p=0.014; +3.8 on trained types, p=0.008). Our multi-turn GRPO trains answer, critique and revision turns of one policy with separate rewards. On BLINK it does not help: most apparent fixes only add the required answer tag to a first answer that already stated the right option, and final accuracy stays below single-turn GRPO and the base model. Our reward pays a repair bonus for such re-tagging, a possible but untested cause.

---


### 76. [Artisan3D: Reconstructing 3D Indoor Scenes with Agents that Disambiguate Geometry, Materials, and Lighting](https://arxiv.org/abs/2612.14445)

**<font color=#1a73e8>作者：</font>** Yu Fu, Mohana Kannan Ravikumar, Tanishq Singh Rathore 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing a 3D scene from sparse views is ill-posed. Geometry, materials, and lighting jointly explain each pixel. Inverse rendering methods resolve this ambiguity with a prior fixed in the method. However, a fixed prior fails when two regions look alike in the images but need different interpretations. Agents built on vision-language models can make such case-by-case decisions. Yet recent agentic reconstruction systems either run them inside a stage-based workflow, which limits them to the problems the workflow was designed for, or let them direct the work with tools built only for geometry. Being agentic is not enough. Like inverse rendering with its priors, an agent depends on the knowledge in its tools and skills, without which it explains each observation by trial and error. We present Artisan3D, which reconstructs indoor scenes with agents that decide the workflow from measurements. Its tools and skills cover materials and lighting as well as geometry, and verification gives the agents visual, metric, and semantic feedback on how the renders differ from the input views. In our experiments, Artisan3D re-renders the test views with higher perceptual quality, resolves more ambiguous cases, and responds more correctly to edits than inverse rendering methods, an agentic system with a stage-based workflow, and a general-purpose agent. A taxonomy of ambiguous cases shows where the agents' decisions improve on a fixed prior and on a stage-based workflow. In ablations, removing the adaptive planning, the tools, the skills, or the verification each degrades the reconstruction.

---


### 77. [FINCH 2.0: Knowing When Not to Answer in Conversational Financial Text-to-SQL](https://arxiv.org/abs/2612.14463)

**<font color=#1a73e8>作者：</font>** Avinash Kumar Singh, Shikhar Dave. Bhaskarjit Sarmah, Stefano Pasquali  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models perform well on single-turn text-to-SQL but degrade on multi-turn, ambiguous, or analytically complex questions. Existing benchmarks test these capabilities separately, and none combines a per-turn decision to answer, ask for clarification, or refuse with compound queries and adversarial variants of the same turns. We address this gap in finance. A seeded planner fixes each conversation's structure over 43 protocols in six series before an LLM writes any text, yielding FINCH 2.0: 16 databases in 7 financial verticals, with 469 tables, 3,674 columns, 13,024 conversations, and 176,860 turns, of which 158,118 are answerable question-SQL pairs. Automated checks validate every turn, and seven domain experts rate 86.0% of 1,287 sampled turns fully correct (95.7% in the test split). On a 2,400-conversation test split, three open-weight models refuse unanswerable questions reliably (recall 89.5-95.3%) but ask on only 34.9-57.7% of turns that need clarification; all fall below the 94.0% Action Accuracy of always answering; on turns a text-only classifier misjudges, ASK recall drops to 20.1-48.8%. SQL quality falls from 0.53-0.57 on easy queries to 0.28-0.33 on hard ones.

---


### 78. [REFILL: Post-Answer Cache Completion with Pixel Pre-Pruning for Efficient Multi-Turn Vision-Language Models](https://arxiv.org/abs/2612.14464)

**<font color=#1a73e8>作者：</font>** Minyoung Lee, Ki-Seok Chung  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-resolution vision-language models process numerous visual tokens, making inference computationally expensive. Visual token pruning reduces this cost, but many methods focus on single-turn inference. In multi-turn interactions, users may ask different questions about the same image. Reusing a cache pruned for the first question may prevent access to information needed later, while recomputing the visual context incurs repeated computation. We propose REFILL, a training-free method that separates first-answer computation from reusable visual key-value (KV) cache preparation. REFILL applies resolution-corrected pixel pruning before visual encoding and selects question-relevant tokens at an intermediate language-model layer for the first answer. Afterward, it completes the retained pool's upper-layer KV cache from stored hidden states, allowing subsequent questions to select different subsets. Across six benchmarks on InternVL3, InternVL3.5, and Qwen2.5-VL, REFILL speeds up the first answer by 1.39-1.43x on InternVL and 1.16-1.17x on Qwen2.5-VL in GPU time, excluding CPU preprocessing, while keeping six-task mean accuracy within 1.2 points of inference without visual-token pruning on first and later turns. In document dialogs with accumulated history, completion significantly improves later-turn accuracy over reusing the visual cache pruned for the first question in five of six model-task pairs, by 3.4-22.1 points. Completion adds computation, but its latency can be hidden when sufficient idle time and spare GPU capacity are available between turns.

---


### 79. [VisualDecision: Stability of Visual Decision Models](https://arxiv.org/abs/2612.14465)

**<font color=#1a73e8>作者：</font>** Jingqi Tian, Zixiang Xu, Yiheng Du 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual decision models are increasingly deployed to make discrete, image-grounded choices across interactive and analytical workflows, where predictions should remain consistent when visual presentation changes without altering underlying evidence. However, aggregate accuracy masks opposing correctness changes, while same-image repetition fails to capture sensitivity across visual variants. To bridge this gap, we introduce VisualDecision, a controlled stability benchmark comprising 386 finite-choice questions spanning six visual domains from seven datasets. Using 17 operations across four transformation families, we construct 5561 visual variants of 382 questions under question-specific evidence constraints, each verified for evidence preservation and answer validity by three independent, model-blind annotators. We evaluate 13 native decision and greedy generative deployments with three repeated calls per baseline and variant. We decompose cross-image disagreement into repeat variability and visual shift, estimating the latter without finite-repeat bias under independent sampling from fixed answer distributions. Our evaluation exposes substantial correctness turnover hidden by aggregate accuracy: for GPT-6 Luna (Decisions), 5.32% of valid pairs differ in correctness despite a net accuracy drop of only 0.40 percentage points. Furthermore, seven deployments with unanimous observed valid repeats still change answers under evidence-preserving edits, with six showing their largest source-level shift on Geometry3K. Accounting for repeat variability changes point-estimate orderings among deployments. At equal call budgets, visual probes improve selected repeat-based error rankings, but do not consistently improve voting or outperform native confidence. These results support paired, repeat-aware comparisons alongside aggregate accuracy for evaluating visual decision models.

---


### 80. [FociAgent: A Vision-Language Agent that Answers Whole-Slide Requests with Pixel-Grounded Programs](https://arxiv.org/abs/2612.14475)

**<font color=#1a73e8>作者：</font>** Runxuan Tang, Ruiyang Yan, Zeyu Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In whole-slide image analysis, users often need to locate, measure and analyse target regions according to a natural-language request, and to obtain the pixel-level evidence behind each answer. In an image of billions of pixels, however, a target region can be only a few hundred micrometres across: vision-language models struggle to localise and measure such regions, while segmentation models cannot respond flexibly to a request. We therefore propose a paradigm for whole-slide visual reasoning that turns a natural-language request into an executable program and runs it on verified pixel-level evidence. Our agent, FociAgent, consists of a vision-language planner and an agent harness, a runtime whose components can be swapped. The planner interprets the request and writes the program; the harness calls vision tools to find candidate regions, inspects the most informative ones first by value of information, makes the segmentation more reliable through evidence verification and decision optimisation, and finally executes the program to return the answer together with its segmentation mask. To evaluate this paradigm, we introduce NodeGround, a whole-slide question-answering benchmark built from pixel-level annotations that scores both the answer and its visual evidence. On NodeGround, FociAgent outperforms existing vision-language models and an agent that uses the same vision tools, and it improves the performance of different segmentation models. It further generalises to unseen phrasings and request types and, with the planner kept frozen, transfers to other organs by adapting its vision tools.

---


### 81. [Graph-grounded LLM Agent for Self-evolving Analog Testbench Generation](https://arxiv.org/abs/2612.14480)

**<font color=#1a73e8>作者：</font>** Jiayi Tu, Jindong Tu, Baofu Han 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Automated analog testbench generation remains a critical bottleneck in circuit verification, as existing approaches struggle to reconcile generation flexibility with verification completeness. We propose a graph-grounded large language model agent for self-evolving analog testbench generation. The framework constructs a hierarchical graph representation that integrates circuit structure and verification semantics, and formulates testbench generation as a finite-horizon Markov decision process to preserve verified progress during simulator-guided revisions. It further accumulates verification experience and transfers compatible decision priors across circuits, enabling continuous improvement without parameter updates. Experiments with six historical circuits and 32 distinct test circuits across three large language model backends demonstrate an average verified key performance indicator coverage of 76.42% within a budget of five model calls, outperforming the strongest independent baseline by 42.69 percentage points. With ten model calls, experience accumulation further increases coverage from 78.25% to 86.43%.

---


### 82. [Label-Free Consistency Correction for Weak-to-Strong Generalization](https://arxiv.org/abs/2612.14482)

**<font color=#1a73e8>作者：</font>** Qi He, Heng Huang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Most explanations of weak-to-strong (W2S) generalization focus on why a strong student may fail to exactly imitate weak-label errors. We study a complementary mechanism: before student training, weak-teacher predictions may be inconsistent along semantic constraints specified independently of the weak model. When such constraints are valid for the target, these inconsistencies give label-free lower bounds on the risk reduction achievable by correcting weak labels, rather than merely indicating unstructured prediction error. We formalize this mechanism using Markov and Laplacian operators. Under exact target validity, Markov trajectory inconsistency equals the squared-risk gain from smoothing; under approximate validity, it remains a conservative lower bound after an explicit validity penalty. We then solve the associated minimax correction problem, obtaining a resolvent correction that continuously attenuates constraint-violating directions and reduces to the identity when validity uncertainty is too large. These results yield validity-adjusted correction (VAC), a split-sample pipeline that selects corrections from weak-teacher queries and predeclared validity budgets before training the strong student. On CIFAR-10, VAC certifies, with audited validity budgets, positive weak-label gains that hold against ground truth, while selecting by raw inconsistency picks an invalid constraint that increases the augmented teacher's risk; controlled graph-signal experiments confirm the predicted failure of hard projection, and on ARC, VAC selects and certifies an option-permutation correction without labels, and the corrected labels improve a stronger language-model student.

---


### 83. [A Spatially Composable Visual Magnitude Direction Enables Causal Control of Quantity Decisions in Vision-Language Models](https://arxiv.org/abs/2612.14485)

**<font color=#1a73e8>作者：</font>** Libo Long, Jianhui Pang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) can answer quantity questions without revealing whether decisions rely on numerosity or correlated visual cues. We identify the Visual Magnitude Fiber (VMF), a one-dimensional direction in early multimodal layers that organizes signed regional numerosity differences. Estimated from 500 synthetic dot arrays, VMF transfers without refitting to rendered and natural images and to new spatial comparisons. Under the strongest count-compactness conflict, VMF follows true count on 98.7 percent of images while direct-answer accuracy falls to 51.3 percent; a reasoning prompt partially recovers count-following to 68.8 percent but remains far below the represented signal. Spatially balanced activation addition controls which region is judged more numerous, reaching 92.3 percent targeted success on natural images; matched random and orthogonal directions remain near chance. Conversely, VMF removal reduces CountBench-Hard accuracy by 16.8 points while largely preserving non-quantity behavior. The effects replicate across models, and VMF removal disproportionately erodes the reasoning-prompt advantage. VMF therefore provides a reusable approximate-numerosity coordinate and a training-free interface for causal control.

---


### 84. [Hybrid Episodic-Recurrent Memory-Augmented Vision-Language-Action Models for Long-Horizon Manipulation](https://arxiv.org/abs/2612.14495)

**<font color=#1a73e8>作者：</font>** Jiacong Zhou, Jiaxu Miao, Yourun Lin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language-Action (VLA) models have emerged as a powerful paradigm for closed-loop robot control, yet their limited memory remains a critical bottleneck for long-horizon embodied manipulation. Existing memory-augmented VLAs typically rely on short temporal windows, recurrent memory, or keyframe-based visual memories. These approaches either emphasize recent context, compress away long-range information, or commit to keyframes before later decisions reveal what is needed, making it difficult to jointly maintain temporal continuity and preserve task-relevant evidence over long horizons. To address these limitations, we propose \textbf{HERM-VLA}, a Hybrid Episodic-Recurrent Memory Vision-Language-Action model that pairs a compact working state with fine-grained episodic memory accessed through query-dependent retrieval. The \textbf{Recurrent Working Memory} summarizes task progress in a small latent state updated at every decision, while the \textbf{Episodic Evidence Memory} stores backbone visual representations of past camera views. The backbone accesses this memory through hybrid memory attention in several layers, where each attention query attends to the current context together with a fixed number of the most relevant stored views. This hybrid design allows HERM-VLA to maintain temporal continuity and retrieve task-relevant evidence on demand, while keeping the token-level attention cost constant as the history grows. Extensive experiments on RMBench show that HERM-VLA surpasses the strongest prior method by 15.8 points in average success rate, demonstrating its effectiveness.

---


### 85. [Multimodal Intent Modeling in Visual Analytics: Channels, Context, and Interpretation Before and After LLMs](https://arxiv.org/abs/2612.14499)

**<font color=#1a73e8>作者：</font>** Dongyu Liu, Yueqiao Chen  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Visual analytics has long tried to infer what analysts want. Large language models (LLMs) let a request mix words, selections, sketches, and structured input, yet it states only part of what an analysis needs, and the system infers the rest. A plausible result can conceal an interpretation gap between what the analyst meant and what the system inferred, and she may adopt the result without seeing how her request was read. We make three contributions. First, a framework locates this gap with four questions about each request: what the analyst supplied through five channels; how the system interpreted it in context as a goal, referents, an operation, and constraints; what she can inspect and repair; and what reference checked the interpretation. Second, we use it to code 119 systems and studies (69 pre-LLM, with rules or learned models; 46 LLM-based; 4 human-interpreted) plus 6 benchmarks and compare the two cohorts. A selection usually fixes only the referent (41 of the 56 systems that accept one), and most LLM-based ones combine evidence mainly in a prompt, leaving the LLM to carry it into the query. LLM-based systems show an interpreted constraint more often, and more often without a control to change it (12 of 46, against 5 of 69). Only 11 of 119 measure agreement with what the analyst says she meant, and none since 2023 asks before she sees the system's output. Third, we trace eight open issues to five challenges with tests of progress. LLM-based systems widen what can be asked more than what analysts can change or studies check, suggesting a shift of effort from specifying a request to verifying its reading.

---


### 86. [InteractVLA: Self-Improving Autonomous Driving through Imagined Interaction](https://arxiv.org/abs/2612.14504)

**<font color=#1a73e8>作者：</font>** Pin Tang, Guoqing Wang, Xiangxuan Ren 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language-Action (VLA) models have shown strong potential for autonomous driving, yet their learning remains largely confined to fixed offline demonstrations. Such offline training provides little supervision from the states and consequences induced by the policy's own decisions, limiting continual self-improvement. We present InteractVLA, a framework for self-improving autonomous driving through imagined interaction. Rather than using predicted futures only for reasoning or action evaluation, InteractVLA converts action-conditioned future transitions into multi-step policy-induced experience for policy optimization. To enable efficient imagined interaction, we introduce an Asymmetric Action-Transition Dual Transformer that jointly performs action generation and transition modeling within a single forward pass, while compact transition tokens capture action-induced changes without reconstructing complete future observations. We further propose interaction-aware feedback to maintain reliable supervision as imagined states deviate from logged traffic, together with an interaction-specific return-to-go objective for temporal credit assignment under GRPO. On NAVSIM v1, NAVHARD, and Bench2Drive, InteractVLA achieves 93.2 PDMS, 41.2 EPDMS, and a Driving Score of 91.13, respectively. Under 5-second continued planning on NAVSIM, it achieves 88.3 PDMS, outperforming DynVLA by 8.4 points. These results demonstrate the effectiveness of learning from imagined interactions for self-improving autonomous driving.

---


### 87. [DipMem: Hour-Scale Narrative Video Generation via Text-Guided Retrieval of Diversity-Preserving Memory](https://arxiv.org/abs/2612.14514)

**<font color=#1a73e8>作者：</font>** Qixin Hu, Youngrae Kim, Hong-En Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autoregressive (AR) video diffusion can generate videos of arbitrary length, but existing training-free methods focus on a single prompt. Multi-shot narratives change prompts and often return to earlier characters and places long after they have left the attention window. The generator therefore needs a memory of earlier shots, yet keeping the full key-value (KV) history is redundant and grows with video length. We propose DipMem, a training-free method that adds such a memory to existing AR video models. DipMem stores each shot as a compact shot memory: a shot sink, which keeps one complete frame as a spatial reference, and a few diverse tokens, which cover how the shot changes. For each new prompt, text-guided retrieval asks a large language model (LLM) which earlier shots are relevant and reads only their shot memories. Because each shot memory has a fixed size, the memory grows only with the number of shots, which supports hour-scale narratives. On ST-Bench, DipMem improves aesthetic quality, prompt adherence, and shot cut accuracy over the native Self Forcing and LongLive 2.0 backbones, and reproduces earlier subjects more consistently when the story returns to them.

---


### 88. [Decoupling Seeking from Reasoning for Streaming Video Understanding](https://arxiv.org/abs/2612.14518)

**<font color=#1a73e8>作者：</font>** Yupei Guo, Zongshang Pang, Mayu Otani 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A streaming video assistant must answer questions about the past (reactive queries) and respond when a certain event occurs (proactive queries), under a limited inference budget. Both types of queries share the same intermediate goal of spotting relevant evidence in the video stream. Nevertheless, prior work mostly handles them with separate pipelines, because the evidence for a reactive query already exists when the query arrives, whereas the evidence for a proactive query has yet to appear. Reactive methods therefore keep a memory of the past, and proactive methods train or prompt a model to decide when to respond. We present BiSeek, a lightweight and training-free framework that decouples evidence seeking from reasoning: one frozen multimodal embedder seeks the evidence for both kinds of query, and a frozen multimodal large language model (MLLM) reasons over it. For a reactive query, the embedder retrieves the past frames that best match the query, and the MLLM answers in one call from these frames and the recent frames. For a proactive query, the MLLM first generates visual evidence targets (VETs), short descriptions of what the evidence would look like. We then use the same frozen embedder to compute the relevance of the incoming frames to the query and its VETs to select candidate moments, and the MLLM answers the query only at these moments instead of at every step. BiSeek achieves the best overall results on three streaming video understanding benchmarks. On the hour-long StreamArena, it raises the accuracy for reactive queries from 15.1 to 18.8 and proactive accuracy from 13.4 to 20.3 over the strongest baselines. It also keeps only 2.27 MiB of embeddings for the past on average and keeps up with a live stream.

---


### 89. [Score Frames, Select Tokens: Question-Weighted Cross-Frame Token Coverage for Video Large Language Models](https://arxiv.org/abs/2612.14545)

**<font color=#1a73e8>作者：</font>** Zhiqian Yang, Bowen Wang, Junhao Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training-free visual token compression enables efficient video understanding with large language models (LLMs) by reducing the number of visual tokens processed by the LLM. Existing question-aware methods typically operate at either the token level, scoring and selecting individual tokens, or the frame level, allocating token budgets or selecting entire frames based on frame-level relevance. In this work, we show that frames are better suited for relevance scoring, while tokens are better suited for selection. Contrastive vision-language encoders, such as CLIP and SigLIP, primarily align text with global image representations rather than individual patch representations. Consequently, we find that question-token similarity often fails to identify relevant tokens, resulting in worse performance than question-agnostic selection. While frame-level scoring provides more reliable relevance estimates, selecting entire frames is too coarse to preserve the information needed to answer a question. Motivated by these observations, we propose FraCT (Frame-Relevance-guided Coverage of Tokens), which weights a cross-frame facility location objective by question-frame similarity to select representative tokens and merges unselected tokens into them to preserve additional information. Experiments with LLaVA-OneVision, LLaVA-Video, and Qwen3-VL demonstrate that FraCT achieves state-of-the-art accuracy among training-free, pre-LLM visual token compression methods across token budgets ranging from 10% down to 1%.

---


### 90. [ALEX: Adaptive Legal RAG via Complexity-Aware Routing and Coherence-Driven Evidence Optimization](https://arxiv.org/abs/2612.14550)

**<font color=#1a73e8>作者：</font>** Shiyuan Liu, Ao Sun, Beibei Hu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Legal retrieval-augmented generation (RAG) has become an effective paradigm for answering domain-grounded legal questions. However, existing legal RAG systems remain limited in two aspects: (i) reasoning follows a query-agnostic workflow, which results in mismatched reasoning depth and degrades the accuracy--efficiency trade-off; and (ii) retrieval selects top-k passages by query--passage relevance without enforcing set-level coherence, so incoherent evidence can overwhelm and mislead downstream legal reasoning. To address these limitations, we propose ALEX, an Adaptive Legal EXecutor framework that unifies complexity-aware workflow routing with coherence-driven evidence optimization. ALEX includes (1) a complexity classifier that assigns questions to three complexity levels via multi-metric assessment and confidence-driven pseudo-labeling, (2) a dynamic routing mechanism that directs queries to specialized reasoning workflows based on predicted complexity, and (3) a coherence-driven evidence optimization module that evaluates set-level quality beyond relevance and transforms fragmented evidence into a structured reasoning chain via targeted supplementation and pruning. On two legal RAG benchmarks, ALEX outperforms the best baseline by 8.95 and 5.49 percentage points in accuracy and by 8.97 and 7.67 percentage points in weighted F1, respectively.

---


### 91. [PathClick: Segmenting Every Instance in Pathology Images by Learning Where to Click](https://arxiv.org/abs/2612.14557)

**<font color=#1a73e8>作者：</font>** Runxuan Tang, Ruiyang Yan, Zeyu Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Instance segmentation underlies the measurement of cells in pathology images, and users increasingly want to say in plain language which objects to segment. Current models cannot do both at once: language-driven segmenters return one or a few masks, or every instance of one fixed noun, while instance segmenters ignore the request altogether. We present PathClick, which treats segmentation from language as the gradual construction and correction of an instance set. A vision-language model (VLM) reads the request, inspects the instances drawn on the image so far, and calls a frozen promptable segmenter to add missing instances, repair or delete wrong ones, and decide when to stop. Three components make this process learnable: coverage-first expert trajectories that give consistent action labels, coverage-aware policy improvement on the agent's own rollouts, and error-typed verification, which checks every instance on a local crop. On three nucleus segmentation benchmarks, with requests phrased as a user would phrase them, PathClick is the most accurate language-driven method, and it improves the output of segmenters it never saw during training. It also transfers to unseen tissues, stains, organs, cell types and request wordings.

---


### 92. [Residual Thinking Injection: Rethinking Soft Token Signals for LLM Reasoning Enhancement](https://arxiv.org/abs/2612.14564)

**<font color=#1a73e8>作者：</font>** Xuanbo Su, Guangyuan Dong, Tao Zhu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autoregressive decoding collapses the soft next-token distribution into a single hard token at every step, irreversibly discarding the model's uncertainty about alternative continuations. Recent training-free methods such as Soft Thinking re-inject this signal by replacing the \emph{input embedding} with a soft mixture $\esoft$ and use an entropy-based stopping rule. We center the mixture on the emitted embedding to obtain the \emph{uncertainty differential} $\D = \esoft - \ehard$. Our method, \textbf{Residual Thinking Injection} (\ours{}), adds $\alpha\D$ to the post-attention residual stream of the first transformer block on the next decoding step. The differential carries two components at once: a direction, pointing away from the committed token toward the suppressed alternatives, and a self-scaling magnitude. In argmax-anchored probes, $\dnorm$ correlates with top-$K$ entropy (Pearson $r{=}0.93$--$0.96$ across four model conditions). \ours{} uses one development-tuned scalar $\alpha$ and requires no entropy threshold. Across five seeds, AIME2025 pass@8 improves by $6.67$--$10.00\pp$ on three Qwen3 sizes using coefficients selected on MATH500 development data. We also observe gains on MATH500 and IFEval, including $5.0\pp$ and $3.3\pp$ on Llama-3.2-3B, respectively. this https URL

---


### 93. [FLEKHS: Flexible Knowledge Harvesting with Human-in-the-Loop for Clinical Applications](https://arxiv.org/abs/2612.14567)

**<font color=#1a73e8>作者：</font>** Jyotishka Das, Francesca Bugiotti, Paul-Henry Courn{è}de  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> We present FLEKHS, which harvests a knowledge base for clinical trial applications inside a MongoDB database without a large language model. Sensitive data never leave the server, and humans keep oversight, as clinical settings require. From collections that are flat, partly nested or fully nested, FLEKHS infers containment and associative relationships through heuristics and semantic similarity, and stores them as a pseudo-graph with an inference state that records every proposal and every human decision. The inference is explainable, and the user can change thresholds, edit relationships and re-infer before validating each step. Users can then use the validated knowledge base to convert a set of attributes and conditions into a MongoDB read-only query.

---


### 94. [Code-Native Visual Intelligence](https://arxiv.org/abs/2612.14575)

**<font color=#1a73e8>作者：</font>** Zechuan Zhang, Anmin Liu, Xinyu Zheng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual outputs in AI typically come from trained neural decoders or scripts that call external vision tools. We introduce Code-Native Visual Intelligence (CVI), a third paradigm in which a multimodal LLM solves vision tasks directly by writing standalone programs that compute over pixels and draw on a fixed canvas, without external vision models. Studying vision through executable code reveals that visual knowledge and visual capability are distinct: perception, reasoning, and programming operationalize semantic knowledge, algorithmic knowledge, and implicit visual priors. Across twelve LLMs and 420 cases spanning nine tasks, performance tracks knowledge demands rather than output density. GPT-6 Astra surpasses referring and reasoning segmentation specialists (81.38% cIoU, 75.70% mIoU), and GPT-6.2 Sol matches frames for optical flow (1.928 px EPE), while monocular geometry and photographic appearance lag. Reference programs given targets attain 97.41% mask IoU, 0.0136 depth AbsRel, 0.094 px flow EPE, and 40.29 dB photographic PSNR. Yet models judge depth more accurately in text than in their own drawn maps (83.6% versus 78.5%): in three-model interventions, candidate outlines close Claude Fable 5.2's mask gap, sparse matches lower GPT-6.2 Sol's flow error to 1.233 px (while a prescribed matcher hurts the GPT models yet rescues Fable), and regional slopes bring GPT-6.2 Astra into the specialist range (0.103 AbsRel). Finally, iterative coding agents gain 21.8-28.5 normalized points on visually verifiable editing, with limited gains in geometry and generation alignment at 24-75 times the base token count.

---


### 95. [ReDefiNER: Rule-Defined Named Entity Recognition](https://arxiv.org/abs/2612.14592)

**<font color=#1a73e8>作者：</font>** Cibe Hariharan Kumaresan, Sethuraman T A  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> In real-world entity extraction, the entity types, the span boundaries and the way overlapping types are resolved differ from one application to another, and they keep changing as the requirements change. In this work, we present ReDefiNER, a 0.8B-parameter non-generative model which extracts and labels exact character spans as per a plain-English rulebook consisting of entity types with one-line descriptions, numbered rules, precedence rules and exclusions. A Qwen3.5-0.8B backbone encodes the rulebook once, with a marker after the section of each type, and its states are reused for all subsequent texts. Each input text is given twice, so that under causal attention the second copy has seen the complete text; a span head scores all spans of up to 16 tokens in this copy, and a label head matches every span with the marker states. The rulebook can be edited at inference time without changing the weights, though how well a rule is followed depends on the rule. With GoLLIE's guidelines converted into rulebooks, ReDefiNER obtains an unweighted mean F1 of 59.8 over GoLLIE's 13 NER datasets, as against 58.1 reported for GoLLIE 34B. Since the test scores of the seven CrossNER and MIT sets were used while selecting the released checkpoint, we also report the other six sets separately, where ReDefiNER gets 48.0 as against 55.7. With rulebooks revised on development data, the 13-set mean goes up to 67.9 with the same weights. Rules which go against common entity-type associations, for example "only revenue amounts, not every amount", often failed in our experiments. The weights, code and all rulebooks used in this paper are released under Apache-2.0.

---


### 96. [Exact Request Reuse for Regression Testing in Retrieval-Augmented Generation](https://arxiv.org/abs/2612.14597)

**<font color=#1a73e8>作者：</font>** Umesh Tharuka Malaviarachchi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A document update can make a previously correct answer obsolete even when a retrieval-augmented generation (RAG) system sends the generator exactly the same request. We evaluate a retesting procedure that rebuilds the post-update request, reuses the previous output when the full request matches, and scores every output against its current reference. For a deterministic decoder, this procedure reproduces the outputs and regression decisions of a full rerun. A replay of six Go, pandas, and CPython release transitions saved 81 of 172 post-update generations (47.1%) and recovered all 11 archived regressions. A fresh, uncached evaluation on 64 HoH questions and two generators found 12 exact matches among 128 four-passage requests (9.4%). Reuse preserved all 29 observed regressions. Reducing the HoH context to one passage raised eligibility to 66 of 128 requests. The change lowered Qwen accuracy by 7.81 percentage points and raised SmolLM2 accuracy by 25.00 points. Exact reuse can therefore reduce the generation cost of a full retest, with savings that depend on the workload and the retrieval configuration.

---


### 97. [Content-Stratified Evaluation of Adapted Neural-Codec TTS for Health Communication in Low Resource Languages](https://arxiv.org/abs/2612.14602)

**<font color=#1a73e8>作者：</font>** AbdulQahhar Abimbola Okenla, Thanni Adewuyi, Jeremiah Moyondafoluwa Adepoju 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We evaluate adapted OuteTTS and Qwen3-TTS for health communication in Hausa, Yoruba, Igbo, and Nigerian Pidgin. The study combines 525 blinded four-outcome pair judgments with 327 individual reviews of 200 content-stratified outputs. OuteTTS led decisive preferences in every language, yet Yoruba listeners judged 35/100 pairs both bad despite choosing OuteTTS in 64/65 decisive comparisons. The stress test identified message concerns in 20/32 date/number outputs and 6/8 clinic-record outputs; reviewer notes documented omissions and unclear clinical terms. Matched Nigerian Pidgin reviews favored OuteTTS naturalness by 0.74 points, while Igbo medical-term ratings favored Qwen3-TTS (3.73 versus 3.18). An exploratory 100-pair recognition check found lower exact recovery for Igbo OuteTTS, with its non-exact responses recorded as uncertainty by one listener. The findings locate content-specific strengths and failures of these adapted systems and show why pair acceptability and targeted fidelity deserve separate reporting.

---


### 98. [SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation](https://arxiv.org/abs/2612.14607)

**<font color=#1a73e8>作者：</font>** Xukun Qin, Pingrui Zhang, Haotian Wang 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Training generalist embodied agents requires massive closed-loop interaction across manipulation, legged locomotion, indoor navigation, and 3D flight in one physical world. Yet existing simulators lock physics to heavy graphics pipelines, creating a visual concurrency wall: opening photorealistic cameras collapses single-GPU concurrency to ~1,000 worlds and stalls online training on headless compute clusters. We present SpatialRT, a standalone pure-CUDA rendering engine that completely decouples physics from visual rendering, paired with SpatialWorld, a city-scale interactive world connecting streets and airspace to enterable two-story interiors. SpatialRT compiles static geometry and global illumination in seconds into one shared O(1) GPU scene cache, fusing it in CUDA registers by metric depth with dynamic robots, objects, and peer agents stepped by any physics backend. Compatible with Unreal Engine 5, Isaac Lab, RoboLab, and MuJoCo in two lines of Python, SpatialRT unlocks 65,535 concurrent worlds (64x over workstation peaks) at 1.01M FPS (208x-2,466x over complex-scene simulators) across datacenter and desktop GPUs. SpatialWorld unites 17,288 indoor venues, 50,202 automatic doors, and 2.07M+ graspable objects with Matterport3D, InternScenes, OpenFlyV2, and SpatialWorld-Bench. Across multi-GPU clusters, SpatialRT delivers 342x-1,427x photorealistic simulation acceleration (378x on 48 GPUs; 397.7x on 1.1B OpenFlyV2 VLA rollouts), speeds up online RL and interactive imitation by 41.3x-140.9x, and enables co-resident 6B world-action model post-training on headless 80 GiB GPUs (5.6x render, 3.3x coupled speedup) with zero-shot transfer to live Unreal Engine this http URL the code and project page: this https URL

---


### 99. [How Does AI-Empowered Socratic Questioning Influence Students' Trust and Reliance?](https://arxiv.org/abs/2612.14610)

**<font color=#1a73e8>作者：</font>** Sihan Sun, Yankun Ma, Zhihao Cui 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Many students' blind trust in generative AI has raised concerns about over-reliance and cognitive offloading in AI-assisted learning. This study distinguishes between destructive trust and critical trust. Destructive trust refers to trusting AI primarily for its convenience, efficiency, or apparent effectiveness, which may lead to over-reliance and adverse learning outcomes. Critical trust, in contrast, involves careful evaluation, awareness of AI limitations, and a balance between confidence and questioning. We developed a Socratic Questioning AI Agent that defers direct answers and engages students through six types of Socratic questions to explore whether this approach can promote critical trust. We examined how 40 postgraduate students used and responded to the designed agent. Self-reported questionnaire results showed an increasing trend in trust, a significant decrease in perceived ease of use, and no significant change in reliance. Further analysis of students' reflective writing revealed active cognitive engagement while using the agent, consistent with critical rather than destructive trust. These findings suggest that the pedagogical design may reshape the typical relationship between trust and reliance in AI-assisted learning.

---


### 100. [Multi-Granular Tree Memory: Preserving Temporal Locality for Long-Term Conversational Agents](https://arxiv.org/abs/2612.14626)

**<font color=#1a73e8>作者：</font>** Qixuan Sun, Yue Que, Bowei He 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Long-term memory is essential for agents operating across extended interactions. Recent systems increasingly implement this capability through elaborate architectures, including graphs, hierarchies, operating-system abstractions, and multi-agent controllers. However, many still construct memory by extracting atomic records from individual turns or overlapping windows and reconnecting them afterward. This atomize-then-reconnect workflow creates two problems. First, reliable extraction often requires surrounding dialogue, so the same context is repeatedly supplied across generative writes, increasing construction cost. Second, separately writing facts extracted from the same local event within a complex memory architecture can scatter atomic evidence across different memories, discarding natural temporal locality without ensuring accurate reconnection. To jointly address both problems, we introduce Multi-Granular Tree Memory (MGTM), a simple two-level architecture built around temporal locality. MGTM partitions the interaction stream into disjoint adjacent write units. Each unit is processed once to produce a parent summary and its atomic child facts. At query time, a summary hit contributes all child facts to the candidate pool, while dense and BM25 retrieval supplies cross-unit evidence. This design reduces write cost while exploiting temporal locality. Across three benchmarks spanning textual and visual memory, MGTM achieves leading LLM-judge scores using at most 22.3% of the write-stage generative tokens of many comparably accurate memory baselines, showing that efficient long-term memory need not require complex global structures.

---


> [!TIP]
> 当前位于：**51-100**（第 2/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-235](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
