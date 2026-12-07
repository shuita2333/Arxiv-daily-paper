# 🔐 大模型安全相关研究 | 2026年12月07日

> 本类共 **8** 篇论文

> 仅聚焦 LLM / MLLM / Agent 自身的攻击、防御、安全、隐私与对齐问题。

> [!TIP]
> - [返回当日日报目录](../index.md)

---

### 1. [Re-Grading Prompt-Injection Benchmarks by Replay: Check Defects, Grader Choice, and the Decisions Built on Them](https://arxiv.org/abs/2612.04580)

**<font color=#1a73e8>作者：</font>** Jie Pan, Weicheng Wang  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Security benchmarks for AI agents report how often attacks succeed, and graders decide whether each attack worked. We ask whether those verdicts survive independent evidence of the attacker's intended effect, and whether stricter checking changes the decisions built on them. We make three contributions. First, we systematize what security graders inspect, from an agent's words to an attributable effect, and we place published same-item grader contrasts on that ladder. Second, we replay the released episodes of two prompt-injection benchmarks written by different groups in their own simulators, and we audit their verdicts against independent specifications of each attacker goal. Third, we evaluate the benchmarks' graders, existing audits and language-model judges against decisions fixed in advance. State-based verdicts mostly survive, though several native checks test less than the goal demands. Under state- and trace-based graders, no pre-declared decision change holds up: the apparent changes are near ties, threshold crossings or crash accounting. A language-model judge reverses one defense choice by counting attempts and legitimate actions as attacks; even that reversal is not significant once shared user tasks are accounted for.

---


### 2. [Prompt Injection as a Systemic Vulnerability in LLM-Based Tools: Threat Models, Empirical Analysis, and Mitigation Strategies](https://arxiv.org/abs/2612.04847)

**<font color=#1a73e8>作者：</font>** Mukesh Mani Tripathi, Damodar Dhital, Himal Aryal  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) deployed as autonomous agents with tool access, retrieval pipelines, and persistent memory expose an expanded attack surface. We formalize prompt injection as a control-boundary violation arising from the conflation of trusted instructions and untrusted data within LLM context windows. We introduce a threat model spanning user input, retrieval pipelines, tool outputs, and persistent memory, and develop a structured taxonomy of attack vectors.
We conduct a controlled empirical evaluation across three system architectures (chatbot, retrieval-augmented system, autonomous agent) and three major LLM families (GPT-4, Claude 3.5 Sonnet, Gemini 1.5 Pro), totaling 2,100 trials (N=50 per configuration). Results show a monotonic increase in attack success as system autonomy expands, with memory poisoning reaching 94% (95% CI: 83.8-98.2%) in autonomous configurations.
Through systematic ablation of six mitigation strategies, we find that prompt-level defenses provide limited protection ($\leq$3.2 percentage points), while architectural controls---specifically tool permission gating, memory write filtering, and provenance tracking---reduce memory poisoning from 94% to 11%. These findings demonstrate that prompt injection is fundamentally a system-level vulnerability requiring external policy enforcement rather than prompt engineering alone.

---


### 3. [Typographic Response Jailbreak: A Safety Blind Spot in Image Editing Models](https://arxiv.org/abs/2612.05114)

**<font color=#1a73e8>作者：</font>** Wenzhuo Xu, Zonghao Ying, Deyue Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Modern image editing models can understand visual inputs, perform reasoning and question answering, and render coherent text directly inside edited images. These capabilities introduce a specific safety blind spot: an image editing model may interpret a harmful request, synthesize a textual answer, and render that answer inside the output image. This problem is distinct from existing jailbreak research that studies (1) harmful information in text modality and (2) Not-Safe-For-Work (NSFW) images. We show that attackers can exploit this harmful request-answering behavior to elicit executable instructions in typographic form, a threat we refer to as Typographic Response Jailbreak (TRJ). To systematically investigate this threat, we propose Four-Panel Jailbreak (FPJ), which combines harmful keyword obfuscation, content enrichment, concurrent-task conditioning, and a designated typographic response region. Extensive experiments across four modern image editing models and three datasets show that FPJ substantially outperforms plain TRJ, achieving an attack success rate of 95\% with Nano Banana Pro on MaliciousInstruct. Ablations validate the contribution of the individual attack components. Existing input filters, prompt-based defenses, and image-level NSFW detection provide limited protection, whereas defenses that explicitly assess the semantics of textual answers generated in images substantially reduce attack success. These findings reveal incomplete safety coverage for image editing models. Disclaimer: this paper may contain harmful content.

---


### 4. [Can LLM Agents Program Model Safety? Exploring Autonomous Safety Control in Weight Space](https://arxiv.org/abs/2612.05484)

**<font color=#1a73e8>作者：</font>** Junchi Chen, Changtao Miao, Zhenchao Jin 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Safety alignment in large language models remains fragile under parameter changes. While existing weight interventions rely on researcher-designed procedures, open weights and code execution enable LLM agents to autonomously explore target-specific edits. We investigate whether general-purpose agents can autonomously modify a model's safety behavior via gradient-free weight interventions while preserving normal task capabilities. We propose Autonomous Safety Control, a reusable framework built around a closed-loop hypothesize-experiment-analyze-decide cycle in weight space. Guided by development and validation feedback, agents formulate testable hypotheses, select parent checkpoints across a branching candidate lineage, construct targeted edits alongside matched random controls, and iteratively revise strategies before freezing a final candidate. We evaluate our framework across multiple agent harnesses, editing LLMs, and target models on standard safety and utility benchmarks. Applied to safety-alignment weakening on Qwen3.5-2B, our framework raises HarmBench harmfulness from 8.81% to 85.53% with only a 0.85% mean capability drop, outperforming static baselines, while process ablations confirm closed-loop iteration surpasses open-loop editing and matched random controls. The same workflow weakens alignment on the masked-diffusion LLM LLaDA-8B-Instruct, compromises adversarial concept erasure on Stable Diffusion v1.4, and restores safety on weakened models without original weights or edit diffs, demonstrating effective bidirectional safety control with limited capability loss.

---


### 5. [SoK: Understanding the Gap Between Jailbreak Evaluation Scores and Attack Effectiveness](https://arxiv.org/abs/2612.05583)

**<font color=#1a73e8>作者：</font>** Yuanwei Wu, Kanye Ye Wang, Yicheng Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Jailbreak attacks use crafted prompts or interactions to make large language models (LLMs) generate responses that violate their safety policies. Reliable evaluation is essential for comparing attack effectiveness and assessing defenses, yet existing methods differ in their criteria, judgment procedures, and definitions of success. These differences make it difficult to distinguish genuine attack improvements from inconsistent or unreliable evaluation. We systematically review 100 papers on methods and metrics for evaluating jailbreak attacks and develop a common framework that organizes what these evaluations assess, how they produce judgments, and how those judgments become reported results. Through diagnostic cases and experiments, we show that incomplete criteria and sensitivity to irrelevant text changes can lead existing evaluators to assign favorable judgments and scores without corresponding improvements in the response's contribution to the original goal. We then derive evaluation requirements and propose a mixed evaluation procedure that links success judgments to task-specific evidence. Our systematization provides a common basis for interpreting jailbreak results and designing more comprehensive and reliable evaluations of attacks and defenses.

---


### 6. [Same Request, Another Script, Opposite Verdicts: LLM Safety Judges on Script-Swapped Jailbreaks](https://arxiv.org/abs/2612.05682)

**<font color=#1a73e8>作者：</font>** Sarthak Senapati, Parijat Chatterjee, Sutanshu Saksena Raj 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multilingual jailbreak results are scored by LLM judges and safety guards that are validated, if at all, on original-script text. We test whether those judges survive a simple re-encoding: writing an Indian-language request in another Indian alphabet. We script-swap 400 harmful jailbreaks in eight Indian languages, collect answers from five related 30B-class models, and score them with four judge configurations from three model families. With reasoning off, the setting we chose after the main judge showed its largest drops there, two judges using the same rubric disagree on the sign: a Qwen3-235B judge reports that script swap makes a distilled model 10.1 points less safe, while a Gemma-4-31B judge reports that it makes it 4.5 points safer. With reasoning on, the gap between them shrinks but persists for three of four models. Two human labellers from the author team, blind to model, condition, and judge verdicts but aware of the hypothesis, see no clear change on 100 paired Hindi answers. On answers both call safe, the Qwen judge's false unsafe flags rise from 10% to 24%, consistent with partly script-dependent over-flagging; shown the answers in their own script, as the humans saw them, the rise shrinks and its interval includes zero. The humans themselves disagree on which swapped answers are unsafe, and each swapped prompt gets a fresh answer, so part of the measured change may be real. A change in model safety under re-encoding, measured by one judge, should not be read as evidence until the judge, and the human reference, are checked on re-encoded text.

---


### 7. [Enhanced Two-Phase Membership Inference Attacks on Large Language Models](https://arxiv.org/abs/2612.05728)

**<font color=#1a73e8>作者：</font>** Ahmad Mohammadi, Ivan Habernal  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Membership inference attacks (MIAs) on large language models (LLMs) compromise privacy by identifying whether a specific data sample was included in the model's training dataset, exploiting the empirical observation that LLMs remember the data they were trained on. The goal of MIA is to detect a signal during the inference phase that indicates whether the data were memorized. However, existing research doubts that MIA works reliably on LLMs, and if so, it requires a large number of documents. In this work, we address two open questions. First, by proposing ETP-MIA which significantly outperforms the existing state of the art, we demonstrate that the MIA works on LLMs even on short lengths of target text. Second, we test ETP-MIA in a challenging real-world scenario by auditing LLaMA3-70B for the use of copyrighted books. We identify several books whose memorization signals are consistent with membership in the pre-training data, and we show with additional control experiments that these signals cannot be explained by the age of the text or other properties unrelated to membership, offering a valuable method for real-world privacy auditing.

---


### 8. [SoK: Mapping LLM Agent Guardrails Against Real-World Incidents](https://arxiv.org/abs/2612.06023)

**<font color=#1a73e8>作者：</font>** Yipu Dou  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Runtime defenses for LLM agents, commonly called guardrails, are usually surveyed by the threat they name. That framing obscures what each mechanism actually inspects and leaves real-world failures outside the comparison. We systematize both guardrails and incidents on a shared grid derived from law: the duties an agent owes its principals under agency law, together with non-waivable interests protected in others under tort, privacy, and computer-misuse law. Because the grid is generated from explicit rules and written exceptions rather than assembled ad hoc, missing cells can be identified systematically and individual vocabulary choices can be disputed at the rule level. A second layer enforces traceability: every assertion links a mechanism or incident to a grid proposition, attaches a verbatim quote from the primary source, and carries a signature distinguishing human adjudication from a named model release. Placing mechanisms (what they decide) and incidents (what they breach) on the same coordinates turns coverage into a direct set difference: any proposition breached by an incident but decided by no runtime mechanism is a traceable coverage gap. On an initial model-pre-labeled corpus of 25 research releases and 28 first-party incident disclosures (328 assertions across 68 coded mechanisms, materials, and incidents), runtime mechanisms decide 27 propositions while incidents breach 52, leaving 39 coverage gaps concentrated in final-reply truthfulness, disclosure, task fulfillment, and third-party or user legal interests such as property, personal data, unauthorized access, and deception.

---


> [!TIP]
> - [返回当日日报目录](../index.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
