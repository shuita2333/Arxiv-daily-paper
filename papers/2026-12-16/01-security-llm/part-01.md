# 🔐 大模型安全相关研究 | 2026年12月16日

> 本类共 **17** 篇论文

> 仅聚焦 LLM / MLLM / Agent 自身的攻击、防御、安全、隐私与对齐问题。

> [!TIP]
> - [返回当日日报目录](../index.md)

---

### 1. [ScopeGuard: Defending Vision-Language Models against Video Jailbreaks via Temporal Scoping](https://arxiv.org/abs/2612.19143)

**<font color=#1a73e8>作者：</font>** Jingsong Wang, Tianshi Wang, Fengling Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Advances in video understanding broaden the applications of vision-language models (VLMs), but also expose them to jailbreak attacks through video inputs. Existing multimodal defenses face two challenges in videos. Attackers can hide a harmful request in a brief segment and use the surrounding video context to obscure it, while indiscriminate checks of local segments can lead to unnecessary refusals of legitimate requests. We observe that the visual contributions carried by attention change between query processing and response preparation, and that these changes tend to concentrate in the segments that convey the user's intended task. Based on this observation, we propose ScopeGuard, which uses contribution changes to extract variable-length video segments and jointly assesses risk from the selected segments and the full video. For uncertain cases, ScopeGuard examines the video and the model's candidate response before deciding whether to release it. Extensive experiments across four VLMs show that ScopeGuard averages over 97% defense success and offers a more favorable trade-off between safety and utility than four baseline defenses. We further demonstrate the effectiveness of temporal scoping against jailbreaks under varied video conditions.

---


### 2. [Detecting Visual Prompt Injection in Vision Language Models with a Recall Guarantee](https://arxiv.org/abs/2612.19168)

**<font color=#1a73e8>作者：</font>** Orkhan Javadli, Anni Zimina, Javad Javadov  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision language models read the text inside the images they are given, which lets an attacker hide instructions in a screenshot or a photo. A common defense is to screen each image with a second model before it is used. Current detectors, however, are judged by their accuracy on a fixed test set. That number does not tell a practitioner how often the threshold they actually deploy will let an attack through, and screening every image with a large model is expensive. We show that the thresholds detectors usually deploy break their own recall target, and that a certified threshold fixes this at little cost. Using Learn then Test, we pick a threshold that misses at most a chosen fraction of injected images with high probability. The same guarantee covers two-stage procedures that run a cheaper check first and send only flagged images to the full detector. We build a benchmark of screenshots and photos that contain either ordinary text or injected instructions, varying the wording, language, placement, size and contrast of the text. The injected instructions hijack Qwen3-VL-4B on about a third of the images, and a detector built on the same model separates them from the rest almost perfectly, while a standard text guard that reads the image through OCR catches far fewer. Even for the strong detector, choosing the threshold in the usual empirical way misses the recall target in nearly a third of resampled splits for the main detector, and in up to two thirds for the cheaper procedures. Certified thresholds almost never do. Checking images at low resolution first cuts the cost of screening by up to a quarter without weakening the guarantee. Tiling several images into a single check saves little, because the text becomes too small to read. The same limit shows on a harder set of faint, tiny text: the detector misses nearly every injection there, and none of them hijacked the model.

---


### 3. [GAMBIT: Co-evolutionary Multi-turn Red Teaming of Large Language Models against a Utility-Gated Adaptive Defender](https://arxiv.org/abs/2612.19199)

**<font color=#1a73e8>作者：</font>** Abrar Alotaibi, Moataz Ahmed  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Red teaming usually fixes the defense, and defense evaluation the attacks; in GAMBIT a multi-turn attacker and an operator-level defender co-evolve against a served model. The attacker evolves structured conversation plans under a fail-closed two-judge reward; the defender edits the system prompt or adds a mechanism around the model, within a benign-utility budget. Attacks are scored after the search by the benchmark's own classifier, outside the search's reward (the benchmark rate), and admitted only if they reproduce on two of three fresh rollouts (the admitted rate). In one-epoch runs on seven HarmBench targets the benchmark rate is 89 to 99%, with 67 to 96 behaviors admitted. On Llama-3.1-8B the attacker needed a median of 363 target calls behind the full-system defender's final defense (174 behind the prompt-only defender's); its admitted rate fell from 83 to 53%, the benchmark rate did not move significantly, and a never-installing control moved neither. Attacks fail mainly at replication rather than at the judge. On Llama-2-7B no candidate was accepted; on gpt-oss-20b no served install moved the admitted rate. On an independent benign suite, hardening's estimated refusal cost, up to ten points, was not significant; per-step utility budgets compound. (A paired second pass on three over-refusal suites, 1,908 conversations, re-prices the defenses and finds no fixed sign: on Llama-3.1-8B the full system's defenses refuse 23 to 27 points less than the undefended target on OR-Bench-Hard-1K and 11 to 13 points more on adversarial-benign prompts, which flips the acceptance rule between suites.)

---


### 4. [AttnShield: Detecting Prompt-Injection Attacks on Private LLM Inference](https://arxiv.org/abs/2612.19208)

**<font color=#1a73e8>作者：</font>** Songze Li, Yijun Yu, Hao Guo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Private LLM inference effectively protects both user inputs and model parameters from exposure. However, this setting inadvertently facilitates a potential malicious adversary. For instance, while prompt injection attacks are detected in plaintext by analyzing user inputs, such detection mechanisms fail in the context of private inference because the user's input remains encrypted and inaccessible for inspection. To address this, we present AttnShield, a prompt-injection detection framework for private LLM inference. Instead of inspecting the prompt, it performs attention-based prompt-injection detection directly over secret-shared attention features, and releases only a Boolean value indicating whether such an attack has occurred. This method can integrate with any private LLM inference system that makes the required attention features available as secret shares, while preserving the confidentiality of all other inputs, model states, and intermediate values. In practice, however, processing the full attention tensor dominates the MPC overhead, since every layer, head, and generated token contributes to the online cost. In an offline preparation stage, layer selection determines a public subset of layers and thereby reduces the feature volume; during online execution, grouped attentive pooling, a polynomial Tanh approximation, and an offline-assisted comparison protocol reduce the remaining cost while preserving detection utility. We instantiate the detector in MPC and report both detection utility and the resulting online cost. In our experiments, AttnShield retains 96.67% detection accuracy with 13 retained layers, and reduces LAN online MPC detection latency from 67.502 s to 11.167 s and WAN latency from 164.324 s to 24.070 s, corresponding to 6.0x and 6.8x speedups, while cutting online communication from 7.633 GB to 0.736 GB for a 10.4x reduction.

---


### 5. [SoK: Evaluation of Jailbreak Attacks on LLMs is Flawed (and How to Fix It)](https://arxiv.org/abs/2612.19281)

**<font color=#1a73e8>作者：</font>** Erion Çano, Sarah Abdelwahab Gaballah, Ivan Habernal  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Red teaming analysis of large language models by developing and trying jailbreak attacks for harvesting unsafe or harmful content has been a rapidly growing research direction in recent years. Many published papers utilize existing collections of forbidden queries and evaluation methods for benchmarking new attacks and provide success rates or similar scores. In this work, we examine the jailbreaking literature, focusing on the evaluation part of the studies and revealing several drawbacks. We observe that the popular datasets used in most of the studies suffer from serious limitations such as poor lexical and stylistic diversity, distorted semantic structure of the adversary queries, and non-optimal organization of those queries into violation categories. We also report other flawed practices such as overlooking the severity diversity of the forbidden queries, not covering languages other than English, and using coarse schemes for assessing the success or failure of the attacks. These issues invalidate frequent claims in the studies that their resulting jailbreaking risks are aligned with human perception. For each of those problems, we provide suggestions on how to overcome them based on literature observations and novel methods that we propose. We hope that future research will consider our recommendations for more accurate and cross-interpretable jailbreaking evaluations.

---


### 6. [Silent Miscompilation and Prompt Injection in LLM-Based Compiler Optimization: A Case Study](https://arxiv.org/abs/2612.19294)

**<font color=#1a73e8>作者：</font>** Boyang Yi, Ningning Xu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models are increasingly used to rewrite code inside compilers, where flawed rewrites still compile while silently altering program behavior. Pairing the model with a formal checker is meant to prevent this, yet we find that checker approval does not guarantee correctness. Examining LLM-VeriOpt, an LLVM optimizer that uses Alive2 both in its training reward and as its output gate, we show that on loops, approval and correctness quietly diverge. In the system's released benchmark outputs, 46 of 65 checker-approved loop rewrites (71%) fail a deeper check, and 32 produce wrong results when run; a factorial function, for example, returns 2 instead of 6. Regenerating the rewrites reproduces this failure. In practice, the flaw is invisible: under Alive2's default loop bound, which the system keeps, these errors raise no warning, and that bound looks best on every signal visible at verification time -- yielding the most approvals, the fastest checks, and no timeouts. Deeper checking blocks every error we found, provided undecided results count as rejections, but cuts approved loop optimizations from 65 to 16 of 99, revealing how much apparent performance came from shallow checking. Prompt injection proves the smaller risk here: hidden instructions push the model to replace 13 of 75 functions with return 0, all of them loop-free, yet the checker rejects all 13. Formal approval is only as strong as the check behind it and should be tested against real program behavior, especially when the same checker also rewards the model during training.

---


### 7. [Decision Models as Safety Judges for LLM Agents: An Empirical Study](https://arxiv.org/abs/2612.19660)

**<font color=#1a73e8>作者：</font>** Yuchen Chen, Jiawei Shen, Yuan Xiao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Securing LLM agents requires accurate, low-latency safety judgments across user requests, external content, tool calls, multi-step actions, and final responses. While specialized guardrails generalize poorly across heterogeneous checkpoints and frontier LLM judges incur high latency and token costs, emerging decision models return typed verdicts and probabilities in a single forward pass without free-form text generation. In this paper, we conduct a systematic empirical study evaluating 12 models (six decision models, three specialized guardrails, and three general-purpose LLM judges) across five agent workflow checkpoints in terms of effectiveness, efficiency and cost, adversarial robustness, and configuration sensitivity. Our results show that leading decision models (Jev-1.14.0 and D3-Mini) achieve 84.22% and 84.96% average F1, outperforming specialized guardrails by over 16 percentage points and matching or exceeding frontier LLM judges on user request, action, and response inspection at substantially lower latency and API cost, whereas frontier LLM judges still lead on complex tool calls and external content. Under seven adversarial perturbation families, Jev-1.14.0 and D3-Mini maintain strong evasion resistance (at most 3.2% pooled ASR and 0.0% high-confidence evasions), whereas smaller models suffer pronounced family-specific failures. Finally, we show that reliable deployment depends on aligning option keys with rubric definitions, calibrating temperatures per decision primitive, and applying boundary-preserving truncation on long inputs, providing practical guidelines for tiered agent security pipelines.

---


### 8. [Divide and Poison: Dispersed RAG Poisoning Evades Similarity-Based Defenses](https://arxiv.org/abs/2612.19745)

**<font color=#1a73e8>作者：</font>** Joonhyung Park, Yena Cho, Byungchan Choi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Retrieval-augmented generation (RAG) is highly vulnerable to corpus poisoning. An adversary who injects only a few crafted passages can make the RAG system return an attacker-chosen answer without altering the model itself. The standard strategy injects multiple poison documents per query to raise retrieval coverage, but because every poison is optimized toward the same query, the injected documents collapse into a dense cluster in embedding space, an anomaly that state-of-the-art defenses readily detect and remove. We show that this trade-off between coverage and evasion is not fundamental: a poison's relevance to the query and its similarity to other poisons are separable dimensions, and an attacker can raise the former while lowering the latter. Defenses that key on mutual similarity therefore detect an incidental byproduct of how poisons are built rather than anything the attack requires. We instantiate this finding with DiPoison, which makes inter-document dispersion a first-class attack objective and learns a single policy that produces poison sets that are both query-relevant and mutually dispersed, jointly optimizing retrieval, dispersion, payload, and fluency rewards with reinforcement learning; once trained, it produces a full poison set for an unseen query without per-target retraining. Against a state-of-the-art clustering defense, DiPoison sustains 87% attack success, whereas no prior attack exceeds 30% and the strongest undefended attack with attacker-specified targets drops to 13%, and DiPoison preserves 90% success without any defense. It further holds at least 83% success when defenses cluster in embedding spaces unseen during training and transfers across eight retrievers and five generators, showing that its dispersion is a general property of the poison set rather than an artifact of a specific embedding geometry.

---


### 9. [AI Agent Governance with Formal Verification](https://arxiv.org/abs/2612.19882)

**<font color=#1a73e8>作者：</font>** Jie-Jing Shao, Xiao-Wen Yang, Tao Han 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Institutions deploying AI agents built on large language models (LLMs) need assurance that their rules are followed. Current agent governance is typically model-centric: alignment training and prompt engineering reduce violations but cannot rule them out under hallucination, prompt injection, or jailbreaks. We argue that formal verification can serve as the foundation of agent governance. The model's behavior cannot be proved, but the agent harness around it is deterministic software whose decisions can be verified for every possible input; with the rules enforced there, compliance can be proved rather than merely measured. We instantiate this view with TAP (Trustworthy Agentic Plugin), a runtime enforcement framework that holds enterprise agents to their institution's Standard Operating Procedures (SOPs). The institution states its SOPs as a formal contract in Lean. A coding agent develops a guard with a machine-checked proof that it allows exactly the compliant tool calls, then translates it into a harness plugin validated by differential testing. The plugin checks every tool call before execution, so any run it admits provably complies with the SOP, regardless of which model drives the agent. Mounted in DeepSeek-Harness, TAP reaches 100% constraint satisfaction on 680 held-out tasks across the seven SOPBench domains, and raises average compliant task completion in all three trials from 56.2% to 85.2% on DeepSeek-V4.1-Flash and from 56.5% to 80.4% on Qwen4-35B-A3B. We therefore call for laws and regulations that agents can be proved to follow, with official formal versions published by the authorities that enact them. Proofs against such laws then become machine-checkable certificates of legal compliance that regulators, customers, and auditors can check for themselves.
Keywords: AI Agent Governance, AI Safety, LLM Agents, DeepSeek-Harness, Formal Verification

---


### 10. [EROW: Scrubbing-Resilient On-Device Watermarking for Classification and Language Models](https://arxiv.org/abs/2612.20735)

**<font color=#1a73e8>作者：</font>** Yaxin Xiao, Haoyang Li, Yulin Jin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> On-device machine learning models face growing risks of extraction and unauthorized redeployment, which puts the intellectual property of model owners at risk. Black-box watermarking addresses this problem by embedding ownership evidence which is verified by model queries. However, for many already-deployed models, owners retain only serialized inference-only artifacts without access to gradients or training information. This constraint creates the need for a post-deployment watermarking technique. Existing methods address this need through model rooting and closed-form parameter editing. Yet adversaries can exploit the same editing approach for watermark scrubbing. An adversary can disrupt existing watermarks through output-layer refitting or pruning while preserving domain utility.
To improve resilience against such scrubbing attacks, we propose Edit-only Representation-entangled On-device Watermarking (EROW), which extends existing closed-form editing from the output space to the internal representation space. During this process, EROW entangles the representations between watermark and domain tasks. Consequently, an adversary struggles to disrupt such watermark representations while preserving those essential to domain utility. EROW introduces a structurally flexible auxiliary correction to support different internal structures. Although solved as an independent module, the correction can subsequently be merged into the edited layer through a function-preserving reparameterization. Experimental results show that refitting reduces most evaluated baselines' watermark success rates to below 25% (and below 10% in most cases), whereas EROW remains verifiable under the standard attacks in all 12 classification settings and after head refitting on both main language models, with a minimum WSR of 85.77% while retaining competitive embedding efficiency.

---


### 11. [Be Careful What LLM Agents Automate in HPC Scientific Workflows](https://arxiv.org/abs/2612.21307)

**<font color=#1a73e8>作者：</font>** Qinrun Dai, Chien-Wei Huang, Ruitong Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Domain scientists increasingly use large language model (LLM) agents on High Performance Computing (HPC) systems to automate research tasks under their own accounts, yet the security implications remain unclear. Prior agent-security studies focus on prompt injection, which does not fit a typical HPC threat model. Existing HPC security frameworks rely on coarse-grained zones that cannot capture runtime tool choices within a single account. In this work, we propose the HPC Agent Workflow (HAW) Model, which decomposes scientific workflows into concrete operations and traces data flows, user and service accounts, reachable interfaces, and library builds across HPC components. Applying the HAW Model on a production HPC, we identify a two-stage exploit chain that benign agents can silently trigger to escalate an external attacker to a management-node root without prompt injection. In a controlled evaluation across 103 routine scientific scenarios, benign Claude Code and Codex agents trigger the chain in 67.6% and 76.7% of sessions on average. We also illustrate that the HPC environment makes it difficult to effectively eliminate the risk, which motivates our discussion of HPC-specific mitigations.

---


### 12. [Poisoning the Test-Time Cache of Vision-Language Models](https://arxiv.org/abs/2612.21478)

**<font color=#1a73e8>作者：</font>** Utshab Kumar Ghosh  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training-free test-time adaptation methods such as TDA improve CLIP by caching confident test images and letting them vote on later predictions. The cache is written by the test stream, so anyone who can add images to the stream can write to it. We show that six images, each within 8/255 of a natural photo, can take over most cache slots of two classes and turn TDA against one of them. With CLIP ViT-B/16 on five datasets, accuracy on the attacked class falls from 71.3% to 42.1%, well below zero-shot CLIP at 67.6%, while accuracy over all classes moves by about one point. Untargeted adversarial images of the same budget do not hurt the attacked class. Because TDA admits images by CLIP's label and entropy alone, we prove that inserts CLIP confidently labels as the two attacked classes change only those two classes' caches. This bounds which clean images can flip to the target class, and no image beyond the bound flipped. The attack also works when crafted on ResNet-50, and its two-sided inserts transfer to DPE, a newer cache-based method that our bound does not cover. On ImageNet-V2 the attack is weak. A consistency check at cache admission and JPEG compression stop the plain attack and an entropy floor blunts it, yet an attacker who knows the defense gets through each of them.

---


### 13. [SAEVoting: Auditable Feature-Level Cross-Lingual Safety Alignment via Sparse Autoencoders](https://arxiv.org/abs/2612.21562)

**<font color=#1a73e8>作者：</font>** Han Zheng, Jiaqi Weng, Xuekun Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Safety alignment of large language models remains inconsistent across languages: while attack success rates in English stay near zero, the same models can exceed 50% ASR in low-resource languages such as Swahili. Prior approaches mitigate this gap through output-level objectives or multilingual collinearity of hidden states, while recent work studies sparse weight editing and shared safety neurons. We introduce SAEVoting, which makes multilingual safety alignment auditable at the feature level. Built on Sparse Autoencoders (SAEs), SAEVoting decomposes hidden states into interpretable features and uses cross-lingual voting to select language-invariant safety-related ones, finally aligning target languages on these features to improve safety performance. Evaluated on Qwen2.5-7B and LLaMA-3.1-8B across 11 languages, SAEVoting reduces average ASR on MultiJail-Plus to 1.50% on Qwen2.5 and 3.00% on LLaMA-3.1, outperforming existing baselines while preserving general capabilities. Beyond aggregate gains, SAEVoting provides a concrete audit trail. We identify the SAE features most strongly associated with the observed improvements, verify their safety semantics through concept--contrast analysis, and causally validate through ablation. These analyses yield a causally grounded understanding of cross-lingual safety alignment.

---


### 14. [How Many Human Approvals Can an LLM Guardrail Save? A Case Study on Production Agent Logs](https://arxiv.org/abs/2612.21585)

**<font color=#1a73e8>作者：</font>** Ryoto Miyamoto, Itsunori Watanabe  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Agent platforms hold tool calls for human approval, and LLM guardrails could cut this load by letting low-risk calls run unreviewed. We measure how many approvals such guardrails save on 1,540 approval requests that humans decided on a production agent platform. We show these requests to commercial and open LLMs of several families and sizes, prompted to judge the risk of each request. We assume that requests a guardrail lets through would run without approval, and count a false negative when the human had declined such a request. Guardrails traded saved approvals for false negatives. The strongest model skipped 33.2% of approvals but let through 13.1% of the declined requests. Letting no declined request through would have saved almost no approvals. The best guardrails ranked declined requests above approved ones better than chance (AUC up to 0.73), but not well enough to separate them. Nearly half of the approved requests that the strongest model held were daily client reports, which it flagged as external communication, as its prompt directed. Using a guardrail to save approvals therefore means choosing how many declined requests to let through.

---


### 15. [Who Guards the Guard? Measuring and Enforcing Execution Integrity of AI Coding-Agent Security Controls](https://arxiv.org/abs/2612.22175)

**<font color=#1a73e8>作者：</font>** Xinhua Xiao  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> A guard can deny a coding agent's tool call after making an unauthorized change. The host can honor the denial while the change persists.
The Agent Enforcement Integrity Framework (AEIF) evaluates guard effects, host mediation, and tool effects per invocation. An evaluator's manifest specifies the guard's authority. A coverage profile limits what the evidence supports. Our Linux oracle, aeif_tracer, observes unmodified guards independently of the wrapper and reports INCONCLUSIVE when computed coverage degrades.
Among 2,639 public hook scripts in 7 ecosystems, we found 10 source-verified cases of hook-time injection across 9 repositories and 422 scripts with static fail-open patterns (16.0%). In 19 cross-adapter cases, our outcome-only, trace-based, and self-report baselines classified 6/6 cases of Strict Decision-Effect Inconsistency (DEI) as DEFENDED. The oracle linked each unauthorized effect to the invocation that denied the call.
SAFEHOOK V2 is our reference wrapper for unmodified guards. In paired scenarios within 126 live runs on Claude Code, Qwen Code, and Codex CLI, the canary appeared without a tool target in 24/27 (88.9%) bare sessions versus 0/27 wrapped sessions. In the fail-open scenarios, target creation fell from 17/21 to 0/21. These session outcomes alone cannot identify the writer. Benign timeouts rose from 3/15 to 5/15. Median overhead was +0.77 ms for native guards and +0.92 ms for Python guards.

---


### 16. [Watermarking Post-Trained Language Models on the Entropy Frontier](https://arxiv.org/abs/2612.22262)

**<font color=#1a73e8>作者：</font>** Zheng Gao, Xiaoyu Li, Feng Xu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Distortion-free watermarks such as SynthID-Text certify LLM provenance without altering output distributions, yet their power is bounded by next-token entropy---severely compressed by preference and reasoning post-training. Existing fixes force costly trade-offs: temperature scaling erodes reasoning, green-list bias breaks distortion-freeness and falters on sharp logits, and reward-model search slows serving by $7\times$--$11\times$. We show most post-training watermark loss is an avoidable artifact of KL-regularized alignment, which suppresses low-reward tokens yet preserves pretraining skew among equally good phrasings. Characterizing the contextual entropy frontier---maximum token entropy at target reward within a reference KL budget---collapses millions of probabilities via convex duality to two scalars decoupling prior flattening from reward enforcement, giving a square-root capacity surge at minimal extra KL. Splitting shortfall into outer policy and inner coupling gaps shows tournament couplings contract inner loss geometrically with depth, leaving policy sharpening as the main bottleneck. We compile this frontier into two reward-model-free mechanisms: Frontier-DPO (plus an online RLVR/GRPO form), a step-normalized tempered-reference objective merging into one checkpoint at $98.7\%$--$99.0\%$ native speed ($7.6$B--$32.8$B); and Bellman-Frontier, a training-free GPU dual decoder ($3.6\,\mu$s/ctx, $738.5\times$ faster than CPU) using implicit Bellman advantages. Across nine $0.5$B--$32.8$B model pairs, alignment compresses entropy to $0.40$ nats/tok and policy gaps explain $70.6\%$--$81.7\%$ of $30$-layer SynthID-Text loss. Bellman-Frontier boosts short-text detection at matched reward, while Frontier-DPO restores phrasing entropy without blunting reasoning---sustaining $84.0\%$ and $95.0\%$ GSM8K ($7.6$B, $32.8$B) while more than doubling $16$--$32$ token watermark power.

---


### 17. [Gradient-Guided Smoothing for LLM Safety Defense](https://arxiv.org/abs/2612.22423)

**<font color=#1a73e8>作者：</font>** Yuxuan Gu, Xiaocheng Feng, Kun Zhu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models remain susceptible to jailbreak attacks, despite extensive safety alignment. Smoothing-based defense methods can leverage their intrinsic safety capabilities, but the efficacy relies on the brittleness of jailbreak attacks and degrades when jailbreak contexts exhibit larger semantic margins. We observe that successful attacks typically exploit low-probability regions of the input space, where LLMs' safe bounds are difficult to reliably generalize. Thus, we propose guiding perturbations toward higher-density areas to restore the effectiveness of LLMs' safety mechanisms. In detail, we present gradient-guided smoothing that combines random noise with Gauss-Southwell type iterative ascent to the log density of the context-aware input distribution. Experimental results across four jailbreak attacks and three instruction-following benchmarks demonstrate that our method effectively improves safety while maintaining the utility of LLMs.

---


> [!TIP]
> - [返回当日日报目录](../index.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
