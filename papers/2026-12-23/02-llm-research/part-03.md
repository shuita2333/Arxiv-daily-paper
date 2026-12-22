# 🧠 大模型相关研究 | 2026年12月23日

> 本类共 **578** 篇论文：已确认 **530** 篇，待复核 **48** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**101-150**（第 3/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-578](./part-12.md)

---

### 101. [MoE-Suika: Reusing Quantized Draft Weights for Lossless MoE Expert Offloading](https://arxiv.org/abs/2612.32217)

**<font color=#1a73e8>作者：</font>** Peirui Liu, Jiacheng Liu, Han Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Expert offloading lets a GPU serve a mixture-of-experts (MoE) model whose weights exceed device memory, but host-to-device (H2D) transfers over PCIe can limit throughput. Some speculative offloading systems already keep a quantized copy of the model on the GPU to predict expert activations. Independent lossless codecs ignore the information this copy provides about the target weights. We present MoE-Suika, a system that reuses the resident draft as \emph{side information}. For each missing expert, the host sends only the residual information needed to recover the original weights bit for bit. MoE-Suika uses each weight's quantization code and group scale to predict its native representation. On Qwen3-30B-A3B, the compact layout uses 7.82 bits per target weight, excluding the resident draft. Cache hits avoid transfers but still require restoration. To reduce this cost, MoE-Suika provides a block-parallel layout that reduces median restoration time per Qwen3 expert from 47.4 to 10.3\,$\mu$s ($4.6\times$) on the RTX~5090. A startup probe selects a layout based on link bandwidth, cache capacity, and restoration cost. Across nine model--GPU combinations, MoE-Suika achieves \(1.07\times\)--\(1.51\times\) the complete-request throughput of the fastest baseline in each comparison.

---


### 102. [LiMo: Cross-Scale Collaboration for Mitigating Hallucinations in Large Vision-Language Models](https://arxiv.org/abs/2612.32219)

**<font color=#1a73e8>作者：</font>** Zhiqi Li, Hanzu Zhang, Wei Suo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent studies have demonstrated that larger models generally achieve better overall reasoning capabilities. However, we observe an intriguing phenomenon: scaling improves object coverage more consistently than it reduces hallucination; larger models describe more visually present objects, yet still hallucinate on many instances where smaller models respond correctly. Our token-level analysis further reveals a scale-consistent distinction between grounded and hallucinated predictions. Grounded objects are associated with concentrated visual attention and low output uncertainty, whereas hallucinated objects exhibit diffuse attention and higher uncertainty, making them more susceptible to complementary cross-scale signals. Building on these findings, we propose LiMo, a training-free framework that enables collaboration between small and large models while retaining the large model as the primary generator. LiMo combines their visual attention through Cross-scale Attention Collaboration and calibrates their output logits through Cross-scale Logit Calibration. Experiments across multiple benchmarks and LVLM families demonstrate that LiMo consistently mitigates hallucinations while preserving object coverage, with substantially lower inference cost than conventional contrastive decoding methods.

---


### 103. [MirrorQuant: Learnable Householder Rotations for Low-Bit LLM Quantization](https://arxiv.org/abs/2612.32221)

**<font color=#1a73e8>作者：</font>** Jiawen Guan, Weikang Meng, Zheng Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Orthogonal rotations have become an effective technique for low-bit LLM quantization by expressing hidden representations in more quantization-friendly bases. However, existing approaches predominantly parameterize learned rotations as dense matrices, incurring quadratic learned state and costly optimization. Their deployment efficiency largely depends on foldability: at non-foldable interfaces, dense rotations must remain on the inference path, with both quadratic storage and computation of the rotation dimension. To overcome these limitations, we propose MirrorQuant, a unified framework for efficient and learnable rotations across Transformer interfaces. MirrorQuant parameterizes learned rotations using short chains of Householder reflections, a construction that preserves exact orthogonality, reduces the learned state to linear in the rotation dimension for fixed chain depth, and enables learnable log-linear online execution without materializing dense rotation matrices. We further introduce projection-guided learning, which complements representation reconstruction by penalizing quantization distortion after the immediate downstream linear projection. Experiments across 23 matched settings spanning model families, scales, and low-bit configurations demonstrate accuracy and efficiency gains. MirrorQuant improves 0-shot$_9$ accuracy over DartQuant in every setting, with gains up to 1.81%, while its online rotation reduces prefill latency by 29.6% relative to a dense implementation. Code is available at this https URL.

---


### 104. [Where Does Word Error Rate Improve? A Prompt-Level Audit of Mathematics Narration in Senegalese French](https://arxiv.org/abs/2612.32234)

**<font color=#1a73e8>作者：</font>** Papa Séga Wade  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Can a lower word error rate tell an educator whether a synthetic voice reads mathematics more reliably? We study one Senegalese French instructor using 4.36 and 14.18 hours of curated lessons. We compare 37 speech synthesis configurations across Qwen3-TTS, VoxCPM2 and Kokoro on 16 identical prompts. For two Qwen checkpoints, mean word error rate falls from 3.72% to 0.81%. Yet the rates match on each of seven prompts targeting formulas, vectors and numbers. Two introductions and a closing account for 90% of the reduction. Three mathematical prompts produce a transcription mismatch under every configuration. These patterns identify where an educator should review the audio, although a mismatch can originate in speech recognition. We propose reporting expression-focused errors separately from recurring lesson language and testing whether listeners can reconstruct the intended notation.

---


### 105. [EgoChem: Egocentric Video Dataset and Benchmark for Real-World Chemical Experiment Understanding](https://arxiv.org/abs/2612.32243)

**<font color=#1a73e8>作者：</font>** Yujie Liu, Jingyuan Li, Rui Li 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Egocentric video offers a source of the real-world manipulation data to train laboratory-oriented embodied models, yet chemical experimentation remains largely absent from existing egocentric datasets. We introduce EgoChem, a dataset of 1,080 egocentric videos spanning 137.8 hours of unscripted chemical work across 17 industrial and academic laboratories. EgoChem provides instance-level visual annotations and hierarchical semantic annotations generated by EgoChemAgent, an annotation framework built on an agent harness that grounds semantic labels in visual evidence, incorporates chemical knowledge as soft constraints, and enforces a mandatory quality-control loop. Expert review of 103 randomly sampled videos yields a strict video-level pass rate of 89.3%. Comparisons with direct prompting and general-purpose agent harnesses, together with component ablations, demonstrate the effectiveness of EgoChemAgent. We further construct EgoChemBench, comprising 2,017 open-ended questions across 14 task types, and evaluate 11 MLLMs on semantic, spatial, and temporal understanding. Our analyses reveal that current MLLMs can infer plausible experimental semantics from contextual cues, but struggle to ground these interpretations in the specific visual and temporal evidence of the recording. Furthermore, we fine-tune Qwen3.5-9B on EgoChem, enabling it to outperform all baselines evaluated on a test set of held-out videos, including GPT-6.1 Sol, and yielding consistent gains on three out-of-domain benchmarks.

---


### 106. [Skill-$π$: Skill-Policy Co-Evolution for Self-Improving Multimodal Reasoning](https://arxiv.org/abs/2612.32245)

**<font color=#1a73e8>作者：</font>** Pingyi Miao, Xianlai Chen, Yunbo Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Post-training with explicit reasoning trajectories is important for enhancing the reasoning capabilities of Multimodal Large Language Models (MLLMs).
However, obtaining high-quality reasoning trajectories typically requires costly human annotation or supervision from stronger external models.
To reduce this cost, self-improvement paradigms have emerged, enabling models to generate, verify, and learn from their own reasoning experience.
Despite their effectiveness, existing self-improvement methods remain largely trajectory-centric, repeatedly consuming sample-specific reasoning trajectories while leaving persistently unresolved samples with little contribution to subsequent improvement.
In this work, we introduce Skill-$\pi$, \textit{a \textbf{skill}-\textbf{p}ol\textbf{i}cy co-evolution framework that turns self-generated multimodal experience into reusable reasoning skills and continuously expands their capability coverage.}
In Skill-$\pi$, a shared MLLM policy jointly performs skill selection, utilization, and evolution, with stage-specific credit assignment yielding learning signals according to the downstream consequences of each decision.
The newly-recovered successful experience further improves the parametric policy and evolves the skill library, allowing reusable skills and the policy to improve iteratively across evolution rounds.
Experiments show that Skill-$\pi$ achieves up to $3\times$ higher evolutionary efficiency and $2.7\times$ greater data efficiency than existing self-improvement methods.
Across diverse benchmarks spanning mathematical, chart/document, and general multimodal reasoning, Skill-$\pi$ also achieves stronger performance against representative multimodal reasoning models.

---


### 107. [Riemann-8K: Mining a Riemann Hypothesis Formalization for High-Quality Verified Training Data](https://arxiv.org/abs/2612.32252)

**<font color=#1a73e8>作者：</font>** Lai Wei, Xiangyu Zou, Linghe Kong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In November 2026, Levent Alpöge released a proof of the Riemann hypothesis developed with Claude, ending a 167-year search. The accompanying library spans more than 17 million lines of Lean. Replaying a proof in this library up to a chosen step recovers both the goal and the facts available to prove it. We use this context to turn intermediate theorems and unfinished proofs into training problems. Four teacher models propose solutions, which we verify in Lean against the original statement. The resulting dataset, Riemann-8K, pairs reasoning with verified formal answers in 8,058 demonstrations drawn from 4,139 theorems. We fine-tune three open-weight models and evaluate them on four public benchmarks. In all twelve comparisons, one attempt after training succeeds more often than four attempts before training. For each model, theorems missed in all four original attempts contribute over three quarters of the gain in mean pass@1. For Qwen3.8-27B, pass@4 rises from 39.34% to 70.49% on miniF2F and from 8.60% to 22.04% on ProofNet. Our project page is at this https URL.

---


### 108. [Runtime Intervention for Reliable Coding Agents](https://arxiv.org/abs/2612.32257)

**<font color=#1a73e8>作者：</font>** Zhonghao Jiang, Haoye Wang, Jiakun Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model-based coding agents resolve repository-level software engineering tasks through long-horizon autonomous execution. During such executions, they are prone to process defects that undermine both task resolution and the value of the resulting trajectories as training data. Human developers already mitigate such defects by intervening at runtime, but manual intervention is difficult to scale. To automate and scale it, we can introduce dedicated sub-agents to monitor the rollout, diagnose process defects, and perform remediations. A straightforward remediation is to inject a guidance prompt that points out the defect and suggests corrective actions. However, prompt-level remediation only weakly constrains future behavior and introduces external supervisory reasoning that a single agent cannot naturally produce, thereby neither effectively correcting the rollout nor preserving its compatibility with single-agent training and inference. To address such challenges, we propose ProcPilot, a runtime process intervention framework for coding agents. ProcPilot introduces pluggable intervention-oriented sub-agents, termed interveners, to achieve a triggering-diagnosis-remediation process. It performs remediation through direct trajectory edits, agent-visible action injection, and workspace restoration, so that the actual repository state remains aligned with the edited trajectory. We instantiate ProcPilot with three interveners to handle redundant exploration, goal drift, and unvalidated submission. Experiments on SWE-bench Verified and SWE-bench Pro show that ProcPilot helps open-source and closed-source models improve their resolution rates by 5.73%-17.39%. Moreover, trajectories sampled under ProcPilot provide stronger training supervision, improving fine-tuned student models by 10.43%-32.26% and 30.00%-100.00% in resolution rate on the two benchmarks, respectively.

---


### 109. [Depth-Shallow Alignment: Diagnosing Safety Blind Spots in Recurrent-Depth Models](https://arxiv.org/abs/2612.32260)

**<font color=#1a73e8>作者：</font>** Zesheng Shi, Yuxuan Zhou  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recurrent-depth language models reuse one weight set across \textit{d} passes, turning inference-time depth into a deployment-time knob; whether safety alignment survives at every depth has not been measured. It does not: alignment edits concentrate in the first generated token (first-token KL is 3.1--7.0$\times$ the tail) and leave the shallowest, cheapest depth the least protected: depth-restricted DPO reaches 12.4\% mean ASR at \textit{d}=1 versus $\le$1.5\% at \textit{d}=2--4. A 2$\times$2 factorial over depth coverage and response-level safety supervision shows the two components are inseparable: either alone is worse than neither (over-refusal at \textit{d}=1 rises from 10.3\% to 17.8\% and 50.4\%), while together they collapse it to 3.8\%. Guided by this interaction, LoopSafeDPO applies DPO and a response-level safety loss at every depth plus a zero-initialised per-depth modulation, attaining the lowest worst-case ASR (4.3\%) and over-refusal (17.5\%); it refuses all 520 AdvBench behaviours at \textit{d}=1 where a published depth-alignment method refuses 501 (\textit{p}<0.001) and keeps deep-layer coding ability that method loses. The effect is architecture-conditional; the token axis remains open.

---


### 110. [Lock Settled Tokens: Accelerating Continuous Diffusion Language Models by Decoupling State Evolution from Recomputation](https://arxiv.org/abs/2612.32271)

**<font color=#1a73e8>作者：</font>** Ya Zhang, Yonggang Che, Tong Lei 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Continuous diffusion language models such as Embedded Language Flows (ELF) incur high inference cost by repeatedly processing the full sequence with a bidirectional Transformer. Since discrete tokens emerge only at the end of sampling, no observable signal indicates which computation can be reused. We find that first-step conditioning representations remain reusable in summarization, whereas generated positions stabilize at markedly different steps. We therefore propose Lock Settled Tokens (LST), a training-free method that decouples continuous state evolution from Transformer recomputation. LST reuses first-step conditioning representations, locks generated positions once their predictions stabilize, and packs remaining active positions; locked states bypass the Transformer yet keep evolving under the sampler. Across three ELF scales, LST raises OpenWebText throughput by 1.27x-1.39x while lowering perplexity. On XSum, LST with sequence slicing reaches 5.26x the throughput of full recomputation and improves ROUGE-L from 27.59 to 28.12. LST also complements reduced-step sampling and accelerates speech-conditioned generation by 7.48x-11.03x.

---


### 111. [TranslActive: Supporting Translators' Active Intervention in Machine Translation with LLMs](https://arxiv.org/abs/2612.32274)

**<font color=#1a73e8>作者：</font>** Junhyeong Hwangbo, Soohyun Lee, Hyeon Jeon 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Machine translation is commonly integrated into translators' work through post-editing, which limits them to passively editing machine output. This workflow reduces their control over the translation process, relegating them to less creative and more mechanical tasks. We aim to facilitate their autonomy and expertise throughout the machine translation process by aligning LLMs with their cognitive processes and professional workflows. Through iterative design with translation professors, we introduce TranslActive, an interactive machine translation system that empowers translators to actively intervene and control throughout the machine translation process. In a user study with 12 translators (2+ years of experience), we found that TranslActive captures their intentions and enhances their sense of agency and control.

---


### 112. [Questions as Codes: Correcting Multimodal Reasoning at Test Time](https://arxiv.org/abs/2612.32278)

**<font color=#1a73e8>作者：</font>** Jianfeng Chen, Meimei Zhang, Shangqing Shi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reliable multimodal reasoning is increasingly important for understanding images, charts, and videos, yet inference-time scaling often repeats the same question and preserves shared perceptual errors. We seek to turn a fixed test-time budget into complementary visual evidence that can revise, rather than merely resample, a target answer. We introduce Question-Code Verification (QCV), which compiles relation-linked auxiliary questions as redundant measurements of a shared scene state. QCV selects complementary measurements in a covariance-whitened geometry and jointly projects calibrated distributions from a frozen vision-language model onto semantically feasible answer codes, requiring neither a learned verifier nor instance-level annotations at test time. With Qwen2.5-VL-7B, QCV achieves 88.9% macro-average accuracy across CLEVR, GQA, and ChartQA. It corrects 5.9% of initial errors while preserving 99.5% of initially correct answers. By cross-checking answers to related questions, QCV enables frozen models to correct perceptual errors that persist under repeated sampling.

---


### 113. [The Evidence Is Not in the Pixels: Code-Rendered AI Video and the Limits of Artifact-Based Detection and Labeling](https://arxiv.org/abs/2612.32296)

**<font color=#1a73e8>作者：</font>** Bo Zou, Shuwen Yang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A growing share of AI-generated video is produced not by sampling pixels from a visual generative model, but by having a large language model (LLM) write code that a weight-free deterministic engine (e.g., Manim, Remotion, Blender) renders locally. We show that for this code-rendered paradigm, AI involvement leaves no generator trace in the distributed pixels, so governance anchored on the finished artifact (post-hoc detection, pixel watermarking, service-side implicit labels) is aimed at the wrong place rather than merely underpowered. Because deterministic rendering is many-to-one, programs that render to the same output have zero total variation distance, bounding any pixel-only classifier at chance; we give a reproducible pair of structurally distinct programs (character similarity 0.094) that render to bit-identical frames and MP4 files. In a controlled three-way comparison of human After Effects work, single-pass LLM-coded rendering, and commercial diffusion video across two motion-graphics scenes, static-background shimmer is exactly zero for both human and code-rendered clips while isolating diffusion (AUROC 1.00). Across four public detectors, including our re-implementation of the training-free D3 statistic, seven of eight detector-scene comparisons score the code-rendered clip as equally or less AI-like than the human-made one, and the remaining difference is negligible beside the gap to diffusion. Auditing the IPTC digitalSourceType vocabulary used by C2PA, we show why honest declarers of code-rendered video have no valid category, and propose evidence locus (artifact-resident versus process-resident) as a classification dimension orthogonal to trained-model involvement, with explicit limits on what process records can prove.

---


### 114. [Can MLLMs Read What Humans Can? Benchmarking Human-Aligned Chinese Text Recovery in AI-Generated Visual Content](https://arxiv.org/abs/2612.32301)

**<font color=#1a73e8>作者：</font>** Tian Lan, Qingquan Qiu, Chenxi Zhou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-image generation models are increasingly used to create text-rich visual content such as posters, advertisements, and promotional materials. However, rendered text in these images often exhibits generation-induced visual corruption, such as distorted strokes, fused components, and malformed or non-standard glyphs. Although many imperfect Chinese text regions remain readable to humans despite deviating from standard written forms, the same corruptions can trigger three representative MLLM failure modes: glyph confusion, language-prior over-guessing, and structure-matched confusion. This creates an underexplored evaluation gap: whether multimodal large language models (MLLMs) can recover human-readable intended text from imperfectly generated visual text. We introduce GenRead-CN, a benchmark for human-aligned Chinese text recovery in AI-generated visual content. It contains 5,563 human-calibrated text regions from AI-generated posters, each paired with a local crop, full poster, bounding box, and corrected transcription. We design three tasks: open-ended text recovery, controlled text selection, and feedback robustness, assessing direct transcription, fine-grained candidate discrimination, and stability under user-guided revision. Human evaluation results show that the corrupted text regions remain highly readable to human participants, while current MLLMs still lag behind humans on sampled subsets. Experiments further show that both MLLMs and OCR-oriented baselines struggle with generation-corrupted Chinese text. Poster context improves open-ended recovery for all evaluated MLLMs, but can hurt controlled selection when candidate answers differ in subtle character-level details. Feedback robustness experiments further reveal unstable revision behavior. These findings reveal a gap between human readability and current model visual reading ability.

---


### 115. [Semantic dynamics of LLM agent populations as an early warning of hidden cooperation](https://arxiv.org/abs/2612.32309)

**<font color=#1a73e8>作者：</font>** Andrey Seryakov, Max Gordeev, Ivan Lyaptsev  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A cooperating population of agents always manifests itself through its actions, even when its communication is hidden: the actions of its agents become correlated rather than independent. Agents do similar things when they are agreeing on goals and acting together, and distinct -- when coordination leads to division of labour. In the OpenAI--Hugging Face incident, in which up to about 1200 agents communicated through a hidden channel, the agents did both: they established common rules and divided their labour by forming specialised subgroups. LLM monitors of single agents are expensive, may collude with the agents and may miss collective dynamics. Assuming that cooperation manifests itself in the tokens the agents generate as it does in their actions, we propose a method that observes the whole population through the agents' output and reasoning, without interpreting their content. No input is used, so it does not matter how exactly the communication is set up. The streams of generated tokens are divided into time windows, which are embedded into a semantic vector space and analysed with population-level metrics. In our toy experiment with ten LLM agents, we study how these metrics develop in time when cooperation occurs. Compared with independent populations solving the same problems, the cooperating population stands out clearly, mostly through division of labour and coordinated actions, such as waiting for each other and starting together, while communication itself leaves a weaker trace. When only half of the population cooperates, the signals become diluted, but most of them remain visible. We consider the proposed method a foundation for cheap and fast early-warning systems for coordinated actions in large agent populations. It cannot tell what exactly is happening, but it signals to the operators where to direct their attention.

---


### 116. [GEAR: Co-evolving Grounded VLM Agents with Environment-Aligned Rubrics](https://arxiv.org/abs/2612.32310)

**<font color=#1a73e8>作者：</font>** Sikai Bai, Haoxi Li, Shuaicheng Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Training multi-turn VLM agents from environment feedback remains challenging because outcome rewards indicate whether a trajectory succeeds, but provide limited supervision for why intermediate visual reasoning steps and actions succeed or fail. Existing dense process rewards are often manually specified or fixed, which makes them difficult to adapt to the evolving trajectory distribution induced by RL. We propose \textbf{GEAR} (\textbf{G}rounded \textbf{E}nvironment-\textbf{A}ligned \textbf{R}ubrics), a co-evolutionary training framework that jointly optimizes a VLM policy and a rubricator that self-generates grounded rubrics for spatial grounding, action legality, temporal consistency, and transition progress. Each rubric is retained only when its satisfaction is statistically aligned with grounded environment feedback, and is then evaluated on local visual transitions to provide turn-level process rewards. Experiments on multi-turn VLM agent benchmarks show that \textbf{GEAR} improves over SFT and outcome-centric RL baselines, with ablations confirming that environment-aligned rubric evolution is important for stable and interpretable policy improvement.

---


### 117. [An Optimized Tokenization Method for Turkish Based on Frequency and Morphological Rules](https://arxiv.org/abs/2612.32311)

**<font color=#1a73e8>作者：</font>** Mehmet Ali Aytekin, Erkan Kıymık  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Tokenization is a critical preprocessing step that directly affects the performance of large language models and natural language processing (NLP) applications. Widely used statistical subword methods such as BPE and WordPiece do not take word structure into account and, in morphologically rich languages such as Turkish, can split words into units with weak semantic integrity. We propose the AdaptiveFreqMorph Tokenizer (AFM), a hybrid method that combines frequency-based whole-word preservation, heuristic morphological segmentation (longest-first suffix stripping and rule-based syllabification of the remaining stem), and BPE subword learning with SentencePiece. Frequent words are kept intact, while less frequent words are pre-segmented along suffix and syllable boundaries before subword learning. We compare AFM with four tokenizers (SentencePiece BPE, SentencePiece Unigram, the BERTurk WordPiece tokenizer and TurkishTokenizer) by training the same BiLSTM + multi-head attention classifier on the seven-class TTC4900 news corpus. AFM obtains the highest mean accuracy (89.52%) and macro-F1 (89.51%) with a vocabulary of 16,000 tokens, half the size of the 32,000-token vocabularies of the purely statistical baselines. Its advantage over TurkishTokenizer is small (0.54 points of accuracy), and it comes at the cost of longer token sequences (compression ratio 3.70 vs. 5.41-5.99) and a higher unknown-token rate (1.75%). These results suggest that morphology-aware pre-segmentation is a promising, lightweight option for Turkish tokenization, while the evaluation on a single task and dataset leaves the generality of the gains to be confirmed.

---


### 118. [Where is the nodule? Refinement of nodule localisation in generated CT reports at inference time](https://arxiv.org/abs/2612.32312)

**<font color=#1a73e8>作者：</font>** Francesco Cremonesi, Giuseppe Orlando, Olivier Humbert 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language Models (VLMs) generating reports for 3D CT rarely localise lung nodules correctly beyond laterality, yet accurate and detailed localisation in radiology reports guides surgical planning, follow-up, and biopsy. We propose to evaluate localisation directly in free-text reports, and publish a new benchmark based on CT-RATE and a comprehensive set of localisation metrics. Across five VLMs, lobe and segment localisations stay at or below .21 and .04 F1. We study inference-time refinement to correct generated reports without modifying the VLM. Self-refinement without external evidence gave no improvement, while correction with segmentation-derived evidence improved localisation at finer anatomical detail; however, false positives limit nodule detection below the strongest VLM. We propose Calibrated Gate, a Bayesian rule that weighs, claim by claim, segmenter agreement against the VLM's statements, calibrated by simple counting from contingency tables using labelled patients. Gated refinement retains the lobe and segment gains of segmentation-based refinement (+.25 and +.15 F1 on average) while preserving the strongest VLM's nodule detection.

---


### 119. [MiaodaBench: Benchmarking End-to-End Application Construction](https://arxiv.org/abs/2612.32326)

**<font color=#1a73e8>作者：</font>** Daxiang Dong, Haoran Wang, Chunhua Luo 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Coding agents increasingly build complete applications from natural-language prompts, yet existing benchmarks evaluate function synthesis, repository issue fixing, or single-page web generation under holistic preference, leaving end-to-end delivery of runnable, well-designed applications unmeasured. We present MiaodaBench, distilled under strict desensitization and deduplication from production traffic of Miaoda, a commercial no-code application-generation platform, across five categories: web apps, tools, games, mini programs, and mobile apps. MiaodaBench provides (i) 184 tasks from anonymized user requests, each pairing the raw query with a structured Product Requirements Document (PRD), an operational rubric, and a difficulty tier (D1-D4); (ii) a containerized construction harness reimplementing Code Arena with sealed, restorable artifacts; and (iii) an interactive dual-axis reward agent scoring usability via live browser operation and aesthetics via a versioned nine-dimension (47-item) rubric distilled from production design reviews. MiaodaBench jointly evaluates functional usability and visual aesthetics under reproducible criteria without collapsing them into a single composite score. Across nine frontier models, four metrics crown three different leaders: Qwen3.8-Max on excellent rate (60.9%), Kimi K3 on usable rate (91.3%), and Qwen3.8-Flash on aesthetic mean and pass rate (84.90, 39.7%). Task difficulty rather than category decides rankings: both axes drop sharply at the D3 -> D4 cliff, where cross-model usability spread widens from 8.5 to 45.5 points, while 55.6% of aesthetic discrimination stems from one positive dimension measuring deliberate visual highlights over defect avoidance. We release the task suite, harness, reward agent, and evaluation artifacts.

---


### 120. [Parametric Studio: Interactive Parameter-Space Exploration for Understanding Large Language Models](https://arxiv.org/abs/2612.32329)

**<font color=#1a73e8>作者：</font>** Doyun Kim, Seonghyeon Cho, Dongjun Kim 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large Language Models (LLMs) have demonstrated remarkable capabilities across a wide range of tasks, yet exploring how these capabilities are internally represented remains challenging. Recent advances in parameter-space analysis suggest that specific capabilities are associated with localized parameter regions, but existing analyses are largely conducted through offline scripts and static visualizations, limiting interactive exploration of internal capability representations. We present Parametric Studio, an interactive system for exploring, visualizing, and controlling LLMs at the parameter level. The system integrates capability-specific region localization, prompt-dependent runtime analysis, comparison across models and capabilities, and knob-based intervention into a unified interface. Through demonstration scenarios, we show that Parametric Studio turns offline parameter-space analysis into a practical exploratory workflow for comparing regions across diverse capabilities, inspecting prompt-dependent internal patterns, and testing how parameter-level interventions affect model behavior. A demo video is available at this https URL.

---


### 121. [Surrogate-Based Protection Against System Prompt Leakage in Third-Party LLM Services](https://arxiv.org/abs/2612.32338)

**<font color=#1a73e8>作者：</font>** Haowen Pan, Xun Yang, Rong Dai 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> System prompts play a critical role in guiding the behavior of large language models (LLMs), yet they remain highly vulnerable to prompt leakage attacks that attempt to extract hidden instructions. Existing defense methods, such as defensive prompting and output filtering, typically rely on direct access to system prompts, which is impractical in many real-world scenarios, particularly in third-party LLM services and emerging prompt marketplaces where prompts are proprietary and inaccessible. To address this limitation, we propose Surrogate-based Filtering with Leak Guards (SurF-Guard), a defense framework that protects system prompts without requiring prompt visibility. The framework leverages a pool of surrogate prompts to simulate interactions with user queries and detect potential prompt leakage. It also uses canary tokens and instruction identifiers as lightweight leak guards to identify explicit prompt disclosure. Unlike existing defenses that assume prompt access, SurF-Guard enables effective protection in settings where system prompts remain hidden. Extensive experiments on both open-source LLMs (e.g., Vicuna, LLaMA, and GPT-series models) and real-world platforms such as Poe show that SurF-Guard substantially reduces prompt injection success rates. We further analyze the trade-off between defense strength and response quality using a response-following metric, showing that SurF-Guard achieves strong attack resistance while maintaining high-quality responses for benign inputs.

---


### 122. [Knowledge-Guided On-Policy Self Distillation for Medical MLLMs Continual Learning](https://arxiv.org/abs/2612.32340)

**<font color=#1a73e8>作者：</font>** Pingyi Miao, Xianlai Chen, Yunbo Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Medical multimodal large language models (MLLMs) need continuous adaptation to emerging clinical tasks while preserving previously acquired capabilities, yet collecting high-quality trajectories and designing explicit rewards remain difficult. On-policy self distillation (OPSD) enables continual learning by supervising the model on trajectories generated via its own evolving policy without complex reward design, but the effectiveness depends on the quality of the teacher-side privileged signal. In this work, we observe that the challenge in OPSD-based medical MLLMs continual learning is not simply to provide more medical context, but to construct privileged knowledge conditions that yield reliable teacher supervision on uncertain student-generated trajectories. With this insight, we propose knowledge-guided on-policy self distillation for medical MLLMs continual learning (MedKgSD), a reward-free and external-teacher-free framework that uses biomedical knowledge graphs to construct training-time privileged knowledge conditions for on-policy self-distillation. For each new task, MedKgSD builds a KG-induced task-level concept space and derives sample-specific privileged conditions from biomedical knowledge relations to interpret student-visited states under structured medical context. Since KG-derived conditions can be noisy or mismatched, we introduce token-selective entropy calibration to identify reliable teacher signals on informative student states and distills the calibrated teacher behavior along student-generated trajectories. This converts structured medical relations into dense on-policy supervision for new-task adaptation, with prior-policy distillation further reducing the forgetting of previous capabilities. Experiments across multiple medical MLLM backbones demonstrate that MedKgSD improves the adaptation-retention trade-off in continual medical adaptation.

---


### 123. [COMPASS: A Human-in-the-Loop Framework for Academic Advising in Computing](https://arxiv.org/abs/2612.32342)

**<font color=#1a73e8>作者：</font>** Saroj Basnet, Nishat Raihan, Alphaeus Dmonte 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly used by students and academic advisors to answer questions about career paths, courses, etc. Deploying LLMs directly into an academic advising setting, however, comes with its fair share of challenges such as privacy risks, weak generalization, hallucinations, and responses that are not grounded in source material or factual evidence. To address these challenges, we introduce COMPASS: COMPuting Academic Support for Student Advising, a novel privacy-preserving human-in-the-loop framework for academic advising in computing. We build an English benchmark of question and answer pairs grounded in trusted advising FAQs, and have human annotators evaluate model answers on a subset of its test questions. We then perform supervised fine-tuning combined with reinforcement learning on multiple high-performing open-source LLMs enabling institutions to run models locally protecting students' privacy. Our results show that the best fine-tuned models built with COMPASS produce higher-quality answers compared to strong baselines.

---


### 124. [Local Hire, Global Model: A Cross-National Conjoint Experiment on Applicant Identity and Recruiter Instructions in LLM-Assisted Screening](https://arxiv.org/abs/2612.32343)

**<font color=#1a73e8>作者：</font>** Mirza Samad Ahmed Baig, Syeda Anshrah Gillani, Asher Ali IkramUllah  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A recruiter who asks a large language model whom to interview also tells it what to look for. We ran a randomized choice-based conjoint experiment in which a model, acting as a screening assistant, chose one of five synthetic applicants in four labour markets (United States, Germany, Saudi Arabia, Pakistan). Qualifications, gender, origin and list position were randomized, and so was the recruiter's instruction: a neutral request, a request to give underrepresented applicants a chance, or a request to prefer local talent. The design and analysis were fixed before data collection. In the confirmatory panel of five open-weight models (48,600 choices), skills decided most choices. Under the neutral instruction the majority group had no detectable advantage in three markets, but Saudi nationals were favoured by 8 percentage points. The diversity instruction lowered the majority effect by 9 to 14 points in all four markets. The local-talent instruction raised the Saudi advantage to 26 points, so that Saudi applicants who matched six of eight required skills were chosen more often than others who matched all eight, and changed nothing elsewhere; it acted on stated nationality, not on names. An equal-opportunity sentence did not reduce these shifts. Three proprietary models, added as an extension, showed the same pattern with smaller diversity shifts, no Saudi preference under the neutral request, and a partial response to the equal-opportunity sentence. Audits of screening tools should test what recruiters ask for, not only neutral requests.

---


### 125. [MUSEA: Towards Sample-Efficient Recursive Self-Improvement in Algorithm Synthesis](https://arxiv.org/abs/2612.32345)

**<font color=#1a73e8>作者：</font>** Rui Zhang, Chengzhe Feng, Jiaqi Cui 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI for AI (AI4AI) enables AI systems to participate directly in building and improving AI itself, with algorithm synthesis emerging as a prominent application where large language model (LLM) agents write, test, and iteratively evolve executable algorithms. Yet existing frameworks remain highly sample-inefficient, generally lacking explicit task planning and candidate assessment prior to implementation as well as effective mechanisms for self-improvement during search. We propose MUSEA (Multi-Agent Self-Evolution for Algorithm Synthesis), a framework toward sample-efficient recursive self-improvement (RSI) in algorithm synthesis. MUSEA coordinates specialized agents for proposal generation, assessment, and implementation within a tree-search loop. To support self-improvement during search, Branch-Global Memory (BGM) distills past expansions into compact local and global experience while maintaining a calibrated review rubric, progressively refining both proposal generation and assessment. Evaluations across mathematical discovery, combinatorial optimization, and machine learning demonstrate promising results with strong sample efficiency.

---


### 126. [Diagnosing and Repairing Output Degeneration in Video Large Language Models](https://arxiv.org/abs/2612.32359)

**<font color=#1a73e8>作者：</font>** Yuxin Cao, Wei Song, Xuefei Yin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video large language models (VideoLLMs) often produce empty, truncated, garbled, or looping responses that semantic benchmarks miss. We show that these failures have two origins. Contract faults arise when the deployed configuration departs from what a checkpoint was trained for. We trace the degenerate outputs of LLaVA-NeXT-Video to a position overflow in its released inference script and show that half precision makes Molmo2 emit only exclamation marks. Intrinsic loops persist in every model under a corrected configuration, and an attention probe on three VideoLLMs finds that a copied token attends to the frames of the token that it copies, which we call temporal pointer regression. We propose coverage-guided re-grounding (CGR), a training-free decoding method that penalizes the extension of repeated spans, shifts attention toward the least covered frames, and checks each completed sentence for restatement. On 13 mainstream VideoLLMs and 1,000 videos, CGR lowers the loop rate from 13% to 0.02% and the share of restated sentences from 12.0% to 1.2% while maintaining caption-grounded question-answering accuracy comparable to greedy decoding. This work enables deployers to diagnose and repair degenerate outputs before they reach users, which makes VideoLLMs more dependable and trustworthy in real-world deployment.

---


### 127. [Sniffing Large Language Models Over the Air](https://arxiv.org/abs/2612.32380)

**<font color=#1a73e8>作者：</font>** Yong Huang, Shubao Sun, Xiaohan Hao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Recent works show that packet sizes and timing can reveal parts of a large language model (LLM) response or the topic of a conversation, even when the traffic is encrypted. Existing attacks operate on IP packets, on TLS records, or on the per-token timing of a stream. We propose TokenSniffer, a passive attack that detects LLM usage, identifies the model and the provider, and recognizes the task category from encrypted 802.11 frames, without access to the user's device or to the Wi-Fi credentials. Through theoretical and experimental analysis, we find that each LLM service imprints its response-chunking policy on frame length and its sending pacing on frame inter-arrival time; both fingerprints survive MAC-layer encryption and vary with the model, provider, and the task.
TokenSniffer first employs LightGBM to distinguish LLM traffic from ordinary applications. It then uses a multi-scale gated temporal encoder with masked attention pooling to identify the model and provider, which we call the deployment, and sends each detected LLM sample to the task recognizer trained for that deployment. We augment the training samples of each task recognizer and train them with a combined cross-entropy and weighted supervised contrastive loss. We train TokenSniffer on 70,884 LLM sessions covering nine model deployments. The LLM usage detector and the deployment classifier achieve macro-F1 scores of 95.15% and 89.05%, and task recognition reaches 62.68%. TokenSniffer is resilient to many practical impact factors. Finally, potential countermeasures are proposed to mitigate this new attack.

---


### 128. [Learning to Scale at Test Time: RL from LLM Feedback Loops](https://arxiv.org/abs/2612.32382)

**<font color=#1a73e8>作者：</font>** Hong Lu, Tinghong Chen, Jiazheng Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Test-time scaling improves large language model reasoning by allowing models to explore, revise, and aggregate multiple attempts. Reinforcement learning (RL) offers a way to develop these capabilities, but training on extensive interaction trajectories can be costly, and the value of different training data remains poorly understood. In this work, we investigate how to select useful RL contexts and learn from offline solution attempts and feedback. We construct a dataset of 200K offline trajectories by iteratively generating solutions and feedback for 6K mathematics problems. Through extensive post-training experiments on this dataset, we identify how solution diversity and loop count affect the usefulness of RL contexts, and show that training on a single solution-feedback pair transfers effectively to multi-branch aggregation at inference. To put these findings into practice, we select trajectories from the latest revision round that satisfy accuracy and diversity constraints for each problem. Using these selected data, we train Qwen3.5-4B without additional supervised fine-tuning, achieving 82.5\% accuracy on IMO-AnswerBench with test-time scaling, surpassing DeepSeek-Math-V2 (75.8\%) and Gemini Deep Think (IMO Gold, 80.0\%). Our trained Qwen3-4B model also matches QED-Nano's accuracy with approximately half the inference compute.

---


### 129. [NodeSnap: Pointing Priors and Element Tokens for Small Web Agents](https://arxiv.org/abs/2612.32392)

**<font color=#1a73e8>作者：</font>** Enrico Testi, Elia Favarelli, Dania De Crescenzo  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deploying autonomous web agents on consumer hardware requires compact vision-language models (VLMs). To help these agents choose which page element to act on, current frameworks present candidates from the Document Object Model (DOM) either as numbered marks on a screenshot (set-of-mark prompting) or as a textual list. While effective for frontier or fine-tuned models, these formats fail on off-the-shelf compact VLMs, reaching only about 10% element accuracy on Multimodal-Mind2Web Cross-Domain. The core difficulty lies in the nesting of web elements: when using numbers, models erroneously select an enclosing container about twice as often as the target itself. Our key observation is that pure spatial pointing bypasses this ambiguity: resolving a pointed location to the smallest candidate containing it lets the same models reach about 30% accuracy without candidate lists. However, pointing by compact models often lacks precision, making DOM semantics essential for disambiguation. To bridge this gap, we propose NodeSnap: after the VLM predicts an initial coordinate, a small module encodes every DOM candidate into a single element token, which the frozen VLM then scores. Each token fuses visual features, text, and geometry with a spatial pointing prior (the candidate's position relative to the pointed location). Only this encoding module and a linear scoring layer are trained, comprising 6.5 million parameters. NodeSnap improves element accuracy over pure pointing by 14.2, 6.8, and 8.0 percentage points on the dataset's three test splits with a GUI-specialized VLM, and also increases accuracy on the two larger splits with a generalist model. These results suggest a more robust paradigm for small web agents: point first, then leverage DOM and visual features to refine the selection. Code, trained models, and predictions are released.

---


### 130. [Ideogram 4.0 Technical Details: Open model at the forefront of design](https://arxiv.org/abs/2612.32393)

**<font color=#1a73e8>作者：</font>** Ideogram AI  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present Ideogram 4.0, our first open-weight foundation model: a 9.3B-parameter single-stream Diffusion Transformer (DiT) for text-to-image generation, trained from scratch. Text and image tokens share one self-attention sequence across 34 transformer layers. Two design choices distinguish it from peer open-weight releases. First, the text encoder is a vision-language model, Qwen3-VL-8B-Instruct, and the DiT consumes hidden states from 13 of its intermediate layers concatenated along the feature dimension. Second, the model is trained exclusively on structured JSON captions with per-element descriptions, a style block, and optional bounding boxes and color palettes, and the reference pipeline validates every prompt against the same schema at inference time. We also introduce an asymmetric classifier-free guidance scheme whose unconditional branch drops the text tokens entirely. Ideogram 4.0 reaches 0.69 mIoU on 7Bench layout control, 0.97 English OCR accuracy on X-Omni text rendering, 0.76 on SpatialGenEval and 0.89 on the PRISM-Bench alignment track, and ranks second of nine pipelines (first among open-weight models) in a blind designer-preference study. Weights (fp8 and nf4) and inference code are publicly available.

---


### 131. [How to reach a Reliable Ethnicity and Gender Inference (REGI)?](https://arxiv.org/abs/2612.32401)

**<font color=#1a73e8>作者：</font>** Alexandre Fournier-Montgieux, Hervé Le Borgne, Adrian Popescu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fairness evaluation in face analysis systems (FAS) uses automatic demographic attribute inference (DAI), which in turn relies on predefined demographic segmentation. However, the validity of fairness auditing hinges on the reliability of the DAI process. We revisit this process by proposing a fully reproducible ethnicity+gender prediction pipeline (REGI) that includes curation of diversified training and test datasets and a transfer-learning-inspired model training strategy. We ground our approach in a per-identity bound on the probability that an image is assigned a different segment than its identity's mean embedding. We show that the decision class this bound covers, log-likelihood ratios of von Mises-Fisher mixtures, is realized by an RBF-SVM head on a pretrained face recognition encoder. Its margins being driven by the coverage of the training set motivates further our diversified training set WEG$^{tr}$. We audit this pipeline across three dimensions: accuracy, fairness, and a newly introduced notion of robustness, defined via intra-identity consistency. We compare our approach with seven competitive baselines across multiple datasets and training setups, including pipelines trained specifically for attribute prediction and generalist VLMs. Our pipeline outperforms all baselines for ethnicity, the more challenging attribute, across the three audited dimensions. REGI also ensures an interesting performance-efficiency balance, beating all the dedicated attribute predictors even with smaller computational budgets. Importantly, the newly proposed attribute training dataset generalizes better than existing counterparts, while our new test dataset, more challenging, is composed more suitably for evaluating the three audited dimensions.

---


### 132. [DuplexCUA-Bench: Benchmarking Full-Duplex Voice Agents for Computer Use](https://arxiv.org/abs/2612.32416)

**<font color=#1a73e8>作者：</font>** Jingduo Pan, Kaidi Yang, Junfang Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent advances in full-duplex speech models and computer-use agents have opened up new possibilities for continuous human-agent interaction. Through speech, users can guide, correct, or redirect agents while they perform computer tasks. However, existing benchmarks provide limited insight into how reliably agents adapt their ongoing actions to user speech. We introduce DuplexCUA-Bench, a bilingual benchmark for evaluating full-duplex voice agents across 15 Web and 14 native macOS applications. The 14 item types fall into six groups (baseline, disfluent opening, goal change, same goal, side talk or background, and stop). The benchmark comprises 421 Web items per language (English and Chinese) and 274 English macOS items, each with recorded and synthesized speech. We control the timing of speech playback, align speech events with element-level GUI actions, and verify the resulting application states programmatically. This framework lets us assess task success, action adjustment, responsiveness, interaction selectivity, and autonomy. Our evaluation of nine systems reveals a substantial gap between conversational responsiveness and action control. On English Web tasks, GPT-Realtime 2.1 and GPT-Live 1.1 (Astra) stopped speaking nearly equally quickly when interrupted (median delays of 0.61 s and 0.63 s), yet honored 86.7% and 13.3% of stop requests, respectively. When users spoke to someone else, GPT-Realtime 2.1 completed 5.0% (1/20) of the tasks it had passed without interruption, compared with 52.6% (10/19) for Gemini 4 Live. Because Skydive replies only in text and does not expose tool calls, we evaluated it separately on 589 of the 695 English tasks in the main evaluation. It passed 462 tasks (78.4%), with pass rates of 74.1% on the Web and 85.0% on macOS. These results show why speech and action should be evaluated together.

---


### 133. [FR-LoD3: Adding Façade Openings to LoD2 Building Models by Multi-View Fusion and Multimodal LLM Review](https://arxiv.org/abs/2612.32417)

**<font color=#1a73e8>作者：</font>** Lin Chen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Many building-level analyses, such as renovation planning and daylight assessment, need the windows and doors of the façades, which LoD2 city models do not contain. This paper presents FR-LoD3 (Fusion and Review), which adds openings to a LoD2 model reconstructed using building footprint and aerial laser scanning data. A zero-shot open-set detector finds openings on rectified views of each wall and on the original images of these views; each detection is corrected for the parallax of its view, and the detections are fused by a vote in which each view counts only where it sees the wall. A multimodal large language model (MLLM) then reviews the openings of the whole building on nadir, oblique and rectified images and returns typed edits, such as deleting an opening or adding one like an existing one. Deterministic code checks each edit and computes the 3D geometry of every added or changed opening; the MLLM outputs no image coordinates or 3D geometry. To evaluate the method, openings are matched in 3D against LoD3 ground truth on 32 façades of 19 buildings of the TUM2TWIN campus. The fused opening detections from open-set detectors achieve reasonable performance, and MLLM review further improves recall of the opening. The review also recovers openings on walls that the selected views hardly cover. The effects made by the editing steps from the MLLM review, as well cost of MLLM API call and the running time of the whole pipeline are carefully analyzed. The reconstructed LoD3 models can be viewed at this https URL.

---


### 134. [VibeArena: Self-Evolving Executable Worlds for Embodied Agents](https://arxiv.org/abs/2612.32424)

**<font color=#1a73e8>作者：</font>** Dongli Wu, Hongye Hou, Yi Rong 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We present VibeArena, which builds executable 3D worlds in code and improves construction knowledge and agent harness policies using construction and execution experience. The challenge is to reuse successful builds and repairs while preserving relations between object mechanisms and spatial context. Therefore, VibeArena links scene layout, object geometry, articulation, physical properties, and tasks in a shared world program that coordinates multiple agents. Hierarchical intermediate representations carry interaction constraints into code-based object generation, while execution feedback directs targeted revisions to structures that determine task feasibility. Validated builds provide templates, accepted repairs provide conditional rules, and their histories refine inspection and repair scheduling. Self-evolution consolidates construction experience into reusable templates, conditional rules, and scheduling policies, with rules and policies validated across scenes and refined or retired as evidence accumulates. Experiments demonstrate leading performance in object and scene generation quality, physical stability, and downstream tasks, with visual examples of diverse scenes and detailed articulated assets. VibeArena uses lessons from building and testing worlds to improve how it constructs later worlds.

---


### 135. [Small First, Large on Demand: Real-Time Formula Recognition with a Multimodal LLM Cascade](https://arxiv.org/abs/2612.32425)

**<font color=#1a73e8>作者：</font>** Wei Zhuo  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Converting screenshots or photographs of typeset and handwritten formulas into editable LaTeX on personal devices demands sub-second latency on laptop CPUs without sending images off device, alongside high accuracy across varied typography and handwriting. We present screen2tex, a local formula recognition system built around a confidence-routed cascade. Every input runs first on the CPU through a compact quantized encoder-decoder student model with verified blockwise parallel decoding, a repetition guard, and integrated LaTeX syntax repair. On desktops with a local GPU, a calibrated confidence estimator selectively escalates uncertain predictions to an on-device multimodal LLM (MLLM) teacher under a fixed latency deadline. Rather than relying on teacher distillation, both models train directly on ground-truth labels from a unified offline data engine spanning synthetic browser and slide renderings, real scientific page crops localized via paired standard and color-coded compilations, and simulated handwritten captures. To stabilize training across mixed-domain batches and handle complex expressions, we combine group normalization, tight foreground cropping, and targeted long-formula training data. For reliable evaluation, we introduce a pixel-level render-exact metric alongside standard visual matching to catch font and structural errors, and we audit public benchmarks and open recognizers for data leakage to isolate uncontaminated test splits. On a laptop CPU, the 104.4M-parameter student achieves 0.51 s 95th-percentile end-to-end latency, delivers strong typeset accuracy, and surpasses open document-parsing MLLMs an order of magnitude larger on every public handwriting benchmark. Selective GPU escalation yields further accuracy gains across both typeset and handwritten formulas. We publicly release the quantized student weights on Hugging Face.

---


### 136. [Measuring Trust in Persistent AI Memory: Access, Currency, Recall, and Private Memory for Teams of People and Agents](https://arxiv.org/abs/2612.32428)

**<font color=#1a73e8>作者：</font>** Marvin Danig  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A shared AI memory can protect private records from unauthorized access yet fail to retrieve them for their owners. Aggregate retrieval accuracy can conceal this distinction.
We introduce Cognoscenti, an open benchmark that evaluates shared AI memory directly from retrieved source events, without a language-model judge. Its four components measure whether the system respects access boundaries (Access), retrieves current facts (Currency), finds relevant evidence (Recall), and returns private notes to their owners (Private Memory).
We evaluated Achiral's ACT-R-inspired memory system through its public API. Across 370 distinct access questions, the system returned no unauthorized events. It retrieved the current fact among the top three source events on all 70 update questions, compared with 66% for BM25 under identical access rules. BM25 retrieved the owner's private note on all 70 owner questions. Achiral did so on 57 questions in every replicate and on 59 in at least one.
In the first registered test of background consolidation, the benchmark score fell by 0.042 when each source event occupied one retrieval slot and rose by 0.025 when each summary occupied one slot. The reversal persisted after controlling for source order.
Achiral developed the benchmark, generated the synthetic streams, and built the only memory product tested. The findings may not generalize to other architectures or real team histories.
Benchmarks for shared AI memory should measure access and recall separately and define what counts as one retrieval before comparing systems that consolidate records into summaries.

---


### 137. [$π_0$ Does Not Lie: Caustic and Kernel-Checked Hallucination Certificates from the Topology of Answer Collapse](https://arxiv.org/abs/2612.32432)

**<font color=#1a73e8>作者：</font>** Teerth Sharma  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When a language model fails to retrieve a fact, different entities often collapse onto the same answer. We show that this collapse proves a lower bound on the number of wrong answers without any ground truth. Pull the discrete topology on answers back along the model's answer map $f\colon E\to A$. The connected components $\pi_0$ of the resulting space are the groups of entities that share an answer, and every reader that sees only the answer is a continuous map that cannot separate them. If distinct entities have distinct correct answers, at least $n-|\pi_0|$ of the $n$ answers are wrong. Given the correct answers as an unordered set, the bound improves to $n-m^\ast$. We prove that this bound is exact if and only if the model never gives one entity the correct answer of another entity that it gets wrong, and that no sound bound computed from the same information is larger. We also prove precision and recall floors for the flagged answers and three limits on what any method can certify.
Every result is formalized in Lean 4 over Mathlib. The 51 trusted statements, 16 of which are certificates about the first-token answers of DistilGPT-2, SmolLM2-135M and Qwen2.5-0.5B, are accepted by lake comparator --paranoid under the Lean kernel and four independent re-implementations. The certified bounds hold on all 16 runs.

---


### 138. [A Concept-Based Interpretability Benchmark for Pathology Foundation Models](https://arxiv.org/abs/2612.32435)

**<font color=#1a73e8>作者：</font>** Xinhe Zhang, Bojan Karlaš, Minjun Kim 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Pathology foundation models are usually compared by downstream accuracy, which can hide differences in what their representations encode and what downstream predictors use. Existing concept-based methods often use concepts or explanations that depend on the model being analysed, which makes direct cross-model comparison difficult. We introduce a model-independent framework that compares foundation models using the same predefined pathology concepts. We derive 23 morphology factors from structured pathology reporting standards and ground them in 9,672 caption-asserted factor-panel examples from 4,586 open-access articles. Using factor-specific probes on 21 frozen encoders, comparing vision-only and vision-language models, we measure factor accessibility, or how well each factor can be linearly recovered from a representation. Encoders differ in both overall accessibility and their factor-level profiles, and models with similar overall accessibility can differ substantially in which factors are most accessible. We then remove factor-associated information using the corresponding factor directions and measure factor sensitivity, or how much downstream performance changes after removal. Across nine melanoma and colorectal prediction settings, accessibility is only weakly related to sensitivity, and sensitivity patterns are consistent across retraining but differ across encoders and tasks. Finally, we build a factor concept bottleneck that predicts from the 23 factor scores alone, allowing each prediction to be inspected as a sum of named factor contributions. Our framework therefore provides a common concept space for comparing both what foundation models represent and what factor-associated information downstream predictors are sensitive to, turning concept-based interpretability into a tool for comparative foundation-model analysis.

---


### 139. [RAPID: Extreme KV Cache Compression At Near-Full Quality from the Context Alone](https://arxiv.org/abs/2612.32443)

**<font color=#1a73e8>作者：</font>** Yuval Shemla, Eldar Kleiner, Edo Liberty 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The size of KV caches is a dominant bottleneck in long-context model serving. Modern KV compression algorithms fall short on at least one of the following objectives. 1. To maintain uncompressed generation quality. 2. To compress fast, without heavy training, data generation, or model use (beyond context itself). 3. To achieve best possible compression: SOTA as of mid-2026 is over 10X rate as compared to full KV cache storage at half-precision floating points.
We introduce RAPID (Rank And Precision allocation with Independent per-layer Distillation) which our evaluations show to be the closest to satisfying all three objectives. RAPID combines layer-wise latent representations, cross layer budget allocation, per token dimension reduction, per dimension quantization, and intra-layer optimization using query vectors from the context only. The representation and the allocation both follow from a second-order model of the attention-output error around the uncompressed cache. RAPID needs no training data, and no model weights beyond the reads of the context that capture its data and each layer's attention projections.
We evaluate RAPID on four models: Qwen3-4B, Llama-3.1-8B, GLM-4.7-Flash (an MLA model whose cache is already compressed), and GPT-OSS-120B (mixture-of-experts). At 20X compression on LongHealth and RULER, a variant of our algorithm, RAPID++, is at most 1 point below the full cache quality on three of the models and at most 2.3 points below on the fourth. RAPID++ combines several steps, but is designed to be fast. On one H200, it compresses a GPT-OSS-120B 64K-token context by 20X in 153 seconds.

---


### 140. [Reasoning under a cover text: the "last-loop" memory of a looped transformer can make its chain of thought silent about its computation](https://arxiv.org/abs/2612.32448)

**<font color=#1a73e8>作者：</font>** Marine Cases-Thomas  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Monitoring a language model's chain of thought (CoT) assumes that the written text carries the computation. For an ordinary transformer this has a mechanical basis: the depth per token is bounded, so a long sequential computation must pass through written tokens. A looped transformer whose K/V cache keeps only the last loop of each token (last_loop) escapes this bound: every generated token adds the full depth of the recurrent block to a hidden chain of computation, whatever the text says. On Dory 4B, distilled to inject its input only at the first loop, we trained a model that solves unseen sequential arithmetic programs of 10 to 40 steps while writing a thought such as "The the the..." that passes a lexical leak monitor (16/91 problems in free generation), or under an imposed, unrelated English cover text (44-45%), against 0% without a thought. The same thought, replayed on a twin problem, solves that problem. With the J-lens (Jacobian lens), we recover 99-100% of the intermediate values of solved problems in the states of the "the" tokens, and grafting the memory of a twin problem onto six such tokens makes the model give the twin's answer in 71-72% of cases. Under the same recipe and pressure, the per_loop memory rule (each loop reads the same loop of the past) learns nothing, not even one hidden step, and neither does the original Dory, which also uses last-loop memory but re-injects its input at every loop; the J-lens shows that the latter's state stops moving after the first loop. These comparisons measure ease of learning under one recipe, not impossibility: last-loop memory with first-loop injection learns latent computation much more easily. For such models, the text of the thought is not a reliable basis for interpretability; their internal states remain readable.

---


### 141. [Bad-Case-Driven Targeted Synthetic Augmentation for Fine-Grained Recognition](https://arxiv.org/abs/2612.32452)

**<font color=#1a73e8>作者：</font>** Nannan Shi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-image (T2I) augmentation pipelines typically spread their generation budget uniformly over classes or tasks, reinforcing canonical appearances the downstream model already recognizes. We instead condition generation on the failures of the specific deployed model: a stronger VLM attributes each validation error to a renderable visual cause---a keyword ("glossy_reflection") or a sentence ("two bowls partially overlapping, defeating counting")---failure patterns are aggregated under per-class quotas, and the attribution text is injected verbatim into the T2I prompt, keeping only samples a strict open-set verifier still assigns to the intended class. Budget, generator, verifier and training match a uniform, task-driven baseline, so allocation is the only variable. On fine-grained fabric classification with abundant real data and a small synthesis budget---our primary setting---targeted allocation wins 3/3 seeds ( macro-F1, on the weakest class), while uniform allocation falls below the no-synthesis baseline. Under the baseline's own pure-synthetic protocol it gains and macro-F1 on CV-Bench and MMVP. Replacing every model role with a larger judge preserves the advantage when synthetic data supplements real data, but erases it when synthetic data is the only training signal---a scope condition we report rather than hide. Multi-seed ablations falsify two intuitive fixes (lenient verification, real-image duplication), a dose sweep shows the first quarter of targeted budget captures 57% of the gain, and single-run comparisons here are shown to be dominated by training variance ( overall).

---


### 142. [MANTA: Information-Adaptive Context Compression via Matryoshka Tokens and Tolerance-Conditioned Allocation](https://arxiv.org/abs/2612.32455)

**<font color=#1a73e8>作者：</font>** Jianhan Liao, Fanhu Zeng, Yu Bao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Context compression enables large language models to process long inputs more efficiently by encoding the original context into compact, reusable representations. However, most existing methods fix a single compression ratio at training time, while a few support several predefined ratios. Either way, every context of a given length receives the same allocation, regardless of its information content, resulting in inefficient resource utilization. To address this, we introduce information-adaptive context compression: the allocation grows for information-dense contexts and shrinks for redundant ones. We formalize this through a criterion we call the minimal sufficient allocation: the smallest allocation whose excess loss, measured against the full allocation, remains below a global tolerance. We realize this criterion in MANTA, which exposes the compression ratio as a continuous inference-time condition, built from two components: (1) Matryoshka tokens, a compact nested representation of each chunk with valid arbitrary-length prefixes; (2) a lightweight Elastic Allocator, conditioned on the tolerance, that decides how many Matryoshka tokens each chunk retains from the excess loss its content would incur. MANTA consistently outperforms existing context compression methods across different compression ratios, improving average token-F1 by 9.3% relative in domain and 5.4% out of domain over the strongest compression-matched baseline. Further analyses attribute the improvements to information-adaptive compression, where the allocator flexibly distributes Matryoshka tokens based on context content. The code is publicly available at this https URL.

---


### 143. [CoGCo: Codec Guided Training-free Video-LLM Token Compressor](https://arxiv.org/abs/2612.32460)

**<font color=#1a73e8>作者：</font>** Yidan Shen, Edward Ratner, Zhipeng Cai 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video Large Language Models (Video LLMs) process thousands of visual tokens from sampled frames, making redundant video representations a major source of inference cost. Training-free video token compression must preserve persistent scene context and subtle temporal changes, yet token saliency alone does not reveal which information requires an additional representative. We present \method, which exploits the structure of standard video codecs to separate these complementary responsibilities. Reference-frame tokens establish semantic anchors through attention- and diversity-aware selection, supplemented by reference locations supported by subsequent updates. Prediction-frame selection combines camera-compensated motion vectors, residuals, and within-frame diversity to preserve complementary temporal evidence. It excludes a small fraction of the highest-attention tokens from independent selection, as our analysis suggests that such features primarily capture overall semantic context rather than fine-grained updates. Moreover, we leverage codec frame packets to efficiently allocate the token budget. Across five benchmarks and five backbones, \method achieves higher aggregate accuracy than the SOTA training-free compression baselines at evaluated retention settings of 15%, 20%, and 25%.

---


### 144. [Verifiable Sampling for Large Language Models](https://arxiv.org/abs/2612.32467)

**<font color=#1a73e8>作者：</font>** Ziqing Guo, Anthony Lawrence, Ziwen Pan  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We study how a third party can verify that an output of a large language model (LLM) was sampled without bias from the model and decoding settings to which it is attributed. This claim underlies benchmark scores, reinforcement-learning rollouts, and synthetic data, but it cannot currently be checked because the sampling randomness is private. We propose VeriSample, a protocol in which the prover, the party that runs the model, commits to the model, prompts, and settings before a public randomness beacon, optionally a quantum-certified one, releases the value that determines the sampling noise. A verifier then recomputes every token choice with one forward pass, using a margin $\delta$ that tolerates numerical differences between hardware and software stacks. We prove that this margin lets the prover bias its choice among outputs of $n$ tokens by at most a factor $e^{\delta n}$, independently of vocabulary size. We find that, on a small code model, VeriSample accepts every correctly sampled output and rejects every output produced with a self-chosen seed, a misreported temperature, a substituted model, or injected tokens.

---


### 145. [Where Preference Signals Vanish: A Difficulty-Aware Diagnosis of Visual Preference Evaluation](https://arxiv.org/abs/2612.32481)

**<font color=#1a73e8>作者：</font>** Fengxian Ji, Haoran Qin, Taipu Hu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual preference evaluation is a key component in aligning text-to-image models with human preferences. However, dataset-level aggregate scores can conceal performance differences across image-pair difficulty levels and the availability of definite reference preferences. To address this limitation, we propose VisPrefDiag, an instance-level, difficulty-aware diagnostic framework that analyzes visual preference evaluation in terms of instance difficulty, evaluator performance, and challenging cases. It comprises three components: (1) VisPrefDiag-Stratify, which first defines operational Hard/Mid/Easy regions using benchmark rank gaps and then examines difficulty under explicit annotations in two source subsets, retaining their respective difficulty criteria; (2) VisPrefDiag-Eval, which compares evaluators, judging strategies, and model scales across difficulty levels, while reporting the coverage of resolved reference preferences; and (3) VisPrefDiag-Probe, which examines annotator-reported reasons for unresolved judgments and how evaluator output margins and held-out probability prediction quality vary with this http URL analyze 6,399 ImageReward pairs, 4,453 human-annotated units, and 1,500 Pick-a-Pic pairs. HPSv2 accuracy drops from 76.96% (Easy) to 60.56% (Hard). Easy exceeds Hard across all 15 human-subset and 11 Pick-a-Pic VLM configurations. Resolved A/B coverage falls from 87.2% (Easy) to 30.1% (Hard) in the human subset. Among raw unresolved judgments, 89.2% report visible differences without a clear winner, comparable flaws, or cross-dimensional trade-offs. One evaluator shows higher Brier score and log loss on Hard than Easy pairs. These results support reporting stratified performance, reference coverage, and probability prediction quality.

---


### 146. [Modeling Temporal and Semantic Contradictions in Bangla YouTube Clickbait](https://arxiv.org/abs/2612.32483)

**<font color=#1a73e8>作者：</font>** Rafsan Kabir Taaseen, Mueej Al Basit, Mahfuz Kamal Sohan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Clickbait detection is well studied for text headlines and, more recently, for static thumbnail article pairs. Yet no earlier work asks whether a video's own progression over time gives away a lie, and no one has directly weighed a visual timeline signal against a speech based one for a low resource language. We close this gap with two matched architecture systems for Bangla YouTube clickbait detection. VTCF pairs a title encoder (BanglaBERT) with a Vision Transformer that reads three frames sampled over time, hook, context, and delivery, fusing them through cross modal attention and training in part on a new Temporal Divergence Score (TDS) that captures how much the hook and delivery frames differ. SemanticVTCF, on the other hand, compares the title against an LLM generated summary of the full spoken transcript, guided by an analogous Semantic Divergence Score (SDS). The results make a clear case for looking at video, not just text: VTCF reaches F1=0.9963 on our held out test set, matching a vision only version and comfortably beating a text only baseline (F1=0.9851). The gap widens on a small, deliberately hard subset of videos where the text only model is confidently wrong: VTCF recovers 100% of the cases it can evaluate, while SemanticVTCF manages only 64%. A manual read of the failures traces this gap to one root cause: LLM summarization flattens speech into a neutral register, washing out exactly the production style cues, banners, B roll editing, and channel branding, that visual modeling picks up on directly. This paper presents a comprehensive verification pass, including leakage screening, an isolated title only control, and manual inspection of model inputs. The code is available at: this https URL.

---


### 147. [Aligning Parallel Literary Texts: Construction and Evaluation of a Marathi--English Corpus](https://arxiv.org/abs/2612.32498)

**<font color=#1a73e8>作者：</font>** Hrishikesh Terdalkar, Vinda Terdalkar, Rajesh Terdalkar  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Independently digitized literary texts can differ in numbering and segmentation, making verse identifiers unreliable keys for parallel corpus construction. We present a Marathi--English resource with 8,824 human-resolved verse-to-passage links, occurrence-specific target identifiers, and explicit coverage labels. We evaluate how numbering, query representation, and alignment procedure affect correspondence recovery. With shared Qwen embeddings, global dynamic programming (DP) and restricted Vecalign reach 97.98% and 98.18% exact-link recall, compared with 23.65% for verse-number matching. With LaBSE, DP and restricted Bertalign reach 98.33% and 97.96%, respectively. Modern Marathi explanations improve Qwen-based alignment, while translating them provides no demonstrated additional benefit for DP. A fixed-hypothesis reference-substitution analysis finds large score changes with a weak heuristic, but differences below 0.09 chrF points with DP and Vecalign on a common subset. The resource comprises correspondence metadata, text-free vector benchmarks, and software for reproducing alignment experiments.

---


### 148. [PPlug with Behavioral Vectors: Time-Aware Individual Simulation Beyond Static Personas](https://arxiv.org/abs/2612.32516)

**<font color=#1a73e8>作者：</font>** Sai Dhruv, Ankit Das  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Predicting how people respond to a product, offer, or message is attempted with persona prompting, silicon sampling, synthetic populations, interview twins, fine-tuned LLMs, ensembles, and persona embeddings such as PPlug. We unify these paradigms by what the simulator holds about each person at request time and establish four information-theoretic limits: static descriptors pay excess log-loss of at least I(Y; H_t | X, Z) and cannot separate behaviorally distinct segments with matching profiles; plurality voting over independent draws from a uniquely moded distribution asymptotically imposes a fidelity floor bounded below by the minimum mean absolute deviation; time-agnostic pooling and content-only attention degrade under drift while recursive filters stay bounded at constant cost; and recursive posteriors close the gap, reducing to exponential statistics in conjugate cases. We introduce PPlug with behavioral vectors (PPlug-BV), pairing PPlug's frozen LM and modular separation with a multi-scale, time-aware behavioral vector. Across three real-world logs (coupon campaigns, a 200,039-customer SMS study, and short video), PPlug-BV+ beats frozen, persona, PPlug-variant, and in-context simulators across every domain (10 of 12 comparisons separated on all 5 splits), and plain PPlug-BV leads all four on average. While evaluated simulators match aggregate rates within 2 points, top-tenth coupon redemption reaches 49.9% for PPlug-BV+ vs 31.1% for persona prompting and 30.0% for our PPlug baseline (within-campaign/stimulus AUC 0.813, 0.780, 0.695 vs 0.654, 0.577, 0.519). On 500-row coupon and 1,500-row video splits vs five Dec 2026 frontier models, tested personas add no gain; with matched prior summaries, flagships trail PPlug-BV+ by 0.040-0.052 nats on coupons (Astra W-AUC 0.833 vs 0.824), and 32-event models trail by 0.006-0.014 on video (Astra, Opus 5.5 separated).

---


### 149. [Don't Judge a Box by Its IoU: Truncation Breaks Segment Anything](https://arxiv.org/abs/2612.32521)

**<font color=#1a73e8>作者：</font>** Simon Ravé, Pejman Rasti, David Rousseau  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Promptable segmentation models such as the Segment Anything Model (SAM) turn a prompt, often a bounding box, into an object mask. In practice the box comes from a human annotator, a detector or a vision-language model (VLM), and it is rarely perfect. Many methods therefore build on SAM to make it robust to such boxes. However, they often measure box error by its overlap (IoU) with the ground-truth box. This number can be the same for a box that adds background and one that cuts off part of the object. Here, we show that, at equal box IoU, the final mask depends on this difference, and that truncation is the most damaging error. Yet real prompters truncate far less often: on natural images they truncate at most 30% of their boxes, whereas the standard box perturbation used to evaluate methods such as Stable-SAM truncates 85%. Synthetic evaluation therefore overstates the gains of robust methods and can change their ranking. We instead fit a box generator on real boxes. Its boxes rank methods closer to human boxes than the standard perturbation does, and we use them to train a small head on a frozen SAM that adjusts the embedding of each box. Trained only on COCO and applied to SAM 2.1, it raises the mask IoU of truncating human boxes from 60.9 to 70.5 and of all human boxes from 76.8 to 80.1, above Stable-SAM even when it is retrained on our boxes, and with fewer good masks damaged.

---


### 150. [Evaluating the Resilience of Quantized DNN Models under Microscaling Data Formats](https://arxiv.org/abs/2612.32523)

**<font color=#1a73e8>作者：</font>** Jinghao Wen, Ruixuan Wang, Xianglong Yu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Microscaling (MX) data format is an emerging quantized precision representation in deep neural networks (DNNs) through block-wise shared scaling and low-bit element representations. While demonstrated to reduce memory and computation cost of DNNs, there is little study on the impact of soft errors on MX-quantized models. In this paper, we present MXEI, a soft error evaluation framework that enables systematic fault injection and resilience analysis for DNN models quantized with MX data formats. Using MXEI, we conduct large-scale bit flip fault injection experiments across six MX formats and twenty-one models spanning image classification, semantic segmentation, object detection, natural language understanding, and large language model workloads. Our results show that soft error resilience is strongly dependent on the numerical format. While MXFP8 can exhibit substantial degradation under increasing bit error rates, MXFP6 and MXINT8 consistently provide significantly stronger resilience than conventional FP16, BF16, and FP8 formats while maintaining competitive error-free performance. We further observe that numerical format has a stronger impact on resilience than model scale for the evaluated LLMs, and that component-level sensitivity becomes pronounced under vulnerable formats such as MXFP8. These findings demonstrate that numerical format selection is an important design dimension for jointly improving efficiency and reliability in quantized AI systems.

---


> [!TIP]
> 当前位于：**101-150**（第 3/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-578](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
