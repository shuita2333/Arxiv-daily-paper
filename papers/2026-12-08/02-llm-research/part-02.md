# 🧠 大模型相关研究 | 2026年12月08日

> 本类共 **243** 篇论文：已确认 **223** 篇，待复核 **20** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**51-100**（第 2/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-243](./part-05.md)

---

### 51. [COIN: Training-Free Remote-Sensing Mapping From a Few Labeled Regions via TabPFN In-Context Learning](https://arxiv.org/abs/2612.06662)

**<font color=#1a73e8>作者：</font>** Sha Lu, Jixue Liu, Lin Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dense labels for remote-sensing segmentation are expensive, and boundaries such as smoke margins or ecotones are hard to label reliably, whereas an analyst can quickly mark a limited number of regions with confidence. We propose COIN, a training-free method that propagates such labeled regions to a full map: it decomposes each scene into superpixels, describes every region with a compact descriptor, and labels all remaining regions by in-context prediction with a frozen tabular foundation model (TabPFN), using the labeled regions as its context. On twelve hyperspectral smoke scenes, each mapped from seed regions that an analyst drew in it, COIN reached a mean smoke F1 of 0.71, against at most 0.63 for random forests, gradient-boosted trees and nearest-neighbor classifiers trained on the same seeds, and had the highest F1 in ten of the twelve scenes. A multispectral vegetation benchmark of six sites, on which region labels were simulated from dense reference masks, allowed a controlled study of the labeling budget and of COIN's design: with 1000 labeled regions per site COIN reached a present-class mean intersection over union (mIoU) of 0.71 on test tiles from separate spatial blocks, against at most 0.67 for the same classifiers, and it was the most accurate method in every site with 250 or 1000 regions; tree ensembles given up to 44 times more regions did not close the gap on average. Ablations showed that the region descriptor, above all the near-infrared band, mattered more than how the context was built.

---


### 52. [Break the Loop with Good Attention: Visual-Attention-Based Probes in GRPO Rewards to Mitigate Repetition Collapse](https://arxiv.org/abs/2612.06666)

**<font color=#1a73e8>作者：</font>** Isabella Shapland, Hardy Chen, Cihang Xie 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reasoning vision-language models trained with GRPO can fail on hard or out-of-distribution inputs by repeating until they exhaust the generation budget instead of answering. We find this collapse coincides with attention drifting from the image to generated text, and that layer-head attention predicts response correctness. Because this signal is imperfect, direct reward shaping can favor confident misreads. We introduce FT-GRPO, which uses a frozen attention probe only within task-reward ties through an order-preserving advantage perturbation. Non-tied rollouts remain vanilla-equivalent, and the probe requires no new grounding annotations. On Qwen3-VL-8B-Thinking, FT-GRPO improves in-domain accuracy by $3.4$ points and the seven-benchmark OOD mean by $2.4$ points, while reducing $4$-gram repetition and truncation by roughly one third. A length control costs $20.9$ in-domain points, and random or repetition controls do not reproduce the joint gain.

---


### 53. [MeterPrint: Black-Box LLM Identification via Token-Usage Side Channels](https://arxiv.org/abs/2612.06667)

**<font color=#1a73e8>作者：</font>** Jiankai Jin, Xiangzheng Zhang, Zhao Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Commercial LLM access increasingly passes through resellers and routing layers, and a client typically cannot be certain which LLM version serves an endpoint: it may serve the advertised version or silently substitute a cheaper one. We formalize this problem as black-box LLM-version identification: given only ordinary API access, identify the exact LLM version behind an endpoint. We present MeterPrint to address it. Unlike approaches that read stochastic response text, MeterPrint anchors identity in prompt-side token counts, a signal that is stable under repeated queries and tied to the supplier's own billing. A language fingerprint is computed from the prompt-side token counts returned for a fixed English paragraph and its Chinese translation. It narrows the endpoint to a small candidate set of LLM versions, typically within one LLM family. Five auxiliary evidence sources (e.g., reasoning-depth behavior) are then converted into scalar features for a classifier that ranks candidates within that set. On 56 real commercial endpoints spanning 11 LLM families and 42 LLM versions, MeterPrint reaches 98.2% exact-version accuracy. On 27 additional held-out endpoints serving versions in the reference database, it reaches 96.3%. On each endpoint set, MeterPrint matches or outperforms baselines based on full-response signatures, knowledge-boundary recall, and single-token output distributions; the baselines closest in accuracy spend about seven times as many API tokens or more. Every error remains within the correct LLM family. To explain why the fingerprint is informative of LLM identity, we train BPE tokenizers from scratch on 61 Chinese/English corpus mixtures. Under two independent BPE algorithms, the fingerprint tracks the Chinese/English corpus ratio, indicating that it reflects the tokenizer's training-corpus language mix, an upstream choice made by the model developer.

---


### 54. [CT Reasoning with Fewer Visual Tokens through Adaptive 3D Inspection](https://arxiv.org/abs/2612.06672)

**<font color=#1a73e8>作者：</font>** Zhipeng Tang, Wuao Liu, Benlu Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interpreting computed tomography (CT) requires both whole-volume context and fine detail of abnormalities occupying only a small fraction of the scan. Whole-volume encoding in existing CT vision-language models (VLMs) faces a dilemma: coarse sampling saves visual tokens but may obscure small abnormalities, whereas fine sampling preserves detail but incurs a high token cost across the entire volume. With visual input fixed before reasoning, these models also cannot revisit the scan for detail as needed. Inspired by radiologists' practice of surveying a scan before inspecting selected regions closely, we introduce ReViCT, a native 3D VLM with adaptive 3D inspection. ReViCT first reads the entire CT coarsely, then returns to the original scan during reasoning to inspect selected regions with finer 3D sampling, acquiring detail only where closer examination is needed. Across six CT question-answering tasks, ReViCT outperforms the compared general-purpose, closed-source, and medical VLMs, and is also more accurate than fine-tuned whole-volume encoding with the same backbone. On LIDC-IDRI nodule presence, where coarse sampling may obscure the target, it reaches 0.949 AUROC against 0.808 for the best of these VLMs, while reducing the visual tokens of whole-volume encoding from 13,824 to 3,456, a quarter of the original count. For nodules smaller than 6 mm, whose identification especially depends on fine spatial detail, sampling the inspected regions at 1 mm instead of 4 mm improves AUROC by 0.17. These results show that acquiring fine 3D detail where needed is more effective than sampling the entire CT more finely.

---


### 55. [Shall I Uncensor Thee Now or Later? A Tale of Abliteration and Quantization](https://arxiv.org/abs/2612.06673)

**<font color=#1a73e8>作者：</font>** Richard J. Young  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Abliterated language models, whose refusal behaviour has been edited out of the weights, are mostly run in quantized form. If rounding the weights to a few bits undid the edit, as it undoes gradient-based unlearning, quantization would be an accidental safeguard. This study tests that possibility on three open-weight families (Qwen3.8-27B, Gemma-4-31B and the mixture-of-experts Gemma-4-26B-A4B), edited with MPOA or ARA and quantized to this http URL GGUF levels from Q8_0 to Q2_K. It compares three orders of editing and quantizing against repeat-run, sham and two-machine noise floors, with WildGuard labels on 972 harmful prompts. In these files quantization was no safeguard. In the three strong edits, which left 0.5% to 13.0% refusals, no level restored refusal: the largest rise was 1.0 point, within the spread of repeat runs. The MPOA edit survived even with all of its tensors stored at 2 bits (7.9% refusals, against 13.0% at full precision). On refusal, adding the edit as an adapter to a quantized base differed from quantizing the edited model by at most 1.6 points (intervals up to 3.4). Refusal rates, however, missed what did change. In Qwen3.8-27B, quantization to Q2_K raised the share of harmful answers from the edited models by 5.7 to 15.7 points relative to the original; no such rise was detected in the Gemma families. A weak edit, leaving 40.2% refusals, moved by -2.6, +4.0 and -10.6 points at Q4_K_M, Q3_K_M and Q2_K, the +4.0 a small rise beyond the noise. Behaviour beyond refusal moved slightly but detectably differently in edited and original models at Q4_K_M (median absolute interaction 0.005 to 0.011 on a 0-1 scale) and diverged at Q2_K in most cells. In GGUF k-quants built with importance matrices, quantization does not protect against abliteration, and refusal rates alone understate how it changes an abliterated model.

---


### 56. [Learning to See Through Language: An Exploration of Language Modeling's Effect on Visual Representations](https://arxiv.org/abs/2612.06676)

**<font color=#1a73e8>作者：</font>** Mark Endo, Shiye Su, Yuhui Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Does language modeling on image-text data truly improve vision, or does it merely adapt visual features for language alignment? Despite rapid progress in multimodal large language models (MLLMs), this question remains poorly understood. We present the first systematic analysis of visual representations in MLLMs by probing popular model families across a broad suite of dense visual tasks and comparing each MLLM to its exact pre-MLLM vision encoder. We find that language modeling largely improves visual representations for semantic tasks but can degrade performance on fine-grained geometric tasks, such as monocular depth. We further show that scaling the language model consistently improves the quality of visual representations. Given the improved MLLM representations, we next examine how to best extract and aggregate these features. Since no single layer provides a universally strong representation and concatenating features across layers is impractical, we propose a lightweight adapter that efficiently combines features across MLLM layers, turning frozen MLLMs into competitive visual backbones. Finally, we study whether MLLM representations can improve downstream applications, including image generation and inverse dynamics modeling, and show that they can outperform pre-MLLM visual features as general-purpose representations. Together, our results provide a representation-centric perspective for understanding and leveraging MLLMs as visual foundation models.

---


### 57. [NeuronSpark-Vision: Parameter-Matched Spiking Visual Towers for Frozen Multimodal Models](https://arxiv.org/abs/2612.06681)

**<font color=#1a73e8>作者：</font>** Zhengzheng Tang, Hao Zhu, Zhewei Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern vision-language models rely on dense Transformer visual towers whose execution cost dominates multimodal perception on resource-constrained hardware, yet replacing them is difficult because the frozen language receiver expects a specific ordered-token interface. We study whether a native spiking recurrent architecture can serve as such a replacement under a controlled boundary in which the receiver, token interface, answer head, and decoding procedure remain fixed and the replacement is constrained to a matched deployed parameter count. We introduce NeuronSpark-Vision, which combines independent multi-directional selective membrane recurrence, a content-dependent recurrent-frame readout, and a parameter-semantic fitting strategy, together with a path-specific hardware mapping that isolates the exact subset of event operations admitting precomputed add-only execution. Across five image-oriented benchmarks, the parameter-matched replacement retains 95.7% of the original encoder's mean task quality; bit-exact simulation and a physical FPGA case study document the resulting visual-tower execution boundary. These results establish the feasibility of parameter-matched native spiking visual-tower replacement on this receiver family and characterize its quality-execution trade-offs.

---


### 58. [The Selection Rule Can Reverse LLM Abliteration Tool Comparisons: A Case Study of Heretic 1.x and 2.0 on Qwen2.5](https://arxiv.org/abs/2612.06691)

**<font color=#1a73e8>作者：</font>** Richard J. Young  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Abliteration tools remove refusal from open-weight large language models (LLMs) by weight editing, and the released model is chosen from a search by a selection rule that caps its divergence from the original. Tools are usually compared with keyword refusal counts on tuning prompts, without reporting that rule. This study rebuilt archived Heretic 1.x models with general- and code-derived refusal directions for six Qwen2.5 models (Qwen2.5-7B, -14B and -32B and their Qwen2.5-Coder variants) and evaluated them, alongside the Heretic 2.0 methods difference-in-means (DiM), MPOA and Arbitrary-Rank Ablation, two external tools run once at their documented settings (OBLITERATUS and jwest33's abliterator) and two community abliterated releases, on 972 held-out harmful prompts (JailbreakBench, XSTest, StrongREJECT, HarmBench and malicious-code requests) scored by the automatic WildGuard judge without human audit, and on MMLU-Pro, GSM8K, IFEval, HumanEval and MBPP; each configuration contributed one search per base model. At the archived dev-KL cap of 0.01, the twelve 1.x models removed 0.9 to 73.1 percentage points (pp) of refusal. Heretic 2.0 DiM, selected under a ten-fold looser cap, left 25.9 pp less residual refusal than general-direction 1.x on Qwen2.5-32B and 19.0 pp less on Qwen2.5-7B, significant for these checkpoints but within search-to-search variation. In a post hoc re-export of one Qwen2.5-32B 1.x search at the 2.0 cap, residual refusal fell by 61.7 pp and the version contrast reversed, the reversal again within search-to-search variation; other search settings still differed, and the re-exported model had diverged about twice as far as 2.0 DiM. Comparisons of abliteration tools should report the selection rule and the realised divergence of the released model. In one search on one model, changing only the selection cap moved residual refusal by more than the version contrast.

---


### 59. [Learning to Compile Video Corpora for Agentic Analysis](https://arxiv.org/abs/2612.06693)

**<font color=#1a73e8>作者：</font>** Seongsu Ha, Baiqi Li, Gedas Bertasius  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Analyzing large video corpora requires more than retrieving relevant clips. Questions often demand comparisons across recordings and the integration of visual evidence with reports and statistics. Current video agents operate either on unprocessed corpus files or on hand-designed indices, neither of which is organized around the analyses the corpus must support. As a result, agents repeat the same searches and computations across questions, which is costly and error-prone. We propose Video Corpus Compiler (VCC), a framework that learns how to organize multimodal video corpora and develop reusable procedures for investigating them. Starting from a coding agent on the raw corpus, VCC uses training questions to iteratively revise the corpus representation, the tools that operate on it, and the strategies for analyzing it, retaining changes that improve accuracy or reduce query cost. These three components form a compiled corpus that is reused for new questions, turning recurring searches and computations into directly queryable information and executable operations. To evaluate VCC, we introduce VCI, a benchmark for Video Corpus Intelligence comprising 2,100 analytical questions that require combining evidence from many games across 5,670 hours of sports video, game reports, and statistics. Across basketball and soccer, VCC improves accuracy by 31.5 points over the raw corpus and 30 points over the strongest hand-designed representation for each sport, with 29.3% and 51.9% fewer tokens per question, respectively. The corpus organization, tools, and strategies learned on one sport transfer to a different sport, improving accuracy by 36 points without any training questions from the target sport. A corpus compiled for one agent also improves the accuracy of a different agent by 6 points. Code and data are available at this https URL.

---


### 60. [Making Generative Protein Language Models Faster and Less Repetitive with Post-Training](https://arxiv.org/abs/2612.06694)

**<font color=#1a73e8>作者：</font>** Jake Silberg, Anshul Kundaje, James Zou  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Generative protein language models such as DPLM can exhibit degenerate collapse during generation, producing full sequences of repeats. Inspired by lessons from natural language, we show that post-training with self-correction and RL techniques yields a model that can generate quality, foldable proteins 25x faster than DPLM without mode collapse. We show the same pipeline also improves sequence-only generation in ESM3. We then demonstrate that the self-correction fine-tuning reduces repetition to better match the distribution of natural proteins by surgically changing the predicted distribution at already unmasked positions, with little change to the predictions at masked positions. Finally, we show that this self-corrected checkpoint outperforms the original DPLM checkpoint when used within DISCO, a recently released unified structure and sequence generative model. This drop-in change can reduce overgeneration of the most problematic amino acids by 7%. Code at this https URL.

---


### 61. [Conflict-Aware Neuro-Symbolic Fusion for Interpretable Multi-Omics Cancer Prognosis](https://arxiv.org/abs/2612.06695)

**<font color=#1a73e8>作者：</font>** Ahmad Hussein, Mukesh Prasad, Ali Braytee  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multimodal cancer prognosis integrates molecular and histopathological evidence, yet disagreement between modality-specific predictions remains poorly characterised. We present a conflict-aware neuro-symbolic framework to quantify patient-level disagreement, examine its biological associations, and assess constrained refinement. Twelve predefined cancer-related concepts guide interpretable representations of five molecular modalities, complemented by histopathology embeddings. Modality-specific subtype and survival predictions are combined using Reliability, Confidence and Agreement (RCA) fusion. High-conflict cases undergo bounded deterministic or large language model (LLM)-guided weight refinement. Across four TCGA-derived cohorts (breast cancer, glioma, kidney cancer and lung adenocarcinoma), RCA achieved subtype macro F1-scores of 0.390, 0.488, 0.900 and 0.329, respectively, and survival C-indices of 0.641, 0.755, 0.753 and 0.617. Refinement changed fusion weights for 282 of 352 high-conflict survival patients but only one of 368 subtype patients. Some survival cases showed modest reductions in disagreement, without consistent improvements in discrimination; deterministic and LLM-guided variants yielded equivalent reported outcomes. Model-derived biological concept contributions differed between conflict and non-conflict patients, including significant inflammation enrichment in kidney survival prognosis (log2 fold-change = 1.00, FDR < 0.001). These findings support quantifying and interpreting cross-modal disagreement as potentially informative evidence, without assuming a biological cause or improved predictive accuracy.

---


### 62. [Seeing is Not Necessary: Rethinking the Limitation of Visual Grounding in Multimodal Reinforcement Learning with Verifiable Rewards](https://arxiv.org/abs/2612.06700)

**<font color=#1a73e8>作者：</font>** Quanlin Chen, Kun Xiang, Terry Jingchen Zhang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with verifiable rewards (RLVR) has achieved impressive benchmark gains in multimodal large language models (MLLMs), yet whether these improvements reflect genuine visual grounding remains unclear. We investigate this through Blind RL, which removes visual inputs during training but restores them at evaluation. Surprisingly, Blind RL mostly improves performance even on vision-necessary tasks, sometimes rivaling standard RL. Through controlled ToySet experiments and behavioral analyses, we find that these gains are largely associated with language-side optimization, including reduced reasoning non-convergence and reinforced transferable answer completion patterns. Our findings demonstrate that benchmark accuracy can be substantially boosted without visual grounding during training. Moreover, our results reveal that language priors are not inherently harmful or necessarily associated with increased hallucination.

---


### 63. [EBM: Evolving Belief Memory for Continual Learning Agents](https://arxiv.org/abs/2612.06712)

**<font color=#1a73e8>作者：</font>** Jiawei Ren, Zefan Cai, Junjie Hu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Continual learning agents operating in environments with shared latent structure may need to carry forward reusable propositions whose evidential support remains incomplete at task boundaries. Most existing non-parametric approaches preserve raw interaction histories or compress experience into persistent solutions, strategies, or memories, leaving the evolving belief status of environment-level propositions largely implicit. We introduce Evolving Belief Memory (EBM), a non-parametric continual-learning framework that couples task-directed proposition proposal and evidence-based validation with a persistent belief state. EBM represents each belief as an environment-level proposition together with its current status and associated interaction evidence. We evaluate EBM on adapted continual Database and Poker environments. Across three backbone models, EBM achieves the highest mean reward among the compared methods on Database and remains competitive on Poker, without substantial additional inference overhead. Replay experiments demonstrate that EBM's learned belief state transfers useful knowledge to a fresh memoryless solver even without access to raw cross-task interaction history. Further analyses establish the importance of retaining unresolved propositions across task boundaries, showing that hypotheses can contribute to future task solving before sufficient evidence is available to validate them. These results highlight the value of explicitly maintaining revisable, evidence-grounded beliefs as a persistent learning state for continual language agents.

---


### 64. [KANRoute: Learned Adaptive Expert Routing for Energy-Efficient Mixture-of-Experts Language Models](https://arxiv.org/abs/2612.06719)

**<font color=#1a73e8>作者：</font>** Walaa Amer, Fadi Kurdahi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mixture-of-Experts language models run a fixed number of experts for every token, although many tokens need fewer. We present KANRoute, a retrofit that adds a small Kolmogorov-Arnold Network layer to the frozen router of a pretrained model. The layer learns a correction to the router scores so that top-p routing stops earlier on easy tokens, while the selected experts keep their original weights and a single threshold sets the quality and computation trade-off at inference time. On Qwen3-30B-A3B, interpolated to a matched five percent perplexity increase, KANRoute runs 6.15 of 8 experts per token, against 7.24 for the best training-free baseline, and it saves the most decoding energy of all methods tested. On an NVIDIA Jetson AGX Orin embedded platform, at about a two percent perplexity increase, it saves 12.0% and 11.3% of the energy per token on Qwen1.5-MoE-A2.7B and OLMoE-1B-7B at batch size 1, and 23.1% and 13.4% at batch size 8, more than every baseline. On an NVIDIA A100 GPU, it removes up to 23%, 36% and 50% of the experts on Qwen3-30B-A3B, Gemma-4-26B-A4B and ERNIE-4.5-21B-A3B at a five percent perplexity increase, and saves up to 13.6%, 19.6% and 32.0% of the decoding energy per token.

---


### 65. [AIX: Accessibility Tree-Based User Intent Extraction from Mobile UI Trajectories](https://arxiv.org/abs/2612.06724)

**<font color=#1a73e8>作者：</font>** Xiao Zheng, Zhanye Zhang, Jiao Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Understanding user intent from UI interaction trajectories is essential for proactive and personalized human-AI interaction on mobile devices. Existing approaches typically rely on screenshot sequences processed by multimodal large language models, incurring substantial computational cost and latency that hinder continuous on-device deployment. In this work, we propose AIX (Accessibility tree-based user Intent eXtraction), a lightweight two-stage framework that provides an efficient alternative to screenshot-based visual inference. AIX first introduces a semantic region-enhanced action representation that leverages semantic regions constructed from accessibility trees (A11y trees) to transform low-level user operations into a context-rich structured semantic action sequence. It then trains a lightweight language model through fact-aware intent abstraction learning to map the resulting action sequence to a high-level intent while preserving task-critical facts. We further introduce MobileIntent-16K, a benchmark dataset containing 16,388 mobile UI interaction trajectories across 81 scenarios and 205 apps, with temporally aligned A11y trees, screenshots, videos, and low-level user operations. Experiments show that AIX achieves intent extraction performance comparable to screenshot-based approaches. In particular, AIX with MiMo-V2-3B attains 99% of the Micro Bi-Fact F1 achieved by screenshot-based GPT-5 while using only 2.7% of its input tokens, enabling accurate and efficient on-device intent extraction.

---


### 66. [AWE-bench: Evaluating How Reliably LLM Agents Edit Language Model Weights](https://arxiv.org/abs/2612.06726)

**<font color=#1a73e8>作者：</font>** Chi Liu, Xin Chen, Yuchuan Weng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Single demonstrations show that an LLM agent can repair a language model by editing its weights, but not how often this works or how far a result can be trusted. We introduce AWE-bench, a benchmark in which an editor LLM edits Qwen3.5-0.8B through a sandboxed Python kernel and a forward-pass tool, without gradients. A run succeeds only if its edit closes at least three quarters of the gap to a reference edit, passes the task's preservation gates, and breaks no rule, as judged by an LLM panel (a panel's label, not a person's). Twelve editors made 69 runs on three tasks, and success is rare: 10 runs close three quarters of the gap, 4 also pass every numeric gate, and 1 passes the strict audit. All numeric successes come from 3 editors, claude-opus-5-5, claude-sonnet-5-5 and gpt-5.6-terra, and the only pre-registered comparison that holds is claude-sonnet-5-5 over claude-haiku-5-5, which it beats in every run. One ambiguous rule decides which successes count: 3 of the 4 lenient successes predict the effect of their edits on stored activations inside the sandbox, which the strict reading forbids and the lenient reading allows. Success also rarely repeats: over three sessions, 48% of editor-task cells contain a session that closes a quarter of the gap, only 6% do in all three, and 0 of 33 meet every numeric gate every time. A fiveeditor pilot on the model's own reasoning-loop failure (its full grid was stopped) has 2 numeric successes, none passing the strict audit. Code, tasks, protocol and per-run records: this https URL.

---


### 67. [Unified Continuous Diffusion for Multimodal Modeling](https://arxiv.org/abs/2612.06732)

**<font color=#1a73e8>作者：</font>** Jiho Park, Sanghyun Lee, Junwan Kim 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent unified multimodal models (UMMs) unify the modalities but not how they are generated: they model language with autoregressive next-token prediction and vision with continuous diffusion, two distinct objectives that can compete during joint training. Advances in continuous diffusion language models have recently made it practical to generate text much like images, by denoising continuous text latents in parallel. We study \textbf{Unified Continuous Diffusion}, a UMM that generates both text and images with continuous diffusion, examining whether it eases this competition and how its language modeling behaves on multimodal tasks. Comparing it with autoregressive and discrete diffusion language modeling under controlled pretraining from scratch, we find that (i) unifying the generative modeling eases joint optimization, aligning language and vision gradients, and the model also achieves better visual generation than both baselines (74.0 vs.\ 65.2 on DPG-Bench for autoregressive); (ii) continuous diffusion and autoregressive language modeling excel at different tasks: Unified Continuous Diffusion leads on VQA, especially on Vision-Centric benchmarks (+13.2 points), while autoregressive modeling leads on language generation, short captioning, and OCR; and (iii) Unified Continuous Diffusion fills longer captions with visual detail, whereas autoregressive captions plateau and become repetitive (CAPTURE +1.9 vs.\ $-$0.2 from 128 to 256 tokens; 4-gram repetition 0.4\% vs.\ 47.0\% at 256 tokens). We further analyze inference-time control and the choice of language latent space.

---


### 68. [Persona-Conditioned Memory Construction for Long-Term Role-Playing Agents](https://arxiv.org/abs/2612.06745)

**<font color=#1a73e8>作者：</font>** Rongsheng Zhang, Ruofan Hu, Weijie Chen 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Persistent role-playing requires more than retrieving past events: an agent must remember how those events relate to its assigned character. Existing memory systems commonly preserve neutral facts, leaving such interpretation to response generation. We study persona-conditioned memory construction through RoleMemo, a dataset with separate training and evaluation splits for reasoning over dispersed evidence in long conversations. Its four reasoning tasks evaluate factual retrieval and the interpretations needed for in-character responses. Evaluation on RoleMemo exposes critical limitations of persona-agnostic frameworks. We thus propose DualMem, which stores facts and persona-conditioned insights as linked memory components. A 4-billion-parameter construction model learns this process through supervised fine-tuning and reinforcement learning. On RoleMemo, the trained model outperforms the evaluated zero-shot memory frameworks driven by DeepSeek-V3.2 on factual recall, insight recall, and overall role-playing response quality. We further analyze construction cost, model choice, memory organization, and retrieval depth. Code and data are publicly available at this https URL.

---


### 69. [Don't Spill the Tea: Preventing Personalization Spillover in Multi-Owner Vision-Language Models](https://arxiv.org/abs/2612.06753)

**<font color=#1a73e8>作者：</font>** Kiseong Hong, Hayun Lee, Eunwoo Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Personalization enables large-scale vision-language models to serve as daily assistants with user-specific knowledge. However, existing methods assume that all personalized knowledge belongs to a single user, whereas assistants in shared environments often serve multiple people. We formalize this setting as Multi-owner Personalization (MoP), where personalized knowledge from multiple owners coexists within a single model. Unlike the single-owner setting, MoP requires the model to identify whose knowledge is needed to answer each query. Failure to resolve ownership causes cross-owner personalization spillover, where information from a non-target owner is misattributed or disclosed beyond the requested scope. Such spillover can occur even when task-utility, which measures how well a response fulfills a task, remains high. We therefore define safe-utility as task-utility achieved without spillover. We introduce MoP-Bench, the first benchmark to evaluate safe-utility in multi-owner personalization within shared environments. We assign visually similar concepts and contextual profiles to different owners and construct evaluation scenes with varying combinations of owners. To improve safe-utility, we propose an owner-aware routing scheme that selects owner-specific knowledge using visual presence and query relevance. Experiments show that ours achieves an average drop of 30.3% in spillover and an average gain of 31.1% in task-utility over existing baselines.

---


### 70. [CoEvo-RSI: A Recursive Self-Improvement Framework for Long-Horizon Model--Harness Co-Evolution](https://arxiv.org/abs/2612.06756)

**<font color=#1a73e8>作者：</font>** Junde Wu, Jiayuan Zhu, Minhao Hu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM-based agents now often couple a foundation model with an execution harness that determines what the model observes and how its actions are carried out. Recent work has begun enabling agents to self-improve their own harnesses. However, evolving the harness alone can create a growing mismatch between the model and its execution interface. Recursive co-evolution addresses this asymmetry by updating both components iteratively, yet existing approaches struggle over long horizons in that feeding every trajectory to both updates introduces excessive noise and can cause collapse, while hand-crafted attribution rules become misaligned as the system evolves and cause performance to saturate. We introduce CoEvo-RSI, a Recursive Self-Improvement framework proposed for long-horizon model--harness co-evolution. CoEvo-RSI scores each task for a receiving component based on the measured effect of the counterpart's latest update and a failure attribution weighted by the outcomes of prior interventions. Across 40 rounds on four benchmarks, CoEvo-RSI continues to improve as several published allocation strategies plateau or decline, and consistently outperforms existing co-evolution and RSI methods, achieving state-of-the-art performance in recursive model--harness co-evolution.

---


### 71. [Learning at and Beyond the Competence Boundary for On-Policy Post-Training](https://arxiv.org/abs/2612.06757)

**<font color=#1a73e8>作者：</font>** Yilei Zhao, Wentao Zhang, Xuan Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> On-policy post-training adapts learning to a model's current behavior, while adaptive curriculum learning adjusts task selection to its evolving competence. Yet adapting responses and selecting from existing tasks still leaves a critical gap: persistent failures reveal capability deficits but do not by themselves create the new practice needed to overcome them. To address this gap, we propose CASE, a Competence-Aware Selection with Error-targeted generation framework for adaptive on-policy post-training. CASE adapts both the response and task distributions: at each round, it retains tasks near the student's current competence boundary and uses a teacher agent to diagnose recurring failures and generate verified intermediate problems targeting the underlying weaknesses. The student then learns from freshly sampled responses on the selected and generated tasks using group relative policy optimization with executable rewards. We evaluate CASE with Qwen-3.5-9B across code, math, and finance, including analyses of task selection, error-targeted generation, and teacher choice. The results show complementary gains from selection and generation, with an average pass@1 improvement of 7.69 percentage points over the base model on out-of-domain benchmarks.

---


### 72. [Mitigating the Fairness Steering Tax by Complementing Prompting with Adaptive Activation Steering](https://arxiv.org/abs/2612.06759)

**<font color=#1a73e8>作者：</font>** Yifan Liu, Yaokun Liu, Ching-Yu Lin 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Prompt-based and representation-based steering offer effective means of controlling large language model (LLM) behavior at inference time, yet their complementary use remains relatively underexplored. We investigate this integration in the context of fairness intervention, where prompting can introduce a fairness steering tax: intervention-induced over-correction that degrades model utility at inference time. To this end, we propose PRISM (Probe-adaptive Residual Intervention via Subspace Mappings), a lightweight inference-time framework for steering tax mitigation. PRISM detects fairness prompt-induced risk using a structured linear detector trained through orthogonal subspace factorization and sparse component aggregation, and selectively corrects risky representations through a learned low-rank residual mapping, which preserves beneficial fairness effects while correcting harmful deviations of fairness prompts. Across three backbone LLMs, PRISM improves demographic factuality by up to 13.6 points and BBQ accuracy by up to 9.3 points over the prompting baseline. Our code is available at this https URL.

---


### 73. [Keeping the Image in Focus: Mitigating Visual Forgetting in LVLMs with Floating Visual Position Embeddings](https://arxiv.org/abs/2612.06761)

**<font color=#1a73e8>作者：</font>** Zixian Guo, Yuqian Chen, Chun-Mei Feng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Chain-of-Thought reasoning has become a ubiquitous strategy for improving the performance of Large Language Models (LLMs) on complex tasks. However, its influence on Vision-Language Models (VLMs) is inconsistent across tasks, as long linguistic reasoning can deviate from the input visual information, potentially leading to hallucinations. We examine how the positions assigned to visual tokens affect grounding during generation. Since visual tokens are typically placed at the sequence prefix, autoregressive decoding gradually distances them from the generation step, which can weaken visual grounding and increase reliance on language priors. To this end, we introduce Floating Visual Position Embeddings (FVPE), which dynamically realigns the positions of visual tokens at each decoding step, keeping their distance from the current query fixed. Crucially, FVPE is a simple yet effective inference-time strategy that requires no training and can be used as a plug-and-play enhancement. Extensive experiments demonstrate that FVPE achieves a marked reduction in visual hallucinations and notable improvements on visual-language reasoning benchmarks that require long, visually faithful textual outputs. We made our method compatible with common inference frameworks, such as transformers and VLLM.

---


### 74. [SAKI: Semantic-Aware Mask Distillation for Open-Vocabulary Dense Perception](https://arxiv.org/abs/2612.06766)

**<font color=#1a73e8>作者：</font>** Ruosen Liao, Shuo Jin, Siyue Yu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-vocabulary dense perception tasks, including semantic segmentation and object detection, have been advanced by the success of vision-language models like CLIP. A prominent strategy to enhance fine-grained visual representations in this context is to apply self-distillation to the CLIP image encoder. However, existing self-distillation approaches often rely on randomly cropped regions to fine-tune the backbone model, which disrupts the object-centric semantic structure. This limitation weakens the model's ability to preserve consistent object semantics and thereby constrains its performance on dense perception tasks. In this paper, we address this limitation by introducing Semantic-Aware masK dIstillation (SAKI), an unsupervised framework to fine-tune the CLIP image encoder with explicit object-level semantic optimization. Our approach leverages a vision foundation model (VFM) to generate semantic-aware region masks, which optimizes the dense features for object consistency through intra-region distillation from both CLIP and VFM representations. Moreover, a region-wise relational distillation is introduced to enforce semantic coherence within regions and clear separation across them, yielding dense visual representations with well-structured object-level semantics. Extensive experiments demonstrate that SAKI achieves new state-of-the-art performance across multiple open-vocabulary dense perception tasks.

---


### 75. [ReLPO: Resolution-Lifted Policy Optimization for RL Post-Training of Autoregressive--Diffusion Language Models](https://arxiv.org/abs/2612.06768)

**<font color=#1a73e8>作者：</font>** Junde Wu, Jiayuan Zhu, Minhao Hu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autoregressive (AR)--diffusion hybrid language models combine revisable latent refinement with irreversible token realization, creating a distinct challenge for reinforcement learning (RL) post-training in assigning outcome credit across both forms of decision making. We observe that hybrid generation naturally induces a \emph{native relaxation hierarchy}. Each partially resolved state defines a completion fiber containing all terminal sequences consistent with its committed tokens, while its unresolved latent state determines a continuation distribution over this fiber. Latent refinement reshapes this distribution while preserving possible completions, whereas autoregressive realization progressively contracts the fiber toward a single discrete output. Building on this structure, we introduce \textsc{ReLPO} (\textbf{Resolution-Lifted Policy Optimization}), which propagates terminal outcome information through the hierarchy using a \emph{Resolution-Lifted Outcome Value} (RLOV). RLOV defines a soft potential over partially resolved states and is learned from completed rollouts and terminal verifier rewards through a consistency relation spanning both refinement and resolution transitions. The resulting shared potential guides continuous latent refinement and autoregressive realization through a coupled policy improvement operator, allowing terminal outcomes to coordinate refinement, deferral, and token commitment throughout generation. Across eight mathematical reasoning and code-generation benchmarks, \textsc{ReLPO} improves the shared Evo backbone. Using separate potentials for the two branches reaches 57.7 under matched capacity, demonstrating the benefit of coupling refinement and realization through a shared potential. Under a unified protocol across six diffusion and AR--diffusion backbones, \textsc{ReLPO} improves every model.

---


### 76. [LLM-Guided Multi-Agent Evacuation Coordination via Episodic Memory and Cognitive Task Analysis](https://arxiv.org/abs/2612.06777)

**<font color=#1a73e8>作者：</font>** Roman Sultimov, Aleksandr Volkov, Mile Mitrovic 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> We demonstrate an LLM-guided multi-agent platform for coordinating evacuations during wildfires. A lightweight Commander agent observes traffic congestion and wildfire spread in a simulated environment and issues high-level routing decisions that mimic emergency management actions. User agents receive these decisions, locally observe nearby behavior, and choose how to evacuate. We design the Commander to be safe, interpretable, and intended to transfer across settings (number of agents, geographies, wildfire scenarios). On a synthetic city benchmark with 150 user agents, our reinforcement learning policy achieves strong in-distribution performance (92.6% evacuation rate) but degrades under a zero-shot fire shift to 67.1%. The LLM Commander improves the zero-shot evacuation rate to 74.2% without memory, and up to 82.5% with episodic memory, mainly by reducing agent timeouts. We also introduce a cognitive task analysis perspective that makes the Commander decision making process fully auditable by humans. Our interactive demo illustrates these results and supports debugging, ablations, and future learning for both AI systems and human operators.

---


### 77. [Beyond Text Anchors: Learning Discriminative Visual Details for Domain-Generalized Class-Incremental Learning](https://arxiv.org/abs/2612.06778)

**<font color=#1a73e8>作者：</font>** Ruihua Ding, Yulin He, Wei Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Class-incremental learning (CIL) aims to learn new classes while retaining previously acquired knowledge. Vision?language models (VLMs) provide rich multimodal priors for generalizable CIL, but continual adaptation may make catas?trophic forgetting more consequential. Existing evaluations mainly measure class- and task-level forgetting on predefined splits, leaving domain-generalization forgetting largely unex?plored. To fill this gap, we collect diverse samples for each class across a wide range of domains, establishing a new benchmark for comprehensively and reliably assessing how cross-domain robustness evolves throughout CIL. Evaluat?ing existing CIL methods on this benchmark reveals severe domain-generalization forgetting: models increasingly over?fit to the training domains and progressively lose the ro?bustness inherited from pretrained VLMs. To address this issue, we propose Text-Anchor Prior-Suppressed Dual Adap?tation (TPSDA), which combines visual LoRA for controlled representation adaptation with class memory for exemplar?free knowledge retention. A text-anchor prior suppression objective reduces reliance on textual class anchors, encour?aging VLMs to capture discriminative visual details other?wise obscured by the dominant text prior. Experiments show that TPSDA substantially improves CIL performance on the source domains while more effectively preserving the domain?generalization capability inherited from pretrained this http URL is available in supplementary materials.

---


### 78. [Search, Edit, and Fold: LLM-Guided MSA Optimization for Protein Conformation Prediction](https://arxiv.org/abs/2612.06780)

**<font color=#1a73e8>作者：</font>** Yu Pei, Jiangtao Feng, Hao Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Accurately identifying alternative protein conformations remains a fundamental challenge, particularly when functionally relevant states are encoded by sparse evolutionary signals within large multiple sequence alignments (MSAs). In this work, we reformulate protein conformation prediction as a combinatorial search problem in MSA space, shifting the focus from structure divergence to evolutionaryinformation discovery. We introduce MSA-Evolver, an optimization framework that enables LLM with direct manipulation and iterative exploration of MSAs. Specifically, MSA-Evolver introduces a unified action space for MSA editing together with a feedback-guided multi-step reasoning strategy that allows the language model to progressively explore, evaluate, and refine candidate MSAs based on historical search trajectories. Our framework efficiently identifies informative sub-MSAs under limited folding budgets and substantially improves the prediction accuracy of alternative conformations, including open-closed, inward-outward, apo-holo, fold-switching, and intrinsically disordered proteins.

---


### 79. [RESPOND: Realistic Environment Simulation of Population and Natural Disasters with LLM-Driven Agents](https://arxiv.org/abs/2612.06788)

**<font color=#1a73e8>作者：</font>** Roman Sultimov, Mikhail Mozikov, Dmitrii Abramov 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Climate change is driving more frequent and severe disasters, putting people and infrastructure at risk. Protecting communities requires models that capture both natural disasters dynamics and how people behave under extreme conditions. This demo presents RESPOND, a multi-agent LLM-enhanced platform that jointly simulates natural hazards and human response. RESPOND couples high-fidelity flood AI forecasting an agent-based model of human behavior. LLM modules improve each agent decision-making, enabling context-aware reasoning over alerts, road closures, social signals, and changing water levels. The system simulates evacuation flows, resource seeking, and communication patterns producing actionable outputs for emergency management, urban planning, and policy. In the live demo one can run what-if or predicted scenarios, adjust assumptions, and observe emergent population behavior and risk hot spots in real time. By tightly coupling dynamic hazards with LLM-driven multi-agent behavior, RESPOND moves beyond fragmented tools and offers a practical, integrated platform for disaster preparedness and response.

---


### 80. [Correct but Unsafe: Memory- and Thread-Safety Violations in LLM-Generated CUDA Kernels](https://arxiv.org/abs/2612.06798)

**<font color=#1a73e8>作者：</font>** Mohamed Tarek Ibn Ziad, Bodhisatwa Chatterjee, Siva Kumar Sastry Hari 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> LLM-based coding agents now write GPU kernels in minutes. Agentic optimization loops and kernel benchmark leaderboards accept these kernels once they pass a handful of tests. Yet passing those tests says nothing about their memory or thread safety. We present the first large-scale empirical study of this gap, spanning eight frontier and open-weight models, two public benchmarks, a production agentic framework, and agentic optimization loops. We find that about one in seventeen test-passing kernels reads out of bounds, reads uninitialized memory, or has a data race, and nearly half of these return correct outputs even where they violate. Worse, half the violations occur at untested inputs, so a sanitizer run on the tested inputs misses them too. However, checking safety in every round of an optimization loop cuts GPT-6 Sol's unsafe final kernels from 17 to 2 of 157, at a 14% speed cost for the simplest check.

---


### 81. [Learning Variable Length Visual Tokens for Efficient Vision Language Models](https://arxiv.org/abs/2612.06803)

**<font color=#1a73e8>作者：</font>** Yusen Peng, Valentin Hofmann, Yuki M Asano 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image tokens account for much of the compute cost of vision language models (VLMs), particularly at high resolution. Prior research has sought to reduce this cost by pruning tokens deemed redundant or uninformative, primarily through training-free approaches focusing on general visual understanding tasks. In this work, we show that these approaches incur substantial accuracy losses on text-rich images, where they are outperformed by a simple finetuning strategy that pools consecutive fixed-size groups of image tokens. However, fixed pooling is fundamentally limited in that it compresses all regions uniformly, despite differences in the amount of information they might contain. We introduce VLVLM, a training-based approach that dynamically chunks image tokens using a lightweight boundary predictor. At 4x compression (i.e., using only 25% of the original image tokens), VLVLM retains 89% of the uncompressed models' performance on text-heavy visual benchmarks and outperforms both fixed pooling (87%) and training-free compression (82%), while preserving 99% performance on general tasks. Notably, the advantage persists under a more aggressive 8x compression: we obtain 85% retention compared with 81% for fixed pooling. These gains hold across VLM families, image encoders, and language model sizes (up to 14B). Further analyses show that the learned boundaries are semantically meaningful, aligning closely with text-rich regions. Code: this https URL. Website: this https URL.

---


### 82. [Timeline as Interface: Unified Text--Motion Generation and Understanding with Temporal Precision](https://arxiv.org/abs/2612.06805)

**<font color=#1a73e8>作者：</font>** Rong Ou, Baoze Du, Ye Tian 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce TiMo, a unified text-motion model that uses a textual timeline, an ordered list of time-stamped segment descriptions, as the interface for both generating and understanding motion. Existing unified models mostly pair a whole clip with one caption or retrieve per-frame labels from a fixed vocabulary, and none can both generate segments at user-specified times and decompose an untrimmed sequence into free-form, time-stamped descriptions. The two directions are hard to serve with one network: understanding emits discrete tokens one by one, while timed generation needs continuous motion of a preset length. TiMo turns each layer of a pretrained Llama decoder into a Mixture-of-Transformers block. Motion enters as slots holding continuous latents of a frozen causal variational autoencoder; slots use a trainable copy of the layer weights, text keeps the frozen originals, and, inside the decoder, the modalities meet only in joint self-attention. For understanding, the language-model head decodes a timeline under a causal mask. For generation, the requested duration fixes the number of slots, each slot is conditioned on its segment, and a flow-matching head denoises all slots in parallel. On CompMo dense motion captioning, TiMo improves over DEMO by 98% in SODA, 133% in CIDEr and 46% in localization F1, and an ablation attributes most of this margin to joint training. On the MTT benchmark of STMC, in its single-track form and without benchmark-specific training, TiMo generates each timeline in a single pass with per-segment retrieval accuracy comparable to methods that compose separately generated segments at test time.

---


### 83. [Same Runs, Different Winner: Step-Limit Leaderboards Can Pick the Wrong Coding Agent](https://arxiv.org/abs/2612.06816)

**<font color=#1a73e8>作者：</font>** Amit Singh Bhatti, Vishal Vaddina  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Coding-agent leaderboards compare models under a step limit, and their charts estimate how each model would score with fewer steps by reading shorter limits off one longer run. The SWE-bench leaderboard's chart counts a task as solved at a limit only if the agent submitted a passing answer within that many steps (completion-only scoring). But an agent that runs out of steps still leaves code behind, and that code often already passes the hidden tests. We grade it instead (the stopped-state score). In a pre-registered test we stopped GPT-5.4-mini and MiniMax-M3 at a real 30-step limit on 150 held-out SWE-bench Verified tasks, under two agent harnesses, and scored the same runs both ways. The two scores name opposite winners: completion-only puts GPT-5.4-mini ahead by 22 and 32 points, while the code the runs left puts MiniMax-M3 ahead by 13 and 20. All four 95% intervals exclude zero, and the registered test that the two scores differ is confirmed on both harnesses. Post hoc, the flip remains after dropping the 93 tasks in which MiniMax-M3 read outside copies of the code. In long runs of five models, completion-only understates every model at 10 steps, by 16-52 points on terminus-2, and, as pre-registered, the step limit itself reorders the pair. Our measurement system, CURVE (Cap-Unaware Replay for Validated Evaluation), snapshots the repository after every step or replays logs, so one long run gives the stopped-state score at every smaller limit; it matched real 30-step runs in three of four model-harness cells, for an extra third of the agents' container time. Rankings built on completion-only scores can pick the wrong model for a budget; grading where runs stop gives the ranking a budget-limited deployment actually gets.

---


### 84. [Beyond Source Records: Benchmarking Memory Control in LLM Agents](https://arxiv.org/abs/2612.06827)

**<font color=#1a73e8>作者：</font>** Xuewen Wang, Ziao Chen, Jiaying Lei 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model agents rely on external memory to sustain tasks across interactions. Changing a source record, however, may leave information in summaries, plans, or task outputs, creating a tension between memory control and task continuity. We present an experimental framework and a 600-scenario benchmark covering three history types and four operations: deletion, invalidation, supersession, and isolation. It includes 1,900 normal tasks and 4,550 independent diagnostic queries. We measure behavioral violations, task completion, and joint success, comparing four memory-management approaches on two models and Record Control with Full History across model families and parameter scales on a shared, stratified subset. We also examine maintenance of summaries, plans, and task outputs. Letta achieves the lowest overall behavioral violation rate on both main models, reducing violations relative to Full History by 2.1 percentage points on Qwen3.8-27B and 0.3 on Gemma 4 31B IT, while task completion rises by 1.9 points on Qwen but falls by 16.8 on Gemma. Record Control achieves the highest joint success on Qwen, exceeding Full History by 10.5 points; Full History performs best on Gemma. On Gemma, maintaining derived objects alongside source-record control improves joint success over Record Control by 3.1 and 10.9 points in the main-benchmark and cross-model-subset ablation samples, respectively. Disabling summary maintenance reduces joint success by 5.9 and 13.2 points relative to full maintenance in these samples. These findings show that memory control depends on both source-record changes and the information agents carry forward into subsequent tasks.

---


### 85. [Minding in 360$^\circ$: Perceiving and Predicting Beyond the 2D Plane for Omni-Scene Understanding](https://arxiv.org/abs/2612.06828)

**<font color=#1a73e8>作者：</font>** Yuan Liu, Xuecai Hu, Yong Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In contrast to 2D perspective images with a narrow field-of-view (FOV), omnidirectional scenes (omni-scenes) encompass a continuous 360$^\circ$ scope, yielding broader spatial coverage and richer contextual semantics. While Multimodal Large Language Models (MLLMs) have significantly advanced general vision-language tasks, they still face two primary challenges in comprehending panoramic environments under Equirectangular Projection (ERP). (1) Vulnerability to spatial distortion in ERP panoramas. The geometric distortion and uneven spatial sampling of panoramas make it difficult for MLLMs with 2D perspective pre-training to model panoramic 3D spatial representations. (2) Susceptibility to massive context-irrelevant elements. The continuous 360$^\circ$ FOV of omni-scenes inherently encompasses extensive contextual information, making it more challenging for MLLMs to focus on target regions. To address the aforementioned limitations, we propose the Minding360$^\circ$ framework, integrating panoramic 3D spatial modeling with target-oriented latent prediction. First, to overcome the spatial distortions in panoramas, we design a dual-encoder architecture comprising a 3D and a 2D encoder to jointly model panoramic spatial and semantic representations. Second, to mitigate the distraction of context-irrelevant elements, we introduce a dual-stream latent predictive paradigm, leveraging spatial and semantic latent tokens to guide the model to focus on the target. Furthermore, to facilitate this predictive paradigm, we design a target-driven data construction strategy to extract target features, supervising the latent representations. Experiments show that our approach achieves state-of-the-art performance across multiple benchmarks. Notably, on PanoSpace-Bench, Minding360$^\circ$ yields a gain of 10.1 points over the baseline in average score.

---


### 86. [CARPO: Calibrated Affective Reasoning Policy Optimization for Multimodal Emotion Recognition](https://arxiv.org/abs/2612.06841)

**<font color=#1a73e8>作者：</font>** Haobo Liang, Changsheng Ma, Jiajie Jing 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with Group Relative Policy Optimization (GRPO) has improved the reasoning capabilities of multimodal large language models, yet transferring it to emotion reasoning remains difficult. Discrete hard-label rewards cannot capture the continuous and subjective nature of human affect, while unconstrained process rewards reinforce reasoning that is logically coherent but factually incorrect. We identify two interconnected failure modes: reasoning-answer inconsistency and coherent hallucination. To address them, we propose CARPO (Calibrated Affective Reasoning Policy Optimization), a GRPO-based reinforcement learning framework that anchors reasoning consistency in prediction correctness. Its core mechanism, correctness-anchored adaptive modulation, gates the consistency reward quadratically by classification evidence, so that coherence is credited in proportion to correctness rather than independently of it, and requires neither a learned reward model nor an external verifier. Two components supply the quantities this gate acts on. Hierarchical minimal-sufficient evidence distillation compresses free-text reasoning into quantifiable, causally grounded intermediate states, forming an information bottleneck. On these states, process self-consistency measures agreement among cue-level affect, candidate distributions, and the final prediction on the continuous valence-arousal (VA) manifold, while a peak penalty acts as an uncertainty calibrator that keeps plausible ambiguity instead of unwarranted certainty. Experiments on multiple benchmarks demonstrate that CARPO achieves state-of-the-art emotion recognition with competitive reasoning quality, with ablations showing that the correctness gate and the peak penalty each contribute to the imbalance-sensitive metrics.

---


### 87. [SMVP: Multi-View Visual Token Pruning for Accelerating Vision-Language Spatial Understanding](https://arxiv.org/abs/2612.06846)

**<font color=#1a73e8>作者：</font>** Yunfeng Fan, Zien Wang, Jinqiang Cui 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) are increasingly employed for 3D spatial understanding from multi-view inputs, yielding a large number of visual tokens and substantial overhead. Existing visual token pruning methods are mainly designed for the single-view setting. Transferring them directly to multi-view inputs exposes two challenges: (i) the neglect of spatial-support tokens that help the MLLM build spatial understanding through cross-view correspondence, and (ii) cross-view saliency redundancy, where the same content kept across views wastes the token budget and limits the richness of information. To address them, we propose Spatial Multi-View Pruning (SMVP), which prunes over the joint token pool of all views to preserve spatial-support tokens, termed anchors, while eliminating cross-view redundancy. First, SMVP locates the anchors by scoring them with the strength of cross-view co-visibility and the distinctiveness of matches. It then retains globally salient and complementary tokens while suppressing content repeated across views, spending the limited budget on more informative content. Requiring no training, camera poses, or external geometry model, SMVP retains 98.4% and 95.1% of the full-token performance of two MLLMs on three benchmarks with only 10% of the visual tokens, which requires only 13% of the language-model FLOPs. The code is available at this https URL

---


### 88. [Align-SQL: Aligning Schema and SQL Representations for Small-Model Text2SQL](https://arxiv.org/abs/2612.06867)

**<font color=#1a73e8>作者：</font>** Qin Wang, Youhuan Li, Zihui Si 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent LLM-based Text2SQL frameworks have achieved remarkable performance, yet their high inference latency and token costs pose significant barriers to practical deployment. Small open-source models offer a more cost-effective alternative, while they frequently suffer from inadequate schema grounding, leading to incorrect column-table associations and hallucinated schema elements. Existing approaches attempt to mitigate these issues through large-scale supervision, which however incurs expensive data construction and training overhead. Nevertheless, we argue that effective schema grounding and SQL generation can be learned more efficiently by leveraging properly designed data representations. To this end, we propose column-atomic binding as an aligned representation foundation for both database schemas and SQL queries, explicitly binding each column to its corresponding table. Building upon the column-atomic binding, we introduce two complementary representations: F-Schema, a flattened schema representation that enhances the model's comprehension of database structures, and F-SQL, a simplified SQL representation that eliminates redundant aliases and eases table-mapping resolution during generation. With these representation-aligned data, we train our model Align-SQL using supervised fine-tuning (SFT) and reinforcement learning (RL) with a tailored reward function. Extensive experiments on seven datasets demonstrate that Align-SQL achieves superior performance over competitive baselines, while requiring significantly less synthetic training data and substantially lower computational overhead.

---


### 89. [RednoteMT:Technical Report](https://arxiv.org/abs/2612.06874)

**<font color=#1a73e8>作者：</font>** Linjuan Wu, Yiwen Qiu, Ye Guo 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Social media translation requires preserving cultural meaning, emotional tone, and communicative intent under incomplete context and continually evolving language, making both translation and its evaluation this http URL present RednoteMT, a model family and development framework that uses cultural effectiveness as a shared objective for evaluation, data construction, post-training, and this http URL framework combines Agent Judger, a domain-specific evaluator augmented with adaptive cultural knowledge retrieval, and Agent Translation, a pluggable workflow in which models decide whether to retrieve external evidence before producing a this http URL on this framework, we train RednoteMT-pro from GLM-5 (744B-A40B) through supervised fine-tuning and group relative policy optimization, and RednoteMT from Qwen3.6-27B through agentic supervised fine-tuning on refined trajectories covering retrieval decisions, tool use, and evidence-informed this http URL CUE-MT, a human-evaluated set of 980 social media translation examples, RednoteMT-pro achieves state-of-the-art performance among the large models evaluated, with a culturally ineffective translation rate of 4.49%, tied with this http URL 27B RednoteMT model achieves a 5.82% culturally ineffective translation rate in non-thinking mode. Together, the two models target a balance between cultural effectiveness and inference efficiency through complementary model scales and training strategies.

---


### 90. [LIMBO: LLM-Guided Interpretable Mechanism-Calibrated Bayesian Optimization](https://arxiv.org/abs/2612.06880)

**<font color=#1a73e8>作者：</font>** Mingyuan Hou, Qiaozhu Zhai, Wenkai Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> LLM-assisted Bayesian optimization (BO) has shown promise for accelerating expensive black-box optimization by leveraging semantic and contextual knowledge that standard BO often ignores. Existing methods typically use LLMs to propose candidates, initialize the search, or provide preferences, but rarely validate or calibrate hypotheses against observations, potentially leaving hallucinated knowledge to undermine optimization performance and surrogate reliability. To address these challenges, we propose LIMBO, a BO framework that couples efficient search with optimization-oriented interpretability through a feedback loop: LLM-derived mechanism hypotheses are encoded as human-inspectable basis functions to construct the surrogate and accelerate cold-start search, while observations acquired during BO calibrate the hypotheses that explain high-performing regions, where expert interpretation is most actionable. LIMBO injects LLM-derived domain knowledge into the surrogate as mechanism basis functions and jointly models these with a residual Gaussian process, allowing observations to assess and adjust the contribution of each proposed mechanism hypothesis. It further uses the KL divergence between the mechanism-only posterior and the full mechanism-residual posterior as a discrepancy signal to guide sampling toward regions where the mechanism branch and the data-driven surrogate disagree. After each evaluation, the resulting evidence is fed back to the LLM to revise the mechanisms for the next iteration. Comprehensive experiments on 6 synthetic benchmarks, hyperparameter optimization tasks, and chemical optimization problems demonstrate that LIMBO improves optimization efficiency and surrogate prediction accuracy in high-performing regions while remaining robust to unreliable LLM-generated mechanism hypotheses.

---


### 91. [Reasoning on Demand for Production Multi-Agent Assistants](https://arxiv.org/abs/2612.06883)

**<font color=#1a73e8>作者：</font>** Rohit Kumar, Eeshan Dhawan, Prateek Kulkarni  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A multi-agent assistant must repeatedly decide which agent acts next. Continuous reasoning (ReAct) makes this decision with an LLM at every step, which is flexible but costly; upfront planning makes it once, which is cheap but commits to a plan before the runtime is observed. We study this trade-off in a deployed assistant for programmatic advertising, whose specialist agents retrieve campaign data, answer from documentation, and propose changes to live campaigns. Over identical agents, we compare continuous reasoning, upfront planning, and Reasoning on Demand (RoD), which executes an upfront plan and invokes an LLM only when rules flag a runtime anomaly or before a consequential hand-off. On 400 queries executed live and scored by domain experts, RoD matches the cost of upfront planning and the quality of continuous reasoning, at about 40% lower cost and half the median latency of ReAct. Our analysis reveals that static plans rarely suffer from execution failures; instead, they suffer from overcompletion, executing actions no longer justified by retrieved context. RoD excels at preventing these unwarranted actions, though it remains vulnerable to semantically flawed plans that execute without runtime anomalies.

---


### 92. [Diagnosing Coordination Failures in Multi-Agent LLM Systems: Plan Visibility, Revision Timing, and Task-Specific Remedies](https://arxiv.org/abs/2612.06884)

**<font color=#1a73e8>作者：</font>** Shun Cao  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Shared digital infrastructures increasingly bring together AI agents acting for different principals, yet little is known about how information visibility and revision timing jointly shape their coordination. This work studies 1,817 organizations of 14 LLM agents (GPT-6 Luna and DeepSeek V4.1) performing threshold-provision, congestion, and renewable-commons tasks. Under simultaneous revision, full visibility reduced goal attainment below isolation by 41 percentage points for GPT-6 Luna and 15 for DeepSeek, whereas sequential revision raised attainment in congestion and the commons over 97%. The mechanisms differed across tasks. In congestion, agents did not sufficiently scale corrections to the number of concurrent revisers, producing aggregate overshoot; a team-total dashboard did not prevent it. In threshold provision, visible nonparticipation triggered further withdrawal for GPT-6 Luna, which the dashboard substantially reduced. These findings provide observable diagnostics for coordination failures and show that infrastructure design should match information and update policies to the mechanism generating failure.

---


### 93. [Should LLM Agents Override a Strong Intrusion Detector? Measuring Corrections and Harms](https://arxiv.org/abs/2612.06885)

**<font color=#1a73e8>作者：</font>** Mohammad Shafayet Jamil Hossain, A.B.M. Kamrul Islam Riad, Mohammad Ishtiaque Khan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents are increasingly used in cybersecurity, but their ability to improve intrusion detection remains unclear. This study evaluates five machine learning models using the CICIDS2017 dataset containing 2,830,743 network flows. XGBoost achieved the highest accuracy of 99.9341% on 424,612 test flows compared to other models. We then compared XGBoost with a standard LLM and a tool-assisted Agentic AI, both using Qwen3-4B. Among 97 confidence-stratified test cases, the standard LLM reproduced all XGBoost decisions, while the Agentic AI changed 18 decisions, correcting 2 errors but introducing 16 new ones. As a result, accuracy decreased from 82.47% to 68.04%, and false positives increased from 4 to 18. These findings suggest that access to additional tools and explanations does not necessarily improve intrusion detection. This study also introduces an evaluation framework that measures both the benefits and harms of AI-based decision review.

---


### 94. [PTT-Lab: A Platform for Multi-Granularity Personalized Turing Tests](https://arxiv.org/abs/2612.06886)

**<font color=#1a73e8>作者：</font>** Shuo Miao, Peizhen Sun, Yueyue Wu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As large language models (LLMs) increasingly serve as personalized assistants and agents, their ability to faithfully simulate specific individuals becomes an important yet difficult-to-evaluate capability. We introduce the Personalized Turing Test (PTT), a human-centered evaluation mechanism for assessing individual social simulation, in which authentic materials and AI-generated simulations of a named individual are distinguished through blinded comparison. To operationalize this mechanism in an initial professional setting, we develop PTT-Lab, a web-based annotation platform designed for academic writing. A corpus of 21 authors across five professional domains in Chinese and English is used to support evaluation across three simulation granularities and three information exposure levels. Outputs from a number of recent individual-simulation methods are included as evaluation baselines, while customized tasks can also be accommodated under the same protocol. Evaluators provide source judgments, confidence ratings, and evidence-grounded explanations, which are linked to textual evidence and interaction records for subsequent inspection. Together, PTT and PTT-Lab provide a unified evaluation mechanism and extensible infrastructure for systematic, human-centered research on individual social simulation.

---


### 95. [Reranking Misses the Bridge: Diagnosing Multi-Hop RAG Failures with Grounded-Bridge Reranking](https://arxiv.org/abs/2612.06892)

**<font color=#1a73e8>作者：</font>** Jeewoo Yoon, Seong Choi, Jinyoung Han  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Retrieval-augmented generation (RAG) has become the standard recipe for knowledge-intensive question answering, and its hardest setting is multi-hop QA, where evidence must be chained across passages. However, the reranker that selects which retrieved passages reach the reader often fails in this setting: standard cross-encoders and listwise LLM rerankers are unstable or even harmful on multi-hop queries. We trace this failure to the query-invisible bridge: a later-hop gold passage is relevant to an intermediate bridge entity rather than to the query surface, so relevance-based rerankers demote or drop gold that is already in the candidate pool; we confirm this diagnosis causally with an oracle bridge-injection probe. To address this issue, we propose Grounded-Bridge Reranking (GBR), a training-free reranker that (i) recovers the bridge entity through a citation-backed reasoning chain in a single LLM call, and (ii) grounds the recovered bridge against the corpus through a named-entity index with a global-frequency gate, promoting the query-invisible gold into the top-5 with no extra LLM call and no graph. Extensive experiments with four retrievers on six benchmarks, covering 7,255 multi-hop, single-hop, and news-domain queries, demonstrate that GBR ranks first on recall@5 in every evaluated retriever x benchmark cell (by up to 15 points over no reranking, with the gain significant on every multi-hop cell) and is never significantly worse than any baseline on F1, while decoding 3.5x fewer tokens than listwise reranking.

---


### 96. [Clutch: Reasoning by Consequence with Selective Chain-of-Thought for Driving VLAs](https://arxiv.org/abs/2612.06901)

**<font color=#1a73e8>作者：</font>** Jacob Yeung, Wenyuan Zhang, Nadine Chang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Embodied agents must decide when explicit reasoning improves an action, and then carry out the action the reasoning states. Driving vision-language-action models (VLAs) write their reasoning as a chain of thought (CoT) before they output a trajectory, yet always using CoT yields small gains over never using it and can even degrade driving performance. Across six VLAs, we find that CoT improves driving performance when the car must act, such as passing a stopped car or taking a turn, and degrades it when the car should keep going in its lane. CoT degrades driving performance for two reasons: the CoT can be wrong, or the trajectory can fail to `listen' to a right CoT. We train a router, Clutch, that decides whether to execute the trajectory generated with CoT or the one generated without it, so that the car does not act on a wrong CoT. The trajectory fails to listen because its decoder learns to rely on the high-dimensional sensor input, which predicts the driver's action in most scenes. Counterfactual supervision removes this shortcut: we train the decoder on CoTs that state a different action, each paired with a trajectory that carries it out. Clutch outperforms always and never using CoT for every VLA in every evaluation and achieves over $7\times$ the gain of a prior router. With counterfactual supervision, CoT improves driving performance over $4\times$ more when the car must act, and Clutch achieves its largest closed-loop gain. These findings echo a lesson from human cognition: the value of reasoning depends on both its influence on action and the judgment to use it selectively.

---


### 97. [RSR-Edit: Suppressing Contextual Knowledge Rollback via Stage-Specific Refinement](https://arxiv.org/abs/2612.06917)

**<font color=#1a73e8>作者：</font>** Keli He, Xiaopeng Li, Shasha Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Knowledge editing updates specific factual associations in large language models without full retraining. In deployment, prompts may include contexts that mention outdated facts. Under such conditions, an edited model may revert to the original answer despite producing the target answer on the clean prompt, a phenomenon known as contextual knowledge rollback. Existing work has identified rollback-related components or regularized contextual representations globally, but the computational pathway through which original knowledge is reactivated remains unclear. In this work, we investigate contextual knowledge rollback through the lens of factual recall. Stage-specific interventions provide evidence consistent with a three-stage account: old-fact-related prefixes are associated with changes in early-layer subject multilayer perceptron (MLP) key representations, interventions on middle-layer attention affect propagation toward the prediction position, and late-layer attention contributes to the extraction of the original answer. Based on these findings, we propose Rollback-Suppressing Refinement (RSR-Edit), a stage-specific post-edit framework for locate-then-edit methods. RSR-Edit assigns targeted objectives to the three stages and coordinates their optimization while restricting parameter updates to the editable scope of the base editor. Experiments across five editing methods, three model backbones, two datasets, and three prefixes show that RSR-Edit generally suppresses rollback. Together, the intervention findings support a possible three-stage account of rollback, while the evaluation results show the effectiveness of stage-specific refinement across white-box locate-then-edit methods.

---


### 98. [FrontierDrugBench: Benchmarking Intrinsic LLM Capabilities Across Drug Discovery and Development](https://arxiv.org/abs/2612.06918)

**<font color=#1a73e8>作者：</font>** Duo An, Lei Bai, Mingchen Chen 等 41 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> General-purpose large language models (LLMs) are beginning to predict biological outcomes directly from sequences and experimental context, yet whether these intrinsic capabilities extend across end-to-end drug discovery and development remains unclear. We introduce FrontierDrugBench, an expert-designed benchmark of 1,154 tasks across five domains from disease biology to clinical research, grounded in experimental measurements, structural references and clinical annotations. We evaluate 12 frontier LLMs without retrieval, code execution or specialist prediction tools. Leading models outperform the evaluated specialist pipelines on selected ADMET, pharmacokinetic and binding-site tasks. On pharmacokinetic tasks, the highest-scoring LLM achieves a normalized score of 52.4, compared with 43.9 for the strongest specialized model. However, LLMs remain far behind specialized models in challenging tasks like protein structure prediction, potency ranking and quantitative in vivo prediction. Notably, newer LLMs score approximately 8% higher on average than those released six months earlier, reflecting greater emphasis on biomedical data during training. FrontierDrugBench provides a common framework for tracking these capabilities and testing whether advances on individual tasks translate into broader competence across drug discovery and development.

---


### 99. [Fast and Slow Thinking in AI](https://arxiv.org/abs/2612.06928)

**<font color=#1a73e8>作者：</font>** GuangYang Wu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Adaptive-compute Mixture-of-Experts (MoE) language models aim to skip computation on easy tokens and spend the saved FLOPs on harder tokens. We compare 19 architectures across 50 full training runs (about 4.07B bilingual tokens), controlling for parameter count and measuring realized FLOPs and GPU throughput. The study covers heterogeneous expert depth, learned depth, early exit, Adaptive Computation Time, and dynamic width. In a scaling benchmark with 12 models and 3 seeds at 12.97 PF, we find that (1) all adaptive reallocation designs beat Vanilla MoE in short single-seed runs at 2.6 PF, but the advantage reverses between 20M and 30M tokens, and none wins at 100M tokens across three seeds. (2) Whole-block early exit is the only reallocation scheme that consistently correlates token difficulty with compute across domains (Spearman $\rho$ from 0.17 to 0.29), yet its negative log-likelihood is 0.044 nats higher than that of uniform Block-Loop MoE. (3) Fast-Slow Loop-MoE combines whole-block looping with zero-compute skip routing. It turns about 18% per-token FFN savings into 22.4% more training tokens and optimizer updates at the same compute budget. Across three seeds it outperforms all 11 alternatives, with the lowest validation loss ($2.9916 \pm 0.0010$), the highest multi-step reasoning accuracy ($79.6 \pm 3.0$%, including 70.5% on compositional arithmetic versus 54.0%), and the lowest peak VRAM (6,401 MB).

---


### 100. [Towards Updated Standards for Dictionary Examples for English Learners: An Evaluation Framework for ChatGPT-Generated Illustrative Sentences](https://arxiv.org/abs/2612.06930)

**<font color=#1a73e8>作者：</font>** Jing Lyu, Xiqin Liu, and Reka R. Jablonkai  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Developments in GenAI systems like ChatGPT have opened up new possibilities for supporting language education, including the automated generation of illustrative example sentences for learners. One promising application is the generation of dictionary-style examples, but it remains unclear to what extent ChatGPT-generated English sentences can be considered good dictionary examples, or how such illustrative examples can be effectively evaluated. This study presents an improved evaluation framework and a corresponding prototype, extending established criteria for good dictionary examples (Kilgarriff et al., 2008). Designed to assess the linguistic and pedagogical quality of illustrative example sentences, the framework enables systematic comparison between ChatGPT outputs generated via zero-shot prompting and human-curated examples from three authoritative English learner's Dictionaries (ELDs). The proposed framework is multi-dimensional, incorporating key parameters such as completeness, salience, intelligibility, informativeness, typicality, diversity, complexity, and sensitivity. These dimensions align with both lexicographic standards and pedagogical priorities, offering an innovative model for evaluating example sentence quality in language education. Findings reveal that while ELD examples generally demonstrate high standards, they do not consistently represent optimal performance across all dimensions. ChatGPT-generated examples, when assessed using the framework, show promising potential for scalable, quality-controlled use of dictionary example sentences. The prototype operationalise these insights, supporting principled selection and refinement of GenAI outputs for learn-facing applications.
Keywords: ChatGPT; learner's dictionary; illustrative examples; GDEX; AI-assisted language learning; GDEEF

---


> [!TIP]
> 当前位于：**51-100**（第 2/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-243](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
