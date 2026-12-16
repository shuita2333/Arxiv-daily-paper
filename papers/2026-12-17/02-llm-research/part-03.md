# 🧠 大模型相关研究 | 2026年12月17日

> 本类共 **264** 篇论文：已确认 **236** 篇，待复核 **28** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-264](./part-06.md)

---

### 101. [GeoCooker: Gain-Aware Recipe Search for Remote Sensing Vision Models](https://arxiv.org/abs/2612.23801)

**<font color=#1a73e8>作者：</font>** Jin Bai, Bingxian Wu, Zhounan Yu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Improving Earth observation (EO) vision models requires deciding which model changes to test under a limited training budget. Aggregate scores can obscure failures specific to object scale, orientation, or observation conditions. We introduce GeoCooker, a framework for autonomous EO model development that searches over executable model recipes. An LLM-based Researcher uses EO diagnostics and research knowledge to propose targeted changes and predict their effects. A Critic reviews each proposal, and an independent scoring step assigns initial exploration priorities. Our gain-aware Monte Carlo tree search, EO-UCT, estimates branch values from model-quality gains measured through training and evaluation. It updates exploration priorities by comparing predicted effects with observed changes in EO diagnostics. EO-UCT revisits earlier model states and retains the best model evaluated within budget. GeoCooker improves average precision (AP$_{50:95}$) on HRSC2016 by 4.94 percentage points and mean AP (mAP$_{50:95}$) on DOTA-v2.0 by 3.76 percentage points. On HRSC2016, GeoCooker uses 79% fewer NPU-hours than Greedy LLM to reach the same development AP threshold. GeoCooker also improves instance and semantic segmentation on iSAID-512.

---


### 102. [Advise, Execute, Verify: Pairing Industrial Agents with Exact Solvers Under Drift](https://arxiv.org/abs/2612.23805)

**<font color=#1a73e8>作者：</font>** Shivraj S. Bhatti, Harshal Nahane  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Unlike software engineering, where code is ground truth and retries are free, industrial agents operate over long horizons where enterprise records silently drift out of sync with physical reality. We study how to pair an LLM agent with an exact optimization solver in a simulated aerospace certification plant where approvals lapse, labs drift, and parts share test articles. Offering the solver as an advisory tool while the agent keeps execution yields no gain over the unassisted model. Inverting control, so the agent states what it believes the records say and hands execution to the solver, raises mean performance by 16.0 points (58.5 to 74.5 out of 100), quintuples 3-run reliability (all three runs reach 70 on 10 of 24 episodes, against 2), and points the same way in two open-weight model families (+17.2 and +5.2). Counterfactual replays show that disciplined pre-reuse testing (+29.6 points) drives more of this gain than exact scheduling (+11.8). Checking the agent's stated facts against live tables before execution (flagging mismatches without giving answers) makes the model use the solver on every run (+12.6 points over paired unassisted runs). Finally, when records change mid-horizon after hand-off, only interruptible execution (halting and returning control when records drift) clearly beats the unassisted model (+29.0 points on disrupted cases). Across this plant and a second automotive sourcing pilot, reliability depends on how work and authority are split: letting the agent interpret messy records, letting deterministic software execute and verify, and returning control the moment reality shifts.

---


### 103. [AdaELF: Adaptive Sampling for Efficient Embedded Language Flows via Convergence-Aware Early Stopping and $\hat{x}_0$-Decoding](https://arxiv.org/abs/2612.23806)

**<font color=#1a73e8>作者：</font>** Fei Zuo, Yizhou Huang, Kezhi Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Embedded Language Flows (ELF) achieve state-of-the-art quality among diffusion-based text generators, yet require 32-64 iterative denoising steps per sample, a 32-64$\times$ overhead over single-pass models that severely limits deployment in latency-sensitive applications. Existing diffusion acceleration methods cannot be applied to ELF: discrete-diffusion early stopping relies on per-token confidence that is absent in continuous embedding space, while image-diffusion schedulers operate on pixel-space metrics that do not correspond to text quality. In this work, we observe that under ELF's x-prediction parameterization, the clean embedding estimate $\hat{x}_0^{(t)}$ converges well before the sampling trajectory completes, and that decoding from this early estimate yields equal or superior quality to the trajectory endpoint. Exploiting this property, we propose AdaELF, a training-free adaptive sampling method that monitors embedding drift (the L2 change between consecutive $\hat{x}_0$ predictions) to determine per-sample stopping points with negligible overhead. AdaELF reduces neural function evaluations (NFE) by 79% on WMT14 De-En (64$\to$13.2 steps) at 30.8 BLEU with 3.9$\times$ wall-clock speedup, 85% on XSum with 4.2$\times$ speedup, and 66% on OpenWebText with 3.0$\times$ speedup while improving perplexity from 23.4 to 21.0 (distinct-2 from 0.485 to 0.327). Preliminary experiments on Diffusion-LM show that the early $\hat{x}_0$ convergence phenomenon extends beyond ELF, suggesting broader applicability to continuous embedding-space language models.

---


### 104. [From Manuals to Worlds: Synthesizing Executable Enterprise Environments for LLM Agents](https://arxiv.org/abs/2612.23819)

**<font color=#1a73e8>作者：</font>** Harsh Vishwakarma, KN Ajay Shastri, Pranoy Panda 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Enterprise applications are often closed source, leaving their internal business logic inaccessible. This creates a challenge for LLM-based agents which must learn to interact with them to perform application-specific tasks. Learning directly on live enterprise applications requires repeated trial-and-error that is generally restricted, while training on generic synthesized environments may not transfer to a specific application: in our experiments, it raises Qwen3-8B's execution accuracy only from 0.31 to 0.34. Fortunately, information describing enterprise dynamics often already exists in user manuals, which describe the application's workflows, i.e., the ordered sequences of user actions required to complete a task (e.g., submitting and approving a leave request). The challenge is converting these natural language descriptions and app screenshots, spread across many pages, into a form agents can both consult and interact with. We introduce Enterprise Emulation System (EES), a framework that reconstructs enterprise dynamics from user manuals into a simulated replica of the actual environment. EES produces a System Functional Graph (SFG), which links each documented workflow to the API operations and data entities that realize it, and an executable environment, a runnable application with a seeded database whose APIs are exposed as agent-callable tools. We evaluate EES in a controlled setting on publicly documented EnterpriseArena applications, where EES has no access to the underlying implementations. We measure execution accuracy, the fraction of tasks an agent completes correctly, as judged against ground-truth trajectories. For Qwen3-8B, providing the relevant parts of the SFG as context at inference improves execution accuracy from 0.31 to 0.34 (10% relative), while training on the EES executable environment followed by SFG-guided inference raises it to 0.47 (52% over base).

---


### 105. [Contention Leakage Behind Cache-Aware LLM Routers](https://arxiv.org/abs/2612.23842)

**<font color=#1a73e8>作者：</font>** Mahdi Alizadeh, Mohammadali Khodabandehlou, Amirmahdi Namjoo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large LLM inference clusters use routers to distribute requests and steer them to replicas that can reuse cached prefixes. These placement decisions affect tenant isolation because requests can contend on a shared replica even when salts separate their cached state. We present RouteLeak, a framework that separately tests salt forwarding, replica placement, and timing leakage. Across five open-source routers, cache salting reduced cache-hit identification to near chance. Contention still revealed victim activity behind three routers that matched on text alone. In a controlled comparison, a namespace-aware routing key reduced identification of the victim's prefix from 100\% to 12\% (10\% guessing). Our tests found implementation bugs, including dropped chat salts and missing fields in routing keys.

---


### 106. [Hinge: Learning Efficient Long-Horizon Software Agents from Compaction Boundaries](https://arxiv.org/abs/2612.23859)

**<font color=#1a73e8>作者：</font>** Chenghao Sun, Cheng Fu, Yongbin Li 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-horizon software engineering agents rely on context compaction to continue beyond a bounded context. However, sparse terminal rewards conflate pre-compaction history with subsequent decisions, making outcome and efficiency credit difficult to localize. Existing critic-based and trajectory-level approaches either estimate long-range credit indirectly or assign the same coarse signal across decisions with different effects. We introduce Hinge, which treats compaction boundaries as natural comparison points. By sampling alternative continuations from a shared pre-compaction history, Hinge distinguishes credit for the accumulated history from credit for subsequent decisions and localizes efficiency feedback to the behavior being compared. With Qwen3.5-9B and a 64k working context, Hinge achieves success rates of 37.66%, 52.40%, and 36.80% on SWE-rebench, SWE-bench Verified, and SWE-bench Multilingual, respectively, outperforming CompactionRL (PPO) and GRPO across all three benchmarks. On tasks solved by both Hinge and GRPO, Hinge further uses 30.7-39.1% fewer environment actions and 7.6-21.7% fewer generated tokens.

---


### 107. [MDTBench: Benchmarking Large Vision-Language Models for Multidisciplinary Team Decision-Making Capabilities](https://arxiv.org/abs/2612.23860)

**<font color=#1a73e8>作者：</font>** Pengyu Wang, Nguyen Anh Thu Tran, Paulo Valencia 等 21 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multidisciplinary team (MDT) meetings bring specialists together to plan care for patients with complex conditions. How well large vision-language models (LVLMs) can support this collaboration remains unclear. We introduce MDTBench, a multimodal benchmark for evaluating specialist selection, role-specific contributions and documentation of MDT decisions. Using GPT-5, we reconstructed MDT transcripts from text and images in 5,275 open-access case reports. The transcripts span 245 specialist roles and 92,489 discussion turns. Eight clinicians independently assessed 20 randomly selected transcripts for fidelity to source reports, role attribution, temporal and causal consistency, and discussion style. We evaluated 11 LVLMs on 702 cases for specialist selection and documentation and on 214 cases for role-specific contributions. Models frequently omitted specialists listed in the reconstructed teams. Their contributions did not consistently reflect their assigned roles, and their records often omitted follow-up arrangements and contingency plans. These findings highlight distinct gaps in how LVLMs identify relevant expertise, contribute to discussions and preserve clinical decisions.

---


### 108. [HMR-GPT: Agentic Human Motion Refinement from Monocular Videos](https://arxiv.org/abs/2612.23863)

**<font color=#1a73e8>作者：</font>** Jiachen Zeng, Jingcheng Zheng, Linxin Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A monocular human mesh estimate can match the image while drifting in world space. Occlusion and moving supports further complicate the choice of which motion parameters to correct. We present HMR-GPT, a multimodal agent that refines predictions from existing estimators. The agent compares video evidence with the reconstructed motion, identifies the affected joints or root parameters, and selects a separate time interval for each discrepancy. It then invokes geometric solvers and replays candidate motions against the video to verify edits and preserve reliable components. Across TRAM, GVHMR, and GravHMR on EMDB-2 and RICH with ground-truth or estimated camera intrinsics, HMR-GPT reduces world-space joint error, root trajectory error, and jitter by 26.8%, 32.1%, and 67.0% on average. It also improves local pose accuracy on 3DPW-PC and 3DPW-OC and reduces root trajectory error and jitter on the EMDB-2 and RICH occlusion subsets.

---


### 109. [Warnan: Large-Scale Nepali Language Adaptation through Continual Pretraining and Instruction Tuning](https://arxiv.org/abs/2612.23864)

**<font color=#1a73e8>作者：</font>** Sagar Giri, Haitz Sáez de Ocáriz Borde, Saksham Sapkota 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Despite their multilingual capabilities, large language models (LLMs) continue to underperform on low-resource languages such as Nepali, which is spoken by over 30 million people. In this work, we investigate the effectiveness of large-scale parameter-efficient continual pretraining (CPT) for low-resource language adaptation. We introduce Warnan, a family of Nepali-adapted LLMs comprising Warnan-Lite (12B) and Warnan-Large (31B). We construct a deduplicated corpus of 12.14B Nepali tokens and select Gemma 4 as our base model family following a comparative tokenizer analysis. We perform LoRA-based CPT followed by supervised instruction tuning on 120K samples spanning question answering, summarization, and English-to-Nepali translation. At both model scales, CPT reduces held-out Nepali bits-per-byte by approximately 31%, improves Nepali Global-MMLU accuracy by 2.3 percentage points and NeCCo accuracy by 2.5-3.5 percentage points, while reducing English MMLU accuracy by less than one percentage point. Both instruction-tuned models outperform their official Gemma 4 counterparts in chrF++ and LLM-based evaluation scores across all three tasks. Controlled ablations establish the contribution of CPT to downstream performance and characterize the effect of LoRA rank. A human preference study involving 20 native Nepali speakers further supports these findings, with Warnan-Large preferred in 418 of 600 judgments across 30 questions. Finally, FP8 and INT4 quantization reduce checkpoint size by up to 3.3x with limited degradation in downstream performance. Our results demonstrate the effectiveness of large-scale parameter-efficient continual pretraining for improving low-resource language capabilities while largely preserving existing English knowledge as measured by MMLU.

---


### 110. [jina-decision-v1: Efficient Decisions from a Token the Language Model Never Generates](https://arxiv.org/abs/2612.23866)

**<font color=#1a73e8>作者：</font>** Antonis Krasakis, Emilia Garcia Casademont, Feng Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Software often needs a closed decision inside its control flow, such as which team receives a ticket or whether an agent may run a tool call. We present jina-decision-v1, which takes a text state and one or more closed questions and returns a distribution over the answers each question offers. It adapts Gemma 4 26B-A4B, a mixture-of-experts model with 25.2B parameters and 3.8B active per token. Answer markers come from a separate embedding table, and a 267-row head scores them from the final prompt state, so no answer is generated. We train three low-rank fine-tunes with nested parameter targets on one mixture of general and security decisions and average them. We also assemble a security benchmark of 14 tasks over agent guardrails, policy and refusal, and security reasoning and triage, from 30 open-licence source repositories. jina-decision-v1 scores 82.3 on this benchmark, 7.9 points above the best external system, and 69.81 on the public text Decision Index 0.3, the highest among the systems we compare. The weights are released at this https URL under CC BY-NC 4.0.

---


### 111. [Graph-Looped Transformer](https://arxiv.org/abs/2612.23876)

**<font color=#1a73e8>作者：</font>** Michael K. Chen, Samip Dahal, Akshay Vegesna  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The existing LM training stack, spanning model architectures, training algorithms, and scaling laws, assumes compute-optimality as the north star. However, we are approaching a data-constrained, compute-abundant regime in language model training. We posit that compute-optimal model designs are not necessarily the most ideal ones in the data-optimal regime. Inspired by prior works on improving residual connections and incorporating looping (or recurrent-depth), we propose Graph-Looped Transformers. Instead of stacking decoder blocks in a line, GLT arranges them in a complete graph: every block has a learned residual connection to every block, including itself. The same blocks and connections are reused for several cycles. On a fixed token budget and a matched parameter cap, GLT lowers validation loss at every size, by about 0.14 to 0.16 nats, and a 180M GLT scores below the 1.11B sequential baseline and below the recurrent-depth baseline at every size. These results suggest that an architecture suited to the data-optimal regime need not resemble the existing compute-optimal one. We present GLT as one such design, and as a reason to keep searching the space of possible architectures.

---


### 112. [Same Answer, Different Lesson: Defending On-Policy Distillation via Signal Decoupling](https://arxiv.org/abs/2612.23878)

**<font color=#1a73e8>作者：</font>** Yufan Zhou, Suyun Zhao, Hong Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> On-policy distillation (OPD) poses a growing threat to proprietary large language models (LLMs), as a student can efficiently imitate the teacher under per-token supervision on its own trajectories. Yet existing anti-distillation defenses target teacher outputs, leaving OPD's student-conditioned supervision underexplored. In this work, we address OPD protection in two components: First, we formulate OPD protection as a constrained adversarial optimization problem that decouples the teacher's prediction decision from the supervision signal exposed to the student, allowing the latter to be weakened while preserving the former. Second, we propose Selective Asymmetric Supervision Reshaping (SASR) to realize this objective at the OPD scoring interface. SASR consists of two key designs: 1) selective intervention, which focuses protection on positions with large teacher-student disagreement, 2) asymmetric reshaping, which modifies supervision according to the direction of the teacher-student gap. A decision-preserving projection further constrains the reshaped distribution to retain the teacher decision while controlling supervision distortion. Experiments across different teacher--student capacity settings and multiple OPD variants show that SASR consistently suppresses student performance, reducing accuracy by up to $7.26$ percentage points compared with the evaluated state-of-the-art defense. To our knowledge, SASR is the first defense to explicitly target student-conditioned supervision in OPD, addressing a previously underexplored protection surface.

---


### 113. [Tacit: Learning to Learn from a Poor Gradient for Forward-Only Document Internalization](https://arxiv.org/abs/2612.23880)

**<font color=#1a73e8>作者：</font>** Zhiyuan Gu, Xinxin Hu, Zehan Chen 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Document internalization compiles a document into the weights of a language model, so that the model can answer later questions about the document without retaining the source text or its key-value cache. Existing approaches, however, face a trade-off between iterative feedback and deployment cost, since test-time backpropagation requires activation memory that grows with document length, while one-shot hypernetworks lack iterative error feedback, rely on very large training corpora, and often grow the adapter with document length. In light of recent progress in forward-only learning, we propose Tacit, a meta-trained compiler that streams documents of arbitrary length into a fixed-rank adapter over multiple forward passes. Tacit updates the adapter with a closed-form residual pseudo-gradient, which aligns poorly with the exact gradient in early layers, and we find that plugging this signal into an exact-gradient learner degrades accuracy, while meta-training under the same signal adapts the memory coordinates and step sizes and recovers most of the gap. On a 2B host model, Tacit stores a constant 15.3 MB state per document and keeps peak compilation memory at 7.8 GiB up to 60K tokens, where standard backpropagation runs out of memory at 4K tokens, and it runs more than twice as fast as chunked checkpointed backpropagation while using less memory. Trained on a fraction of the corpora of prior hypernetworks, Tacit achieves higher document binding than these hypernetworks across in-domain, long-document, and cross-domain benchmarks, succeeds where a hypernetwork trained on the same data collapses, and transfers across model families to an 8B host, where it needs less than a third of the peak memory of a hypernetwork at 60K tokens.

---


### 114. [Initializing Kolmogorov-Arnold Networks by Weight-Space Programming](https://arxiv.org/abs/2612.23884)

**<font color=#1a73e8>作者：</font>** Tomoyasu Shimada, Shogo Sato, Kazuhiko Murasaki 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Kolmogorov-Arnold Networks (KANs) learn a univariate function on every edge, and where their training ends depends strongly on where it starts. Rigas et al.\ showed this dependence and improved training by choosing the scale of the initial weights, which they linked to a well-conditioned neural tangent kernel (NTK). A scale, however, carries no information about the target, so every random start must still find the univariate pieces the target is made of. We instead initialize KANs by weight-space programming (WSP): a large language model (LLM) sees 40 samples of the target and writes all KAN weights in one reply, without tools or gradients, and standard training starts from these weights. In exploratory experiments on 57 random compositions generated for this study, with 100 training points, WSP initialization makes KAN training more reliable. Under L-BFGS, 2\% of written runs end above half the error of a constant predictor, against 10\% from the \texttt{pykan} default and 13--27\% from our reimplementation of the schemes of Rigas et al., and a single written start ends at 1.09$\times$ the error of the best of ten random restarts (95\% CI [0.74, 1.61]), so neither is clearly better. Under Adam, the optimizer Rigas et al.\ used, it beats that best of ten (0.36$\times$). KANs are also easier to write than MLPs: in a pre-registered contrast at equal parameter count and equal structural information, written KANs have 0.71$\times$ the error of written MLPs before training; after training, both with L-BFGS, WSP-initialized KANs have 0.11$\times$ the error of WSP-initialized MLPs (exploratory).

---


### 115. [Hierarchy-Guided Query Learning with Localization-Aware Selection for Open-Vocabulary Object Detection](https://arxiv.org/abs/2612.23887)

**<font color=#1a73e8>作者：</font>** Jingzhou Chen, Dexin Chen, Puxin Feng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-vocabulary object detection (OVD) detects objects of arbitrary categories specified by text, including novel categories without box annotations. Since users query objects at different semantic levels, e.g., ''truck'' or ''dump truck,'' recent studies have introduced category hierarchies into OVD. However, their detectors still treat categories as unrelated labels. Two issues remain: (1) object queries are not explicitly taught how a category relates to its parent, so parent knowledge learned from base categories is not passed on to novel children; and (2) even a correct category score does not indicate how accurately a box covers the object, while existing remedies treat every unannotated region as background and thus suppress novel objects. To address these issues, we propose hierarchy-guided query learning (HQL) with localization-aware selection (LAS) for Transformer-based OVD. HQL supervises object queries at both the parent and child levels and modulates each child score by its parent score with a learnable exponent. It further fuses detector scores with region-level scores from a frozen vision--language model. LAS predicts a class-agnostic IoU supervised only on queries that overlap annotated objects, without treating the remaining regions as background, and combines it with category scores to select encoder queries and rank final detections. On two hierarchically annotated datasets, our method achieves the best overall balance between base and novel categories at both semantic levels among the compared two-stage, Transformer-based, and hierarchy-aware methods.

---


### 116. [Rebase, Don't Re-Anchor: Exact Route Reuse for Long-Context Decoding without Full Rescoring](https://arxiv.org/abs/2612.23896)

**<font color=#1a73e8>作者：</font>** Chenyu Hu, Ziming Qian, Yuhang Cao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Sparse attention can reuse a decoding route across steps and prove it exact: chunk keys are frozen, so each omitted chunk's score is bounded by a line in the query's drift from an anchor. As the query moves, the bounds loosen, and the standard remedy rescores every chunk at a new anchor. We present Rebase, which never does. Bounds are attached to a few reference queries, and when a reference retires its bounds are rebased onto a newer one by the triangle inequality, without rescoring. Each step rescores only the chunks whose bound can reach the route's threshold within a lookahead, so the work follows how close chunks are to entering the route. Routes remain exactly those of scoring every chunk. We prove that rebased bounds stay valid and bound how often a chunk is rescored by its score gap, its norm, and the references' total drift. On Llama-3.1-8B-Instruct at 128K tokens, Rebase scores 72 of 2,048 chunks per step, against 174 for the best re-anchoring interval, with no full sweeps; it makes routing 9.6$\times$ faster than full scoring and decoding 1.48$\times$ faster, with unchanged task scores, and its scored share falls to 2.1% at 256K tokens.

---


### 117. [Certify with Cheap Keys, Attend with Exact Ones: Shadow-Key Mass Certificates for Sparse Attention](https://arxiv.org/abs/2612.23910)

**<font color=#1a73e8>作者：</font>** Junjie Luo, Zixuan Gao, Wenhao Tang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Sparse attention can certify the attention mass each query keeps by bounding the mass of the keys it skips, but bounds from a summary of many keys count every key at the summary's largest possible score, so certifying forces the exact computation of most keys. We present Penumbra, which bounds skipped keys with shadow keys: 4-bit copies of every key with a stored error norm, giving each skipped key a score interval as wide as its quantization error. A branch-and-bound search over a tree of semantic chunks can split a node, sharpen it by scoring its keys at low precision, or select a tile for exact attention, and the certificate is deterministic and per row. We prove that shadow bounds are sound and tighten with each extra bit, and that every move keeps the certificate monotone. On Llama-3.1-8B-Instruct at $\tau=0.90$, Penumbra computes 31.8% of attention exactly, against 72.6% for tree bounds alone, and speeds up prefill 2.02$\times$, against 1.83$\times$ for DHSA at matched cost, with better quality than DHSA on every benchmark. Decoding from an offloaded 128K-token cache, it keeps shadow keys on the GPU and generates 9.2 tokens/s, against 8.1 for ShadowKV, with 29% less PCIe traffic.

---


### 118. [SpeCo: Unifying Draft Model Training for Speculative Decoding](https://arxiv.org/abs/2612.23918)

**<font color=#1a73e8>作者：</font>** Peixiang Tan, Shuang Li, Runping Chen 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Speculative decoding accelerates large language model (LLM) inference and rollout-intensive workflows such as reinforcement learning (RL). However, newly released target models require standalone drafter training, while policy updates during RL may rapidly degrade fixed drafters. We introduce SpeCo, a unified framework supporting both standalone pre-training and online co-training alongside iteratively updated RL policies. For standalone training, SpeCo decouples target feature generation from drafter optimization via asynchronous execution and reference-based delivery. For online co-training, SpeCo reuses rollout responses and captures target features during existing old-policy computations, eliminating redundant forward passes. Furthermore, acceptance-guided control and coordinated weight publication minimize adaptation overhead across synchronous and asynchronous RL, while Bubble Time overlaps drafter updates with rollout idle windows. By reusing RL computation and hiding adaptation overhead, SpeCo accelerates RL training while producing an optimized drafter on the fly. Experiments with Qwen3-8B demonstrate that SpeCo achieves rollout and end-to-end training-step speedups of $2.80\times$ and $1.50\times$ on GPUs, and $2.68\times$ and $1.58\times$ on NPUs, respectively, including all online adaptation costs. In standalone training, SpeCo matches mainstream acceptance lengths across two hardware platforms and five datasets, while timing measurements further exhibit modestly lower training step latency and reduced data waiting overhead. Code is released at this https URL.

---


### 119. [Compute, Commit, Retrieve: How Recurrent Computation Reaches Attention Memory in Hybrid Language Models](https://arxiv.org/abs/2612.23920)

**<font color=#1a73e8>作者：</font>** Yihao Liang, Niraj K. Jha  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Hybrid language models interleave recurrent and attention layers, writing a fixed-size recurrent state and a key-value (KV) cache in sequence. On exact retrieval across four hybrid models, swapping the final state flips none of the answers. However, replacing recurrent-block contributions during prefill flips all of them. A query-time swap measures only what the final state holds; it misses what earlier recurrence already wrote into the KV cache. These results support a compute-commit-retrieve pathway: Recurrent blocks compute, attention layers commit to the KV cache, and the query retrieves. We trace this pathway by replacing recurrent-block contributions during prefill with counterfactual ones, recomputing (KV*, S*), and keeping only one modified memory before the query. Keeping only KV* preserves 70-93% of the prefill shift in answer margin, whereas keeping only S* flips no answer. On exact retrieval, this KV-carried shift lies mainly at the evidence token, inside the value vectors of a few deep attention KV heads. Under competing facts, entity-label bindings lie at each name, or at the next token in the Mamba-2 model, and resolve at read time. The same pathway extends to 8k-token contexts and complete generated outputs across SQuAD, reasoning, dialogue, and biographies. Overwriting only the KV entries of an edited SQuAD name and its next token recovers 84-93% of edited answers while recomputing four tokens instead of about 100. Evaluating a memory in a multi-memory model, therefore, requires tracing what it writes during prefill, not only what it holds at query time.

---


### 120. [RuleZero: Rule-First Self-Play for Visual Reasoning](https://arxiv.org/abs/2612.23921)

**<font color=#1a73e8>作者：</font>** Yuan Zhang, Junwen Pan, Qizhe Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Self-play has emerged as a key paradigm for large language models to achieve recursive self-improvement through self-generated reasoning tasks. However, existing self-play methods for vision-language models rely on external image collections or pseudo-labels. The reliance on pre-collected images inherently constrains the scope of generated tasks, while majority-voted pseudo-labels restrict the model's learning to collective consensus, ultimately bottlenecking its improvement potential. In this work, we present RuleZero, a Rule-first Self-Improvement framework that enables VLMs to boost their reasoning capabilities via verified labels, requiring zero pre-collected visual data or human intervention. Specifically, RuleZero employs three co-evolving roles initialized from a single base VLM: a Proposer that plans task rules, a Synthesizer that programmatically renders rule-governed visual tasks (e.g., grid transformations) with code-verified golden labels, and a Solver that resolves challenges through multimodal reasoning. Furthermore, the rule-first formulation enables Modality Mirror Views: information-equivalent textual and visual encodings of the same task. Based on these views, we introduce a Visual Bridging Reward that prioritizes instances solvable through textual descriptions but challenging when presented visually, reducing reliance on modality-specific shortcuts. Finally, the three roles are trained using Group Relative Policy Optimization, with visual bridging rewards for the Proposer and Synthesizer and correctness rewards for the Solver. Experiments show that RuleZero achieves substantial gains in spatial intelligence, mathematics, and code with absolute zero data, demonstrating generalization beyond its self-generated visual reasoning tasks.

---


### 121. [DraftBridge: Bridging Neural Drafts and Context Reuse for Speculative Decoding](https://arxiv.org/abs/2612.23924)

**<font color=#1a73e8>作者：</font>** Steven Lee, Xudong Yang, Yurun Miao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Speculative decoding reduces large language model (LLM) inference latency by drafting tokens that a target model verifies in parallel. In code editing, program repair, and multi-turn dialogue, outputs often copy long passages from the request's context, but a few newly generated tokens can break the prefix match that retrieval-based drafting needs. We introduce DraftBridge, a drafter-agnostic retrieval extension that attaches to an existing neural drafter (the host). DraftBridge uses prefixes of the host's draft as exact-match queries into the prompt and committed output, merges the retrieved continuations with the host's candidates into one shared-prefix tree under a common verification budget, and skips the host draft when a retrieved continuation is available and the host's measured drafting cost is high. One fixed rule serves every host. We attach DraftBridge to five hosts from four drafter families (independent draft model, EAGLE-3, SWIFT, DFlash, and CaDDTree) on two 8B targets. On CanItEdit and HumanEvalFix, it speeds up all 20 host-model-dataset settings by 1.05-3.83x over the unmodified host, reaching 8.73x over autoregressive decoding on Llama-3.1-8B. On the general-purpose Spec-Bench suite, DraftBridge accelerates seven of ten host-model settings by up to 1.15x (and up to 1.17x on multi-turn and input-grounded subtasks) while preserving baseline throughput on the remaining block-diffusion hosts. With EAGLE-3, DFlash, and CaDDTree, the augmented host is faster than all five retrieval methods we run standalone.

---


### 122. [Facet: Query-Anchored Tangent Summaries of Skipped Chunks for Long-Context Attention](https://arxiv.org/abs/2612.23927)

**<font color=#1a73e8>作者：</font>** Yuchen Wang, Qisong Li, Xinyi Cao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Hybrid sparse attention keeps skipped chunks visible through summaries, but summaries built from key statistics are Taylor expansions of a chunk's log-partition around the zero query, far from real queries. We present Facet, which expands each chunk's log-partition around an anchor query near the queries that use it. One exact attention row per query block gives every chunk the anchor's log-mass, tilted mean key and value, and curvature along the block's main query directions, from which every query of the block follows by a second-order expansion. Convexity yields a bracket at no extra cost: tangent planes bound the log-mass from below, a curvature bound bounds it from above, and the width shrinks with the squared distance to the nearest anchor; a second-order remainder bounds the value error. The brackets give a per-row output-error bound that decides which chunks to compute exactly. On Llama-3.1-8B-Instruct, Facet cuts the log-mass error of zero-query summaries from 0.091 to 0.014, beats them by 1.0 point on RULER-64K at equal cost, and stays within 0.2 points of dense attention at a 2.15$\times$ prefill speedup while bounding the output error of every row by 0.20.

---


### 123. [INTERVENE: Benchmarking How Models Understand and Visualize Real-World Urban Interventions](https://arxiv.org/abs/2612.23933)

**<font color=#1a73e8>作者：</font>** Luong Tran, Hosam Elgendy, Utkarsh Mall  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cities are continually growing. To adapt to this growth and changing climate, experts keep redesigning them through urban interventions, such as planting trees to reduce urban heat. Planning these interventions is expensive, and recent advances in multimodal large language models (MLLMs) and generative image models offer the possibility of assisting planners in suggesting and visualizing them. However, it is unclear whether current models can reason about the relationship between high-level planning objectives and physical changes. We introduce INTERVENE, a benchmark of 811 samples from 651 urban projects across 55 countries, collected using an agent-assisted pipeline with human verification. Each sample contains viewpoint-aligned before-and-after images, documented planning objectives, and annotations linking changes to their objectives. We evaluate two capabilities: Understanding, where MLLMs reason about why changes were made, and Visualization, where image editing models depict interventions from explicit instructions or high-level objectives. The best of thirteen MLLMs reaches only 54.7% Exact, averaged over three understanding tasks, while seven of nine image editing models achieve the intended objective in at most 25% of cases with only the planning goal. These results show that current models handle the form of urban interventions far better than their purpose.

---


### 124. [Neighbors Share Challengers: Group Screening and Rent-or-Buy Anchors for Relayed Sparse Attention Routing](https://arxiv.org/abs/2612.23940)

**<font color=#1a73e8>作者：</font>** Yuxuan Luo, Hao Liao, Jie Wu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Chunk-level sparse attention can relay each query block's route from the previous layer and block, score a few candidates exactly, and screen the other chunks with sign sketches for challengers that could still enter the route. Two costs remain: every block compares its sketch with every chunk, and full routes are recomputed at fixed anchors. We present Convoy, which screens a convoy of neighboring blocks, and the query heads that share their key-value head, once against a center sketch. By the triangle inequality of the Hamming distance, a chunk that fails the convoy's enlarged threshold fails every member's, so the admitted challengers, and hence the routes, are exactly those of per-block screening. Anchors become an online rent-or-buy decision within a factor two of the best schedule in hindsight, and in decoding the positions of one speculative verification step form a convoy. On Llama-3.1-8B-Instruct with DHSA routing at 128K tokens, Convoy needs 5.6$\times$ fewer sketch comparisons than per-block screening, cuts router time per layer from 22.6 to 8.2 ms, raises the prefill speedup over dense attention from 2.29$\times$ to 2.49$\times$ with unchanged task scores, and lowers the router's cost in speculative decoding from 62 to 21 $\mu$s per token.

---


### 125. [An AI scientist for verifiable wireless communications research](https://arxiv.org/abs/2612.23943)

**<font color=#1a73e8>作者：</font>** Yuan Guo, Zixiang Ren, Xianghao Yu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Automating wireless communications research requires mathematically and physically consistent models, realistic channel simulations, and verifiable results. Here we present WiScientist, a wireless AI scientist that autonomously identifies open problems in the literature, conducts studies, and produces manuscripts accompanied by code, numerical data, and verification records. WiScientist supports optimization-based system design and performance analysis using statistical channel models and site-specific ray tracing. It pairs an off-the-shelf large language model coding agent with an independent research harness comprising a research contract and a controller. The contract governs problem identification and formulation, algorithm design, code generation, and tool use, and requires simulation-based validation of all analytical results. The controller enforces the contract, preregisters benchmarks and performance criteria before experimentation, verifies results, and links each reported numerical result to its computation. Across six research topics in sixth-generation (6G) wireless communications, WiScientist completed 40 studies, of which 34 resulted in manuscripts recommended for acceptance by the Stanford Agentic Reviewer. All 40 studies yielded results that were traceable to their underlying computations and reproducible by rerunning the associated code. Without the controller, the same coding agent achieved traceability in 29 of 35 completed studies and reproducibility in 17. Given only research problem statements, the agent achieved traceability in 6 of 40 studies and reproducibility in 24. On a 100-point rubric assessing manuscript quality, traceability, and reproducibility, evaluations by eight language models yielded a mean score of 81.4 for WiScientist, compared with 74.5 for the agent without the controller and 70.2 for the agent given only problem statements.

---


### 126. [IHCBench: A Benchmark of Immunohistochemistry Reading, Scoring and Panel Reasoning for Generative Vision-Language Models](https://arxiv.org/abs/2612.23946)

**<font color=#1a73e8>作者：</font>** Wenchuan Zhang, Chengyang Zhang, Xiaoyan Wu 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Clinical immunohistochemistry (IHC) reading spans low-level chromogen sensing, mid-level cell and compartment attribution, and high-level rule-based scoring and panel reasoning. Whole-image evaluations of generative vision-language models (VLMs) collapse this into low-level shortcuts: where chromogen volume suffices, none of 20 openly released generative VLMs significantly beats a colour-only probe, and random splits leak patients and genes. We introduce IHCBench, a cell-grounded, workflow-aligned IHC benchmark: 33,173 questions in 38 groups (24,069 images) disentangling mid-level cellular reading (IHCBench-Read: isolated HPA10M split, mIF-restained sections and circled cells), clinical quantification (IHCBench-Score: assessability, declining, three-class cell counts, field ranking and biomarker scoring) and high-level diagnostic reasoning (IHCBench-Know: panel and guideline questions from a pathologist-reviewed 2,418-fact table), plus IHCBench-Hard (2,991 questions). Answers require exact correctness and are anchored to constant and colour baselines. Across 33 accuracy groups, 20 openly released generative VLMs (1.3-13.3B) reach at most 59.4% on any group (median 15.6%), and at least one significantly beats colour in three of 25 groups (median: none). On IHCBench-Hard, four larger openly released generative VLMs (12.0-31.1B) average 23.0-39.5% overall; reasoning lifts one generative VLM's text score from 35.6% to 54.5% but image parts by $\le$5.8 points. Closed-source generative VLMs score high on text (92.0-100.0%) yet struggle in the visual middle: $\le$44.0% on paired cell types, $\le$4.0% on PD-L1 cell counts (human readers: 15.5%), and none beating colour on laboratory tiles. Vision-token probes indicate that stain is encoded visually while language-to-cell readout and counting remain bottlenecks. Data and code: this https URL

---


### 127. [Ebb: Event-Level Token Budgets for Streaming Video LLMs](https://arxiv.org/abs/2612.23948)

**<font color=#1a73e8>作者：</font>** MengFei Gu, Moxu Duan, Yuwang Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual token compression for streaming video LLMs operates causally, before the question is known. Existing methods decide how many tokens each frame keeps when the frame arrives. We show that this per-frame budget assumption misallocates tokens: under a feature-coverage measure of conditional token demand, frames that receive more tokens than they need and frames that receive fewer frequently coexist within the same event. Sharing a budget within an event seems to conflict with streaming, because a question may arrive before the event ends, but streaming only requires the model to be answerable at any moment, not every frame to be finalized on arrival. Building on this, we propose Ebb, a training-free, query-agnostic method that makes the event the unit of budgeting, finalization, and memory. Event residual selection lets the frames of an event compete for one budget, and a revisable tail keeps the unfinished event ready for answering. Keeping about 25% of the visual tokens, Ebb reaches 53.7 on OVO-Bench and 69.8 on StreamingBench, 1.0 and 1.4 points above the strongest prior method, with gains on three offline benchmarks and a second backbone, and its revisable tail lowers the time to first token to 288 ms, below that of per-frame methods.

---


### 128. [Coordinated Participatory Sensing in Cities through Large Language Model Agents](https://arxiv.org/abs/2612.23952)

**<font color=#1a73e8>作者：</font>** Xusen Guo, Mingxing Peng, Hai Yang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Participatory sensing can extend urban observation beyond fixed monitoring infrastructure, but coordinating sensing needs with distributed participant mobility under changing urban conditions remains challenging. We present CoSense, a framework for participatory sensing in cities, using role-specific large language model (LLM) agents to coordinate route generation, participant recruitment, and plan adaptation under explicit mobility and environmental constraints. We evaluate CoSense in mobility-grounded simulations using vehicle and bicycle-sharing data from five cities. Across three task scales, the framework improves coverage utility by 6.8--16.9% over comparison methods, with clearer gains in medium and large settings. Cross-city analyses indicate spatial coverage gains depend on available mobility opportunities, while repeated-task experiments reveal differences between recruitment balance and participant travel burden. CoSense also adapts feasible sensing plans to changing participant availability, route constraints and sensing priorities. These results suggest that LLM-agent coordination can support responsive participatory sensing by aligning system-level objectives with heterogeneous participant mobility.

---


### 129. [Randomized Spot Checks Certify Sparse Attention on Any Prompt Stream](https://arxiv.org/abs/2612.23953)

**<font color=#1a73e8>作者：</font>** Yiming He, Chenxi Guo, Kaiwen Zhou 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A risk guarantee for sparse prefill attention usually rests on a calibration set, and it holds only for prompts exchangeable with that set. We present Assay, which certifies sparse attention online from randomized spot checks. Once the mask of a unit, one head on one prefill chunk, is fixed, Assay recomputes a few uniformly sampled query rows exactly and records the fraction whose output error exceeds a tolerance. As the only randomness is this sampling, the checks give a time-uniform upper bound on the realized error rate, valid for any prompt stream and any bounded loss, including output error. The same checks adapt per-group thresholds, a guard keeps the certified rate below the target, and each tenant of a shared server can get its own guarantee. Checking four rows of each 4,096-query chunk costs 0.1% of dense attention. On Llama-3.1-8B-Instruct, Assay matches offline conformal calibration on a stationary stream (82.1 vs. 82.0 on RULER-64K, 2.18$\times$ vs. 1.99$\times$ speedup) without a calibration set. On a stream that shifts across domains and models, its cumulative row-error rate peaks at 4.4% under a certificate of at most 4.8%, while offline and adaptive conformal calibration reach 7.9% and 5.8% against a 5% target.

---


### 130. [FoamRSI: Dual-level Harness Evolution for Agentic CFD Simulation in OpenFOAM](https://arxiv.org/abs/2612.23954)

**<font color=#1a73e8>作者：</font>** Haobin Li, Zhichao Huang, Liang Jiang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Computational Fluid Dynamics (CFD) simulations are central to numerous industrial applications, yet involve complex workflows that demand substantial domain expertise. To lower this barrier, large language models (LLMs) equipped with general harnesses, e.g., Claude Code and Codex, have emerged as a promising paradigm. However, the lack of CFD-oriented knowledge and the complexity of CFD procedures limit the direct extension of existing general harnesses to CFD scenarios. As a remedy, we study a practical yet less-explored research problem, i.e., adapting general harnesses to CFD scenarios through recursive self-improvement (RSI), which continuously accumulates CFD-oriented knowledge from practical execution and thus facilitates resolution of CFD tasks. To this end, we reveal two core observations in CFD scenarios: i) domain and software knowledge provide complementary guidance for task success; ii) execution trajectories share recurring and error-prone operation sequences. Motivated by this, we propose a novel recursive self-improvement method, dubbed FoamRSI. Specifically, FoamRSI first distills domain and software knowledge from reference cases through hierarchical skill induction. After that, a dual-level recursive evolution mechanism exploits execution experience to simultaneously refine skills and develop reusable tools through iterative reflection and consolidation. Extensive experiments demonstrate that FoamRSI outperforms existing general-purpose and specialized harnesses across different LLMs.

---


### 131. [Where Does More Computation Help? Investigating Spatial Heterogeneity in Geospatial Forecasting with Looped Transformers](https://arxiv.org/abs/2612.23966)

**<font color=#1a73e8>作者：</font>** Kaiqi Chen, Min Deng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Geospatial forecasting models increasingly account for spatial heterogeneity through location-specific representations, spatial dependencies, and model parameters, yet typically apply the same computational depth to all locations. Do different geographical locations benefit from different amounts of computation? Inspired by recent advances in large language models, we develop two looped Transformer architectures for geospatial forecasting, Mid-Loop and Tail-Loop, which repeatedly execute the middle and final spatial blocks, respectively. We evaluate both architectures under training from scratch and loop conversion on eight datasets. First, computational gains saturate rapidly, with 25 of 32 configurations reaching near-optimal overall forecasting accuracy by depth two at their primary horizons. The near-optimal band allows 0.2% of depth-one mean absolute error (MAE) above the minimum. Second, the benefits of additional computation exhibit spatial heterogeneity, spatial clustering, and non-monotonic variations with forecast horizon. In New York taxi forecasting, the proportion of locations reaching computational saturation at depth four rises from 2.3% at 30 minutes to 55.5% at three hours and then falls to 3.8% at six hours. Third, fixed location-specific depths improve MAE by at most 0.324% across Native Tail-Loop models, but spatially adaptive depth allocation offers substantial potential for computational savings. At the same overall accuracy requirement, spatially adaptive depth allocation could reduce theoretical recurrent node updates relative to uniform depth in 15 of 32 configurations, including nearly 50% in New York taxi forecasting at the 0.2% error tolerance. These findings reveal a computational dimension of spatial heterogeneity and provide empirical guidance for developing spatially adaptive geospatial forecasting models.

---


### 132. [Guidelines as Control Logic for Multimodal Sequential Clinical Decision-Making](https://arxiv.org/abs/2612.23986)

**<font color=#1a73e8>作者：</font>** Lujie Zheng, Jiayong Tu, Yuxin Zhou 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Real-world clinical decision-making is dynamic, requiring clinicians to continuously acquire patient information and make sequential decisions according to Clinical Practice Guidelines (CPGs). Existing approaches typically incorporate CPG knowledge in two forms: external or parametric. External approaches commonly rely on retrieval-augmented generation (RAG), which injects large amounts of retrieved CPGs into the model context, following a "Guideline as Context" paradigm. Parametric approaches encode guideline knowledge into model parameters, yet still fail to transform guidelines into explicit, traceable, and easily updatable decision control logic. To address these limitations, we propose CPGAgent, a guideline-grounded framework that introduces a "Guidelines as Control Logic" paradigm for multimodal sequential clinical decision-making. Our main idea is to encode CPGs as latent guideline memory slots and dynamically activate relevant slots according to evolving patient states, enabling guideline-guided trajectory planning. For evaluating dynamic decision trajectories, we introduce CPGTrajBench, a multimodal executable benchmark in which evidence is progressively revealed through agent actions. We further develop a guideline-grounded evaluation framework with trajectory-planning rubrics, assessing guideline-consistent planning across the entire clinical trajectory. Experiments show that CPGAgent achieves the best overall trajectory performance across three cancer types, performing comparably to the strongest baseline on LUAD and outperforming the strongest baselines by 4.1 and 3.6 points on UCEC and NPC, respectively. Anonymized code is provided in the reproducibility statement.

---


### 133. [UW-Evolve: Failure-Driven Recursive Evolution for Underwater Perception and Control](https://arxiv.org/abs/2612.23990)

**<font color=#1a73e8>作者：</font>** Chenghao Liu, Haoyu Liu, WenKai Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) are evolving from general-purpose visual understanding toward embodied intelligence, enabling agents to perceive, reason, and act in physical environments. However, extending these capabilities to underwater environments remains challenging. Underwater agents require integrated capabilities spanning static scene perception, temporal understanding, and closed-loop decision-making and control, yet existing approaches typically train separate models for individual tasks, lacking a unified framework. Moreover, current agents struggle to adapt to dynamic underwater conditions and rarely leverage costly execution failures for continual improvement. To address these challenges, we introduce UW-Evolve, a unified framework that improves frozen foundation models through verified self-evolution without weight updates. Specifically, we develop UW-Harness, which integrates perception and control tools, workflows, and memory to support image understanding, video understanding, and closed-loop control while adapting agent behavior to underwater conditions. We further propose UW-Evolver, which autonomously refines the harness from execution failures, with verification ensuring reliable improvements. Experiments across these three tasks demonstrate that (i) UW-Evolve improves image and video understanding, surpassing the strongest underwater video understanding baseline by 6.2 points and improving object localization accuracy by 23.1 points; (ii) it increases boat-following success from 10% to 57.8%, outperforming the strongest existing self-evolution method by 21.7 points; and (iii) evolved harnesses transfer across model architectures and scales, improving the performance of small open-weight models.

---


### 134. [STAR: Stratified Invariance and Action Refinement Empower Tiny Policies to Rival Billion-Parameter VLAs](https://arxiv.org/abs/2612.23995)

**<font color=#1a73e8>作者：</font>** Yukun Zuo, Xinyuan Yuan, Wandong Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Billion-parameter vision-language-action (VLA) models demand server GPUs yet degrade under visual shifts, while sub-million-parameter policies fail under appearance changes despite distillation, and augmentation leaves intra-group collapse and action drift unresolved. We present STAR (STratified invariance and Action Refinement), learning robustness from clean demonstrations alone by using each clean view to teach its online-corrupted copy. Stratified Invariance Distillation (SID) aligns clean and corrupted pre-fusion features with task-camera-stratified variance and covariance penalties to prevent collapse. Self-Distilled Action Refinement (SDAR) refines action chunks through cross-attention over unpooled spatial maps and distills stop-gradient clean actions into corrupted ones before and after refinement. Trained from scratch on LIBERO, STAR-0.5M (0.59M, 4.28 ms) reaches 96.45% clean and 65.95% LIBERO-Plus success, beating MINERVA-0.5M by 29.50 points and every unified 7B VLA on Plus, while STAR-5M (4.96M) reaches 97.80% clean and 66.88% perturbed success, surpassing four-checkpoint RL-tuned RIPT-VLA.

---


### 135. [HelioBench: A Multispectral Remote Sensing Vision-Language Benchmark for Photovoltaic Assessment and Energy Reasoning](https://arxiv.org/abs/2612.24001)

**<font color=#1a73e8>作者：</font>** Kan Wei, Hengyu Lin, Xukun Zhu 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) are now widely applied in Earth observation, yet their ability to understand photovoltaic (PV) infrastructure and support energy-oriented assessment remains unevaluated, and whether the additional bands of multispectral imagery can be exploited for such understanding is untested. To fill this gap, we introduce HelioBench, a multispectral remote sensing vision-language benchmark for global PV assessment and energy reasoning. HelioBench contains 6,374 Sentinel-2 images, with 26,397 Question Answering (QA) pairs in the Instruct set and 7,138 QA pairs in the Bench set, and has three characteristics: 1) Global and long-term: the imagery spans six continents and covers observations from 2018 to 2026; 2) Type-diverse and multispectral: it covers major PV deployment types using 12-band imagery beyond conventional RGB inputs; and 3) Multi-task: 23 tasks evaluate five capabilities, from scene understanding and spatial grounding to temporal analysis and energy-benefit reasoning. We evaluate 13 general-purpose and remote-sensing VLMs, revealing substantial limitations in quantitative assessment, grounding, energy reasoning, and structured instruction following. Instruction fine-tuning on HelioBench raises Qwen3.5-9B from 23.0% to 50.7% average accuracy and produces more balanced accuracy across PV categories. The task-dependent gains from multispectral fine-tuning highlight the value of HelioBench in making explicit how modern VLMs can better exploit spectral evidence for PV understanding.

---


### 136. [CAPE-MoE: Context-Adaptive Pooling of Experts for On-Device Language Models](https://arxiv.org/abs/2612.24005)

**<font color=#1a73e8>作者：</font>** Dongsheng Xu, Boheng Chen, Shuai Cao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> On-device models still lag behind frontier large language models, particularly on smartphones constrained by DRAM capacity, bandwidth, computation, and power. Coarse-grained subnetwork selection and dynamic expert loading enable larger models under tight memory budgets, but fixed subnetworks can compromise quality by limiting token-level routing, while dynamic loading incurs weight-transfer overhead during prefill and decoding. We propose CAPE-MoE (Context-Adaptive Pooling of Experts), which constructs a shared expert pool for each segment. The router retains the anchor token's top-ranked experts and selects the remaining candidates by combining the anchor's scores with the preceding segment's mean routing probabilities. Each token then selects its own subset of experts from the pool. At the SwiftKV boundary, a second routing stage uses representations updated by preceding MoE layers to select experts for subsequent layers. SwiftKV constructs their KV caches from the same boundary representations, reducing prefill computation while retaining full-depth decoding. At matched expert-weight traffic per generated token, CAPE-MoE outperforms Static S-MoE (S=16) on six of seven benchmarks after 300B-token pretraining and all six after instruction tuning, with comparable theoretical decoding throughput.

---


### 137. [Benchmarking Video Reward Models Against Human Preference](https://arxiv.org/abs/2612.24019)

**<font color=#1a73e8>作者：</font>** Xianpan Zhou  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) post-training for video generation relies heavily on automatic reward models, yet their ability to recover human preference rankings across modern generators and how they compare with frontier multimodal LLMs (MLLMs) remains poorly understood. We audit 15 open-source reward and quality models (7 video RL reward models, 5 image preference scorers, 2 MLLM quality models, and DOVER) alongside 3 frontier pairwise MLLM judges (GPT-6.3 Astra, Gemini 4 Neon, and vision-only Qwen4-Max) on 3,915 videos from 50 generators across 113 unique prompts against 6 Artificial Analysis (AA) human Elo leaderboards, using unified same-prompt Bradley--Terry maximum likelihood estimation (BT-MLE). Three findings emerge: (1)~Across the four primary generation tracks (Main-4), native video reward models (VideoScore-v1.1 and VisionReward-Video) outperform image scorers and perceptual quality judges. (2)~On a common 2,883-battle cross-generator schedule, reference-conditioned MLLM judges substantially exceed all open-source baselines: GPT-6.3 Astra reaches Main-4 $\rho = +0.862$ ($+0.321$ over matched VideoScore-v1.1), with no statistically resolved model-level difference vs.\ Gemini 4 Neon ($+0.842$; $\Delta\rho = +0.020$), while vision-only Qwen4-Max ($+0.722$) drops to $38\%$--$58\%$ agreement with Astra on audio-decisive battles vs.\ $73\%$--$80\%$ otherwise. (3)~When quality gaps among generators narrow within the Top-15 frontier (Elo spread $44$--$56$ points), fine-grained ranking discrimination remains difficult and statistically uncertain for all evaluators, including frontier MLLMs.

---


### 138. [HAVE: A Hierarchical and Fine-Grained Evaluation Framework for Text-to-Audio-Visual Generation](https://arxiv.org/abs/2612.24030)

**<font color=#1a73e8>作者：</font>** Chunnan Shang, Xue Yang, Wenjie Zhou 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in text-to-audio-visual (T2AV) synthesis introduce complex cross-modal dependencies, making T2AV evaluation more challenging than video-only evaluation. Existing approaches tend to emphasize either specialized evaluation scenarios with limited generalizability or general-purpose assessment with insufficient capability-level decomposition, where multiple distinct capabilities are subsumed under broad criteria and approximated by coarse-grained proxy metrics. Such criteria conflate different aspects of T2AV quality, making it difficult to identify the specific capability dimensions in which a model succeeds or underperforms. To address these limitations, we propose HAVE (Hierarchical Audio-Visual Evaluation), a fine-grained and sample-adaptive framework for systematic T2AV diagnosis. HAVE decomposes T2AV capabilities into 25 explicit dimensions across four domains. Each dimension is assessed by a dedicated evaluator, instantiated either as a task-specific model or as a scorer based on a multimodal large language model. Evaluators developed or adapted in HAVE are calibrated against expert annotations to align with human judgments. Since not every dimension is applicable to every generated sample, HAVE further employs an evaluation agent to automatically identify the relevant dimensions and invoke the corresponding evaluators, reducing the need for costly manual dimension selection and enabling scalable evaluation for the future. The resulting dimension-level scores are synthesized into a diagnostic report that profiles the model's capability-specific strengths and weaknesses. By revealing nuanced performance patterns that remain obscured by aggregated metrics, HAVE provides interpretable and actionable guidance for future model refinement. The code is available at this https URL.

---


### 139. [Predicting Reward Hacking in RLVR Requires Accounting for Gradient Geometry](https://arxiv.org/abs/2612.24033)

**<font color=#1a73e8>作者：</font>** Tobias Steinbrecher, Florian E. Dorner, Fanny Yang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement Learning from Verifiable Rewards (RLVR) has driven rapid LLM progress in math and coding, where verifying solutions is cheap. To move beyond these domains, RLVR is now commonly used with imperfect verifiers such as LLM judges. Yet, training with imperfect verifiers can degrade final task performance as models learn to reward hack, i.e., to exploit verifier errors rather than fully solve the task. To prevent wasting substantial compute, it is therefore desirable to predict the impact of verifier errors on task performance before RLVR training. Prior work suggests using confusion matrix statistics like Youden's index. However, we prove that when verifier errors are systematic, these statistics are insufficient even for simple log-linear policies. Motivated by this limitation, we advocate for using information about the policy's gradient geometry to improve predictions. We provide initial evidence for the potential gains of this direction through a simple gradient-based prediction procedure: we approximate the base policy's tangent kernel using sampled generations and reuse this kernel to efficiently simulate linearized RLVR dynamics across many verifiers. All simulated policies can then be assessed on the same set of ground-truth labels, so benchmarking further verifiers is cheap. For models up to 8B parameters, we show that this linearized simulation already improves task performance prediction in many settings.

---


### 140. [A Shared Vocabulary for Latent Thoughts: Training-Free Cross-Model Transfer of Intermediate Representations via Jacobian-Lens Directions](https://arxiv.org/abs/2612.24054)

**<font color=#1a73e8>作者：</font>** Julian Serdyuk, Roman Ischenko  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Can one language model supply an intermediate entity that another model uses to answer a different question?
We express a source activation in a fixed dictionary of country names using Jacobian-lens (J-lens) directions. We replace the corresponding coefficients at the last prompt position in a second model, without fitting a cross-model map. On synthetic two-hop questions that both models initially answer correctly, the recipient switches to the source country's attribute in 23-48% of cases across 16 directed model pairs from four families. Random bases yield at most 1.35%. When the two questions ask for different attributes, transfer succeeds in 21-35% of cases across six pairs.
Permuting the word correspondence redirects answers toward the country assigned the source's coefficient. With layer and scale selected separately for each method on development countries, J-lens transfer exceeds logit-lens transfer in 15 of 16 pairs on a held-out split, with one tie. On Compositional Celebrities, always transferring J-coordinates from a larger model improves the recipient's next-token score by 3.2-6.2 percentage points across five pairs. Logit-lens coordinates give similar gains, and a text hint usually helps more. The clearest evidence concerns named countries in two-hop questions. We find no advantage for arithmetic intermediates or for J-space as a distillation target over standard distillation.

---


### 141. [Extracting Task-Specific Submodels from Large Language Models at the Neuron Level](https://arxiv.org/abs/2612.24055)

**<font color=#1a73e8>作者：</font>** Jorge García-Carrasco, Alejandro Maté, Juan Trujillo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) handle many tasks, but serving a full model in a single-task pipeline wastes compute. Existing circuit-extraction methods build standalone submodels by removing entire attention heads or multilayer perceptron (MLP) blocks, a granularity too coarse for practical deployment budgets. We move extraction to individual MLP neurons, scoring channels with a task-margin objective and a Fisher-diagonal saliency, ranking them globally to set each layer's width, and removing them over 32 iterative steps. We evaluate indirect object identification, multiple-choice arithmetic addition, color copying, and science question answering across Llama-3.1-8B, Qwen3-4B, and Mistral-7B-v0.3, alongside a 27B-parameter scaling test on Qwen3.8-27B. On Llama-3.1-8B, deleting 16 of 32 MLP blocks saves 34.85% of floating-point operations (FLOPs) but drops accuracy to between 0.048 and 0.523; at the same 34.85% FLOPs reduction, our neuron submodel maintains 0.836 to 1.000, and the smallest submodel retaining 95% of parent accuracy saves 27.9% to 55.8% of FLOPs. Task specificity, measured as accuracy under own-task versus wrong-task calibration, is strong for arithmetic addition but unstable for color copying. Under white-box adversarial suffixes, attack success rates relative to the parent change by -11.6, +2.4, and +3.2 percentage points on Llama-3.1-8B and +1.4 to +3.7 on Mistral-7B-v0.3, whereas Qwen3-4B drops by 41.9 to 53.8 points ($p < 0.001$), an ordering clean decision margins do not explain. These findings establish neuron-level extraction as a practical way to build standalone single-task LLMs, while showing that clean accuracy alone guarantees neither behavioral isolation nor predictable adversarial robustness.

---


### 142. [TutorForge: Learning to Assist, Not to Tell---A Self-Calibrating Multi-Turn Tutor for the Assistance Dilemma](https://arxiv.org/abs/2612.24061)

**<font color=#1a73e8>作者：</font>** Jian Zhong, Meiping Wang, Zeyu Liu 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models are increasingly used for tutoring, making one-on-one instruction available at scale. Recent approaches optimize pedagogical behavior or dialogue outcomes, but their objectives do not distinguish learner reasoning from reasoning supplied by the tutor; assisted success can therefore be misread as learning. We introduce TutorForge, a self-calibrating multi-turn tutor that uses the history of assistance to decide when learner progress merits credit and what help to provide next. During each dialogue, frozen evaluators jointly examine each learner response and the preceding tutor assistance to verify correctness and attribute the underlying reasoning to the learner or tutor. Learner Cognitive Memory stores this evidence across turns, which TutorForge uses to reward independently produced progress, reduce help after independent success, and increase help after repeated failure; a separate safety gate penalizes answer disclosure. GRPO uses the resulting reward signal to update only the tutor. Experimental results on four public datasets demonstrate that TutorForge improves tutor helpfulness, behavioral safety, and independent problem solving. TutorForge-32B reaches frontier-model score ranges on MathTutorBench, EduBench, and TutorBench under the same benchmark-specific evaluators, while achieving the lowest average tutoring-harm rate among compared systems on SafeTutors.

---


### 143. [Measurable planning signals rarely govern action in chain-of-thought language agents](https://arxiv.org/abs/2612.24075)

**<font color=#1a73e8>作者：</font>** Yujie Huang, Wenwu He, Yang Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language models increasingly act through external tools, altering the environments on which later actions depend. Predicting whether such agents will adapt when downstream outcomes shift requires knowing which decision strategy governs their behaviour, yet task reward, chain-of-thought (CoT) text and hidden-layer probes cannot alone separate planning from simpler heuristics. Here we evaluate four open-weights language models across three lineages on a drifting two-step decision task with CoT enabled or disabled. Fitting a dynamic hidden Markov model to actions alone reveals that CoT breaks action repetition mainly by amplifying recent-outcome learning rather than planning, leaving planning below one-tenth of total influence. Planning never leads any behavioural mode and flips fewer than 5% of decisions when strategies collide on conflict trials. Separately, controlled probes across 175 transformer layers show that CoT suppresses habit traces and builds history-independent planning signals in hidden layers, yet internal signal strength does not track behavioural control across architectures.

---


### 144. [Criterion-Level LLM Judging Improves Human Alignment in Enterprise Evaluation](https://arxiv.org/abs/2612.24087)

**<font color=#1a73e8>作者：</font>** Adam Niedziałkowski, Patryk Skalski, Bartosz Ziółko 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> For enterprises to adopt LLMs, repeatable and explainable evaluation is critical. We study LLM-as-a-judge evaluation with binary criteria, and compare four mechanisms by which a judge can score the same checklist: Aggregated-Score, Aggregated-Count, Batched and Per-Criterion. All four are run against the same frozen answers on an anonymized proprietary dataset from Ocado production quality gate (63 question-answer pairs, 182 Subject Matter Expert (SME)-authored criteria), with 100 runs per mechanism and two judges from different providers, Gemini and Sonnet.

---


### 145. [Reverse-Verify-then-Forward: Building Optimal Synthetic Data for Training Small Language Models on Incremental Clinical Note Generation](https://arxiv.org/abs/2612.24101)

**<font color=#1a73e8>作者：</font>** Tathagata Raha, Clement Christophe, Praveenkumar Kanithi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Training a small language model for incremental clinical note generation requires intermediate document states: partial notes reflecting what should be documented after each segment of a conversation. These do not exist in any standard dataset. We treat their generation as a pipeline engineering problem. Using five frontier language models as both generators and evaluators, we work through each design decision: which model writes the best initial notes, whether intermediates should be built forward from scratch or peeled back from the complete note, which model verifies most reliably, and how to filter for quality. This required nearly 20,000 LLM-as-judge assessments across 2,000 clinical conversations and four note templates. We validate each decision by fine-tuning a 0.6B-parameter model on the resulting synthetic data. A judge reliability analysis adapted from the Cross-Examination Framework identifies the most calibrated evaluator for driving pipeline choices. Full-scale validation on 7,634 conversations confirms the design: a combined training mix of one-shot notes and backward-verified incremental deltas achieves 0.936 RoBERTa~F1 on stepwise fidelity and 0.883 on end-to-end note composition. The incremental data carries the primary signal. In a 9-model pairwise tournament, all three fine-tuned 0.6B-parameter variants beat their Kimi-K2.5 teacher on one-shot and self-chaining generation.

---


### 146. [KernelRank: Benchmarking LLM Kernel Optimization for RSI Infrastructure across GPU, PPU, and NPU](https://arxiv.org/abs/2612.24105)

**<font color=#1a73e8>作者：</font>** Yuheng Si, Jiacheng Lu, Lingyi Du 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As AI workloads demand more computation, accelerating operators that account for a substantial share of runtime can reduce overall latency. Large language models (LLMs) can use hardware feedback to iteratively refine kernel implementations and adapt them to different accelerators. However, existing benchmarks provide limited insight into how effectively LLMs optimize performance-critical operators across diverse hardware platforms under a common evaluation protocol. We introduce KernelRank, a comprehensive benchmark for evaluating how LLMs optimize kernels through recursive self-improvement (RSI). Hotspot-20 covers 20 kernel optimization tasks from language, image, and video workloads with 114 test cases. We evaluate eight LLMs on an NVIDIA GPU, Zhenwu 810E, and Ascend 950PR, with 80 counted candidate evaluations per search trajectory. For each search with a valid candidate, we independently retest the fastest eligible implementation against device-local PyTorch eager. Our results reveal substantial differences in optimization difficulty across platforms, with models facing the greatest challenges on Ascend. On all three platforms, operators from language models in Hotspot-20 achieve greater average latency savings than those from image and video models. Across devices, the largest gains come early in the search. On Ascend, Model A leads at both 1M and 7M reported tokens per task, while Model N leads after 80 candidate evaluations. Model N also tops the cross-platform leaderboard with 57.83 points out of 100. Model A achieves a comparable overall speedup at about 40% of Model N's estimated API cost. These findings highlight the importance of evaluating both the performance gains and the resources required to achieve them across hardware platforms.

---


### 147. [Modular OCR Using Web Scraping Data](https://arxiv.org/abs/2612.24110)

**<font color=#1a73e8>作者：</font>** Guy Gisfan, Eli O. David, Nathan S. Netanyahu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This paper explores the effectiveness of traditional (modular) Optical Character Recognition (OCR) pipelines compared to Large Vision Language Models (LVLMs), particularly in terms of robustness, accuracy, and resource efficiency. We propose leveraging web-generated datasets to train OCR systems, highlighting the rich diversity of layouts, styles, and linguistic variations offered by web content. Our approach shows that web scraping with smart augmentations can generate diverse OCR training datasets for training modular OCR. Acquiring website screenshots for modular OCR training has yet to be explored and requires precise word localization for training the word detection model. This differs from many LVLMs, which are mostly trained end-to-end to extract full text. Experimental evaluations demonstrate that even though we trained our OCR pipeline on design website templates for developers rather than real public websites, we achieved competitive and even superior results with the state-of-the-art LVLM-based models and superior results in noisy and distorted scenarios, while requiring fewer computational resources for training and inference. These findings underscore the long-lasting relevance of modular OCR systems in diverse and resource-constrained settings. Although LVLMs present advantages in handling diverse and generalized tasks, their use is unnecessary for the OCR task, where modular pipelines excel in terms of efficiency and performance.

---


### 148. [SIGHT-Bench: Diagnosing Reference-Frame Consistency and Global Spatial Reasoning in Multimodal Models](https://arxiv.org/abs/2612.24114)

**<font color=#1a73e8>作者：</font>** Xinhao Xu, Juntong Feng, Hongyu Zhao 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Elevated outdoor observations bring geometry, motion, and connectivity into a common scene, offering a distinctive setting for probing spatial intelligence. We introduce SIGHT-Bench, built from cameras whose centers remain fixed as viewing directions change. This design anchors different views to a shared observation origin: image appearances and coordinates change, while static scene relations remain unchanged. Models must reconcile these observations without the additional variation of camera translation. SIGHT-Bench comprises 2,688 images from 400 cameras and 1,000 independently verified four-choice questions across five dimensions and 12 subtasks. Evaluation of 37 multimodal large language models alongside five human participants reveals sharp capability asymmetries. A leading model achieves 98.5% accuracy on World-Frame Motion but only 20.9% on Relative Position, exposing weak positional judgments alongside near-perfect motion reasoning. Inference-time enhancements yield similarly selective progress: World-Frame Motion accounts for 78.6% of GPT-5.5's net thinking gain, while SpatialClaw-based inference without external perception modules improves motion accuracy but reduces viewpoint and topological accuracy on both evaluated backbones. By bringing complementary spatial demands into a shared observation setting, SIGHT-Bench reveals where strong capabilities coexist with persistent weaknesses and where additional reasoning improves only some spatial abilities.

---


### 149. [OmniMRExam: A Comprehensive Multimodal Benchmark and a Vision-Language Model for Multi-Sequence MRI Understanding](https://arxiv.org/abs/2612.24124)

**<font color=#1a73e8>作者：</font>** Heming Dong, Yibing Fu, Yihao Niu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Magnetic resonance imaging (MRI) relies on multiple sequences that provide complementary information, making their joint interpretation essential for clinical diagnosis. Despite recent advances in medical multimodal large language models (MLLMs), existing approaches and benchmarks predominantly focus on individual 3D volumes or specific anatomical regions, leaving their ability to integrate information across MRI sequences insufficiently evaluated. To address this gap, we introduce OmniMRExam, a large-scale, multicenter MRI benchmark comprising 4,177 examinations, 44,140 3D image volumes, and 8,500 vision-language tasks from over 15 clinical centers, covering 53 anatomical sites across seven body regions. Our systematic evaluation of 25 MLLMs across eight clinical dimensions reveals substantial limitations in quantitative multi-sequence reasoning and susceptibility to hallucinations. Motivated by these findings and the computational challenges of multi-sequence interpretation, we introduce OmniMR, a native 3D MLLM featuring spatially guided visual token merging to efficiently integrate information across MRI sequences. OmniMR outperforms the strongest baseline by 5.85 percentage points in closed-ended visual question answering and achieves the highest scores across all three report generation metrics, while reducing visual tokens per volume by 75%. The code, model, and benchmark will be released on this https URL.

---


### 150. [Discrete-to-Continuous Latent Mapping for Autoregressive Text Rendering](https://arxiv.org/abs/2612.24132)

**<font color=#1a73e8>作者：</font>** Songjie Wu, Jingru Tan, Dongxing Mao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autoregressive (AR) models have emerged as a unified framework for vision-language understanding and generation, demonstrating strong semantic planning and instruction-following capabilities. However, AR models remain less reliable than diffusion models in text rendering. Discrete visual tokenizers discard local details during vector quantization (VQ), while prior work mainly addresses this issue by designing stronger tokenizers, which typically requires retraining or adapting the AR backbone when the tokenizer interface changes. We take a fundamentally different route: mapping internal VQ-domain features into a continuous VAE latent space for more faithful reconstruction. Specifically, we propose Discrete-to-Continuous Latent Mapping (D2CM), a plug-and-play latent mapping framework that alleviates the tokenizer-side reconstruction bottleneck without modifying the pretrained AR model or tokenizer. D2CM injects complementary VQ-domain features into a frozen diffusion backbone through a ControlNet-style residual pathway, leveraging its latent generative prior without finetuning the backbone. Since only the post-hoc mapping branch is trained, D2CM substantially reduces the training cost compared with AR retraining or training a new tokenizer. Experiments across Janus Pro, TAR-7B, and Lumina-mGPT with LlamaGenVQ and ChameleonVQ show that D2CM consistently improves OCR-oriented text fidelity while preserving reconstruction quality. For example, D2CM improves OCR accuracy from 56.62% to 80.10% on StyledTextVisionBlend with fine-tuned Janus Pro at 512 resolution, and from 35.72% to 50.06% on StyledTextSynth with fine-tuned Lumina-mGPT at 1024 resolution.

---


> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-264](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
