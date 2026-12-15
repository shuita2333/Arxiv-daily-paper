# 🧠 大模型相关研究 | 2026年12月16日

> 本类共 **486** 篇论文：已确认 **455** 篇，待复核 **31** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**201-250**（第 5/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-486](./part-10.md)

---

### 201. [Consensus Without Verification: When Does Multi-Agent Debate Outperform Majority Voting?](https://arxiv.org/abs/2612.20577)

**<font color=#1a73e8>作者：</font>** Qiaohong Zhang, Jialong Chen, Zhihai Hu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-agent debate (MAD) is considered a promising inference-time approach for improving large language model reasoning. Yet it remains unclear whether its gains arise from agent debate or merely from independent sampling. We systematically diagnose standard MAD across six datasets and seven model families, covering instruction-tuned and reasoning models. Our analysis shows that MAD's effectiveness is highly conditional. Reasoning models generally outperform the initial majority vote baseline after debate, whereas instruction-tuned models often perform worse. Additional debate rounds increase consensus without reliably improving accuracy. At the sample level, debate corrects some initially incorrect decisions but also overturns some initially correct ones. To explain these observations, we develop a verification-aware belief-evolution framework based on the Dirichlet-Compound-Multinomial distribution. The framework decomposes debate-induced belief change into social aggregation, correction inflow, and correct-evidence loss. We show that positive belief drift occurs exactly when correction inflow outweighs the combined effects of correct-evidence loss and adverse social influence. On this basis, we derive practical guidelines for selectively applying debate to models capable of reliable verification and samples without strong initial consensus. Across seven reasoning models, these guidelines retain the benefits of debate while reducing inference-token consumption by 65.70% relative to standard MAD.

---


### 202. [CatalytOne: A Graph-Language Multimodal Model for Catalytic Materials](https://arxiv.org/abs/2612.20583)

**<font color=#1a73e8>作者：</font>** Yanjie Li, Jian Xu, Shiming Xiang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Property prediction and inverse design are two core tasks in data-driven materials discovery, yet existing methods typically model them separately. In mainstream closed-loop inverse design systems, structure generation and property evaluation are often performed by two independent models. Differences in their representation spaces and data distributions may lead to mismatched domains of applicability, introducing distribution shifts and evaluation biases that reduce the reliability and stability of the generation-evaluation process. In this work, we propose CatalytOne, a graph-text multimodal large language model that unifies catalytic material property prediction and CIF-level inverse generation within a shared representation space. CatalytOne adopts a two-stage training strategy. In the first stage, multimodal supervised fine-tuning jointly learns property prediction and inverse design, capturing the bidirectional relationship between catalytic configurations and target properties within a shared representation space. In the second stage, Group Relative Policy Optimization (GRPO) is introduced together with a multi-objective reward function that accounts for factors such as the physical plausibility of generated CIFs, thereby improving structural quality. Experimental results demonstrate that CatalytOne achieves strong performance on both property prediction and inverse design tasks.

---


### 203. [Accuracy Is Not a Threshold: Image-Text Matching Decisions on Retrieved Pairs](https://arxiv.org/abs/2612.20600)

**<font color=#1a73e8>作者：</font>** Ivana Beňová, Michal Gregor, Jaroslav Kopčan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision--language models (VLMs) are commonly evaluated with image--text matching (ITM) benchmarks, where a model has to decide whether an image and a caption match and the incorrect pairs are handcrafted. We call this binary classification of a pair by a model a matching decision. The same decision is made in retrieval, where matching heads, prompted VLMs and multimodal re-rankers re-rank or filter the top candidates returned by an embedding model. These candidates are similar to each other, and telling them apart needs the fine-grained understanding that ITM benchmarks test, so a decision with a higher ITM accuracy should re-rank them better. In this paper, we test this expectation. We use \svo{} as the ITM benchmark and, with its images and captions as candidates, as a retrieval collection. For 100 caption queries and 100 image queries, the top-10 candidates of five embedding models were judged by human annotators, and we re-rank these lists with seven matching decisions. We find that ITM accuracy orders the decisions correctly but says nothing about the size of their effect. The matching heads of BLIP-2 and FLAVA have almost the same accuracy (63.4\% and 62.4\%), yet re-ordering by the BLIP-2 head raises the judged Success@1 by 6 to 8 points while re-ordering by the FLAVA head lowers it by 5 to 7. Every decision loses much of its gain when it is used as a filter at its own threshold, and none of the gains is visible when only the benchmark's annotated pair of a query counts as correct. Our findings suggest that a matching decision meant for retrieval should be selected on judged retrieved pairs and used as a score rather than as a filter.

---


### 204. [When Do Students Turn to GenAI? Help-Seeking, Independent Effort, and Learning Practices in Computing Education](https://arxiv.org/abs/2612.20604)

**<font color=#1a73e8>作者：</font>** Shajnin Haque Aishy, Sajjad Ullah, Ajwad Anwar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Generative AI (GenAI) is increasingly used by computing students for academic support, raising concerns about independent problem-solving, peer learning, and institutional practices. This study examines how undergraduate computing students in Bangladesh integrate GenAI into their learning and how help-seeking patterns and academic conditions shape its use. We employed a sequential explanatory mixed-methods design, combining a survey across 11 public and private universities with follow-up interviews. Students who turned to GenAI as their first step on assignments reported lower confidence in working independently, greater perceived skill weakening, and more minimal-change copying than those who attempted tasks independently first. Interviews further revealed a shift from conceptual assistance during less demanding periods to shortcut-oriented use under clustered deadlines. Students also described changes in peer learning and mentoring, while unclear course policies and output-focused assessment shaped their use of GenAI. Although students valued GenAI as an accessible learning resource, they expressed support for more structured pedagogical integration. Drawing on these findings, we propose a conceptual, low-cost framework that aligns AI availability with learning and assessment contexts to support independent reasoning while retaining the educational benefits of GenAI.

---


### 205. [REGARD: Multi-Target Grounding and Relational Referring in Text-Rich Images](https://arxiv.org/abs/2612.20606)

**<font color=#1a73e8>作者：</font>** Yunxiang Zhang, Zongyi Li, Yan Hong 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern vision-language models (VLMs) can read dense pages and answer holistic questions, yet often falter when grounding answers to exact spatial evidence or reasoning over user-specified regions. Meanwhile, existing benchmarks largely evaluate single-span localization or isolated box reading on clean digital pages, overlooking real-world queries requiring grounding complete target sets, visual reasoning across multiple referenced regions, or handling distorted scene text in the wild. To bridge this gap, we build a scalable multi-region visual-text data engine that decouples visual-spatial query synthesis from coordinate regression via symbolic region indexing and dual-stage verification, constructing a large-scale (~96K) training corpus and REGARD, a human-curated benchmark spanning documents, tables, charts, infographics, user interfaces, and natural scene photographs. Across text grounding, region referring, and region-conditioned grounding tasks, REGARD evaluates multi-target retrieval, region understanding, cross-region visual association, comparison, quantification, and verification. Benchmarking frontier proprietary and open-weight VLMs on REGARD reveals that even models with strong holistic visual question answering (VQA) accuracy struggle with complete multi-target grounding, multi-region reasoning, and distorted scene text. We further propose a two-stage post-training framework coupling crop-privileged on-policy self-distillation (OPSD) with set-aware multi-task group-relative policy optimization (GRPO), substantially advancing multi-target grounding and referring on REGARD while transferring effectively to external benchmarks.

---


### 206. [Capable Yet Inaccessible: Strategy Collapse in Multi-Strategy Large Language Model Reasoning](https://arxiv.org/abs/2612.20613)

**<font color=#1a73e8>作者：</font>** Sunbowen Li, Dandan Song, Yinuo Ge 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are often trained on diverse reasoning trajectories to solve problems with multiple strategies. Yet without explicit instructions, models frequently exhibit strategy collapse, repeatedly relying on one strategy even when they can execute another if prompted. We study this gap between execution capability and autonomous choice in verifiable symbolic search (breadth-first vs. depth-first) and in natural-language Euclidean geometry (synthetic vs. coordinate proofs). In symbolic search, a prompt-trained model solves 98% of problems without prompts yet never autonomously covers both strategies on the same problem, despite executing the neglected strategy more accurately when prompted. Controlled interventions trace this gap to the first step where the strategies diverge: guiding that single legal step without prompts substantially restores neglected-strategy execution (up to 95.9%), and supervising this early fork restores dual-strategy coverage to 86%--88% across training seeds, while revealing trade-offs with tagged execution. In geometry, where coordinate proofs dominate training length and reliability, omitting training prompts intensifies coordinate concentration (57% to 87%) and forcing mixed strategies lowers accuracy under equal compute. Overall, autonomous accessibility is distinct from execution capability: unlocking diverse reasoning requires supervising early branching decisions, while turning diversity into test-time gains requires reliable, complementary strategies. The symbolic experiment environment is available at this https URL.

---


### 207. [How LLMs Distinguish Threats from Offers](https://arxiv.org/abs/2612.20614)

**<font color=#1a73e8>作者：</font>** Julia Karbing, Philip Torr, Lewis Hammond  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Threats and offers are fundamental to strategic interactions between agents. Competently navigating multi-agent settings requires the ability to distinguish between threats and offers and assess their strategic implications. With the prospect of LLM-based autonomous agents being deployed as representatives or advisers to humans in consequential domains, it is therefore important to understand how LLMs reason about threats and offers. In this paper, we propose a formal theory of threats and offers grounded in causal games, and use it to empirically investigate how current LLMs classify and reason about such proposals. We find that threat labels are strongly associated with recipient welfare judgements and respond substantially to stated welfare comparisons and strategic changes. These findings support partial consistency with our definition, alongside systematic divergences and substantial variation between LLMs. In our setting, co-player predictions are also generally accurate but often match the LLM's own assessment.

---


### 208. [ResGraft: Two-Regime Residual-Write Attribution and Selective Grafting for Long-Video MLLMs](https://arxiv.org/abs/2612.20615)

**<font color=#1a73e8>作者：</font>** Qi Lu, Shiyan Tong, Shujie Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long-video multimodal large language models (MLLMs) incur severe prefill latency and memory overhead from dense visual token sequences. Existing compressors face coupled trade-offs: entry pruning drops early visual cues, late pruning retains full sequences across most layers with millions of added parameters, hard pruning loses fine details resisting language priors, and ungated merging injects distractors. We propose ResGraft, a unified two-regime framework aligning compression with early spatial consolidation and mid-decoder semantic convergence on a frozen backbone. ResGraft scores tokens via precomputed output-projection Gram attribution calibrated via compact counterfactual Direct Preference Optimization (DPO), guarded by a variance inflation factor (VIF) gate, and applies compatibility-gated sibling grafting within one millisecond per stage. With one frozen checkpoint per backbone, ResGraft leads all compressed baselines across LongVideoBench, Video-MME, and MLVU with up to 42.2% fewer token-layers than GlimpsePrune, transfers zero-shot to InternVL2.5-8B at 67.2% lower compute, reaches 34.77% description accuracy on EventHallusion, and boosts two-replica serving throughput by up to 20.6%. Our code is available at this https URL.

---


### 209. [SignEcho: Asymmetric Unification and Bidirectional Verification for Sign Language Recognition and Generation](https://arxiv.org/abs/2612.20616)

**<font color=#1a73e8>作者：</font>** Chang Liu, Niccolò Biondi, Ke Han 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent efforts to unify sign language recognition and generation typically adopt a shared motion representation, either discrete tokens or continuous features. However, the two tasks have different modeling requirements, as recognition benefits from continuous features that keep the fine hand details separating similar signs, whereas generation favors discrete tokens that select one of the many valid motions of a gloss. Moreover, existing unified models largely focus on joint training, leaving their complementary capabilities underutilized at inference time. We introduce SignEcho, an asymmetric unified framework that addresses both limitations within a single language model. SignEcho uses continuous motion features for recognition and discrete motion tokens for generation. Because both directions share one model, SignEcho can perform training-free self-verification, where the model checks its own candidates in both directions, rescoring candidate glosses by how well they agree with the observed motion and selecting among candidate generated motions by how well they are recognized as the target sign. On the isolated sign benchmarks NationalCSL-DP and ASL Citizen, SignEcho achieves state-of-the-art performance in both tasks, with recognition accuracies of 94.61% and 82.16% and back-translation accuracies of 96.24% and 75.61% for its generated signs. Self-verification accounts for 2.4 and 14.1 points of these back-translation accuracies, without additional models or training.

---


### 210. [Clocked HRM: A Two-Timescale Hierarchical Reasoning Model](https://arxiv.org/abs/2612.20623)

**<font color=#1a73e8>作者：</font>** Yerzhigit Issa, Alua Makpyr, Nurdana Bakytzhan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language-model agents spend much of their time re-reading long, growing conversations. Serving them well requires three properties at once: decoding speed close to a dense Transformer, compatibility with prefix caching, and a compact summary of the past. We present Clocked HRM, the architecture behind Theia Eos. Clocked HRM splits the fast path into two stages with different views of the context: a first stage that reads the whole document with full attention, and a second stage that sees only a local window plus one final global layer. The stages are connected by a slow recurrent module with a fixed-size state, updated at clock ticks and at boundary tokens such as line breaks and role and tool-call markers, an idea inspired by the hierarchy of timescales in the cerebral cortex. This information barrier turns the slow module from an ignored component into a load-bearing one (disabling it increases the loss by 1.1-1.7 nats at the small scale and by 1.9 nats at 0.5B). In a single comparison at 0.5B parameters, Clocked HRM (with 5% more parameters than the baseline) improves on a dense Transformer by 0.005 bits per byte (about 0.7%) on multilingual text and code at equal training tokens, at the cost of 13% lower training throughput; at equal training time the dense model remains ahead. A trained checkpoint decodes at about 445 tokens/s with a 10k-token context on a single H100 GPU and works with prefix caching (97.7% cache hit rate on agent traces, time to first token reduced from 133 to 68 ms for a 13.6k-token prompt).

---


### 211. [VINTAGE: Reinforcing Omni-Modal Captioning with Verifiable Fine-Grained Caption Reward and Advantage-Guided Attention Calibration](https://arxiv.org/abs/2612.20632)

**<font color=#1a73e8>作者：</font>** Yuk Kwan Chong, Weihao Gao, Qiao Jin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Real-world understanding, reasoning, and control require models to track fine-grained visual and auditory evidence as events unfold. Omni-modal video captioning provides a natural interface, translating audiovisual streams into detailed text for downstream understanding and control. Supervised fine-tuning instills detailed captioning patterns, but teacher-forced imitation introduces exposure bias, allowing errors to compound in long, dense captions. Reinforcement learning enables on-policy optimization beyond imitation learning, but prevalent LLM-as-a-judge rewards reduce open-ended caption quality to a holistic scalar score with limited transparency and verifiability. We propose Verifiable Caption Reward (VCR), which converts fine-grained audiovisual annotations into attribute-level multiple-choice questions (MCQs) spanning visual, auditory, temporal, and cross-modal evidence, and scores each caption by a frozen proxy LLM's answer accuracy. Yet this sequence-level scalar reward does not directly supervise attention allocation across audiovisual and textual tokens. We further propose Advantage-Guided Attention Calibration (AGC), which uses VCR-derived rollout advantages to calibrate attention patterns associated with audiovisual evidence preservation. Using VCR and AGC, we train VINTAGE, a 3B omni-modal captioner that outperforms 7B and 30B open-source baselines across fine-grained captioning, caption-based QA, and audio-only reasoning, achieves the best open-source UGC-VideoCap audio score, and surpasses Gemini-3.0-Pro on VDC accuracy (+4.7 points) and Video-SALMONN2 missing-information error (-1.21). Code will be released at this https URL.

---


### 212. [Birdseye: Full 3D Rally Reconstruction from Monocular Badminton Video](https://arxiv.org/abs/2612.20641)

**<font color=#1a73e8>作者：</font>** Ciro Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A single broadcast camera can leave the depth of players and the shuttle ambiguous. Birdseye reconstructs badminton rallies in court coordinates from 2D detections in one calibrated view. It estimates player joints, racket head positions, the shuttle trajectory, and hit events. An offline teacher fits geometric and motion constraints to four synchronized views, generating training targets for 1,308 rallies without manual 3D annotation. A 6.6M-parameter student learns from these targets and uses one view at inference.
On held-out CCTV matches, Birdseye achieves a point-to-ray error of 8.4\,cm across twelve body joints and 23.2\,cm for the shuttle in a second camera. The strongest corresponding baselines reach 16.1\,cm for players and 232\,cm for the shuttle. On DroneData, fine-tuning with 2D detections from two views on five separate matches reduces shuttle error from 90.9\,cm to 36.4\,cm. Birdseye features achieve 81.5\% stroke classification accuracy on BFMD, compared with 76.8\% for RGB video input under the same classifier. On 2,330 FBBench questions, zero-shot Gemini 3.8 Flash reaches 77.1\% accuracy with Birdseye coordinates supplied as text, compared with 68.7\% for video and 62.8\% for 2D detections.
Code is available at this https URL.

---


### 213. [TanPPO: 4-Bit Reinforcement Learning for Diffusion Models](https://arxiv.org/abs/2612.20643)

**<font color=#1a73e8>作者：</font>** Darius O. Simon, Yang Ouyang, Ethan Liang Rong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Four-bit inference makes diffusion models cheaper to run, yet ordinary policy optimization fails or stalls when rollout and training forwards both use four-bit weights and activations. Two mechanisms drive this failure: activation rounding turns small adapter updates into discontinuous prediction shifts, and the Gaussian policy concentrates gradient weight on late denoising steps where straight-through gradients agree least with higher precision. We introduce TanPPO, tangent policy optimization, which measures policy updates through a first-order score projection in continuous adapter space, regularizes adapter outputs in the same forward pass, and shifts schedule weight toward earlier denoising steps. On the 7B Qwen-Image-2.1-Turbo model running physical NVFP4 kernels with merged adapters, weighted FP4 PPO stalls on PickScore (+0.05), whereas TanPPO gains +0.64 under BF16 evaluation and +0.76 under native FP4 evaluation while accelerating rollouts by 2.55x, full training epochs by 1.88x, and inference by 2.05x over folded BF16; in matched SVDQuant evaluations on Qwen, TanPPO exceeds the BF16 reference (+0.74 vs. +0.63). Controlled experiments on SD3.5-Medium across PickScore, text recognition, and JPEG compressibility isolate the tangent estimator from schedule weighting and quantization format, recovering 96% of the BF16 PickScore gain where weighted FP4 PPO loses 2.26 points. Applied to Wan2.2-TI2V-5B video generation, native NVFP4 TanPPO improves aesthetic scores while accelerating rollouts by 1.48x and epochs by 1.32x where matched FP4 PPO degrades the model.

---


### 214. [LiteScenePhys: Fine-Grained Material Recognition from a Real Indoor Image with a Lightweight Vision-Language Model](https://arxiv.org/abs/2612.20656)

**<font color=#1a73e8>作者：</font>** Yuling Huang, Chen Yang, Tanglong Feng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Object material prediction is a key task in visual scene understanding and embodied intelligence, underpinning downstream applications such as robotic manipulation and physical interaction. However, real-world objects are typically composed of multi-material parts; existing single-view methods are not only confined to coarse-grained classification without fine-grained object-part hierarchical representations, but also rely on large-scale or proprietary models that hinder lightweight local deployment. To address these issues, we propose LiteScenePhys, a lightweight framework, and construct ScenePart-MP (Scene-level Part Material Properties Dataset), a 2D indoor dataset that maps visible object parts to fine-grained materials and traceable mechanical reference properties (density, Young's modulus, and Poisson's ratio). Specifically, by fine-tuning Qwen3-VL-2B for this task, our approach grounds visible parts into an explicit object-part hierarchy. Experiments demonstrate that this lightweight model surpasses mainstream proprietary large models in part-level fine-grained material recognition, providing an efficient, locally deployable, and general-purpose solution for visual physical property understanding.

---


### 215. [Uncovering Multilingual Forward-Pass Representation Dynamics across LLMs](https://arxiv.org/abs/2612.20658)

**<font color=#1a73e8>作者：</font>** Ayu Purwarianti, Antonio Natthan Krishna, Wilson Tansil 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Interpretability studies of multilingual large language models (LLMs) have suggested a recurring layer wise hierarchy in which language-dependent signals dominate the early and late layers, while intermediate layers tend to encode more language independent semantics. However, a systematic study that identifies where representations converge and diverge, particularly across diverse open-weight large language model families, remains limited. We analyze multilingual text representations from FLORES+ by extracting last token activations across layers and measuring cross-lingual representational geometry using silhouette scores, complemented by dendrograms. We study 79 languages spanning diverse linguistic properties and evaluate 6 LLMs varying in architecture and property. We find that Residual Post MLP representations yield clearer and more stable trajectories than other extraction points, making multilingual interpretability analysis more reliable. We also show that interactions among multilingual text representations depend on certain specific factors related to both the linguistic features of the inputs and the architectural design choices of the models. Our study establishes a foundation for large-scale model interpretability analysis and provides groundwork insights for the further development of large language models.

---


### 216. [SSGM: A Framework and Evaluation Protocol for Governed Memory in Agentic AI Systems](https://arxiv.org/abs/2612.20681)

**<font color=#1a73e8>作者：</font>** Chingkwun Lam, Jiaxin Li, KoPang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Persistent memory creates risks beyond retrieval error: agent systems must govern what they store, expose and repair. We present Stability and Safety Governed Memory (SSGM), a framework and evaluation protocol for gated writes, scoped reads, contradiction quarantine and ledger-grounded repair. The protocol evaluates structured governance, raw-to-record induction, provenance stress and benign long-memory utility separately. With trusted structured control fields, SSGM achieves 0% observed risky-write acceptance and leakage success across three stratified 500-scenario LME-Gov resamples, while preserving 99.63--100.00% benign-write acceptance. In the representative Qwen3.5-9B setting, a memory-utility proxy on LongMemEval decreases by 0.10 percentage points relative to write-through, while a separate LoCoMo QA evaluation yields near-baseline answer F1. Raw LME-Gov identifies errors in recovering keys and provenance as the main observed source of unsafe admission. These results support auditable governance of persistent memory under explicit trust assumptions.

---


### 217. [MSFC: Learning Utility-Aware Context Selection for Tool Calling in Large Language Models](https://arxiv.org/abs/2612.20687)

**<font color=#1a73e8>作者：</font>** Shiwei Chen, Qian Chen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Equipping large language models (LLMs) with reliable function-calling capabilities remains challenging due to the mismatch between semantic similarity and the actual utility of in-context demonstrations. In this work, we propose Memory-Selection-based Function Calling (MSFC), a parameter-efficient framework that improves tool invocation via utility-aware memory selection at inference time. MSFC first retrieves candidate demonstrations from a memory bank and then applies a learned reranker to estimate their structured-call utility, aligning memory selection with function-name correctness and argument grounding rather than surface-level similarity alone. The selected memory items are subsequently integrated into structured prompts to guide LLMs in producing accurate function names and arguments. To support rigorous evaluation, we construct a unified benchmark from ToolACE, Hammer, and xLAM, and use complementary metrics, Acc-L0 and Acc-L1, to capture exact-match correctness and fine-grained argument-level accuracy under heterogeneous function schemas. Across three Qwen3.5 model sizes, MSFC scores higher on both metrics than Zero-Memory, Static-Memory, Dense-Select, Sparse-Select (BM25), and the two cluster-based baselines. On Qwen3.5-9B, selecting four demonstrations yields higher scores than selecting one or eight from a pool of 32 candidates.

---


### 218. [A calibrated mirror contrast-to-noise ratio localizes intracranial hemorrhage on non-contrast CT without labels or fine-tuning](https://arxiv.org/abs/2612.20688)

**<font color=#1a73e8>作者：</font>** Seda Bayat Toksöz, Gültekin Işık  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Background. Lesion localization on non-contrast head CT (NCCT) requires models trained on pixel or box labels, and medical vision-language models place their boxes poorly. Purpose. To test whether the contralateral hemisphere and the size dependence of CT noise suffice to localize and detect intracranial hemorrhage without target-domain labels or fine-tuning. Methods. Mirror-CNR proposes candidate boxes from a mirror-difference map, segments each with a frozen MedSAM2 and keeps the candidate with the highest contrast-to-noise ratio (CNR), whose noise term is a noise-area law fitted once without labels; the Rose criterion (CNR >= 3 or 5) sets the detection threshold. The frozen, preregistered method was tested on the TEKNOFEST-2021 test set, the external PhysioNet CT-ICH set and two ischemia sets. Results. The noise exponents (-0.44, -0.52) were close to the -1/2 of uncorrelated noise. All six hemorrhage hypotheses held: Dice was 0.764 versus 0.440 for a fixed half-brain box on TEKNOFEST and 0.361 versus 0.156 on CT-ICH, slice AUROC was 0.936 versus 0.791 and 0.783 versus 0.479, and the label-free selection matched a label-tuned map. On CT-ICH, Dice was within 0.03-0.10 of published supervised in-domain networks, and at matched sensitivity it was 0.538 versus 0.412 for a box-trained detector with MedSAM. MedGemma 2's boxes reached Dice 0.356. In ischemia, gains required a lesion-mirror contrast of at least 7 HU. Conclusions. A noise-calibrated hemispheric test localizes intracranial hemorrhage on NCCT without target labels or fine-tuning and comes close to supervised in-domain models. Slice-level false positives and CT-invisible ischemia remain its limits.

---


### 219. [Token-Efficient Agent Skill Evolution via Adaptive Experience Selection and Empirical Convergence](https://arxiv.org/abs/2612.20695)

**<font color=#1a73e8>作者：</font>** Wenzhe Zhang, Jiaxin Qi, Jiaying Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Skill evolution effectively enhances foundation model agents by distilling execution feedback from target tasks into reusable operational rules. However, existing optimizers incur substantial token costs as they process training examples over multiple batches or epochs. We trace this overhead to sample redundancy from untargeted, repeated rollouts and process redundancy from continual revision and validation. To address these issues, we propose Skill Evolution with Selection and Empirical Convergence (Skill-SEC), a token-efficient closed-loop framework. Given a training set, Skill-SEC uses the current Skill and repair history to infer uncovered failure modes before execution and prioritize tasks that test them. It accepts edits when execution evidence supports their transferability and triggers termination once fresh-task outcomes under an unchanged Skill reach empirical stability, avoiding recurrent validation. Across four benchmarks and five foundation models, Skill-SEC achieves performance comparable to strong iterative optimizers, with median reductions in evolution token use of $35.7\times$ relative to SkillOpt and $20.7\times$ relative to SkillOpt-Lite.

---


### 220. [Treating Reasoning as a Cost in Open-World Agentic Planning](https://arxiv.org/abs/2612.20708)

**<font color=#1a73e8>作者：</font>** Ron Berger, Dan R. Suissa, Yoonwoo Kim 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLMs can flexibly control web and software agents, but invoking them at each decision incurs token, latency, and stochastic reasoning costs. We ask when LLM reasoning is useful in sequential decision-making and when its results should be retained to reduce future reasoning costs. We study structured open-world tasks in which a mostly correct symbolic model is available: a symbolic planner controls routine execution, while the LLM interprets deviations from the model's predictions. We compare selective online replanning, post-episode model revision, and their hybrid, as well as a statistical validation gate designed to reduce the risk that transient or non-stationary effects become persistent. Experiments across diverse domains show that online reasoning can improve the current episode when deviations reveal immediately useful alternatives, while post-episode closure can exploit recurring evidence of latent structure and amortize reasoning across repeated tasks. For known numeric quantities, statistical adaptation can often suffice without LLM reasoning. In several settings, selective reasoning and persistent model revision reduce LLM token expenditure by an order of magnitude or more while maintaining strong task performance. These results suggest that effective LLM-based agency requires not only strong reasoning, but also disciplined control over when reasoning is invoked and when its results are retained.

---


### 221. [P$^3$GPT: A Dynamic Penetration Path Planning Framework for Cybersecurity Assessment Driven by LLMs](https://arxiv.org/abs/2612.20711)

**<font color=#1a73e8>作者：</font>** Zhuocheng Yu, Jiawei Zhang, Weihong Han 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> With the growing scale and complexity of modern network systems, ensuring cybersecurity has become an increasingly formidable challenge. Penetration testing path planning is a core component of penetration testing, which is the most widely adopted approach for proactively identifying threats and assessing system security. However, traditional methods suffer from limited adaptability, poor interpretability, and weak generalization, restricting their practical applicability. We propose P$^3$GPT, which autonomously plans penetration testing paths by leveraging LLMs' reasoning and global perception capabilities. P$^3$GPT integrates a structured workflow, a tailored vulnerability exploitation agent, and a dynamic feedback mechanism to emulate human decision-making, and further performs cybersecurity assessment based on actual exploitation histories. Experiments across multiple real-world scenarios show that P$^3$GPT achieves assessment results close to those of human experts while requiring only 4.436% of the time and 0.283% of the monetary cost. Overall, P$^3$GPT provides an efficient, scalable, and practical solution for penetration testing path planning and security assessment in modern network systems.

---


### 222. [BiSeek: Repurposing Generative Video--Language Models for Fine-Grained Perception](https://arxiv.org/abs/2612.20721)

**<font color=#1a73e8>作者：</font>** Deshui Miao, Wenzhao Gao, Xingsen Huang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fine-grained video perception requires language understanding to be associated with specific times and regions. Generative video--language models provide semantic context through autoregressive response states, while their native video positions retain temporal and spatial indices. Under a video-first input order, however, causal attention prevents these visual positions from incorporating the subsequent instruction. We introduce BiSeek, which brings language conditioning into native video states through the joint design of bidirectional contextualization and structure-preserving readouts. The encoder allows video and query positions to integrate the complete input before prediction. The readouts use unit boundaries for temporal extent, time-addressed spatial patches for box geometry, and query--boundary conditions for mask-set prediction with independently encoded image features. All output times reuse one backbone encoding of the video--query pair, without an intermediate generated response. BiSeek achieves strong results on Charades-TimeLens and leads the listed comparisons on ReVOS and GroundMoRe.

---


### 223. [Domain-Specific Robustness Evaluation of Vision-Language Models](https://arxiv.org/abs/2612.20727)

**<font color=#1a73e8>作者：</font>** Mario Koddenbrock, Rudolf Hoffmann, David Brodmann 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Robustness evaluation of computer vision and vision-language models (VLMs) remains a critical challenge, particularly when models are deployed in domain-specific settings that differ significantly from their training distributions. While existing benchmarks target generic corruptions or adversarial attacks, they offer limited insight into how models perform under realistic visual conditions, such as lighting variability in handheld photography or anatomical variation in medical imaging. In this work, we introduce DeepBench, a framework for evaluating domain-specific robustness without requiring labeled data. Given a high-level description of the deployment environment, a large language model (LLM) selects a context-relevant corruption set that simulates expected visual variability. The framework supports both standard accuracy-based metrics and an unsupervised measure of prediction consistency, the label-flip probability (LFP), enabling robustness analysis even in data-scarce applications. We systematically benchmark five popular VLMs (CLIP, SigLIP, ALIGN, LLaVA, and Gemma 3) across six real-world domains. Our results show that robustness and performance vary significantly by use case: no single model dominates across all domains, and we report every comparison with bootstrap confidence intervals and per-domain significance tests. To check that the synthetic corruptions reflect real degradation, we further show that ranking models by their synthetic robustness agrees with ranking them by their accuracy drop under a genuine day-to-night distribution shift. Furthermore, we validate LFP as a practical proxy for accuracy under corruption: it separates robust from non-robust models across domains, although we identify and characterise a failure mode in which over-confident, poorly calibrated errors go undetected.

---


### 224. [Extracting Token-Level Rules from Frozen Transformers with BP-SOM](https://arxiv.org/abs/2612.20738)

**<font color=#1a73e8>作者：</font>** Antal van den Bosch  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We revisit BP-SOM, a learning algorithm from the 1990s that trains a hidden layer together with a self-organising map (SOM) of its activations, as a tool for reading a frozen Transformer. A small probe, shared by all layers, assigns every token an evidence vector; a sentence is classified by the sum of its tokens' evidence, so the probe learns from sentence labels which tokens matter. The SOM turns the probe's hidden layer into $20 \times 20$ discrete cells. Cells whose tokens come almost only from sentences of one class become class cells. On sentiment (SST-2), question classification (TREC) and subject-verb agreement in GPT-2, class cells are 90-98% precise, and removing their tokens from the input changes the decision two to five times as often as removing random tokens. In GPT-2, swapping the grammatical number of the tokens in class cells flips the model's own next-token choice in 96% of prompts, against 27% for random tokens. Two case studies show that the cell of a token is determined by its context in a way that can be tested by deletion: a quantity word after how moves it from a description cell to a numeric cell, and a negator before a polar word removes it from its polarity cell without moving it to the opposite one. We also report what does not work. Class cells select the same tokens as the probe's own strongest evidence, the BP-SOM training signal helps over a silent SOM on only part of the measures, and on natural language inference no class cell forms at all.

---


### 225. [Test-Time Training for Pretrained LLMs: An Empirical Study of Limited Fast-Weight Utilization](https://arxiv.org/abs/2612.20740)

**<font color=#1a73e8>作者：</font>** Jiyeon Kim, Shuaichen Chang, Dongkyu Lee 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Test-time training (TTT) enables a model to learn from its input context during inference by updating a subset of its parameters, effectively turning them into a form of dynamic memory. In-Place TTT extends this approach to pretrained LLMs by repurposing existing MLP parameters as fast weights through continued pretraining. Unlike dedicated memory trained from scratch, these parameters already encode useful computation, creating a tension between contextual adaptation and pretrained capabilities. We study this tension through a detailed analysis across multiple fast-weight learning rules, varying the update objective as well as write and forget gating mechanisms. Our central finding is that In-Place TTT can alter model performance without inducing a corresponding reliance on inference-time fast-weight updates. To understand how this behavior emerges, we examine training dynamics and find that In-Place TTT progressively limits how strongly fast-weight updates alter the model's computation, through mechanisms that depend on the learning rule. Amplifying updates at inference time can leave long-context retrieval intact while degrading pretrained capabilities, suggesting that capability preservation may partly explain this suppression. We further analyze how In-Place TTT shapes context utilization: the underlying model learns to attend more strongly to relevant evidence even without fast-weight updates, whereas the write gates governing those updates become more selective and focused on query-relevant tokens despite their limited direct contribution. Together, our results highlight the challenges of turning pretrained parameters into dynamic memory without disrupting the computation they already encode.

---


### 226. [Digit-Budget Quantization: Cheap Weights for Hardwired Language Models](https://arxiv.org/abs/2612.20748)

**<font color=#1a73e8>作者：</font>** Aditya Karan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Inference chips that build a network's weights directly into logic remove the memory wall, but they change what a weight costs: multiplying by a constant takes one adder per non-zero digit of its canonical signed-digit (CSD) form, so different values of the same bit-width have very different hardware costs. Post-training quantizers ignore this. We propose Digit-Budget Quantization (DBQ), which rounds each weight to minimize squared error plus $\lambda$ times its CSD digit count inside GPTQ's error-compensation loop, giving a single dial from accuracy to silicon cost. On four language models from 0.5B to 3B parameters, DBQ removes 26-27% of int8's digits at a WikiText-2 perplexity cost of 0.01-0.06 and 38-40% at 0.05-0.21. Synthesis of 72 circuits of real weights with logic optimization onto a 45 nm library confirms the cost model ($R^2 = 0.994$). At equal hardware cost, DBQ beats per-channel int4 in all 20 model, seed and corpus comparisons (2.6-6.1% lower perplexity). Against group-wise int4 it is level in a direct adder-tree design (-1.0% to +1.3%), and ahead by 2-5% in a design that shares multipliers between equal weights. The advantage persists under quantization-aware training.

---


### 227. [SSGraph: Learning Visually Grounded Scene Graphs for Surgical Understanding](https://arxiv.org/abs/2612.20754)

**<font color=#1a73e8>作者：</font>** Yiguo Fan, Chen Zhang, Tianqi Yang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Surgical scene understanding requires identifying interactions and spatial relations among instruments and anatomical structures. Scene graphs encode these relationships, but instrument-anatomy combinations alone do not determine current actions, making visual grounding essential for relation prediction. We introduce SSGraph, an instrument-centered scene graph representation that organizes localized entities around surgical instruments and explicitly encodes their action and spatial relations. Building on this representation, we develop SSGraph-R1, an 8B vision-language model for visually grounded surgical scene graph this http URL Stage I, Visually Grounded Supervised Fine-Tuning augments graph supervision with local feature recovery and an image-attention constraint to encourage relation predictions grounded in current visual evidence. Stage II, Graph-Centered Reinforcement Learning, uses GRPO with a graph-quality reward to address the mismatch between token-level supervision and graph-level evaluation, while a quality-gated visual-attention reward maintains visual guidance. We curate SSGraph-Scenes, a laparoscopic cholecystectomy image-graph dataset for graph generation, and introduce SSGraph-Bench, a multitask visual question-answering benchmark for downstream understanding. With generated graphs as context, our approach achieves 70.20% average accuracy across the seven task families in SSGraph-Bench, exceeding its backbone and GPT-6 Astra by 17.93 and 11.35 percentage points, respectively.

---


### 228. [Beyond Uniform Rewards: Shaping Margins at Decision Boundaries for Group Relative Policy Optimization](https://arxiv.org/abs/2612.20757)

**<font color=#1a73e8>作者：</font>** Wenhao Dong, Jiexiang Wang, Lirong Gao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement Learning with Verifiable Rewards (RLVR) has emerged as an effective paradigm for eliciting reasoning capabilities in large language models (LLMs), yet its application to classification tasks with limited label spaces remains challenging. Existing RLVR methods either rely on binary correctness rewards, which provide insufficient discrimination among trajectories, or leverage likelihood-based rewards that optimize absolute confidence while ignoring the competition among candidate labels. To address this issue, we propose MARPO, a Margin-Aware Relative Policy Optimization framework that aligns reward optimization with the inherent decision process of classification tasks by explicitly modeling the relative advantage between the gold label and its top incorrect label. Specifically, MARPO introduces a margin-aware reward based on length-normalized token-level likelihood differences and further employs a margin-aware curriculum learning strategy that dynamically prioritizes challenging samples near the decision boundary for optimization. Extensive experiments across diverse classification benchmarks demonstrate that MARPO consistently outperforms existing RLVR approaches, achieving substantial improvements over standard GRPO and strong baselines, and validating the effectiveness of decision-aligned reward design for improving LLM reasoning on classification tasks.

---


### 229. [Swiss-Bench PII (SBP-004): HelveticPII, a Multi-Layer Benchmark for Offline Multilingual Swiss Document Redaction Beyond Flat-Text NER](https://arxiv.org/abs/2612.20774)

**<font color=#1a73e8>作者：</font>** Fatih Uenal  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Flat-text PII benchmarks miss three failure classes in Swiss document redaction: checksum identifiers next to legal citations that must stay readable, non-text leaks (QR-bills, scans, embedded images), and spreadsheets. HelveticPII is a versioned benchmark that tests all three, with synthetic, external, and forensic suites and 318 human-verified real Swiss files. I compare six open-source detector configurations and nine local LLMs, including the Swiss Apertus models, with CH-RefStack, a closed-source reference pipeline. In a held-out evaluation, CH-RefStack was frozen and run once on new public documents in five languages, annotated by a frontier language model and verified by the author. On the 80 documents of the main analysis, it masks 99.1% of core PII characters (names, contacts, birth dates, case IDs) and misses 5 of 924 core entities entirely, against 65.1-85.6% and 175-411 for the open detectors; its all-PII F1 is 85.2% against 48.3-64.1%. On the three failure classes: it leaves 0 of 101 AHV numbers exposed in private files and keeps 86.1% of legal-citation characters readable; it passes 98 of 100 preregistered export tests, 68 of which fail without its QR and embedded-media guards; and local LLMs reading spreadsheets as flat text leak 56-88% of entities. On private prose, local LLMs of up to 169 GiB trail the 0.78 GiB pipeline by 14-56 points of recall. On 124 public documents, the two Apertus 8B models (community 8-bit conversions) leak 53.4% and 75.0% of entities against 18.3% for CH-RefStack; the newer one erases only 2.8% of legal citations. The cost is precision: mmBERT-base masks less non-PII text (0.8% vs. 2.6%). In a timed pilot with one reviewer on ten complete municipal documents, correcting the pipeline's marks took 61% less time than marking by hand. Code, scorers, and frozen results are released; version 1.0 is a first release that will grow.

---


### 230. [When More Control Can Lead to More Exposure: Replanning-Induced Security Regression in LLM Agents](https://arxiv.org/abs/2612.20784)

**<font color=#1a73e8>作者：</font>** Damin Kim, Dongho Kim, Moohong Min  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Strengthening runtime controls for LLM agents by removing feasible actions does not guarantee lower realized exposure. We distinguish policy monotonicity, which restricts the feasible action space, from realized-exposure monotonicity, which requires non-increasing trajectory exposure. We identify an exposure-ceiling condition excluding strict product-order escalation under coupled execution. In a controlled stress test with explicit replanning guidance, a mechanically verified nested effectful ladder yields strict exposure escalation in 40/75 paired Qwen3-8B executions (53.3%) at $C_2 \to C_3$, compared with 6/150 (4.0%) same-$C_2$ cross-repetition comparisons, a difference of 0.493 (95% CI [0.307, 0.680]). Under neutral feedback, the same transition yields only 1/75 (1.3%) strict escalations in a dedicated ablation, demonstrating possibility rather than deployment prevalence. In AgentDojo, under neutral denial feedback, Llama-3.1-8B-Instruct and GPT-5 reroute to broader-audience actions in 23% and 18% of eligible blocked episodes. Configuration-level differences remain inseparable from stochastic variation, supporting cue-free post-denial rerouting rather than independently replicating configuration-level non-monotonicity. We also observe goal-preserving reroutes beyond the user-authorized audience. An Exposure Ratchet enforces a post-denial scalar exposure ceiling while preserving non-escalating completion in 14.7% of affected episodes. Post-ratchet strict escalation is zero for six of seven backbones under our non-egress convention, with DeepSeek residual cases occurring only without denial. Overall, policy monotonicity alone does not guarantee realized-exposure monotonicity when higher-exposure substitutes remain reachable and the agent replans.

---


### 231. [CrossExam: A Checklist-Based Benchmark for Diagnosing Perceptual Hallucinations in Multimodal LLMs](https://arxiv.org/abs/2612.20789)

**<font color=#1a73e8>作者：</font>** Yihui Zhang, Xiang Feng, Chi Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) are commonly evaluated on visual reasoning problems by the accuracy of their final answers. However, a model can reach the correct answer after misreading a visual fact the problem depends on, leaving the error undetected. We introduce CrossExam, a benchmark that evaluates visual understanding at the level of the atomic visual premise, a single fact that must be read from the image to solve a problem. CrossExam contains 2,709 human-verified problems spanning OCR, mathematics, and science, with 13,979 premises annotated with a standalone question, a reference answer, a hallucination type, and a set of supporting evidence regions. A model may perceive a premise without stating it in its solution or answer a standalone question correctly by guessing. We therefore examine each premise in three ways. We audit what the model states about it in the full solution, ask the corresponding question in isolation, and test whether the model can select the evidence region from a set of candidates. Across 14 MLLMs, the best model's accuracy drops from 88.1% to 49.8% when credit additionally requires at least one detected visual premise, with all detected premises correctly stated and exactly grounded in independent probing. For 12 of the 14 models, 30.5-38.1% of all problems receive a correct answer despite at least one misread or mislocalized premise. Across models, 12.1-33.9% of premises go unstated in perception traces, and accuracy on standalone questions exceeds evidence localization accuracy by 21.9-47.6 percentage points. The benchmark and code will be publicly released at this https URL.

---


### 232. [Seeing Is Not Repairing: Benchmarking Feedback for 3D Programs](https://arxiv.org/abs/2612.20801)

**<font color=#1a73e8>作者：</font>** Wenjia Jiang, Anqi Li, Xin Zhao 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Coding agents increasingly write programs that build 3D objects and refine them with feedback from a verifier that checks whether the rendered objects look as intended. For these objects, many defects stay invisible at rest, and existing evaluations rarely separate what an agent sees from what the verifier tells it. To measure which feedback helps a coding agent repair 3D programs, we build SeeFixBench, a benchmark of 900 pairs of reference and candidate programs, half with injected structural or kinematic defects. The agent receives the same initial renderings and scan protocol under every feedback condition, so the conditions differ only in the feedback text. Joint motion from a single viewpoint exposes 43 of 44 human-confirmed defective cases, most of which stay hidden in a front view at rest. With identical initial renderings, the agent repairs 37.1% of attempts without feedback, 47.7% with pixel differences, and 85.6% with an upper-bound verdict, whereas zero-shot vision-language verifiers lower success to 24.2%. Fine-tuning on SeeFixBench raises the defect F1 of these verifiers from 0 to between 15 and 30 on validation and leads to more successful repairs than zero-shot fixed-scan verification. When supervised only on defects annotated as exposed, the verifiers name the correct defect and cite only revealing renderings in 25 to 31% of their validation findings. Our results show that seeing a defect does not tell an agent how to repair it.

---


### 233. [One Model, Two Failure Modes: Near-Orthogonal Hallucination Directions in Large Vision-Language Models](https://arxiv.org/abs/2612.20803)

**<font color=#1a73e8>作者：</font>** Ming Feng, guanghui Pan, Liao Wenjie 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large vision-language models (LVLMs) hallucinate objects in two regimes: open generation (free-form captioning) and factual probes (binary existence judgment). Mitigations validated in one regime routinely fail to transfer to the other; the reason is unknown. Here we give a geometric answer. Across three architectures, the hallucination subspace of open generation and the evidence subspace of factual probes sit at mean principal angles of 79 to 86.5 degrees at every probed layer, within a few degrees of a random baseline yet far above within-task split-half angles. The separation is causal: factual directions leave open-generation CHAIRs essentially unchanged while the aligned direction reaches 12.5% from 22.5%, and the open-generation direction changes at most one of 9,000 POPE decisions. As a corollary, ORBIT combines task-aligned soft-gated steering (ORBIT-SG) with conservative claim verification (ORBIT-CV), training-free on one frozen model. On LLaVA-1.5 it reduces CHAIRs from 59.6% to 11.8% under the 512-token protocol, an 80% relative reduction with captions longer than base. Evaluation paradigm, more than model family or method design, is the first-order variable in object-hallucination mitigation.

---


### 234. [Learning Where to Learn: Scenario Evolution for Multi-Agent Pathfinding](https://arxiv.org/abs/2612.20811)

**<font color=#1a73e8>作者：</font>** Artem Pshenitsyn, Anton Andreychuk, Konstantin Yakovlev 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-Agent Pathfinding (MAPF) is a fundamental coordination problem in which multiple agents must navigate to individual goals without collisions. Learning-based solvers shift much of the computation from online planning to offline training by learning decentralized policies from expert trajectories, and large-scale imitation learning has produced increasingly capable MAPF models. However, predefined scenario families can leave some coordination problems underrepresented in the training data. When those problems arise on unfamiliar maps, the learned policy may struggle to guide all agents to their goals. To expose agents to a wider range of coordination problems during training, we introduce Evo-MAPF, an LLM-guided evolutionary framework that synthesizes executable code for procedural MAPF scenario generators. The performance gap between the policy and the expert guides fine-tuning allocation, and validation sum-of-costs reduction scores adapted generators and governs policy updates. We fine-tune a state-of-the-art learnable MAPF policy on expert demonstrations from the evolved generators while keeping its architecture fixed. The fine-tuned policy matches or exceeds the original policy's success rate in every held-out test setting, with gains of up to 59.4 percentage points. On solved scenarios, it also reduces relative sum of costs by up to 52%

---


### 235. [Evaluation Framework of Mathematical Reasoning in Vision and Language Models](https://arxiv.org/abs/2612.20818)

**<font color=#1a73e8>作者：</font>** Kajal Negi  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Mathematical reasoning has multiple dimensions that cover the spectrum of the subject itself, including canonically arriving at the correct final answer. This work advocates for a multi-task evaluation framework that assesses mathematical reasoning beyond answer accuracy. A system that truly understands mathematics should respond consistently to equivalent formulations of the same problem, reliably verify proposed solutions, and recognize when a problem has no solution or multiple solutions. Accordingly, a multi-faceted evaluation framework comprising four complementary tasks is proposed: (i) Answer Accuracy, the standard protocol; (ii) Identical-Question consistency, measuring whether a model returns the same answer for mathematically identical questions; (iii) Answer Verification, assessing a model's ability to judge the correctness of a given question - answer pair; and (iv) Non-unique solution detection, testing whether a model can identify problems that have no solution or infinitely many solutions. The evaluation covers models from four model families (LLaVA-OneVision, InternLM-XComposer, Qwen, and VL-Rethinker) across five datasets. To support this evaluation, PARALLELMATH, a geometry dataset consisting of 782 samples involving polygons and parallel lines, and NoUni, a 600-sample dataset of problems with no unique solution, is introduced. The results show that 70B vision-language models outperform 7B models across three datasets, while qwen2.5-vl-7B performs best on PARALLELMATH. These findings highlight the need for broader, multi-dimensional assessment of mathematical reasoning in (M)LLMs for greater reliability and usability.

---


### 236. [Can Token Backbones Read Fixed Affective Features?](https://arxiv.org/abs/2612.20841)

**<font color=#1a73e8>作者：</font>** Yidan Huang, Fei Wang, Yuwen Bu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Many affective-computing benchmarks provide fixed text, acoustic, and visual feature vectors produced upstream, then compare downstream readers of those released coordinates. This changes the question in experiments with large multimodal models (LMMs): without the native perception stack, is a pretrained token backbone doing multimodal understanding, or is it reading a non-native dense evidence code? We formulate this regime as an external dense evidence interface problem and use coordinate-native feature-space readers to mark supervised reading without token translation. On IEMOCAP and CMU-MOSEI, we use direct feature-to-token projection as a baseline and test how performance varies with token-statistic compatibility, evidence-slot bandwidth, missing-evidence semantics, reader routing, and dataset evidence structure. We instantiate this view with TEAL (Tokenized Evidence Alignment), a family of typed evidence-token interfaces with native-statistic calibration, learned missing tokens, slot expansion, semantic heads, and optional low-rank adaptation (LoRA) of the reader. Boundary controls show that no-backbone and random-init readers can match or exceed pretrained-frozen readers, so pretraining alone is not a stable source of performance in this short fixed-feature protocol. IEMOCAP shows an interface-sensitive gap reduction: widened evidence slots and reader adaptation reduce the token-translation gap. CMU-MOSEI gives the boundary case: gains are weaker and less monotonic, consistent with released features that are more text concentrated. These results position fixed-feature affective recognition as a diagnostic testbed for reading non-native dense evidence with token backbones.

---


### 237. [Delta-Softmax Attention: Unbounded Recall with Key-Selective Erasure and Constant-Memory Scaling](https://arxiv.org/abs/2612.20844)

**<font color=#1a73e8>作者：</font>** Ping Guo, Tiantian Zhang, Rui Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Long-context reasoning must keep persistent facts accessible while discarding overwritten states and closed drafts. Yet append-only attention grows memory linearly, fixed-size recurrences hit a strict rank ceiling, and decaying attention variants weaken persistent facts. We present \textbf{Delta-Softmax Attention}, equipping full attention with key-selective erasure via a thresholded cosine kernel. Its interference-free erasure capacity scales exponentially with dimension while co-aged persistent facts have zero decay. Page-aligned kernels and Survival-Time RoPE convert soft decay during parallel training into physical page removal at inference, unlocking $0.0\text{ B/tok}$ $3{:}1$ hybrids and doubling the asymptotic log-slope of test-time compute scaling. Delta-Softmax solves $8\times$ super-rank overwriting and removes outdated pages at zero perplexity gap in native pretraining. For frozen models, Zero-LoRA self-distillation and Reinforcement Learning for Selective Erasure (RLSE) adapt Qwen3.5-9B with $0.38\%$ added parameters, outperforming full memory on LongBench v2 ($54.87\%$ vs.\ $53.28\%$ in $2048\text{ MB}$) and compressing $262\text{K}$-token state by $12.0\times$ to $689\text{ MB}$ at $0.0\text{ B/tok}$.

---


### 238. [LLM Agents for Clinical Communication Training: Voice-Based Patient Simulation and OSCE-Style Assessment](https://arxiv.org/abs/2612.20856)

**<font color=#1a73e8>作者：</font>** Jiawei Xu, Xu Yang, Chiawei Lu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Difficult clinical conversations require clinicians to attend to patients' emotions, personal circumstances, and concerns while explaining medical information. Clinical communication training has traditionally used human standardized patients to rehearse these encounters. Advances in generative artificial intelligence now enable natural-sounding, real-time voice interaction, creating opportunities for more accessible patient simulation. In this work, we develop a platform for clinical communication training with three large language model (LLM)-based agent roles: a configurable patient simulation agent for voice encounters, an Objective Structured Clinical Examination (OSCE) assessment agent, and a feedback coaching agent. Each patient simulation agent's prompt defines the patient's background, knowledge boundaries, disclosure rules, and emotional responses while preserving the patient role. We illustrate the platform through a course in patient-centered goals-of-care communication. The trainee reviews a patient scenario and explains difficult news, such as computed tomography results showing cancer progression, to the simulated patient in a voice encounter. The OSCE assessment agent scores the full transcript against an expert-designed OSCE-style rubric. A separate feedback coaching agent uses the transcript, rubric, and scorecard to identify strengths, opportunities for improvement, and suggested next steps. A pilot evaluated six scripted voice encounters across two simulated patients and three intended communication levels. Expert review found generally high patient fidelity while identifying disclosure and emotional-response issues, and automated OSCE scores followed the intended ordering within both cases. These preliminary findings support further evaluation of scoring accuracy and the educational value of feedback.

---


### 239. [CogSpace: Unleashing Spatial Intelligence in MLLMs via Decoupled Cognitive Agent](https://arxiv.org/abs/2612.20859)

**<font color=#1a73e8>作者：</font>** Haolin Yu, Yingming Li  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Building upon Multimodal Large Language Models (MLLMs), visual agents have attracted much attention in the 3D spatial intelligence research community. However, existing works typically expose low-level computer vision APIs and complex geometric calculations directly to MLLMs, resulting in severe coupling among perception, reasoning, and computation, and thus limiting generalization performance. To address this challenge, we propose an agent framework CogSpace that adopts a deep decoupling scheme and fundamentally aligns with processes of human spatial cognition. In particular, we first introduce Spatial Mirror, an external, interactively constructed metric-level 3D representation module that explicitly simulates human mental modeling to provide a globally consistent physical foundation. Furthermore, we design a suite of spatial cognitive primitives that abstract away low-level geometric operations and form the required spatial abilities for subsequent reasoning. This empowers the agent to formulate logical planning as programmatic pseudocode in a manner more closely aligned with human cognitive logic, while deterministic computation is delegated to an execution engine. Experiments across seven benchmarks demonstrate that CogSpace, equipped with a novel motion-aware spatially uniform keyframe sampling strategy for optimal multi-view observation, achieves SOTA or highly competitive results, with gains on several evaluated spatial reasoning tasks.

---


### 240. [DIGE: Granularity-Decoupled On-Policy Distillation for Reasoning Tasks](https://arxiv.org/abs/2612.20878)

**<font color=#1a73e8>作者：</font>** Rongchuan Mu, Zexin Wang, Qianyu Wang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> On-policy distillation (OPD) mitigates exposure bias by training on student-generated rollouts while providing dense token-level teacher supervision. However, because the teacher signal is conditioned on student prefixes, it remains local and provides limited guidance on how intermediate decisions affect the final answer. Existing privileged OPD methods introduce additional information during training but typically conflate heterogeneous signals and optimize them at the same granularity. We propose DIGE, a granularity-decoupled on-policy post-training framework for reasoning tasks, consisting of two stages. In Stage I, DIGE uses the ground-truth answer as privileged information and decomposes the privileged distillation signal into an imitation signal and an information signal. The former captures the distributional discrepancy between the student and teacher, whereas the latter measures how each token changes the teacher's belief in the ground-truth answer. DIGE optimizes the imitation signal at the token level and the information signal at the reasoning-step level. It further uses discounted future-information returns to assign credit from later reasoning steps to earlier ones. Stage II removes the teacher and continues self-improvement through reinforcement learning with verifiable rewards (RLVR). Across nine benchmarks, DIGE achieves the highest average performance among all evaluated post-training baselines for both model sizes, improving the initial 4B and 8B models by 24.33 and 21.77 percentage points, respectively. The resulting non-thinking models attain comparable performance to their thinking-mode counterparts.

---


### 241. [SORCERER: A Systematic Methodology For Deriving Contextual Legal Requirements](https://arxiv.org/abs/2612.20907)

**<font color=#1a73e8>作者：</font>** Sophia Jit, Nima Eshraghi, Wenxuan Liu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As AI agents increasingly support users in everyday tasks with legal implications, such as tax filing and estate planning, there is a growing need to capture legal requirements that apply to users' specific circumstances. Existing work on legal requirements engineering has focused primarily on statutory law, such as the GDPR. Case law remains comparatively underexplored, in part because judicial decisions are difficult to operationalize as requirements. Yet case law is where general legal principles are applied to specific factual contexts, and it can therefore inform which requirements apply to a particular user and situation. To address this gap, we propose SORCERER, a systematic methodology for deriving contextual legal requirements from case law in common-law jurisdictions. SORCERER combines precedent-aware case selection, expert annotation grounded in case-briefing practice, and LLM-assisted extraction of legal issues, rules, and the material facts to which courts applied them. It produces expert-validated reference data and a larger, automatically extracted knowledge base. We instantiated SORCERER for Ontario estate-planning case law. In this instantiation, expert validation of extractions from 22 decisions yielded ground truth of 295 rules and 452 facts, and the refined extraction process built a knowledge base from 220 decisions. Used as the knowledge layer of a retrieval-augmented legal assistant, the extracted requirements led an LLM-as-a-judge to prefer the assistant's answers for legal accuracy over those of the same model without retrieval in 73.5% and 91.1% of decisive comparisons for questions about indexed decisions, and in 68.2% and 70.5% for questions about held-out decisions (Gemma 4 E4B and Claude Sonnet 4.6, respectively).

---


### 242. [InVEST: Steering from Internal Visual Evidence to Mitigate Hallucinations in Large Vision-Language Models](https://arxiv.org/abs/2612.20913)

**<font color=#1a73e8>作者：</font>** Zhenyu Ding, Tengyue Xiao, Fengyuan Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual hallucination remains a major reliability challenge for large vision-language models (LVLMs). Existing mitigation methods either incur repeated multimodal computations or rely on external control signals outside the input sample. We instead investigate whether hallucination can be mitigated using visual evidence already present in the model's internal trajectory. Our analysis reveals two complementary patterns: LM-head semantics identify query-conditioned visual coordinates more reliably than raw attention, while correct predictions exhibit stronger evidence-support recovery across decoder depth than hallucinatory ones. Building on these insights, we propose \textbf{InVEST}, a training-free framework that steers LVLM generation using internal visual evidence from the current image--instruction pair. InVEST grounds query-relevant semantics in current visual states and constructs a sample-specific evidence subspace. During generation, it monitors prompt-calibrated evidence support and intervenes only when the support deficit worsens. Each update remains within the evidence span and admits a unique closed-form minimum-norm solution under the KKT conditions, enabling selective steering without iterative optimization or additional multimodal forward passes. Extensive experiments on hallucination and general multimodal benchmarks demonstrate that InVEST consistently improves visual faithfulness while preserving broad multimodal capabilities across diverse LVLMs. In particular, InVEST improves MME by $23.90$ points on LLaVA-1.5-7B. Experimental code and data are available at this https URL

---


### 243. [The Evolution of Multisource Remote Sensing Change Analysis: From Change Detection to Change Understanding](https://arxiv.org/abs/2612.20919)

**<font color=#1a73e8>作者：</font>** Yongjie Zheng, Hao Liu, Sicong Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Monitoring the Earth's surface increasingly relies on multisource remote sensing, because no single sensor provides both all-weather coverage and sufficiently detailed measurements. However, multisource observations are not directly comparable: differences in sensing mechanism, spatial resolution, registration accuracy, and acquisition time produce false changes that obscure real ones. Many applications also require information beyond binary change maps, including the type of change, its temporal evolution, and a description in natural language. Change analysis is therefore moving from change detection (CD) toward change understanding (CU), which extends change localization to semantic, temporal, and language-driven interpretation. This survey groups existing work into four task families, namely binary, multiclass, time-series, and language-driven change analysis, and reviews representative public benchmarks for each family. Methods are reviewed according to four research questions: how to represent change, how to align and integrate multisource and multitemporal data, how to decompose a change task into related sub-tasks, and how to learn from limited labels. We further review how visual foundation models, vision-language models, and multimodal large language models are adapted to change localization, open-vocabulary recognition and description, and instruction-driven interpretation. Finally, we compare evaluation measures and reference data across tasks and discuss open challenges.

---


### 244. [CliGen: Layer-Contrastive Intervention for Grammar-Constrained Generation of Large Language Models](https://arxiv.org/abs/2612.20920)

**<font color=#1a73e8>作者：</font>** Wenjie Yang, Shaobin Shi, Zhifeng Hao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Grammar-constrained decoding is widely used to generate structured outputs that must satisfy explicit formal constraints. However, grammatical validity alone does not resolve semantic competition among multiple legal structural branches. Standard grammar-constrained decoders primarily enforce validity by eliminating invalid tokens, but do not revise the model's preferences among the remaining legal alternatives. Consequently, a model may select a task-inconsistent yet grammatically legal branch, producing an output that satisfies the grammar but fails the task. To address this limitation, we propose \emph{\textbf{CliGen}}, short for \emph{\textbf{Layer-Contrastive Intervention for Grammar-Constrained Generation}}, a training-free decoding method for improving branch selection in grammar-constrained generation. CliGen aggregates layer-wise legal-token predictions into a grammar-induced action space, dynamically selects the intermediate layer that maximally disagrees with the final-layer action distribution, and selectively reweights legal actions when this disagreement exceeds a threshold. The adjusted action distribution is then projected back to the legal-token space through a minimum-KL projection that preserves within-action token proportions. CliGen requires no parameter updates, additional Transformer forward passes, backtracking, or regeneration. Experiments on Text-to-SQL, privacy-preserving generation, and natural language-to-visualization across seven models from three model families show that CliGen improves task-specific performance with low inference overhead. On Text-to-SQL, compared with validator-guided backtracking, CliGen improves execution accuracy by up to 33.7 percentage points while reducing inference latency by up to 71.9\%.

---


### 245. [Predicting and Detecting RLVR Reward Hacking from the Verifier-Truth Gap](https://arxiv.org/abs/2612.20932)

**<font color=#1a73e8>作者：</font>** Jiahao Cui, Wei Wang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with verifiable rewards (RLVR) improves reasoning models by optimizing an automatic verifier, but the policy may learn wrong answers the verifier accepts while the reward keeps rising. While existing approaches primarily focus on verifier type or policy drift, how to know when to trust the reward without labeling every answer remains an important challenge. Our analysis reveals that hacking is decided not by the verifier alone but by how often it accepts a wrong answer relative to how often the policy solves the problem. Based on this finding, we propose a static screen that compares the two rates before training, and the accept-weighted error (AWE), which monitors training with a probe trained once on sparse labels. Experiments demonstrate that the same code unit tests resist hacking on problems the policy can solve and are hacked on the rest, as the screen largely predicts for held-out policies. AWE detects hacking where the policy-side detectors we test stay weak, late, or non-discriminative, and can fire before hacking reaches its midpoint on LLM judges.

---


### 246. [TravelPlanner: Intelligent Multimodal Route Optimization and LLM-Driven Personalized Itinerary Generation](https://arxiv.org/abs/2612.20941)

**<font color=#1a73e8>作者：</font>** Sundaram, Sambhav Mishra, Aggimalla Abhishek 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Travel planning requires coordinating multiple heterogeneous services, often leading to fragmented user experiences. We present TravelPlanner, a cloud-based full-stack system that integrates large language models (LLMs) with real-time data services to generate personalized, end-to-end travel itineraries. The system combines (i) Gemini-based itinerary generation, (ii) a schedule-aware multimodal route optimization module using A* search, and (iii) cloud-native data services for scalable personalization via user historical data. Unlike traditional recommenders, TravelPlanner produces coherent day-by-day plans directly from natural language inputs while respecting constraints such as budget, duration, and transport availability. The comparative route analysis demonstrates fastest, cheapest, and balanced routes with respect to travel time and overall cost.

---


### 247. [Keep Feeding: Accelerating AI Agents via Rolling-Horizon Action Speculation](https://arxiv.org/abs/2612.20946)

**<font color=#1a73e8>作者：</font>** Ziyu Cheng, Chang Han, Mingyan Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM)-based agents typically solve tasks through sequential decision processes, repeatedly observing context and reasoning about the next action. Speculative planning (SP) accelerates this process by drafting and executing multiple actions in parallel, but the SP and dynamic SP baselines remain round-based, starting the next iteration only after the current action batch has been verified. Although dynamic-horizon SP methods trade off short-horizon action starvation against long-horizon mismatch-induced waste, they still decide how many actions to draft per round rather than when to generate new candidates, leaving cross-round parallelism underexploited. In this paper, we introduce RH-Spec, a Rolling-Horizon action Speculation scheduler that replaces isolated speculation rounds with a temporal rolling window and spatial branch-list rescue to enhance draft-verify overlap. The rolling window lets a faster draft model advance through consecutive candidates while adapting the window size based on recent verifier feedback. Moreover, to enable quick recovery after draft-verify mismatches, RH-Spec prepares multiple alternative speculative branches at each lookahead position in the rolling window, with the branch budget controlled by a cost-aware multi-armed bandit. Our empirical evaluations demonstrate that RH-Spec achieves the lowest average normalized latency across four agent setting-model combinations, reducing latency over SP (k = 2) by 32.5%, 16.5%, 34.0%, and 19.5%, respectively. Ablations show that rolling refill reduces latency by 1.2%-7.5% for fixed-horizon SP and by 8.3%-25.4% for RH-Spec with branch-list rescue, relative to their respective round-based variants.

---


### 248. [QVăn-30B: A Unified Bidirectional Vietnamese Speech, Historical Woodblock Vision, and Chu Nôm Cultural Heritage Model](https://arxiv.org/abs/2612.20962)

**<font color=#1a73e8>作者：</font>** Van Le  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Preserving Vietnam's millennium-old Chu Nom (Han-Nom) documentary heritage requires simultaneous mastery of rare CJK Extension A-F ideographs, degraded vertical woodblock scans, bidirectional Chu Nom <-> Quoc ngu philology, and tonal Vietnamese speech. We introduce QVan-30B (vantbhp/QVan-30B, ~29B parameters), a single-repository multimodal open-weight model uniting a Stage-1 LoRA-merged PhoWhisper-large speech encoder, a SwiGLUAudioProjector (1280->5120), an expanded 260,096-token Qwen3.8-27B backbone (+6,144 Chu Nom ideographs; 48 Linear Gated-DeltaNet + 16 Full-Attention layers), and a 6-tone F0-aligned ProsodyHiddenProjector paired with 48 kHz VieNeu-TTS-v3-Turbo. We further contribute a 2D Kronecker Fused Triton TurboQuant kernel (FWHT + Lloyd-Max + 1-bit QJL) compressing only attention KV tensors while preserving linear/SSM states intact, alongside a controlled A/B cross-domain multi-agent evaluation pairing QVan-30B with VME-LTF-Large-1.1 across 24 held-out tasks. On held-out NVIDIA H100 NVL benchmarks, QVan-30B reduces Chu Nom token fertility by 1.177x (1.118->0.950 tok/char), achieves 88.32% character accuracy (16.83% CER) on NomNaOCR historical woodblocks, 16.56% CER on Nom -> Quoc ngu (31.0% exact line match on Quoc ngu -> Nom), 95.56% empty-system-prompt guardrail pass rate (100% sovereignty, 100% identity), 37.64 dB mean SNR with 3.49% PhoWhisper round-trip CER across 12 generated 48 kHz dialogue WAVs, and 16.31 tok/s E2E throughput (5.172x KV compression) via Fused Triton TurboQuant. We transparently document v1.0 limitations--specifically 30s Whisper padding hallucination in zero-shot Audio-In ASR and single-character over-decomposition on Vietnamese reduplicatives during <think> traces--to guide reproducible v1.1 improvements.

---


### 249. [Dust: Small Open Models That Write 3D Assets as Code](https://arxiv.org/abs/2612.20963)

**<font color=#1a73e8>作者：</font>** Thibault Neveu, Andrea Loy, Lucy Paureau 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Frontier language models write programs that build 3D assets. Small open models rarely do, and we argue that what they lack is structured training data. We propose a three-part recipe, starting with Sand3D: a compact Python language for 3D modeling, in which we write, with one structure, a corpus of more than 110,000 industrial, hard-surface and organic assets that we release. A model is fine-tuned on this corpus, then trained by reinforcement learning with a reward that checks validity, connectivity and absolute scale on top of appearance and geometry. The resulting models, Dust, have 2B to 9B parameters and write each program in a single attempt. On three 3D generation benchmarks, the 9B model is ahead of every open model we evaluate in rigid F1, up to a mixture of experts of 2.8T parameters, and on 3DCodeBench our models are statistically indistinguishable in shape from two of the frontier models we evaluate. On 3DCodeBench, fine-tuning takes the base models from almost no valid program to valid programs on two thirds of the tasks, and reinforcement learning then makes nearly all programs build and improves their shapes. Controlled studies at equal assets show that the language matters: Blender Python programs are a median 2.8 times as long as their Sand3D programs, and on articulated assets, training in Sand3D nearly doubles the build rate of the SDK they were written in.

---


### 250. [Curriculum-Aligned Formal Program Specification Using a Locally Fine-Tuned Small Language Model: Benchmark Evaluation and Student Perceptions](https://arxiv.org/abs/2612.20965)

**<font color=#1a73e8>作者：</font>** Kovan Mzwri, Márta Turcsányi-Szabo, Zsuzsa Pluhár  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> As generative AI increasingly supports code generation, problem formulation and formal specification remain essential skills in programming education, yet general-purpose model responses may bypass these foundational stages of problem solving. This study evaluated whether local, parameter-efficient fine-tuning improves alignment with course-defined Input, Output, Preconditions, and Postconditions and examined student perceptions of the resulting learning support. An instruction-tuned Gemma 2 2B model was adapted using Low-Rank Adaptation (LoRA) and a dataset of 3,000 instruction-response instances covering summation and counting patterns (2,700 training; 300 validation). Fine-tuning was conducted on an Apple M1 Pro computer with 16 GB of unified memory, and the adapted model was deployed as a Program Specification Knowledge Base within the Canvas-integrated Ask ME assistant. For technical evaluation, the base and fine-tuned models each generated responses to the same 200 held-out tasks; expert rubric scoring distinguished semantic correctness from formal representation. Student perceptions were examined through specification-specific items selected from the original post-course survey (101 respondents), supplemented by optional satisfaction ratings for in-scope interactions. The fine-tuned model achieved 83.4% of the maximum rubric score, compared with 43.8% for the base model; formal-representation scores were 84.9% and 17.3%, respectively. Agreement across the four survey dimensions ranged from 81.2% to 92.1%, and 93.4% of submitted ratings for in-scope interactions were four or five stars. The findings indicate that a locally adapted small language model can generate more course-aligned formal specifications within a bounded task domain, alongside positive student perceptions. Whether this support improves independent learning outcomes or generalizes beyond summation and counting re..

---


> [!TIP]
> 当前位于：**201-250**（第 5/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-486](./part-10.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
