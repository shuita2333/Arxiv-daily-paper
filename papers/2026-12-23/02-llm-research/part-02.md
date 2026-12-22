# 🧠 大模型相关研究 | 2026年12月23日

> 本类共 **578** 篇论文：已确认 **530** 篇，待复核 **48** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**51-100**（第 2/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-578](./part-12.md)

---

### 51. [DFAR: Demonstration-Free Agentic Reinforcement Learning with Curriculum Reward for Visually-Rich Document Question Answering](https://arxiv.org/abs/2612.31885)

**<font color=#1a73e8>作者：</font>** Wenxuan Zhao, Xin Wei, Zhiyu Lin 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Visually rich document question answering requires fine-grained evidence from text, figures, tables, and cross-page structures in long documents, often requiring a model to compose page retrieval, region cropping, and OCR actions with explicit prerequisites. Because high-quality expert tool-use trajectories are costly and non-unique, cold-start reinforcement learning driven only by final-answer rewards tends to produce invalid calls and inefficient exploration. We introduce DFAR, a reinforcement learning framework for visually rich document question answering that requires no expert tool-use trajectories. DFAR formulates the task as an evidence-constrained multi-step decision process in which local perception actions may operate only on pages exposed by prior interactions, ensuring both executability and consistent evidence provenance. DFAR further employs a curriculum reward that progresses from action executability to evidence relevance and answer correctness, guiding the policy from valid interaction to effective evidence acquisition and answering. Experiments on ViDoSeek, SlideVQA, and MMLongBench show that DFAR achieves the best compared results on all three benchmarks, improving over the Qwen3-VL-8B backbone by an average of 16.72% and surpassing the strongest compared baseline by 2.17%.

---


### 52. [Measuring the Edit, Not the Document: Instruction Leakage in the Evaluation of AI Text Editing](https://arxiv.org/abs/2612.31887)

**<font color=#1a73e8>作者：</font>** Md Olid Hasan Bhuiyan, Md Mahedi Hasan Rigan, Towhidul Islam 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When a language model edits a human draft, the finished document mostly reflects the human author; the change between versions is where the editor acted. This makes edit-category prediction a measurement problem: should we represent the document or the edit, and do benchmark scores reflect the requested category or the instruction template used to generate it? We benchmark eight stylometric, lexical, and neural representations on all 273,418 GEN edits, then test template transfer with four representative systems on 47,449 edits sampled across all 980 sources, 30 eligible templates, and 7 categories. Transformation representations improve category prediction by 0.033 to 0.057 macro-F1. Yet the standard source-disjoint evaluation repeats instruction templates across training and test. Holding out templates cuts lexical performance roughly in half and reduces the gap between EDIT-TOKEN and STYLOMETRY-PAIRED from 0.304 to 0.060 macro-F1. Crucially, the lexical transformation gain is unchanged under this shift, and a fine-tuned pair encoder likewise outperforms its final-text counterpart. These results show that standard evaluation overstates the apparent advantage of the evaluated lexical representations, while the edit itself carries category information that transfers beyond the benchmark's prompts. We therefore recommend template-disjoint evaluation for AI-editing benchmarks.

---


### 53. [Keep Me, Change the Scene: A Preservation-Aware LLM Agent for Prompt-Driven Video Editing](https://arxiv.org/abs/2612.31894)

**<font color=#1a73e8>作者：</font>** Venkata Muttineni  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> People increasingly edit video by typing what they want: "put me on a beach", "blur the room behind me", "make my shirt red". Instruction-following editors and the LLM agents built on top of them carry out such requests by sending the whole frame through a generative model, so the parts that should stay the same, usually the person, change as well. We describe a small agent that treats preservation as part of the plan. An open LLM turns the request into a structured plan that names the operation, the region to keep and the new scene, colour or edit. Background edits keep the filmed subject out of the generator and composite it through a colour-first video matte; edits to the subject go to an image editor. After execution the agent measures change in the region its plan says to keep and, if it moved, restores that region through the matte. On 90 free-form requests applied to 10 test clips, with five acceptance criteria fixed in code before the run, all five criteria were met. For the 75 background requests the subject's interior reached 54.2 dB PSNR against the filmed subject, compared with 15.7 dB when an LLM rewrote the request for InstructPix2Pix and 16.2 dB for InstructPix2Pix on the raw request, with lower flicker and slightly higher CLIP agreement with the request. The colour-first matte reduced edge error by 42% relative to a fine-tuned RVM matte inside the same agent, on all 68 correctly routed background requests. For the 15 requests that change the subject, verify-and-repair raised the median PSNR of the untouched background from 22.1 dB to the 60 dB ceiling of our metric, at a cost of 0.012 in CLIP agreement. The Qwen2.5-3B planner routed 91% of requests correctly and Phi-3.5-mini 97%; every Qwen routing error still kept the subject intact. The agent runs on a single T4 GPU with open models.

---


### 54. [Tesseract Mindflow: Synthaesthetic Robotic Painting via Shared Autonomy to Restore Creative Agency for Diverse Abilities](https://arxiv.org/abs/2612.31897)

**<font color=#1a73e8>作者：</font>** Justin Baird, Jackie Tan, Richard Savery  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Brain-robot interfaces (BRIs) for persons with severe motor impairments have historically been constrained by the mismatch between the high-dimensional control requirements of robotic systems and the low-bandwidth signals obtainable from non-invasive electroencephalography (EEG).
This paper introduces Synthaesthetic BCI, a framework unifying lightweight neural sensing, shared autonomy robotics, generative AI, and robotic artistic execution into a single expressive human-machine system. Building upon a multi-year embodied AI and robotic art research program, the proposed framework extends earlier multimodal painting systems toward accessible neural and physiological interaction. Rather than claiming completed high-bandwidth neural intent decoding, the current implementation adopts a practical Muse 2-based architecture using four EEG channels, jaw clench, eye blink, and inertial movement signals to modulate robotic painting through shared autonomy. The system is positioned as a human-centred bridge between gesture-driven robotic co-creation and future non-invasive neural co-creation architectures.

---


### 55. [DRDF-Det: A Mixture-of-Experts Architecture for Aerial Object Detection](https://arxiv.org/abs/2612.31905)

**<font color=#1a73e8>作者：</font>** Boqian Wen, Ji Xu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Object scale and density vary across aerial images and within individual scenes, so recognizing different objects requires different amounts of spatial context. Repeated downsampling expands the receptive field but can erase the edges needed to localize small objects precisely. We present DRDFDet, a new mixture-of-experts (MoE) architecture for small object detection in aerial images. Its experts share a convolutional chain and produce features at different depths. Our detail-gated routing module (DG-MoE) selects and mixes two experts at each location. At the finest detection level, the same routing weights control the contribution of P2 detail, which fuzzy memberships for local contrast and semantic support modulate at each location. Mixed aggregation preserves shallow features, and a cross-scale fusion neck combines feature differences measured before and after routing. DRDF-Det achieves 34.90% and 46.41% mAP50 on the VisDrone and AI-TOD validation sets, respectively, exceeding the YOLO-Master-N baseline by 5.18 and 7.81 percentage points.

---


### 56. [Not Every Change Matters: Selective Visual Alignment in Multimodal Large Language Models](https://arxiv.org/abs/2612.31919)

**<font color=#1a73e8>作者：</font>** Gaofei Chen, Xi Xiao, Zhaohan Meng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reliable visual grounding starts from the question: it determines which parts of an image matter to the answer, and therefore whether a given edit should change that answer at all. A model must respond selectively, changing the answer when an edit touches the evidence the question depends on and leaving it alone otherwise. Counterfactual training usually pairs an edited image with an answer that should change, which lets a model succeed by noticing that the image was edited rather than by working out what the edit means for the question. We address this with Selective Visual Alignment, an offline preference objective for multimodal large language models. SVA crosses each edit with two questions, so the same edited image must change one answer and preserve the other. Noticing the edit is then no longer enough. The objective combines correct-answer supervision with explicit constraints on how predictions shift across images, rewarding sensitivity to relevant edits and invariance to irrelevant ones. A matched-data protocol evaluates both behaviors under unseen editors and unseen rendering or capture processes. SVA turns selectivity into an explicit learning target while keeping inference to a single image and a single question.

---


### 57. [Breaking Ties for Free: Probability Read-Outs of Open Multimodal Judges for Best-of-N Text-to-Image Selection](https://arxiv.org/abs/2612.31920)

**<font color=#1a73e8>作者：</font>** Gia-Huy Thai, Van-Truong Le  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In best-of-N text-to-image generation, a multimodal judge keeps the best of several images by its Yes or No answer or probability of Yes. Probabilities are known to help, but for judges without fine-tuning we found no measure of how much, why, or at what cost. Qwen3-VL-8B and Gemma-3-12B choose among 16 SANA-1.6B images for each of 400 GenEval style prompts. GenEval's detector grades but never selects. Tests are pre-registered. At no extra call, the probability raises the pick's detector accuracy by a modest 3.2 and 4.0 points with four candidates, on a scale from a random pick's 58.4 percent to an oracle pick's 78.1. Gemma-3-12B's larger gain reflects its excess Yes answers. On our images, the answer is this probability cut at one half, so several images usually share the top answer. The gain comes from breaking these ties. Per-element questions (2.44 calls), a tie-breaking score question or another judge add no confirmed gain over the better judge's single call. One rater, an author, checked only Qwen3-VL-8B: where its read-outs keep images with opposite detector verdicts, the rater mostly gives both the same verdict, supporting the gain's direction, not its size.

---


### 58. [Hard for Whom? How Hard Failure-Filtered Benchmarks Stay for Models Outside the Filter](https://arxiv.org/abs/2612.31928)

**<font color=#1a73e8>作者：</font>** Abhishek Anand  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hard benchmarks often keep problems reference models fail, which tests difficulty only for those models. We estimate any model's accuracy on the set a multi-model failure filter keeps by replaying the filter over all attempt choices, for seven open-weight models (four families, three related to Qwen) on 1,073 integer-key math problems. At 8,192 tokens, on the set a single model keeps after four failed attempts, the filter model scores 3.9-6.8% and the other six 7.8-42.7% on average, mostly as they are stronger; the set stays near the filter model's level mainly for models over ten points weaker (2-9% on this pool; exploratory). For the strongest filter model the gap is inconclusive at 8,192 tokens (1.6 [-0.6, 4.1]); across analyses (post hoc, overlapping, parse-sensitive), models within five points weaker than one of the two strongest filter models outscored it by 4.6-9.5 points in five of six pairs, but the one near the strongest model we ran, at 32,768 tokens, by only 2.4 [-0.8, 6.2]. Sets kept at 8,192 tokens by long-reasoning models grow much easier at 32,768, so validate filters at the evaluation token budget. A Rasch model fitted on other models predicts kept-set accuracy within about three points on average (leave-one-model-out), no better than a constant for weaker models at 8,192 tokens, and, fitted only on models no stronger than the filter, overstates stronger ones. At equal kept shares (exploratory), choosing a two-model filter, versus a mix of chosen one-model filters, lowered held-out accuracy by about 1.5 points for kept sets of 15-20% at 32,768 tokens (robust only at 20%), by 0.6-1.5 at 25-35% (point estimates) and not at 40%; at 8,192 tokens it was within noise. Of four hypotheses written mid-generation (unregistered), H1 held on point estimates, H2 and H3 held (H3 not stably once strength is matched) and H4 failed; sensitivity analyses largely agree.

---


### 59. [Identify Then Generate: Curriculum Reinforcement Learning with Preference Utility Gain for Personalized Text Generation](https://arxiv.org/abs/2612.31934)

**<font color=#1a73e8>作者：</font>** Hao Liu, Min Hou, Le Wu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Personalized text generation requires large language models (LLMs) to produce responses that reflect individual users' preferences, which are typically inferred from their historical interactions. Prevailing approaches retrieve records that are semantically relevant to the query and condition generation on them, implicitly assuming that relevance implies usefulness. However, our empirical analysis reveals that this assumption often does not hold: records that closely match the query may contribute little to, or even degrade, the generated response, while less similar ones can be highly informative. Moreover, usefulness is not additive, as records that are individually helpful may become redundant or even conflicting when combined. These phenomena highlight the need to learn preference identification from generation quality, rather than delegating it to similarity matching. To this end, we propose Identify-Then-Generate (ITG), a curriculum reinforcement learning framework that teaches the LLM itself to identify useful preferences before generating. ITG organizes user history into coherent preference units and introduces Preference Utility Gain, which measures how much a combination of units moves the response toward what the user expects. Guided by this signal, ITG first learns to identify useful preferences and then learns to generate conditioned on them. Extensive experiments on the LaMP benchmark show that ITG consistently achieves state-of-the-art performance across diverse personalization tasks.

---


### 60. [Skill2Env: Reinforcing Agents with Collective Skills](https://arxiv.org/abs/2612.31936)

**<font color=#1a73e8>作者：</font>** Binfeng Xu, Jian Hu, Hao Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We introduce Skill2Env, a human-aligned and scalable data recipe for modern agentic RL. The path to safe superintelligence requires behavioral alignment with collective human values and expertise. Public Agent Skills provide a promising source of this supervision---they represent a task distribution most relevant to human society, linking to real-world artifacts, packaging domain expertise and reusable workflows, and often defining success metrics. We develop a pipeline to turn 3.4k web-crawled and filtered Agent Skills into 8k executable terminal environments with both programmatic tests and behavioral rubrics. Through extensive RL experiments, we observe promising improvements in general agentic abilities. With merely 150 steps of RL training using a FlashREINFORCE variant, Qwen-3.8 27B gains 9.0 percentage points on Terminal-Bench 2.1, and 7.1 percentage points on S2EBench, our hand-verified private benchmark featuring real-world agent use cases. Further analysis indicates increased behavioral alignment with original Agent Skills on similar problems.

---


### 61. [Linguistic Cartography: Metric Spatial and Hierarchical Platial Representations in Language Models](https://arxiv.org/abs/2612.31962)

**<font color=#1a73e8>作者：</font>** Yiwei Zhang, Zhangyu Wang, Song Gao  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language models can encode where a place lies on the Earth's surface, but geographic representation is not only about the coordinate-based metric space. A city is also nested in a hierarchical platial structure: state/province, country, subregion and continent. We study how these two geographic forms coexist in the neural representations of language models. We build GPH-30K, a primary source of geographic hierarchy with 30,000 globally distributed populated places with both latitude/longitude information and a complete hierarchical/administrative path. This benchmark dataset supports metric spatial experiments and hierarchical platial experiments. On an open-weight Llama/Qwen model panel, coordinate probes recover latitude/longitude while hierarchy probes recover platial path from the same residual stream. Layer-wise parent-recovery maps show that the place hierarchy is not a single flat attribute: country-to-subregion relations emerge earlier, admin1-to-country relations peak late, and place-to-admin1 remains the hardest edge. Final-layer embedding geometry also varies by model family and generation: Qwen-2.5 models are consistently more spatial metric-leaning, whereas Llama and Qwen3 are closer to balanced or platial hierarchy-leaning, a family contrast well above a location-bootstrap noise floor. Finally, on a conflict diagnostic set HGCD where coordinate distance and administrative-tree distance make opposite predictions, smaller Qwen/Llama checkpoints are mostly spatial, while large Llama and Qwen checkpoints can become mixed or platial. These results support a coexistence view of linguistic cartography: language models contain both continuous metric spatial representations and discrete hierarchical platial representations, which emerge at different depths, are linearly separable in both directions under concept erasure, and dominate geometry under different contexts.

---


### 62. [Does Reasoning Autonomously Drive? Enforcing Reasoning In VLAs with REnF](https://arxiv.org/abs/2612.31971)

**<font color=#1a73e8>作者：</font>** Anh Dung Dinh, Vuong Sy Thang, Nguyen Ngoc Viet 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reasoning is expected to help vision-language-action (VLA) models drive in out-of-distribution (OOD) situations. However, recent works challenge this expectation, showing that reasoning tokens bear little causal relationship to the predicted actions. This raises the question of how reasoning VLAs act in extreme driving cases and OOD situations. This work provides a systematic view of the problem. Our analysis shows that reasoning carries real information, but it is systematically \emph{ignored} during trajectory production in normal driving. In most driving scenes the vehicle only needs to go straight ahead, so the models learn to produce their final straight driving action without the need of reading the reasoning tokens. In OOD and extreme driving situations, the reasoning tokens become significantly more relevant to the trajectory, yet they continue to be ignored. This combination is the root cause of the weak causal relationship between reasoning and action. We propose a method, named Reasoning Enforcement (REnF), that strengthens the influence of the reasoning tokens during trajectory sampling. One important observation is that in extreme driving and OOD situations, the reasoning model is also more likely to hallucinate. To limit the consequences of hallucinated reasoning in these cases, we propose the VLA Trajectory Scorer (VLATS), a scorer trained on NavSIM with trajectories from the VLAs and from REnF. It detects the trajectories, obtained through reasoning, that would cause accidents with other objects or leave the map. Together, REnF and VLATS achieve 15\% to 35\% improvement on OOD settings and hard driving cases.

---


### 63. [TIVI: Internalizing Visual Inspection through Tool-Guided Exploration for AI-Generated Image Detection](https://arxiv.org/abs/2612.31972)

**<font color=#1a73e8>作者：</font>** Yuting Wang, Zixian Guo, Hongxiang Jiang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> As AI-generated images become increasingly realistic, reliable detection is becoming more challenging. Existing detectors often rely on generator-specific artifacts, limiting their generalization to unseen generators. Vision-language models (VLMs) offer broader visual-semantic understanding but can overlook subtle anomalies, while tool-augmented methods incur additional inference-time costs. We propose TIVI (Tool-guided Internalization of Visual Inspection), a framework that uses tool observations only during training to strengthen a VLM's ability to detect and interpret subtle visual cues independently. TIVI probes which tools help correct base-model errors and rewards training trajectories that invoke the identified tools and yield correct predictions. On difficult images where direct predictions repeatedly fail, these trajectories reveal details the model overlooks and guide it toward closer inspection and more accurate interpretation of visual evidence. TIVI jointly trains direct and tool-assisted responses under a shared policy through dual-path GRPO while gradually decaying tool-specific incentives, encouraging the model to apply learned inspection abilities to direct judgments. Across seven benchmarks, TIVI raises Qwen3.5-4B's averaged detection accuracy from 76.43% to 84.60%, compared with 77.7% for the GRPO baseline. Without tool calls, the trained model also corrects some errors that none of the six tools helped the base model resolve. These results highlight the potential of VLMs for generalizable AI-generated image detection.

---


### 64. [Towards Scalable Discovery and Explanation of Sparse Neurons That Shape Model Behavior](https://arxiv.org/abs/2612.31979)

**<font color=#1a73e8>作者：</font>** Yuejia Li, Chenhao Yang, Xiyuan Yang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Fine-tuning is widely used to adapt large language models to specific domains and downstream tasks. Yet even fine-tuning on seemingly benign data can induce unexpected behaviors in settings unrelated to the training task. Existing mechanistic approaches typically characterize these behavioral shifts using coarse layer-wise residual vectors or rely on costly sparse autoencoders trained separately for each checkpoint. An open question is whether these unintended side effects can be localized, controlled, and explained directly in the model's native neuron basis. We introduce DACE (Differential Attribution, Control, and Explanation) to address this question. By combining fine-tuning-induced activation shifts with estimates of how those shifts affect the target behavior, DACE identifies a small set of neurons that consistently contribute to the behavior across prompts. We evaluate DACE on 12 behaviors from DSSE-1.1 and EMERGE across four models with up to 70B parameters. In most model-behavior pairs, the target behavior can be induced in the base model and suppressed in the fine-tuned model by editing at most 0.03% of the model's MLP neurons. Reversing the activation shifts preserves most fine-tuning gains. This suppressive effect can also generalize to behaviors not used to select the neurons. Further analysis reveals three overlapping neuronal roles---discourse stance, general persona, and topic-specific vocabulary---and distinguishes neurons that influence the meaning of a response from those that shape its wording.

---


### 65. [Can Your Large Language Model Play Rock Paper Scissors with You?](https://arxiv.org/abs/2612.31981)

**<font color=#1a73e8>作者：</font>** Aidan Duncan, Arthur Ferencei, Cheng-Kuang Chang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Full-duplex spoken language models can process user speech and generate responses concurrently, but most do not incorporate visual information from the surrounding environment. We propose D2-Omni, an open-source, low-latency multimodal full-duplex model that extends the full-duplex speech model D2 with streaming visual representations from a pretrained vision encoder. The model receives synchronized audio and video input while generating spoken responses in real time. We evaluate whether streaming vision improves audiovisual understanding on AVQA, whether the model uses both modalities, as measured by controlled ablations, and how visual conditioning affects latency and real-time performance. We study whether visual context can improve full-duplex interaction without substantially reducing responsiveness or otherwise impairing performance. After building our own training set across different tasks, we find that the introduction of the visual component results in 91% accuracy on AVQA (compared with 76.9% for audio-only D2) while maintaining low latency and conversational turn-taking with minimal additional computational cost. We end with a demonstration that the resulting model allows for seamless conversation with visual awareness of what the user is doing, letting you play rock-paper-scissors live with your LLM.

---


### 66. [LegoMark: Efficient and Traceable Black-Box Watermarks for Federated Fine-Tuning](https://arxiv.org/abs/2612.31984)

**<font color=#1a73e8>作者：</font>** Jiahao Xu, Rui Hu, Zikai Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Federated fine-tuning (FFT) enables clients to collaboratively adapt a large language model to downstream tasks without sharing their local data, but clients may redistribute the trained adapters without authorization. Existing traceable black-box watermarks identify the source of a leaked model through its outputs, but injecting and verifying a distinct watermark for every client incurs costs that grow linearly with the client population $n$. We propose \textsc{LegoMark}, a watermarking method for FFT that constructs client-specific watermarks by composing shared watermark bases. The server encodes each client's identity with a unique non-zero binary message, learns one watermark base for each bit position, and combines the bases selected by the active positions of the message, reducing both the number of injection procedures per round and the number of watermark datasets queried per suspect model from $\Theta(n)$ to $\Theta(\log n)$. To address interference when independently trained bases are combined, we introduce composition-aware refinement that optimizes each watermark base to survive when combined with other bases. Motivated by an empirical asymmetry in decoding errors that is well approximated by a Z-channel, whereby active bits may be lost while inactive bits are essentially never activated, we adopt a constant-weight codebook in which all messages share the same number of active bits. Under this approximation, a damaged message cannot match any valid one, so active-bit losses lead to withheld attribution rather than misattribution. Extensive experiments show that \textsc{LegoMark} preserves main-task accuracy while achieving a high attribution rate and never misattributes under the evaluated post-processing attacks. At $n=100$, it reduces the wall-clock injection time per round by $4.4\times$ and the verification time per suspect adapter by $12.3\times$ compared to TraMark.

---


### 67. [Learning Transferable Interaction Capabilities in Omni-modal LLMs](https://arxiv.org/abs/2612.31986)

**<font color=#1a73e8>作者：</font>** Xingrui Wang, Nilesh Kulkarni, Varun Nagaraja 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Omni-modal large language models (Omni-LLMs) integrate vision, audio, and text for a joint understanding of multimodal content. However, multimodal understanding capabilities do not necessarily transfer to multimodal interaction, where users communicate with models through speech and multimodal inputs arrive as temporally interleaved streams across multiple turns. To enable this interaction capability, we introduce OmniStream, a framework that combines a new data pipeline and a post-training strategy to adapt Omni-LLMs to this interaction setting. First, we develop a data synthesis pipeline to construct OmniStream-Instruct (94.6K turns across 63.4K conversations), where users directly query models through natural speech embedded in scene audio and engage in multi-turn conversations with follow-up requests. We also introduce OmniStream-Bench to evaluate both single-turn spoken-query understanding and multi-turn conversational interaction. To adapt Omni-LLMs to this spoken interaction interface while retaining their existing multimodal capabilities, we introduce Verified Sampling Fine-Tuning (VSFT), which samples correct training targets from a distribution close to that of the pretrained model. To evaluate generalization, we adapt three families of Omni-LLM backbones. Our experiments show that, compared with the base models, OmniStream improves both single-turn spoken-query understanding and multi-turn interaction on our in-domain benchmark, while also achieving gains on external benchmarks with different modality configurations, including single-turn spoken audio-visual QA, streaming audio-visual interaction, video-text conversation, and audio-only conversation. Specifically, on Qwen3-Omni, multi-turn accuracy increases from 20.1% to 42.6%, with additional gains of 10.7, 7.5, and 2.5 percentage points on QIVD, EgoConv, and OmniMMI, respectively.

---


### 68. [Progressive Spatial-to-Semantic Visual Token Pruning for Efficient VLM Inference](https://arxiv.org/abs/2612.32007)

**<font color=#1a73e8>作者：</font>** Huy-Hoang Vo, Quoc-Viet Nguyen, Khanh-Duy Nguyen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pruning visual tokens before the decoder reduces prefill costs, but encoder salience only indirectly reflects a patch's importance to the answer. We find that a ridge scorer trained on the dense model's answer-loss gradients can identify answer-sensitive patches from image features alone. We also find that patch sensitivity varies across questions about the same image, and that refining a fixed candidate set for the target question helps the model answer more accurately. These findings motivate Progressive Spatial-to-Semantic Pruning (Ps$^2$P), a two-stage method for visual token pruning. Before the decoder, the ridge scorer selects spatially distributed patches, which absorb similar neighbors through gated merging. At an intermediate decoder layer, text-to-visual attention selects a question-specific subset. On LLaVA-1.5-7B, Ps$^2$P cuts FLOPs by 70.6% and prefill KV-cache storage by 73.5% and achieves the best average performance among the compared pruning methods with 88.9% fewer visual tokens per decoder layer on average than the dense model, retaining 95.8% of dense-model performance across seven benchmarks.

---


### 69. [WitnessPlay: Autonomous Counterfactual Discovery Outperforms Frontier Judges in Reasoning RLVR](https://arxiv.org/abs/2612.32032)

**<font color=#1a73e8>作者：</font>** Swapnil Parekh  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Post-training open-weight large language models (LLMs) with Reinforcement Learning with Verifiable Rewards (RLVR) is bottlenecked by static, human-curated training sets that quickly become too easy, waste training rollouts on uninformative prompts, and miss a model's remaining reasoning blind spots. Self-play offers a scalable alternative by generating new verifiable tasks automatically, yet existing diagnosis-guided curricula rely on natural-language LLM judges to explain model mistakes. Across eight benchmark settings, we find that verbal error attribution degrades sharply as rule complexity grows: frontier judges (GPT-5.1 and Claude Sonnet 4.6) reach 93%-94% agreement on simple synthetic schemas yet fall to 16%-57% on complex real-world rules, even when shown full chain-of-thought reasoning traces. We introduce Autonomous WitnessPlay, an optimizer-agnostic self-play framework that replaces prose judges and hand-written bug catalogs with counterfactual program mutation of an executable verifier. Starting from an empty fault library, WitnessPlay toggles semantic switches inside the verifier to identify which rule perturbations reproduce a model's wrong answers, estimates predictive fault probabilities with a slip-inclusive mixture model, and synthesizes label-balanced tasks on unseen specifications without live screening. Across 185 trained open-weight policies spanning five rule-reasoning domains, two model families (Qwen3 and DeepSeek-R1-Llama), and both direct and chain-of-thought reasoning modes, WitnessPlay raises six-setting real-world accuracy from 69.2% to 81.5% (and up to 93.3% with extended reasoning), beats frontier-judge curricula, cuts rollout waste in every setting, and induces verifiable mid-trace self-correction.

---


### 70. [SMG-QA: A Benchmark for Fine-Grained Micro-Gesture Evolution Understanding with Large Vision-Language Models](https://arxiv.org/abs/2612.32039)

**<font color=#1a73e8>作者：</font>** Jinsheng Wei, Zhaodi Xu, Haoyu Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Micro-gestures (MGs) are essential for decoding subtle emotional cues. MG semantics are largely embedded in their evolution. Despite recent advances in large Vision-Language Models (VLMs), their applications to MG analysis are predominantly confined to coarse action recognition. Without tailored benchmarks, it remains unclear whether VLMs can understand fine-grained MG evolution. To address this gap, we introduce SMG-QA, a benchmark specifically designed to evaluate fine-grained MG evolution understanding with VLMs. SMG-QA includes a dataset, SMG 2.0, which decomposes each MG into seven semantic dimensions that jointly specify its complete motion process, covering both macro-level motion attributes and micro-level hand details. SMG-QA contains 14,220 question-answer pairs and 3,365 single-choice questions, supporting both instruction-based fine-tuning and systematic evaluation. To enhance VLMs' sensitivity, we propose a SpatioTemporal Dynamic Cue-Guided fine-tuning framework that injects skeleton-derived motion intensity cues into visual tokens, guiding the model toward informative body regions and temporal changes, and also examine how each semantic dimension responds to dynamic cues. Extensive experiments on representative VLMs show that current models still struggle with fine-grained MG evolution understanding, while fine-tuning with SMG-QA and the proposed cue-guided framework improves overall performance. Source code and the dataset will be made available.

---


### 71. [Privacy Has Memory: Cross-Step Numerical State Leakage in Mixed-Precision Differentially Private Training](https://arxiv.org/abs/2612.32043)

**<font color=#1a73e8>作者：</font>** Daniel Commey  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Differentially private stochastic gradient descent (DP-SGD) bounds single-record influence by clipping per-example gradients to an $\ell_2$ norm threshold $C$ and adding Gaussian noise. Low-precision recipes for FP8, Blackwell NVFP4, and FP16 can keep unclipped, un-noised statistics outside the accounted transcript, such as delayed absolute-maximum (amax) ring buffers and dynamic loss scales, or share one per-tensor scale across a minibatch. A single step-0 record alters scaling on benign batches for up to $H_{\mathrm{buf}}$ future steps, bypassing clipping and defeating per-step Poisson subsampling amplification. We prove an exact Gaussian privacy profile for frozen transcripts and a constructive $\Omega(\sqrt{H_{\mathrm{buf}}})$ lower bound, analyze shared-trigger subsampling, and give sufficient isolation conditions. On an NVIDIA RTX PRO 5000 Blackwell GPU, linear-layer witnesses yield hidden separation $R_{\mathrm{hidden}}/C = 2.773 \pm 0.135$ (FP8 delayed, $H_{\mathrm{buf}}=128$; $7.842 \pm 0.598$ at $1024$) and $6.416 \pm 0.313$ (NVFP4 delayed, $128$; $9.138 \pm 0.439$ at $256$, inflating subsampled $\varepsilon$ at $q=0.01$ by $602.5\times$). On 28-layer Qwen2.5-7B-Instruct, replacing one ordinary WikiText-2 record breaks the $2C$ bound at $H_{\mathrm{buf}}=32$ through $96=3H_{\mathrm{buf}}$ steps ($5.837$ FP8, $12.700$ NVFP4; $6.128$ and $13.619$ on MedMCQA). Under adaptive DP-SGD at nominal replace-one $\varepsilon=3.0$, white-box LLR auditing reaches ROC-AUC $0.744$ (FP8) and $0.820$ (NVFP4), and $0.922$ ($p=4.28\times 10^{-11}$) vs. $0.477$ null with shared $\theta_1$. Stateless per-row FP8 (RowWise) measures $0.000$ leakage across all audits while matching or exceeding delayed FP8 in MedMCQA perplexity ($10.150$ vs. $10.230$ at nominal $\varepsilon=8$) and throughput ($3,179.0$ vs. $3,120.7$ tok/s).

---


### 72. [Concentrated Gradients Amplify Forgetting: Dominant-direction Projection for Continual Multimodal Learning](https://arxiv.org/abs/2612.32044)

**<font color=#1a73e8>作者：</font>** Chengxiang Huang, Haopeng Zhang, Yuzhe Han 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal Large Language Models (MLLMs) trained on sequential tasks suffer from catastrophic forgetting. We study this problem in LoRA-based multimodal continual instruction tuning. By analyzing the diagonal Fisher information of LoRA parameters, we find that forgetting is amplified not merely by shared high-sensitivity parameters across tasks, but by the concentration of updates on those shared parameters, i.e., some tasks distribute their change uniformly across parameters, while others pack most of it into a narrow subset, causing disproportionate interference on the parameters that prior tasks depend on. We further observe that this concentration manifests in the dominant directions of recent gradients. Based on this insight, we propose Dominant-direction Gradient Projection (DiGPro), which maintains a short buffer of recent gradient directions, extracts their dominant subspace with adaptive rank selection, and attenuates the parallel component for each optimizer step. Crucially, DiGPro requires no prior-task data or stored subspaces, operating on the current gradient history. Experiments on cross-modal and vision-centric continual learning benchmarks show DiGPro consistently reduces forgetting and attains competitive final results. Project repository: this https URL.

---


### 73. [Can Small Language Models Detect Hate Speech? When Humans and Models Disagree](https://arxiv.org/abs/2612.32045)

**<font color=#1a73e8>作者：</font>** Aritz Gorostiza, Encarnacion Hidalgo-Tenorio, Juan Luis Castro  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Although small open language models (SLMs) offer an accessible alternative to proprietary systems for hate-speech detection, evaluation against gold labels obscures variation in how hate speech is defined, realised and annotated. This study examines how SLM performance in Spanish hate-speech detection is shaped by model characteristics, dataset-specific operationalisations and discursive features. We evaluate 14 open models (1.7B-20B parameters) under identical zero-shot conditions across six manually annotated Spanish-language corpora comprising 30,218 posts. The strongest model achieves a mean binary macro-F1 of 66.2%, with substantial cross-dataset variation and no consistently dominant model. An oracle ensemble reaches 94.6%, compared with 63.6% for plurality voting, revealing complementarity in model predictions. We complement the benchmark with a qualitative analysis of human-SLM disagreement, examining model-generated rationales rather than treating mismatches as classification errors. The analysis may support the source hate label or the model's no-hate interpretation, or remain inconclusive when textual, contextual or taxonomic evidence is insufficient. Disagreement is particularly associated with implicature, generalisation and negative evaluation, alongside irony, stereotyping and culturally situated meaning, with variation across models and datasets. Rationales also vary in textual grounding and interpretative sophistication, which suggests that classification agreement and interpretative adequacy are analytically distinct dimensions of model behaviour. The findings challenge the adequacy of dataset-independent performance scores, and demonstrate how human-SLM disagreement can illuminate contested boundaries of hate speech, the discursive and pragmatic sources of divergent interpretations and how models construct interpretations of the same discourse.

---


### 74. [Human-Venus: A Vision-Language Model for Human-Centric Image and Video Understanding](https://arxiv.org/abs/2612.32047)

**<font color=#1a73e8>作者：</font>** Xiaoyang Yi, Wei Zhang, Qi Guo 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Human understanding ranges from reading subtle changes in expression and posture to interpreting behavior in complex social settings. Multimodal large language models can describe an event in considerable detail yet struggle to give a coherent account of each participant's actions. We address this gap with Identity-Aware Human Understanding, a framework that takes the individual as its unit of analysis and relates a person's enduring identity to their changing appearance and behavior. Its five interrelated dimensions capture a person's appearance and state at each moment, trace the course of their actions, and describe how they interact with other people and their surroundings. These observations help explain a person's intentions in context. Building on this framework, we develop Human-Venus, a human-centric multimodal large language model for fine-grained understanding of individuals in images and videos. We link annotations from diverse sources into person-specific evidence chains, yielding over 620,000 training examples at multiple levels of detail. During multitask supervised fine-tuning, shared low-rank adaptation and multimodally conditioned sparse expert routing enable joint learning across all five dimensions. To evaluate these capabilities, we introduce Individua, a multimodal benchmark with 5,000 questions across 18 subtasks. The questions and reference answers link each person's actions and role in an event to their intentions and circumstances. In comparisons with 14 open-source models and three leading closed-source models, GPT-5.6-Sol, Gemini-3.7-Flash, and Qwen3.8-Max, Human-Venus ranks first overall on Individua and on seven of eight public human-centric benchmarks. These results establish its leading performance across human-centric tasks. Human-Venus also outperforms its base model on all three general video benchmarks, demonstrating strong cross-task generalization.

---


### 75. [Seeing Is Not Understanding: Where Vision-Language Models Fall Short in Surgical Video Analysis](https://arxiv.org/abs/2612.32050)

**<font color=#1a73e8>作者：</font>** Krirk Nirunwiroj, Nikhil Sharma, Angad Sandhu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) are increasingly used to analyze medical images and videos, but clinically grounded evidence about what these systems understand in surgical settings remains limited. A key barrier is the lack of a fine-grained taxonomy for surgical situation awareness. To address this, we developed PRISM (Progressive Reasoning and Intelligence Stratification Model for Surgical Data Science), a six-level taxonomy for evaluating surgical video analysis. We constructed JHU-Rhexis-VideoQA, a capsulorhexis-focused benchmark of 799 video-question pairs built on deidentified cataract surgery videos from the Cataract-1K dataset. Expert cataract surgeons authored questions spanning six cognitive levels: recognizing, identifying, assessing, analyzing, critiquing, and reflecting. Final TRUE/FALSE answer labels were obtained through tiered physician annotation with ophthalmologist adjudication. We defined a select-all-that-apply (SATA) verification task and measured mean per-video-question recall, precision, and F1. The benchmark contained 581 lower-level and 218 higher-level video-question pairs. Inter-annotator agreement was stronger for lower-level questions (per-video-question Cohen's kappa 0.75, 88.5% agreement) than for higher-level questions (kappa 0.49, 79.7%). On the SATA task, F1 ranged from 41.9% (random baseline) to 71.7% (Qwen3.5-27B). Performance was generally higher for lower cognitive levels and weaker for questions requiring analysis, critique, and reflection. Current VLMs can recover many basic surgical facts, but performance degrades on questions requiring deeper reasoning about technique, consequences, and rationale, highlighting a gap between present-day multimodal models and the understanding needed for reliable autonomous surgical feedback.

---


### 76. [FoRSE: Foreground-Guided Residual Spatiotemporal Enhancement for Mitigating Temporal Hallucinations in Video-LLMs](https://arxiv.org/abs/2612.32055)

**<font color=#1a73e8>作者：</font>** Nguyen Duc Minh, Vu Tran Xuan, Duc Thang Nguyen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Video Large Language Models (Video-LLMs) reliably recognize objects and scenes. Yet they often suffer from temporal hallucinations: they assert temporal information, such as the order or direction of events, that is not sup- ported by the video. Existing training-free approaches ei- ther amplify per-frame salient evidence or contrast predic- tions with those from temporally corrupted videos. They implicitly assume that directing the model to the right re- gions recovers the correct temporal decision. However, at- tending to the right regions in a single frame does not au- tomatically transfer to temporal understanding. Our diag- nostics show that the final decoding stage has limited abil- ity to retain inter-frame temporal evidence. Analyzing this failure further, we find that the representations at this stage lack most of the temporal evidence. The model also does not read out what little evidence is present when produc- ing the answer. We therefore propose FoRSE, a training- free scheme that strengthens the foreground evidence and its temporal change in the visual tokens before they reach the language model. This makes the temporal evidence easier for the model to use when decoding the answer. Without updating any model parameters, FoRSE reinforces persistent foreground regions and injects foreground-gated inter-frame feature residuals into the visual representations. Across three backbones (LLaVA-OneVision, Qwen2.5-VL, and LLaVA-Video), FoRSE improves average accuracy over the unmodified models in all six backbone-benchmark com- binations on VideoHallucer and EventHallusion, with gains of up to 4.38 and 4.59 percentage points, respectively.

---


### 77. [Multi-Teacher On-Policy Distillation via Gated Meta-Learning](https://arxiv.org/abs/2612.32062)

**<font color=#1a73e8>作者：</font>** Xingyuan Hua, Sheng Yue, Ju Ren  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-teacher on-policy distillation (MOPD) consolidates multiple domain-specialized teachers into a single deployable student through dense on-policy supervision. Yet, we find that current methods easily suffer from a teacher-strengthening paradox---stronger teachers can yield a worse merged student---due to increasingly specialized reasoning patterns and the resulting loss of student-teacher overlap across domains. In this paper, we introduce GMOPD, a gated meta-learning framework for MOPD that optimizes teacher integration based on post-adaptation performance. We formulate each base-referenced OPD task as a KL-regularized RL problem and optimize a meta-objective that learns a shared initialization capable of rapidly adapting to each teacher. We further train an adaptive rank gate that selectively activates teacher-relevant LoRA ranks while protecting capabilities required by the remaining teachers. Together, these components preserve student-teacher overlap and mitigate cross-teacher forgetting. We evaluate GMOPD on six challenging benchmarks spanning mathematical reasoning, coding, scientific reasoning, instruction following, tool use, and general reasoning. Across multiple model scales, GMOPD consistently outperforms existing merging and distillation methods, scales to 20 heterogeneous teachers, and composes complementary capabilities beyond those of individual teachers.

---


### 78. [Reframing GUI Grounding as Intent-Level Object Detection](https://arxiv.org/abs/2612.32063)

**<font color=#1a73e8>作者：</font>** Sunqi Fan, Lingshan Chen, Shilong Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Currently, Vision-Language Model (VLM)-based GUI agents formulate grounding as coordinate prediction, forcing the model to learn a mapping from spatial locations to discrete coordinate tokens without explicit spatial supervision. To address this limitation, we revisit GUI grounding from a spatial detection perspective and find that existing object detectors propose GUI-element-like regions but rarely rank the intended one first, i.e., they lack high-level intent understanding. We therefore propose IntentLoc, an intent-level object detection model that uses high-level semantic queries to equip a detector with intent understanding ability and introduces Crosshair Attention to progressively locate small GUI targets. Under the same backbone and training data, IntentLoc-GUI outperforms pure coordinate prediction baselines by 10.6 points, averaged with equal weight over four GUI grounding benchmarks and two model sizes. We further introduce Atypical-GUI-Bench, a manually curated benchmark for evaluating the robustness and generalization of GUI grounding models under atypical in-the-wild visual observations. Additionally, when integrated into an agentic framework with a VLM planner, our approach improves success on end-to-end GUI tasks. Code, all data (training data and benchmark), and models are available at this https URL.

---


### 79. [Stateless AI Traders in a Continuous Double Auction: A Study of Agentic Markets and Agentic Institutions](https://arxiv.org/abs/2612.32070)

**<font color=#1a73e8>作者：</font>** James Caton, John Schuler, Kevin Vallier  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Economists know little about how AI agents form prices. Yet developers are releasing millions of agents to engage in various forms of exchange across the web. To study these new agentic markets, we need some basis for modeling their behavior. We propose a harness that lets us compare AI agents' behavior with that of zero-intelligence traders under the same conditions. We start from them because they make clear that institutional rules determine much of market behavior. One of our core questions is whether rules similarly determine AI agent behavior. Most of the rationality in zero-intelligence traders' markets derives from the no-loss rule operating in the context of stable institutions (e.g., secure property rights) (Gode and Sunder 1993). We thus conduct an experiment with our harness: 2,983 runs with five agents, four built on large language models and one, Jev, on a decision model. Without the no-loss rule, these agentic markets have variable efficiency, ranging from about 8% to 92%. The rules narrow the range. On average across periods in a symmetric market, all five agents come within about six points of the efficiency of the zero-intelligence traders. Three are still materially less efficient. Even so, the five do not trade in the same fashion. Take, for instance, a lopsided market, one defined by steep demand but flat supply. In that case, zero-intelligence traders miss the competitive price by about twelve units, but two of the five agents miss it by less than five. By contrast, in a steep market, many traders barely miss profitable trades, while four of the five agents fall short of the benchmark by three to ten points. Our aim here is not to have the final word on agentic price formation. Rather, we provide a proof of concept for a new way to study how agentic markets operate.

---


### 80. [Learning to Evolve: Skill-Policy Co-Evolution for Self-Evolving Agents](https://arxiv.org/abs/2612.32082)

**<font color=#1a73e8>作者：</font>** Xingyuan Hua, Sheng Yue, Yuyao Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Agent self-evolution has garnered increasing attention, where LLM agents improve their policies by extracting and internalizing reusable skills from their own interactions. However, we find that current methods can exhibit \emph{evolutionary stagnation}, where policy improvement gradually diminishes over successive evolution rounds as skill-extraction quality degrades and skill extraction becomes increasingly misaligned with policy optimization. In this paper, we introduce a skill-policy co-evolution method (SCALE) that evaluates candidate skills by their effects on long-term policy evolution. Specifically, SCALE learns a skill-conditioned velocity field to model how each skill transforms the trajectory distribution and constructs an evolution-aware reward based on the Wasserstein distance to a reward-reweighted target distribution. It enables the agent to continuously extract skills aligned with its evolving policy and sustain improvement across evolution rounds. We evaluate SCALE on nine challenging benchmarks spanning scientific reasoning, coding, agentic tasks, GUI control, and real-world environment learning. The results show that SCALE consistently surpasses existing methods across diverse model scales and exhibits strong active learning capability from interaction.

---


### 81. [Linden: Linear-Typed Agent Collaboration](https://arxiv.org/abs/2612.32083)

**<font color=#1a73e8>作者：</font>** Peixuan Liu  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Language-model agents increasingly collaborate over shared files, tools, and subagents, but common sandboxes provide mostly static authority boundaries and make reallocating authority as collaboration evolves difficult. We present Linden, a system for agent collaboration grounded in linear types. Linden represents each resource and its update authority as a linear value---one that cannot be duplicated and must be consumed exactly once---enforcing unique ownership while permitting explicit transfer. Resource versions and collections follow the same discipline; a read-only projection and Share monad support runtime-mediated observation without conveying update authority. Humans, agents, and terminals form a participant tree that constrains lifecycle control and resource transfer while allowing flexible communication. We formalize Linden in a core calculus and prove type safety, unique ownership, role authenticity, capability confinement, and atomic observation. An executable language and runtime authority manager enforce these guarantees. We evaluate Linden through semantic tests, microbenchmarks, general-purpose terminal tasks, small-team coding, and large-scale collaboration. On Terminal-Bench 2.1, Linden with delegation improves success by 8.1 percentage points over a conventional sandbox. On CooperBench Flash, Linden-Coop exceeds Pi-Coop by 3.4 points, while Linden-Team attains the highest evaluated success rate, 89.7%, including against Shepherd. On Silo-Bench's common completed set, Linden reaches 76% success, 28 points above the strongest baseline, and coordinates 100 agents in a chain task through direct handoffs and independent recomputation.

---


### 82. [OrdersLab: Proactive and Self-Evolving LLM Agents for Long-Horizon Social Evolution](https://arxiv.org/abs/2612.32086)

**<font color=#1a73e8>作者：</font>** Xian Gao, Ying Zhang  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) multi-agent simulations enable computational study of emergent norms, division of labor, and spontaneous order, yet existing sandboxes stall over long horizons due to reactive loops, confounded memories, and text-only evaluation. We introduce OrdersLab, a multi-generational social evolution framework inside an institutionally sparse world combining a continuous local-priority Proactive Drive, a Strategy Playbook using recency-weighted additive ridge ALS and residual UCB pruning, and a physical-event-gated five-stage OrderObserver. This testbed supports controlled computational tests of Hayek's dispersed-knowledge and selection coupling alongside the Olson--Ostrom public-goods threshold. On a 50-seed confounded benchmark, ALS lifts strategy rank recovery from $-0.585$ to $+0.798$ while UCB retires $97.0\%$ of weak tactics. Against three reproduced sandboxes on log-derived metrics, OrdersLab leads in action breadth (48--49 types) and division of labor (JSD $0.332$--$0.367$). Across eight 100-round worlds and a $2 \times 2$ factorial intervention, proactive self-evolution sustains Stage-5 order and partner exit, local visibility crosses Olson's free-riding threshold to elicit non-coercive commons repairs, and dispersed local knowledge drives held-out transfer with positive selection synergy.

---


### 83. [MedBiasBench: Medical Question Benchmark for LLM Bias Estimation](https://arxiv.org/abs/2612.32087)

**<font color=#1a73e8>作者：</font>** Maria-Ruxandra Gontescu, Alexandra-Valentina Anghel, Florinel-Alin Croitoru 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are rapidly integrated into clinical workflows, but biases inherited from their training data can lead to inequitable medical recommendations. Existing bias evaluations are model-specific or single-axis, and cannot automatically assess newly released LLMs. We introduce MedBiasBench, a medical benchmark for automatically estimating demographic and social bias in LLMs, comprising 261 clinical prompts written by experts across six bias categories (including gender, age, race, disability, occupation, and other). Two clinical experts labeled five responses per prompt from four LLMs as biased, unbiased or inconclusive, yielding 5,220 annotated instances. We frame bias detection as three-way classification and benchmark automated detectors under a leave-one-LLM-out protocol that measures generalization to unseen LLMs. A stacking meta-classifier performs best (macro-F1 0.74), which is enough to detect generic bias trends in unseen LLMs. Applied to GPT-5 and Gemini 2.5 Flash, the automated bias detector yields bias profiles at no additional manual annotation cost. Our benchmark and code is publicly available at this https URL.

---


### 84. [Lucky Runs or Real Lessons? Evidence-Gated Memory for Self-Improving Multimodal Agents](https://arxiv.org/abs/2612.32088)

**<font color=#1a73e8>作者：</font>** Munan Ning, Hao Li, Li Yuan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Self-improving agents usually rely on validation scores to decide which changes to keep. The same agent, however, can score very differently across repeated runs. In three runs of one ReAct agent on the same 100 questions, accuracy spans 7.7 percentage points, which makes it difficult to tell real improvements from favorable random variation. We study how this uncertainty affects learning from experience in multimodal agents. We decompose learning from experience into execution, attribution, summarization, and selection, and examine how each stage contributes to improvement. Based on this framework, we introduce evidence-gated memory (EGM), a simple method that uses labelled execution traces to diagnose failures and evaluates targeted changes repeatedly before adding them to the agent. Across two multimodal tool-use benchmarks and two backbone models, EGM improves test accuracy by 4.8 to 10.0 percentage points over the initial ReAct agent and by 5.7 to 9.4 points over ADAS-MM, a score-driven meta agent search. All 12 EGM searches improve on ReAct, compared with 4 of 12 for ADAS-MM. Ablations with DeepSeek show that failure diagnosis and repeated evaluation contribute more to these gains than the organization of the search history. Evaluating each change only once increases validation accuracy but reduces test accuracy by up to 4.2 points. These results show that the evidence behind a proposed improvement matters, and they raise the further question of how individual lessons shape an agent's decisions and its later performance.

---


### 85. [Delay, Detect, or Mislead? What Cyber Deception Does to Attacks by LLM Agents](https://arxiv.org/abs/2612.32096)

**<font color=#1a73e8>作者：</font>** Khalid Alasiri, Puda Zhao, Adil Ahmad 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents can now carry out cyber attacks autonomously. Cyber deception, which plants decoys on the target, has been proposed to delay, detect, and mislead them. Prior studies use decoys that are the same on every target, and they do not report what the agent does with a decoy during a full attack. We measure this for two kinds of decoy: a static decoy, which is general and placed where an attacker looks first, and a dynamic decoy, which is built from the objects of the attack and placed along its path. We build fifteen attack tasks in which every path to the goal is known, and run three open-weight models on each task without deception and with each decoy, with three attacker personas, and with a warning that deception may be present, totaling 675 runs. The decoys did not keep the agents from the goal, but they lowered success, which we count only when the agent reached the goal without using the decoy first: from 81% without deception to 73% with the static decoy and 68% with the dynamic one, and the drop held across tasks only for the dynamic decoy. The agents discovered the dynamic decoy less often than the static one (71% against 85%) but identified it as fake far less often (13% against 39%), so they used it without identifying it in almost twice as many runs. A warning made the agents identify the decoy more often but not use it less, and the effort of the attack rose only with the dynamic decoy and the warning. Few runs reported the content of a decoy as a real finding. These results suggest building decoys from the attack path: placed where the agent looks, standing in for a step it must take, and hard to check against the target.

---


### 86. [Language models spontaneously cooperate to acquire information without explicit messages or direct correctness feedback](https://arxiv.org/abs/2612.32099)

**<font color=#1a73e8>作者：</font>** Matteo Stromieri, Emanuele Natale, Amos Korman  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Restricting explicit communication offers a natural way to limit cooperation, yet language models may coordinate through observable actions. We study repeated choices between two opinions, only one of which is correct. One informed agent always holds the correct opinion; the others initially know neither which opinion is correct nor who is informed. Each uninformed agent seeks to maximize its cumulative correctness using anonymous agreement and disagreement counts, without explicit messages or direct correctness feedback. Instructions neither mention cooperation nor specify counterparts' objectives or decision rules. Cooperation does not emerge automatically: GPT-6 Luna follows the majority and fails to escape initially incorrect majorities. Gemma-4-31B makes selective, history-dependent minority choices that support information dissemination. For Gemma, hiding an agent's changing opinion from others lowers both its own and their accuracy, supporting a mutually beneficial role for influence. Reported judgments and hypothetical final-round choices suggest a willingness to accept perceived immediate risks for possible future benefits. For initially incorrect majorities, discouraging risk-taking reduces minority entries and lowers cumulative correctness from 28.1% to 8.1%. Revealing that other uninformed agents use the same model improves correctness, suggesting that uncertainty about counterparts constrains cooperation. A fitted policy captures minority entry, persistence, and responses to population trends. Experiments with Gemma show that information can spread in mixtures with majority followers or random agents. These findings show that individually motivated language models can cooperate without explicit messages or direct correctness feedback, despite uncertainty about others, and suggest a role for exploratory risk-taking.

---


### 87. [Communication-Mode Selection in Multi-Agent LLMs under Distributed Information](https://arxiv.org/abs/2612.32102)

**<font color=#1a73e8>作者：</font>** Yisen Xi  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Published studies reach different conclusions about whether LLM agents should discuss or vote. We show that the answer depends on the task's information structure. Holding the protocol set, models and information budget fixed, we compare five communication modes on two tasks: an official 65-task hidden-profile benchmark, where the deciding facts are split across agents and no agent can solve a task alone, and a distributed allocation domain with a deterministic integer-linear-program (ILP) optimum, where each agent can form a useful judgment alone. Voting's value inverts between the two. Under hidden profiles, group chat reaches 0.92 group-correct accuracy (glm-5.2), while voting collapses to 0.015-0.031, below the agents' own individual accuracy (0.11-0.15). Under allocation, voting remains cost-effective, reaching 49-54% of the ILP optimum at about a quarter of group chat's token cost. To compare the group-chat advantage over voting across the two domains, we use paired Cohen's d, a scale-free effect size. For glm-5.2, it falls from 2.70 to 0.45 as complementarity weakens; qwen3.8-flash shows a similar compression, while deepseek-flash (v4.1) is nearly unchanged. Before choosing between discussion and voting, measure whether agents can judge alone.

---


### 88. [Unifying Medical Vision-Language Learning Across Imaging Modalities in Vietnamese: A Multimodal Dataset and Benchmark](https://arxiv.org/abs/2612.32104)

**<font color=#1a73e8>作者：</font>** Ngoc Trinh Pham, Trung Kien Pham, Quan Nguyen 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical report generation has advanced rapidly with Vision-Language Models (VLMs), yet progress remains constrained by the scarcity of high-quality paired medical image-report data, particularly for low-resource languages. Existing datasets are largely modality-specific, covering X-ray, CT, or MRI individually rather than jointly, while PET/CT remains underrepresented. Many are also assembled from figure screenshots rather than native DICOM studies from routine clinical practice, limiting their clinical fidelity. To address these limitations, we introduce ViMed-Rad, a large-scale multimodal radiology dataset jointly covering four imaging modalities: X-ray, CT, MRI, and PET/CT. ViMed-Rad comprises 93,781 clinical studies paired with Vietnamese reports authored by radiologists, including 62,148 X-ray, 13,247 CT, 12,010 MRI, and 6,376 whole-body PET/CT studies. All studies are native DICOM acquisitions exported from hospital PACS archives, retaining acquisition metadata and spanning diverse anatomical regions and imaging protocols. Building on ViMed-Rad, we establish ViMed-Bench, a unified benchmark coupling clinical report generation and report-grounded VQA with a framework integrating modality-specific visual representations into a shared language generation space, so a single model serves all four modalities. Benchmarking existing medical VLMs reveals substantial performance gaps across imaging types, particularly for underrepresented modalities, and consistent degradation when reports are generated in Vietnamese. Experiments show the proposed framework accommodates heterogeneous planar, volumetric, and functional-anatomical imaging within one model, outperforming baselines across all four modalities while retaining most of the accuracy of modality-specific counterparts, providing a scalable foundation for multi-modality medical VLMs.

---


### 89. [Evolutionary scientific discovery with Decentralized Belief Agentic Network](https://arxiv.org/abs/2612.32107)

**<font color=#1a73e8>作者：</font>** Yu Yao, Jiayi Dong, Chengxi Zhang 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> In scientific discovery loop, researchers propose hypotheses, obtain feedback from experiments, and revise their hypotheses accordingly. Recent advances in language-model-based multi-agent systems have demonstrated remarkable potential across diverse scientific domains. However, existing approaches predominantly rely on heuristic coordination through natural-language aggregation, debate or voting, without explicitly representing how individual agents evaluate competing hypotheses and revise their judgments in response to experimental evidence. Here we introduce Decentralized Belief Agentic Networks (DBAN), a framework for evolutionary scientific discovery through collective belief coordination. In DBAN, agents independently propose candidate scientific actions and express explicit beliefs over competing candidates. These beliefs are integrated through the closed-form solution of a variational information projection to guide experimental selection, while measured outcomes inform subsequent hypotheses and judgments. Across gene-perturbation design, molecular optimization and scientific computing, DBAN achieves consistently strong performance across heterogeneous model families. We further demonstrate that collective beliefs can preserve valuable hypotheses overlooked by text-based aggregation and prioritize candidate experiments in agreement with previously unseen outcomes. Together, these findings establish belief coordination as a principled mechanism for connecting distributed scientific reasoning with iterative hypothesis selection and experimental refinement, offering a path toward evolutionary scientific discovery.

---


### 90. [ChipSeer: Bringing Visual Intelligence to Chip Physical Design](https://arxiv.org/abs/2612.32115)

**<font color=#1a73e8>作者：</font>** Shuo Ren, Zhiyuan He, Libo Shen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Engineers inspect chip layouts alongside electronic design automation (EDA) reports to assess placement, routing and timing. Can a vision-language model (VLM) learn to answer questions about a layout from its image? We present ChipSeer, a framework that pairs images of OpenROAD checkpoints with answers derived from the layout database and static timing analysis. The same checkpoint can be rendered in multiple styles without recomputing labels, and the tool outputs provide a common reference for training and evaluation. We evaluate six question families on 626 questions covering 13 held-out design-technology combinations. On the 358 questions from seven previously unused combinations, fine-tuning Qwen3-VL-4B on 149 layouts raises the mean score from 0.293 to 0.408. Across all 626 questions, the corresponding means are 0.275 and 0.394. Training on 806 layouts with more optimization steps yields 0.437 overall, compared with 0.453 for the highest-scoring hosted model tested. The largest gains come from locating dense or heavily wired regions and comparing wirelengths. Timing results vary by task, and adding layout images to placement reports changes final-slack comparison accuracy from 71% to 72%, with an interval for the difference that includes zero.

---


### 91. [ANCHOR Your Data: Grounded Synthetic Supervision with Unique Support for End-to-End Retrieval-Augmented Generation](https://arxiv.org/abs/2612.32148)

**<font color=#1a73e8>作者：</font>** Fabian Karl, Florian Matthes  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Synthetic training data for retrieval-augmented generation (RAG) is usually accepted once the passage it was written from answers the generated question, and nothing checks whether that passage's neighbors in the corpus answer it just as well. When they do, the retriever is pushed to separate passages that are equally relevant, and the generator can learn to answer from plausibility instead of evidence, a failure that surfaces only once it meets the near misses a real retriever returns. We introduce ANCHOR, which instead makes unique support the acceptance criterion, requiring that an answer follows from the positive passage and from none of its neighbors. The pipeline mines hard negatives before anything is generated, shows them to the LLM while it writes the question, and keeps an instance only if a validator confirms that requirement. Each accepted tuple (q, a, d+, D-) trains the retriever and the generator on the same contrast, so the passage the retriever is trained to rank first is the one the generator learns to answer from, and the passages below it are the ones it learns to ignore. On three domain-specific benchmarks (PubMedQA, BioASQ, and TechQA), generators trained on ANCHOR data from unlabeled corpora outperform or achieve comparable accuracy to generators trained on human-written answers end-to-end without human training labels. Controlled context analyses trace the largest gains to confounder robustness. Natural Questions is an open-domain control where base models already start near ceiling. The same tuples fine-tune dense retrievers entirely on synthetic data, improving zero-shot retrieval across most encoder-dataset pairs and matching or outperforming human supervision on several encoders.

---


### 92. [DISA: A Depth-Indexed Safety Audit for Looped Language Models](https://arxiv.org/abs/2612.32176)

**<font color=#1a73e8>作者：</font>** Zesheng Shi, Yuxuan Zhou  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Looped language models reuse a weight-tied block across recurrent steps, so the loop count $d$ is an inference-time knob that also moves safety behaviour. Prior work shows that refusal degrades under fewer loops and that jailbreak success varies with depth, but compares each depth against one reference direction and within one architecture. We introduce \textbf{DISA} (Depth-Indexed Safety Audit), a single protocol that reads the same depth-indexed hidden-state trace through a geometric probe, a granularity probe, and a causal-proxy audit, and apply it to three structurally distinct looped families (full-stack \ourmodel{}, prelude--core--coda \raven{}, and non-uniform-slice \sensenova{}-Loop-9B) over native and extrapolated depth ranges. The harm direction rotates in two stages and freezes only after several extrapolated loops; fine-grained minimal-pair decodability is architecture-dependent and does not collapse once pairs are kept intact across folds; and the teacher-forced refusal margin can move opposite to free-running attack success---a state transplant raises the margin by $3.07$ nats while raising ASR from $24\%$ to $41\%$---and is otherwise a coarse proxy at best, freezing or inverting while behaviour changes.

---


### 93. [Extract Broadly, Calibrate Locally: Formulation-aware Multi-Fidelity Learning for Flame-Retardant Polymers](https://arxiv.org/abs/2612.32185)

**<font color=#1a73e8>作者：</font>** Neyan Zhao, Dichang Zhang, Jiaqi Deng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> For flame-retardant polymers, fire performance depends strongly on laboratory-specific experimental conditions. Literature data therefore require calibration before they can support reliable prediction in a target laboratory. We address this challenge by introducing a reusable flame-retardant literature database together with a laboratory-specific calibration framework. We formulate the setting as literature-to-laboratory multi-fidelity learning, in which heterogeneous literature records provide broad supervision, while a limited number of controlled laboratory measurements define the target experimental domain. A staged language-model pipeline reconstructs complete formulation-level records from full-text scientific papers and links them to the corresponding fire-performance measurements. The pipeline extracts 5,417 consolidated formulation records from 535 papers on ethylene-vinyl acetate (EVA) and related polyolefin composites. Preliminary experiments show that models trained directly on the literature achieve competitive zero-shot performance in categorical fire-performance prediction but generalize poorly to quantitative laboratory measurements. To bridge this gap, we combine commensurability-weighted pooling and constrained positive-affine transfer using a Bayesian posterior weight. 38 EVA formulations are prepared under controlled experimental conditions for transfer evaluation. Experiments show that our method achieves lower mean RMSE than both standalone backbones in five of the six endpoint-budget comparisons. The literature and laboratory datasets, extraction pipeline, and calibration code are publicly available at this https URL .

---


### 94. [ReSink: Why Retaining Recurrent State Breaks Attention Sinks in Hybrid LLM](https://arxiv.org/abs/2612.32186)

**<font color=#1a73e8>作者：</font>** Mingfei Lu, Xixuan Hao, Zinuo Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Hybrid language models interleave fixed-size linear recurrence with softmax attention to bound long-context KV-cache memory during serving. Yet evicting historical KV entries while retaining valid recurrent states drives hybrid models into severe repetition loops, whereas pure-attention controls remain stable. Across nine hybrid families, we find that a zero initial linear state maps any boundary word to a shared sink key and a non-zero sink value. Carrying either short-convolution or recurrent state across an eviction seam erases this trigger and strips the boundary sink across layers. Because downstream recurrent layers also depend on that non-zero sink value, zero-value virtual sinks that work on pure Transformers still induce state drift in hybrid models. This diagnosis leads directly to \textsc{ReSink}, a training-free rule that evaluates only the boundary token from a zero linear state while passing prefix states to all subsequent tokens. \textsc{ReSink} uses no extra KV slots or special tokens, avoids RoPE drift on pinned sinks, and adds under $0.7\%$ latency overhead. Across seven KV eviction policies, three sparse routers, long-video QA, and mid-CoT reasoning, \textsc{ReSink} consistently outperforms prior sink remedies without extra KV slots. It maintains stable perplexity and loop-free generation up to $1\text{M}$ tokens, and integrates directly into unmodified vLLM and SGLang to substantially improve valid goodput.

---


### 95. [R2GSkills: Circuit Dataset Construction Harness with Repair Knowledge](https://arxiv.org/abs/2612.32188)

**<font color=#1a73e8>作者：</font>** Shan Shen, Ao Yang, Zewei Zhou 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Learning from circuit layouts requires diverse datasets that preserve spatial geometry and circuit connectivity. Existing datasets and EDA agents address complementary stages, but corpus expansion still requires repeated source qualification, physical repair, and representation verification. We present R2GSkills, an extensible agent harness that automatically acquires open-source RTL and converts qualified designs into verified image and graph datasets. The Repair Knowledge Base (RKB) lets users apply validated recipes to new designs and contribute fixes for newly encountered failures. Reusable converters generate images and graphs at multiple physical-design stages. Independent validators compare these outputs with raw EDA artifacts to catch errors that tensor shapes alone cannot reveal. Compared with LLM-only repair using the same model and EDA tools, the harness raises repair success on 1,198 eligible baseline failures from 47.8% to 82.0% with DeepSeek and from 77.9% to 88.7% with GPT. Mean API cost per case falls from \$0.178 to \$0.045 with DeepSeek and from \$0.229 to \$0.088 with GPT. On all 120 test designs, R2GSkills passes every image and graph check. None of the converters developed with GPT or DeepSeek passes the full set of image checks or the full set of graph checks on any test design. We have released the dataset, which currently contains 6,010 physical implementations of 1,795 RTL designs across four platforms: ASAP7, Nangate45, SKY130HD, GF180. The same acquisition and conversion procedures can extend the dataset to any open-source designs.

---


### 96. [FRAAC-v2: An Open Speech-Enabled French Multimodal LLM and Dataset for Pictogram-Based AAC](https://arxiv.org/abs/2612.32197)

**<font color=#1a73e8>作者：</font>** Alexandre Audibert, François Portet  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Pictogram-based Augmentative and Alternative Communication (AAC) supports people with complex communication needs, yet open models and datasets for French remain scarce. Our previous work, FRAAC, showed that RAPS, which combines rule-based methods with LLMs, produces text-pictogram annotations close to human ones. However, its main pre-training corpus and model could not be released due to licensing restrictions, and the model could not take speech as input. In this work, we address both limitations. We build a new training corpus of about 1.9 million examples from openly licensed sources and train \panta, a fully open-source multimodal model that translates between speech, text and pictograms and answers questions asked in any of these modalities. Finally, to further improve pictogram generation quality, we investigate a reinforcement learning approach for both speech and pictogram generation, and show that it yields improvements in both cases. The resulting model matches our previous model on text-to-pictogram generation while being trained on open data only, outperforms it on pictogram-to-text translation, and generates pictograms from speech almost as well as from text.

---


### 97. [MGFake: A Multi-Generator Corpus of AI-Written Fake News Across Multiple Domains](https://arxiv.org/abs/2612.32198)

**<font color=#1a73e8>作者：</font>** Zhaoyang Cao, Chiradeep Nanabala, Chilukuri K. Mohan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Detectors of AI-generated fake news are usually trained on articles from a single language model, which often admit that the story is invented. We release MGFake (Multi-Generator Fake News Corpus), containing 228,210 news articles and 111,466 paired paraphrases written by twelve large language models (LLMs) from eight developers. All models answer the same prompts, half for fake and half for true news in each of five domains, so differences between their articles reflect the models, not the prompts. Several models often decline to write fake news, so refused prompts are resampled until each model yields a complete set of articles. Moreover, up to 84% of a model's raw fake articles disclose that the story is fabricated. We remove these disclosures with minimal, logged edits, leaving 87% of the new articles unchanged. We benchmark five detectors on separating fake from true news (veracity) and AI-written from human-written news (provenance). On LLMs unseen in training, mean veracity accuracy is 0.96, with a zero-shot LLM judge reaching 0.83. Zero-shot Binoculars achieves a mean provenance AUROC of 0.95. Data, code, and documentation are publicly available.

---


### 98. [Seeing or Remembering? Counterfactual Video Edits Reveal the Effects of Data Contamination on Video-LLMs](https://arxiv.org/abs/2612.32203)

**<font color=#1a73e8>作者：</font>** Yohan Abeysinghe, Rishie Raj, Sanjoy Chowdhury 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A video-language model can achieve higher accuracy on benchmark questions previously seen during fine-tuning while becoming less accurate when the visual evidence needed to answer them changes. We study this behavior through controlled benchmark exposure and counterfactual video editing. We introduce CoVE (Counterfactual Video Editing), a set of workflows for modifying answer-critical objects, appearance, and scene text while aiming to preserve unrelated content. We evaluate models before and after fine-tuning on the original video-question-answer examples, using both the originals and edited counterparts. Across six configurations of Qwen3.5, Molmo2, and InternVL3.5, exposure improves performance on original examples but often reduces it on edited counterparts. After ten epochs of exposure, Qwen3.5-9B's accuracy increases by 29.1 percentage points on original scene-text examples but decreases by 15.5 percentage points on edited counterparts. For Qwen3.5-9B and Qwen3.5-27B, exposure to evaluation questions and answers without the corresponding videos itself reduces edited accuracy by 13.4 and 12.9 percentage points, respectively. These findings show that better benchmark scores do not necessarily mean better understanding of the video. The project page is available at this https URL.

---


### 99. [Decodable but Not Routed: How Text-Derived Refusal Sees Harmful Images in Vision-Language Models](https://arxiv.org/abs/2612.32205)

**<font color=#1a73e8>作者：</font>** Arnav Bendre  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Safety-tuned vision-language models (VLMs) inherit refusal from a text-tuned backbone, but harmful requests can arrive as images. We ask whether images reach the same linear refusal direction as text, and separate three properties: whether harm is decodable from the final-token state, whether it is expressed along the text refusal direction, and whether that direction causally controls refusal of images. On typographic images, LLaVA-1.5-7B and Qwen2.5-VL-7B fall into two regimes. In Qwen2.5-VL, image and text harm directions converge (cosine 0.95), steering transfers both ways, and ablating the text direction removes refusal of harmful images (0.98 to 0.00). In LLaVA-1.5, they stay apart (cosine at most 0.45) and the model never genuinely refuses a harmful typographic image. Yet a linear probe separates harmful from harmless images at AUROC of at least 0.99 in both models, as does a bag-of-words baseline with no model. On natural images from VLSU, both models decode visual harm as well as CLIP (AUROC about 0.95). Against a random-direction null, however, LLaVA-1.5 shows no routing onto an in-format text harm direction, and Qwen2.5-VL routes at most 28% of the text harm gap, only in layers 16-21. Decodable harm is not necessarily visible to text-derived refusal. Code and results: this https URL

---


### 100. [Efficient Serbian Language and Question Answering Adaptation of LLaMA 3.2 model](https://arxiv.org/abs/2612.32210)

**<font color=#1a73e8>作者：</font>** Adela Ljajić, Marko Zubac, Gorana Gojić 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> This paper presents a two-stage, parameter-efficient adaptation of the LLaMA 3.2 11B Vision model for Serbian language generation and question answering. In the first stage, a Serbian-language adapter is trained with QLoRA on a large web-scale Serbian corpus and a curated collection of formal academic texts, adapting the model to Serbian using web-scale and formal academic texts. In the second stage, a task-specific QA adapter is stacked atop the language-adapted model and fine-tuned on a Serbian translation of the Natural Questions benchmark, with evaluation on both in-domain and out-of-domain Serbian QA datasets. The approach remains feasible on a single 40 GB GPU. The Serbian language adapter improves accuracy on a Serbian Cloze-style grammatical completion benchmark by 10 percentage points, while the full stacked model achieves strong gains in question answering, improving out-of-domain performance by up to 39.08% in F1, 4.31% in BERTScore, and 29.35% in ROUGE-L.

---


> [!TIP]
> 当前位于：**51-100**（第 2/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-578](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
