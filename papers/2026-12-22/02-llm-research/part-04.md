# 🧠 大模型相关研究 | 2026年12月22日

> 本类共 **249** 篇论文：已确认 **237** 篇，待复核 **12** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**151-200**（第 4/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-249](./part-05.md)

---

### 151. [Recovering Unlearned Information in LLMs via Inter-Layer Guidance Decoding](https://arxiv.org/abs/2612.30611)

**<font color=#1a73e8>作者：</font>** Wenxuan Li, Jialei Fan, Geng Hong 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> LLM unlearning aims to remove sensitive or copyrighted knowledge introduced during pretraining without full retraining. However, prior work shows that limited post-unlearning updates may recover supposedly forgotten content. We investigate the mechanism behind this reversibility by tracing target-related signals across layers during generation. Our analysis reveals a clear rise-and-fall pattern in late layers: the target signal builds through late-intermediate layers and peaks just before the final layer, only to be sharply suppressed at the final decoding step. This superficial unlearning effect exposes an inference-time recovery channel. Motivated by this abrupt reversal, we introduce Inter-Layer Guidance Decoding (IGD), which recovers target information by reusing pre-suppression evidence at inference time without parameter updates. We further observe a central-concept recall pattern, with shared target-related concepts emerging in intermediate layers. Building on this observation, we introduce IGD with Concept Injection (IGD-CI) to amplify the intermediate signal and further improve recovery. Experiments across three benchmarks and diverse unlearning paradigms show gains of up to 13.6 percentage points for IGD-base and a further 27.3 points for IGD-CI on Harry Potter. Strong results on TOFU and WMDP support layer-wise inference-time recovery as a practical attack surface for LLM unlearning.

---


### 152. [THIRD-ARC: Diagnosing Perceptual Bottlenecks of LLM Agents in Interactive Games with Unknown Rules](https://arxiv.org/abs/2612.30616)

**<font color=#1a73e8>作者：</font>** Jin Nakamura, Naoki Takahashi, Yoshihide Sawada 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We introduce THIRD-ARC, a framework for evaluating LLM agents' perception via their action-selection reports, using textual integer-grid observations in ARC-AGI-3, which is a benchmark of interactive games with unknown rules, controls, and goals. It automatically labels screen changes and uses an LLM judge to compare them with agents' reports, identifying omissions, inaccurate descriptions, and unsupported claims; it evaluates what agents write, not their internal states. Across four models, errors vary by model and change type; even explicitly reported changes are sometimes misdescribed. To test whether detected errors hinder progress, we resume execution from identical states and histories, with and without a message describing a selected unreported or misreported change. The intervention improves reporting accuracy for the selected changes and increases aggregate level attainment in both Qwen3.8-Max and Opus5, consistent with the diagnosed errors having limited progress at some of the tested points. Code and data are available at this https URL.

---


### 153. [From Deterministic Routing to Agentic Systems: Operational Trade-offs in a Voicebot](https://arxiv.org/abs/2612.30628)

**<font color=#1a73e8>作者：</font>** Luca Bernecker, Oskar Rasmusson, Marcel Urrutia Nilsson 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Does an agentic design improve the opera- tional performance of an LLM-based customer- support voicebot, and at what cost? Field evi- dence is thin. We answer in production, with a two-week A/B test at IKEA in Australia, Italy, and Sweden. It compares a flow-based baseline, which follows predefined steps, with an agen- tic rebuild in which a language model decides which tool to use at each step. The agentic pipeline lifts the recorded containment rate, the share of calls that end without a handover, er- ror, early hang-up, or repeat contact within 30 minutes, by +148% overall (p<.001), with in- creases in every market. The trade-offs: repeat contact within 30 minutes is 20% higher, me- dian interactions run 67% longer, and median backend response time increases by 110%. A separate cost analysis of the revised combined- judge design finds an agentic turn about 40% cheaper than a flow-based topic turn, but con- versations contain more turns, so model cost per conversation is about 1.8 times as high. The agentic deployment is thus associated with higher containment; whether it improves cus- tomer resolution remains open. Results are relative changes only.

---


### 154. [When Medical Attributes Disagree: Testing Query-Specific Visual Judgment in Vision-Language Models](https://arxiv.org/abs/2612.30638)

**<font color=#1a73e8>作者：</font>** Ruibo Hou, Wenhao Xu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Which of two pulmonary nodules shows more spiculation, and which shows more lobulation? The same nodule may rank higher for both features, or each may rank higher for one. We asked how often vision-language models make two correct comparisons on the same image pair, one for each of two medical attributes. We evaluated five open-weight models from the Qwen3-VL and Gemma families, four general-purpose and one medically adapted, on 344 image pairs from lung computed tomography (CT), dermoscopy and breast ultrasound. For CT, models saw one axial slice per nodule, whereas readers rated the original examinations. Of 183 pairs with two questions, the reference annotations favoured the same image on 91 pairs and different images on 92. We presented the images together, asked each question separately and averaged candidate probabilities across four combinations of image order and answer mapping. All five models answered both questions correctly more often when the reference choices agreed (45-52 of 91 pairs) than when they differed (11-28 of 92). Across models, mean accuracy per question differed between groups by 4.0-15.4 percentage points and joint accuracy by 25.6-37.5 points. On pairs with different reference choices, majority voting on generated answers to the original questions resolved both questions in 264 of 460 model-pair observations. On this subset, voting and probability averaging differed on just one of 528 choices. Joint accuracy shows how often both comparisons are correct on pairs with two resolved choices. Coverage shows what fraction of all pairs contribute to that estimate.

---


### 155. [Not All Fakes Are Equal: Grading AI-Generated Image Detection by Content Sensitivity](https://arxiv.org/abs/2612.30652)

**<font color=#1a73e8>作者：</font>** Simone Teglia, Davide Bazzana, Claudio Schiavella 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Not all fake images are equally dangerous: a fake landscape does little harm, while a fake disaster can move public opinion. The most harmful fakes show war, disasters, violence and injury, and such emotionally charged content is also the most likely to spread. Yet AI-generated image detection benchmarks treat all images as equally important. To address this gap, we introduce the Content Sensitivity Scale (CSS), a four-level scale from everyday to graphic content that draws on insights across disciplines and ranks images by the harm a wrong authenticity verdict would cause. On this scale we build GREVE (GRaded EValuation of dEepfakes), a dataset of 78K real and AI-generated images taken from 8 different public sources and generated with more than 70 generator variants. Real and fake images are balanced at every level, with JPEG quality matched to the real images. We also introduce two new metrics: content-aware accuracy and AUC (caAcc and caAUC), which weight each level by its sensitivity so that errors on graphic content count most. We benchmark 25 publicly available detectors and 7 vision-language models: only 8 detectors reach at least 70% mAUC and 60% accuracy, and most detectors degrade as content becomes more sensitive, showing the need for detectors that remain reliable where the truth of an image matters most.

---


### 156. [Agentic Proofreading for Live-Cell Microscopy Tracking](https://arxiv.org/abs/2612.30657)

**<font color=#1a73e8>作者：</font>** Yu Zhou, Justin Sonneck, Hang Yin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Live-cell tracking in time-lapse microscopy is an essential task in modern biomedicine for studying cell migration, proliferation, and lineage dynamics. Yet mainstream analysis software still relies predominantly on a two-stage segmentation-then-linking pipeline. In practice, upstream segmentation errors such as merged cells, split fragments, and missed detections directly trigger downstream linking and division failures that even error-aware linking algorithms alone cannot fully resolve. Reliable tracking therefore remains a human-in-the-loop process, in which researchers iteratively retrain segmentation models, manually compare linking algorithms, and correct remaining errors by hand. To help experts reduce the tedious manual proofreading required in live-cell tracking, we introduce a vision-language model (VLM) agent framework that repairs initial tracking outputs by jointly resolving segmentation, linking, and division errors. Our contribution is three-fold. (1) Method: we build an agentic repair harness that equips a VLM with tools to actively inspect cell morphology and motion trajectories and directly correct tracking errors. (2) Benchmark: we construct a multi-collection tracking-repair benchmark to systematically evaluate how current VLMs handle tracking errors across imaging modalities and cell types. (3) Model: we fine-tune a compact open-weight VLM for local deployment that narrows the gap to proprietary frontier models and generalizes to unseen datasets. We hope this work helps close the last mile between automated cell tracking and reliable downstream quantitative interpretation in biomedical studies.

---


### 157. [Gated Task Arithmetic: Controlling Task-Specific Input Information Flow in Model Merging](https://arxiv.org/abs/2612.30663)

**<font color=#1a73e8>作者：</font>** Seungho Lee, Kyungsu Lee, Zuchi Bazarvaani 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Data-free model merging combines multiple fine-tuned models into a single model without access to the original training data. A central challenge is to preserve task-specific knowledge while reducing interference among task vectors. Existing methods typically modify task vectors without explicitly controlling which input representations they act on. After merging, each task vector may therefore act on representations associated with other tasks. We propose Gated Task Arithmetic (GTA), which assigns a task-specific input gate $G_t$ to each task vector $\tau_t$. GTA forms the gated task vector $\widetilde{\tau}_t = \tau_t G_t$ and sums the gated task vectors. Each task-preserving and interference-suppressing gate (PSI-Gate) aims to preserve input representations of its own task while suppressing those of other tasks. We derive surrogate inputs from the scaled right singular vectors of each task vector. Starting from the identity matrix, we optimize each gate for a finite number of steps using a PSI surrogate loss defined on these inputs. The gates are absorbed into the merged weights, so they require no additional computation at inference time. Under row-shared Adam-type updates, we characterize the identity-preserving spectral bias of this finite-step optimization. We also show that the optimal PSI-Gates yield the closed-form ACTMat merge when task-vector Gram matrices are used as covariance estimates. We evaluate GTA on ViT models for image classification, LLaMA models for text classification, and Qwen2 models for reasoning. On the 20-task ViT-B/16 benchmark, GTA achieves an average accuracy of 83.38% and a task recovery rate of 74.1%, compared with 78.31% and 58.1% for TSV.

---


### 158. [Learning to Resist Poisoned Memories: An Empirical Analysis](https://arxiv.org/abs/2612.30670)

**<font color=#1a73e8>作者：</font>** Qianshan Wei, Zheming Zhang, Zechen Li 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> LLM-based agents improve their capabilities by storing and reusing prior experiences as memory, but this reliance also creates an attack surface for memory poisoning. Existing safeguards address this threat by screening retrieved memories before they are used for agent reasoning and action. While effective, this paradigm treats memory safety primarily as an access-control problem: it determines which memories are exposed to the agent, but does not teach the acting policy how to respond when untrusted information remains in context. Our core idea is that the agent itself should learn how retrieved experience ought to influence its behavior, rather than rely solely on an external component to determine which memories it may observe. The decisive event is not retrieval alone, but whether a memory is incorporated into the agent's reasoning, planning, or action. Based on this insight, we propose On-Policy Counterfactual Reflection (OPCR), a reinforcement-learning framework that internalizes contextual memory trust into the acting policy. OPCR trains the agent to reflect on memory use within its own on-policy trajectories and converts a high-quality, human-verified set of context-dependent memory-use annotations into behavioral learning signals. Reflection is used only during training and removed at inference, allowing the trained agent to operate through its original task interface without an external classifier or an additional model call. Experiments under AgentPoison and MINJA show that OPCR substantially reduces the behavioral influence of poisoned memories and downstream attack success while preserving clean-task utility and, in some settings, even improving task accuracy. These results suggest a shift in memory safety from filtering retrieved memories to aligning how agents use them.

---


### 159. [Strategy Discovery, APE-Systems and Provable Separation from Planless LLMs](https://arxiv.org/abs/2612.30682)

**<font color=#1a73e8>作者：</font>** Colin Sandon, Kirill Brilliantov, Denys Pushkin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The use of intermediate planning steps can significantly enhance the reasoning of LLMs. Two fundamental questions now arise: (1) how can models learn such latent steps when training data lacks explicit annotations or rewards for them, and (2) are these steps necessary at all, or can alternative or scaled training strategies with standard LLMs suffice? These questions are especially critical in scientific discovery, where abstract concepts are to be uncovered from specific solutions, and in long-horizon assistance tasks, where execution traces may mask the coordinating strategy. The key object of interest here is the latent solution strategy that renders a solution easier to generate. Whether a conventional plan, task decomposition, or proof strategy, we refer to such an algorithmic latent variable as a plan. This paper conducts a foundational study on models generating and conditioning on such latent plans.
We first formalize the structural gap between planless and planning autoregressive models (such as LRMs with retained chain-of-thought). We prove a strong computational separation between these, showing that planless models cannot solve certain tasks in poly-time that planning models can. This gap cannot be bridged by better training strategies such as curriculum learning, unlike star-graph traversal. Planning models are thus strictly necessary for efficient reasoning.
We then address the key challenge of learning latent plans without direct supervision. We introduce Abstractor--Planner--Executor Systems (APEs), which train three LLMs in a coordinated manner to abstract actionable plans from solution traces. We establish a formal separation between APEs and single LLMs: on a clique detection task, APEs learn the target solution distribution in poly-time, whereas poly-sized planless LLMs fail under computational hardness assumptions. Experiments validate this result.

---


### 160. [Learning Dynamics for Feedback-Aware Recursive Self-Improvement](https://arxiv.org/abs/2612.30693)

**<font color=#1a73e8>作者：</font>** Xinrui Chen, Feihu Che, Ou Wu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Language models can improve by repeatedly generating and learning from verified solutions. In this parameter-level recursive self-improvement (RSI) loop, each updated learner generates the next round's supervision. Budgeted update selection must account for feedback between learners and their material: immediate or shared material evaluation can miss it, while exhaustive evaluation duplicates training. We introduce PRELUDE, which uses learning dynamics to propagate learner and material effects along one shared reference continuation, predict future performance, and continue at most one alternative. We prove first-order ranking reversals with entirely correct solutions and derive error bounds certifying optimal selection in an explicit softmax self-training family. A cost criterion characterizes savings over exhaustive evaluation. At matched total compute budgets across seven mathematical reasoning benchmarks on Qwen3-4B-Base and OLMo-3-7B-Base, PRELUDE-RFT improves cumulative accuracy gain ($\sum\Delta$) over Iterative RFT by $28.37$ and $21.98$ percentage points, while PRELUDE-GRPO improves $\sum\Delta$ over GRPO by $34.99$ and $31.28$ percentage points.

---


### 161. [EvoLog: Tracking Knowledge Evolution with Logs for Retrieval-Augmented Generation](https://arxiv.org/abs/2612.30707)

**<font color=#1a73e8>作者：</font>** Yuan Ren, Gang Zhou, Nan Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Corpus evolution in retrieval-augmented generation (RAG) systems causes retrievers to return facts that have since changed or become outdated, leading generation models to produce incorrect answers. Existing methods typically address this issue indirectly through index rebuilding, append-only updates, or heuristic downweighting, without explicitly modeling the state transitions in knowledge validity triggered by corpus updates. We argue that outdated knowledge is fundamentally a state-tracking problem. Linking each update to the corresponding existing knowledge and explicitly recording its state transitions in an evolution log allows the retriever to directly identify and exclude invalid information. This reduces reliance on the generation model to distinguish invalid evidence after retrieval. Based on this insight, we propose EvoLog, a log-driven RAG framework for dynamic knowledge bases. EvoLog preserves original documents as direct evidence for retrieval and generation, while evolution logs model the relationships between them as they evolve. It organizes query-specific views of original evidence together with logged evolution information, incorporating knowledge evolution into both retrieval and generation. Experiments on multiple dynamic RAG benchmarks show that EvoLog improves answer quality under outdated-evidence interference and source deletion and restoration, with an F1 gain of 22.43 points over Matched Vanilla on HoH. In addition, EvoLog supports efficient incremental updates by avoiding full index rebuilding.

---


### 162. [TypeBridge: Bridging Electrode Geometry and Temporal Dynamics for Continuous sEMG Typing Across Users](https://arxiv.org/abs/2612.30708)

**<font color=#1a73e8>作者：</font>** Chenhao Wu, Satoshi Konishi, Wuqiang Yang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Wrist-worn surface electromyography (sEMG) enables text entry on wearable devices without cameras or a "physical" keyboard. However, continuous typing is difficult to decode across users because muscle signals vary with the wearer and sensor placement, while successive keystrokes overlap in time. Continuous processing must also be efficient. We present TypeBridge, which adapts signal statistics, preserves electrode geometry, and models typing dynamics. TypeBridge uses preceding unlabeled signals to adapt each wrist's channel statistics, then applies an ordered cycle-graph encoder to capture local activity while preserving its position around the wrist. A duration-aware Mamba-2 backbone and gated attention integrate information from both wrists over time for character decoding. On the official emg2qwerty test set, TypeBridge achieves a cross-user character error rate of 35.90% with greedy decoding and 27.08% with a 6-gram character language model, at a neural computation cost of 0.230 GMAC/s. With user-specific personalization, the error rate reaches 3.24% with the language model. These results show accurate and efficient continuous text input for wearable consumer devices.

---


### 163. [Conversational Commitments as Lexical Priors for Gender Judgments in Large Audio-Language Models](https://arxiv.org/abs/2612.30709)

**<font color=#1a73e8>作者：</font>** Sieun Choi, Byeongmin Kang, Minho Sohn 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large audio-language models (LALMs) increasingly operate in multi-turn settings, yet speaker judgments are typically evaluated as independent decisions. We investigate whether a later gender judgment of the same speaker systematically differs under opposing earlier conversational commitments despite unchanged acoustic evidence. We introduce a paired evaluation protocol that varies responses to speaker-trait queries and uses a speaker-irrelevant control condition to distinguish trait-specific lexical structure from generic response-history effects. Subsequent gender judgments differ systematically across prior trait-commitment conditions in four LALMs from three model families. After subtracting the matched response-history control, the remaining shifts are strongly structured by trait semantics. On an expanded 51-word evaluation with Qwen2.5-Omni, these shifts closely track human gender-association ratings (r = 0.90), and the contrast between male- and female-associated words remains after matching for valence, arousal, concreteness, and familiarity. Much of the word-level structure also remains when speech is replaced by transcripts, while layer-wise analysis shows that the corresponding representational separation becomes reliably detectable in later decoder layers. These results suggest that conversational commitments can act as lexical priors on subsequent gender judgments rather than merely altering the interpretation of acoustic evidence. More broadly, they highlight the need to evaluate multi-turn voice systems under conversational history and to control for generic response-history effects.

---


### 164. [Baton: Cross-Model Cache Reuse for Hybrid Language Models](https://arxiv.org/abs/2612.30710)

**<font color=#1a73e8>作者：</font>** Wenqi Zeng, YuAng Chen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reusing a prefix across hybrid language models requires transferring recurrent memory alongside attention keys and values. We introduce Baton, a translator for complete hybrid caches across models with different depths and recurrent-state geometries. Baton initializes a bilinear state map from token-level correspondences and refines it with anchored alternating least squares, alongside ridge maps for attention and convolution caches. All maps are fitted on unlabeled text with frozen language models and no gradient descent. Across four directions among Qwen3.5-4B, 9B and 27B, Baton retains 70--96% of the native prefix benefit in next-token loss and recovers 73--89% of the F1 gained by reading a document. In H200 latency benchmarks with resident source caches and maps, handoff takes 9--29% of target prefill time at 128K tokens. Code is available at this https URL.

---


### 165. [Evaluation of LLMs from a Preparation for Teacher Recruitment](https://arxiv.org/abs/2612.30714)

**<font color=#1a73e8>作者：</font>** Yukihiro Katada, Yasuo Narukawa  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The Curriculum Guidelines established by Japan's Ministry of Education, Culture, Sports, Science and Technology serve as the standard for educational curricula in Japanese schools and are legally binding. In teacher training programs at Japanese universities, it is essential for students to accurately master the terminology used in the Curriculum Guidelines. In this study, we had a large language model (LLM) answer fill-in-the-blank questions extracted from the Curriculum Guidelines and evaluated its performance regarding accuracy. The experimental results confirmed instances of hallucinations, such as the LLM generating answers using terminology that did not align with the Curriculum Guidelines or skipping certain questions. In particular, for questions the model could not answer correctly, we conducted a follow-up experiment in which we provided the Curriculum Guidelines as an attachment to the LLM before it generated its response. As a result, while accuracy improved, no model was able to answer all questions completely correctly. One possible reason for this is that generative AI is primarily trained on English, infers based on an internal representation similar to English, and then outputs the result in the target language, such as Japanese. Therefore, the mathematics section of the Curriculum Guidelines for which no English version has been published may be more challenging for the model than the General Provisions section. Since the text is being translated from English to Japanese, the model may be generating expressions that resemble the terminology used in the Curriculum Guidelines but are not exact equivalents

---


### 166. [Community Alignment for AI Community Note Writing](https://arxiv.org/abs/2612.30715)

**<font color=#1a73e8>作者：</font>** Haiwen Li, Soham De, Xiaoyang Cao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) can generate contextual notes to address potentially misleading online content, but determining when and what additional context would be helpful remains challenging. This is a key challenge in crowdsourced fact-checking communities such as X Community Notes, where contributors with diverse viewpoints typically disagree. Inspired by Reinforcement Learning from Human Feedback, we develop the community-aligned writer (CA writer). This writer learns from historical community evaluations to predict individual evaluations and aggregates these predictions to guide note writing and submission toward helpfulness across perspectives. In a 45-day study conducted via Community Notes' AI Note Writer API, the CA writer increased the production of "Currently Rated Helpful" (CRH) notes, notes that are rated helpful across perspectives and are therefore displayed publicly alongside the post on X, by 29.7% relative to a strong prompted-LLM baseline using the same underlying model (6.73% versus 5.19% of assigned posts). The results suggest that the CA writer better identified when to contribute. On posts where the writers disagreed about whether to propose notes, 11.4% of CA-only submissions reached CRH, compared with approximately 2% of baseline-only submissions. Such selectivity matters because an effective writer adds notes to posts that need context without overloading raters with notes on posts that do not. These findings demonstrate how historical community feedback can guide AI contributors to identify and draft notes that many people on X will find helpful, including people with different points of view.

---


### 167. [Perceived Role Fidelity of LLM-Generated Internal Family Systems-Inspired Inner-Part Utterances](https://arxiv.org/abs/2612.30717)

**<font color=#1a73e8>作者：</font>** Adrian Ryser, Tim Schlippe  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly used in reflective and mental-health-adjacent applications, including systems that externalize internal voices or simulate psychologically meaningful inner parts [1]-[4]. However, it remains unclear to what extent current LLMs can produce utterances that humans perceive as faithful to psychologically grounded inner-part constructs. To address this gap, we investigated LLM-generated utterances intended to represent three IFS part categories---Manager, Firefighter, and Exile---and the Self [5], [6]. We derived role descriptions for these constructs from prior IFS literature and prompted four LLMs (GPT-5.2, Claude Sonnet 4.5, Gemini 3 Pro Preview, and DeepSeek V3.2) to generate short first-person utterances for two everyday affective scenarios. We then conducted a user study in which 85 participants selected which LLM-generated utterance they perceived as best fitting the target inner part, with an additional "none fits" option. Our evaluation focused on perceived role fidelity rather than therapeutic effectiveness. Across the evaluated utterance set, GPT-generated utterances received the highest overall selection rate, whereas Claude-generated utterances were selected most often for the Self. The Exile showed the highest none-fit rate, suggesting that some inner-part utterances may be harder to generate convincingly or harder for participants to recognize than others. We discuss implications for affective computing, psychologically grounded LLM evaluation, and the ethical boundaries of using LLMs for self-reflection support.

---


### 168. [Linear Token Unlearning: A Zero-Dependency Framework for Multimodal LLM Unlearning](https://arxiv.org/abs/2612.30720)

**<font color=#1a73e8>作者：</font>** Hong kyu Lee, Ruixuan Liu, Li Xiong  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Machine unlearning aims to eliminate the influence of designated training data from a model to preserve user privacy or remove unsafe content. For multi-modal large language models (MLLMs), this requires removing cross-modal and uni-modal knowledge; however, most existing MLLM unlearning frameworks only address the cross-modal case. Furthermore, these methods rely on external resources such as retain sets, auxiliary models, or human annotations to guide the unlearning process, significantly limiting their practical applicability. To address these shortcomings, we propose Linear Token Unlearning (LTU), a fast, resource-free token-level optimization framework capable of removing both cross-modal and uni-modal knowledge. LTU employs a first-order linear approximation to identify the tokens causally linked to the memorization of a given sequence in an efficient single-backward pass while avoiding the perturbation bias of prior brute-force scoring; it performs targeted token-level optimization on these tokens to remove the cross-modal and uni-modal knowledge. Experimental results demonstrate that LTU achieves up to a 7$\times$ improvement in forget quality over existing MLLM unlearning baselines while maintaining comparable model utility. To the best of our knowledge, LTU is the first MLLM unlearning framework that removes both cross-modal and uni-modal knowledge without reliance on any auxiliary resources.

---


### 169. [A Tiny Head Is All You Need: Quality Estimation Head for Frozen LLMs](https://arxiv.org/abs/2612.30741)

**<font color=#1a73e8>作者：</font>** Tu Anh Dinh, Liling Tan, Christian Federmann  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Quality Estimation (QE) aims to provide an estimated quality score alongside a model's output. Prior work has shown that self-evaluating, model-intrinsic QE methods can be more robust in out-of-domain settings than a general external evaluator. In this work, we propose TokenGauge, a model-intrinsic QE head trained on top of a frozen language model. TokenGauge operates at the token level: it takes the model's last hidden state together with the unembedding vector of a candidate token, and predicts whether that token is the correct next output token, yielding a per-token quality score. The head is trained on the same next-token prediction data that the base model was trained on, which makes its scores reflect the actual knowledge of the underlying language model. We find that TokenGauge correlates well with translation quality in-domain, and is more robust than supervised QE out-of-domain, while generally outperforming the model's own softmax probability. It also flags hallucinations in translations better than both the supervised CometKiwi and XCOMET-XXL-QE.

---


### 170. [Full Parameter Extraction on Multilayer Transformers with Discrete Token-ID Inputs](https://arxiv.org/abs/2612.30743)

**<font color=#1a73e8>作者：</font>** Zirui Chen, Jiaqi Zheng, Shi Tang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We present a full-parameter extraction attack that achieves high-precision numerical recovery on known-architecture Llama-2-style decoders---comprising token embeddings, sequential attention and feed-forward network (FFN) blocks, and an untied readout---by submitting only discrete token-ID sequences and observing full last-position logits. To the best of our knowledge, this is the first end-to-end extraction of all effective parameters of a multilayer Transformer with discrete token-ID inputs. Prior discrete-token attacks recovered only partial components, whereas existing full-stack extractions required continuous post-embedding vector inputs.
Our key mechanism is prefix dilution: repeating a background token forces all prefix states to coincide at every block, so a lag-one replacement injects an $O(1/n)$ perturbation without continuous control. For any fixed depth $L$ and $H$ heads per block, we prove that adjacent-length differences isolate a mixture of $LH$ rotary head profiles with $O(n^{-1})$ error, each traversing its ordered SwiGLU FFN suffix. Combining spectral separation, block assignment, an $\epsilon$-anchored readout metric, iterative SwiGLU peeling, and coupled refinement reconstructs the full decoder in one orthogonal basis.
We evaluate nine randomly initialized width-64 decoders in float64 precision---three at each depth $L\in\{2,3,6\}$---recovering all effective parameters with worst block-level relative Frobenius errors of $1.80\times 10^{-8}$, $3.02\times 10^{-8}$, and $7.49\times 10^{-8}$, held-out relative logit errors below $3.7\times 10^{-9}$, and 100% top-1 agreement across all 88,776 test positions. Each six-block model uses $2^{20.47}$ distinct queries (worst head--band error $1.70\times 10^{-7}$), matching top-1 predictions on all 1,280 unseen short sequences and all 12,288 positions of three long sequences.

---


### 171. [SimPhysQA: Evidence-Bound Language Annotation of Physical Simulations for Grounded Scientific Question Answering](https://arxiv.org/abs/2612.30746)

**<font color=#1a73e8>作者：</font>** Ashraf Abdul-Muumin, Yuxin Zi, Mohammed Yusuf Mujawar 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Simulator-grounded question answering is not new: physical-reasoning benchmarks already pair simulated videos and driving scenes with generated questions. What remains scarce is a reusable language layer that describes dynamical rollouts at trajectory and timestamp level while preserving explicit links to simulator evidence. We introduce SimPhysQA, a resource and annotation pipeline that adds this layer to physics-simulator trajectories from four domains: robotic arm, driving, object pushing/stacking, and tethered loads. An LLM writes trajectory summaries and per-timestamp descriptions from a projection that contains only permitted public evidence. Each sentence carries JSON-pointer bindings to source fields, deterministic code adds event and controller descriptions, and validators check bindings, numerical fidelity, units, frames, timestamps, and specified unsupported-assertion patterns. In a focused audit, three reviewers independently judged 100%, 83%, and 87% of 140 annotation packets acceptable. On these records, SimPhysQA builds five question families, each with its own public/private evidence contract: direct observation, prediction, counterfactual intervention backed by matched re-simulation, explanation of a supplied comparison, and clarification of under-specified queries. We evaluate nine local, tool-free LLM configurations of five models, plus two matched language ablations, on a balanced 200-item core. End-to-end success reaches 92.5% on direct readout but at most 12.5% on prediction and 35.0% on counterfactuals. These failures split into abstentions, output-contract violations, and incorrect values. Removing only the generated language lowers Qwen3-8B's direct-readout success by 20.0 points. We document every executed prompt, schema, and setting so that the annotation and the evaluation can be reproduced.

---


### 172. [Benchmarking and Developing Optimized Agentic AI Workflows for Enterprise Customer Service in Dual-Control Environments](https://arxiv.org/abs/2612.30753)

**<font color=#1a73e8>作者：</font>** Ahmad Rizki, Fadhlan Nazhif Azizy, Ayu Purwarianti 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In online Customer Service Automation, the evaluation of Large Language Models (LLMs)-based Agentic AI systems remains a critical challenge due to the lack of interactive environments that capture real-world stateful constraints. This paper presents an interactive evaluation platform built upon the $\tau^2$-Bench Dual-Control Environment framework. We construct 87 unique multi-turn evaluation scenarios by masking sensitive data from historical customer service logs of PT Qiscus Tekno Indonesia and extracting recurring interaction patterns through an automated generation pipeline. Under this platform, we conduct a comprehensive comparative analysis of four state-of-the-art agentic workflows implemented with the LangGraph framework: ReAct, Reflexion, Plan-Execute-Verify (PEV), and Tree of Thoughts (ToT). Based on empirical insights regarding the trade-offs of these baselines, we propose AURA (Adaptive Unified Routing Agent), a hybrid workflow that leverages a model-based route classifier to dynamically route queries. Simple queries are handled by a lightweight ReAct route, policy constraints are audited by a Reflexion route with a dedicated quality judge, and transactional sequences are executed by a modified PEV route using batch tool calls. Our experimental results across 174 simulations demonstrate that AURA outperforms all baselines, achieving a 73.0% Pass^1 rate and 69.0% Pass^2 rate while maintaining a highly cost-effective average operational cost of USD 0.0160 per task, achieving an optimal balance between performance and operational efficiency. We also provide a detailed qualitative failure analysis of edge cases, revealing critical insights into context retention and recovery behavior.

---


### 173. [SensitiveLLMs: Privacy and Bias Control using NER applied to AI Recruitment](https://arxiv.org/abs/2612.30756)

**<font color=#1a73e8>作者：</font>** Gonzalo Mancera, Daniel DeAlcala, Julian Fierrez 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The advancement of Natural Language Processing (NLP), driven by Large Language Models (LLMs), has enabled real-world applications but raises ethical and legal concerns regarding personal data pro- tection, exposure of sensitive information, and transparency in data handling. Addressing these issues is essential for developing trustwor- thy AI systems. In this work, we investigate Named Entity Recognition (NER) for privacy-preserving training of LLMs. We propose a framework that uses NER to anonymize sensitive information, including personal identities, locations, and organizations, applicable to tasks such as recruitment, text classification, sentiment analysis, and text generation. Our evaluation on two LLMs, eight anonymization tech- niques, and seven datasets shows that privacy-preserving methods protect user data while maintaining competitive per- formance. These results highlight NER-based anonymization as a scalable solution for privacy-aware NLP pipelines. As a case study, we integrate the method into a bias-aware CV analysis tool for fair recruitment. The system leverages Privacy and Bias- aware LLMs (PBa-LLM) to detect and mitigate bias while ensuring anonymization of personal data. Overall, our findings contribute to trustworthy, fair, and privacy-aware AI systems in sensitive domains.

---


### 174. [EditForensics: Detection and Extraction of Edits in LLMs](https://arxiv.org/abs/2612.30760)

**<font color=#1a73e8>作者：</font>** Tommaso Paladini, Marc Damie, Federico Mazzone 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> As Large Language Models (LLMs) are increasingly trusted by users and companies, and employed in automated pipelines, undisclosed modifications to their parameters can have serious consequences. In particular, recent model editing techniques enable low-cost, targeted modifications to an LLM's behavior, making them an attractive mechanism for injecting misinformation or triggering targeted outputs upon specific queries. Existing countermeasures rely on prior knowledge about the editing process that is rarely available in real-world environments. Yet, agnostic detection is challenging because edits are sparse and highly specific. This paper presents EditForensics, a framework for detecting and extracting model edits without attack-specific prior knowledge. Our approach leverages three traces left by editing techniques. First, edited weight matrices show distinctive spectral properties; second, prompts targeting edited knowledge produce larger activations in such weights; and third, the edited response can be revealed even without having the full attacker's query. Combining these observations, EditForensics detects edits and extracts their behavior, enabling further assessments of the edit intent and its potential impact. On a new benchmark dataset containing 603 models, EditForensics detects edited models with 98% accuracy, and shows that injected behaviors and their triggers can be partially or fully recovered without knowledge of the attacker's prompt.

---


### 175. [Polyphonic Agents: Scaling Multi-Agent Automated Discovery with Directive Divergence and Selective Convergence](https://arxiv.org/abs/2612.30761)

**<font color=#1a73e8>作者：</font>** Yihong Tang, Guilong Li, Chunwei Yang 等 18 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Many LLM agent frameworks for automated discovery have emerged recently. They usually bundle single-agent search and multi-agent orchestration designs into one system. Which component drives their gains remains underexplored. To study this, we build Agent Stave, an extensible and composable infrastructure that fairly evaluates these methods. It faithfully ingests task environments, single-agent search, and multi-agent orchestration methods from their source code, and then composes these designs and evaluates them under identical settings. We find that existing multi-agent methods do not consistently outperform their single-agent counterparts. Agents sharing progress without maintaining distinct search directions tend to converge early, while pruning agents by score can discard promising solutions that these agents are still developing. We propose Polyphonic Agents, where a hierarchy of orchestrators coordinates parallel agent tracks in separate workspaces. Each track has its own orchestrator and searches in isolation along an assigned direction (directive divergence). At scheduled migrations, each track's orchestrator decides whether to ignore, combine, or adopt promising candidates from other tracks (selective convergence). Polyphonic Agents achieve 906 cycles on Anthropic's kernel task and 99.1% density on polyomino packing, the best reported results to date, and outperform existing methods on eight diverse FrontierCS and FrontierOR tasks. Our analysis shows that agents combine strengths from migrated candidates while following their assigned directions, and a small-budget run can further indicate whether a task benefits from additional agent tracks. These insights provide practical value for real-world automated discovery within constrained budgets.

---


### 176. [Garbage In, Generated Insight Out? Why LLM-Based Visualization Needs Data Management](https://arxiv.org/abs/2612.30762)

**<font color=#1a73e8>作者：</font>** Christina Faßbender, Benjamin Greiner  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) and AI-assisted software development challenge a long-standing assumption in visualization research: that transferring a visualization technique into practice requires researchers to build and maintain complete visualization applications. Modern coding agents can increasingly generate interfaces, connect software libraries, transform data, and compose use-case-specific visualization workflows on demand. This raises the provocative possibility that generic visualization applications may become less important research artifacts.
We argue that this development does not eliminate the gap between visualization research and practical application, but shifts its bottleneck. Generated visualization systems still depend on data whose quality, structure, semantics, transformations, provenance, and usage constraints must be represented and managed correctly. While graphical interfaces may increasingly become generated and disposable, the underlying data infrastructure cannot.
Building on established data management principles and examples from the VIS literature, we identify the data management requirements of AI-assisted visualization and derive guidelines for designing visualization components that are reusable by both humans and AI systems. We propose a shift from sustainable visualization applications toward sustainable data and visualization infrastructure: persistent data, semantics, provenance, governance, and reusable visualization building blocks combined with dynamically generated, use-case-specific application layers.

---


### 177. [When Does Contrastive Distillation Help? Contrastive Learning Strategy and Student Architecture in Dialogue Summarization](https://arxiv.org/abs/2612.30771)

**<font color=#1a73e8>作者：</font>** Fadhlan Nazhif Azizy, Ahmad Rizki, Ayu Purwarianti 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Contrastive distillation from large language model teachers has emerged as an effective method for training small language models on dialogue summarization tasks. However, prior work has primarily evaluated this approach on encoder-decoder student models with fixed training resources, leaving its dependencies on training strategy and student architecture largely unexamined. We conduct an empirical investigation of LLM as teacher contrastive distillation along these two axes. First, we evaluate margin based contrastive learning across four resource configurations on BART-Base, applying pairwise Wilcoxon signed rank tests to assess statistical robustness. Second, we extend the comparison to a decoder only student (Qwen2.5-0.5B) under the canonical configuration. Our analysis reveals that the benefit of contrastive learning over standard finetuning is resource dependent: it emerges robustly only under sufficient data and training duration, where contrastive learning trades lexical overlap for semantic quality gains. The architectural extension reveals that the decoder only student exhibits differential sensitivity to contrastive objectives, margin variants achieve competitive performance on coherence, BERTScore, and consistency but do not yield the same broad improvements observed in the encoder-decoder model.

---


### 178. [AnnotateLLM: A Web Application Tool for LLM-based Text Annotation](https://arxiv.org/abs/2612.30774)

**<font color=#1a73e8>作者：</font>** Maxim Filimonov, Yuefeng Shi, Jose Camacho-Collados  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present AnnotateLLM, an interactive web application developed to support domain experts in various fields to use LLMs for text annotation purposes. The system combines a user-friendly interface with many LLM-specific settings that users can adjust to optimise their particular tasks based on accuracy, cost, and time necessary to perform annotations. Crucially, the tool enables users to understand the implications of different LLM choices and variations in their annotations. In this paper, we describe the system architecture, design, and demonstrate its effectiveness on real-world examples through annotating different datasets, while showing how AnnotateLLM can accelerate the annotation process and lower the barrier for non-experts to conduct their research.

---


### 179. [Anchoring Meaning, Controlling Linguistic Realization: Healthy-Control Mixing for Wernicke-Associated Transcript Generation](https://arxiv.org/abs/2612.30779)

**<font color=#1a73e8>作者：</font>** Yuming Zhuang, Jingyu Zhang, Lingxi Fan  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Controlled pairs of healthy and aphasic responses to the same question are useful for testing clinical NLP tools and building teaching examples in speech-language pathology (SLP), without recording new patients for every scenario. However, making a language model merely sound aphasic is not real control. A model can fake disfluency simply by dropping key facts or drifting off topic. To evaluate both meaning and style separately, we formulate paired conditional control: given one interviewer question, the model generates both a healthy-control (H) response and a Wernicke-labeled (W) response. Under strictly matched LoRA training budgets, we find a counterintuitive result: replacing 20% of W training data with H data (W:H=4:1, the strongest of our three tested ratios) outperforms 100% W-only training on W generation itself. On held-out speakers, Mix 4:1 raises W BERTScore F1 by +.044, paired content preservation by +.038, and condition separation by +.107. It also beats a matched-budget W/W control and replicates across LLaMA 3 8B, Qwen3.5-9B, and Ministral-8B. Blinded SLPs likewise rate Mix 4:1 outputs higher in semantic accuracy, closer to authentic W speech patterns, and lower in potential harm. These findings support semantic anchoring as a working hypothesis, where H and W denote text-only corpus streams rather than personal diagnoses.

---


### 180. [DynaCAST: Intervention-Grounded State for Long-Horizon Language Agents](https://arxiv.org/abs/2612.30799)

**<font color=#1a73e8>作者：</font>** Haoyu Wang, Guangyuan Dong, Liang He 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Long-horizon language agents need compact persistent state that preserves distinctions in past experience relevant to future decisions. Existing memory objectives emphasize retention or prediction without specifying which state differences should matter when goals, world conditions, or plans change. Learning such a criterion also requires comparing open-ended language actions across histories and keeping component-specific targets attributable to a global recursive metric. We introduce DynaCAST, which grounds persistent goal, world, and plan registers in controlled futures generated by executable goal, physical-world, and route interventions in resettable environments. We make these futures comparable through canonical action classes and frozen argument-binding distributions, and derive global and component Bellman targets from shared transport couplings and a common maximizing control, providing exact additive attribution of the global Bellman target while establishing contraction and covered-value preservation for the exact operator. Experiments across eight benchmarks with nine matched baseline/control comparisons across four model families (Qwen2.5-7B, Llama-3.1-8B, Gemma-2-9B-IT, and Mistral-7B-Instruct) isolate 1.6-3.1-point macro-averaged task-score gains from matched finite-horizon Bellman bootstrapping over direct Monte Carlo metrics in both state architectures, with intervention and register ablations identifying the contributions of executable controls and modular state, and exact checks on 24 enumerated delivery SCMs validating operator implementation.

---


### 181. [IterUI: Learning DOM-Grounded Local Visual Code Editing for UI-to-Code](https://arxiv.org/abs/2612.30813)

**<font color=#1a73e8>作者：</font>** Guanzhong He, Yunjia Qi, Zhen Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) can generate executable webpages from UI screenshots, yet correcting their remaining visual discrepancies remains challenging. Existing full-page refinement treats each correction as another page-generation step, leaving the correspondence between a local visual error and its responsible code implicit and potentially disturbing already-correct regions. We instead formulate UI refinement as local visual code editing, where each action pairs a grounded DOM component with an executable code update whose effect is evaluated after full-page rendering. Based on this formulation, we propose IterUI, a closed-loop framework that detects discrepancies between a reference screenshot and the current rendering, grounds them to DOM components, and generates targeted patches from localized visual evidence, component code, and ancestor layout context. IterUI masks non-target pixels while preserving the original image canvas, retaining the position and scale information needed for visual correction. Each patch is reintegrated into the complete page and accepted only after render-based verification. Because the framework requires only editable source code, browser renders, and the rendered DOM, it can also refine outputs from existing VLMs without updating their parameters. We further train IterUI-Coder-8B on refinement trajectories and optimize its code-generating actions using Group-Scored Relative Policy Optimization (GSRPO), which jointly evaluates groups of rendered candidates to construct comparative visual rewards. Across four UI-to-code benchmarks, using a test-time judge distinct from the training reward model, IterUI-Coder-8B achieves the highest VLM scores among the evaluated open-source models. On UIHTML, IterUI further raises its VLM score from 66.80 to 69.12.

---


### 182. [RestoreSteer: Adaptive Flow Control for Faithful Image Restoration](https://arxiv.org/abs/2612.30822)

**<font color=#1a73e8>作者：</font>** Jinwen Liang, Jie Liu, Jie Tang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Flow-based image editors provide strong generative priors for image restoration, but perceptually plausible outputs can deviate from the scene supported by a degraded observation, limiting restoration fidelity. We regard a restoration as faithful when it preserves scene information supported by the observation without reproducing the degradation itself. The available evidence and safely editable quantities change along the sampling trajectory: early states permit changes to scene formation but expose only coarse evidence; intermediate states provide more reliable boundaries while geometry remains editable; and late states support precise residual measurements but tolerate only small corrections. We introduce RestoreSteer, a training-free controller that matches the correction target and magnitude to these sampling phases. RouteCal redirects early scene formation using observation-supported structure and coarse appearance; StructAlign corrects persistent geometric disagreement after reliable boundaries emerge; and ObsRefine optimizes a bounded late latent residual through the frozen decoder and forward degradation model. Each stage evaluates bounded candidates before modifying the sampling state. RestoreSteer requires neither backbone retraining nor a fixed pseudo-clean target obtained by inverting the observation. Across six restoration tasks on Qwen-Image-Edit and FLUX.2, RestoreSteer improves PSNR, SSIM, and LPIPS over native sampling in every evaluated task-backbone setting. Component ablations further show complementary contributions from the three sampling phases.

---


### 183. [Where to Recompute: Learning Recoverability for Compute-Efficient LLM Reasoning](https://arxiv.org/abs/2612.30824)

**<font color=#1a73e8>作者：</font>** Haoyu Wang, Guangyuan Dong, Xiaoguang Zhu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Test-time computation strengthens large language model reasoning only when the additional work changes the answer that the system ultimately returns, so deciding where and how much to recompute is central to compute-efficient inference. Existing methods face two challenges in making this decision. First, they target candidate correctness, continuation progress, or search coverage, yet a frozen selector can reject a repair or let a higher-scoring error replace a correct answer, so better generation does not by itself yield a better returned answer. Second, question-level allocation does not directly estimate the post-selection value of retaining a particular prefix and assigning it a continuation budget. To address the first challenge, we propose Recoverability-Aware Value of Computation (RAVEC), which learns the post-selection repair and damage of each prefix intervention from randomized same-parent interventions with a frozen generator and selector, and we prove a selector-gating identity under which changing only the selector can reverse the optimal intervention. To address the second challenge, we develop finite-horizon control over reopening positions, suffix budgets, and stopping, prove that path information improves on the best coarser policy exactly when its decision value exceeds estimation regret, and sharpen within-parent action ordering through parent-centered fitting without additional rollouts. Across 14 open models and 12 benchmarks, RAVEC improves core macro accuracy over adapted persistent-pool search (PB-SMC) by 1.34 points on average at equal expected operations, and at matched accuracy it reduces computation by 20.8% on MATH-500 and 25.4% on LiveCodeBench, and by 8.9% and 10.2% relative to a tuned full-pool PB-SMC variant with broader historical-prefix access.

---


### 184. [A Wrong Turn in Addition: Generation, Routing, and Correction of Arithmetic Errors in LLMs](https://arxiv.org/abs/2612.30827)

**<font color=#1a73e8>作者：</font>** Liuyuan Wen, Haotian Zhang, Wenya Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Despite rapid progress in mathematical reasoning, large language models remain surprisingly brittle on elementary arithmetic. We ask how a local arithmetic error becomes a persistent autoregressive trajectory, and whether evidence of that error survives after the model has committed to it. Using matched digit-preserved carry counterfactuals and causal interventions, we decompose multi-operand addition errors into generation, read-back routing, and downstream compatibility. Natural off-by-one carry errors are characterized by weakened carry-sensitive influence, while the emitted digit subsequently selects between local lower- and higher-carry continuation routes through a localized query--key interaction. Crucially, error propagation and error representation coexist: the model can continue along a wrong route while downstream states remain sensitive to whether the read-back digit is arithmetically compatible with its context. This delayed compatibility signal is visible in next-token behavior, entropy, and representation geometry, and enables a training-free mechanism-guided correction method that substantially improves exact-answer accuracy and outperforms most training-required baselines.

---


### 185. [Training-Free Speedup for Retrieval-Augmented Generation with Staged Parallel Speculation](https://arxiv.org/abs/2612.30830)

**<font color=#1a73e8>作者：</font>** Songwei Dong, Zihan Chen, Peng Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Retrieval-augmented generation (RAG) leverages external knowledge bases to enhance the quality of answers produced by large language models (LLMs). However, retrieving relevant documents from large-scale databases can be time-consuming, and existing RAG methods primarily focus on improving accuracy while often overlooking latency. In this paper, we introduce Staged Parallel Speculation (SPS), a training-free RAG framework that achieves substantial latency reduction without sacrificing answer quality. Unlike many prior approaches that rely on task-specific training or model modifications, SPS is a plug-and-play method that requires no changes to the underlying models. Our framework enables the inference and retrieval systems to run in parallel during staged retrieval, thereby eliminating frequent pauses in the inference process and significantly accelerating generation. Furthermore, at each retrieval-generation stage, SPS first uses a model to generate multiple candidate answer chunks in parallel and then selects the most reliable output based on self-consistency among the candidates, thereby further improving answer quality. Extensive experiments across multiple benchmark datasets show that SPS improves performance by 54% over Standard RAG while maintaining comparable latency and consistently surpasses training-free RAG baselines by achieving higher accuracy with at most 57% lower mean latency, while still reaching 96% of the performance of finetuning-based methods, making it a practical choice for deployment in latency-sensitive applications such as agentic systems, enterprise knowledge management, or healthcare support.

---


### 186. [EmbedKV: Scalable KV Cache Compression via Embedded Transform Coding](https://arxiv.org/abs/2612.30841)

**<font color=#1a73e8>作者：</font>** Xiaobo Zhao, Peng Yuan Zhou, Daniel E. Lucani  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A key-value (KV) cache stored remotely must be sent over links whose bandwidth differs between requests. Entropy-coded KV codecs such as CacheGen and KVTC fix their rate at encoding, so serving several rates means storing several copies. EmbedKV is an embedded transform codec that encodes a KV cache once. It decorrelates the channels of all layers with a Karhunen-Loeve transform, weights the distortion by the measured sensitivity, and entropy codes the coefficients as dead-zone bit planes on the GPU. The bit planes are ordered by rate-distortion slope as in JPEG 2000, so the complete segments of any prefix decode to a lower-rate cache. On eight LongBench tasks with Qwen2.5-7B and Llama-3.1-8B, one stream is statistically indistinguishable from the BF16 score from 0.5 bits per element (bpe, 32x) and keeps 95% of it at 0.13-0.24 bpe (67-123x). At 0.25 bpe it scores 57.5 and 60.9, on par with KVTC at twice the rate (57.9 and 60.3 at 0.51 and 0.52 bpe). On two vision-language models it is at most one point below BF16 at 0.25 bpe on seven of eight model-dataset pairs. A 31.5k-token context reaches its first token in 0.09 s at 10 Gbit/s, versus 0.96 s for recomputation.

---


### 187. [TrieDecision: A Hierarchically Decoupled Architecture for Open-Set Multimodal Decisions](https://arxiv.org/abs/2612.30851)

**<font color=#1a73e8>作者：</font>** Jiao Li, Xiaoshuang Huang, Wensen Feng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> High-throughput multimodal decision tasks require single-pass candidate probability estimation rather than slow autoregressive generation. However, existing decision-making paradigms rely on coarse partitions, causing a fundamental sharing granularity mismatch with the natural three-level hierarchy of shared context, multiple questions, and variable candidates in the real world. By conflating context reuse with representational coupling, they induce unwanted lateral unidirectional flow across sibling questions and competing options while binding probability readout to fixed option symbols in the native language-model head. To address this, we propose TrieDecision, a novel Trie-structured shared-context decision architecture: (1) TrieDecision decouples context, questions, and candidates via inter-level unidirectional progression and intra-block bidirectional interaction, enabling multi-level reuse without upward feedback or lateral mixing; (2) TrieDecision applies symmetric intra-question set interaction and a shared scoring head over candidate representations, naturally bypassing the language-model head for open-vocabulary sets. Experiments across diverse decision benchmarks confirm that TrieDecision consistently improves decision accuracy and inference efficiency.

---


### 188. [Drifting and Merging: The Dynamics of LLM Degeneration](https://arxiv.org/abs/2612.30866)

**<font color=#1a73e8>作者：</font>** Xin Du, Shan Yin, Bin He  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> An LLM can continue generating long after its output has stopped making meaningful progress. What determines whether generation continues to develop the text or becomes generic, incoherent, or repetitive? Since Holtzman et al. (2020), much research has focused on decoding and fine-tuning methods to reduce these problems, but how they develop during generation remains poorly understood. We organize these forms of text degeneration through two autoregressive effects: drifting moves the distribution of generated text away from the natural-language distribution, while merging makes predictions from different histories increasingly similar. To test this framework quantitatively, we focus on persistent repetition, whose onset is relatively easy to identify. We call this onset time the collapse time. We define and measure drifting and merging times, $\tau_{\mathrm{drift}}$ and $\tau_{\mathrm{merge}}$, from prompts alone and use them to predict collapse time. Across 16 models, five corpora, and five attention temperatures, a regression using these two timescales explains 93.8% of the variance in mean log collapse time on the fitting data. Guided by this analysis, we propose a simple fine-tuning objective that increases $\tau_{\mathrm{merge}}$. This increases Llama-3.1-8B's geometric-mean collapse time to $5.52\times$ its original value with zero additional data.

---


### 189. [The Principal-Agent Problem in Language Models: Small White-Box LMs Audit Black-Box LMs](https://arxiv.org/abs/2612.30868)

**<font color=#1a73e8>作者：</font>** Paul Youssef, Zhixue Zhao, Jörg Schlötterer 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> As agentic AI systems built on foundation models become widely adopted, the interests of their users and providers can diverge, giving rise to a principal-agent problem. For example, providers may benefit from outputs that are unnecessarily long or deceptive, while users want honest, and concise answers. Detecting such behavior is challenging when the user has only black-box access to the remote language model (LM). We propose an approach in which the user employs much smaller local LMs, with white-box access, as surrogates to audit the remote model's answers. We compute the loss of an unfinetuned local model on these answers under contrasting system prompts that simulate either provider-favoring or user-favoring behavior. The prompt yielding the lower loss usually matches the remote model's true behavior, but not consistently across datasets and local models. We therefore introduce a gradient-based criterion that selects a suitable model from a pool. Our criterion compares the gradients under each system prompt with those of the same model after finetuning on the remote answers, and favors the model that best separates the two behaviors. Experiments with local and remote LMs from several model families show high performance in identifying deceptive and unnecessarily long outputs. We further analyze failure cases, propose remedies for low-performing local models, and explore detection using gradient similarities alone. Our work brings attention to an essential and challenging problem and unlocks the potential of using the rich internal signals in small models for identifying harmful behaviors in larger models.

---


### 190. [SpaceNeXt: Spatial Understanding Is All About Language-Geometry Consistency](https://arxiv.org/abs/2612.30876)

**<font color=#1a73e8>作者：</font>** Yunheng Li, Hao Li, Yi Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Previous spatial understanding approaches typically rely on vision-language models (VLMs) to generate spatial answers either directly from video or with the aid of geometric features and tools. However, we observe that these methods often give different answers to semantically equivalent questions about the same scene, revealing an inconsistency between their predictions and the geometry of the referenced objects that is a key bottleneck for their performance. In this paper, we propose SpaceNeXt, a new framework that explicitly establishes language-geometry consistency by identifying each referenced instance and lifting its observations into a shared 3D space. We show that this strategy can unify diverse spatial tasks by focusing the VLM on instance identification for geometric computation instead of learning task-specific answer mappings or tool-use policies. With a frozen 27B VLM, SpaceNeXt achieves an average score of 85.9 on ReVSI-1K, outperforming GPT-6-Astra and the evaluated spatial agents. Trained on only 17K examples, SpaceNeXt-4B achieves 76.5 on full ReVSI and 86.5 on VSTI-Bench, surpassing the strongest open-source baseline on both. It also outperforms evaluated baselines on OST-Bench, OVO-S-Bench, and OSI-Bench.

---


### 191. [SonoArena: Formulating and Benchmarking Agentic Decision-Making in Ultrasound Examination](https://arxiv.org/abs/2612.30897)

**<font color=#1a73e8>作者：</font>** Anjie Le, Zhiyuan Zhu, Can Peng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Ultrasound examination is a sequential decision-making process: a sonographer interprets the evidence acquired so far, decides where to scan next, and stops once the evidence is sufficient. Previous work on ultrasound AI has largely overlooked this decision loop. In this work, we formulate ultrasound examination as a partially observable Markov decision process (POMDP), in which diagnostic evidence is revealed only when the corresponding acquisition action is taken. Building on this formulation, we introduce SonoArena, an interactive benchmark in which ultrasound agents sequentially acquire diagnostic evidence and decide what to report. We theoretically characterize the operating regimes of different policy types, which is then supported by the empirical results. We benchmark 24 Large Language Model (LLM)-based policy configurations, spanning general-purpose and task-trained policies. The strongest task-trained policy outperforms the evaluated baselines overall, but remains below the reference, leaving room for more targeted training methods. These results demonstrate the necessity and feasibility of evaluating and training ultrasound agents not only by how well they interpret acquired observations, but also by whether they can make the right decision about what to acquire to support their conclusions. Code is available at this https URL.

---


### 192. [Can large language models assess how well behaviour change techniques are delivered? Proof-of-concept study of exercise coaching transcripts](https://arxiv.org/abs/2612.30902)

**<font color=#1a73e8>作者：</font>** Felix Jozsa, Julia Ive, Chloe Macpherson 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Background: Assessing whether behaviour change interventions are delivered as intended is essential to interpreting trials. Large language models (LLMs) could make fidelity assessment scalable, but their reliability is untested.
Objective: To develop and evaluate a proof-of-concept pipeline using locally hosted LLMs to score delivery of behaviour change techniques (BCTs) and communication styles, in line with the Behaviour Change Intervention Ontology, and to explore stakeholder views. Methods: We analysed 10 transcribed sessions (5 for development, 5 held out for testing) between men with prostate cancer and exercise professionals from the STAMINA trial. Four BCTs were scored for quality of delivery, with linked communication styles. Two open-weight LLMs (DeepSeek-R1-Distill-Llama-8B, Qwen2-7B-Instruct) ran within a Trusted Research Environment. Scores from several temperatures were combined by majority vote. Positive scores required an automatically checked verbatim quotation. Scores were compared with two trained human raters. Discussion groups explored stakeholder views.
Results: On held-out transcripts, agreement with human raters for BCT delivery was 74% (DeepSeek) and 90% (Qwen), versus 75% between raters; for communication styles, 89% and 98%, versus 93%. First-attempt quotations were verbatim in 96.0% (870/906) of cases; all others were corrected on re-prompting, so every positive score rested on verified evidence. Stakeholders were cautiously optimistic but stressed data governance, AI's limits with subtle communication, and human oversight.
Conclusions: Locally hosted LLMs can score BCT delivery and communication style at a level comparable to agreement between trained human raters, with every score traceable to the transcript. Larger, more diverse samples, more BCTs and other behaviours are needed before deployment.

---


### 193. [Toward LLM-PROMs: Reconstructing Standardized Vision Health Questionnaire Scores from Open-Ended Human-AI Dialogues](https://arxiv.org/abs/2612.30914)

**<font color=#1a73e8>作者：</font>** Tobias Schneider, Corinna Schmalohr, Lorenz Sparrenberg 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Patient-reported outcome measures (PROMs) capture the patient's perspective on their health, but their repetitive, static questionnaire format burdens patients and limits compliance. We investigate LLM-PROMs, where an LLM conducts a free-form, personalized interview in place of fixed questionnaire items, and study whether standardized PROM scores can be reconstructed from the resulting dialogue. Focusing on the NEI VFQ-25 vision-related quality-of-life questionnaire, we collect a novel dataset of 522 chatbot interviews paired with the reference questionnaire, and train regression models on frozen text-embedding representations of the dialogue to predict the composite score. We systematically compare 15 embedding models, five task instruction configurations, two regression architectures, and varying training set sizes. The strongest embedding model reaches a Pearson correlation of 0.79 at a mean absolute error of 5.98 on the 0-100 scale, with well-scaled, unbiased predictions and near-optimal performance from as few as 100 training samples. Our component-wise analysis shows that the choice of embedding model matters most, that task instructions can substantially optimize the embedding space, and that simple mean pooling suffices for the regression model. These results provide first evidence that LLM-PROMs are feasible and offer practical guidance for extending the approach to other questionnaires and domains.

---


### 194. [Language Differences in Large Language Model Responses to Personality Assessment using Situational Judgment Tests: Evidence for partial cross-language consistency of ChatGPT using a Situational Judgement Test (SJT) to measure personality](https://arxiv.org/abs/2612.30924)

**<font color=#1a73e8>作者：</font>** Maximilian Paul, Patrick Mussel  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Research on the output of large language models (LLMs) when prompted with personality measures developed for the assessment of human personality has pinpointed the problem of demanding introspection from a model designed to make predictions from context. In order to systematically study typical LLM behavior along a psychologically meaningful concept in a contextualized setting, we assess the output of a legacy model (GPT-3.5 Turbo) when repeatedly prompted over 100 calls with a Situational Judgement Test (SJT) developed for the measurement of Big-Five personality facets in humans in two language conditions (German vs. English). While no uniform mimicry of human derived SJT scores is observed, repeated calls appear temporally reliable. A Bayesian item-level model shows little evidence for a language effect on SJT-responses for three out of the Big-Five personality facets included. Additionally, descriptive facet ordering (O > C > A > E > N) repeats across language condition and posterior contrasts reveal that language gaps across identical facets appear smaller than average within language gaps across all facets. These results point toward some behavioral regularity of GPT-3.5 Turbo responses across language conditions in the context of human personality facets and tackle the methodological challenges of applying human-derived behavioral descriptors to the non-human substrate.

---


### 195. [GLOO: Hyperparameter-Free Regularization via Geometric Leave-One-Out and Layer-Wise Renormalization Group](https://arxiv.org/abs/2612.30934)

**<font color=#1a73e8>作者：</font>** Petr Taborsky, Lars Kai Hansen, Morten Mørup  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Tuning regularization hyperparameters in supervised learning remains computationally costly, whether through grid search, Bayesian optimization, or other hyperparameter optimization techniques. We introduce Geometric Leave-One-Out (GLOO), which replaces this tuning with a closed-form, scale-free noise-to-signal projection ratio derived from the information geometry of leave-one-out prediction. Specifically, no validation split, probabilistic weight prior, or additional optimization of the regularization strength is required. Consequently, training uses all data and is regularization hyperparameter-free. For deep networks, Renormalization-Group GLOO (RG-GLOO) uses input-to-output coarse-graining to account for compositional dependencies between layers and applies adaptive layer-wise weight decay at each optimizer step. Our theory also sheds light on AdamW's success: second-moment rescaling aligns regularization scales across layers, explaining why a single global regularizer can suffice even for deep architectures. We apply GLOO to find AdamW's weight decay coefficient in closed form updated adaptively during the training. Evaluations span 30 public regression and classification benchmarks, vision networks, and billion-parameter Llama finetuning. On CIFAR-10 ResNet-18, GLOO leads the measured compute-loss Pareto front, achieving lower mean test loss than validation-selected 19-point grid search at $9.5$-fold lower compute. Even when matched against a test-oracle global weight-decay grid, layer-wise RG-GLOO achieves lower test loss and higher accuracy on both Vision Transformer architectures and, without dropout, lowers Llama loss and perplexity below dropout-regularized baselines. We believe GLOO provides a versatile and efficient framework for supervised learning in modern settings circumventing the need to specify regularization hyper-parameters.

---


### 196. [CoTWatch: Activation Oracles as Chain-of-Thought Monitors](https://arxiv.org/abs/2612.30946)

**<font color=#1a73e8>作者：</font>** Danial Namazifard, Peter Schneider-Kamp, Lukas Galke Poech  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Activation oracles (AOs) are models trained to answer natural-language questions about a model's activations. Here, we investigate to what extent activation oracles are suitable as chain-of-thought (CoT) monitors to flag potentially dangerous reasoning traces. Crucially, we study AOs' efficacy on CoT-related tasks, whether AOs are able to extract more information than surfaced in the reasoning trace, and to what extent trained monitors are robust against distribution shift. To facilitate our experiments, we introduce CoTWatch, a benchmark of seven mid-reasoning monitoring tasks labeled by the monitored model's own behavior, with a multilingual split in Chinese, German, Persian, and Swahili. Our results show that existing AOs encode more information than their supplied answers -- which we call the readout gap. To close this gap, we train MonitorAO as a multi-task CoT monitor. MonitorAO turns out to be the strongest and best-calibrated AO on CoTWatch, matches the average performance of task-specific linear probes, and outperforms a trained transcript monitor (TTM) that reads the surfaced reasoning trace at matched positions, though not one reading the full trace. On existing testbeds for AOs, MonitorAO scores similarly to or better than existing AOs. These results suggest that activation oracles are well-suited for CoT monitoring, which we deem particularly important as frontier models reason increasingly in latent space.

---


### 197. [UREA: Read Like a Chemist, Commit Like a Compiler](https://arxiv.org/abs/2612.30952)

**<font color=#1a73e8>作者：</font>** Minzhou Li, Shuntao Yao, Jinze Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Chemical synthesis papers distribute reaction details across schemes, tables, captions, and experimental procedures, making faithful automated extraction difficult. We present UREA (UREA Reaction Extracting Agent), an agentic framework for whole-document multimodal reading. A general-purpose vision-language model cross-references figures with text, inspects local regions at will, and maintains a shared compound ledger, while a deterministic chemistry compiler resolves these definitions into structured records. The workflow combines one-label-one-structure authoring, structural validation, evidence pointers, and count reconciliation---checking final records against an upfront inventory to detect silent truncation when a model outputs valid syntax for only a subset of a paper's reactions. Rather than forcing rigid single-pass extraction, UREA keeps source interpretation flexible while making record commitment explicit and verifiable. After auditing and correcting the benchmark's reference annotations, UREA achieves state-of-the-art 89.73 structure-matching F1 on whole-document reaction extraction. The framework transfers across model families and agent harnesses, with ablations showing that reasoning effort drives the largest performance variation. When adapted via task-specific prompts to standalone molecular recognition, the same reader outperforms this http URL under image-based review across 500 development images. These results demonstrate how pairing flexible multimodal reading with a compilable, checkable workspace improves faithfulness in document-grounded extraction.

---


### 198. [Conformal Preference Weighting for Label-Noise-Robust Direct Preference Optimization](https://arxiv.org/abs/2612.30959)

**<font color=#1a73e8>作者：</font>** Hussein M. Ali, Abdulhady Abas Abdulla, Moloud Abdar 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Direct Preference Optimization (DPO) and its uncertainty-aware variants assume the preference label attached to each response pair is correct. In real-world alignment corpora and automated pipelines, however, label corruption is pervasive; a flipped preference actively inverts the pairwise gradient, training the policy toward the very response it should reject. Existing heuristics such as TUR-DPO attempt to mitigate this through model-internal uncertainty scores. We reveal that under deterministic reasoning extraction, this heuristic silently collapses into an uninformative constant (0.8912, zero variance) across both clean and corrupted pairs, and TUR-DPO falls below $\beta$-matched DPO under label noise in 8 of 9 paired runs. To resolve this, we introduce Conformal Preference Weighting (CPW) and its multi-view generalization CPW+. CPW combines split-conformal p-values for preference nonconformity with a conformal quantile bound on pair-level structural risk; CPW+ additionally certifies a selection threshold on a fused multi-view score using the Hoeffding--Bentkus bound under Learn-then-Test family-wise error rate control over pair clusters. Without requiring oracle noise rates or ground-truth corruption labels, CPW+ fuses local confidence with relational graph consistency to selectively down-weight unreliable pairs. On mathematical reasoning (GSM8K) and real-world human/AI preferences (UltraFeedback, Anthropic-HH), CPW+ outperforms $\beta$-matched DPO under label noise (+2.0% to +4.2% accuracy and win-rate gains) and retains more of its clean-data accuracy than TUR-DPO in all nine matched noisy runs. These advantages persist across model capacities from 0.5B to 7B parameters, transfer across distinct open-weight model families including Qwen, Llama, and Gemma, and provide a corruption detector with AUROC up to 0.91 via an offline task verifier without requiring corruption labels.

---


### 199. [Automatic Transliteration of Aljamiado (Spanish Ajami) Historical Documents](https://arxiv.org/abs/2612.30986)

**<font color=#1a73e8>作者：</font>** Matthias Gille Levenson, Olivier Brisville-Fertin, Thibault Clérice  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Aljamiado, Spanish written in Arabic script by the Muslim minorities of late medieval and early modern Iberia, remains difficult for non-specialists to access. Because the Arabic abjad leaves vowels and word boundaries underspecified, rule-based transliteration into Latin script is inherently ambiguous. Due to the lack of a sufficient amount of parallel data, we build synthetic training pairs from early modern Spanish texts, converted into abjad with an expert rule table and a noise model, and evaluate on 823 manually transliterated lines from 16 manuscripts, which we release. We compare a rule-based system, prompted large language models, LoRA-adapted mT5 and ByT5, and a byte-level recurrent model trained from scratch (25.8M parameters). Plain synthetic data does not beat the rule-based system on character error rate (CER, 9.1\%), but it cuts the word error rate of byte-level models by about 30 points. Writing Aljamiado-specific features into the synthetic data brings byte-level models to 6.0--6.5\% CER, and feeding them the rule-based output as a second input lowers it to 4.8\%, below Claude Opus~5.5 (6.2\%).

---


### 200. [One Calibration, Many Requests: Amortized Black-Box Multimodal Jailbreaking via Cross-Model Refusal Coordinates](https://arxiv.org/abs/2612.30987)

**<font color=#1a73e8>作者：</font>** Mengqi He, Xin Shen, Xinyu Tian 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal foundation models couple visual and textual information, which can make jailbreak behavior transferable across architectures. Many universal attacks rely on surrogate-side optimization without target-specific adaptation, whereas query-based black-box methods often require fresh target queries for every request. We study whether open models can provide a reusable low-dimensional interface for a stricter setting: one calibration on a closed target, followed by reuse of the same multimodal carrier on unseen requests. We propose UniCal, which first aligns refusal and compliance structure from heterogeneous surrogates into a shared coordinate space and tests whether the learned coordinates predict refusal and compliance behavior under leave-one-model-out registration. A coordinate-conditioned generator then maps a fixed benign seed and a low-dimensional coordinate to a request-independent image and text carrier. For a new target, the pretrained generator is frozen and only a sparse coordinate offset is selected through an evaluator-mediated three-way decision-label interface. The selected carrier is then reused without per-request updates. Across the five coordinate-pool models, UniCal attains 89.6% mean strict success under one-time decision-label adaptation. Without any target-side calibration, the same surrogate-prepared carrier transfers to the two external unseen architectures with 80.1% strict success on Molmo and 77.9% on Phi-Vision. On closed targets, independently calibrating each dated API evaluation yields 81.7% mean strict success, retains 93.5% benign utility, and amortizes the 192-query calibration after eight reused requests against label-only Random Search.

---


> [!TIP]
> 当前位于：**151-200**（第 4/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-249](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
