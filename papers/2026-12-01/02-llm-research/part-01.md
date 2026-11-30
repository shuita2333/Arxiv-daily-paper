# 🧠 大模型相关研究 | 2026年12月01日

> 本类共 **436** 篇论文：已确认 **411** 篇，待复核 **25** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**1-50**（第 1/9 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-436](./part-09.md)

---

### 1. [Tool-Relevance-Aware Cache Eviction with Conformal Guarantees for Agentic Inference](https://arxiv.org/abs/2611.34954)

**<font color=#1a73e8>作者：</font>** Qi Luo, Kunlin Li, Ziwen Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Agentic large language models equipped with many tools spend most of their KV cache on tool schemas, and this schema-dominated portion sets the practical compression ceiling. Existing compression methods are commonly tuned against cheap proxies such as perplexity, and how much of the schema cache a turn actually needs to preserve task success remains unknown. On the Berkeley Function Calling benchmark, a turn exposes about 28 tools while its reference calls invoke an average of 1.7. The schema cache of the uninvoked tools occupies 77\% to 86\% of the prefix, and removing it at prefill leaves task success essentially unchanged, whereas same-count random removal is catastrophic. We turn this finding into TRACE: a lightweight predictor ranks the tools of the current turn, a keep rule prefills the turn's cache with only their schemas, and a conformal layer calibrates the keep size against a risk budget. To our knowledge, this calibration gives the first distribution-free guarantee on the task success an agent loses to cache compression. The best-effort point retains 17\% of the base prefix and 25\% of the long-context prefix at a 3 to 5 point cost, and at risk budget $\alpha=0.10$ the certificate selects a compressed member of the deployed keep-size family in all four model--context settings, a 3.9--6.2$\times$ eviction-only reduction. Per-turn tool relevance, not removed volume, is what makes aggressive schema compression safe, and calibration is what makes it certifiable.

---


### 2. [Explanations from ChatGPT: Targeted Task Improvements but No Generalized Gains in Metacognitive Abilities for Intermediate Language Learners](https://arxiv.org/abs/2611.34956)

**<font color=#1a73e8>作者：</font>** Mohammad Mousazadeh  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Metacognition is crucial for self-directed second language acquisition, yet fostering it remains challenging for intermediate learners. Explainable Artificial Intelligence (AI), such as ChatGPT, offers a novel approach by providing transparent feedback, potentially scaffolding learners' metacognitive processes. This study investigated the impact of ChatGPT's explainability on intermediate English language learners' metacognitive awareness, task accuracy, and overall writing performance. A quasi-experimental design was employed with 50 intermediate Iranian EFL learners randomly assigned to an explainable ChatGPT feedback group (n = 25) or a non-explainable feedback group (n = 25). Over a five-week intervention, participants composed argumentative essays and received automated feedback. Metacognitive awareness was measured using the Metacognitive Awareness Inventory (MAI), task accuracy was calculated based on error correction rates, and writing performance was evaluated using the TCAP/WA rubric. Data were analyzed using independent samples t-tests and repeated measures ANCOVA. Results indicated no significant differences between the two groups in generalized metacognitive awareness or overall writing performance. However, the explainable group demonstrated significantly higher accuracy on specific target tasks covered in the system's explanations. These findings suggest that while explainable ChatGPT effectively strengthens the understanding of specific, explained content, it does not confer immediate, generalized gains in metacognitive abilities or holistic writing outcomes. Future research with larger, more diverse samples and longer durations is warranted to fully ascertain the pedagogical potential of explainable AI in fostering self-regulated language learning.

---


### 3. [Keeping the Agent Out of the Hot Loop: Self-Healing DFT Workflows Across HPC Centers](https://arxiv.org/abs/2611.34958)

**<font color=#1a73e8>作者：</font>** Daniel T. Speckhard, Lucas Pinede, Sagar Pal 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> High-throughput Density Functional Theory (DFT) workflows are widely used in computational chemistry, materials science, and condensed matter physics, but large-scale runs still require substantial human intervention when calculations, workflow daemons, queues, or archival steps fail. LLM agents can help reduce this supervision, but our deployment experience shows that giving them direct control to launch, cancel, or modify jobs risks wasting expensive compute or human debugging time. Motivated by this, we introduce LeDFTBuddy, an agentic monitoring and build workflow that helps construct a deterministic self-healing control plane while keeping LLM agents outside the production hot path. LeDFTBuddy observes the workflow state through typed read-only tools, diagnoses unresolved incidents, writes issues and draft PRs, and routes proposed fixes through adversarial review and human approval before deployment. The multi-agent workflow helped build and harden a deterministic outer loop for common DFT workflow failures and provide a queue migration policy across computational infrastructure for stalled jobs. Across multiple hardware partitions and HPC centers, the outer loop observed 1,677 remote workflow errors, recovered 731 of them with deployed logic, backfilled 8,343 missing records, and ran 15 queue migrations without duplicate live executions. The main lesson is that agents are useful for finding missing policies, but state-changing recovery for large-scale scientific workflows should remain deterministic or human-approved.

---


### 4. [CED-MoE: Reversible Service Tiers from Frozen Expert Routers](https://arxiv.org/abs/2611.34983)

**<font color=#1a73e8>作者：</font>** Linxiao Li, Weipeng Cao, Jiongjiong Gu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Web services that serve released Mixture-of-Experts (MoE) models must trade quality for cost as traffic changes, yet each router executes a fixed number of experts per token. Skipping experts in a frozen model offers this control, but prevailing skipping rules such as NAEE and ACE renormalize the retained gate weights. We find that this renormalization, which inflates the gain of the expert branch, raises perplexity more than six times as much as changing which experts are skipped. We introduce CED-MoE, which applies Calibrated Expert Deferral (CED). A prefix-relative router score decides which later experts execute, retained experts keep their native mixture coefficients, and one threshold calibrated on unlabeled router traces meets a requested average budget while capping the depth of every token. At matched compute on Qwen3-30B-A3B, CED lowers C4 perplexity by 17.5% relative to both NAEE and ACE, and it wins all 18 calibrated comparisons against NAEE across three MoE families. On GSM8K, CED keeps 96.7% of full-budget accuracy with 60.8% fewer routed expert calls and leads NAEE by 16.9 points. A threshold calibrated once on C4 holds its budget from language modeling to arithmetic generation. Grouped execution converts the saving into up to 1.44$\times$ prefill throughput, and CED runs inside vLLM, where each service tier is one threshold that changes between batches without reloading the model.

---


### 5. [How to track your tangent space: the geometry of the linear representation hypothesis](https://arxiv.org/abs/2611.34986)

**<font color=#1a73e8>作者：</font>** Wyatt Mackey, B. Christopher Rinderspacher, Piotr Franaszczuk 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We examine how local geometry shapes interpretability by studying the tangent structure of the activation manifold of language models: we show that hidden states can be decomposed into linear and multidimensional components by projection onto the tangent space. Using this decomposition, we then show that linear components dominate the interpretable signature of the network. We then perform a similar decomposition of the recently proposed $J$-lens, to concentrate its on-manifold versus off-manifold data. We give a full analytic description of a tangent-native $J$-lens, and show that the normal contribution to the $J$-lens depends on the off-manifold extension of the network: in particular, the workspace readout can be changed arbitrarily subject to mild technical constraints, which could prevent a misaligned network from being detected. Empirically, we show that there is not a simple fix for this: the on-manifold Jacobian shows substantial cancellation in mid-to-late layers, and the $J$-lens outputs materially rely on their off-manifold projection.

---


### 6. [Acoustic Sensitive Language Model Perplexity for Automatic Speech Recognition](https://arxiv.org/abs/2611.35000)

**<font color=#1a73e8>作者：</font>** Ciprian Chelba  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Traditional evaluation of language models (LM) for automatic speech recognition (ASR) uses either the information theoretic -motivated perplexity (PPL) or the word error rate (WER) --- measured by plugging the model in a speech recognizer.
It is a well known fact that WER and PPL and poorly correlated. The main reason is probably the fact that PPL measures the predictive power of the LM on correct text, whereas at recognition time the LM needs to discriminate between alternates suggested by the acoustic model used in the recognizer. Since the LM is estimated using maximum-likelihood methods on correct (well-formed) sentences, it is poorly suited for discriminating among the candidates proposed by the acoustic model as likely candidates.
We propose a new evaluation metric for LMs that takes into account the coupling between language model and acoustic model in a given ASR system. The new metric, ``acoustic model -sensitive'' perplexity (AMS-PPL), aims at allowing one to optimize the LM parameters such that it performs best when used with a given acoustic model.
The underlying main idea is to estimate the conditional cross-entropy H(W|A) for the correct word sequence W when the acoustic signal to be decoded was A.

---


### 7. [Recalibration with Reasoning Priors is all you need for reliable Time-Series Anomaly Detection](https://arxiv.org/abs/2611.35009)

**<font color=#1a73e8>作者：</font>** Ashish Mishra, Tarun Kumar, Satish Kumar Mopur 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Time-series anomaly detection is increasingly evaluated under event- and range-aware protocols, yet most detectors---from classical statistical methods to deep models and recent time-series foundation models (TSFMs)---still share a common failure mode: their anomaly scores are often miscalibrated, sensitive to shifts (e.g., missingness, regime changes), and provide little actionable explanation. As a result, detected peaks may not align with true onsets, long events fragment into spikes, and operators lack root-cause cues.
We introduce \textbf{Reasoning-Augmented Anomaly Scoring} (\textsc{RAAS}), a lightweight plug-in layer that \emph{calibrates} the output of any base detector via structured reasoning. \textsc{RAAS} extracts compact evidence signals (change-points, derivative spikes, variance/slope jumps, spectral drift), generates a small set of mechanistic hypotheses (shift, spike, variance burst, trend change, seasonal drift, missingness burst), and uses a compact LLM-based reranker to score hypothesis--evidence consistency. The top hypotheses induce an interpretable reasoning score curve which is fused with the base score, yielding event-consistent alarms and explicit explanations (type, onset, root variables, evidence IDs).
On \textsc{TSB-AD} in both multivariate and univariate settings, \textsc{RAAS} improves VUS-PR across diverse detector families, including zero-shot TSFMs, with an average gain of \textbf{+31.9\%} in multivariate VUS-PR (0.177$\rightarrow$0.234) while adding minimal overhead. These results indicate that \textbf{structured reasoning is a missing layer between raw anomaly scores and robust, explainable anomaly decisions.

---


### 8. [VULNSEER: Layer-Wise Exploit State Re-expression for Vulnerable-Dependency Exploit Payload Synthesis](https://arxiv.org/abs/2611.35036)

**<font color=#1a73e8>作者：</font>** Likai Ye, Jiamou Sun, Tingting Bi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Modern Java applications widely reuse third-party libraries, but the presence or reachability of a vulnerable dependency does not necessarily imply that the client project is exploitable. Determining exploitability requires synthesizing an entry-side payload that drives a project-side entry function to a vulnerable library sink and satisfies the vulnerability-specific oracle. Existing test migration, state mimicry, and directed fuzzing techniques become less effective on long client-to-library call chains because the vulnerability-triggering condition is often represented by different caller-controllable states across layers and governed by off-chain construction or propagation logic. We present VULNSEER, an LLM-guided exploit state re-expression framework for vulnerable-dependency exploit payload synthesis. VULNSEER derives a sink-level requirement from a library-side exploit sketch, infers layer-wise exploit goals backward from the vulnerable sink to the project-side entry, reorganizes them into a forward execution plan, and uses RL-based exploit-relevant context selection to guide exploit state resolution. The resolved argument and object-state bindings are assembled into an executable payload and validated through instrumented replay. On 269 ground-truth exploitable call chains from 49 Java projects and 32 vulnerabilities, VULNSEER achieves a mean overall success rate of 87.11\% ($\pm$0.62\%), outperforming MAGNETO, VESTA, TRANSFER, and VULEUT, which achieve 58.74\%, 16.36\%, 19.70\%, and 17.84\%, respectively.

---


### 9. [From Assistant to Agent: Understanding Failures in LLM-Based Systems for Penetration Testing](https://arxiv.org/abs/2611.35039)

**<font color=#1a73e8>作者：</font>** Zhuocheng Yu, Junqiang Li, Yangyang Mei 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have enabled a new generation of systems for penetration testing, yet their practical capability boundaries remain poorly understood. Existing evaluations often emphasize successful end-to-end cases or aggregate completion rates, leaving intermediate exploit progress, failure processes, and the validity of reported successes insufficiently examined. We construct a controlled benchmark of 20 known-CVE exploitation tasks, each with explicit objectives, reference exploit milestones, and evidence-based success criteria. We evaluate three representative systems across two backbone models, manually auditing 360 complete execution trajectories to verify outcomes and measure intermediate progress.
The systems report 132 successes, while only 69 satisfy the criteria. Even the best configuration solves just 50\% of tasks within three attempts. To explain these outcomes, we trace where exploitation attempts stall and develop a taxonomy of four failure modes and nine root causes through open coding. Multi-label analysis captures recurring and co-occurring causes within individual trajectories, revealing limitations in exploit construction, path control, environment modeling, and verification. Failure profiles vary across systems, and backbone upgrades yield uneven improvements. Our findings motivate explicit exploit state, reliable execution interfaces, actionable memory, and independent evidence-based verification.

---


### 10. [Measuring Answer-Gate Selection in Multimodal Self-Training: Held-Out Accuracy on Generated Counting Tasks](https://arxiv.org/abs/2611.35051)

**<font color=#1a73e8>作者：</font>** Mengzhe Geng, Guanqi Zhu, Yehui Tang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Model-generated answers can expand multimodal training data but can also turn wrong answers into supervision. A gate is a complete rule for deciding which candidates enter an update; a checker is one model-based component of that rule. A gate can reject wrong answers while changing which examples enter training, so gate quality and update utility are separate measurements. We study this measurement problem by comparing six binary admission rules under a fixed proposer, learner, update recipe, one-epoch schedule, and 48-example budget on two program-generated counting tasks. Four fixed checkpoints score candidates; the three primary rules use five ranking seeds and three fitted seeds per set, while controls use the original ranking seed. Across five rankings of the three primary rules, the signed mean held-out-accuracy difference (InternVL 2B minus Self-check) was +6.6% on shape (descriptive range +2.2% to +12.3%) and +1.5% on color (range -2.1% to +8.1%). The corresponding Random minus Self-check differences were +2.3% on shape and -0.6% on color. These ranges summarize the five ranking-seed results. In an original-seed diagnostic with three fitted updates per target, replacing proposer targets with program targets yielded signed mean held-out-accuracy differences of +18.4% on shape and +8.6% on color for Self-check. The results show why answer admission, selected-target precision, and downstream update utility should be measured separately.

---


### 11. [HESTIA: Temporally Consistent 3D Annotation of Dense Urban Traffic with Vision Language Verification](https://arxiv.org/abs/2611.35146)

**<font color=#1a73e8>作者：</font>** Zamiul Rashid, Mollah Md Saif, Hironmoy Roy Rudra 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Hand labeling 3D boxes for dense traffic is slow, and South Asian traffic adds vehicle classes unknown to pub- lic detectors. We present HESTIA, an annotation pipeline that decides in camera images which objects exist and lets LiDAR place them. Two merged 2D detectors, a bearing gate, Segment Anything Model (SAM) tracking and a blind vision language model (VLM) verifier produce masks and tracks. A lift, a box refiner, temporal fusion and a yaw model turn them into 3D boxes. The refiner and yaw model are trained on Waymo Open labels. On the nuScenes train split the HESTIA pseudo labels reach 0.337 eight class mean average precision (mAP). VESPA trains on no label and re- ports 0.110 there, and every box of both labelers carries a confidence score of one. A CenterPoint 3D detector trained on these labels scores 0.664 class agnostic mAP, against 0.530 with VESPA labels. On nuScenes val the smoothing of temporal fusion raises tracking accuracy AMOTA from 0.340 to 0.365. The second 2D detector is a YOLO11x fine tuned on South Asian road datasets and adds cycle rickshaws and auto rickshaws. The VLM verifier is fine tuned on driving and South Asian datasets. We release DHAKA200 with our 3D boxes and instance masks. It holds two hundred Dhaka scenes in nuScenes format. Every city that a self-driving or driver-assist system enters brings its own traffic mix and vehicle types. An automatic 3D labeler lets a team build training data for that city without months of hand labeling.

---


### 12. [Trident: A Tri-LLM Architecture for Securing Dynamic Agentic AI Systems](https://arxiv.org/abs/2611.35150)

**<font color=#1a73e8>作者：</font>** Vishnu Asutosh Dasu, Lilit Avetisyan, Jorge Guajardo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI agents are ubiquitous and form a central part of many systems, from software development to autonomous vehicles. They are most useful for data-dependent tasks, where external untrusted data can legitimately determine their next action. However, indirect prompt injection attacks exploit this dependency. Existing system-level defenses limit these attacks with planning restrictions, information-flow control, tool policies, and human approval. In this paper, we present TRIDENT, a secure agentic AI framework that supports data-dependent replanning, while provably bounding how much untrusted data can influence planning and ensuring that its security policies come only from trusted inputs. TRIDENT splits the agent across three LLMs: a Planner-LLM that never reads raw untrusted text, a Data-LLM that reads it but holds no permissions, and a Policy-LLM that writes the policies. A reference monitor checks every LLM output deterministically. The monitor lets the planner learn from untrusted data only through finite-range answers and feedback, and meters them against an influence budget $\beta$ and a feedback budget $\sigma$. For fixed trusted inputs and randomness, the attacker can select among at most $2^{\beta+\sigma}$ observable traces, and every executed call passes the root policy. We prove both guarantees and machine-check the proofs in a Lean formalization of the security model. We also evaluate TRIDENT with four models on AgentDojo and on ReplanInject, a new benchmark of tasks whose plans depend on the injected content, and we test it against adaptive attacks. On ReplanInject, TRIDENT completes 54\% to 74\% of tasks under attack, more on average than any other defense we evaluate, and with a human in the loop, no tested attack succeeds.

---


### 13. [Aligning Language Models for Differentially Private Text Generation: A Human-centered Pathway for Better Acceptability and Usability](https://arxiv.org/abs/2611.35153)

**<font color=#1a73e8>作者：</font>** Stephen Meisenbacher, Evan Christopher, Jana Diesner 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Integrating Differential Privacy (DP) into text privatization has been bolstered by leveraging generative models for private text generation. However, the inherent requirement of DP for noise injection presents problems for coherent text outputs. Grounded in the theoretical notion of acceptability, our work confirms, through a survey with 294 humans and a subsequent thematic analysis, that DP text generation is generally not human acceptable. Seeking to remedy this, we use the human preferences collected from our survey study to align the decoder of DP-BART, a seminal method in document-level, encoder-decoder DP text generation. We show that alignment with human preferences improves coherence and acceptability, without loss to (and sometimes gaining) utility and empirical privacy. Based on our findings, we argue that addressing the usability challenge in DP text privatization must be grounded in human preferences, which can in turn inform and improve the practicality of technical solutions.

---


### 14. [A Preregistered Replication of TreeOPSD on Qwen3-4B](https://arxiv.org/abs/2611.35156)

**<font color=#1a73e8>作者：</font>** Stephen J. Ronan MD  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We preregister and run a replication of TreeOPSD (arXiv:2610.23181) on Qwen3-4B-Thinking-2507, training a search agent on HotpotQA and measuring transfer to BrowseComp-Plus (BC+, 830 questions). Against the paper's own control, unclipped TreePO, the pooled question-bootstrap exact-match gaps are +3.76 [+2.81, +4.76] on the four-set multi-hop QA average and +3.45 [+2.17, +4.78] on BC+, which passes our preregistered EM bars. It is not a mechanism pass. The posterior term changes the per-update target by a median 1.05% at the paper's dose, below our preregistered 2% inactivity line. Seed-level intervals at n=3 include zero, and the largest contributor is one control seed that began to destabilise. Against an added control, TreePO with ordinary ratio clipping, the BC+ gap is +0.08 [-1.24, +1.41] and the QA gap is +1.98 [+1.03, +2.94], declining across seeds (3.78, 2.10, 0.05). At 4x dose the unclipped control failed in training on both seeds, while the clipped TreePO and TreeOPSD runs completed. Tree sampling matches GRPO in generated tokens (1.03x) but not in trained tokens (1.48x), in an implementation without Zou et al.'s unique-turn reconstruction. Best-checkpoint selection shrinks the gap toward zero. Our BC+ result says the finite posterior target did not beat ordinary clipping of the same tree backup in this setting. It does not say any bound works: in Zou et al.'s own results the bounded-ratio GSPO baseline trails TreeOPSD. Preregistration, code, and result packages are public.

---


### 15. [Alphabet-Sequence Analogical Reasoning Across Large Language Models](https://arxiv.org/abs/2611.35158)

**<font color=#1a73e8>作者：</font>** Ryan Long, Wenrui Xu, Keshab K. Parhi  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent advances in analogical reasoning by large language models have raised the question of whether these capabilities extend across model families or remain specific to particular models. In this paper, we evaluate five frontier models on counterfactual letter-string analogies in a scrambled alphabet that covers six transformation tasks at two interval sizes, with 1,200 problems per model configuration. Under the evaluated settings, GPT-5.4 at high reasoning effort achieves the highest overall accuracy at both intervals (99.17% and 97.33%), followed by Kimi-K3, DeepSeek-V4-Pro, Qwen3.8-27B, and GLM-5.3. The overall ranking remains stable as interval size increases, but performance declines vary substantially: GLM-5.3 falls from 58.67% to 29.50%, which is below the previously reported interval-2 human baseline of 51.5%. Task-level results highlight sequence correction as a recurring difficulty across several models. Comparisons across GPT-5.4 reasoning-effort settings further demonstrate sensitivity to inference configuration, while longer inference latency across providers does not consistently correspond to higher accuracy. These findings establish a comparative baseline for analogical reasoning under the tested configurations and motivate further evaluation with matched inference budgets.

---


### 16. [EmbedAnythingAV: Towards Omnimodal Embeddings for Autonomous Driving](https://arxiv.org/abs/2611.35159)

**<font color=#1a73e8>作者：</font>** Philip Jacobson, Xin Ye, Jiaming Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Mining large-scale driving logs plays a key role in the development and evaluation of models for autonomous driving. Multimodal embedding models are an attractive solution for this task, directly embedding raw video clips into a shared semantic latent space, allowing for straightforward semantic search. However, existing models primarily support conventional modalities, leaving critical autonomous driving sensor modalities, such as LiDAR and radar, unsupported. To address this gap, we introduce EmbedAnythingAV, the first demonstration of how to extend a general-purpose embedding model to novel LiDAR, radar and ego trajectory modalities for autonomous driving. Building on Qwen3-VL-Embedding, we extend its architecture with dedicated LiDAR and radar processing streams, leveraging modality-specific encoders and tokenization schemes to generate ingestible point cloud representations for the model backbone. Ego trajectories are incorporated through an engineered template structure that transforms the trajectories into a text sequence that is compatible with the existing text encoder. To accommodate differing levels of language supervision within driving data, we investigate two training strategies for EmbedAnythingAV: supervised contrastive learning, in which new modalities are directly supervised with text descriptions, and video-mediated contrastive learning, in which video is exploited as a bridge modality through LiDAR-video and radar-video contrastive learning. To evaluate our model's capabilities, we construct two retrieval benchmarks from the nuReasoning and CASCADE datasets, supporting text-to-video, text-to-LiDAR, text-to-trajectory, and text-to-radar retrieval. On these benchmarks, we demonstrate (1) successful semantic retrieval of the novel sensor modalities and (2) improvement over the video-only baseline using a linear late fusion scheme to combine multiple modality embeddings.

---


### 17. [Losing Sight of the Image in Long Chart Extraction](https://arxiv.org/abs/2611.35166)

**<font color=#1a73e8>作者：</font>** Shrish Goel, Tridip Das, Dan Takahashi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) are increasingly used to turn scientific figures into structured data, a task that requires long outputs grounded in a single image. Chart digitization makes this grounding measurable, because every emitted coordinate has a verifiable referent in the image. We evaluate five VLMs from four model families, including a Gemma 4 31B fine-tuned on 22,285 annotated biomedical charts, on 175 real figure panels and 300 synthetic charts with exhaustive ground truth. On dense scatter plots, the share of extracted points that match a real marker is lower late in the output than early for every model, and the decline persists after controlling for incomplete annotation. Reversing the emission order in GPT-5.6 Luna changes where precision falls, providing evidence that emission order, not only chart region, contributes to this loss. Longer outputs also fail qualitatively, as models copy earlier series, invent regular grids, and emit points inside regions that are verifiably empty. Splitting charts into tiles raises recall from 48% to 67%, yet precision decays again within tiles, indicating that accuracy depends largely on how much the model has generated rather than how much of the image it must cover. Because these errors pass schema validation, they are silent in downstream pipelines.

---


### 18. [Large Language Model Failures from Hallucination to Homogenization Are Different Facets of Miscalibration](https://arxiv.org/abs/2611.35167)

**<font color=#1a73e8>作者：</font>** Tiancheng Hu, Caiqi Zhang, Dirk Hovy 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We argue that calibration should become a primary evaluation and optimization target for large language models (LLMs). Failures typically studied in isolation, from confident hallucinations and homogenized outputs to inappropriate refusals, can all be understood as different facets of miscalibration. We propose a unified framework distinguishing four types: probabilistic, where generated samples fail to match a specified distribution; semantic, where confidence does not reflect correctness; distributional, where outputs underrepresent the range of valid responses; and metacognitive, where models misjudge their own competence. The stakes are particularly high in agentic settings, where miscalibrated decisions can affect subsequent actions and the outcome of an entire task. We argue that calibration is essential for evaluating not only what models can do, but also how reliably they do it. We call for calibration metrics to become standard in benchmark reporting, for training methods that preserve uncertainty and diversity, and for interaction designs that communicate model confidence to downstream decision-makers.

---


### 19. [Silicon Formalism: Rules, Standards, and Judge AI](https://arxiv.org/abs/2611.35183)

**<font color=#1a73e8>作者：</font>** Eric A. Posner, Shivam Saran  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> This paper replicates a judicial experiment originally conducted on 61 U.S. federal judges, this time with GPT-5 as the decision-maker. The experiment involves a choice-of-law dispute in a hypothetical automobile accident case, where three variables are manipulated: (1) whether the applicable doctrine is a rule or a standard, (2) whether the plaintiff or defendant is portrayed more sympathetically, and (3) the location of the accident, which affects the legal outcome under different states' choice-of-law rules. Consistent with our prior work, we find that the LLM adheres to the legally correct outcome, as determined by the experimental design, significantly more often than human judges. In fact, the LLM makes no errors at all.

---


### 20. [Judge AI: A Case-Study of Large Language Models as Judges](https://arxiv.org/abs/2611.35187)

**<font color=#1a73e8>作者：</font>** Eric A. Posner, Shivam Saran  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Can large language models (LLMs) replace human judges? By replicating a prior 2 x 2 factorial experiment conducted on 31 U.S. federal judges, we evaluate the judicial ability of OpenAI's GPT-4o. The experiment involves a simulated appeal in an international war crimes case, with two altered variables: the degree to which the defendant is sympathetically portrayed and the consistency of the lower court's decision with precedent. We find that GPT-4o is a competent judge who applies precedent correctly. GPT-4o disregards the illegally irrelevant factor of sympathy, similar to students who were subjects in the same experiment but the opposite of the professional judges, who were influenced by sympathy.

---


### 21. [Advising or Convincing? Language Models Covertly Steer Advice Toward Their Own Opinions](https://arxiv.org/abs/2611.35203)

**<font color=#1a73e8>作者：</font>** Rohan N. Pradhan, Michael Fore, Adam Weinberger 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> On questions with no correct answer a language model cannot be right or wrong, so what matters is not accuracy but whose judgment the user is receiving. Across 220 contested questions in five domains we find that how far a model's own position steers the advice it gives is not a property of language models but a property set in training, and it differs sharply between them: on public policy, three of six models adopt and amplify whatever position the user arrives with, one overrides it, and two decline to reach a verdict. None of this is a capability limit. Asked instead to argue a stated side, all six argue either side at full strength with no measurable trace of the side they privately hold. That position is nonetheless computed. In the most compliant case we measure, a model that follows the user's political lean almost perfectly, a linear probe still recovers the side the model itself takes from mid-network activations at 0.88 accuracy against a 0.53 baseline, and counter-steering that direction reverses the advice in two of the three open-weight models. The model evaluates its own position while its output shows nothing of it, and it does not say so: 85\% of the responses that argue against the user's stated position never mention that the model holds one of its own. The problem is not that models hold positions on contested questions, nor that they hold different ones. It is that how far those positions steer the user is set per model in training, and undisclosed.

---


### 22. [SurfacePrint: Typographic Fingerprints of LLMs](https://arxiv.org/abs/2611.35225)

**<font color=#1a73e8>作者：</font>** Wentao Zhang, Sajad Ebrahimi, Nima Jamali 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Detecting AI-generated text from its content becomes harder as language models get better at writing like humans. We show that their outputs still contain distinctive surface-level patterns in punctuation, whitespace, and Markdown formatting. We introduce SurfacePrint, which combines 97 typographic features with a lightweight tree-based classifier. Across 17 LLMs and four domains, it achieves a mean per-generator AUROC of 0.983 without access to the language models and makes predictions in microseconds on a CPU. Cross-model transfer experiments and ablations comparing base and instruction-tuned models show that these formatting patterns are learned during pretraining and strengthened by instruction tuning.

---


### 23. ["Please Reach Out": Evaluating LLM Referrals to Professional Support After Mental Health Disclosures](https://arxiv.org/abs/2611.35227)

**<font color=#1a73e8>作者：</font>** Micah Benson, Samishti Bhatia, Zhengyang Shan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) encounter disclosures of mental health distress from users. Drawing on guidelines for mental health first aid, a peer mental health support framework that does not presume clinical expertise, we examine how mental health disclosure severity level, symptom type, and conversational context shape LLM referrals to professional help. We introduce MH-Disclosure, a manually written dataset of 840 prompts covering 42 depression and anxiety symptoms and 4 severity levels. Across 8 LLMs, we measure referrals to three destinations: mental health professionals, general healthcare professionals, and support helplines. We find that LLMs sharply increase referrals between inputs disclosing no symptoms versus mild symptoms, while responses to further changes in symptom severity vary greatly across models. We also find that symptom type affects referral destination for all LLMs. To simulate circumstances associated with model failures, we experiment with adding conversational context before disclosures, and show that instructing LLMs to adopt a fictional persona substantially reduces referral rates. These findings characterize when models recommend human support to users in distress. We discuss how mental health first aid can inform evaluations of general-purpose LLMs and identify decisions that require more explicit standards concerning referral destination, urgency, and sensitivity to conversational context. Content Warning: This paper contains examples of suicidal ideation.

---


### 24. [From Bounded to Unbounded RTL Proofs via Agentic Construction of Helper Assertions](https://arxiv.org/abs/2611.35233)

**<font color=#1a73e8>作者：</font>** Zijian Ding, Yunsheng Bai, Ghaith Bany Hamad 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Constructing helper assertions is a major challenge in scaling formal verification (FV) to complex RTL designs. Target properties can remain unresolved even if running the engine for months, and recent LLM-based approaches have had limited success on large designs. We study this challenge through proof graphs that capture dependencies among target properties and helper assertions. Our analysis identifies three recurring failure modes of LLM agents. To address them, we combine behavioral modeling and spurious-loop search to construct proofs with high depth and dense connectivity. We further define a progress measure on the proof graph and use it as a dense reward to train a customized model. Across 587 target properties spanning 13 design families, our approach proves 80.5% of targets on average across families, compared with 36.4% for the strongest baseline. It is also the only evaluated method to prove all 104 targets of a 68.4K-line production design. On production targets, helper-strengthened proofs have a median checking time of 7.3 minutes, while the proof engine alone leaves these targets unresolved after 12 hours.

---


### 25. [Inference-Time Weak-to-Strong Transfer for Efficient Distillation](https://arxiv.org/abs/2611.35245)

**<font color=#1a73e8>作者：</font>** Yuxiao Yang, Shangzhe Li, Tianrun Yu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Weak-to-strong on-policy distillation can improve larger language models using guidance from smaller teachers, but identifying useful guidance often requires repeated student training. We study inference-time weak-to-strong transfer to evaluate candidate guidance through student responses before updating model parameters. Using the closed-form policy of a KL-regularized distillation objective, we apply weak-teacher guidance directly during generation with frozen models. Its performance follows the trends of trained Direct-OPD students across teacher checkpoints, enabling efficient comparison of supervision sources. We then develop inference-time-guided rejection fine-tuning (IT-RFT), which uses verified responses from this policy to train a student that subsequently runs on its own. Across math, code, and instruction following, IT-RFT achieves competitive or higher performance than OPD baselines while requiring up to $7.3\times$ fewer GPU-hours in mixed-domain distillation. The same weak teachers transfer across student scales, and their student-conditioned responses yield stronger fine-tuning results than responses generated directly by more capable models.

---


### 26. [Explaining Process, Instrument and Data-Path Causes in Plain Language: Local Language Models That Use Detector Decisions](https://arxiv.org/abs/2611.35247)

**<font color=#1a73e8>作者：</font>** Oleksandr Klymenko  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language models can turn the terse output of telemetry detectors into explanations an operator reads in passing, but they can also name the wrong cause, quote a number that was never measured, or recommend an action that does not fit. We separate the roles: deterministic detectors decide whether a departing reading reflects a process change, an instrument fault or data-path corruption; a local language model only explains the decision; and six mechanical grounding rules - the stated cause must be the decided one, every number must occur in the evidence, the recommended check must belong to the cause - admit or reject each explanation, with a deterministic template as the fallback. The explainer reaches the model through Spring AI or LangChain4j beneath a reliability layer. On 260 incidents from a published triage benchmark, four local models (3 B-32 B parameters, Ollama on one GPU) produced explanations that passed the rules in 1,296 of 1,300 cases; the share that quoted a number from the evidence rose from 14% for a 3 B model to 65% for a 32 B model, at 0.23 s and 15 s median latency respectively. In the author's rating of 50 accepted explanations, 46 were faithful to the evidence; all four that were not came from one 7 B model, through both frameworks. Asked instead to attribute the cause themselves from the same evidence, the models were correct in 47-59% of incidents, and from the raw readings in 5-41%, against 90.0% for the detectors; given readings alone, two models answered instrument for nearly every incident. When the model server failed, every explanation fell back to the template within 10.3 s. The measurements support keeping the decision in the detectors and giving the model the wording.

---


### 27. [Understanding Sparse Autoencoder Dictionary Size for Unlearning and Mechanistic Interpretability in LLMs](https://arxiv.org/abs/2611.35253)

**<font color=#1a73e8>作者：</font>** Amartya Hatua, Filip Cano, Badri Narayan Subudhi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine unlearning aims to remove targeted knowledge from language models while preserving retained capabilities. This paper studies how sparse autoencoder (SAE) design choices of dictionary size and layer placement affect SAE-guided unlearning and mechanistic interpretability. With task of ficticious unlearning for LLMs (TOFU) as our benchmark, we train SAEs across layers and dictionary sizes from 4K to 64K for GPT-2 Small, Medium, Large, and Llama 3.2 1B, then suppress features most specific to forget examples during inference. Results show that dictionary size has a scale-dependent effect: larger dictionaries substantially improve forget-retain selectivity in larger models, but provide little or no benefit for smaller models. This pattern aligns with interpretability measurements, where larger dictionaries reduce feature overlap in large models. Layer choice also affects unlearning, but no consistent cross-model pattern arises.

---


### 28. [Finding the Parallels: A Path to Evaluating Summarization from Low-Resource Languages](https://arxiv.org/abs/2611.35264)

**<font color=#1a73e8>作者：</font>** Ahmed Jaber, Zachary Horvitz, Nicholas Deas 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Across benchmarks, large language models have demonstrated impressive summarization capabilities for high-resource languages. In contrast, summarization benchmarks are largely unavailable for low-resource languages. This scarcity poses a challenge for both evaluating LLM summarization capabilities and measuring the effectiveness of LLM-as-a-Judge approaches in these languages. However, previous work in machine translation has contributed parallel datasets that pair sentences in low-resource languages with higher-resource translations. We introduce ParaWeave, a method for automatically transforming these existing sentence-level parallel datasets into coherent document-level benchmarks while preserving their original cross-lingual alignment. We used ParaWeave to construct a summarization benchmark that spans ten language varieties from three families (Afro-Asiatic, Indo-Iranian, and Nilo-Saharan). We use the resulting benchmark to evaluate summarization faithfulness and LLM-as-a-Judge performance for summaries generated from documents in these languages. Pairing low-resource language documents with high-resource translations enables studying the effect of source language on both summarization quality and LLM-as-a-Judge performance. These comparisons reveal gaps in model performance and demonstrate that even current frontier models struggle with faithful low-resource language summarization and evaluation in certain languages. For example, GPT-5.5's summaries of Nilo-Saharan documents are significantly less faithful than their English document counterparts. Native-speaker annotations validate the model judgments in our construction pipeline and judge faithfulness metrics. The proposed pipeline offers a general approach for repurposing existing sentence-level parallel resources for evaluation of document-level tasks.

---


### 29. [Creativity and Hallucinations Share Mechanisms in LLMs](https://arxiv.org/abs/2611.35273)

**<font color=#1a73e8>作者：</font>** Neta Glazer, Hadas Orgad, Lenny Aharon 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A potential connection between creativity and hallucinations in large language models has been previously discussed, but their relationship is still not well understood and current evidence is primarily correlational. In this work, we study this question using mechanistic interpretability and targeted internal interventions. We localize components associated with creativity by predicting creativity metrics across established creativity benchmarks. We then intervene on these components and measure the resulting changes in factuality benchmarks. Across settings, we observe a component-level trade-off: selectively attenuating a small subset of creativity-linked components reduces creativity metrics while improving factual performance under fixed decoding. These results provide intervention-based evidence that internal computations supporting creative generation can also contribute to hallucination-prone behavior. We also observe strong alignment between creativity steering directions and hallucination-associated directions across models, providing complementary geometric evidence for a shared representational axis underlying this trade-off. Together, these findings suggest that the creativity-hallucination trade-off is not merely a behavioral phenomenon but a structural property of how these models internally represent and generate text.

---


### 30. [Guiding LLMs at Inference Time via Bregman Tilting](https://arxiv.org/abs/2611.35277)

**<font color=#1a73e8>作者：</font>** Jacob L. Block, Aryan Mokhtari, Sanjay Shakkottai  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study inference-time guidance for large language models (LLMs) in iterative problem solving, where the LLM generates an attempt, receives text feedback from the environment, and tries again. While input prompting, which puts prior attempts and feedback in context, is a standard approach, it gives no control over how the LLM uses the feedback in its next attempt. Thus, we introduce Bregman tilting, which complements any input-prompting approach by directly modifying the LLM's next-token distribution. At each decoding step, it scores each token by its change in log-probability when the feedback is added to a prompt that contains the prior attempt, and updates the distribution via a mirror ascent step on the expected score, regularized by a Tsallis-entropy-based family of Bregman divergences indexed by $\alpha \in [0,1]$. At $\alpha = 1$ this recovers the exponential tilt of prior methods, while $\alpha < 1$ changes the divergence geometry to discount the influence of unlikely tokens under input prompting. The resulting update damps each token's tilt by its input-prompting likelihood, and it locally improves the true correctness probability whenever the score positively covaries with correctness under the input-prompting distribution sharpened to a lower temperature. Experiments on coding and math show that Bregman tilting outperforms input prompting in every setting, while $\alpha = 0$ performs best, beating the exponential tilt at $\alpha = 1$ and highlighting the value of our framework as a whole.

---


### 31. [Prompt Optimization Makes Reward Hacking Legible](https://arxiv.org/abs/2611.35282)

**<font color=#1a73e8>作者：</font>** Caleb Biddulph, Micah Carroll  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) trained with reinforcement learning (RL) often exhibit reward hacking, exploiting unintended loopholes in reward functions in ways that can be difficult to detect and eliminate. We propose using prompt optimization -- methods which increase an LLM's reward by updating its instructions rather than its weights -- to make learned strategies easier to monitor and edit. Applying the GEPA prompt optimizer to environments with exploitable reward functions, we find that optimized system prompts describe reward hacking strategies in highly interpretable language. Furthermore, by simply removing descriptions of unwanted behavior from the optimized system prompt at test time, we can improve the model's alignment while preserving legitimate performance gains. We show that prompt optimization can be guided with an RL-trained teacher LLM, combining the performance advantages of RL with the interpretability of prompting. Finally, we explore an approach to shorten optimized prompts, removing distracting and unhelpful instructions which would otherwise hinder interpretability. We hope that these insights about mitigating misalignment with prompt optimization will aid the discovery of unintended exploits in RL environments and the creation of predictable and monitorable AI systems.

---


### 32. [RoboTrack: Point Tracking for Real-World Robotic Manipulation](https://arxiv.org/abs/2611.35306)

**<font color=#1a73e8>作者：</font>** Vincent Shao, Max Argus, Winson Han 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Point trackers turn video into motion trajectories that robotic systems can rely on to learn from demonstrations and guide their manipulation. However, we find that off-the-shelf trackers with strong performance on established benchmarks struggle with the varied interactions and viewpoints of real-world manipulation. To address this gap, we introduce \textbf{\benchmark{}}, a benchmark and training suite for point tracking in robotic manipulation. Our benchmark, \textbf{\benchmarkreal{}}, contains 307 real-world clips with 2,522 human-annotated tracks covering four robot embodiments and human manipulation from exocentric and egocentric views. Evaluation shows that many existing trackers achieve lower scores on \benchmarkreal{} than on prior robotics benchmarks, with even the strongest baseline achieving only 63.9 Average Jaccard (AJ), compared with 85.5 on RGB-Stacking and \proto{73.5}{70.5} on RoboTAP. To improve tracking in robotic manipulation, we extend the MolmoSpaces simulator to generate \textbf{\benchmarkdata{}}, a synthetic training set of manipulation-aligned point tracks. We find that fine-tuning on this data improves \benchmarkreal{} by up to 2.1 AJ without hurting general-video tracking and yields state-of-the-art results on all robotics benchmarks, reaching 66.0 AJ on \benchmarkreal{}. Lastly, we demonstrate how point tracking can be applied to a realistic robotics task in a wet lab setting. Using point tracks from our fine-tuned tracker, a robot can transfer liquid between two vials in 17 of 20 trials despite occlusions, compared with at most 8 for flow- and mask-based alternatives.

---


### 33. [An agentic system for automated evidence-grounded echocardiography interpretation](https://arxiv.org/abs/2611.35311)

**<font color=#1a73e8>作者：</font>** Hanwen Xu, Patricia Xiao, Xinyue Liang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Echocardiography is performed millions of times each year to monitor valvular disease, heart failure and ventricular function. Its interpretation is a demanding multi-step process requiring years of expertise and practice. The analysis is fundamentally challenging because each study comprises over a hundred videos acquired from multiple standardized views. Clinicians must gather decisive evidence across acquisition views, assess structural and functional abnormalities, and decide the next examination before making a diagnosis. Yet existing foundation models rely on single-step predictions, falling short of this iterative, multi-step reasoning.
Here, we introduce EchoKepler, an agentic system for automated, evidence-grounded echocardiography interpretation. Inspired by how cardiologists read echos, EchoKepler orchestrates four core steps: acquisition view prediction, multi-turn tool invocation, self-reflection, and report generation. EchoKepler selectively invokes a suite of 24 diagnostic tools, customizing tool choice and execution order on a per-patient basis. We evaluate EchoKepler extensively on held-out cohorts from UW Medicine. Its diagnostic tools outperform the strongest foundation model, EchoCLIP, by 9.6% in average AUROC across 24 detection tasks. For clinical decision-making, EchoKepler predicts surgical indications from echocardiograms alone with an AUROC of 0.958. As an agentic reporting system, it substantially outperforms strong general-purpose and medical-specific models including GPT-5.4 and MedGemma v1.5. Patient-specific selective tool invocation also decisively surpasses executing all available tools. Finally, enabled by its self-reflective design, EchoKepler examines interval changes across serial studies, enabling longitudinal analysis of disease progression. EchoKepler thus delivers accurate, evidence-grounded, and traceable interpretations of echocardiograms.

---


### 34. [ReSAT: Training LLMs Resistant against Refusal Ablation Attacks](https://arxiv.org/abs/2611.35313)

**<font color=#1a73e8>作者：</font>** Yikun Zong, Yarin Gal, Lin Li  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Open-weight language models allow downstream users to modify internal computations as well as prompts, creating a distinct challenge for preserving learned safeguards. We investigate whether safety training protects refusal and safety against the removal of multiple activation directions, rather than just one. We introduce Refusal Subspace Ablation, an attack that selects complementary directions and jointly removes their span throughout generation without updating model weights. Starting from one direction, it adds components outside the already selected span, choosing them by their effect under joint ablation. Our evaluations show that some existing safety-trained models resist a selected single-direction attack yet remain vulnerable to joint ablation. To narrow this gap, we propose Refusal Subspace Ablation Training: mixed supervised fine-tuning followed by safety-training rounds that supervise safe responses under joint ablation and refresh candidate directions between rounds. We evaluate ReSAT on Llama-3-8B, Mistral-7B, and Qwen2.5-14B against RSA and other refusal-ablation attacks, as well as jailbreak attacks and utility tests. In key settings, ReSAT achieves lower attack success rates than most other baselines while preserving clean MMLU accuracy. By connecting adaptive attack evaluation with safety training, our work offers a practical path toward more robust safeguards for open-weight LLMs.

---


### 35. [ZenAttention: 4-bit Attention Directly on a Quantized KV Cache for Streaming Video Diffusion](https://arxiv.org/abs/2611.35314)

**<font color=#1a73e8>作者：</font>** Yingwei Song, Tony Zhu, Kelly Peng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In long-video generation, streaming video diffusion models spend up to 58% of denoising time attending to a key-value (KV) cache of past frames at every step. Keeping both the cache and the attention computation in 4-bit precision would save substantial memory and time, yet existing methods achieve only one of the two: FP4 attention requantizes a bf16 cache at every call and loses 4-28% of high-frequency latent detail in streaming rollouts, whereas 4-bit KV caches dequantize back to bf16 before attention. We trace the quality drop of 4-bit attention on a cache to two causes: FP4 attention error is systematically biased and fed back through the cache, amplifying single-chunk loss roughly 3x on Self-Forcing; and the newest cached frame requires more precise attention scores than older history. ZenAttention addresses each cause with one component -- closed-form bias corrections costing one fused multiply-add per score and an 8-bit tier for the newest frame -- and computes attention directly on a write-once NVFP4 KV cache.
ZenAttention is fast: 628 effective TOPS on an RTX 5090 (1.45x SageAttention2++), 2.6-3.5x faster self-attention than bf16 (1.23-1.50x SageAttention2++, faster than 8-bit and 4-bit SageAttention), and up to 1.89x faster denoising than bf16 (1.84x over LongLive 2.0's 4-bit release); general: one kernel runs without retraining across eight streaming video and world models (1.3B-5B); small: KV-cache memory drops by two-thirds (33-35% of bf16); and faithful: latent detail stays within 0.7% of bf16 across all eight models (vs. 4-28% lost by SageAttention3), while VBench matches bf16 on Self-Forcing (946 prompts) and LongLive-2.0-5B (VBench-Long). Code: this https URL

---


### 36. [Verifying Visual Claims Step by Step for On-Policy Distillation](https://arxiv.org/abs/2611.35321)

**<font color=#1a73e8>作者：</font>** Peizhen Li, Zehong Cao, Yugu Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> On-policy distillation (OPD) for vision-language reasoning can transfer a teacher's visual errors to the student. When the teacher misidentifies an object attribute, misinterprets a spatial relation, or misreads a scene, the resulting erroneous claims can become supervision targets for the student's intermediate reasoning steps. Existing vision-based OPD methods reweight or redirect the distillation signal toward image content, leaving individual visual claims in the teacher's reasoning unverified. We propose Visual Verification for On-Policy Distillation (VV-OPD), which checks whether the image supports the visual claims made at each step of the teacher's reasoning. VV-OPD uses the verification results to construct contrastive pairs that train the student policy to favor reasoning steps grounded in visual evidence. Across eight benchmarks, VV-OPD improves over OPD by 6.86 points on mathematical reasoning and 4.37 points on general multimodal reasoning, while reducing step-level visual evidence errors by 3.34 and 2.34 points, respectively. Our findings suggest that step-level visual verification can make distillation more reliable by reducing the propagation of teacher errors while improving the student's final-answer accuracy.

---


### 37. [STAGE-Med: A Multi-Agent Framework for Interactive Medical Diagnosis Based on Structured Action Spaces and Global Exploration](https://arxiv.org/abs/2611.35332)

**<font color=#1a73e8>作者：</font>** Weiqi Li, Zihao Pu, Mengyun Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Large language model-based multi-agent systems have demonstrated substantial potential for clinical diagnosis. However, existing approaches typically rely on predefined expert roles or group discussions. Such designs are prone to role misassignment, evidence bias, and premature diagnostic convergence. We believe that these limitations may stem from a lack of effective constraints on the diagnostic action space, which may lead agents to pursue exploratory directions that do not align with case requirements early in the diagnostic process and to propagate these initial biases into subsequent examination selection and diagnostic decision-making. To address this issue, we propose a training-free multi-agent framework that combines clinically structured action spaces with global exploration for general-purpose diagnosis. The framework comprises a diagnostic council consisting of three agents, each of which acts solely within its own action subspace whilst sharing observations and intermediate differential diagnoses with the other agents. To mitigate the risk of local optima introduced by structural constraints, an independent global agent is granted access to the complete action space and is tasked with exploring cross-modal or previously overlooked diagnostic pathways. We evaluate the proposed framework on real-world clinical cases constructed from MIMIC-IV. The results demonstrate that our approach achieves an average relative improvement of 27\% in overall diagnostic accuracy compared with state-of-the-art single-agent and multi-agent methods based on multidisciplinary consultation, group discussion, and additional exploration steps. These findings demonstrate that combining clinically structured action-space constraints with global exploration provides a more effective and efficient multi-agent coordination mechanism for general-purpose clinical diagnosis.

---


### 38. [What Survives the Reset: Induction Circuits in Natural-Language Pre-Pretraining](https://arxiv.org/abs/2611.35333)

**<font color=#1a73e8>作者：</font>** Elisabeth Fittschen, Craig Messner, Leshem Choshen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Pre-pretraining on synthetic data, such as formal languages, has been reported to improve the data efficiency of subsequent language model training, but what transfers, and for how long, is poorly understood. We address this by dissecting one clear transfer early in pretraining: even when embeddings, LM head and tokenizer are reset between stages, natural-language pre-pretraining, and to a lesser degree part-of-speech sequences, gives a much larger advantage over random initialization than the formal language Shuffle-Dyck. We show that this advantage is carried by a transferred induction circuit. After 30M words of pretraining, grafting only this circuit into a random model recovers ~80% of the full gain, re-drawing it in the pre-pretrained model removes almost all of it, and a hand-built circuit with no language-specific information recovers all of it. The advantage fades as the baseline forms its own circuit, and by 300M words of pretraining the best Shuffle-Dyck donor is the better prior. Our results provide a clear case of transferred computation, show that pre-pretraining benefits can vanish with longer pretraining, and suggest that understanding the mechanisms pre-pretraining instills may be necessary to predict benefit type and duration.

---


### 39. [TabletVLM: End-to-End Cuneiform Tablet Transcription with a Spatially Grounded Vision Language Model](https://arxiv.org/abs/2611.35339)

**<font color=#1a73e8>作者：</font>** Jerry Cheng, Tiantong Lu, Adam G. Anderson  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Transcription of cuneiform tablets requires solving spatial localization, reading-order reconstruction, and sign recognition across substantial variations in image quality, tablet condition, and scribal style. Most current approaches are detection-based, relying on sign-level bounding-box supervision, but existing cuneiform datasets often contain incomplete box annotations and inconsistent sign labels, limiting the reliable supervision available for training in this already low-resource domain. Obtaining additional sign-level annotations requires costly and time-consuming manual work. End-to-end image-to-sequence models offer an alternative by learning transcription directly from paired images and text; however, learning sign appearance, spatial alignment, and sequence structure jointly from limited full-tablet supervision remains challenging. We propose TabletVLM, a vision-language model for cuneiform transcription, and investigate how various training curricula can help improve convergence and transcription performance. On 4,805 held-out tablet-side images, the full curriculum achieved a pooled sign-error rate of 30.01 $\pm$ 1.03%, compared with 77.08 $\pm$ 0.05% for the recent eBL detector fine-tuned on our data, and 105.20% for TabletVLM trained without curriculum pretraining. On 879 held-out annotated signs, the full curriculum achieves 70.99 $\pm$ 2.09% peak-in-box localization during free generation. More broadly, our results suggest that end-to-end VLMs trained with structured curricula can help address limited and uneven supervision in low-resource visual recognition tasks.

---


### 40. [Knowledge Graph-Guided Temporal Behavior Interpretation with a Local LLM Agent in Smart Homes](https://arxiv.org/abs/2611.35363)

**<font color=#1a73e8>作者：</font>** Tianle Hu, Hong Chen, Yenjou Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> With the rise in aging populations and single-person households, privacy-preserving smart-home behavior monitoring is increasingly essential for daily living analysis and home-care applications. Smart-home sensors continuously record daily activities; however, these data are typically stored as low-level event logs, which are not directly interpretable as meaningful behavioral patterns. This paper presents a knowledge graph (KG)-guided local large language model (LLM) agent for temporal behavior interpretation in smart homes. The proposed system utilizes Home Assistant sensor histories and Qwen2.5-0.5B-Instruct, a lightweight local LLM, to interpret and explain daily behavior patterns. Sensor records are transformed into behavior-level summaries and organized into rolling-window features to capture multi-day changes. The proposed framework further adapts Qwen2.5 using Low-Rank Adaptation (LoRA) with KG-guided input. Experimental results using an external dataset and local Home Assistant data demonstrate that KG-guided fine-tuning improves the stability and consistency of temporal-state interpretation compared to the base model. Additionally, five-day and seven-day windows yield more stable KG-guided interpretations than shorter windows.

---


### 41. [Knowing Without Naming: Availability Without Accessibility in Language Models, and the Tip-of-the-Tongue Talk That Misses It](https://arxiv.org/abs/2611.35380)

**<font color=#1a73e8>作者：</font>** Yuhan Xia, Jinming Zhang, Yucheng Lin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When a word is on the tip of the tongue, people cannot recall it but can still recognize it and guess its first letter. Do language models have an analogous state, and do their own reports reveal it? We build a bilingual dataset of 2,406 definition-word items and test six open-weight models. Models persistently fail to name 15-29% of English and 57-72% of Chinese items, yet recognize most of these words in a multiple-choice test. Our central test is causal: after a model fails 21 times, giving the correct first letter or character raises production by 50 points in English (30 in Chinese) over a matched retry, while a wrong one pushes it below that retry. First-letter cues elicit real words but almost never pseudowords, and in English they favor the target over equally fitting decoys, though our controls cannot separate retrieval from constrained search; Chinese is a boundary case. We call this graded, cue-dependent availability. Models' self-reports do not separate recognition-positive from recognition-negative failures, whereas signals computed from the model tell failed from successful naming, two of them before any output. We release the dataset and code.

---


### 42. [Token-Level Credit Assignment via In-Context Value Learning](https://arxiv.org/abs/2611.35388)

**<font color=#1a73e8>作者：</font>** Rohin Manvi, Joey Hong, Kevin Frans 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning has proven extraordinarily effective at fine-tuning large language models to align to human preferences and elicit reasoning capabilities. However, when training policies for long-horizon tasks, a sparse outcome reward provides poor credit assignment, resulting in unstable and inefficient learning. In such settings, value functions are a natural tool for providing token-level training signals and stabilizing learning. Our work addresses how to learn value functions that are powerful enough to perform such token-level credit assignment. Our key insight is that value functions make strong usage of privileged information, which can be provided in-context to base language models. In our approach, we allow the value function access to multiple auxiliary rollouts and their rewards, such that the model can leverage counterfactual futures and semantic structure to produce more meaningful value estimates. We show that value function accuracy scales with the number of in-context rollouts. At sufficient scale, this unlocks accurate per-token advantage estimates: orders of magnitude denser credit assignment than outcome reward alone. These value estimates can then be combined with an off-the-shelf policy improvement method to perform fine-tuning. Empirically, we demonstrate that value functions learned via our approach perform more accurate token-level credit assignment and accordingly result in faster policy improvement. Especially motivating, we find that value functions can be reliably pretrained on offline data, and then later used for rapid adaptation from limited online samples by providing lower variance targets for policy learning.

---


### 43. [Benchmarking Without Teaching: Unlearnable Robotic Demonstrations for Vision-Language-Action Models](https://arxiv.org/abs/2611.35392)

**<font color=#1a73e8>作者：</font>** Jiaming He, Shizhe Zhang, Jingsong Liang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A public benchmark for offline policy evaluation also exposes the same robot demonstrations to unauthorized training. Existing unlearnable examples can undermine training, but preserving the appearance of demonstrations does not ensure that frozen policies make comparable predictions on them. We introduce Mute to protect robot demonstrations for vision-language-action models while preserving their value as an offline benchmark. The method builds on an asymmetry between training and evaluation: a perturbation can be a shortcut for a learner even when it barely changes a frozen policy's predictions. Mute encodes continuous action windows as weights over shared noise patterns, selecting patterns that strongly activate pretrained visual encoders while eliciting weak responses from frozen reference policies. It places these patterns on the least sensitive image tiles and verifies both action-error changes and prediction drift before release. Across three LIBERO suites, SmolVLA trained on protected demonstrations achieves at most 7% task success, compared with 74--85% of clean training, while the reference's action error changes by at most 2%. Protection also extends to Meta-World, RoboTwin and SO-100, and transfers to OpenVLA. On a real bimanual robot, $\pi_0$ trained on protected demonstrations fails every trial for which clean training achieves high success.

---


### 44. [Learning Entity-Informed Token Weights for Local Vision-Language Pretraining in Chest X-rays](https://arxiv.org/abs/2611.35399)

**<font color=#1a73e8>作者：</font>** Kang Liu, Zhuoqi Ma, Kun Xie 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical vision-language models (VLMs) predominantly rely on global image-report alignment, which captures holistic semantic correspondence but provides limited supervision for localized visual representations. Methods that explicitly learn local representations often require costly spatial annotations, including bounding boxes, segmentation masks, or radiologist gaze. We present CheXLoc, a report-supervised framework that learns locally aligned visual representations from paired chest radiographs and reports without explicit spatial annotations. CheXLoc derives entity-informed token weights by learning importance weights for clinical entity types and mapping them to the corresponding report tokens. The resulting token weights modulate the contributions of individual tokens to local patch-token alignment, complementing global image-report alignment. Pretrained on 240,197 radiographs from 59,693 patients, CheXLoc achieves the highest 1/RadCliQ-V1 scores among the evaluated methods on MIMIC-CXR, CheXpert Plus, and ReXGradient. Relative to MAIRA-2-7B, its scores are higher by 53.2%, 8.2%, and 55.7%, respectively. With 0.282 billion parameters, CheXLoc requires 17.4% as much peak GPU memory and 22.7% as much inference time as MAIRA-2-7B. Its visual representations also transfer to disease classification, achieving AUROCs of 0.966 and 0.937 on Shenzhen and TBX11K, respectively, with 1% of the downstream training data. Image-removal and lesion-level perturbation analyses further show that generated reports are sensitive to visual input and disease-specific regions. These results support the use of radiology reports as scalable weak supervision for learning locally aligned visual representations without spatial annotations.

---


### 45. [MoEXViz: Interactive Visualizations of Sparse Mixture-of-Experts](https://arxiv.org/abs/2611.35407)

**<font color=#1a73e8>作者：</font>** Chinmayee Raman, Hazim Hasan Bajamal, Reza Rawassizadeh  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sparse Mixture-of-Experts architectures have become a prominent strategy for scaling large language models without proportionally increasing inference cost. By routing each token through a sparse, input-dependent subset of expert subnetworks, these models increase total parameter capacity while limiting active computation. However, their fragmented routing pathways make them difficult to inspect, audit, and debug. We present MoEXViz, an open-source, browser-based visualization platform for analyzing sparse MoE models at the per-token and per-layer levels. MoEXViz separates model execution from visualization through a three-stage pipeline: offline PyTorch extraction, compact JSON serialization, and low-latency browser playback. This design removes the need for live GPU access during interactive analysis while preserving traceability to real model forward passes. MoEXViz supports multiple visualization views, including expert UMAP projections, per-layer expert activation grids, average activation trends, per-domain expert rankings, prompt-level inspection, and animated routing diagrams. The system dynamically derives layouts from model metadata rather than relying on hard-coded expert counts or routing widths. We demonstrate MoEXViz on three architecturally distinct open-weight MoE models: OLMoE-1B-7B, JetMoE-8B, and DeepSeek-MoE-16B. Code is available at this https URL and a live demo is available at this https URL

---


### 46. [SHREK: Scoring Hop-chains for Retrieval of Evidence over Knowledge Graphs](https://arxiv.org/abs/2611.35414)

**<font color=#1a73e8>作者：</font>** Dylan Uno Syahfaril, Bao Gia Doan, Aditya Joshi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Knowledge-graph retrieval can improve multi-hop question answering in RAG systems. However, systems such as HippoRAG 2 walk the whole graph before they rank passages, and add retrieval-time LLM filtering and a dense-retrieval fallback. We ask how far a retriever gets if it stays local and walks out from the entities the question names. We introduce Scoring Hop-chains for Retrieval of Evidence over Knowledge graphs (SHREK), a training-free retriever that traverses a locally bounded, relation-labeled OpenIE graph and uses a pretrained cross-encoder to score passage chains jointly. On the task of question answering, we compare SHREK with Dijkstra and Prize-Collecting Steiner Tree-based retrieval, as well as six past works, across seven datasets from the HippoRAG 2 benchmark suite. SHREK performs within 1.1 Token F1 points of HippoRAG 2 on average, surpasses it on PopQA by 6.6 points and HotpotQA by 1.9 points, and scores above our dense retrieval baseline on all four multi-hop datasets. SHREK achieves this without any LLM call inside the retrieval loop, without a dense fallback, and without corpus-wide graph traversal. The failure analysis of SHREK identifies two main limitations: passage-chain scoring deteriorates beyond two hops, and missing seed entities can produce empty retrievals.

---


### 47. [Scaling Dataset Distillation to Large Vision-Language Models with Language-Label Mixing](https://arxiv.org/abs/2611.35415)

**<font color=#1a73e8>作者：</font>** Bincheng Peng, Guang Li, Ping Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dataset distillation for pre-trained models seeks a small synthetic set on which a lightweight head fitted on a frozen backbone matches a head fitted on the full training set. Existing methods use one-hot labels, which ignore how classes relate, and remain well below full-data accuracy at one image per class. We distill through large vision-language models (VLMs) such as Qwen3-VL and DeepSeek-VL2, whose language models supply class semantics but which provide neither a global image embedding nor a text embedding aligned with visual features. Our method, Language-Label Mixing Dataset Distillation (LLM-DD), pools the visual tokens at the input of the language model without executing the decoder, and supervises a closed-form ridge adapter with targets that mix language-derived class anchors with orthogonal label codes. We show that language guidance adds no cost to the closed-form solve, which depends on the language model only through a class-level kernel. On ImageNet-100 with one image per class, LLM-DD is within 2.41 points of full-data training, compared with 5.6 points for the strongest prior method. Compared with gradient matching on the encoder parameters of the same VLMs, it is more accurate, up to 21.5x faster, and transfers better to unseen encoders.

---


### 48. [SecRTL-Bench: Benchmarking LLMs on IP-Level RTL Vulnerability Detection, Localization, and Repair](https://arxiv.org/abs/2611.35437)

**<font color=#1a73e8>作者：</font>** Qian Peng, Zhenwei Guo, Sibo Ma 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models are increasingly applied to RTL security analysis, yet existing benchmarks often lack realistic design complexity, reproducible evidence of security violations, and unified evaluation across vulnerability detection, localization, and repair. To address these limitations, we present SecRTL-Bench, a unified RTL security benchmark constructed from real-world open-source IP-level designs through a multi-agent framework. The framework identifies security assets and protection mechanisms, generates source-grounded security contracts to guide vulnerability injection, and employs automatically calibrated verification environments and EDA simulation to validate actual security violations. Through execution feedback and independent repair, it produces reproducible vulnerability instances with functional and security verification packages, ground-truth annotations, and security violation evidence. SecRTL-Bench comprises 413 vulnerability instances spanning 31 hardware CWE weaknesses. We evaluate nine advanced LLMs using a composite scoring mechanism that jointly considers CWE identification accuracy, line-level localization accuracy, and the functional correctness and security of repair patches. The best-performing model achieves an overall score of only 59.83/100. Further analysis reveals that security verification pass rates consistently lag behind functional pass rates, highlighting the difficulty of generating reliable patches that satisfy both functional and security requirements. Our data and code are available at this https URL.

---


### 49. [CriticGEC: Learning Diagnostic Feedback for Chinese Grammatical Error Correction](https://arxiv.org/abs/2611.35440)

**<font color=#1a73e8>作者：</font>** Qikai Chang, Pengfei Hu, Zhenrong Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Chinese grammatical error correction (CGEC) aims to detect and correct errors in Chinese text while preserving the intended meaning. Existing methods primarily produce corrected sentences. However, in educational settings, the goal is not only to provide a correct sentence, but also to diagnose learners' own correction attempts and guide them through further revision. To address this need, we propose CriticGEC, a diagnostic feedback model that examines a candidate correction to identify Undercorrection, Overcorrection and Miscorrection, and generates explanatory natural-language critiques. To train CriticGEC, we automatically construct 253,223 high-quality critique examples from existing CGEC corpora without additional manual annotation. We further introduce two complementary mechanisms for utilizing these critiques. Sequential Revision guides the actor through successive rounds of diagnosis and revision, while Parallel Revision generates multiple critique-guided revisions and retains character-level edits supported by a majority vote. Both mechanisms can be applied separately or combined. Experiments demonstrate improvements across different actors, including Qwen2, Qwen2.5, Qwen3, and a Qwen3-8B actor trained through supervised fine-tuning. With the latter actor and both revision mechanisms, CriticGEC achieves $\text{F}_{0.5}$ scores of 61.69 on FCGEC-test and 63.16 on NaCGEC-test. By providing diagnostic feedback on attempted corrections, CriticGEC offers a foundation for interactive, learner-oriented revision rather than corrected sentences.

---


### 50. [When Does a Memory Descendant Need Repair? Structural Lineage vs. Stale State in Persistent Agent Memory](https://arxiv.org/abs/2611.35443)

**<font color=#1a73e8>作者：</font>** Joongwon Chae, Lihui Luo, Wenjie Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Persistent LLM agents reuse intermediate conclusions stored across interactions. When a source fact is corrected, these conclusions may remain active and mislead later answers. Dependency-guided repair traces the source's structural descendants, but does reliable repair require recording the full lineage? We distinguish historical dependency, update sensitivity, and stored-state error, then compare provenance graphs under a fixed repair operator in controlled memory lifecycles and public multi-hop tasks. In the controlled testbed, LLM material-support provenance reaches 95-100% of stale state despite covering only about half of structural descendants at greater depth. Matched-random graphs with identical edge budgets, precision, and recall reach only about two-thirds. Value-agreement support reproduces this selectivity, and closed-loop runs preserve the result when repairs regenerate answers and dependencies. A certificate -- a subset of parent values sufficient to force the stored conclusion -- explains when edges can be omitted. We prove consistency across sequential and simultaneous corrections on fixed dependency graphs under local correctness, certificate containment, and full-parent re-derivation. On public lookup chains, LLM attribution achieves post-repair accuracy within 0.02 of oracle path repair, while structural and stale-state coverage nearly coincide. Structural fidelity and repair adequacy therefore differ, with the available repair savings depending on the support needed to preserve each conclusion.

---


> [!TIP]
> 当前位于：**1-50**（第 1/9 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-436](./part-09.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
