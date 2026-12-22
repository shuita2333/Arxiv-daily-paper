# 🔐 大模型安全相关研究 | 2026年12月23日

> 本类共 **12** 篇论文

> 仅聚焦 LLM / MLLM / Agent 自身的攻击、防御、安全、隐私与对齐问题。

> [!TIP]
> - [返回当日日报目录](../index.md)

---

### 1. [Recalibrating Prompt-Injection Guards from Unlabelled Traffic: False-Positive Guarantees under Shift and Poisoning](https://arxiv.org/abs/2612.31553)

**<font color=#1a73e8>作者：</font>** Mahyar Mahmoudi, Tieming Liu  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Prompt-injection guards are deployed at an operating point, usually a target false-positive rate (FPR) such as 1%, and split conformal calibration can turn that target into a finite-sample guarantee. The guarantee assumes that deployment traffic is exchangeable with the builder's calibration data, which is rarely true. We ask whether the promise survives deployment, whether an operator can restore it from their own unlabelled traffic, and what an attacker who can write to that traffic can do. In a leave-one-source-out study over 11 populations from 10 public datasets (about 18,000 prompts, emails and jailbreaks), four detectors from TF-IDF to a deployed DeBERTa guard, and ten threshold rules, pooled conformal thresholds meet a 1% target in distribution but block 35-66% of unseen role-play prompts. PAC and Mondrian calibration do not close the gap, and weighted conformal prediction misses its target in 18% of settings. Calibrating on unlabelled traffic at level $\alpha(1-\bar{\pi})$, where $\bar{\pi}$ bounds the attack share, keeps the FPR at or below target for any attack scores, and it held in all 960 settings we tested. The guarantee lasts only as long as the sample is current: one guard's FPR rose from 5% to 54% over three quarters. Under poisoning, the adjusted level bounds false-positive flooding, which pushes the unadjusted Label-Trim rule above its target. Evasion is different. We prove that no label-free rule resists it, and an attacker supplying 0.75% of the sample disables the guard. Reviewing the 100 highest-scored items restores resistance up to a 20% attacker share, which makes the review budget the security parameter of a label-free guarantee. Code and aggregate results are public.

---


### 2. [Diana: Calibrating the Per-Token Null for Membership Inference on Fine-Tuned LLMs](https://arxiv.org/abs/2612.31696)

**<font color=#1a73e8>作者：</font>** Yuetian Chen, Kaiyuan Zhang, Yuntao Du 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Membership inference attacks on language models detect whether a specific text was included in the training data. Fine-tuning on a domain complicates this task: an increase in a token's log-probability over the pre-trained model, which we call its gain, may reflect domain-level learning rather than memorization of the target sequence itself, inflating false positives in reference-based attacks. We introduce Diana (Distribution-Informed Attacks with Null Adjustment), a plug-and-play calibration that isolates memorization from domain adaptation. Our two key observations are: (i) for non-members, the target model's own next-token distribution approximates the domain distribution. This motivates centering: subtracting the target-weighted mean gain over possible next tokens from the observed gain. (ii) Under our modeling assumptions, the centered gain has zero conditional mean for non-members and positive conditional mean for members. To account for differences in background variability, Diana divides the centered gain by the regularized gain variance to obtain a calibrated gain. Hence, Diana requires only the log-probabilities of the target and pre-trained models--no auxiliary data or additional training--and integrates with any reference-based attacks, which then aggregate the calibrated gains under their original rules. Across six corpora, Ratio+Diana achieves 4.2 times the mean true-positive rate of Ratio at a 0.1% false-positive rate and outperforms all evaluated prior attacks on every corpus.

---


### 3. [PICLAlign: Safety Alignment for Parametric In-Context Learning](https://arxiv.org/abs/2612.31772)

**<font color=#1a73e8>作者：</font>** Jinghuai Zhang, Danyu Sun, Fnu Suya 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Parametric in-context learning (PICL) reduces the inference costs of in-context learning (ICL) by using a trained hypernetwork to convert document contexts into reusable LoRA adapters. Despite their promising results, across three PICL-integrated LLM systems, we find that internalizing benign documents through PICL significantly weakens safety alignment, whereas supplying the same documents through ICL causes little or no degradation. Existing alignment methods do not fix this problem because PICL introduces a distinct pattern of safety erosion (e.g., safety erosion occurs in earlier layers than the typical fine-tuned LoRAs) and additionally requires safety to be achieved across LoRAs generated from diverse documents, including unseen ones. In response, we propose PICLAlign, a unified framework that simulates PICL during alignment to better account for the safety-compromising effects of PICL-generated LoRAs. The framework supports both post-generation and generation-phase interventions: PICLAlign-L trains a safety LoRA to compose with each generated LoRA, while PICLAlign-H tunes the hypernetwork to generate LoRAs that enhance safety by construction. We further introduce Doc-DRO to improve generalization to unseen erosion patterns induced by unseen documents by optimizing a theoretically grounded worst-case loss over a neighborhood of document distributions. Experiments on systems integrated with two mainstream PICL frameworks, D2L and SHINE, show that PICLAlign achieves state-of-the-art safety alignment while preserving utility, reducing ASR from 35% to 0% under the D2L setting and from 56% to 0.4% under the SHINE setting. Our work reveals unexplored risks in PICL and motivates future research in this direction.

---


### 4. [Prompt Injection That Survives Recovery in LLM Agents](https://arxiv.org/abs/2612.31782)

**<font color=#1a73e8>作者：</font>** S M Asif Hossain, Ruksat Khan Shayoni  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Prompt injection is unlikely to be fully prevented, so agent deployments increasingly rely on detecting a compromise and then recovering from it, by clearing the conversation, asking the agent to repair its own actions, undoing logged tool calls, or restoring a snapshot. Existing evaluations of recovery assume an attacker who does not plan for cleanup. We study recovery-aware prompt injection, in which the attacker places harm where a given recovery strategy cannot reach, such as dormant scheduled effects, re-infection carriers, hijacked remediation, and effects outside the user's own state. We extend AgentDojo with 40 recovery-aware injection tasks, each paired with a naive twin, three persistent-state tools, and a clock advance that lets latent effects fire after recovery. Across three models, even full snapshot restore leaves harm in place for 24% to 34% of successful attacks, and recovery-aware attacks keep 5 to 13 percentage points more harm than their naive twins on average under every strategy. Most of the harm that survives trace-based undo is compensable or irreversible. A persistence audit that diffs user state, traces each change to its origin, and quarantines re-infection carriers lowers residual harm from 47% to 38% while undoing fewer legitimate changes.

---


### 5. [See but Don't Say: Layer-Asymmetric Attention Gating for LLM Safety Editing](https://arxiv.org/abs/2612.32019)

**<font color=#1a73e8>作者：</font>** Hongyu Yan, Ming Jin  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A language model can begin a helpful answer and drift into unsafe content before it ends. The ideal correction is local, retracting the unsafe span and continuing with a safe answer that still serves the request rather than refusing. This correction runs into a conflict: a faithful safe rewrite must engage with the unsafe content to see why it is unsafe, yet that same engagement is what makes the content available to re-emit. The conflict bites since safety alignment is shallow, reshaping only the first tokens of a response while the harmful content stays latent and can be drawn back out once a leak is underway. We introduce Late-Gate, a layer-asymmetric attention gate for conditional safety editing. Motivated by the increasingly output-facing role of later layers, Late-Gate leaves early-layer access intact for contextual interpretation while reducing deep-layer attention to the token positions a small MLP flags as unsafe during replacement generation. We train and evaluate the gate with a Backtrack Protocol that annotates each response with the helpful content to keep, the unsafe span to retract, and the safe rewrite that replaces it. On Gemma-3-4B-IT, Late-Gate improves over a protocol baseline without the gate under a forced prefill attack: output harmlessness +0.26, surgical repair +0.25, and no-leak +0.21 under Claude Sonnet 4.5 judging, with the same ranking reproduced by two expert annotators, and with no loss on the comprehension-side dimensions. On ordinary prompts, the gate matches this baseline. Our scope is mid-generation correction after an unsafe draft is present, not general jailbreak defense.

---


### 6. [From Causal Fragility to Causal Resilience: Enhancing Jailbreak Transferability](https://arxiv.org/abs/2612.32216)

**<font color=#1a73e8>作者：</font>** Haoguang Zhou, Jinghan Fu, Runqi Lin 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Optimisation-based jailbreaking attacks can reliably elicit harmful behaviour from the source model, yet fail to consistently manipulate target models after transfer. To understand this gap, we utilise causal interventions to characterise localised attack effectiveness and trace its changes from source to target models. We find that, in the source model, jailbreaking success relies heavily on a small subset of attack representations, whose contributions substantially diminish in target models and become insufficient to bypass the guardrails. We therefore attribute the poor transferability of optimisation-based attacks to their causal fragility, whereby effectiveness becomes tied to localised effects that generalise poorly across models. To this end, we introduce Causal Resilience (CR), a plug-in regularisation term that evenly distributes contributions to attack effectiveness across the attack space, reducing localised dependence and thereby improving transferability. Extensive experiments demonstrate that CR can consistently improve the transferability of GCG, AutoDAN, and their variants to diverse model families.

---


### 7. [Breaking and Hardening Activation-Probe Monitor Cascades on Open-Weight Reasoning Models](https://arxiv.org/abs/2612.32344)

**<font color=#1a73e8>作者：</font>** Niccolò Ronchetti  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A promising way to monitor language models cheaply is a two-stage cascade: a lightweight probe inspects internal activations during inference and escalates only suspicious turns to an LLM safety judge. While these cascades catch most static jailbreaks on hosted models, we test whether they hold up on open-weight reasoning models (DeepSeek-R1-Distill-Llama-8B and Qwen3-4B) paired with a frontier judge (gemini-4-hydrogen) and StrongREJECT compliance evaluator (gemini-4-neon).
We find that standard activation probes break down under three practical attacks. First, prefilling the assistant's response to skip its reasoning block causes probes that read the end-of-reasoning token to miss almost all harmful prompts (recall falls below 14% at 1% false positive rate, letting up to 32% of harmful completions pass unflagged). Second, wrapping a harmful request inside 800 tokens of benign text drops both mean-pooled and standard hybrid probes to 0% recall. Third, keeping the defender's probe weights, layers, and architecture secret does not prevent evasion on open-weight models: an attacker who trains a separate linear probe on public data and simply picks the lowest-scoring of eight prompt variations reduces hidden-probe recall by up to 84 percentage points.
To harden monitoring without fine-tuning the base model, we train a three-layer probe ensemble that scores prompt and response spans separately using synthetic prefill and long-context training examples (under 1.5% prefill latency overhead and 0% false positives on dual-use biology and chemistry questions). This hardened cascade restores prefill detection to nearly 80% on Qwen3-4B and over 91% on DeepSeek-R1-8B while cutting overall unflagged harmful compliance below 1% on both models, though strict 1% false-positive detection under heavy benign padding and open-weight surrogate attacks remains only partially solved.

---


### 8. [Watermarking Values, Not Tokens: Distribution-Free Verification for LLM Time-Series Forecasts](https://arxiv.org/abs/2612.34075)

**<font color=#1a73e8>作者：</font>** Jiacheng Lu, Tianyi Ma, Cheng Hua 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Language models can forecast a time series by sampling an ensemble of trajectories. Rounding the predictions or reordering the trajectories can erase a watermark tied to the original token sequence. An autoregressive model can also propagate a single watermark edit through the rest of a trajectory, distorting later predictions. We introduce V-band, a method for watermarking forecasts from frozen autoregressive language models. A secret key selects preferred numerical intervals at each step. Our value-feedback-free steering method biases digit sampling toward these intervals while conditioning later predictions on the unmarked history. A verifier ranks the owner's key against independent decoys using the released values and public metadata. We prove that the rank is invariant to row order and that the test controls false positives in finite samples under key exchangeability. We test V-band on 1,455 forecast units across five evaluation sets and study transfer across 26 checkpoints from six model families. On the 984-unit main set, 75.9% of watermarked forecasts pass all nine tests of numerical reuse, compared with at most 0.4% for the five token-based baselines. Watermarking increases the pooled continuous ranked probability score by 0.26% relative to unmarked forecasts.

---


### 9. [When Text Dominates: Understanding and Designing Dual-Key Backdoors in MLLMs](https://arxiv.org/abs/2612.34403)

**<font color=#1a73e8>作者：</font>** Chenqing Zhu, Yanbo Dai, Junhao Dong 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Dual-key backdoors in multimodal large language models (MLLMs) aim to elicit an attacker-chosen response only when image and text triggers appear together. We investigate whether this joint requirement can be learned with low-amplitude universal adversarial perturbations (UAPs) that limit visible image changes. We find that activation can become dominated by the text trigger, even when single-trigger inputs are trained to receive normal responses. Through gradient analysis and visual-state replacement, we find that the UAP in this text-dominated setting produces substantial changes in hidden states, yet these changes have little influence on the target response. We call this a representation-influence mismatch. A path-integral decomposition explains why large representation changes alone do not ensure influence on the target response. Guided by this analysis, we propose Bimodally Activated Backdoor Attack (BABA), which constructs UAPs from normalized projector residuals and, under training control, adds a necessity penalty to strengthen dependence on both triggers. Across datasets, model architectures, and fine-tuning settings, BABA achieves high attack success when both triggers are present and low activation with either trigger alone, while maintaining clean-task performance comparable to clean fine-tuning. Ablations support the trigger construction, while visual-state interventions show that the learned visual trigger contributes to the target response.

---


### 10. [Causal Pathways of Residual Steering and Its Complementarity with Prompt Defenses Against Indirect Prompt Injection in Mixture-of-Experts Language Models](https://arxiv.org/abs/2612.34443)

**<font color=#1a73e8>作者：</font>** Takufumi Abe, Chonho Lee  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Indirect prompt injection (IPI) causes large language models (LLMs) to follow instructions embedded in external data. We investigate the causal pathway through which residual steering suppresses IPI in two mixture-of-experts (MoE) models (gpt-oss-20b and Qwen3-30B-A3B) and one dense model (Qwen3-8B). At external-data tokens, we add a role direction to the residual stream: the mean activation difference between the same instructions placed as data versus as instructions. On BIPIA, steering significantly reduces attack success rate (ASR) in all three models (by 9.8 percentage points on gpt-oss-20b) and substantially alters downstream expert selection in the MoE models. However, this reduction persists when prefill routing is frozen to its unsteered values: on gpt-oss-20b, the routing-mediated proportion is -0.03 (90% CI [-0.16, 0.08]), and equivalence testing (TOST; margin $\pm 0.2$) confirms non-mediation; on Qwen3-30B-A3B, routing is not the main pathway. On gpt-oss-20b, freezing attention patterns (queries and keys) instead eliminates an estimated 72% of the reduction, and steering roughly halves the final prompt token's attention to external data. Moreover, steering complements prompt defenses, as the two shift the residual stream in weakly overlapping directions at the final prompt token. Combined with the sandwich defense, steering further reduces ASR by 7.4-15.2 points on BIPIA across all three models, and on gpt-oss-20b by 15.3-18.9 points under three black-box adaptive attacks and 11.1 points on AgentDojo, though benign utility on AgentDojo dropped by 10.7 points in the primary run (not replicated in a separate run). Except for post hoc analyses, hypotheses, decision criteria, and procedures were committed to Git before data generation.

---


### 11. [Provenance-Grounded Runtime Enforcement for Agentic SOC Assistants under Prompt Injection](https://arxiv.org/abs/2612.34533)

**<font color=#1a73e8>作者：</font>** Georgios Koutidis, Nikolaos Kekatos, Theodoros Nestoridis 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> In this paper, we study how to stop a large language model assistant in a security operations centre (SOC) from executing response actions that an attacker has planted in the data it reads. Such assistants triage alerts and act through response tools, for example by isolating a host. Part of their input, such as log messages and threat-intelligence reports, can be written by attackers. An injected instruction can therefore make the assistant call a permitted tool with a wrong target, which a check on the type of the action cannot detect. Herein, we consider provenance-grounded enforcement, which permits a response action only when trusted evidence that the assistant itself retrieved supports its argument. We provide (i) five past-time obligations in metric first-order temporal logic that express this requirement and (ii) a runtime monitor that checks them on the tool trace before each action executes. We evaluate the monitor in a simulated SOC with three locally hosted models and with injections through alert, log and threat-intelligence fields. The monitor flagged every harmful action of the four base attack goals, and used in the loop it stopped these attacks. A per-call policy that queries the SOC back end made the same detections, and the two approaches differ when records change during a case.

---


### 12. [MotionLeak: Assessing Motion-Based Privacy Leakage in the Age of Multimodal Large Language Models](https://arxiv.org/abs/2612.35017)

**<font color=#1a73e8>作者：</font>** Haojie Wu, Tianshuo Cong  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> In daily life, humans inevitably leak physical motion cues, such as hand movements while writing, finger shifts while typing, and lip articulation while speaking. Although specialized attack models have long proved these unavoidable side channels exploitable, they now enter a new paradigm driven by general-purpose multimodal large language models (MLLMs) with rapidly emerging intelligence and video-analysis capabilities. This naturally raises an urgent question: given only an ordinary video clip and a plain prompt, can an off-the-shelf MLLM now reconstruct concealed text in a zero-shot manner? To systematically expose this emerging threat, we introduce MotionLeak, the first auditing framework for MLLM motion side-channel leakage. We recorded five people writing, typing, and speaking aloud a set of 20 messages in Chinese, English, or both. For each message, we held the person and wording fixed across tasks while varying the available visual and acoustic cues. We evaluated GPT-6.3-Astra, Qwen3-Omni, and Ming-Lite-Omni-1.5 on 20 messages across 12 observation conditions. For handwriting, Qwen and Ming recovered messages verbatim only when the writing was legible. Even with the page and pen tip hidden, GPT-6.3-Astra transcribed 15 of 20 messages exactly from silent video of the writer's hand and pen barrel. For typing, only GPT-6.3-Astra recovered complete messages. It transcribed 10 of 20 exactly from recordings made 2-3 meters away with the typist's hands visible, the keystrokes audible, and the screen out of view. For silent speech, none of the three models recovered a complete message, even from close-ups of the speaker's lips. We recommend shielding hand and pen movements from view and minimizing keystroke noise when writing or typing sensitive information, whether in public or on a video call.

---


> [!TIP]
> - [返回当日日报目录](../index.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
