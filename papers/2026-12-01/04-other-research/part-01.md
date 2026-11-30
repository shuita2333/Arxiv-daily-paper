# 📦 其他研究 | 2026年12月01日

> 本类共 **485** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**1-50**（第 1/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-485](./part-10.md)

---

### 1. [CardioJEPA: A Framework for Holistic Cardiac Representations Through Predictive Multimodal Alignment with ECG-Preservation](https://arxiv.org/abs/2611.34961)

**<font color=#1a73e8>作者：</font>** Daniel Uyterlinde, Laura Alvarez-Florez, Samuel Ruipérez-Campillo 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The electrocardiogram (ECG) is the most widely used cardiac diagnostic tool, but it reflects cardiac structure and function only indirectly. Aligning ECG and cardiac magnetic resonance (CMR) representations offers a way to transfer imaging-derived structural knowledge into the ECG encoder without compromising the electrophysiological information it already carries. Contrastive learning has become the predominant approach for ECG-CMR alignment, yet the quality of the learned representation is jointly determined by the CMR target representation, the alignment objective, and the preservation of electrophysiological information unique to the ECG. We propose CardioJEPA, a predictive alignment framework built on frozen cardiac foundation models that addresses all three: a target that separates static anatomy from cardiac motion, a predictive objective that maps ECG representations onto a fixed CMR target without instance discrimination, and a preservation term that retains nearly all pre-alignment electrophysiological information. On 63,193 paired ECG-CMR recordings from the UK Biobank, CardioJEPA outperforms previous ECG-CMR alignment methods across structural, electrical, and diagnostic tasks, retains 98.6% of the ECG-unique information present before alignment, substantially reduces the modality gap relative to matched contrastive alignment, and transfers to external cohorts for structural heart disease and Chagas cardiomyopathy without task-specific training, achieving state-of-the-art performance.

---


### 2. [Temporary Adaptation with Partial Feedback for Long-Term Value Prediction in Live Streaming](https://arxiv.org/abs/2611.34981)

**<font color=#1a73e8>作者：</font>** Chen Zhang, Weihao Liu, Xiaopeng Ye 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In live-streaming recommendation, users repeatedly interact with the same authors, making user-author long-term value (LTV) prediction important for sustained engagement. However, LTV labels become mature only after a fixed observation window. Models trained only on mature labels face a supervision lag: they serve current requests using supervision from older interactions, limiting their ability to adapt to recent distribution shifts. Recent immature samples provide partial feedback that can help reduce this lag. Existing methods either jointly model partial feedback and LTV targets or generate pseudo LTV labels for training. However, joint modeling may introduce conflicting gradients between objectives, while retaining pseudo-label updates can cause estimation errors to accumulate. We propose DELTA, a framework that uses partial feedback to generate pseudo LTV labels for adaptation on recent samples and decouples this temporary adaptation from persistent learning on mature true labels. Specifically, we train a privileged pseudo-labeler (PPL) that uses partial feedback as privileged information to generate pseudo LTV labels for recent samples, providing supervision for adaptation. DELTA maintains a base model trained only on mature true labels. Before each serving period, DELTA updates the base model on newly matured samples, then creates a copy of the base model and adapts the copy on recent pseudo-labeled samples. The adapted copy is deployed and discarded after serving, while the base model is retained for subsequent training. This separation prevents pseudo-label errors from accumulating in the base model and removes the need to correct these updates later. Experiments on real-world datasets demonstrate that DELTA consistently improves LTV prediction performance and support separating temporary adaptation from persistent learning.

---


### 3. [TRAIL-UKB: A sparse-autoencoder atlas of disease-trajectory transformer representations](https://arxiv.org/abs/2611.34984)

**<font color=#1a73e8>作者：</font>** Mátyás Antal, Nara Csutora, Márk Marosi 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We present TRAIL-UKB, a sparse-autoencoder (SAE) feature atlas of a Delphi-2M-inspired masked-event transformer trained on 5.1 million first-occurrence ICD-10 events from 502,383 UK Biobank participants. SAEs decompose the model's internal representations into sparse, individually interpretable features. An automated pipeline produces feature cards combining clinical context, temporal patterns, genotype associations, model-output effects, logical activation rules and natural-language descriptions.
A feature's activation may reflect a diagnosis, its surrounding context, or both. To distinguish additional contextual selectivity from patterns inherited from the diagnoses themselves, we compare observed feature context with diagnosis-conditioned expectations, weighting each diagnosis's usual context by its share of feature activation mass.
The atlas contains 7,712 features representing diagnosis indicators, comorbidity and temporal contexts, patient strata, genotype-linked enrichments and recording artifacts. SAE reconstructions explain over 99.7\% of hidden-state variance and preserve the model's top-ranked predictions at over 98\% of evaluated positions. Across three independently trained SAE fits, 53\% of supported feature instances recur in at least two. Counterfactuals test feature activation sensitivity, while decoder-direction steering evaluates effects on model predictions. Comparisons with alternative sparse decompositions assess representation quality. Finally, retrospective, prescription-derived treatment-resistant depression classification demonstrates how downstream model scores can be connected to interpretable SAE features through decoder folding and dependence-aware analysis. We release the analysis pipeline and privacy-screened feature cards for selected TRD-associated features.

---


### 4. [Interference-Aware DeltaNet for Streaming Data](https://arxiv.org/abs/2611.34985)

**<font color=#1a73e8>作者：</font>** Sanghyeok Chu, Pyunghwan Ahn, Gwangmo Song 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Transformers excel at sequence modeling through attention, but their quadratic compute and growing key-value cache make them costly for long-range streaming tasks. Linear attention variants, such as DeltaNet, address this by reformulating attention as a recurrent memory equipped with an error-corrective update rule. However, we show that DeltaNet's update rule induces unintended interference on past-key responses, as the correction signal leaks into every past key that is not orthogonal to the current one. We propose Interference-Aware DeltaNet (IA-DeltaNet), which generalizes the delta rule by decoupling the key used for error evaluation from the direction along which the memory is updated. We formulate the choice of write direction as a constrained quadratic program that minimizes the total squared interference on past-key responses while exactly preserving DeltaNet's current-key correction, and derive its closed-form solution as a preconditioned key obtained from the inverse uncentered covariance of past keys. To ensure scalability, we further introduce a diagonal approximation of the past-key covariance, preserving the per-step efficiency and chunk-parallelizability of the original architecture. When integrated as a memory module in a VideoLLM, IA-DeltaNet consistently outperforms baselines on streaming video understanding under equivalent bounded memory budgets, with further analyses offering insights into its memory dynamics and computational efficiency. Collectively, these results indicate that explicitly accounting for past-key geometry is essential for designing associative memory in linear-attention architectures.

---


### 5. [Retention You Can Predict, Scope and Delete: a $(μ,γ,T)$ Law and a Structural Deletion Guarantee for a Physics-Structured Memory Store](https://arxiv.org/abs/2611.34987)

**<font color=#1a73e8>作者：</font>** Pratik Jawahar, Riccardo Maggioni, Jonas Petersen 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deployed memory systems enforce retention with explicit bookkeeping: decay factors, expiry timestamps, or learned forget gates decide when an entry expires. However, these rules do not specify the rate at which a stored value degrades, how tuning a retention parameter changes that rate, or what state the store keeps after an item is removed. In this work, we treat forgetting as a dynamical property of a memory store built as a Latent Dynamics Model, in which a damped symplectic step of a learned Hamiltonian advances the latent state. A computable budget of three variables then sets retention: the stored direction's spectral mass $\mu$, the damping $\gamma$, and the temperature $T$. We show three properties. First, the retention dial has a computable critical point: the half-life is non-monotonic in friction and forms a V-curve minimized near $\gamma_{\rm crit}\approx2\varepsilon\mu$, the small-step limit of the exact critical point; on learned units the measured minima sit at $\approx0.90\,\gamma_{\rm crit}$. The curve spans approximately 11 orders of magnitude in $\mu^2$ and holds for both designed and emergent (learned-MLP) units. Second, retention can be scoped: at $T>0$, friction preserves memory while temperature erases it, so a local friction hole acts as a memory vault, with a $107.77\pm4.78\times$ retention factor on designed units. Third, removal is structural: under canonical \citet{blelloch_strongly_2007} placement, store-level deletion is exact. Under stated operational conditions, the store after deletion is byte-identical to a store that never held the item, on a designed, non-learned 3-dimensional datastore at capacities 8--64.

---


### 6. [The Dynamics of Spectral Bias in Operator Learning](https://arxiv.org/abs/2611.34988)

**<font color=#1a73e8>作者：</font>** Conrad Ainslie, Ching-Yao Lai, Ashesh Chattopadhyay  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Spectral bias is the phenomenon where neural networks learn the low-wavenumber content of a target before its high-wavenumber content. We analyze the training dynamics of neural operators on the discrete Poisson problem and find that the bias is a property of the eigenbasis of the kernel that governs the training update, not of the wavenumber basis in which it is usually reported. A model that does not learn the operator retains its error in the eigendirections of this kernel with small eigenvalues, the rates at which training contracts the error. Under smooth forcing, which places little variance at high wavenumbers, every model, linear or nonlinear, has small eigenvalues along eigenvectors with high-wavenumber content. Under white forcing the linear models learn the operator, while the nonlinear models retain error in slow directions that depend on the coupling between training samples in the kernel and, for the GELU dense network, vanish when that coupling is removed. A representation that omits a set of modes has a zero eigenvalue for each of them. How the retained error appears in wavenumber then depends on how these eigendirections project onto the sine modes. When they are the sine modes, as for a spectral operator or a linear Fourier neural operator under smooth forcing, each wavenumber has its own rate and the error concentrates at high wavenumbers. When they are delocalized, as for dense networks under both forcings, the error has the same magnitude at every wavenumber. The spectrum of the true solution falls with wavenumber, so the relative error grows once the true solution drops below the error, and spectral bias appears without any mode being learned more slowly than another. The eigenvalues decide how much error remains and the eigenvectors decide where it appears in wavenumber. The high-wavenumber bias usually reported is this retained error seen in the sine basis.

---


### 7. [ERA5-Derived Data and Resources for Generative Modeling of 2-m Air Temperature over South Asia](https://arxiv.org/abs/2611.34989)

**<font color=#1a73e8>作者：</font>** Siddharth Rout  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reliable, high-resolution temperature datasets are essential for characterizing regional climate variability, developing data-driven weather and climate applications, and benchmarking machine-learning methods for geophysical data using personal computers or workstations. We present machine learning resources and applications for a 40-year, 3-hourly, 0.25° gridded sub-sampled dataset of 2-m air temperature derived from ERA5 over South Asia and surrounding regions for 1985--2024. The dataset provides spatially and temporally consistent near-surface temperature fields. With machine-learning-ready preprocessing, including temporal conditioning by day of year and 3-hourly time of day, standardized data representation, and predefined training and testing periods, these characteristics facilitate reproducible experimentation with spatiotemporal learning and generative modeling while preserving seasonal and diurnal temperature variability. To demonstrate the utility of the dataset for artificial intelligence applications, we employ deterministic generative flow matching to generate spatially coherent temperature perturbations and temperature fields conditioned on day of year and time of day. The resulting fields are evaluated against the corresponding ERA5 temperature statistics and spatial characteristics. To facilitate reproducibility and reuse, we provide the processed dataset, training and generation code, and precomputed climatological mean and standard deviation fields for each day of the year and 3-hourly time of day. Together, these resources provide an accessible ML-ready framework for research in spatiotemporal machine learning, generative modeling, climate-data analysis, uncertainty quantification, and regional temperature variability across South Asia and surrounding regions.

---


### 8. [Hyperbolic machine learning moment closures for the Vlasov--Poisson--BGK equations](https://arxiv.org/abs/2611.34990)

**<font color=#1a73e8>作者：</font>** Andrew J. Christlieb, Sining Gong, Juntao Huang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We develop a hyperbolic machine learning moment closure for the Vlasov--Poisson--Bhatnagar--Gross--Krook (VPBGK) system by extending the characteristic-root gradient closure in Christlieb et al. (Multiscale Modeling & Simulation 23(1), 187-217, 2025) to self-consistent electrostatic coupling. For local, field-independent closure coefficients, we show that the periodic Poisson coupling leaves the principal transport matrix unchanged at a given admissible moment state. The neural network predicts real characteristic roots, which are mapped algebraically to coefficients that express the gradient of the unresolved moment in terms of retained-moment gradients. A prescribed positive minimum root gap enforces strict hyperbolicity of the transport part. Numerical tests show that a suitable minimum root gap reduces the number of failure simulations. Compared with classical moment closures at the same moment order, the model gives smaller errors over most of the tested collision regimes, with clear improvements in higher-order moments. With network parameters fixed after training on short-time periodic kinetic trajectories, we test benchmark configurations absent from the training data, including Landau damping and a nonperiodic two-beam slab with spatially varying collisionality. These tests extend far beyond the training time window and use the closure without retraining. The model retains predictive accuracy at low to moderate Knudsen numbers. Although the closure construction remains hyperbolic at admissible states, the results for Knudsen number $\mathrm{\tau}>0.1$ show that further improvements in accuracy and numerical robustness are needed.

---


### 9. [Deep convolutional neural networks based on the special affine Fourier transform](https://arxiv.org/abs/2611.34993)

**<font color=#1a73e8>作者：</font>** Radha Ramakrishnan, Amritha Varrier  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The aim of this paper is to investigate the deep convolutional neural networks (DCNN) associated with the special affine Fourier transform (SAFT). We show that the corresponding network can be made asymptotically $\mathcal{A}$-translation invariant by an appropriate choice of pooling factors. We further prove that the feature extractor is deformation-insensitive for $\mathcal{A}$-bandlimited functions and cartoon functions. We also study the propagation of energy through the layers. Finally, we define the discrete SAFT and apply it for the digit classification on the MNIST dataset. In particular, we evaluate the accuracy, training behavior and sensitivity of the model to the parameters of the affine transform against conventional methods.

---


### 10. [The Content-Geometry Tradeoff in World Models: When JEPA Learns Latent Maps](https://arxiv.org/abs/2611.35007)

**<font color=#1a73e8>作者：</font>** Mengye Ren, Ying Wang, Christopher Hoang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A latent world model for planning needs two properties: latent distances that smoothly track progress toward a goal (geometry), and task-relevant factors that remain decodable from the latent representation (content). Common approaches prevent representation collapse with a stop-gradient (SG) target or a distributional regularizer, but we find that both often yield poor latent geometry. In this paper, we introduce sliced variance regularization (SVReg), which imposes a variance floor on latent projections along random directions. SVReg learns a smooth map of the agent's state. Its latent trajectories are smooth, and its latent distances track progress in navigation and reaching. These geometric benefits, however, can come with a tradeoff in content. SVReg can discard slowly changing, hard-to-predict factors, such as the pose of a manipulated object, that SG variants tend to preserve. To address this tradeoff, we propose Slow SVReg, which favors slowly changing factors with a slowness term and a gated residual predictor. It keeps these factors and improves planning. This simple recipe has the highest planning success in the hard settings of five visual control tasks, and it learns latent maps from first-person mazes and city walks.

---


### 11. [A Novel Hybrid Inference Scheme for Diffusion-Based AIGC Services in MEC Networks](https://arxiv.org/abs/2611.35010)

**<font color=#1a73e8>作者：</font>** Xinyi Zhuang, Jiaqi Wu, Yuan Luo 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> AI-Generated Content (AIGC) powered by Generative Diffusion Models (GDMs) is transforming content creation and driving significant advancements across various fields. With the advancement of Mobile Edge Computing (MEC) and model compression techniques, GDMs are increasingly being deployed on Edge Servers (ESs) and User Equipment (UEs), offering more adaptive and flexible AIGC services. In the MEC scenario, however, designing an efficient inference scheme remains a significant challenge, due to the diverse intentions of users, as well as the resource limitations of ESs and UEs. In this work, we propose a novel Hybrid Inference Scheme (HIS) for MEC-enabled AIGC services, consisting of two phases: (i) a common inference phase that generates shared intermediate results for users with similar intentions using public prompts derived from their provided personal prompts, and (ii) a personalized inference phase that generates final results (contents) for each individual user based on their personal prompts. To quantitatively measure the service quality of the HIS, we derive a novel Hybrid Inference Quality Metric (HIQM) through real-world data, which measures the semantic alignment of generated content across varying semantic similarities and common inference steps. Building upon this metric, we formulate a joint optimization problem that integrates user clustering, model inferencing, and resource allocation, aiming to optimize service quality, delay, and energy consumption jointly. We further propose a semantic-based user clustering approach, and an integrated deep reinforcement learning and optimization approach for model inferencing and resource allocation. Simulation results demonstrate that our approach significantly outperforms existing benchmarks, achieving performance improvements ranging from 36.8% to 94.3%.

---


### 12. [One Model, Many Depths: Straightening Latent Trajectories for Post-Hoc Depth Reduction](https://arxiv.org/abs/2611.35011)

**<font color=#1a73e8>作者：</font>** Siddharth Rout, Nguyen Thi Hong Linh, Peter Yichen Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Stacked layers in a transformer can be read as steps of a discretized ODE acting on a latent state. In standard models, this latent trajectory is strongly curved, and pruning layers after training sharply degrades performance. We propose a trajectory-straightening regularizer that penalizes each layer's update for deviating from the average update, which pushes successive layers to move the hidden state in a shared direction. At inference, an extrapolation rule replaces dropped layers by repeating the last computed update. We test the idea on vision transformers (for classification of MNIST, CIFAR100, satellite cloud images) and on diffusion transformers (for MNIST super-resolution, Moving MNIST video prediction, 2m temperature nowcasting). The regularizer lowers a directional-misalignment measure by one to several orders of magnitude and, at moderate strengths, largely preserves full-depth quality on most tasks. Models trained with it degrade far more gracefully than unconstrained models when layers are removed, and more gracefully than LayerDrop under aggressive reductions, although LayerDrop is as good or better for mild reductions. The costs are real: lower full-depth quality at large $\lambda$, steep accuracy loss under aggressive depth reduction on harder tasks, and slower optimization. We compare against LayerDrop, a structured-dropout baseline, on every task. Our evidence is that shaping the geometry of latent trajectories is a promising route to depth-flexible models, not that it already beats existing alternatives. Code is available at this https URL.

---


### 13. [From Entry Point to Impact: A Survey of In-Vehicle Cybersecurity Threats, Mitigations, and Open Research Directions](https://arxiv.org/abs/2611.35033)

**<font color=#1a73e8>作者：</font>** Micah Jones, Fadi Mohsen, Christos Papadopoulos 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The increasing complexity and connectivity of modern vehicles have significantly expanded the attack surface of in-vehicle systems. While in-vehicle networks and sensors enable advanced functionality and automation, their underlying designs were developed with limited cybersecurity considerations. As a result, once access to the vehicle is obtained, attackers can exploit internal communication channels and sensor interfaces to manipulate control behavior, disrupt operation, and compromise safety and privacy. Addressing these risks requires a systematic understanding of how in-vehicle attacks are initiated, executed, and mitigated. We use four representative attack chains: the Jeep Cherokee remote compromise, the Tesla Free-Fall exploit, GPS spoofing against connected-vehicle safety applications, and the 2024 Kia connected-vehicle backend/API compromise as driving examples to ground the analysis across all four stages of the lifecycle: entry points, attack methodologies, operational impacts, and mitigations.
In this paper, we analyze in-vehicle attacks along two dimensions: the attack lifecycle, comprising the four stages above, and technology scope spanning diverse in-vehicle communication and sensor technologies. We analyze existing defense mechanisms and evaluate their effectiveness and limitations across attack classes. Finally, we synthesize prior work to identify research gaps and underexplored threats where we discuss emerging trends, open issues, and future directions for resilient and safety-aware in-vehicle security solutions. The primary contribution is this structured end-to-end taxonomy covering attack entry points, methodologies, operational impacts, and mitigations within a single framework spanning heterogeneous in-vehicle technologies.

---


### 14. [Absolute or squared shortfalls, or a likelihood? Fitting criteria for value-based sorting compared on small reference sets](https://arxiv.org/abs/2611.35049)

**<font color=#1a73e8>作者：</font>** Yuqun Zhou, Yuxi Piao, Fangyuan Shi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Given examples of assignments to categories, UTADIS (UTilités Additives DIScriminantes) derives an additive value function and cut-off points, minimising total absolute underachievement. We consider instead minimising total squared underachievement, or maximising a proportional odds likelihood, for an equivalent value function. A margin is specified from each side of all cut-off points for both UTADIS and the problem with squares. Both use the same tuning range and may have cut-off points subsequently adjusted. A further variant adds ridge penalties to sums of absolute underachievement. Only the form of the value function is common to the likelihood. Results are therefore reported for the overall method. For QS university rankings, 4 other published examples and 6 sets of simulated data, least squares is on average 2.4 points better than UTADIS using 20 references for QS (5 criteria, 4 categories), and up to about 2.8 points better in simulations, without labelling errors. There is no improvement with substantial labelling error, and it is up to 9.2 points worse if 10% of observations are misclassified by 2 or more categories. However, for QS and the additive simulation, whose rules lie within the model family, similar performance is achievable without squaring, using the Chebyshev centre, with little effect from tuning. Adding ridge terms improves the absolute formulation to near best performance, but generally only for the smallest sizes. The proportional odds model, if tuned, is nearly always at least as accurate as least squares. For the smallest problems its superiority over least squares, without tuning, appears in the additive simulation but not for QS. Properties of the sum of squares objective indicate when it approximates least-squares fitting of category centres; this has a simple solution which is inappropriate here, and little improvement is possible with constraints.

---


### 15. [Triangles Are All You Need: Subcubic Protein Structure Prediction with TriHyena](https://arxiv.org/abs/2611.35055)

**<font color=#1a73e8>作者：</font>** Alireza Moradzadeh, Ben Fauber, Youhan Lee 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Triangle attention (TriAttn) and triangle multiplication (TriMul) are core operations in protein structure models, but their cubic scaling limits training and inference on large biomolecules. We introduce TriHyena, a gated FFT-based triangle mixer with O(L^2 logL) compute complexity. At sequence length 2048, TriHyena trains 3.2 - 7.0x faster than TriAttn and 1.5 - 1.7x faster than TriMul across NVIDIA B300, B200, H200, H100, and A100 GPUs, with further gains at wider pair representations. In reduced-scale RoseTTAFold3 (RF3) ablations, replacing TriAttn with TriHyena preserves baseline protein and protein-protein interface lDDT. Replacing both TriAttn and TriMul with TriHyena, yielding an all-TriHyena model, retains baseline lDDT for monomers and is close in lDDT (-0.04) for protein interfaces. In protein generation with Genie2, replacing TriMul with TriHyena yields comparable designability and diversity. TriHyena is thus an efficient substitute for TriAttn and TriMul, and a basis for architectures that further reduce computational cost. Code: this https URL .

---


### 16. [An Ensemble Machine Learning Approach for Detecting Intrusion using Advance Feature Selection Technique](https://arxiv.org/abs/2611.35058)

**<font color=#1a73e8>作者：</font>** Md Raihan Al Masud, Hossen Asiful Mustafa  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The growing number of cyberattacks has increased the demand for effective Network Intrusion Detection Systems (NIDSs). Existing detection systems use traditional machine learning algorithms with low detection rates and limited capability to detect new and unknown network attacks. In this paper, we use a bagging-based ensemble machine learning algorithm to achieve a higher detection rate in some cases and reduce the number of features using a feature selection method. Compared with traditional and deep learning classifiers, ensemble machine learning classifiers provide effective detection of network attacks. The main focus of this work is to improve the detection rate of network attacks using a reduced number of features. We use the NSL-KDD training and test datasets to train and evaluate the classifier, respectively. This work consists of two parts. In the first part, after preprocessing, we investigate how the detection rate changes with an increasing number of selected features. In the second part, we evaluate the multiclass performance of the proposed method and compare the results with conventional machine learning and deep learning classifiers in the literature. Existing methods show lower detection rates for attack classes with fewer samples in an imbalanced dataset. To further evaluate the multiclass performance, the proposed classifier is evaluated using precision-recall curves.

---


### 17. [What Matters for Predicting the Next Tennis Shot? Local Context and Multi-Attribute Modeling](https://arxiv.org/abs/2611.35059)

**<font color=#1a73e8>作者：</font>** Qizhe Li, Junbiao Lu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Understanding how tennis players select their next shot is fundamental to characterizing their behavior during competitive matches. Each shot emerges from an evolving sequence of interactions, yet predicting a player's response from recorded match events remains challenging: the predictive value of preceding exchanges is not well understood, while shot attributes exhibit dependencies that vary across serving, returning, and rallying. In this work, we investigate how local interaction history informs multi-attribute next-shot prediction and how such dependencies can be modeled probabilistically. Through analysis of contextual information, we find that recent interactions provide substantial predictive value beyond the current playing state, with more benefits concentrated within a short history window. Building on this finding, we propose HITinnes, a history-informed predictor that integrates interaction-aware event representations with phase-dependent conditional modeling. The framework further accommodates incomplete annotations through factor-wise supervision and produces target-level distributions via exact marginal inference. Experiments on professional men's-singles match records demonstrate that HITinnes outperforms statistical, neural, and alternative multi-attribute predictors, reducing Macro-NLL by 2.96% relative to independent prediction heads while improving Macro-F1. Further analyses reveal the contributions of interaction representation, partial-label learning, and probabilistic inference, offering empirical insights into how temporal context and attribute dependencies shape the predictability of tennis shot behavior.

---


### 18. [Hybrid Neural Network Training with Two-Dimensional Model-Based Subspace Search](https://arxiv.org/abs/2611.35060)

**<font color=#1a73e8>作者：</font>** Churui Wang, Pengcheng Xie  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Training neural networks without derivatives is challenging because full-dimensional quadratic models require a number of coefficients that grows quadratically with the parameter dimension. We investigate 2D-MoSub, which constructs quadratic models in two-dimensional subspaces, as both a standalone optimizer and a complement to Adam. Two hybrid strategies are considered: periodic subspace interventions and an Adam phase followed by derivative-free refinement. In the reported noisy Ackley fitting experiment with 1,341 parameters, standalone 2D-MoSub reaches a lower mean squared error than finite-difference Adam. In a flow-matching experiment with 12,866 parameters, standalone search stagnates, whereas Adam and the hybrids reduce the loss; the available curves do not establish a consistent advantage of the hybrids over Adam. We analyze conditional unbiasedness and noise amplification for fixed-geometry stochastic quadratic models, characterize the limited guarantee provided by exact-loss acceptance, and derive stationarity bounds for randomized and deterministic hybrids with stochastic gradient steps. These bounds do not apply directly to Adam. The analysis also identifies the endpoint regularization needed for the reported flow-matching path and includes the cost of model construction and acceptance checks. Together, the results define conditions under which subspace training can be assessed without equating a small interpolation problem with dimension-independent training cost.

---


### 19. [Toward Social World Models: Emergent Stories and Playable Cinematic Worlds](https://arxiv.org/abs/2611.35062)

**<font color=#1a73e8>作者：</font>** Zoooo Team, Zeyu Zhang, Xianghao Kong 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We envision social world models that sustain persistent, evolving virtual societies, where autonomous characters accumulate experiences, develop relationships, and create stories that people can watch, enter, and influence. Realizing this vision requires preserving the social causes and consequences that connect events, relationships, and user actions over time. We present Zoooo-WM, a step toward this vision built around three key capabilities: long-horizon social evolution, explicit state control, and multi-agent interaction. These capabilities support continuously unfolding social histories from which meaningful stories can be discovered, experienced from different perspectives, and shaped through user participation. By bringing emergent storytelling, cinematic visual quality, and playability together, Zoooo-WM supports character-driven story development and visualization for filmmaking, evolving social encounters and controllable experiences for games, and interactive cinema in which audiences can enter a story and influence its course.

---


### 20. [BRepJEPA: Predictive Self-Supervised Learning on Heterogeneous B-Rep Graphs](https://arxiv.org/abs/2611.35067)

**<font color=#1a73e8>作者：</font>** Konstantinos Gkrispanis, Stavros Nousias, André Borrmann  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We introduce BRepJEPA, the first joint-embedding predictive pretraining method for B-Reps. Unlike existing reconstruction-based methods for CAD, BRepJEPA predicts the latent representations of masked boundary loops, oriented edges, region boundaries, and faces from the rest of the solid. Our targets average normalized states across all layers of an exponential-moving-average teacher, while a sketched isotropic-Gaussian regularizer prevents dimensional collapse. We pretrain on 100k ABC solids and evaluate on four tasks against BRepMAE, Brep2Shape, UV-Net, and Graph-JEPA using their official implementations. BRepJEPA is the strongest of the evaluated frozen encoders on every task, with the largest margins when labels are scarce. Ablations show that multi-depth targets contribute most of the gain and that topology-defined targets provide additional improvements. These results establish latent prediction as an effective means of pretraining B-Rep encoders.

---


### 21. [HDR-Polar1K: An HDR Stokes Image Dataset for Learning Color-Polarization Reconstruction](https://arxiv.org/abs/2611.35068)

**<font color=#1a73e8>作者：</font>** Ryota Maeda, Yonghee Oh, Yunseong Moon 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Color-polarization filter array (CPFA) cameras require joint demosaicing and denoising to recover dense color Stokes images from RAW measurements. Existing training datasets are limited by acquisition artifacts and insufficient coverage of controlled optical scenes. We introduce HDR-Polar1K, a dataset of 1,008 HDR color Stokes images spanning everyday and controlled scenes. Repeated, exposure-bracketed CPFA capture and CPFA-aware downsampling produce images free of saturation and nonphysical Stokes vectors. These HDR images enable brightness variation and calibrated sensor simulation for training under diverse sensor conditions. Training on HDR-Polar1K improves reconstruction across multiple networks. We also introduce Raw2Stokes, which produces physically valid Stokes images with optional sensor conditioning. Trained on HDR-Polar1K using our calibrated sensor simulation, Raw2Stokes enables practical color-polarization reconstruction from full-resolution real RAW captures.

---


### 22. [After 15 Years of a Sleeping Beauty: Revitalizing and Extending the GPU Planner](https://arxiv.org/abs/2611.35069)

**<font color=#1a73e8>作者：</font>** Andrew Dougherty, Stefan Edelkamp  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> CuDPlan was an early GPU planner for cost-optimal classical planning. It combined a compact postfix representation of grounded actions with batched state expansion on the graphics card and hash-based duplicate detection on the CPU. After a long period in which the code no longer compiled on current hardware, we revived it and extended it with a new family of finite-domain potential heuristics. The extension is deliberately non-invasive: the original atomic sidecar format and its default behavior are preserved, while a versioned sidecar carries conjunctions of state-bit literals and two integer weights per feature. Offline, a mixed-integer linear program selects unary and pairwise features and their weights; online, the GPU evaluates the resulting potential in the existing A* loop. On the 1,827 tasks of a recent GPU-planning benchmark suite, the revived planner with unary potentials solves 668 tasks in five minutes, more than the published results of a GPU-accelerated h2 planner in thirty (obtained on different hardware); a portfolio that runs it for five minutes and then hands over to Fast Downward with LM-cut solves 1,003 tasks within thirty minutes, against 968 for LM-cut alone.

---


### 23. [Beyond Clean Data: Robust Test-Time Adaptation on Noisy Time-Series Streams](https://arxiv.org/abs/2611.35072)

**<font color=#1a73e8>作者：</font>** Kaixin Wang, Jinping Wang, Zhiqiang Gao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Test-time adaptation for time-series classification aims to address domain shifts at inference time using only streaming unlabeled target data. Although many time-series TTA methods have shown promise, some remain unstable under contaminated streaming conditions. However, existing time-series TTA protocols do not explicitly evaluate robustness under such conditions. To illustrate this limitation, we report the performance of existing methods under five contaminated-stream protocols involving near- and far-distribution OOD samples, adversarial samples, noise samples, and perturbation samples during adaptation, with performance measured on benign target samples. To improve robustness under these conditions, we propose a quality-weighted Global Gravitational Potential Loss (GGPot) that does not use class-valued pseudo labels to define sample relations. It models batch samples as interacting particles and optimizes a quality-weighted global potential through attraction and collapse-preventing repulsion. Comparisons with representative TTA approaches on real-world time-series datasets under five contaminated-stream settings show that ACCUP with GGPot improves the average performance over the original ACCUP and achieves the highest average performance among the evaluated methods, demonstrating the effectiveness of GGPot for robust time-series TTA.

---


### 24. [Adelic Neural Network Architectures via Universal Approximation](https://arxiv.org/abs/2611.35077)

**<font color=#1a73e8>作者：</font>** Maxime Guigon, Lucas Dixon, Julien Randon-Furling 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Real and $p$-adic spaces offer complementary inductive biases for machine learning: $\mathbb{R}$ naturally represents smooth variations of magnitude, whereas the ultrametric tree structure of $\mathbb{Q}_p$ naturally captures hierarchies and modular arithmetic. Combining both in a single neural network is not straightforward because $\mathbb{R}$ is connected whereas $\mathbb{Q}_p$ is totally disconnected, so naive cross-field layers either break continuity or discard the ultrametric geometry. In this paper, we derive a new universal approximator on the proxi-adelic space $\mathbb{R}^{d_0}\times\prod_{i=1}^{M}\mathbb{Q}_{p_i}^{d_i}$, which combines real coordinates with $p$-adic coordinates for finitely many distinct primes. For continuous maps on $K_{\mathbb{R}}\times\prod_{i}\mathbb{Z}_{p_i}^{d_i}$, with $K_{\mathbb{R}}$ compact and connected, we show that the topology of the space largely constrains the form of an approximator. A real-valued output is approximated by finitely many real networks, each switched on by the indicator of a ball in the $p$-adic coordinates. A $p_i$-adic-valued output cannot depend on the real input at all, and depends on the other primes only through ball indicators. The result holds for any choice of universal real and $p$-adic approximators; instantiated with perceptrons and $p$-adic character networks, it yields an explicit universal layer. We then show that universality is preserved under two relaxations: replacing partitions by covers, which gives a successive refinement along the $p$-adic tree, and replacing ball indicators by their Fourier expansion, which turns the gating into a modulation by cosines of $p$-adic fractional parts.

---


### 25. [Task Singular Vectors go Functional: Model Merging in the Data Metric](https://arxiv.org/abs/2611.35082)

**<font color=#1a73e8>作者：</font>** Antonio Andrea Gargiulo, Alessandro Zirilli, Daniele Solombrino 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Spectral model merging compresses task vectors and reduces interference by orthogonalizing their retained directions. Existing methods make both decisions in the Euclidean geometry of weight space, however, directions that are orthogonal in parameter space can still overlap in the activations the model actually sees. We derive a joint least-squares perspective that unifies several existing merging methods in a common objective, and use it to replace Euclidean geometry with a data-induced metric estimated from a few unlabeled samples. Functional TSV (F-TSV) utilizes this metric to choose each task's low-rank subspace and to define cross-task orthogonality, while preserving the expert update within the chosen subspace. Our derivation predicts a square-root metric weighting, and validation sweeps across vision, GLUE, and generative merging select the same setting. Ablations reveal the main empirical effect: data-aware cross-task orthogonalization accounts for almost all of the gains in vision, whereas data-aware subspace selection contributes minimally outside GLUE. F-TSV is training-free, relies only on label-free metric, and produces a single checkpoint with no inference-time overhead, and it consistently improves over its Euclidean counterpart across all reported benchmarks.

---


### 26. [L2P-DMD: Latent-Space Supervision for Distilling Few-Step Pixel Diffusion](https://arxiv.org/abs/2611.35112)

**<font color=#1a73e8>作者：</font>** Zongze Wu, Nicholas Kolkin, Xianbang Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Few-step diffusion models enable efficient image generation, but their quality depends on distribution matching. On ImageNet-256, we find that pixel-space DMD supervision for few-step pixel generators converges more slowly and yields a higher best FID than latent-space supervision. We therefore introduce Latent-to-Pixel Distribution Matching Distillation (L2P-DMD), which uses a latent teacher and online latent critic to supervise a pixel student through a frozen encoder. L2P-DMD improves one-step FID by 24% and converges about 2x faster than pixel matching. At 1024 x 1024, FLUX.2 9B supervision improves a four-step AsymFLUX pixel student over pixel matching on HPSv3 and DPG-Bench. Finally, L2P-DMD transfers FLUX.3 supervision across VAEs and architectures to a 0.39B four-step DreamLite pixel U-Net, reaching 14.77 HPSv3 and 85.07 DPG-Bench, with absolute gains of 4.51 and 0.47 over the official four-step latent DreamLite Mobile.

---


### 27. [Shot-budgeted Gibbs objective function-based training for QAOA as a sampler](https://arxiv.org/abs/2611.35118)

**<font color=#1a73e8>作者：</font>** Aurélien Commans, Jér\emie Messud  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> An increasingly studied feature of the QAOA is its ability to serve as a sampler. Given a pragmatic shot budget K, the objective is to use QAOA to return with high probability at least one bitstring that improves upon a reference bitstring "to beat" obtained classically. From this perspective, the goal is not to train the QAOA output probability distribution until full concentration on the optimal bitstring(s), but to shape the distribution so that sufficient probability mass is assigned to bitstrings whose energies lie below the energy of the reference bitstring. The standard (mean energy) QAOA objective function is not the best suited for such a task as it does not place a higher "weight" on the low-energy tail of the distribution. The conditional value at risk (CVaR) and Gibbs objective functions are recognized as better-suited but depend on hyper-parameters, $\alpha$ and $\eta$ respectively, whose values can strongly influence the efficiency of the training. Fixing automatically these hyper-parameters from sound theoretical foundations represents an open question, and connecting these hyper-parameters to the given shot budget $K$ represents another one, both being crucial for QAOA as a sampler. In this article, we propose a method that resolves both problems, which is especially well suited to the Gibbs objective function (we also propose a first application to CVaR but the method is less adapted). It allows one to set $\eta$ automatically and robustly, at each optimizer call, without any prior knowledge of the problem. The method explicitly considers the given shot budget K and allows one to control the accuracy of the objective function estimator (or equivalently the effective sample size).

---


### 28. [Metric 4D Modeling for Embodied Perception](https://arxiv.org/abs/2611.35119)

**<font color=#1a73e8>作者：</font>** Di Liu, Xuweiyi Chen, Cheng Zhang 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Metric 3D geometry and motion are essential for embodied reasoning. Yet existing feedforward 4D models underuse synchronized views and calibrated cameras available to embodied systems. We introduce SCALE4D, a unified feedforward model that predicts metric 3D geometry and trajectories from single- or multiview videos, with optional camera conditioning. A shared point-query representation integrates spatiotemporal attention and cross-view fusion, while metric camera positional encoding incorporates calibrated geometry without compromising physical scale. Geometry-preserving scale augmentation encourages the model to use camera baselines for metric prediction. Beyond supervised learning, SCALE4D's flexible camera conditioning enables asymmetric self-training, where stronger camera-conditioned predictions supervise RGB-only inference on unlabeled videos. Across egocentric and robotic benchmarks, SCALE4D achieves strong metric tracking and depth without ground-truth scale alignment. We further demonstrate zero-shot generalization to larger numbers of views, with performance continuing to improve beyond the maximum of three views seen during training.

---


### 29. [Spectral Boundary Failures in Voiceless Obstruents Across Modern Neural TTS Architectures](https://arxiv.org/abs/2611.35127)

**<font color=#1a73e8>作者：</font>** Sriyugesh Bhyravajjula, Kevin Tang, Ayushi Pandey  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Prior work has shown that voiceless fricatives exhibit statistically significant acoustic-phonetic deviations from natural speech across several TTS architectures. Whether these deviations generalize across broader paradigms, vary with phonetic context, and surface in perceptual representations remains open. We evaluate voiceless fricatives and stops at CV and VC boundaries across eight TTS systems spanning four architectural classes, using acoustic-phonetic features and RASTA-PLP cepstral coefficients. Deviations are consistent across all systems, confirming the trend is not architecture-specific. CV and VC boundaries produce asymmetric profiles, indicating different boundary-handling failures at each transition direction. Both feature sets recover the same patterns, suggesting the distortions are perceptually salient. Architecture-specific signatures link distinct deviation profiles to alignment strategy and other architectural nuances.

---


### 30. [Shared Subspace Correction for Multi-Label Classification with Vision-Language Encoders](https://arxiv.org/abs/2611.35132)

**<font color=#1a73e8>作者：</font>** Jayaraman J. Thiagarajan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-label classification (MLC) with vision-language encoders scores each concept against text-derived prototypes, making an independent binary decision per concept along a discrimination axis defined by those prototypes. We show that when this zero-shot scoring struggles, the text-derived axes are directionally misaligned with the empirically optimal separating directions, yet existing methods leave this axis geometry untouched. The per-concept corrections are correlated and concentrate in a low-rank subspace that tracks label co-occurrence. We exploit this structure with Shared Subspace Correction (SSC), an evolution strategy that uses a small labeled calibration set to correct the text prototypes, letting the effective rank emerge from the data. SSC outperforms all baselines in mAP across a suite of datasets and encoders. Because the correction is shared, it also transfers zero-shot, from text descriptions alone, to novel concepts within a task and to entirely unseen diagnostic categories, which we evaluate with a new cross-task protocol in a clinical radiology case study.

---


### 31. [Hit Expansion via Localized Exploration of Synthesizable Chemical Space](https://arxiv.org/abs/2611.35133)

**<font color=#1a73e8>作者：</font>** Walter Virany, Yidong Jin, Andrew Lian 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generative models for drug discovery which directly produce synthesis routes have gained significant popularity due to their ability to constrain the search space to synthetically accessible molecules. However, existing methods have focused primarily on de novo molecular design, and rarely start the generation process from known binders. In this paper, we present HELiX: a template-based GFlowNet for localized exploration of chemical space. HELiX learns to partially decompose a given synthetic trajectory to an intermediate state, and then perform forward synthesis in a manner that preserves synthetic accessibility, leading to diverse, high-reward analog generation. Moreover, we prioritize sample efficiency by incorporating Bayesian optimization into the training procedure. We diagnose problems inherent to training GFlowNets with Bayesian optimization and introduce a greedy acquisition strategy which effectively balances between exploration and exploitation without the need for reward shaping. Finally, we show that local exploration is inherently robust to noisy oracle evaluations, a common problem in drug development when using unreliable proxies for binding affinity.

---


### 32. [PACT: Making Privacy Governance Executable at Data Interfaces](https://arxiv.org/abs/2611.35135)

**<font color=#1a73e8>作者：</font>** Sangshin Park, Nazmus Shakib Sayom, Manish Parashar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Privacy evaluations can reveal sensitive information without establishing whether an observed exposure violates an applicable governance requirement. Existing approaches often separate empirical privacy testing from the documented commitments governing data collection, release, and use. We present PACT, a provenance-aware framework that connects documented privacy governance to executable interface checks and evidence-bounded privacy evaluation. PACT represents governance statements with explicit provenance and scope, distinguishes documented requirements from evaluator assumptions, and interprets privacy observations against applicable commitments while preserving uncertainty.
We evaluate PACT across an IRB-governed sensing study, clinical-data releases, anonymized urban video, and operational research-software interfaces. A protocol-derived validator detects all eight injected violations of explicit release exclusions, with no false positives across nine checks on a clean package. Retrospective evaluations reveal substantial inferential exposure even when documented privacy mechanisms operate as specified. For example, MIMIC representations support over 97% candidate retrieval under the evaluated adversary despite independent identifier regeneration, without establishing patient identity or governance noncompliance.
We evaluate whether governance interpretations remain stable across independently reconstructed and automatically extracted evidence representations, finding substantial agreement alongside representation-dependent differences that limit claims of correctness. PACT thus connects empirical privacy measurements to auditable, evidence-bounded interpretations of documented governance requirements.

---


### 33. [Cross-Scale Latent Predictive Pretraining for Whole-Slide Images](https://arxiv.org/abs/2611.35136)

**<font color=#1a73e8>作者：</font>** Jongwoo Kim, Willmer Rafell Quiñones Robles, Bryan Wong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Whole-slide images (WSIs) contain diagnostic information across magnifications, from tissue architecture to cellular morphology. Multi-scale MIL methods often encode patches from different magnifications independently and combine their representations post hoc, so the patch representations may not fully integrate the complementary information carried by different magnifications. Using both scales also requires fine patch encoding at inference. Cross-scale self-supervised learning (SSL) offers an alternative by introducing interaction during pretraining, but direct representation matching or fine-patch reconstruction does not account for cross-scale asymmetry because fine views contain details unavailable from coarse inputs. We present Patch-JEPA, a cross-scale latent predictive pretraining framework. A frozen fine-scale target encoder produces an ordered fine-scale latent field from aligned fine patches. Separate prediction branches map coarse representations to this field and an aggregated coarse-scale target, training the coarse-scale context encoder without direct cross-scale matching or fine-patch reconstruction. Fine-scale representations are used only as pretraining targets, and the retained context encoder uses only coarse patches for coarse-only inference. Patch-JEPA is competitive with standard SSL, cross-scale SSL, and post-hoc multi-scale WSI pipelines on four pathology benchmarks. On RCC, ridge probing yields $R^2=0.450$ for aligned fine-scale latent-field prediction, compared with $0.231$ for Cross-MAE. Model-side inference cost remains close to a single-scale baseline under a fixed-bag timing protocol.

---


### 34. [Consistent Identity Association for Open-Vocabulary Counting in Videos](https://arxiv.org/abs/2611.35140)

**<font color=#1a73e8>作者：</font>** Joana Konadu Owusu, Shivanand Venkanna Sheshappanavar  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-vocabulary video object counting asks how many distinct instances of a text-specified category appear across a video. Recent approaches combine promptable detection with tracking and count the resulting identities in the video. However, occlusions, re-entry, and fragmented trajectories can cause trackers to issue new identities to objects already counted. To address this issue, we present Consistent Identity Association (CIA), a lightweight association module that decouples identity counting from tracker outputs. Whenever the underlying tracker issues new identities, CIA jointly determines whether the corresponding detections represent new objects, returning instances, or duplicates of active tracks. This consistent identity assignment reduces repeated counting. We also introduce the Video Counting Benchmark (VCB), comprising 951 videos and 1,639 queries, with instance identities for evaluating whether objects are counted once. We instantiate CIA with a frozen SAM 3 tracker and evaluate it on VCB and VideoCount. On BURST-Count, Dance-Count and GMOT-Count, CIA reduces count MAE by 60%, 63% and 13% relative to CountVid, and by 3%, 68% and 19% relative to SAM3Count, respectively. Code is available at this https URL.

---


### 35. [Static Content First, Dynamics on Top: Refining the Mean for Text-Video Retrieval](https://arxiv.org/abs/2611.35148)

**<font color=#1a73e8>作者：</font>** Toya Oyama, Rainer Lienhart, Shin'ichi Satoh  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The fastest text-video retrieval models built on CLIP turn a video clip into a single vector, which is computed offline and compared with the query vector by one dot product. The frames of a clip are highly similar, so their mean holds most of the content; changes over time are small deviations from it. Prior methods such as CLIP4Clip feed frame embeddings directly to a temporal transformer and may miss how the clip evolves, because they are dominated by their shared content. Instead, we separate the frame embeddings into their mean and the deviations, and feed only the deviations to a temporal transformer. Starting from this mean, the clip vector attends to the transformer outputs to add what it still lacks, and a null slot lets it add little or nothing when the clip is mostly static. This runs once per clip, independently of the query, so each clip stays one vector that holds both static and dynamic content. On Something-Something v2, whose queries describe actions, our method outperforms every baseline. Taking the better of its results with and without distillation, it is the best on six of ten benchmarks and within 0.8 R@1 of the best on the others. It retrieves about 1,000x faster than the heaviest models.

---


### 36. [Error Bounds and Periodic-Point Approximation in Autonomous Echo State Networks](https://arxiv.org/abs/2611.35155)

**<font color=#1a73e8>作者：</font>** Taheer Jooma Abbajee, Keegan Doig Anderson, Muaaz Bhamjee 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A reservoir computer trained only to predict one step of a dynamical system can be run autonomously by feeding its own prediction back as input. Its multistep predictions then approximate iterates of the map, although the reservoir is never trained on them. We establish explicit bounds on what these predictions inherit from the iterated map. If the reservoir has just received a periodic point of the map, its autonomous prediction one period later returns within a computable distance of that point. A global bound on the multistep prediction error depends on the Lipschitz constant of the map, a sharper local bound depends on the Jacobians along the orbit, and a residual bound shows that a periodic point of the autonomous reservoir is an approximate periodic point of the map. A Lyapunov-rate heuristic defines a practical prediction horizon. We validate the framework on the logistic map, the Hénon map, and a time-discretized Lorenz system, with 50 reservoirs per system. No proven bound is violated in 3.5 million admissible checks, whereas a negative control with reduced constants fails in 91% of its checks. The local bound remains informative for 1.8 to 3.3 times as many steps as the median global bound. For the two maps, the periodic orbits of the autonomous reservoir match every true periodic point of period at most four, with none spurious. For the Lorenz system, reservoir orbits of period 16 lie within $8 \times 10^{-4}$ of the shortest periodic orbit of the discretized flow.

---


### 37. [ForecastBench-Sim: Forecasting Simulated Worlds](https://arxiv.org/abs/2611.35160)

**<font color=#1a73e8>作者：</font>** Jaeho Lee, Nick Merrill, Fabio D Rocha 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Predicting how a complex system will evolve is among the most general tests of reasoning under uncertainty, and among the hardest to benchmark. Real-world forecasting benchmarks often resolve slowly and provide sparse evidence of accuracy in forecasting rare or counterfactual events. We introduce ForecastBench-Sim, a forecasting benchmark that asks models to forecast the outcomes of simulated worlds. We generate questions about rare events, conditional outcomes, and responses to causal interventions. Across 24 models, three simulations, and nine distinct tasks, model scores closely track general measures of model capabilities (Spearman's rho = 0.86, 95% CI [0.69, 0.93]). ForecastBench-Sim provides tasks whose question sets can be refreshed, varied in difficulty, and immediately scored. We discuss potential mechanisms to prevent saturation and avoid benchmark gaming, focusing on the automatable extensibility of our framework to new unseen questions.

---


### 38. [IDTCount: Counting Every Instance in Open Vocabulary Video Counting](https://arxiv.org/abs/2611.35164)

**<font color=#1a73e8>作者：</font>** Joana Konadu Owusu, Shivanand Venkanna Sheshappanavar  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-vocabulary video counting counts distinct objects that match a text query across a video. The core challenge is maintaining consistent object identities across scene changes to prevent double counting or merged identities. To address this, we introduce IDTCount, an identity-driven temporal counting framework that maintains and validates persistent object identities across a video. It recovers lost identities during tracking and uses evidence from completed trajectories to resolve duplicate identities and suppress spurious ones. Across five counting benchmarks spanning long-tailed scenes, dense crowds, and long videos, IDTCount outperforms CountVid and SAM3Count, reducing CountVid's counting error (MAE) by 62.5% on BURST-Count and 78.2% on TAO-Count, and SAM3Count's by 9.6% and 27.6%. Furthermore, on three video instance segmentation benchmarks, IDTCount improves identity tracking over CountVid by up to 8.8% in AssA, 55.8% in HOTA, and 78.1% in IDF1. Code is available at this https URL

---


### 39. [J3PA: A Predictive Approach to Self-Supervised 3D Representation Learning on Point Clouds](https://arxiv.org/abs/2611.35165)

**<font color=#1a73e8>作者：</font>** Pauline Nässlander, Willem Verbeke, Adam Lilja 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Learning versatile representations from unlabelled LiDAR point clouds is crucial for systems that perceive and interact with physical environments. While joint-embedding predictive architectures (JEPAs) have had great success in images and video, prior work on self-supervised learning (SSL) for point clouds has largely focused on invariance-based methods. We address positional information leakage when adapting JEPA for point clouds and introduce a sparse deformable attention layer to build a leakage-free predictor. To improve SSL at scale, we modify existing convolution-transformer hybrid encoder architectures into a pure transformer and train it on a combined corpus of outdoor point clouds. The resulting model, J3PA (Joint 3D-embedding Predictive Architecture), learns robust representations only from raw unlabeled point clouds without other modalities. Our largest model, J3PA-1B, is distilled into two variants, Large and Small with approximately 135M and 42M parameters respectively. Under linear probing, J3PA-1B markedly outperforms state of the art SSL methods and a fully supervised PTv3 across a large set of tasks and datasets, including a dataset unseen during training. We introduce a distillation procedure parametric in the voxel size to obtain models that are highly adaptable to different inference budgets and environments. Our models and training code are publicly released as LiDAR foundation models for autonomous driving. We believe our findings motivate predictive SSL as a viable path towards general foundation models for all point clouds.

---


### 40. [Learning Graph Representations via Predictive Language Supervision](https://arxiv.org/abs/2611.35168)

**<font color=#1a73e8>作者：</font>** Jongwoo Kim, Chanjae Song, Jeongwhan Choi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph-language pretraining typically relies on autoregressive token prediction or graph-text alignment. Token prediction ties supervision to a particular linguistic realization, while alignment may suppress information that is unnecessary for matching but useful for downstream graph tasks. We introduce GL-JEPA, which uses a frozen Text Encoder to define a continuous target for each description and a Predictor to reconstruct this target from graph states. Predicting the full description latent reduces dependence on surface form while encouraging graph states to capture description information that may otherwise be suppressed by alignment. For downstream adaptation, query conditioning allows the Predictor to extract task-relevant information from frozen graph representations. Compared with token prediction, GL-JEPA improves by 25.2-43.8 percentage points the rate at which two valid descriptions both outrank a negative. In a controlled diagnostic, latent prediction achieves 95.6% probe accuracy on a target-relevant factor, versus 12.7% for alignment with easy negatives. GL-JEPA also outperforms direct alignment on node-, link-, and graph-level tasks and supports query-conditioned graph question answering across nine tasks with a frozen Graph Encoder.

---


### 41. [Steering to the Point: Cross-Modal Activation Steering for Few-Shot Adaptation of Promptable Segmentation Models](https://arxiv.org/abs/2611.35179)

**<font color=#1a73e8>作者：</font>** Nuren Zhaksylyk, Philipp Christmann, Mario Fritz  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Promptable segmentation models can identify and delineate objects from text descriptions alone. However, even domain-adapted models remain vulnerable to seemingly minor distribution shifts (e.g., different imaging protocols or target structures). We first investigate segmentation errors under such distribution shifts and find that they are often subtle, arising from calibration errors or slight misinterpretations of text prompts. Our analysis shows that, in many cases, a single click is sufficient to correct these errors, demonstrating how cross-modal guidance can overcome limitations of text-only prompting. Based on these observations, we introduce Cross-Modal Activation Steering (CMAS) for few-shot adaptation of promptable segmentation models. Rather than introducing the cost and burden of additional expert clicks at inference time, we derive cross-modal steering vectors from activation differences induced by adding a click to the text prompt. The inference itself remains text-only, and applies the derived steering vectors to the model's activations. With only five annotated images, CMAS improves performance by up to 27.1 Dice points across six datasets compared to text-only inference. We demonstrate that cross-modal steering generalizes across datasets and models, supports bidirectional transfer between text and point prompts, and enables test-time adaptation. Together, these results establish cross-modal steering as a general paradigm for adapting promptable segmentation models without parameter updates.

---


### 42. [DhakaSense: A Multimodal Driving Dataset and Benchmark for Dense, Heterogeneous Traffic in Dhaka](https://arxiv.org/abs/2611.35184)

**<font color=#1a73e8>作者：</font>** Mollah Md Saif, Hironmoy Roy Rudra, Zamiul Rashid 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most autonomous driving systems are developed and evaluated on data from structured roads where traffic keeps to marked lanes. South Asia holds around 25.4% of the world's population, and its urban traffic often mixes cars, buses, CNG auto-rickshaws, cycle rickshaws, motorcycles and pedestrians on dense, heterogeneous and frequently unmarked roads. Perception and planning for such traffic can only be trained and tested on 3D data that records where every road user is and how it moves. There are comparatively few 3D driving datasets that capture this type of traffic and the interactions that occur within it. We present DhakaSense, a multimodal driving dataset and benchmark collected in Dhaka, Bangladesh, covering 14 h 35 min of driving across 175 scenes from afternoon into dusk. A low-cost sensor rig combines a Livox Mid-360 LiDAR, stereo depth cameras, six RGB cameras and post-processed GNSS/INS ego pose. The released sequences include 3D bounding boxes, per-point labels and instance identities across an 8-class taxonomy, with CNG auto-rickshaws and cycle rickshaws represented as distinct categories. The data are annotated by a semiautomatic pipeline that combines a COCO detector, a regionally fine-tuned detector and foundation-model segmentation lifted into the LiDAR point cloud. The benchmark covers 3D detection, point segmentation, odometry, localization, depth and occupancy, with every result reported per traffic-density level. In the initial baselines, detection accuracy varies with the distribution of keyframes across traffic conditions, while LiDAR odometry maintains metre-level error over kilometre-scale sequences. The dataset, collection rig, annotation pipeline and evaluation protocol are released to support further study of autonomous driving in South Asian urban environments.

---


### 43. [What Is in a WER? Reproducible Evaluation of Whisper for Sudanese Arabic](https://arxiv.org/abs/2611.35185)

**<font color=#1a73e8>作者：</font>** Saifuddin Ahmed Abdelgadir Hamed  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Published word error rates (WER) for dialectal Arabic speech recognition are hard to compare, because text normalisation, decoding settings and data splits often go unreported. For practitioners who choose a model for real users, this matters. We re-evaluate Whisper on Sudanese Arabic with a fully specified protocol. (1) An independent run of a public fine-tuned checkpoint reproduces its reported score (67.38 vs. 67.7 WER). (2) Arabic orthographic normalisation (alef, ya, ta marbuta and the conjunction wa) lowers cross-corpus WER by 10.8-12.7 points for models fine-tuned on the open Sudanese corpus, against 4.9-7.1 points for zero-shot models. Much of the apparent cross-corpus error is spelling convention, not recognition. (3) Zero-shot Whisper large-v3 matches the fine-tuned small model on WER, though not on CER. (4) On a new speaker-disjoint split, LoRA adaptation helps unseen speakers of the same corpus but brings no significant gain on a second Sudanese test set. (5) A widely used mirror of the corpus pairs audio with the wrong transcripts: only 85 of 3,547 rows are aligned. We release the split, the normaliser, the scoring code and an alignment checker, and we turn these findings into an evaluation checklist for low-resource dialect ASR.

---


### 44. [GSETS: Gaussian Smoothed Efficient Transition Sampling for Data-Driven Digital Twin Models](https://arxiv.org/abs/2611.35186)

**<font color=#1a73e8>作者：</font>** Ahmad Al-Khateeb, Naheel Kamal, Eman Hammad 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Data-driven models and digital twins are fundamentally limited by the quality of their training data, and acquisition cost often constrains how much can be collected. Conventional one-shot methods such as uniform grid and random sampling determine where samples are placed in the operating space, but not the order in which they are visited, leaving the step transitions that dictate transient behavior unoptimized. Adaptive sampling partially addresses this, but only through a closed loop that retrains the surrogate at every step, which is impractical when data acquisition and training are structurally decoupled. This paper introduces Gaussian-Smoothed Efficient Transition Sampling (GSETS), a one-shot trajectory generation framework that maximizes transition diversity and information density per sample. Base GSETS performs a memory-augmented random walk over a discretized state space, tracking prior exploration in a global visitation heatmap updated by Gaussian penalties and selecting successive targets via a temperature-controlled Softmax. Hierarchical GSETS extends this from node-level to edge-level penalization using a 4D transition tensor and a dual-kernel update, steering neighboring states away from paths parallel to recently explored vectors. The framework is evaluated by training a DNN surrogate with multi-scale time-window features on parallel-connected, dual power-sharing T-type rectifiers. Hierarchical GSETS reduces DC-link voltage tracking RMSE by 21% relative to random sampling under an identical budget, and 350 GSETS samples outperform grid and random baselines allocated nearly three times the data (N = 1000).

---


### 45. [LADA: Reverse Engineering Registers through Layout and Dataflow Analysis](https://arxiv.org/abs/2611.35191)

**<font color=#1a73e8>作者：</font>** Kevin Xu, Samuel Pagliarini  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Register reverse engineering (RE) aims to reconstruct register groupings from individual flip-flops (FFs) in a gate-level netlist, providing valuable structural information for hardware security. Existing register RE techniques mainly utilize netlist features to build their heuristics while disregarding physical cell locality data. We propose LaDA, a register RE technique that integrates dataflow analysis with cell locality information to improve the quality of the register grouping. LaDA introduces a processing filter that rejects merge and split operations, based on cell proximity, followed by a postprocessing method that combines netlist properties, including predecessor-successor relationships and control signals, with cell coordinate-based features. Our work is the first technique to consider cell coordinates for ASIC register RE. LaDA achieves an average normalized mutual information score (NMI) of 0.95, a 10.8% improvement over best known results from DANA, a well-established register RE method in the literature.

---


### 46. [An Edge-Computing Reference Architecture for Real-Time Structural Health Monitoring: Design and Validation on Three In-Service Bridges](https://arxiv.org/abs/2611.35202)

**<font color=#1a73e8>作者：</font>** Peidong Yan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Structural health monitoring of bridge inventories is limited less by sensors or detection algorithms than by the computing architecture that turns continuous vibration streams into operational information. Centralized designs stream raw waveforms to a server, add tens of seconds of delay, scale poorly in cost, and stop working during the network disruptions that accompany the events they are meant to observe. This paper presents a reference architecture that moves anomaly detection to an edge node at the structure and transmits only compact health summaries and anomaly events. The edge tier combines a structure-specific spectrogram front end with a reconstruction-error detector trained on reference-condition windows only and a threshold calibrated per structure. The design is validated on openly licensed data from three in-service bridges of three structural forms: a steel bowstring railway bridge with a documented connection deficiency and retrofit (KW51, Leuven), a riveted steel bascule railway bridge with a verified fracture (Vanersborg, Sweden), and a prestressed concrete box-girder viaduct in normal operation across a 7-26 C temperature range (Chillon, Switzerland). The deployed detector, principal component analysis of the spectrogram, separates the pre- and post-retrofit condition of KW51 with AUC 0.925 at 98.89% specificity, holds 99.44% specificity on Chillon through the temperature range, and does not separate the pre- and post-fracture openings of Vanersborg (AUC 0.620), bounding what a generic spectrogram detector sees of a local fracture. A 34.3M-parameter masked-autoencoding Vision Transformer under the same protocol reaches AUC 0.905 on KW51 and does not exceed the linear detector. In a 4-vCPU, 4 GB container emulating the edge node, the pipeline decides in 59.0 ms mean (284.1 ms for the Transformer). Every number is regenerated from public data by the released code.

---


### 47. [Strike a POSE: Auditing and Undoing Gender Depiction Bias in Text-to-Image Generation](https://arxiv.org/abs/2611.35210)

**<font color=#1a73e8>作者：</font>** Rajatsubhra Chakraborty, Ritabrata Chakraborty, Xujun Che 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Gender bias in text-to-image (T2I) models is usually measured by counting how many men and women they draw. Yet when a user asks for a woman firefighter, the model draws one, and there is nothing left to count. What remains is depiction bias, as men are drawn doing the job while women are drawn posing for the camera. We introduce POSE, an open-vocabulary audit of how a specified person is shown. Across various occupations and T2I models, we observe depiction biases consistently. We find that the layout carrying this bias is committed in the first steps of sampling, and that a gender followed in those steps tends to stick. Building on this, we propose Early Attribute Marginalization (EAM), a training-free sampler that follows the average of the man and woman predictions during the early steps and then the user's prompt. EAM reduces the structural depiction gap by 79-97% while keeping the requested gender in at least 95% of images. More broadly, the order in which diffusion models build an image lets us keep what the user asks for while removing what the stereotype adds.

---


### 48. [Counterfactual Debugging the World Model Transfer Gap](https://arxiv.org/abs/2611.35226)

**<font color=#1a73e8>作者：</font>** Mingxuan Li, Kai-Zhan Lee, Michael Dennis 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Policies achieving strong performance in simulators or learned world models can fail when deployed into the real environment. While there must be environmental differences that account for these failures, not all differences are equally responsible. A benign error of irrelevant visual details may co-exist with a failure to predict a single critical transition causing an inevitable catastrophic failure. In this paper, we introduce counterfactual debugging as an approach for world model transfer gap attribution to identify the time steps whose transition or reward errors are causally responsible for a performance degradation exhibited in a real trajectory, rather than only visually or statistically different. We develop a scalable algorithm for computing these attributions that exploits the sparsity of causal errors by recursively divide-and-conquer, significantly reducing computational costs, achieving an exponential speedup while maintaining a high attribution quality. Experiments across distinct environments with various common world model failures (observation corruption, reward misprediction, and physics violations) demonstrate that counterfactual debugging correctly identifies the errors that cause the transfer gap, providing principled, actionable insights for continual learning in world models.
Project Page: this http URL

---


### 49. [Post-Hoc Critic Comparison and Adaptive Routing via Split-Point Analysis for Offline Reinforcement Learning](https://arxiv.org/abs/2611.35248)

**<font color=#1a73e8>作者：</font>** Zhizhong Zhao, Ke Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Critics are central to policy extraction in offline reinforcement learning, especially in IQL-style methods, whose performance is sensitive to the implicit maximization behavior induced by the critic. In this work, we investigate the post-hoc diagnosis of a bank of pretrained critics. Building on the generalized IQL perspective that policy extraction is governed by the critic-induced advantage field, we introduce split-point analysis (SPA) to characterize critic residual structures in terms of selectivity and structural credibility. Using a lightweight neural module built on top of each critic, SPA provides diagnostic signals for critic comparison, ranking, and adaptive state-dependent routing. We further develop a multi-critic aggregation strategy based on this proxy, which integrates seamlessly with existing IQL-style pipelines. Experiments across diverse offline RL tasks show that the proposed proxy provides an effective critic-comparison signal and the aggregation improves downstream policy performance for IQL-style instantiations under a unified protocol.

---


### 50. [Synthetic Longitudinal Case Notes for Human Services: A Free-Text Corpus and Utility-Centered Evaluation](https://arxiv.org/abs/2611.35249)

**<font color=#1a73e8>作者：</font>** Hender Lin, Whitney Nelson, Junyi Jessy Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Longitudinal human service case notes---progress records written after each client contact---accumulate needs, decisions, and trajectory over months or years, supporting trajectory reasoning, primary-need identification, and handoff summarization. Even after removing Personally Identifiable Information (PII), the longitudinal combination of events, services, and timing creates privacy risks that make such data hard to share. No free-text longitudinal human service case notes are public; closest precedents release tabular client records or single-encounter clinical notes. We release, to our knowledge, the first free-text synthetic longitudinal case note corpus for human services---3,137 notes across 87 synthetic clients---from a four-stage structured-first pipeline that learns distributions over a private case-management corpus and decouples sampling from generation behind an explicit, audited privacy boundary. A six-part utility evaluation (Parts A--F), a privacy sketch (Part G), and a caseworker pilot (N=8) support bounded utility for training, review, and benchmarking. A primary-need classifier trained on the synthetic corpus reaches 83% of the upper-bound macro-F1 on held-out real notes, vs. 51% for a direct-prompt baseline.

---


> [!TIP]
> 当前位于：**1-50**（第 1/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-485](./part-10.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
