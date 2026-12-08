# 🧠 大模型相关研究 | 2026年12月09日

> 本类共 **558** 篇论文：已确认 **525** 篇，待复核 **33** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**551-558**（第 12/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | **551-558**

---

### 551. [NXDirection: Bringing the NX-bit to the Residual Stream](https://arxiv.org/abs/2612.11013)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Tamás Vörös  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Indirect prompt injection attacks exploit the absence of any enforced boundary between instructions and data in the shared token stream of a language model. We show that such a boundary is nevertheless encoded as a linear direction in the residual stream, recoverable by per-token difference-in-means on hidden states. Intervening on externally-sourced (untrusted) tokens at inference time, via forward-pass hooks at a small number of layers, yields a training-free defense against indirect prompt injection, which we call NXDirection by analogy to the NX-bit in operating-system memory. The defense relies only on token provenance to identify external-data spans, and assumes no knowledge of whether or where an injection appears within them; all external-data tokens are untrusted by construction. The projection along this direction is removed from every such token -- gated to fire only on tokens already projecting onto the instruction side. We evaluate on 9 instruct models across 3 families and 3 sizes (Llama-3, Qwen-2.5, Gemma-2; 2B-72B). On average, the defense lowers attack success rate from 41.2% to 0.05% on BIPIA and from 28.4% to 3.7% on AgentDojo, while clean-task utility is largely preserved on both benchmarks (BIPIA 78.8% to 75.4%, AgentDojo 38.0% to 36.7%). We compare against five published defenses: two prompt-engineering defenses, two prompt-injection detectors, and an LLM-based injection filter. Because the intervention runs inside the forward pass -- modifying residual-stream activations rather than rewriting the prompt beforehand or filtering the generation afterwards -- it is orthogonal to prompt-engineering and guardrail-based defenses and stackable with either.

---


### 552. [Contrastive Influence Score for Improving Midtraining on Multimodal Understanding](https://arxiv.org/abs/2612.11048)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Siyu Chen, James, Auden 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multimodal midtraining extends a pretrained checkpoint with further image, video and audio data. Influence-based selection ranks training samples by how closely their gradients align with a reference gradient on high-quality held-out data. Applying this approach to multimodal midtraining raises two challenges: reference gradients are biased by side information such as media, prompts and answer formats, and score levels differ across task categories, so global ranking distorts the data composition. We address these challenges with contrastive influence scoring and bucketed filtering. For each reference sample, we construct a corrupted answer with the same media, prompt and format. Subtracting the corrupted-answer gradient from the correct-answer gradient cancels their shared bias. Under the paper's assumptions, this contrastive reference is proportional to the negative gradient of the two-answer Group Relative Policy Optimization (GRPO) objective, so high-scoring training samples imitate a GRPO update. Bucketed filtering ranks samples within each task category and retains the same share of each bucket's model-input tokens. The contrastive reference changes score correlations with judged correctness from negative to positive across all six multimodal domains; ranking within buckets further improves agreement while preserving the data composition. We apply the filter to image data during midtraining of the mixture-of-experts model MM-35B-A3B. Across 20 image benchmarks, the fitted unfiltered learning curve requires about 1.7 times as many updates to match the filtered run's performance at 60 updates. On the dense model MM-8B, keeping the top half and top quarter yields about 4% and 9% lower image benchmark perplexity, respectively.

---


### 553. [Photo-ConceptARC: Can Photorealistic Analogies Improve Abstract Reasoning?](https://arxiv.org/abs/2612.11249)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Adrien Deliege, Claas Beger, Philipp Mondorf 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Benchmarks of abstract reasoning, like ARC-AGI or ConceptARC, express concepts such as counting or ordering through rules that transform integer grids, usually rendered as colored grids. These concepts also arise in everyday life images, where objects and their relationships may make the underlying rules easier to formulate. Therefore, we test whether photorealistic analogies can help large reasoning models solve abstract reasoning tasks. For that purpose, we design Photo-ConceptARC, a human-reviewed photorealistic adaptation of all 160 ConceptARC tasks. Then, we vary the support examples shown to four open-weight reasoning models, ask them to infer the rule underlying the tasks, and to apply their rules to held-out integer-grid queries. We found that adding our photos to integer-grid supports improves exact query accuracy for all four models, and that combining integer grids, rendered grids, and photos gives the highest performance for the best three models. To examine what models infer from photos alone, we asked human raters to assess their rules. They judged a vast majority of the rules consistent with the support examples and, in an exploratory automated evaluation of photorealistic queries, we found that models have significant visual analogical reasoning capabilities, although there is room for improvement in both the models and the evaluation process. All in all, by expressing the same tasks as grids and everyday scenes, Photo-ConceptARC makes it possible to study how the way a problem is presented shapes both the rules models infer and the tasks they solve. The dataset is available on Hugging Face at this https URL .

---


### 554. [Automated Evaluation Framework for Training Remote Sensing Foundation Models](https://arxiv.org/abs/2612.11413)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Shivangi Sarkar, Heidys Cabrera, Charith Wickrema 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large-scale remote sensing (RS) foundation model training can consume substantial computational resources before model failures or limits on downstream utility become apparent. We present an in-training evaluation framework that provides periodic checkpoint-level visibility into model behavior throughout training. The framework evaluates intermediate checkpoints, monitors optimization and validation trends across independently seeded runs, and assists with the identification of unstable training behavior. The evaluation pipeline measures representation quality on remote sensing downstream tasks before completion of a full training run. The pipeline features object detection, semantic segmentation, image classification, and reconstruction, including datasets from GEO-Bench, as well as DIOR-R and fMoW. We apply the framework to Vision Transformer models ranging from ViT-B through ViT-G, and to training configurations informed by compute-scaling principles. By coupling training diagnostics with recurring downstream evaluation, the framework helps distinguish promising training configurations from runs that warrant early investigation. This capability supports more informed and efficient comparison of model architectures, token budgets, and dataset choices under data and compute constraints. The proposed approach provides a reusable evaluation capability for improving the reliability, observability, and resource efficiency of remote sensing foundation model development.

---


### 555. [Rethinking Tabular Foundation Models for Decision Making with Enterprise Data: Ontology Renormalization for Transferable Representations](https://arxiv.org/abs/2612.11450)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Joongyeub Yeo, Christopher T. Symons  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The next frontier for enterprise AI will include the development of flexible, pervasive systems that can take enterprise-level objectives and automate decision-making in a manner that optimizes for them. Building such systems at scale requires foundation models specifically designed for enterprise data, yet private enterprise tables are generally not accessible as training data for general-purpose foundation models. Moreover, enterprise tables are fragmented across clients, campaigns, and operational units, with heterogeneous and often non-overlapping schemas. We address this challenge through ontology renormalization; rather than forcing heterogeneous schemas into a shared feature vocabulary, we map each row into a fixed set of G persistent, objective-aligned groups. We pretrain a tabular backbone with self-supervised grouped tabular JEPA (GT-JEPA). We study this framework in healthcare engagement, where new programs frequently face severe cold-start and sparse feedback. On proprietary program tables, leave-one-program-out evaluation with a frozen backbone and label-only holdout shows that GT-JEPA improves engagement-propensity ranking relative to the same grouped encoder without SSL. This suggests that the learned representation can transfer across programs, even when their data schemas differ and they come from several clients, and that downstream decision-making can be effectively supported from the shared backbone.

---


### 556. [Dual-Branch Adaptation of Geospatial Foundation Models for Satellite Image Time Series](https://arxiv.org/abs/2612.11516)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Jan Philipps, Barış Büyüktaş, Begüm Demir  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Satellite Image Time Series (SITS) provide rich temporal information for a wide range of remote sensing (RS) applications. Although recent Geospatial Foundation Models (GFMs) have demonstrated strong representation learning capabilities through large-scale self-supervised pretraining, their adaptation to SITS remains challenging due to their limited capability to model temporal content. To address this challenge, in this letter, we introduce a novel backbone-agnostic adaptation framework that extends pretrained GFMs to semantic segmentation of SITS. The proposed framework combines a foundation model branch that uses a lightweight temporal adaptation module to extract transferable spatial and spectral features with a temporal modeling branch that captures long-range dependencies. The complementary features extracted by both branches are integrated through a learnable feature fusion module and jointly optimized during fine-tuning. Due to its modular design, the proposed framework can incorporate different pretrained GFMs that process single-date images or SITS. Extensive experiments on the PASTIS and Sen4AgriNet benchmark datasets using three state-of-the-art GFMs demonstrate that the proposed framework consistently improves segmentation performance across different pretrained backbones, while introducing additional computational overhead. The code of the proposed framework is publicly available at this https URL.

---


### 557. [Reusable self-supervised multimodal foundation model for clinical prediction across hospital decision points](https://arxiv.org/abs/2612.11579)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Behrooz Mamandipoor, Martin Krause, Brian H. Park 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Clinical prediction models often rely on information from the current encounter and may not fully use the longitudinal patient record. We investigated whether self-supervised representations of patient history could provide reusable predictive information at three inpatient decision points: hospital admission, intensive care unit (ICU) admission, and hospital discharge. In this retrospective study, we analyzed 546,028 hospital admissions from 223,452 patients using MIMIC-IV and MIMIC-CXR. We pretrained two main Transformer encoders without outcome labels using a masked-token objective: (1) Codes-only, which included diagnoses, procedures, medications, and ICU procedure events; and (3) Multimodal, which additionally included laboratory measurements, chest radiographs, and their associated reports. Across 21 prediction tasks, we compared models combining the frozen history representations with decision-specific reference variables. Mean AUROC at hospital admission, ICU admission, and hospital discharge increased from 0.731, 0.754, and 0.831 with Codes-only to 0.795, 0.817, and 0.837 with Multimodal, respectively. The corresponding mean AUPRC increased from 0.410, 0.469, and 0.443 to 0.509, 0.552, and 0.459. Outcome-specific fine-tuning of the Multimodal encoder yielded higher AUROC and AUPRC point estimates than the frozen probe for 20 of 21 prediction tasks. Multitask fine-tuning reduced the number of fine-tuned models from 21 to three, with modest performance losses for several outcomes. These findings support self-supervised learning from multimodal longitudinal patient records as an approach for generating reusable representations for clinical prediction across different stages of hospitalization.

---


### 558. [The Trace of a Lucky Answer: Measuring Confidence on Chain-Following Tasks](https://arxiv.org/abs/2612.11641)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Litao Hu, Yutong Tang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A confidence gate uses a model's first answer to decide whether to spend more computation. We ask what confidence can know about answers that stay the same when the fact deciding them changes. In prompts that list chains of records, editing the value at the end of the queried chain reverses the correct binary answer. If the model's answer stays the same, one of the two answers is right only by luck, and confidence can tell it from its wrong twin only through how far the edit moved the score. Beyond one hop, in eleven of the twelve open models we test from 7B to 763B parameters, most correct answers are lucky in this sense, yet confidence still ranks them above their wrong twins (AUROC 0.59-0.72). A second edit, to the end of a chain the question did not ask about, shows that most of this signal is pooled, not specific to the question: the deciding value moves confidence as one candidate among the values on the page. From 6 to 36 chain ends, the pooled part falls to at most 0.35 of its six-end size while the part specific to the question shrinks far less, whether the prompt length or the chain length is held fixed; this rules out one attention-like competition giving the queried end the same margin on every prompt and pool size, but not one whose margin varies. On Wikipedia date comparisons, the same paragraphs and edits give confidence a weaker signal in ten of eleven models when each person is reached through a film than when the question names them. Under explicit error and escalation costs, recalibration fixes how often a gate escalates, but where most correct answers are lucky even the best confidence threshold recovers a median of 3% (at most 23%) of the gain of a router that knew which answers chain-of-thought would fix.

---


> [!TIP]
> 当前位于：**551-558**（第 12/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | **551-558**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
