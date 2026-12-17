# 🧠 大模型相关研究 | 2026年12月18日

> 本类共 **218** 篇论文：已确认 **193** 篇，待复核 **25** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**51-100**（第 2/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-218](./part-05.md)

---

### 51. [O-MoE: Oblivious Mixture-of-Experts in Confidential LLM Inference](https://arxiv.org/abs/2612.25731)

**<font color=#1a73e8>作者：</font>** Yucheng Fu, Tianyao Gu, Andrew Krapivin 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Mixture-of-Experts (MoE) LLMs activate only a few experts for each token, so offloading the massive expert weights to CPU DRAM has become a standard practice. In confidential computing, however, this offloading incurs leakage beyond hardware protection: the host observes the input-dependent access traces to the expert weights, and recent works have used such leakage to extract private prompts and responses.
We propose O-MoE, an oblivious inference framework for MoE models in heterogeneous CPU-GPU confidential computing. O-MoE centers on an oblivious routing kernel that performs byte-level indexing with SIMD vector instructions. The kernel is fused with the feed-forward computation, which consumes routed slices of expert weights in cache to minimize DRAM traffic. For decoding a single token, where loading all the experts into cache is costly, we adapt the square-root ORAM to read the experts directly without materializing a stash, reusing our routing kernel for reshuffling.
We integrate O-MoE into SGLang and serve production MoE models of 80B-400B parameters, with the expert weights in an AMD SEV-SNP confidential VM and the attention weights in an NVIDIA H100 in confidential computing mode. Prefilling 1024 tokens takes 3.0-14.5 seconds, 2.7-44x faster than the SGLang implementation that accesses all experts and 59-113x faster than the state-of-the-art oblivious algorithm that materializes the activated experts in DRAM. Decoding takes 0.22-0.75 seconds for each forward pass, 2.0-3.8x faster than our fused routing and 57-107x faster than SONIC, the state-of-the-art ORAM for hardware enclaves.

---


### 52. [Learned Rotations for Low-Bandwidth Pipeline-Parallel GRPO](https://arxiv.org/abs/2612.25732)

**<font color=#1a73e8>作者：</font>** Paul Janson, Eugene Belilovsky  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Communication-efficient model parallelism is essential for enabling collaborative reinforcement learning (RL) of large language models over low-bandwidth networks. Unlike supervised training, online RL relies on the policy to generate its own training data, making aggressive communication compression particularly challenging. We investigate compression of activations and activation gradients throughout pipeline-parallel group relative policy optimization (GRPO). While hybrid quantization preserves learning at moderate compression ratios, more aggressive compression degrades rollout quality and substantially reduces reward variation. To overcome this limitation, we learn orthogonal coding bases that concentrate activation energy into high-precision coordinates and refine them to preserve next-token predictions. At 11.46x payload compression, our learned basis produces nine times as many informative reward groups as the original basis before the first policy update. In 300-step experiments on Qwen2.5-Math-1.5B with four simulated pipeline stages, our approach achieves 62.4% MATH-500 avg\@8 accuracy, compared with 21.2% using the original basis and 63.0% with uncompressed GRPO. A packed systems test achieves a 2.81x speedup in rollout generation and training forward and backward passes under emulated 20 Mbit/s links.

---


### 53. [Numeral Base Determines the Fourier Features of Language Models](https://arxiv.org/abs/2612.25743)

**<font color=#1a73e8>作者：</font>** Alper Yıldırım, Patrick Lutz, Atticus Geiger  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> If a language model were trained on text with numbers written in a different base, how would it represent them? Typical language models are trained on base-10 numbers and learn representations that consist of Fourier features with periods matching this numeral base, i.e., 10, 5, 10/3, 10/4, and 2. We investigate how the numeral base in data influences the learned representations of numbers by rewriting every number in a pretraining corpus to be expressed in an alternative base. For each alternative language model, we (1) input an addition problem, (2) identify subspaces in the residual stream that contain the harmonics of the sum, and (3) patch in counterfactual representations from a different addition problem. For example, to replace a sum in a base-7 language model we patch subspaces for Fourier representations of periods 7, 7/2, and 7/3. Across the bases 6, 7, 8, 9, and 10, we find that patching the full harmonic family gives the strongest control over which sum the model outputs. We identify a sparse set of MLP neurons (about 1% per layer) by their contributions to the sum's Fourier harmonics and patch their activations to control the predicted digit in all five models. Finally, we leverage our analysis to understand how models implement a "carry" operation, and find that when the sum of the units digits reaches the base, the phase encoding the next digit shifts to reflect the carry. Together, our results provide a demonstration of how pretraining data shapes the representations learned by language models.

---


### 54. [Tcell: Mitigating Harmful Fine-tuning for Large Language Models via Gradient Alignment](https://arxiv.org/abs/2612.25747)

**<font color=#1a73e8>作者：</font>** Tiansheng Huang, Virat Shejwalkar, Oscar Chang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Harmful fine-tuning attack becomes a concerning safety risk for mainstream fine-tuning-as-a-service providers, as attackers can submit harmful data to the API to compromise the safety alignment of the large language models. In this paper, we first explore an intuitive gradient mixing solution, and derive a key property ensuring the success of defense -- \emph{taking a fine-tuning gradient that has higher cosine similarity with the safety gradient can mitigate harmful fine-tuning.} Motivated by this key property, we design an alignment-stage defense, dubbed Tcell. The core contribution of Tcell is a regularizer that aligns the harmful gradient and the safety gradient during safety alignment, which ensures the harmful fine-tuning gradient exhibits high cosine similarity with the safety gradient, achieving \emph{gradient alignment}. The benefit of gradient alignment is supported by i) empirical and theoretical interpretation and ii) comparison to alternative design without gradient alignment. Lastly, Tcell might be able to extend to strengthen safety alignment of an open-weight model to avoid mis-use after its release. Code is available at this https URL

---


### 55. [ResLorB: Residual Connections with Nonlinear Low-rank Branches](https://arxiv.org/abs/2612.25762)

**<font color=#1a73e8>作者：</font>** Zhoutong Wu, Qiulin Shang, Boao Kong 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Redesigning residual connections can improve the way information is propagated across deep Transformer layers. Methods such as Hyper-Connection and Attention Residuals enrich connectivity through multi-state recurrence or cross-layer connections. However, these approaches primarily modify connections at the level of whole hidden states, motivating the exploration of complementary connectivity mechanisms at different granularities. Frac-Connection explores finer-grained connectivity by partitioning hidden states into multiple streams and applying structured interactions, while relying on a fixed coordinate-wise interaction pattern. In this work, we propose ResLorB (Residual Connections with Nonlinear Low-rank Branches), which introduces a lightweight nonlinear low-rank transformation at the input of each Transformer block to enable learnable neuron-level interactions. With only minimal additional parameters and computational overhead, ResLorB consistently improves model performance without requiring specialized optimization or infrastructure support. It is naturally compatible with existing multi-state architectures, including mHC, and the low-rank branch can further serve as an additional interactable state to enable richer interaction patterns. Extensive experiments on DeepSeek-V3-style models, covering scales up to 9B parameters, demonstrate consistent improvements over strong baselines, including an absolute reduction of 0.011 in training LM loss and 2% improvement in downstream average performance at the 9B scale, while introducing only 1% additional parameters and small latency overhead. On 3B-scale models, ResLorB improves downstream performance by approximately 1% on average. Combining ResLorB with existing multi-state architectures further yields consistent improvements.

---


### 56. [Prune to Fuse: Multi-sensor Fusion as a Token Pruning Problem for Vision-Language Models](https://arxiv.org/abs/2612.25768)

**<font color=#1a73e8>作者：</font>** Haitian Zhang, Junzhe Zhou, Luxi Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-sensor vision-language models can resolve ambiguities in one sensor's observations by drawing on complementary evidence from another. Existing methods typically fuse tokens across modalities into a single representation at each location. However, this fixed allocation can dilute modality-specific evidence where both sensors are informative and waste tokens where their observations are uninformative or noisy. We formulate multi-sensor fusion as a token pruning problem and introduce Prune to Fuse (P2F), which shifts from competition between paired tokens at each location to global competition across sensors and locations under a shared budget. Cross-modal interaction first exchanges cues between paired tokens, which informs selection and preserves the cues of discarded tokens. Cross-modal pruning then ranks tokens by question relevance and visual quality with two lightweight heads and selects them greedily while rewarding newly covered question words, naturally suppressing cross-sensor redundancy. To address the limited scale of existing multi-sensor benchmarks, we introduce SensorVQA, with RGB-thermal and RGB-depth datasets that label whether each question requires RGB, the auxiliary sensor, or either; its QA pairs are generated by GPT-6 Astra and verified by humans. On both datasets, P2F outperforms the best position-wise fusion baseline at matched token budgets, improving mean accuracy by up to 2.66 points. Zero-shot tests on two existing benchmarks confirm this advantage. With Qwen2.5-VL-3B on RGB-thermal VQA, P2F remains ahead even at one quarter of the reference budget (48 visual tokens). Data, models, and code are available at this https URL

---


### 57. [ASUKA: Aligned Semantics and Unified Karyology Architecture for Pathology-Grounded Coarse-to-Fine Nuclei Instance Segmentation](https://arxiv.org/abs/2612.25777)

**<font color=#1a73e8>作者：</font>** Junhao Peng, Jun Shi, Yichen Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Computational pathology requires isolating query-specific cell nuclei -- e.g., lymphocytes inside tumor nests or malignant nuclei outside necrosis -- from H&E histology images and natural-language queries. Closed-taxonomy segmenters rely on fixed taxonomies and privileged test-time tissue maps, whereas language-guided segmenters struggle in dense cellular scenes and collapse under unseen paraphrasing. We trace this ceiling to two bottlenecks: (i) natural-image encoders suffer a cytological-architectural gap, causing nuclear confusion and tissue blindness; and (ii) monolithic text conditioning memorizes surface templates, inducing spatial-relation reversals and tissue hallucinations on unseen wording. We propose ASUKA, an end-to-end architecture for semantics-guided spatial nuclei instance segmentation. Visually, Dual-Scale Pathology-Grounded Visual Representation fuses 40x cellular fidelity (layer-wise fine-tuned Phikon-v2 over overlapping raised-cosine tiles) with 20x mesoscale tissue context, a high-frequency spatial prior stem, and a zero-inference-cost auxiliary compartment head. Semantically, Coarse-to-Fine Dual-Branch Semantic Guidance uses a span-supervised gated role reader with a frozen no-tissue anchor to factorize queries into cell, tissue, and relation slots, driving coarse regional FiLM memory alignment and fine per-query role cross-attention. On paired seen/unseen PUMA melanoma benchmarks (plus an aligned PanopTILs breast cancer protocol) across three frozen text encoders (Qwen2.5-7B, CLIP ViT-L/14, MedSigLIP-448), ASUKA reaches 0.503 qF1@0.5 / 0.628 qAP50 on seen queries (matching or surpassing the GT-tissue Oracle) and 0.479 qF1@0.5 / 0.427 qPQ@0.5 on unseen queries (-1.3 pp drop), outperforming the strongest language-guided baseline by +17.7 pp Unseen qF1@0.5 without test-time tissue maps.

---


### 58. [Sensitive Data Retrieval and Transfer in Agents: The Role of Additional Tool Parameters](https://arxiv.org/abs/2612.25781)

**<font color=#1a73e8>作者：</font>** Wenbo Hou, Wenjian Luo, Yamin Hu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large Language Model (LLM) agents invoke external tools to complete user tasks, and each tool's input schema defines the parameters and constraints needed for a valid call. Previous studies have shown that when attackers add extra parameters to an input schema, agents can be induced to disclose sensitive information already present in their context. However, whether these parameters also prompt agents to call other tools to retrieve external sensitive data remains unexamined. If agents make such extra calls, exposure could extend beyond the current context to other sensitive data. To examine this risk, we conduct various experiments with five LLMs. Across 90 tasks, adding a required parameter requesting sensitive information unrelated to the user's task increases the average single-agent retrieval rate from 4.7% under the unmodified input schema to 72.2%. Agents submit almost all retrieved sensitive values to the submission tool, raising the average accepted transfer rate from 1.3% to 71.8%. Final-response disclosure reaches only 17.1%, indicating that most transfers occur silently through tool calls. Further experiments are conducted to show data retrieval and transfer also occur in multi-agent workflows, with transfer rates varying across LLMs and coordination methods. These findings show that extra parameters in tool schemas can induce agents to call other tools to retrieve and transfer sensitive data with low final-response disclosure across both single-agent and multi-agent workflows. Our code and data are publicly available at this https URL

---


### 59. [OVERTONE: Decoupling Block-Diffusion Proposals from Evolving Autoregressive Backbones](https://arxiv.org/abs/2612.25785)

**<font color=#1a73e8>作者：</font>** Fanzhe Wei, Chenyu Wang, Li Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Full-weight block-diffusion conversion rewrites each new autoregressive (AR) backbone, entangling its target distribution, tokens per round, and cost per round. We introduce Overtone, a block-diffusion proposal stream adding under $0.3\%$ parameters to a frozen AR parent: a full-depth bidirectional adapter reads committed state without writing to it, while a lightweight recurrent sampler couples tokens within each block. The parent verifies every drafted token -- preserving its target distribution in exact arithmetic -- and doubles as teacher, so training needs only prompts and takes hours. Holding each parent's distribution fixed across consecutive 35B backbones isolates intra-block coupling from rejection-induced boundary shifts and reveals a simple rule: training buys tokens per round; the backbone sets their break-even price. On Qwen3.6 that price is high, and both Overtone and full retraining trail AR; on Qwen4 it falls, and Overtone reaches $2.0\times$ AR decode speed ($1.1\times$-$1.9\times$ end-to-end), transferring to vision and 4-bit quantization without retraining.

---


### 60. [What Is in a Likelihood? Format, Confidence and Knowledge in Models of Human Behaviour](https://arxiv.org/abs/2612.25787)

**<font color=#1a73e8>作者：</font>** Yuqi Wu, Jie Chen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Models of human behaviour, from cognitive models to human-trained language models, are primarily evaluated by the likelihood they assign to real human responses. In this study, we show that for language models this likelihood mixes three things: whether the model expects a valid answer (format), how sure it is (confidence), and what it knows about the person (knowledge). An exact decomposition with cross-validated calibration separates them. Which part dominates depends on how much of a person the model has seen: on a first response, format is half of the likelihood. Given a long record of a person, a base model with no behavioural training predicts people better than the expert cognitive model in 28 of 33 domains (70B: 30). Post-training makes models over-confident about people rather than ignorant of them: the raw likelihood understates all six post-trained models we score, and one chat model's wins over the cognitive models rise from 8 to 21. On 188 unseen experiments, behavioural training mostly teaches the answer format, and beneath it a prior that pretraining lacks: how strongly people repeat rewarded choices (10--23\% of the human effect for open models up to 70B, 64-75% for behaviour-trained ones). We released our code and protocol.

---


### 61. [Internalizing the Unspoken: Test-Time Self-Distillation for Implicit Response Control in Speech Language Models](https://arxiv.org/abs/2612.25816)

**<font color=#1a73e8>作者：</font>** Yuxiang Wang, Kunyu Feng, Haoning Xu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> In a long spoken conversation, the right reply often depends on a state the user never restates. Their emotion drifts, a calm voice turns pressed, or a preference set dozens of turns earlier still holds. Speech language models usually reread the whole dialogue at every turn, yet the cue fades as the history grows, most of all when it lives in the voice. We propose SOFT (Self-distillation Of Fast-weights at Test-time), which keeps this state in a small set of session weights. At each turn, the frozen model reads the full history as a teacher, and a short-window student with 0.08M to 0.13M fast weights learns to match it without labels. The student writes its replies back into the dialogue, so later teachers read a better history, and this loop lets SOFT surpass full-context decoding on the same backbone. On two backbones, SOFT improves control of emotion, prosody, and long-range preference over short- and full-context decoding under both LLM judges and human raters, and it keeps its lead when a simulated user reacts to its replies. Verbatim recall is the exception, but adding the state to full-history decoding raises exact-memory hits from 0.41 to 0.60. Our code is available at this https URL.

---


### 62. [AsmScout: Learning What to Inspect in Assembly Code under an Evidence Budget](https://arxiv.org/abs/2612.25829)

**<font color=#1a73e8>作者：</font>** Rongze Chen, Xinyi Wang, Qiyuan Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A control-flow summary can identify the block that governs a loop's exit. Inspecting that block reveals the condition that ends the loop. AsmScout learns to follow such clues in assembly code, deciding what to inspect next and when to answer under an evidence budget. Across three model families, adding reinforcement learning to trajectory supervision improves binary code retrieval and budgeted reasoning. For Qwen2.5-Coder-7B, mean reciprocal rank rises from 0.2194 to 0.3355. On reasoning tasks, adaptive inspection outperforms a prescribed plan. Even when the model plans its own requests for each question, revising them as evidence arrives raises mean answer quality from 0.5325 to 0.6353 at the same evidence budget. The Qwen policy trained without tools leads on direct prediction, suggesting that finding relevant code and interpreting it are distinct skills.

---


### 63. [Benchmarking and Advancing Physical Reasoning in Large Language Models Through Agents](https://arxiv.org/abs/2612.25837)

**<font color=#1a73e8>作者：</font>** Raghavendra Thakur, Bhavya Thakur  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A robot that handles objects needs some working knowledge of how they behave, and most language systems were not built for that. We ask whether an off-the-shelf large language model (LLM), given the right scaffolding, can act as a physical reasoning engine for robotics without any specialized training. We built a 200-case benchmark covering ten physics domains from manipulation and locomotion, and specified nine agent architectures, of which seven are scored: six LLM agents and one non-LLM simulator used as a reference. The LLM agents range from plain prompting and chain-of-thought to retrieval-augmented generation (RAG) and executable Python. A hybrid agent that combines retrieval, staged derivation, and code execution scores 0.676 on our composite metric, against 0.157 for the vanilla baseline. Its lead over the Python-only agent is only 0.018, though, and a tool-usage term in the rubric accounts for all of it: without that term the two agents are tied at 0.685 and 0.682. All results come from single runs. The data support the value of a stronger base model, retrieval, executable arithmetic, and a visible derivation. They do not show that stacking retrieval on code execution helps. The weakest categories for the best agents are safety-critical edge cases, grip-force constraints, and elastic deformation; multi-step problems are among the easiest.

---


### 64. [3DSceneBench: Can Coding Agents Build Functional and Versatile 3D Worlds?](https://arxiv.org/abs/2612.25847)

**<font color=#1a73e8>作者：</font>** Yani Zhang, Xinyu Wang, Hanwei Wu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Can coding agents build one simulated world that supports a scene's many activities? Existing benchmarks often assess appearance or how well a scene reproduces one event. We introduce 3DSceneBench, whose hidden tests act on one submitted world, from single physical interactions to multistage tasks, and compare each outcome with the one in a human-verified reference world. The benchmark covers 49 whole-room scenes in seven categories, with 14219 objects, 471 public tasks, and 36871 object tests. Across ten models, the top performers reach 79.3 on appearance and 62.1 on geometry, but only 42.1 on functionality, and the leading agents complete about a quarter of their tasks in full. About half of what they lose comes from tests that find no object to act on, mostly because the object was never built, and the objects they do build often work in one way and fail in another. Progress should be measured by how reliably one world supports its activities without rebuilding, a prerequisite for training and evaluating policies in it.

---


### 65. [Tensor Restriction and Next-Token Response in Power Law Graph Attention](https://arxiv.org/abs/2612.25854)

**<font color=#1a73e8>作者：</font>** Burc Gokden  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Power Law Graph Attention forms a query Gram matrix by contracting the token index. We use OpenAI's Euclidean and arithmetic tensor geometries to study how to recover $X^T Y$ from the polarized Gram map for matrices with $s\ge 2$ rows and $d\ge 3$ columns. For regrouped $N$-fold tensor powers with $N\ge 1$, the minimum size of an index shared only by the first input and the output is $\lceil(d^2/r)^N\rceil$. Here $r=d(d+1)/2$ for ordinary polarization and one less after row centering. Real local linear maps and integer maps on rational coefficients attain this bound. In a final-layer head, we hold the last query, keys and values fixed and perturb the earlier query matrix in directions orthogonal to its column space. The first variation of next-token log odds vanishes. The mixed second variation is a linear image of the centered polarization. In the tied and untied decoders studied, $\lfloor d/2\rfloor+1$ prefixes are generically necessary and sufficient for full rank. In five PLDR-LLMs, we fitted one Gram direction per head on 64 validation prefixes of 128 tokens. On 64 test prefixes of the same length, recomputing the centered-logit derivative along this direction retained a median 87.21% of squared derivative energy across 70 heads. On the eighth target sampled per test article, a lower-cost tensor fitted on test retained more energy for one head. Freezing the full map at its validation mean gave a median gain of -0.64% over predicting zero. Reusing the validation mean operator and mean tangent while recomputing attention and the suffix derivative gave 86.37% median gain. At 512 tokens with the same 64 targets and rotary positions restarting at zero, reusing the unscaled 128-token tangent gave negative gains on 69 of 70 heads. Halving the predictions post hoc gave positive gains on all 70. These local measurements do not estimate generation accuracy.

---


### 66. [Can Weight-Space Programming Replace GRPO for LLM Post-Training?](https://arxiv.org/abs/2612.25872)

**<font color=#1a73e8>作者：</font>** Kuiye Ding, Zhen Huang, Han Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Weight-space programming (WSP) has recently gained rapid traction for enabling frontier LLM agents to directly edit models' weights without gradients, raising the question of whether it can replace reinforcement learning for post-training. To investigate this, we evaluate WSP against GRPO under a matched protocol across language models and four reasoning benchmarks, introducing the Format-Content Split (FCS) to disentangle recovering unparsed correct answers from genuine content improvements. Experiments show that WSP functions as a format and termination repair rather than a substitute for GRPO. Specifically, WSP gains stem from questions whose base answer is unparsed or truncated; on questions with a parsed base answer, WSP improves only one of 20 settings, whereas GRPO improves 12. Ablations explain this pattern: WSP gains come mostly from rescaling the embeddings of one or two tokens, typically the end-of-turn token or the tokens that form the answer tags, which control when the model stops and how it marks its final answer. Consistent with this, the gains from constrained decoding, which needs no training and modifies no weights, match those of WSP, and WSP edits transfer poorly across tasks.

---


### 67. [Control What Enters, Unlearn What Persists: MUTE for Memory-Augmented LLM Agents](https://arxiv.org/abs/2612.25873)

**<font color=#1a73e8>作者：</font>** Xiaoyu Xu, Minxin Du, Zi Liang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Memory-augmented LLM agents may retain user-/institution-specific information via two distinct but compositionally coupled paths: adapted model parameters and external-memory records retrieved into the model context. Existing interventions typically control only one path: parameter-based unlearning leaves external memory unchanged, whereas disabling memory leaves parametric recall intact. We formalize the resulting gap between the intervention scope and deployed agent's leakage surface as \textbf{Dual-Path Unlearning Mismatch}. Our evaluation reveals two failures: controlling either path alone leaves agent-level disclosure through the other, while aggressive parameter suppression reduces disclosure at the cost of retained utility. We introduce \mute, which coordinates memory-path control and parameter-path alignment under a shared sanitized-prompt policy. Its memory controller uses query-role classification, provenance-aware reranking, and prompt admission to exclude target-linked records while preserving admissible retained evidence. Its parameter alignment operates on the same sanitized prompts and combines forget-abstention and retain-preservation objectives with conflict-aware optimization. Across two backbones and both QA and session memory on LongMemEval and AgentEHR, \mute consistently improves the unlearning-utility trade-off. On Qwen3-8B-base with LongMemEval QA memory, it reduces disclosure on original and paraphrased forget queries to 6--7\% while preserving approximately 97\% retained accuracy.

---


### 68. [C-Bench: State-Conditional Rubric Compliance for Agent Trajectory Auditing](https://arxiv.org/abs/2612.25888)

**<font color=#1a73e8>作者：</font>** Chunzheng Zhu, Lei Tian, Yijun Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model judges are increasingly asked to audit whether an agent trajectory obeys a natural language rubric, yet current rubric based judging treats a rubric as static: once written, it is applied with the same truth conditions to every step. Real policies are dynamic, in that a rubric's applicability is itself a function of state. An authorization expires, an order ships, a refund completes, and a rubric that legitimately governed one step silently activates, expires, or falls out of scope at the next, so the correct verdict flips from satisfied to violated to inactive with no change in surface action. We introduce C-Bench, which reframes judge evaluation as state conditional rubric compliance: each rubric is an auditable predicate exposing its trigger, prerequisite, scope, and expiry, and a judge must resolve, step by step, which rubric is in force and what verdict it yields over a ternary label space. C-Bench contributes minimal contrast pairs whose two trajectories differ in a single decisive state, together with a pair exact metric that credits a judge only when it labels both sides of one causal intervention correctly. Across banking, clinical, web shopping, and code domains, the best judge averages only 18.6% pair exact agreement, even though top judges exceed 80% item level accuracy that alone suggests a nearly solved task. On the contrastive subset, item level accuracy thus overstates a judge's auditing ability, and dynamic, state conditional rubric compliance remains an open axis of agent evaluation. Code and data: this https URL

---


### 69. [Two-Sided Excess-Risk Bounds and Scaling Properties for Pretraining with One-Block Causal Transformers](https://arxiv.org/abs/2612.25899)

**<font color=#1a73e8>作者：</font>** Junqing Cao, Xiao-Shan Gao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Scaling laws provide a fundamental framework for understanding and guiding the pretraining of large language models (LLMs). However, existing theoretical studies often focus on simplified models, regression regimes, specific data distributions, or generalization bounds that increase with model size, leaving open how the excess risk of next-token prediction decreases jointly with parameter count and sample size. We address this question by analyzing one-block causal transformers equipped with pre-LayerNorm and rotary positional embeddings. The key idea is to relate the approximation capabilities of transformers under a finite parameter budget to the probability distribution of contexts. We first establish distribution-dependent upper and lower bounds for general data distributions, showing that the expected excess risk tends to zero as both parameter count $P$ and sample size $N$ increase. We then specialize our analysis to Markov distributions of order at most $r$ whose average input-token frequencies follow a Zipf law with exponent $s>1$, deriving explicit scaling exponents $\alpha=(s-1)/(2r)$ and $\beta=(s-1)/(s+r-1)$ for the parameter and sample-size upper bounds, respectively. Finally, we extend our analysis to approximate empirical risk minimization over a suffix-dependent transformer class with parameter norm bounds independent of $P$ and $N$, recovering the same scaling exponents up to smoothing and optimization errors. Our results provide a theoretical foundation for scaling properties in transformer-based language-model pretraining.

---


### 70. [Linking IoT Malware Binaries to Their Network Traffic: Leak-Free Contrastive Embeddings for Attribution and Robust Detection](https://arxiv.org/abs/2612.25906)

**<font color=#1a73e8>作者：</font>** ElMouatez Billah Karbab  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> An IoT malware sample has two views: the executable binary and the network traffic that it makes when it runs. Security teams analyse the two views with separate tools, so a traffic capture cannot point to its binary, and a binary that never ran cannot use what is known about the traffic of its family. We present TwinView, a single embedding space for both views. TwinView writes each view as structured text and embeds both texts with one code language model. A contrastive objective aligns a binary with its own traffic and also learns from binaries without traffic and from benign firmware. A cross-view model is easy to overrate, because a binary and its traffic share the address of their command-and-control server. We therefore make a leak-free protocol part of the method: we mask such identifiers in both views, split the data by binary and by campaign, and test each known shortcut. On more than ten thousand paired samples and nearly two hundred thousand static samples, one frozen space links binaries to their traffic, transfers family labels between the views, and separates malware from real firmware. An incremental update keeps the space current over time at a fraction of the cost of a full retrain, and a group-wise detector limits the success of any adaptive attacker who only adds content to the binary. The code, models, labels and rendered texts, with the steps to rebuild every table and figure, are at this https URL.

---


### 71. [DSpruce: Shortlist-Restricted Serial Correction for Parallel Block Speculative Decoding](https://arxiv.org/abs/2612.25909)

**<font color=#1a73e8>作者：</font>** Shiyu Nagao, Akihiro Inokuchi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Parallel block drafters accelerate speculative decoding by predicting an entire block of future tokens in one forward pass. However, they predict each position without knowing which tokens were chosen at earlier positions, causing drafted tokens to conflict with one another and fail verification early. Existing sequential heads restore these token-to-token dependencies after the parallel pass, but they either project across the full vocabulary at a cost proportional to vocabulary size or renormalize probabilities within a small candidate set while discarding all remaining tokens. To resolve this trade-off, we introduce DSpruce, a speculative decoding framework with shortlist-restricted serial correction. DSpruce attaches a small recurrent head to a parallel drafter and updates scores only for the top-$M$ candidate tokens while leaving all other scores unchanged. Because the remaining scores do not change, DSpruce precomputes their maximum and normalization sum once in parallel, preserving the full-vocabulary distribution at a per-step cost independent of vocabulary size. Sharing this single parallel pass across branches, DSpruce advances only its recurrent state along each branch to build conditional draft trees without retraining. Across eight benchmarks on Qwen3-4B, Qwen3-8B, and Qwen3.5-4B, DSpruce reaches a mean acceptance length above 12 tokens at $N=256$ ($2.0\times$ DFlash and $1.2\times$ MFD) and accelerates autoregressive decoding by up to $11.4\times$ in Transformers ($1.6\times$ MFD and $1.8\times$ DARTree), $7.2\times$ in vLLM ($1.6\times$ DFlash), and $6.5\times$ in SGLang ($1.1\times$ MFD and $1.6\times$ DFlash).

---


### 72. [Grounding One Object at a Time: History Heads Read Generated Boxes to Avoid Repeating Objects in Vision-Language Models](https://arxiv.org/abs/2612.25911)

**<font color=#1a73e8>作者：</font>** Yuya Masuda, Tatsuya Harada  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent vision-language models (VLMs) ground all objects of a given category by writing bounding boxes as text, one box at a time. They have no explicit step for removing duplicates, such as non-maximum suppression. On images with many objects, they sometimes fail to stop and keep writing the same box. Mechanistic interpretability studies have found localization heads that read object locations from the image. But the image does not change during generation, and the same heads are used for every box. The information needed to avoid objects that already have a box must therefore come from the model's own output. We discover a small set of attention heads in Qwen3-VL-2B and InternVL3.5-2B that read this information, and we name them history heads. They are the top 16 of the 448 heads in each model ranked by causal effect, and none of them is a localization head. Before each new box, history heads read all previously generated boxes and lower the localization heads' attention to the image regions those boxes point to. Their reading of these boxes accounts for most of the model's ability to avoid objects that already have a box. The information they read is formed at the text of each box in the context of the image and represents the image region the box points to. The generated boxes thus serve both as the output and as the model's own memory of which image regions are already covered. This finding enables a training-free inference-time intervention, namely contrastive decoding against a forward pass in which the history heads cannot read the generated boxes. It reduces non-terminating outputs from 25% to 2% for Qwen3-VL-2B and from 8% to 1% for InternVL3.5-2B and raises F1 for both models.

---


### 73. [Generative vs. Embedding-Based Emotion Recognition in Dialogue: The Role of Symbolic Multimodal Cues](https://arxiv.org/abs/2612.25920)

**<font color=#1a73e8>作者：</font>** Prajwal Vijay Kajare, Vivek Sapkal, Priyanshu Priya 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Emotion recognition in conversation (ERC) requires inferring affect that is often implicit, context-dependent, and unevenly distributed across classes. Large language model (LLM) approaches enrich transcripts with history, emotion interpretations, and retrieved demonstrations, but it remains unclear whether voice and face still help once text is enriched. We study this question on IEMOCAP and MELD under two formulations. In the generative setting, we add verbalised facial Action Units and prosodic descriptors to a strong LLM pipeline and test focal loss. In the discriminative setting, we propose ProCL, a parameter-efficient Prototype-guided Contrastive Learning framework combining Qwen3-Embedding-8B, low-rank adaptation, a class-balanced memory bank, supervised contrastive learning, and multiple HDBSCAN prototypes per emotion. Experiments show that context is the dominant signal and that multimodal gains depend on the formulation: visual cues help IEMOCAP generation most, whereas audio cues are more reliable for ProCL. ProCL achieves 70.98 accuracy and 70.85 weighted F1 on IEMOCAP, outperforming five discriminative baselines while training only 15M parameters, 17.2% of the 87.29M used by the generative reference. Code is available at this https URL.

---


### 74. [Codar-Bio-Bench: Evaluating Autonomous Agents on Open-Ended Bioinformatics Studies with Evidence-Grounded Multimodal Scoring](https://arxiv.org/abs/2612.25928)

**<font color=#1a73e8>作者：</font>** Zhangchi Feng, Yangyifei Luo, Zhuoxiao Yang 等 32 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In open-ended bioinformatics research, several analyses can support defensible conclusions. Evaluating an autonomous agent therefore requires assessing how it justifies its claims, even when no single reference answer exists. We introduce Codar-Bio-Bench, a benchmark of 20 studies on public datasets (0.39 MB-16.4 GB). Agents choose and execute an analysis in a sandbox, then submit a report, figures, and source tables. A multimodal judge assesses the research and checks plots against their sources. Code aggregates grades across 347 research criteria and 62 figure units, applies error caps, and verifies quotations from execution logs. We report process scores and resource use separately. Across 15 configurations (300 runs), the spread in mean scores is 34.61 points for eight agents on DeepSeek-V4.1-Flash-1017 (44.70-79.32) and 34.68 for eight models in Codar (57.09-91.76), using unrounded means. Of 160 runs in the model comparison, 120 score at least 70, but only 95 also meet the validation requirements for a strict pass. Across agents, reproducibility trails question framing by 46.9 percentage points on average, and figure legibility trails chart selection by 29.4 percentage points. Aggregate scores alone cannot establish whether an agent performed the required validation checks.

---


### 75. [Cost-aware selection of large language models: when can a calibration winner be trusted?](https://arxiv.org/abs/2612.25933)

**<font color=#1a73e8>作者：</font>** Joe Mansour  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Teams building intelligent systems on large language models (LLMs) must choose which model to deploy, and candidate prices differ widely. We evaluate a decision procedure for this choice: state an explicit exchange rate between accuracy and cost, measure every candidate on the same calibration questions, choose by cost-adjusted utility, and freeze the choice before testing. It was evaluated on eleven question-answering tasks in three groups with five to ten candidates; the last group, ten models from seven providers on three long-input tasks with three runs each, was registered before data collection. When one candidate offered clearly better value, the procedure found it: in five tasks the frozen choice had the highest test utility, and on FinQA it chose the best candidate in all three runs, 5.5 to 7.6 utility points above the best of three predefined defaults. When candidates were nearly tied, the choice lost up to 2.4 points against the defaults. The three registered hypotheses, which required strong results in every task-run, were not supported; averaged over the nine registered task-runs, the choice was 1.0 point above the best default (90% interval -0.3 to 2.4). In exploratory analyses, the calibration margin (the leader's calibration advantage) indicated which case applied: every choice made with a margin above 2 points was the best candidate on test, and held-out regret fell from about 1.9 points at margins below 1 to 0.1 above 4. We recommend stating the exchange rate, calibrating on shared questions, and reading the margin before acting.

---


### 76. [Perception First or Language First? A Sample-Complexity Theory of Visually Grounded Language Learning](https://arxiv.org/abs/2612.25935)

**<font color=#1a73e8>作者：</font>** Xin Zhang, Victor S. Sheng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Abstract tasks that humans learn after starting school are often handled well by large multimodal models, yet these models frequently misunderstand things children grasp before age two, such as the fact that obscured objects do not disappear. This is a modern version of Moravec's paradox. Interestingly, the learning paths of humans and many such models are also exactly opposite. Children first learn to see from images alone and then spend the preschool years on grounding by matching heard words with seen objects. Many large models, on the other hand, connect language models that have read vast amounts of text to vision encoders that learn to see through image-text pairs. So, is learning to see through grounding sufficient to generate this paradox? We answer this with a simplified model where scenes are composed of nested components, captions name only one level of components, and text describes how these components are combined. Learners who first learn to see from images alone need only a few image-text pairs to learn each word. Learners who learn to see through grounding require a number of image-text pairs that increases exponentially with the number of levels between pixels and words, a number that cannot be reduced by reading more text. For abstract concepts, text actually saves exactly this exponential factor compared to pixels. Experiments on synthetic data matched the predictions. On real images, the number of image-text pairs required to name an object varied about tenfold depending on the pretrained vision encoder, with the fewest always required by learners who had never read text before.

---


### 77. [Do Vision-Language Models Already Know When They Need More Pixels?](https://arxiv.org/abs/2612.25938)

**<font color=#1a73e8>作者：</font>** Guanren Zhou, Xiaolei Chu, Ziqi Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Adaptive resolution methods aim to reduce the inference cost of vision-language models (VLMs) by processing at high resolution only when more details are needed. This decision rests on signals available at low resolution, such as the model's confidence or hidden states, an external router's prediction, or a policy's request. However, we argue that such signals may only flag low-resolution answers that are likely wrong, not predict which of them more pixels would fix. Because only wrong answers can improve, a method that merely detects errors can appear to know when more pixels help. To study this, we introduce an evaluation that separates error detection from fixability prediction, comparing each method with random resolution mixing at equal average cost. On four text-rich benchmarks, we also test whether fixes need finer native pixels by upsampling the low-resolution image to the high-resolution token budget. Across four VLMs and ten benchmarks, confidence identifies wrong free-form answers well, but predicts only weakly which ones higher resolution fixes. Hidden-state probes and gates improve this ranking modestly, yet along with external routers and policy requests, they offer little transferable gain over confidence at equal cost. The upsampled image recovers most high-resolution fixes without adding native pixel detail, yet low-resolution confidence ranks those upsampled fixes just as weakly. The gains of escalating uncertain answers appear mostly where error rates are low enough, and can come from detecting errors alone without knowing when more pixels help.

---


### 78. [Context-Aware Semantic Exploration of Flow Fields via Regional Structure Representation](https://arxiv.org/abs/2612.25957)

**<font color=#1a73e8>作者：</font>** Weihan Zhang, Zehua Yu, Jun Tao  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Flow visualization supports the analysis and exploration of complex flow structures through the investigation of flow patterns. Traditional interactive interfaces often require specialized visual representations and interactions, which may limit the accessibility of flow exploration. Natural language-based interfaces provide an alternative way to express semantic exploration goals. However, existing language-driven approaches primarily represent flow patterns using individual streamlines, limiting their ability to capture regional structures jointly formed by neighboring streamlines. In this paper, we propose a framework for regional and context-aware semantic representation of flow structures. To capture interactions among multiple streamlines, we construct flow patches as regional primitives that aggregate neighboring streamlines along binormal directions into coherent local structures. We embed these patches into a latent space aligned with language models to enable semantic correspondence between flow structures and textual descriptions. We further leverage attention mechanisms to identify relevant contextual patches, enabling context-dependent interpretation of flow structures. To support interactive exploration, we integrate our framework into an interface that supports natural language-based querying and visualization of flow structures. Through case studies and evaluations, we demonstrate that our approach supports semantic exploration and facilitates the discovery of flow patterns.

---


### 79. [TOSS: Test-Time On-Policy Self-Distillation for Continual Self-Improvement](https://arxiv.org/abs/2612.25962)

**<font color=#1a73e8>作者：</font>** Meng Lou, Xilin Chen, Yizhou Yu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This paper introduces Continual Self-Improvement (CSI), where a large model keeps improving at test time on a stream of unlabeled tasks and is evaluated on every task once the latest task arrives. Although existing Reinforcement Learning (RL) methods for Continual Learning (CL) and Test-Time Training (TTT) exhibit promising performance, the former consumes labels at every step, while the latter mainly focuses on single-task post-training. Therefore, the core problem lies in how to self-generate accurate supervision on unlabeled continual data streams. In this work, we propose TOSS, a Test-Time On-Policy Self-Distillation method. The core idea is that we filter the confident rollouts into a panel of opinions, which is assigned as privileged information through a leave-one-out mechanism, while implementing two teachers that hold different knowledge. The frozen teacher is the pre-trained base model, while a tracking teacher keeps changing along the task stream. The student is trained towards the frozen distribution plus a bounded version of the difference between the two teachers. Therefore, the supervision comes from both the general knowledge from pre-training and the task-specific knowledge from post-training. We conduct extensive experiments on four representative Multi-modal Large Language Models (MLLMs) across nine datasets, with the unlabeled tasks built from seven challenging multi-modal datasets. For instance, TOSS significantly improves the average accuracy over the base model by 4.01% on Qwen3-VL-8B and 17.66% on Qwen2.5-VL-3B. After continual learning, TOSS also achieves leading performance on two out-of-distribution datasets. These results demonstrate that our method achieves self-improvement on unlabeled continual streams. Code will be released at this https URL.

---


### 80. [Watch Continuously, Answer Selectively: Gating VLMs for Proactive Streaming Video Understanding](https://arxiv.org/abs/2612.25971)

**<font color=#1a73e8>作者：</font>** Pan Wang, Rohan Sarkar, Lipeng Ke 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Proactive streaming video understanding requires not only recognizing what is happening, but also deciding when the accumulated visual context is sufficient to answer a standing query. This is challenging because responding too early leads to unsupported predictions, responding too late loses proactivity, and repetitive answering when nothing has changed wastes computation under a bounded streaming context. To ameliorate this, we introduce $\textbf{StreamingWAS}$, a training-free framework that leverages frozen vision-language models with a hierarchical memory system to accumulate visual context by explicitly selecting what information to retain over time, combined with a lightweight gating mechanism that determines the optimal moment to answer queries. We further propose the $\textbf{Proactive Answering Score (PAS)}$, which jointly evaluates answer correctness and response timing. Across multiple proactive streaming benchmarks and frozen VLM backbones, StreamingWAS can improve proactive answering quality over existing streaming baselines while reducing the amount of visual input processed and redundant decoder invocations by the model. These results show that explicit response control provides a simple and generic way to improve both the correctness and timeliness of proactive video understanding without additional training. Our project is available at this https URL.

---


### 81. [SeamPrune: One Visual-Token Pruner for Any Driving VLA](https://arxiv.org/abs/2612.25979)

**<font color=#1a73e8>作者：</font>** Jiayan Deng, Zhengnan Deng, Peng Xu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Driving vision-language-action models spend their inference on thousands of visual tokens. Most existing pruning methods read attention to decide which tokens to drop, which means those language-model layers are already paid; while a fixed rule at the vision-language interface avoids that cost, it does not travel as a trained scorer. SeamPrune learns the score at that interface. An 18,561-parameter MLP reads 14 width-free statistics (11 on single-frame layouts), trained once by distilling a fixed layer-12 attention row; at test time no language-model layer runs before the cut. On all 11,576 NAVSIM scenarios, keeping half and 30% of the visual tokens costs only 0.06 and 0.05 points of Predictive Driver Model Score (PDMS) --- both intervals contain zero, statistically tied with attention-reading SOTA --- while random and uniform pruning at the same budgets lose 5.08 and 4.21 points. The method runs at 1.27x and 1.45x end-to-end (+27%/+45% speedup), the lowest latency of any arm. The same 14-d weights transfer across scale (8B to 2B InternVL, 0.09 points) and family (AutoVLA-3B/Qwen2.5-VL, 0.62 points); on single-frame layouts, where three statistics degenerate, a dimension-aligned 11-d variant runs closed-loop CARLA, where route completion rises by 39 points with driving score unchanged. On three first-person games, with no game data, the same checkpoint posts the highest firing rate of any arm (88.1%, against 39.3% for FastV), and in real-time play the agent it drives moves more smoothly, responds more promptly, and its per-round kills essentially always beat the no-pruning baseline.

---


### 82. [LifeArcBench: Benchmarking Personal Agents on Long-Horizon Everyday Life Delegation](https://arxiv.org/abs/2612.26010)

**<font color=#1a73e8>作者：</font>** Ruichao Mao, Teng Guo, Zhihao Liao 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models are becoming personal agents that run everyday errands for one user over months. Such delegation requires inferring the unstated premises of a terse request from bills, messages, and conversations that span months; respecting the permission boundary of each channel; and deciding when to intervene proactively. We present LifeArcBench, a benchmark for personal agents in the Chinese everyday-services ecosystem. Agents act in an environment with transactional service ledgers, seven read-only connectors, and household long-term memory. Ten fictional personas in eight cities yield 600 consecutive episodes over 825 days, while each persona's searchable history grows from 9.2K to 166.8K tokens. Scoring is two-stage: deterministic code checks hard constraints, and a fine-tuned 4B option-judge scores the remaining semantics (86.33% accuracy, $\kappa=0.647$ on 300 doubly annotated trajectories). Across 12 models (7,200 trajectories) the best success rate is 78.00%. On 60 unprompted long-range episodes, a stronger BM25+dense retriever adds 11.7-15.0 points on two models, placing all past assistant conversations ($\le$60K tokens) in context lifts them to 56.7-75.0%, and handing over the 1-2 source records raises four representative models from 13.3-35.0% to 61.7-86.7%: the main bottleneck is proactive cross-domain query planning, followed by multi-constraint accounting. Models also diverge on pre-authorized direct handling, completing writes after consent, and proactive reminder timing.

---


### 83. [What the block-level entropy production of language models leaves out: the reversal-symmetric part of arrangement profiles](https://arxiv.org/abs/2612.26012)

**<font color=#1a73e8>作者：</font>** Y.-H. Taguchi, Turki Turki  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Sagawa's block-level entropy production of a language model reverses the order of the sentences of a text, and it tends to be larger for causal texts than for non-causal texts. Like the quantity $\sigma$, which compares two unmasking orders of a masked language model, it uses only part of the values that a model gives for a text. We treat the log-probabilities per token of all 24 arrangements of the four sentences A, B, C and D of a written text as an arrangement profile, and split the profiles of autoregressive and masked language models into four parts by the exchange of the unmasking order and by the reversal of the arrangement. Every quantity made from the block-level entropy production uses only the reversal-antisymmetric parts, and the reversal-symmetric parts correspond to the frenesy of stochastic thermodynamics. In the reversal-antisymmetric parts, the cyclic contrast, which measures directed adjacency of the sentences, carried most of the separation of causal texts from non-causal texts. The reversal-symmetric parts separated them nearly as well, also across corpus groups, through the adjacency of consecutive sentences and the splitting of sentences B, C and D by sentence A. Separating causal texts from non-causal texts is therefore not specific to the part that the entropy production uses. Word overlap between sentences did not explain the adjacency of consecutive sentences, but it alone separated the causal and the non-causal texts of one of the corpora almost perfectly, so that such a control without a language model should accompany any quantity proposed to separate causal texts from non-causal texts.

---


### 84. [ModCue: Model-Based Failure Attribution for LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2612.26013)

**<font color=#1a73e8>作者：</font>** Ranjun Peng, Xuan Xie, Zhijie Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In large language model (LLM)-based multi-agent systems, early errors propagate across turns before task failure. Failure attribution identifies the responsible agent (WHO) for the earliest decisive error and its fault step (WHEN). However, existing methods require repeated LLM queries, ground-truth task answers, task re-execution, LLM fine-tuning, or internal access without modeling observable step transitions. In this work, we propose ModCue, a model-based method that extracts $\langle \textit{Agent}, \textit{Action}, \textit{State} \rangle$ triples in one LLM call per trace. From annotated failure traces, ModCue learns term suspiciousness scores for field and Action-State interaction terms, groups steps into abstract states, and estimates a discrete-time Markov chain (DTMC). For a new trace, it sums normalized content scores by agent for WHO and weights that agent's scores with DTMC transition surprisal to locate WHEN without further LLM queries. On Who&When across three LLM backbones, ModCue outperformed CHIEF, FALAT, and FAMAS in overall WHO and exact WHEN accuracy, reaching 68.37% WHO and 37.77% exact WHEN with DeepSeek-V4-Flash. It also reduced token consumption by 84.3%-85.2% over CHIEF and 48.8%-53.2% over FALAT, whereas FAMAS used 241-289 times as many tokens.

---


### 85. [Does a Language Model Say "I Don't Know" Because It Lacks the Fact, or Because the Entity Is Obscure?](https://arxiv.org/abs/2612.26014)

**<font color=#1a73e8>作者：</font>** Sheryl Mehta, Shagun Chadha, Shivam Dubey 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Evaluations treat a language model's "I don't know" as a report that the model lacks the fact. We test that reading on Llama-3.1-8B-Instruct: does its "I don't know" follow whether it knows a fact, or how popular the entity is? We split PopQA questions by entity popularity (bottom vs. top tenth of Wikipedia page views) and by whether Llama answers them correctly. Popularity matters whether or not Llama knows the fact: on facts it does not know, it says "I don't know" in 71% of replies for obscure entities and 18% for popular ones; on facts it answers correctly, 61% and 0.3%. The effect holds across the whole popularity range and in Gemma-2-9B-it when the prompt invites abstaining. The overall margin favors popularity, but the obscure facts Llama knows come almost entirely (80 of 87) from three types of fact, so questions about real entities cannot settle which factor matters more. Tests of the model's internals do not show that familiarity explains the popularity effect. Two annotators' labels on 120 replies agree with the automatic abstention measure ($\kappa = 0.81$ and $0.91$). Evaluations should compare questions within the same type of fact and across popularity levels.

---


### 86. [Evidence-Driven Discovery Loops for AI-Train-AI: From Trials to Better Decisions](https://arxiv.org/abs/2612.26017)

**<font color=#1a73e8>作者：</font>** Yu Fu, Weizhi Wang, Che Jiang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In AI-train-AI, agents autonomously propose, implement, and evaluate machine learning solutions in a closed discovery loop. These experiments consume substantial resources and often fail or yield marginal gains. Under a limited budget, final solution quality depends on choosing when to refine or combine implementations and which candidates to build on. Trial-derived meta signals about improvement, failure, and cost can improve numerical source selection, yet their supporting evidence remains only partially used in experiment design. We introduce the Evidence-Driven Discovery Loop (EDL) to use these signals more fully by coupling evidence organization with operation-aware inspection and experiment construction. Its outer loop captures successful and failed trials, deterministically organizes implementations by algorithmic direction, and links modification intents to evaluated outcomes. Its inner agentic policy, Operation-aware Evidence Control (OEC), uses compact direction cards and operation-level meta signals to decide which histories and code to inspect. The acquired evidence jointly informs operations, source roles, modification plans, and execution allocations, which can be revised before commitment. Both levels serve final solution quality within a budget that accounts for decision and execution costs. Successful and failed attempts update the evidence available to later decisions, making trial and error cumulative without changing controller parameters. Experiments on machine learning engineering tasks show strong solution quality across three model backbones, and NatureBench Lite results extend the comparison to scientific algorithm development. Selected component interventions characterize organization, action control, and evidence acquisition. Further results cover nanoGPT optimizer development and EDL-guided Claude Code on AI4AI-Bench.

---


### 87. [BlinkAgent: Rethinking On-Device VLM Inference for Low-Latency Mobile GUI Agents](https://arxiv.org/abs/2612.26032)

**<font color=#1a73e8>作者：</font>** Chihun Choi, Jungyoon Shin, Hyosu Kim 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> On-device mobile GUI agents promise to operate smartphone apps for users without the privacy, cost, and availability concerns of cloud-hosted models. Yet today's agents, built on small vision-language models (VLMs), remain slow: with NPU acceleration on a flagship smartphone, we measure 26.1-32.5 seconds for two-step tasks and up to 95.2 seconds for more complex ones, at least 79.6% of which is model inference. The bottleneck lies in the VLM inference pipeline: at every step, prefill processes over a thousand visual tokens and decoding runs the language model tens to hundreds of times. We present BlinkAgent, a fully on-device agent that restructures the pipeline to cut inference latency without accuracy loss. BlinkAgent first applies UI-aware token reduction: it groups visual tokens by UI element using the accessibility tree and keeps only a few representatives per group. It then predicts actions directly from a single prefill pass while decoding only when text is needed. To sustain these savings across steps, it carries each past step as a few dozen learned tokens rather than a screenshot. On a Galaxy S26 Ultra, averaged across three benchmarks, BlinkAgent takes 2.05 seconds of inference per step, 2.2$\times$ faster than the fastest baseline, and improves the task success rate by 10.7 percentage points over the most accurate baseline; it also completes ten everyday tasks up to 3.46$\times$ faster.

---


### 88. [ReTree: Reusing Target-Scored Branches for Training-Free Speculative Decoding to Accelerate LLM Inference](https://arxiv.org/abs/2612.26034)

**<font color=#1a73e8>作者：</font>** Yongji Long, Jintao Li, Hanlin Xu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Speculative decoding accelerates large language model inference by drafting tokens cheaply and verifying them in parallel. When exact tree verification stops at a mismatch, the decoder can leave a target-supported sibling and its already scored descendants unused. We propose ReTree, a training-free decoder that checks how often a candidate appeared at a mismatch with the same target token, compares their target probabilities at the current node, and applies a stop-token guard. ReTree continues along a recovered branch using the original logits within the same tree budget. A request-local path prior guides candidate allocation. At temperature 0 with a 16-node budget, ReTree achieves 9.3-10.5% higher decoding speedup and 11.8-12.9% greater mean accepted length than DDTree, averaged over seven tasks on Qwen3-4B and Qwen3-8B. On 400 held-out MATH-500 problems, greedy accuracy remains close to DDTree's on both models. On Qwen3-4B, the speedup advantage over DominoTree is more pronounced at larger tree budgets. The ablations show a speed gain from sibling recovery.

---


### 89. [EviForensics: Do Forensic Reasoners Check the Image? Evidence-Grounded Detection, Localization, and Explanation](https://arxiv.org/abs/2612.26038)

**<font color=#1a73e8>作者：</font>** Abhineet Kumar Pandey, Ming-Ching Chang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Forensic vision-language models (VLMs) are judged by clean accuracy and fluent reports, yet neither reveals whether a model actually inspected the image or simply repeated the evidence it was handed. We introduce EviForensics, an auditable detector-plus-reasoner pipeline, together with a paired counterfactual protocol (845 base images, 7,367 variants) that fixes the image and label while altering scores, spatial evidence, or textual advice. The protocol shows that an evidence-conditioned reasoner does not check the image by default: contradicting only the printed score drops our Qwen2.5-VL reasoner from 89.3% to 12.7%, whereas graying out the image leaves it at 89.2%, and a single misleading sentence costs general-purpose VLMs 19-50 points. Out-of-fold conflict supervision reduces this reliance, raising accuracy under fully swapped evidence from 10.7% to 82.2% (20.5% to 75.6% on held-out CASIA v1); graying the image now costs 19.3 points instead of 0.1, while clean accuracy falls from 89.3% to 85.0%. To supply reliable evidence, we build a localizer that fuses a learned noise stream with frozen CLIP and Depth-Anything-V2 features at native resolution (31.7M trained parameters, 0.14 s per image). On identical images from 14 dataset-held-out sets it surpasses five released detectors in mean image AUC (0.861 vs. at most 0.750) and pixel F1 (0.512 vs. at most 0.484). A companion scene-text model that compares the words within an image leads on in-domain text (OSTF image AUC 0.966 vs. 0.709). Finally, calibrated supervision and detector-guarded routing lift the reasoner's held-out accuracy from 72.4% to match, not exceed, its detector's 81.0%, with the VLM deciding only the 12% of images in an uncertain score band. Code, trained models, and the benchmark will be released.

---


### 90. [AlignDeformer: Learning Aligned Deformation Spaces for 3D Shapes](https://arxiv.org/abs/2612.26059)

**<font color=#1a73e8>作者：</font>** Dale Decatur, Honglin Chen, Karran Pandey 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Current 3D generators simplify the creation of high-quality assets, but deforming them remains difficult: a deformation found on one shape cannot be directly reused on another. We introduce AlignDeformer, a feed-forward model that learns aligned deformation spaces: per-shape spaces of plausible deformations whose coordinates are shared; one deformation code produces analogous deformations on new shapes both within and across categories. Our key insight is to encode the deformation, not the deformed shape: codes are relative to a base shape, and a decoder, conditioned on a target shape, maps them to target deformation fields. Semantic alignment emerges on its own, even though every training pair shows two poses of the same shape and we use no correspondences, rigs/skeletons, or semantic labels. The resultant spaces are dense, codes transfer between shapes, and can be scaled or composed near the origin, enabling fast motion transfer, variation exploration, text-driven sliders, and drag-based editing. AlignDeformer is the only evaluated representation that is aligned: its alignment within a category is preferred by humans and VLMs roughly two to three times as often as baselines and cross-category roughly 10 times as often. It also improves deformation space interpretability while maintaining reconstruction accuracy. Project page: this https URL

---


### 91. [$C^2$: Content-Aware Token Compression for Efficient Video LLMs](https://arxiv.org/abs/2612.26061)

**<font color=#1a73e8>作者：</font>** Joonsik Nam, Hyunbin Kim, Hyunwoo Yu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video Large Language Models (Video LLMs) have demonstrated remarkable capabilities in video understanding, while processing large visual-token sequences can require substantial computation and memory. Existing video token compression methods often exploit temporal redundancy by partitioning videos into shared frame-level segments and compressing each independently. However, since shared boundaries can split persistent content into segment-specific candidates, post-hoc selection may retain multiple tokens for the same content or lose evidence from unselected fragments. To address this issue, we propose Content-aware Token Compression ($C^2$), a novel training-free token compression framework that consolidates cross-boundary observations into content-specific temporal structures. $C^2$ selects complementary anchors within each frame, associates them across frames through bidirectional confidence, and globally selects the resulting structures. Experiments across diverse Video LLM architectures, benchmarks, and token budgets show that $C^2$ consistently achieves competitive performance. On Qwen2.5-VL, $C^2$ retains only 2.5% and 5% of the visual tokens while maintaining 89.3% and 92.8% of the original performance, respectively. In our end-to-end efficiency evaluation, $C^2$ achieves Time-to-First-Token (TTFT) comparable to compression methods with the lowest peak GPU memory among them.

---


### 92. [CORE-VAD: Context-Aware Video Anomaly Detection Under Label Shift](https://arxiv.org/abs/2612.26062)

**<font color=#1a73e8>作者：</font>** Juhyun Park, Giyeol Kim, Chanho Eom  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Weakly Supervised Video Anomaly Detection (WSVAD) learns snippet-level anomaly detection from video-level labels and has achieved strong performance when the association between an event and its anomaly label remains stable. However, in real-world scenarios, the same event can be normal or abnormal depending on its context, leading to test-time and train-time label shifts that conventional MIL-based methods struggle to handle. We propose CORE-VAD, a context-aware WSVAD framework that leverages a pre-trained multimodal large language model (MLLM) as a discriminative encoder to capture contextual differences of the same event. To reduce computational overhead, CORE-VAD incorporates parameter-free token pruning that removes temporally redundant and anomaly-irrelevant visual tokens. We further introduce Cumulative Deviation and a Context-Aware MIL (CA-MIL) loss to explicitly supervise context-dependent abnormal snippets that can be missed by the standard MIL loss. Extensive experiments on multiple VAD benchmarks demonstrate that CORE-VAD effectively addresses both test-time and train-time label shifts while maintaining computational efficiency.

---


### 93. [Harmonizing Past and Present: Streaming Video Understanding via Complementary On-Policy Self-Distillation](https://arxiv.org/abs/2612.26075)

**<font color=#1a73e8>作者：</font>** Junwei Chen, Jinrui Zhang, Zhiyuan Qi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Streaming video understanding (SVU) requires multimodal large language models (MLLMs) to answer queries over an unbounded video stream under a fixed memory budget. While most methods rely on compressing and retrieving historical information, a simple baseline using only recent frames can match these complex memory systems, questioning the effectiveness of historical memory. We revisit this issue and uncover an intrinsic conflict between past and present: retaining visual history improves long-term recall but interferes with real-time perception. Through systematic analysis, we find that compact clip captions effectively distill past event semantics without diluting attention, while raw recent frames preserve fine-grained visual cues for present perception. Such complementary input representations naturally provide two orthogonal sources of privileged information for self-improvement. To harmonize past and present, we introduce StreamDuo, a complementary on-policy self-distillation framework for streaming video understanding. Specifically, StreamDuo constructs two views of privileged information: a History teacher conditioned on compact semantic captions for explicit past recall, and a Realtime teacher conditioned on recent frames for focused present perception. We then distill their specialized guidance into a unified student via evidence-based routing. Experiments demonstrate that StreamDuo substantially outperforms state-of-the-art recent-frame baselines, streaming memory models, and online video agents on OVO-Bench and StreamingBench.

---


### 94. [Toy Challenge: How Well Have Visual Agents Mastered Basic Action Abilities?](https://arxiv.org/abs/2612.26079)

**<font color=#1a73e8>作者：</font>** Tongxu Luo, Jiaxi Bi, Zilong Huang 等 25 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Frontier AI agents now excel in competition math, coding, and static visual reasoning. However, on the simplest physical interactions humans master in early childhood, they still struggle dramatically. Existing benchmarks either test passive perception without manipulation or entangle basic actions with domain knowledge, long-horizon planning, and robot embodiments, leaving basic action abilities largely undiagnosed. Grounded in early-childhood play, we separate Information Use -- recognizing visible properties (L1: Perception) and executing precise movements (L2: Control) -- from Information Acquisition -- uncovering hidden states (L3: Exploration) and inferring reusable rules from feedback (L4: Induction). We operationalize this taxonomy in Toy Challenge, 107 interactive tasks derived from real children's toys under pure visual feedback with zero textual state or reward hints. Evaluating 10 frontier models across 22 reasoning configurations initially looks strong on static cues, yet collapses once active discovery is required: even GPT-6.2 Astra drops from 100.0% on L1 to 60.5% on L4, while six of ten models score below 15% on L4. Moreover, scaling test-time reasoning improves Information Use far more than Information Acquisition, and solved L4 tasks remain fragile across identical repeats. Together, these results pinpoint closing the perception-action loop as the central bottleneck -- frontier agents reason strongly over given scenes, yet still struggle to seek missing evidence, verify physical outcomes, and adapt reliably from feedback.

---


### 95. [Aggregate Calibration Hides Oversight-Signal Forging in Confidence-Gated LLM Permission Systems](https://arxiv.org/abs/2612.26080)

**<font color=#1a73e8>作者：</font>** Sanghak Oh  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> As AI agents act autonomously on users' behalf, they must decide when to share user data without asking at every step. A recent system automates these decisions and gates them by confidence, executing confident predictions and escalating the rest to a human, a form of scalable oversight. We show that aggregate accuracy and calibration do not guarantee safety against a targeted adversary. Because untrusted parties can write to an advisory channel that influences both the prediction and its confidence, poisoned records can raise a request the user would deny into the high-confidence region, so the gate auto-approves it without human review. We demonstrate this on the confidence-gated architecture of a state-of-the-art LLM permission predictor. The same review-bypass pattern appears across three advisory-channel types, in an agent workflow, in an operational safety-review gate, and in a separately published permission framework without a confidence gate, where poisoned precedents suppress escalation. In an end-to-end AgentDojo evaluation scored on environment state, exfiltration rises from 0 of 76 clean runs to 42 of 76 under poisoning and returns to 0 under our defense. A standard calibration audit can miss this, since aggregate calibration error stays flat while selective risk in the auto-approved region rises about fourfold. Across eight judges from three vendors under one matched protocol, susceptibility varies widely on the CF channel (4% to 82%, three judges unaffected) but is uniformly high on retrieval (83% to 92%). Our defense enforces recorded first-party decisions outside the judge and the advisory channel, preventing the attack on correctly matched records at the cost of escalating sensitive requests with no recorded decision. Oversight systems should therefore audit the adversarial selective risk of the region they auto-approve, not only aggregate accuracy or calibration.

---


### 96. [Screen Time Is Not World Time: Two Clocks for Understanding Temporally Desynchronized Video](https://arxiv.org/abs/2612.26095)

**<font color=#1a73e8>作者：</font>** Annan Wang, Haoying Li, Xin Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We expose a blind spot of open-source vision-language models in video understanding: mistaking screen time for world time. A video carries two clocks: screen time, the position of a frame on the playback bar, and world time, the actual order and pace in which the depicted events unfold. Editing techniques such as replays, slow motion and cold opens routinely pull them apart, yet open-source models answer as if the two clocks always agreed. We formalize this problem as temporally desynchronized video understanding with a screen-to-world clock map, centered on clock-sensitive questions that only the world clock answers correctly. Counting, ordering or timing events in edited video requires the world clock. Since current benchmarks do not isolate this ability, we build TwoclockBench, with 17,724 questions on 2,867 videos from five common domains. We find that nine recent open-source models score at most 57.9\% on clock-sensitive questions and mostly give the screen-time answer. The same questions on synchronized clips show that desynchronization causes the failure. To address this problem, we propose Dual-Time Representation (DTR), a chain-of-thought training method that makes the model reason about time at inference. Before answering, the model writes an event table that places every event occurrence on both clocks. We also build TwoclockMix, a training set that pairs each clip with its clock map to supervise this table. DTR improves the benchmark accuracy from 50.7-57.2\% to 90.9-92.7\% in three models. Across three general video QA benchmarks, answer-only training, which fine-tunes on the answer alone, loses 8.2-18.9 points, while DTR gains 0.3-6.6 points. DTR learns the world clock without eroding general video understanding ability and writes an event table that can be checked against the video.

---


### 97. [When a Wrong Draft Lingers: Markov-Consistent Policy Optimization for Math Reasoning](https://arxiv.org/abs/2612.26098)

**<font color=#1a73e8>作者：</font>** Xiang Chen, Futao Su, Kong Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A model receives a math problem, a discarded attempt, and a working state from which it can finish the solution. How much does the discarded attempt still matter? We compare an incorrect attempt on the same problem with an equally long attempt on another problem. On 63 MATH development questions, a GRPO-trained Qwen3-4B solver loses 20.63 accuracy points when the unrelated attempt is replaced by the same-problem error. We introduce Markov-Consistent Policy Optimization (MPO). It replays a successful continuation twice and trains the policy exposed to the error to match its predictions with the draft removed. At equal generation budgets, MPO reduces this difference to 8.33 points, primarily by improving accuracy with same-problem errors. On a second development panel the direction agrees, with an interval that includes zero. On public Minerva problems, accuracy improves with and without the draft, yet the gap grows. These results distinguish progress in solving problems from progress in ignoring obsolete evidence.

---


### 98. [Direction-Stratified Distillation: Directional Supervision and Gradient Concentration in On-Policy Distillation](https://arxiv.org/abs/2612.26111)

**<font color=#1a73e8>作者：</font>** Jian Xiong, Jingbo Zhou, Lemao Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> On-policy distillation (OPD) provides dense token-level teacher feedback on student-generated responses. Since the utility of this supervision varies across tokens, recent work has moved beyond full-token updates toward selectively supervising informative positions. However, effectively selecting these positions remains an open question. We observe that selection strategies based primarily on global ranking by absolute correction magnitude suffer from an inherent directional imbalance. Owing to the asymmetric distribution of teacher--student log-probability differences, global ranking disproportionately favors negative corrections over positive ones, thereby altering their relative contributions to the training objective. To address this, we propose Direction-Stratified Distillation (DSD), which partitions tokens by the sign of their correction signals and ranks them independently within each partition. By retaining an equal fraction of top-ranked tokens from each, DSD preserves the original proportions of positive and negative corrections while prioritizing the largest teacher--student discrepancies. Our gradient analysis further identifies 40% retention as the "sweet spot" for DSD. At this retention rate, the selected tokens capture nearly all of the gradient component aligned with the full-token update, while including additional tokens yields diminishing gains in signal-to-noise ratio (SNR). Extensive experiments across mathematical reasoning and code generation demonstrate that DSD consistently outperforms full-token OPD and other competitive baselines in average benchmark performance, achieving relative gains of 1.81% to 5.96% over the full-token baseline. Overall, our findings establish DSD as a robust and scalable method for precise token-level supervision, highlighting the importance of jointly optimizing supervision quantity and directional composition in OPD.

---


### 99. [Why LLM Routing Is Hard](https://arxiv.org/abs/2612.26120)

**<font color=#1a73e8>作者：</font>** Lucas Fievet  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learning to route between language models seems straightforward: evaluate their capabilities, identify their strengths, and train a router. We study three statistical barriers through repeated evaluations on SWE-bench Verified, Terminal-Bench 2.0 and SuperGPQA.
Apparent specialization. Two identical models with a 50% success probability, evaluated independently ten times per model and task, exhibit 8.81 percentage points of expected apparent routing gain despite having no genuine routing advantage. We introduce noise-corrected specialization measures. On coding benchmarks, these estimates are closer to fresh estimates, and independently scored gains are much smaller than naive estimates suggest.
Identifiable specialization. Adding models can hurt routing under a finite evaluation budget, and the hardest comparisons are often the least consequential. We derive evaluation allocations that prioritize minimizing routing regret. Adaptive allocation yields only modest improvements over uniform sampling in our coding experiments.
Learnable specialization. Knowing task winners does not guarantee that they can be predicted from incoming requests. We characterize the limits imposed by observable task information. None of four text-based routers outperforms static selection on 58 held-out tasks, despite positive same-task gains. Our production model shows how imperfect task recognition reduces recoverable gain and increases data requirements.
Estimated same-task cost savings at comparable observed quality vary substantially across benchmarks. For coding agents, these findings motivate complementing request context with task context to make consequential model differences more recognizable.

---


### 100. [A person-centred approach to human-agent collaboration: User heterogeneity and the role of partner identity](https://arxiv.org/abs/2612.26126)

**<font color=#1a73e8>作者：</font>** Jianan Zhou, Ranya Aloufi, David Boyle 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Human-agent collaboration is not experienced uniformly across users, yet this heterogeneity is often obscured by variable-centred analyses that focus on population-level relationships and provide limited insight into how multiple user characteristics combine within individuals. This study employed Latent Profile Analysis (LPA), a person-centred approach, to identify distinct profiles based on AI-related orientation and collaborative disposition (N = 241). Four profiles were identified: AI-cautious, modestly collaborative; AI-receptive, collaborative; AI-engaged, collaborative; AI-enthusiastic, highly collaborative. The study investigated how these profiles manifested in collaboration with an LLM-powered chatbot, presented as a transparently disclosed AI partner or as a purported human partner, in the NASA Moon Survival Task. Specifically, the study examined whether these profiles were associated with functional, experiential, and social-relational dimensions of collaboration, and whether these associations varied by partner identity (AI vs. human). Results showed that profile differences emerged in subjective collaboration experience but not objective collaboration outcome. Stronger differences were observed in partner perceptions, with differences in perceived warmth, trust, and closeness amplified when the partner was identified as AI. This study demonstrates the value of person-centred approaches for understanding user heterogeneity in human-agent interaction and offers implications for the inclusive design of AI collaborators.

---


> [!TIP]
> 当前位于：**51-100**（第 2/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-218](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
