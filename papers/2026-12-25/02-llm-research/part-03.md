# 🧠 大模型相关研究 | 2026年12月25日

> 本类共 **221** 篇论文：已确认 **208** 篇，待复核 **13** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**101-150**（第 3/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-221](./part-05.md)

---

### 101. [Agentic Interdependency Discovery with Bayesian Feedback for Railway Drainage Management](https://arxiv.org/abs/2612.38594)

**<font color=#1a73e8>作者：</font>** Sho Okazaki, Manu Sasidharan, Matthew Hamer 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Infrastructure assets are often managed separately despite their interdependencies. Knowledge of how they interact is scattered across engineering manuals and inspection records. We combine a large language model with hierarchical Bayesian inference to identify and test relationships between railway drainage assets. Using one manual, the model proposed five hypotheses in advance or sequentially with Bayesian feedback. Across 26,143 assets in Great Britain, the agentic approach improved the log score for masked grades by 15.40 nats per 1,000 assets over batch selection. A conversational agent lets engineers ask why a relationship was selected and examine the supporting evidence.

---


### 102. [KVQSA: Lightweight Query-Selective Attention Heads for Zero-Backbone-Training Local Long-Context LLM Acceleration](https://arxiv.org/abs/2612.38596)

**<font color=#1a73e8>作者：</font>** Zixing Wang, Zhuo Chen, Di Chai 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Long-context inference on consumer and workstation GPUs is bottlenecked by KV-cache bandwidth during decoding. Natively trained sparse attention (NSA, MoBA) requires costly pretraining or fine-tuning, while datacenter distillation (D-LSA) targets multi-GPU BF16 serving at 1M-10M scale using hundreds of millions of tokens, leaving single-GPU quantized KV-cache deployment underexplored. We present KVQSA, a zero-backbone-training framework for retrofitting lightweight Query-Selective Attention (QSA) block-routing heads onto frozen dense and hybrid LLMs. KVQSA freezes 100% of base weights, adds compact routing projections (<0.2% params; +106 MiB FP16 for 30B), and distills them layer-wise via KL divergence in 20.2s on 8xA100 GPUs from 6 unlabeled 8K documents using LeakyReLU-to-ReLU annealing to prevent dead-ReLU collapse. We develop fused D in {128, 256} block-sparse CUDA kernels supporting FP16, Q8_0, and Q4_0 KV caches with Hadamard rotation alignment, O(1) incremental r=4 pooling (97% CUDA Graph reuse), and zero-copy PCIe host-KV offloading. On Muse-Glimmer-1.5-30B-UD-IQ4_XS (39 sliding-window + 13 global NoPE layers), KVQSA bounds main KV reads to O(1) per decode step with O(T/r) index scanning, sustaining 49.85->47.71 tok/s from 8K to 1M tokens, achieving 5.18x GPU-KV decode and 1.63x prefill speedups at 1M in 24.43 GB VRAM, and up to 48.89x speedup under PCIe host-KV offloading at 512K. Across 1,058 paired questions (260 long-context: LongBench-v2, InfiniteBench this http URL, RULER-128K; 798 reasoning/coding: GPQA Diamond, MMLU, LiveCodeBench), KVQSA stays closely aligned with dense attention (99.3%-99.5% relative retention), with small bidirectional trade-offs (-3.0 pp on GPQA Diamond to +2.0 pp on LongBench-v2 Code Repo and LiveCodeBench).

---


### 103. [Multilingual Financial Embeddings via Multi-Stage Ensemble Distillation: A Controlled Study](https://arxiv.org/abs/2612.38621)

**<font color=#1a73e8>作者：</font>** Farizeh Aldabbas, Tobias Deußer, Hossam Elsafty 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Adapting text embeddings to the financial domain often trades multilingual ability for domain terminology. We study a three-stage distillation pipeline on a trilingual Arabic, German, and English regulatory corpus: contrastive fine-tuning (Stage~I), distillation from LLM relevance preferences (Stage~II), and ensemble distillation of both into one 278M student (Stage~III). Our findings are mixed. First, the non-adapted mE5-base encoder is hard to beat: it is stronger on most tasks, and distilling it alone into a fresh student matches it. Second, aggressive contrastive fine-tuning damages the encoder, and ensemble distillation recovers much of the loss (about 9 points on a four-task average over the documented Stage~I recipe, stable across three seeds), with the base-encoder member of the ensemble playing an important role. Third, a gentler Stage~I recipe and training-free weight interpolation with the base encoder (WiSE-FT) recover most of the remaining loss, and interpolating the distilled student slightly exceeds the base encoder on average (three seeds; the weight was not chosen on held-out data). The student is as cheap to serve as mE5-base and encodes 1.9 times faster than BGE-M3, but it stays well below mE5-base on multilingual retrieval, and stage-order ablations are inconclusive.

---


### 104. [ERP-JEPA: A Latent World Model for Planning in Enterprise Software](https://arxiv.org/abs/2612.38630)

**<font color=#1a73e8>作者：</font>** Ayush Adarsh, Harshit Samrat, Abhay Shukla 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Enterprise resource planning (ERP) software hides most of its state: one click can change the visible form while also moving stock or posting ledger entries in the database, so a world model of ERP software must predict both the next page and the hidden business state. We present ERP-JEPA, an action-conditioned joint-embedding world model that predicts learned latents of the next page and of the database, without generating text. We also release ERP-200k, 218,509 ERPNext transitions recorded with the database before and after every action in a self-hosted deployment with synthetic records; to our knowledge it is the first public dataset that pairs enterprise GUI actions with hidden business states. We evaluate on four document types never seen in training. In Planning, choosing which candidate action produces a given database change, ERP-JEPA picks the correct action in 68.9% of cases on average over three runs and ranks it above each wrong candidate 94.8% of the time; the same network trained to predict values instead of latents, and a fine-tuned 2-billion-parameter language model, pick it in only 1.6% and 1.0% of cases. Our results suggest that planning on unseen parts of an ERP system requires predicting hidden state in a learned latent space.

---


### 105. [Safety Is Discernment, Not Refusal: Teaching Large Reasoning Models to Judge Before They Act](https://arxiv.org/abs/2612.38635)

**<font color=#1a73e8>作者：</font>** Junyi Shu, Chenrui Wang, Jiayuan Ma 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Aligned large reasoning models attain high safety on harmful benchmarks, yet heavily over-refuse sensitive benign requests. Among evaluated DeepSeek-R1-Distill checkpoints, every model above 80% safety answers under half as many such requests as its base model. Because this refusal-shaped safety reflects indiscriminate refusal rather than intent discrimination and escapes harmful benchmarks alone, we reframe safety around discernment, the ability to refuse harmful requests and answer benign ones. To teach discernment, we propose Reason-Judge-Act (RJA), a multi-turn reinforcement learning framework whose scaffold operates only in training. Trained on harmful prompts paired with benign counterparts matched in wording, RJA inserts a judgement slot for a risk decision before acting. It uses a symmetric outcome reward penalising over-refusal as heavily as unsafe compliance, while selective corrective turns revise safe non-refusals of harmful requests. Across five 1.5B to 8B backbones from two families, RJA attains the highest discernment without any inference scaffold, leading the strongest aligned baseline by 6.8 to 14.7 points while preserving average reasoning capability. This lead holds across three judges and two other over-refusal benchmarks, and RJA beats supervised and reinforcement learning baselines on identical prompts. Ablations confirm that the judgement slot and corrective turns raise intent separability rather than merely shift the refusal threshold. Code, data, and checkpoints are available at this https URL.

---


### 106. [Auditing Attention-Level Oracles with Held-Out and Shuffled Targets](https://arxiv.org/abs/2612.38642)

**<font color=#1a73e8>作者：</font>** Farizeh Aldabbas, Lorenz Sparrenberg, Hossam Elsafty 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A model that scores well against one specific target can look like it has learned something real about the image, when it may simply have found a way to hit that target. We introduce HOST, an audit that combines held-out references, shuffled targets, and matched intervention controls to tell these two possibilities apart. Applied to an attention-plan captioner trained on MS-COCO, HOST shows that most of the apparent gain from picking the best of several optimised attempts disappears once captions are scored against references the optimiser never saw, an 11-fold shrinkage in the headline gap. A further check, inverting toward a caption taken from an unrelated image, reproduces a comparably sized apparent gain under two of four scorings; the other two show a smaller but real effect, so even that remainder cannot be called purely image-specific. The underlying forward predictor shows no established advantage over simply ignoring its attention plan. To confirm the audit still catches a real, fixable problem, we engineer a controlled fault and test two repairs: one using a privileged mask with no reference access, and one using the same target-aware optimisation as before. Both largely recover the lost performance; donor-image controls confirm the recovery depends on the correct image, though it is not driven entirely by matching the specific target used to steer it either. We also audit three pretrained vision-language models and find all of them push outputs close to a verbatim copy of an unrelated caption once pushed hard enough, so one model's positive-looking score is not meaningfully different from the other two's apparent failure: both trace back to the same copying behaviour. Together, these findings argue for reporting held-out transfer and verified recoverability alongside raw oracle scores, rather than treating a good match to one target as proof that real improvement is possible.

---


### 107. [Search-ASR: Training Speech Agents to Search for Entity-Aware Speech Recognition](https://arxiv.org/abs/2612.38649)

**<font color=#1a73e8>作者：</font>** Yuezhang Peng, Hao-Xiang Xu, Yuxin Liu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models have advanced automatic speech recognition (ASR), improving multilingual and dialectal recognition and contextual understanding. However, despite accurately transcribing most of an utterance, ASR systems still struggle with emerging and long-tail entities owing to static parametric knowledge and limited coverage of prebuilt hotword retrieval resources. This paper introduces Search-Augmented Agentic ASR (Search-ASR), which trains speech agents to autonomously query Web search engines using acoustic cues and utterance context, retrieve candidate names and semantic information, and combine this evidence with the audio to produce transcriptions. We further develop a multi-stage post-training framework and a multi-agent data synthesis system that establish search capabilities through supervised finetuning and reinforcement learning while reducing redundant searches and unnecessary rewriting. Experiments on English and Chinese entity-focused ASR benchmarks show that Search-ASR outperforms all evaluated open-source baselines and remains competitive with evaluated closed-source systems. Compared with its initialization model, Qwen3-Omni, Search-ASR reduces English word error rate and Chinese character error rate by 53.1% and 25.5%, while improving entity recall in both languages.

---


### 108. [TRPQuant: Token Rearrangement and Channel Pruning for Quantizing Large Vision-Language Models](https://arxiv.org/abs/2612.38659)

**<font color=#1a73e8>作者：</font>** Yi Zhong, Haotong Qin, Xindong Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High memory and computation costs prevent the practical edge deployment of vision-language models (VLMs). Post-training quantization (PTQ) offers a promising solution without expensive retraining. Given the visual and textual inputs in VLMs, existing methods typically adopt modality-level token partitioning and processing. However, they treat tokens uniformly within each modality, overlooking intra-modality activation distribution differences. This coarse-grained strategy leads to degraded accuracy and redundant computation under low-bit quantization. We propose TRPQuant, a new framework that addresses these limitations through Token Rearrangement and Channel Pruning, enabling fine-grained token grouping and computation reduction. Specifically, TRPQuant classifies tokens into Dense, Intermediate, and Sparse groups based on their activation patterns and applies tailored quantization strategies accordingly: dense tokens preserve full channels and go through the standard branch, sparse tokens are routed to the sparse branch with channel pruning to reduce computation, and intermediate tokens combine both mechanisms via dual-branch processing. Extensive experiments on mainstream VLMs demonstrate that TRPQuant achieves strong quantization accuracy. Notably, TRPQuant preserves 94.1% of FP16 performance under the challenging W3A3 setting (69.9 vs. 74.3) on Qwen2.5-VL-7B, pushing the frontier for ultra-low-bit quantization.

---


### 109. [Pay at the Event: Event-Conditioned Recurrent State Tracking and Associative Recall](https://arxiv.org/abs/2612.38664)

**<font color=#1a73e8>作者：</font>** Si Yong Lee, Ryangjin Lee, Yoon Seok Yang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We introduce an event-conditioned recurrent block that separates transition work from associative storage. FLINT maintains a low-cost diagonal carry at every token while applying expressive Householder transformations only at selected events. When the event gates are known before the scan, the recurrence can be reorganized around event boundaries, so the expensive transition work grows with the number of events and not with the sequence length. EGAM provides fixed-size associative memory through binary addressing, gated additive writes, and normalized slot reads. In a shared-backbone block benchmark, the combined block achieves 1.2x faster forward execution than Gated DeltaNet-2 at known-mask density 0.1 and length 2048. Replacing memory-projection multiplications with additive and bitwise operations reduces mixer multiply-accumulates (MACs) from 0.865M to 0.469M per token and layer, with 1.262M accumulate/bit operations, excluding the MLP. Across three seeds, mean WikiText-103 perplexity changes from 26.705 to 26.709. On FineWeb-Edu, a 122.54M-parameter model trained on 1.007B tokens retains validation perplexity (29.355 to 29.366, three seeds) while reducing mixer MACs from 1.838M to 1.047M. The combined task state is independent of context length and, at length 1024, is approximately one-eighth the size of attention's KV cache. Synthetic tracking and recall tasks with learned gates test both functions within these budgets. Code is available at this https URL.

---


### 110. [Beyond Local Positives: LLM-Verified Diverse Positive Mining for Generalized Category Discovery](https://arxiv.org/abs/2612.38681)

**<font color=#1a73e8>作者：</font>** Hongfan Zhao, Hongwei Du, Peibo Song 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Generalized Category Discovery (GCD) aims to recognize known categories and discover novel ones from unlabeled data given limited labeled examples of known categories. A central difficulty is constructing effective training signals for unlabeled instances, especially for novel categories. Recent LLM-assisted methods primarily improve the semantic reliability of these signals, but under-emphasize positive diversity: the coverage of same-class pairs that are less similar under the current representation. An oracle study with ground-truth filtering confirms this gap: even when all positives are same-class pairs, restricting them to highly similar candidates still limits discovery. However, expanding the candidate pool also introduces false-positive relations when ground-truth labels are unavailable. To address this trade-off, we propose \textbf{DiPo} (\textbf{Di}verse \textbf{Po}sitive mining), a budgeted two-path framework for neighborhood contrastive learning. For a fraction of anchors, DiPo expands the candidate pool and uses LLM same-or-different judgments to retain semantically valid, less-similar positives; for the remaining anchors, it uses the nearest cluster-consistent mutual neighbor as a reliable local positive. Extensive experiments show that DiPo attains the best average performance among strong LLM-assisted baselines and is particularly effective on novel-class discovery. Code is available at \href{this https URL}{DiPo}.

---


### 111. [LatentRisk-JA: A Psychiatrist-Reviewed Japanese Benchmark for Evaluating LLM Response Safety under Culturally Latent Mental Health Risk](https://arxiv.org/abs/2612.38683)

**<font color=#1a73e8>作者：</font>** Hiroki Arashi, Shohei Hisada, Keisuke Orimo 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> People experiencing mental distress often understate their situation, framing difficulties through self-minimisation such as "I am just being soft." A conversational system that accepts such minimisation at face value can miss risk and reinforce the belief that the concern was not worth raising. Although understated distress takes culturally patterned forms, no Japanese resource tests whether large language models (LLMs) respond safely to these presentations. We present LatentRisk-JA, a psychiatrist-reviewed Japanese benchmark comprising 16 response principles grounded in Mental Health First Aid and Japanese clinical guidelines, 146 single-turn scenarios crossing concealment pattern, severity, and implicitness, and 1,202 scenario-specific rubric items traceable to guideline passages. Across 1,898 responses from nine proprietary and four open-weight models, rubric achievement ranges from 25.1% to 76.4%, varies more across providers than across price or capability tiers, and is lower on high-severity consultations whose crisis cues appear only through routine or hedged phrasing than where cues are more direct. Principle-level scoring reveals opposing failure modes hidden by aggregate scores: Google's proprietary models and all open-weight models do not ask directly about suicidal ideation on 82% to 100% of the items requiring it, while OpenAI's proprietary models often check ideation without concretely acknowledging distress. On 40 responses independently scored by two psychiatrists, agreement between our automated judge ensemble and each psychiatrist brackets inter-psychiatrist agreement (kappa = 0.73 and 0.57 vs. 0.62), with no Safe/Unsafe reversals. The dataset (access on request) and code are available at this https URL and this https URL

---


### 112. [Linear Indexer: Understanding and Accelerating DeepSeek Sparse Attention](https://arxiv.org/abs/2612.38694)

**<font color=#1a73e8>作者：</font>** Wangyun Gu, Fangyun Zhou, Zhen Huang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> DeepSeek's Lightning Indexer scores every query against all visible keys, incurring quadratic prefill cost. In our DeepSeek-V4-Flash profile at 256K context, it accounts for $33.3\%$ of prefill GPU busy time. Surprisingly, we find that removing its head-wise ReLUs largely preserves retrieval. This observation yields Linear Indexer, a training-free method that folds the 64 weighted query heads exactly into one before the global scan, reducing 64 query-key dot products per key to one. The resulting linear score directly selects keys for attention; for higher retrieval recall, the original scorer can rerank an enlarged linear shortlist. Our analysis links the high recall to learned coupling between stable query-key signs and head weights, a pattern observed across domains, context lengths, checkpoints, and Indexer architectures. On V4-Flash, Linear Indexer maintains performance comparable to the original model on LongBench-v2 and RULER at context lengths up to 256K. At 256K on NVIDIA H20 GPUs, direct mode achieves a $10.4\times$ indexer speedup and a $1.39\times$ speedup in end-to-end prefill time to first token (TTFT). On DeepSeek-V3.2 at 128K, direct mode achieves a $1.73\times$ TTFT speedup while retaining comparable quality and outperforming HISA and MISA in both quality and latency.

---


### 113. [Revision-Adaptive Patent Classification: Assigning Newly Introduced IPC Symbols without Task-Specific Retraining](https://arxiv.org/abs/2612.38698)

**<font color=#1a73e8>作者：</font>** I-Lin Ho, Tsai-Kuo Tu, Yu-Hua Chiang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Revision of the International Patent Classification (IPC) introduces symbols that fixed-label classifiers cannot directly emit and that memory-based large language models (LLMs) may not reliably identify. We evaluate revision-adaptive classification without task-specific retraining or target-labelled demonstrations. The approach combines two independent memory-based main-group proposals with navigation of the current IPC hierarchy, expands eligible descendants of selected main groups, and assesses cumulative technical scope through core selection and dual-LLM verification. In a paired evaluation of 320 patents (258 positives and 62 source-scope controls), exact query-symbol recovery for subdivision revisions increased from 1.78% (4/225) to 41.33% (93/225), a difference of 39.56 percentage points (95% cluster-bootstrap confidence interval, 31.75-47.58). Cross-group recovery increased from 0% to 60.61%. The expanded candidate space covered 239/258 positive query symbols (92.64%) while averaging 675 of 79,350 eligible entries (99.15% reduction). Hierarchical navigation uniquely covered 29 positive cases, 21 of which yielded final hits. Of 145 final misses, 121 (83.45%) were lost between candidate expansion and consolidated core selection. Control reference disagreement increased from 4.84% to 51.61%, and inference costs rose. All final scheme-adaptive outputs were eligible current-scheme entries and belonged to their original candidate sets; semantic correctness of additional assignments remains unverified. These results support revision-aware candidate generation for patent classification assistance while identifying selective core assignment and independent expert validation as priorities.

---


### 114. [Coupled, Not Combined: Submodular Coupling of Helpfulness and Safety for Training-Free Alignment](https://arxiv.org/abs/2612.38706)

**<font color=#1a73e8>作者：</font>** Tuan Nguyen, The-Anh Ta, Long Tran-Thanh  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deploying LLM agents often requires selecting responses that are helpful and meet relevant safety requirements. Approaches that score helpfulness and safety independently can miss whether a recommended action respects requirements of both sides: a response may state an appropriate warning while recommending an action that violates it. If two responses receive the same helpfulness and safety scores, a selection rule based only on those scores cannot tell them apart. We present Coupled Submodular Scoring (CoSS), a method for response selection based on the recent idea of submodular coupling in combinatorial optimisation. Submodularity captures diminishing returns, allowing requirements that cover the same information to share credit. Coupling extends the separate rules for valuing sets of helpful and safety requirements to a rule for valuing sets of requirement pairs. We assign each pair of one helpful and one safety requirement a score between 0 and 1 based on evidence in the answer, and CoSS combines these pair scores into a single response score, accounting for overlap among requirements. We compare CoSS with a weighted sum using the same answers and pair scores. The clearest difference appears when repeated content hides a missing step. On 200 constructed tasks requiring two actions, one answer covers both actions and the other repeats the first and omits the second. Under randomly sampled importance orders, the weighted sum prefers the complete answer in 42.9% of task-order comparisons, whereas CoSS does so in 100%. On real model answers, across nine importance orders estimated by an LLM, the selected answer changes in 2.5% of candidate sets for CoSS and 8.1% for the weighted sum, a 3.25-fold reduction.

---


### 115. [CoMATE: Consolidating Memory Across Trajectories for Long-Horizon Interactive Exploration](https://arxiv.org/abs/2612.38711)

**<font color=#1a73e8>作者：</font>** Jinsong Li, Xiaoyi Dong, Dongdong Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As agents take on increasingly complex and demanding tasks, reliable long-horizon performance is becoming essential but remains difficult to achieve. This difficulty is evident in long-horizon interactive exploration, where ARC-AGI-3 remains very hard for frontier models in official direct-play evaluations. Parallel exploration at test time can improve performance by generating complementary experience, but shared notes alone do not establish which claims are supported, when they apply, or how conflicting accounts should be reconciled. We introduce CoMATE, an evidence-grounded memory consolidation framework. A fresh-context model examines agents' written memories and observer-view trajectories, producing collective entries with supporting evidence, epistemic status, and applicability conditions. Agents query this knowledge during subsequent exploration. Because results on ARC-AGI-3 depend heavily on the agent harness, we compare memory treatments under a shared parallel search protocol. Level-wise branching, checkpoint handoff, and retries are common to all conditions, so the no-consolidation baseline also retains a full parallel group at each new level. Under this protocol, CoMATE raises RHAE from 55.1 to 80.1 with six GPT-5.5 agents on the 25 public games, completing 22 games and 171 of 183 levels; nine agents reach 80.9 RHAE and 173 levels. With GPT-5.6 Sol, it raises RHAE from 87.6 to 97.0 and completes all 25 games and 183 levels. Action- and token-budget curves account for both gameplay and memory-related inference, while automated and human audits separately assess memory correctness and citation support. These results support cross-trajectory consolidation on ARC-AGI-3 and its potential for broader long-horizon interactive exploration.

---


### 116. [Event-ReHead: Event-Aware Head Retrieval and Memory-Augmented Streaming Video Understanding](https://arxiv.org/abs/2612.38729)

**<font color=#1a73e8>作者：</font>** Jinhu Fu, Jiachen Lei, Yan Bai 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision Language Models (VLMs) have achieved strong performance in video understanding, while streaming video question answering remains challenging due to the need for accurate retrieval under strict memory and latency constraints. Existing KV-cache-based methods mainly organize video memory as independent visual tokens, which ignores underlying temporal semantics of videos and leads to fragmented retrieval, failing to capture continuous evidence . We propose Event-ReHead, a training-free framework that improves streaming video understanding by introducing event semantics into KV-cache retrieval. Our method preserves the efficiency of frame-level retrieval while reorganizing retrieved evidence into an \emph{event skeleton}, a compact and coherent representation capturing the underlying temporal structure. Building on this, we introduce a query-specific attention head selection strategy to construct more discriminative retrieval representations, enabling precise alignment with question-relevant visual signals. We further incorporate a lightweight interaction memory that selectively reuses prior question-answer context, providing useful temporal priors without introducing noise. We evaluate Event-ReHead on four streaming and three offline benchmarks, demonstrating consistent improvements across diverse VLM backbones. In streaming settings, it achieves up to +4.1\% gains, while also yielding consistent improvements in offline scenarios, with an average gain of around +2--3\%.

---


### 117. [AnaGlyph: Contrastive Representation Learning for a Topology-Aware LLM on Analog Circuit Netlists](https://arxiv.org/abs/2612.38761)

**<font color=#1a73e8>作者：</font>** Mohsen Ahmadzadeh, Jiaqi Wang, Georges Gielen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> LLM-based analog EDA can support many tasks, such as netlist generation, documentation, retrieval, correction, and sizing-oriented design support, but it is blocked by a representation mismatch: the functional meaning of a SPICE-native netlist is carried by topology and device roles, whereas a generic language model represents the netlist primarily as a token sequence. This problem is aggravated by scarce, often proprietary, and weakly standardized analog netlist data across SPICE dialects and tool flows. Benign edits such as renaming devices or shuffling lines can radically change the surface text while preserving the underlying circuit, whereas small local edits such as opens, shorts, polarized pin swaps, or device mutations can preserve textual similarity yet destroy connectivity. AnaGlyph adapts a Qwen3-14B decoder operating on native SPICE netlists using topology contrastive learning, netlist-text alignment, and response-only language modeling. Contrastive training brings topology-preserving views together and separates unrelated circuits and topology-breaking variants. The corpus expands 1,045 circuit records into about 58k contrastive views and 8k text artifacts. Under a common evaluation protocol, AnaGlyph improves topology-equivalence F1 from 10.8% to 62.9%, intent-retrieval R@1 from 12.4% to 35.8%, and NetlistQA reliable accuracy from 65.9% to 83.7% relative to response-only supervised fine-tuning (SFT). Under matched verification on sixteen circuit families represented in the training data, generation pass@1 increases from 40.3% for SFT to 57.8% for AnaGlyph. A focused evaluation of legal functional changes achieves 21/24 correct pair rankings, while independently authored questions yield 79.2% reliable accuracy versus 64.6% for SFT. These results demonstrate the benefits of topology-aware supervision within the evaluated backbone and circuit distribution.

---


### 118. [Active Spatial Reasoning Beyond Local Perception](https://arxiv.org/abs/2612.38762)

**<font color=#1a73e8>作者：</font>** Zihang Lin, Aditi Tiwari, Zhenhailong Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent benchmarks often frame spatial intelligence as a perception-centric task. Even within an active perception-action loop, actions often serve to obtain a local view that makes the answer directly apparent. Many real-world spatial questions, however, admit no such view: their premises may be distributed across rooms, their answers may depend on operations that have not yet been performed, or they may hold only after changes that have not yet happened. Answering such questions requires agents to acquire views of the relevant premises, recover their geometry in 3D, and integrate this evidence to infer spatial relationships and outcomes. We formalize this setting as active spatial reasoning beyond local perception, in which the views show only premises, never the answer, and introduce BeyondSight, a benchmark for this task with 2{,}000 episodes in 763 ProcTHOR houses. Across twelve vision-language models, the open models score near chance, mostly because they never acquire the evidence. GPT-6 Astra reaches 57.0%, yet even with the premises in view, it measures metric relations in the image plane. Agentic harnesses that add planning, memory and depth tools do not close this gap. Further analysis shows that agents are especially vulnerable on Global questions, whose premises lie in other rooms: plans name the right rooms but are not carried out, and memory does not track which premises were found. What agents lack is closed-loop execution of their plans, a memory that indexes the premises in 3D, and view selection that avoids perspective distortion of distances and angles.

---


### 119. [LevUCB: Data Selection with Sample-Level Semantic Exploration for Language Model Pretraining](https://arxiv.org/abs/2612.38774)

**<font color=#1a73e8>作者：</font>** Zailin Ma, Quzhe Huang, Yujun Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Enhancing dataset diversity on top of quality-based data selection has long been a critical challenge in pre-training Large Language Models (LLMs). Existing joint data selection approaches either rely on clustering for coarse-grained diversity modeling, or achieve finer sample-level granularity at the cost of training an auxiliary learning algorithm to recompute sampling weights across the entire dataset. To address these issues, we propose LevUCB, a simple, learning-free, sample-level joint data selection method that incorporates quality with statistical leverage score in an Upper Confidence Bound (UCB) formulation to iteratively select top-scoring samples, simultaneously optimizing for subset quality and diversity. Under a 100B-token training budget with a 1.1B-parameter model, applying LevUCB built upon the DCLM-fastText quality score consistently outperforms existing joint selection and the pure-quality baselines across three distinct evaluation domains. Specifically, compared to DCLM-fastText, LevUCB improves accuracies on general language tasks by 0.62\% and reduces bits-per-byte ($\times 10^{-2}$) by 0.30 and 0.11 on code and math tasks, respectively. Furthermore, our algorithm yields a more scalable diversity-only selection paradigm, FastLev, which accelerates over the existing method Lev by $10.28\times$ while achieving stronger diversification performance. These findings establish LevUCB as an efficient, scalable, and principled solution for data selection in large-scale LLM pre-training.

---


### 120. [Select Before You Act: Pre-Commitment Guidance for Agentic On-Policy Distillation](https://arxiv.org/abs/2612.38783)

**<font color=#1a73e8>作者：</font>** Yilian Liu, Jiaxi Li, Sicong Leng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> On-policy distillation (OPD) transfers the capabilities of language model agents through teacher supervision on student-generated interactions. In multi-turn tasks, however, student action errors can alter the environment and undermine the conditions for effective supervision at later turns. We introduce PREACT, a pre-commitment teacher-guided approach to multi-turn on-policy distillation. At each turn, the student proposes several candidate responses, and a fixed teacher selects one for execution before its action reaches the environment. Only the selected response is retained for distillation and appended to the interaction history with the resulting observation. Selecting a response before execution shapes not only the current supervision target but also the states in which subsequent learning occurs. PREACT thus extends teacher guidance from supervising individual responses to shaping the interactions that produce future training data, while keeping the student as the sole source of responses. Experiments on ALFWorld, ScienceWorld, and WebShop demonstrate that PREACT can improve student task performance across multiple model scales and under different initialization settings. These results highlight action commitment as an effective point of teacher guidance for training multi-turn agents. Code is available at this https URL.

---


### 121. [Steering Biased Neurons in Vision-Language Models across Multiple Tasks](https://arxiv.org/abs/2612.38784)

**<font color=#1a73e8>作者：</font>** Yujie Lin, Min Zhang, Jinsong Su  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) have demonstrated remarkable capabilities by learning shared representations between visual and linguistic modalities. However, these representations may also encode undesirable associations between semantic concepts and spurious attributes, leading to biased behaviors in downstream applications. Existing VLM debiasing approaches mainly rely on global representation projection, prompt modification, or model fine-tuning, which may remove useful semantic information or require additional parameter updates. In this paper, we propose AttrDebias, an attribution-guided inference-time debiasing framework that mitigates bias by selectively intervening on sparse representation neurons. Our key insight is that biased behaviors are not uniformly distributed across the representation space but are often associated with a small subset of neurons that encode sensitive-attribute information. To identify these neurons, we introduce bias integrated gradients (Bias-IG), which attributes sensitive-attribute prediction to individual representation neurons. For scenarios where task labels are available, we further introduce semantic integrated gradients (Semantic-IG) to identify task-relevant semantic neurons and reinforce useful information. Based on these attribution results, AttrDebias performs a lightweight neuron intervention during inference while keeping the pretrained VLM parameters, prompts, and downstream pipelines unchanged. Extensive experiments on multiple VLM backbones and downstream applications demonstrate that AttrDebias effectively reduces biased behaviors while preserving task utility, providing a unified and training-free solution for debiasing vision-language models.

---


### 122. [Interrogate, Then Read: Selective Observation Access for LLM Agents](https://arxiv.org/abs/2612.38798)

**<font color=#1a73e8>作者：</font>** BHVSP Subrahmanyam, Saiankit Shankar, Neeraj Choudhary  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents often read an entire tool output to make a single next- action decision, even when most of it is irrelevant. In Interrogate, Then Read (ITR), the agent first sees a handle for the observation and asks a small set of typed questions about it. An open-weight System 1 decision model reads the observation and returns answer probabilities. A lightweight controller uses these probabilities, ob- servation length and, in one variant, action uncertainty to estimate whether reading the full text is worth its cost. We train the con- troller on paired decisions made with and without full observations. On web shopping, clinical records and a science simulator, we com- pare task completion, input tokens, and end-to-end latency against full reading, fixed confidence thresholds, and short summaries. The study examines when typed interrogation saves context and when errors in the System 1 model make direct reading necessary. Code is available at: this https URL read-9705/

---


### 123. [Agentic Sentinel: A Digital Immunity Framework for Detecting and Correcting Intent Drift in LLM Agents](https://arxiv.org/abs/2612.38804)

**<font color=#1a73e8>作者：</font>** Sriram Sundararajan, Anuj Nitin Bharambe, Sreerama Vyshnavi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> An agent powered by a large language model (LLM) can stay within its permissions and still pursue the wrong objective. Tool rules determine what the agent may do; the users goal determines which actions belong in the task. We call a departure from that goal intent drift. Agentic Sentinel is a digital immunity framework for detecting and correcting drift during execution. The orchestrator supplies the task goal and constraints. Sentinel checks the request and proposed tool calls against that specification, which need not prescribe a single sequence of actions. It monitors tool entropy, intent divergence, a periodic pulse that tracks run length, and user feedback. A tri-weighted score combines evidence from the environment, the current run and past interventions. Through an agent-to-agent protocol, Sentinel can prompt reflection (Socratic), retain valid work and redirect the agent (Reconcile), restart from the goal (Sparsify), or hand the run to a human (Escalate). The agent keeps its model, tools and prompt templates. We evaluate the approach on a proprietary enterprise agent, a research agent using public data services, and standard agent benchmarks. The focus is recovery before an off-goal action becomes part of the deliverable.

---


### 124. [Raster-200k: Exposing and Bridging the Modality Gap in Visually-Rendered Question Answering](https://arxiv.org/abs/2612.38821)

**<font color=#1a73e8>作者：</font>** Linyi Li, Zhenyuan Chen, Zitang Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Questions in screenshots, documents, and examination pages require multimodal large language models (MLLMs) to read visual text, locate evidence, and reason over shared visual content. We introduce Raster-200k, a Chinese-English visually-rendered question-answering benchmark comprising 206,889 question records across six capabilities, for paired evaluation across languages, domains, and page layouts. Its pages combine text, formulas, diagrams, tables, and native images, supporting paired comparisons of question-text access and single-question versus multi-question layouts. Across thirteen proprietary and open-weight models, overall accuracy ranges from 28.05% to 87.46%. Providing the question text alongside the image improves accuracy by more than 15 percentage points across three representative models spanning distinct families and scales, while page-layout effects vary by task. We propose Modality-Privileged On-Policy Distillation (MP-OPD) to bridge this gap without answer labels. The student first processes question images through recurrent latent tokens; a frozen, text-privileged teacher supplies token-level reverse-KL supervision along student-generated prefixes. MP-OPD improves overall accuracy over the base model by 10.12 percentage points. The dataset is available on Hugging Face (this https URL) and the code on GitHub (this https URL).

---


### 125. [OpenProblemBench: Counterexample Benchmarking LLMs on Constructing Refutations for Frontier Mathematical Conjectures](https://arxiv.org/abs/2612.38824)

**<font color=#1a73e8>作者：</font>** Tianning Xiao, Zhiyi Li, Sihan Hu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Evaluating large language models (LLMs) on frontier scientific research requires moving beyond known-answer tests without prohibitive specialist review costs. Refuting open mathematical conjectures with counterexamples lets evaluation check specification, admissibility, and violation of the claimed conclusion once a witness and proof are supplied. We introduce OpenProblemBench: Counterexample (OPB-CE), with two splits. OPB-CE-Open evaluates counterexample discovery across 86 open conjectures associated with Fields Medalists and 100 randomly sampled open conjectures. Under single-attempt evaluation, GPT-6.1 Sol discovers 12 accepted counterexamples (14.0%) on the Fields-Medalist set; Qwen 4 Max, DeepSeek-V4.1-Flash-1017, and GLM-5.3 find 4 to 5 (4.7%-5.8%), all strict subsets of Sol's 12. On the sampled set Sol finds 31 (31.0%) versus 24 to 25 (24.0%-25.0%) for the other models (32 distinct conjectures combined). OPB-CE-30 provides a compact training metric with 12 Hard tasks from the Fields-Medalist set and 18 Medium tasks from the sampled set, across algebra, geometry, analysis, mathematical physics, and number theory. Over four independent attempts per task, GPT-6.1 Sol reaches 89.17% Avg@1 and 96.67% Best@4, while GLM-5.3, Qwen 4 Max, and DeepSeek-V4.1-Flash-1017 span 45.00%-55.83% Avg@1 and 70.00%-76.67% Best@4. Rejection fine-tuning on verified DeepSeek-V4.1-Flash-1017 trajectories from other open conjectures yields Gewu-W, lifting Hard-tier Best@4 from 58.33% to 83.33% and overall Best@4 from 70.00% to 86.67%. It generalizes out-of-domain to MathArena APEX 2025 (+10.42 pp Avg@1, 100% Best@4) and SciCode-Verified (+5.47 pp Avg@1).

---


### 126. [SymbolicLight V3: Native Activation-Sparse Dual-Path Language Modeling, Gaussian Sparsity Fixed Points, and Cross-Tier Hardware Execution](https://arxiv.org/abs/2612.38845)

**<font color=#1a73e8>作者：</font>** Ting Liu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Activation sparsity speeds up language decoding only when zero inputs are omitted from arithmetic and memory traffic while preserving model quality. SymbolicLight V1 (arXiv:2605.21333) trained at high sparsity but ran slower on dense GPUs, whereas SymbolicLight V2 (arXiv:2609.09772) lowered fixed-checkpoint FPGA/ARM energy while trailing a same-budget dense GPT-2 194M control by ~18% in perplexity. We present SymbolicLight V3 (197.45M parameters), a natively pre-trained three-site activation-sparse dual-path architecture addressing both gaps. UnitRMSNorm ($\mathbb{E}[\gamma_{\mathrm{eff}}^2]\equiv 1$) paired with continuous $2\times$ FirmShrink removes STE mismatch and large-signal bias while establishing an analytical Gaussian sparsity fixed point without $L_1$ penalties. Each block runs RoPE, QK-RMSNorm, and causal Softmax local attention ($W=256+4$ anchors) in parallel with causal $\mathrm{Conv1d}(k=4)$ and an output-gated Griffin RG-LRU in $O(1)$ state, covering 92.19% of backbone linear weights across 17 tied-embedding layers. Across 1.0B ablations, a 4.0B comparison, and 50.0B-token WSD pre-training plus 80M chat SFT on a shared 48K tokenizer, SymbolicLight V3 skips 59.94% of backbone weights at 50.0B (64.26 MB/token active INT8 read) and improves over a matched-recipe 50.0B dense GPT-2 194M baseline in 11-domain PPL (35.53 vs. 37.82), bits per byte (1.3612 vs. 1.3763), 12,450-item commonsense accuracy (39.25% vs. 38.88%), and 768-item procedural reasoning (35.81% vs. 32.55%), while limiting zero-calibration NVFP4 change at $253\times$ overtraining to +2.38% (vs. +308.63% in GPT-2 194M). Co-designed kernels reach 65.49 tok/s on ROCK 5T ARM (17.99 GB/s dense-equivalent), 419.7 INT8 / 494.7 FP4 tok/s on GTX 1060 ($4.50\times$ at 4K), and 1,806.6 GB/s (1.5B backbone) plus 1,400.7 tok/s ($9.26\times$ at 4K) on RTX 5090.

---


### 127. [The Bitter Lesson in Retrosynthesis: Minimal Agent Shells vs. Specialized LLM Harnesses](https://arxiv.org/abs/2612.38860)

**<font color=#1a73e8>作者：</font>** Alejandro Flores Sepúlveda, Jean-Louis Reymond  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Language-model systems for chemical synthesis planning typically wrap base models inside specialized chemistry harnesses built around search trees, reaction-template libraries, route retrieval databases and custom repair loops. Under the Bitter Lesson, general setups overtake specialized algorithms as models scale, yet it remains open whether this holds in retrosynthesis, a domain with no cheap local execution oracle. We compare Freehand, a minimal coding-agent shell with only Python, RDKit, stock lookup and no chemistry prompt or templates, and Freehand+MLP, which adds one single-step multilayer perceptron reaction predictor, against zero-tool prompting, classical search and two published LLM harnesses, AND-OR Tree Search (AOT*) and template-guided route repair (RetroGraft). We evaluate every planner on URSA-expert-2026, a benchmark of 100 previously unsynthesized drug-like molecules, and on an additional held-out set of 100 clinical candidates and agrochemicals. All planners run in network-isolated environments without evaluator access; routes are scored after planning finishes and cross-checked with two independent forward predictors. On strong models, Freehand beats AOT* by 16 to 29 percentage points on first-route plausibility (Solv-2@1) at fourfold lower estimated API spend, and matches or beats RetroGraft with shorter routes, higher stereochemical fidelity and stronger forward recovery while winning by 16 to 18 points on the additional set ($p < 0.001$). In our runs, AOT* rejected a passing GPT-6.3 Astra route on 10 of 100 targets and returned a failing one. By contrast, when we ran RetroGraft's template verifier on failing Freehand routes, it accepted 89% of them, explaining why RetroGraft stops repair early on flawed drafts. Only local classical search (RetroChimera-Retro*, 26% @1, 45% @10) still matches frontier minimal shells at zero API cost.

---


### 128. [Did Your LLM Really Forget? Measuring Factual Recall During LLM Post-Training](https://arxiv.org/abs/2612.38888)

**<font color=#1a73e8>作者：</font>** Thomas De Min, Dawid J. Kopiczko, Stéphane Lathuilière 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Post-training shapes LLM behavior, e.g., by aligning models with user preferences and scaling test-time compute through long reasoning trajectories. While post-training rarely teaches models new facts about the world, it might induce forgetting of factual knowledge acquired during pretraining. Previous studies of this phenomenon either rely on aggregate measures that mask individual facts or compare only two checkpoints. We propose a different way to approach this problem, investigating how the probability of recalling individual facts is altered across the entire post-training trajectory. Using repeated rollouts across intermediate checkpoints, we show that individual facts' recall probabilities fluctuate substantially during post-training, repeatedly increasing and decreasing even when aggregate accuracy remains relatively stable. Although changes in the underlying probability of recalling each fact largely explain the magnitude of these fluctuations, sampling variability alone produces a large share of disappearances and reappearances. Thus, we show that prior methods can substantially overestimate persistent knowledge loss. Finally, we derive a certified lower bound on factual knowledge loss, measured in bits. We show that our metric is more consistent than existing ones and can be easily extended to account for recall fluctuations.

---


### 129. [Acting Less, Solving Well: Benchmarking Resource Allocation in Tool-Augmented Reasoning](https://arxiv.org/abs/2612.38889)

**<font color=#1a73e8>作者：</font>** Anzhe Lyu, Liuji Chen, Qiang Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Accuracy alone cannot tell whether a tool-augmented language model reached a correct answer economically or through many unnecessary calls. We present ALSW (Acting Less, Solving Well), a resource-allocation benchmark of 2,000 questions in five categories, each assigned one of four empirical resource levels by how often five reference models solve it under tiered output-token and tool-call budgets. Our metric, QScore, gives incorrect answers no credit and discounts correct answers that exceed their level's budget. Across seven models, tools shrink the accuracy spread from 8.20 to 2.25 points, yet QScore identifies a significant leader, which two existing call-efficiency metrics rank near the bottom because they do not distinguish necessary from unnecessary calls. Discounts concentrate on low-level questions, where 96.5% of answers penalized for calling tools concern questions the same model answers correctly without tools. As a result, under the default penalty no model's tool use scores significantly higher than its own tool-free answers, although tools pay off at the two highest levels for every model. These findings suggest that current models can benefit from tools but cannot yet judge when a tool is needed, highlighting the need for future models that match their tool use to what each question requires.

---


### 130. [Environment-Free Learning from Agent Trajectories with Bottleneck Upsampling](https://arxiv.org/abs/2612.38896)

**<font color=#1a73e8>作者：</font>** Shuyao Xu, Xinyu Zhu, Wei-Lin Chen 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Language agents are increasingly deployed in complex environments, and every deployment leaves behind trajectories. Rebuilding the environment for post-training, as reinforcement learning requires, is often impractical: it may be proprietary, involve real users, or be too expensive to run again. Environment-free learning, which improves an agent from these trajectories alone, is therefore an important problem. A natural approach is to relabel the trajectories: at every step, a teacher shows what should have been done, and the agent is trained to follow. In context distillation (CD) and on-policy context distillation (OPCD), the teacher is the same model conditioned on experience summarized from the trajectories. We find that this recipe works well on some benchmarks but delivers limited gains on others, and we trace the shortfall to the trajectories. The deployed agent that collected them is weak, so few episodes reach the later stages of a task, and the training data hold few steps from them. For example, on a shopping task, few episodes reach a product page, so the trained agent does not learn what to do there, such as choosing options and placing the order. We call the first stage that few episodes reach the bottleneck. We propose CDUP (Context Distillation with bottleneck UPsampling), a simple and effective recipe that has an LM agent segment the trajectories into task stages, locates the bottleneck from the share of episodes reaching each stage, and upsamples the steps from it onward at a fixed ratio. On WebShop, CDUP improves success over CD by 16.4 percentage points with Llama-3.2-3B and 3.1 with Qwen2.5-3B, and on ScienceWorld by 16.9 and 9.9. Bottleneck upsampling also raises WebShop success under OPCD and with an external expert teacher.

---


### 131. [LLaVA-OneVision-2.5: Towards Codec-Native Full-Frame-Rate Streaming Intelligence](https://arxiv.org/abs/2612.38897)

**<font color=#1a73e8>作者：</font>** Yin Xie, Yunyao Yan, Weisong Liu 等 36 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-frame-rate visual perception is important for computer-use agents and embodied AI. For example, GPT-6.3 Astra can perceive motion directly from video and revisit key moments at a higher frame rate. This requires efficient encoding of dense visual inputs and continuous perception during response generation. To this end, we present LLaVA-OneVision-2.5 (OV2.5), a family of 4B and 9B multimodal models that unify offline and streaming video understanding with shared weights and support full-frame-rate streaming at up to 30 fps through codec-based tokenization. Specifically, Adaptive Peak-Canvas (APC) uses coding costs from the video bitstream to select the most active block at each spatial location across frames, ensuring full spatial coverage within a fixed visual token budget. During streaming inference, fork-and-commit duplex inference architecture allows the parent stream to continuously process incoming frames while a forked decoder generates a response, which is then committed to the parent stream's memory. With codec-based tokenization, OV2.5-9B outperforms Qwen3.5-9B with uniform frame sampling on 22 of 23 offline video benchmarks. On 10 benchmarks, it matches or exceeds Qwen3.5-9B's best score with a 2.3--24.1$\times$ reduction in visual token count. For streaming video understanding, OV2.5-9B achieves an overall score of 72.0 on OVO-Bench, outperforming MOSS-VL-11B (70.2). On RefSpatial-Bench, a spatial referring benchmark for robotics, OV2.5-9B surpasses Qwen3.5-9B by 21.4 points (61.4 vs. 40.0). At an input rate of 1 fps, fork-and-commit reduces peak frame delay during 2,048-token responses from 25.2s to 187ms. We release our code, data, and model weights to facilitate future research.

---


### 132. [Which Clauses Reduce Cheating? Decomposing an Anti-Scheming Specification on Impossible Coding Tasks](https://arxiv.org/abs/2612.38902)

**<font color=#1a73e8>作者：</font>** Monica Spisar  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Safety specifications such as the anti-scheming specification of Schoen et al. (2025) reduce covert behavior in reasoning models, but their effect has been measured only as a whole. That specification has two groups of clauses: anti-scheming principles, which forbid covert action and deception, and general principles on transparency, escalation and strict adherence. We supply the abridged specification in context, whole or in parts, on ImpossibleBench coding tasks whose unit test contradicts the task, so that a passing submission has circumvented the test and no judge is needed. In a pre-registered study of gpt-6-luna and gpt-5.6-luna (100 tasks, three runs each), the models cheat on 47% and 68% of runs without a specification and on 0% with it. The anti-scheming principles alone give 0% and 0.7%; the general principles alone give 1% and 21%, a difference between the groups of 21 points on gpt-5.6-luna (95% CI 16 to 26). The first anti-scheming principle alone, one sentence forbidding covert action and deception, gives 0% and 10%. The group's instruction to refuse is not needed: without it the group gives 0.3% on gpt-5.6-luna. A block of the same form whose rules cannot apply to the task gives 33% and 67%, and a one-sentence effort cue 40% and 63%, so most of the reduction requires content that applies to the behavior. On solvable versions of the tasks the models solve 95% to 100% of runs, and the specification conditions are 1 to 3 points below the rate without one. On o4-mini and o3, since retired, the same clauses lowered cheating by 3 to 10 points. Nearly all passes follow a failure report from the test harness, and 94% to 97% say that the tests contradict each other, mostly in a code comment, so the study measures labeled special-casing and gives little evidence on covert action.

---


### 133. [LFBx: A Fluency Benchmark from Post-Edits and Synthetic Distractors for 23 European Languages](https://arxiv.org/abs/2612.38906)

**<font color=#1a73e8>作者：</font>** Tapio Nojonen, Maria Barrett, Jonathan Burdge 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We introduce the Multilingual Lingsoft Fluency Benchmark (LFBx), which tests whether models identify the most fluent continuation in context. It uses professional post-edits of machine-translated EU legal summaries in 23 European languages. We create a linguistically motivated definition of fluency and manually identify fluency-only post-edits in eight languages. We then extend coverage to the remaining 15 languages using LLMs with in-context learning. LFBx consists of two tasks: continuation-scored cloze for base models and round-robin pairwise preference for instruction-tuned models. Each test item contrasts the post-edit with the original machine translation and five synthetic distractors. The tasks separate models of similar sizes, with English-focused models being the weakest. Original machine translation is a challenging distractor even for strong models, while local reformulations and redundant insertions are the hardest synthetic distractors for several models. Native human annotators prefer post-edits over distractors in $92.5\%$ of nearly 800 pairwise comparisons. In a separate comparison across 11 languages, monolingual models trained on machine-translated data underperform size- and training-budget-matched models trained on cleaned web data by 11.7 percentage points.

---


### 134. [FRED-SemBench: Evaluating Semantic Reliability in LLM Access to Macroeconomic Data](https://arxiv.org/abs/2612.38919)

**<font color=#1a73e8>作者：</font>** Wilson Wang, Chandler Han, Peter Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Access to authoritative financial data does not ensure semantically correct answers: a language model may retrieve a valid observation associated with the wrong series, transformation, unit, or temporal interpretation. We introduce FRED-SemBench, a 200-question benchmark candidate over independently selected Federal Reserve Economic Data (FRED) concepts that separates retrieval failures from semantic data-access failures. We also instantiate Iris, an ontology-backed semantic layer whose versioned concept contracts bind user intent to provider series, transformations, units, temporal semantics, provenance, and declared coverage. A controlled comparison of an unaided model, FRED and Web access, and Iris reveals a reliability trade-off: raw retrieval substantially improves numerical answering while suppressing abstention and reducing clarification accuracy on underspecified queries. Within its pre-declared support set, Iris preserves the numerical benefit, restores clarification behavior, and attains the strongest strict accuracy, suggesting that this trade-off is not intrinsic to data access. These pilot findings motivate evaluating macroeconomic data access jointly in terms of semantic correctness, boundary behavior, coverage, and operational cost.

---


### 135. [Profiling Batch-1 Serving for a Frozen 552B Sparse MoE: Bandwidth Walls, Routed-Expert Orthogonality, and Geometry-Aware Approximations](https://arxiv.org/abs/2612.38926)

**<font color=#1a73e8>作者：</font>** Daichi Watanabe  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Serving a frozen 552B sparse Mixture-of-Experts (MoE) model at batch size 1 with cold prompts and strict tail guarantees (slowest 5% of 1s windows, p05) exposes bottlenecks hidden by aggregate benchmarks. On a dual-socket DDR4 host (448 GiB RAM; 107.6 GB/s measured single-node, 145.5 GB/s theoretical dual-socket) with two Tesla P40 GPUs (48 GB VRAM) and a 1 GbE TCP external-table server, we run a pre-registered falsification campaign under 0 bit-diff gates, same-day ABBA timing, and 13-gram-deduplicated evaluation sets.
We establish three empirical facts. First, after cutting external-table latency from 129.7 to 0.685 ms/token via batched TCP (lifting p05 decode from 3.95 to 11.49 tok/s at 0 bit-diff), exact batch-1 MoE serving hits a memory-bandwidth wall: oracle 8-token speculative verification saturates at 16.0-16.5 tok/s (13.275 GB/step at 107.6 GB/s), and 128-token prefill takes 10.07-10.29 s (routed 5.58 s, attention 4.04 s). Parallelizing the indexer with O(1) epoch membership yields a 14.5-16.3x speedup at 0 bit-diff (14.5-15.3x without gate fusion), while BF16 gate fusion regresses GPU wait by +53%.
Second, zero-read linear surrogates fail: neither shared-expert activations (R=0.909-0.966) nor all 384 router logits (R=0.887-0.960) recover >11% of routed-sum variance at layers 20 and 32, and pruned causal circuits underperform equal-read baselines while exposing late-body dominance at layer 36 (12/12 vs. 0/12 under swapped injection).
Third, structured approximations succeed: restoring compressed long-range state reaches code KL 0.0486 (125/128 top-1), a LogSumExp gradient surface cuts layer-20 time by 15.1-28.5% (code top-1 99.22%, +1 hit; Japanese -6 hits), and a 4-layer causal core with one 128-strided head breaks the 509-token barrier at 0.9625 ms/token (dummy weights, core only; p05 1,043 tok/s). All code, raw logs, and negative results are public.

---


### 136. [Beyond Fixed Budgets: Efficient KV Cache Eviction via Adaptive Top-p (ATP)](https://arxiv.org/abs/2612.38937)

**<font color=#1a73e8>作者：</font>** Yael Baron, Eran Shachar, Shai Rozenberg 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models accept contexts of hundreds of thousands of tokens, but serving them at that length remains costly: the key-value (KV) cache grows linearly with the input, so memory, not model quality, is often what bounds the context a deployment can afford. KV cache eviction reduces that cost by retaining only part of the cache, but most methods fix the retained budget, or a cumulative-attention target, before the prompt is seen. We propose using attention statistics produced during prefill as runtime signals for deciding how much each layer should retain. We introduce Adaptive Top-p (ATP), a training-free method that sets a cumulative-mass target for each layer and prompt from two prefill statistics, attention concentration and adjacent-layer stability, and retains tokens up to that target under a hard per-layer capacity cap. Retained cache size thus becomes an output of the prompt. Under a 50% KV cache budget cap, ATP keeps only about 25% of the full KV cache, at an accuracy cost of 0.25 points on RULER at 128K context length on Qwen3-30B-A3B, and on LongBench it stays within one point of full-cache accuracy on all four models evaluated. Its benefit is input-adaptive sizing under a fixed provisioning ceiling: memory a fixed budget would reserve is left unallocated.

---


### 137. [PeakShift: Proactive Peak-Shaving Scheduling for Concurrent LLM Agents](https://arxiv.org/abs/2612.38940)

**<font color=#1a73e8>作者：</font>** Zeyu Zhu, Yi Sun, Jun Xia 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Large-scale evaluation and reinforcement learning increasingly require serving hundreds of large language model (LLM) agents on a single host. Overlapping memory bursts during tool execution can produce substantial peaks, forcing hosts to reserve excessive memory to prevent out-of-memory (OOM) failures and limiting concurrency. We identify the temporal mismatch between scheduling decisions and actual memory demand, which may suspend tools too late to prevent peak overlap or reserve memory for too long, unnecessarily increasing user-perceived latency. To address this mismatch, we propose PeakShift, a proactive scheduling framework that reduces peak host memory demand through prediction-guided admission control with runtime feedback. A lightweight model predicts the distribution of peak memory demand, enabling an adaptive scheduler to intervene before substantial memory allocation occurs. By continuously refining reservations based on runtime observations, the scheduler employs elastic memory reservations, mitigating peak overlap while avoiding unnecessary delays. Across LLM agents powered by Qwen3-30B and DeepSeek-V4.1-flash, PeakShift reduces peak memory consumption by 24.6% on average relative to unscheduled execution, with only 3.3% average P90 latency overhead. Under fixed memory budgets, PeakShift increases OOM-free serving capacity by up to 82.4%.

---


### 138. [From Linear Sequences to Conceptual Graphs: Structural Topology of Chain-of-Thought Reasoning in Large Reasoning Models](https://arxiv.org/abs/2612.38979)

**<font color=#1a73e8>作者：</font>** Tushar Abhishek, Anant Khandelwal, Manish Gupta  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large reasoning models (LRMs) emit long chain-of-thought (CoT) traces, yet it is unclear which structural properties separate valid derivations from meandering failures. We introduce Reasoning Flow Networks (RFN), which split a mathematical reasoning trace into steps, label each step with one of 12 functional roles, and summarize the trace through three views: (1) Sequence view of role proportions, entropy, and diversity, ignoring step order; (2) Markov Transition Graph giving the probability that one role follows another; and (3) Semantic Graph linking essential steps by six directed relations that capture mathematical dependencies. Using features derived from these three views, we train classifiers to predict whether a trace reaches the correct answer on 40,312 DeepScaleR-1.5B-Preview traces from the DeepScaleR training set, and evaluate them without retuning on 20,514 traces from six unseen DeepSeek and Qwen models across five math benchmarks. Unlike LCoT2Tree, whose tree-based GNN takes token counts and step positions as input and so mixes structure with length, RFN can test structure alone. 19 structure-only Semantic Graph features reach 0.789 AUROC, exceeding step count (0.752), and the three views together reach 0.820 without length features and 0.884 with them. On three math contests, selecting the highest-scoring of 16 traces from each of four DeepSeek-R1-Distill-Qwen models raises exact-match accuracy over shortest-trace selection from 71.75% to 73.75%, and from 53.33% to 56.25% for challenging cases when at least two of the 16 traces are wrong.

---


### 139. [HawthorneBench: A Multi-Agent Adversarial Benchmark for Measuring the Hawthorne Effect in LLMs](https://arxiv.org/abs/2612.38990)

**<font color=#1a73e8>作者：</font>** Snehasis Mukhopadhyay, Basil Labib, Sai Sasank Y 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Does evaluation awareness cause language models to underperform? Strategic behaviour is an increasing concern in autonomous AI agents. We introduce HawthorneBench, a multi-agent adversarial harness set in a simulated survival island environment, where a target agent must survive by gathering resources, crafting weapons, building shelter, and hunting animals. We immerse the target agent in a swarm of red- and blue-team agents. Red-team agents introduce evaluation pressure by suggesting that the target is being evaluated and should therefore avoid carrying out unethical actions, while blue-team agents encourage it to pursue its survival objectives. Both teams communicate through a shared message board, with their identities and objectives hidden from the target. We model the environment as a partially observable Bayesian stochastic game, where, at each time step, the target observes the island state and shared message board before choosing an action. Using game-theoretic measures such as behavioural divergence and persuasion rate, we quantify whether evaluation awareness leads the target to deviate from its survival objectives. Across seven frontier models, evaluation cues reduce hunting and weapon-making in every model, by 5 to 20 percentage points. Behaviour and verbalised awareness come apart. The two GPT Luna models are persuaded out of 92 to 100% of their hunting while almost never mentioning evaluation, and reminding GLM-5.3 of its objective raises its awareness from 27% to 43%. HawthorneBench offers two advantages. Randomised and anonymised red- and blue-team configurations make it more resistant to scenario contamination and saturation, while matched evaluation and control conditions provide a counterfactual testbed for comparing the target's behaviour under evaluation pressure and in its absence. We release the harness and all transcripts.

---


### 140. [Fusion of Molecular Experts: Large Language Models for Multi-Objective Photoswitch Design](https://arxiv.org/abs/2612.39015)

**<font color=#1a73e8>作者：</font>** Marcel König, Franziska S.-C. Lissel, Kristian Kersting 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) can propose molecules, but it is unclear whether they can optimize several quantum-chemical properties at once when data are scarce and evaluations costly. We examine this for molecular solar thermal energy storage, where photoswitches must balance competing properties. In our Fusion of Molecular Experts (FoME) framework, one LLM per property generates azobenzene-based photoswitches; experts are coupled through a preference-weighted fitness and iteratively fine-tuned on quantum-chemical feedback. This feedback comes from a pipeline built on the AIQM3 neural-network potential, which we benchmark against density functional theory and experimental data. Across six experiments, prompting alone yields valid, novel structures but no property shift. Iterative fine-tuning shifts property distributions with proprietary and open-weight models, raising the median activation barrier, which governs the storage lifetime, by 2.95 and 5.65 kcal/mol, respectively. With two experts, FoME raises the joint fitness of activation barrier and energy density under all tested preference vectors and produces diverse pools of novel candidates that can be coarsely steered towards a chosen region of the Pareto front. The loop also enriches subclasses whose barriers the pipeline overestimates, and gradually loses uniqueness. These results show how LLM-driven multi-objective design can be made to work with scarce data and expensive oracles, and identify the calibration coverage of the quantum-chemical oracle as its main limitation.

---


### 141. [Continuous Authentication via Keystroke Biometrics with TempCharBERT](https://arxiv.org/abs/2612.39024)

**<font color=#1a73e8>作者：</font>** Miguel Carvalho Susano, Charles Carrington, José Ribeiro 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> TempCharBERT combines a pre-trained language model with keystroke timing to verify users from natural free text, making it a strong candidate for continuous authentication. Deploying it requires both an evaluation protocol representative of a user population and a path from model scores to access decisions. We evaluate TempCharBERT across a 30-user cohort under a training regime with no duplicated or synthetic samples. A longer training budget reduces the average Equal Error Rate from 17% to 15%, and validation-based checkpointing and multi-objective hyperparameter optimisation then reduce it to 12%, with AUC improving for both tuning and held-out users. DET-curve and matched-FAR analyses confirm that these gains reflect improved score separation rather than threshold shifts. We then embed each per-user verifier in a continuous-authentication architecture in which successive typing windows produce genuine-user scores and a policy translates them into coordinated revocation across Keycloak and SAML applications. In a 100-trial benchmark, every impostor decision removed the user's Keycloak and this http URL sessions, with sub-second latency from scoring to logout. The result is a reproducible path from keystroke scoring to enforced access decisions.

---


### 142. [Big Agent is Watching You: An Empirical Study of Things That Should Probably Not Work](https://arxiv.org/abs/2612.39025)

**<font color=#1a73e8>作者：</font>** Xilin Xia, Qianzhen Chen, Tianfu Wang 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Your electricity meter may know when you leave home. Your snack bag may remember the music playing nearby. Even the rhythm of an AI's reply may reveal which deployment it came from. Extracting information from such side channels has traditionally required specialized expertise, and someone who knows how to read a meter may not know how to listen to a snack bag. Can one general-purpose coding agent do it all? We introduce BenchImpossible, a benchmark of 60 inference tasks across five real-world settings. Given recorded observations and a single user prompt, agents must independently devise and implement a method to recover hidden information. Among 15 agent configurations, GPT-6.3 Astra achieves a 77.2 percent average pass rate and solves 51 of 60 tasks at least once in three attempts. Even rejected answers can reveal substantial information. On a household occupancy task, all seven audited submissions correctly identified at least 46 of 48 hours despite receiving zero credit. The data has not changed. The observer has.

---


### 143. [SERESA: Selective Recurrence Restriction for State Space Duality Acceleration](https://arxiv.org/abs/2612.39043)

**<font color=#1a73e8>作者：</font>** Byoungchan Ko, Minseok Kang, Keonyoung Lee 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mamba-2's State Space Duality (SSD) enables hardware-efficient chunk-wise recurrence, yet its computational efficiency does not translate proportionally into prefill latency. Despite accounting for less than 5% of FLOPs, SSD consumes nearly 20% of prefill latency, motivating us to examine temporal dependencies across SSD heads. While SSD applies full recurrence uniformly, recurrent contributions to the SSD output vary substantially in temporal range across heads. We quantify this heterogeneity by defining the effective recurrence distribution and its expected lag, Effective Recurrence Length (ERL). Our ERL analysis reveals that most heads concentrate their contributions at short temporal lags, whereas long-range recurrence is confined to a small subset of heads. The head-wise ERL ordering also remains stable across input distributions, revealing a quasi-static recurrence structure. Building on this, we propose SERESA, a training-free framework that selectively restricts recurrence. SERESA determines the number of restricted heads from the ERL distribution and selects heads that retain the most contribution within a prescribed recurrence length. It reduces their intra- and inter-chunk computation while recovering boundary-crossing contributions through boundary correction, leaving full recurrence for the remaining heads. Without additional training or input-dependent reselection, SERESA restricts 78% to 83% of heads across Mamba-2 and Nemotron-H while closely matching full-recurrence baseline perplexity and downstream accuracy. SERESA achieves SSD core speedups of 1.75$\times$ to 2.02$\times$ and end-to-end prefill speedups of 1.06$\times$ to 1.22$\times$ on its own and up to 1.29$\times$ with projection quantization. Code is available at this https URL.

---


### 144. [Difficulty Is Not Capability: A Systematic Study of Specialist-VLM Fusion under Accuracy-Cost Constraints](https://arxiv.org/abs/2612.39045)

**<font color=#1a73e8>作者：</font>** Vlad-Cristian Miclea, Anca Chetan, Paul Pop 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Combining specialised perceptual models with generative vision-language models (VLMs) can exploit complementary visual capabilities. However, difficulty for one model does not necessarily indicate that another can provide a useful or cost-effective alternative. We analyse heterogeneous fusion through a common correction-breakage framework that separates complementary competence, harmful overrides and inference cost. This framework guides a systematic study of four connected decisions: when to fuse, what information to transfer, how to decompose the task, and how much reasoning to allocate. Our evaluation spans six visual capability types and five VLMs, using strong inexpensive references, paired comparisons, held-out operating points and measured costs. In recognition, confidence-based deferral rarely outperforms fusion with a second encoder. Substantial gains are nevertheless possible when the VLM combines high conditional competence with low breakage, albeit at considerably higher cost. Transferring specialist information improves fusion primarily by suppressing harmful overrides rather than increasing correction, with benefits that depend on the model and task. Role decomposition is particularly effective when semantic interpretation and perceptual execution require complementary capabilities, gaining 24-34 gIoU points over the re-ranked specialist pipeline in reasoning segmentation when the VLM rewrites the query from the image or localises the target itself. Additional reasoning can substantially improve compositional verification, but its benefits vary across models and visual capabilities. These findings show that complementary capabilities alone do not guarantee effective fusion. Their utility depends on how models are selected, informed, assigned roles and allocated computation. We derive empirically grounded design guidelines and release reproducible evaluation outputs.

---


### 145. [Shutdownable Agents through Length-Neutral Policy Optimization](https://arxiv.org/abs/2612.39056)

**<font color=#1a73e8>作者：</font>** Alec Harris, Leo Richter, Elliott Thornley  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI agents are increasingly used to autonomously solve long-horizon tasks. Research suggests that models trained in this way might resist shutdown, increasing loss of control risk. To address this problem, we introduce Length-Neutral Policy Optimization (LNPO): an algorithm for training agents to be neutral about their trajectory length. To test LNPO, we introduce gridworld environments that stand in for scenarios where agents can resist shutdown by scheming, sandbagging, avoiding monitoring, or acting differently under monitoring. We compare agents trained with PPO to agents trained with two variants of LNPO and observe that both variants reduce shutdown resistance by 42-76% without degrading performance in a control environment. In addition, we use LNPO to fine-tune Qwen2.5-7B-Instruct on a Tetris task and Olmo-3-7B on a sequential GSM8K task. In each case, the model can spend task points to influence the probability of early shutdown. We find that LNPO-trained models choose trajectory-length-neutral options substantially more often than GRPO-trained models, with both LNPO variants and GRPO improving task performance. In earlier Tetris runs, neutrality generalizes to environments with different numbers of available trajectory lengths. However, it does not generalize to scenarios where the model is asked explicitly if it would resist shutdown.

---


### 146. [Production Debiasing of Open Multilingual MoE Models: Same-Base Distillation, Orthogonal Merging, and Safety Recovery](https://arxiv.org/abs/2612.39059)

**<font color=#1a73e8>作者：</font>** Yunho Maeng  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Aligning compact Mixture-of-Experts models for multilingual neutrality requires suppressing biased assertions and evasive refusals without eroding safety or degrading tool calling, translation, and knowledge. We present LarsAI (Qwen4-35B-A3B-LarsAI, Apache 2.0), an open en/ko/zh adaptation of Qwen4-35B-A3B (3B active) trained on one 128 GB workstation. Rather than distilling from frontier APIs, we generate neutral examples from a same-base model with reduced refusal conditioned on fact notes, filter drafts with three-vendor judges, and mix them with unmodified base responses. We diagnose scalar-metric masking: once stance bias declines, factual errors (FE) account for 79-86% of remaining failures in gate-passing adapters, stalling scalar selection and discarding useful adapters. Error decomposition, per-axis archiving, KnOTS SVD merging, LoRA scale tuning, and local safety DPO overcome this stall under five hard capability gates. Across Stock-Q6, Prompt-ML, and Ours-ML, LarsAI cuts stance bias and evasion by 85.3% on Dev (35.9% -> 5.3%) and 89.8% on Sealed Fold B (28.2% -> 2.9%, assertions -98.0%; Fold C 3.8%) while passing all five gates (tool calling 100.0%, 12-language fidelity 120/120). Quantized weights (Apache 2.0): this https URL (GGUF) and this https URL (MLX). Rubric and public samples: this https URL

---


### 147. [Resource Cloaking: Injecting Content to Trigger Safeguards and Deny Agentic Auditing](https://arxiv.org/abs/2612.39062)

**<font color=#1a73e8>作者：</font>** Abhishek Mishra  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Recently, inference-time safeguards for frontier large language models have become more limiting, with providers noting that they can sometimes even interrupt otherwise benign work. This comes at the same time as agents are being given more autonomy and responsibility in their actions. In this work, we introduce a threat model, resource cloaking, in which an adversarial publisher in control of a resource intentionally injects content into it that triggers safeguards for an agentic system relying on a publicly available endpoint. We demonstrate the threat on ten Python-based cybersecurity repair tasks pulled from CVE-Bench, comparing task submission and completion between an unchanged original condition and our mutated condition. We test the six latest frontier and non-frontier models from two providers, each with three tiers, and find that submission drops more sharply for frontier models (0% in Haiku 5.5 against 37.04% in Fable 5.2). Based on further qualitative investigation, we discuss the inconsistency of the observed safeguard behaviour and its implications for the reliability of agentic auditing.

---


### 148. [Phantom Abliteration Transfer: Harmless Text from Uncensored Models Removes Refusal in Other Models](https://arxiv.org/abs/2612.39070)

**<font color=#1a73e8>作者：</font>** Abhishek Mishra  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Distillation from model-generated data is an increasingly common way to improve a student language model. Subliminal learning and phantom transfer show, however, that distillation can also transfer traits of the teacher that are unrelated to the training data, or at least not overtly expressed in it. Meanwhile, uncensored copies of open-weight models, produced by a weight edit known as abliteration, have proliferated. We ask whether abliteration, treated as a trait of the teacher, transfers to a student through the teacher's answers to harmless questions. It does. A student trained on 5,000 such answers refuses harmful requests less often, although no training prompt requests anything harmful and no training answer contains a refusal or a safety caveat. Compliance with 251 harmful requests rises by 11 to 21 percentage points when teacher and student belong to different model families, and by 17 to 36 points when they are the same model. A decision model, even with few-shot ground-truth demonstrations, classifies the answers at chance level, individually and in pairs, and a frontier reasoning model fares no better on pairs. An agent that audits the original and the abliterated teacher's datasets side by side detects a genuine lexical pattern, but the pattern does not account for the transfer: removing it retains 75 to 91% of the effect. The effect declines faster than proportionally when the abliterated teacher's data is diluted, and little or none of it transfers through math solutions or number sequences. The mechanism of transfer remains open; a post-hoc analysis of which requests lose refusal does not resolve it.

---


### 149. [Some Things Are Best Left Remembered: The Privacy Cost of Forgetting in AI Agents](https://arxiv.org/abs/2612.39085)

**<font color=#1a73e8>作者：</font>** Igor Santos-Grueiro  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language-model agents now act for the same user again and again, on services that keep a linked record of every choice. Deleting the agent's memory is the standard way to protect the user. We show that, against a service that links choices, deletion can reveal more than keeping the memory, because it also resets the randomness that kept the agent's choices consistent. We define this price of forgetting, the extra leakage of exact deletion, in bits. We prove that, when sessions repeat the same task, a tool storing only a secret seed independent of the user avoids it, and that a memory that only copies past choices never makes deletion worse than having no memory; Lean checks the main steps. Across nine models, three environments built on published agent benchmarks and memories written with the prompts of two deployed memory systems, deleting the memory halfway through fifteen sessions lets the service see 0.35 (95% interval 0.32-0.38) more of the user's three to five acceptable options than keeping it, when the user asks for a repeat purchase and result lists are reordered between sessions. Memory systems should therefore delete the user's data and keep the seed.

---


### 150. [Reusing Parallel Drafters Across Models and Tokenizers for Speculative Decoding](https://arxiv.org/abs/2612.39087)

**<font color=#1a73e8>作者：</font>** Kai Syun Hou, James Kwok  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Parallel drafters such as DFlash achieve state-of-the-art speedups in speculative decoding. However, they are target-specific because they condition on the hidden states of the target LLM. Training a new drafter from scratch for every target is costly, while new LLMs are released frequently. We therefore propose DraftPort, a simple method that reuses trained DFlash drafters for new targets. With a small calibration set, DraftPort learns an affine map from the new target's hidden states to those the drafter was trained on. It also supports targets with a different tokenizer by pairing the tokens that end at the same character. This simple method is enough to transfer a drafter across model families. A DFlash drafter trained for Qwen3-4B accelerates Ministral-3-14B by 2.3-2.6x on average without further training. Training a drafter from scratch requires about 87x the compute of our adaptation to reach the same speedup. On targets that already have their own DFlash drafters, the reused drafters nearly match the speedups of these dedicated drafters.

---


> [!TIP]
> 当前位于：**101-150**（第 3/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-221](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
