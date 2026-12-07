# 📦 其他研究 | 2026年12月08日

> 本类共 **264** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-264](./part-06.md)

---

### 1. [Mixture-of-Chains: Learning Causal Graphs from Human Knowledge](https://arxiv.org/abs/2612.06328)

**<font color=#1a73e8>作者：</font>** Yuantao Wei, Huiling Liao, Ryan Feng Lin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Human causal knowledge offers a valuable yet underexplored source of structural information for causal discovery. However, eliciting and using such knowledge can be nontrivial, since causal beliefs are typically heterogeneous across individuals and human judgments can be noisy. Existing methods tend to treat human input as auxiliary constraints or priors, failing to capture the underlying causal structure and frequently yielding unreliable or cyclic graphs. In this paper, we propose Mixture-of-Chains (MOC), a framework for directly learning causal graphs from human causal judgments by modeling them as a mixture of latent causal chains. Each chain represents a coherent pathway within human belief structures, which allows MOC to capture variations across individuals and reasoning contexts. The framework adaptively extracts these chains from noisy inputs and integrates them into a globally consistent causal graph. Experiments on synthetic Bayesian network benchmarks and real human data show that MOC can effectively recover the ground-truth causal structures with strong robustness to input noise and inter-subject variability, supported by the theoretical analysis for recovery conditions. These results suggest that human knowledge can serve not merely as a supplement to data-driven methods, but as a primary source for causal structure learning, and highlight the promise of chain-level modeling for reliable causal discovery.

---


### 2. [FedRACE-P: Risk-Calibrated Personalized Federated Learning for Credit Risk under Heterogeneous Bank Portfolios](https://arxiv.org/abs/2612.06331)

**<font color=#1a73e8>作者：</font>** Zhaoen Qu, Lei Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Cross-institution credit modeling is a natural federated learning (FL) problem: borrower records are privacy-sensitive, while portfolios differ sharply in default prevalence, exposure scale, and risk composition. Yet standard FL optimizes average predictive loss, whereas a lender consumes probability of default (PD) estimates for decisions in which miscalibration and high-exposure missed defaults can matter more than a small change in average accuracy. We propose FedRACE-P, a risk-aligned personalized FL framework combining exposure-weighted tail learning, Brier regularization, bounded lender-risk-aware aggregation, proximal local adaptation, and local monotone calibration. We evaluate it on three public credit benchmarks plus 216,782 mature U.S. SBA 7(a) loans naturally partitioned across 20 real lending institutions. The SBA study uses a strict out-of-time protocol (2010-2016 train, 2017 validation, 2018-2019 test), while the benchmark suite adds 5-50-client scaling, three Dirichlet heterogeneity levels, ablations, and hierarchical paired inference. On SBA, FedRACE-P improves mean AUPRC from 0.4357 to 0.4557 and AUROC from 0.8330 to 0.8386 over the matched FedAvg-FT personalization baseline; hierarchical 95% intervals exclude zero for both gains. On the 150,000-borrower GMSC benchmark, it also reduces ECE from 0.119 under FedAvg to 0.017 and ES90 exposure-tail loss from 0.672 to 0.415. The results show that scalable federated credit-risk learning should be evaluated on natural institutional boundaries and temporal shift, not only synthetic non-IID partitions or pooled ranking.

---


### 3. [Adversarial stability of null-space and residual networks](https://arxiv.org/abs/2612.06333)

**<font color=#1a73e8>作者：</font>** Noah Keltsch, Johannes Schwab, Benjamin Walder 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Null-space networks add a learned correction to a regularized reconstruction only in the null space of the forward operator, so their output is consistent with the data. We show that, under adversarial perturbations, the reconstruction error splits exactly into a range and a null-space component. The range component equals that of the pseudoinverse, and its worst case is computable for given noise; the null-space component is identical for a null-space network and a residual network when their inner networks have the same weights, and is bounded by a local cross-calmness constant of this network. Accurate null-space completion forces this constant to be large for images that differ mainly in the null space. Experiments in limited-angle CT illustrate these results: data consistency controls the range but not the null space; attacks on the total error mainly measure the pseudoinverse, and the network is only tested by attacks on the null-space error.

---


### 4. [SWO: Structured Workflow Optimization for Self-Improving AI Agents](https://arxiv.org/abs/2612.06334)

**<font color=#1a73e8>作者：</font>** Yun-Yun Tsai, Renjie Li, Ming Yin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reliable deployment of AI agents still requires substantial human effort to inspect failures, identify root causes, modify the appropriate workflow component, and repeatedly re-evaluate the system. This challenge becomes more severe as agent workflows grow more complex and failures can arise from prompts, tools, routing logic, workflow structure, or code. We introduce Structured Workflow Optimization (SWO), an evaluation-driven framework for iterative agent self-improvement. SWO provides the meta-optimizer with three forms of structured context: (1) structured failure evidence, (2) an explicit editable-surface representation over prompts, tools, workflow scaffolding, and executable code, and (3) cross-iteration optimization memory that records previous interventions and outcomes. This structure helps the optimizer diagnose failures, select appropriate intervention surfaces, and avoid redundant or regressive updates. Across the tau-bench benchmark family and VitaBench, SWO consistently improves task success and outperforms unconstrained native-agent self-optimization. SWO achieves up to a 21.0-point Pass^1 improvement on the tau-bench benchmark family and a 6.7-point improvement on VitaBench, while reducing optimization-token usage by approximately 17.4% and 27.3%, respectively. These results suggest that reliable agent self-improvement depends not only on stronger optimization models, but also on structuring the evidence, intervention space, and optimization history available to the optimizer.

---


### 5. [Embedding Highly Localized Weather Conditions into Electricity Demand Forecasting through Deep Learning](https://arxiv.org/abs/2612.06335)

**<font color=#1a73e8>作者：</font>** Alexander Grun, Renee Obringer  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Electricity demand is driven, in part, by heterogeneous local weather conditions, which are shifting under climate change. Here, we present a data-centric framework based in a novel deep learning fusion model to predict electricity demand across US balancing authorities while preserving the critical local weather information. To demonstrate the applicability to demand forecasting, we conduct a retrospective and prospective demand analysis that shows how shifting weather conditions have already led to demand increases across much of the US and will continue to lead to increased demand in the future under climate change. Specifically, our fusion model achieves a mean absolute percentage error (MAPE) of 2.1-4.5 within the observational period. Applying the model retrospectively reveals that climate change has already led to a marginal decrease in overall winter demand, while summer demand has risen 6 regionally. Projecting the weather into the future, our model shows that this modest winter demand relief largely disappears and regional summer demand increases by more than 9. Overall, our results show that failing to account for shifting temperatures under climate change risks underestimating annual demand, putting the reliable electricity supply for over 15.9 million households at-risk for supply inadequacies without substantial investment into generation and transmission expansion.

---


### 6. [TG-PFT: A Topography-Guided Progressive Focused Transformer for Flood Map Downscaling](https://arxiv.org/abs/2612.06336)

**<font color=#1a73e8>作者：</font>** Zihao Luo, Zhonghou Xu, Conrad Zorn 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Flood warning and emergency response require timely, accurate, and spatially detailed flood maps. Fine-grid hydrodynamic simulations provide such maps but are computationally expensive. Coarse-grid simulations are faster but less accurate and lack spatial detail. Flood map downscaling addresses this trade-off by refining coarse-grid flood maps onto a fine grid. Recent studies use deep learning models from image super-resolution to learn this refinement. However, these studies do not fully exploit the fine-grid topography as guidance and overlook the severe imbalance between dry and flooded cells. We therefore propose the Topography-Guided Progressive Focused Transformer (TG-PFT) with multi-scale topographic guidance, which fuses the fine-grid topography at every scale during upsampling. To mitigate the imbalance between dry and flooded cells, we introduce an ordinal classification term and severity-balanced sampling. TG-PFT is trained on 18 flood scenarios forced by spatially and temporally varying design rainfall and a mean high water spring tide in the Gisborne catchment, New Zealand, and evaluated on six other scenarios and Ex-Tropical Cyclone Gabrielle. Results show that TG-PFT accurately reproduces the flooded extent and the values of the fine-grid water depth and flow velocities, while outperforming three existing flood map downscaling models. From a downscaling factor of 2 to 16, the speed-up over the fine-grid simulation rises from 2.78 to 144.79 with no observed decline in performance. We release the paired coarse- and fine-grid flood maps of the water depth and the flow velocities at four downscaling factors as a public benchmark to advance research on flood map downscaling.

---


### 7. [BitECG: Ultra-Compact 1.58-bit Ternary Neural Networks for Real-Time Edge ECG Biometrics](https://arxiv.org/abs/2612.06337)

**<font color=#1a73e8>作者：</font>** Youssef Elmir, Larbi Boubchir  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep learning models for Electrocardiogram (ECG) biometric identification are accurate, but their memory and energy demands are hard to meet on edge hardware. This paper presents BitECG, an ultra-compact 1.58-bit ternary 1D convolutional neural network trained from scratch with quantization-aware training and edge-preserving signal refinements. Hardware feasibility is assessed without accelerator bias on a single-thread CPU benchmark that profiles memory, single-core latency, operation counts, and a theoretical CMOS energy model; identification is evaluated on ECG-ID, CYBHi, and Heartprint. BitECG reaches 88.46% record identification on Heartprint and 81.48% on ECG-ID, within 2.1~points of its FP32 student on Heartprint and 0.7~points above it on ECG-ID under identical whitened record scoring, with record-level EERs of 2.9%/5.1%, and 91.80%--73.21% on CYBHi under its published within-phase protocol (34.85%--41.54% cross-phase), at or near the FP32 baseline throughout. It converts 97.0%--97.8% of FP32 multiply-accumulate operations into ternary bit operations, and needs only 0.15--0.28~MB of weight storage, 17--66~KB of peak activation RAM, and 1.56--2.50~ms per heartbeat at standard width. These results indicate that high-precision continuous ECG biometrics fit within sub-350~KB budgets on microcontroller-class hardware. Nonetheless, the budgets are estimated on a single-thread CPU proxy; validation on physical edge platforms remains future work.

---


### 8. [Improving and Learning to Guide Heuristics for 2-Edge-Connectivity Augmentation: Efficient, Lightweight, and Generalizable](https://arxiv.org/abs/2612.06338)

**<font color=#1a73e8>作者：</font>** Kristijan Verović, Adrian Satja Kurdija, Stjepan Požgaj 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In recent years, improving combinatorial optimization with machine learning has become an active area of research and experimentation. The 2-Edge-Connectivity Augmentation problem, which asks for a minimum-cost subset of candidate edges to add to a graph so that it becomes 2-edge-connected, is a fundamental NP-hard problem with important applications in network reliability and infrastructure design. In this paper, we first improve upon an existing heuristic by integrating structural reductions directly into the solving process while also significantly reducing the time complexity of the reductions. We then introduce the first machine learning approach for this problem, training a lightweight Graph Neural Network (GNN) on 30-node graphs and using its outputs to guide this improved heuristic toward better edge selections. On the unweighted instances, our improved and GNN-guided heuristic reduces the average optimality gap by 68--100\% on out-of-distribution instances of varying sizes for which optima are known, and shows similarly strong empirical improvements over greedy baselines on graphs with millions of nodes. Tests on weighted instances using the reduction-based heuristic guided by the GNN have shown comparable qualitative improvements. We also derive an unsupervised loss function for use in both learning and per-instance optimization, further improving performance. This combination of learned guidance and an improved algorithm establishes a new state-of-the-art heuristic for the 2-Edge-Connectivity Augmentation problem. These results confirm the utility of machine learning in combinatorial optimization and motivate its continued application to classical algorithms.

---


### 9. [OwnPI: Your Own Principal Investigator](https://arxiv.org/abs/2612.06341)

**<font color=#1a73e8>作者：</font>** Zhizhang Yuan, Gaorui Zhang, Jiajun Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI research agents increasingly support tasks across the scientific process, yet coordinating these tasks into a sustained research workflow remains challenging. Here, we present a research agent, OwnPI, designed to achieve end-to-end research from an initial question through the preparation of a scientific manuscript and its accompanying materials. OwnPI currently focuses on neuroscience and closely related areas, and its architecture separates a general research core from domain-specific extensions. The core organizes work into stages, applies iterative produce--review cycles to research objectives, and provides high-level guidance on the overall direction of a project. It also supports the management of research progress, ongoing processes, and plans over long-running research trajectories. The domain-specific extensions include a hierarchical knowledge base and an agent-facing toolkit for brain-data research workflows. Ultimately, OwnPI aims to automate as much of the research process as possible to accelerate the pace of scientific research. The source code and product downloads are available at this https URL.

---


### 10. [Language-Mass Precision: A Measure-Theoretic View of Finite Logs and Infinite Model Languages](https://arxiv.org/abs/2612.06345)

**<font color=#1a73e8>作者：</font>** Paolo Ceravolo, Samira Maghool, Sylvio Barbon Jr  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In process mining, precision assesses how much behaviour permitted by a process model is unsupported by the observed event log. We propose Language-Mass Precision (LMP): a quotient-based measure of model-language precision, defined as the mass of observed traces admitted by the model divided by the mass of the entire model language. These masses are not empirical frequencies and do not constitute a stochastic model of the process. Rather, they are derived from a a fixed, full-support, reference measure that renders language precision well-defined for infinite languages and supports additive trace-level attribution of imprecision. We demonstrate that LMP satisfies the precision axioms of Tax et al. LMP separates precision from fitness, respects language inclusion, penalises overgeneralisation, and remains invariant under model-language equivalence. Under a geometric prior, LMP enables efficient exact computation for regular model languages. Evaluation on three heterogeneous real event logs shows that model rankings are largely stable under trace-prior variations and robust to log subsampling.

---


### 11. [WiREBench: Evaluating AI Agents' Capabilities in Reverse-Engineering Black-Box Applications in the Real World](https://arxiv.org/abs/2612.06370)

**<font color=#1a73e8>作者：</font>** Alexandra Maxwell, Robin Rheem, Mona Wang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> As frontier AI technologies dramatically improve their abilities to perform cyber-security and reverse-engineering tasks, it is critical to rigorously and realistically track their capabilities in these domains. Increased agent capabilities in reverse-engineering software binaries will scale black-box vulnerability discovery, which will have dramatic implications on software security at large. In this work, we present WiREBench, a live benchmark derived from popular real-world mobile applications, to measure agents' end-to-end vulnerability discovery and reverse-engineering capabilities. This benchmark, containing 22 protocols and 61 subtasks, evaluates agents' abilities to identify and exploit historical vulnerabilities in binaries' proprietary network cryptography, via black-box reverse-engineering. To resolve these tasks, agents must chain together binary analysis and complex tool use via dynamic application instrumentation. Beyond benchmarking, we ran WiREBench against 228 protocols used across 628 popular real-world applications, identifying and confirming 63 protocol vulnerabilities in them. These results demonstrate WiREBench's utility not just to assess current agent capabilities, but also as a pipeline for reverse-engineering in the real world.

---


### 12. [Cryptography for Secure Cooperation among AI Agents](https://arxiv.org/abs/2612.06371)

**<font color=#1a73e8>作者：</font>** Elette Boyle, Adam Tauman Kalai, Yael Tauman Kalai  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Cooperation between agents in AI systems can improve safety and efficiency, but communication between agents raises collusion and privacy concerns. Agents may hide information in ordinary-looking messages, and such steganography can be provably undetectable by monitoring. Messages sent between agents expose sensitive user information or enable providers to acquire knowledge and capabilities from one another's models through distillation.
We show how to convert any protocol between agents who can observe and act on a shared environment into a secure one. Our protocol routes all agent messages through a "connector," a simple non-AI program that can be checked for correctness. Each provider registers its model and prescribed randomness in advance. It then accompanies each reply with a "ZK-SNARG," a cryptographic certificate that lets the connector verify that the reply follows the registered computation. Fully homomorphic encryption (FHE) lets providers run their registered models directly on encrypted prompts and intermediate messages.
The combined effect is as if every provider ran its model exactly as registered and then deleted everything it learned from the interaction, with no need to trust the providers. What remains are inherent risks, those in the final output or actions of the models as registered. Besides showing how to apply these cryptographic tools, we adapt definitions of collusion-free secure multiparty computation to define security for multi-agent protocols in which agents can observe and act on a shared environment.

---


### 13. [Robust Post-Quantum Watermarking for Diffusion Models Using Tree-Ring Latent Embedding](https://arxiv.org/abs/2612.06380)

**<font color=#1a73e8>作者：</font>** Khushi Dixit, Siba Sundar Panda, Vishakha Bhandari 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Generative AI models, particularly diffusion models, have made it possible to produce increasingly realistic images. However, determining the origin and authenticity of generated content remains a challenge. This paper presents a post-quantum secure in-generation watermarking framework for diffusion-based image synthesis. Unlike conventional watermarking methods that modify an image after generation, the proposed approach embeds watermark information directly into the generation process. The framework uses the Discrete Cosine Transform (DCT) to represent the watermark, while Reed-Solomon error correction coding (ECC) provides redundancy for payload recovery and integrity verification. The watermark payload is encrypted using ML-KEM-768 to protect it against potential attacks from both classical and quantum computers. The encrypted bits are embedded in the Fourier domain of the diffusion model latent using a differential tree-ring strategy. Each bit is represented through a comparison between frequency-domain signal groups and corresponding reference groups, allowing blind extraction using a secret key. Experimental evaluation shows a peak PSNR of 41.67 dB and an SSIM of 0.97. The framework also demonstrates low bit error rates and consistent error correction verification across different signal processing and geometric attacks, indicating its ability to preserve watermark information and support image ownership verification.

---


### 14. [Clustering-Based Real-Time Traffic Accident Prediction with Explainable AI for Improved Risk Assessment](https://arxiv.org/abs/2612.06381)

**<font color=#1a73e8>作者：</font>** Mohamed Mouaici, Fr{é}d{é}ric Royet  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> This paper presents a novel approach for real-time traffic accident prediction that leverages a clustering-based methodology and integrates multiple data sources, including historical accident records, traffic conditions, weather information, and road infrastructure characteristics. The proposed system identifies accident-prone zones by analyzing geospatial patterns in accident occurrences and clusters these zones based on multi-criteria similarities. Subsequently, six predictive models are trained separately on each cluster to capture context-specific risk factors. The performance of the cluster-based models is evaluated against a global model trained on the entire dataset, showing that specialized models outperform the global model in detecting accident occurrences, with significant improvements in recall and F1-score. Further, the generalization ability of the approach is assessed by predicting accident occurrences in previously unseen zones, demonstrating the effectiveness of the clustering approach. To enhance interpretability, the integration of LIME (Local Interpretable Model-agnostic Explanations) is proposed to provide textual explanations for each prediction, supporting informed decision-making and proactive accident prevention.

---


### 15. [Ani4D: Animatable 4D Mesh Reconstruction from Monocular Video](https://arxiv.org/abs/2612.06393)

**<font color=#1a73e8>作者：</font>** Angel Y. He, Andrea Vedaldi, Zeren Jiang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing animatable 3D assets from video is fundamental to 3D content creation. Recent feed-forward video-to-4D methods efficiently reconstruct motion through vertex-based deformation, but often distort rigid parts, stretch geometry, and fuse nearby parts. Skeletal animation offers a structured alternative, yet diverse skeleton topologies and scarce animated 3D data make learning across objects challenging. Our key insight is that rigged image-to-3D models pretrained on large-scale static data provide generalisable geometric and articulation priors useful for video-conditioned skeletal animation. Building on these priors, we introduce Ani4D, which predicts posed geometry and skeletons across frames, then recovers joint transformations on the asset's kinematic tree and applies linear blend skinning to produce structurally consistent animations. When no asset is given, an off-the-shelf generator and rigger produce one from the first frame, enabling video-only reconstruction of a rigged asset and its motion. To overcome 4D data scarcity, we develop an agentic pipeline that curates existing animations and generates and validates new motions, yielding 15,100 clips (4,400 agent-generated). On both our AniBench benchmark of 50 clips with unseen skeletons and four viewpoints each, and the existing MeshBench in the video-only setting, our method outperforms prior video-to-4D approaches across multiple metrics while better preserving part rigidity. Project page: this https URL .

---


### 16. [Discovering 3D Symmetries via Geometric Consistency](https://arxiv.org/abs/2612.06421)

**<font color=#1a73e8>作者：</font>** Nicolás Violante, Thibault Groueix, Thomas Leimkühler 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Symmetries are transformations that map a shape, or a subregion of it, into itself. We exploit this general geometric definition to detect reflective and rotational symmetries, global and partial, without any symmetry annotation. For partial symmetries, both the symmetry and its region of validity must be estimated. Our key observation is that, on a point cloud, both can be jointly represented and optimized using superquadric primitives that define the regions of validity and symmetry transformation. Together with an image-to-3D model we can detect 3D partial and global symmetries from a single image. We also use this definition as an unsupervised loss to train a feedforward detector of global 3D symmetries from single images, using synthetic renderings paired with complete point clouds for training. While this feedforward method does not require annotated symmetries for training, it outperforms existing supervised methods.

---


### 17. [Phantom Robustness: Gradient Evaluations Give False Assurance for Motion-Vector Detectors of AI-Generated Video](https://arxiv.org/abs/2612.06432)

**<font color=#1a73e8>作者：</font>** Mert Onur Cakiroglu, Elham Buxton, Mehmet Dalkilic 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Platforms screen uploads with detectors of AI-generated video, which adversaries evade by altering clips. Detectors that read a video codec's motion vectors are cheap enough to screen every upload. Their robustness is measured with gradient attacks through a differentiable proxy of the codec. We show that this evidence gives false assurance. On the motion-vector branch of a recent detector, the standard evaluation reports that 50% of flagged clips stay flagged when each pixel may change by one gray level. A search that reads only the scores leaves 14% with 1,000 uploads per clip, and all our attacks leave 0%. The cause is the proxy's direction. On this detector, every proxy that we built lowers the score about as much as its negation, so each checked clip is a lottery ticket. The gap follows the proxy, not the codec. It appears on a differentiable detector given an equally poor proxy, and it vanishes on a quantizing detector with an accurate proxy. If a platform parses uploads instead of re-encoding them, choosing the encoder's settings evades 48% to 100% of flagged clips without optimization. Our odds test measures a proxy's direction before any attack, with about 330 queries per clip. Its verdicts, frozen in advance, held on two detectors. A robustness number measured through a proxy is only as trustworthy as the proxy's direction. Code and weights: this https URL

---


### 18. [The NullSpace Attack: Adversarial Perturbations Hiding in Error Codes, a Cryptographic Defense, and a Case Study on Spacecraft Systems](https://arxiv.org/abs/2612.06438)

**<font color=#1a73e8>作者：</font>** Jude Ramanan  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> It is an established practice in cyber-physical systems such as satellites to couple AI-based classifiers with error codes on communication links. The naive conjecture is that the code's integrity check, which can identify modifications that push a message outside the codespace, helps protect the ML models from adversarial attacks. We show that this is not only false, but that the algebraic structure of the codes can in fact guide an adversary. We introduce the NullSpace attack, a class of adversarial perturbations generated from a modified Projected Gradient Descent (PGD) algorithm that preserves mathematical properties, such as lying in the null space of a parity-check matrix. This allows attackers to perform adversarial attacks while passing syndrome verification. We prove that any combination of static linear integrity functions, public or hidden, is vulnerable. To address this, we propose a defense which we call Adversarial-ML-Resistant Channel Coding (AMRCC), a keyed cryptographic interleaver leveraging a Fisher-Yates shuffle that sits between quantization and encoding. Security of the detector's decision reduces to its robustness to random bit flips and to pseudorandom function (PRF) indistinguishability. We empirically demonstrate the attack, defense, and key-randomized certified robustness on simulated satellite downlinks and low-Earth-orbit (LEO) federated learning constellations with experiments using NASA's SMAP/MSL models and datasets and ETSI standardized DVB-S2 LDPC codes. Against attackers who do not see the frame, results show that AMRCC reduces success at equal information weight from 100% to less than 5% on 46 of 50 evaluated anomaly-configuration cells with zero link-budget overhead.

---


### 19. [Variance Path Diffusion: Per-Region Noise Schedules for Inpainting and Motion In-Betweening](https://arxiv.org/abs/2612.06453)

**<font color=#1a73e8>作者：</font>** Seong Jong Yoo, Vaishnavi S Patil, Joseph JaJa 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Diffusion models corrupt each coordinate on a single, predefined noise schedule, yet most conditional tasks, such as inpainting, local editing, and motion in-betweening, require noise levels that differ across space and time. Existing methods specify such region-wise schedules separately for each task. We study the problem by treating the variance as a random variable. Variance Path Diffusion (VPD) models the cumulative noise as a Gamma process pinned in expectation to a nominal schedule, making variance allocation a free design variable. We show that under a shared rate, a well-behaved low-noise regime forces the path to be nearly deterministic, and repair it with a Time-Varying-Rate (TVR) construction based on Beta thinning, which restores admissible VPD properties while leaving the marginals intact, and show that the randomness of the path is bounded and empirically does not affect quality. What remains is structure. A single allocation parameter $\gamma$, applied at sampling time to one model trained once, spans unconditional generation, editing, and inpainting. VPD covers temporal allocation for motion. VPD achieves the lowest or tied all-joint keyframe error on HumanML3D in-betweening, and sets a new state of the art for inpainting on FFHQ, LSUN Bedroom, and ImageNet.

---


### 20. [Few-shot Task Learning via Compositional Concept Inference](https://arxiv.org/abs/2612.06459)

**<font color=#1a73e8>作者：</font>** Hanming Ye, Yiding Song, Yilun Du  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Humans can learn new tasks from just a few demonstrations. Prior methods like behavior cloning struggle to replicate this ability because they imitate demonstrations without learning the underlying concepts, such as goals, positional relations, and constraints. To address this challenge, we propose COIN, an approach that solves novel tasks by inferring familiar concepts from contextual demonstrations then composing them. We implement this approach with a diffusion model, and show that it is effective at few-shot learning across diverse domains. On tasks including object rearrangement and goal-oriented navigation, COIN recombines previously seen concepts to solve novel tasks at inference time. On the LIBERO robotics benchmark, COIN achieves a 96.6% average success rate on LIBERO-90, matching pretrained policies such as $\pi_0$ with roughly $7\times$ fewer parameters. When fine-tuning on unseen tasks with limited demonstrations, COIN outperforms baselines by an increased margin, highlighting the advantage of concept inference over end-to-end policy adaptation in the few-shot regime. The website and code for this paper can be found at this https URL.

---


### 21. [Bridging the Training-Inference Gap in Steady-State Solar Wind Neural Surrogates](https://arxiv.org/abs/2612.06461)

**<font color=#1a73e8>作者：</font>** Reza Mansouri, Vignesh Kumar Pandian Sathia, Sukirti Bhattarai 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine learning surrogates offer a computationally efficient alternative to physics-based solar wind simulations. However, autoregressive models can accumulate errors because their predictions become inputs to subsequent steps. In this work, we investigate push-forward training for an autoregressive Spherical Fourier Neural Operator (SFNO) that propagates steady-state solar wind radial velocity from $30\,R_{\odot}$ to $\approx 1$ AU. Unlike teacher forcing, which uses ground-truth inputs during training, push-forward training progressively exposes the model to its own predictions. Experiments using the Magnetohydrodynamics Algorithm outside a Sphere (MAS) model's simulation data show that push-forward training substantially reduces prediction error and improves spatial agreement compared with teacher forcing and the physics-reduced baseline model, Heliospheric Upwinding eXtrapolation (HUX). The results demonstrate that training with model-generated inputs can improve the stability of autoregressive neural surrogates for long-range solar wind propagation. The source code and additional visual results are available at this https URL.

---


### 22. [AutoG2P: Efficient and Automated Sentence-Level Grapheme-to-Phoneme Annotation for Low-Resource Languages with Persian as a Case Study](https://arxiv.org/abs/2612.06464)

**<font color=#1a73e8>作者：</font>** Mehrdad Naderi, Mohammadreza Molavi, Mohammadsadegh Safari 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The Grapheme-to-Phoneme (G2P) conversion task, which entails transforming a written text into its corresponding phonemic representation, is integral to enhancing the performance of Text-to-Speech (TTS) and Automatic Speech Recognition (ASR) systems. Despite significant progress in G2P methodologies for high-resource languages, this task remains a considerable challenge for low-resource languages, such as Persian, which possess distinct linguistic characteristics. Persian presents several complexities, including disparities between formal and informal language registers, the prevalence of homographs, the positioning of the Kasre Ezafe, and inconsistent use of the half-space character. These features undermine the effectiveness of traditional lexicon-based and rule-based G2P methods, underscoring the necessity for more robust, context-aware approaches. This study introduces a novel framework for automatically generating sentence-level G2P data by leveraging paired speech and grapheme inputs. The proposed methodology involves converting speech into phonemic sequences, applying quality-based filtering to refine the output, and constructing a high-quality phonemic corpus. The resulting dataset is employed to train an end-to-end G2P model designed to address Persian's specific linguistic challenges without reliance on supplementary modules. Experimental evaluations demonstrate the efficacy of the proposed approach in resolving the intricacies of Persian G2P conversion, delivering accurate and efficient phonemic representations. This research offers a scalable G2P solution for low-resource languages with significant implications for advancing TTS and ASR technologies.

---


### 23. [Chopper: A Merchant-Level Payment Transformer for Credit Card Fraud Detection](https://arxiv.org/abs/2612.06476)

**<font color=#1a73e8>作者：</font>** Claudio Salvatore Arcidiacono, Ryan C. G. Chaves, Roman Y. Enzmann 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Every card payment processed by a payment service provider must be screened for fraud before it is authorized. Many fraud patterns, such as card-testing bursts and identities reused across unrelated cardholders, only emerge from the stream of payments received by a merchant, and are difficult to capture with per-payment engineered features. In this paper, we present Chopper, a transformer-based model that is pre-trained on merchant-level payment sequences and fine-tuned for credit card fraud detection. Chopper alternates attention within and across payments through a small set of summary tokens per payment, and it introduces two components tailored to payment data: 1) a within-sequence rank tokenization that exposes the repetition of high-cardinality identity attributes, such as card numbers, exactly and with a vocabulary independent of their cardinality; and 2) a leakage-free sequence construction that pairs the merchant's recent payments with a fraud-enriched historical context. On an out-of-time month of approximately 5M payments, Chopper improves over a gradient-boosted tree baseline, whose engineered features include more than 300 context features computed over the same sequences, by 105% in PR-AUC, and by 27% in recall and 12% in partial ROC-AUC at 1% false positive rate.

---


### 24. [Mimicking Human Solving Techniques for the Rubik's Cube](https://arxiv.org/abs/2612.06477)

**<font color=#1a73e8>作者：</font>** Pranav Azad, Eren Bilen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Shortest-path solvers of the Rubik's Cube explore move combinations beyond what a human can reason through during a solve. In this paper, we introduce Kybos, a neural-network system trained on recorded human solves of the 3x3 Rubik's Cube. For a given scramble, Kybos predicts a solution path and assigns a time to each turn from predicted phase durations. The results show that Kybos solved 98.13% of the random-state scrambles. The solution paths provided by Kybos were closer to recorded human solves in length and consecutive-face patterns than those produced by an exact shortest-path algorithm. Median lengths were 84 turns for Kybos, 82 for the human solver, and 18 for the shortest-path algorithm. The difference in consecutive-face patterns from the human solves was smaller for Kybos (RMSE 0.024) than for the shortest-path algorithm (RMSE 0.152) or DeepCubeA (RMSE 0.131).

---


### 25. [TimelyAD: Audio Description Generation with Spoken-Time Awareness](https://arxiv.org/abs/2612.06481)

**<font color=#1a73e8>作者：</font>** Balaji Darur, Divy Kala, Amanmeet Garg 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Audio descriptions (ADs) let blind and low vision audiences follow a film by narrating what is on screen in the pauses between dialogue. A good AD is not only accurate, but is also well placed. It is heard close to the moment it describes, and ends before the next dialogue line begins. Until recently, most methods assumed knowledge of when each AD is spoken and saw only a few seconds of video around it. Instead, professional describers decide when each description is spoken, and what is described with a sense of how long it takes to say. We present TimelyAD, a model that writes all the ADs of a few minute video in a single sequence while keeping the full video, its timestamped dialogue, and the earlier ADs in context. Thus, it jointly decides what to describe, when to speak, and how to say it in the available time. TimelyAD achieves time awareness by predicting special time budget tokens that estimate the time to next dialogue before every AD word. While other methods trade off talking over dialogue against speaking less, TimelyAD strikes the best balance between the two. The time constraint also improves AD content for both segment and video level evaluation and TimelyAD sets a new state of the art on CMD AD and REFRAMED, achieves the best zero shot results on MAD Eval, and is competitive with proprietary frontier models on MTG AD.

---


### 26. [MemCWM: Memory for Revisits in Code World Models](https://arxiv.org/abs/2612.06486)

**<font color=#1a73e8>作者：</font>** Duy Le Dinh Anh, Tingting Liao, Dequan Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A code world model keeps its world as code and renders it with a video model through a proxy of depth and semantic classes. Structure persists in the code, but appearance exists only in the frames the renderer generated, and the renderer sees only a few seconds of them: when the camera returns to a facade, the proxy says where it is, but not what it looked like. A code world model needs no estimated geometry to remember: the proxy gives depth for every pixel, and the camera is part of the state. MemCWM lifts each pixel of the frame being rendered with its proxy depth, projects it into keyframes the renderer generated, and keeps the colour where a keyframe saw the same surface. The result is written into the reference channel the renderer already reads: no added attention tokens, no trainable module, no per-scene optimization. A revisit gate shows memory only on surfaces that have left the recent past or are now seen from much farther. We build it into a causal, four-step renderer on LTX-2.3 and render CARLA-Revisit with ground truth for both visits. There, memory lowers the renderer's LPIPS to its own first visits from .542 to .474 at 8% extra cost and keeps it closer to ground truth than every runnable baseline. Reading memory through the coarse proxy does nearly as well as through exact depth, and memory does better than doubling the renderer's history at about a seventh of the extra time. Back at the start of a walk round a block, memory restores the close view the renderer drew two minutes earlier, which its recent, distant views of the place could not keep.

---


### 27. [Governing Dynamics of Asymmetric Trust Evolution in Multi-Agent Systems: Evidence, Inference, and Reliance](https://arxiv.org/abs/2612.06489)

**<font color=#1a73e8>作者：</font>** Abir Hadi  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Dependable multi-agent collaboration requires evidence for deciding whose contributions, reports, and evaluations to use and under what conditions. We investigate how directed, context-specific trust boundaries evolve as assessments inform reliance and reliance can change subsequent evidence or effective capability. Conditional analysis bounds failure-detection delay in assigned tasks and characterizes partial identification under selective retention. Under a restricted observation model, distinct latent reliabilities can generate identical distributions of observable histories and reliance decisions, even with perfect verification. A separate deterministic two-delegate model admits locally asymptotically stable asymmetric equilibria with unbiased equilibrium assessments when allocation feedback is sufficiently strong. In a controlled investigation with equal stationary delegate reliabilities, initial disagreement under common supplied evidence is consistent with different estimation conventions. Immediately after native compaction, 43 of 44 paired estimates from compacted assessors remain unchanged at reported precision; the matched contrasts do not observe a subsequent reassessment after differential verified evidence. In exploratory heterogeneous collaboration on three selected CORE-Bench tasks, all four selected answers are correct under archived grading, while records reveal discrepancies between executed and retrospectively reported contributions and unequal delivery of successful checks. The results establish conditional limits on identifying reliability from collaboration records and distinguish informational asymmetry from allocation-sustained capability asymmetry. They connect the interpretation of collective performance to the changing evidential basis for continued reliance and motivate investigating how asymmetric trust boundaries support dependable collaboration.

---


### 28. [Retrofitting CHERI Pure-Capability Hardware Security to Legacy x86-64 Binaries](https://arxiv.org/abs/2612.06491)

**<font color=#1a73e8>作者：</font>** Po-An Chen, Michael Franz  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Much of the world's critical infrastructure runs on legacy software binaries that can no longer be properly maintained, and until a replacement is built, these systems remain exposed to exploitation even when known bugs are present.
We present Xstacy, the first system that retrofits security to legacy binaries by cross-compiling them to an instruction set architecture with native hardware support for spatial and temporal memory safety. Xstacy takes legacy x86-64 ELF binaries and cross-compiles them to CHERI-RISC-V and Arm Morello. Memory bugs in the original program are preserved, but the protections of the target hardware trap or contain their exploitation.
Porting software onto CHERI has typically required source-level programmer decisions to explicitly deploy memory capability constructs. Our approach instead uses a target-agnostic capability-recovery method that operates at the LLVM IR level and is compatible with stock CHERI LLVM backends. Xstacy uses this technique on LLVM IR that was recovered by binary lifting, but the general approach may also be beneficial when source code is available.
Our prototype retrofits hardware-protected memory capabilities to stripped x86-64 binaries at a 2.39x geomean runtime overhead over the underlying recompilation framework on physical CHERI Arm Morello hardware, offering a viable "drop-in" path for vulnerable legacy binaries until a full replacement exists.
We address three questions: (1) Is it feasible to translate unsafe memory operations into hardware-protected pure-capability CHERI semantics? (2) What information must be recovered, and how? (3) What gap remains between automatically created capabilities and programmer-specified source-level constructs?

---


### 29. [Revisiting Doob's Lagrangian for Underdamped Langevin Dynamics](https://arxiv.org/abs/2612.06495)

**<font color=#1a73e8>作者：</font>** Trung Nguyen, Chandrajit Bajaj  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The Transition Path Sampling (TPS) problem in computational chemistry asks for the most probable transition paths between two molecular conformations. Du et. al. (2024) show that TPS is equivalent to a variational problem that can be solved approximately and efficiently using a Gaussian parameterization. However, under underdamped Langevin dynamics (ULD), their parameterization violates both the kinematic constraint (velocities equal the derivatives of positions) and the boundary constraints (transition paths start and end at given conformations). These violations, in turn, might affect the quality of the output paths. Building on Du et. al. (2024)'s construction, we develop a parameterization that retains efficiency and respects constraints. Our key innovations are necessary and sufficient conditions for a parameterization to be a feasible candidate solution of the variational problem. For practitioners, our construction eliminates the need to choose two hyperparameters: the covariance floor and the artificial spatial diffusion coefficient. Our construction generalizes to mixture-of-Gaussian approximations. Numerical examples agree with the theory and demonstrate improvements of the new construction.

---


### 30. [CanvasDrift: Ultra-High-Resolution Generation with Few-Step Diffusion Models via Cross-Scale Self-Verification](https://arxiv.org/abs/2612.06508)

**<font color=#1a73e8>作者：</font>** Yuyao Zhang, Junwei Zhou, Yu-Wing Tai  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Few-step diffusion models generate images and videos quickly, but their resolution is often limited. High-resolution generation is challenging because the model must preserve the overall scene while producing fine details across a much larger canvas. Existing training-free methods combine predictions at different scales, but often rely on repeated refinement across denoising steps, which few-step models cannot afford. We present \textbf{CanvasDrift}, a training-free framework that resolves conflicts between global structure and local details within each sampling step of a frozen generator. It generates a coarse prediction to capture the overall scene and local predictions on finer grids to recover details. The generator's intermediate features are then used to identify inconsistent local content, which is replaced with coarse-guided predictions. Finally, cross-scale consistency drift updates a shared canvas using the verified predictions rather than simply averaging them. All operations take place in latent space, allowing fine details to follow global semantics without being restricted to the coarse prediction. On the same backbone, CanvasDrift produces more realistic details than competing scaling methods, with the best FID and patch FID and the spectral slope closest to that of real images, while generating a 4K image in about 20 seconds. With only four steps and no training, it is also comparable to native 4K and fine-tuned systems. It also extends to video and reference-guided generation.

---


### 31. [Experimental Observations on the Impact of MAC Constructions on IEC 61850 GOOSE Performance](https://arxiv.org/abs/2612.06511)

**<font color=#1a73e8>作者：</font>** Georgios Michail Makrakis  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The GOOSE protocol, used for time-critical communication in electrical substation automation systems, is an important component of cyber-physical electrical infrastructure. The original GOOSE communication mechanism does not provide cryptographic message authentication, and given the criticality of substation operations, there is a need to add this protection with minimal operational impact. IEC 62351-6 provides a standardized way to accommodate this by introducing a security extension field for GOOSE that supports message authentication and integrity protection using Message Authentication Codes. In this work, we experimentally evaluate the computational impact of various MAC constructions in the context of IEC 62351-6. Our observations demonstrate that the keyed BLAKE2s consistently exhibits the lowest measured mean delays across all evaluated frame sizes and devices, followed by ASCON-MAC and HMAC-SHA256. To facilitate reproducibility, we publicly share the raw measurements, source code, and experimental setup, enabling the research community to evaluate, replicate, and extend our work.

---


### 32. [Reinforcement Learning by Change of Measure: A BSDE Perspective for Generative Policies](https://arxiv.org/abs/2612.06512)

**<font color=#1a73e8>作者：</font>** Zihao Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Online reinforcement learning with generative policies requires translating scalar critic values into changes in the multi-step stochastic dynamics that generate actions. Existing online generative-policy methods typically focus on actor-side objectives based on value reweighting, importance sampling, or critic action gradients. We seek a unified formulation that also identifies the soft continuation value used in the Bellman update. We introduce a BSDE-based actor--critic formulation for online RL with generative policies. An offline generative policy defines a fixed reference process, and critic-induced improvement is recast as a controlled change of its path law toward the desired Gibbs endpoint distribution. Under the reference law, the Gibbs endpoint tilt defines a positive martingale whose logarithm satisfies a quadratic backward stochastic differential equation (QBSDE). This QBSDE couples the soft Bellman continuation with the actor's Doob--Girsanov drift correction. This equivalence converts Boltzmann policy improvement into a QBSDE estimation problem under the reference process. Building on this principle, we develop Value-Only BSDE-Controlled Diffusion Policies (VBCDP), which learns the value and policy drift directly from scalar critic evaluations without requiring critic action gradients. Controlled experiments recover analytic Gibbs--Doob solutions, while results on six DeepMind Control Suite tasks show consistent improvement over matched frozen references, with mean gains of $13.5\%$-$63.2\%$, and competitive performance against modern generative-policy baselines.

---


### 33. [Aggregate Hash-Based Signatures via Deterministic QUASI](https://arxiv.org/abs/2612.06526)

**<font color=#1a73e8>作者：</font>** Maksym Ioffe, Dahlia Malkhi, Benjamin Marsh 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We present deterministic constructions of QUASI, a hash-based, post-quantum aggregate signature primitive over pre-validated statements. Surprisingly, each party can authenticate as few as one byte while a group attests to the whole input statement. Combining error-correcting codes with deterministic coordinate assignments, we obtain a range of tradeoffs between the number of participants, contribution size, and computational effort. For a $32$-byte statement, our constructions require only two authenticated bytes per party with $70$ parties, or one byte with $94$ parties or more. A complementary construction reduces codeword length and encoding cost at the expense of larger per-party contributions. All constructions use independent keys and require no trusted setup or interactive preprocessing.

---


### 34. [FRED: Refining Coarse Features for Dense Feature Upsampling without Dense Feature Targets](https://arxiv.org/abs/2612.06530)

**<font color=#1a73e8>作者：</font>** Xiaoqiong Liu, Weishi Shi, Heng Fan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feature upsampling converts coarse vision foundation model (VFM) features into dense representations for pixel-level tasks, yet two challenges remain. First, pixel-level VFM features are not directly observed. Methods that construct dense pseudo-targets from coarse features can provide useful spatial guidance, but regressing these targets may suppress fine-scale variation that is absent from the supervision. Second, image-guided upsamplers often form dense features largely through spatial mixing of coarse tokens, leaving limited opportunity to adapt the source representation before densification. To address these issues, we introduce FRED, a feature upsampling framework that combines a lightweight local token refiner with supervision tailored to partial observations. Specifically, the refiner first adapts the coarse representation before upsampling, while supervision follows a simple principle of preserving feature values where they are observed and supervising properties and relations where they are not. Extensive experiments across backbones and upsampling architectures show that, FRED consistently improves fine-grained boundary-sensitive representation and downstream video propagation performance, with gains of up to $10.89$ points in boundary mIoU and $8.75$ J\&F on DAVIS. These results demonstrate the effectiveness of jointly refining coarse representations and exploiting partial observations to guide high-quality feature upsampling. Code will be released.

---


### 35. [Contextual Acceptability of Actions for Multiuser Cloud Privacy and Security](https://arxiv.org/abs/2612.06537)

**<font color=#1a73e8>作者：</font>** Eman Alhelali, Kopo Marvin Ramokapane, Marwan H. Alhelali 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Cloud computing has revolutionized the way users collaborate by enabling users to seamlessly work on shared resources. However, it can lead to privacy- and security-related multiuser conflicts (MCs). For instance, collaborators might restrict access to a shared file without other members' consent. While prior work has identified conflict-triggering actions, the specific contextual conditions under which these conflicts are more likely to occur remain underexplored. In this paper, we conduct a large-scale vignette study (n=1,000) examining how contextual factors influence the acceptability of collaborative cloud actions -- sharing, editing, deleting, and restricting access. We quantify the differential impact of contextual factors and extract generalizable decision tree rules that can inform default settings and conflict detection mechanisms for cloud platforms.

---


### 36. [GraLagGS: Physics-Aware Graph Lagrangian Dynamics for Predictive 3D Gaussian Splatting](https://arxiv.org/abs/2612.06543)

**<font color=#1a73e8>作者：</font>** Shogo Sato, Shoichiro Takeda, Takuhiro Kaneko 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dynamic 3D Gaussian Splatting (3DGS) enables high-quality reconstruction of time-varying scenes, but reliable extrapolation remains challenging. As one promising approach, LagrangeGS improves extrapolation by modeling Lagrangian dynamics of Gaussian particles to ensure physical consistency. between particles; LagrangeGS often shows low-quality reconstruction during extrapolation. However, the resulting dynamics may not strictly follow Lagrangian dynamics because it assumes independent-particle dynamics for computational tractability and applies post-hoc alignment to consider relationships between particles, leading to low-quality and physically-inconsistent extrapolation. To follow Lagrangian dynamics, we propose GraLagGS that exploits a Lagrangian graph neural network (L-GNN) to model Lagrangian dynamics of Gaussian particles while naturally considering the particle relationships via its graph structure. A naive approach exploiting a L-GNN is to assign each particle as a single node in a graph, but it is computational intractable due to the large number of particles ($\sim$$10^4$ particles). Therefore, GraLagGS constructs a lightweight graph with $\sim$$10^2$ control nodes through our graph initialization and topology optimization. Consequently, GraLagGS enables to follow Lagrangian dynamics well and improves extrapolation with a practical computational tractability. Experiments demonstrate that GraLagGS outperforms LagrangeGS in extrapolation across three benchmarks, while also supporting time reversal and counterfactual physics-based editing.

---


### 37. [Foundation Modeling for Payment Intelligence](https://arxiv.org/abs/2612.06555)

**<font color=#1a73e8>作者：</font>** Yuehan Qin, Yingtong Dou, Chenxiao Yu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Decision-making in payment increasingly relies on heterogeneous transaction data, including text, graphs, tables, and temporal sequences. Building intelligent systems that can understand, reason over, and forecast within transaction-centric environments has become a central challenge in payment AI. Recently, Payment Transaction Foundation Models (PTFMs), driven by large-scale pretraining and diverse model architectures, have shown strong potential across payment and banking tasks such as fraud detection, user modeling, and transaction representation learning. Their emergence marks a shift from task-specific machine learning models toward more unified foundation models for payment intelligence. This paper provides a comprehensive review of PTFMs from a data-centric perspective. We first discuss major payment transaction data modalities, including textual, graph, tabular, and temporal sequence data. We then examine how different foundation model architectures and learning paradigms address the characteristics and challenges of these data-task settings. Finally, we discuss key challenges and future directions toward building unified, robust, and trustworthy PTFMs.

---


### 38. [Optimal Regret-Inference Tradeoffs in Bandits: A Geometric Characterization](https://arxiv.org/abs/2612.06557)

**<font color=#1a73e8>作者：</font>** Wanteng Ma, T. Tony Cai, Yuting Wei  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In online decision-making problems, regret minimization and uncertainty quantificationvplace competing demands on the same policy: low regret favors near-optimal actions, whereas short confidence intervals require information along inferential directions that may incur large regret. While this tension has been observed in several settings, a general characterization has remained elusive. This paper provides the first unified characterization of this tradeoff under the general stochastic bandit framework. We establish a geometric lower bound on the product of the square root of expected regret and the expected length of confidence intervals with specified coverage. For linear functionals of the reward function, this bound is determined by a regret-priced separation coefficient, which measures how much the target can vary under local perturbations that are difficult to distinguish given the policy's regret budget. We instantiate this lower bound for two-armed and K-armed bandits, fixed-action evaluation, and linear bandits, and its extension to Hölder-smooth nonparametric bandits yields a smoothness-dependent power of regret in the corresponding product bound. In each setting, we construct procedures that attain these lower bounds over explicit ranges of target interval lengths, up to constants and confidence-level factors. Together, these results show how the geometry of the action space, the reward class, and the inferential target jointly determine the regret required for valid uncertainty quantification.

---


### 39. [HyperCryptis: A Separation Logic for Indistinguishability in the Dolev-Yao Model](https://arxiv.org/abs/2612.06558)

**<font color=#1a73e8>作者：</font>** Chandradeep Dey, Arthur Azevedo de Amorim  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Cryptographic protocol verification in the symbolic model in the style of Dolev and Yao has been widely successful in verifying the security of large-scale real-world protocols. Cryptis, a logic based on the Iris separation logic framework, is a recent tool in this space, bringing modular verification of protocol components and composite verification with application-level properties proved in other Iris-based logics.
In this paper, we present HyperCryptis, an extension of Cryptis based on Iris and ReLoC, a logic for program equivalence in the logical relations paradigm. We provide a mechanically checked implementation of the HyperCryptis logic in Rocq. We demonstrate HyperCryptis on IND-CPA and IND-CCA2 for randomized public-key encryption, real- or-random secrecy of the Needham-Schroeder-Lowe (NSL) session key, vote privacy for an election with any number of voters and candidates, and a key-value store running over an NSL session whose order of writes is hidden from the attacker.
HyperCryptis brings stronger security properties, such as indistinguishability, to the interactive theorem-proving approach to the Dolev-Yao model. Our framework allows proving the equivalence of protocol runs compositionally and modularly for any number of participants, with concurrent sessions and diverging control flow, and in the presence of an active Dolev-Yao adversary.

---


### 40. [SirenScene: Evaluating Video World Models in Emergency-Vehicle Scenarios](https://arxiv.org/abs/2612.06567)

**<font color=#1a73e8>作者：</font>** Yang Chen, Yicheng Zhu, Tianmu Zhao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent video world models can generate visually convincing driving scenes, but their ability to reproduce realistic traffic interactions remains uncertain. In particular, it is unclear whether these models can capture how surrounding vehicles adapt their behavior when an event changes their driving obligations. We investigate this question through emergency-vehicle (EMV) encounters, where appropriate responses depend on warning signals, road geometry, and the positions of nearby vehicles. We introduce SirenScene, an image-to-video benchmark containing eight CARLA scenarios with controlled emergency conditions and simulation-grounded road geometry. For conditions involving an EMV, matched inputs share the same initial frame and differ only in the description of its lights and siren without specifying how surrounding vehicles should respond. We develop a map-based evaluation pipeline that reconstructs vehicle movements from generated videos and assesses three dimensions: visual plausibility, traffic realism, and physical consistency. The evaluation is validated using scripted CARLA trajectories and supported by reference interactions from SUMO-CARLA co-simulation. Across ten open-weight models and 1,160 generated videos, activating the EMV's lights and siren produces no statistically distinguishable improvement in strict yielding in the chase-camera view (paired difference -0.004, 95% CI [-0.026, 0.017]). These results reveal a gap between generating emergency-vehicle scenes and generating the corresponding traffic responses.

---


### 41. [AGI-Coop: A Real-World Air-Ground-Infrastructure Cooperative Perception Dataset](https://arxiv.org/abs/2612.06581)

**<font color=#1a73e8>作者：</font>** Tianheng Zhu, Yumeng Bai, Zhenhao Wang 等 17 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing cooperative perception (CP) systems primarily rely on ground vehicles and roadside sensors, whose coverage is constrained by occlusions and fixed deployment locations. Unmanned aerial vehicles (UAVs) are promising complements to ground agents by providing flexible bird's-eye viewpoints with broader coverage and reduced occlusions. However, multimodal, multi-agent CP involving both ground and aerial sensing units remains underexplored. To bridge this gap, we introduce AGI-Coop, the first real-world Air-Ground-Infrastructure CP dataset collected at a signalized urban intersection using two instrumented vehicles, one roadside infrastructure, and two UAVs operating in hovering and escort modes at different altitudes. The dataset comprises 54K synchronized multi-agent frames with over 3.6M annotated 3D bounding boxes, including 163K LiDAR sweeps from three ground agents and 84K UAV images. A photogrammetry-based alignment pipeline accurately registers UAV imagery with ground sensor observations in a shared metric frame. We provide benchmarks of representative ground-level and air-ground CP methods across diverse agent configurations and fusion strategies. Results highlight the strength of cooperative agents and the complementary benefits of UAV observations. A sample dataset of AGI-Coop is available at this https URL. The full dataset and codebase will be publicly released upon publication.

---


### 42. [CarlAnomaly: A Large-Scale Multimodal Anomaly Detection Benchmark for Autonomous Driving](https://arxiv.org/abs/2612.06583)

**<font color=#1a73e8>作者：</font>** Konstantin Kirchheim, Theo Langer, Max Peter Ronecker 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Anomaly detection is essential for safe autonomous driving, yet existing benchmarks provide limited support for evaluating rare, diverse, and temporally evolving edge cases. We introduce CarlAnomaly, a large-scale synthetic benchmark for multimodal anomaly detection in autonomous driving. Generated in CARLA, CarlAnomaly provides synchronized RGB, depth, segmentation, LiDAR, GNSS, IMU, weather, collision, and driver-control data for human-verified normal and anomalous scenarios. It enables controlled and reproducible evaluation of unknown objects, contextual anomalies, temporal anomalies, and covariate shifts at sample, sensor, timestep, and scenario levels. Experiments with representative baselines show that the evaluated methods struggle to generalize across anomaly types and evaluation tiers, motivating methods that integrate visual appearance, 3D geometry, temporal dynamics, and semantic scene understanding. The dataset and other resources are available at this https URL.

---


### 43. [Low-Cost Laser-Line Sensing for small-Obstacle Detection and metric Localization on mobile Robots](https://arxiv.org/abs/2612.06585)

**<font color=#1a73e8>作者：</font>** Jan Andre Rudolph, Kaya Erbil, Markus Ulrich  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Small obstacles on industrial floors can damage tools and sensors of mobile robots operating only a few millimeters above the surface. We investigate a low-cost color-camera and line-laser sensing head for image-based obstacle detection and localization in the coordinate system of an external laser tracker. Our preprocessing method forms a response image designed to retain weak laser-line segments while preserving obstacle-induced interruptions and deformations. For measuring the laser-line in the image, we compare Gaussian-derivative ridge extraction and intensity-weighted center-of-gravity extraction on this response as well as on the raw red channel. On 83 realistic test images, preprocessing reduces the image-level error rate from 34.9% and 55.4% to 12.0% for both extraction principles. Laboratory detection of a 0.8 mm-high probe demonstrates sensitivity below the applications few-millimeter clearance. Separate reference experiments yield RMSEs of approximately 1.0 mm normal to a wall and 1.0-2.3 mm laterally. Preprocessing improves weak-line continuity, although very dark images illustrate its limits as the laser signal approaches the noise level. The results support sensitive image-based detection followed by approximate metric localization for low-clearance applications.

---


### 44. [Lattice-Augmented Rational Base Descent](https://arxiv.org/abs/2612.06588)

**<font color=#1a73e8>作者：</font>** Sam Blake  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The Rational Base Descent (RBD) algorithm of the author factors integers $N = P\,M$ in which the larger factor satisfies $P \approx c\,(a/b)^n$, by descending $Q \leftarrow \lfloor bQ/a\rfloor$ from $Q_0 = N$ and testing a constant-size gcd window at each step; over unknown bases the expected search is $\tilde{\Theta}(M)$ candidates. This paper analyses the geometry of that search and then shrinks it. First, we prove a first-order \emph{miss-distance law}, $\eta \approx -c\,n\,M\,u$, relating the detection miss to the relative base error $u$, and use it to show that the success region in base space is a \emph{comb} of isolated teeth of relative width $\tilde{\mathcal{O}}(1/(nM))$: no monotone proximity signal can exist unless factoring is easy, so gradient methods on the base are ruled out. Second, we replace the constant gcd window with Howgrave-Graham's lattice detector for approximate common divisors, widening the per-step tolerance from $\mathcal{O}(a/(a-b))$ to $N^{\beta^2 - \varepsilon}$ where $M = N^{\beta}$, and reducing the search to $\tilde{\mathcal{O}}(N^{\beta(1-\beta)})$ candidates---at most $\tilde{\mathcal{O}}(N^{1/4})$, saturating at the classical deterministic factoring baseline. The fixed-base case recovers Coppersmith-style factoring with high bits known. Experiments with a \texttt{python-flint} implementation confirm each result; in particular a 197-bit balanced semiprime with a planted miss of $2^{29}$, invisible to the plain algorithm, is factored by the lattice-augmented descent in under a second.

---


### 45. [Robust3R: Feed-Forward 3D Reconstruction from Unreliable Multimodal Data](https://arxiv.org/abs/2612.06591)

**<font color=#1a73e8>作者：</font>** Ramil Khafizov, Artem Komarichev, Ruslan Rakhimov 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward 3D reconstruction increasingly exploits depth and camera information, yet real-world sensor streams often contain missing observations, noisy measurements, and inconsistent geometric priors. We introduce Robust3R, a recurrent feed-forward model for reconstruction from unreliable multimodal sequences. Robust3R treats depth as both an alternative observation source when RGB is unavailable and auxiliary geometric guidance when RGB is present. An interleaved evidence-to-prior feedback mechanism conditions geometric-prior features on the evolving observation and persistent scene state before decoder injection. We introduce a robustness benchmark across 7Scenes, NeuralRGBD, TUM, ScanNet, and Bonn, systematically varying modality availability, prior reliability, and sequence length from 25 to 500 frames. Robust3R remains competitive with clean inputs while exhibiting only 6% Chamfer degradation under strong joint corruption of depth and camera priors on NeuralRGBD, compared with 326% and 815% for MapAnything and Pow3R, respectively. During sustained RGB dropout on ScanNet, Robust3R achieves up to 90% lower Chamfer distance than competing methods. Beyond synthetic corruptions, Robust3R effectively integrates estimated geometric priors, reducing the input depth estimation error by up to 67%. Its fixed-size recurrent state enables causal reconstruction of long sequences without per-scene optimization or global alignment during inference. Code, benchmark, and additional results are available at this https URL.

---


### 46. [CRPS-Var: Variational data assimilation of noisy and extremely sparse observations](https://arxiv.org/abs/2612.06593)

**<font color=#1a73e8>作者：</font>** Anastasia Georgiou, Levente Klein, Juan Nathaniel 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Data assimilation (DA) combines observations and model forecasts to estimate the system state. We introduce CRPS-Var, a variational DA framework that leverages a stochastically forced forward model representing a conditional distribution over physically plausible future states. This allows DA to be reinterpreted as a search problem: identifying the forcing whose forecast best agrees with observations. Concretely, we implement our forward model as a generative model trained with the Continuous Ranked Probability Score (CRPS), a strictly proper scoring rule widely used in probabilistic state-of-the-art AI weather models. We find that CRPS-Var is particularly effective in the presence of sparse or noisy observations. That is, we obtain meaningful analysis increments from observation densities as low as 0.01%, corresponding to a handful of measurements. Beyond robustness to sparse and noisy observations, the approach naturally yields state-dependent analyses without requiring difficult, explicit background-error covariance estimation. We evaluate CRPS-Var on several nonlinear dynamical systems, including Euler, shear flow, and shallow-water equations, and compare against variational baselines and architecture-matched diffusion- and flow-based baselines. In sparse and noisy regimes, CRPS-Var achieves the lowest analysis RMSE in 10 of 15 settings, surpassed only by FlowDAS on PlanetSWE, where FlowDAS has a substantially stronger forecast prior. CRPS-Var remains competitive at higher observation densities, with stable analyses over long autoregressive rollouts.

---


### 47. [CrispyDrug: A Causal Framework for Learning Shared Representations of Genetic and Chemical Perturbations](https://arxiv.org/abs/2612.06605)

**<font color=#1a73e8>作者：</font>** Frederic Saab, Valentyn Melnychuk, Jonas Schweisthal 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large-scale single-cell RNA-seq perturbation datasets provide detailed measurements of how interventions alter cellular state. However, existing perturbation models typically focus on either genetic or chemical perturbations, while causal methods for jointly modeling both perturbation types are missing. Here, we introduce CrispyDrug, a novel causal framework for learning joint representations of genetic and chemical perturbations from single-cell transcriptomic data. CrispyDrug treats both perturbation types as interventions on a shared cellular outcome and learns representations through their effects on post-treatment gene expression. Our framework proceeds in two stages. (1) First, it learns perturbation representations by predicting post-treatment expression and, at the same time, balances the representations wrt. to the perturbation type. (2) Second, it trains perturbation-type-specific decoders that map the joint representations back to genetic or chemical perturbations. Across large-scale experiments in the K562 leukemia cell line, we find that CrispyDrug captures heterogeneous transcriptional responses and achieves stronger predictive performance than existing perturbation models. By analyzing the learned latent space and cross-perturbation retrieval, we further find that the joint representation links genetic and chemical perturbations through similarities in their transcriptional effects. To the best of our knowledge, CrispyDrug is the first framework to jointly model both genetic and chemical perturbations in single-cell transcriptomics with an explicit causal interpretation.

---


### 48. [GOPHERS: UWB-Enabled Soil Compaction Estimation via Classical Machine Learning](https://arxiv.org/abs/2612.06608)

**<font color=#1a73e8>作者：</font>** Maansa Krovvidi, Jake Lee, David Glover 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Soil compaction, often quantified as soil bulk density (SBD), is a significant challenge in modern agriculture, leading to notable costs for farmers and society. SBD can be quantified wirelessly using radar measurements, but current approaches are bulky and often require near-contact operation, making farm-scale sensing applications difficult and motivating the development of a more practical sensing framework. This work presents GOPHERS, a SBD-sensing system that combines a commodity ultrawideband (UWB) radar with a regression-based machine-learning model to map radar backscatter changes to subsurface compaction while investigating the role of volumetric water content (VWC) in predictive performance. By evaluating models on three field soil conditions against two principled baselines, we perform preliminary tests of in-situ model consistency, an underexplored topic in radar-based soil compaction sensing research. Our model generally outperforms the principled baselines, achieving a 17-28% lower RMSE on fields with the same soil type as the training data and 27% lower RMSE on a field with a different soil type. While our model may pick up on SBD-indicative signals from VWC when it lies within ranges seen in active agricultural settings in our study, the effect of VWC in a fallow plot displays anomalous behavior that must be studied further. All zero-shot transfer results indicate a promising approach to UWB-based SBD sensing, but evaluation with a larger, diverse dataset is required before conclusions about model generalization can be made. GOPHERS establishes a practical foundation for a field-deployable soil health monitoring system using low-cost radar and data-driven inference.

---


### 49. [RealityGraph: Semantic Scene Graphs with Rich Object Relationships in Augmented Reality](https://arxiv.org/abs/2612.06614)

**<font color=#1a73e8>作者：</font>** Michael Pabst, Jan Kolberg, Verena Biener 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Augmented reality (AR) requires advanced scene understanding to enable context-awareness and spatially grounded interaction. Scene understanding based on machine learning has made tremendous progress, but its application in AR has been restricted mainly to interaction with individual objects. Multi-object relationships, which are essential for complex tasks and high-level reasoning, have been largely neglected. In this paper, we present RealityGraph, a novel framework that relies on a Semantic Scene Graph (SSG) for context-aware interactions in AR. We leverage foundation models to generate an SSG from real-world observations and ensure that the SSG is rich in representing both objects and their relationships. We evaluate the SSG on various benchmarks, including 3D object segmentation and complex query understanding. RealityGraph outperforms previous approaches, demonstrating its effectiveness in semantic understanding and object retrieval. We demonstrate the versatility of the SSG and, in particular, the stored relationships, for spontaneously performing tasks such as object search, inventorizing, spatial navigation, or remote control. We present results from two exploratory user studies: the first provides qualitative insights into the benefits of an SSG in AR applications, while the second provides quantitative evidence that an SSG offers advantages over a node-only baseline. In addition, we present a situated authoring tool that lets the user inspect and improve the SSG directly in AR. We conducted a quantitative evaluation of our AR authoring tool using a custom dataset, showing that AR-based authoring improves the quality of the SSG.

---


### 50. [Safe Tool Calls under Hidden Facts and Uncertain Intent](https://arxiv.org/abs/2612.06620)

**<font color=#1a73e8>作者：</font>** Jipeng Li, Yanning Shen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A tool-calling assistant often starts writing a call before it knows the facts that decide whether its policy allows the call, or which of several effects the user wants. When can such a partly written call still be finished safely? Only when one ending is valid whatever the missing facts turn out to be. It is not enough that each value of the facts has a valid ending of its own, because the assistant must write one ending before it learns which value holds. We prove that a decoder enforcing this test at every token never starts a call it cannot finish, in any order of writing, and that for policies written as rules in conjunctive normal form over independent facts the test takes linear time and the weaker one is coNP-complete. A planner then keeps the safe actions that advance the request, and the assistant asks what the user means only when plausible readings call for different next steps. In a pre-registered study on 588 held-out tasks with the masked diffusion model LLaDA-8B, no decoder constrained by the policy attempted a forbidden call; confining the decoder to the planner's actions completed 0.857 of the tasks, against 0.451 for rejection sampling; and asking only on disagreement completed as many ambiguous requests as asking whenever several readings were plausible, with 81 questions instead of 174. Replications on five more models and 745 human customer-service conversations show where each part matters: small models need the constraint, while at 32 billion parameters the unconstrained model attempts no forbidden calls and knowing when to ask still helps.

---


> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-264](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
