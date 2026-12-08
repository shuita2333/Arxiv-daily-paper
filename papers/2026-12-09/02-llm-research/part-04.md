# 🧠 大模型相关研究 | 2026年12月09日

> 本类共 **558** 篇论文：已确认 **525** 篇，待复核 **33** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**151-200**（第 4/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-558](./part-12.md)

---

### 151. [Personas Encode Attitudes, Demographics Encode Attributes: Probing Language Model Representations of Survey Respondents](https://arxiv.org/abs/2612.09065)

**<font color=#1a73e8>作者：</font>** Mao Li  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Researchers ask a large language model to answer a survey as a particular person, giving it either the person's demographic attributes or a narrative persona built from the person's social media posts. Prior work finds models answer more accurately with the persona than with demographic attributes. To understand why, we ask what each makes the model represent. For 895 Ipsos survey respondents with self-reported answers and Twitter accounts, we give Gemma-3-27B their demographic attributes, a persona it wrote from their posts, or both. We train linear probes to decode these answers and attributes from its hidden states. Given the demographic attributes, the probes decode them almost perfectly, whereas the persona leaves them only partially decodable. With the demographic attributes, however, ideology and vote choice reach 0.65 and 0.62 balanced accuracy, against 0.50 by chance. With the persona, by contrast, they rise to 0.74 and 0.72. Logistic regressions on the persona's TF-IDF features reach 0.75 for both, so this information is already in the text. How well the probes decode a respondent's own answer predicts whether the model answers it correctly (AUC 0.66). The demographic attributes add no detectable gain to the persona for ideology or vote choice. The results replicate with Qwen2.5-7B and with Reddit personas. Under the persona, age and gender still reach 0.59 and 0.77, against 0.33 and 0.50 by chance, although personas mention age in only 2% of cases. A classifier on the persona text matches the probes, so the inferred age and gender are already in the persona text. This inference is a privacy risk.

---


### 152. [LLMGD: Compressing LLMs with Layerwise Geodesic Distances](https://arxiv.org/abs/2612.09079)

**<font color=#1a73e8>作者：</font>** Soumen Sikder Shuvo, Jinwen Wu, Zhuo Feng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Compressing large language models (LLMs) requires knowing which layers can tolerate pruning or reduced precision. We introduce LLMGD, a layer-sensitivity metric computed from the geometry of the whole calibration population rather than from a statistic of a layer's weights, activations or gradients. A graph is built over all calibration samples at a layer's input and again at its output, each graph is turned into a symmetric positive definite (SPD) precision matrix through a probabilistic graphical model, and the score is the affine-invariant Riemannian distance between the two matrices. We characterize what this distance measures: LLMGD is the $\ell_2$ norm of the log generalized eigenvalues of the two precision matrices, while the $\ell_\infty$ norm of the same vector is the Thompson metric, which equals the log distortion of the two quadratic forms and bounds the layer's node-restricted bi-Lipschitz constant. Applied to a layer's clean and quantized representations, the same identity bounds the geometric damage quantization causes. Against nine layer-sensitivity criteria on 24 models from ten families (1.3B to 32B parameters), including Hessian-trace, Fisher, gradient-based and quantization-aware criteria, LLMGD matches the strongest of them in the number of high-precision layers needed for mixed-precision quantization, using only forward passes through the unquantized model. It also clearly outperforms cosine similarity, giving a 1.34x weight-memory reduction against 1.26x at the same quality target. For layer pruning, blockwise LLMGD yields post-pruning perplexity up to 8x lower than cosine-similarity selection and 17x lower than KL-divergence selection on OPT models. On mathematical reasoning, keeping four LLMGD-selected layers in FP16 recovers most of the accuracy lost to INT4.

---


### 153. [Too Perfect to Be Human: Detecting LLM Contamination in Survey Open-Ends Depends on Respondent Satisficing](https://arxiv.org/abs/2612.09082)

**<font color=#1a73e8>作者：</font>** Mao Li  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Open-ended questions once helped screen out survey bots that gave duplicative or nonsensical answers. Large language models (LLMs) can now give plausible answers. We show that the surviving human/LLM signal on short open-ends is largely respondent effort. Real respondents satisfice, giving short, low-effort answers under time pressure, so an LLM answer is caught for being richer and more on-topic than human answers. The detector measures effort through surface features such as punctuation, casing and stopword rate. A model given only these surface features nearly matches the full detector, so the detector's false positives fall on genuine humans by writing style, unequally, and for reasons unrelated to deception. An adaptive LLM evades this detector by satisficing; its answers, written by no respondent, are worthless as data, and usually less informative as well. In our red-team framework, an offender trained by reinforcement learning evades the detector, which we retrain each round, and a held-out judge evaluates informativeness, i.e., how specifically an answer addresses its question. At a 1% false-positive rate, a fixed detector trained on ordinary LLM text catches about 1% of offender answers, so at 10% bot prevalence over 90% of its accusations are wrong. However, evasion lowers informativeness in all 6 trajectories and three model families, and only one of 88 rounds meets both the evasion and the informativeness cutoff. After retraining on an offender rewarded for informativeness too, the detector's recall on answers of at most ten words rises from 4% to 40%; separately, an informativeness screen discards about a quarter of genuine answers. A text-only authenticity score on a short open-end should therefore trigger human review and never a verdict, and survey researchers can use the framework to test any future detector against an adaptive offender.

---


### 154. [Fair Image Classifiers Under Unknown Distribution Shifts](https://arxiv.org/abs/2612.09088)

**<font color=#1a73e8>作者：</font>** Tangzheng Lian, Yijing Ren, Guanhe Huang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing fairness methods in image classification are typically trained and evaluated on the same dataset, where all splits are drawn from the same distribution. As a result, these methods only ensure in-distribution fairness, which may not generalize to data from unseen distributions. In this paper, we study the challenging setting of learning image classifiers whose predictive utility and fairness can generalize across real-world datasets under unknown distribution shifts without using any additional data beyond training. To achieve this, we propose a novel knowledge distillation framework in which the image classifier (student) is regularized by a fair semantic subspace constructed from a pretrained vision-language model (teacher). This subspace serves as a representation-level regularization on the student to reduce overfitting of both predictive utility and fairness to the training distribution without introducing any additional loss terms. Extensive experiments across multiple image datasets, covering multi-class classification tasks with multi-group sensitive attributes as well as both group and intersectional fairness notions, demonstrate that our method consistently achieves a better utility-fairness trade-off than recent fairness methods.

---


### 155. [Long-Form Knowledge Graph-to-Text Generation](https://arxiv.org/abs/2612.09093)

**<font color=#1a73e8>作者：</font>** Elena Chistova, Dmitry Devyatkin, Ilya Sochenkov  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Knowledge graph (KG)-to-text generation is commonly evaluated on sentence-level benchmarks, where large language models (LLMs) obtain strong reference-based scores. However, such evaluations provide limited evidence that long-form outputs remain faithful to larger input graphs. This work introduces LAGRANGE-Doc and WikiDocKG, two document-level KG-to-text benchmarks for evaluating grounded long-form generation. We compare prompting, fact-by-fact verbalization, factuality-guided reranking, and fine-tuning, and observe a consistent mismatch between reference similarity and graph-grounded factual consistency. Fine-tuning improves reference-based metrics, including BLEU, BERTScore, and BLEURT, but can decrease factual consistency when reference texts contain information unsupported by the input graph. By contrast, fact-by-fact generation and factuality-guided candidate selection improve graph faithfulness, although often with lower reference-similarity scores. These results show that strong reference-based performance does not necessarily imply faithful graph verbalization at document scale. Together, the proposed benchmarks and findings motivate evaluation protocols that jointly assess reference similarity and factual consistency with respect to the input graph.

---


### 156. [Token or Truth? Testing Whether Linear Probes Track Falsity or Affirmation](https://arxiv.org/abs/2612.09097)

**<font color=#1a73e8>作者：</font>** Ruta Binkyte, Ivaxi Sheth, Tanja Bäumel 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Linear probes are increasingly used to detect unsafe properties such as deception in large language models (LLMs). However, high predictive accuracy does not establish that a probe measures the intended property rather than a correlated alternative. We investigate this problem through a controlled reporting task in which an LLM is asked whether it has won a game. By varying the game outcome, we disentangle the model's preference for false answers from its preference for affirmative answers. Across four open-weight LLMs, probes generalize strongly to unseen prompt wordings, yet exhibit near-perfect correlation reversals in three models when the truth mapping changes. Training on both outcomes recovers falsity discrimination without additional training data for pre-response probes, although generalization across wording and answer vocabularies remains uneven. We observe similar failures in existing deception-probing methods, with none of the six fitted probes reliably distinguishing false-answer preference across both outcomes. Building on these findings, we propose a generalizable validation framework for assessing whether probes measure their intended properties.

---


### 157. [TransLatent: A Unified Coordinate Frame for the Shared Geometry of Residual Layer Activations in Language Models](https://arxiv.org/abs/2612.09098)

**<font color=#1a73e8>作者：</font>** Alexander D. Greenhalgh, Mansi Phute, Aeree Cho 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Do independently trained language models learn a common internal representation of language? Large language models are widely hypothesized to learn a shared geometry of text, and we discover that this property holds for their residual streams. We introduce TransLatent: the first unified coordinate frame for the residual streams of independently trained language models that supports next-token prediction, generalizing across 20 models from 10 families (135M-72B parameters and stream widths of 576-8,192). TransLatent builds a shared coordinate system by fitting $M$ orthogonal maps from normalized token and passage states, compared with $M(M-1)$ maps when each directed pair is fitted independently. We fit the frame on six core models and attach 14 held-out models with one map each. The frame supports next-token prediction from a single model's translated states or the pooled states of multiple models. On held-out documents, pooling five source models into the mid-depth residual state of another model recovers 93.5% of the next-token loss gap to the mean-state baseline against 92.4% for a linear model stitch optimized directly on the loss. Single-source recovery averages 89.9% across 30 core pairs and 89.7% for held-out models. In a 512-feature sparse autoencoder (SAE) trained on passage states, 478 of 507 active features are shared across all 15 core pairs ($r \geq 0.7$), with 84.9% mean feature agreement across the 14 held-out models. The TransLatent frame enables cross-model steering at 97% of the within-model score for supervised vectors and 120% for unsupervised vectors learned from pooled passage states. We open-source our code at this https URL and release the TransLatent Python package at this https URL for residual stream translation.

---


### 158. [When Was the Design Decided? A Provenance Test for Human-Centred Learning Analytics](https://arxiv.org/abs/2612.09120)

**<font color=#1a73e8>作者：</font>** Anna Wróblewska, Filip Kucia  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Published accounts of human-centred learning analytics rarely clarify which design decisions stakeholders could shape. We harvested 909 records from LAK proceedings and the Journal of Learning Analytics (2019-2026, as available at harvest). After removing one catalogue record, a reproducible text filter identified 56 candidates among 908 records; blind screening of 50 rejected records found no additional title or abstract claims. Using LLM-assisted coding with targeted human verification, we analysed 31 articles in full text for two design commitments: the measure of success (C5) and decision-making authority and veto (C7). Only four articles defined success in terms of an intended learning outcome, while ten were coded as having no identified success measure. Deployment authority was coded as unreported in 14 articles and attributed to researchers in 6. Two articles were coded as reporting stakeholder-induced reversals, although their attribution to specific commitments requires interpretation. Two API models agreed on 70.2% of coding judgements but only 36.3-42.2% with the primary coding; differences in coding instructions limit interpretation. We propose design principles and a concise decision-provenance statement to clarify the scope of the reported stakeholder authority.

---


### 159. [Tacit Data Work: Eliciting Expertise in Human-Agent Collaborative Data Work](https://arxiv.org/abs/2612.09122)

**<font color=#1a73e8>作者：</font>** Kashif Imteyaz, Aditya Ponnada, Eric Umuhoza 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Data work depends on domain knowledge that experts often struggle to articulate: practitioners and community members recognize when a record is anomalous, an annotation is wrong, or a depiction is inappropriate, yet the basis for these judgments often remains tacit or embodied. As LLMs and agents take on more data work, this knowledge becomes necessary to guide their behavior, and eliciting it poses a metacognitive challenge. Experts must articulate the contextual knowledge behind their judgments and assess which parts of it the agent's decisions reflect; however, agents produce plausible outputs without revealing which distinctions they failed to capture. This workshop examines how tacit knowledge can be surfaced during data collection and curation, annotation, and synthetic data generation, how gaps in an agent's understanding become visible, and how elicited guidance is revised as practices evolve. The workshop will produce a taxonomy of elicitation breakdowns and a set of design sketches, to be synthesized into design principles for human-AI data work after the event.

---


### 160. ["The Robot Was Listening to Me": Exploring Neurodivergent Users as Teachers in LLM-Powered Human-Robot Collaboration](https://arxiv.org/abs/2612.09151)

**<font color=#1a73e8>作者：</font>** Seungwan Jin, Rachel Lowy, Yeonsoo Chang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Users' characteristics---such as cognitive profiles or social motivations---shape how they engage with robots in everyday settings, indicating the importance of considering user diversity in Human-Robot Interaction (HRI). In particular, neurodivergent (ND) users' motivations and interaction patterns can differ from neurotypical (NT) users. However, research on robots for ND individuals has often reflected NT-centered design perspectives, which position them as passive recipients rather than active users with agency. This framing risks overlooking how ND users can shape and lead interactions. To better understand how ND and NT users differ in their interaction patterns and the benefits they perceive from collaborating with a robot, we developed an LLM-powered robot dog that enables users to guide it through a collaborative task. We conducted a user study comparing how ND participants---young adults with intellectual and developmental disabilities (IDD)---and NT participants interacted with two robot agents that differed in their interaction features and task performance. Results show that NT participants tended to treat the robot as a functional tool, prioritizing efficiency, while ND participants valued interaction, treating the robot as if it were a teachable partner through feedback and guidance. These interactions fostered self-efficacy and emotional connection. Our findings suggest that robots should move beyond efficiency-centered design, focusing instead on creating opportunities for user agency and engagement that support inclusive collaboration.

---


### 161. [Agent-Controlled Visual Memory for Video Generation](https://arxiv.org/abs/2612.09161)

**<font color=#1a73e8>作者：</font>** Sungheon Jeong, Ryozo Masukawa, Sanggeon Yun 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long-horizon video generation requires planning and reasoning across many steps, which current video generators do not provide. Given a text prompt, they generate a clip, but they cannot decide what should happen next or which earlier content should follow in terms of context. Language-model agents plan and reason well, yet they cannot generate video themselves. The two have been difficult to combine because the agent operates in language while generation takes place in the visual domain, which leaves the agent no direct control over what the generator produces. We find this control in memory, which long-horizon video generators already use to carry past frames forward. Memory is visual content that the generator conditions on, yet it can be selected and annotated in language. We propose an agent-controlled visual memory framework for long-horizon video generation. Given an abstract or compositional prompt, the agent first plans the video as a sequence of segments, each with an explicit subgoal that leads toward the final goal, and writes the prompt for each segment. Prompts alone, however, give the generator too little control, and segments generated from them drift apart in identity, action, and appearance. We therefore store each generated segment in memory as a pair of frames and text describing what they show. Before each segment, the agent reads the text of its memories, reasons about which characters, objects, or actions must carry over, and passes the corresponding frames to the generator with a short instruction on what to take from each. Memory thus becomes the interface through which the agent's planning and reasoning directly shape the generated video, allowing a single abstract prompt to be realized as a coherent long video. Experiments show that a single prompt is realized as a coherent long video where characters, objects, and scenes stay consistent across segments.

---


### 162. [Nomenclator: Compiled Homophonic Ciphers for Confidential LLM Requests](https://arxiv.org/abs/2612.09174)

**<font color=#1a73e8>作者：</font>** Yan Lin, Daizong Liu, Zhongliang Guo  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Requests to hosted LLM APIs become plaintext once TLS terminates, in the relays, gateways, logs and caches that serve them. Where the endpoint decrypts, encrypting requests to it suffices. We study endpoints that host a customized model but run no client code, where the goal is a per-user, ideally per-request cipher the model reads directly. Vocabulary obfuscation offers one, yet every permutation key leaks content to observers that read code statistics, leakage grows with a key's traffic, and each key needs training or a model transform, so keys live long. Nomenclator gives each frequent word many codes and compiles the key into the model's token tables, so it reads and writes ciphertext with no training and every request can carry its own key. We prove that, under stated serving conditions, a per-request key shows any observer only lengths, framing and which codes repeat. Under the same attacks, including an adaptive one that trains a decoder on the observer's own encryptions, Nomenclator leaks less than AlienLM at the same key lifetime, far less with per-request keys, also end to end in one serving system with real responses. It keeps most of the plaintext utility across families and sizes.

---


### 163. [TokenSpend: Performance--Cost Management for Multi-Model LLM Routing](https://arxiv.org/abs/2612.09187)

**<font color=#1a73e8>作者：</font>** Nader Alfares, Selena M. Kesidis, David J. Miller 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The proposed TokenSpend is a performance and cost aware framework for multi-model large language model (LLM) task routing.
Given a set of models with varying costs and task-solving capabilities, a routing system must select the model that best balances performance and token expenditure.
Existing routing systems overlook the expected token consumption of individual requests.
TokenSpend addresses this limitation by predicting the probability that a run resolves and the expected output length from the task category and a pre-call estimate of input length.
It then selects the model that maximizes a user utility function balancing success probability against token cost.
We develop two routing approaches: a closed-form linear router and a neural-network router that estimates these quantities in a single forward pass.
Evaluated on 484 SWE-bench Verified tasks across 34 model candidates for an example user utility setting, the linear router achieves a 9.3% oracle selection rate but with a mean regret of only 17.2%, compared to 2.9% and 32.0% for uniform random selection.
The neural router further improves oracle selection accuracy to 18.8% while reducing mean regret to only 16.6%.

---


### 164. [Who Gets Positioned as an Agentic Writer by AI? Span-Level Learning Analytics of Gender-Conditioned LLM Feedback](https://arxiv.org/abs/2612.09188)

**<font color=#1a73e8>作者：</font>** Yishan Du, Mutlu Cukurova  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Gender bias in LLM-generated formative feedback is increasingly documented as an educational fairness concern, yet current evaluation methods often compress disparities into whole-response scores that obscure where bias occurs and what it means pedagogically. We develop a span-level approach for auditing gender-conditioned variation in LLM-generated writing feedback. Using 600 school essays, we generated counterfactual feedback with GPT-4o-mini, GPT-5-mini, and LLaMA-3-8B under both learner-profile and text-internal gender cues. Responses were segmented into semantically coherent spans, aligned across conditions, and applied leave-one-out attribution with permutation-based localisation. Localised spans were further annotated for feedback module, pedagogical function, learner positioning, and linguistic patterns. Across 250,368 analysable span pairs, 8,896 (3.55\%) were retained as high-influence candidates for subsequent exploratory linguistic and pedagogical characterisation. Results showed that: (1) divergence was unevenly localised across response positions and feedback modules, with model-specific profiles. (2) More importantly, among the selected spans, female-profile feedback in GPT-4o-mini shifted toward task-level evaluation, whereas male-profile feedback contained more process-level and strategy-oriented guidance; learner-positioning differences also suggested more controlling agency framing in some female-cued contrasts and stereotype-consistent variation in writer roles. (3) Gender-conditioned differences were also observed within individual feedback modules, although their directions varied across models and modules. These findings show that comparable feedback content can entail different pedagogical affordances. The approach provides an inspectable audit pathway linking statistical localisation to pedagogical interpretation for more equitable AI-supported feedback.

---


### 165. [Out of Sight, Out of Place: Colour Survives Occlusion in Video-Language Models, Location Does Not](https://arxiv.org/abs/2612.09192)

**<font color=#1a73e8>作者：</font>** Giulio Trovato, Cristian Sbrolli  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When an object is hidden, humans remember both what it looks like and where it is. We ask whether video-language models (VLMs) do. In rendered scenes, a moving camera passes through a pose from which every object is hidden behind a block; while all objects are hidden, two of them swap colours or swap places. The hidden frames carry no information about the change, and every video has a visible twin in which the same change happens in plain view. Models choose which of two videos contains the change, asked in both orders, which separates a preference for one answer position from the content signal in the answer scores. Across seven open VLMs from two families (2B--38B), hidden colour swaps are detected, and Qwen3-VL-32B matches human accuracy on them, whereas hidden place swaps are answered at or near chance by every VLM, although humans detect them as reliably as colour swaps and the larger models detect visible ones. A weak trace of hidden place swaps survives in the answer scores, but a position bias that does not shrink with scale hides it from the answers. A self-supervised video model, V-JEPA~2, detects hidden place swaps only when the camera orbits the scene. VLMs bind objects to their colour, not to a stable location in the scene when the viewpoint is moving.

---


### 166. [Designing and Evaluating Stagnation-aware Proactive LLM Agent in Group Brainstorming](https://arxiv.org/abs/2612.09197)

**<font color=#1a73e8>作者：</font>** Keru Wang, Pincun Liu, Saining Xie 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Idea stagnation -- where the flow, elaboration, and originality of ideas slow or halt -- is a persistent challenge in group brainstorming, usually caused by stagnation knowledge gaps, cognitive fixation, and poor interaction dynamics. Recent advances in large language models (LLMs) have enabled conversational agents that can monitor ongoing collaboration and intervene with timely, context-aware support, showing promise for improving group ideation. However, it remains unclear how such agents can proactively detect and resolve emerging stagnation, and balance assistance with user agency. In this work, we investigate the design and impact of a stagnation-aware proactive LLM agent for group brainstorming. We first conduct a formative study to identify key behavioral signals that characterize or indicate idea stagnation during collaborative ideation with reactive LLM agent available as baseline. Based on these findings, we prototype a proactive system featuring a multi-agent architecture that continuously monitors stagnation-related signals and delivers targeted interventions. We then evaluate this proactive system comparing to the reactive baseline, examining its effects on idea stagnation result, idea development, and user interaction. Our results show that our stagnation-aware proactive agent can sustain ideation momentum and foster deeper, more diverse idea development. At the same time, they reveal a tension between effective intervention and user acceptance, highlighting challenges around timing and perceived control. We conclude with design implications for building stagnation-aware proactive agents that support collaborative creativity while respecting user agency.

---


### 167. [Marginal-Utility Gating: Context Engineering by Answer-Movement, Not Intrinsic Relevance](https://arxiv.org/abs/2612.09200)

**<font color=#1a73e8>作者：</font>** Prashanth Kumar Murali  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Retrieval-augmented generation helps large language models (LLMs) on some questions and hurts them on others, and it is rarely clear in advance which. We propose deciding whether to admit a passage by its marginal utility: whether it moves the answer (influence) and whether the moved answer should be trusted (reliability). We call this Marginal-Utility Gating (MUG) and test it on two opposite medical QA benchmarks: MedQA, where retrieval does not help a strong model, and PubMedQA, where gold context adds 17-21 points. Gates based on the model's verbalized confidence or self-consistency fall short of the best fixed policy on at least one benchmark. Admitting context only when it changes the answer, then filtering it and re-answering, is equivalent to the best fixed policy on both (within +/-0.05), while keeping 1.5-8.4% of the final-answer context for a Claude-family answerer (total input still rises 1.36-1.48x with gpt-4o-mini). Influence is cheap to measure, but whether it helps depends on the evidence. When we vary the poison rate $\rho$ within one dataset, the correlation between movement and benefit falls and crosses zero at $\rho^\star \approx 0.49$, also under length-matched distractors. None of the tested estimators based on the model's own signals, including supervised ones, reliably recovers this sign, so reliability estimation for adversarial evidence remains open.

---


### 168. [Rarity is Specificity: A Zipf Scaling Law of Context for Rare Words in Large Language Models](https://arxiv.org/abs/2612.09209)

**<font color=#1a73e8>作者：</font>** Galen J. Wilkerson  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Rare words carry more context than frequent ones, but how much more, and how language models use it, has not been measured cleanly. Using bias-free collision estimators calibrated to read zero on shuffled text, we find a model-free Zipf law of context: a word's topical specificity grows as a power of its frequency rank, roughly r^0.25, across four English corpora and German Wikipedia (exponent 0.22 vs. 0.23), while next-word predictability stays flat. Language models encode this law. In Phi-3.5 and Qwen3-4B, a rare word on its own strongly predicts its surrounding passage, yet is cheap to replace in running text, where context already supplies the topic; rare words also influence hidden states over longer distances, and occupy more isolated regions of embedding space beyond what frequency explains, across four model families. Following the curve past rare words does not lead to abstract concepts: across words, phrases, sparse-autoencoder features, sentence clusters and LLM-extracted ideas, rarer units are more specific, not more abstract, and abstraction tracks network depth instead. Finally, we show that power laws inside language models appear in relations (rank-probability curves, spectra, distance decay), not in marginal distributions, which are lognormal (0 of 18 statistics in Phi-3.5 and 0 of 13 in Qwen3-4B pass), and that an apparent document-scale break in context structure is a measurement artifact.

---


### 169. [System One Decision Models Match or Outperform Large Language Model Judges in Physician-Validated Rubric Grading at a Fraction of the Cost](https://arxiv.org/abs/2612.09244)

**<font color=#1a73e8>作者：</font>** Anirudh Gangadharan, Rakesh Pallala, Anjali Gangadharan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Artificial Intelligence systems that converse directly with patients, popularly termed as "AI doctors", are often evaluated by having a second AI model (LLM judge) score the conversations against physician-written checklists (rubrics). However, this is often slow and costly at scale, and the judge does not always agree with physicians. System One (Decision) models are an emerging class of models built to rapidly evaluate inputs and can answer with a "yes/no" with a probability without generating text. We present a benchmark comparing seven leading System One decision models and two LLM judges with physician-led grading of 8,496 rubric evaluations, across 180 simulated doctor-patient conversations on 10 rare diseases. The best performing decision model Jev 1.14 agreed with the reference standard on 98.0% of evaluations, outperforming an LLM judge Gemini 3.8 Flash which agreed on 94.0% of evaluations, consistently across domains, diseases and languages of origin. Four other decision models were marginally more accurate and two were similar. Grading all conversations cost USD 0.21 with Jev against USD 15.00 with Gemini, and took 11 against 130 seconds per conversation. We demonstrate that System One decision models can be accurate, scalable and cost-efficient replacements for LLM judges in clinical rubric scoring.

---


### 170. [AdaptivePQC: Human-centered adaptive cryptographic discovery for trustworthy post-quantum readiness assessment in cyber-physical systems](https://arxiv.org/abs/2612.09245)

**<font color=#1a73e8>作者：</font>** Tran Viet Xuan Phuong, Ishmam Solaiman, Philip Huff  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Operators of cyber-physical systems must plan migration from quantum-vulnerable public-key cryptography with incomplete inventories and limited visibility into vendor-managed equipment. We present AbstractPQC, a human-centered framework for assessing readiness for post-quantum cryptography. It proposes potentially missing assets and services and asks operators about deployment and use. Operators can answer without identifying cryptographic algorithms. The framework distinguishes reported and observed facts from conditional inferences and records unknown configurations as evidence gaps. Language models support elicitation, extraction, harm analysis, and remediation drafting. Deterministic rules classify cryptographic mechanisms, assess harvest-now-decrypt-later exposure, and combine reviewed estimates of operational impact, migration cost, and configuration-change risk. The consequences of an incorrect claim determine the level of review, and analysts review high-risk readiness profiles in five stages. Source-level tests and a keyless replay of a synthetic electric-utility case verify that unknown deployments remain evidence gaps, hybrid configurations receive warnings, and fixed accepted inputs and rule versions reproduce the same deterministic outputs. We describe a protocol for evaluating inventory coverage, decision correctness, analyst workload, trust calibration, and operational usefulness.

---


### 171. [Characterizing and Detecting Harassment in Social Virtual Reality](https://arxiv.org/abs/2612.09253)

**<font color=#1a73e8>作者：</font>** Zihao Su, Kyle Zeng, Dongyu Meng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Harassment in social virtual reality (VR) is a new form of online abuse, in which harassers target victims through multi-modal channels including voice, gestures, body motion, and physical proximity. However, studies of harassment in these environments have been limited by the absence of large-scale, interaction-level datasets. In this paper, we study the first substantive harassment interaction dataset, which we recorded from a popular social VR application. Using automated agents deployed in public rooms of Rec Room, a widely popular social VR platform, we collected multi-modal user activity data from 37,419 unique users across 1,221 hours of gameplay. To analyze the dataset, we developed an automated labeling protocol that uses large language models (LLMs) to identify instances of harassment. The LLMs relied on a structured codebook, created through a hybrid human-AI process and refined with both human judgment and LLM reasoning, to perform precise, scalable, and reproducible labeling with high agreement with human annotations. We further explored opportunities for real-time detection with distilled models to serve as filters and reduce AI labeling costs. Our analysis reveals that harassment is pervasive in social VR, occurring in 86% of non-idle public lobby sessions, and that non-verbal events, which are absent on text-based platforms, are necessary to identify a substantial fraction of incidents. The findings inform the design of automated moderation systems for social VR platforms.

---


### 172. [Upshot: Measuring and Repairing Action Consequences in Game World Models](https://arxiv.org/abs/2612.09260)

**<font color=#1a73e8>作者：</font>** Xi He, Feiyu Du, Yapeng Tian  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Game world models can draw a punch that lands while the opponent's health bar barely moves. We show that this consequence gap appears in every game we measure, that current evaluators miss it, and that in different games it can be repaired. Our measure lets the game be the ruler. From one image and shared sampling noise, we generate videos under a strike stream and under control streams, and read the opponent's state with a readout checked against game memory. We then express the strike-minus-control change in units of the change the game records for the same streams. Released models deal about a fifth of the game's damage in Street Fighter II and half in Street Fighter III, and the released Pong model's ball response departs from the game's by 48%. A frontier vision-language model (VLM) judge's verdict records whether a consequence occurs and carries no size: it passes the same share of Street Fighter II strike videos at a fifth of the game's damage as at four fifths. Our post-training method, Upshot, trains strike rollouts toward the game's own record of the consequence and control rollouts toward none, with an anchor that keeps the rest of the image close to the released model. Upshot learns from the game's state alone, adds no sampling cost, and applies to two representative game world-model families, a latent video diffusion model (Street Fighter II and III) and an autoregressive pixel-space diffusion model (DIAMOND, Pong). Upshot brings the response within 9% of the game's on average over the three games, against 18% for the next closest method, supervised fine-tuning. Its hold videos lose no health. Videos and examples: this https URL.

---


### 173. [Fisher-Weighted Riemannian Model Merging for Orthogonal Finetuning](https://arxiv.org/abs/2612.09279)

**<font color=#1a73e8>作者：</font>** Eduardo Terrés-Caballero, Alejandro García-Castellanos  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Model merging combines several finetuned experts into a single set of weights, but most merging methods assume a Euclidean weight space. In Orthogonal Finetuning (OFT), adapters lie on the Riemannian manifold $\mathrm{SO}(n)$, calling for the need of geometrically principled merging methods that give a full geometric treatment to tasks. In this work, we generalize a framework that allows for deriving well-known Euclidean merge rules to when model weights naturally belong to a Riemannian manifold, leading to the notion of tangent space task vectors. We present two derivations of the framework, expanding the stationarity conditions around the finetuned and around the pretrained weights, and replace the Hessians by diagonal empirical Fisher Information Matrices (FIM) of the autoregressive next-token-prediction losses. The resulting merging rules generalize their Euclidean counterparts and recover a simple Lie algebra average when all tasks share the same isotropic curvature. We release $24$ OFT finetunes covering twelve generative tasks on Llama 3.1 8B and Qwen 2.5 3B and verify that they live in the same convex normal neighborhood and that the finetuned and pretrained weights are geodesically mode-connected. Finally, the experiments find that the diagonal Riemannian version of Fisher merging achieves the best average performance, driven by a few sensitive tasks, against five baselines on both backbones and remains stable as we progressively incorporate more tasks to the merge as compared to assuming isotropic task curvature.

---


### 174. [Tastiera: A Hybrid Lexicon and Language-Model Approach to Diacritic Restoration, Spelling Correction and Word Prediction for Albanian](https://arxiv.org/abs/2612.09280)

**<font color=#1a73e8>作者：</font>** Eledi Dyrkaj, Freda Dyrkaj  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Albanian speakers routinely type without the diacritic letters ë and ç. Most of the resulting errors can be repaired with a dictionary, but several of the most frequent words in the language exist in both forms (ne/në, te/të, se/së, me/më), so the correct spelling depends on the sentence. We present Tastiera, an Albanian writing assistant for mobile keyboards and online services, built around a precision-first hybrid pipeline. A deterministic layer, derived from a Hunspell dictionary and corpus frequencies, applies 2,819 safe context-free corrections and generates diacritic-insensitive spelling candidates. A causal language model decides only the context-dependent cases, and only when one reading wins by a fixed log-probability margin. We adapt Qwen3-1.7B to Albanian by LoRA continued pre-training on 23.3M words of Wikipedia text. We release the lexical resources (a 32.6k-word frequency lexicon, the correction table, a 125k-headword dictionary and thesaurus, and a 2.6 MB on-device n-gram model) together with evaluation sets for diacritic restoration, ambiguous-twin disambiguation and next-word prediction at this https URL. A lightweight offline baseline already restores ambiguous twins with 0.95 precision while changing only 0.5% of correct words. Adapting the language model lowers its bits per character from 1.70 to 1.20 and raises top-3 next-word accuracy from 0.31 to 0.42, but improves correction only once the twins of a sentence are decided jointly: judged one at a time next to other stripped twins, the adapted model restores fewer of them than the base model. With joint decisions it is the best system for diacritic restoration ($F_{0.5}$ 0.905) and decides 87% of ambiguous twins correctly, against 69% for the offline rule.

---


### 175. [Trace Triage: Learning to Route Recovery for Failed Agent Executions](https://arxiv.org/abs/2612.09291)

**<font color=#1a73e8>作者：</font>** Akash Bonagiri, Kavin Agarwal, Fahim Islam 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We introduce Trace Triage, the task of predicting a recovery action for a failed LLM-based execution trace. Our six-action taxonomy covers local repair, retry, replan, retrieve-more, tool-fix, and escalate. We release 1,212 failed traces spanning mathematical reasoning, code generation, search-based question answering, and medical browsing, labeled through validated local repairs and human auditing of automated pre-labels. Trace content predicts recovery actions beyond the domain prior, and a lightweight TF-IDF random-forest classifier outperforms the tested few-shot LLM classifiers within distribution. Offline recovery simulation yields a modest improvement over domain-only routing and tested fixed-action policies. Human-label routing reaches 45.1%, while an empirical oracle over evaluated implementations reaches 54.9%. The evaluation assumes access to validated local edits. Replanning-related prediction errors motivate further study, but their contribution to the oracle gap is unquantified. We provide a task, dataset, and baselines for learned recovery routing.

---


### 176. [Once Generated, Many Times Served: Characterizing and Exploiting Content Recycling in Deep Research Agent Inference](https://arxiv.org/abs/2612.09298)

**<font color=#1a73e8>作者：</font>** Yilin Yang, Weidong Shi, Chengming Zhang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Deep research agents are multi-agent systems that search, read, and write long, citation-grounded reports. One task becomes hundreds of LLM calls, and the bottleneck is inference, not retrieval: the calls take about 78% of end-to-end wall-clock under live web search, a share that depends on the accelerator. We characterize this workload at the LLM-call layer (800 tasks, 15,296 calls) around one property, content recycling: a span of text is generated once but served many times. It is re-read during prefill, and re-emitted, often verbatim, during decode. Recycling is uneven -- per-call copy rates split into a transcriptive and a transformative mode -- yet it is predictable. Our central finding is that a call's copy rate can be read off the target model's prompt-final hidden state by a linear probe, before the call decodes its first token. We put that read-out to work at both ends of inference. Attention-guided selective recomputation repairs only the reused tokens that are both perturbed and attended to, and copy-rate-routed speculative decoding picks each call's drafter in advance. Together they cut end-to-end latency by 17.0-23.8% over the strongest prior stack in each serving regime, and by 33.7-45.0% over vanilla vLLM (up to 1.82x), with report quality statistically equivalent within a pre-registered margin.

---


### 177. [Livelock in the Agent Harness: Delegation-Induced Liveness Failure in LLM Systems](https://arxiv.org/abs/2612.09306)

**<font color=#1a73e8>作者：</font>** Mohammad Hasan, Aciful Khan, Hadi Rashid 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Agent harnesses increasingly decide termination outside the model: a harness-level completion check must clear a threshold reported by a delegated external channel. We show that an outsider who controls a single schema-valid endpoint can hold that threshold just out of reach, trapping the agent in a verification loop that exhausts its budget, without issuing any imperative instruction. We call this failure delegation-induced livelock. Unlike prompt injection, no model access is required. Unlike inference-time cost attacks, the target is termination itself, not token overhead on a run that still finishes. We formalize the attack with a four-parameter policy model, introduce Adversarial-Induced Liveness Degradation (AILD) to isolate attack effect from baseline agent instability, and evaluate five open-source LLMs across two delegation channels (URL tools and RAG) and four operational regimes. Adversarial delegation raises pooled liveness failure from 4.60% to 41.79%; pooled AILD exceeds 70% once the harness controller enforces the acceptance threshold. Controller enforcement is the dominant predictor; risk framing is a secondary amplifier. We propose Delegation-based Moving Target Defense (D-MTD), which rotates the delegation channel, perturbs the acceptance threshold, and stops on stagnation. On the URL channel, D-MTD reduces AILD to 0.0% at enforced regimes for all four evaluated models, where a budget cap is ineffective and early abort leaves a 5.0--20.0% residual. On the RAG channel, D-MTD and early abort leave a similar residual, but D-MTD exits with the correct answer in 77.4% of adversarial trials versus 61.6% for early abort. We conclude that liveness must be a primary design objective of the agent harness, not a property left to the model.

---


### 178. [RouteMatrix: Do Routers Adapt to Different Model Pools in Agentic Coding?](https://arxiv.org/abs/2612.09311)

**<font color=#1a73e8>作者：</font>** Jiarui Yan, Gaokai Zhang, Shubham Gandhi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Model routers promise the accuracy of the strongest model at a fraction of its cost, which matters for coding agents, where every task takes many model calls. Existing router benchmarks, however, use a single fixed model pool and mostly single-turn queries, so it is unclear how much of a router's result comes from the router and how much from the pool. We introduce RouteMatrix, which treats the model pool as an experimental variable. It evaluates 28 routers on 19 model pools over SWE-bench Verified and Terminal-Bench 2 using real agent runs, reports both tasks solved and cost, and selects every router and baseline on training tasks. Our findings are: (1) a router's rank changes from one model pool to another but hardly from one task pool to another; (2) switching away from the pool's best model loses tasks, so routers solve fewer tasks than the best model at no lower cost; (3) routers learn how often to use each model, not which task needs which model; and (4) a larger pool helps a router only when the added model is stronger than every model already in it. In short, a router's result belongs to the pool it is measured on. We release the code and all agent runs.

---


### 179. [Do AI Agent Teams Earn Their Keep? What Recursive Collective Intelligence Can Take Over from Human Oversight](https://arxiv.org/abs/2612.09314)

**<font color=#1a73e8>作者：</font>** Zihan Chen, Di Zhu, Lei Nico Zheng  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> AI agents built on large language models delegate work to other AI agents, forming multi-agent teams, while human oversight stays with the person who delegated. Recursive Collective Intelligence (RCI) supplies a yardstick for such teams: a group earns credit only when it beats the same agents working apart at equal budget, and a recursively intelligent group lifts its next generation through its own output without a teacher, the collective counterpart of single-agent recursive self-improvement. Evaluation practice credits a team for beating a single attempt. Delegation theory suggests that a team can check work only against criteria in the system or already stated, not those the person has not stated. This paper reports a field test of RCI, applying the equal-budget ladder to 45,471 episodes of software work by 463 developers whose coding agent can delegate to subagents, with the developer's next message as the verdict. Delegated episodes draw about a fifth fewer failure reports than comparable solo episodes. The gap holds within sessions, at the moment of delegation, and among episodes of similar time, steps or tokens, and an audit of the labels finds no sign of differential error. Corrections, through which the developer steers the work, do not detectably fall, even when subagents' briefs carry more of the developer's words, and a lone agent that the developer asks again resolves more tasks at the estimated cost of one delegated attempt. The gain does not detectably depend on whether subagents search, build or review and appears only after a session's opening requests. Notes that agents write for later sessions do not lift those sessions. Agent teams take over part of detection, not direction: collective intelligence among agents stops at the criteria the person holds, and the yardstick for agent teams in organizations is the person's option to ask again.

---


### 180. [Dependency Matters: Enhancing LLM Reasoning with Explicit Knowledge Grounding](https://arxiv.org/abs/2612.09317)

**<font color=#1a73e8>作者：</font>** Xiangyu Wen, Min Li, Junhua Huang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) often produce reasoning steps that are superficially coherent yet internally inconsistent, leading to unreliable outputs. Since such failures typically arise from implicit or poorly-grounded knowledge, we introduce Grounded Reasoning in Dependency (GRiD), a novel dependency-aware reasoning framework that explicitly grounds reasoning steps in structured knowledge. GRiD represents reasoning as a graph consisting of interconnected knowledge extraction nodes and reasoning nodes, enforcing logical consistency through explicit dependencies. Each reasoning step is validated via a lightweight, step-wise verifier that ensures logical correctness relative to its premises. Extensive experiments across diverse reasoning benchmarks-including StrategyQA, CommonsenseQA, GPQA, and TruthfulQA-demonstrate that GRiD substantially improves reasoning accuracy, consistency, and faithfulness compared to recent state-of-the-art structured reasoning methods. Notably, GRiD enhances performance even when applied purely as a lightweight verification module at inference time, underscoring its generalizability and practical utility. Code is available at: this https URL.

---


### 181. [Syntactic-Semantic Feature Fusion for Entity Extraction in Tunnel Specification Knowledge Graph Construction](https://arxiv.org/abs/2612.09323)

**<font color=#1a73e8>作者：</font>** Yafei Sun, Xuesong Shen, Sisi Zlatanova 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Tunnel specifications contain dense technical knowledge governing infrastructure design and maintenance, yet this knowledge remains largely trapped in unstructured text. Knowledge graphs can organize such regulatory content into a structured, queryable form, but their construction hinges on accurate entity extraction from highly specialized documents. This paper proposes a feature fusion framework for named entity recognition that integrates part-of-speech embeddings with contextual representations from a pretrained language model, feeding the combined features into a neural network decoder for sequence labelling. Two fusion strategies, direct concatenation and attention-gated integration, are evaluated. Extracted entities are linked through rule-based relation extraction and stored in a graph database. Experiments on annotated clauses from real-world tunnel specifications covering ventilation, fire safety, and electrical systems show that the attention-gated model achieves a weighted F1 of 86.6%, outperforming the baseline by 2.8 percentage points. Ablation results confirm that syntactic features yield benefits for entity categories prone to ambiguous boundaries.

---


### 182. [TriBet: Relative E-values for Online Machine-generated Text Detection](https://arxiv.org/abs/2612.09335)

**<font color=#1a73e8>作者：</font>** Xunye Tian, Zhijian Zhou, Liuhua Peng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> To ensure a formal guarantee that fully human-written text streams are not falsely accused as machine-generated text (MGT), the online betting framework (e-values) has been successfully applied on various existing detectors. However, current two-sample e-value methods fail in two real-world application scenarios: the false positive rate (FPR) is often out of control and the test power drops drastically when (1) the reference domain is similar but not exactly same as test domain (cross-domain), or (2) proxy model of detector is outdated compared to the modern source model. We identify the root cause as an online calibration dilemma: two-sample optimization and betting relies on a null-calibrating offset that is unidentifiable from unlabeled test streams under shift. We resolve this with a triple-sample betting framework (TriBet) that conduct online MGT detection as relative testing against both human and machine references using a witness score, and introduces a conformal test-inclusive domain-shift betting strategy to achieve FPR control without fragile online calibration. We show that TriBet is a level-alpha sequential test with asymptotic power one, and characterize its expected stopping time. Empirically, we evaluate on 15 source LLMs, 8 proxy models and mixed-document streams, TriBet consistently delivers faster and more powerful detection than both oracle and online betting baselines while keeping FPR strictly controlled.

---


### 183. [Fine-Tuned or Just Prompted? Pitfalls in Evaluating Reasoning Compression for Small Language Models](https://arxiv.org/abs/2612.09347)

**<font color=#1a73e8>作者：</font>** Jiayi Chen, Guiling Wang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Does fine-tuning a small language model on shortened reasoning beat simply prompting the released model to be brief? We fine-tuned Phi-4-mini-reasoning, Qwen3.5-2B and SmolLM3-3B on 6,000 examples with either their original reasoning or a compressed rewrite, and compared them with the untouched models on 4,462 held-out questions under a plan recorded in advance. Under that plan it did not: models trained on the rewrite used fewer tokens per correct answer than models trained on the original reasoning, but no fine-tuned model qualified to replace the untouched model prompted to be concise. The larger lesson is how easily this comparison is mismeasured. Grader bias: a rule-based grader wrongly rejected up to 25% of one untouched model's answers and almost none of the fine-tuned models' answers, which favours training. Shared decode seeds: passing one seed value with every request shifted whole result sets by more than their confidence intervals. Blocked training order: ordering the training examples by source changed the answer length of two of the three models trained on the original reasoning, and with it the size of the token saving. After correcting for all three pitfalls, every pre-specified result still pointed the same way, but the sizes of several effects changed substantially. We recommend validating the grader against human labels, drawing an independent seed for each request, and shuffling the training order.

---


### 184. [B-Skill: Training an LLM to Generate Agent Skills Through Bayesian Updating](https://arxiv.org/abs/2612.09352)

**<font color=#1a73e8>作者：</font>** Xinyi Wang, Jinyi Han, Zishang Jiang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Skills allow large language model (LLM) agents to reuse experience across related tasks. However, the same skill may help one model but harm another, so skill utility depends on the model that follows it. Generating or revising a skill should therefore use that model's behavior. We formulate this process as generalized Bayesian updating. Supervised fine tuning (SFT) defines a prior over plausible candidates, while paired executions provide behavioral evidence about their effects on the recorded source task. Based on this formulation, we propose Bayesian-Skill (B-Skill), a method that trains an LLM to generate or revise a skill from a task, a trajectory, and an optional existing skill. SFT first teaches the LLM to generate plausible candidates, and reinforcement learning (RL) then uses the resulting posterior preference to train it to produce skills that improve agent behavior. Across models and benchmarks, skills produced by the trained LLM consistently improve evaluation models over strong baselines and adapt to different model behaviors. Our code is available on GitHub: this https URL.

---


### 185. [STAROcc: Structural Semantic Attraction-Resistant Modeling for Indoor Open-Vocabulary Occupancy Prediction](https://arxiv.org/abs/2612.09356)

**<font color=#1a73e8>作者：</font>** Hang Li, Zhiwei Xu, Xianda Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-vocabulary 3D occupancy prediction enables embodied robots to perceive navigable space and diverse object semantics. Under geometry-only supervision, Gaussian-based methods learn dense occupancy from binary occupancy labels while transferring semantics from pretrained vision-language models. However, semantic predictions of objects adjacent to walls and floors are systematically biased toward these structural surfaces, a directional failure termed structural semantic attraction. To address this problem, we propose STAROcc. Semantic-Anchored Gaussian Expansion constructs asymmetric ray-wise geometric support on both sides of the estimated surface while preserving image-aligned semantic centers, improving robustness to monocular depth uncertainty. Multi-view Attraction-aware Semantic Calibration exploits multi-view consistency and region-level evidence to recalibrate structurally biased Gaussian responses during training. Finally, the Contrastive Set-Valued Taxonomy Decoder improves fine-grained semantic coverage and inter-class discrimination through contrastively selected semantic support sets. Extensive experiments on the Mini and Full scales of the Occ-ScanNet benchmark demonstrate the effectiveness of STAROcc without voxel-wise 3D semantic supervision. STAROcc achieves $62.29$ occupancy IoU and $25.23$ semantic mIoU on the Occ-ScanNet dataset, while substantially reducing the structural attraction rate from 55.61% to 39.32%. Quantitative zero-shot evaluation on the ReplicaOcc dataset further demonstrates improved semantic prediction for several unseen categories. Code will be released at this https URL.

---


### 186. [Localizing Hallucinations:Weakly Supervised Spatio-Temporal Uncertainty Quantification in LLM Activations](https://arxiv.org/abs/2612.09359)

**<font color=#1a73e8>作者：</font>** Javier Quiros, Fatemeh Haji, Peyman Najafirad  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Hallucinations in Large Language Models (LLMs) pose reliability risks in long-form generations where supported and unsupported claims can appear in the same response. Existing internal-representation detectors often probe fixed layer-token positions, compress token activations, or classify claims in isolation, missing signals distributed across tokens and layers. We introduce Spatio-Temporal Transformer (ST2), a two-stage detector that scores generated tokens from short and long-term memory over hidden-state activations. Across long-form biographical generation, open-ended factual QA, and retrieval augmented QA, ST2 improves over the strongest confidence baseline by 44.8% in aggregate, ranks first or second in all nine dataset model settings, and remains 13.7% above the strongest confidence baseline under weaker sequence-level supervision.

---


### 187. [Learned Hindsight Credit Assignment for Long-Horizon LLM Agents](https://arxiv.org/abs/2612.09361)

**<font color=#1a73e8>作者：</font>** Varun Yerram, Gaurav Gupta, Jerry Kong 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sparse outcome rewards make it hard to tell which actions actually mattered, and training on them directly risks treating pivotal actions and irrelevant ones alike. Existing work has approached this issue through both prospective credit estimation and hindsight prompting. We take a complementary approach: instead of prompting for feedback, we explicitly learn it. We ask: Given the outcome and the state, how likely was the action that was taken? Comparing this to current policy likelihood provides a fine-grained attribution of each action to the realized future, letting us amplify or suppress its share of reward accordingly. We train a lightweight parameter-efficient estimator of this hindsight conditional, avoiding repeated prompting and reliance on instruction following. We integrate the resulting action-level attribution into the GRPO policy-gradient objective to construct our method, Learned Hindsight Credit Assignment (LHCA). Across ALFWorld, Sokoban and BabyAI with 1.5B, 3B and 7B models, LHCA beats outcome-based GRPO in over 80\% of pairwise seed comparisons, foresight methods in 88\% or more, and prompted hindsight in about 70\%. Combining LHCA with a state-matching-based approach attains the best mean success in every ALFWorld and Sokoban setting at 3B and 7B, showing that the two signals are complementary and highlighting the value of explicitly learning hindsight attribution.

---


### 188. [Local Repair and Downstream Reliability in Medical VLMs: A Controlled Study](https://arxiv.org/abs/2612.09363)

**<font color=#1a73e8>作者：</font>** Vasil Vasilev, Nikhil Dash, Sruthi Susan Kuriakose 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Medical vision-language models answer sequences of questions about chest X-rays. We study whether correcting one wrong answer helps them answer the remaining questions correctly. Using MedGemma-4B and Qwen2.5-VL-7B on CXReasonBench, we separate target repair, subsequent-answer correctness, and whole-chain completion. On 90 matched cases, tools repair 61/85 initially wrong first-anatomy answers for MedGemma and 59/78 for Qwen. MedGemma gains four correct continuations and loses one; Qwen gains none and loses two. All seven newly completed Qwen chains already had correct continuations. Individual later answers can nevertheless improve inside continuations that remain incorrect. A post-review whole-anatomy oracle supplies every preceding benchmark anatomy answer while retaining other model-generated history. Against canonical-native replay, measurement correctness changes from 21 to 21/90 for MedGemma and 23 to 28/90 for Qwen; both primary patient-cluster intervals include zero. These results establish neither no effect nor a model difference. On 236 supported cases, direct answer selection completes more chains than native generation or the tested evidence prompts, but querying before selection costs more without an established full-cohort completion advantage. Completion gains must therefore be distinguished from downstream gains and consistency from independent verification. Low completion, benchmark design exposure, post-results analyses, parser limitations, and unfinished anatomical and semantic validation preclude deployment claims.

---


### 189. [VerbaOnto: Quote-Pinned Review Decisions for LLM-Built Agent Ontologies](https://arxiv.org/abs/2612.09365)

**<font color=#1a73e8>作者：</font>** Mai Thi Kim Ngan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLMs can draft an ontology for an AI agent from business documents, but a human approval of a drafted element is only as good as the text it was checked against, and that text changes. We present VerbaOnto, an open-source web application in which an LLM proposes entities, attributes, relations, states, internal rules and regulations from Vietnamese documents and legacy database schemas; every element must carry a verbatim quote that code finds in the source by string matching, every element needs a recorded human decision before an agent sees it, and agents read only numbered, frozen versions through a read-only MCP server. Each element pins the SHA-256 hash of the document it quotes. When a document is re-uploaded and the reviewer runs an update, VerbaOnto diffs the old and new text by line, relocates every quote, reopens exactly the approved elements whose quote was changed or deleted, keeps all other decisions, and sends only the changed regions to the LLM. On a synthetic corpus with three simultaneous edits, it reopened 3/3 affected elements with no false reopenings in three runs, while re-proposing from the whole document produced 1-7 new elements from unchanged text that a reviewer would have to check again. When a newly read document contradicts an existing element, the element is flagged with the conflicting quote and cannot be approved without a written justification; on 15 planted contradictions, relevance-based context selection plus an ontology-wide conflict pass found 0.82 of them (0.47 for the baseline) with no false alarms on distractors. All evaluation results come from a self-authored corpus and LLM or simulated reviewers; we make no claim yet about real reviewers or real documents.

---


### 190. [VCompactor: Learning Compact Vision Tokens for Frozen VLMs](https://arxiv.org/abs/2612.09375)

**<font color=#1a73e8>作者：</font>** Yikang Ding, Yongsen Mao, Zhehan Tan 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-token compression is essential for efficient VLM inference, yet pushing it to extreme budgets creates a fundamental tension: fewer tokens reduce inference cost but may discard fine-grained visual information needed for accurate answers. Visual inputs contain redundancy, and most existing methods exploit it by selecting representative encoder tokens or merging visually similar ones. Under extreme compression, however, these operations remain constrained by the content and granularity of the original tokens, making it difficult to consolidate information distributed across patches and frames. We therefore introduce VCompactor, a learnable compactor that maps dense visual features to a configurable number of compact tokens for a frozen VLM. Rather than deciding which existing tokens to retain, VCompactor learns what each compact token should encode from the VLM's responses to the full visual sequence. To preserve both the visual content and how the frozen VLM uses it, we design three complementary learning objectives: reconstructing the original visual features, aligning the model's layer-wise responses, and matching its final output distributions. VLM weights remain frozen, and the compact tokens directly replace the original vision-token sequence at inference. Across four frozen VLMs and diverse benchmarks, VCompactor consistently outperforms evaluated compression baselines at matched token budgets. On LLaVA-OneVision-7B, it preserves $96.4\%$ of the original accuracy at $\sim100\times$ compression and retains $94.5\%$ at $\sim200\times$. The video-trained compactor also transfers to image understanding without image-specific training. These results show that extreme vision-token compression is not merely about removing redundancy, but about learning compact visual representations that a frozen VLM can read. Our code is available at this https URL.

---


### 191. [SiliconCoder: Learning to Code Professionally across the Semiconductor Design Flow](https://arxiv.org/abs/2612.09384)

**<font color=#1a73e8>作者：</font>** Hongcheng Gao, Yipeng Wei, Hongda Li 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are adept at generating general-purpose code but struggle in semiconductor engineering, where programs must follow the interfaces and conventions of specific industrial software, and such code is scarce in general training data. We present SiliconCoder, a 27B code LLM for semiconductor engineering that improves domain coding ability through a knowledge-tree-driven data flywheel and two-stage training. The flywheel maps industrial workflow stages to software packages and organizes each package's functions into a knowledge tree. Model performance on held-out tree-anchored tasks identifies evolving knowledge and capability gaps, guiding multiple rounds of targeted data collection and synthesis of automatically verifiable coding tasks with ground-truth answers. We first distill verified teacher responses, then train on the model's own verified responses once distillation gains plateau. When all samples for a task fail verification, its ground-truth answer guides error diagnosis and repair, yielding verified repair trajectories for training. Across 10 coding benchmarks spanning register-transfer-level (RTL) design, VHDL, Python hardware description languages (HDLs), SPICE netlists, and design-rule scripting, SiliconCoder scores higher than its base model on every benchmark, averaging 70.93% versus 52.47% while generating 37.2% fewer output tokens on average. With about 100$\times$ fewer parameters, it performs on par with its 2.8T-parameter distillation teacher Kimi K3 and beats it on five benchmarks, and outperforms Gemini 3.0 Flash and Claude Sonnet 5.0.

---


### 192. [Do LLM Agents Know When They Will Fail? Probing Trajectory-Level Outcome Signals in Interactive Decision-Making](https://arxiv.org/abs/2612.09388)

**<font color=#1a73e8>作者：</font>** Kamal Sherawat, Sheng Liu, Morteza Ziyadi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models deployed as interactive agents make sequences of decisions in stateful environments. Whether they internally represent how a trajectory will end remains unknown. We show that they do. What is decodable depends on how success and failure are organized in activation space, not on model capability or scale. We probe the residual stream of five models from two families (7B to 72B) on WebShop and ALFWorld trajectories, selecting layers on held-out data and scoring outcomes per trajectory. A centroid-difference probe reaches AUROC 0.577 to 0.851 across all ten model-environment combinations. Layer-0 embeddings stay near chance, so the signal is computed by the model, not inherited from the prompt. A five-part confound protocol rules out prompt length, action identity, task memorization, and task difficulty; under an independent difficulty measure the signal survives stratification into easy, medium, and hard terciles. It emerges within the first three decision steps and follows a severity gradient that holds across models: exploration failures are easiest to detect, near-misses hardest. Activation patching then asks what this representation is for. Substituting a successful trajectory's hidden state into a failing episode and replaying it live in the environment never improves final reward, at either patching scale. The outcome representation behaves as a distributed summary of what the agent has done, not a control variable the agent can steer.

---


### 193. [Drawing What Multimodal Models See Reveals What They Miss](https://arxiv.org/abs/2612.09390)

**<font color=#1a73e8>作者：</font>** Xinyan Gao, Chengzhi Mao  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> What does a multimodal model miss when it looks at an image? We introduce Visual Self-Interpretation, which uses a unified multimodal model's image generation capabilities to visualize its internal representations. We find that a model is more accurate when its self-interpretations faithfully depict question-relevant details in the input. Capitalizing on this, we exploit discrepancies between original images and their visual self-interpretations to generate questions that models frequently miss. Our method discovers 2.2-4.1$\times$ more failures than directly generating questions from original images alone, with over 97% of them novel compared to the baseline. Beyond discovery, these visualizations help explain why a model fails by exposing its visual confusions. Using the discovered questions, we construct the Multimodal Blind Spots (MMBS) benchmark, which uncovers failures even in stronger models such as GPT-6-Astra. Our results suggest that asking a model to draw what it sees can reveal what it misses.

---


### 194. [Self-Improving Agentic Data Generation](https://arxiv.org/abs/2612.09394)

**<font color=#1a73e8>作者：</font>** Andrew Y. Guo, Anagh Malik, Howard Xiao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce ReAgent, an agentic framework that generates synthetic training data through a self-improving feedback loop. From as few as 50 labeled target-domain images, our approach generates a growing set of annotated visual examples tailored to improve the performance of a student model on a specific vision task. Our key insight is that a small dataset of real images can describe a target domain and provide a source of feedback for data generation. We use a vision-language agent to analyze the student's failures on these images, identify gaps in the synthetic data distribution, and iteratively improve its image generation prompts to target the conditions the student finds challenging. We also show that the same framework supports multiple tasks, including object detection, semantic segmentation, and classification. ReAgent outperforms previous dataset generation techniques, and student models trained with its synthetic data (guided by only 50 real examples) can match the performance of student models trained on 2000 (40x more) real images. Our approach for data generation automatically turns a small set of labeled example images into an efficient, task-specific vision model.

---


### 195. [TradeCraft: What Decision Processes Set Profitable Trading Agents Apart?](https://arxiv.org/abs/2612.09395)

**<font color=#1a73e8>作者：</font>** Zhengnan Guo, Yanmei Gu, Chikang Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> As large language models (LLMs) increasingly operate through agent harnesses that support planning, tool use, and long-horizon execution, evaluating models through static financial tasks provides an incomplete account of their decision-making capabilities. We introduce TradeCraft, a benchmark for evaluating LLM agents as financial decision makers under modern, general-purpose agent harnesses. Beyond realized returns, we propose CREDO (Contrastive Rubrics from Ex-post Decision Outcomes), which automatically induces process-evaluation criteria by contrasting trajectories that face identical market conditions but realize different outcomes. Our experiments demonstrate that it generalizes reliably across stocks, harnesses, models and markets, making it a reasonable proxy for outcome-based evaluation. We evaluate seven frontier models across three agent harnesses, yielding 21 model-harness systems on 100 tickers, 2,100 complete trajectories, and 18,837 allocation decisions. Overall, Claude Opus 4.8 with OpenClaw achieves the best performance, with particularly strong advantages over other model-harness combinations in dynamic risk management. Finally, we demonstrate that the CREDO-derived rubrics can be converted into actionable behavioral guidance, yielding higher average returns for previously unseen model families in a distinct market.

---


### 196. [CoTaP: Co-Evolving Tools and Policy for Medical VLM Agents](https://arxiv.org/abs/2612.09415)

**<font color=#1a73e8>作者：</font>** Nanxu Gong, Ting Xu, Lianyu Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Medical vision-language model (VLM) agents answer diagnostic questions by calling expert tools, but they suffer from deference collapse, following their tools whether the tools are right or not. Existing methods optimize only one side, either training the policy with reinforcement learning (RL) on fixed tools or designing tools and workflows around a frozen policy, and neither resolves this problem. Training the policy with RL on fixed tools cannot remove this deference, since following the tools is rewarded on most questions and a wrong output looks like a right one. Improving the tools around a frozen policy reduces deference only partly, because the policy never learns to use the improved evidence. Resolving deference collapse thus requires the tools and the policy to evolve together. We propose CoTaP, which co-evolves the policy and the tool library within the same RL run. In each iteration, a tool optimizer and a policy optimizer analyze the failures of the current system and plan one joint update for both parts. The tool optimizer generates, rewrites or deletes tools so that the library supplies the evidence the policy is missing. The policy optimizer guides the policy through pilot rollouts toward behaviors it does not sample on its own. On four external medical benchmarks, CoTaP outperforms all compared methods, and raises Qwen3.5-4B to 75.9% accuracy on ophthalmology, compared with 69.9% for RL with a fixed library and 69.1% for the strongest agentic framework. It also lowers the rate of adopting a wrong tool grade from 65.4% to 36.2%, the lowest among all tool-using methods.

---


### 197. [Text2EMG: Text-Conditioned Multichannel sEMG Generation via Flow Matching](https://arxiv.org/abs/2612.09418)

**<font color=#1a73e8>作者：</font>** Chiyue Wang, Xiuheng Wang, Yang Gao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Surface electromyography (sEMG) records muscle activity and supports motor intent recognition and human-computer interaction. Multimodal large language models align representations of images, speech, and other modalities with language. This paradigm is beginning to extend to sEMG signals. To learn how to interpret hand actions from sEMG, these models need many examples that pair waveforms with action descriptions. Widely used sEMG datasets mostly provide action labels and rarely describe how the hand moves. To construct such pairs, we propose Text2EMG, a framework for generating multichannel sEMG from text. Text2EMG tokenizes each action description and uses the semantically adapted token sequence to condition hierarchical flow matching. Hand pose measurements provide motor-consistency supervision during training. Configuration-aware Ring adaptation uses the generated source waveforms to synthesize signals at unobserved target electrodes. On EMG2POSE and NinaPro-DB2, Text2EMG achieves the lowest Physio-FID and motion MAE among the compared methods. In the text ablations, the full model responds most accurately to action switches and paraphrases. Pose guidance improves the accuracy of motion decoded from generated sEMG. Ring adaptation gives the lowest adjacent-channel correlation error in every tested layout.

---


### 198. [RIPPLE: Exploiting Token Stability Propagation for Efficient Diffusion LLM Decoding](https://arxiv.org/abs/2612.09434)

**<font color=#1a73e8>作者：</font>** Xinchen Ma, Ling Wang, Xiaoman Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Masked diffusion large language models (dLLMs) promise fast generation through parallel token unmasking, yet their practical decoding efficiency is often limited by conservative block-wise decoding. Existing block-wise diffusion decoders restrict token commitment to the current active block, typically selecting only a subset of high-confidence tokens. As a result, already-stabilized tokens outside the active block are not committed until the frontier reaches them, leaving much of the model's potential parallelism unrealized. We observe an empirical regularity in the denoising process: once a token's predictive distribution stops changing across denoising steps, its neighbors tend to stabilize shortly afterward, propagating outward like a ripple. Based on this observation, we introduce RIPPLE, a training-free decoding algorithm with a stability-aware scheduling strategy. Within the current active block, RIPPLE commits multiple high-confidence tokens in parallel. Once a token stabilizes, RIPPLE expands decoding to neighboring positions around it, including those outside the current block. This allows decoding to follow stability propagation rather than rigid block boundaries. Across five common benchmarks, RIPPLE achieves up to a 5.1X step-level speedup while matching or improving task accuracy, yielding a better accuracy--efficiency trade-off than existing decoding methods.

---


### 199. [Forensic Localization in LLM Multi-Agent Systems](https://arxiv.org/abs/2612.09438)

**<font color=#1a73e8>作者：</font>** Anjun Gao, Yueyang Quan, Yufei Xia 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> LLM-based multi-agent systems extend single agents with role specialization and inter-agent communication, but they also expand the attack surface: an attacker can compromise an externally writable module of one agent, and the malicious payload may propagate across communication hops before some downstream agent invokes an attacker-chosen tool. Existing defenses against such attacks can often be circumvented by stronger or adaptive attacks, which motivates a complementary forensic capability that traces an incorrect tool invocation back to its root cause. We formulate this task as three-level forensic localization, where the goal is to jointly identify the source agent that the attacker compromises, the specific module of this agent that is exploited, and the exact units inside this module carrying the malicious payload. To enable systematic evaluation, we construct MAFL-Bench, the first forensic localization benchmark for LLM-based multi-agent systems, which spans three application scenarios, four communication structures, and twelve attack instances, with 21,200 interaction logs annotated at the agent, module, and unit levels. We further propose MATracer, a black-box forensic framework that resolves the three-level attribution through a coarse-to-fine cascade driven by log-likelihood queries on a proxy LLM, progressively localizing the source agent, the compromised module, and the contaminated units. Extensive experiments show that MATracer accurately localizes the attack across diverse multi-agent settings, outperforms ten baselines on nearly every configuration and attack, and remains robust under adaptive attacks. Our code and data are available at this https URL.

---


### 200. [HiSAR: Hierarchical Patient State-Action Representations for Efficient EHR World Modeling](https://arxiv.org/abs/2612.09456)

**<font color=#1a73e8>作者：</font>** Guanglin Zhou, Shaoan Xie, Salman Khan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> World models are emerging as a direction for electronic health record (EHR) modeling because they naturally align with the dynamic and interventional nature of clinical care, where clinicians infer patient states and anticipate how treatments may shape future trajectories. Despite this promise, developing EHR world models faces a fundamental representation bottleneck. Unlike vision and language domains, which benefit from mature pretrained encoders, EHRs are highly heterogeneous and inherently structured. Existing methods often serialize these records into text and rely on pretrained language models to derive state and action representations, which obscures native EHR structure and makes world-model training highly inefficient. In this paper, we introduce HiSAR, a Hierarchical patient State-Action Representation framework for efficient EHR world modeling. HiSAR is built around three essential inductive biases of EHR trajectories: clinical content, schema semantics, and observation context. It represents clinical observations and interventions at the atomic variable level, organizes them through a clinical hierarchy, and learns action-conditioned transitions between latent patient states. This design shifts EHR world modeling from encoding textified patient descriptions toward efficient learning of native structured state-action dynamics. Experiments on ICU EHR data show that HiSAR improves the efficiency of world-model training while learning stable, clinically meaningful latent trajectories that retain strong utility for downstream clinical tasks. These findings highlight HiSAR's potential as a practical foundation for scalable EHR world modeling.

---


> [!TIP]
> 当前位于：**151-200**（第 4/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-558](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
