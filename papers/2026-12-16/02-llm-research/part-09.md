# 🧠 大模型相关研究 | 2026年12月16日

> 本类共 **486** 篇论文：已确认 **455** 篇，待复核 **31** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**401-450**（第 9/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | **401-450** | [451-486](./part-10.md)

---

### 401. [Code-as-VAE: Executable Program Latents for Video Reconstruction](https://arxiv.org/abs/2612.22347)

**<font color=#1a73e8>作者：</font>** Hongzhu Yi, Yujia Yang, Yuanxiang Wang 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent code-as-video approaches leverage agents to author scripts for generating 3D scenes, yet still exhibit a pronounced realism gap relative to natural videos; meanwhile, classical video codecs and neural video autoencoders achieve high-fidelity real-video reconstruction at the cost of opaque bitstreams or black-box latent tensors that lack human readability and strictly localized editability. Inspired by latent video diffusion models that first train an encoding-and-reconstruction model, we introduce Code-as-VAE, which for the first time adopts executable visual programs executed by a fixed deterministic YUV interpreter as the latent representation for real videos. By decoupling compact symbolic planning from low-level block search and training an open-source vision-language agent with supervised fine-tuning and GRPO reinforcement learning using verifiable execution rewards, our approach achieves high-fidelity, rate-controllable, and spillover-free code-based reconstruction of real videos.

---


### 402. [CP-VLA: Coding Prior-Guided Visual Token Pruning for Efficient Vision-Language-Action Models](https://arxiv.org/abs/2612.22363)

**<font color=#1a73e8>作者：</font>** Lei Xiong, Zihao Ren, Jinyu Qiu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Robotic manipulation with vision-language-action (VLA) models requires efficient inference over multimodal inputs, yet processing dense visual tokens increases computational cost. Existing training-free pruning methods often rely on model-internal computations, such as attention statistics or feature similarity, to estimate token importance. Meanwhile, visual signals must be compressed via a video codec before being fed into VLA models. Video codecs such as High Efficiency Video Coding (HEVC) encode spatial structure through coding unit (CU) partitions, providing a potential signal for token selection without additional neural computation. Motivated by this observation, we propose CP-VLA, a training-free visual token pruning framework guided by coding priors. CP-VLA extracts CU partition depths from HEVC streams and aligns them with the visual token grid to obtain patch-level scores. It then combines depth-based ranking with a spatial coverage constraint to select tokens before they enter the VLA backbone. A fallback mechanism preserves the full visual input for keyframes and when coding priors are unavailable or unreliable. Experiments on four LIBERO suites demonstrate that CP-VLA reduces inference latency (e.g., $1.81\times$ speedup on OpenVLA-OFT) while maintaining competitive task success rates relative to existing pruning baselines.

---


### 403. [Evaluation of Multilingual Competence in Multi-Turn Instruction Following for Low-Resource Languages](https://arxiv.org/abs/2612.22364)

**<font color=#1a73e8>作者：</font>** Alban Manishimwe, Katushabe Calorine, Jagwara Eric Ofuono  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multi-turn instruction-following benchmarks are predominantly evaluated in English, leaving large language model behavior in many African languages insufficiently examined. We build parallel Swahili, Luganda, and Kinyarwanda versions of 80 two-turn MT-Bench items and compare one proprietary generator with two open-weight Qwen2.5 models. We score 2,560 item-turn responses using a single LLM judge. The proprietary model attains mean scores of 8.58-8.99 across the four languages, while the Qwen models score 5.79-6.35 in English and 1.18-2.71 across the three African languages, indicating a substantial cross-lingual gap. Increasing Qwen model size from 7B to 14B improves mean scores by 0.56 in English and 0.47 in Swahili, but by only 0.05 in Luganda and 0.06 in Kinyarwanda.

---


### 404. [DescripTok: Making Vision Tokens Human-Readable](https://arxiv.org/abs/2612.22368)

**<font color=#1a73e8>作者：</font>** Amin Parchami-Araghi, Sukrut Rao, Thomas Wimmer 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large Vision-Language Models (LVLMs) have shown remarkable performance across many visual understanding tasks, yet their visual representations remain opaque. Having transparency on these representations is particularly important since these models may hallucinate and produce incorrect or even unsafe responses. Efforts have aimed to interpret these representations, e.g., by extracting concepts using probes or by mapping them to bags of words. Yet, the interpretability of such explanations and thus their utility for understanding and controlling the representation remain limited. In this work, we propose DescripTok, a learnable text bottleneck that makes the semantics of opaque vision tokens human-readable by representing each visual token as a free-form natural language description. To this end, we propose a novel text bottleneck consisting of a token describer and a token encoder, along with a learning paradigm that provides interpretable and expressive text descriptions. We show that DescripTok enables significantly improved fine-grained inspection of visual tokens as well as open-vocabulary steering of visual representations, while retaining competitive performance on downstream tasks when applied to vision encoders of Qwen2.5-VL-7B or InternVL3.5-8B. Beyond LVLMs, we show that DescripTok can be applied to state-of-the-art vision encoders to perform tasks such as open-vocabulary segmentation. In summary, DescripTok enables fine-grained natural language descriptions that enable human interpretation and control of opaque vision representations.

---


### 405. [HiDream Video: Advancing Physical and Causal Intelligence from Native Generation to Agentic, Programmable, and Interactive Worlds](https://arxiv.org/abs/2612.22396)

**<font color=#1a73e8>作者：</font>** Hao Ai, Qi Cai, Jingwen Chen 等 23 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video-generation intelligence depends not only on visual fidelity, but on faithful physical dynamics and causal consequences. This report introduces a series of HiDream Video models, namely \textbf{HiDream-O1-Video} and \textbf{HiDream-A1}, as complementary paths toward this objective. HiDream-O1-Video develops learned event coherence through multi-level causal binding at the levels of structure, distribution, and preference: event orchestration, native text--video--audio generation under synchronized audiovisual supervision, and diffusion reinforcement learning with multimodal rewards. It supports content-adaptive 5--20-second generation at 1080p and ranks first on the VBench leaderboard with a Total Score of 89.74. In Artificial Analysis's Image-to-Video arena, HiDream-O1-Video-1.1 ranks fourth without audio (1131 Elo) and ninth with audio (1129 Elo). HiDream-A1 extends the same objective to agentic, programmable, and interactive worlds. A coding agent constructs executable environments, and modify entity states, physical parameters, and behavior rules. Successive interventions update a persistent world state. Semantic rollouts guide video diffusion, while entity-grounded World Memory supports visual continuity. We specifically construct a new \textbf{API World Bench} to evaluate physical consistency, causal response, and counterfactual behavior in video generation across 38 task families and 1,064 episodes.

---


### 406. [No Forgetting to Recover: A Calibration Battery Dissolves the Apparent Training Dynamics of Iterating Judge-Label DPO](https://arxiv.org/abs/2612.22409)

**<font color=#1a73e8>作者：</font>** Dongwu Qian  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Using an LLM judge's preference labels directly as DPO training pairs (no reward model) yields judge-visible style gains on a 0.6B model in one round. Three follow-up questions - iteration, domain expansion and forgetting, co-adaptation vs. data coverage - were answered by three controlled rounds under a naive evaluation protocol (pairs up to 100 characters apart, single-session double pass), producing a coherent narrative: iteration works (0.800), domain-restricted training erases the old domain (0.526) while scoring perfectly on its own (1.000), and mixed replay restores both (0.739/0.889). We then calibrated the instrument. A four-part battery - (i) direction-balanced matched pairs (<=60-char gap, 48-pair target), (ii) re-judging the same original pairs in a fresh judge session, (iii) equal-budget single-domain factorial arms, (iv) a 359-pair label-stability re-judge - dissolves the narrative. The 93 re-judged pairs contain zero win-to-loss flips, and the 'forgetting' losses concentrate (6/9) in pairs where the trained model ran 61-200 characters longer - the judge's strongest shorter-preference band, where the re-judge recovers two of the six. Under matched pairs the old-domain gate moves 0.526 to 0.865 [0.719,0.979], and the factorial shows gains in all six cells. What survives: single-round gains are robust under both protocols (0.771/0.844); increments track annotation volume, not domain (mixed 217-pair arm vs. round one 0.646); cross-domain transfer is free (the new-domain-trained arm scores 0.948 on the old domain); the boundary is scale, not domain (same-policy 4B 0.766 vs. cross-scale labels 0.375). We distill an error model - a systematic length channel plus session drift (retention 0.721, flips 9.7%) - and recommend the battery before any training-dynamics claim from judge win rates. Nineteen calibrated gates and 2,395 judge annotations are released as RA-Eval v0.2.

---


### 407. [A fixed-landmark approximation of the maximum mean discrepancy: guarantees and position among MMD estimators](https://arxiv.org/abs/2612.22417)

**<font color=#1a73e8>作者：</font>** Jan Kohout  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> This report is a follow-up study to the paper "Network traffic fingerprinting based on approximated kernel two-sample test" (Kohout and Pevný, IEEE TIFS, 2018), which introduced an approximation of the maximum mean discrepancy (MMD) under the name AMRep and applied it to network traffic only. The report was prepared with the help of the AI system Claude. AMRep replaces the MMD between two samples by the Euclidean distance between two fixed-length vectors: the kernel mean embedding of each sample is projected onto the span of the kernel functions at landmark points that are fixed in advance and shared by all samples. This report treats it as a general-purpose approximation of MMD. It proves that the approximation is a lower bound on MMD with an exact error identity, a computable per-sample certificate and a sharp a priori bound for landmarks that form a cover. It places the construction among other estimators of MMD by cost, error statement and parameters, and compares it with other embeddings of samples on synthetic data and on thirteen public data sets. AMRep is the embedding to use when many samples are compared with one another, the landmarks can be built from representative data, and the certificate of fresh samples is small: whenever its mean was at most 0.15, with cover or k-means landmarks, the squared distance was within 5% of the squared MMD and closer to it than random Fourier features of the same length. Where the certificate stays above 0.3, random features are closer to MMD. Neither the number of coordinates nor the size of a cover predicts which case applies. Landmarks placed by k-means reach a given accuracy with fewer landmarks than the cover of the original paper.

---


### 408. [Cross-Lingual Equity in LLM Phonological Competence: G2P and IPA Comprehension](https://arxiv.org/abs/2612.22457)

**<font color=#1a73e8>作者：</font>** Qi Li, Peida Miao, Tao Ji 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> How equitably do large language models (LLMs) produce and interpret phonological representations across languages? We evaluate nine LLMs on grapheme-to-phoneme conversion (G2P) in 108 languages. In 60 of these languages, six models also answer matched reading comprehension questions. Each item appears in standard orthography and in a version with the passage, question, and answer options transcribed in the International Phonetic Alphabet (IPA). The seven core models rank languages almost identically by phoneme error rate (Kendall's $W = 0.910$), with substantially higher error rates in low-resource languages. Language family accounts for the largest share of explained variation in G2P error. All six models answer fewer questions correctly in the IPA condition, with mean accuracy losses ranging from 2.2 to 32.0 percentage points. Across languages, these losses correlate strongly with mean G2P phoneme error rates (Spearman's $\rho = 0.764$). Verbalized confidence tracks how closely transcriptions match the reference. Yet among responses with reported confidence of at least 90%, exact-match accuracy averages only 39.9% across the seven core models. High-confidence responses are especially unreliable in low-resource languages. Five examples in the target language narrow the estimated absolute gap in phoneme error rates between low- and high-resource languages in all seven models. One model upgrade narrows this gap while widening the gap in whole-word errors. Evaluations of cross-lingual equity should report which languages benefit from model improvements and how conclusions vary across metrics.

---


### 409. [EarthArena: Benchmarking Agents on Real-world, Long-Horizon Scientific Tasks in Earth Observation](https://arxiv.org/abs/2612.22462)

**<font color=#1a73e8>作者：</font>** Bingxian Wu, Zhounan Yu, Jin Bai 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Scientific investigations in Earth observation (EO) rely heavily on rigorous spatiotemporal reasoning and physical modeling, combining multi-source heterogeneous sensor data, geospatial processing pipelines, and interdisciplinary analysis into long-horizon workflows with interdependent stages. Spatiotemporal misalignments, preprocessing errors, and physical inconsistencies can propagate through these workflows and undermine scientific conclusions. Yet existing benchmarks provide limited evidence of whether AI agents can maintain scientific validity throughout realistic EO investigations. We introduce EarthArena, a benchmark comprising 129 executable tasks derived from 36 peer-reviewed publications across diverse EO domains. Each case organizes interdependent tasks around a scientific question, with reference results and human-reviewed rubrics for evaluating answers, intermediate artifacts, and execution evidence. Scientific feedback supports revision after an unsuccessful initial submission, with at most two submissions per task. Across six models and three agent harnesses, the best-performing configuration achieves a case-averaged Rubric score of 43.92, indicating substantial room for improvement. Further analyses suggest that visual access can support geospatial data interpretation and result verification, while performance varies with context management, scientific feedback, and domain tool availability. Model rankings also shift across harnesses, underscoring the importance of evaluating the complete agent system. Together, these findings highlight the need for stronger visual understanding and harnesses tailored to scientific workflows to advance AI agents in Earth observation.

---


### 410. [CASCADE: Calibration-Aligned, Structure-Aware, Self-Consistent Refinement of Noisy Knowledge Graphs](https://arxiv.org/abs/2612.22468)

**<font color=#1a73e8>作者：</font>** Haji Gul, Piotr Koniusz  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Knowledge graphs (KGs) are contaminated by erroneous triples that degrade downstream tasks such as Knowledge Graph Completion (KGC). Existing LLM-based cleaners rely on a single greedy judgment, accept uncalibrated answers, and refine triples using semantic similarity alone, neglecting uncertainty and graph structure. We propose CASCADE (Calibration-Aligned, Structure-Aware, Self-Consistent Adaptive Detection and rEfinement), a neuro-symbolic framework that (1) aggregates K stochastic self-consistency reasoning chains into a soft vote, using disagreement entropy as an uncertainty signal; (2) fuses the LLM vote with GNN-style structural plausibility and calibrates the result to minimise Expected Calibration Error (ECE); (3) uses an adaptive abstention gate to defer low-confidence decisions for review; and (4) refines flagged triples using semantic similarity, structural plausibility, and LLM agreement, committing a correction only when it clears an acceptance threshold. On WN18RR and FB15k-237 under 10%, 20%, and 30% injected noise, CASCADE improves noise-detection F1 over the strongest prior LLM-based detector (LLM_sim) by up to 2.7 points, reduces ECE by 70%, and lifts refinement accuracy by 4 to 6 points. It yields the best downstream KGC performance among all evaluated noise-handling baselines, most notably under high-noise conditions, where reliable uncertainty estimates matter most.

---


### 411. [QuERA: LLM-Augmented Selective Noise Detection for Cost-Aware Knowledge Graph Quality Assurance](https://arxiv.org/abs/2612.22469)

**<font color=#1a73e8>作者：</font>** Haji Gul, Piotr Koniusz  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Knowledge graphs (KGs) support many applications, such as question answering, recommendation systems, and retrieval-augmented generation. However, they often contain semantic noise, which refers to incorrect but seemingly reasonable facts (triples). Detecting these errors at scale is difficult because manual verification requires significant time. Although tri-embedding ensembles such as TREND (Tri-embedding Noise Detection) improve automated detection, they have various limitations: (i) they rely only on structural embedding signals and overlook the world knowledge captured by large language models (LLMs); (ii) they produce uncalibrated scores and cannot express uncertainty; and (iii) they require manual review of all flagged triples, keeping review costs proportional to the number of flagged triples. This study introduces QuERA, a neuro-symbolic detector that combines LLMs with KG reasoning. QuERA (a) combines KG embeddings with a retrieval-augmented LLM-based evidence verifier, (b) estimates the probability of noise and the level of uncertainty using a deep ensemble, and (c) uses a selective-routing strategy to forward only uncertain triples for further review. QuERA is evaluated on FB13 and WN11 using 10%, 20%, and 40% injected semantic noise. It achieves an average detection accuracy of 90.7%, outperforming TREND (87.1%) and KG-BERT (86.4%), with greater improvements at higher noise levels. It also reduces the Expected Reliability Error from 8.7% to 2.3%, nearly halves the Area Under the Risk-Coverage Curve (AURC) from 0.062 to 0.030 compared with a confidence-based approach, and reduces the number of triples requiring review by 60-68% while maintaining high KG accuracy after review. QuERA thus advances cost-aware, trustworthy KG quality assurance and operationalizes the LLM-based validation direction that prior work identified as future research.

---


### 412. [Rubric-as-a-Variable: A Large-Scale Controlled Study of Rubric Design Properties and LLM-Judge Reliability](https://arxiv.org/abs/2612.22475)

**<font color=#1a73e8>作者：</font>** Chao Li, Yingying Yu, Ruixia Sheng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Rubric-based LLM judges now grade benchmarks and supply rewards for training. How the rubric is written is left uncontrolled, and its effect is hard to isolate because verdicts also change under a rerun or a paraphrase. We propose a controlled-rewrite design with a five-vote measurement framework. Five rewrite operators each violate one writing property of a well-formed criterion, humans judge every rewritten criterion, and a paraphrase control sets the zero point. Five human votes per item suffice to estimate the error that all judges share, which judges alone cannot identify and adding judges does not remove. On 4,875 items from 240 Chinese tasks, judged by nine LLM judges and five annotators, compounding, subjectivizing, and context-removal rewrites make a judge change 4.4, 7.3, and 3.0 percentage points more of its verdicts than paraphrase does, and compounding and coarsening nearly double its error against humans. Judges err together, the original criteria included: where all five annotators agree, the majority of nine judges removes only about 50% of the disagreement with humans, against 82%-89% if judges erred independently given item difficulty. The human reference is itself uncertain: annotators re-judging the same item flip 8.6% of the time, 2.6-3.1 times as often as rerun judges. The results tell rubric authors which defects to fix first and let maintainers estimate a panel's shared error from five human votes per item on a sample.

---


### 413. [Borrowing Another Model's Eyes: Zero-Shot Cross-Modal Transfer to Text-Only LLMs](https://arxiv.org/abs/2612.22508)

**<font color=#1a73e8>作者：</font>** Adrian Catalan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Even when two language models are trained separately, their internal states can still line up. This can be achieved by using a simple linear map: letting one model use another model's hidden states to recall facts without any training (Plato's Key). Until now, this has only been tested on English text. In this work, we ask a simpler question: can a text-only LLM answer a question about an image it never saw, using hidden states from a vision-language model (VLM) of another family? Using one rotation and one scale factor fit only on 825 text facts, we pair two open VLMs with three frozen text-only models. When testing, the VLM sees a photo of a country flag or a landmark with no name in the prompt, and we drop its rotated visual vector into the blind LLM. Selecting the donor layer on 59 validation images, this text-only zero-shot map reaches 39.0% Top-1 accuracy out of 50 choices on 59 unseen test images in Gemma-2-9B-it, plus an exploratory peak of 30.5% in Llama-3.1-8B-Instruct, while shuffled, gray, and random-rotation controls stay under 7%. In a separate visually calibrated experiment that subtracts one constant vision-to-text shift estimated on 59 validation images, accuracy rises to 42.4% Top-1 and 15.3% first-token exact match in Gemma-2-9B-it, and Gemma-4-E4B-it also transfers above controls.

---


### 414. [VideoLedger: Index-and-Revisit Memory for Long-Horizon Video Stream Understanding](https://arxiv.org/abs/2612.22519)

**<font color=#1a73e8>作者：</font>** Yikun Liu, Haicheng Wang, Fan Zhang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large multimodal models (LMMs) remain limited when reasoning over continuously growing visual histories spanning hours, weeks, or months. Reprocessing the accumulated video for every new question becomes increasingly impractical, while relying on compact memory alone risks losing details that may become decisive for future questions. We introduce VideoLedger, a training-free framework that follows an index-and-revisit paradigm for long-horizon streaming video understanding. As each clip arrives, VideoLedger appends timestamped visual narratives and audio transcripts to chronological Markdown timelines, forming a question-agnostic index linked to the source video. At question time, an off-the-shelf LMM navigates the index using only standard file operations (lookup and scoped reading) and selectively revisits timestamp-linked source clips when the textual records are insufficient. This design separates efficient long-range evidence navigation from fine-grained visual verification. Stored as persistent text outside the active reasoning context, the index is naturally harness-friendly and remains accessible after context compaction, without a learned retriever or graph traversal. Notably, this simple navigation interface proves highly effective: across ten hour-, week-, and month-scale benchmarks, VideoLedger achieves the best results among compared methods in ultra-long, robot-centric, and general long-video settings, with consistent gains across Qwen, GPT, and Gemini backbones. Further analyses show complementary benefits from textual and revisited visual evidence, accurate temporal grounding, and a favorable accuracy-latency trade-off.

---


### 415. [Scene by Scene: A Dataset and Novel Multimodal Models for Movie Scene Segmentation](https://arxiv.org/abs/2612.22523)

**<font color=#1a73e8>作者：</font>** Manshika Charvi Bissessur, Mangal Prakash, Cheng Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Scene segmentation, the task of partitioning a movie into coherent narrative units, is an important step in film analysis and benefits various downstream tasks. However, existing datasets for training and evaluating scene segmentation are limited in scale and often contain noisy annotations that favour local visual changes over narrative coherence, providing misleading signals for assessing research progress. In this paper we make four contributions on scene segmentation: first, we propose an automated language-based scene segmentation pipeline that uses LLMs to segment scripts into scenes based on slug lines. Second, we use this pipeline to curate a large scale dataset, Scene-by-Scene (SbS), consisting of 460 full-length films with scene segmentations covering a diverse set of genres. We also provide the script to video alignment for this dataset, and a subset of the test partition that is independently annotated by three humans and is used to assess the SbS quality. Third, we show that, in contrast to previous findings, non-speech audio can be used to improve the quality of scene segmentation models by exploiting acoustic cues that help capture continuity across visually distinct shots. We show that state-of-the-art scene segmentation performance is obtained across six models by training on SbS and also by augmenting the model architectures to ingest audio. Finally, we show that downstream applications, including long-form video understanding, have improved performance for models trained on SbS.

---


### 416. [Hierarchical LLM-as-a-Judge for Enterprise Model Governance: Risk-Aware ML Release Decisions through Context Engineering](https://arxiv.org/abs/2612.22542)

**<font color=#1a73e8>作者：</font>** Sumit Wadhwa, Victor Caetano, Ehsan Davani 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Enterprise machine learning (ML) governance requires interpreting thousands of monitoring signals to assess release readiness. Although metric generation is increasingly automated, evidence interpretation, diagnosis, and release decisions remain largely dependent on human expertise. We present a hierarchical LLM-as-a-Judge framework for risk-aware ML release governance, representing, to our knowledge, one of the first reported industrial deployments of this approach across a portfolio of predictive ML models. A deterministic context-engineering layer calibrates approximately 1,000 signals per model against historical behavior and prioritizes them into structured scorecards. Three LLM stages perform model-level evidence synthesis, cross-model portfolio reasoning, and diagnostic assessment, incorporating portfolio-level findings into individual Go, Conditional-Go, or No-Go recommendations. Human reviewers retain final release authority. Across the same approximately 200 release decisions evaluated under three configurations, the full framework improves Go precision from 57% to 96% and Go recall from 17% to 80%, while reducing deferrals from 65% to 11% relative to naive prompting, with only one incorrect Go recommendation where the relevant evidence was available to the agent. In an enterprise deployment spanning approximately 40 models, committed portfolio review turnaround decreased from weeks to days with the same review team. We provide a statistical formulation, a hierarchical governance algorithm, an evaluation protocol, and safeguards designed to mitigate automation bias and preserve localized exceptions. The framework extends LLM-as-a-Judge to quantitative ML lifecycle management and demonstrates the potential of context engineering for scalable, human-supervised model governance.

---


### 417. [Reconstructing Corporate Climate Disclosure Scores from Public Rules and Coarse Labels](https://arxiv.org/abs/2612.22546)

**<font color=#1a73e8>作者：</font>** Lei Zhang, Di Wang, Yi Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Carbon Disclosure Project (CDP) operates the world's largest corporate environmental disclosure system, and its climate scores, which assess self-reported disclosures and climate management practices, inform investment and procurement decisions. Each score involves hundreds of interdependent criteria across four ordered levels. Automating this process presents two challenges: 1) fine-grained public scoring rules are paired with coarse company-level supervision, with no intermediate scoring outcomes available, and 2) scoring requires heterogeneous operations, ranging from deterministic rule execution to semantic judgments under partial evidence. We present PRISM-CDP, which combines explicit execution of public scoring rules with evidence-grounded interval modeling and company-level calibration to reconstruct official scores under coarse supervision. It compiles scoring rules into an executable graph, represents deterministic outcomes as singleton intervals, and uses quotation-validated LLM judgments to narrow unresolved score intervals. These intervals propagate through the scoring hierarchy into a company-level process state, from which a probabilistic calibrator learns the mapping to official scores, including the effects of published thresholds and essential criteria not yet encoded in the graph. On a corpus of 4,312 companies, PRISM-CDP achieves higher ordinal agreement with official scores than baselines based on metadata, response text, disclosure coverage, and an LLM-generated rubric, with its best variant significantly outperforming the strongest baselines. Further analyses demonstrate that process-aligned interval representations provide predictive information beyond disclosure coverage and remain effective with limited training labels.

---


### 418. [Testing Context Compression for Long AI Agent Runs: An Evidence-Retention Benchmark](https://arxiv.org/abs/2612.22551)

**<font color=#1a73e8>作者：</font>** Anton Sokolov  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> An AI agent that works on a task for hours reads far more than it was asked, and compressing that material decides what evidence it can still see. Tokens removed against a task score, the usual evaluation, does not say which evidence was lost or on what material. Each case carries a gold set naming the evidence an answer must rest on; cases range from short documents to long public records of a coding agent at work. We hold every compressor to about the same savings, let agent command-line tools answer in one turn from the compressed material, and score the evidence that survived compression separately from the answer, by a lexical rule and by blind language-model judges, with two human raters reviewing the judges' verdicts on a sample. At the same savings the share of evidence kept ran from none to all of it, and which method kept most depended on where the evidence sat: marker-based filters kept marked logs and code, record-aware preservation kept structured records, no method kept more than about two thirds of the facts spread through prose, and positional truncation kept most of it in long agent records where the decisive names recur. A workload taxonomy with six predictions was frozen before a second batch of runs under two model tiers; analyzed together with the first, the method order reproduced under all four answering configurations on the cases both batches share; one prediction held as written, two held on answer quality but not on retention, one was inconclusive and two did not hold. A model-written summary of the agent records added names the records never contained, and a learned token pruner kept few phrases verbatim yet, by the lexical answer score, let the agent answer almost as well. The protocol, cases, gold sets, frozen predictions and the record of every run are released, so that others can measure their own compressors on their own material in the same terms.

---


### 419. [4DCodeArena: Benchmarking Coding Agents for Executable 4D World Modeling](https://arxiv.org/abs/2612.22564)

**<font color=#1a73e8>作者：</font>** Zheng Jiang, Dongyu Chen, Rui Zhu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Coding agents can now write executable programs that synthesize three-dimensional scenes and animations. Visually grounded 4D world modeling, however, demands more than matching a single view or scripting a detached motion: an agent must reconstruct an observed 3D scene and then evolve that same world toward a new goal. A scene that looks right from the opening camera can fall apart once motion begins, and an animation that reaches its target can still contradict the observed structure or its own history. Existing benchmarks largely test static procedural modeling, replay of motion already present in the input, or text-only simulation without visual grounding. We introduce 4DCodeArena, a benchmark of 158 tasks (79 image-conditioned and 79 video-prefix tasks) spanning seven scene domains and six task families. Given a visual reference and a goal-focused English specification, an agent works in an isolated container for up to four hours to build an editable Blender scene and render its evolution. Video tasks additionally require reconstructing the full observed prefix in 3D and continuing across the observation boundary while preserving identities, motion phases, and prior state changes. A sealed verifier scores each submission on 4,233 graded atomic checks that separate World Construction from World Transition, combining deterministic Blender program checks with a fixed multi-view visual judge. Evaluating frontier model-harness systems reveals a wide capability gap between the strongest and weakest agents. Weaker systems often produce animations that run but rest on collapsed 3D layouts, while contact-rich physical causality remains the hardest dimension for every system. Even the strongest agents rarely deliver fully defect-free worlds, leaving substantial headroom for future work.

---


### 420. [Keep the Recent, Tier the Past: Bounded KV Memory for Streaming Video with Hybrid VLMs](https://arxiv.org/abs/2612.22581)

**<font color=#1a73e8>作者：</font>** Xiaohan Wang, Ziyu Xu, Chenlong Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A video stream can continue indefinitely, yet memory is always limited. The key challenge for a video assistant lies in determining what to retain and what to discard. We first examine the hybrid architecture of the Qwen3.5 series, which combines Gated DeltaNet layers with full-attention layers. Our study shows that retaining even randomly selected older key-value (KV) entries in full-KV attention layers improve question answering, despite the recurrent state having processed the entire stream. However, existing token importance scores exhibit distinct retention bias, allowing scoring preferences to directly shape which periods remain represented when historical entries compete in a single pool. We therefore introduce Varve, a training-free, query-independent KV-retention policy that allocates historical memory across age ranges before selecting tokens by importance. At matched memory on Qwen3.5-9B, Varve ranks first or second across seven benchmarks against 6 KV-compression baselines, achieving 67.1% on Video-MME and 69.9% M-Avg on MLVU. Memory sweeps show that it retains 90% of full-KV accuracy at 18.3$\times$ compression on DelayRecall and 8.2$\times$ on a CG-Bench development subset. This work highlights explicit temporal coverage as a design consideration, paving the way for future bounded-memory streaming systems.

---


### 421. [Social Media Analysis in the Transformers Era: Insights and Recommendations from a COVID-19 Case Study on Multilingual Sentiment Analysis](https://arxiv.org/abs/2612.22583)

**<font color=#1a73e8>作者：</font>** Tristan Naidoo, Neil Ferguson, Jose Camacho-Collados  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Sentiment analysis is widely applied to social media data in interdisciplinary research, including public health. Despite recent advances in NLP, many such analyses still rely on traditional methods, such as lexicons, highlighting a disconnect between non-expert users and NLP research. To address this gap, we provide recommendations across various categories to support non-expert users in selecting appropriate methods. These recommendations are informed by a COVID-19 case study that we conducted, which reflects a real-world applied setting. Using a curated, multilingual dataset of annotated tweets, we compare various commonly used approaches, including those based on transformer-based language models. Our findings show that fine-tuned encoder LMs offer the strongest performance, while LLMs remain competitive when prompted effectively. However, amongst other requirements, fine-tuning encoder LMs depends on the availability of sufficient data and expertise. In their absence, LLMs offer a viable alternative.

---


### 422. [Random-Token Replacement Shifts Grammatical Errors Toward Frequent Words](https://arxiv.org/abs/2612.22587)

**<font color=#1a73e8>作者：</font>** Wonsup Shin, Jingu Kim  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Random-token replacement and masking are input-corruption augmentations for pretraining autoregressive language models. Each lowers validation loss when the training data is heavily repeated. We show that replacement, unlike masking, shifts the grammatical errors of the model toward frequent words. Most of this shift arises because the model cannot see which tokens were replaced. We train models of 97M, 287M and 935M parameters on BabyLM Strict-Small, a 10M-word corpus, for 22 epochs. We test them on BLiMP minimal pairs. With a constant learning rate, replacement and masking lower final validation loss by similar amounts, but only replacement decreases BLiMP accuracy, by 1.9 to 2.9 points. On pairs in which word frequency alone favors the ungrammatical sentence, replacement decreases accuracy by 6.8 to 9.1 points, while on the other pairs it increases accuracy by 1.4 to 3.3 points. The shift is not limited to heavily repeated data. It appears after about 2 epochs, also on a 10 times larger corpus on which no corruption lowers validation loss. We further show that a trainable corruption marker at each corrupted position removes most of the shift, while the same marker at random positions does not. A Bayes-optimal analysis predicts the direction of the shift. When corrupted positions are invisible to the model, the loss-minimizing predictor gives less weight to tokens that are unlikely in their context. As the corruption rate approaches one, this predictor comes to score a whole sentence by word frequency alone, and in trained models the shift of replacement grows with the corruption rate. When input corruption inserts random tokens, the corrupted positions should be visible to the model.

---


### 423. [DriveRSI: Recursive Self-Improvement of World Action Models for End-to-end Autonomous Driving](https://arxiv.org/abs/2612.22613)

**<font color=#1a73e8>作者：</font>** Zhenjie Yang, Xinqi Wang, Haochen Tian 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World action models (WAMs) generate ego trajectories together with future scene dynamics, enabling them to anticipate the consequences of driving decisions. However, existing WAMs do not use their imagination for self-improvement: it serves only action generation, and post-training in driving relies on external rewards derived from hand-designed rules or separate simulators. Inspired by recursive self-improvement (RSI) in LLM-based agents, we present DriveRSI, an RSI framework built around a single WAM with a mixture-of-transformers (MoT) architecture. The WAM uses role-specific transformer weights and a joint attention for three roles: a policy that proposes candidate trajectories, a simulator that imagines the future associated with each trajectory, and an evaluator that assesses each candidate together with its imagined future. DriveRSI improves itself iteratively through a failure-set-driven two-step process: Failure Mining and Joint Post-Training. Specifically, it first probes the model on the training scenes and collects those on which it still fails, and then post-trains the policy on these scenes with Group Relative Policy Optimization (GRPO), while the evaluator is trained jointly with the policy on the same candidates and corresponding imagined futures. Each round re-selects the failure sets, increases the exploration strength and refines the evaluator, so that the model also improves its own improvement process. With a single trajectory and no video generation at inference time, DriveRSI achieves state-of-the-art (SOTA) results on four benchmarks: NAVSIM navtest with 92.1 PDMS (v1) and 91.8 EPDMS (v2), navhard with 40.1 two-stage EPDMS, and HUGSIM with a zero-shot closed-loop HD-Score of 45.1.

---


### 424. [Do AI Learning Modes Improve Learning Outcomes? An Empirical Study in AI Education](https://arxiv.org/abs/2612.22620)

**<font color=#1a73e8>作者：</font>** Wenhan Lyu, Tingting, Chung 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Commercial large language model (LLM) products provide learning modes that use questioning and staged explanations to support learning, but their contribution to students' independent understanding remains unclear. We examined Gemini's Guided Learning in two classroom studies, each with 54 students learning neural-network concepts. Study 1 compared Guided Learning with instructor-led teaching on neural-network fundamentals; Study 2 rotated condition assignments across cohorts and compared Guided Learning with Gemini's General Mode on recurrent architectures. Each session included a pretest, a worksheet activity, and an immediate individual post-test without external support. In both studies, Guided Learning cohorts scored higher on the worksheet (Hedges' g = 0.66), but lower on the post-test---13.0 percentage points below instructor-led teaching and 16.5 points below General Mode. Both gaps held after accounting for pretest differences. Students valued questioning and individualized explanations for review and self-assessment, but reported verbosity, prerequisite mismatches, and difficulty verifying diagrams and calculations. These results highlight the distinction between supported task performance and immediate independent performance. We discuss design implications for integrating learning modes into AI instruction, including prerequisite alignment, verifiable representations, and planned transitions to independent work.

---


### 425. [GLOBALVQA: Benchmarking Global Visual and Textual Perception in Vision-Language Models](https://arxiv.org/abs/2612.22627)

**<font color=#1a73e8>作者：</font>** Erfan Nourbakhsh, Mohammad Sadegh Sirjani, Mimi Xie 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language Models (VLMs) are now ubiquitous for visual and textual understanding, while almost every VLM derives the encoding of both modalities from Vision Transformer (ViT) and its variants. These architectures encode visual features locally as patches, inspired by tokens for textual data, which presents challenges in preserving global visual perception. To address this gap, we introduce GLOBALVQA, a challenging benchmark that characterizes the capabilities of VLMs in preserving both global and local visual perceptions. It deliberately constructs global visual features from perceptual objects (e.g., words or symbols with globally arranged shapes). We further design ten Visual Question-Answering (VQA) tasks to evaluate the perception accuracy of both visual and textual features across twelve state-of-the-art VLMs. Systematic evaluation demonstrates that current models struggle with recognizing global visual objects, with the best model achieving only 70.7% accuracy under assisted conditions (e.g., zooming out), while human annotators achieve 98% accuracy. GLOBALVQA highlights the limitations of VLMs in global perception and suggests potential future improvement directions.

---


### 426. [AS1Bench: Evaluating System-One Decisions Across the Agent Lifecycle](https://arxiv.org/abs/2612.22634)

**<font color=#1a73e8>作者：</font>** Zifei Shan, Yao Zhou, Haolin Yan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agentic systems make numerous local decisions throughout execution, such as skill selection, memory relevance, rubric grading, response verification, and safety checks. The rise of System-One decision models opens new opportunities for agents in both efficiency and effectiveness, but an agent-native benchmark spanning this entire lifecycle is missing. We present AS1Bench, a benchmark organized around the agent lifecycle with a common interface. The benchmark contains 15,696 text items across 8 domains and 80 tasks, with each item typed as categorical selection, binary judgment, or ordinal scoring. The tasks are adapted from established benchmarks, generated from programmatic rules, or extracted from agent trajectories and open-environment rollouts. For dataset quality control, we use two frontier language models to verify items through unanimous agreement, enforcing three-way agreement with reference labels where available. We evaluate 18 open-weight and proprietary decision models, with aggregate accuracy ranging from 44.3% to 76.2% with substantial headroom across both open and proprietary systems. Seventeen of the 18 decision models score lower on agent-native items than on adapted items, with the gap concentrated in long-trajectory completion verification. Multi-step failure localization and execution reflection triggering also remain key bottlenecks. At four matched parameter scales from 2B to 27B, the strongest dedicated decision model exceeds the corresponding direct-output Qwen3.5 judge by 6.0-8.3 percentage points. We release the benchmark, predictions, and scoring code to support evaluation of System-One models for agents.

---


### 427. [Under the Streetlight: Comparing Security Research Attention with Exploitation Records](https://arxiv.org/abs/2612.22662)

**<font color=#1a73e8>作者：</font>** Sidnei Barbieri, Ágney Lopes Roth Ferraz  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Switching exploitation records reverses the apparent gap between research attention and observed exploitation for network edge appliances. We classify the primary targets of 6,098 papers from four security venues. Among papers assigned to eight attack surfaces, edge appliances account for 6.0% under Qwen and 6.5% under Mistral. Their share is 17.2% in the U.S. Cybersecurity and Infrastructure Security Agency's Known Exploited Vulnerabilities catalog (KEV) and 2.0% in Google Project Zero's record of in-the-wild zero-days, using the same eight surfaces.
Matching the edge share alone can hide differences elsewhere. One author labeled 120 randomly sampled papers without seeing model outputs. After calibration, both models' distributions still diverge from KEV by more than the 95th percentile under KEV resampling. We ask how many original labels must change if detection probabilities can vary twofold across surfaces. For Qwen, 67 changes suffice to align the edge share. Reaching the resampling benchmark across all eight surfaces takes at least 408 changes for Qwen and 172 for Mistral. Estimated disagreements exceed both thresholds. Yet within those budgets, the category changes observed in the sample cannot close the gap for either model, even if repeated. Neither model assigned a sampled paper to industrial control. Allowing unrestricted corrections to that category in addition to the observed changes closes the gap. A team choosing a testbed should therefore select a record that represents its users and audit rare categories before attributing the gap to research priorities.

---


### 428. [Do We Need Specialized Prompt Optimizers Anymore? A Prompt Harness for Turning Coding Agents into Prompt Scientists](https://arxiv.org/abs/2612.22663)

**<font color=#1a73e8>作者：</font>** Sanket Badhe, Deep Shah, Nehal Kathrotia 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Automatic prompt optimization typically relies on specialized search algorithms designed specifically for instruction space. We ask whether an off-the-shelf coding agent, equipped only with standard file and shell tools, can replace dedicated prompt optimizers under bounded evaluation budgets. Empirically, existing approaches exhibit complementary failure modes: specialized optimizers routinely overrun evaluation caps and bloat prompts, whereas unconstrained coding agents overfit to training traces and copy sensitive examples into the prompt. We introduce \textbf{PS-Harness} (Prompt Scientist-Harness), a lightweight execution environment that bounds an off-the-shelf coding agent through structural length constraints, paired micro-batch screening, and sequential validation racing. Across diverse benchmarks and model families, PS-Harness matches or outperforms specialized prompt optimizers under tight budgets while enforcing strict budget compliance, producing compact instructions, and eliminating training-data memorization.

---


### 429. [RSI-Audit: Measuring Frontier Agents on Auditing RL Environments for Recursive Self-Improvement](https://arxiv.org/abs/2612.22670)

**<font color=#1a73e8>作者：</font>** Zhengyan Shi, Yixuan Su, Anqing Zheng 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Automated evaluation and reinforcement learning (RL) rewards are a primary driving force of recursive self-improvement (RSI), yet as large language models (LLMs) generate benchmarks and RL environments faster than humans can validate them, ensuring their correctness has become a critical bottleneck. Left unchecked, flawed environments distort evaluation signals and corrupt RL training rewards, misdirecting self-improvement. We introduce RSI-Audit to measure autonomous auditing of benchmarks and training environments, curating 40 long-horizon software engineering environments where grader rejections can be verified by code execution and an LLM agent is tasked with outputting the exact set of unfair tests: tests that pass under one reference solution yet falsely reject other valid solutions with zero reward. Every unfair-test label is backed by a concrete valid solution that satisfies the prompt, codebase, and domain conventions yet fails the test, without relying on LLM-judge prompts or cross-model voting. Across 26 frontier LLMs paired with their agent harnesses, Claude Fable 5.2 (max) reaches 57.5% Pass@1 but costs $111 per audit (1.27M output tokens), followed by Claude Opus 5.5 (max), Gemini 4 Neon (xhigh), and Gemini 4 Carbon (high) at 45.0%, 45.0%, and 43.3% Pass@1 (60.0%, 52.5%, and 52.5% Pass@3), seven models at 23.3%--30.0%, and fifteen models at 10.8%--22.5% (vs. 15.0% for an always-empty baseline). These results show that even today's frontier coding LLMs are not yet reliable environment auditors, motivating explicit methods and training to audit benchmarks and training environments as RSI scales across domains.

---


### 430. [Coda: Efficient Long-Context LLM Serving via Lossless KV Cache Offloading](https://arxiv.org/abs/2612.22688)

**<font color=#1a73e8>作者：</font>** Yikang Yue, Yuqi Xue, Chen Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Long-context LLM inference rapidly exhausts GPU memory capacity as the KV cache grows with sequence length. While KV cache offloading can expand GPU memory capacity using host memory (i.e., hierarchical KV caching), the host-GPU interconnect bandwidth is the bottleneck. To overcome this, existing offloading systems propose to reduce the KV cache loading traffic via lossy sparsity or quantization. However, this can significantly hurt token generation quality.
In this paper, we present Coda, an inference engine that co-designs self-speculative decoding with hierarchical KV caching, with the observation that self-speculative decoding with sparse attention can enable efficient, lossless offloading by keeping a small KV subset in GPU memory during drafting, and only loading the full KV cache from host memory once per verification pass. To best utilize the host-GPU interconnect link bandwidth with large KV cache transfers while keeping KV pages small for drafting accuracy, we design a log-structured KV cache that organizes GPU memory into large, page-aligned segments for coalesced DMA transfers. To eliminate bursty KV fetch traffic during verification, Coda develops a bandwidth-aware request scheduler that mixes drafting and verifying requests in the same forward pass with balanced GPU compute and KV fetch time. To hide KV fetch latency with minimal memory overhead, Coda further introduces layer-pipelined KV prefetching that overlaps KV fetches and computation at layer granularity. We implement Coda within vLLM and evaluate it across diverse LLMs and long-context workloads on both PCIe-attached H100 NVL GPUs and an NVLink-C2C-based GH200 Superchip. Coda improves the token generation throughput by 1.30$\times$-2.79$\times$ on H100 NVL and 2.16$\times$-3.44$\times$ on GH200 over vLLM, while outperforming the state-of-the-art lossless KV offloading system by 23%-48%.

---


### 431. [Evaluating Recursive Self-Improvement for Agent Token Efficiency](https://arxiv.org/abs/2612.22689)

**<font color=#1a73e8>作者：</font>** Junle Li, Weijian Deng, Hehe Fan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Improving agent token efficiency requires more than shortening responses, as total cost depends on how the agent executes its workflow. Can recursive self-improvement (RSI) reduce this whole-task cost while keeping quality close to baseline? We adapt five representative methods to revise agent harnesses with the model fixed and select low-cost revisions under a quality constraint. Across five representative benchmarks with independent repetitions, three of the 15 method-benchmark pairs with candidates tested in both runs used fewer tokens at equal or higher mean test quality. AFlow cut token use by 79.7% on HotpotQA by sending fewer repeated demonstrations, while RRSI cut it by 22.7% on ALFWorld by shortening checker responses. Call counts changed little in both cases. On HotpotQA, initial AFlow revisions missed the quality threshold in both runs. Subsequent revisions met it and cut token use further. The benefit of inheritance over direct edits at equal cost remains open.

---


### 432. [FoldGI: Folding Iterative Optimization into Feedforward Prediction and Learned Refinement for Fast 2D Gaussian Image Representation](https://arxiv.org/abs/2612.22691)

**<font color=#1a73e8>作者：</font>** Yicui Shi, Wenxuan Yu, Yuhan Chen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 2D Gaussians offer an explicit image representation that is fast to render, but existing methods still need seconds of iterative optimization per image to reach high quality. To address this limitation, we propose FoldGI, which reaches high quality in less than one second by folding the iterative optimization into one feedforward pass followed by a few calls to a learned optimizer. The feedforward pass constructs an initial Gaussian representation by anchoring Gaussians on a regular grid and directly predicting their geometry and color with a fully convolutional network, thereby avoiding the nondifferentiable position sampling used in some existing methods. The initial representation is subsequently refined by the learned optimizer, which jointly updates all Gaussians based on rendering feedback. At each call, the image residual and Gaussian parameter gradients computed from the current rendering are fed into a shared update network that predicts bounded parameter updates. The cost of repeated rendering and gradient computation motivates our optimization folding strategy, which uses a frozen base optimizer trained with many small steps as the teacher and trains the student optimizer to reproduce the effect of multiple teacher steps in a single update. By treating the call index as a token position, we further adapt length extrapolation from large language models, allowing a single model to keep improving beyond the number of calls used in training. Experiments on four benchmark datasets demonstrate that FoldGI achieves the best MS-SSIM and LPIPS on every dataset, with competitive or superior PSNR and substantially shorter reconstruction times than existing methods.

---


### 433. [DEFECT: Query-Calibrated Mixed-Precision KV Cache Compression for Long-Context LLM Serving](https://arxiv.org/abs/2612.22714)

**<font color=#1a73e8>作者：</font>** Hongyu Su, Kun Quan, Shuai Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Long-context LLM serving is increasingly constrained by the memory capacity and bandwidth required to store and stream the KV cache. Existing low-bit KV-cache methods often apply rotations to keys or allocate precision heuristically for each key dimension, although key errors affect attention scores through the distribution of incoming queries and RoPE couples key dimensions in fixed two-dimensional pairs. We present DEFECT, a query-calibrated mixed-precision KV-cache compression system for efficient long-context LLM serving. DEFECT uses each pre-RoPE coordinate pair as the common unit for codebook learning, precision allocation, storage layout, and fused decoding. During offline calibration, it learns candidate two-dimensional codebooks for every RoPE pair and weights their reconstruction errors by query energy. A global allocation solver then assigns mixed precision across all heads under a configurable target key-cache budget. At runtime, DEFECT stores pair-major label bands and reconstructs keys inside a fused Triton attention decoder. At 2.13 bits per element (BPE) for the KV cache, DEFECT remains competitive with compressed baselines operating at 2.41--4.61 BPE on retrieval and reasoning tasks while reducing measured KV-cache storage by $7.33\times$ relative to the BF16 cache. On a single NVIDIA A800, end-to-end measurements show up to $1.59\times$ speedup at large batch sizes, while DEFECT supports longer contexts within the same memory budget. Overall, DEFECT offers a favorable rate--quality frontier for KV cache quantization.

---


### 434. [LLM Code Judging Declines Less Than Code Writing in Low-Resource Programming Languages](https://arxiv.org/abs/2612.22722)

**<font color=#1a73e8>作者：</font>** Aayush Neupane, Janak Sharma  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models write much worse code in low-resource programming languages, which have little public code to learn from. We ask whether they also lose the ability to judge code in these languages, that is, to tell a correct program from an incorrect one. We test six open models ranging from 2B to 27B parameters on HumanEval and MBPP problems across 18 programming languages from MultiPL-E. We find that writing accuracy falls steeply as public code becomes scarce, but judging skill falls much less. In the three rarest languages, OCaml, D, and Racket, Qwen3.5-9B retains only 26% of its Python writing accuracy but 76% of its Python judging skill. This gap is reliable for five of six models on HumanEval and all six on MBPP, and it shrinks as models grow. We also test whether judging can improve code generation. Among ten generated programs, selecting the compiling program with the highest judge score improves accuracy by up to 16 percentage points over random selection among compiling programs in the three rarest languages.

---


### 435. [ActiveTool Discovery and Retrieval for LLM Agents: From Relevance toExecution](https://arxiv.org/abs/2612.22756)

**<font color=#1a73e8>作者：</font>** Mohammad Asadolahi, Amirfarhad Farhadi, Azadeh Zamanifar 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLM agents discover tools in large catalogs such as Model Context Protocol (MCP) servers and Agent Skills, where the capabilities needed for execution may be semantically distant from the task description. We study active tool discovery as an acquisition-control problem, separating which capability to seek (target selection) from how to express the retrieval query (query rendering). We identify the Prerequisite Exposure-Selection Gap: when shown the inferred frontier of unmet prerequisites, LLMs given discretion select an on-frontier capability in at most 20% of decisions across the evaluated model families and reasoning-effort settings. Explicit instruction raises this rate to 77% in the main policy comparison. We formulate Execution-Grounded Capability Acquisition (EGCA), in which evolving execution dependencies determine which capability an agent seeks next. ToolDerive implements EGCA by reasoning backward from the goal when typed execution stalls, identifying an unmet input requirement and retrieving a tool that can supply it without a precompiled dependency graph. At fixed execution states and with identical query rendering, execution-derived targets recover more missing tools from reference routes than matched alternatives. In a prespecified intervention, shifting target selection from an LLM given prerequisite information to the dependency model raises PlanBench-XL task completion from 8.3% to 56.7%. In full-system evaluations with a 20-retrieval cap and the official scorer, ToolDerive solves 70.7% of tasks versus 17.3% for BRIA and 13.3% for MCP-Zero. On MCP-Atlas, it reaches 79.7% mean claim coverage versus 40.1% for BRIA and 54.7% for MCP-Zero.

---


### 436. [Would You Notice? How Users Respond When a Large Language Model Assistant Is Silently Updated](https://arxiv.org/abs/2612.22758)

**<font color=#1a73e8>作者：</font>** Zihan Chen, Di Zhu, Lei Nico Zheng  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Providers of AI assistants routinely replace the model behind an assistant's name without telling its users. Research on AI use, grounded in instance-based learning, holds that people learn a system from experience and adapt their use. We observe what users of a free chatbot service built on large language models did at seven unannounced replacements and two announced ones, dated by the service's public code history and observed in its public conversation logs (866,527 conversations, April 2023 to September 2024). The answers changed every time: a text classifier separates replies written before and after a replacement with an AUC of 0.70 to 0.88, against 0.57 at dates without one, while users' requests alone do not separate the two weeks. At single replacements, "As an AI language model" openings fell from 5.0% to 0.8% of first replies, and coding requests answered with code free of placeholders rose from 35.0% to 42.9%. Use did not follow. Across the five replacements of the GPT-4 model the share of conversations with a follow-up changed by +0.2 points, with the effect placed between -1.0 and +2.9 points, and experienced and first-time visitors responded alike. Visitors who had met the old model's gaps in code kept asking for complete code, and a search for remarks that the assistant had changed finds 11. Use did follow single answers: conversations that begin with a declining reply are 10.7 points less likely to continue. Use registered the answer at hand, not the model behind it: no visitor had enough conversations to tell the versions apart, and experience with the old model carried over in no way the logs can show. Measures of the answers flag 5 of the 7 silent replacements at a 5% false-alarm budget; measures of engagement flag none.

---


### 437. [Procedural VFX Generation with AI Agents](https://arxiv.org/abs/2612.22765)

**<font color=#1a73e8>作者：</font>** Yuekun Dai, Weifeng Chen, Yijun Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Professional visual effects (VFX) are authored as layered, procedural projects whose components, parameters, and timelines remain editable. Existing generative approaches instead synthesize flattened videos, limiting fine-grained control, reuse, and integration into authoring workflows. We introduce VFXGen, an agentic framework that generates editable 2D and 3D VFX directly as executable Adobe After Effects projects. VFXGen exposes projects through a structured JSON representation and decomposes generation into two stages: a Planner converts a text prompt and reference image into a compositional plan, and an Executor realizes the plan as operations and parameters that reconstruct a valid project. With the same base model, this structured-file interface reduces token consumption by about 90% and project complexity by 70 to 84% compared with GUI- or MCP-based interaction. Since high-quality artist-authored After Effects projects are scarce, we further introduce a hybrid training strategy that learns temporal and spatial structure from Unreal Engine assets, VFX composition from online tutorials, and executable operations and parameters from After Effects projects. We also establish, to our knowledge, the first benchmark for procedural VFX generation, comprising 120 film-compositing and 80 game-style cases, each pairing a text prompt with a reference image. After fine-tuning, VFXGen achieves the highest video-quality score among the compared agents and a 47.8% top-1 user preference, matching or surpassing strong general-purpose coding agents while retaining full editability. These results establish structured project generation as a practical alternative to flattened VFX synthesis.

---


### 438. [Defending Authority When Artifacts No Longer Certify Expertise: Occupational Credentialing after Generative AI](https://arxiv.org/abs/2612.22768)

**<font color=#1a73e8>作者：</font>** Qing Xiao, Hancheng Cao, Arvind Karunakaran  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Occupational authority rests on expertise and on the capacity to make it recognizable to the audiences that grant deference. For knowledge occupations, recognition has long depended partly on artifacts of skilled labor, which audiences read as evidence of competence. Generative AI (GenAI) makes plausible versions of such artifacts cheap to produce, shifting the burden of proof from the output to the process behind it. Drawing on 120 interviews from 2023 and 2025 with software engineers, UX designers, and journalists, we examine how occupational members respond when artifacts become less reliable signals of expertise. Participants in all three occupations described GenAI as reaching the same point: artifact production. Because artifacts had served as evidence differently in each occupation, members emphasized distinct modes of credentialing to defend their authority. Software engineers emphasized technical credentialing, relocating expertise to verifying and owning AI-assisted work; UX designers emphasized interpretive credentialing, staking claims on problem framing and evaluative judgment; journalists emphasized moral credentialing, grounding claims in public accountability. These are emphases rather than exclusive types. Members tied accountability to the contribution they claimed: who can audit (engineers), justify (designers), or publicly defend (journalists) the work. They saw these claims as provisional, holding only while audiences found the expertise legible. We theorize occupational credentialing as the evidentiary work through which members seek to sustain authority under technological disruption. We argue that an occupation's vulnerability to AI depends on how much its standing rests on artifacts AI can imitate, not only on which tasks AI can perform.

---


### 439. [Weight-Space Programming Needs a Standard Library](https://arxiv.org/abs/2612.22773)

**<font color=#1a73e8>作者：</font>** Chandrahas Aroori, Kirah Sapong  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autonomous coding agents fail at forward-pass-free Weight-Space Programming because modification requires edits on unobserved activations. We build wsp_toolkit, an open-source toolkit that provides primitives across five static-algebra families (contrast profiling, static weight forensics, surgical steering, hardware compilation, and preflight patch verification) for coding agents to consume via MCP, CLI, and Python SDK. Across 222 verified runs on 20 unmodified WeightBench tasks with Claude Haiku 5.5, Claude Sonnet 5.5, and gpt-6-astra, wsp_toolkit lifts Sonnet on Reasoning-Loop Repair (Variant 3) from 0.110 raw to 0.542, moves Haiku on Dead-Neuron Pruning from 0/3 timeouts to 3/3 solves (15x faster than hints), reaches zero-variance Outlier Migration at 13-15x lower cost than raw Sonnet, and transfers to gpt-6-astra; no run that called the primitives triggered a forward-chain quarantine.

---


### 440. [FLEX-Edit: Constraint-Adaptive Molecular Editing with Mode-Aware Reward Optimization](https://arxiv.org/abs/2612.22775)

**<font color=#1a73e8>作者：</font>** Jinwei Zhang, Mengdi Yu, Yu Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Molecular editing aims to achieve desired property changes while maintaining a task-appropriate relationship to the source molecule. In medicinal chemistry, this spans conservative analog design and broader scaffold exploration during hit-to-lead and lead optimization, where the appropriate degree of structural freedom can change as knowledge of the structure-activity relationship accumulates and design constraints evolve. Prior text-guided molecular editing benchmarks typically fix the structural regime as scaffold-preserving or property-first, rather than expose it as a request-level choice, and center evaluation on property hit ratio. Such settings do not capture workflows requiring hard scaffold preservation, a relaxable scaffold preference, or broader source-conditioned exploration. We study constraint-adaptive molecular editing, where each request specifies property objectives and a structural constraint mode. We introduce FLEX-Edit, a fine-tuned molecular language model that generates edited molecules conditioned on the source, objectives, and constraint mode. FLEX-Edit combines molecular warmup, supervised edit tuning, mode-aware online Group Relative Policy Optimization (GRPO), and optional reward-guided reranking. Its reward accounts for objective satisfaction, mode-specific scaffold behavior, source relatedness, and anti-hack safeguards. We construct FLEX-EditBench, a mode-aware benchmark that evaluates editing success and diagnostic behavior beyond hit ratio alone. On FLEX-EditBench, FLEX-Edit rerank@4 achieves 86.20-90.93% strict property success and 76.87-89.97% complete-edit success across modes, exceeding the strongest baseline by up to 29.60 and 14.43 percentage points, respectively. It yields mode-dependent scaffold-retention patterns and generalizes to unseen attachment-aware scaffolds, sources, and three-objective combinations.

---


### 441. [LLM Inference as a Learning Rule: Neural Weight Adaptation from Scalar Feedback](https://arxiv.org/abs/2612.22787)

**<font color=#1a73e8>作者：</font>** Zihe Zhao, Yutao Yue  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Can inference serve as the update rule of a training loop? We place a large language model (LLM) where an optimizer such as Adam normally sits: at every step it reads the evaluated weight vectors with their scalar losses and writes the complete next weight vector, and every valid proposal is executed, whether the loss falls or rises. The LLM sees no examples, labels, or gradients, and the adapted network runs forward passes only. Across three function-fitting targets, six initializations, and two history conditions, a 25-parameter ReLU network receives 1,400 updates in each of 36 trajectories, and the loss keeps falling throughout. The network is small by design, so that each decision can be checked against exact references. The returned loss steers the next step: when 200 recorded requests are sent once as recorded and once with the sign of the last loss change flipped, the LLM reverses its previous step in 67.0% of the replies shown a rise and in 7.5% of those shown a fall. Large drops come from streaks in which it keeps moving the same weights in the same direction with growing steps, and all 31 loss spikes above tenfold are repaired within three steps. A second controller from another model family, with one twentieth of the parameters, repeats the first 500 updates and every intervention: the descent, the repair of spikes, and the need for reasoning recur, and the flipped loss moves its replies in the same direction with a smaller effect (22.5% against 4.0%), while the growth of the steps appears only with the main controller. The strongest numerical optimizers reach lower loss on all three targets at far smaller cost; the loop runs without gradients or step sizes, with the prompt as its design choice, and leaves a readable record of every update.

---


### 442. [PreferTripPlan: Benchmarking Preference-Aware Planning with LLMs](https://arxiv.org/abs/2612.22794)

**<font color=#1a73e8>作者：</font>** Md Imbesat Hassan Rizvi, Subhabrata Dutta, Xiaodan Zhu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Personal preferences shape real-world decisions through rich structures, including composition, priority, trade-offs, contextual scope, optimization, and temporal ordering. Automated planners acting on users' behalf must honour these structures as stated in natural language, yet they have historically been studied in isolation within formal frameworks, while existing benchmarks typically encode preferences as personas or attribute-value constraints, assessed as a whole. To study these structures jointly within a single grounded, long-horizon plan, we introduce PreferTripPlan, a benchmark for structured preference reasoning, instantiated in multi-day, multi-city travel. As situational requirements routinely change, we pair queries with long-term user profiles from which their preference components may deliberately diverge. Together, these enable structure-aware evaluation, diagnosing satisfaction to each preference component. Across 5 LLMs, the best performing model achieves 20.9% preference-compliant plans under direct planning on test set, whereas equipping the same model with an agentic retrieval-and-repair loop using verifier feedback raises this to 31.1%. Performance varies by preference structure and interaction, and models exhibit profile bias and specification gaming such as inflated trivial satisfaction, sometimes explicitly verbalizing these shortcuts. PreferTripPlan provides a testbed for advancing structure- and profile-aware evaluation of preference-aware planning.

---


### 443. [KV-Cheese: Proactive Learned KV Eviction for Long-Horizon Agents](https://arxiv.org/abs/2612.22802)

**<font color=#1a73e8>作者：</font>** Wenhui Sun, Ming Zhao, Jianhua Lu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> In long-horizon tool-using agents, exploratory reasoning and tool observations typically occupy over two-thirds of resident context, exhausting GPU memory and triggering prefix-cache thrashing in local multi-session serving. While architectural compression and quantization reduce per-token KV footprint, attention caches still grow with trajectory length, and training-free eviction heuristics often inflate model turns and tool calls even when final pass rate appears unchanged. We introduce KV-CHEESE, co-designing proactive learned KV eviction with a low-intrusion sparse serving runtime. A lightweight Dual-Delta controller tracks episode history and committed removals in constant-size recurrent memory, while the runtime preserves logical prefix reuse, continues decoding without re-prefill, and asynchronously reclaims freed physical slots. Across SWE-Bench Pro V2 while evicting roughly 60% of the KV cache, KV-CHEESE matches FULL-KV pass rate with modest trajectory overhead, avoiding most of the extra turns, tool calls, and context growth incurred by training-free eviction heuristics. In multi-turn serving, converting evicted KV directly into reusable capacity without re-prefill raises peak throughput by around 40% over an elastically pooled no-eviction baseline, nearly doubling FULL-KV peak throughput, and delivers nearly $3\times$ higher full-batch solved-task throughput than FULL-KV on Hard-51.

---


### 444. [Operator Language Model: a world model of PDEs with the precision of numerical solvers](https://arxiv.org/abs/2612.22806)

**<font color=#1a73e8>作者：</font>** Juan Diego Toscano, Qile Jiang, George Em Karniadakis  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Partial differential equations (PDEs) express the laws of nature, which reach us in many forms: written descriptions, sparse measurements, and example solutions. Obtaining PDE solutions from these forms requires experts or large language models (LLMs) to write dedicated code for every problem, a costly and error-prone process. Here we introduce the operator language model (OLM), a world model of PDEs that obtains solutions across 30 families of equations directly from written descriptions, sparse measurements, or a few examples. Trained under a joint-embedding predictive architecture (JEPA), OLM learns an operator latent space that organizes itself by the characteristics of the equations without any labels. Since this space identifies the governing equation of each problem, OLM operates as a predictor-corrector: it returns a fast prediction, which a classical solver then corrects by imposing the identified equation, lowering the error from a few percent to as low as $10^{-11}$. This scheme can be read as a Bayesian update, in which the operator latent space is the prior over PDEs and the solver gives the posterior. As a result, OLM reaches solver precision at a small fraction of the time and cost of frontier LLM agents, identifies the equation even when it changes in time, recovers coupled fields that were never observed, and reconstructs experimental flows, from the wake of a cylinder to the motion of cerebrospinal fluid in the brain of a living mouse. These results suggest that AI for the physical world should embed its equations rather than only describe them, combining the reliability of numerical solvers with the accessibility of written descriptions and measurements.

---


### 445. [An Interactive Simulation Benchmark for Sequential Diagnosis of Engineered Systems](https://arxiv.org/abs/2612.22815)

**<font color=#1a73e8>作者：</font>** Francesco Compagno, Daira Pinto Prieto, Jan-Christoph Kalo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Diagnosis has a long and challenging history in AI. It is also of critical importance in the context of maintenance of equipment failures, where sequential diagnosis, identifying root causes through iterative probing of the failed system, is especially difficult as each test changes the information state that determines what to do next. Despite its importance, there is no benchmark designed to evaluate artificial diagnostic assistants for sequential diagnosis. To address this gap, we introduce an interactive simulation benchmark for evaluating diagnostic assistants across the symbolic to neural spectrum. The benchmark is grounded in an analysis of diagnostic difficulty factors drawn from the AI and maintenance engineering literature. Unlike existing benchmarks, which focus on fault detection, passive monitoring, or non-sequential diagnosis, ours explicitly models the iterative action-observation loop of reactive maintenance and supports fully programmatic execution. The benchmark comprises five engineered systems and 135 annotated diagnostic scenarios covering a range of fault types and difficulty factors, an interactive simulation layer, and a metric suite spanning success rate, time cost, stability, and qualitative aspects of diagnostic quality. We also evaluate two assistants - a knowledge-graph-based neuro-symbolic assistant and an LLM-based assistant instantiated across multiple models - showcasing complementary challenges of each paradigm.

---


### 446. [Interpretability (Propositional and Mechanistic) Needs Behavior](https://arxiv.org/abs/2612.22864)

**<font color=#1a73e8>作者：</font>** Daniel C. Friedman, Eamon Duede  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As LLMs become more capable, researchers have turned to ``under-the-hood'' methods, using mechanistic interpretability techniques to test whether LLMs learn and maintain internal representations that function as beliefs, desires, or intentions. We argue that, as currently practiced, attitude attributions drawn from these methods rest on insevere tests. By probing LLM representations in isolation, they remain insensitive to the ecological contexts in which such states are actually deployed, and so pass candidate representations through tests which rival hypotheses (e.g., acceptance rather than belief, trained disposition rather than desire, Plan B reasoning rather than commitment-failure) would pass equally well. What restores severity is systematic manipulation of the context in which the system is deployed and its behavior observed. Drawing inspiration from an influential critique in neuroscience, we propose what we call ``ecologically sensitive behavioral analysis'' (ESBA). Rather than defend an eliminativism about mechanistic tools, our proposal is that behavior is prior and constraining in a way that generates and disciplines the hypotheses that under-the-hood investigation then tests.

---


### 447. [Neural Learnability and Verifier Information Efficiency of Substructural Logic Under Zero-Code Pretraining Priors](https://arxiv.org/abs/2612.22881)

**<font color=#1a73e8>作者：</font>** Kunjian Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Whether transformer language models genuinely acquire substructural invariants -- unrestricted structural use, affine use-at-most-once ownership, and linear use-exactly-once quantum resource conservation -- is typically confounded by uneven pretraining exposure and non-isomorphic benchmarks. We compile canonical stabilizer directed acyclic graphs (ResourceFlowDAG) one-to-one into Structural Python, Affine Move-Only Rust (edition 2024), and Linear Stim QEC (evaluated strictly under the classical Stim stabilizer simulator rather than physical quantum hardware), paired with four-way formal verifiers and counterfactual anti-shortcut suites across zero-code, math-only, and code-pretrained 1B DataDecide models on TPU v5e. Controlling for tokenization and decode caps exposes a 3.9x substructural verbosity tax: affine Rust averages 736.1 estimated ID tokens versus 187.3 for Stim, causing 1,500/1,500 failed Rust rollouts to truncate at the 512-token cap while achieving 100% (7/7) accuracy on budget-fitting instances; on unconfounded OOD-Scale Stim circuits (100% <= 1,024 tokens), substructural Resource Violation Rate (RVR = 61.7%, or 90.2% of all failures) dominates failure, mirroring Python's 58.3% semantic error rate. Classical code pretraining (dolma1_7) yields positive early OOD-Scale transfer (35.0% vs. 15.0% at 3M tokens, p = 0.00183), while 10 iterations of Group Relative Policy Optimization (GRPO) suppress Stim OOD-Scale RVR by up to 18.3 percentage points (61.7% -> 43.3%) and Regime-Shift RVR by 10.0 points (26.7% -> 16.7%). Finally, residual-stream linear probes uncover a +72.7 pp representation-generation dissociation in Rust (81.7% Macro-F1 vs. 9.0% ID Pass@1), and qubit-permutation tests reveal 55.0%-100% relative shortcut gaps.

---


### 448. [Where Zero Coverage Stops Binding: Single-Shot Routing from 0.27B to 4.3B](https://arxiv.org/abs/2612.22896)

**<font color=#1a73e8>作者：</font>** Tarun Kumar Sharma  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Routing among small language models is often motivated by the oracle gap: the accuracy a perfect per-query selector would gain over the best single model in a fixed pool. We ask what bounds that gain when every model is small. Across 22 instruction-tuned models from 0.27B to 4.3B parameters on four benchmarks, the binding constraint is zero coverage: items that no pool member answers correctly. In two-model pools near 0.3B, 43-63% of items receive no correct answer from any member in one attempt each; by 4B this falls to 5% on GSM8K but remains 22% on MATH-500. On free-response tasks the normalized oracle gap grows with scale under every gating regime we test, though its magnitude is sensitive to which bands are included. It grows because the uncovered set shrinks, not because models become more complementary: the share of items one model rescues for another stays roughly flat. We also show that near-chance members can produce large apparent oracle gaps on multiple-choice tasks, and give a difficulty-aware permutation test that detects this.

---


### 449. [Code-Switching Ability Emerges From Bilingual Pre-Training](https://arxiv.org/abs/2612.22901)

**<font color=#1a73e8>作者：</font>** Dries Rooryck, Sara Kangaslahti, Nihal V. Nayak 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Bilingual speakers routinely code-switch, alternating between languages within one utterance. Multilingual language models also display the ability to code-switch, despite mixed-language text making up a tiny fraction of their pre-training distribution. How code-switching comes about in language models is not well understood. In this paper, we present the first controlled study of how code-switching emerges in language models during bilingual pre-training. We pre-train English-German bilingual language models on controlled corpora without mixed-language documents, and show that these models can code-switch coherently in outputs and outperform smaller models trained only on code-switched text. We characterize this surprising form of compositional generalization with respect to model size, dataset size, and language imbalance. We find that code-switching performance plateaus more rapidly with more data than with larger model size. Furthermore, more data in a given language consistently improves the performance when switching into that language and has language-dependent effects on switching out of that language. We finally compare bilingual training to introducing code-switched data, which moderately improves modeling ability while allowing models to distinguish human-acceptable code-switching from ablated versions. Overall, these findings provide a comprehensive understanding of how code-switching is learned in language models.

---


### 450. [From Zero to Evolved: Autonomous Model Development for Self-Improvement with Zevo](https://arxiv.org/abs/2612.22933)

**<font color=#1a73e8>作者：</font>** Haoyan Yang, Sai Akhil Kogilathota, Xiang Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Despite growing progress in automating different aspects of language model development, the broader process of model improvement remains largely driven by human researchers. We introduce Zevo, a self-improving multi-agent system that transforms language model development into a continuous, feedback-driven process. Given a user-defined objective, Zevo coordinates the full lifecycle of model improvement, adapting experimental strategies across successive iterations based on validation feedback and accumulated execution experience. To systematically study autonomous model improvement, we introduce four levels of training autonomy and ZevoBench, a benchmark framework with reference training configurations and separate validation and held-out test suites. We evaluate Zevo on general-purpose instruction tuning of a 32B language model and domain-specific model improvement in math, medicine, and law, without imposing preset per-run time or compute budgets to emulate realistic model development. Across 14 runs involving 7 starting models and 50 evaluation sets, Zevo completes 139 training iterations using 3,224 GPU-hours. On independent held-out test sets, models evolved by Zevo and selected based on validation performance outperform their corresponding starting models and human-trained references by an average of 11.79 and 4.57 percentage points, respectively. Importantly, successive experimentation yields further improvements over the first trained checkpoint in all 14 runs, with an average gain of 5.12 percentage points on held-out tests. These results demonstrate the potential of autonomous multi-agent systems to sustain long-horizon experimentation and continuously improve language models beyond initial training. We open-source Zevo and provide an interactive research platform with complete experimental traces to facilitate accessible and reproducible autonomous language model development.

---


> [!TIP]
> 当前位于：**401-450**（第 9/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | **401-450** | [451-486](./part-10.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
