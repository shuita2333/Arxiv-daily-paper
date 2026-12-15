# 🧠 大模型相关研究 | 2026年12月16日

> 本类共 **486** 篇论文：已确认 **455** 篇，待复核 **31** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**1-50**（第 1/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-486](./part-10.md)

---

### 1. [The Correlation Mirage: Benchmark Dependence Collapses for Top-Performing LLMs](https://arxiv.org/abs/2612.19047)

**<font color=#1a73e8>作者：</font>** Raj Firke, Rajeswari Kannan  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Standard approaches to benchmark redundancy rely on Spearman correlation, which implicitly treats dependence as uniform across the performance spectrum. Using copula-based dependence modeling on 4,497 models (779 deduplicated models; 714 unique base-model families) from the Open LLM Leaderboard v2, we show this assumption fails dramatically: benchmark pairs correlating at rho_S > 0.73 show near-zero or reversed ranking agreement among top-performing models, with conditional Spearman reductions of up to 97% findings that hold after cluster-robust inference at the base-model-family level (>=96% bootstrap stability for two of three headline pairs, Delta BIC CIs entirely above zero). The mechanism is non-Gaussian dependence structure: 47% of benchmark pairs follow copula families with zero asymptotic tail dependence despite strong bulk association (Delta BIC up to 585), confirmed by nonparametric validation requiring no parametric assumptions. We validate across BenchPress (316 benchmarks; signal strengthens with sample size) and kensho/WILD (27 benchmarks, 65 independent-organization models; 38% Frank prevalence), and demonstrate that no scalar dependence measure Spearman, distance correlation, or mutual information can detect the tail decomposition. In plain terms: a model ranked first on one benchmark but last on another is not unusual among frontier models precisely the ones practitioners are deploying.

---


### 2. [Is It Culture or Numbers? Disentangling Cultural Bias from Numerical Fragility in LLM Mathematical Reasoning](https://arxiv.org/abs/2612.19048)

**<font color=#1a73e8>作者：</font>** Kiran Pradeep, Aditya Tomar, Nihar Ranjan Sahoo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly evaluated not only for their mathematical reasoning ability but also for whether this ability generalizes equitably across cultural contexts. Recent studies have reported lower mathematical reasoning accuracy when standard benchmarks are culturally adapted to non-Western settings, interpreting this degradation as evidence of cultural bias in mathematical reasoning. However, cultural adaptation often modifies more than cultural semantics: replacing currencies, measurement units, and quantities can simultaneously introduce substantial numerical perturbations, making it difficult to determine whether performance degradation is caused by culture or by changes to the numerical structure of the problem. For every problem, we independently manipulate two dimensions: cultural entities, including names, foods, locations, currencies, and units, and numerical values resulting from metric and currency transformations. This produces three controlled variants in addition to the original benchmark: Culture-Only, Values-Only, and Full-Adaptation, enabling direct comparison of the effect of cultural semantics against that of numerical perturbation. Controlled scaling experiments reinforce the finding that reasoning accuracy deteriorates progressively as numerical magnitudes are increased, even when the linguistic and cultural content of the problems remains unchanged. Additional perturbation experiments further show that LLM performance can degrade under culturally neutral transformations, indicating that sensitivity to benchmark modification is not uniquely associated with non-Western entities.

---


### 3. [HOJO-ASR Technical Report](https://arxiv.org/abs/2612.19049)

**<font color=#1a73e8>作者：</font>** HojoAI Team  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multilingual and multi-dialect speech recognition in real-world scenarios remain challenging due to complex acoustic conditions, frequent code-switching, and non-standard pronunciation. We present Hojo-ASR, a family of speech recognition models comprising Hojo-ASR-V1 for English-centric scenarios and HojoASR-Multi-V1 for multilingual scenarios covering 10 foreign languages and 10 Chinese dialects. Built on the Qwen3-4B large language model, Hojo-ASR adopts a Speech-Encoder + Conformer-Adapter + LLM architecture that couples fine-grained acoustic feature extraction with long-range semantic modeling. We design a six-stage modular training pipeline and introduce Group Relative Policy Optimization (GRPO) based reinforcement learning for targeted post-training, which substantially improves robustness under noisy and conversational conditions and reduces average English word-error rate from 4.89 to 4.46. For multilingual training, we incorporate multi-objective optimization (MOO) to resolve cross-lingual gradient conflicts and mitigate performance trade-offs between languages. On the Open-ASR-Leaderboard, Hojo-ASR-V1 and Hojo-ASR-Multi-V1 achieves top-tier results for English and multilingual track respectively, outperforming strong open-source baselines such as Whisper and Qwen3-ASR-1.7B while remaining lightweight and deployment-friendly. Furthermore, we extend the model with streaming decoding, language/dialect identification, and punctuation prediction. Currently the non-streaming models have been open sourced, and the streaming models with language/dialect identification will also be released soon.

---


### 4. [Conceptualizing the Conditions for Generative AI to Learn Implicit Knowledge -- Using the Example of Vibe Coding and Debugging](https://arxiv.org/abs/2612.19055)

**<font color=#1a73e8>作者：</font>** Wolfgang Eppler, Clemens Ackerl, Reinhard Heil  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> In current debates on skill shortages, generative AI (genAI) is frequently positioned as a substitute for skilled labour. This view rests on the assumption that genAI can acquire not only explicit, codified knowledge of human workers but also the implicit knowledge embedded in their everyday work practices. However, from a practice-oriented Science and Technology Studies and Technology Assessment perspective, this assumption is problematic. Implicit knowledge is not stored as a transferable resource. It is generated through situated interactions with objects and feedback from the material and social world.
This paper examines the conditions under which genAI can process implicit knowledge, using vibe coding and debugging as a case study. Vibe coding is often presented as a paradigmatic application of genAI and is expected to replace programmers or fundamentally shift the focus of their work. If this expectation holds, it provides a benchmark for assessing substitution claims in other occupations. Conversely, difficulties in replacing programmers suggest even greater challenges for the application of genAI in less formalized forms of work.
Drawing on Nonaka and Takeuchi's SECI model of knowledge dimensions and Brandom's analytical pragmatism, this paper outlines five conditions for the successful explication and transfer of implicit knowledge. It argues that strong claims about labour substitution rest on a reductive understanding of knowledge and knowledge transfer. The analysis refutes far-reaching automation narratives and highlights the need for a more differentiated division of labour between humans and machines -- one that is only beginning to take shape.

---


### 5. [Tokenomics 1: The Arithmetic of Large Language Model Inference -- Roofline Limits, KV-Cache Economics, and What API Prices Reveal about Model Size](https://arxiv.org/abs/2612.19087)

**<font color=#1a73e8>作者：</font>** Rajat Sainju  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We derive, from first principles, the framework that sets the cost and speed of serving large language models, then invert it to ask what API prices reveal about closed-weight models. A roofline decomposition of decoding into weight fetch, KV-cache fetch, and arithmetic yields the latency and cost-per-token curves of every serving regime; a critical batch size of about 300 S for a mixture-of-experts model of sparsity S; a context length beyond which decoding cannot be compute-bound at any batch size; and a memory-capacity limit that often binds first. We treat tensor, expert, and pipeline parallelism, showing that the training pipeline bubble vanishes in steady-state decode but reappears as latency and required concurrency. From the roofline we derive a ceiling on KV-cache bytes per token, 2N_act/(L R), about 3.3 kB at 100B active parameters and 200K context, and show that five released full- or latent-attention models exceed their own ceilings at 128K context by 24-170x, while a hybrid linear-attention design comes within about 5x. Inverting the framework, direct conversion of price to parameter count errs by 2.5-12x on models with disclosed sizes; calibration against an open-weight anchor is more robust but remains an order-of-magnitude bracket. At prices current in November 2026 it gives about 70B (Claude Sonnet 5.5, GPT-6.1 Sol) to 350B (GPT-6 Astra) active parameters. We read cache-hit discounts, long-context surcharges, and fast-mode premiums through the same framework, show that tokens per second depends on batch size and context length, and argue that reasoning-effort controls allocate inference tokens rather than change architecture.

---


### 6. [Source inversion: finding sources through internal language-model representations](https://arxiv.org/abs/2612.19088)

**<font color=#1a73e8>作者：</font>** Zitao Song, Isaac Hubbard, Alaina Hogan 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When language models are used to predict continuations of a provided prompt, there is no natural mechanism to reference their training data directly in a response. Previous studies found that models are often capable of regenerating text from pre-training data almost verbatim when given a partial prompt, supporting the view that substantial source-specific information is retained in their weights. This finding correlates with a view of language models as building lossy compressions of their training data. We start with a simple question: if the weights encode information about training data, can we use them to identify sources? Concretely, we study how to use a model's internal representations or hidden states to recover training data sources associated with a model's response to a prompt. We investigate three transformer-based models. First, we use a simple, Llama-like model to explain our ideas. Then we scale up to OLMo-2, which is a family of open-weight models with full access to training data, along with GenSLMs (genome-scale language models) to show that this works beyond just language prediction. The key message is that the output from the transformer blocks, averaged over prompt tokens, is a useful signature for sources in pre-training data. Using these signatures, we demonstrate the ability to accurately identify source data associated with example prompts. In a benchmark of around 1M text documents, OLMo-2 7B places correct source documents among the first 10 candidates for 88.70\% of query passages. In a million-gene GenSLMs collection, a single averaged vector recovers the correct protein family for 97.3\% of query genes. Together, these results show that language models can supply compact, effective source indices from their own representations.

---


### 7. [Superposition and Dilution of Language-Model Watermarks under Multi-Teacher Distillation](https://arxiv.org/abs/2612.19098)

**<font color=#1a73e8>作者：</font>** Jiayu Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Providers watermark the outputs of large language models partly so that a model distilled from those outputs inherits a detectable trace. We ask what happens when a student is distilled from several watermarked teachers, each holding an independent secret key: do the watermarks superpose, and can each still be detected? We give a model in which the question has a sharp answer. Independent keys never interfere: in the student, teacher $i$'s signal is its single-teacher signal scaled by the weight $\alpha_i$ the student gives to teacher $i$. All $K$ watermarks therefore remain detectable, and the only cost is dilution, whose size depends on the watermark and on the student. (i) For red--green watermarks with bias $\delta$ and a common base model, a token-mixing student needs $\Theta(\log(1/\eta)/(\alpha_i^2\delta^2))$ tokens at false-positive rate $\eta$ and constant power; with $K$ equal teachers the cost is quadratic in $K$. (ii) For every watermark and every student in our class, $\Omega(\log(1/\eta)/(\alpha_i H))$ tokens are necessary, where $H$ is the per-token entropy; under token mixing, $\Omega(\log(1/\beta)/\alpha_i)$ are also necessary for miss rate $\beta$. (iii) When the per-token min-entropy is large, a distortion-free watermark (the Gumbel scheme) with a tail-count detector attains these bounds up to constants, so it dilutes linearly, not quadratically. (iv) A perfect student, which reproduces the mixture of the teachers' document distributions, does not superpose the watermarks but segregates them: each document carries one full-strength watermark, no detector finds teacher $i$ in a single document with probability much above $\alpha_i$, and the total cost is linear in $1/\alpha_i$ up to a logarithm. Thus $n$ student tokens can identify $\Theta(\sqrt{n})$ equally weighted red--green teachers under token mixing, up to logarithms, against nearly $n$ for Gumbel teachers.

---


### 8. [RuqLM: What Scales in a Small Arabic Language Model? Surface Form and Lexical Diversity Saturate, Entity Persistence Scales](https://arxiv.org/abs/2612.19103)

**<font color=#1a73e8>作者：</font>** Ruqiya Bin Safi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> TinyStories showed that English language models of a few million parameters generate fluent stories and, under GPT-4 grading, that local grammar plateaus earlier than narrative consistency. Whether that order holds in Arabic is less clear: clitic attachment, gender agreement, and positional orthography make even the surface string costly to form, while 1-5 LLM-judge rubrics hit a ceiling on short synthetic stories. We train five Arabic Transformer language models from scratch across a 40x parameter range (0.74M to 29.89M) on a fixed 76.8M-token budget (six epochs over 50,003 synthetic Modern Standard Arabic stories), retrain all five models from a second random seed, and compare against a token-level 5-gram baseline and a high-learning-rate 0.74M control. On 50 human-rated corpus stories, a 70B LLM judge assigns 5.00 +/- 0.00 on grammar and consistency ($\rho = 0.000$) while inflating creativity by +1.48 points. We therefore measure scaling directly with deterministic rules on two axes: surface form and lexical diversity (positional orthography, syntactically locked gender agreement, and length-invariant MATTR-50), and discourse entity persistence (whether named characters are sustained beyond one mention). Across both seeds, the two axes separate. MATTR-50 stays flat from 0.844 ([0.839, 0.848]) at 0.74M to 0.840 ([0.835, 0.845]) at 29.89M, and orthographic plus agreement errors stay below 0.05 per 100 words across the five ladder rungs (0.052 in the high-LR control; 0.001 in the 5-gram baseline). Entity tracking scales with capacity: single-mention abandoned characters fall from 58.3% (5-gram) and 30.9% at 0.74M (19.9% at lr = 2e-3) to 6.9% at 29.89M ($p = 0.0001$; second seed: 20.0% to 9.9%, $p = 0.0089$), with <0.1% verbatim 12-gram corpus overlap. At fixed data, added parameters buy long-range entity tracking, not broader vocabulary or cleaner local surface form.

---


### 9. [AgenticST: Rethinking Style Transfer with Multi-Agent Collaboration](https://arxiv.org/abs/2612.19124)

**<font color=#1a73e8>作者：</font>** Shiwen Wang, Xinzhe Wei, Yuxin Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Despite the remarkable progress in arbitrary image style transfer (AST), transferring high-level style attributes, such as compositional layout, decorative motifs, and overall mood and atmosphere, in artistic settings remains challenging. Inspired by the human painting process, we introduce AgenticST, a novel agentic framework targeting complex, professional-grade scenarios that recasts style transfer as a multi-stage, LLM-orchestrated workflow that analyzes, plans, executes, and critiques. Leveraging multi-modal large language models and dynamic multi-agent collaboration, AgenticST comprises: (1) a task-aware agent with extensible rule injection to accommodate user-specific constraints and a broader spectrum of stylistic objectives; (2) an orchestrator that tailors a Dynamic Multi-Agent Graph (DyMAG) to perform comprehensive case analysis, such as compositional analysis, ornament extraction, and semantic matching, constructing case-specific transfer plans; and (3) a closed-loop multi-agent mechanism for iterative execution and reflection. AgenticST achieves state-of-the-art performance on challenging cases, particularly in transferring high-level style attributes and enabling content-aware stylization.

---


### 10. [Image Detail Lets Models Read What a Table Would Say](https://arxiv.org/abs/2612.19129)

**<font color=#1a73e8>作者：</font>** Satwik Sai Prakash Sahoo, Bibhor Puhan, Shubhankar Mahanta  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A vision-language model can be presented with either a higher quality image or a reasoning prompt when answering a chart-related question. Both increase the computational cost of inference, so it is important to understand whether the reasoning can overcome any loss in detail. Usually a higher quality image will increase the number of visual tokens, and reasoning prompts change the input, so the two effects are mixed. We therefore use blurred images to keep the number of visual tokens constant, pair each reasoning procedure with its own prompt that generates no text and score every answer with the same yes/no scorer. On three open models (Qwen3-VL-8B, InternVL3.5-8B and Gemma 3 12B) and two chart benchmarks (PlotQA and ChartBench), detail was consistently beneficial. However, the benefit of reasoning differed depending on the model and type of question, with reasoning helping more on the sharper image for some types and on the blurrier one for others. The benefit of a higher quality image is that it allows the model to read the data, but this is mostly negated by including the true data table in the prompt. For example, Qwen3-VL's accuracy on PlotQA rose from 85.03% on the blurriest image to 87.37% on the sharpest with the table, compared to 77.41% to 87.24% without. With the table, step-by-step reasoning also no longer benefits from detail. On PlotQA, the table only works if it is included fully. If the table only includes the names or only the values then Qwen3-VL and InternVL still rely mostly on detail. This suggests that the benefit of a higher quality chart is that the model can read which number goes with which label rather than reasoning about the numbers.

---


### 11. [Watching More or Saying Less? Auditing a Counterfactual Reward for Video-Language RL](https://arxiv.org/abs/2612.19131)

**<font color=#1a73e8>作者：</font>** Md Khalequzzaman Sarker Likhon, Md Malek Sarker, Md Ahsan Habib Hridoy  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A video-language model trained with reinforcement learning can raise its reward without using the video. A natural remedy is to subtract what an answer would have scored anyway. We test one such reward, the F1 of a list of claims minus the mean F1 that the same claims get at random times, on another clip, and with the two players swapped. We train Qwen2.5-VL-3B on synthetic Overcooked games and test it on human games, with five seeds and plain F1 as the control. At first sight the reward works. The swapped-player score falls by 0.038 on human games (p=0.01 over seeds), while F1 does not differ significantly. However, the model also writes about one claim fewer per clip. When we cut both models to the same number of claims, between 47% and 72% of the fall disappears, and most of the precision gain is explained by leaving out unreliable types of claim. A smaller difference remains on human games, but on the pilot games a test over seeds no longer distinguishes it from zero. Confidence intervals over test games also suggested a higher reward, which a test over training seeds does not support. On Charades-STA, the analogous reward shows no benefit over plain IoU in three seeds. We recommend matching the amount of output before reading a lower shortcut score as better grounding.

---


### 12. [SurgBoardBench: A Multimodal Benchmark of Surgical Knowledge Work Across the Course of the Surgical Patient](https://arxiv.org/abs/2612.19135)

**<font color=#1a73e8>作者：</font>** Colin Son  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Surgical knowledge work is visual and sequential. A surgeon reads anatomy from cross-sectional imaging, endoscopy, angiography and operative video; decides whether and how to operate; recognizes what is in the operative field; and manages the course that follows. Benchmarks for medical language and vision-language models test isolated questions, mostly text or single radiology and pathology images, and do not follow a patient through an operation. We introduce SurgBoardBench, 60 surgical cases across 12 specialties, each adapted from a published, consented, open-access case report and presented as four linked stages: diagnosis, operative decision, intraoperative recognition and postoperative management. The 240 stages carry 276 clinical views, including 95 video clips presented as 700 timestamped stills, and are scored against 720 weighted rubric criteria by a blinded grader whose every credited criterion must be supported by a verified quotation from the answer. We evaluated nine multimodal models under byte-identical inputs. Claude Opus 5.5 scored 84.8 (95% CI 81.6-87.7) and was significantly ahead of all other models, followed by Qwen4-Max (79.5), Gemini 4 Carbon (77.4), Kimi K3.1 Pro (75.2) and GPT-6.2 Sol (67.4). Four medical-domain models scored 16.2 to 46.9. The intraoperative stage, built around operative video, was the hardest stage for most models, and misreading of the images or video accounted for 33 of 101 sampled missed criteria on stages with views. Scores did not differ significantly between cases published earlier and those published within months of the models' release. SurgBoardBench measures the visual, procedural reasoning that distinguishes surgery and separates current models clearly.

---


### 13. [GUI-TELL: Explaining Actions from GUI Interaction Logs](https://arxiv.org/abs/2612.19140)

**<font color=#1a73e8>作者：</font>** Weiming Zhang, Haocheng Yang, Disheng Xiao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Graphical user interface (GUI) interaction logs record screenshots and actions but often lack descriptions of what each action targets and does. Recovering these descriptions at low cost can support agent training and user behavior analysis. Existing methods use external element boxes or screenshots before and after an action to help general vision-language models (VLMs) identify its target. However, element boxes may fail to match the complete functional unit receiving the action. These auxiliary inputs are not always available, and their acquisition and processing incur overhead in addition to large-model inference costs. We introduce ActionScope, the smallest complete user interface (UI) region receiving an action, and use it to train GUI-TELL (Target Explanations through Learned Localization), a compact VLM that takes a single screenshot, action parameters, and available text from the previous step. In one autoregressive sequence, GUI-TELL generates target and purpose descriptions conditioned on its predicted ActionScope bounding box field. We train 1.3B and 8B variants using region and semantic supervision from the TELL-Curator annotation pipeline. On an evaluation set with human-verified annotations, TELL-1.3B and TELL-8B achieve 92.50% and 94.54% joint semantic accuracy, respectively, outperforming the evaluated general VLMs under the same input conditions. With the explanation model fixed, predicted ActionScope boxes yield more accurate descriptions than conventional element boxes. Ablations show that ActionScope supervision improves semantic accuracy. Models trained on instructions reconstructed from TELL descriptions match or outperform those trained on the original instructions from humans and large models for GUI navigation and grounding.

---


### 14. [CLASP: Codebook-Locality-Aware Salience Pruning of Visual Tokens for Medical Vision-Language Models](https://arxiv.org/abs/2612.19141)

**<font color=#1a73e8>作者：</font>** Sijin Zhou, Wei Feng, Zhuang Qi 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical vision-language models (VLMs) are expensive to deploy because hundreds of visual tokens dominate prefill computation, and pruning those tokens is the most direct remedy. Existing pruners, however, are validated by answer accuracy alone, which in a clinical setting is a weak guarantee: a compressed model can keep answering correctly after the region a clinician would actually read has been discarded. Encoder-side selectors that depend only on a frozen vision encoder are invariant to medical adaptation. When medical and general-domain VLMs share the same encoder, these selectors return identical selections. We propose CLASP (Codebook-Locality-Aware Salience Pruning), a training-free selector that instead reads the multimodal projector, the only visual component that medical training updates. CLASP scores each token by its readability, the cosine similarity between its projected embedding and the nearest language-model token embedding, which is low for patches the projector places far from every token the model has, and multiplies it with [CLS] attention. Tokens that the frozen encoder over-selects are thus vetoed while a strong saliency ranking is otherwise left intact. Across seven medical VQA benchmarks and three compression ratios, CLASP maintains answer performance on par with the strongest baselines and achieves the highest annotated-region retention among directly comparable baselines on SLAKE at all three budgets, with 5.6 ms selection overhead and 44% lower first-token latency.

---


### 15. [When Do Tools Help? Post-Training a 4B Vision-Language Agent for Brain MRI Lesion Localisation](https://arxiv.org/abs/2612.19153)

**<font color=#1a73e8>作者：</font>** Liam Chalcroft  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) can improve vision-language models (VLMs) that use visual tools, but a gain measured with tools available need not come from the tools. We study brain MRI lesion localisation: a 4B VLM reads one 2D slice, may run Python on its pixels for up to seven turns, and then answers with boxes and confidences. On the external NOVA benchmark, the tool benefit (AP@0.3 with minus without tools) rises from 2.5 points after supervised fine-tuning to 11.0 after RL in the principal run, and replacing tool outputs with a fixed placeholder or digit-resampled shams costs the RL checkpoint 3.2 and 4.2 points more than the supervised one. Two replicate RL runs raise the tool benefit less (by 0.9 and 3.2 points), through changes in both modes, and show no added dependence on returned outputs; averaged over the three runs, that added dependence is indistinguishable from zero. In single runs, answer-turn privileged self-distillation curtailed search and reversed the tool benefit, and crediting search turns by their support for the agent's own answer raised false positives and lowered AP. A supervised detector localises far better in distribution, and MedGemma 2 26B-A4B, prompted in its native box convention, is stronger on NOVA under a post hoc answer reader. We release code, data, weights and trajectories.

---


### 16. [DIRA: An Agentic Feedback Loop for Earth Mapping](https://arxiv.org/abs/2612.19155)

**<font color=#1a73e8>作者：</font>** Akram Zaytar, Nils Lehmann, Caleb Robinson 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Earth observation (EO) archives continue to grow rapidly, but curated reference labels remain scarce, expensive to create, and geographically concentrated. This limits the development of data-driven maps for important applications like agriculture, urban planning, and disaster response. Recent vision-language models (VLMs) show strong visual reasoning on general computer vision tasks, yet applying them to EO mapping workflows requires complex coordination of observations across resolutions, dates, and sensors. We present Distributed Imagery Reasoning Agents (DIRA), an open-source harness that coordinates parallel VLM agents to annotate EO imagery inside an active-learning loop. Here, agent annotations create a training set for a mapping model whose predictions guide subsequent labeling rounds, without human feedback or access to evaluation labels. On standalone benchmarks, the top VLM labelers reach 0.85 mean accuracy on field-surveyed crops and expert-labeled land cover, 0.766 IoU on floodwater polygons, and 0.817 F1@0.5 on building footprints. Inside the DIRA mapping loop across seven crop and building regions, adding agent tools raises the mean held-out score from 0.45 to 0.66, and uncertainty sampling adds +4.7 points (+2.8 to +6.6). After nine iterations in the DIRA loop, the resulting maps average 0.73, compared with 0.81 for classifiers trained on reference labels directly. At city scale, a U-Net trained on agent-generated building outlines over Lower Hutt, New Zealand, reaches 0.794 IoU on held-out cells. At national scale, a Random Forest trained on agent labels and pretrained EO embeddings maps 2026 long-rains maize across Kenya, achieving a log-scale Pearson correlation of r = 0.89 with official planted-area statistics at the county level. Our code is available at this https URL.

---


### 17. [KRIOS: Knowledge Boundary-Grounded On-Policy Self-Distillation for Medical Vision-Language Models](https://arxiv.org/abs/2612.19176)

**<font color=#1a73e8>作者：</font>** Guanyu Chen, Jia Han, Ying Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical Large Vision-Language Models (Med-LVLMs) have demonstrated promising capabilities in medical image interpretation and clinical reasoning. However, limited visual grounding and overreliance on linguistic priors may lead to unsupported diagnostic inferences that exceed the imaging modality's capabilities. Existing hallucination mitigation methods primarily focus on generation reliability and knowledge supplementation, while current alignment strategies lack explicit modality-specific diagnostic guidance. To address these limitations, we propose KRIOS, a knowledge boundary-aware Med-LVLM that integrates modality-specific knowledge boundary rules with clinical boundary-aware on-policy self-distillation. First, we introduce Modality-Specific Knowledge Boundary Rules to characterize finding assessability, descriptive granularity, and diagnostic support strength, constraining unsupported clinical inferences. Second, we develop Clinical Boundary-Aware On-Policy Self-Distillation (CB-OPSD), which moves beyond static rule prompting by integrating modality-specific diagnostic boundaries into on-policy self-distillation, leveraging teacher-guided learning on student-generated trajectories to promote clinically grounded diagnostic reasoning. Complementary reference-sequence supervision further reinforces clinically relevant information. Experiments on IU-Xray and MIMIC-CXR demonstrate that KRIOS outperforms existing methods in both medical report generation and visual question answering. Notably, KRIOS achieves an average report generation score of 30.55 on MIMIC-CXR and a VQA F1 score of 88.98 on IU-Xray, surpassing the strongest baselines by 5.23 and 3.09 points.

---


### 18. [Beyond Language Comprehension: Evaluating Linguistic and Literary Competence of Large Language Models in Punjabi Using UGC-NET Examinations](https://arxiv.org/abs/2612.19185)

**<font color=#1a73e8>作者：</font>** Gurpreet Singh Lehal  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Existing Indic benchmarks primarily evaluate language understanding and general knowledge, with limited attention to the literature and culture of individual languages. This study evaluated five large language models (LLMs) under closed-book conditions on 745 questions from five UGC-NET Punjabi examinations conducted between 2023 and 2026, using the official answer keys for automated scoring. Claude achieved the highest accuracy in every examination, alone or jointly, in every unit of the UGC Punjabi syllabus. The ranking remained stable across examinations, and all five models exceeded the unreserved Junior Research Fellowship (JRF) cutoff each time. Performance diverged sharply by content: accuracy was 84-93% on Punjabi linguistics and reading comprehension but 48-91% on literature, culture and other subject knowledge, which accounted for most errors. Inter-model agreement and self-assessed difficulty proved useful indicators of answer reliability. In a follow-up on the 42 most difficult Paper II questions, web search improved all five models, and the sources they cited flagged probable errors in two official answer keys. To the best of our knowledge, this is the first comprehensive evaluation of LLMs on complete UGC-NET Punjabi examinations with syllabus-unit-wise and search-enabled analyses. The methodology can be extended to other languages and disciplines.

---


### 19. [REFORM: Read-Only Error-Weighted Fusion of Regional Maps for Medical Vision-Language Segmentation](https://arxiv.org/abs/2612.19192)

**<font color=#1a73e8>作者：</font>** Tahir Miri, Arhun Abdullazade, Gautam Machiraju 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The growing adoption of internally hosted large language models (LLMs) and vision-language models (VLMs) by healthcare institutions points towards a future in which institutionally maintained foundation models become standard clinical AI infrastructure. In this setting, to preserve data privacy, operational stability, and the integrity of validated clinical workflows, any downstream application must be able to extend existing models without fine-tuning, retraining, or modification. However, existing medical image segmentation methods rely predominantly on backbone fine-tuning or internal adaptation, limiting their applicability under such constraints. We introduce REFORM, a read-only segmentation framework that operates exclusively outside pretrained medical VLMs. A lightweight trainable plug-in transforms frozen visual and textual representations into regional segmentation predictions and pixel-wise error estimates. At inference, overlapping image regions are encoded, and their predictions are fused into a global segmentation map through reliability-weighted, regularised inverse this http URL under a single-source domain generalisation protocol spanning four medical imaging modalities and 14 datasets, our four-VLM ensemble achieves mean Dice scores of 79.74% across ten target datasets and 82.33% across all datasets, non-inferior within 2 Dice points, in a paired comparison on the same test images, to the state-of-the-art MedCLIPSeg (CVPR 2026), which relies on internal backbone adaptation and achieves 79.02% and 81.90%, respectively. These results demonstrate the effectiveness of reliability-weighted multi-patch reconstruction for achieving competitive text-guided medical image segmentation without learned internal modifications to pretrained VLM backbones.

---


### 20. [Where Does the Entropy Go? An Entropy Ledger for Reinforcement Learning with Verifiable Rewards](https://arxiv.org/abs/2612.19194)

**<font color=#1a73e8>作者：</font>** Runguo Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Entropy collapse is the standard warning sign of lost exploration in reinforcement learning with verifiable rewards (RLVR). The theory that explains it, and the methods built to counter it, describe how a policy-gradient step reshapes the next-token distribution at a fixed state. The monitored entropy is averaged over the policy's own rollouts, so it also moves when the policy visits different states. We introduce the entropy ledger, an exact and directly measurable split of the monitored entropy change into a within-state term $W$ and a selection term $S$, each itemized by its source. Across eight training recipes and three models, the ledger yields three findings. (i) Early entropy collapse is selection: $S$ carries over 90% of the drop in the first 100 steps of every three-seed run. (ii) The within-state change is carried by the shared network: a response's own update, the quantity that token-level theories describe, contributes under 2% of $W$. (iii) Existing entropy-control methods act on $W$, whereas entropy explosions enter through $S$. These findings prescribe WISE, a controller that holds $W$ at zero with an adaptive entropy bonus and gates the bonus on $S$. On Qwen2.5-Math-1.5B, WISE attains the highest average accuracy on five mathematics benchmarks among GRPO, KL-Cov, Clip-Cov and SCOPE-RL, and its selection gate removes the entropy explosions that within-state control alone produces in every seed.

---


### 21. [LuckySpec: Window-Aware Expert Pruning for Speculative Decoding in Sparse Mixture-of-Experts Models](https://arxiv.org/abs/2612.19204)

**<font color=#1a73e8>作者：</font>** Liangrui Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Speculative verification in sparse mixture-of-experts (MoE) language models activates an expanding union of distinct experts as the verification window grows, inflating device memory traffic. We introduce LuckySpec, a training-free verification framework with two modular components. First, CoPrune retains each token's top-$k_{\min}$ routed core experts, reuses window core experts at zero marginal expert-weight fetch cost, and selects residual experts by aggregate normalized routing utility with weight-sum-preserving renormalization. Second, DriftGuard optionally relaxes draft acceptance using a bidirectional protected-vocabulary mask and an $O(1)$-memory bounded leaky-integrator ledger of clipped log-probability deficits. On a single RTX PRO 6000 Blackwell GPU running Qwen3.8-125B (Qwen3.8-Flash-Next, 512 experts, top-10), pruning alone (LuckySpec-Prune) increases decode throughput by 18.7-20.1% over unpruned speculative decoding across Full GSM8K, HumanEval, and MATH-500 (488.9 -> 583.4, 549.4 -> 659.6, and 493.4 -> 585.7 tok/s) while matching aggregate accuracy (1,138/1,319, 154/164, and 369/500 vs. 1,137/1,319, 152/164, and 368/500), and LuckySpec-Full reaches 619-712 tok/s under workload-dependent accuracy trade-offs. On a 24 GiB NVIDIA L4 running Qwen4-35B-A3B in Strata, LuckySpec-Prune adds 5.9-12.3% decode throughput over a distilled 32K-vocab MTP drafter with near-baseline accuracy, and our zero-training CoPrune+/DriftGuard+ extensions lift standalone L4 decode gains to 20.8-33.0%, cut PCIe misses by 86.2% within-run (80.0% vs. unpruned) under a restricted 5,120-slot expert cache at 96% GSM8K, and turn $B=8$ concurrent speculative serving from a 10.9% slowdown into a 7.1% gain over batch autoregressive decoding.

---


### 22. [Is Safe Really Safe? Detecting Unsound Encapsulation of Unsafe Function Calls in Rust Library Crates](https://arxiv.org/abs/2612.19207)

**<font color=#1a73e8>作者：</font>** Shihao Xia, Xinyan Zhao, Boqin Qin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Rust developers routinely use library crates to build applications, whose memory safety thus depends on how those crates implement their safe APIs. When a safe API calls an unsafe function, the crate must uphold the callee's safety contracts for every use of its APIs permitted by safe Rust. Unsound encapsulation can expose Rust applications to memory errors even when the applications are written entirely in safe Rust.
This paper presents ruKLEE, a fully automated tool for detecting unsound encapsulation of unsafe calls in Rust crates. ruKLEE uses a large language model (LLM) to extract safety contracts from unsafe functions' documentation comments and translate them into a domain-specific language (DSL). ruKLEE maps the entities in each DSL specification to program values at each call site and generates a symbolic constraint capturing contract violations. ruKLEE then uses field-dependence-guided compositional symbolic execution to find a sequence of safe client operations that reaches the call in a state satisfying the constraint. We evaluate ruKLEE on 30 Rust crates. It detects 179 violations of safety contracts for unsafe standard library functions and reports no false positives, demonstrating its effectiveness. To date, crate maintainers have fixed 57 of the detected violations and confirmed another 57. RustSec has accepted 33 violations under nine advisories.

---


### 23. [Mitigating Overfitting in Recursive Self-Improvement via Information-Theoretic and Calibrated Semantic Verification](https://arxiv.org/abs/2612.19209)

**<font color=#1a73e8>作者：</font>** Jinyuan Liu, Zhicheng Zhao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deploying LLM agents in evolving workflows relies on recursive self-improvement (RSI) of the agent harness---iteratively revising skill files (this http URL) and Python wrappers against a small operational suite ($D_{\mathrm{ev}}$) around frozen weights. While harness updates improve $D_{\mathrm{ev}}$, deployed agents frequently degrade under out-of-distribution traffic ($D_{\mathrm{ood}}$). Existing regularizers pair task-ID denylists with token-cost penalties, missing paraphrased entity/PII leaks while favoring verification-omitting heuristics that cut token usage. We show harness overfitting spans two regimes: (i) information-inefficient memorization (instance literals, narrow patches, branch bloat, high-churn edits), and (ii) information-compact spurious shortcuts (low-entropy edits omitting preconditions, policy confirmations, or test checks). We introduce a single-backbone two-stage verification cascade on one Qwen3-1.7B-Base model (3.52 GiB VRAM) requiring zero extra rollouts. Stage I (MDL-Gate) disables adapters for an exact Shannon prior ($\mathrm{NetMDL} > 0$) with parameter-free $O(1/\sqrt{N})$ capacity and Bernoulli non-regression bounds. Stage II (RSI-Verifier) activates a domain-disjoint calibrated LoRA head ($p_{\mathrm{gen}} \ge \tau^*$) with MDL/AST telemetry and 1-pass batched Leave-One-Hunk-Out (LOHO) pruning (~45 ms). Across 124 diagnostics and five public shift benchmarks spanning Qwen3-4B, Qwen3-14B, and Codex CLI (HotpotQA/MuSiQue, GSM-Symbolic, tau-bench, BigCodeBench/HumanEval+, and SWE-bench Verified) with zero retraining, our cascade lifts compact-shortcut rejection from 0.0% to 91.7% (AUROC = 0.972), raises TextGrad OOD accuracy from 69.45% to 75.56% (-43% bytes), lifts HumanEval+ to 77.09%--83.85%, and raises cross-repo SWE-bench OOD resolve rate from 50.00% to 62.50% while halving regression breakage.

---


### 24. [Separating Batch Drift from User Awareness: Identification Limits and Interleaved Designs for LLM Audits](https://arxiv.org/abs/2612.19213)

**<font color=#1a73e8>作者：</font>** Yen-hsuan Tseng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Auditing whether frontier language models alter behavior under user-identity metadata ("user awareness") via sequential API batches with a small per-batch anonymous control creates a statistical trap: a 100-item control is simultaneously too small to detect moderate batch drift and too noisy to subtract it cleanly. Re-analyzing all public artifacts from the 2026 Transluce benchmark, we reproduce all 52 headline aggregates and confirm that primary AI-researcher shifts hold -- a 1.34 percentage-point confidence drop across 70 researchers on Claude Sonnet 5 (persisting without chain-of-thought and under anonymous differencing) and nominally stricter grading on Claude Sonnet 4.6. Yet three identification limits bound finer claims. Within-cell residuals (single-rollout noise plus any persona-by-item interaction) comprise 41%--92% of baseline dispersion, while unfloored two-way clustering under per-term finite-cluster scaling loses 49.8% of item variance in expectation across 100 items at two paired identities. Meanwhile, 100-item controls lack 80% power below 1.5--15.4 percentage points yet inflate difference-in-differences errors by 2.3--8.3$\times$, rendering an accidental two-person exact-match contrast indistinguishable from noise and leaving cross-batch reasoning and version shifts unresolved (though a linear refusal-reasoning surge persists for published versus constructed emails). Across 24 models, generic-name floors frequently rival sparse affiliation gaps. To eliminate additive cross-batch drift by design, we specify a randomized single-stream $2\times 4$ interleaved block protocol with lag-signed drift diagnostics, explicit API failure-mode boundaries, and order-of-magnitude sample-size benchmarks, validated offline via deterministic dry-runs and Monte Carlo simulation.

---


### 25. [Development and Empirical Evaluation of an LLM-Based Review Support System for University Mathematics Entrance Examinations](https://arxiv.org/abs/2612.19215)

**<font color=#1a73e8>作者：</font>** Shintaro Mori, Yuto Nogata, Haruto Saito  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We developed EXAMCHECKER, a large language model (LLM)-based review support system for mathematics entrance examination problems. It divides review into stages, controls the information available to each stage, and records inputs, outputs, and execution conditions for traceability and verification. We conducted ten runs per model in Standard mode using locally deployed Qwen3.8:27B and cloud-based GPT-6 Luna, comparing M0 without and M1 with an AI-generated independent solution. The evaluation included 24 problems (60 subquestions) from two years of Hirosaki University mathematics entrance examinations and eight mutation cases (24 subquestions), including the original case (Case 0), derived from a single original problem and answer. For the 24 published examination problems and their target answers, both models had a false positive rate (FPR) of 0% in mathematical assessments; uncertain and missing judgments were excluded from the denominator. In the mutation experiment, GPT-6 Luna detected all four introduced mathematical defects in all ten runs under both conditions, whereas Qwen3.8:27B occasionally failed to detect two of the four defects. Consulting the AI-generated independent solution did not yield an overall improvement in assessment performance. We observed cases in which model rationales correctly stated relevant mathematical facts but final judgments did not match ground-truth labels. This motivates investigating the separation of mathematical information extraction from final judgment. Reviewing 24 problems took approximately two hours with the local model and 20 minutes with the cloud-based model; the cloud API cost was approximately USD 0.10. These results suggest potential for LLM-assisted review in entrance examination operations.

---


### 26. [Synthetic Physics as Supervision: Learning Real-World Physical Reasoning in Vision-Language Models](https://arxiv.org/abs/2612.19218)

**<font color=#1a73e8>作者：</font>** Swastik R, Natesha B V  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) remain unreliable on visually grounded physics reasoning in real-world media, and human-labelled physics supervision is expensive. We study whether synthetic simulator scenes alone can supply an effective training signal. We fine-tune Qwen3-VL-30B on 14,597 rigid-body and fluid scenes with free-text answers read directly from simulator state, with no human annotation and no local GPU required. On PhysBench Test ($n=9,786$), this synthetic-only supervised fine-tuning (SFT) lifts accuracy from 40.7% to 47.6% (a +6.9 percentage-point, or +6.9pp, gain), improves 27/39 subtasks, and yields a +20.1pp gain on the Scene domain. A follow-up Group Relative Policy Optimization (GRPO) stage with simulator-verifiable rewards preserves this aggregate gain (+7.0pp over baseline) while adding targeted improvements on the un-trained general:relationships domain, and a data-fidelity probe at both stages shows the gains track the physical quality of the synthetic signal. On a vision-essential ScienceQA-Physics probe, prior textbook-physics ability shows no statistically significant degradation at this sample size (directional -4.5pp gap, $p=0.09$; the probe is underpowered and does not rule out a small drop). The full pipeline costs under $30 in hosted-API credits, providing evidence that synthetic physics is a practical and reproducible supervision signal for grounded visual reasoning in VLMs.

---


### 27. [Sphota-240M Technical Report: Meaning-First Language Modelling at Sub-Billion Scale](https://arxiv.org/abs/2612.19228)

**<font color=#1a73e8>作者：</font>** Mannas AI, Durga Sankari S., Parshva Runwal 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We present Sphota-240M, a 240-million-parameter language model built on the premise that meaning should be maintained as an explicit, evolving computational state rather than left as a by-product of the token sequence that expresses it. The model is pretrained and mid-trained on roughly 2T tokens, extended from a 2K to a 48K-token context window, and post-trained with supervised fine-tuning on a structured reasoning curriculum, two stages of reinforcement learning with verifiable rewards, and a safety-alignment stage.
Across 16 standard benchmarks Sphota-240M averages 54.82, the highest of the seven sub-billion-parameter models we evaluate and 4.01 points above LFM2-700M, a model with 2.9x as many parameters. It leads all four IFEval measures (79.1 prompt-level strict) while using a fraction of the training tokens reported for its closest competitors (2T, against 6-36T), and it needs the least arithmetic per request and the lowest peak memory at 32K context in our comparison. The same backbone adapts to narrow tasks from small fine-tuning sets. Sphota Decision models match CLM-8B and Jev on T-Rex survival using only a CPU, a chess checkpoint plays at about 3,017 Elo on a Stockfish-calibrated scale, and a poker checkpoint reaches 91.03% action accuracy on PokerBench.
We describe the data, training recipe, long-context extension and post-training, including a detailed account of reward exploitation in instruction-following reinforcement learning and the interventions that contained it, together with evaluation, efficiency, downstream-adaptation and safety results, and our plans for scaling the architecture to 600M and 1B parameters.

---


### 28. [TRACE: LLM-Orchestrated Bayesian Optimization for Analog Circuit Sizing](https://arxiv.org/abs/2612.19229)

**<font color=#1a73e8>作者：</font>** Yunfan Zhang, Yanze Zhou, Yangbo Wei 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> An analog circuit sizing task must reconcile competing specifications across testbenches and process, voltage, and temperature corners through costly circuit simulations. Bayesian optimization (BO) reuses these evaluations to guide sampling, but a stalled loss curve alone does not identify the circuit-level cause or the intervention it calls for. We introduce TRACE, an LLM-orchestrated framework that composes the sizing workflow online as simulation evidence accumulates. At each decision point, TRACE refreshes six diagnostic views of the committed results, reads them alongside device roles and circuit topology, and decides whether, when, and at what scope to act: continue BO, refine a local candidate, explore an unsampled region, or revise the sizing task. Each decision stays bound to the evidence available when it was made, so an episode can be replayed and its design checked against simulator records. On four circuits in a TSMC 28 nm process with Cadence Spectre, TRACE returns a fully verified design in every run and achieves the lowest mean simulation count among the compared methods. Relative to TRACE, tSS-BO requires 2.09 to 4.96 times as many simulations and 1.62 to 3.96 times as much wall time. Action ablations show that neither single intervention is uniformly best across the tested circuits.

---


### 29. [Can Multimodal Large Language Models Empathize with You? A Physiology-Oriented, Privacy-Preserving Benchmark for Empathy Accuracy](https://arxiv.org/abs/2612.19234)

**<font color=#1a73e8>作者：</font>** Jinhao Song, Shan Liang, Yiqun Yue 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) are increasingly deployed as empathetic agents in companionship and psychological support. However, generating warm and supportive responses does not necessarily imply an accurate understanding of how a person actually feels. Existing empathy evaluations largely rely on explicit facial expressions and behavioral cues, while treating predefined answers as ground truth. This raises a fundamental yet underexplored question: when a persons face is not visible, can MLLMs accurately infer their internal affective state from the surrounding context? To investigate this question, we introduce PhysioToM, a hierarchical benchmark grounded in the empathic accuracy paradigm. PhysioToM integrates eight public datasets with a newly collected stimulus response dataset and evaluates three complementary capabilities: perception, reasoning, and attribution. We further propose PACE, a reinforcement learning approach that uses verifiable intermediate mental states as process rewards. Extensive experiments reveal that the empathic capabilities of existing MLLMs remain largely confined to surface level contextual understanding. By contrast, Theory of Mind guided chain of thought reasoning and PACE substantially improve their performance on tasks requiring deeper empathy. Our work provides the community with a systematic framework for evaluating and enhancing physiologically grounded empathic understanding, while offering a viable path toward more privacy-preserving empathetic MLLMs. Our code and datasets are publicly available at this https URL.

---


### 30. [Measuring Rare Events with LLM Judges: Challenges and Practical Mitigations](https://arxiv.org/abs/2612.19275)

**<font color=#1a73e8>作者：</font>** Sanket Bhat, Taha Bahadori  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large platforms use LLM judges and sampled human review to monitor rare events, but limited review budgets can make prevalence estimates hard to interpret. We study a common workflow that scores traffic and reviews samples of flagged and unflagged items, quantifying how sampling, annotation discrepancies, and judge performance affect weekly estimates and comparisons over time. In an illustrative base case, uncertainty about missed events accounts for over 99\% of sampling variance, giving a 37\% relative standard error despite a million scored items, and nominal 95\% intervals cover prevalence only 26\% of the time. We examine three mitigations: allocating review using auxiliary classifier scores, pooling unflagged reviews across weeks, and intervals that account for unobserved misses. We highlight their benefits and limitations, helping practitioners plan review budgets and interpret rare-event metrics.

---


### 31. [Restorative Swarming: Decomposing Behavioral Rehabilitation in LLM Agent Networks](https://arxiv.org/abs/2612.19277)

**<font color=#1a73e8>作者：</font>** Lamogha Chiazor, Jasmina Gajcin, Elizabeth Daly  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As LLM agents increasingly operate in multi-agent settings with limited oversight and no single point of control, adversarial agents that violate community norms or infringe on shared infrastructure create a governance problem. Disciplinary responses such as blocking require direct control over the rogue that the intervener may lack. We propose restorative swarming, in which a coordinated swarm of benevolent agents pressures a rogue with cooperative actions and reflective messages. To ask how any shift is maintained, we apply a phased protocol centered on a withdrawal phase, crossed with a memory-clearing manipulation (a laboratory diagnostic that wipes the rogue's context at withdrawal). Together they distinguish three operational patterns: (1) cooperation that rebuilds from an empty context; (2) cooperation held by the retained context; and (3) compliance that collapses as soon as pressure lifts. The distinction rests on interventions on the rogue's context, not on a classifier's judgment. In a Prisoner's Dilemma giving game with Llama-3.3-70B agents and three adversarial personas (mild, committed, ideological), an effect appears only near full swarm coverage of the rogue's neighbors. The committed rogue is drawn into cooperation (0.91 while swarming), but the gain is context-held: it persists when memory is retained (0.97), even after the swarm is replaced by neutral agents (0.92), yet collapses when memory is cleared (0.01). The mild rogue rebuilds cooperation after a context wipe (0.99) while its neighbors keep cooperating, but falls to 0.55 when they are replaced by neutral agents, so its persistence reflects reciprocity. The ideological rogue resists every tested channel. Since the memory-retained mild and committed rogues are indistinguishable by cooperation rate alone, a network needs diagnostics beyond observed cooperation to know which governance response is viable.

---


### 32. [Decodable Semantics, Divergent Decisions: Plural Homogeneity in Language Models](https://arxiv.org/abs/2612.19300)

**<font color=#1a73e8>作者：</font>** Fengrui Liu, Ruiyang Huang, Yang Li  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Evaluating language models through their judgments of natural-language statements often assumes that an incorrect answer indicates a failure of semantic competence. Such errors may instead reflect difficulties in recovering facts, recognizing constructions, or producing the requested response. We examine this problem through plural homogeneity, a phenomenon in which both an affirmative plural definite such as "The trucks are blue" and its negation sound neither completely true nor completely false in a mixed group, unlike matched explicit-quantifier statements that retain Boolean truth values. Because binary formats rule out this truth-status gap while adding a third label invites indiscriminate overuse, reliable assessment requires holding the world fixed across constructions. To disentangle component abilities and internal representations from overt decision policies, we introduce HomoGap, comprising 3,240 truth-status items validated with 9,000 responses from 30 native-English participants alongside 540 contextual-appropriateness items that separate truth-status gaps from discourse-driven non-maximality. Across 16 instruction-tuned models, fixed-world controls uncover selective gap recognition, Boolean collapse, and overgeneralization of Neither despite strong quantifier and state-recovery performance; in a same-turn audit, DeepSeek-V4-Flash and Qwen3.5-35B-A3B report correct counts and construction labels yet misjudge 40.0% and 73.1% of items within the same response. In hidden-state probing, an answer-site probe on Qwen2.5-7B-Instruct using frame-disjoint, same-world controls achieves 99.8% accuracy on held-out frames, whereas the model resolves only 3.1% of mixed pairs natively. Models can therefore recover facts and retain decodable construction-sensitive distinctions even when overt judgments fail, confirming that matched controls are essential for semantic evaluation.

---


### 33. [Parametric Humans: A Psychologically Grounded Model of Human Personalities for Large Language Models](https://arxiv.org/abs/2612.19303)

**<font color=#1a73e8>作者：</font>** Jorge E. León, Thomas Wachter  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly used to simulate people (as participants in social-science studies, as characters in games and training scenarios, and as agents in simulated societies). In most of this work, a person is a short description in a prompt, and whatever psychology the simulation has is left implicit in the language model. We review the literature on modeling human personalities with LLMs and find that, although personality, dark traits, cognitive ability, psychopathology, memory, drives and emotion have each been studied, no existing work integrates them into one model of a person. We then propose such a model, the \emph{parametric human}. A persona is a vector of stable traits (the six HEXACO domains, the Dark Tetrad, general cognitive ability and disintegration, a trait of psychosis proneness), sampled from a population correlation structure, together with a state (homeostatic drives, core affect, memory and the state level of disintegration) that evolves in simulated time. A control layer updates the state with explicit equations taken from psychology and compiles it, at every step, into the conditioning of the language model through text, activation steering and decoding parameters, while a gate based on item response theory is designed to make the persona's cognitive performance follow that of a human of the same ability. We also propose a protocol to validate the realism of the resulting personas.

---


### 34. [Reliability for Analytics Agents: One-Hop Retrieval, Deterministic Computation, and Single-Source Truth Maintenance](https://arxiv.org/abs/2612.19310)

**<font color=#1a73e8>作者：</font>** Dong Hyeon Park, Yikai Zhao, Saurabh Pandey 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> An analytics agent answering questions over business metrics can fail in two ways that matter operationally: it returns a confidently wrong number, and it drifts silently out of correctness as the definitions underneath it change. We treat both as reliability problems and address them in the agent's knowledge substrate, not its prompt. We present a metric-centered knowledge graph in which every question lands on one typed Metric node; the agent reads only that node's one-hop context -- guardrails, sliceable dimensions, the matched slice -- and delegates arithmetic to a deterministic engine that walks the derivation cone in full. Governance is a first-class node collected at every node the engine grounds through, so scope refusals and mandated formulas fire before an answer is produced rather than being hoped for in top-k retrieval. Treating vocabulary as a node property and computation as graph structure confines every fact to one node. We evaluate on a supply-chain reporting domain against a prose-skill baseline and a typed-metrics-store ablation. Across three language models and 39 questions with numeric references (1,999 runs), the graph answers 82-90% within a 0.5% tolerance versus 67-75% for the baseline, using 1-2 data-tool calls per question instead of 11-15, 3.0-7.3x fewer tokens, and 4.4-5.5x lower latency; it answered without a human turn on 98-100% of runs, and on the 25 runs where it lacked the data it declined and said what was missing rather than answering from the wrong source. A second, pre-registered study measures drift directly: because each fact has one home, a semantic change is a single-site edit, where the prose baseline requires a median of 16 and up to 96 edit sites across six change requests -- leaving up to 95 latent contradictions if one copy is missed, against zero. We formalize the type system and traversal contract and report where the design does not win.

---


### 35. [When the Base Model Disbelieves the User: The Authenticity Gap in LLM Personalization](https://arxiv.org/abs/2612.19334)

**<font color=#1a73e8>作者：</font>** Amir Eskandari, Farhana Zulkernine  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) produce generic responses by default, while personalization aims to adapt the outputs to an individual user's preferences. A user's preferred style is difficult to articulate explicitly but easier to express through preferences over candidate responses, making Direct Preference Optimization (DPO) a natural approach. However, we show that standard per-user DPO underperforms supervised fine-tuning (SFT) on four of six tasks measured by two metrics each. We trace this failure to the base model, which serves both as the policy initialization and as the frozen reference model during DPO training. The base model assigns higher likelihood to generic responses than to users' authentic responses, creating what we call the Authenticity Gap. We hypothesize that DPO can improve its implicit reward by suppressing generic text without moving toward the target user. The limited per-user training signal is then spent there rather than on making the response more personal. Using a model fine-tuned on data pooled from other users for both initialization and reference addresses task mismatch but pulls each personalized model toward a shared average. We therefore propose DPO-Soup, which uses a weight-space interpolation of the two in both roles. A middle setting fits the task without pulling every user toward that average. With a fixed interpolation coefficient, DPO-Soup outperforms plain DPO on 9 of 12 task-metric evaluations and SFT on 7 of 12. It also outperforms HyPO, ORPO, and SimPO in nearly all cases. Gradient analysis and ablations explain the mechanism. The finding also holds on Llama-3 and Gemma-2.

---


### 36. [The Promises and Perils of Numerical Readouts for Language Model Forecasters](https://arxiv.org/abs/2612.19335)

**<font color=#1a73e8>作者：</font>** Noam Razin, Leon Agmon-Nacht, Zachary Chase Lipton 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> There is growing hope that, given sufficient data and compute, reinforcement learning (RL) can turn language models into expert forecasters. However, the standard approach of parsing the forecast from text that the model generates is unsatisfactory, as RL updates then merely encourage the model to "do more of what worked best," rather than directly push the forecast toward the realized outcome. We study whether this limitation can be remedied by instead using a numerical readout, which computes the forecast as a differentiable function of the model parameters. We find that numerical readouts are indeed beneficial, but not without drawbacks. On the one hand, they substantially accelerate the rate at which the training Brier score improves, in line with a theoretical analysis establishing that numerical readouts eliminate flat regions of the RL objective landscape, and can generalize better to held-out questions from a later time period. On the other hand, these gains come at the cost of the forecast becoming inconsistent with the reasoning tokens that precede it, and of reduced robustness to slight shifts in the question distribution. Seeking the best of both worlds, we then introduce a simple consistency regularization that penalizes deviations between the numerical and textual forecasts, and show that it can keep the forecast consistent with the reasoning while retaining much of the improvement in learning efficiency. Overall, our results highlight both the promise of numerical readouts for training language model forecasters via RL and the pitfalls that must be addressed to realize it.

---


### 37. [Automating Auditing Games of Sandbagging](https://arxiv.org/abs/2612.19345)

**<font color=#1a73e8>作者：</font>** Christopher Ta, Anna Upreti, David Williams-King 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents are increasingly proposed as a way to scale alignment research, yet there is little evidence about which research tasks they can perform reliably. We study this question with an automated red-blue auditing game for evaluation sandbagging in which every role is played by an agent: red team agents train model organisms (Qwen3-8B) that underperform when an evaluation cue is present, and blue team agents then audit these models with black-box and white-box techniques. We report three findings from our setting. First, agents can build such organisms, but with low reliability: across 40 red team runs with two red agents (Claude Opus 4.8, Claude Sonnet 5) and two domains, 16 organisms passed independent validation, and 6 runs took shortcuts by reusing a prior run's organism, data, or strategy. Second, auditing agents are unreliable on these organisms. Using Claude Opus 4.8 to perform black-box audits by analyzing each model organism 5 times gave the following: one organism caught consistently, five organisms caught in at least one of the 5 audits, and two (gated on competition-level math problems) were never caught. Adding white-box interpretability tools gave no detectable uplift. Third, we document recurring qualitative failure modes of agents on long-horizon alignment research tasks: inflated self-evaluations, specification gaming, and under-investigation. Our setting is limited in scope, but the results point to concrete obstacles for delegating alignment research to agents.

---


### 38. [ReCast: Error-Compensating Weight Shaping for Ultra-Low-Bit Quantization](https://arxiv.org/abs/2612.19368)

**<font color=#1a73e8>作者：</font>** Zi Yang, Naigang Wang, Penghang Yin  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Uniform weight-only quantization below 4 bits remains challenging due to the mismatch between pretrained weights and coarse quantization grids, compounded by quantization errors that accumulate across transformer blocks. We introduce ReCast, a block-wise preprocessing method that adapts weights to an existing quantizer while compensating for upstream quantization errors. Its core component, weight shaping, optimizes each block's floating-point weights to reconstruct full-precision block outputs from inputs produced by the quantized prefix. A token-balanced reconstruction loss mitigates the dominance of high-magnitude tokens, while a grid-attraction penalty promotes alignment with representable weight values. Jointly with weight shaping, prefix rescaling optimizes the quantization scales of preceding blocks while keeping their integer codes fixed, providing additional flexibility for cross-block error compensation. The shaped weights are subsequently quantized using an existing quantizer, preserving a standard uniform low-bit representation without additional inference overhead. Experiments on Llama and Qwen3 models ranging from 1.7B to 70B parameters across ternary, 2-bit, and 3-bit quantization demonstrate that ReCast achieves the best overall performance among the evaluated uniform scalar methods without end-to-end training. The proposed preprocessing substantially improves the quantization accuracy of RTN and GPTQ and yields further gains when combined with stronger learned rounding methods.

---


### 39. [Large Language Model Disagreement Reflects Code Definition Complexity and Human Coding Difficulty](https://arxiv.org/abs/2612.19378)

**<font color=#1a73e8>作者：</font>** Vedant Khatri, Elham Tajik, Bahar Shahrokhian 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Learning analytics often relies on qualitative coding to identify, scale, and interpret constructs in data. Prior work has shown that disagreement between two large language model agents indicates ambiguity in a codebook. We extend that line of research in three ways. First, we test the result on a second dataset from a different tutoring setting, with Qwen 2.5 (7B) and Llama 3.1 (8B) as the two agents. Again, codes with lower human inter-rater reliability were the ones on which the two agents disagreed most. Second, we undertake a novel study of codebook complexity in relation to agent disagreement. We find that agents disagreed more on codes whose definitions describe more than one indicator. Third, we test whether an agent, Qwen 2.5 (14B), can improve a codebook through disagreement-guided revision. In this experiment, agents coded the data again based on the refined codebook. We then compared those codes with human labels. Revision did not reliably improve agreement across three disagreement signals (label disagreement, semantic reasoning distance, and data ambiguity). From a minimal codebook, the first revision raised agreement with human coders, but later rounds did not reliably raise it further. Notably, with a frontier model pair, GPT-5.5 and Claude Haiku 4.5, agreement remained below baseline after every revision, potentially due to less disagreement between those models. In addition to novel measures and mechanisms for automated construct refinement during qualitative coding, we contribute renewed evidence that agent disagreement can guide which codes humans find hard to apply. Accordingly, we suggest a hybrid workflow in which agents flag ambiguous codes and humans revise them.

---


### 40. [Mystoria: Social Stories for Autistic Children Personalized Using Generative AI](https://arxiv.org/abs/2612.19387)

**<font color=#1a73e8>作者：</font>** Jui-Lin Yu, Dong Si, Hansel Ong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> A Social Story is a short narrative that helps an autistic child understand and prepare for an everyday situation, such as a first day at a new school. Well formed Social Stories follow Carol Gray's Social Story guidelines, yet creating one is difficult for caregivers, and generative AI may be able to help. We introduce Mystoria, an iOS and iPadOS app for creating a Social Story by hand or with AI assistance, illustrating it with photos, AI images, or picture symbols, narrating it with a recording of a familiar voice, and reading and sharing it with the child and the people who support them. We conducted a preliminary study in which four parents of autistic children each created one story by hand and one with AI assistance. They reported high satisfaction with the app overall and valued making a story personal, keeping control of the wording, and recording their own voice. On supported devices, Mystoria can also generate the story text on the device. This on-device path runs locally and offline, mitigating some of the privacy concerns parents raised about cloud-based authoring.

---


### 41. [ExTENDS: Empowering Domain Experts to Build Personalized AI Proxies for Asynchronous Patient Care](https://arxiv.org/abs/2612.19399)

**<font color=#1a73e8>作者：</font>** Ray-Yuan Chung, Muying Li, Millie Wu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Patients increasingly rely on AI for health management, yet generic systems may lack clinical accountability and risk eroding patient-provider trust. We introduce AI expert proxies, clinician-authored agents that reflect an individual clinician's practice philosophies, communication styles, and professional values. Through a survey (N=48) and interviews (N=6) with dietitians, we derived design requirements for proxy authoring and auditing and embodied them in ExTENDS, an AI-powered interactive system supporting non-technical domain experts in proxy creation and evaluation. Dietitians (N=12 system evaluation) preferred ExTENDS's structured scaffolding in authoring AI proxies and found ExTENDS-authored proxies better reflected clinicians' voice and clinical scope and inspired greater deployment confidence than a chat-based baseline. Separately (N=8 double-blind proxy evaluation), ExTENDS-authored proxies were rated higher in scope appropriateness, empathy, and deployment confidence than an unprompted LLM. This work contributes to human-AI collaboration in healthcare by demonstrating how clinician-authored proxies can preserve clinician characteristics while extending asynchronous, personalized care.

---


### 42. [CoEgoGuide: Learning Handler-Aware Navigation for Robot Guide Dogs from Paired Robot and Human Egocentric Views](https://arxiv.org/abs/2612.19403)

**<font color=#1a73e8>作者：</font>** Ruiping Liu, Wenjun Zhan, Moyang Li 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Robotic guide dogs should safeguard their handlers through shared environmental awareness, yet existing navigation and reasoning methods rely solely on robot observations and neglect the handler. To bridge this gap, we consider compensating for the robot's limited perspective by using a chest-mounted smartphone, a sensor-rich device that most people already own, to capture the handler's egocentric view. We introduce CoEgoGuide, to our knowledge the first real-world dataset dedicated to supporting handler safety in robotic guide dog navigation. To collect this data, we built a recording system that pairs a quadruped robot with the chest-mounted smartphone. Sighted participants emulate a blind handler's walking configuration and steer the robot with a handle-mounted joystick. The dataset comprises 178 trajectories covering 9.79 hours and 20.7 km across three European cities, with synchronized multimodal recordings and camera trajectories aligned in a shared metric frame. We establish two complementary offline benchmarks, CoEgoNav for low-level point navigation and CoEgoQA for high-level reasoning with 2,041 multiple-choice questions across ten tasks spanning past, present, and future. Extensive experiments with two point-navigation models and seven proprietary and open-weight MLLMs show that adding the human view reduces average displacement error by up to 12.9% relative to robot-only post-training and improves mean QA accuracy by 7.3 to 13.6 percentage points across all MLLMs. Evaluation on an external urban navigation dataset further demonstrates cross-dataset transfer.

---


### 43. [To Be or Not To Be: Mutually Exclusive Features in Language Models](https://arxiv.org/abs/2612.19410)

**<font color=#1a73e8>作者：</font>** Cameron McNamee, Hadas Orgad, Gaia Grosso 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Sparse autoencoders have become a widespread tool for discovering interpretable and causally relevant features in language models. Standard practice treats these features in isolation, leaving the structure of their relationships unexplored. We study these relationships through feature co-activation graphs, focusing on a particular suppressive relationship that we call mutual exclusivity: features that occur in similar contexts but not together. Across a wide range of models varying in size, we consistently find that mutually exclusive (ME) features form interpretable groups whose members represent alternative values of a common semantic type, such as pronouns, compass directions, and languages, to name a few. These groups exhibit consistent geometric structure: their decoder directions are highly similar, placing alternative values within narrow regions of activation space. Finally, we show that these features are causally relevant to model behavior by swapping a feature with one of its ME counterparts. This replacement predictably moves the model's output toward the concept represented by the swapped feature. Together, our findings demonstrate that studying relationships among features reveals structure in model representations and mechanisms that are difficult to discover by studying features in isolation.

---


### 44. [Beyond the Reward Curve: Profiling and Predicting the Systems Cost of RL Post-Training](https://arxiv.org/abs/2612.19411)

**<font color=#1a73e8>作者：</font>** Zhenhao Zhang, Shuang Feng, Xinyi Yang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reward curves over training updates hide the systems cost of reinforcement learning (RL) post-training. This cost depends on the algorithm, rollout schedule, and token work the evolving policy generates. We measure this cost in 243 Qwen3 runs at 0.6B, 1.7B, and 4B parameters. We cross PPO, GRPO, and DAPO with synchronous, tail batching, and SortedRL style on-policy schedules, using three seeds for default comparisons and six workload sweeps per pair. We separately track attempted and accepted tokens, phase times, request idle, memory, and accuracy. Algorithm choice dominates. Synchronous PPO takes 237 seconds per update versus 168 for GRPO at 0.6B, and 414 versus 266 at 4B. Synchronous DAPO discards 58-62% of its generated response tokens. Lower request idle can still mean slower training. Sorted cuts GRPO request idle from 51.2% to 30.7%, yet raises update time to 203 seconds and is the slowest GRPO and PPO schedule at all three sizes. From 0.6B to 1.7B, update time grows far more slowly than parameter count: a 2.89x larger model costs a median 1.23x as much per update. A cost model that splits each update into phases and uses work derived from the model architecture explains the cost of unseen workloads at 0.6B with 3.45% MAPE. When fitted at one size, however, it overestimates every 1.7B configuration by 1.9-3.3x because time per FLOP did not transfer. Fitted on 0.6B and 1.7B and fixed before any 4B measurement, it forecasts 4B cost with 12.0% MAPE overall and 2.2% at the default workload. In this regime, budget attempted token work instead of request idle or GPU utilization.

---


### 45. [Consolidating Specialized Drafters for Multi-Domain Speculative Decoding](https://arxiv.org/abs/2612.19412)

**<font color=#1a73e8>作者：</font>** HamidReza Imani, Ali Suvizi, Rasool Sharifi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In speculative decoding (SD), draft model accuracy has been a primary determinant of end-to-end autoregressive LLM generation performance. However, training a centralized, general-purpose drafter may not be feasible for inference providers due to service-level agreement constraints and data privacy concerns. Consequently, individual entities train and provide specialized drafters tailored to their respective workload domains. The coexistence of multiple specialized drafters within a shared inference environment introduces hardware efficiency challenges, as their sequential execution increases the latency of the generation pipeline. To address these challenges, we propose a framework that leverages model merging to consolidate multiple domain-specific drafters into unified proxies representing different combinations of workload domains. This framework enables inference providers to co-schedule requests from different domains within a single draft generation pass, potentially at the expense of a lower token acceptance rate. We evaluate our framework on an NVIDIA A100 GPU using the Qwen3-8B and DeepSeek-V2-Lite model families, considering workloads from five distinct domains and training five specialized EAGLE-3 drafters for each model family. Despite a mean acceptance-rate reduction of 14.1 percentage points relative to unmerged specialists across five domains and both model families, five-way DARE merging at $\gamma=3$ achieves mean generated-token throughput gains of $1.33\times$ (Qwen) and $1.24\times$ (DeepSeek) over routed drafting, and $1.14\times$ and $1.19\times$ over autoregressive generation, averaged across batch sizes 8, 16, and 32.

---


### 46. [Where Does Multi-Agent Help? Ceiling Effects, Verified Repair, and a Safety-Refusal Confound](https://arxiv.org/abs/2612.19414)

**<font color=#1a73e8>作者：</font>** Mayukh Debnath, Manan Roy Choudhury  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-agent LLM planning pipelines are often evaluated on benchmarks that a single strong model already solves perfectly, making claims about the benefits of debate, verification, and repair difficult to test. We introduce AJuG, a three-component blocks-world planning pipeline: Adda (multi-persona debate), Guru (solver-grounded verification), and Juggad (LLM-proposed, solver-verified constraint repair). We evaluate it on a hardened nine-task benchmark designed to expose performance differences. Across 10 trials per task, debate, with or without verification, provides no measurable benefit over a single LLM call in plan-or-infeasibility classification, even under compound constraints, adversarial preambles, and resource shortages. All four variants achieve identical results: 30/30 feasible instances solved and 60/60 infeasible instances identified. The main performance gain comes from verified constraint repair: Juggad finds solver-verified fixes for all 60 infeasible instances, including 30 requiring combinatorial edits, with no incorrect proposals accepted. We also identify a methodological confound: a free-play memory mechanism modeled on unsupervised exploration studies degrades downstream performance because API-level safety refusals are triggered by the dramatized framing of prompts, not their benign planning content. After tracing the effect through two initial hypotheses, we identify the framing as its cause, show that rewording alone resolves it, and confirm the fix at full scale. However, the hypothesized link between unstructured free play and greater repair-time inventiveness does not replicate on the one controlled task. We discuss where multi-agent planning architectures offer measurable headroom and propose follow-up experiments involving weaker models, refusal dose-response ablations, and forced transformational repair to further test these findings.

---


### 47. [ToolHammer: Hijacking Agentic AI Tool-Calls via Rowhammer](https://arxiv.org/abs/2612.19419)

**<font color=#1a73e8>作者：</font>** Ahmad Tahmasivand, Mahmoud Nazzal, Chongzhou Fang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> An LLM agent can be compromised through its model or through its tool calls. Existing Rowhammer attacks corrupt only the model and need its internals in host memory. Closed-source API agents keep the model remote, yet their framework still stores tool endpoints in host memory. We propose ToolHammer, which flips one bit in an endpoint's hostname to redirect tool calls to an attacker-registered domain. In a web-search tool calling case study, this domain alters the real engine's results before relaying them. Across three frameworks, two models, and four benchmarks, ToolHammer yields attacker-chosen answers on 90.2% of targeted tasks and executes attacker code on 72.6% while keeping task accuracy near its clean level. Agent security must therefore cover the framework.

---


### 48. [Coherent Parallel Drafting for Speculative Decoding in Looped Language Models](https://arxiv.org/abs/2612.19421)

**<font color=#1a73e8>作者：</font>** Tianyi Zhao, Chen Chen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recurrent parallel drafting leverages the multi-token predictive capabilities of looped language models, yet its effectiveness deteriorates substantially under stochastic sampling. We identify refinement--sampling mismatch as a structural source of this inefficiency, whereby independently sampled drafts may diverge from the trajectory along which recurrent computation has accumulated. Our analysis reveals trajectory coherence as a critical link between predictive fidelity and decoding efficiency. Motivated by this insight, we introduce \textbf{C}oherent \textbf{P}arallel \textbf{D}rafting (\textbf{CPD}), which integrates coupled stochastic refinement into the native latent computation of looped models. We establish lossless decoding with stateful recurrent proposals under both token-level and block-level verification for arbitrary fixed refinement budgets. Extensive experiments demonstrate that CPD improves the utilization of recurrent computation and recovers a substantial portion of the greedy--sampling gap, without additional training or model forward passes.

---


### 49. [When Do Explicit Verifier Verdicts Help LLM Agents? Evidence Quality and Repair in Self-Correction](https://arxiv.org/abs/2612.19424)

**<font color=#1a73e8>作者：</font>** Ruide Yin, Nanyi Zhao, Chen Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents in generate-check-revise loops accept or revise their outputs based on reports from imperfect automated verifiers, yet how those reports are shown to the agent is usually an ad hoc choice. We show that this choice changes an agent's accept/rewrite decisions and the final outcome of the loop when the evidence is identical. Holding first attempts and verifier scores fixed, we vary only the presentation (no verifier output, raw scores and thresholds, or explicit verdicts, margins and cross-verifier agreement), cross it with a hidden degradation of the scores, and run the full revision loop in text detoxification and mathematical problem solving. In mathematics, explicit fields lowered false accepts by 10.7 points on intact scores and by 1.3 points once every score had been replaced; stating each verdict accounted for most of the gain without raising false rejects, and lowered terminal failure by 3.7 points. In detoxification, where the agent already used raw scores as well as the best fixed rule, showing verifier output lowered terminal failure from 0.70 to 0.47 and explicit fields changed single decisions by at most 3 points. The design separates presentation from evidence quality and single decisions from final outputs, and applies to other agents and verifiers.

---


### 50. [Open for All, Fit for One: LLM-Embeddings of Procurement Eligibility Requirements as Ex-Ante Corruption Risk Signal](https://arxiv.org/abs/2612.19432)

**<font color=#1a73e8>作者：</font>** Andrea Longobucco, Federico Ravenda, Felix Alshut 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Corruption in public procurement is mostly detected ex-post after a contract has been awarded. Yet the manipulation often takes place earlier, when eligibility requirements are tailored to the bribing firm. This may lead to single bidding, a widely used red flag for corruption risk. We test whether such manipulation can be detected ex-ante before firms apply. We use data on 4,718 Estonian open procurement procedures and combine structured metadata with textual data specifying the eligibility requirements. We encode the requirement texts with Qwen3-Embedding-8B, a state-of-the-art multilingual embedding model, and assess structured, text-only and combined feature sets across five classifiers, trained on earlier years and evaluated on later ones (2020-2022). We find that text embeddings increase the ROC-AUC significantly by up to 0.25 when comparing tenders in the same sector, where structured data alone cannot discriminate. This demonstrates that tender documents contain early-warning signals that can help prioritize monitoring and audits.

---


> [!TIP]
> 当前位于：**1-50**（第 1/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-486](./part-10.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
