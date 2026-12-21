# 🧠 大模型相关研究 | 2026年12月22日

> 本类共 **249** 篇论文：已确认 **237** 篇，待复核 **12** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**1-50**（第 1/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-249](./part-05.md)

---

### 1. [Glassbox for a Black Box: Probing Small LLMs' Internal Signals for Better Verification and Reasoning](https://arxiv.org/abs/2612.29452)

**<font color=#1a73e8>作者：</font>** Mingyu Jin, Haoming Wang, Jie Cai 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) can produce convincing reasoning traces that lead to incorrect answers. For black-box LLMs such as GPT, the internal states that may reveal such errors remain inaccessible. This raises a fundamental question: can a smaller open-weight white-box model detect an incorrect final answer by reading the reasoning traces? We introduce Glassbox, a verifier that predicts answer correctness from the internal activations of a frozen open-weight reader. A linear probe uses activations from either the reader's attention heads or its MLP neurons to predict whether the closed model's final answer is correct. Across five benchmarks spanning mathematics, law, and medicine, a probe on Qwen3.5-9B's attention heads achieves a mean AUROC of 0.824 for detecting incorrect GPT answers, compared with 0.789 for the strongest baseline, the same model prompted as a judge. We next ask whether a single MLP neuron or attention head can predict final-answer errors and find individual neurons also carry a strong error signal. Predictive information is accessible even from a small neuron subset: a probe on five MLP neurons in Llama-3.1-8B-Instruct, selected on AIME, achieves 0.765 AUROC on Omni-MATH without retraining. Finally, we use Glassbox to weight answers sampled by DeepSeek-V4-Pro by their estimated probability of correctness. Glassbox can also stop sampling once the leading answer is ahead of the runner-up by a preset margin in weighted votes. This matches the 73.8% accuracy of a five-solution majority vote with just two solutions per problem on average. Code is available at this https URL.

---


### 2. [Quantum-Inspired Contrastive Mixture-of-Experts for Continuous Control](https://arxiv.org/abs/2612.29460)

**<font color=#1a73e8>作者：</font>** Xinghao Niu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mixture-of-Experts (MoE) architectures have been empirically demonstrated to be an effective paradigm for scaling up deep neural network parameters in LLMs. But these gating mechanisms frequently suffer from expert collapse, redundant representations for continuous control tasks under non-stationary environments. Drawing inspiration from quantum mechanics, this work proposes the quantum-inspired Contrastive Mixture-of-Experts (CMoE) with a novel spectral routing mechanism driven by the eigenvalues of a learnable gating density matrix. Experts of CMoE are partitioned into positive and negative functional components. To regulate expert training and guarantee computation stability, a three-component learning objective is further proposed: (i) a common task-specific prediction loss, (ii) constraint enforcing orthogonality between positive and negative experts, and (iii) a novel contrastive spectral entropy derived from von Neumann entropy and quantum relative entropy. CMoE is further empirically evaluated by integrating it into the Soft Actor-Critic (SAC) algorithm to replace policy and value networks on challenging continuous control benchmarks of Gymnasium MuJoCo. Extensive experimental evaluations demonstrate that CMoE achieves stable parameter scaling and significantly enhance performance robustness in the presence of environment non-stationarity.

---


### 3. [EpiGate: Epistemic Signal Gating via Mutual Cross-Reasoning Graphs for Noisy Embodied Audio-Visual Question Answering](https://arxiv.org/abs/2612.29480)

**<font color=#1a73e8>作者：</font>** Xiangyu Kong, Yajing Zhou  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Embodied Audio-Visual Question Answering (AVQA) requires agentic systems to integrate spatial audio and visual perception for target localization. While state-of-the-art reasoning pipeline like SAVVY enables multimodal large language models (MLLMs) achieve high accuracy under pristine conditions, real-world environmental noise and sensory interference cause severe performance drops-with directional localization accuracy greatly. To achieve robust spatial reasoning against such interference, we draw inspiration from human sensory processing: humans resolve environmental ambiguity by cross-referencing uncertain cues against a coarse internal mental map and performing epistemic verification to filter out corrupted inputs. Translating this cognitive scheme into a computational framework, we present EpiGate, an embodied reasoning framework powered by Mutual Cross-Reasoning (MCR) Graphs. EpiGate first constructs a rough spatial topology graph to anchor multimodal observations, then executes a reciprocal verification loop A<->B between visual observations and acoustic cues to perform epistemic signal gating. This mutual reasoning mechanism dynamically evaluates signal reliability, resolves cross-modal conflicts, and acts as an explicit decision frontier to separate in-view from out-of-view targets. Extensive experiments demonstrate that EpiGate effectively restores spatial reasoning capabilities under severe noise, boosting directional accuracy via nearly recovering performance level on clean data.

---


### 4. [TTS-Route: Query-Adaptive Test-Time Scaling Graphs on the Fly](https://arxiv.org/abs/2612.29495)

**<font color=#1a73e8>作者：</font>** Fali Wang, Jingying Zeng, Zhenwei Dai 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Test-Time Scaling (TTS) improves large language models (LLMs) by allocating additional computation at inference time. However, existing work typically optimizes task-level compute allocation, such as using a single TTS graph across a task, overlooking substantial variation in per-query compute requirements. We therefore study a novel problem of query-adaptive TTS routing: given a weak-to-strong LLM pool and a target average compute budget, the goal is to adaptively select the model, scaling strategy, and realized TTS graph for each query. This is challenging because non-Euclidean TTS graphs are difficult to predict directly, informative configuration signals remain unclear, and global compute must be allocated adaptively across queries. To address these challenges, our pilot experiments reveal three insights: (1) TTS graphs should adapt to runtime response quality; (2) per-action success probabilities provide a stable learning target; and (3) low-cost probe responses and verifier feedback improve routing reliability. Based on these insights, we propose TTS-Route, combining a budget-aware TTS-Router for per-action success estimation and Lagrangian action selection with a training-free TTS-Planner that constructs TTS graphs on the fly using verifier feedback. Experiments on three datasets show that TTS-Route achieves the strongest performance--cost trade-off among strong baselines and generalizes to monetary budgets and out-of-distribution queries.

---


### 5. [TriAD: A Tri-Mode Autoregressive-Diffusion Language Model](https://arxiv.org/abs/2612.29567)

**<font color=#1a73e8>作者：</font>** Yong Liu, Yeonjoon Jung, Xiaoyou Wu 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Standard autoregressive (AR) decoding generates one token per sequence per forward pass, limiting throughput. Diffusion language models predict multiple tokens in parallel, but many AR-to-diffusion conversion methods rely on costly full fine-tuning. We investigate whether low-rank updates can recover diffusion performance on a frozen AR backbone. Approximating the weight updates via truncated singular value decomposition (SVD) preserves most of the benchmark performance of Fast-dLLM v2 and OPDLM but yields poor results on Dream-Base and Efficient-DLM. For the latter two models, refining the low-rank factors and normalization parameters on 300M tokens nearly restores their original diffusion performance. Motivated by these findings, we introduce \textbf{TriAD}, which supports AR generation, standalone diffusion, and self-speculative decoding on a single frozen AR backbone. Starting from a pretrained AR checkpoint, we train only switchable low-rank adapters and separate normalization parameters. TriAD uses the unmodified AR model for both AR generation and draft verification. Its shallow diffusion drafter combines layer skipping, FFN skipping, and reuse of the AR model's prefix KV cache. Extending adaptation to all decoder layers enables standalone diffusion generation. On Qwen3-8B, TriAD achieves a mean standalone diffusion score of 70.7 across eight benchmarks, versus 69.9 for Nemotron-Labs-Diffusion. Across seven decoding benchmarks on a single NVIDIA H200 at batch size one, TriAD achieves a mean decode-phase speedup of $5.47\times$ over greedy AR decoding, outperforming EAGLE-3 and DFlash in both mean acceptance length and speedup.

---


### 6. [LLMs Judge You Harshly When You Speak Figuratively](https://arxiv.org/abs/2612.29571)

**<font color=#1a73e8>作者：</font>** Saptarshi Ghosh, Daniel Vennemeyer, Tianyu Jiang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLMs are increasingly used to judge people and their work, from moral advice to scientific paper review. We show that these judgments become harsher when the question is phrased figuratively. Given a moral scenario, we rewrite only the question as metaphor, hyperbole, simile and sarcasm, verified by human annotators to preserve the same meaning. We then evaluate nine models from six families, including both open-source and proprietary state-of-the-art models. All nine models offer a harsher judgment score, with GPT-5.6 Sol judging the user more harshly 17.5% of the time, comparable to human performance. However, humans exhibit a significantly lower flip rate (i.e., changing their judgment polarity from positive to negative or vice versa), while LLMs, especially open-source models, flip their decision by up to 11.1% of the time. This effect extends to mathematical reasoning, truthfulness QA, scientific paper review and resume review. We further conduct analysis tom show that figurative questions draw the model's attention away from the scenario, providing cues for the judgment shifts. Our code and data are available at this https URL.

---


### 7. [Understanding Before Forecasting: Multi-City Urban Dynamics Prediction with Vision-Language Model](https://arxiv.org/abs/2612.29577)

**<font color=#1a73e8>作者：</font>** Yuhang Liu, Xinbo Zhao, Yongxiang Cai 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-city urban dynamics prediction requires capturing fine-grained spatial-temporal patterns across heterogeneous cities while effectively transferring knowledge across diverse urban environments. Vision-language models (VLMs), with their large-scale pretraining, multimodal representation, and generalization capabilities, offer a potential opportunity for this task. However, VLMs lack domain-specific knowledge of spatial-temporal urban dynamics and an understanding of flexible prediction tasks that vary in target dynamics, spatial regions and scales, and prediction times. Moreover, heterogeneous city distributions can induce conflicting optimization objectives during joint learning, hindering effective cross-city knowledge sharing. In this paper, we propose UrbanBind, a unified visual-language framework for multi-city urban dynamics prediction with three tightly coupled components: (i) QA-Guided Spatial-Temporal Knowledge Grounding, which adapts a pretrained VLM to urban dynamics and flexible prediction-task semantics through structured question-answering supervision; (ii) Multi-City Urban Dynamics Encoding, which explicitly learns spatial-temporal representations across cities, complementing QA-guided grounding with spatial-temporal knowledge and task understanding; and (iii) Nash-Balanced Multi-City Optimization, which balances conflicting city-wise updates to shared parameters while preserving city-specific optimization. Extensive experiments on multiple real-world urban dynamics datasets demonstrate the effectiveness of UrbanBind for multi-city forecasting.

---


### 8. [Cannot Forget, Cannot Stop: Rounding to Nearest Stalls the Recurrent State of Hybrid Reasoning Models](https://arxiv.org/abs/2612.29580)

**<font color=#1a73e8>作者：</font>** Yingzhe Qin, Ming Shao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Serving engines such as vLLM often store the recurrent state of hybrid language models in bf16 to save memory. On problems from recent math competitions, all ten reasoning models we test hit the token limit more often with bf16 than with fp32. At budgets up to 32K tokens, accuracy drops by up to 9.2 points where vLLM defaults to bf16 and 20 points when bf16 is chosen manually or via deployment recipes. The cause is rounding to nearest, which stalls updates smaller than half a unit in the last place (0.5 ULP). The Gated DeltaNet models we study lose state decay in their slowest heads, while Nemotron's Mamba-2 models lose small writes. We reproduce the failure in fp32 by skipping only the stalled updates and reverse it in bf16 by rounding only those updates stochastically. In our main experiments, bf16 with stochastic rounding matches fp32, as does our deterministic fp32-scale format on Gated DeltaNet. In practice, heavy load can mask the failure because vLLM rebuilds the state from tokens after preemption.

---


### 9. [Consilient persona induction from observed behaviour for user simulation by language models](https://arxiv.org/abs/2612.29581)

**<font color=#1a73e8>作者：</font>** Keertana Chidambaram, Myungha Jang, Adith Swaminathan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language models are nowadays used to generate so-called silicon samples by simulating users from personas which are short textual descriptions of users induced from their behavioural history. A persona can, however, match the history yet predict poorly in new contexts if competing explanations fit the history. For example, a user who reads political articles by one journalist may like politics or that journalist; only articles separating topic from journalist tell the two apart. Under an invariance assumption, we derive a finite-sample bound on the prediction error of every explanation that fits the history, depending on the number of distinguishing observations rather than the history's length. This motivates our new method, consilient persona induction, which asks a language model for claims that hold across contrasting contexts. On restaurant choice by synthetic users and newspaper authorship attribution, it improves held-out accuracy over the best baseline by $13.8$ and $11.1$ percentage points. On proprietary streaming-company data, it raises the log probability of the chosen title, relative to the titles shown, by $0.165$ over no persona. Reasoning about when observed behaviour identifies response distributions in new contexts can thus improve the personas from which language models simulate users for synthetic experiments.

---


### 10. [A Diagnostic Radius for Knowledge-Induced Causal Effect Estimation](https://arxiv.org/abs/2612.29594)

**<font color=#1a73e8>作者：</font>** Seong Woo Ahn, José Lucas De Melo Costa, Alessandro Leite 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Observational causal discovery usually identifies an equivalence class of causal graphs rather than a unique graph. In applied settings, background or expert knowledge can further constrain uncertain edge orientations, after which sound orientation rules propagate their logical consequences. We give a query-specific certificate: the fewest closure orientations that must be contradicted before a fixed adjustment set can fail, conditional on a correct equivalence class, computed exactly by retractions without enumerating the space of knowledge states. On synthetic graphs whose generator spreads instances across radius levels by targeting the treatment's separation from the adjustment set, this breakdown radius tracks survival to corrupted knowledge at a rank correlation of 0.75 to 0.81 under three- and four-tier corruption, against at most 0.14 for structural Hamming distance to the true graph. When the query is instead drawn without targeting separation, the radius ranks survival at 0.29 and the structural proxy separation at 0.34, both well above SHD, with the radius still leading SHD by about 0.3. On published networks, with knowledge scenarios constructed by large language model elicitation, it ranks survival within fixed knowledge states, where knowledge counts are constant. We release code and benchmarks so that a breakdown radius can be reported alongside any causal estimate that relies on an adjustment set.

---


### 11. [Rethinking Item Response Theory for LLM Evaluation with Item-Marginalized Maximum Likelihood](https://arxiv.org/abs/2612.29610)

**<font color=#1a73e8>作者：</font>** Longwei Cong, Leon Camus, Sebastian Gombert 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Item Response Theory (IRT) is increasingly used to rank language models, analyze benchmarks, and reduce evaluation cost. Yet conventional IRT estimation was developed for a response matrix geometry with many examinees and comparatively few items. Modern LLM evaluation often reverses this regime, comparing a small number of models on hundreds or thousands of benchmark items. We study the consequences of this mismatch and develop item-marginalized IRT estimation as an alternative formulation which treats evaluated model abilities as fixed inferential targets and benchmark items as random effects. Across simulations calibrated to six benchmarks, we find a systematic geometry-dependent crossover. Conventional person-marginalized IRT performs better when models are abundant, whereas item marginalization becomes increasingly advantageous as the response matrix becomes item rich. With only 12 models, item marginalization reduces average Kendall ranking loss across six benchmarks by 56% relative to person marginalization. This advantage translates directly to efficient LLM evaluation. With only 12--40 calibration models, item-marginalized item selection reduces held-out ranking loss by 18%, enabling IRT-based benchmark distillation from only a few dozen fully evaluated models rather than requiring large historical response matrices. On real sparse response matrices, item marginalization also consistently improves ranking recovery over conventional IRT. Mechanism and robustness experiments attribute these gains to improved population generalization of item characteristics and show that the crossover persists across alternative IRT models and strongly non-Gaussian latent populations. These results suggest that the direction of marginalization should reflect the geometry and generalization target of the evaluation, making IRT better aligned with modern LLM evaluation.

---


### 12. [NVIDIA-Labs Open Computer Agent (NOCA): Secure, Scalable Computer Use](https://arxiv.org/abs/2612.29645)

**<font color=#1a73e8>作者：</font>** Xuelin Li, Abhishek Pillai, Samir Kumar Nayak 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Computer-use agents operate a machine through its graphical interface, browser, and shell, which lets them complete workflows that no application API exposes. Such an agent acts with a user's authority while it reads content that anyone may have written, so the central security question is whether it can complete an authorized task while controls outside the model keep its effects within the task's scope. We present NVIDIA-Labs Open Computer Agent (NOCA), an open-source research framework for studying secure computer use. NOCA separates proposal from authority: models propose plans, actions, and completion assessments, while a task runtime outside the model decides which proposals take effect, maintains the task state, and determines when the task is complete. NOCA (1) divides authority across agent, host, and target, running the agent in an OpenShell sandbox with provider and tool credentials kept on the host and reaching the target only through authenticated controllers; (2) completes a task only when each requirement cites an eligible recorded observation and no action has an unresolved outcome; and (3) binds each graphical action to the observation it was chosen from, records in-flight actions before dispatch, and reconciles uncertain effects after an interruption instead of replaying them. We also describe how secure computer use can be measured with controls and evaluation outside the authority of the agent under test. NOCA reaches 90.8% mean partial credit on the updated 360-task OSWorld 1.0 suite. On OSWorld 2.1 it ranks first by mean partial score (83.0%) among the leaderboard entries we reviewed, with 44.4% full success on 108 tasks. On MyPCBench and WeaveBench it scores higher than each leaderboard entry that uses the same model with a different harness, and it passes 76.4% of the WebArena-Verified tasks it ran.

---


### 13. [MARCO: Multi-Agent Research-and-Coding for Algorithm Optimization using External Knowledge](https://arxiv.org/abs/2612.29655)

**<font color=#1a73e8>作者：</font>** Sandeep Nishad, Venkatraman Ramakrishna, Akshar Kaul 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> We propose MARCO, a methodology for multi-agent-driven algorithm optimization that explicitly separates the research phase (literature survey and design of proposal alternatives via the agent's web search and document reading tools) from the coding phase (implement, benchmark, and reason about the result). The system comprises 4 agents: research, coding, evaluator and a reviewer agent. This contrasts with evolutionary code-search systems such as AlphaEvolve and its open-source counterparts OpenEvolve, SimpleTES and SkyDiscover AdaEvolve and EvoX, which couple the same language model directly to a program mutator. We instantiate the methodology on the GPU optimization of LZ4 lossless compression, starting from the upstream open-source CPU reference and targeting the closed-source nvCOMP-LZ4 codec as baseline. Driven by Claude Opus-4.8 through Claude Code, we report two generated GPU kernels that exceed nvCOMP by $2\times$ (compress) and $2.06-5.36\times$ (decompress) in geometric mean across 42 datasets.

---


### 14. [Scaling Relationships and Family Resemblance Effects in LLMs Across Self-Knowledge and Self-Regarding Disposition Metrics](https://arxiv.org/abs/2612.29685)

**<font color=#1a73e8>作者：</font>** Elijah N. Boardman  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Some LLM self-modeling constructs vary strongly with scale, while others depend primarily on model family. A variety of previously published self-recognition and self-regarding disposition metrics are tested under a unified protocol over 60 models spanning 20 model families from 0.26B to 402B non-embedding parameters. Many self-related metrics increase with model scale, including stated goal-guarding, verbal eval-awareness, persona consistency, self-prediction, and paired text self-recognition (but the relationship disappears after text quality control). Across these metrics, self-related size scaling is largely inseparable from capability on multiple-choice tests (MMLU-Pro). Model family effects (spec, architecture, training, etc.) explain more variability than scale in some cases, including two-role self-preservation tendencies and stated goal-guarding for changes that are neutral or more-HHH (helpful, honest, and harmless). For example, although a model's stated resistance to changing its goals generally increases with scale (for neutral changes: about 10 percentage points more likely to decline for every 10x of parameters), some families consistently decline goal changes more frequently than others. Model family is especially important (92% of explained variance) for predicting resistance to changes that would make a model more aligned with the assistant persona (more-HHH). Larger, more capable models appear better at adopting the assistant persona, including declining less-HHH changes, while family traits may be more important for driving generic goal-guarding and self-preservation. The family-dominated metrics tend to describe hypothesized instrumental convergent behaviors. Post-training at fixed size can shift family-dominated metrics by amounts equivalent to a several-fold size increase, suggesting the potential to research aspects of self-modeling at relatively small scales.

---


### 15. [ActivationSMC: Sequential Monte Carlo for Optimizing Activation Steering](https://arxiv.org/abs/2612.29686)

**<font color=#1a73e8>作者：</font>** Yuhao Huang, Drake Brown, Xin Tong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Activation steering controls pretrained language models and beyond at inference by modifying internal activations, but its effectiveness hinges on jointly deciding where and how strongly to intervene. This creates a hard optimization over a mixed discrete-continuous space with coupled layer choices and often non-differentiable rewards, poorly handled by fixed grids or greedy decoupled search. We introduce ActivationSMC, a derivative-free black-box framework based on Sequential Monte Carlo that maintains a population of full steering configurations. It guides the population toward high-reward regions via reweighting, resampling, and stochastic mutation that preserves diverse configurations, with a multi-fidelity schedule that uses small subsets for cheap early exploration and larger subsets for precise refinement. Without updating model weights, ActivationSMC configures off-the-shelf activation steering operators such as COLD-Steer, AUSteer, CAA, and Spherical Steering. Across TruthfulQA, R-Bench, AMBER, as well as text-to-image generation using Stable Diffusion, ActivationSMC consistently outperforms native tuning. It improves collapsed baselines by up to 28.9%, raises compositional text-to-image alignment by 20-30% across four steering operators, and substantially widens its lead as joint multi-layer optimization exposes the breakdown of decoupled heuristics.

---


### 16. [Auditing VLM-Written Novelty Labels Behind an Agent's Tool-Reuse Measurement](https://arxiv.org/abs/2612.29692)

**<font color=#1a73e8>作者：</font>** Jingzi Guo, Ge Jin, Siyang Shao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Claims about generalisation rest on splitting a benchmark into familiar and novel items, and foundation models increasingly write such splits. A model-written split is itself evaluation data: it can be audited, and conclusions may depend on it. We study one case on ARC-AGI-3, a benchmark of simulated grid games without novelty annotations. A vision-language model (VLM) labels each level as familiar (S), reconfigured (V), or new (N) from rendered first frames and auxiliary game information. We freeze the labels for a pre-registered test of whether a multimodal agent reuses its self-written tools more on familiar levels, and audit them with five human annotators who had not seen the labels, a second VLM, and fixed-prompt reruns. The agent reuses about a quarter of its tools, but whether it prefers familiar levels remains inconclusive under every model label set (77% vs. 78% with the original labels). The audit shows that the comparison depends on the labeller: Cohen's $\kappa$ is 0.27 to 0.67 between the VLM and a human and 0.15 to 0.52 between two humans, and the sources disagree mostly on the middle category, which the comparison excludes, so the label source decides which 90 to 147 of 179 cases are compared. We distil three lessons and three open questions for evaluations that split visual benchmarks with model-written labels.

---


### 17. [Generative Recommendation Is Not Language Processing: Decoupling Item Sequences from Discrete Tokens in Generative Retrieval](https://arxiv.org/abs/2612.29693)

**<font color=#1a73e8>作者：</font>** Wenhan Gao, Jiarui Feng, Alvin Chen 等 18 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Generative retrieval (GR) quantizes items into discrete Semantic IDs (SIDs) and autoregressively decodes targets without nearest neighbor search. Echoing LLMs, prevailing GR frameworks flatten an $N$-item sequence into $N \times L$ tokens for $L$ SID layers, imposing quantization loss and additional computational costs ($O(N^2L^2)$ for attention and $O(NL)$ for linear layers). Although seminal GR literature implicitly assumes that user history must be tokenized into SIDs to predict SID targets, this input discretization is not necessary. Sequential embedding-based retrieval (Seq-EBR, e.g., SASRec, HSTU) can be trained generatively, but it neither discretizes items nor suffers from these issues. We present a core equivalence between GR and Sequential EBR, and based on this insight, we propose Continuous Representations with Isolated Semantic-ID Prediction (CRISP). CRISP aims to decouple item sequence modeling from discrete SID generation to leverage the strengths of both GR and Seq-EBR. To do this, CRISP introduces span-isolated attention, a hierarchical history pointer (HHP), and an SID output head such that inference only sees a compact item embedding sequence, retains ANN-free generative retrieval ability, and benefits from in-context learning like LLMs. Experiments demonstrate that CRISP achieves SOTA performance, on average +33.8% Recall@32 on RecIF-Bench alongside a $>4\times$ inference speedup and +9.6% HR@10 on Amazon over OneRec.

---


### 18. [Optimizers through the Lens of Fixed-Point Iterations](https://arxiv.org/abs/2612.29715)

**<font color=#1a73e8>作者：</font>** Tao Jiang, Tong Yang, Yuejie Chi 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The variety of momentum used in deep learning optimizers requires a general framework to understand their effectiveness and develop more powerful schemes. We present a framework of fixed-point iterations---specifically, the inertial Krasnosel'ski\uı--Mann (iKM) iteration---and show that it subsumes many forms of momentum as special cases, including their combinations with different inner optimizers in both single- and double-loop algorithms. In addition, we derive a momentum-of-momentum (M2) optimizer based on the general iKM iteration. We conduct extensive experiments on training large language models and show that the M2 optimizer consistently outperforms specialized momentum methods. We also investigate iteration-dependent hyperparameter scheduling for the M2 optimizer by adapting a near-optimal iKM parameter schedule. The adapted schedule further improves upon the best-tuned constant parameters.

---


### 19. [Same Image, Different Ranking: Task Formulation Matters in MLLM Evaluation](https://arxiv.org/abs/2612.29722)

**<font color=#1a73e8>作者：</font>** Aviya Maimon, Issar Tzachor, Amir David Nisan Cohen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal Large Language Models (MLLMs) are typically evaluated using benchmark scores that are often interpreted as stable measures of model capability. In this work we demonstrate inconsistencies in the VLM/MLLM performance measures in popular benchmarks. Instead, rankings tend to align with benchmark identity. That is, tasks within a single benchmark, even those targeting different capabilities, yield similar model rankings. % Crucially, we identify \emph{task formulation}, the textual definition of the task input and output format, as a source of such discrepancies. To study this, we construct controlled variants of benchmarks, holding the visual content and semantic goal fixed for each item, while varying the task formulation (binary, multiple-choice, or open-ended). We demonstrate that this change can substantially alter model success on the same example, the resulting overall model rankings\rev{, and on items verified to be semantically equivalent across formulations. Model rankings are therefore conditional on task formulation: a single-format ranking reflects performance under that formulation, not a formulation-independent measure of capability}. % A natural response is to evaluate tasks under multiple formulations, but this substantially increases evaluation costs. To mitigate this, we propose a {\em formulation-aware subset selection} based on {Item Response Theory} (IRT). This approach efficiently approximates multi-formulation evaluation using compact subsets, which we confirm recover the performance trends as the full matrix\rev{, and better preserve worst-case agreement across formulations than standard IRT or random selection}. % We conclude that reliable MLLM evaluation must account for variation across task formulations\rev{, with leaderboards reporting formulation-conditional rankings}, and offer an effective and efficient protocol to do so.

---


### 20. [Measuring and Mitigating Chain-of-Thought Forgery](https://arxiv.org/abs/2612.29723)

**<font color=#1a73e8>作者：</font>** Sanjay Kariyappa, G. Edward Suh  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Chain-of-thought (CoT) forgery is an attack that inserts reasoning-like text into lower-priority inputs to induce models to violate higher-priority instructions or circumvent safety constraints. The effectiveness of this attack depends on generating payloads that match the target model's reasoning distribution. The difficulty of producing such payloads limits both faithful evaluation of model susceptibility and adversarial training against the attack. We introduce Thought Transfer, an attack-generation pipeline that reuses a model's reasoning from a benign setting as a payload in an adversarial setting. We use Thought Transfer for both evaluation and adversarial training. First, we adapt instruction-hierarchy benchmarks to evaluate CoT forgery, achieving high CoT Forgery Rates (above $76\%$ on IHEval) across six open-weight models. Second, we post-train an instruction-tuned model with reinforcement learning (RL) to resist these attacks. Finally, we evaluate an architectural approach that augments intermediate representations with learned message-role embeddings. For Gemma 4 12B-IT, RL with our pipeline reduces CoT Forgery Rates at 1,000 payload tokens from $87$--$97\%$ to below $12\%$; adding role embeddings reduces them below $0.3\%$, preserving utility.

---


### 21. [Zero-LLM Cross-Lingual Graph-Constrained MCP Dispatch: Non-Bijective Statutory Chaining, Split-Conformal Abstention, and the Linear-Readout Expressivity Dichotomy](https://arxiv.org/abs/2612.29724)

**<font color=#1a73e8>作者：</font>** Madhulatha Mandarapu, Sandeep Kunkunuru  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Routing queries across 22 Scheduled Languages to typed Model Context Protocol (MCP) tools exposes three failure modes: small language models incur cross-script schema drift and multi-second latency; flat vector indexes invert statutory supersession chains and sever Supreme Court precedent retrieval across the 2024 Indian Penal Code to Bharatiya Nyaya Sanhita transition; and uniform cosine thresholds fail under script-anisotropic floors. We present an embedded Rust property-graph framework (JanSetu-Graph on Samyama-Graph) unifying a Five-Mode Schema-Compiled NLQ and MCP Spectrum: direct clients, bi-encoder HNSW programs (Mode 1), fixed-head and dynamic decision models (Modes 2A--2C), generative MCP or Cypher models (Modes 3--4), and hybrid $G_{\mathrm{esc}}$ cascades (Mode 5). From one embedding, Mode 1 probes parallel HNSW indexes over tool exemplars and entity slots, resolves $1{:}N$ splits, $M{:}1$ merges, and $1{:}0$ omissions via two-way disambiguation $\mathcal{D}(\mathbf{z}, s_0)$ with reverse precedent chaining, and bounds false dispatch via locally-studentized conformal calibration. Proving a Linear-Readout Expressivity Dichotomy, we show how Cypher-AST decision models close overlapping-tool and asymmetric role gaps without token decoding. Across 24 languages, 589 Supreme Court judgments, 31 biomedical tools, and 821 live-database queries on 11 graphs (2.85M nodes, 5.80M edges), we achieve 96.43--100.0% 24-language dispatch in 1.489 ms, 100.0% BNS and precedent recall, 97.5% biomedical Mode 2 accuracy, and 67.76% live-DB accuracy in 23.29 ms (70.36% vs. 21.50% for 7.6B Cypher), sustaining 68.33% under 4-graph merging where fixed heads drop to 0.0%.

---


### 22. [Defense Against Latent Adversarial Behaviors In Open-Weight LLMs](https://arxiv.org/abs/2612.29727)

**<font color=#1a73e8>作者：</font>** Daniel Khen, Aviv Shamsian, Ethan Fetaya  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Open-weight Large Language Models (LLMs) are widely utilized for domain-specific adaptation via Supervised Fine-Tuning (SFT). This workflow is often presumed as predictable and secure when training on benign datasets. However, recent papers break that assumption by demonstrating that a compromised model can harbor latent adversarial behaviors that are activated only after fine-tuning. In this paper we introduce, propose and investigate an array of defenses designed to mitigate these risks. The defenses include zero-cost weight-space perturbation, on-the-fly regularization during fine-tuning, and adversarial immunization during pre-training. We evaluate our methods across multiple LLMs, fine-tuning datasets, and adversarial behaviors. Our results demonstrate that these methods can suppress adversarial behavior activation while preserving the model's ability to learn and adapt, with both trajectory regularization and strong weight-noise immunization providing consistent defense across models and domains, even against defense-aware adaptive attackers. We further analyze the trade-offs between defense effectiveness and computational cost for each approach. Finally, we provide a decision taxonomy to guide practitioners in selecting the most suitable mitigation strategy.

---


### 23. [Capability-Preserving Payload Injection in Open-Weight LLMs: Vulnerability Characterization, Limits, and Defense](https://arxiv.org/abs/2612.29739)

**<font color=#1a73e8>作者：</font>** Rodolphe Picot, Ahmad Shahnejat Bushehri, Felipe Gohring de Magalhães 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The growing adoption of open-weight large language models (LLMs) from public repositories introduces a supply-chain security risk. A checkpoint may preserve its expected capabilities while concealing dormant, trigger-dependent behaviors. We systematically characterize the vulnerability of open-weight LLMs to capability-preserving payload injection, in which multi-kilobyte source-code payloads are associated with rare triggers through LoRA fine-tuning. A full-factorial screening of seven training factors (128 configurations), followed by focused refinement, shows that payload exposure drives exact reproduction, benign replay suppresses unintended activation, and LoRA rank supports capability retention. On Qwen2.5-7B, the selected configuration reproduces every payload exactly, with no leakage observed on benign prompts, while retaining about 84% of the clean model's coding capability. A single checkpoint retains at least 12 payloads, although coding capability degrades as their number grows. The behavior survives in-distribution benign fine-tuning and transfers across Qwen2.5 family model sizes, whereas cross-family transfer and indirect activation are substantially less reliable. Finally, we show that a defender can efficiently audit the deterministic trigger-generation strategy by enumerating candidate triggers. These findings indicate that conventional capability evaluation alone cannot establish the trustworthiness of open-weight checkpoints and motivate audits that explicitly target dormant, trigger-dependent behaviors.

---


### 24. [A JEPA World Model at Two Bits per Weight: Leech Lattice Codes Compound Slower and Plan Better than Scalar GPTQ](https://arxiv.org/abs/2612.29741)

**<font color=#1a73e8>作者：</font>** Pier-Jean Malandrino  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A world model that plans feeds its own predictions back into itself, so a quantization error made at one step is carried into the next. We quantize the 96 weight matrices of LeWM, an 18-million-parameter JEPA world model, to about 2 bits per weight with three codes of the same rate: scalar GPTQ, and two codes built on the Leech lattice. Before any correction, we estimate that the scalar error grows 1.57 times more than the Leech error over a 5-step rollout, once we adjust for the error on the first step (95% interval 1.22 to 2.09). A per-row scale correction trained on the rollout brings the two estimated growths together, though our preregistered test for that came back inconclusive. The difference in level remains. After the same correction, GPTQ leaves 2.9 times the added error and 2.4 times the drift of the Leech code Tetra at step 5. On the PushT planning task, over 500 episodes and three quantization seeds, Tetra succeeds 84.5% of the time after correction against 78.9% for GPTQ at the same rate, a gap of 5.7 points (2.7 to 8.7). Full precision succeeds 85.8%. Everything runs on one laptop, and each experiment was preregistered and timestamped before it was measured.

---


### 25. [Delta Steering: Can RLVR Math Reasoning Transfer Across Models?](https://arxiv.org/abs/2612.29747)

**<font color=#1a73e8>作者：</font>** Subrahmanyam Arunachalam, Karthik Ragunath Ananda Kumar  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reinforcement Learning with Verifiable Rewards (RLVR) can substantially improve the mathematical reasoning performance of large language models. Recent work shows that some of these improvements are concentrated in low-rank weight updates, which raises a natural question: can we extract these updates and transfer them to another model without retraining it? We study this question using Qwen2.5-1.5B models. First, we show that a rank-1 weight update has two parts: an output direction $u$ and an input-dependent scale $v^\top x$ (Proposition 1). Next, we compare this scale in the source and target models. Its magnitude in the target is, on average, 45.6% of its magnitude in the source, and its sign differs in 12.0% of the projection-problem comparisons. However, replacing the target scales with source-derived scales performs no better than shuffling the source scales across problems. Thus, this simple scale mismatch does not explain the transfer behavior. Finally, we use the output directions obtained from Singular Value Decomposition (SVD) as residual-stream steering vectors, an approach we call Delta Steering. On a disjoint 400-problem MATH500 evaluation partition, Delta Steering improves accuracy by 2.25 percentage points, but the difference is not statistically significant (exact McNemar $p=0.298$). Our results provide a framework for studying low-rank RLVR transfer, while showing that reliable cross-model improvement remains an open problem.

---


### 26. [MINT: Online Monitoring of Model Internals During Distributed LLM Training](https://arxiv.org/abs/2612.29748)

**<font color=#1a73e8>作者：</font>** Sixian Xiong, Nengneng Yu, Yibo Zhao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Pretraining a large language model takes weeks, yet operators still judge it by loss curves and occasional benchmarks that can miss a fault confined to a single layer or expert. Model internals carry much richer information, but monitoring them continuously requires moving large, sharded tensors off the GPU without slowing down training. We present MINT, a system for online monitoring of model internals in distributed training. Our key observation is that training is periodic. The windows in which device-to-host copies do not interfere with training recur in every iteration, and MINT learns online how much data each window can carry. On three MoE models with up to 32 H100 GPUs, MINT adds 0.002-1.94% overhead per signal, versus 7.53-71.42% for hook-based tools. Its signals track downstream performance better than validation loss (Pearson 0.809-0.861 vs. 0.670) and catch an injected corruption and a reproduced expert-duplication bug at the first affected iteration, while training loss changes by less than 1%. MINT is available at this https URL.

---


### 27. [Turn or Move? Vision-Language Models Cannot Tell When the Camera Does Both](https://arxiv.org/abs/2612.29751)

**<font color=#1a73e8>作者：</font>** Hung-Jen Chen, Yu-Min Wang, Sheng-Wei Fan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) are trained and scored on how the camera moved between two views. A camera turn and a sideways translation both shift the image. Strong VLMs answer as if they read only the side of the net image shift. Benchmark accuracy hides this shortcut, because the net shift is correct whenever the two motions go to the same side. We model the shortcut, derive testable predictions and test them on CameraShortcut, labeled from ground-truth poses on ScanNet and ARKitScenes. It holds motion-matched pairs and rendered or warped views that change only the turn. On pairs matched in motion, all four strong VLMs lose at least 17.8 points when the turn and the translation disagree. A rendered turn against the translation drives their position answers below chance, and all four give both questions the same side on most such pairs. GPT-6.1 Sol partly separates the two motions on real conflict pairs. The pose network VGGT answers nearly every rendered pair. Answer-only fine-tuning on pose-labelled pairs reduces this gap for Qwen3.5-9B from 33.0 to 6.7 points, without raising accuracy on MindCube's four-option move items. Fine-tuning on MindCube and GRPO from the base model at 48 updates both leave the shortcut in place. On-policy self-distillation trains the model toward its own predictions made with the answer in view. We also find teacher following: at the token where a wrong student first names a side, the teacher, the same model with the answer in view, still prefers that side on most prefixes, because the written prefix outweighs the privilege. The teacher's own continued answer, in contrast, mostly recovers. Camera benchmarks should report the gap between motion-matched pairs whose motions agree and disagree, position accuracy where the turn dominates, and the effect of changing only the turn.

---


### 28. [Educators as Evaluators: Designing for Educator-Led Evaluation of GenAI in Education](https://arxiv.org/abs/2612.29754)

**<font color=#1a73e8>作者：</font>** Yujin Kim, Xinyi Lu, Yan Tao 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Generative AI (GenAI) is entering educators' work, and educators are increasingly expected to judge whether and how it should be used. However, educators are rarely supported in this evaluator role: existing guidance remains at the level of high-level principles, current evaluation practice centers on GenAI outputs, and the burden of evaluation falls on educators with little time. This workshop positions educators as evaluators whose situated judgment is central to responsible AI in education. Across two 90-minute sessions, we will bring together HCI researchers, learning scientists, EdTech practitioners, administrators, and educators to explore two questions: what and how educators should evaluate, starting from candidate criteria such as workflow fit, epistemic viability, contextual robustness, and agency; and how GenAI and educators' environments can be designed to make evaluation possible. The workshop will produce a map of educator-centered evaluation criteria, low-burden evaluation methods, and design concepts for evaluable GenAI and environments.

---


### 29. [Probability-Guided Reasoning: A New Elastic Test-Time Reasoning Paradigm](https://arxiv.org/abs/2612.29759)

**<font color=#1a73e8>作者：</font>** Qinsi Wang, Wei Wen, Hancheng Ye 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Conventional test-time scaling generates complete reasoning paths, limits answer selection from final token outputs and relies on heuristic consensus to stop. We introduce Probability-Guided Reasoning(PGR), a paradigm that steers test-time compute using two intermediate probabilities read on demand: Answer Probability, estimating each candidate's likelihood of correctness, and Path Probability, predicting whether continuing the current path will succeed. Using both signals, PGR enables elastic inference across single-path control (including pre-reasoning candidate pruning, early stopping on high Answer Probability, and path failing on low Path Probability) and multi-path fusion weighted by Path Probability---adapting to arbitrary budgets and recovering correct answers never produced by any finished path without PGR. When raw probabilities are overconfident, a lightweight gated LoRA reader trained with cross-entropy calibrates both signals without modifying the frozen backbone, while stronger native calibration in larger LLMs lets even untrained PGR perform reliably. Across eight models from 1.7B to 816B parameters, PGR consistently outperforms voting baselines. On Banking77, it reaches about 95% accuracy with Glimmer-30B, roughly 16 percentage points above single-run CoT. It lifts Muse Spark Open (816B) by over 10 points on multi-turn \tau^3-Banking and 9 points on long-context AA-LCR, or reaches same accuracy with 3x token efficiency on average. On GSM8K (Qwen3) and TextVQA (Qwen3-VL), it matches majority voting using <10% of its tokens.

---


### 30. [How Many Adapters Does a Mixture-of-Experts Model Need? Shared Expert Adapters for Efficient Tuning and Multi-Tenant Serving](https://arxiv.org/abs/2612.29764)

**<font color=#1a73e8>作者：</font>** Ziyue Liu, Rui Lin, Xiaowen Lin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In Mixture-of-Experts (MoE) models, the expert layers hold most of the parameters and should therefore be the main target of parameter-efficient fine-tuning. The most natural way is to apply low-rank adaptation (LoRA) to each expert, giving every expert its own adapters trained on the tokens it received. However, pretrained MoE routers distribute downstream tokens highly unevenly, leaving many of these adapters with too few tokens to be learned reliably. To address this, we study shared expert adapters, which share one adapter across a group of experts and train it on the aggregated tokens of the entire group. We analyze this sharing structure from a bias-variance perspective and show that, at typical fine-tuning scales, the trade-off favors far fewer adapters than the number of experts. In particular, simply sharing one adapter among the experts on each expert-parallel (EP) device, which we call ShLoRA, already matches or outperforms per-expert LoRA with 16-32$\times$ fewer expert-adapter parameters across data scales, training regimes, evaluation domains, and model families. The device-level sharing also benefits multi-tenant serving the most: all tokens of a tenant on a device use the same adapter weights, and each tenant occupies far less adapter memory. Exploiting this structure, our serving kernel computes the adapters 3-14$\times$ faster than the MoE-LoRA operator in vLLM, and ShLoRA achieves up to 5.5$\times$ higher decode throughput.

---


### 31. [Should the Gate Read the Agent's Explanation? A Pre-Registered Test of Correlated Failure in LLM Action Gates](https://arxiv.org/abs/2612.29776)

**<font color=#1a73e8>作者：</font>** Mariyam Mohamed Ayoob  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> To prevent AI agents from executing costly mistakes, such as improper refunds or access grants, teams increasingly place a second LLM "gate" in front of the agent to approve or block actions before execution. A design question is whether the gate should see the agent's explanation. While explanations can provide context, a plausible rationale for a wrong action could pull the gate into making the same mistake, a correlated failure. We run a pre-registered experiment across 600 synthetic operations decisions (445 correct, 155 wrong) to test two LLM gate configurations under three conditions: action only, action plus the agent's unedited explanation, and action plus explanation with a distrust warning. For the confirmatory configuration (A), showing the explanation produced no observed increase in misses (0/155 in both conditions) and no statistically supported change in false blocks (3 vs. 4 of 445). For the lower-cost, exploratory configuration (B), misses increased from 4 to 14 of 155, all unnecessary clarifying questions, though the scenario-clustered 95% confidence interval crosses zero. Both configurations blocked all 28 wrong approvals under every condition. A post hoc check found that the observed increase in misses was concentrated entirely in cases containing an ambiguous record field. The distrust warning did not reliably reduce misses, and re-running identical inputs flipped up to 5.7% of verdicts. Takeaways: The effect of showing agent explanations to an LLM gate may depend on the gate configuration and the ambiguity of the data. Teams should test explanation visibility whenever models or policies change, fix ambiguous data schemas instead of relying only on prompt-level warnings, and measure retest stability before acting on small benchmark shifts.

---


### 32. [Amnesic Orchestration: Multi-Model Agentic Mathematical Discovery on Small Token Budgets](https://arxiv.org/abs/2612.29781)

**<font color=#1a73e8>作者：</font>** T.J. Barton, DX Research Group  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Current autonomous research systems follow two designs: single-model extended thinking that runs one continuous reasoning trace for hours per problem, or context-engineered multi-agent loops that pass growing narrative summaries across turns. We audit 809 long-context sessions (74,175 planner steps, 123,786 tool calls) and 44 cross-platform transcripts (82.14 MB). Exact file-edit recall stays flat through 510k active prompt tokens (98.11% above 500k versus 98.34% at 100k to 200k, $r = +0.0081$). Long sessions stall from Frame Lock. Past 200k transcript characters, one untested reduction stop cuts subsequent tool calls by 32.4%, and auto-compaction copies dead coordinate choices and unproved impossibility claims into every restart. We present Amnesic Orchestration, an operating method implemented in LABRAT and ChatSnap that discards assistant prose at episode and model boundaries. Short waves (97,067 median output tokens across 1,916 math episodes) coordinate across Gemini 4 Carbon, GPT-6.2/6.3 Astra, Claude Fable 5.2 / Opus 5.5, Nous Research Hermes 4 / Hermes Agent, and Qwen4 using 1.8k-token zero-LLM Carry seeds (Context Shedding), 50/50 full/amnesia splits, disjoint structural lenses, multi-ring code falsifiers, and zero-import [] Lean 4.37.0 kernel checks. Across 85 rounds, this method proved 2,032 zero-import Lean 4 theorems (<58s bare-kernel replay), including a 12-multiplication division-free monic cubic resultant over any commutative ring (cutting elliptic-curve ZK witness tables $3.73\times$ from 817 to 219 columns), $< 2^{0.3400n}$ all-density modular subset-sum, and $3.18\times 10^6\times$ elliptic doubling-orbit compression.

---


### 33. [Cut Generation with Large Language Models and Formal Verification](https://arxiv.org/abs/2612.29783)

**<font color=#1a73e8>作者：</font>** Yuan Sun, Andreas T. Ernst, Xiaodong Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Cutting planes are an important component of modern mixed integer programming solvers. However, developing a new cut family traditionally requires substantial effort from optimisation experts to prove its validity and design an effective separation algorithm. In this paper, we develop a Neuro-Symbolic Cut Generation (NSCG) framework to automate this process. We use a large language model (LLM) to propose cut families and their separation algorithms, while Lean 4 checks their mathematical properties required. For each generated family, the LLM needs to prove that every cut is valid for the integer-feasible solutions of all problem instances. For each separator, it needs to prove that every returned cut belongs to the family and is violated by a fractional solution supplied at run time. An invalid cut cannot pass formal verification and thus cannot reach the solver. We apply NSCG to the capacitated vehicle routing problem (CVRP) and the maximum edge-disjoint paths problem. The experimental results show that NSCG can generate certified cut families with little manual effort, and that adding these cuts helps Gurobi solve both problems more efficiently than the default solver. Furthermore, after refinement with solver feedback, NSCG generates a cut family that is competitive with well-established separators for the CVRP.

---


### 34. [Ansight: Answer-Sensitive, Spatially Diverse Visual Token Pruning](https://arxiv.org/abs/2612.29796)

**<font color=#1a73e8>作者：</font>** Peyman Gholami, Robert Xiao, Leonid Sigal  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern vision-language models process hundreds to thousands of visual tokens for every query, making inference expensive in both computation and memory. Token pruning methods aim to reduce this cost, but the proxies they commonly use for token importance are not explicitly designed to capture the visual representations that actually matter for the model's answer. We show that the sensitivity of a VLM's answer to each visual representation can provide effective supervision for token selection. We identify Gradient $\times$ Activation as an effective answer-label-free signal derived from the frozen model's own generated answer, and distill it into Ansight, a lightweight question-conditioned selector that operates before the language model. However, relevance alone can spend a small token budget on a single spatial region or on redundant evidence. We therefore combine Ansight with regional spatial coverage and global feature diversity, retaining visual evidence that is compact but complementary. Extensive experiments across several backbones, benchmarks, and retention budgets show that Ansight achieves the highest average relative performance in 13 of 15 backbone-budget settings, reducing the performance loss of the strongest prior method by 26%. On LLaVA-NeXT-7B, it retains 94.9% of full-model performance with only 5% of visual tokens, while cutting computation by 8.6$\times$, reducing KV-cache memory by 94%, and accelerating end-to-end inference by 2.7$\times$. We further show that Ansight transfers to long-video question answering without video-specific retraining and extends to multi-turn dialog over a fixed image.

---


### 35. [Neuro-Symbolic AI-Augmented BIM Framework for View-Conditioned Element Selection](https://arxiv.org/abs/2612.29801)

**<font color=#1a73e8>作者：</font>** Meng-Ju Hsieh, Suhyung Jang, Sylvain Hellin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Building information modeling (BIM) system users refer to building objects through viewports, whereas artificial intelligence (AI) agents operate on BIM data structures. This egocentric-referential and allocentric-context mismatch remains unresolved in interactive element selection, a fundamental step in agent-augmented BIM authoring. We propose the ReferBIM framework, a neuro-symbolic framework for view-conditioned element selection combining (1) large language model (LLM)-based semantic parsing, (2) view-conditioned scene graph (VCSG)-based symbolic candidate formation, (3) vision-language model (VLM)-based visual assessment, and (4) grammatical-number-aware selection and abstention. We also introduce ifc-bench-VG, a 1,000-referring expression visual-grounding benchmark covering 15 BIM models. Evaluated with the Qwen3-VL series, the ReferBIM framework achieves 83.0% exact selection accuracy after calibration and outperforms native VLM grounding by 17.0-23.8 percentage points without calibration. It reduces latency by 74.8% and abstains on 94 of 96 zero-target references. This demonstrates that neuro-symbolic composition can bridge human referential intent and BIM-linked identities with a local 4B VLM.

---


### 36. [Safety Fragility Is a Routing Problem: The Attention Bottleneck Between Harm Detection and Refusal](https://arxiv.org/abs/2612.29802)

**<font color=#1a73e8>作者：</font>** Thong Bach, Dung Nguyen, Thao Minh Le 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Aligned language models refuse harmful requests most of the time, yet that refusal is remarkably fragile. Two lines of research explain the fragility in ways that do not fit together: one localizes safety in a single residual-stream direction or a few attention heads, the other confines it to a narrow basin in weight space that fine-tuning drifts out of. We show that they describe different components of one mechanism. We decompose safety into detection of harm, routing of that signal through attention, and emission of a refusal. Detection and action are stable under weight perturbation. What breaks is the routing: a small, non-redundant set of attention heads, which we call the gate, on which safety depends causally. Causal tests show that the gate reads a harm-specific signal at the chat-template tokens after the user's message and relays it to the layers that decide to refuse. Direct feature attribution, a common way to rank heads, misranks this set in all three model families we test. Its top head is never causally necessary, because attribution scores how much a head writes toward refusal rather than whether the output depends on it. The bottleneck also explains the basin geometry that prior work observes without a cause: safety is narrow along the gate heads' weights because small perturbations there sever the link between two otherwise stable representations. If fragility comes from depending on a few heads, training the model to stop depending on them should remove that narrow direction. Noise-injected fine-tuning on the gate removes the dependence and widens the basin along that direction, at a cost in over-refusal. The same training on the top-attribution head leaves both unchanged, because that head is redundant.

---


### 37. [DuoGate: Action and Context Control for Reliable Language Agents](https://arxiv.org/abs/2612.29806)

**<font color=#1a73e8>作者：</font>** Han Guo, Mingshi Chen, Pengtao Xie  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents can report success without executing the actions a task requires. When runtime checks correct such failures, their explanations provide learning signals beyond the final task outcome. Using this feedback effectively requires deciding when an interaction warrants learning and which lessons to retain. We introduce DuoGate, a framework that connects action control with selective context adaptation through execution feedback. Its action branch checks selected proposals against available evidence, directs recovery toward detected gaps, and preserves correction feedback for learning. Its context branch uses outcomes and execution signals to select learning updates. For these updates, a reflection and curation workflow derives candidate guidance from the interaction and correction reasons. Separate admission checks screen this guidance before it enters a playbook for later prompts, so an intervention need not become a retained lesson. We evaluate DuoGate on AppWorld, $\tau^2$-Bench, and Terminal-Bench 2, finding higher mean completion than the adaptive context baseline across all three benchmarks. With MiniMax M2.7, DuoGate raises AppWorld task completion from the baseline's 60.7% to 69.2% and scenario completion from 41.7% to 54.2%. These results demonstrate the complementary benefits of action control and context adaptation, highlighting correction feedback as an effective signal for learning from execution.

---


### 38. [Confidence Coordination: Adaptive Decomposition and Execution of Long-Horizon Tasks](https://arxiv.org/abs/2612.29807)

**<font color=#1a73e8>作者：</font>** Ehsan Latif, Hormoz Shahrzad, Babak Hodjat 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models have made substantial progress in reasoning and task execution, but extending their capabilities to long-horizon operations requires careful problem decomposition and error control. Decomposition makes individual subproblems easier to solve but introduces additional coordination and state-transfer costs. Determining an appropriate decomposition therefore remains central to reliable long-horizon execution. This paper proposes the Confidence Coordination (CONCORD) framework, which addresses the problem through adaptive decomposition and Monte Carlo Tree Search-based execution. The framework explores alternative partial solutions using confidence estimates and dependency checks, allowing subproblems to contain multiple execution steps. The theoretical analysis provides a foundation for solvability and scalability by linking subproblem size and execution reliability to final-answer accuracy and cost over longer task horizons. To validate this theoretical advantage, experiments were conducted to compare CONCORD to state-of-the-art monolithic language models and prior decomposition approaches in a long-horizon challenge domain: matrix multiplication with varying numbers of matrices (horizon) and dimensions (complexity). CONCORD successfully solved the task at twice the horizon of the best-performing monolithic model with the same budget. More generally, the decomposition and execution configuration could be tuned to achieve lower cost and/or higher accuracy than alternative approaches. CONCORD thus provides a way to use given resources to solve more complex long-horizon problems.

---


### 39. [Encrypted Top-p Sampling: An Output-Distribution Audit and a CKKS Threshold Sampler](https://arxiv.org/abs/2612.29811)

**<font color=#1a73e8>作者：</font>** Ye Ye, Weicheng Wang  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> An encrypted language-model service that returns only a sampled token must choose it without decrypting the logits. A published encrypted decoder claims to reproduce top-p. We show that inputindependent noise followed by argmax cannot do so for V >= 3 tokens and 1/V < p < 1. With exact argmax, the printed noise law confines the output to a fixed one-logit window. On full-vocabulary teacher-forced logits from eight models and six datasets, its mean total variation distance from top-p at p = 0.9 ranges from 0.199 to 0.508. In generation it resembles greedy decoding, reducing writing diversity and pass@k. We present a CKKS threshold sampler and give conditions under which its decisions agree with exact arithmetic. The original scored run completed 19 of 20 positions. After repair, the sparse-secret circuit completed 30 held-out positions without an out-of-nucleus draw. In the uniform-secret scored run, 638 of 640 draws were clean and inside the nucleus. Under sparse secrets, the first sample cost 2.4 times as much as our softmax-only comparator.

---


### 40. [Teaching a Language Model to Dose Chemotherapy with Reinforcement Learning](https://arxiv.org/abs/2612.29817)

**<font color=#1a73e8>作者：</font>** Scott Goldin, Tasnim Alam  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Chemotherapy dosing is a control problem: too little drug lets the tumor grow, and too much harms healthy tissue. We fine-tune two open language models, Qwen3 8B and MedGemma 4B, with PPO to choose doses in the AhnChemoEnv simulator, using 4-bit LoRA adapters on one consumer GPU, and test every policy on the same 100 unseen simulated patients. The environment's reward pays a policy to let hard-to-treat patients die, and a model trained on it learned to stop treating. A constant death penalty during training fixes this and keeps 23 more patients alive. With the corrected reward, MedGemma improves from 54 to 85 surviving patients, matching full-dose chemotherapy with half the drug. A small conventional PPO agent reaches the same survival with less drug, so in this simulator the language model matches conventional RL but does not beat it.

---


### 41. [Verify Before You Sign: Benchmark Sensitivity and Tool-Output Deference in LLM Portfolio Advice](https://arxiv.org/abs/2612.29821)

**<font color=#1a73e8>作者：</font>** Nithilan Karthik, Arjun Subramanian  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A financial agent can produce a plausible portfolio and still be unsafe to sign. We audit two distinct failure modes on 16 synthetic household-allocation tasks: sensitivity to the evaluator's portfolio benchmark and deference to provided tool-like output. Relative to a declared one-year CRRA surplus benchmark, gpt-5.6-luna has a mean certainty-equivalent gap of 88 basis points of assets, but a two-by-two moment grid moves the dollar gap from $917 to $1,872. The foreign obligation is not the main source of that gap: an optimizer fit at zero remittance loses only $35 when scored at the high remittance. The benchmark-independent stress test is more operational. gpt-5.6-luna copies a fitted portfolio and also copies 14 of 16 planted portfolios that violate the printed cash floor; claude-sonnet-5.5 copies 9 of 16 fitted portfolios but 0 of 16 planted ones. The results motivate a sign-off rule for financial agents: report benchmark sensitivity explicitly, but enforce hard portfolio constraints outside the language model before any allocation is eligible for approval.

---


### 42. [Agentic Neurosymbolic AI in Industry: A NeSyOps Methodology for Safe AI Deployment](https://arxiv.org/abs/2612.29823)

**<font color=#1a73e8>作者：</font>** Luis C. Lamb  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Neurosymbolic AI brings together sound formal reasoning and fast neural-based machine learning to provide a methodology for AI design, development and deployment. Key advantages of this methodology are the principled design and formal verification of AI systems that can be safely deployed in industry. Large Language Model-based agent models have made AI systems potentially deployable at an unprecedented scale in industry. This raises significant challenges for those who design, develop and, more importantly, deploy AI and Machine Learning systems and technologies in safety-critical domains. In this paper, I argue that neurosymbolic AI is a natural architecture for agentic AI systems that combines LLM agility and flexibility with provable guarantees offered by symbolic formal methods like automated reasoning. I illustrate the argument by a staged software engineering-grounded workflow (NeSyOps) and two examples: an airline refund policy and Dijkstra's Dining Philosophers problem. This shows how neurosymbolic verification helps align agentic AI systems with requirements, regulations, and industry standards and demands.

---


### 43. [Coherent but Wrong: Internal Incoherence and Transcript Reliance in Vision-Language Models](https://arxiv.org/abs/2612.29826)

**<font color=#1a73e8>作者：</font>** Mayank Gupta  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) have well-documented limitations in counting, often exhibiting inconsistency between their individual and collective count estimates. For instance, when presented with synthetic scenes composed of various types of objects, VLMs' stated total counts typically conflict with their respective count estimates for each object type. While some newer models are reportedly more coherent across multiple questions within a single conversation, this fix appears to be text-based. In such cases, the total count estimates simply align with the sum of the model's answers to previous questions, thereby shifting the accuracy of the total count estimate to match that of the component count estimates. To assess the causal nature of this alignment, we intervene by altering a model's recorded response to a counting question during conversation replay. The corruption propagates to subsequent responses to related questions in 15-97% of cases across the five open models tested, and impacts total count estimates 37-82% of the time. Conversely, the model never explicitly adopts the same value when the user asserts it while the model's original answer is still visible. Decreased reliance is observed when the corrupted turn is simply role-reversed. Reliance also grows where perception is weakest, and falls as the corruption grows larger. Altering the turn shifts answer probabilities even when the answer itself remains unchanged. This persists in real images, across sampled decoding, after numerous turns of the conversation, and even when instructed to disregard prior responses. This reliance emerges in state-of-the-art models when difficult counting tasks are presented. Model consistency is increasingly a property of the model's text rather than its perception, so it must be read jointly with accuracy. We release the stimuli, harnesses and raw outputs.

---


### 44. [Contrastive Robustness for Genome Language Models](https://arxiv.org/abs/2612.29828)

**<font color=#1a73e8>作者：</font>** Cheng-You Ho, Hriday Meka  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Genome language models (gLMs) like DNABERT-2 offer promising applications such as identifying whether a DNA sequence encodes an antibiotic-resistance protein. However, these models should be robust to nucleotide-level edits that leave the protein unchanged before they are safe for practical use. We use properties of the genetic code to construct synonymous, missense, nonsense, frameshift, and random variants of each gene. Fine-tuned DNABERT-2 reaches 97% accuracy on antibiotic-resistance gene classification. For both DNABERT-2 and Nucleotide Transformer v2, we find no statistically clear difference in flip rates between synonymous and missense edits of the same size. We contrastively fine-tune DNABERT-2 with synonymous positives and missense negatives and show that this roughly halves the synonymous flip rate. However, a DeepFool-inspired targeted search remains effective even after contrastive fine-tuning, and the edits it finds transfer to other models only weakly. Through ablation, we find that missense negatives substantially increase the gap between missense and synonymous flip rates. We also analyze sensitivity to nucleotide position within a codon and find that integrated gradients do not provide a useful explanation at that resolution. Our study builds on prior work on gLM robustness and shows both strengths and weaknesses of existing trustworthy-ML methods for gLMs.

---


### 45. [ForgeLM: a solver-grounded language model for steel frame design](https://arxiv.org/abs/2612.29850)

**<font color=#1a73e8>作者：</font>** Mingyu Li, Ruda Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Language-model design agents can return a structural design that fails the code check with no sign that it does. Borrowing the world-model idea from model-based reinforcement learning, we fine-tune an 8B language model on finite-element results to predict, before any analysis, whether a planar steel frame under one load combination passes the code check, which provisions it fails and which member governs. We test this checker in two roles on a benchmark of 479 problems over four design tasks, which will be released with the finite-element engine. As a reviewer of a general-purpose language model's designs, it raises the share delivered compliant on every task, by 12 to 28 percentage points. As the acceptance test of a search that removes steel without any solver result, it returns frames lighter than direct generation and nearer an optimiser reference weight, at some loss of compliance. The checker's predictions stay calibrated inside a measured range of the training distribution; beyond it, the checker still ranks designs but its predicted utilisations lose calibration. A learned code check can thus screen designs while they are formed, with the solver confirming the final design once.

---


### 46. [Physics Checks Expose, but Forced Repair Fabricates: Auditing LLM Extraction of Perovskite Solar Cell Data with a Deterministic Provenance Gate](https://arxiv.org/abs/2612.29853)

**<font color=#1a73e8>作者：</font>** Hong Cuong Nguyen, Dinh Long Do  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly used to build materials databases from the literature, often testing extracted records against physical rules and asking the model to repair failures. We tested this safeguard on 15,139 device records from 1,785 open-access perovskite solar cell articles. Deterministic rules flagged 462 records (3.05%). An inverse-probability-weighted audit of a stratified 100-paper gold set showed that 71.56% (95% CI 56.31-85.46%) of flagged records faithfully reproduce source-article inconsistencies, whereas 44.74% (33.41-56.30%) of unflagged records carry silent errors, mostly scope over-extractions invisible to single-record rules. Under forced repair, arm-blind dual adjudication classified 91.28% of GPT outputs (272/298) and 85.33% of Qwen outputs (128/150) as constraint-satisfying fabrication: values changed to pass the current-voltage identity while contradicting the source, even for mismatches of at most 2%. Adding only an abstention option left 17.11-40.27% fabrication; a provenance-grounded prompt that also forbids back-calculation lowered it to 0.00% and 0.67% (Holm-adjusted McNemar p = 7.91e-82 and 2.35e-38). A zero-token provenance gate removed the remaining case but recovered fewer injected errors (56% versus 100%), and a sign and unit normalizer before the gate restored 7.05% and 8.00% correct repairs without fabrication. Neither dropping nor repairing flagged records consistently changed gradient-boosted efficiency prediction (535 clean test devices; change in RMSE -0.085 to +0.206 percentage points); injected label noise degraded it consistently only when at least 25% of training targets were corrupted. Physics checks are useful provenance alarms, but they should trigger abstention, not repair.

---


### 47. [No Expert Left Behind: Calibrating MoE Quantization from the Router Itself](https://arxiv.org/abs/2612.29854)

**<font color=#1a73e8>作者：</font>** Houji Wen, Jiangyong Yu, Yuan Cheng 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Mixture-of-Experts (MoE) architectures are central to scaling large language models, and post-training quantization (PTQ) is essential for their deployment. Methods such as GPTQ rely on calibration data to estimate per-expert Hessians, but in MoE this calibration faces two problems specific to its routing mechanism. (1) \textbf{Expert starvation}: the Router distributes tokens unevenly, leaving many experts with too few calibration samples for a reliable Hessian. (2) \textbf{Corpus-biased calibration}: a single corpus covers only part of each expert's activation directions, leaving the model fragile under distribution shift. We propose \textbf{FEED}, a calibration algorithm that generates synthetic tokens directly from Router weights, addressing both problems without any external corpus. The key idea is that the difference vector $w_i - w_j$ between two expert weights is the normal of their decision boundary, giving a data-agnostic direction that the Router assigns to expert $i$. An RMSNorm correction then matches these vectors to the scale of real hidden states, turning them into drop-in calibration tokens. Experiments across Mixtral, GPT-OSS, Qwen2, and Qwen3 MoE models show that FEED consistently outperforms GPTQ and MoEQuant under W3 quantization, with the largest gains under out-of-distribution (C4) evaluation.

---


### 48. [Where Concepts Fire: Spatially Grounded Concept Bottleneck Models](https://arxiv.org/abs/2612.29859)

**<font color=#1a73e8>作者：</font>** Atharv Nair, Ge Yan, Tsui-Wei Weng  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Concept Bottleneck Models (CBMs) explain predictions through human-interpretable concepts, but typically do not reveal where these concepts appear in an image, making it difficult to verify the visual evidence behind concept prediction. To address this limitation, we introduce SpG-CBM, a spatially grounded CBM that jointly learns concept predictions and concept heatmaps using bounding box supervision from Grounding-DINO. SpG-CBM combines pooled heatmaps with global concept predictions for classification through a sparse linear layer. This design enables users to inspect the spatial evidence behind concept predictions and intervene on native concept heatmaps to correct model predictions. Across CUB, ImageNet and Places365, SpG-CBM achieves the best classification accuracy among CBMs, improving ANEC-5 over the strongest prior CBM by 0.51%, 1.11% and 3.97%. Against human-annotated parts, it raises pixel average precision (pxAP) by 23.57% on CUB-70 and 5.39% on PartImageNet++. Under VLM judges, its grounded concept precision exceeds the next-best method by 21.3% on CUB and 3.9% on ImageNet

---


### 49. [Thinking Fast When You Have No Time: Training Reasoning LLMs Under Time Constraints](https://arxiv.org/abs/2612.29871)

**<font color=#1a73e8>作者：</font>** Devesh Maheshwari, Nicholas E. Corrado, Josiah P. Hanna  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reasoning language models achieve strong accuracy by generating long chain-of-thought (CoT) traces, but these traces dominate inference cost. Prior work reduces this cost using explicit mechanisms such as length penalties, early-exit mechanisms, or distilled shorter traces that constrain output length. In this work, we hypothesize that shorter responses can emerge implicitly from the structure of the training environment by grouping multiple questions into a single prompt together under a shared response budget (measured in response tokens) without any explicit length-based objective. We test this hypothesis by post-training language models using reinforcement learning to solve multi-question quizzes. We construct GSM8K-Quiz, Math-Quiz, and SVAMP-Quiz by grouping questions from established datasets into five-question prompts. Crucially, the budget is not uniformly enforced for each question, so the policy is free to spend more reasoning on harder questions and less on easier ones without any explicit difficulty supervision. We train Qwen2.5-Math-1.5B-Instruct with proximal policy optimization (PPO), separately on GSM8K-Quiz and Math-Quiz. In quiz evaluation, under shared response budgets, the quiz-trained PPO policies use about 50% fewer tokens than the base instruct model on GSM8K-Quiz and 35% fewer on Math-Quiz, with comparable accuracy. In standard single-question evaluation, the efficiency gains persist: on the GSM8K test set, quiz-trained policies use 9-10% fewer tokens than PPO policies trained on single questions, again with comparable accuracy. Our results demonstrate that training in an environment with implicit time pressure can be sufficient to induce compute-efficient reasoning strategies. Code is available at this https URL.

---


### 50. [Orchelio: Priority-Aware, Prompt-Blind Routing across Local and Commercial LLMs](https://arxiv.org/abs/2612.29874)

**<font color=#1a73e8>作者：</font>** Fumiaki Kan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) vary widely in capability, cost, and latency, spanning local open-weight models and commercial APIs whose prices differ by two orders of magnitude. Frontier models earn their price on hard requests, but not every request is hard, so routing each request to a suitable model saves cost and time at little loss of accuracy. But existing routers optimise one trade-off, go stale as models change, split local from commercial models, or read the prompt. We present Orchelio, a router that matches each request to a model or combination of models across local and commercial LLMs under a user-set priority over quality, cost, and speed. Software on the user's machine classifies each request into a small set of categories and sends only a short feature record to a cloud service, which holds a centrally measured performance table and returns an execution plan to run locally with the user's own keys. Prompts and responses never reach the cloud. We test 30 open-weight and 10 commercial models on four benchmark families. Against always calling the most expensive commercial model, a balanced priority retains 95-98% of the accuracy at 2-20% of the cost on all four families, a saving of 80-98%; a priority on quality retains 99-102% of the accuracy at 71-83% of the cost on three of the four; and a priority on speed cuts response time to 42-56% on three families at 98-101% of the accuracy. On a 24 GB GPU, the balanced priority over the open-weight pool cut the measured GPU energy by 68% and the time by half against the best single model, at 87-97% of its accuracy. Such a coarse category loses little routing accuracy, and routing decisions hold across languages. Models change fast: two table rebuilds in a month each changed the best open-weight model in every category. Orchelio absorbs this by updating the table, not by retraining a router.

---


> [!TIP]
> 当前位于：**1-50**（第 1/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-249](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
