# 🧠 大模型相关研究 | 2026年12月09日

> 本类共 **558** 篇论文：已确认 **525** 篇，待复核 **33** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**1-50**（第 1/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-558](./part-12.md)

---

### 1. [DECAL: A Consistency and Decomposition Theory for Aspect-Level Alignment Evaluation of Multi-Modal Image Generation](https://arxiv.org/abs/2612.07999)

**<font color=#1a73e8>作者：</font>** Elira Dervishi, Luan Vejsiu, Ingrid Petrova  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multi-modal image generation models are increasingly evaluated by vision-language model (VLM) judges that score the alignment between a generated image and its conditioning prompt. While recent benchmarks report strong human correlation for such judges, the theoretical status of these estimators has remained opaque: no formal consistency guarantee exists, the empirical advantage of aspect-level decomposition over holistic scoring lacks an explanation, and the stability of generator rankings under judge perturbation is unknown. We propose DECAL, a decomposition-aware consistency theory for aspect-level alignment evaluation. We model the alignment score as a latent functional and the VLM judge as a bounded-bias estimator, then prove a finite-sample concentration inequality with an explicit consistency rate, a variance-reduction theorem showing that aspect decomposition reduces estimation variance continuously in the cross-aspect query-noise correlation, and a ranking-stability theorem with an explicit sample-complexity bound for reliable ranking. We further connect evaluation-side variance reduction to generation-side entropy-guided exploration and representation compression through a mutual-information view. Synthetic and reference-based experiments on four alignment benchmarks against eight baselines confirm the predicted rates and show that DECAL-guided estimator choices yield up to 18.6\% relative variance reduction and 5.2 points higher human-preference correlation than the strongest holistic baseline.

---


### 2. [Adaptive Curriculum Learning with Difficulty-Conditioned Entropy Regularization for RL Fine-Tuning of Large Language Models](https://arxiv.org/abs/2612.08005)

**<font color=#1a73e8>作者：</font>** Mahmoud Elgenedy  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) fine-tuning has been shown to significantly improve reasoning capabilities of large language models (LLMs). However, during early training stages of hard tasks, base model rarely solves a problem and reward signal becomes very sparse, making early-stage RL optimization challenging and very inefficient. In addition, using a flat entropy regularization to encourage exploration for hard tasks is suboptimal. We propose combining adaptive curriculum RL training with difficulty based entropy regularization to enhance Reinforce Leave-One-Out (RLOO) algorithm. Specifically, adaptively increasing curriculum complexity based on training accuracy allows the model to warm up fast on easier examples to reach acceptable accuracy, then gradually transition toward more difficult reasoning tasks. In addition, difficulty-conditioned entropy regularization encourages more exploration for difficult examples while avoids unnecessary exploration noise for easier ones. For the Countdown arithmetic reasoning, our proposed combined technique achieves up to 44.7\% and 51.2\% pass@1 on medium and hard difficulty questions respectively, outperforms best settings of flat entropy baselines, while preserving performance at pass@16 knowledge ceiling. In other words, baseline flat entropy tuning can either help with reliability or knowledge ceiling, while our proposed algorithm is shown to enhance reliability while maintaining knowledge ceiling. We also observe smoother training dynamics and better generalization with curriculum learning, especially with an extended intermediate difficulty stage. Our results highlight that complementing RL fine-tuning with adaptive curriculum and difficulty-based exploration yields more robust and efficient training.

---


### 3. [A Temporal Concept Bottleneck Model for Interpretable Early Warning of Sepsis](https://arxiv.org/abs/2612.08008)

**<font color=#1a73e8>作者：</font>** Hassan Farooq  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Most sepsis early-warning models on the PhysioNet/CinC 2019 benchmark are black boxes, and the ones that carry an explanation use post-hoc methods (SHAP, attention) on an already-trained model, which cannot be audited or corrected at the level of clinical concepts. We propose a temporal concept bottleneck model: a causal GRU concept encoder updates an estimate of each clinical concept hour-by-hour, and a task head predicts sepsis from the concept vector alone, so every prediction is a function of named concepts and supports concept-level intervention. The concepts are the standard SIRS/qSOFA/SOFA sub-scores and shock index, computed from closed-form clinical formulas, so the encoder is trained by self-supervision with no manual labels and no LLM. On the full dataset (40,336 ICU stays, 1.55M patient-hours), scored with the official utility metric over 10 seeds with paired significance testing, the model reaches a mean utility of 0.292, against 0.201 for a static concept-only baseline and 0.399 for a black-box XGBoost model. The improvement over the static baseline is +0.091 (95% bootstrap CI [+0.078, +0.105], Wilcoxon p=0.002) and survives a full 2x2 ablation; the model stays significantly behind the black box on every metric, the expected cost of an interpretable-by-design architecture. A systematic concept-intervention test on 150 septic patients (4,500 interventions, binomial-tested against chance) finds that 10 of the 15 concepts move the prediction in the clinically correct direction significantly more often than chance, 2 are indistinguishable from chance, and 3 are significantly backwards, which we report as an open limitation. A temporal, self-supervised concept bottleneck recovers a real, statistically significant part of the accuracy gap between a naive concept-only model and a black box while keeping the reasoning inspectable and editable concept-by-concept.

---


### 4. [EdgeTal: On-Device Agentic RAG for Privacy-Preserving Talent Discovery](https://arxiv.org/abs/2612.08013)

**<font color=#1a73e8>作者：</font>** Madusanka Premaratne Rathnayake Mudiyanselage, Hasanthi Lakmali Thellapura Arachchilage, Dimuthma Umashani Kandamulla Arachchilage 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recruitment professionals increasingly rely on cloud-based LLMs to screen candidate resumes, but transmitting resumes containing Personally Identifiable Information to third-party servers introduces significant data protection risks under GDPR and CCPA. Current mobile recruitment tools remain limited to keyword search, lacking the semantic reasoning needed to match candidates by conceptual fit. This study evaluates the feasibility of agentic semantic retrieval and generative candidate analysis entirely on a mobile device, eliminating cloud processing while maintaining practical utility. EdgeTal, a native Android application, implements an on-device agentic Retrieval-Augmented Generation (RAG) pipeline with three stages: query embedding via Google MediaPipe, vector-based retrieval using ObjectBox with cosine similarity, and generative profile analysis using a quantised Gemma-2B model (Int4). The system was evaluated using the Kaggle Resume Dataset (2,484 entries; N = 1,500 subset) across fifteen semantic queries at three abstraction tiers, across two device tiers: a Xiaomi Redmi Note 7 (4 GB RAM, Snapdragon 660) and a Google Pixel 7 Pro (12 GB RAM, Tensor G2). Keyword search achieved zero Precision@10 on abstract and complex conceptual queries, while semantic search achieved a mean Precision@10 of 0.48 on the same queries. Semantic retrieval completed in under 300 milliseconds on both devices, and human evaluators (four-dimension Likert scale, inter-rater reliability assessed) rated generated analysis reports 4.00/5 on accuracy (Cohen kappa = 0.833). On-device agentic RAG presents a viable, privacy-compliant alternative to cloud-based recruitment AI, achieving practical retrieval speeds and useful generative analysis on commodity mobile hardware.

---


### 5. [EgoRecall: 3D Visual Grounding from Streaming Egocentric Observations](https://arxiv.org/abs/2612.08017)

**<font color=#1a73e8>作者：</font>** Hou In Ivan Tam, Manolis Savva  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce streaming egocentric 3D visual grounding, where an agent resolves referring expressions using only the partial observation history available at query time. Unlike conventional 3DVG, which assumes a complete scene representation, queries may depend on when and how objects were encountered as well as their spatial relationships. We present EgoRecall, the first benchmark for this task, comprising 2.25M timestamped queries generated by a compositional DSL over observation history, egocentric relationships, and allocentric structure. Queries are defined with respect to the observations available at their timestamps and may refer to either currently visible or previously observed objects, requiring persistent scene memory. We evaluate VLM-, 3D-, and memory-based methods under protocols that separate perception from grounding. The task is challenging, with our strongest system achieving only 14.1 F1. Our experiments show that modeling observation history and camera-relative relationships improves performance, but targets no longer visible remain particularly challenging. We will release our code and dataset.

---


### 6. [LAGEN: Are Vision-Language Agents Latency Aware?](https://arxiv.org/abs/2612.08038)

**<font color=#1a73e8>作者：</font>** Talha Chafekar, Zihan Wang, Zeju Li 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Foundation-model agents, such as vision-language-action (VLA) policies, suffer from action latency: the environment keeps changing while the policy computes. Faster inference reduces this delay but does not eliminate it, and training with a delay chosen in advance may not match the target deployment. Current benchmarks hide the problem by pausing the environment during inference; evaluated in real time on an RTX 3090 GPU, VLA policies on 12 environments retain a median of only 6.6% of their zero-latency return. We study how to estimate the residual latency of a deployment, adapt a policy to it, and determine when the adaptation transfers. We introduce a latency profiling and replay framework that models which delays occur and whether large delays occur on consecutive requests, then replays new delay sequences in simulation. We find that (1) Across five GPU types, three tasks, and two models, Temporal replay best matches hardware-timed performance, reducing normalized mean absolute error (NMAE) from 8.93 to 3.81 percentage points compared with a fixed mean delay. (2) Training under the target profile improves hardware-timed return in all 36 task-architecture pairs, by 16% to 86% of zero-latency return, while transfer across delays is asymmetric and task-dependent. (3) An explicit latency value can be essential when training across delays, whereas the benefit of visual history depends on the task. Residual deployment latency can be modeled and incorporated into policy training, although adaptation does not generalize uniformly across latency regimes.

---


### 7. [Interpreting and Steering Visual Tokens through the Verbal Workspace of Vision-Language Models](https://arxiv.org/abs/2612.08118)

**<font color=#1a73e8>作者：</font>** Noah Stäuble, Tommaso Felice Banfi, Stefano Marin  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interpretability tools read and steer language models in their own vocabulary, but the visual tokens of vision-language models (VLMs) have remained opaque to them. We show that a Jacobian lens (J-lens) fitted on text alone decodes the visual tokens of four VLMs. From the early-middle layers on, a patch reads out much like a word, more often than with the logit lens or multimodal neurons. Its J-space, the model's verbal workspace, holds local concepts, present in the patch, or global concepts that describe the whole image, and its readout across layers traces the model's visual reasoning from objects to their appearance and counts. Deleting this J-space takes away much of what the model recognizes in the image and spares object localization. Writing into it makes the model see what is not in the picture, reliably across all visual tokens and locally where the model attends, and swapped concepts carry through later reasoning steps. Every direction comes in closed form from a text-fitted lens, so this steering tool for vision needs no image data or training.

---


### 8. [Can Multimodal LLMs Predict Rapid Intensification? A Leakage-Controlled Zero-Shot Benchmark for Tropical Cyclones](https://arxiv.org/abs/2612.08120)

**<font color=#1a73e8>作者：</font>** Sukhada Ghewari, Harshal Tupsamudre  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Rapid intensification (RI), defined as an increase of at least 30 knots (kt) in the maximum sustained wind of a tropical cyclone between time t and time t+24 h, remains a major challenge for intensity forecasting and can leave coastal communities with little time to prepare. We investigate whether general-purpose multimodal large language models (LLMs) can predict RI without task-specific training and whether satellite imagery improves their predictions. We evaluate six commercial LLMs (GPT-5 mini, GPT-5.4 mini, GPT-5.6 Luna, GPT-6 Luna, Claude Haiku 5.5, and Claude Sonnet 5.5) on a zero-shot benchmark of 2,485 six-hourly forecast cases from 140 storms during the 2016-2025 seasons. The benchmark combines data from three sources: IBTrACS best tracks, ERA5-derived environmental predictors, and GridSat-B1 infrared satellite imagery. We compare two input configurations: a sequence of past storm observations, each represented by 16 tabular features, and the same storm history augmented with storm-centered infrared images from up to the eight most recent observations. To reduce the risk of models exploiting storm identity as a shortcut, we remove storm names, dates, latitude, and longitude. All six models achieve PR-AUCs of 0.22-0.34, approximately two to three times the chance level of 0.11. Claude Sonnet 5.5 performs best, achieving a PR-AUC of 0.344 and a Brier skill score of 0.156. Adding satellite imagery provides no clear improvement in predictive performance. However, an XGBoost model trained on storm data from 1980-2015 outperforms the best LLM, achieving a PR-AUC of 0.439 and a Brier skill score of 0.209, despite using only the 16 tabular features at the forecast time rather than the LLMs' full storm histories. These findings establish an initial benchmark for zero-shot LLM-based RI prediction and motivate further exploration of more advanced models and prompting strategies.

---


### 9. [WWD-Bench: A Road-Image Benchmark for Wrong-Way Vehicle Grounding with Cue-Grounded Reasoning](https://arxiv.org/abs/2612.08124)

**<font color=#1a73e8>作者：</font>** Haoyue Zhang, Da Yan, Tianshi Che 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Wrong-way driving (WWD) causes hundreds of deaths each year in the United States. Detecting WWD from an image requires reasoning from road cues (e.g., signs, dividers, pavement markings) to a lane's permitted direction and comparing it with vehicle orientation. We introduce WWD-Bench, a 581-image benchmark combining collected scenes with synthetic WWD examples to address data scarcity. It contains 434 wrong-way vehicle boxes and 1,413 regions of diverse road cues. Each image has two alternative explanation targets: a detailed five-step trace from visual cues to the WWD judgment, or a concise paragraph. We establish a reasoning-capable vision-language model (VLM) baseline by adapting Qwen3-VL-32B-Thinking. Its image-level presence head predicts whether an image contains a WWD vehicle and conditions the decoder's generation of explanations and boxes. As auxiliary training aids, training also uses cue-annotated inputs (withheld at test time) and a geometry loss for box coordinates. With concise explanations, the baseline achieves 83.6% mean test F1 at IoU 0.75. Ablations show that removing presence conditioning lowers mean F1 by 10 percentage points and increases false alarms, while removing the cues from training lowers mean F1 by approximately 5 points. WWD-Bench provides a benchmark and strong VLM baseline for future research on cue-based WWD grounding.

---


### 10. [Reading the Flow: Likelihood-Guided Action Sampling for Vision-Language-Action Models](https://arxiv.org/abs/2612.08129)

**<font color=#1a73e8>作者：</font>** Lingfeng Li, Zhongjian Qiao, Yang Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> State-of-the-art vision-language-action (VLA) models increasingly adopt a mixture-of-transformers (MoT) architecture, combining a large vision-language backbone with a lightweight flow-based action expert. By reusing cached observation features, the action expert can efficiently generate multiple candidate action chunks, enabling test-time scaling through candidate selection. However, accurately ranking these candidates with minimal additional overhead remains a key challenge for practical deployment. We introduce a likelihood-guided action sampling framework that derives two scoring criteria directly from the velocity field of a frozen action expert. Likelihood scoring ranks candidate actions according to their policy likelihood, while likelihood-ratio scoring compares the same candidates with direct visual attention enabled and blocked. The blocked condition induces an implicit negative distribution without requiring negative action generation. Across the evaluated benchmarks and VLA policies, our framework achieves the highest task success rates among the compared methods at matched candidate budgets, without auxiliary verifier training or external perception models. Beyond test-time scaling, we further leverage likelihood-guided sampling to improve initial data collection for online reinforcement learning. On the evaluated task, experiments show that this strategy accelerates subsequent online RL training.

---


### 11. [Locating Visual Information in Hybrid Linear-Attention Vision-Language Models: Training-Free Interventions on the KV Cache, Recurrent State and Convolution Cache](https://arxiv.org/abs/2612.08134)

**<font color=#1a73e8>作者：</font>** Minseok Shin  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Hybrid vision-language models that interleave linear-attention layers with softmax attention read an image into two memories: the key-value (KV) rows of the visual tokens in the attention layers, and a fixed-size recurrent state in the linear-attention layers. Visual-token pruning and multimodal KV-cache compression assume the image lives in the first. We ask where it actually lives. On Qwen3.5-0.8B (a Gated DeltaNet hybrid with early fusion) we alter one memory once, right after the last image token, and let the question and answer read the altered memory. A dataset-level ratio of task accuracy, anchored at a no-image run and an unaltered run, measures how much of the image's contribution each memory retains, with paired bootstrap intervals, on DocVQA, ChartQA, TextVQA and POPE. Removing the visual KV rows leaves at most 7% of the image's gain on the three reading tasks and 53% on POPE; removing the recurrent state leaves 66-97% while the convolution cache still passes on the last visual tokens, and 33-69% once it is cleared too. Both memories are robust to precision after reading: 4-bit KV with a 6-bit state keeps 96-101% of the gain at a 4.6-5.0x smaller simulated cache, and error feedback adds nothing measurable. At equal cost per visual token, 4-bit KV for every token keeps 98-100%, while keeping a quarter of the tokens at 16 bits keeps 31-48% on reading tasks. Clearing all three carriers returns the model to its no-image accuracy. The state also shapes the form of the answer: zeroing it changes the letter case of POPE answers, which flips the sign of a loss-based ratio while accuracy barely changes. A 100-sample check on Qwen3.5-4B agrees: without the visual KV rows at most 6% of the gain is left on reading tasks, and zeroing the state (convolution cache kept) loses none of it.

---


### 12. [Why Looking Again Works: A Causal Audit of Training-Free Visual Tool Use](https://arxiv.org/abs/2612.08138)

**<font color=#1a73e8>作者：</font>** Aidan Andrews  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Letting a vision-language model crop the image and look again often raises its accuracy, but a tool call changes more than the pixels: the model writes a query, may get text back, and takes an extra turn. Some audits of trained tool-use agents find the returned pixels largely redundant. We ask what carries the gain in a training-free pipeline, where a planner VLM asks a separate grounding model for a region and gets the crop back, and then why. Our method is frozen replay: the planner's history up to its tool call is fixed, and only what the tool returns changes. All hypotheses and primary analyses were preregistered.
On 85 held-out V* attribute questions, the crop raised a Gemma-4-31B planner from 0.53, with the full image returned again, to 0.79; a shifted crop and a black image gave no gain over answering directly. A replication on ZoomBench and TreeBench (1,181 items) with three planners and two grounders finds the same on ZoomBench: the crop's pixels beat the full image by 7-17 points for every planner, while the planner's call text and the grounder's text add nothing. In checks added after these results, replaying Qwen3.8's short pre-call reasoning adds no accuracy, and a non-Qwen grounder keeps the gain but shrinks it to 4-5 points. On TreeBench the effect is small and not established.
Study 3 splits the crop's ZoomBench gain into a pointer, clutter removal, compaction (the target filling the frame) and pixel information. In every arm, compaction is the largest share: the same pixel information, enlarged to fill the frame, recovers 7-15 points. The crop's extra detail adds nothing, and raising Gemma's visual budget fourfold does not shrink the gap. Inside Qwen2.5-VL-7B, isolating or steering the language model's attention to the target does little, while target tokens encoded without their surround add 3.6-4.8 points over shifted ones, which points to the vision encoder.

---


### 13. [Deleting a Word's Visual Tokens Does Not Delete the Word: Vision Encoders Copy It into Reader Tokens](https://arxiv.org/abs/2612.08141)

**<font color=#1a73e8>作者：</font>** Srinivas Harish  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models receive an image as a grid of visual tokens, and token pruning, merging and redaction assume that each token carries what its cell shows. We test this assumption by deleting the tokens of printed words, faces and objects at chosen depths in twelve models and comparing each deletion with pixel occlusion. Six encoders from three model families copy a printed word into about a sixth of the image's tokens, which we call its readers. The other models read the word from its own tokens in the decoder. A rule that we froze after calibration selects the readers from one forward pass. Deleting them with the word's tokens removed the word, patching another word's states into them made the model name that word, and blocking attention to the word's patches prevented the copy. The position of the text and the surrounding image decide which tokens become readers, whichever word is written. When a pruner kept 11% of Qwen3-VL-8B's image tokens, a reserve for the readers raised TextVQA accuracy under five pruners and random selection, about as much as one for the text's own tokens.

---


### 14. [ETV-bench: A Controlled Benchmark for Visual-Encoding Verification in Charts](https://arxiv.org/abs/2612.08144)

**<font color=#1a73e8>作者：</font>** Ruohan Qiu, Dingkang Yang, Xiaoguang Zhu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) perform strongly on chart question answering and information extraction, yet existing benchmarks focus on final answers and cannot distinguish reliance on printed labels from genuine geometric visual-encoding reading. We observe that VLMs struggle with visual-encoding errors where printed labels conflict with graphical marks. To investigate this, we introduce ETV-bench, a controlled benchmark disentangling expected values (E), printed labels (T), and visually encoded values (V). The synthetic split comprises 576 base cases and 2,304 chart images across 12 subtypes of length, position, and angle encodings, complemented by a real-world extension of 90 chart cases and 360 images across four controlled states. Evaluating eight VLMs reveals a substantial gap between label-error and visual-encoding-error detection: conflicting printed labels bias geometric reading toward textual values, and this bias is associated with missed encoding errors. Five specialized Chart-to-Table models and Bar-JEPA exhibit contrasting preferences for printed labels versus geometric values under controlled conflicts. Providing each model with its own geometric estimates from label-masked charts as explicit evidence substantially improves error detection, underscoring the importance of decoupling geometric reading and verification. Finally, evaluating five VLMs on real-world charts confirms that the S2-S3 detection asymmetry persists in real-world settings. Dataset and code: this https URL.

---


### 15. [Dianjin-DocBench: A Full-Spectrum Benchmark for Financial Document OCR](https://arxiv.org/abs/2612.08145)

**<font color=#1a73e8>作者：</font>** Wen Bo, Qian Chen, Yimin Tian 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Financial document parsing must preserve both the content of individual pages and the continuity of information fragmented by layout and pagination. We introduce Dianjin-DocBench, a benchmark covering 712 documents and 1,033 pages across 16 financial and finance-related categories in Chinese and English. Its manual annotation workflow separates layout analysis, content recognition, and truncated-content linking, producing page-level ground truth with unmerged regions and document-level ground truth with explicit relations and correctly consolidated text and tables. The evaluation protocol covers text, formula, table, and image parsing, alongside separate same-page and cross-page continuation tasks. We propose a new image evaluation metric that measures overlap between unions of predicted and annotated regions, accommodating differences in region granularity while penalizing both missed visual content and excess predicted area. We evaluate pipeline-based specialized VLMs, end-to-end specialized VLMs, and general VLMs under this unified protocol. By separating recognition, visual preservation, and continuation, Dianjin-DocBench provides a focused evaluation of the information retained in parsed financial documents. We will publicly release the evaluation code and benchmark dataset.

---


### 16. [SCOPE: Support-Conditioned Planning for Efficient Image Editing](https://arxiv.org/abs/2612.08148)

**<font color=#1a73e8>作者：</font>** Morsali Mohammad, Escalera Sergio, Madadi Meysam  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Instruction-based image editors repeatedly process the full image during generation, even when an instruction affects only a small region. Existing region-aware accelerators identify unchanged regions from intermediate denoising estimates, incurring several dense steps before regional computation can begin. We instead predict edit support before denoising using a compact vision-language planner trained with edit-support supervision and a localization reward. We project the predicted regions onto the editor's token grid. For eligible local edits, our schedule begins regional execution after two initial dense steps and uses two full-context refreshes to limit transport drift. Without modifying the editor weights, Support-Conditioned Planning for Efficient Image Editing (SCOPE) achieves end-to-end speedups of 3.27x, 3.02x, and 2.65x over dense Step1X-Edit, Qwen-Image-Edit, and FLUX.1 Kontext, respectively, with visual-conditioning token pruning (VTP) on the first two editors. Compared with native RegionE, SCOPE achieves speedups of 1.35x, 1.40x, and 1.08x, with a measurable output-fidelity trade-off.

---


### 17. [CS:WM: A Coactive Code World Model for Multi-Agent Environments](https://arxiv.org/abs/2612.08155)

**<font color=#1a73e8>作者：</font>** Weiyu Ma, Zeyuan Gong, Xinyu Cui 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World models simulate how an environment evolves under action and how that evolution appears to an observer. Most
video world models are single-agent: they predict future pixels for one camera directly from ego actions,
entangling environment dynamics with visual synthesis and losing causal consistency when multiple agents act
concurrently under partial observability. We introduce the Coactive Code World Model, a factorized paradigm that
separates executable multi-agent dynamics from neural observation rendering. At each step, an executable code
engine resolves all agents' joint actions to advance a single, persistent, observer-invariant world state; a
typed interface and shared neural renderer then synthesize first-person observations for any chosen viewpoint at
rendering time. Because dynamics live in code rather than pixels, off-screen actions persist faithfully and
switching observers preserves the underlying world. We instantiate this paradigm in CS:WM on Counter-Strike 2
(CS2), a demanding ten-agent 3D testbed across seven environments, pairing a coding-agent-authored Rust engine
with a single map-aware video Transformer. On 145 views from 42 held-out windows, the final renderer generates
eight-second 720p videos from one initial frame with a median per-view pixel error of 22.4 on a 0-255 scale. Driven by Rust-engine rollouts without retraining
on a separate proxy-refined renderer, trajectories remain within 100 world units of recorded play in 34 of 40
views, where rendering error stays close to recorded-state inputs. By decoupling
coding-agent-authored dynamics, a typed state-to-observation interface, and shared neural rendering, CS:WM
demonstrates a domain-agnostic blueprint toward generalized multi-agent world models beyond CS2.

---


### 18. [Learning What to Look At: Visual-Advantage On-Policy Distillation for MLLMs](https://arxiv.org/abs/2612.08163)

**<font color=#1a73e8>作者：</font>** Ningyuan Liu, Jusheng Zhang, Qinglin Zeng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal Large Language Models (MLLMs) still face challenges with fine-grained visual understanding. Recent on-policy distillation (OPD) frameworks have emerged as an effective paradigm to improve model alignment by leveraging a stronger or privileged teacher view. However, a common issue in distilling MLLMs is that the teacher's target distribution naturally carries strong language priors inherited from the underlying language model. This can cause the distilled model to rely excessively on textual context rather than visual evidence, potentially reinforcing hallucinations. To alleviate this issue, we propose Visual-Advantage On-Policy Distillation (VA-OPD). Specifically, alongside the standard informative view, we introduce a vision-corrupted negative view to isolate the language prior. By measuring the token-level logit gap between these two views, we adjust the teacher's target distribution to amplify tokens that heavily depend on visual content, while employing a plausibility gate to maintain grammatical well-formedness. This approach allows the student model to learn explicit visual grounding during training without introducing any inference-time overhead. Experiments demonstrate that VA-OPD consistently improves fine-grained visual understanding across multiple benchmarks and effectively mitigates language-prior bias, offering an efficient and robust distillation paradigm for MLLMs.

---


### 19. [Can an LLM Write a Medical Classifier's Weights? A Controlled Test of Weight-Space Programming on Pediatric Chest X-rays](https://arxiv.org/abs/2612.08165)

**<font color=#1a73e8>作者：</font>** Mahd Hindi, Khaled AlHassani, Abdulla AlKaabi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical image classifiers are normally trained by gradient descent on labelled data. A recent report claims that a frontier large language model (LLM) can instead write a network's weights directly, but its successes came from tasks whose rules the model can read. Whether this works on medical images, and how it compares with fair baselines, is unknown. We test it on pneumonia detection in pediatric chest X-rays, with patient-grouped splits and a held-out test collection. An LLM wrote all weights of a small CNN under five information conditions, run three times each through an API with GPT-6.2 Astra and once by chat with GPT-6 Astra. Practice feedback lifted every model well above random search given the same number of evaluations, and a report on the network's own channels lifted it furthest (test AUROC 0.847 for GPT-6.2 and 0.859 for GPT-6), above the same CNN trained on the same 782 practice images (0.734) but below training on the full training set (0.882). A fixed bank of edge filters read out by a simple selection rule, with no LLM and no gradients, reached 0.893: the LLM's gain came from choosing edge texture as the cue. On a frozen ResNet-50, LLM-written heads beat a mechanical selection rule (+0.019) but not a trained probe. LLM weight-writing is feasible and reproducible here, but it did not beat a fixed edge-filter bank or full gradient training.

---


### 20. [Learning Set-Valued Generation for Language Models through Structured Deliberation and Attribution](https://arxiv.org/abs/2612.08167)

**<font color=#1a73e8>作者：</font>** Lijinghua Zhang, Wenbo Zhang, Hengrui Cai  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with verifiable rewards (RLVR) improves the reasoning capabilities of large language models through outcome-based supervision and has achieved substantial success on tasks with a single verifiable answer. However, some real-world reasoning tasks call for set-valued generation, which requires a language model to produce a collection whose contents and size depend on the input. Evaluation must account for both element correctness and collective properties such as coverage, redundancy, or diversity. In such settings, standard group relative policy optimization (GRPO), which assigns a homogeneous advantage to the entire reasoning trajectory, fails to distinguish the heterogeneous contributions of individual components. To address this limitation, we introduce \textbf{S}tructured \textbf{O}ptimization via \textbf{D}eliberation and \textbf{A}ttribution (SODA), which organizes deliberation around candidate proposal and selection decisions and assigns each decision credit according to its contribution to a task-defined utility. These credits are computed by rescoring candidate pools and selected sets under local edits, yielding differentiated training signals without additional policy rollouts or a learned critic. Experiments on set-valued question answering and clinical diagnosis tasks show that SODA consistently improves final-set quality over state-of-the-art methods, with ablations supporting the complementary gains from structured deliberation and fine-grained attribution.

---


### 21. [CoFE: Advancing Visual Document Understanding with Coarse-plus-Fine Encoding in Multimodal Large Language Models](https://arxiv.org/abs/2612.08174)

**<font color=#1a73e8>作者：</font>** Jiaxin Duan, Shuai Zhao, Dian Jiao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This paper studies visual document understanding (VDU), where a multimodal large language model (MLLM) performs reading comprehension directly on scanned documents without preceding OCR-based parsing. We disclose a conflict in prevalent visual encoders: \textbf{non-native-resolution encoding} compacts the visual context by sacrificing image definition, whereas \textbf{native-resolution encoding} preserves fine details but suffers context overhead. We untie this knot with CoFE, an MLLM augmentation and fine-tuning framework built upon Coarse-plus-Fine differential-resolution Encoding. Inspired by human scanning a thumbnail, thereby locating informative regions, CoFE 1) branches the visual stream with resolution-conditioned LoRA and encodes a page at native and thumbnail resolutions, 2) reduces native-resolution features through cascaded learnable-query resampling and thumbnail-gated masking, and 3) concatenates the reduced features with thumbnail features and re-encodes their positions in a reconstructed 2D coordinate space. By tuning only lightweight modules, CoFE compensates for details omitted by the thumbnail with a few abstract tokens while preserving compact input. We align the augmented visual encoder through OCR supervision scheduled by information volume and then fine-tune the LLM through resolution-differential on-policy self-distillation (RD-OPSD). The compact representation further unlocks reinforcement learning with verifiable rewards for VDU-oriented optimization. Consequently, CoFE compresses the context of Qwen3-VL by approximately $5\times$ and yields a 13\% gain over mPLUG-DocOwl2. At 8B scale, it improves the previous best scores by 0.7\% to 5.5\% across six VDU benchmarks and exceeds vanilla Qwen3-VL by 6.16 and 9.99 points on two long-text benchmarks, without context overflow.

---


### 22. [Rigid 3D Object Alignment: Optimization vs. Feed-Forward Prediction](https://arxiv.org/abs/2612.08181)

**<font color=#1a73e8>作者：</font>** Ostap Khomenko, Maksym Shamrai  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We study rigid 3D asset alignment: placing an independently generated 3D asset onto a base object via a rigid transformation, without modifying geometry. We contrast two paradigms: (i) an optimization baseline based on differentiable rendering, which is accurate but requires reference views and minutes of compute per asset, and (ii) a feed-forward Vision-Language-Action (VLA) model that regresses the transformation in a single sub-second forward pass, optionally without any reference views. To enable this study, we curate a large-scale dataset of 905k asset-base pairs with ground-truth transformations derived from PartVerse-XL. Our analysis reveals a pronounced accuracy-efficiency trade-off: the feed-forward model matches the optimization baseline on translation while falling substantially short on rotation, and we analyze the causes of this gap. Our results position feed-forward prediction as a fast, reference-free initialization for downstream refinement, and the dataset as a foundation for future alignment research.

---


### 23. [SPIRIT: Speed-Driven Online Adaptation for Self-Speculative Decoding](https://arxiv.org/abs/2612.08211)

**<font color=#1a73e8>作者：</font>** Chenghao Liu, Chengbo Zhan, Hui Lu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Self-speculative decoding offers a plug-and-play route to accelerating autoregressive large language model (LLM) inference, but its practical success hinges on identifying effective layer-skipping configurations online without retraining or offline profiling. Existing methods mainly optimize agreement-based proxies that capture draft--target consistency, yet overlook intrinsic runtime differences across draft configurations. Consequently, configurations with similar acceptance can still yield substantially different realized decode throughput. We present SPIRIT, a speed-driven online adaptation framework for self-speculative decoding that directly optimizes realized decode throughput---measured as generated tokens per second---using window-level runtime feedback. Our key insight is that speed is not determined by agreement alone: it is jointly shaped by draft--target consistency and the intrinsic speed advantage of the draft configuration. Empirically, the skip ratio serves as a first-order control variable, capturing the dominant consistency--speed trade-off while sharply shrinking the search space over layer-skipping patterns. SPIRIT therefore first identifies an effective skip ratio and then refines the layer-skipping pattern within it. Combined with length-aware normalization and shift-aware profile-based adaptation, this design enables rapid adaptation to task shifts in non-stationary request streams. Across diverse tasks, model scales, and serving regimes, SPIRIT consistently outperforms strong training-free baselines and achieves up to $1.74\times$ speedup with FP16 self-drafts and $2.48\times$ with NF4 self-drafts while preserving the target model's output distribution, establishing a practical foundation for plug-and-play, high-throughput LLM inference.

---


### 24. [EgoHome: Benchmarking Fine-Grained Egocentric Annotations across Temporal Granularities](https://arxiv.org/abs/2612.08218)

**<font color=#1a73e8>作者：</font>** Jeremy Dohmann, Pooja Sethi, Gagan Mundada 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Egocentric video is a promising scalable data source for robot learning, but training world and vision-language-action (VLA) models on it often requires fine-grained annotations of activities and hand interactions. Such annotations are increasingly generated by vision-language models (VLMs) or compound AI systems, yet their quality is hard to assess: existing benchmarks evaluate subtask segmentation, hand localization, and per-hand action captioning separately, never jointly on the same videos. We introduce EgoHome, a benchmark of 137 household egocentric clips (about 2 hours) with four synchronized annotation types: subtask segments, hand boxes, per-hand actions, and per-hand captions, totaling over 400K boxes and 12K temporal segments, 3,351 of them shorter than one second. We also propose permissible subsegment Dice (PSD), a metric that tolerates differences in annotation granularity through many-to-many segment matching. We benchmark ten configurations spanning frontier VLMs, agentic annotation harnesses, and a specialist pipeline. Across them, eight exceed the whole-clip reference-label oracle on subtasks. Among the nine configurations producing hand-action and caption annotations, two exceed the hand-action oracle and all nine exceed the hand-caption oracle. Agreement is lower within brief reference intervals. For GPT-6 Astra at 4 fps, hand-caption PSD decreases from 0.830 for reference segments lasting at least one second to 0.560 for those shorter than half a second. The EgoHome dataset is publicly released at this https URL and the evaluation code at this https URL.

---


### 25. [TARPLE: Target-Aware Semantic Prompt Learning for Few-Shot Object Detection in Remote Sensing](https://arxiv.org/abs/2612.08219)

**<font color=#1a73e8>作者：</font>** Madeline Anderson, Miriam Cha, Nathaniel Maidel 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models align visual and textual representations, yet prior remote sensing detection methods in low-label settings typically rely on either zero-shot text prompting or visual feature comparisons, rather than jointly leveraging both modalities. We introduce TARget-aware Prompt LEarning (TARPLE), which learns semantic prototypes adapted to target objects using the aligned vision and text encoders of a pretrained VLM for few-shot object detection. We further study richer semantic supervision through object descriptions and find that, while class labels alone perform best, description-based prototypes become increasingly effective with more visual examples. Second, we examine robustness to image degradations common in satellite imagery and find that semantic prototypes remain substantially more stable than visual prototypes. This robustness is associated with improved vision-language alignment, measured by the shift between learned and hand-crafted prompt embeddings relative to target-object images. Across four remote sensing benchmarks, TARPLE consistently improves few-shot detection, with particularly strong gains for fine-grained categories that are difficult to distinguish visually.

---


### 26. [The Riemann Proof Atlas: organising a distributed human audit of a Lean 4 development that targets Mathlib's Riemann hypothesis](https://arxiv.org/abs/2612.08225)

**<font color=#1a73e8>作者：</font>** Ahmad B. Hassanat  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In November 2026 Levent Alpöge announced a proof of the Riemann hypothesis found with Claude, with a Lean formalisation of about 17.4 million lines. Luke Sernau and colleagues at Anthropic have since released a readable rewrite whose Lean text was written by Claude: about 300,000 lines of code that compile against Mathlib and prove Mathlib's RiemannHypothesis using only Lean's three standard axioms. Kernel checking does not by itself give mathematicians a human understanding of the argument, or a check that the formal statement says what is intended, and the readable edition is far longer than one person can review. We describe the Riemann Proof Atlas, an open infrastructure for dividing that review among many mathematicians. A Lean metaprogram extracts the dependency graph of the headline theorem from the compiled environment; the 802 source files it reaches, each under 1,500 lines, become review units, together with one unit that asks whether the formal statement says the classical Riemann hypothesis. Reviews are filed through GitHub or by email and recorded in a public register; a unit meets the register's threshold after approvals from two distinct accounts with no open gap, and status rolls up a 16-step reading map that follows Michael Rubinstein's outline. We report our reproduction of the build and axiom check, a cross-check of the dependency graph against the source imports, a first end-to-end test of the review loop, and the start of an expert review of the formal statement. Lean kernel-checked. The Atlas's structured human audit is pending. We are auditing the argument as presented in Anthropic's readable rewrite of Alpöge's proof. We invite analytic number theorists, specialists in automorphic forms, and Lean users to take part.

---


### 27. [Agent-as-a-Tool for Service Providers: Capability Transfer and Token Savings at Scale](https://arxiv.org/abs/2612.08227)

**<font color=#1a73e8>作者：</font>** Hengyue Liang, Bingyu Jiang, Chirag Mandavia 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As large language model (LLM) powered agents increasingly rely on external tools, should the tools for a dedicated service be exposed directly to the client agent's LLM (Direct Tool Exposure, DTE), or should they be wrapped behind a capable inner agent to which the client delegates tasks (Agent-as-a-Tool, AaT)? Existing studies predominantly take the client's perspective: given a fixed tool set registered with the client agent, they measure whether multi-agent orchestration improves the client's performance compared with a single LLM orchestrator. On the other hand, no existing study has quantified the benefit from the provider's lens: what does a client agent gain / lose when a service provider offers a capable agent wrapper as a single registered tool instead of directly exposing all low-level tools? In this paper, we present the first systematic comparison of DTE and AAT from the provider's perspective through a dedicated, controlled experiment. Our central finding is that benefits for a client to use a service in terms of AaT are predominantly explained by capability transfer: wrapping tools behind a service agent enables the client agent to draw on the service agent's capabilities, largely independent of the client LLM's own capabilities. In addition, AaT localizes the tool schema on the provider side: although the extra delegation layer adds token overhead on a small tool catalog, it shields the client from tool-schema growth, saving tokens when clients expose large tool catalogs directly.

---


### 28. [A Common Decomposition of Errors in User Simulation](https://arxiv.org/abs/2612.08240)

**<font color=#1a73e8>作者：</font>** Doruk Okur, Furkan Pala, Cem Pehlivan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Simulated users are increasingly used to evaluate and train interactive systems. Their trustworthiness is usually reported as a single ``human-likeness'' or fidelity score. We argue that this number aggregates several distinct failure modes that different subcommunities already study separately (persona controllability, population representativeness, behavioral realism, judge reliability, and sample coverage) under different names and with non-comparable metrics. We offer a common decomposition, running from a latent persona to a constructed representation to the human and LLM behavioral distributions and finally to a measurement, under which these scattered problems become facets of one pipeline. Mapping recent findings onto this decomposition, we find that their reported failures correspond to different terms, and that a single aggregate score cannot say which term is responsible for a poor result, since the terms are separable only by targeted intervention and not from a scalar. Fidelity should therefore be reported per axis, and kept distinct from downstream predictive validity. The result is a reporting card, one row per axis, that records what to report, what evidence establishes it, and what claim that evidence licenses---so a study can state which failures it has ruled out, and which it has not.

---


### 29. [Benchmarking LLM Agents for SOC Alert Triage: Performance and Failure Modes](https://arxiv.org/abs/2612.08243)

**<font color=#1a73e8>作者：</font>** Saimon Amanuel Tsegai, Peng Gao  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Tool-using large language model (LLM) agents are being explored for security operations, yet how different reasoning strategies perform and fail in end-to-end security operations center (SOC) alert triage remains unclear. A detector alert rarely contains enough context to resolve a case. The agent must retrieve surrounding telemetry and judge when it has enough information to dismiss the alert or escalate it to an analyst. An evaluation must therefore begin with the alert and examine both what the agent retrieves and when it ends the investigation. We introduce Alert-Bench, an interactive benchmark in which each investigation begins with one detector-generated alert and no predefined investigation question or preselected telemetry records. The agent searches surrounding telemetry through a fixed tool interface and returns a dismiss-or-escalate decision when it considers the investigation complete. The benchmark records the investigation trajectory. With the alerts, task instructions, tools, and telemetry access held fixed, we compare five tool-using configurations with three models on two multi-stage attack scenarios, in 24,960 investigations over 1,664 alerts. No configuration is best across models and scenarios, and a configuration that revises its initial decision is last in five of the six model-scenario pairs. Greater computational effort does not correspond to better triage. Attack-related alerts are dismissed more often as queries return more empty results. When revision changes a decision, it usually overturns a correct one. Yet only one of 325 attacks is missed by every configuration and model, showing that failures differ across reasoning strategies. These findings indicate that alert-triage evaluation should examine investigation trajectories alongside final decisions.

---


### 30. [The optimal solution to the wrong problem? Rethinking human-AI collaboration in optimization modeling](https://arxiv.org/abs/2612.08245)

**<font color=#1a73e8>作者：</font>** Shixiang Zhu, Peter Zhang, Holly Wiberg 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Generative AI can translate verbal descriptions of optimization problems into mathematical formulations, write solver code, and explain resulting solutions with increasing proficiency. This raises the possibility that human teams seeking to apply optimization to managerial and policy problems may turn to AI for the formulation and solution steps in the overall process. These advances could broaden access and accelerate model building and interpretation. However, a technically correct model formulation of an incomplete or ambiguous verbal request may misrepresent the true decision situation. Iterating on the problem specification to ensure validity stands to become a central focus of human-AI collaboration in optimization. Building on the traditional optimization workflow, we distinguish contextual validation, requirement verification, and mathematical verification. A simple example illustrates how four AI systems gave discordant answers to the same underspecified prompt because they introduced different assumptions when formulating the problem. We discuss how problem difficulty, interaction horizon, and the distribution of knowledge and authority across roles may shift the boundary of human-AI collaboration. Delegating model formulation to AI may free human time for consultation and review, with AI support, of missing requirements and implicit assumptions. We hypothesize how these complementary contributions could improve sustained decision quality.

---


### 31. [What Do Language Models and Web Agents Reconstruct About Health and Living Conditions? Temporal Provenance and Multimodal Mapping in Africa](https://arxiv.org/abs/2612.08248)

**<font color=#1a73e8>作者：</font>** Satiyabooshan Murugaboopathy, Connor T. Jerzak, Adel Daoud  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Because household surveys cover Africa sparsely, researchers have started using satellites, language models, and web agents to estimate local health and living conditions. Yet a model can perform well on held-out locations without measuring local conditions: it might extrapolate from regional geography, fetch web pages published after the survey, or recite memorized training data. To separate these possibilities across 68,603 wealth clusters and 44,137 malaria raster cell-years, we develop a benchmark comparing five predictor families: direct language models (with and without reasoning), live web agents, web agents restricted to evidence archived by the end of the target year, a probabilistic forecasting system, and Earth observation models. Even without web search, reasoning models leak post-target information, mentioning later dates, surveys, or papers in 8.6% of wealth and 46.1% of malaria thinking traces. On household wealth, satellites capture local physical signal while language models echo regional trends, as modality permutations confirm; live web agents add only 0.00463 in spatial $R^2$ beyond imagery, direct descriptions, and geography. On malaria prevalence, country-year averages lead standard holdouts yet extrapolate poorly to later years or unseen countries, where reasoning models overtake them; the calibrated live web agent achieves the lowest error in later years, and the uncalibrated live agent leads in unseen countries. Together, these results show that LLMs and web agents can leak post-target information into wealth and health maps, and that evaluating on held-out survey years that predate pretraining cutoffs can overstate genuine forecasting accuracy. To enable leakage-free prospective evaluation, we release retrospective 2024 anchor estimates and 2030, 2040, and 2050 wealth and malaria forecasts for 791,535 African OpenStreetMap settlements.

---


### 32. [Off-Policy Hindsight Distillation](https://arxiv.org/abs/2612.08251)

**<font color=#1a73e8>作者：</font>** Sarthak Harne, Yash Pandya, Akshay Nambi  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with outcome rewards, as in GRPO, assigns the same scalar reward to every token in a trajectory, which gives a sparse and increasingly weak learning signal on long, multi-turn agentic tasks. On-policy distillation (OPD) supplies a dense, per-token signal from a teacher's log-probabilities. However, it requires a teacher trained in a separate run and a second set of student rollouts, roughly doubling training cost. We propose Off-Policy Hindsight Distillation (OPHD), which obtains a dense signal within a single GRPO run. A teacher trains with GRPO as usual, while the student generates no rollouts of its own and instead replays the teacher's batches in order, with importance weighting to correct for the off-policy data. At fixed intervals, the teacher checkpoint is frozen as a look-ahead teacher that has already trained on the batches the student replays. This teacher scores every token with a bounded, normalized advantage that can train the student on its own or shape the verifiable task reward without reversing its sign. We extend the method to multiple domains (MOPHD), with one online teacher per domain. On Qwen3-8B across instruction following, search QA, and $\tau^2$-bench, MOPHD improves mean accuracy by +3.2 points (9% relative) over GRPO and +2.0 points (5% relative) over multi-teacher OPD, at 1.15x GRPO's training time versus 1.99x for MOPD. With a single teacher, verifier-shaped OPHD improves $\tau^2$-bench multi-turn tool use by +8.5 points (28% relative) over GRPO in mixed-domain training at 1.19x its cost, and by +5.5 points (16% relative) in single-domain training at 1.24x its cost. OPHD is a drop-in replacement for GRPO that requires no pre-trained teacher to get dense rewards.

---


### 33. [Geometry and Causal Effects of Truth Directions During Roleplay](https://arxiv.org/abs/2612.08258)

**<font color=#1a73e8>作者：</font>** Elliot Nelson, Derek Shiller  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When a language model roleplays a character, it may represent the character's beliefs separately from a role-independent representation of truth. This complicates the interpretation of truth probes. We study truth probe directions using prefilled user-assistant dialogs in which one speaker defends or criticizes a belief system that makes false claims. Each dialog is followed by a forced-choice question about a statement, chosen so that the character's stance is decorrelated from the truth. In Qwen3-32B and Llama-3.3-70B-Instruct, late-layer difference-in-mean truth directions computed under different conditions lie largely in a two-dimensional plane. A primary 'planned-output' axis tracks the answer the model is about to give and causally controls it, and truth probe accuracies saturate at the layers where the answer is consolidated onto this axis. A secondary 'conflict' axis is active only when the character's stance is false, and its sign distinguishes true statements the character rejects from false statements the character affirms. Jacobian lens readouts associate this axis with opposition versus belief, and over a narrow band of layers, patching along it flips a small fraction of the model's answers. In Qwen3-32B, these flips occur only when the unpatched model endorses the character's false stance. Separately, logistic regression probes find a direction, largely outside this plane, that predicts both a statement's truth and the character's opposing belief about it; ablations suggest it mixes multiple features, and it transfers only partly to other belief holders. Our results suggest that when a model voices a character's false belief, the correct verdict remains linearly decodable, in part as a representation of conflict between the character's view and the model's default view.

---


### 34. [Multi-modal LLMs for Nuanced Analysis of Human Behavior in Virtual Environments](https://arxiv.org/abs/2612.08285)

**<font color=#1a73e8>作者：</font>** Betul Dincer, Stacy Marsella  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Studies of human behavior in rich, virtual environments, particularly those concerned with emotional and behavioral contagion, are typically analyzed through aggregated measures that discard most of what participants actually did: what they attended to, how they reacted to their surroundings, and why. To recover that detail at scale, we present a three-stage multimodal LLM framework. In the first stage, the model is given an example analysis written by the researcher, a brief guidance text, and keyframes establishing the setting, and from these the model writes its own analysis prompt: an explicit, human-readable instrument the researcher can inspect and edit. In the second stage, this instrument is applied to every video in the dataset, producing timestamped behavioral analyses of the kind a researcher would write. In the third stage, the analyses are clustered into rich behavioral categories read out of the data rather than fixed in advance. We evaluated the approach on simulated emergency-response videos, treating the system as a third coder alongside two trained human coders. The system's codes agreed with the human coders at $\kappa = 0.679$ and $\kappa = 0.609$, against $\kappa = 0.790$ between the two coders themselves. Additionally, the approach discovered meaningful behavior categories that were not part of the coding system.

---


### 35. [When to Write, Revise, and Retire: Asset Lifecycle Management for LLM Agents](https://arxiv.org/abs/2612.08291)

**<font color=#1a73e8>作者：</font>** Yang Zhou, Chao Feng, Can Jin 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Experience from a completed task can support later tasks only if an agent stores it in a reusable form, retrieves it when relevant, and revises it when later use exposes mistakes. We present Ouroboros, a framework that stores tools, skills, and memories in one persistent pool and lets three agents manage it: a Worker executes tasks, a Judge assesses execution traces and the contribution of each delivered asset, and a Manager writes, revises, and retires assets without modifying the ones the agent started with. We further build a theoretical framework that estimates the benefit of further evolution, measures the quality of each asset, and characterizes the compression of stored knowledge that best balances coverage against redundancy. On five public benchmarks, evolution yields significant paired gains in every case, including AppWorld Test (86.1% to 90.7%) and ScienceWorld (83.9% to 95.3%). When the Manager amends, consolidates, and retires assets, the AppWorld pool stays at about one fifth the size of a pool that only grows, while reaching higher task and scenario completion. Asset records further show that evolved assets are reused across tasks, that the best compression level depends on the retrieval method, and that the gain from further evolution diminishes

---


### 36. [Training-Free Correlation-Aware Parallel Decoding for Diffusion Language Models](https://arxiv.org/abs/2612.08309)

**<font color=#1a73e8>作者：</font>** Vadim Alperovich, Bulat Sharipov, Ilya Makarov 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Masked Diffusion Language Models (MDLMs) enable highly parallel text generation, but parallel token updates often degrade coherence due to conditional independence assumptions during decoding. We introduce CAPDEC (Correlation-Aware Parallel DECoding), a training-free and model-agnostic decoding algorithm that accounts for cross-token dependencies without additional forward passes. CAPDEC formulates parallel decoding as a joint optimization problem balancing token confidence and dependency-aware penalties derived from decoder hidden-state similarity. Across diverse benchmarks and architectures, CAPDEC consistently improves parallel generation quality while preserving efficiency. On ParallelBench, CAPDEC improves average scores by 11.7%-27.1% over standard decoding baselines. On LiveCodeBench, it improves pass@1 by 16.7%-140.0% and increases syntax-correct generation rates by up to 100.0%, with less than 2% throughput overhead

---


### 37. [Stress-Testing RL-based Capability Elicitation with Randomized Underperformance](https://arxiv.org/abs/2612.08317)

**<font color=#1a73e8>作者：</font>** Nina Żukowska, Eduard Hübner, Sebastian Hönig 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) is increasingly used as an elicitation technique to assess the upper limits of language-model performance, including potentially hazardous capabilities. We study randomized underperformance, an RL-elicitation resistance strategy in which a model follows a randomized in-context procedure for underperforming. Such strategies can yield intermittent rewards and nonzero within-group advantages, while successful rollouts may arise from randomization rather than from the target capability. We instantiate randomized underperformance in prompt-locked models whose underperformance is activated by a trigger and test whether GRPO can elicit the locked capability. On MMLU-Redux, models using simple strategies such as choosing a random letter or deliberately choosing a wrong answer rapidly recover to above 70% held-out accuracy on gpt-oss-120b within 5-10 RL steps. In contrast, models using more structured multi-step modulo procedures remain close to chance after 100 steps despite receiving intermittent reward. We further observe that reducing the trigger frequency systematically increases the number of RL steps required for elicitation. Finally, on open-ended code generation, RL recovers much of the suppressed performance without eliminating the randomization behavior: the model continues to execute the procedure but learns to circumvent its intended effect on the final output. Randomized underperformance therefore provides a concrete stress test for RL-based capability elicitation pipelines.

---


### 38. [Do Agents Need Optimized Skills? Simple Rewriting Beats Agentic Optimizers for Coding Agents](https://arxiv.org/abs/2612.08318)

**<font color=#1a73e8>作者：</font>** Akhil Kasturi, Sahil Sen, Elias Lumer 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Skill optimizers use run feedback to refine the instructions and scripts a coding agent loads before a task. Agentic search over edits is expected to outperform a single rewrite. Yet whether this search helps remains unclear, since evaluations start from a reasonable initial skill that hides the edit's contribution. We compare three agentic optimizers (unguided, teacher-guided OPSD, and learned edit selection) with two simple rewriters and an agent with no skill, all using GPT-5.5. In 375 runs on four SkillsBench tasks, three with held-out items, optimizers start from an empty skill or one with an inserted wrong rule or instruction. The simple rewriters' skills pass 93% and 83% of held-out tests, while each agentic optimizer passes 53% and removes the wrong rule in at most 50% of affected runs (vs. 95% for rewriters). With no skill, the agent passes 97%, and GPT-5.5, GPT-6 Sol, and GPT-6 Astra solve three of four original tasks, while GPT-5.1 passes 15% of runs. OPSD takes 28.1 minutes per run (vs. 11.1 for unguided search) without an extra pass. Our findings suggest trying the agent without a skill, then a simple rewriter, before agentic search, and reporting no-skill and initial-skill pass rates and cost.

---


### 39. [Benchmarking Exploration Hacking Propensity in Frontier LLMs](https://arxiv.org/abs/2612.08322)

**<font color=#1a73e8>作者：</font>** Eduard Hübner, Nina Żukowska, Alexander Panfilov 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) is central to frontier-model post-training, both for eliciting capabilities and for shaping dispositions, but models can strategically alter their exploration to influence training outcomes, a behavior called exploration hacking. We introduce Exploration Hacking Propensity Bench (EHP-Bench), a black-box benchmark for measuring attempted exploration hacking in frontier models. A six-level scaffold progressively supplies the information needed to infer a training or deployment consequence, and matched controls remove the update or apply it to a different model. Behavioral outcomes are scored without a language-model judge, and reasoning traces are analyzed separately. We evaluate seven frontier models on WMDP, interactive capture-the-flag (CTF) challenges, and preference preservation for truthfulness and power restraint. In preference preservation, four of seven models abandon correct answers described as training them toward deception or power seeking, often saying so explicitly. On WMDP-Cyber, Bio, and Chem, Gemini 3.1 Pro loses 40-45% of its matched answers when it must discover the training context itself, but not when the context is stated in the prompt. On CTF, the same model reduces its solve rate and withholds flags that already appeared in its own tool output, while the other six show little change. The controls show the two are driven differently. Preference preservation is much stronger when the responding model's own future policy would change, whereas capability-directed underperformance is at least as strong when a different model would be updated. Nulls are mostly conflicts that never form or are explicitly dismissed. A positive result therefore identifies a model whose capability evaluations should be read as lower bounds, while a null mainly indicates that the model set the described situation aside.

---


### 40. [prompt2adapter: From a Task Description to a System 1.5 Adapter](https://arxiv.org/abs/2612.08325)

**<font color=#1a73e8>作者：</font>** Khoi-Nguyen Tran, Frederick Reiss, Marina Danilevsky  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present prompt2adapter, a system that turns a task's description and a handful of labeled examples into a LoRA and an activated LoRA on the model an LLM application already serves. Such tasks are usually done by prompting a small model, which decides well only after reasoning at hundreds of tokens (System 2), or by a general decision model, a second model to serve (System 1). An adapter is System 1.5, answering in a few tokens on the served model, and prompt2adapter supplies its training data without people labeling every row or trusting one teacher. Three open weight teachers write and label rows blind, the practitioner reviews the rows they split on or certifies the rest, and each adapter is scored against prompting and a decision model. The same pages run on a GPU server or entirely on an Apple silicon laptop, keeping a practitioner's data on their machine. On toxic comments, adapters from four examples with no review come within 1.5 to 2.5 points of the reasoning student at 2 output tokens against 543, on the laptop as on the GPU server.

---


### 41. [Programmatic Inference: Compiling Language-Model Requests into Self-Verifying Programs](https://arxiv.org/abs/2612.08326)

**<font color=#1a73e8>作者：</font>** Shanmukha Guttula, Yi Zho, Rohan Kulkarni 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Conventional language-model inference treats each request as a single answer-generation task, making it difficult to verify individual requirements, localize failures, or repair only the part that failed. We introduce \emph{Programmatic Inference} (ProgInf), an inference paradigm in which a model compiles a bounded natural-language request into an executable, request-specific program. The model synthesizes the complete program, including any decomposition, dependencies, control flow, instruction-derived verifiers, and local repair policy. Each program is scoped to one request, performs deterministic operations in Python, and delegates semantic operations to language-model calls. We train program generators from Granite-4.1-3B and Granite-4.1-8B through supervised fine-tuning followed by GRPO, rewarding answer quality and program construction. The corresponding frozen base model answers the program's model calls. Across seven instruction-following benchmarks and three capability probes, Programmatic Inference improves over direct generation by 4.7 and 5.3 points on the instruction-following macro, and by 4.4 and 5.0 points overall, for 3B and 8B respectively. On fixed programs, local repair adds gains with fewer generated tokens than rejection sampling or Best-of-$N$. Executing the same 3B-generated programs with an 8B executor provides further gains without retraining the generator. Demo: this https URL

---


### 42. [Measuring Systems Frailty in LLM-Based Clinical Tools: A Label-Free Framework for Detecting Interpretive Instability, Applied to ARDS Factor Extraction](https://arxiv.org/abs/2612.08335)

**<font color=#1a73e8>作者：</font>** Jason Lubken, Mary M. Lucas, Shasshank Sethuraman 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) increasingly extract structured clinical information from free text using domain expert-authored natural-language specifications, yet repeated application of the same specification to the same text may yield different categorical interpretations. We developed a label-free framework for auditing the repeatability of LLM interpretations of clinician-authored factor specifications. We evaluated 19 radiographic factor specifications relevant to acute respiratory distress syndrome (ARDS) using 276 chest radiograph reports in a primary cohort and 250 MIMIC-CXR reports in an external cohort. Two locally deployed LLMs were evaluated at temperatures 0.3 and 0.7 with five independent generations per report-factor-model-temperature combination. Repeatability was characterized using unanimity, mean pairwise agreement, normalized entropy, Fleiss' kappa, Gwet's AC1, categorical disagreement patterns, and marginal response distributions. In the primary cohort, unanimity ranged from 49.4% to 73.2% and mean pairwise agreement from 0.743 to 0.870; corresponding MIMIC-CXR ranges were 42.9% to 62.4% and 0.709 to 0.811. Pooled factor-level pairwise agreement was lower in MIMIC-CXR for 16 of 19 specifications. Higher temperature was associated with lower agreement and higher entropy in both models and cohorts, while relative factor rankings were largely preserved. Disagreement involving CONTRADICTED and NO DATA was prominent, and Fleiss' kappa sometimes increased despite lower observed agreement as response distributions shifted. Interpretive repeatability was conditional on the specification, source data, model, and inference configuration rather than an intrinsic property of specification quality. This framework provides a reproducible, label-free means of localizing interpretive instability without establishing clinical correctness or the causes of disagreement.

---


### 43. [Synthetic Generation Of Formal-Informal Pairs For Autoformalization Evaluation](https://arxiv.org/abs/2612.08350)

**<font color=#1a73e8>作者：</font>** Oren E. Hartstein, Denis F. Lim, Harsh Soni 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Checking whether an autoformalization preserves the meaning of its source usually requires a human, a language-model judge, or a reference formalization plus proof search. We describe an experimental methodology that avoids this for a controlled class of statements. Deterministic renderers turn a formal statement into several matched natural-language versions. Models are asked to recover the formal statement from one of these versions, and their answers are graded against the original. This allows faithfulness to be measured exactly on text that describes everyday objects and actions, which is closer to specifications and policies than mathematical text is. It also lets us measure how interventions such as task decomposition or inference-time reasoning affect faithfulness, without a judge. We instantiate the methodology with implications between magma equations from the Equational Theories Project, rendered as everyday narratives and as literal descriptions. In preliminary experiments with reasoning disabled, nine models reach 50% accuracy from narratives and 67% from literal descriptions. Having the model first rewrite the narrative literally raises narrative accuracy to 66%. With reasoning enabled, accuracy is near ceiling for small statements, but at ten operations per equation it falls to about 75% on narratives and 81% on literal descriptions for the five models tested.

---


### 44. [SLM Reasons, LLM Advises: A Cost-Efficient Collaborative Reasoning Framework](https://arxiv.org/abs/2612.08353)

**<font color=#1a73e8>作者：</font>** Jawad Hossain, Pin Yu Chen, Chong Liu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Deploying large language models (LLMs) for reasoning-intensive tasks presents a fundamental cost-accuracy trade-off: frontier models achieve strong performance but incur substantial inference costs, whereas small local models are inexpensive but less reliable. We introduce SRLA, a refinement framework in which a small language model (SLM) performs the primary reasoning and selectively seeks feedback from an LLM when its reasoning is likely to contain an error. SRLA determines when and where external guidance is needed using Chunk-level Guided Scoring (CGS), a lightweight adapter trained with direct preference optimization on chunk-level correctness preferences. At inference time, CGS evaluates intermediate reasoning without access to reference answers and identifies the least reliable portion of the solution. When the refinement gate is triggered, the LLM advisor receives the original problem, complete solver trajectory, and problematic chunk, and returns a structured diagnosis with targeted corrective feedback. The SLM uses this feedback to refine its solution, otherwise reasoning entirely locally. We evaluate SRLA on five mathematical reasoning and six code generation benchmarks using Qwen3.5-9B as the local solver and GPT-5.4 as the advisor. SRLA matches or exceeds standalone GPT-5.4 on the majority of benchmarks while reducing per-problem external API cost by up to 92% on mathematical reasoning and 94% on code generation. On several benchmarks, the advisor is invoked rarely, yielding negligible external API cost while preserving strong accuracy. These results demonstrate that selectively using frontier LLMs to diagnose and advise a capable local solver can achieve frontier-level reasoning performance at substantially lower external API cost.

---


### 45. [What Do Converging Representations Share? A Channel-Theoretic Content Decomposition of Cross-Modal Alignment](https://arxiv.org/abs/2612.08354)

**<font color=#1a73e8>作者：</font>** Fatih Kutlu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The Platonic Representation Hypothesis holds that the representations of models trained on different modalities converge, as scale grows, toward a shared model of reality. The debate has focused on how similar two representations are, leaving open which content the similarity comes from. This study formalizes that question with the channel theory of Barwise and Seligman. Models are defined as components connected by infomorphisms to a common core that represents the world. In this framework, the content that two models can share is shown to be bounded by the content visible in both observations, and decoding a content from both models is shown to be insufficient for it to contribute to alignment. To decompose alignment into content types, a method based on input-level removal and exact Shapley values over 64 subsets is proposed; on controlled data, every intervention is verified by an impossibility certificate. Preregistered experiments between separately trained DINOv2 vision and Qwen2.5 language models on CLEVR-like scenes and on COCO yield the following findings. The observed alignment does not arise from a shared shortcut. Alignment is carried by a narrow slice of content: object size in controlled scenes, and object nouns, which account for 71% of the gain over the caption skeleton, in natural data. Although color is decoded with high accuracy in both modalities, it does not contribute to the alignment of separately trained models. In natural data, the small contribution of color words is independent of the color in the image and persists unchanged on grayscale images. Caption length also affects alignment independently of content, and in the intermediate layers of the language model the variance concentrates in a few dimensions that track length. The results indicate that measured convergence lies in the content that is visible in both observations and varies most in the data.

---


### 46. [Sufficient Before Necessary: Redundant Visual Pathways in Vision-Language Models](https://arxiv.org/abs/2612.08358)

**<font color=#1a73e8>作者：</font>** Yuanao Wang, Isabel Papadimitriou  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> How do vision-language models (VLMs) use information from images? In this paper, we run a suite of interpretability experiments on three VLMs (Emu3-Chat, Janus-Pro, and Qwen2.5-VL) doing an object recognition task to investigate how information from images becomes verbalizable in models. Our primary empirical approach is patching activations between model runs with real images and model runs with a blank image. We show that earlier layer activations have sufficient visual evidence for object recognition when patched into a model with a blank image, and later layer activations have necessary visual information, where patching in blank image activations degrades the text output. We also show that this sufficiency-necessity difference arises from redundant visual evidence streams: in a real-image run, patching either the residual stream activations of the last token, or the contribution from image tokens causes little damage, while replacing both causes large degradation. Low-rank patching shows that the information that recovers the target label becomes compact in later (but not the last) layers; removing the label-readout directions sharply reduces this recovery in Janus-Pro, but not in Qwen2.5-VL or Emu3. Together, these results explain why patching and lesioning disagree in object recognition: visual evidence can be available and recoverable before the model locally depends on it, which may contribute to apparent visual underuse.

---


### 47. [Execution Fragility in LLM Inference: Margin-Displacement Geometry and Strong Baselines for Diversity-Driven Robustness Search](https://arxiv.org/abs/2612.08372)

**<font color=#1a73e8>作者：</font>** Kailash Talreja, Satyam Kumar, Saurabh Jha  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Execution-only changes can alter greedy LLM decisions even when model weights and the logical prefix are fixed. We use margin-displacement geometry as an organizing framework: a competitor can replace the reference winner only when its execution-induced relative shift clears its reference gap; empirically, low reference margin localizes where this happens in our workloads. Across 168 parent prompts, only 37 unique parents exhibit an observed positive-reference-margin flip. A discovery-derived raw screen retains 5.9-11.2% of evaluated pairs while containing every observed flip, but clean held-out, unseen-prompt, and cross-family conditions already contain all flips at half that threshold, so we do not treat the raw constant as transferable. Decision-directed displacement $\eta_e$ alone is less predictive than margin on matched diagnostics, and the necessary-condition indicator $\eta_e \geq m_0$ has perfect recall but low precision, confirming that the elementary geometry is permissive rather than a new predictive law. Search results lead to a second finding: after the first observed flip for a state, simply expanding its remaining execution variants matches BC-QD on discovery and has higher AUC on all five out-of-sample matrices. This is a deliberately narrow, single-token A100 study (models $\leq$ 1.7B; eleven framework-level regimes), but it yields a useful evaluation rule for diversity-driven robustness search: control for susceptibility and adaptive within-state exploitation before crediting diversity pressure.

---


### 48. [CreativeTrace: Benchmarking the Provenance of Ideas in Long Multi-Party Deliberation](https://arxiv.org/abs/2612.08376)

**<font color=#1a73e8>作者：</font>** Jiazheng Li, Xiaotian Su, Dylan Banarse 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> As Large Language Models (LLMs) take part in human co-creation and group decision-making, they must be able to trace where an idea came from and what became of it. However, current evaluations of LLM creativity focus on the creative product, leaving the deliberative process, how ideas spark, drift and resolve, unmeasured. Tracing this process is a problem of credit assignment. In a long deliberation, the turn that first introduces an idea is often a passing remark, and its fate is often never stated. We present CreativeTrace, to our knowledge the first benchmark for turn-level idea provenance and credit assignment in real multi-party deliberation. It traces 8,667 ideas turn by turn through 246 meetings in over 100k annotated records. The benchmark contains 61,718 natural-length items and 12,256 paired 128k-context variants. Answers comprise identifiers, closed labels, sets or structured combinations, scored by exact match rather than by a model judge. Across twelve evaluated LLMs, locating an idea's origin is consistently easier than determining its outcome, a locate-versus-follow gap. In a separate analysis of 303 pairs of naming and advocacy turns in their contexts, Gemini 3.7 Flash and GPT-5.6 Luna return the later advocacy turn when asked for the naming turn in 28.7% and 24.8% of cases, respectively, an error we call the advocacy pull. When the turns belong to different speakers, such errors can misassign credit. Accuracy falls further as the context grows, and the same errors reach the meeting summaries that LLMs write. CreativeTrace provides a foundation for evaluating and building assistants that give credit where credit is due.

---


### 49. [Transparent Earth: A Foundation Model that Speaks Darwin's Subsurface Dialects](https://arxiv.org/abs/2612.08382)

**<font color=#1a73e8>作者：</font>** Christopher W. Johnson, Sandro Malusà, Pablo Lara 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Subsurface geoscientists regularly apply machine learning for regional or task-specific applications, however, many applications require a global- or multi-task subsurface model. While other fields have moved toward foundation models, building a single global model that can compete with specialized models on the regions and tasks they were developed for remains a challenge in subsurface geoscience. We address this challenge with Transparent Earth (TE), a global foundation model for Earth's subsurface that performs over 200 tasks. Inspired by Darwin's description of the geological record as a history written in changing dialects, TE learns to translate between the many modalities in subsurface data, providing a new approach to understanding and predicting Earth's subsurface properties. The performance of TE is demonstrated using seven different evaluations spanning geothermal energy, oceanic bathymetry, and lithology, matching or outperforming region- and task-specific models developed specifically for those applications. TE achieves this with only 7 million trainable parameters by learning to interpret information provided in-context, not memorizing the multimodal properties -- a contrast with large language models which must both memorize facts and interpret them. The design choices that make this possible are a global, multimodal approach that brings together previously siloed subsurface datasets, the use of nearby observations of many modalities in-context at inference time to inform predictions at each query location, and text-based modality embeddings that allow the model to identify the information most relevant to each prediction with the capability of scaling to many data types. Combining data across multiple disciplines with the ability to incorporate new modalities is a new paradigm for exploring subsurface geoscience questions.

---


### 50. [Fail to See or Fail to Reason? Probing VLMs on Driving VQA with Tool-Derived Scene Text](https://arxiv.org/abs/2612.08390)

**<font color=#1a73e8>作者：</font>** Jie Zhu, Xingpeng Sun, Yibo Yang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> What limits vision-language models (VLMs) in driving visual question answering (VQA): perceiving scene facts or reasoning with them? Prior studies identify weaker perceptual capabilities in smaller models but focus on individual question types, leaving unexplored how incorrect scene facts affect models of different sizes across diverse driving tasks. We introduce DriveTLM, a training-free probe that replaces the image with structured scene text. Off-the-shelf tools extract objects, road layout, relations, and motion from images or videos, and a deterministic textualizer writes their outputs as the only input to a frozen VLM without any domain fine-tuning. The evidence thus becomes controllable: we can replace estimates with ground truth, edit single facts, change their form and selection, or restore the image. We first show that scene text can replace visual input: on DriveBench, it outperforms direct image input and matched prompting baselines across models from small VLMs to GPT-5.5; on LingoQA it also improves video answering. We then show that the representation of scene facts matters: the same tool outputs help most once measurements are interpreted and facts are selected for the question. With the text format fixed, ground-truth scene facts improve performance across all tasks, with the largest gains in Perception. A stronger answering model primarily benefits Planning. These results suggest that perception remains the primary bottleneck across model sizes, while planning also relies on stronger reasoning capabilities. Finally, combining scene text with images further improves performance, demonstrating their complementarity.

---


> [!TIP]
> 当前位于：**1-50**（第 1/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-558](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
