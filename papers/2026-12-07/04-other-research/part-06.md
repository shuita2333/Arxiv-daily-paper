# 📦 其他研究 | 2026年12月07日

> 本类共 **323** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**251-300**（第 6/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-323](./part-07.md)

---

### 251. [Plato: A Conversational Multimodal Chatbot for Real-World Meal Logging and Nutrition Analysis](https://arxiv.org/abs/2612.05792)

**<font color=#1a73e8>作者：</font>** Shreyoshi Ghosh, Brayden Abo, Samantha Kleinberg  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Accurately recording dietary intake is vital for consumer health and nutritional epidemiology. Studies often use surveys or recalls to track dietary intake, but image-based logs are popular among consumers due to their low user burden. However, food photos have a fundamental limitation that has not been addressed: many nutritionally important details are not visible in images, such as sweeteners added to coffee, ingredients blended into smoothies, or customizations like gluten-free bread. To address this, we introduce Plato, an interactive multimodal meal-logging chatbot that leverages follow-up questions to clarify items (e.g., type of cheese), identify additions (e.g., sweetener), and describe hidden ingredients (e.g., condiments). Plato's conversational approach overcomes the key limitation of image-based dietary logs, and the system outputs item names and codes, quantities, energy, and macronutrients plus confidence for each output. We evaluated Plato on a large real-world dataset with 12,115 meal images and 2,102 unique items. Follow-up questions improved recognition of items (increasing F1 from 0.86 to 0.98), estimates of nutrients (decreasing mean absolute error for energy from 132 to 121 kcal), and mapping of items to food codes (decreasing distance from 3.32 to 1.99). Conversational meal logs can enable scalable yet low-burden dietary tracking that could advance nutritional epidemiology.

---


### 252. [Ego Hands' Last Exam](https://arxiv.org/abs/2612.05796)

**<font color=#1a73e8>作者：</font>** Hui En Pang, Fangzhou Hong, Hanfei Zhao 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Hand pose annotations are increasingly generated at scale for egocentric video datasets, yet their quality remains difficult to compare. Whole-video averages can obscure failures in challenging moments, while evaluations using ground-truth hand boxes bypass detection errors. We introduce Ego Hands' Last Exam (EHLE), a benchmark of 3,600 five-second stereo clips spanning 13 hard conditions, with clean and randomly sampled clips for comparison. Reference labels are established through human review and correction of model proposals in both views, with adjudication of disputed left-view hand labels. We evaluate eight hand-detector configurations from seven detector families and nine full annotation pipelines on wearer-hand detection, ownership, left/right assignment and temporal consistency. Finding the correct hands remains a bottleneck for reliable hand estimation. Across the evaluated systems, high detection recall does not ensure correct wearer identification, left/right assignment or temporal continuity. Evaluation by hard condition reveals these distinct failures, which aggregate detection scores alone can obscure. In a blind human study of 600 clips from Lightwheel, GenRobot and Xperience-10M, RopediaXHand-Stereo receives the highest mean annotation-quality rating on all three sources, ahead of Perceptron, EgoHand and the released labels. We release the benchmark, reference annotations, evaluation code, and standardized protocol to support reproducible comparison of current and future systems.

---


### 253. [Probabilistic Transformers for Generative Models](https://arxiv.org/abs/2612.05810)

**<font color=#1a73e8>作者：</font>** Hyunsoo Lee, Jihwan Kim, Sanghyeok Chu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Transformers process information through deterministic token representations, leaving their associated uncertainty implicit. We introduce Probabilistic Transformers (ProbFormer), which explicitly represent and propagate token-level uncertainty without additional training. Each probabilistic token is modeled as a Gaussian centered at its original deterministic representation, with variance characterizing its uncertainty. We then analytically propagate this uncertainty through pretrained Transformer blocks as an auxiliary state while preserving the original deterministic operations. In visual generation, this propagated uncertainty enables fine-grained control across three tasks: image refinement, video refinement, and image diversification. Empirically, we observe that high-uncertainty regions closely align with visible artifacts, suggesting that token-level uncertainty faithfully captures localized instability. ProbFormer consistently outperforms state-of-the-art baselines across diverse benchmarks, confirming that its propagated uncertainty provides informative signals beyond deterministic features.

---


### 254. [KeyLoc: Keypoints, Not Gaussians, as Landmarks for Visual Relocalization](https://arxiv.org/abs/2612.05821)

**<font color=#1a73e8>作者：</font>** Wenlei Yang, Alessio Mazzucchelli, Elisa Ricci 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual relocalization methods based on 3D Gaussian Splatting have recently gained attention, achieving promising results. State-of-the-art methods typically adopt a coarse-to-fine pipeline, where the coarse stage initializes the camera pose by matching query keypoints to Gaussian landmarks. Since refinement can hardly recover from poor initialization, this stage is critical. However, our in-depth investigation identifies three limitations of Gaussian landmarks. First, placement: Gaussian centers may not coincide with the 3D points observed by image keypoints, introducing spatial offsets. Second, descriptors: aggregating features across multiple views with inconsistent appearances can reduce landmark discriminability. Third, coverage: fixed landmark budgets and scoring criteria may exclude useful keypoints. To address these limitations, we introduce KeyLoc, a coarse-only framework that constructs landmarks directly from training-view keypoints rather than Gaussian centers. At query time, it estimates camera poses through keypoint--landmark matching, without map rendering. Experiments on four datasets show that KeyLoc alone rivals or outperforms full coarse-to-fine pipelines while achieving the lowest inference time.

---


### 255. [Fewer Messages or Coarser Messages? An Equal-Bit Comparison Between Recurrent Modules](https://arxiv.org/abs/2612.05825)

**<font color=#1a73e8>作者：</font>** Xuanyu Yang, Tong Guo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When a network is split into modules, the link between them can cost more than the computation inside them. We study how a message between two recurrent modules should be sent under a fixed bit budget. In two-module networks trained on a working-memory task, one module, the sender, passes its output to the other, the receiver, on every frame. We compare three ways of spending one sixteenth of the full-precision payload: every frame at 2 bits; every other frame at 4 bits, at times fixed in advance; and 4-bit messages sent only when the quantized message has changed by more than a threshold. Predictions and decision rules were time-stamped before any of these conditions was run on the 530 evaluation models. With the best threshold per model, sending on change at 4 bits was more accurate than uniform 2 bits in 372 of the 375 models in which both reached the budget, and more accurate than fixed-time 4-bit sending in 368 of 375, so the gain is not explained by keeping 4 bits. The cost of a low-precision link depended on the division of labor: under uniform 2 bits, networks whose answer depends on the receiver lost far more accuracy than networks whose answer depends on the sender, in all three architectures. Three limits are reported. The scheme did not reach the budget in 155 models, mostly LSTMs, so 345 of the 375 comparable models are GRUs. In a post hoc analysis with one threshold per group fixed in advance, 203 of the 368 GRUs kept the budget and all 203 beat both comparators (medians 37.0 and 59.6 points); over all 530 models the scheme beat uniform 2 bits in 206, with no advantage in FBK-LSTMs and no comparable LSTM. And an earlier registered idea, that transmission times are set by task events and not by signal change, was not supported. Sending on change is not new; the contributions are the equal-bit comparisons, the link to the division of labor, and the registered tests.

---


### 256. [Beyond Similarity: Rethinking Temporal Modeling for AI-Generated Video Detection](https://arxiv.org/abs/2612.05826)

**<font color=#1a73e8>作者：</font>** Wei Shang, Zhiyuan Li, Jincheng Huang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> As video generation models produce increasingly realistic frames, temporal relationships provide important forensic evidence beyond individual-frame appearance. Existing temporal detectors primarily characterize feature variations and similarities across frames, overlooking an important distinction: a strong visual match does not necessarily establish distinctive or self-consistent correspondence. We reveal a counterintuitive phenomenon: generated videos often exhibit higher local matching similarities than real videos, yet their matching probabilities are more diffuse and their bidirectional correspondence is less consistent. These differences persist even at comparable matching similarities, suggesting that the structure of visual correspondence provides forensic evidence beyond matching strength alone. Motivated by this insight, we propose Visual Token Cycle (VTC), a lightweight framework that models bidirectional probabilistic correspondence between learnable visual tokens. Rather than reducing correspondence to matching similarity, VTC jointly characterizes four complementary aspects: bidirectional consistency through round-trip return, matching ambiguity through transport entropy, matching strength through match similarity, and relative spatial displacement through motion residual. These properties are aggregated across multiple temporal strides to capture correspondence dynamics at different temporal scales. We further introduce GenVideo-SN, a shot-consistent, native-frame-rate evaluation protocol that mitigates sampling-related shortcuts. Extensive experiments demonstrate that VTC achieves mean AUROCs of 94.46%, 94.37%, and 95.27% on GenVideo-SN, AI-Artist, and degraded videos, respectively, outperforming the strongest competing methods by 4.93, 1.84, and 6.48 percentage points with only 1.007M parameters and 0.487 GFLOPs per video.

---


### 257. [Flow Neural Processes: Efficient Probabilistic Inference via Amortized Probability Flows](https://arxiv.org/abs/2612.05828)

**<font color=#1a73e8>作者：</font>** Azmi Haider, Hussen Abu Hamad, Dan Rosenbaum  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural Processes (NPs) provide a flexible framework for learning distributions over functions from sparse observations. Existing approaches often face a tradeoff between expressive uncertainty modeling and efficient inference. We address this challenge with a unified flow-based framework for Neural Processes. First, we introduce Flow Neural Processes (FlowNP), which formulates conditional function generation through flow matching and learns conditional probability flows over arbitrary context and target sets. FlowNP enables coherent posterior sampling and likelihood estimation while achieving state-of-the-art performance across standard NP benchmarks. However, sample generation requires iterative ODE integration, resulting in increased inference costs. To address this limitation, we introduce Direct Flow Neural Processes (D-FlowNP), a step-amortized extension that learns large integration steps through self-consistency objectives, enabling accurate posterior sampling with substantially fewer function evaluations. We evaluate the proposed framework on synthetic Gaussian processes, image completion, weather forecasting, Navier-Stokes simulations, and black hole imaging. Across domains, FlowNP improves predictive performance and uncertainty modeling, while D-FlowNP preserves sample quality under aggressive reductions in inference cost, enabling efficient one-step and few-step generation. Together, these results establish flow matching as an effective foundation for Neural Processes and demonstrate that inference-step amortization substantially improves their practical applicability.

---


### 258. [HyFi-Flow: Dependency-Preserving Latent Generation for Hybrid Financial Data Synthesis](https://arxiv.org/abs/2612.05829)

**<font color=#1a73e8>作者：</font>** Yayun Xu, Yongqing Zheng, Chunyan Miao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Modeling personal financial risk often relies on both customer profile and temporal financial records, which together constitute hybrid financial data. Though highly valuable, access to such data is often restricted by privacy regulations and institutional data silos, creating a paramount need for high-fidelity synthetic financial data generation. A key challenge of such data generation lies in preserving the structural dependencies between customer profile attributes and temporal financial records, which most existing generative paradigms do not explicitly model. To address this challenge, we propose HyFi-Flow, an end-to-end model for dependency-preserving latent generation of hybrid financial data. HyFi-Flow leverages a gated dependency-aware attention mechanism and latent flow matching to learn dependency-aware latent representations and generate synthetic samples while preserving structural dependencies between customer profile attributes and temporal financial records. This work provides a new perspective on hybrid financial data synthesis by explicitly treating dependency preservation as a central objective rather than an implicit consequence of generation. Extensive experiments on two large-scale public datasets (Home Credit and Fannie Mae) and a real-world proprietary financial dataset show that HyFi-Flow delivers the strongest overall performance among competitive baselines, attaining the most top-two rankings across distributional fidelity, temporal consistency, structural dependency preservation, and downstream predictive utility. Ablation studies further demonstrate the effectiveness of the proposed design and the contribution of individual components.

---


### 259. [Prediction-to-Pathway Tracing: Explainable Pan-Cancer Classification and Biological Interpretation of Transcriptomic Profiles](https://arxiv.org/abs/2612.05830)

**<font color=#1a73e8>作者：</font>** Keniel Peart, Joanna Grundy  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Gene-level attribution is widely used to interpret transcriptomic cancer classifiers, yet the biological relevance of attribution-derived gene sets is difficult to separate from the effects of expression abundance. We present Prediction-to-Pathway Tracing, a framework that evaluates gene-level explanations through functional enrichment, expression-based comparisons, model randomisation and feature perturbation. A convolution-and-attention classifier trained on all 60,660 annotated gene features of TCGA RNA-seq profiles reaches 93.1% test accuracy over 33 tumour types. Gradient x input recovers established tissue-of-origin markers such as KLK3, ALB, TG and SFTPB and gives 54 associations with MSigDB perturbation signatures at FDR < 0.05, compared with a mean of 14.9 for expression-matched random gene sets; plain saliency gives none. Mean-expression rankings and attributions of untrained networks, however, also yield significant, type-specific and tissue-concordant associations above the same null. Feature perturbation distinguishes the trained attribution rankings from these controls: replacing the ten highest-ranked genes per tumour type lowers the classification margin by 28.6 and 29.3 logits for gradient x input and integrated gradients, against 19.9 for an untrained network, 17.1 for mean expression and less than 1 for saliency and expression-matched random genes. Marker sets show limited agreement across model configurations and random initialisations (mean Jaccard indices 0.20 and 0.23). Functional enrichment alone is therefore insufficient to establish that an explanation reflects the classifier; biological interpretation should combine expression-aware controls with direct tests of model dependence, and the recovered signatures predominantly reflect tissue identity rather than malignancy-specific processes.

---


### 260. [Using Decision Trees and Neural Networks to assess risk factors towards mediation of IP-related disputes](https://arxiv.org/abs/2612.05852)

**<font color=#1a73e8>作者：</font>** Spyridon Spyratos, Anton Petrov, Tamar Aanen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The use of alternative dispute resolution (ADR) methods for amicable settlement of disputes related to intellectual property can result in substantial benefits for both Intellectual Property (IP) offices and businesses. Such benefits include speedy conflict resolution, lower cost for businesses, and protection of business relationships, among others. In this study we present an algorithm for assessing the risk of conflict in an ADR process, to help identify which Trademark disputes will require more effort and resources to ensure success in an ADR process. To estimate the risk of conflict of a mediation process, the proposed algorithm analyses factors such as the degree of textual similarity between trademark denominations, image similarity of figurative elements, and similarity of goods and services descriptions. For all three variables, there was a low risk of conflict within a specific range of similarity percentages which indicated that the two trademarks share a degree of similarity yet are not identical. These results suggests that parties might be more oriented to mediation when the outcome of a dispute is uncertain for both parties. Leveraging historical data, the algorithm has shown the potential to identify mediation cases with a low risk of conflict with 81% accuracy and conciliation cases with a low risk of conflict with 93% accuracy. Our study's limitations include the omission of corporate metrics like organizational scale and industry classification, geographic and market context variables, as well as historical behavioural indicators of the disputing parties' , all of which could yield deeper insights into mediation outcomes.

---


### 261. [The Erasure Index: Your Model Still Remembers What It Unlearned](https://arxiv.org/abs/2612.05870)

**<font color=#1a73e8>作者：</font>** Anna Borisiuk, Andrey Savchenko, Alexander Panchenko 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Unlearning benchmarks check whether a model stops producing target facts, which cannot separate removed from hidden knowledge. We show that the cost of relearning can tell them apart. The Erasure Index (EI) divides the steps to relearn forgotten facts by the steps the model needed before unlearning to learn invented facts. We audit three model families (4B to 8B), six methods and three factual question-answering benchmarks, after fine-tuning each model to answer the forget and retain facts. Where this can be settled, facts are hidden, not removed. On TOFU, checkpoints that forget cleanly relearn facts in 16-31% of the steps a model trained without them needs. Training on half the forgotten facts restores some of the other half, and repeating the question lifts one checkpoint's forget recall from 0.08 to 0.78. Of the 24 configurations that forget cleanly at every seed, 15 relearn faster than a small invented set is learned, at all seeds. The others relearn more slowly at some or all seeds, but none shows removal: their cost comes with factors such as instability under data shuffling or a diverging optimizer. On RWKU, all four single-seed results that look like erasure come with broken generation, so high relearning cost alone does not show erasure.

---


### 262. [XBOM-based Cross-Layer Context Discovery for Cloud Continuum Security](https://arxiv.org/abs/2612.05880)

**<font color=#1a73e8>作者：</font>** Daniele Canavese, Matteo Repetto  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Security orchestration in the cloud continuum requires a current, machine-processable view of resources and their dependencies. Open Command and Control (OpenC2) standardizes commands sent to cyber-defense functions, but it does not define a general mechanism for discovering the heterogeneous context in which those functions operate. This paper presents XBOM-OpenC2, an actuator profile that returns an eXtended Bill of Materials (XBOM) of a network as a fully compatible CycloneDX document. Its implementation separates environment-specific collectors from format-independent orchestration and from CycloneDX serialization. We evaluated our implementation with 120 passing unit tests and validated its efficiency on a variety of (emulated and virtualized) scenarios, including IoT devices, Linux hosts, 5G, Kubernetes, and OpenStack networks. The results demonstrate the feasibility of standards-based cross-layer context discovery while identifying scalability, cross-domain identity reconciliation, freshness, and multi-format fidelity as areas requiring further investigation.

---


### 263. [What Does My Plan Change? Learning Plan-Conditioned Agent Responses from Matched Interventions](https://arxiv.org/abs/2612.05887)

**<font color=#1a73e8>作者：</font>** Changjie Liu, Zhuolin Liu, Haobo Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interactive planners query motion predictors with candidate ego plans, yet these predictors are trained on driving logs in which each state is observed under a single ego plan. We show in simulation that, at a fixed training budget, such supervision leaves a plan-conditioned forecaster nearly blind to the plan. On held-out CARLA scenes, a pretrained forecaster with a plan pathway recovers at most 14% of the agents' response to an alternative plan, even when it is trained on the futures realized under both plans with the same budget as our model. We obtain the missing supervision through matched interventions, which execute two plans from the same simulator state. Each plan is executed twice so that spontaneous switches in the simulated traffic are not mistaken for responses. On these pairs, we train Action-Agent Relational Injection (AARI), a small module through which a frozen Motion Transformer (MTR) attends to the ego plan. We supervise the difference between the two forecasts both in the predicted distribution and in each candidate trajectory. Compared with a control trained on the same executions and budget but without the paired losses, AARI reduces the response error by 42-56% in unseen towns and recovers 43-58% of the response. Single-plan rollouts with random plans and 2.5 times as many executions recover 35%, and a rule based on the Intelligent Driver Model (IDM) recovers 33%. The benefit carries over to unseen plans and to matched interventions on nuPlan logs with IDM agents.

---


### 264. [X-Net: Generative Dense Correspondences for Ambiguity-Aware 6D Object Pose Distributions](https://arxiv.org/abs/2612.05910)

**<font color=#1a73e8>作者：</font>** Sebastian Jung, Yasin Kirschstein, Maximilian Ulmer 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Estimating 6D object poses from a single RGB image is inherently ambiguous under geometric symmetry, partial occlusion, or unobservable features. While state-of-the-art pose estimators deliver high precision on standard benchmarks, they predict a single hypothesis, rely on explicit symmetry annotations during training, and commit to one pose when key features are unobservable. Conversely, multi-modal distribution models offer high recall but suffer from low precision. We present X-Net, a generative network for model-based 6D pose estimation from RGB images that bridges this gap. Rather than modeling each pixel's correspondences independently or operating directly in SE(3), X-Net learns a joint distribution over complete dense surface-coordinate maps and object masks. Each sample, a correspondence hypothesis over all pixels, is mapped to a pose via Perspective-n-Point (PnP), allowing repeated sampling to naturally recover the underlying pose distribution without explicit symmetry supervision during training. On BOP-Distrib's per-image ground truth for T-LESS, X-Net's single-pose variant ranks first among RGB methods, and its sample set reaches higher precision than other distribution methods while maintaining competitive recall. Across the seven BOP-core datasets, X-Net achieves the best mean Average Recall (AR) among PBR-trained RGB methods, with and without depth refinement. Project page: this https URL

---


### 265. [SLAM3R-V2: Globally Consistent Dense SLAM from Monocular RGB Videos](https://arxiv.org/abs/2612.05911)

**<font color=#1a73e8>作者：</font>** Yuzheng Liu, Siyan Dong, Jincheng Han 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While feed-forward dense SLAM systems excel at local reconstruction, they can suffer from accumulated drift over extended trajectories due to the lack of global loop closure. To address this, we introduce SLAM3R-V2, an upgraded version of SLAM3R that achieves globally consistent dense SLAM from monocular RGB videos in a purely feed-forward manner. Our core contribution is a Global-to-Closure (G2C) module, which corrects potential drift upon revisiting through a hierarchical refinement mechanism that balances global geometric consistency with computational efficiency. Alongside G2C, SLAM3R-V2 incorporates minimal yet necessary upgrades to SLAM3R's Image-to-Points (I2P) and Local-to-World (L2W) modules to support fast anchor initialization as well as online tracking and mapping. Implemented on a unified transformer backbone with module-specific adaptations, the entire pipeline seamlessly couples local reconstruction with global refinement. Experiments across diverse datasets show that SLAM3R-V2 outperforms existing dense SLAM methods in both camera tracking accuracy and scene reconstruction quality. Code: this https URL.

---


### 266. [The Price of Decoupling Recommendation and Exploration in Hybrid Policy Identification](https://arxiv.org/abs/2612.05912)

**<font color=#1a73e8>作者：</font>** Kaixiang Wang, Zhaojiacheng Zhou, Junjie Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In fixed-confidence ($\delta$) $\epsilon$-optimal policy identification, selecting a recommendation endogenously determines which alternatives must be refuted. Given $n$ free offline trajectories, standard two-stage methods commit to an offline-favored policy before online certification. Near the certification boundary $n = \lfloor L/I + \kappa\sqrt{L} \rfloor$ ($L = \log(1/\delta)$, offline rate $I$), where stochastic log-likelihood deficits dominate, we establish the exact $\sqrt{L}$-scale online episode complexity for horizon-$H$ partially covered tabular MDPs over the randomized Markov policy simplex. Through covered-face transport, zero-cost policy shifts reallocate historical evidence across failure branches, and residual-direction duality characterizes the optimal joint limit $c_J$. Preserving asymptotic offline-score optimality (\textsc{AF}) incurs a universal \emph{price of decoupling} $1 \le c_{\mathrm{AF}}/c_J \le \bar{d}/I \le H\log(1/p_{\min})/I$ (for minimum transition probability $p_{\min}$), which simplifies to $d_*/d_{\mathrm{bal}}$ under a single residual direction. We prove this ceiling is independently sharp in $\Theta(1/I)$ and $\Theta(H)$, and design parameter-free \textsc{AS-U-MIR} algorithms that match the optimal limits. Across $55{,}500$ certified trajectories, experiments confirm theoretical convergence and uncover a negative-transfer paradox: partial offline data inflates decoupled costs over $10\times$, while joint learning improves monotonically.

---


### 267. [Beyond Eigenfunctions: Divergence Principal Functions for Representation Learning](https://arxiv.org/abs/2612.05914)

**<font color=#1a73e8>作者：</font>** Ritabrata Ray, Sahil Dharod, Burak Varıcı 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent work has shown that contrastive representation learning can often be understood as estimating a positive-pair, PMI-like affinity, whose spectral factorization yields useful eigenfunction representations. This paper asks what happens beyond squared-error spectral geometry. Modern representation learning objectives are rarely pure $\ell_2$ kernel approximation objectives: they use conditional KL, InfoNCE, JS/NCE, Brier, Hellinger, least-squares ratio fitting, and other statistical discrepancies. We show that these discrepancies do not just provide alternative estimators of the same affinity; they induce different local geometries for the extraction of low-rank representations. To formalize this, we introduce divergence principal functions, a loss-consistent generalization of eigenfunctions. Eigenfunctions are recovered as the special case corresponding to squared-error geometry. For smooth discrepancies, we show that divergence principal functions locally solve a weighted spectral approximation problem, with weights given by the curvature of the divergence at the target affinity. This provides a loss-consistent bridge from positive-pair learning objectives to representation geometry and clarifies when spectral representations are appropriate and when they are mismatched to the training objective.

---


### 268. [Similarity-covariant SimGaussDerResNets for joint generalization over scales and image orientations](https://arxiv.org/abs/2612.05922)

**<font color=#1a73e8>作者：</font>** Andrzej Perzanowski, Tony Lindeberg  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Regular non-covariant deep networks often fail to recognise objects at scales and for orientations that are not spanned by the training data. Here, we introduce provably similarity-covariant Gaussian derivative residual networks (SimGaussDerResNets) and show that they allow for generalization to previously unseen scales and image orientations. The network architecture combines scale-normalised and steerable Gaussian derivative layers across multiple scale and orientation channels with shared weights, with combined orientation pooling and scale pooling over the channels to obtain provably invariant responses with respect to the tasks of image classification or object detection. According to the continuous formulation, the architecture is provably both covariant and invariant under (direct) similarity transformations, whereas the proposed discrete implementation provides approximations in these respects.
To improve the computational efficiency of deep networks based on Gaussian derivative layers, we here introduce spatial subsampling stages between the residual blocks, in a manner inspired by the notion of hybrid pyramids. By experiments on the existing rescaled Fashion-MNIST, CIFAR-10 and STL-10 datasets, we demonstrate that this has only minor influence on the scale generalization properties.
The composed network is then evaluated on a newly introduced variant of the Fashion-MNIST dataset, with copies of its test set created to systematically cover objects of different sizes and orientations that have not been seen during training, and with a much denser sampling of the image orientations than considered in previous similarity-covariant networks. On this benchmark, the SimGaussDerResNets achieve good accuracy, as well as quite strong scale and orientation generalization and selection properties.

---


### 269. [MosaicAttention: Dual-Pooled Sparse Attention for Accelerating Multi-View 3D Geometry Transformers](https://arxiv.org/abs/2612.05940)

**<font color=#1a73e8>作者：</font>** Zhizhen Pan, Yufa Zhou, Rui Ding 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward multi-view geometry Transformers estimate camera poses and scene geometry from input images in a single forward pass, leveraging global attention to integrate information across views. However, the quadratic computational complexity of global attention poses a substantial bottleneck for long-sequence inference. Block-sparse attention naturally alleviates this computational burden by reducing the number of attention interactions. Existing approaches often flatten visual tokens into 1D sequences and represent each block through only average statistics with uniform sparsity across all layers, which neglects the 2D spatial layout, salient variations within each block, and layer-dependent sensitivity to block removal, leading to inaccurate block-importance estimation and potential performance loss. Based on these limitations, we propose MosaicAttention, a sparse attention framework that integrates spatially structured 2D average- and maximum-pooled representations to enable more reliable block routing. Theoretically, average pooling preserves regional mean attention logits, and max pooling captures complementary variations within regions, supporting their combination as coarse-grained proxies for token-level interactions over 2D visual regions. Building upon these proxies, we calibrate block importance through dense value-weighted output to obtain block priorities and allocate compute budgets based on both block importance and layer-wise sparsification sensitivity. Extensive experiments across multiple geometry Transformers and 3D prediction tasks demonstrate that MosaicAttention achieves competitive accuracy-efficiency trade-offs compared with existing approaches. At 128 input views, it achieves up to 2.81$\times$ end-to-end inference speedup with 50% sparsity while maintaining competitive performance.

---


### 270. [From Static Portfolios to Online Switching: Robust MaxSAT Stochastic Local Search with Trajectory-Aware Selection](https://arxiv.org/abs/2612.05946)

**<font color=#1a73e8>作者：</font>** Furong Ye, Jianqiang Wang, Chuan Luo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Stochastic Local Search (SLS) solvers are among the most popular and effective approaches for MaxSAT. However, their performance can vary substantially across problem instances or throughout an entire search process, such that it is challenging to obtain a single solver to achieve consistently strong performance across heterogeneous problem instances. We present a framework for robust MaxSAT local search based on diverse portfolio construction and trajectory-aware online algorithm selection (OAS). In practice, we construct complementary configuration-solver portfolios that exhibit distinct performance across problem instances. Prediction models have been constructed to estimate the future performance of candidate configurations solely from the search trajectory of solvers, without requiring handcrafted problem-specific features. The resulting framework supports both one-shot algorithm selection (AS) and repeated online algorithm selection while preserving the internal states of solvers throughout the optimization process. We have examined our framework on four SLS solvers, testing on both weighted and unweighted tracks. Experimental results show that at least one of the proposed AS and OAS achieves a higher average score than the best individual portfolio configuration in seven of the eight evaluated solver-track scenarios, and OAS can further improves one-shot warm-start AS. These results demonstrate that online trajectory information provides an effective signal for adapting SLS configurations and improving performance robustness across heterogeneous instances.

---


### 271. [The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences](https://arxiv.org/abs/2612.05956)

**<font color=#1a73e8>作者：</font>** Tuan Van Vo, Anamika J H, Ian Reid  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Move the camera away from its training view, and a robot policy often fails, although the task has not changed. The move changes what the policy sees, not what its actions do to the scene. Existing methods treat this failure as a problem of perception. They imitate rendered views, re-render the test image, or align features and actions across views or with 3D geometry, but none judges whether the policy's own action is still correct under a novel view. Our key idea is to judge actions by the consequence of an action, i.e. what it does to the scene, which is the same from every view. Surprisingly, we observe that an action-conditioned video world model trained only on canonical views still predicts this consequence faithfully under novel views, so its predictions can supervise the policy under views the model has never seen. We propose ViCoL. A Consequence Teacher pools these predictions across cameras into a view-independent consequence, and a Consequence Critic learns to predict it from the state and action alone. The frozen critic judges each proposed action by its consequence, and the policy learns to produce the demonstrated consequence from two training views of the same state. Only the policy runs at test time. On 24 RoboCasa tasks, ViCoL makes Diffusion Policy, $\pi_0$ and GR00T N1.6 more robust to novel views than imitation on the same training views, without losing canonical success. ViCoL also outperforms prior methods built for camera changes under novel views. On a real robot, it raises success several-fold on three challenging multi-step tasks, with a moved or shaking camera. Beyond camera changes, it also raises success under all seven perturbation types of LIBERO-Plus. Our analysis shows that ViCoL keeps actions consistent across views. These results suggest that policies become more robust to novel views when they learn what their actions do, not how the scene looks.

---


### 272. [Beyond Joint Generation: Learning Visual--Action Consistency in World Action Models for Cross-Embodiment Navigation](https://arxiv.org/abs/2612.05977)

**<font color=#1a73e8>作者：</font>** Yingnan Guo, Jintao Kong, Zedong Chu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World action models (WAMs) jointly generate future observations and actions, yet individually plausible outputs may not describe the same physical transition. Existing consistency objectives mainly compare predicted transitions with externally specified or executed actions, leaving mismatches within freely generated visual--action pairs without a direct training objective. We call this the Visual--Action Consistency Gap (VACG) and introduce NaviX-WAM, a navigation WAM that learns within-sample consistency during pre-training and reinforcement-learning post-training. NaviX-WAM represents visual observations and waypoint actions as an interleaved latent sequence in a single diffusion backbone. After bootstrapping locomotion priors from pseudo-trajectories recovered from egocentric videos, Transition-Consistent Anchor Conditioning (TCAC) randomly reveals sparse visual and action anchors and requires the model to complete the remaining sequence under a shared physical transition. Visual--Action Intra-Sample Trajectory Alignment (VISTA) recovers ego-motion from freely generated videos and aligns it with the jointly generated action trajectory, while task-specific rewards preserve navigation performance. The same text-conditioned architecture is separately adapted to ground robots, UAVs, and autonomous vehicles. Across CityWalker, OpenFly, and nuScenes, NaviX-WAM achieves leading or competitive performance, including a $9.3^\circ$ scenario-mean MAOE on CityWalker. On OpenFly test-unseen, it improves success rate from $26.2\%$ to $64.3\%$ and SPL from $18.0\%$ to $52.4\%$ over the benchmark baseline. Ablations in factual and counterfactual settings show that the full model yields the lowest trajectory error, the highest directional agreement, and the strongest response to action interventions, confirming that the gains arise from reducing VACG rather than improving either modality in isolation.

---


### 273. [ABot-World-0.5: Reliable Physical Intelligence via Scaling](https://arxiv.org/abs/2612.05986)

**<font color=#1a73e8>作者：</font>** Fan Jiang, Zhaoxu Sun, Mengchao Wang 等 31 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The next frontier for interactive world models is not visual realism, but worlds whose physical consequences can be relied upon - governed by an unbroken Chain of Causation (CoC) in which every action alters scene state and shapes what follows. We present ABot-World-0.5, pairing Iris-5B for action-conditioned video with Halo-30B for native audiovisual generation, to establish how physical intelligence scales with interaction data and model capacity. Scaling from 150K to 1.2M samples more than doubles physical reliability for both models, lifting previously near-failing dynamics such as gravity into consistent behavior. At 1.2M, data alone brings both models together on local contact, whereas multi-agent reactions and long-term memory plateau at 5B and are unlocked by Halo-30B, which also surpasses Iris-5B's 1.2M score with 37.5% less data. Sustaining this scaling requires a closed-loop stack across data, training, and live interaction: PhysTracer curates temporally annotated causal events, EventAlign binds local prompts to audiovisual latents across shared context, and physics-guided recursive self-improvement turns rollout failures into targeted training data. At inference, few-step causal distillation and FantasyDecoder stream Halo at 720p and 24 FPS with synchronized audio, while FantasyEvo refines offline prompt harnesses for single-pass live steering. Together, these advances chart a full-stack path toward Reliable Physical Intelligence in worlds where users can anticipate the effects of every action.

---


### 274. [RADIANT: Unpaired 3D MRI Supervision for X-Ray Representation Learning](https://arxiv.org/abs/2612.05990)

**<font color=#1a73e8>作者：</font>** Anna Curto-Vilalta, Amna Gillani, Rüdiger von Eisenhart-Rothe 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> X-rays compress three-dimensional anatomy into two-dimensional projections, limiting available structural information. We investigate whether unpaired 3D MRI can supervise a 2D X-ray encoder despite appearance and dimensionality differences. We introduce RADIANT, a cross-modal pretraining framework with a projection bridge that learns multiple depth-attended 2D feature projections from MRI volumes and aligns them with X-rays using anatomy-conditioned prototype banks, multiple-instance contrastive learning, and prototype centroid alignment. After pretraining, only the X-ray encoder is retained. We pretrain on 95,428 musculoskeletal X-rays and 43,924 MRI volumes and evaluate frozen representations on seven downstream tasks across four datasets. Trained from scratch, RADIANT achieves higher mean performance than X-ray-only self-supervised baselines on all seven tasks. With DINOv3 initialization, it achieves the highest mean performance on every task, significantly outperforming the best off-the-shelf foundation model on four. With fixed X-ray data, more MRI improves classification, regression, and segmentation performance. Ablations highlight anatomy conditioning and show that global pooling, removal of multiple-instance alignment, and slice-based MRI alternatives degrade performance. These results demonstrate that structurally complementary, unpaired 3D data can improve 2D representations by bridging the dimensional gap before alignment.

---


### 275. [RECOON - Research Environment for Cyber Offensive Operations on Networks](https://arxiv.org/abs/2612.05992)

**<font color=#1a73e8>作者：</font>** Rui Fernandes, Nuno Lopes, Joaquim Gonçalves 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Cyber Ranges, usually known as digital twins for Cybersecurity used to learn and practice, are currently in their automation and integration era. The use of safe environments for Pentesting playgrounds is the optimal approach when referring to the Ethical Hacking learning process to avoid damage or interruption of real services. Currently, platforms that allow the creation and management of vulnerable machines and allow Pentesting as software are commercial, or the open-source ones lack scenario-adaptability and scalability. This paper introduces a novel Research Environment for Cyber Offensive Operations on Networks (RECOON), providing a platform for emulating vulnerable targets in an isolated network and a UI platform for Vulnerability Scans and Penetration Testing using a Pentesting Model Context Protocol (MCP). Deployment and usable performance metrics show that RECOON uses less RAM than a usual Kali Linux running in a virtual machine. It is also able to perform Pentesting tasks, from scanning different types of targets and exploiting to achieve Remote Code Execution (RCE) with root access.

---


### 276. [SPARQ: Post-Quantum Location-Attested Spectrum Access with Bilateral Privacy for Database-Driven Cognitive Radio Networks](https://arxiv.org/abs/2612.05999)

**<font color=#1a73e8>作者：</font>** Saleh Darzi, Gökcan Cantali, Dina Abdelhadi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Database-driven cognitive radio networks (DB-CRNs) open licensed bands to secondary users (SUs) under the control of certified spectrum databases. The location and device data that each SU must report let the database track and profile it. The reported position is also asserted by the device, so a false report can obtain a grant the SU is not entitled to, or keep one after it has moved, causing interference with incumbents. With enough queries, an adversary can also recover the protected locations of primary users (PUs) from the granted power levels. Finally, the primitives behind existing protections do not resist a quantum computer, while spectrum infrastructure needs long-term security. We present SPARQ, a post-quantum spectrum access scheme that protects both SUs and PUs and provides location assurance within the message sequence and timers of the Citizens Broadband Radio Service (CBRS). An SU authenticates with a lattice-based anonymous credential that also proves an epoch tag, so each credential yields a bounded number of unlinkable queries per epoch. A certified access point attests the SU's presence with a standardized post-quantum signature, so the database never receives coordinates. PU records are released once through a seeded planar Laplace shift whose geo-indistinguishability bound does not depend on the number of queries. We prove these properties through game-based reductions and evaluate SPARQ through implementation and network simulation. A query costs about 42\% to 59\% less than prior post-quantum schemes, its location proof is over 400 times cheaper, and grant renewal adds negligible cost at the database.

---


### 277. [Towards Training Your Language Flow Model from Scratch](https://arxiv.org/abs/2612.06003)

**<font color=#1a73e8>作者：</font>** Adnen Abdessaied, Ravichandra Addanki, Axel Sauer 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We give a scalable recipe for training language flow models from scratch, geared toward the discrete nature of language and guided by an analysis of the noise level at which a token becomes decodable from its noisy embedding. With this recipe, we train FLUNG 8B with variational flow matching on roughly 1T text tokens and on open-source data only. In a controlled comparison at 1B scale, with identical data, tokenizer and training budget, the flow model keeps its quality under parallel decoding far better than discrete diffusion. Our 8B model is competitive with open-source discrete diffusion baselines in mathematical reasoning, code generation and instruction following, while preserving its quality under aggressive parallel decoding. Furthermore, it can be distilled to reach speed-ups of up to 13x compared to the full model. The aim of this work is to take language flow beyond the proof-of-concept stage and demonstrate that it is a viable option for general-purpose language modeling.

---


### 278. [Cheap Date? Measuring The Cost of Agentic AI Romance Scam](https://arxiv.org/abs/2612.06014)

**<font color=#1a73e8>作者：</font>** John Francis, Jonathan Bright, John D Gallacher  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI agents are increasingly capable of executing sophisticated social engineering attacks. But given the costs of running these frontier AI models, are AI agents truly a more realistic alternative for criminals seeking to run a romance scam compared to human labour in scam centres? Here we examine the cost of running a romance scam using a synthetic online environment. We find that the safety features of frontier AI models are robust to such scams, and that very small models lack the capability to sufficiently run these scams independently. However, moderately sized open-source models are both vulnerable to misuse by scammers and can be deployed as AI agents at a fraction of the cost of human labour, decreasing the cost of scams by more than 90%. This suggests that agentic AI romance scams are only likely to increase in the future.

---


### 279. [Reason the Scene, Reconstruct the Space, Render the Unseen: TinkerCube for Spatial Intelligence](https://arxiv.org/abs/2612.06016)

**<font color=#1a73e8>作者：</font>** Zijian Zhang, Wenqing Tian, Lihua Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Spatial reasoning, 3D reconstruction, and novel-view synthesis describe complementary aspects of the physical world, yet are typically isolated, limiting exchange between semantic and geometric evidence. We present TinkerCube, a coordinated multimodal model connecting spatial understanding, target-view geometry prediction, and controllable visual generation. TinkerCube augments a Mixture-of-Transformer-Experts backbone with a multi-view geometry pathway and role-specific interfaces that align 2D appearance, camera states, and cross-view structure in a shared context. Geometry-aware reasoning supplies explicit spatial evidence to the language expert; language-conditioned geometry converts motion and content instructions into target cameras, depths, and point maps; render-guided generation projects a reference-only point cloud into the target view to constrain completion. Three-stage training progressively aligns spatial tokens with language, learns motion-conditioned target geometry, and adapts coverage-aware view synthesis while preserving earlier capabilities. Across spatial question answering, depth prediction and camera control, point-map reconstruction, and novel-view synthesis, TinkerCube delivers consistent performance, with leading results on major spatial-reasoning benchmarks and strong view-synthesis performance on DL3DV and RealEstate10K. These results show that integrating semantic reasoning, 3D geometry, and visual generation through joint training and interaction effectively strengthens spatial intelligence.

---


### 280. [Point Clustering Encoders](https://arxiv.org/abs/2612.06017)

**<font color=#1a73e8>作者：</font>** Evangelos Chatzipantazis, Guillem Brasó, Cristiano Saltori 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Learning expressive and transferable representations from unstructured 3D data remains a fundamental challenge. Existing backbones rely on symmetric U-Net architectures with large parametric decoders and feature skip connections. While successful in 2D, these designs need rethinking for the 3D domain, where point coordinates, which define the underlying geometric manifold on which feature representations are learned, are sensitive to sensor-specific sampling patterns. In such architectures, skip connections allow low-level coordinate cues to bypass the semantic bottleneck, leading the model to overfit to local spatial patterns rather than learning robust, transferable semantic abstractions. We rethink this design and introduce Point Clustering Encoders (PCE), a minimal, decoder-free network that treats point cloud processing as a hierarchy of end-to-end learned spatial supertokens. At the core of PCE is our Reversible Attention Pooling (RAP) layer, which models hierarchical downsampling as a (time-)reversible Markov chain. By coupling upsampling to the reverse chain, we eliminate the need for traditional decoders; the task of representation learning is fully delegated to the encoder. PCE achieves competitive or improved segmentation accuracy with fewer parameters in fully supervised and self-supervised outdoor LiDAR settings and indoor open-vocabulary segmentation with mask-text supervision. Refining RAP groupings and an affine head with fixed encoder blocks naturally enables parameter-efficient fine-tuning: 4.7M trainable parameters (12% of full PCE) achieve mIoU comparable to fully fine-tuning Sonata (124.8M). PCE also supports adaptive inference-time pruning and generalizes to scenes of up to 6.5M points.

---


### 281. [A Pareto Front of Control Targets for the Learning Dynamics of Recurrent Neural Networks](https://arxiv.org/abs/2612.06026)

**<font color=#1a73e8>作者：</font>** Lorenzo Livi, Filippo Maria Bianchi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Controlling the learning dynamics of recurrent neural networks requires knowing which dynamical regimes to target and how to preserve them while the task is learned. We develop a theoretical framework that turns the selection of such targets into a multi-objective optimization problem with an explicit Pareto front. The front balances temporal reach---how far into the past dependencies can be learned with a given sample budget---against the stability of the modeled time-scale spectrum, while requiring sufficient responsiveness to the available controls. The construction rests on a reach--sensitivity trade-off: under stated late-training assumptions, broadening the spectrum of effective time scales extends temporal reach but weakens control responsiveness and increases the sensitivity of the modeled spectrum. The front quantifies how much stability must be surrendered for a desired increase in temporal reach. Requirements on reach and stability select a target regime; a second stage chooses its most responsive available realization. Experiments on trained gated recurrent networks support the predicted trade-off and demonstrate that selected regimes can be acquired through feedback and maintained while task learning continues. Under the same control budget, balancing these demands significantly improves timely acquisition and maintenance compared with choosing regimes solely to maximize the sensitivity of the modeled spectrum. These results establish dynamical regimes as explicit control targets and provide a foundation for developing reliable and controllable learning with formal guarantees.

---


### 282. [Compositional Symbolic Reasoning for Diffie--Hellman Group Operations](https://arxiv.org/abs/2612.06040)

**<font color=#1a73e8>作者：</font>** Eloise Christian, Lyx Huston, Tejas Gadwalkar 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Automated symbolic analyzers have had great success in verifying protocol security, but faithfully modeling the underlying cryptographic primitives remains a challenge. In particular, Diffie-Hellman key exchange and related protocols employ operations such as exponentiation, multiplication and inverses, whose analysis might be unsupported by these tools or lead to scalability issues.
In this paper, we take a different approach, showing how to reason about Diffie-Hellman terms with an interactive protocol logic, which checks correctness proofs supplied by a user rather than attempting to prove such properties by itself. We extend Cryptis, a recent protocol logic built on the Rocq prover, with operations modeling multiplication and inverses in the group of exponents and in the Diffie-Hellman group, subject to standard equational laws. We define a set of sufficient conditions that guarantee that terms with these operations can be sent over the network safely, without compromising protocol security. Our approach is foundational: the equational laws of term operations and our safety conditions can be proved from first principles inside a proof assistant, leading to a small trusted computing base (TCB). Moreover, it enables compositional verification, where each protocol can be checked by combining independently verified components. We demonstrate our approach by providing the first machine-checked symbolic proof of security for the HMQV and OPAQUE protocols. Our OPAQUE proof is the first to model its oblivious pseudo-random function sub-protocol concretely, in terms of Diffie-Hellman operations rather than an abstract primitive.

---


### 283. [Diffusion Adaptation Under Distribution Shifts via Distributionally Robust Optimization](https://arxiv.org/abs/2612.06059)

**<font color=#1a73e8>作者：</font>** Zifan Wang, Amir Mohammad Karimi Mamaghan, Riccardo De Santi 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Fine-tuning pretrained diffusion models to optimize downstream utilities is central to their real-world deployment. Existing fine-tuning methods typically optimize average performance under the training distribution but can be vulnerable to test-time distribution shifts. We study shifts in group proportions, such as changes in the relative frequencies of text-prompt categories or protein-backbone classes. To address these shifts, we propose Group Distributionally Robust Generative Optimization (GDRGO), which maximizes worst-case expected reward over a prescribed uncertainty set of group mixtures. Unlike prior approaches that alternate between group-weight estimation and model update, we derive an exact reformulation that decomposes GDRGO into a lightweight group-weight optimization followed by a single fine-tuning run with a specific reward. This decomposition allows to bypass repeated model evaluation to update adversarial group weights during fine-tuning, substantially improving computational efficiency. Experiments on 2D illustrative settings, text-to-image generation with continuous diffusion models, and protein inverse folding with discrete diffusion models demonstrate the practical effectiveness of GDRGO.

---


### 284. [Can Registry Revision Histories Improve Point-in-Time Forecasts of Clinical Trial Progression?](https://arxiv.org/abs/2612.06081)

**<font color=#1a73e8>作者：</font>** Joonhyuk Cho, Chaoyi Zhao, Andrew W. Lo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Static snapshots of clinical trial registries omit how a record evolved to its current state. To test whether that revision history improves outcome forecasting, we rebuilt 2.80 million point-in-time ClinicalTrials$.$gov trial-quarters from the registry versions posted by each quarter end, and predicted upcoming public reports of trial completion or early stopping (termination or withdrawal) within 6, 12, 24, or 36 months on held-out trials. In the 12-month evaluation (1,460,557 held-out trial-quarters, 2018-2024), adding structured revision history to a baseline of current registry fields and protocol text reduced three-class Brier loss by 1.06% (paired 95% CI 0.98% to 1.15%). Among the 5% of trial-quarters flagged at each quarter end, the proportion followed by an early-stopping report within 12 months rose from 12.8% to 14.0% (95% CI for the difference, 0.9 to 1.4 percentage points). On the test years shared by all horizons (2018-2022), structured history reduced loss by 1.10% at 6 months and 1.02% at 12 months, and by less at 24 and 36 months (0.70% and 0.50%). Gains were largest after recent changes: among trial-quarters whose enrollment was revised in the past three months, history reduced Brier loss by 2.56% (2.25% to 2.86%), versus 0.44% in records not updated for more than a year. In those enrollment-revised trial-quarters, history also raised early-stopping average precision from 0.093 to 0.162.

---


### 285. [Nonconvex Singular-Value Shrinkage for Low-Rank Image Denoising: Global Linear Convergence and Oracle Error Bounds](https://arxiv.org/abs/2612.06100)

**<font color=#1a73e8>作者：</font>** Wenbin Wang, Jun Zhang, Yixin Yan 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Singular value shrinkage with adaptive weights underlies many low-rank image denoising methods. Existing analyses of these methods establish monotone descent or convergence to stationary points, but no convergence rate. In this paper, we analyze adaptive weighted nuclear norm minimization (AWNNM) with folded-concave penalties. Its majorization--minimization (MM) iteration reweights and thresholds the singular values of the observation matrix $\boldsymbol{Y}\in\mathbb{R}^{m\times n}$ in closed form. The analysis hinges on the maximum concavity $L_p$ of the penalty, i.e., the Lipschitz constant of the penalty derivative. We prove that, for $L_p<1$, the iteration map is a Frobenius-norm contraction with dimension-free modulus $L_p$, so AWNNM converges linearly to a unique fixed point from any initialization. Although the penalty is nonconvex, the objective is $(1-L_p)$-strongly convex. The fixed point is thus its unique global minimizer, and the objective values converge linearly with rate $L_p^2$. Under a minimum signal strength condition, the fixed point coincides with the oracle estimator, i.e., the truncated singular value decomposition (SVD) of $\boldsymbol{Y}$ at the true rank $r$. Its Frobenius-norm error is $O(\sigma\sqrt{r(m+n)})$ with high probability for independent and identically distributed (i.i.d.) sub-Gaussian noise with variance proxy $\sigma^2$. A deterministic bias--noise decomposition further gives a spectrum- and rank-dependent sufficient condition under which the folded-concave error bound is smaller than those of nuclear norm minimization (NNM) and weighted NNM (WNNM). Synthetic experiments confirm the predicted rates and the loss of uniqueness at $L_p=1$, and experiments on structured images delineate the signal-strength and noise-model regimes where folded-concave shrinkage leads or trails NNM and WNNM.

---


### 286. [Decodable, Not Transferable: Latent Actions Across Worlds](https://arxiv.org/abs/2612.06101)

**<font color=#1a73e8>作者：</font>** Alessio Colombo, May Lee, Elyanne Oey 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Latent action models aim to make unlabeled video useful for learning controllable world models by inferring latent actions from visual transitions. For these latents to serve as reusable action representations, however, their semantics must remain consistent across changes in visual context and environment. We ask what action-related structure can be identified in pretrained latent action model representations, and whether this structure can support action prediction in known and unknown environments. We answer it as three nested questions: (i) how is action information (controller labels) encoded in the latents, (ii) is it decodable into actions inside a seen environment, and (iii) does the same decoder transfer to an environment never seen during probe fitting? We evaluate two recent latent action models, AdaWorld and Olaf-World, on a 193-game Stable Retro corpus and a subset of Open Pixels2Play.

---


### 287. [RAPID: How to distill models in-domain (fast)](https://arxiv.org/abs/2612.06138)

**<font color=#1a73e8>作者：</font>** Felix B. Mueller, Jan F. Meier, Alexander Ecker 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision foundation models provide strong general-purpose features, but their size and compute requirements make them impractical for many real-world deployments. At the same time, typical application domains often require only a fraction of the foundation model's capabilities. This mismatch makes in-domain distillation attractive: rather than preserving generality, a foundation model is compressed into a compact specialist for the target domain. Existing distillation methods, however, are compute-intensive and utilize large generic datasets, making distillation prohibitive for data- and compute-constrained practitioners. We present a simple recipe for fast distillation on small data that combines progressive resolution scaling, token dropping, and multi-layer feature distillation. Our approach outperforms state-of-the-art models on ImageNet distillation with 5x less compute. We show in-domain distillation of a ViT-S from scratch on 7k to 197k samples to work surprisingly well. It outperforms DINOv2-S and almost matches its DINOv2-B teacher performance on eight in-domain evaluations. Our recipe RAPID retains high performance at low compute budgets, generalizes across diverse foundation models (CLIP, C-RADIOv3, DINOv3), and benefits from larger teachers in narrow domains. Code and models will be released at this https URL.

---


### 288. [Preference-guided Pareto enhancement for complementary low-light object detection](https://arxiv.org/abs/2612.06155)

**<font color=#1a73e8>作者：</font>** Augustina C. Amakor, Sebastian Peitz  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Low-light image enhancement usually produces single enhanced images, although different enhancement trade-offs may preserve complementary object information. We propose a detector-aware multiobjective framework that formulates a lightweight zero-reference light- and contrast-enhancement (LE-CE) network as a six-objective problem and uses preference-guided Pareto exploration to generate multiple representations of the same low-light image. Rather than combining the objectives through fixed scalarization and varying only the target exposure, as in the matched multi-exposure baseline, our framework retains the objectives separately and varies their prioritization while preserving detection as a common objective across representations. We additionally introduce a validation-guided procedure for selecting a compact, dataset-specific subset of the Pareto representations. Experiments on ExDark, DarkFace, and LLVIP show that the Pareto family achieves higher beyond-Raw and family-exclusive object recovery than the Exposure family and produces higher fused YOLO11n $\mathrm{mAP}_{50}$ and $\mathrm{mAP}_{50:95}$, while evaluation with RT-DETR-L further shows that the representations retain utility beyond the detector architecture used to guide enhancement. Although improvements over Raw-only detection are dataset-dependent, the results demonstrate that preference-directed multiobjective enhancement provides complementary object information for low-light object detection.

---


### 289. [A Mixed-Integer Optimization Approach for Finite 2D Tiling Problems](https://arxiv.org/abs/2612.06175)

**<font color=#1a73e8>作者：</font>** Yossi Daniel, Hillel Kugler  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Two-dimensional (2D) polygonal tiling presents challenging optimization tasks due to the combinatorial explosion of valid arrangements. We introduce a mixed-integer second-order cone programming (MI-SOCP) framework that maps the continuous search space to a discrete lattice grid, producing initial approximate solutions with grid-restricted translations. A final Fine-Tuning Optimization (FTO) stage then refines these discrete translations into continuous coordinates. To ensure computational tractability over large variable spaces, an efficient geometric preprocessing pipeline prunes symmetric and redundant topological states prior to optimization. Experiments on benchmark Tangram puzzles demonstrate that this approach efficiently yields high-quality approximate solutions, which are subsequently refined into continuous-coordinate configurations that satisfy a strict numerical geometric criterion. Our method can be generalized to 3D and other 2D tiling problems, with potential applications to DNA computing, to packing structures for advanced manufacturing and to spatial optimization.

---


### 290. [ExCellRep: Explicit Cellular Representations for Biologically Grounded Molecular Prediction from Histology](https://arxiv.org/abs/2612.06177)

**<font color=#1a73e8>作者：</font>** Bangxu Tian, Vinaya Gunasri, Delmiro Fernandez-Reyes 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Molecular biomarkers such as microsatellite instability (MSI) and somatic mutations in BRAF and KRAS guide treatment in colorectal cancer. Predicting them from routine H&E slides could offer a faster, low-cost alternative to molecular testing. State of the art approaches rely on high-dimensional visual embeddings, obscuring which cellular and spatial properties drive their decisions. We ask whether such embeddings are necessary at the prediction stage. We introduce ExCellRep, which predicts molecular status from explicit cellular micro environments. Each nucleus is described by named attributes: its type, size, local cellular composition, tissue compartment, and distance to the tumour boundary. Nuclei are connected by contour-aware edges encoding physical proximity, and a hierarchical graph neural network aggregates these local cell graphs into whole-slide predictions. We use pretrained vision models for upstream measurement tools such as cell and tissue detection; no latent image embedding enters the molecular biomarker predictor. ExCellRep achieves MSI AUROCs of 0.906, 0.824, and 0.850 on TCGA-COAD, CPTAC-COAD, and SurGen, performing on par with pathology foundation-model baselines and attaining the highest AUROC on CPTAC-COAD. The same representation remains competitive for BRAF V600E and KRAS mutation prediction. Explicit inputs enable targeted interrogation through graph edits. Matched cell-type deletion produces contrasting control-adjusted responses, while composition-preserving identity swaps demonstrate sensitivity to cellular arrangement. These findings support explicit cellular representations as a competitive basis for molecular prediction with directly testable input dependencies.

---


### 291. [Wind2Damage: Physics-Informed Dual-Task Learning for Pre-Landfall Prediction of Hurricane Wind-Induced Building Damage](https://arxiv.org/abs/2612.06178)

**<font color=#1a73e8>作者：</font>** Bo Li, Junwei Ma, Samuel Brody 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hurricane wind damage can affect large areas rapidly, requiring pre-landfall estimates of damage magnitude and spatial priorities. Physics-based models often require detailed building information unavailable at regional scale, while data-driven models may learn event-specific patterns from limited, heterogeneous observations. Moreover, spatial priorities are typically derived from absolute damage estimates without optimizing severity ranking. We develop Wind2Damage, a lightweight physics informed dual task framework for pre landfall damage prediction. It integrates a shared wind-damage physics backbone with two task specific heads: absolute damage estimation head through residual learning and relative severity ranking head through pairwise optimization. Developed using three historical hurricanes and evaluated on Hurricane Ida, the absolute head reduced deviance by 14.1 to 27.7% relative to baseline models. The ranking head improved performance by 33.1 to 79.4% over four baseline models and identified the highest-priority 10% of cells, covering 42.7% of the severely damaged buildings. These complementary outputs can inform early damage assessment planning and targeted spatial deployment.

---


### 292. [Class-Conditional Coverage from Label Proportions: PAC Calibration without Instance Labels](https://arxiv.org/abs/2612.06183)

**<font color=#1a73e8>作者：</font>** Dario Augusto Borges Oliveira, Yuri F. Saporito  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learning from label proportions makes it possible to train a classifier when the only labels available describe the composition of a group. Without individual labels, however, it is difficult to assess how often a prediction set contains the true class. We propose CP-LLP, a method that estimates class-conditional coverage from differences in composition across calibration bags. For each candidate class, we observe the fraction of instances in each bag for which the classifier includes that class in the prediction set. Regressing these frequencies on the known bag proportions gives an estimate of coverage from which we select a threshold for each class. Under the standard LLP assumptions and a full-rank proportion matrix, the resulting sets attain the target coverage simultaneously for all classes with a finite-sample PAC guarantee. The precision of calibration depends on an effective sample size determined by bag composition, and we show that the resulting estimation rate is minimax optimal. In 5{,}760 calibrations on Fashion-MNIST, CIFAR-10, SVHN and EuroSAT, empirical coverage never fell more than two percentage points below target for any class, whereas calibration on pseudo-labels missed the target in almost every run. At effective sample sizes above about 800, our prediction sets were within about 10\% in size of those calibrated with individual labels using the same PAC criterion.

---


### 293. [DarijaEEG: An EEG Corpus of Imagined and Articulated Speech in Moroccan Darija, with a Reproducible Decoding Benchmark](https://arxiv.org/abs/2612.06184)

**<font color=#1a73e8>作者：</font>** Sanae Belfrouh, Fatima Zahra Salmam, Rahhal Errattahi 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Objective. Imagined-speech brain-computer interfaces are evaluated almost entirely on Indo-European languages and on corpora recorded in a single session. We release DarijaEEG, to our knowledge the first EEG corpus of imagined and articulated speech in Moroccan Darija, together with a reproducible decoding benchmark. Approach. One native speaker produced fifteen care-giving words, imagined and articulated, fifteen times each per condition in each of eight sessions on separate days: 1797 imagined and 1796 articulated trials of 64-channel EEG with synchronised audio, released in XDF and BIDS. The benchmark predefines leave-one-session-out and sub-block partitions, balanced accuracy reported with the detectability bound implied by sample size, and reference results for ten representations and two convolutional networks, with nested pipeline selection and temporal, spectral and electrode controls. Main results. Event timing was stable to 1.1 ms, and the visual evoked response to the written cue was consistent across the eight days. Articulated speech decoding reached 30.5% balanced accuracy across sessions (chance 6.7%). Imagined speech decoding reached 7.6% under nested selection (p = 0.056), at the resolution limit of the corpus, and no representation or network performed above chance after correction for the configurations searched. Imagery nonetheless produced a theta-to-beta desynchronisation, strongest in mu over left central electrodes and without the low-gamma increase of articulation. Three apparently positive imagined-speech results did not survive the controls of the benchmark. Significance. DarijaEEG gives Darija imagined-speech research a common starting point: a multi-session corpus, predefined partitions, reference results, code that recomputes every number, and an evaluation protocol that separates real decoding gains from pipeline selection and artifact.

---


### 294. [Differentiable 3D Quantum Transport Beyond Potentials](https://arxiv.org/abs/2612.06186)

**<font color=#1a73e8>作者：</font>** Eshwar R A, Shreyus Goutham Kumar  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The design variables of a nanoscale electron device are mostly material and geometric: layer thicknesses, alloy compositions and cross-sections. Gradient-based design therefore needs derivatives of the transmission with respect to these quantities, whereas existing differentiable transport solvers act on potentials or tight-binding matrix elements in one, two or atomistic dimensions. We develop a three-dimensional finite-volume NEGF solver whose transmission is differentiated exactly, as a discrete model, with respect to the effective-mass field, the cell widths and interface positions, the lead parameters and the device-lead coupling. Leads whose mass varies across the cross-section are solved exactly and differentiated through Stein equations that diagonalise in a transverse basis. The recursive adjoints need 16 times less memory than automatic differentiation, and all derivatives agree with finite differences. In a resonant-tunnelling nanowire, optimising interface positions outperformed composition-only optimisation in all 20 paired runs. Code and data are available at this https URL

---


### 295. [Rescaling shapes the geometry and dynamics of learning in ReLU networks](https://arxiv.org/abs/2612.06200)

**<font color=#1a73e8>作者：</font>** Pierrick Leroy, Marco Nurisso, Francesco Vaccarino  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The rescaling symmetry of neural networks with homogeneous activations partitions the parameter space into orbits of observationally equivalent configurations. Gradient flow then confines every trajectory to an invariant set $\mathcal{H}(c)$, a quadratic algebraic affine set fixed at initialization and indexed by the balance vector $c$. Prior work has revealed how gradient flow dynamics can be influenced by the geometry and topology of the invariant set where training starts. In this paper, we characterize, for a general class of networks (DAGs), the relationships and trade-offs between different invariant sets, and thus different initializations, from three complementary points of view: functional, topological, and dynamical. Among all invariant sets, the balanced $\mathcal{H}(0)$ is singled out as the most identifiable one and as the categorical quotient of the parameter space by the rescaling action.

---


### 296. [RealRecon: Learning 3D Reconstruction on Real-World Data](https://arxiv.org/abs/2612.06201)

**<font color=#1a73e8>作者：</font>** Nicolas von Lützow, Katharina Schmid, Matthias Nießner  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D generative models reconstruct complete and detailed geometry from a handful of images, yet they learn almost exclusively from synthetic data, since real-world captures are incomplete and cannot trivially serve as targets for denoising-based training. We present RealRecon, which facilitates training a scene-level generative 3D reconstruction model on real-world data. A teacher trained on synthetic scenes with simulated scans completes real-world scans. A student is then trained on the completed scenes for 3D reconstruction from posed images, exposing it to real-world images and geometry. RealRecon outperforms state-of-the-art baselines for scene reconstruction on real-world datasets, and its teacher those for scan completion. For appearance, a single texture model generates physically based materials together with an RGB texture that bakes the lighting of the capture. Unlike materials, this texture can be supervised from real images, so that appearance is trained on real-world data too, and it matches the captures more closely than relit materials.

---


### 297. [Diffusion-Based View Synthesis Revisited](https://arxiv.org/abs/2612.06207)

**<font color=#1a73e8>作者：</font>** Jian Zhang, Bangya Liu, Nuo Chen 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pretrained video diffusion models offer strong priors for novel view synthesis (NVS), yet existing adaptations either depend on explicit 3D geometry or apply invasive conditioning that alters the backbone's native representations. In this work, we revisit how video diffusion models are adapted for NVS, guided by one principle: preserve what the frozen backbone already does well and train only what it lacks. Probing a frozen video model, we find that it can already transfer content from a reference view to a target view; what it lacks is precise camera control. We further analyze camera control fidelity across existing conditioning paradigms and introduce an architecture that accurately routes conditioning signals to their target frames. This design lets a single model handle both sparse-view and continuous-trajectory NVS, closing a longstanding divide between the two. Combining this architecture with carefully designed training and data recipes, our model, ViewNeXt, achieves the best perceptual quality across a wide range of benchmarks and more accurate camera control than geometry-conditioned methods. Remarkably, the entire training curriculum takes only 650 GPU hours, further substantiating our principle.

---


### 298. [Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning](https://arxiv.org/abs/2612.06223)

**<font color=#1a73e8>作者：</font>** Andy Zeyi Liu, Haoran Sun, Yagiz Devre 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The Joint-Embedding Predictive Architecture (JEPA) is a new paradigm of machine learning that learns and predicts in representation space rather than input space, and has thus received wide interest due to its promise in vision and robotics. However, until now, there has been no systematic study of how JEPA pretraining scales. In this work, we study a video JEPA model, LeVJEPA, and derive its scaling laws for encoders of 5.5M--1.01B parameters pretrained on approximately 170,000 hours of video data. We establish an empirical scaling law for training to convergence, a protocol that reflects the current practice of training for more than one pass over data mixtures due to the limited amount of available data. We show that the test loss correlates strongly with downstream performance on tasks across image recognition, video understanding, and robotic manipulation as a function of scale, indicating that the reduction in test loss predicted by our scaling law translates into improved capabilities. We further study the limit of fresh data by fitting a scaling law over one nominal pass, composed mostly of fresh data, and make contact with scaling laws found in the prior literature. Both scaling laws show that LeVJEPA is data efficient, more so on fresh data, and that its compute-optimal allocation assigns a larger share of additional compute to model size than to data. On fresh data, the compute-optimal data size grows nearly as the square root of the model size, suggesting that training on fresh data at larger scales may be possible with aggressive scaling of model parameters, which becomes more useful as fresh data become harder to obtain.

---


### 299. [GLANCE: Global-Local Alignment of Neural and Contextual Embeddings for Brain-Language Sentence Retrieval](https://arxiv.org/abs/2612.06225)

**<font color=#1a73e8>作者：</font>** Mehrnaz Asadi, Parsa Razmara, Saba A. Farahani 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Identifying heard language from neural activity requires models that align distributed, time-varying brain signals with linguistic representations. We introduce GLANCE (Global-Local Alignment of Neural and Contextual Embeddings), a framework for sentence retrieval from stereo-electroencephalography (sEEG) recorded during naturalistic movie viewing. GLANCE combines recurrent temporal encoding and spatial attention with complementary global and local matching pathways. The global pathway aligns a neural sentence representation with candidate sentence embeddings, while the local pathway compares time-resolved neural features with contextual candidate-word embeddings, without requiring word-onset supervision or a fixed word-to-time alignment. Training combines a multi-positive contrastive objective that accounts for repeated transcripts, lightweight adaptation of frozen text features, and paired full and partially masked neural views. We evaluate GLANCE on 13 recordings from four Brain Treebank participants using temporally blocked splits. Under 100-way within-movie retrieval, GLANCE achieves subject-averaged Recall@10 of 15.13% with standard candidates and 14.20% with duration-matched candidates. Mean Recall@10 exceeds the 10% random-ranking reference in all 13 recordings under both protocols. These findings support global-local embedding alignment for retrieving heard sentences from intracranial activity during naturalistic movie viewing.

---


### 300. [HeadStart: Verifier-Guided Parallel Drafting for Speculative Decoding](https://arxiv.org/abs/2612.06227)

**<font color=#1a73e8>作者：</font>** Disha Maheshwari, Yong Liu, Yingyan Celine Lin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Parallel drafters such as DFlash and DSpark generate token blocks efficiently, yet speculative decoding still serializes drafting and verification: the next block cannot be drafted until the current one is verified. In this paper, we introduce HEADSTART, a verifier-guided framework that overlaps these two operations. Specifically, a lightweight probe exploits intermediate verifier representations to rank likely verification outcomes, jointly predicting the first rejection position and its correction token. The frozen drafter then prepares outcome-conditioned continuations in a single packed pass, and the continuation that matches the final verifier verdict is reused. Since every reused proposal still undergoes standard target verification, HEADSTART preserves the output of sequential decoding under the evaluated greedy decoding settings. Experiments on seven benchmark suites with same-device execution on a single H200 show that HEADSTART improves AR-normalized speedup over sequential drafting by up to 54 and 44 percentage points with DFlash and DSpark, respectively.

---


> [!TIP]
> 当前位于：**251-300**（第 6/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-323](./part-07.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
