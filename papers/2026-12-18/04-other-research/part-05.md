# 📦 其他研究 | 2026年12月18日

> 本类共 **261** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-261](./part-06.md)

---

### 201. [Rethinking $\mathsf{r}\text{-}\mathsf{PKP}$: a New Formulation for the Relaxed Permuted Kernel Problem](https://arxiv.org/abs/2612.26769)

**<font color=#1a73e8>作者：</font>** Giuseppe D'Alconzo, Andrea Gangemi, Lorenzo Romano 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The Permuted Kernel Problem (PKP) asks, on input three matrices $\boldsymbol{H}, \boldsymbol{X}, \boldsymbol{Y}$, to find a permutation matrix $\boldsymbol{P}$ such that $\boldsymbol{H} \boldsymbol{P} \boldsymbol{X} = \boldsymbol{Y}$. It underlies several post-quantum signature schemes, most notably PERK, a former candidate in the second round of NIST's additional call for digital signatures. To achieve better performance and smaller signatures, the first version of PERK based its security on a relaxed assumption: given a PKP instance, $\boldsymbol{P}$ only has to satisfy $(\boldsymbol{H} \boldsymbol{P} \boldsymbol{X})\boldsymbol{v} = \boldsymbol{Y} \boldsymbol{v}$ for some non-null vector $\boldsymbol{v}$. In this work, we rephrase the relaxed problem so that it depends neither on the PKP instance nor on the vector $\boldsymbol{v}$. We show that it suffices to find $\boldsymbol{P}$ such that $\boldsymbol{H} \boldsymbol{P} \boldsymbol{X} - \boldsymbol{Y}$ has a rank deficiency. This generalized formulation is easier to model and allows us to design an algebraic attack inspired by those of MinRank and Rank Syndrome Decoding, writing a polynomial system in the entries of $\boldsymbol{P}$. Moreover, we can consider it as linear in the minors of $\boldsymbol{P}$ and provide some results on them, which may be of independent interest.

---


### 202. [Context-conditioned reinforcement learning for greenhouse climate control: When does conditioning on physical coefficients help?](https://arxiv.org/abs/2612.26788)

**<font color=#1a73e8>作者：</font>** Gürkan Soykan, Önder Babur, Qingzhi Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Greenhouses differ in physical coefficients that are largely constant within a season, so a controller trained for one greenhouse faces different dynamics in another. Single-glass covers, for instance, can have two to three times the heat-transfer coefficient of double-glass covers. Reinforcement learning studies that vary these coefficients treat them as parametric uncertainty and mostly resample them at every step without supplying their values to the policy. It remains unclear for which coefficients a policy gains from receiving the value as context, and whether the gain depends on how the coefficient varies. In a simulated lettuce greenhouse, we ranked its seven greenhouse coefficients with a model-based screen before training soft actor-critic policies with or without each coefficient in their observation. Conditioning gave a detectable return gain only for the two coefficients ranked highest, the cover heat-transfer coefficient and the radiative heat load. The cover coefficient was fixed within a season or resampled at every step, and evaluation used held-out weather years. With the coefficient fixed within a season, conditioning raised profit by 0.47 EUR m$^{-2}$ per season, mainly through 8% lower heating cost. With per-step resampling, conditioning made no statistically significant difference to profit. An online estimate from routine measurements kept profit statistically equivalent to that with the true value, whereas a policy receiving six hours of observations did not. For a policy that transfers between greenhouses without retraining, these simulation results suggest selecting the coefficient before training from the greenhouse model and holding it fixed within each training season.

---


### 203. [PhaseOT: Structural Phase-Hypothesis Optimal Transport for Multivariate Time Series Forecasting](https://arxiv.org/abs/2612.26795)

**<font color=#1a73e8>作者：</font>** Muhammad Bilal Akram Dastagir, Omer Tariq, Saif Al-Kuwari  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multivariate time-series forecasting remains fragile under phase shifts, recurring regimes, and non-stationary dynamics. Existing approaches commonly encode local history into a single latent state or retrieve one matching pattern, limiting their ability to represent several plausible temporal phases. We propose PhaseOT, a forecasting framework that formulates global temporal reasoning as structural phase-hypothesis alignment. PhaseOT constructs multiple candidate trajectories from a learnable global phase memory and compares them with the current history using a joint cost over value, slope, curvature, and cyclic offset. A differentiable entropic Sinkhorn solver computes a globally normalized transport plan between local temporal states and candidate phases. Barycentric projection produces an aligned phase representation, while the expected transport cost and entropy provide a confidence signal that controls its fusion with local history. A low-rank channel mixer supports scalable multivariate interaction without constructing a dense channel-dependency matrix. Compared with nine baselines on eight benchmarks, PhaseOT consistently ranks consistently among the two strongest methods in average MSE and MAE across all eight datasets, while maintaining controlled memory growth on high-dimensional data. Structural-cost ablations identify value matching as the dominant cue, with smaller gains from the derivative terms, while phase-resolution ablations validate globally coupled transport and the learned phase prior.

---


### 204. [Joint Image and Segmentation Mask Generation via Layout-Conditioned Diffusion Transformers for Low-Data Segmentation Dataset Augmentation](https://arxiv.org/abs/2612.26806)

**<font color=#1a73e8>作者：</font>** Alex Senden, Robert H. Gulden, Christopher J. Henry  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training state-of-the-art semantic segmentation models generally requires large quantities of annotated training data. Manually producing segmentation annotations is time-intensive, and the human labor is particularly costly in domains requiring expert knowledge, such as agriculture or manufacturing. To reduce this annotation burden, we propose a novel deep generative augmentation framework that uses spatial layout conditioning to jointly generate synthetic images and their corresponding segmentation masks. Our approach introduces a parameter-efficient extension to a pretrained multimodal diffusion transformer architecture through the addition of distinct token processing streams for the segmentation mask and layout condition modalities. We evaluate the proposed approach in low-data scenarios using datasets from agriculture, manufacturing, and generic perception domains. Across all experiments, downstream segmentation models trained using our proposed augmentation method achieve greater mIoU scores than unaugmented baseline models and models trained with two existing deep generative augmentation methods. On the agricultural and manufacturing datasets, models trained with our augmentation match or exceed unaugmented models trained with two to 3.4 times as many annotations.

---


### 205. [Towards a medical world model: architecture, roadmap and endgame](https://arxiv.org/abs/2612.26808)

**<font color=#1a73e8>作者：</font>** Xiaofan Zhang, Hongsheng Li, Qi Dou 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence (AI) systems can now interpret medical images, take a patient history through dialogue and, increasingly, act as agents. To learn from the consequences of their actions, these agents need an environment that can simulate those consequences. Patient care offers little room for learning by trial and error. Medicine has used simulation for decades to practice encounters, rehearse procedures and study how patients respond to treatment. It also organizes its knowledge into practice, form and function. We argue that medicine's simulators and this division of its knowledge, combined with recent advances in world models, define the architecture of a medical world model. It has three layers that follow this division: an interactive layer for encounters and procedures, a structural layer for anatomy, and a dynamic layer for physiology and the course of health and disease over time. Each layer is checked against the discipline it draws on, and approaches to world modeling from AI and from medicine can each contribute to one or more layers. Models of each layer, now mostly built and used separately, would first be coupled decision by decision and then integrated into one jointly learned model. The endgame is a model from which a digital twin can be made for each person and updated as their condition changes. On that twin, a treatment's outcome over days, months and years could be forecast before it is given. The same model could also be sampled as a virtual population or populated with a hospital's patients, staff and resources, to serve drug and device development, the training of clinicians, the testing of AI agents and the organization of care.

---


### 206. [The Finite Convex Geometry of Text Embeddings](https://arxiv.org/abs/2612.26809)

**<font color=#1a73e8>作者：</font>** Ryunosuke Abe, Takatomi Kubo, Kazushi Ikeda  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> How is linearly readable semantic information organized within embedding spaces, and which aspects are shared across models? Linear decodability alone does not characterize geometric organization, and even identical predictive behavior leaves coordinate ambiguity in learned representations. We focus on convex combinations, which commute with affine transformations and readouts while preserving mixture coefficients. This motivates geometric analysis via affine readouts within models and testing whether independently fitted models share convex structure without estimating coordinate alignment. Using archetypal analysis, we construct finite convex representations with a small set of archetypes estimated within the data's convex hull from embedding geometry alone. In multiple embedding models, this convex approximation largely preserves classification performance and relative score structure across labels. Although individual archetypes are selective for specific labels, almost all documents are represented by convex mixtures of archetypes with different predicted labels. These mixtures outperform discrete assignment to a single archetype and reflect continuous inter-label structure. In cross-model comparisons, matching independently fitted archetypes solely via mixture coefficients on shared documents reveals geometric correspondence among strongly matched pairs and shared relative readout score profiles across labels. Transferring mixture coefficients onto matched archetypes of another model predicts its relative scores, thus extending this correspondence to the document level. These results suggest that the organization of linearly readable semantic information is reflected in the finite convex geometry of text embeddings, and that this structure is partly shared across models. Finite convex representation thus offers a geometric framework for analyzing the shared semantic structure.

---


### 207. [PromptRoute: Routing Different Image Customization Tasks in a Unified Model via Simple Prompts](https://arxiv.org/abs/2612.26844)

**<font color=#1a73e8>作者：</font>** Shiwen Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We question whether there exist any conflicts when learning multi-reference subject-driven image generation and content-preserving style transfer given content reference and style reference within a unified model. The conclusion is no, and our PromptRoute's solution is simple: we attach "Compose the pictures" for multi-ref subject generation, and "Style Transfer the style of Figure 2 to Figure 1, and keep the content and characteristics of Figure 1." for content-preserving style transfer during training and inference. Such simple prompts distinguish the tasks and eliminate the confusion.

---


### 208. [LORE: Streaming 3D Reconstruction with Local Recurrent Memory](https://arxiv.org/abs/2612.26849)

**<font color=#1a73e8>作者：</font>** Haolong Li, Joerg Stueckler  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Mobile robots need to estimate their motion and reconstruct nearby geometry from continuous observation streams while keeping computation and memory use bounded in each time step. Recurrent geometry models compress an expanding image observation history into a fixed-size state, but often exhibit drift on long trajectories. While recent methods refine state updates to better preserve historical context, we reconsider what the state should retain. We introduce LORE, which uses local geometric supervision to train its recurrent state as observer-centric working memory. We demonstrate that the state implicitly re-anchors as the camera moves, retaining nearby geometry while gradually forgetting regions that leave view. In our experiments, our method improves long-horizon prediction accuracy over prior recurrent approaches without additional memory-management modules or specialized update rules. Project page: this https URL

---


### 209. [Studying Mathematical Reasoning through the Gadget Game](https://arxiv.org/abs/2612.26859)

**<font color=#1a73e8>作者：</font>** Jonas Bayer, Jacob Loader, Katherine M. Collins 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Mathematicians regularly come up with multi-step solutions to difficult problems, formulating intermediate statements, deciding which ones to attempt to prove, and judging when to start, stop, or come back to a question. While critical to expert mathematical reasoning, such cognitive feats are not restricted to those with substantial mathematical training. What drives these and similar cognitive processes in people (and machines) across a broad range of mathematical experience? Studying mathematical reasoning is challenging, in part because of a lack of engaging yet controlled environments in which to do so. We introduce a new game -- the Gadget Game -- for this purpose. As a proof of concept, we show that any instance of the semigroup word problem can be encoded as a level, so the game can in principle express any formal statement. In practice, however, we create levels by manually translating mathematical statements; the resulting puzzles do not require in-depth mathematical knowledge and are often enjoyable to play. This makes the game suitable for large online studies with a broad range of participants and potentially serving as an engaging environment for people to develop their own reasoning capacities. Here, we introduce the Gadget Game framework and provide an initial glimpse into some human play behaviour through a think-aloud study with two experienced mathematics students. We believe the Gadget Game is a ripe domain for interesting research in mathematical reasoning across natural and artificial intelligence.

---


### 210. [Low-COSDD: Unsupervised Denoising for Low-Intensity Microscopy](https://arxiv.org/abs/2612.26863)

**<font color=#1a73e8>作者：</font>** Benjamin Salmon, Claire Gizowski, Oliver Hahn 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unsupervised deep learning-based denoisers can accurately remove microscopy noise with only unpaired, noisy training images. To that end, an explicit noise model is trained within an image reconstruction task, which incentivises a separation of noise and signal. Existing noise models assume pixel intensities to be continuous, unbounded random variables, which is reasonable for high-photon settings. However, we find that for low-intensity settings, which would arguably benefit most from denoising, this assumption leads to degraded results as pixel intensities take on a narrow range of discrete values close to the detection lower bound. In this paper, we show that we can relax this assumption by replacing the Gaussian distributions commonly used to model noisy pixel intensities with discretised logistic distributions, thus allowing the modelling of bounded, discrete intensities. We demonstrate the problem and our proposed solution on two state-of-the-art denoisers (COSDD, PPN2V) and show that our model enables superior denoising of low-intensity microscopy data.

---


### 211. [Trading Loops for Layers: Distilling Recurrent-Depth Transformers into Feed-Forward Students](https://arxiv.org/abs/2612.26865)

**<font color=#1a73e8>作者：</font>** James O' Neill, Fergal Reid  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recurrent-depth transformers such as Ouro and Huginn apply a shared block of layers several times. This buys depth without adding parameters, and it charges a full pass through the block for every loop at inference. We study the opposite trade. We unroll $t$ loops of a pretrained looped model into $t$ untied copies of its block, an ordinary feed-forward transformer with the layer evaluations of the teacher at $t$ loops, and train it towards the teacher's full-loop behaviour with a rank-32 adapter per block, fitted on gold-labelled multiple-choice data and merged into the weights at a scale of $0.7$. Where the copy does not reproduce the teacher, as for Ouro beyond one loop, the student is first distilled on a few billion tokens. We show that when the teacher's per-loop updates shrink at rate $\rho$, its output at $t$ loops is within $O(\rho^{2t})$ nats per token of its output at any larger loop count, so the depth a student needs does not grow with the number of loops it replaces. For Huginn we measure $\rho\approx0.85$. On a ten-task suite, Ouro-1.4B students with 24 and 48 layers exceed the teacher at the same number of layer evaluations by $11.1$ and $3.3$ points, and the 72-layer student matches the teacher at three and four loops. On six multiple-choice tasks, Huginn-3.5B students exceed the teacher at the same recurrence count by $6.7$ to $10.5$ points. Trained without labels on the 32-step teacher's outputs alone, a 12-step student matches the teacher at 32 steps. A looped control with one shared adapter of the same size matches the students at 4 and 8 steps and falls $2.9$ points behind at 12. The price is weight memory, $t$ copies of the block for Ouro and under $5\%$ more parameters for Huginn. The gains are largest on multiple-choice tasks, and on generative reasoning the 72-layer student trails the three-loop teacher by $3.5$ points.

---


### 212. [The Exponent of Sequential Calibration Against Adaptive and Oblivious Adversaries](https://arxiv.org/abs/2612.26869)

**<font color=#1a73e8>作者：</font>** Zhen Zou  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Adaptive and oblivious adversaries give the same minimax exponent for exact binary calibration. It is $E = \max_{a \ge 0} (1 + b(a)) / (2 + a)$, where $b(a)$ is the growth exponent of sign preservation with reuse on $n$ cells with $\lfloor n^a \rfloor$ requests. At the same horizon $T$, the ratio of the two values is $O((1 + \log T)^8)$. We prove $0.5711468219 < E \le 3000/4703$ and give a polynomial-bit forecaster with exponent $500/779$. Between consecutive logarithmic scales $(\log n)^k$ and $(\log n)^{k+1}$, the fraction of signs preserved tends to $2^{-k}$. Adaptation strictly increases the value at $T = 3, \ldots, 8$. The Lean 4 formalization of the core equivalence and the rational certificate checkers accompany the paper at this https URL .

---


### 213. [The Unified IQA Benchmark: a common scale, ceilings and evaluation by components for full-reference image quality datasets](https://arxiv.org/abs/2612.26873)

**<font color=#1a73e8>作者：</font>** Nuria Alabau-Bosque, Jorge Vila-Tomás, Pablo Hernández-Cámara 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Full-reference image quality assessment (IQA) metrics are typically trained and compared with one correlation per dataset, which hides differences in scale, viewing geometry, measurement noise and overlap between training and test data. We present the Unified IQA Benchmark (UIB), which treats 14 subjective datasets as measurements of one quantity, guided by perceptual sensitivity. Without new experiments, eight datasets with a true zero at the undistorted reference (17,446 distorted images, 79 distortion types and 430 type-by-amplitude cells) are placed on one just-objectionable difference (JOD) scale with a single factor each (tier A). Six further datasets keep only their orderings and serve as an external test on new distortions, viewing distances, small images and preferences (tier B). For every subset the UIB gives three points of comparison (a noise ceiling, a ceiling against a different experiment and a single-observer baseline), splits grouped by reference across datasets, the viewing geometry of each experiment and an evaluation in four components (all distorted images, between cells, within types and within cells). We benchmark 21 full-reference metrics, from classical and early-vision models to deep features. On single datasets some metrics exceed the cross-experiment ceiling, following the conditions of that experiment. On the UIB no single metric reaches it: the best reach 0.83-0.84 over all distorted test images (ceiling 0.92). Within cells the best metric correlation falls to 0.57 (ceiling 0.89) on the distorted images it was not trained on, and matches a single observer in only 60% of their cells. The UIB is publicly released.

---


### 214. [Student Perceptions of QMplus Usability in a Sino-British Transnational Education Programme](https://arxiv.org/abs/2612.26878)

**<font color=#1a73e8>作者：</font>** Dimitrios Chiotis  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Virtual learning environments (VLEs) form an important part of transnational education, but students may experience difficulties when platforms operate across languages and institutional systems. This study examines how Queen Mary students in Hainan within a Sino-British computational sciences and engineering programme perceive the usability of QMplus and what changes they believe would improve their experience.
A questionnaire collected 97 responses across four years of study, with most respondents in Year 3. The analysis combined descriptive statistics, four exploratory Spearman correlations, ranked preferences for improvements, and descriptive coding of open responses.
Most respondents considered the VLE useful for their learning (82.5\%). However, 59 of 93 respondents reported missing at least one deadline, announcement, or required activity because they had not seen or understood the online information. Translation of assessment instructions was common (80.4\% at least sometimes), including among students comfortable using an English-language learning environment. Greater English-language difficulty was associated with more frequent assessment translation ($\rho$=0.491), while platform-switching overload was associated with more missed information ($\rho$=0.277). Both associations remained significant after Holm adjustment across four correlations.
The findings suggest that perceived usefulness can coexist with difficulties finding, interpreting, and keeping track of information. Students' preferences and comments identify bilingual guidance, clearer terminology, consistent module organisation, consolidated calendars, and accessible support as priorities for evaluation. Its findings concern one programme, rely on self-reported experiences, and predominantly reflect Year 3 respondents.

---


### 215. [Comparing Blind Restoration and Image-to-Video Generation for Identity Verification under Face Degradation](https://arxiv.org/abs/2612.26883)

**<font color=#1a73e8>作者：</font>** Yen Nguyen Thi, Huyen Dao Thi, Hieu Vu Dinh 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Severe image degradation undermines the reliability of automatic face verification. In this paper, we compare two inference paradigms that produce verification-relevant facial representations from synthetically degraded images. Blind face restoration, represented by GFPGAN, OSDFace and CodeFormer, returns a single restored image, whereas image-to-video generation, represented by Wan 2.1 and Wan 2.2, returns a short sequence from which one frame is taken. We test the outputs against an independent clean image of the same identity from Labeled Faces in the Wild, using ArcFace and FaceNet512 embeddings, across five degradation types, three severity levels and two pose protocols on 250 identities. We score every cell against all cross-identity impostor pairs with threshold-independent measures. We note that image-to-video generation does not hold a general advantage, exceeding OSDFace in 14 of 96 matched comparisons. However, restoration is stronger under severe low light, reaching an area under the curve of 0.838 against 0.628, while generation retains a modest edge under Gaussian blur, and severe motion blur is a near tie whose direction depends on the recognition backbone. Under mild corruption, processing of either kind falls below the unprocessed image in 47 per cent of comparisons, declining to 4 per cent at the severest level. Rank-1 identification nevertheless collapses for every pipeline, and most outputs lie closer to another identity than to the correct one. We conclude that the apparent advantage of video generation is largely a product of evaluation design, and that verification compatibility should not be read as identity recovery.

---


### 216. [Conformal Prediction for Reliable Visual Place Recognition](https://arxiv.org/abs/2612.26890)

**<font color=#1a73e8>作者：</font>** Amanuel S. Gebreyesus, Amr Alkhatib, Stephanie Lowry  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Robots and autonomous systems need reliable localization for long-term autonomous navigation. Without an understanding of the uncertainty in the localization predictions, a wrong result could lead to failure in the localization and navigation systems. In this paper, we propose a conformal-prediction-based approach to uncertainty quantification for Visual Place Recognition (VPR), image-based localization systems. Conformal prediction is an uncertainty quantification framework that constructs prediction sets of variable size, indicating the uncertainty of the underlying model, while providing a guarantee that a true match is contained within the set with a user-defined confidence level. We evaluate coverage accuracy and characteristics of the retrieved sets by applying the proposed approach to five VPR techniques and five benchmark datasets. Moreover, we show how incorporating uncertainty-aware predictions can offer advantages over another thresholding method and conventional nearest neighbor retrieval method that typically produces top-k predictions with over-confidence.

---


### 217. [Do Bitcoin Holders Move Quantum-Exposed Coins? Evidence from Key-Level Exposure and Flows, 2009-2026](https://arxiv.org/abs/2612.26891)

**<font color=#1a73e8>作者：</font>** Saurabh Kumar, Marisha Sahay  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> A large quantum computer could derive a Bitcoin private key from its public key, and coins whose key is already on the ledger would be the first at risk. Counts of those coins exist as snapshots and address-level series, but none separates the flows into and out of the exposed stock or tests whether holders moved as the threat drew closer. We assign every output an exposure height under the draft standard BIP 362, matching keys rather than addresses, and follow the exposed stock month by month from 2009 to November 2026. Our count is within 0.009% of an independent key-level count. Through 30 November 2026, most exposed value had not moved, and the stock was growing. It held 7.24 million BTC (35.96% of supply), up from 29.0% in January 2021, mostly in reused SegWit outputs exposed in place by other spends. Across 12 pre-registered milestone tests from 2024 to 2026, no increase in moves to fresh keys survives multiple-testing correction, and dormant early P2PK coins almost never moved. In a post-cut check through 13 December 2026, after a U.S. government advisory and developer statements, the exposed stock fell by 878,277 BTC to 6.36 million BTC (31.59%). Outputs of at least 100 BTC (92.2% of that drop) and reused hash-based formats (92.2%) drove the decline, while 98.8% of P2PK stayed unspent. Stopping address reuse shrinks most current exposure without a soft fork, yet roughly a third of supply stays in dormant coins.

---


### 218. [From Motion Space to Perception Space: Rendering-Domain Reinforcement Learning for Text-to-Motion Generation](https://arxiv.org/abs/2612.26893)

**<font color=#1a73e8>作者：</font>** Xinhao Cai, Minghang Zheng, Xuanlin Ren 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Human motion generation aims to synthesize motions that are both physically natural and consistent with textual conditions. Although recent diffusion-based approaches achieve promising results, their objectives are mainly defined in the 3D motion space through reconstruction or distribution matching, providing only indirect supervision that may be misaligned with the perceptual quality of rendered motions. In this work, we propose a perception-guided post-training framework that optimizes motion generation through perceptual feedback from rendered videos. Given a generated motion sequence, we render it into a video and leverage video models with rich visual priors to evaluate motion quality beyond local pose- or frame-level criteria. We further introduce a perception-space reward that integrates physical plausibility, temporal coherence, visual realism, and text--motion consistency, providing comprehensive feedback for refining the generation policy. Motivated by the same gap between motion-space proximity and visual perception, we also design rendering-aware metrics that complement conventional motion-space evaluation and better align with human judgments of individual samples. By bridging 3D motion synthesis and video-based perceptual assessment, our framework enables more realistic, coherent, and semantically aligned human motion generation. Quantitative and qualitative results demonstrate the effectiveness of our method across multiple motion generation models.

---


### 219. [The Price of Asking Again: Optimal Clarification by AI Assistants When Unneeded Questions Accumulate Annoyance](https://arxiv.org/abs/2612.26901)

**<font color=#1a73e8>作者：</font>** Tammar Shrot  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> An AI assistant given an underspecified request can ask a clarifying question or act on an assumption. Published rules weigh the value of the answer against a fixed cost per question. We let that cost depend on history: unneeded questions raise a user-annoyance state, which recovers over time and makes later questions costlier. We formulate a Markov decision process with an imperfect ambiguity detector and prove that the optimal rule is the static value-of-information rule plus a state-dependent price of future annoyance. We give the exact loss of any other rule, show that thresholds rise with annoyance when all questions annoy equally or recovery is fast, give an explicit condition under which the static rule suffices, and price a miscalibrated detector in closed form when the cost of a question is constant. An assistant that learns an unknown user tolerance can be locked out, never asking, never learning; we give a necessary and sufficient condition, bound action-gap regret under a stronger one, and show that posterior sampling or passive observations of behavior remove lock-out. On a parameter grid with published benefits and detector error rates and assumed annoyance dynamics, the static rule is within 0.01% of optimal in 63-84% of scenarios, and a single policy burdens both tolerant and sensitive users.

---


### 220. [Density Gradient-Guided Clustering (DGGC): Learning Reusable Neural Potentials for Mode Seeking in High Dimensions](https://arxiv.org/abs/2612.26906)

**<font color=#1a73e8>作者：</font>** Khadidja Wissal Baki, Guénaël Cabanes, Parisa Rastin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mode-seeking clustering identifies clusters by following density gradients toward local density maxima. However, estimating these gradients becomes challenging in high-dimensional spaces, and accurate gradient estimation does not necessarily ensure reliable cluster recovery. We introduce Density Gradient-Guided Clustering (DGGC), a neural clustering method that reconstructs a scalar log-density potential through contrastive density-ratio estimation against a Gaussian reference distribution. The resulting conservative score field enables adaptive mode seeking without prescribing the number of clusters. Once trained, DGGC assigns new observations to existing clusters without retraining or accessing the training data. Extensive experiments on synthetic and real-world datasets demonstrate the effectiveness of DGGC, with improved basin recovery and lower computational costs than classical density-gradient estimators in controlled comparisons. Our geometric analysis reveals that low global score errors can conceal substantial errors along directions relevant to cluster separation, highlighting the importance of directional accuracy for modal clustering.

---


### 221. [Feature-Level Robustness Analysis under Localized Corruptions in Endoscopic Imaging](https://arxiv.org/abs/2612.26938)

**<font color=#1a73e8>作者：</font>** Alberto Dorizza, Giulia Marchiori Pietrosanti, Giulio Rossolini 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deep learning models for endoscopic image analysis must cope with degradations such as blur, noise and uneven illumination, which often affect only part of the frame. Robustness benchmarks in medical imaging, however, mostly corrupt the whole image and report only the impact on the task metric. They cannot tell whether the damage from a local degradation depends on its extent or position, how it alters a pretrained backbone's representation, or whether the feature drift is large enough to matter for the task. We address these questions with a spatially aware, feature-level robustness analysis. First, we propose a framework that applies synthetic corruptions within masks of controlled area and geometry and measures the feature drift inside and outside the corrupted region, without annotations. Then, to give this drift a task-level scale, we compare it with the certified feature-space radius of a linear head, within which no prediction can change, and derive worst-case bounds on the accuracy and Dice drop. Experiments on three backbones, two tasks, four fine-tuning settings and eight endoscopic datasets show that, at equal corrupted area, scattered corruptions cause more damage than peripheral ones, and that the drift is never confined to the corrupted region. Moreover, the bound is often vacuous with a frozen backbone but becomes informative under suitable fine-tuning. These results indicate that robustness should be evaluated beyond whole-image corruptions, and that our analysis can serve as a pre-deployment tool showing for which backbones and fine-tuning strategies the bound reflects the observed behavior.

---


### 222. [Beyond the Beat: Integrating Lyrics and Music for Emotion and Semantic Aware Dance Generation](https://arxiv.org/abs/2612.26953)

**<font color=#1a73e8>作者：</font>** Xinhao Cai, Minghang Zheng, Xin Jin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dance generation is a challenging yet important task, as generating dance sequences that align with music and lyrics can alleviate the complexity and difficulty of choreography. However, existing methods only consider music as a control condition, neglecting the content of the lyrics---an essential element in real-world choreography, as \textit{motif} in dance movements often reflect the semantical and emotional resonance of the lyrics. In this work, we collect the first tri-modal dataset with music, lyrics, and dance motions, along with emotional and semantic annotations. We also propose the first dance generation framework that simultaneously considers the emotional and semantic resonance in music, lyrics, and dance, addressing two core challenges: (1) the abstract nature of lyrics, which lack direct correspondence to specific dance poses; and (2) the temporally sparse alignment between lyrics and dance, where lyrics primarily shape \textit{motif} frames rather than the entire sequence. To tackle these challenges, we first identify motif keyframes by detecting peaks of resonance between lyrics, music, and dance, where the emotional/semantic dimensions achieve maximum alignment. These motif keyframes that reflect the highlights of the lyrics are generated first. They then guide a music-based diffusion model to synthesize a complete sequence synchronized with rhythm and beat. Both qualitative and quantitative experiments demonstrate that our method can synthesize dance sequences that conform to both lyric and music conditions.

---


### 223. [A Hybrid Lightweight DNN Framework for Artificial Degreening Detection in Lemons Leveraging Hyperspectral Imaging](https://arxiv.org/abs/2612.26969)

**<font color=#1a73e8>作者：</font>** Neha Naik, Narayan Vetrekar, R. S. Gad 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Artificial degreening is used in the fruit supply chain to modify peel colour, raising concerns about the reliability of visual inspection for distinguishing naturally and artificially degreened fruits. In lemons, surface appearance alone may not reveal subtle differences associated with degreening treatments, highlighting the need for reliable, non-destructive approaches. This study presents a hyperspectral imaging-based framework for distinguishing naturally and artificially degreened lemons. A customized hyperspectral imaging system was developed to acquire surface reflectance images across 23 narrow spectral bands spanning 500-720 nm. Using this system, the Hyperspectral Lemon Degreening (HLD) database was established, comprising 206,080 images from 112 lemons under natural and artificial degreening conditions. The proposed framework combines Binarized Statistical Image Features (BSIF) and Log-Gabor (LG) descriptors across all 23 spectral bands to integrate complementary textural and frequency-oriented information. The fused features are refined using Minimum Redundancy Maximum Relevance (mRMR) feature selection and classified using a deep neural network (DNN). All the experimental evaluation protocol has been clarified to include an 80:20 train-test split, with 10 fold cross-validation performed by random selection of lemons including their samples in the train-test split. The proposed method achieved an highest average classification accuracy of 97.02%. Comparisons with conventional handcrafted and deep-learning-based feature representations assess its classification performance, demonstrating the potential of the proposed framework for non-destructive differentiation between naturally and artificially degreened lemons.

---


### 224. [StatValidBench: Benchmarking Statistical Conclusion Support in Data Analysis Agents](https://arxiv.org/abs/2612.26972)

**<font color=#1a73e8>作者：</font>** Liang You, Jingzhuo Hu, Zhiyin Zhou 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Data-analysis agents are often evaluated by whether they execute code or complete a requested workflow. Operational success, however, does not guarantee that the final statistical conclusion follows from the data under the stated study conditions. We introduce StatValidBench to evaluate this context-to-conclusion chain directly. The benchmark pairs 72 controlled simulation tasks across six statistical settings - with answer keys recomputed from prespecified executable analyses - with 20 public-data tasks whose keys are confirmed by statistical experts from complete task and reproducible analysis records. To address this chain, StatValidAgent uses a design-aware, tool-using workflow that reconstructs the statistical target, executes an analysis, records decision-relevant evidence, and verifies the evidence-to-answer link before finalization. Across six models on the simulation tasks, StatValidAgent raises answer support from 320/432 (74.1%) to 369/432 (85.4%), with positive aggregate gains for every model and statistical setting. Against three comparator scaffolds across four models, it also achieves the highest observed support for each model on both simulation and public-data tasks. Together, StatValidBench directly measures whether statistical conclusions are supported, and StatValidAgent improves aggregate answer support across models, statistical settings, and public-data tasks.

---


### 225. [Similarity Weighted F1: How Similarity between Objects Affects Model Evaluation](https://arxiv.org/abs/2612.26974)

**<font color=#1a73e8>作者：</font>** Fazlourrahman Balouchzahi, Grigori Sidorov, Ildar Batyrshin  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> F1 score counts every test item as an independent case. Many test sets contain near-copies or items from the training data, and these repeated items inflate the score. Padding a test set with copies of items that one model answers correctly also moves that model up the ranking. Exact deduplication removes identical copies only, and near-duplicate filters need a similarity threshold. Similarity Weighted F1 (SW-F1) gives each test item a weight that decreases with the number of similar items in the test set. An item and its near-copies thus share a single vote, and the score reports the effective number of independent cases behind it. SW-F1 was evaluated in 26 experiments on synthetic, tabular and image data, with expected outcomes recorded in advance. Under padding, it removed 53-78% of the favored model's ranking gain on ten tabular test sets and about three quarters on CIFAR-10. On test sets without repeated items, its rankings remained close to those of the traditional measures. On six test sets that partly repeat their training data, accuracy differed from accuracy on new cases by 2.5-10 points. The weighting removed 14-78% of this gap on five of the six sets. Two extensions were less successful: credit for hard items failed on independent data, and under distribution shift the score helped only for tabular covariate shift. SW-F1 is recommended next to F1 whenever a test set may contain repeated, overlapping or padded items.

---


### 226. [PAWM+: A Policy-Agnostic Plug-in World Model for Generalist Production Scheduling via Latent Action Imagination](https://arxiv.org/abs/2612.26977)

**<font color=#1a73e8>作者：</font>** Ziyi Lu, Rongkai Wang, Litao Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural approaches to shop scheduling, especially those handling multiple problem variants, are gaining increasing attention. However, existing methods are only general at the framework level: they still train a separate model for each problem type. To address this limitation, we propose PAWM+, a plug-and-play universal world model that solves a wide range of shop scheduling problems with a single set of trained weights. First, we build the first world model for shop scheduling: on top of an existing base policy, it imagines the consequences of candidate actions in a latent space and grounds them in the exact scheduling environment, coupling virtual prediction with real simulation; this lends the base policy foresight and lets PAWM+ slot in as a plug-in. Second, we design a generalized disjunctive graph that unifies the operations, machines, and constraints of all problem types, so that one set of weights processes any problem type and size. Third, we introduce a relative comparator that weighs each candidate against the base action in the imagined future, letting virtual foresight steer real execution: PAWM+ departs from the base policy only when the imagined outcome is better. Extensive experiments on JSSP, FJSP, FFSP, and PFSP show that a single PAWM+ model outperforms dispatching rules and state-of-the-art neural models designed for specific variants across problem types, scales, and distributions. Furthermore, as a plug-in, PAWM+ enhances diverse neural schedulers without additional policy training, underscoring its transferability across solver architectures.

---


### 227. [Timing Is Not Enough: Mitigating Concurrent Action Omission in Video Generation](https://arxiv.org/abs/2612.26978)

**<font color=#1a73e8>作者：</font>** Chaewon Park, Sehwa Lee, Jaeyeon Kang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-video prompts ask one subject to perform several actions at once. Temporal binding places each action at its requested time, but timing does not make an action appear: when actions overlap, many never appear or appear on the wrong subject. We trace this concurrent action omission to two causes. First, the text encoder mixes a subject's actions from different times, and separating them strips the subject of its actions. Second, simultaneous actions compete for attention at the subject. We propose CoRAct, a training-free method that rotates each subject's text token toward its current actions and updates the latent so that all simultaneous actions are attended to at the subject. We also introduce CoRActBench, which judges who performs each action and for how long. On three backbones, CoRAct alone among training-free methods reduces actions that never appear, while improving event order in most settings.

---


### 228. [Channel-Partitioned Neural Models for Irregular Multivariate Time Series Prediction](https://arxiv.org/abs/2612.26980)

**<font color=#1a73e8>作者：</font>** Ankitkumar Joshi, Milos Hauskrecht  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Forecasting irregularly sampled multivariate time series (ISMTS) is challenging because observations are asynchronous and sparse, and individual time series (channels) may exhibit complex temporal dynamics and interaction patterns. Hence learning accurate prediction models defined upon high dimensional ISMTS may in general require large sample sizes. This creates a fundamental challenge: how can ISMTS prediction models be learned reliably when the sample size is limited? We study this question by exploring structured ISMTS representations that explicitly model channel-specific dynamics and their interactions. Accordingly, we divide existing ISMTS prediction models into channel-shared (CS) and channel-partitioned (CP) representations and show that CP models tend to outperform CS models across multiple benchmark datasets. To show the benefits of channel partitioning, we convert four existing CS models into their CP variants. These CP variants compare favorably to their CS counterparts, showing their sample efficiency benefits. They are also close to or better than existing state-of-the-art CP models. We explore two versions of CP models: CPI and CPNI that refer to models with and without cross-channel interactions. We show the CPI models improve the MSE only by 8% on average across our clinical benchmarks, indicating that cross-channel information remains useful but its impact is modest compared to CPNI models for these benchmarks. Because cross-channel interactions scale quadratically with the number of channels in CPI models, learning them all from limited data is costly. We therefore introduce a lagged cross-correlation heuristic that ranks interactions and selects a reliable subset of channel pairs using the training data, reducing interaction complexity and further improving CPI performance on high-dimensional, sparse data.

---


### 229. [Ω-GS: Learned Directional Culling for 3D Gaussian Splatting](https://arxiv.org/abs/2612.26984)

**<font color=#1a73e8>作者：</font>** Ziqi Li, Zilong Hu, Ruihan Hu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Global pruning speeds up 3D Gaussian Splatting (3DGS) by reducing the set of primitives shared across all views. Yet a primitive that preserves detail in one view may contribute little in another. To save more work through per-view culling, we need to skip primitives that still contribute while limiting quality loss. We present Omega-GS, which gives each primitive a first-order spherical harmonic gate. The gate defines a cone of viewing directions and skips the primitive before projection when the direction falls outside the cone. Starting from a pruned model, we train soft gates and Gaussian attributes together. A tile-weighted penalty pushes gates closed, and the remaining primitives learn to recover lost contributions. We then switch to hard gates, freeze their parameters, and refine the Gaussian attributes. In the projection kernel, the gate adds 0.4-2.5% to frame time compared with rendering the same subset prepared in advance. At matched 8K rendering speeds (an average 1.50x speedup over the fine-tuned model without gates), Omega-GS achieves 0.50 dB higher mean PSNR than further pruning from the same starting point (13 scenes, evaluation resolution). On nine Mip-NeRF 360 scenes, gating high-resolution MaskGaussian models gives a 1.87x speedup at 4K over ungated refits, with a 0.15 dB PSNR loss on the original photographs. With global pruning and HiGS, Omega-GS achieves a speedup of up to 11.9x over unpruned 3DGS on gsplat (evaluation resolution).

---


### 230. [Why JEPA and LeJEPA Can Fail at Every Global Optimum: A Mathematical Impossibility Result for Predictive Representation Learning](https://arxiv.org/abs/2612.26987)

**<font color=#1a73e8>作者：</font>** Tianhao Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Does predicting a learned representation preserve the information needed to predict the next observation? We construct a stationary process and a fixed task on which the input permits 99% accuracy, while every globally optimal code permits only 1%. The two objectives are white scalar self-prediction with an unrestricted predictor and two-view LeJEPA with the expected per-view SIGReg penalty at a fixed batch size. Both attain their minima and exclude constant optima. At any sufficiently small positive excess, identical loss values permit 990,001 distinct accuracies, including both extremes. We quantify the effect of readout noise, derive sharp risk bounds for Lipschitz decoders, and give conditions under which a fixed future target prevents any merging of finite states. Two further examples isolate mechanisms in LeWorldModel and SADL. An action-conditioned loss can select a code useless for control. An active supply penalty can transmit only the background at every optimum. Lean 4 verifies these finite counterexamples, the interior accuracy grid and the risk endpoints.

---


### 231. [FeatMode: Conditional Distillation of Visual Representations](https://arxiv.org/abs/2612.26988)

**<font color=#1a73e8>作者：</font>** Olaf Dünkel, Nikita Araslanov, Christian Theobalt 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> No single frozen encoder is best for every task: encoders trained with different objectives excel on different downstream tasks. Multi-teacher distillation compresses several such teachers into one student, but it has to trade off their disagreements once, during distillation, and commits to a single fixed representation before the downstream task is known. We propose teacher-conditioned distillation, which avoids this early commitment: the student is conditioned on a compact mode embedding and is trained to reproduce a different teacher for each embedding, so that one model provides a family of representations. Our method, FeatMode, implements the conditioning with a feature aggregator that combines the intermediate layers of a frozen pretrained backbone. Each teacher corresponds to a mode of the conditional representation, and its mode embedding recovers this mode. With the mode embedding optimized per task, FeatMode approaches the best teacher on semantic segmentation, depth and surface normal estimation, and correspondence finding, whereas each teacher is strong only on some of these tasks. Compared with a student with fixed distillation from the same teachers, FeatMode reproduces each teacher more faithfully and transfers better to downstream tasks.

---


### 232. [Gauge Freedom as a Numerical Design Variable](https://arxiv.org/abs/2612.26990)

**<font color=#1a73e8>作者：</font>** Christian L. Hines  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many generative models produce samples by numerically transporting noise towards a target distribution. Two velocity fields can produce the same distribution at every instant yet give very different results after a few numerical steps. Can we exploit this freedom to improve sampling accuracy? For a contracting Gaussian in the plane, we find a rotation that raises the convergence order of the Runge-Kutta covariance approximation by one. A small correction that depends on the step size can make the covariance exact at every grid point. In a separate Gaussian flow-matching example, a perturbation along density contours chosen to minimise endpoint error reduces the squared Wasserstein distance by nearly five orders of magnitude after eight Euler steps, even though it increases the population regression loss. Both calculations use known densities and isolate how the choice of velocity field affects sampling accuracy. Code and results are available at this https URL.

---


### 233. [AquaMamba: Physics-Guided Residual Learning for Underwater Image Enhancement](https://arxiv.org/abs/2612.26991)

**<font color=#1a73e8>作者：</font>** Shivarth Rai, Tejeswar Pokuri  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Underwater imagery suffers from severe degradation, including color distortion, low contrast, and blurred details. While recent State Space Models (SSMs) offer linear complexity and global receptive fields for image enhancement, they struggle in aquatic environments due to a lack of physical grounding and the spatial continuity problem, where continuous 1D scanning blurs sharp boundaries. In this paper, we propose AquaMamba, a novel architecture that reframes underwater restoration as physics-guided residual learning. To preserve structural integrity during continuous scanning, we introduce the Learnable Edge-Conditioned State Space (LECSS) block. By injecting structural priors into the discretization step, LECSS anisotropically resets the hidden state at physical object boundaries, preventing feature smearing across sharp depth discontinuities. Furthermore, our Latent Residual Estimation Block (LREB) provides physics-guided degradation residual estimation in latent space. To adaptively condition feature maps to the specific underwater scene, the Dynamic Feature Modulation (DFM) module leverages a hyper-network to translate environmental priors into dynamic scale and shift parameters. Extensive experiments demonstrate that AquaMamba achieves state-of-the-art restoration across multiple benchmark datasets while requiring just 6.23 GFLOPs and achieving sub-35ms inference latency.

---


### 234. [Approximation Regret for Combinatorial Bandits via Feasible Linearizations](https://arxiv.org/abs/2612.26992)

**<font color=#1a73e8>作者：</font>** Christopher John Quinn, Vaneet Aggarwal  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study combinatorial bandits in which a learner repeatedly plays a feasible combination of items, such as an independent set of a matroid, and observes one noisy value of it. Rewards are submodular or otherwise nonlinear and may change adversarially, so the learner competes with a fraction $\alpha$ of the best fixed combination. Offline approximation algorithms follow quantities such as marginal gains, which under a constraint can involve infeasible combinations that the learner never observes. We call an approximation guarantee a feasible linearization when it bounds the algorithm's shortfall from $\alpha$ times any fixed combination by a linear function whose coefficients are fixed linear combinations of values of feasible combinations. For a finite set of actions and rewards that may be zero, these are exactly the quantities that one feasible play can estimate without bias under every unbiased observation in $[0,1]$. With bounded sampling coefficients, one algorithm that does not know the horizon $T$ has expected $\alpha$-regret $O(T^{2/3})$. Because its exploratory plays earn reward, the same run has regret bounded independently of $T$ at each fixed smaller factor. We build feasible linearizations for cardinality, matroid, knapsack and downward-closed constraints, $k$-submodular assignments, low-degree polynomials and reserve prices. For monotone rewards on a rank-$r$ matroid they give regret $O((nr^2)^{1/3}T^{2/3})$ at $1-1/e$ with noisy observations. They reach the factor $0.4013$ for non-monotone rewards on matroids with independent sets only. For personalized reserve prices with a fixed number of bidders they give regret of order $\log T$ at one half, which is optimal under Bernoulli revenue feedback.

---


### 235. [Separation-Adaptive Minimax Calibration of Bernoulli--Gaussian Dictionaries](https://arxiv.org/abs/2612.26997)

**<font color=#1a73e8>作者：</font>** Guan-Ju Peng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recovering a generating dictionary from unlabeled noisy mixtures is a central problem in blind source separation and sparse recovery. However, nearly coincident atoms can make calibration severely ill-conditioned. We therefore study how the minimax recovery rate depends on atom separation and whether it can be attained without knowing the separation. We observe $N$ independent mixtures of a fixed, known number $m$ of Bernoulli--Gaussian sources. The shared activation probability and Gaussian noise covariance are unknown. On compact parameter classes with atom gains bounded above and away from zero, a fixed finite bank of cosine features yields a uniform inverse stability bound with exponent $1/m$. The bound controls recovery up to column signs and permutations, even for overcomplete or rank-deficient dictionaries with repeated atoms. Our estimator and confidence region adapt to the unknown factor separation, defined as the minimum pairwise Frobenius distance among the rank-one factors $d_jd_j^\top$. The region provides uniform finite-sample coverage over the full parameter space. Suppose the admissible noise covariances include a positive definite matrix. For dictionaries with factor separation at least $\Delta$, the minimax expected estimation error is of order $\min\{N^{-1/(2m)},\,N^{-1/2}\Delta^{-(m-1)}\}$, uniformly for sufficiently small $\Delta>0$. The minimax expected diameter of honest confidence regions is of the same order at any fixed confidence level above $1/2$. We prove the matching lower bounds using moment-matched angular dictionaries. The sample complexity for worst-case expected error at most $\tau$ is of order $\min\{\tau^{-2m},\,\tau^{-2}\Delta^{-2(m-1)}\}$ for sufficiently small $\tau>0$. Numerical experiments at fixed recovery distance illustrate how greater separation improves distinguishability even under low-order moment matching.

---


### 236. [Multi-Order SO(3) Rotation Gram Geometry and Differentiable Riemannian Gauss-Newton Decoding for 3D Molecular Alignment and Ligand Overlay](https://arxiv.org/abs/2612.27006)

**<font color=#1a73e8>作者：</font>** Simin Huo, Ning Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern SO(3)- and SE(3)-equivariant graph neural networks compute high-order spherical-tensor features ($l \ge 2$) in hidden layers, yet rigid-pose decoders on globally pooled descriptors typically project onto first-order vectors ($l=1$ Kabsch/SVD or 6D Gram-Schmidt). We analyze this interface via the second-order rotation Gram matrix $M_{ab}(v^{(l)}) = (L_a v^{(l)})^\top (L_b v^{(l)})$ of real SO(3) irreps. Linear $l=1$ readouts cannot access $l \ge 2$ channels (Schur's lemma), while the Riemannian Gauss-Newton Hessian of multi-order alignment equals the weighted Gram matrix $H(R) = R H_0 R^\top$, enabling a constant-Hessian body-frame solver. Single-channel real irreps stratify across $l=1$ (mandatory blind axis), $l=2$ (Frobenius constancy on $S^4$, motivating $-\log\det M$ conditioning), and $l=3,4$, where anticoherent harmonics achieve exact isotropy ($\kappa=1$). We introduce MOGN, a lightweight decoding head (+64 to +612 parameters) combining Gauss-Newton implicit differentiation, $O_{24}$ multi-start screening, and zero-retraining O(3) parity chirality. On QM9 rotation recovery, MOGN (50.1% Direct, 55.7% $+O_{24}$ $<5^\circ$) outperforms seven $l=1$ controls ($\le 12.5$%) and transfers across TFN, Equiformer-3D, and MACE. On unseen-Pfam LOBSTER 2024 cross-scaffold ligand overlay, switching only the rotation head lifts pure-neural ComboTanimoto from 0.617 ($47.9^\circ$) to 0.816 ($19.2^\circ$). Warm-starting smooth SE(3) refinement beats Open3DALIGN on 95.0% of flexible $K=10$ pairs ($\Delta\mathrm{Combo}=+0.081$) and matches 24-start ROCS-Grad-24 with 3-4x fewer starts per conformer (at higher per-pair latency). Without retraining, dual-branch O(3) parity reaches 99.93% mirror-inversion accuracy on 253 chiral PDB ligands (72.7% cross-scaffold enantiomer preference).

---


### 237. [Phase2Patch: Self-Supervised Denoising via Cardiac Quasi-Periodicity in Retinal and Choroidal Laser Doppler Holography](https://arxiv.org/abs/2612.27019)

**<font color=#1a73e8>作者：</font>** Yangxufeng Ou, Marius Dubosc, Xiaomi Zhou 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Laser Doppler Holography (LDH) is an emerging interferometric imaging technique of the choroid and the retina, that captures the dynamic behavior of blood flow with high temporal resolution, enabling quantitative assessment of retinal hemodynamics. It relies on a high acquisition frame rate (37 kHz) with a low exposure time, making each individual rendered frames strongly subjected to noise. This disturbs vascular signals and their analysis, especially for small vessels, which may be hardly visible with a signal almost indiscernible from the noise. Denoising would therefore allow better visualization of the vasculature and better quantitative analysis of its hemodynamics, but existing unsupervised deep denoising methods struggle with the spatiotemporal dependency of the noise, while more conventional filtering/averaging-based methods struggle to achieve a satisfactory balance between denoising performance and vascular signal preservation. Therefore, we propose Phase2Patch, the first method designed to denoise LDH videos of the choroid and the retina, by exploiting the quasi-periodic nature of cardiovascular signals. By training the model to predict target pixels using phase-matched donor patches from other cycles, it learns to denoise without any clean reference image, while preserving the variations specific to each cardiac cycle. To assess this preservation, we further introduce a new evaluation framework that quantifies how well the waveforms are preserved after denoising. Experimental results show that the proposed method achieves a better balance between denoising performance and information preservation than other methods.

---


### 238. [HandLoop: A Vision-in-the-Loop Trajectory World Model for 3D Hand Motion Reconstruction](https://arxiv.org/abs/2612.27022)

**<font color=#1a73e8>作者：</font>** Junzhou Chen, Yuchen Wang, Huajie Shao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing 3D hand motion from RGB videos is fundamental to turning human demonstrations into data for robot learning. While recent methods recover plausible hand shapes, they lack knowledge of how hands move, and thus misplace the hand under occlusion and depth ambiguity. Existing motion priors only restore poses after visual estimation; they neither revisit the image nor predict future motion. To address these limitations, we propose HandLoop, a framework that places vision in the loop of a hand trajectory world model. Specifically, we first develop an effective Trajectory World Model (TWM) that captures the kinematic structure and temporal evolution of hand motion. Pretrained on hand trajectories from nine datasets without any images, TWM restores the current hand state and predicts multimodal future trajectories. To bring vision into the loop, we further introduce a trajectory feedback module. It feeds the state restored by TWM back to guide the next image query, and the retrieved evidence in turn corrects the state for the next restoration. Repeated within each frame and across frames, this loop yields hand motion that is consistent with hand dynamics and faithful to the image. Extensive experiments on three datasets, spanning egocentric and third-person views, show that HandLoop achieves state-of-the-art performance on all three benchmarks. Code and models are available on this https URL.

---


### 239. [A Generative Framework for Angles-only Cislunar Orbit Determination](https://arxiv.org/abs/2612.27035)

**<font color=#1a73e8>作者：</font>** Walther Litteri, Massimiliano Vasile  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> This work advances the field of Generative Astrodynamics by extending generative modeling to the problem of angles-only orbit determination in the cislunar environment. The estimation problem is expressed as conditional density estimation, whereby the probability distribution of the target state is inferred from short observation tracklets. A geometry-informed representation of the target state is introduced to account for the intrinsic constraints of the observation geometry, combining range and range rate with tangent-space corrections to the line-of-sight direction and its time derivative. A conditional normalizing flow is trained on observations associated with different families of periodic orbits in the Earth-Moon system. The probabilistic calibration of the learned distribution is assessed on previously unseen orbital solutions, demonstrating the capability of the model to generate statistically representative state hypotheses. Numerical experiments demonstrate that the proposed methodology provides substantially more accurate initial state estimates than a conventional admissible region approach, with this advantage being preserved following nonlinear least-squares refinement. Beyond the initialization of conventional estimation algorithms, the availability of a generative representation of the conditional state distribution enables nonlinear uncertainty propagation and offers promising perspectives for sequential orbit determination.

---


### 240. [GXSplat: High performance GPU accelerated 3DGS-based X-ray imaging](https://arxiv.org/abs/2612.27041)

**<font color=#1a73e8>作者：</font>** Utkarsh Verma, Klaus J. Engel, H. Peter Hofstee 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In this paper we present GXSplat, a system-level restructuring of the R$^2$-Gaussian forward pass for hardware-accelerated X-ray cone-beam computed tomography (CBCT). Recent adaptations of 3D Gaussian splatting (3DGS) to computed tomography, including X-Gaussian, R$^2$-Gaussian, Volumetric 3DGS, and X-Field, prioritise reconstruction fidelity and differentiability. They inherit the rasterisation structure of RGB 3DGS without reconsidering its suitability for transmissive physics. GXSplat, on the other hand, focuses on forward projection performance. By analysing the 3DGS rasterisation pipeline for order-independent X-ray attenuation, we identify three optimisations for the R$^2$-Gaussian CUDA implementation: coalesced Gaussian-tile key generation, removal of depth sorting, and improved Gaussian-tile intersection culling. We implement the culling using AccuTile. These changes follow the principles of memory coalescing and workload reduction while preserving the Gaussian attenuation model, and are applicable to other 3DGS-based X-ray renderers.
The first two optimisations are lossless with respect to the R$^2$-Gaussian forward renderer and together yield about 1.6$\times$ speedup, while AccuTile culling achieves a 3-4.5$\times$ over the same baseline, with forward-pass peak signal-to-noise ratio (PSNR) falling to 68.7 dB on Chest and 70.9 dB on BrainWeb. These changes move Gaussian-based CBCT projection toward real-time performance on commodity GPUs.

---


### 241. [Sampling Rate Scaling in Automatic Modulation Classification](https://arxiv.org/abs/2612.27042)

**<font color=#1a73e8>作者：</font>** Andr{é}a Joly, Ana Luiza Girio Berlingieri, Leonardo S. Cardoso  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Receiver oversampling increases the number of \ac{IQ} samples within a fixed observation interval. We compare a Transformer and a bidirectional Mamba for \ac{AMC} using paired \ac{OTA} recordings collected over four days. At sampling rates from 0.5 to 20~MS/s, Mamba achieves 56.9--58.4\% test accuracy, while Transformer accuracy ranges from 46.0\% to 53.7\%. Inference benchmarks cover sequence lengths from 250 to 10,000 tokens. The Transformer is faster on shorter sequences, while Mamba is faster at 10,000 tokens. Higher sampling rate shows no systematic accuracy gain, while inference latency depends on the architecture and sequence length.

---


### 242. [Search-and-Learn Faster by Rerooting Levin Tree Search](https://arxiv.org/abs/2612.27053)

**<font color=#1a73e8>作者：</font>** Laurent Orseau, Marcus Hutter, Levi H. S. Lelis  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In the bootstrap search-and-learn setting, an algorithm must learn to solve a set of unsolved problems using a search procedure guided by learnt policies or heuristics. In this setting, Levin Tree Search (LTS) has proved effective on challenging combinatorial domains such as Rubik's Cube, Sokoban, and the Sliding Tile Puzzle (STP). We propose $\sqrt{\mathrm{LTS}}$ ("root LTS"), a best-first tree search algorithm that performs time sharing over virtual LTS instances rooted at every visited node. $\sqrt{\mathrm{LTS}}$ comes with the first formal guarantee of exponential speedup over LTS via implicit decomposition into 'soft' subtasks, enabled by a new learnable component, the rerooter. A simple robustness normalization ensures $\sqrt{\mathrm{LTS}}$ remains competitive with LTS in the worst case, and we also show that $\sqrt{\mathrm{LTS}}$ can be made to emulate any best-first search order within a logarithmic factor. We derive a convex surrogate loss for found solutions, to jointly learn the policy and the rerooter, parameterized with lightweight context models that run on a single CPU server without GPUs. Empirically, $\sqrt{\mathrm{LTS}}$ is the first algorithm to bootstrap from scratch on Rubik's Revenge (the $4{\times}4{\times}4$ Rubik's Cube), solving all random test cubes; it learns in one minute to solve 100% of random Rubik's Cubes from only 3,000 unsolved problems; it uses 6 times fewer expansions than any prior bootstrap method on Boxoban Hard; and it learns to solve STP $7{\times}7$ in under one hour. We further show that $\sqrt{\mathrm{LTS}}$ generalizes to deep solutions from shallow training walks, and that pruning softly by dampening rerooting weights on duplicate observations enables solving all test instances of a partially observable version of Lights Out $19{\times}19$.

---


### 243. [TrialCopilot: An agentic AI system for target trial emulation using real-world data](https://arxiv.org/abs/2612.27064)

**<font color=#1a73e8>作者：</font>** Jonas Schröder, Jonas Schweisthal, Philip Heesen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Real-world data offer substantial opportunities to generate evidence for clinical treatment decisions, particularly when randomized controlled trials (RCTs) are unavailable or infeasible. However, translating a clinical question into a rigorous target trial emulation (TTE) remains a complex and resource-intensive process, requiring careful decisions about study design, causal identification, and statistical analysis. Here, we introduce TrialCopilot, an agentic artificial intelligence (AI) system that automates the design and execution of TTEs given a specified treatment comparison and outcome of interest. TrialCopilot consists of seven specialized agents that translate established best practices for TTE into executable study protocols, while allowing investigators to review and revise individual decisions. All patient-level computations are performed locally to protect data privacy. We evaluated TrialCopilot in two clinical applications using data from the Surveillance, Epidemiology, and End Results (SEER) Program (N = 81,106). In osteosarcoma, TrialCopilot reconstructed a published treatment-sequencing study, with an estimated 4.53 percentage points (pp) higher five-year survival with chemotherapy before surgery (95% confidence interval [CI]: -4.27 to 10.94). In lung cancer, TrialCopilot designed a de novo TTE with an estimated 8.17 pp higher five-year mortality after segmentectomy than lobectomy (95% CI: 6.40 to 9.91). Both estimates were broadly consistent with published findings. Overall, TrialCopilot offers a path toward more rigorous, transparent, accessible, and scalable TTEs, with the potential to accelerate evidence generation for clinical decision-making.

---


### 244. [Towards Performance Evaluation of Object Tracking for Rapid Drone Motion in LWIR](https://arxiv.org/abs/2612.27072)

**<font color=#1a73e8>作者：</font>** Artem Siryk, Roman Pflugfelder, Andraz Frelih 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The ability to track rapidly moving drones in real time using Long-Wave Infrared (LWIR) videos is crucial for civil and military applications. Unfortunately, the behavior of current algorithms on tiny, rapidly moving targets in thermal video has rarely been studied on embedded hardware. This work therefore evaluates 16 trackers, from correlation filters to Siamese networks and a Transformer. Due to the scarcity of representative LWIR drone footage at the time of writing, this work in a first step varies target size and, separately, simulates rapid motion by temporal sub-sampling on two custom LWIR videos. The evaluation uses OpenVOT, our public fork of the VOT toolkit, with a corrected expected average overlap, crash recovery and failure-rate heatmaps. To test the real-time (60 FPS) requirement, speed was measured on an NVIDIA Jetson Orin NX at 15W and 25W. As a first result, at the original frame rate the deep learning trackers lose the target at most once on our videos, whereas KCF, MOSSE and ASMS are re-initialized 20 to 65 times per sequence, and CSRT, MIL and Boosting crash when started on drones below a 6-pixel diagonal; from a 12-pixel diagonal, every tracker can report a box that fits the target. At 25W, NanoTrack is the only deep learning tracker above 60 FPS (65 FPS), but it follows the target only up to a sub-sampling rate of 12, whereas the correlation filters lose it at rates of 2 to 6. Of the deep learning trackers, only SiamRPN++, at 45 FPS, shows no track loss up to the highest rate tested, 15. We repeat the evaluation on four public thermal anti-UAV benchmarks (1,147 sequences, 687 distinct), where, without sub-sampling, the Siamese trackers lose the target about ten times as often above 0.8 diagonals of motion per frame as at 0.4 to 0.8. Rapid motion therefore remains the main open problem.

---


### 245. [From Actions to Agents: Constructing canonical percept-action loops from causal models](https://arxiv.org/abs/2612.27078)

**<font color=#1a73e8>作者：</font>** Joséphine Pazem, Hans J. Briegel, Lukas J. Fiderer  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Characterizing natural and artificial systems in terms of their agential properties is an interdisciplinary challenge. Part of the difficulty is that, even for the same observable process, what we regard as the agent can depend on the scale of organization we consider and on where we draw the boundary between agent and environment. We therefore ask how alternative agent-environment representations can be constructed and compared. Our proposed framework uses a causal model to specify the behaviour that each representation must reproduce, including how the observable process responds to interventions. Within this framework, the modeller draws the agent-environment boundary by choosing which observable variables to treat as actions. Guided by three modelling principles--action primacy, memory-Markovianity, and causal consistency--we construct every candidate agent as a memory process that generates the selected actions. We show that, for any choice of actions, every finite acyclic reference model admits a canonical percept-action loop representation. We further establish how causal dependencies in the reference model constrain admissible memory architectures and provide an explicit construction for multi-agent models. A conditional independence result links our framework to Markov blanket accounts of individuality. As an example, we vary the choice of action variables in a model of schooling fish to obtain individual and collective descriptions of the same dynamics.

---


### 246. [When Encryption Falls: Information-Theoretic Containment of Self-Replicating AI](https://arxiv.org/abs/2612.27093)

**<font color=#1a73e8>作者：</font>** Andrew T. Cadotte  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Every descendant of self-replicating artificial intelligence can inherit a successful method of defeating a defense. Reports of an AI-discovered weakness in elliptic-curve cryptography illustrate this risk, although the weakness remains unconfirmed. We calculate the cost of three defenses that require no computational hardness. If every program execution requires a separate, single-use approval from a gate, the gate can limit executions even if programs have unlimited computing power. Receivers need secret bits by each deadline to verify commands. In one example, a two-hour surplus of 6,048 bits hides a first-hour shortage of 33,040 bits. With a uniform secret key, key-independent initial information, and no feedback before success except identical rejections, success probability cannot exceed the fraction of keys tested. Suppose each reset erases all progress and attackers cross successive defenses independently at constant rates. For a fixed deadline and budget, evenly spaced resets minimize breach risk among schedules chosen in advance. With immediate observation and action, resetting on each entry to the last stage until the budget runs out minimizes risk at every deadline. These guarantees hold in all five of Impagliazzo's worlds, which differ in what computers can solve efficiently and whether cryptography can rely on hard problems.

---


### 247. [Segmenting What Isn't There: Local Evidence Gating for Absent-Target Hallucination in Medical Segmentation](https://arxiv.org/abs/2612.27097)

**<font color=#1a73e8>作者：</font>** Tina Khezresmaeilzadeh, Sajjad Ghiasvand, Ardalan Aryashad 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-prompted medical segmenters return a mask for a named target, but they are evaluated only on targets that are present. In clinical use, such as querying every finding on a report template, many requested targets are absent, and any returned mask is a false finding. We study whether these segmenters recognize absent targets. We introduce MedAbsent, a benchmark built from 11 public datasets in 7 imaging modalities, with four categories of absent prompt: an absent finding, a similar-looking finding, the correct finding on the wrong side, and a target from another modality. All four segmenters we evaluate, from four model families, produce a mask for 32-90% of absent findings, and their built-in presence mechanisms do not prevent this. Whole-image presence scores distinguish scan types well but are much weaker at detecting whether a finding is present. We propose LEGate, a gate that needs no access to the segmenter's weights or features: it keeps a mask only if the patch-level evidence for the target exceeds a threshold predicted from the prompt alone. Trained once, LEGate reduces absent-finding hallucination by 3.3-4.8$\times$ on all four segmenters (mean over datasets) at a mean cost of 0.1-1.3 Dice points, and achieves lower absent-finding hallucination than every baseline we evaluated, including the same encoder with a whole-image threshold. On three external datasets, it reduces wrong-modality hallucination to 4.6%, compared with 65.1% for the segmenter's own presence check, while same-modality absent findings at new sites remain harder.

---


### 248. [Fast 4D Image Registration with Time-Conditioned Implicit Neural Representations](https://arxiv.org/abs/2612.27099)

**<font color=#1a73e8>作者：</font>** Davis Marc Vigneault, Nina Maria Kerschbaumer, Charles Sillett 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Registration with implicit neural representations (INRs) has been extended from image pairs to image sequences; one such extension, Temporal-IDIR, conditions a single displacement-field network on time. However, its network is large (five hidden layers of 512 units) and slow to optimize, and the contributions of its design features have not been systematically investigated. We build Fast Temporal-IDIR (ftIDIR), a time-conditioned INR, up from a minimal base by greedy forward selection with objective rules, then tune it for speed and minimal folding within a small accuracy margin, using a public 4D lung CT dataset (DIR-Lab; 10 subjects). We test ftIDIR on two held-out datasets: a second public 4D lung CT dataset (POPI; 6 subjects) and an in-house 4D cardiac CT angiography (CCTA) dataset (7 subjects). Our network (0.14 M vs 1.1 M parameters) trains in 41 s per subject on both POPI and CCTA, 29x and 49x faster than Temporal-IDIR. On POPI, our landmark error between end inspiration and end expiration does not differ significantly from Temporal-IDIR's (0.93 vs 0.91 mm) and is significantly lower when landmarks are tracked through consecutive phases (0.92 vs 1.08 mm). On CCTA, ours achieves a higher mean Dice for labels propagated from end diastole to end systole (0.90 vs 0.88), significantly so when tracked through consecutive phases, and a significantly lower 95th-percentile Hausdorff distance when registered directly (3.8 vs 5.8 mm). Without its chain loss, Temporal-IDIR is still 8.8x slower than ours. In the worst subject, ftIDIR folds fewer voxels than Temporal-IDIR on both POPI (0.0096% vs 0.18%) and CCTA (0.00094% vs 0.39%). Thus, ftIDIR is never significantly less accurate than Temporal-IDIR on either held-out dataset, and is significantly more accurate on several measures, at a fraction of its training time and with less folding. Code: this https URL

---


### 249. [Feature Selection for Trajectory Inference](https://arxiv.org/abs/2612.27113)

**<font color=#1a73e8>作者：</font>** Jing Wang, Jie Shen, Sayantan Kumar 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many high-stakes prediction problems produce an output that is not a single number but a trajectory, such as the recovery curve of a patient, the movement of the stock market, or the progression of the solar cycle. The measured features arrive in groups, are noisy, and contain only a few signals that actually drive the trajectory. To this end, we propose TRACE (TRajectory-Aligned Coupled Encoder), which selects the discriminative feature groups that recover the entire correlated response. Our pipeline consists of a teacher network that encodes the trajectory, a group-sparse student network that selects and encodes feature groups, and a shared decoder that recovers the full curve. To capture cross-visit dependence we use a covariance-weighted loss, together with a cross-fitted AIPW target for missing data. To our knowledge, this is the first method to make group selection against a correlated trajectory both provable and missingness-aware. We prove a finite-sample budget-oracle excess-risk bound, a deterministic alignment-to-reconstruction bound, and a population double-robustness guarantee for the group-selection objective under a fixed affine teacher. Experiments on simulations, a real-world Long COVID cohort, and the sunspot benchmark emphasize both the value of group-structured trajectory selection and the evaluation design of TRACE. Code is available at this https URL.

---


### 250. [Not All Pairs Need All Correspondences: Correspondence-Adaptive Budgets with Calibrated Risk for Robust Point Cloud Registration](https://arxiv.org/abs/2612.27150)

**<font color=#1a73e8>作者：</font>** Aleix Francia Albert, Neil De La Fuente  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Robust 3D point cloud registration spends much of its runtime building compatibility structures over large correspondence sets. When the correspondences are sorted by geometric consistency, many pairs can be registered from a short prefix, although the required number of correspondences varies from pair to pair. We propose Correspondence-Adaptive Budgets (CAB), a plug-and-play wrapper around existing estimators that chooses the budget for each pair. A lightweight gate sends hard pairs directly to the full budget, and for the remaining pairs the estimator runs on increasingly long prefixes until a controller decides to stop. We calibrate the controller separately for each difficulty group using Learn-then-Test. Assuming i.i.d. pairs within each group, this guarantees with 90% confidence that the probability of the full estimator succeeding and CAB failing is at most 1%, regardless of the mixture of difficulty groups. On a pre-registered blind test of 2,623 previously unseen pairs, CAB matches the recall of the full estimator while achieving CPU speedups of 1.68$\times$, 2.10$\times$ and 2.71$\times$ for SC$^2$-PCR, TurboReg and MAC, respectively, on pairs with more than 30% overlap. GPU speedups range from 1.78$\times$ to 3.44$\times$. At lower overlap, CAB remains at least as fast as the full budget estimator. On a second blind test with recalibration, the risk of CAB stays at or below 0.31%, while marginal calibration reaches 1.7-2.5% above 30% overlap. Over all 72 conditions, the highest realized risk is 0.62%.

---


> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-261](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
