# 📦 其他研究 | 2026年12月14日

> 本类共 **262** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**251-262**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-262**

---

### 251. [Axiom@mReDDIT2026: A Cost-Sensitive Learning Approach to Multilingual Regret Detection and Domain Identification](https://arxiv.org/abs/2612.17253)

**<font color=#1a73e8>作者：</font>** Md. Ajwad Hossain  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> This paper describes the Axiom team's system submission for Task 3 - mReDDIT at the HASOC 2026 shared task. We model the problem as two decoupled sequence classification tasks utilizing language-specific foundational encoders: XLM-RoBERTa for English and MuRIL for Tulu. To address the severe class imbalance inherent in the dataset, where instances of ``No Regret'' heavily outnumber ``Action'' and ``Inaction'', we introduce a cost-sensitive learning approach via a dynamically weighted Cross-Entropy loss function. Furthermore, we concatenate post titles with body texts to maximize contextual signals within our sequence windows. Our proposed methodology achieved highly competitive results, securing a 3rd place overall finish on the English track with a Regret Macro F1 of 0.8335, alongside a 7th place overall finish on the Tulu track (Regret Macro F1: 0.5591). Finally, we provide a token-level error analysis to highlight the linguistic boundaries where the model struggles to differentiate between high-arousal negative emotion and actual regret. Code is available on \href{this https URL}{GitHub}.

---


### 252. [Combinatorial grammar without lexical conservation in the Voynich codex](https://arxiv.org/abs/2612.17262)

**<font color=#1a73e8>作者：</font>** Per E. Kummervold  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The early-fifteenth-century Voynich manuscript (Yale University, Beinecke MS 408) contains roughly 38,000 words written in an undeciphered script across botanical, astronomical, anatomical and recipe folios. Although five scribal hands and two statistical dialects have been distinguished, computational analyses remain divided because word-frequency scaling and character entropies resemble natural language whereas decipherments fail. Here, an analysis of a locked single-codex partition leaving 125 of 226 indexed pages (55.3%) unopened shows that the script reduces to eleven functional sign classes governed by a shared two-dimensional transition graph, yet its scribes systematically overwrite the remaining word-distinguishing slots to satisfy physical page layout. Unsupervised distributional clustering retains 91.9% of within-word spelling predictability at eleven classes (88.1% blind test), and a 24-link planar topology accounts for 98.3% of recurring vocabulary on unseen validation pages (97.8% blind test), unifying all five scribes along one routing gradient (P = 2.2 x 10^-9). Across page-top headroom, wrapped right margins (38.5-fold enrichment versus 0.97-fold across 108,836 medieval Latin manuscript words), vertically alternating left margins and pre-drawn illustration outlines, scribes alter or truncate load-bearing word positions without contextual recoverability, and word-boundary memory resets across every line break in all five hands. These findings indicate rule-governed visual composition rather than conservation of an encoded linguistic text.

---


### 253. [Intervened partial replay for multi-turn agent trajectory repair](https://arxiv.org/abs/2612.17271)

**<font color=#1a73e8>作者：</font>** Hanav Modasiya, R. Patrick Xian, Ahmed Alaa 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The growing presence of AI agents in real-world applications is contrasted by their very limited reliability in task execution, resulting in agent failures that are intrinsically context-dependent and laborious to fix on a case-by-case basis. Failures in multi-turn interactions often occur at long horizons that are hard to foresee at task initiation. To understand and mitigate these failures, we consider measuring agent reliability in multi-turn interactions as life testing and construct local insertion fixes through agent-agent interactions. Inspired by repair mechanisms in conversations and programs, we propose an offline replay method to produce quality instruction interventions using best-of-N sampling, which induce behavioral changes in the agent trajectory leading to repair. Our replay-based approach delegates trajectory intervention to a separate agent, thereby eliminating the cognitive capacity needed for self-initiated repair. Using a single, localized feedback around the failure onset within the agent trajectory, we reduce the inference cost and demonstrate significant performance improvement on existing long-horizon agent tasks without any model capability enhancement, as quantified by the success rate and turn-indexed survival metrics. The results offer insights to designing verbalized controls to shape multiagent interactions that underlie many existing AI agent operations.

---


### 254. [Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead](https://arxiv.org/abs/2612.17284)

**<font color=#1a73e8>作者：</font>** Jessica Bader, Mateusz Pach, Serge Belongie 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Telling whether a video plays forward or backward, the Arrow of Time (AoT), is a natural test of temporal understanding in video and world models. We revisit evaluations of AoT and reveal that asymmetric video codec artifacts persist in videos and their embeddings, providing shortcuts to solving the AoT. To investigate reliance on these cues, we introduce two complementary approaches: COCOCHAOS measures sensitivity to video codec information, and AoT Codec-Free evaluates performance when video codec cues are unavailable. Using two common evaluation paradigms, probing and violation of expectation, we find that AoT assessment is sensitive to video codec artifacts, suggesting that some performance previously attributed to semantic AoT understanding may instead arise from video codec shortcuts. Code is available at this https URL.

---


### 255. [Do Generators Think in Pixels? Locating Reasoning in Image and Video Generators](https://arxiv.org/abs/2612.17285)

**<font color=#1a73e8>作者：</font>** Qianqi Yan, Jinru Han, Kaizhi Zheng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image and video generators are increasingly tested as visual reasoners: given a problem as an image, they must generate the answer. When they succeed, it is unclear whether the reasoning happened in pixels or in words, and when they fail, whether they lacked the answer or the ability to draw it. We separate these cases with PixelProbe, a diagnostic suite curated from existing benchmarks: 1,800 problems from ten benchmarks, from text-only math to visual math to mazes, ARC and Queens, posed in paired views: solve and draw the answer, draw an answer we give, and answer in the model's own words. We test generators grouped by where reasoning can happen: in the denoiser, in a vision-language encoder, or in written text. Only one model solves text and visual math, and it does so by reasoning in text and rewriting the task into an instruction that states the answer; all others, including a unified model with its thinking mode on, solve almost nothing. Yet the same models draw a given answer most of the time, and one model's thinking trace states the correct answer for 28% of numeric problems while its image shows none of them; the successful model draws the value its rewritten instruction states in 98% of filled answer boxes. Apparent solving in pixels is mostly a shortcut: models solve the mazes whose path follows the outer corridor and few others, and given the full solution they still cannot draw ARC grids or Queens boards. Today's generators reason in words, not pixels, and fail most at carrying the answer from words to the image.

---


### 256. [ATLAS: Agentic ASR Tuning for Research Labor Scaling](https://arxiv.org/abs/2612.17287)

**<font color=#1a73e8>作者：</font>** Masao Someki, Samuele Cornell, Kuang-Da Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multilingual automatic speech recognition (ASR) models now cover a wide range of languages, but adapting them to a specific low-resource language still requires substantial research labor. This labor does not scale easily, because adaptation to each new language remains dependent on human trial-and-error. We tackle this bottleneck by introducing \textit{A}gentic ASR \textit{T}uning for Research \textit{LA}bor \textit{S}caling (\textit{ATLAS}), an open-source agent workflow built on ESPnet3 that automates iterative experimentation. Given a natural-language objective and an initial recipe, ATLAS executes experiments and accumulates empirical knowledge to guide subsequent decisions. We evaluate ATLAS in two complementary settings: low-resource ASR tasks on seven languages for assessing the agent's capability to autonomously adapt systems, and the 100-hour subset of LibriSpeech as a controlled setting for analyzing compute and research labor efficiency. We compare against Optuna, a standard hyperparameter-optimization framework, zero-shot multilingual ASR baselines and expert human tuning in terms of ASR performance. Results suggest that autonomous agents can reduce manual trial-and-error in low-resource ASR, approaching strong non-agent performance on most languages while requiring substantially less human effort.

---


### 257. [Random Splits Overstate Knowledge Tracing](https://arxiv.org/abs/2612.17303)

**<font color=#1a73e8>作者：</font>** Haiwei Yu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Knowledge tracing (KT) models predict whether a learner will answer the next question correctly. Public KT benchmarks, including the widely used pyKT protocol, assign whole learners at random to training and test sets, so a model is trained on other learners' interactions that happen later in calendar time than the interactions it is tested on. A deployed model never has that information. We introduce KT-Timeline, a paired protocol that measures what this does to reported accuracy. On five public benchmarks we fix a cut-off time and score every model twice on exactly the same test interactions after the cut-off: once trained under the standard random learner split and once trained only on interactions before the cut-off. An amount-matched control separates the loss of training data from the shift in time, and a negative control repeats the comparison on interactions before the cut-off. Across four sequence models and a tree-based population-statistics probe, the standard split gives AUC that is 0.5 to 7.2 points higher on these future interactions, on every benchmark more than the margin between the two best sequence models. The gap comes from training on the future rather than from having less data in 17 of 25 model-benchmark pairs, is much smaller on interactions before the cut-off, and reaches 11.9 points on ASSISTments 2017 items never seen before the cut-off. Holding out the test learners' schools lowers AUC as well. The protocol also reorders models: on NeurIPS tasks 3-4 a feature-based logistic model moves from below to above every deep sequence model (Kendall tau = 0.50 over eight models). We argue that KT benchmarks should report a global-timeline evaluation alongside the random learner split, and we release code that regenerates every split from public data.

---


### 258. [Smoke on the AI Waters: Benevolent Intentions, Unintended Consequences. A Perspective on AI Alignment through Representational Shifts](https://arxiv.org/abs/2612.17306)

**<font color=#1a73e8>作者：</font>** Augusto Camargo  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI alignment involves both making systems follow intended objectives and deciding whose intentions and values should guide them. Technical control and independent safety evaluation do not, by themselves, establish the legitimacy of those choices or the accountability of the institutions making them.
This perspective examines alignment through seven representational shifts drawing on sociology, industrial history, urban planning, oncology, and philosophy of technology. The tobacco precedent distinguishes declared benevolence from independently supported assurance; urban planning separates operational safety from contested social purposes; oncology motivates differentiated risk assessment and adaptive intervention. A dialogue with Shannon Vallor's AI mirror raises questions about human agency and, drawing on her published talk abstract, epistemic dispossession. Demis Hassabis's call for research outside technology companies connects technical safeguards with independent scrutiny. Each shift makes its assumptions, questions, and limits explicit.
Building on work on normative and technical alignment, the article develops a definition-matching distinction, five conceptual propositions, and a Dual Alignment Framework. The framework examines system behavior alongside institutional accountability: who can authorize, contest, and revise objectives, and what evidence supports confidence in the resulting behavior? Reliable behavior and legitimate objective-setting require distinct but interacting forms of scrutiny. The contribution is an analytical instrument for AI safety and governance, not an empirically validated solution. Its analogies establish neither equivalence between industries nor the effectiveness of proposed interventions.

---


### 259. [Learning Without Looking Back: Spherical Prototype Routing and Chebyshev Adaptation for Domain-Incremental Learning](https://arxiv.org/abs/2612.17312)

**<font color=#1a73e8>作者：</font>** Soham Lahiri, Bikash Santra  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Domain-incremental learning (DIL) requires adapting to sequential domains without catastrophic forgetting or access to domain identities at inference. We propose ScePA, a rehearsal-free framework that integrates spherical prototype-based domain routing with parameter-efficient continual adaptation. First, our k-nearest-neighbor Domain Spherical Codebooks (kNN-DSC) identify domains by aggregating top-$k$ cosine similarities over spherical prototypes constructed from frozen DINOv3 features. Second, we introduce domain-specific low-rank adaptation of higher-order Chebyshev coefficients in a pretrained Kolmogorov--Arnold Network (ChebyKAN), with GPM-inspired null-space initialization to mitigate cross-domain interference. Third, a regularized shared classifier reduces parameter overhead while limiting forgetting through weight anchoring and cosine constraints. Experiments across six DIL benchmarks demonstrate strong routing and classification performance with limited forgetting. On DomainNet, kNN-DSC achieves $91.01\%$ routing accuracy and $88.28\%$ macro-F1, exceeding the strongest baselines by $6.72$ and $8.06$ percentage points, respectively. ScePA achieves oracle/routed average accuracies of $75.45/74.29\%$, $91.30/91.56\%$, and $99.54/99.54\%$ on DomainNet, Office-Home, and PACS, respectively, with oracle accuracy gains of $6.34$, $2.70$, and $0.70$ points over the strongest reported baselines. These results demonstrate the effectiveness of combining explicit domain routing with interference-aware coefficient-space adaptation for rehearsal-free DIL.

---


### 260. [Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval](https://arxiv.org/abs/2612.17335)

**<font color=#1a73e8>作者：</font>** Honggyu An, Mungyeom Kim, Minkyeong Jeon 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Streaming feed-forward 3D Gaussian Splatting (3DGS) processes a stream of input images, enabling scalable reconstruction of long sequences and scene updates as new observations arrive. However, existing methods predict pixel-aligned Gaussians and therefore generate redundant Gaussians in overlapping regions, which make the representation heavy and expensive, accumulate misalignment across chunks, and interfere with one another, corrupting the renderings of other chunks. In this paper, we present ReMemSplat (Retrieval from Token Memory for Gaussian Splatting), which extends query-based feed-forward 3DGS with two memories from which each chunk retrieves information of previous chunks, by rendering and by token selection. Since reconstructed regions need not be generated again, ReMemSplat retrieves previous Gaussians from a 3D Gaussian spatial memory by rendering them into the current views, and initializes queries only in newly observed or poorly reconstructed regions. To better recover these regions, the decoder retrieves relevant tokens from a token memory retrieval. A streaming token refiner further retrieves the existing tokens affected by the current chunk and refines them with the new ones, preventing each chunk from degrading the renderings of the others. Across five datasets, ReMemSplat outperforms offline and streaming baselines, scales to sequence lengths at which offline methods run out of memory, and supports continual scene updates.

---


### 261. [MAGE: Metric Agentic Geometry Estimation using Accidental Rulers](https://arxiv.org/abs/2612.17342)

**<font color=#1a73e8>作者：</font>** Guangzhao He, Linyi Jin, Pratul P. Srinivasan 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern geometry estimation models can reliably recover relative scene geometry from an image or video, but often struggle to accurately estimate its metric scale. Learning to estimate scale accurately requires large amounts of real-world data, which are difficult to collect outside of controlled indoor environments or driving vehicles. As a result, current metric depth estimators rely heavily on synthetic datasets or narrow sensor domains, causing severe generalization errors when applied to arbitrary and unconstrained real-world inputs. In this work, we unlock vast quantities of in-the-wild supervision by leveraging accidental rulers - objects present in images and videos, whose physical dimensions are known or can be found on the Internet. To utilize these cues, we introduce an agentic pipeline that automatically identifies these rulers, retrieves their physical size distributions, and uses them as scale references to convert relative geometry into accurate metric depth. Using this pipeline, we curate a diverse metric depth dataset of 100K frames derived from 2.3 million video clips, and use it to train a monocular metric depth model. Our model outperforms existing state-of-the-art baselines, reducing average absolute relative error by 24.2% on standard metric depth benchmarks across a varied collection of indoor and outdoor datasets, demonstrating that our agentic data curation pipeline offers a highly effective approach to obtaining scalable 3D vision training data grounded in real-world metric scale.

---


### 262. [SoPhy: Physically Plausible Video Generation via Self-Distillation](https://arxiv.org/abs/2612.17344)

**<font color=#1a73e8>作者：</font>** Md Haider Zama, David Romero, Salman Khan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video diffusion models can synthesize visually realistic scenes but often struggle to generate physically plausible motion and interactions. Recent approaches address this limitation by transferring knowledge from separately pretrained video understanding models. We investigate whether useful physical guidance can instead be obtained from the generative model itself. Our approach builds on a simple observation: conditioning a video model on sparse keyframes improves the physical plausibility of the videos generated through interpolation. Motivated by this property, we introduce SoPhy, a method for improving physical plausibility with self-distillation. We first adapt a pretrained video diffusion model to keyframe interpolation and use it as a teacher for a student without the additional keyframe information. By aligning pairwise relations between their intermediate features, we transfer the physical plausibility benefits of interpolation to video generation. We update the teacher through an exponential moving average of the student to benefit from improved physical plausibility. Our experiments demonstrate improved physical plausibility over representation alignment baselines using large pretrained models.

---


> [!TIP]
> 当前位于：**251-262**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-262**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
