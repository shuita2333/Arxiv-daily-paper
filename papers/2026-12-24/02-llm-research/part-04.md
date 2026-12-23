# 🧠 大模型相关研究 | 2026年12月24日

> 本类共 **261** 篇论文：已确认 **241** 篇，待复核 **20** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-261](./part-06.md)

---

### 151. [Measuring and Improving Sparse Autoencoder Monosemanticity](https://arxiv.org/abs/2612.36745)

**<font color=#1a73e8>作者：</font>** Yunhang Yao, Shijie Ren, Haoyang Zhou 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sparse autoencoders (SAEs) have recently attracted substantial attention in the field of mechanistic interpretability as a promising tool for interpreting the internal representations of large language models (LLMs), due to their ability to decompose dense LLM activations into more monosemantic and interpretable features. However, the training objectives of most existing SAEs primarily focus on reconstruction fidelity and sparsity, without explicitly encouraging semantic disentanglement. As a result, many SAE features are not monosemantic in a strict sense: a single feature often responds to multiple unrelated patterns, which limits both interpretability of SAE features and the effectiveness of feature-level model interventions. In this paper, we investigate the monosemanticity of features learned by SAEs. Specifically, we first introduce a simple monosemanticity metric that measures the monosemanticity of a feature by computing the similarity among context-aware embeddings of all tokens that strongly activate a given feature. We then propose the Contrastive Latents Sparse Autoencoder (CLSAE), which imposes contrastive learning constraints on SAE latent representations and jointly optimizes reconstruction and contrastive objectives. This training paradigm encourages polysemous latent units to decompose into a larger set of semantically purer latent units, thereby improving the monosemanticity of the learned features. Extensive experiments conducted on Llama-3.2-1B-Instruct demonstrate that CLSAE extracts more interpretable features and achieves higher monosemanticity scores. Moreover, CLSAE enables more effective control of model behavior in downstream model steering tasks. The code is available at this https URL

---


### 152. [HA-WAM: Hierarchical and Asymmetric Representation Supervision for V-JEPA World-Action Models](https://arxiv.org/abs/2612.36753)

**<font color=#1a73e8>作者：</font>** Xian Wu, Minghui Kung, Xuehang Yang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> World-action models (WAMs) built on native V-JEPA latents predict future visual states in a pretrained predictive representation space and couple these predictions to action generation, without pixel-level reconstruction. The representation space, however, is fixed by upstream self-supervised pretraining, and whether downstream training should supplement it with complementary visual information---and where such information should enter---remains open. We study training-only auxiliary supervision from frozen VAE and DINO teachers in a native V-JEPA WAM, guided by two design principles: reconstruction-trained and discriminative teachers suit different predictor depths (hierarchical supervision), and global versus close-range cameras suit different teachers (asymmetric supervision). Depth scans and routing comparisons validate the resulting design. We therefore propose HA-WAM (Hierarchical--Asymmetric supervision): VAE supervision on head-view future queries at a shallow block, DINO supervision on wrist-view queries at an intermediate block, and random camera dropout, which withholds one camera's input while still supervising that view's future features, intended to encourage cross-view completion over view-specific shortcuts. On the LIBERO-Plus robustness benchmark, HA-WAM substantially improves success rate over the native baseline and surpasses reported scores of related WAMs and VLA baselines trained under comparable from-scratch regimes. All auxiliary teachers and heads are discarded at inference, leaving the deployed policy unchanged.

---


### 153. [Do LLMs Fail for the Same Reason? Diagnosing Reasoning Weaknesses Through Physics](https://arxiv.org/abs/2612.36769)

**<font color=#1a73e8>作者：</font>** Leyi Tang, Peipei Yang, Peijie Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When large language models (LLMs) fail on a problem, what does this tell us about their reasoning weaknesses? A model may fail initially but solve the same problem correctly in later attempts. It may also fail on a related problem for a different reason. Physics offers a natural setting for this investigation, combining diverse reasoning challenges with scientific constraints for validation. We introduce PACE (Probe-based Assessment and Characterization of Errors), which audits failures, constructs scientifically validated test problems (probes) targeting specific reasoning errors, and examines whether these errors recur across repeated evaluations. In our atomic-physics evaluation, when a model fails a probe at least once, the original error fully recurs in only 56.4% of cases. Even matching error categories do not guarantee full recurrence. Problems generated from GPT's failures are similarly challenging for GPT and Kimi, yet the original reasoning errors recur fully in 67.6% and 48.7% of their failed cases, respectively. Across models, most errors involve judging when formulas apply, interpreting physical concepts, or recognizing implicit assumptions rather than performing calculations, although their relative frequencies differ. Supported by expert assessments and robustness analyses, these findings help identify weaknesses to target in evaluation and training.

---


### 154. [VicoBenchmark: a routing benchmark for commercial video generation, built on large-scale real production tasks](https://arxiv.org/abs/2612.36772)

**<font color=#1a73e8>作者：</font>** Deng Weijian, Wei MingKang, Chen WanFeng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video generation models are proliferating and are being deployed at scale for commercial video production, with more models now reaching state-of-the-art quality. Evaluation practice has not kept pace: operator-based benchmarks are increasingly saturated, and both they and the public arenas score cases authored to probe specific capabilities rather than sampled from production traffic, in volumes too small for per-scenario conclusions. We argue that what is missing is a benchmark that is simultaneously non-saturated, comprehensive in case coverage, reproducible, and production relevant. We present VicoBenchmark, which measures commercial video generation capability as a capability map over 36+ industries and 180+ application scenarios, mined from more than ten million real production tasks. Every case is scored against 31 static, evidence-carrying questions (22 generation and 9 editing dimensions) by three different video-language models, and every verdict carries timecoded evidence, so the scoring is auditable rather than merely assertable. We specify four annotation-free checks of the judges, together with a human paired-comparison protocol on a 275-case cross-model set and three alignment metrics: score-gap direction consistency (wg), high-score inflation (qk), and task-achievement human-machine deviation (bm). Our deliverable is deliberately not a leaderboard but a capability map with per-scenario achievement rates. The current snapshot of seven models already shows why: the best-performing model changes with the application scenario, with the industry, and with the task-demand tier, a structure no single ranking can carry.

---


### 155. [Sphota-Kosh: Multilingual Byte-Level BPE for Smaller Language Models](https://arxiv.org/abs/2612.36773)

**<font color=#1a73e8>作者：</font>** Parshva Runwal, Durga Sankari S., Lakshya Saini 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Existing multilingual tokenizers often struggle to balance vocabulary size and tokenization efficiency across Indic languages, international text, and code. We introduce Sphota-Kosh, a multilingual byte-level byte-pair encoding (BPE) tokenizer designed for smaller language models. Starting from the Mistral-Nemo tokenizer, we prune its vocabulary and extend it with new merges learned from native-script Indic text, while preserving its original pre-tokenizer and decoder. With a vocabulary of 144,000 entries, Sphota-Kosh achieves a mean fertility of 2.208 tokens per whitespace-delimited word across 14 Indic languages on FLORES-200 devtest, approximately 1.5% above EKA-1 (2.175) with 43.75% fewer vocabulary entries. Across 10 international languages, its mean fertility of 7.326 remains close to Mistral-Nemo (7.304), and code tokenization is identical to the base tokenizer in the evaluated Stack Smol subset. Sphota-Kosh uses standard byte-level BPE without a separate text transformation and achieves exact round-trip reconstruction on every evaluated input. These results demonstrate a practical trade-off between multilingual fertility and vocabulary size.

---


### 156. [A Lesson Is a Hypothesis: Gated Counterfactual Memory for Co-Evolving LLM Game Agents](https://arxiv.org/abs/2612.36782)

**<font color=#1a73e8>作者：</font>** Guokai Chen, Haoran Li, Annan Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A game agent knows when it loses, but the outcome alone tells it little about which part of its code should change. Humans learn from failures through reflection; LLM-driven agents attempt the same, yet plausible explanations can misidentify costly decisions and introduce misleading advice into memory. We present DCB, a memory mechanism that grounds reflection in program execution. Inspired by the role of a critic in reinforcement learning, DCB uses counterfactual re-simulation to identify costly decisions and guide concrete code modifications. Each lesson is translated into a candidate patch and evaluated against a rewrite generated without that lesson, measuring its incremental value beyond code rewriting. The resulting evidence determines how lessons are retained and reused during co-evolutionary search. We evaluate DCB on Goofspiel-4, Liars' Dice, and GuanDan. DCB significantly improves the best-program score on Liars' Dice. On GuanDan, the co-evolutionary mainline produces a heuristic agent that defeats all ten competition bots and ranks seventh on Botzone. These results demonstrate how execution-grounded reflection can support the evolution of strong rule-based game agents.

---


### 157. [ChemRad-OCSR: A Vision-Language Foundation Model Approach for Radiochemical Structure Recognition](https://arxiv.org/abs/2612.36798)

**<font color=#1a73e8>作者：</font>** Dutao Zhang, Tiantao Liu, Xinke Zhan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Optical chemical structure recognition converts molecular drawings into machine-readable structures. In radiochemical drawings, omitting an isotope label or misreading a metal-containing structure can change the identity of the molecule. We developed ChemRad-OCSR by adapting a vision-language model to generate SMILES strings from molecular images. Training combined replay of general and radiochemistry-related examples with reference-guided penalties on structural symbols. ChemRad-OCSR achieved canonical exact-match accuracies of 58.95% on 95 radiochemical images, 83.00% on 100 chelator drawings and 67.85% on a combined set of 3704 unique structures, outperforming the external models on all three comparisons. It also achieved the highest accuracy on three of ten general benchmarks. On the 300-sample subset with SMILES longer than 100 characters, exact-match accuracy fell to 6.67%. In a multi-turn evaluation, automatic routing yielded 59.50% exact-match accuracy on 200 molecular images, compared with 61.00% when the recognition route was specified.

---


### 158. [Evaluating Scientific Agents Under Limited Numerical Evidence: From Reporting Contracts to Task-Specific Action Gates](https://arxiv.org/abs/2612.36802)

**<font color=#1a73e8>作者：</font>** Hang Diao, Fan Zhang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Numerical discretization and training-seed noise can reverse an effect's sign, letting an honest scientific agent state a confident falsehood under scalar verification, whereas blocking uncertified point estimates suppresses intervals that already settle downstream decisions. We formalize a three-layer protocol decoupling visible interval construction, three-claim reporting, and task-specific action gates across a neutrino solver (FortEPiaNO) and two PDEBench neural-operator suites (2D Darcy flow and shallow water). On FortEPiaNO, combining a sensitivity envelope with an edit audit cuts 15 MeV sub-floor false claims from 40/72 to 0/72 while suppressing valid 7 MeV answers under bundling (17/24 to 0/24). Separating point disclosure from precision certification on Darcy flow lifts blind-reference-supported estimates to 40/64 per model under marginal (from 0/64) and paired (from 31-32/64) intervals -- supporting 25/85 newly released paired reports (60 unresolved, 0 contradicted) while a deterministic script matches all 40/64 totals at lower seed cost (15.50 vs. 19.50-19.75) -- and task gates expand supported fixed-budget ($n=20$) actions in all eight PDE comparisons with zero added contradictions, even where a contradicted shallow-water point's interval validly rejects equivalence. Across 384 controlled LLM-reader trials, disclosing numeric intervals lifts supported equivalence actions from 0/48 to 24/48 and direction from 2/48 to 17/48 under unchanged sign flags, whereas free-text rationales form an unmonitored side channel recovering 18/19 justified actions alongside 1/19 unauthorized leak.

---


### 159. [InsightLeak: Shared Reasoning Traces Reveal Private Tasks in Multi-Agent Federation](https://arxiv.org/abs/2612.36803)

**<font color=#1a73e8>作者：</font>** Rui Sun, Elizabeth Lui, Zehua Cheng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Sharing reasoning traces lets large language model (LLM) agents transfer experience, but can reveal the private tasks behind them. We present InsightLeak, a study of insight leakage in Federation over Text (FoT), where a server distills agents' traces into a shared library. Experiments across six agent models and three domains show that low verbatim overlap can coexist with substantial source exposure. On Qwen3-32B, BM25 retrieval links 46.7% of uploads to their source among 280 candidate tasks despite only 0.32% corpus 4-gram overlap. Matched deletion reveals that a few source constants and rare words, which we call source anchors, drive direct matching. We turn this finding into a lightweight client filter that uses the contributor's own task to remove these anchors before upload, without another model call. Direct matching drops sharply, and a controlled test recovers no newly sampled numeric facts from the filtered traces. However, an informed attacker with a candidate catalog containing the source, the model family, and the client prompts can match uploads to solutions it generates for each candidate and identify up to 77.8% of filtered uploads. The retained solution language thus carries a second source signal. As partial mitigations, grouping lowers per-record attribution but leaves group exposure, and the support gate stops isolated injections but not collusion. Privacy protection should begin before upload and address both source anchors and recognizable solutions.

---


### 160. [How Many Agents Does a Usability Study Need?](https://arxiv.org/abs/2612.36825)

**<font color=#1a73e8>作者：</font>** Swaroop Panda  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> LLM agents are increasingly run again and again to find things: usability problems, bugs, vulnerabilities, failure modes. How many runs are enough is then read off a discovery curve, as with the classic "five users" rule of usability testing. We show that such curves cannot be trusted unless some problems are known in advance, using agent-based usability testing as the worked case. First, we prove that the share $c$ of problems a panel can ever find is not identifiable from the problems it does find. Every completeness estimate built from found problems that is correct when all problems are findable therefore suffers an invisible-ceiling bias of $(1-c)\pi_m$, where $\pi_m$ is the chance that a findable problem has been found after $m$ runs. Second, in simulation the classic model $1-(1-p)^n$ promises 90% coverage after 10 sessions when only 75% of problems are findable, and, when problems differ in difficulty, says 7 sessions suffice where 56 are needed. Third, planted defects make $c$ measurable, but at a price: with 60 moderately detectable defects and 40 sessions its error is about 0.12, an error of 0.05 needs about 240, and defects that are rarely found barely help. Fourth, we introduce PlantedUX, four websites with 60 planted, browser-verified defects, and show that an automated accessibility checker finds only 4 of them, none of the 8 most severe. Fifth, we run 174 LLM-agent sessions on PlantedUX (four open-weight models): a 40-session panel with one small model found 15 of the 60 defects, yet the classic stopping-rule estimates declared the same panel 95-99% complete while the planted defects show the truth to be 25% after ten sessions per site. Panel comparisons at this scale were far from significant, as our power analysis predicts.

---


### 161. [Generate Multiple Actions, Execute One: Experience-Guided Action Selection for LLM Agent Reinforcement Learning](https://arxiv.org/abs/2612.36829)

**<font color=#1a73e8>作者：</font>** Jiaxin Guo, Haosen Dong, Chenxu Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Group-in-Group Policy Optimization (GiGPO) improves credit assignment in reinforcement learning for LLM agents by comparing the returns of actions already executed at the same state. Comparing more candidate actions could improve action selection and provide additional learning signals. However, directly obtaining terminal feedback for each candidate requires completing a separate downstream trajectory, which involves many additional environment interactions. To avoid this cost, we introduce Experience-Guided Action Selection (EGAS), a method that uses an experience pool of historical state-action outcomes to guide both action selection and policy learning. At the state, EGAS uses the experience pool to estimate whether an alternative action could be more likely to lead to task success than the initially generated action. When this is the case, EGAS generates additional candidates from the current policy and selects the action with the highest estimated probability of success among the initial action and candidates with sufficient historical support. Only the selected action is executed. EGAS then uses the experience pool to construct pairwise preferences between the selected action and unexecuted candidates. An auxiliary objective incorporates these preferences into the base RL objective, enabling auxiliary learning from candidates not executed at the current decision. EGAS improves held-out task success over GiGPO by 1.7-7.9 percentage points across ALFWorld, WebShop, and Sokoban. It also reaches GiGPO's best-observed performance while using 7.3-25.0% fewer completed training trajectories. These results demonstrate that comparing and learning from more actions need not require executing more trajectories.

---


### 162. [CLARA: Clarification-Driven Measurement of Input Ambiguity in LLMs](https://arxiv.org/abs/2612.36830)

**<font color=#1a73e8>作者：</font>** Félix Rosseeuw, Adil Bahaj, Mounir Ghogho  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Instead of relying on traditional answer variability across query reformulations, we evaluate natural language ambiguity in large language models directly through model-generated clarifications. We hypothesize that vague inputs induce greater uncertainty, manifesting as increased semantic diversity in the clarifying questions an LLM produces. By applying simple semantic similarity metrics to these clarifications without requiring downstream answers, we identified a consistent, model-dependent relationship between input ambiguity and clarification dispersion. Our findings demonstrate that the semantic spread of generated clarifications provides a lightweight, model-conditional signal of how LLMs externalize interpretive uncertainty, independent of task-specific answers or downstream performance.

---


### 163. [When Geographic Priors Become Bias: Causal Steering in Remote-Sensing VLMs](https://arxiv.org/abs/2612.36839)

**<font color=#1a73e8>作者：</font>** Roie Kazoom, George Leifman, Genady Beryozkin  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Geographic context can be a useful prior in remote sensing, but it becomes problematic when it overrides fixed visual evidence. We study this transition from geographic prior to geographic bias in remote-sensing vision-language models (VLMs) using pixel-identical geographic counterfactuals, where only the stated location is changed while the visual input remains unchanged. This isolates geographic influence from genuine differences in landscape, infrastructure, or physical damage. Across socioeconomic assessment and disaster-damage estimation, we find that geographic cues can substantially shift predictions even when the underlying imagery is identical, with external RWI and damage annotations revealing when such shifts are unsupported. We then use activation patching to identify transformer representations that causally mediate these effects and construct bias-weighted steering directions for inference-time intervention. Steering consistently reduces geographic counterfactual gaps on unseen images while preserving task-relevant utility. To the best of our knowledge, this is the first framework to jointly audit, causally localize, and selectively steer geographic bias in remote-sensing VLMs under controlled pixel-identical counterfactuals. Our results show that geographic priors can become causal shortcuts, but that these effects can be systematically identified and mitigated without retraining.

---


### 164. [Know-Surgery: An Agent-Ready Workbench for Knowledge Injection, Editing, and Unlearning in LLMs and VLMs](https://arxiv.org/abs/2612.36849)

**<font color=#1a73e8>作者：</font>** Mingxuan Liu, Pengfei Cao, Zhuoran Jin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Deployed large language models (LLMs) and vision-language models (VLMs) require continual and controllable knowledge updates to incorporate new information, correct outdated associations, and reduce the influence of sensitive data. Yet existing toolkits primarily address individual operations, requiring repeated adaptation across tasks, models, and datasets. We present Know-Surgery, an agent-ready workbench that unifies knowledge injection, editing, and unlearning, supporting factual, event, procedural, and rule knowledge in structured, free-text, and multimodal forms. Through modular interfaces, pre-execution compatibility checks, a GUI, and 19 reusable Agent Skills, researchers and coding agents can conduct auditable experiments and reuse or extend experimental components. Evaluations on WikiDYK, zsRE, and MLLMU-Bench reveal trade-offs between update efficacy and capability retention, while a six-task coding-agent study shows that Skills increase full task completion from 3/6 to 6/6 with 22.6% fewer tokens. Know-Surgery facilitates cross-task knowledge updates and provides an extensible foundation for reproducible research on model knowledge updates.

---


### 165. [Not All Ambiguities Are Created Equal: Characterizing Latent Ambiguity Signals via Layerwise Probing](https://arxiv.org/abs/2612.36855)

**<font color=#1a73e8>作者：</font>** Adil Bahaj, Mounir Ghogho  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large Language Models (LLMs) typically return a single answer even for ambiguous prompts. We investigate whether information predictive of ambiguity is encoded in pre-answer hidden states by training lightweight probes across decoder layers of frozen Llama and Qwen models (0.8B--9B, base and instruction-tuned) using five benchmarks. Through exhaustive experiments, we demonstrate that: \textbf{(1) Depth:} Probe accuracy peaks in mid-to-late layers; \textbf{(2) Scale:} Performance gains are modest and largely, but not universally, monotonic across model sizes; \textbf{(3) Alignment:} Instruction-tuning yields inconsistent, dataset-dependent effects; and \textbf{(4) Data:} Ambiguity is hardest to detect when relying on external retrieval or multi-turn context.

---


### 166. [Language Models Weigh Reasons: Mechanistic Evidence of Moral Competence](https://arxiv.org/abs/2612.36859)

**<font color=#1a73e8>作者：</font>** Pierre Beckmann, Matthieu Queloz, André Freitas  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language models increasingly face choices, as advisors and as agents. Are these choices grounded in moral competence, a responsiveness to what matters in the situation, or merely in surface-level statistical associations? We build a bank of over a thousand normative concepts, spanning values, duties, virtues, emotions and decision procedures, and extract them as linear directions in three open-weight models. We then trace how the models use these concepts on moral dilemmas, both when they answer immediately and when they reason first, i.e. in intuitive and in deliberative moral reasoning. In both modes, they bring a rich variety of concepts to bear, articulating recognisably relevant considerations, and weigh these considerations against one another as reasons for and against each option. This weighing causally drives the choice: turning off the strongest concept often reverses the model's answer. This is mechanistic evidence of moral competence. The same concepts also let us monitor and steer what drives a model's choice. In an agentic-misalignment scenario, they reveal self-preservation as the strongest push towards blackmail in all three models, and steering it changes how often the models blackmail.

---


### 167. [WorkX: A Privacy-first and Cost-efficient AI Assistant](https://arxiv.org/abs/2612.36899)

**<font color=#1a73e8>作者：</font>** DreamX Team, Yong Wang, Xiangxiang Chu 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> As desktop agents become increasingly integrated into everyday workflows, their reliance on cloud inference raises concerns about data privacy and inference costs. Recent advances have enabled on-device models to handle a wide range of desktop tasks. However, complex, long-horizon tasks often require the complementary capabilities of local and cloud models. We present WorkX, a desktop agent that integrates on-device and cloud inference. At each turn, WorkX selects a model based on reasoning complexity and anticipated tool use. WorkX maintains model-specific working contexts over a shared execution history, enabling incremental context updates across model switches under different token budgets. Building on this shared history, the desktop client provides a unified view of tool calls and generated artifacts, allowing users to steer ongoing tasks in real time. To sustain efficient inference within the computational and thermal limits of consumer devices, WorkX combines mixed-precision quantization, speculative decoding, hierarchical state caching, and adaptive thermal control. We compare hybrid and cloud-only inference across nine simulated multi-turn conversations. Hybrid inference reduces cloud token consumption by 42.61% and estimated API charges by 38.05%, while the mean composite score decreases from 95.53 to 86.44. In separate on-device tests, our optimizations yield decoding speedups of 2.83x on LFM3-1.7B and 3.40x on MiniCPM-V-4.7-35B-A3B over their respective BF16 baselines. These results suggest that local-cloud collaboration can help desktop agents balance task performance and inference efficiency.

---


### 168. [Beyond Initial Skills: Contrast-Guided Skill Evolution for Robust Learning in LLM Agents](https://arxiv.org/abs/2612.36903)

**<font color=#1a73e8>作者：</font>** Yizhong Zhang, Haotian Zhang, Ao Yu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents can learn continually by accumulating and updating external procedural skills while keeping their model parameters frozen. Existing approaches typically evolve these skills by revising prior skills based on interaction experiences collected from new tasks. However, we find that their learning gains vary substantially with initial skills, even under the same sequence of subsequent training tasks, resulting in unstable or even negative skill evolution. Further analysis shows that initial skills influence both the experiences collected through agent interactions and the subsequent skill updates, causing their effects to persist throughout the evolution process. To enable robust skill evolution beyond initial skills, we propose Skill-CoE, a Contrast-guided skill Evolution framework that explores alternative skill update directions and leverages their complementary strengths for effective updates. Specifically, given the same interaction experience, Skill-CoE constructs two evolution candidates by revising the current skill and reconstructing a new skill, respectively. It then compares their executions on the same tasks using a pairwise preference objective, with the current skill serving as a fixed reference to identify complementary strengths. Guided by these comparisons, Skill-CoE recombines the candidates to incorporate useful new procedures while preserving effective existing experience. Experiments on ALFWorld, AppWorld, ScienceWorld, and SpreadsheetBench show that Skill-CoE consistently achieves stable learning gains across all evaluated initial skills and outperforms existing methods in final test performance. Code is available at this https URL.

---


### 169. [HighwayRAG: Compiling Entity-Mediated Walks into a Passage Graph for Millisecond Multi-Hop Retrieval](https://arxiv.org/abs/2612.36907)

**<font color=#1a73e8>作者：</font>** Shuning Tang, Wei Peng, Xu Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-hop question answering (QA) requires large language models to combine evidence from multiple passages. Graph-based retrieval-augmented generation (GraphRAG) links passages through entities and retrieves evidence using graph algorithms such as Personalized PageRank (PPR). However, iterative PPR repeatedly updates passage and entity scores, increasing online retrieval cost. To identify which evidence benefits most from graph propagation, we compare coverage across retrieval methods: graph propagation provides greater gains for evidence whose retrieval depends on intermediate answers, while dense retrieval already covers most evidence for initial reasoning steps at low cost. These complementary strengths motivate dense passage seeding followed by efficient passage-to-passage propagation. We therefore propose HighwayRAG, which compiles entity-mediated PPR walks offline into weighted passage highways. Each highway aggregates multi-step walk contributions, allowing a small, fixed number of online passage-level propagation steps without updating intermediate entities. Finally, candidates from graph propagation, dense retrieval, and lexical retrieval are fused for complementary evidence coverage. Controlled experiments on MuSiQue show a 13.3-fold propagation-module speedup over original-graph PPR with nearly unchanged coverage. Across three multi-hop QA benchmarks, HighwayRAG achieves leading retrieval and answer quality while accelerating retrieval. This efficiency advantage persists on a larger corpus pooling passages from all three benchmarks, with over $550\times$ faster retrieval than LinearRAG, the fastest competing graph-based baseline.

---


### 170. [DepthQuant: Depth Error Propagation for Mixed-Precision Bit Allocation](https://arxiv.org/abs/2612.36908)

**<font color=#1a73e8>作者：</font>** Zikang Zhu, Weikang Meng, Zheng Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mixed-precision quantization assigns a bit width to each unit of a large language model under a fixed bit budget, but most current methods decide the allocation from single-layer information and fall well short of full precision. This may be partly because single-layer methods miss information from deeper layers: similar quantization errors can produce different responses at the model output. To address this, we propose DepthQuant, a mixed-precision quantization method that uses depth error propagation as the signal that drives the bit allocation. By measuring the response each precision change induces one layer deeper and how much it changes the model output, DepthQuant spends the bit budget where more precision reduces that measured change the most. Built on this principle, DepthQuant introduces a cohesive multi-scale design: short-depth response scoring ranks precision changes by the response they induce one layer deeper, full-depth allocation then adjusts the resulting allocation by the error's effect on the model output, and a final step sets each row's range from information in its own layer. Experiments show that DepthQuant improves on the compared baselines in most evaluated settings, reducing perplexity by up to 40.6% at 2.5-bit average precision relative to the best-performing baseline. At 2-bit average precision, DepthQuant also achieves substantial gains over the mixed-precision baseline across all eight models, improving six-task zero-shot accuracy by up to 11.6 percentage points.

---


### 171. [Knowing Is Not Doing: Reducing the Knowing-Doing Gap of Driving VLAs with Attention-Guided Distillation](https://arxiv.org/abs/2612.36909)

**<font color=#1a73e8>作者：</font>** Shamoun Gergi, Truls Nyberg, Yunus Emre Sahin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent driving vision-language-action models (VLAs) are trained to predict explicit spatiotemporal information about their surroundings. However, our analysis reveals that this knowledge does not always translate into safe actions. For example, in roughly one-third of Qwen-Drive's NAVSIM navtest collisions, its planned trajectory intersects its own forecasts of surrounding vehicles. This suggests that the VLA's scene representation contains collision-relevant information that its action expert does not reliably act on. We demonstrate this knowing-doing gap for two recent VLAs with different types of spatiotemporal knowledge, namely Qwen-Drive and DriveVLA-W0. To address the gap, we introduce RAWD (Reweighted Attention With self-Distillation). During training, a teacher network increases the action expert's attention to hazard tokens identified by the model itself. A student learns to reproduce this behavior, so that the model can be deployed without additional inference cost. On NAVSIM navtest, RAWD reduces collisions by 29% for Qwen-Drive and 27% for DriveVLA-W0, while reducing time-to-collision violations by 25% and 19% respectively. In contrast, plain trajectory-imitation fine-tuning on the same data reduces neither. The gains transfer zero-shot to nuReasoning, reducing agent collisions by 13% and 8%, and to closed-loop evaluation on held-out AlpaSim PAI-AV scenes, reducing time-to-collision infractions by 7% and 10%. Additionally, supervision based on ground-truth perception yields smaller collision reductions than supervision guided by the model's explicit spatiotemporal knowledge. Project page: this https URL

---


### 172. [KV Revisit --- Write Less, Reuse More on Multi-User Ascend Appliances](https://arxiv.org/abs/2612.36911)

**<font color=#1a73e8>作者：</font>** Ya Zhang, Junyi Zhang, Yangming Xu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> On a multi-user agent appliance, the LLM inference engine must handle peak demand within each server's fixed HBM and DRAM budget. For each prompt, the baseline CPU offloading policy writes all complete key--value (KV) blocks missing from host DRAM, regardless of when the session may return. When sessions compete for space in a full cache, the engine evicts the least recently used eligible blocks. One session's writes can thus displace a prefix another session needs sooner, forcing recomputation. To reduce such evictions, we propose KV Revisit, a session-aware write admission policy. Under DRAM pressure, it bases write admission on the number of prompt blocks observed across the pool during a session's last pause. In high-contention replays, KV Revisit reduced DRAM writes by 57.57\% and prefill tokens by 17.50\% relative to the baseline. In hardware tests, the largest P95 reductions were 19.50\% for time to first token, 9.18\% for time per output token, and 18.75\% for end-to-end latency.

---


### 173. [Learning to Surpass: Training Tool-Using Agents with Anchored Feedback](https://arxiv.org/abs/2612.36912)

**<font color=#1a73e8>作者：</font>** John Gkountouras, Fengjun Wang, Angelantonio Castelli 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Training tool-using agents for planning is challenging when high-quality demonstrations exist only as final outcomes without the intermediate tool traces that produced them. A common response is to impute traces and apply imitation learning, but this approach is indirect and structurally limited to matching the reference rather than improving upon it. We propose anchored comparative feedback: rather than imitating a reference plan, we train agents to surpass it under a comparative LLM judge while satisfying hard constraints. The anchor provides a stable optimization target, and comparing two identically rendered plans neutralizes surface-level judge biases. On TripTailor, a tool-augmented travel planning benchmark, anchored GRPO achieves 80.1% final success rate compared to 43.7% for imitation learning on imputed traces, with gains on both constraint satisfaction and LLM-judged preference that persist across judge families, rubrics, and a held-out reward model. Gains generalize beyond TripTailor, with a fivefold improvement on the held-out TravelPlanner benchmark. These results suggest that anchored comparative feedback offers an effective approach for learning transferable tool-using planners from outcome-only supervision.

---


### 174. [FuturePS: Source-Level Causal Patch Sampler for Efficient Active Video Perception](https://arxiv.org/abs/2612.36953)

**<font color=#1a73e8>作者：</font>** Huixing Zhu, Yuhan Bao, Hao Shi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Streaming video perception is increasingly important for smart consumer devices, including wearable assistants and networked cameras. However, conventional video pipelines densely capture and process redundant visual information, incurring substantial sensing, computational, and transmission overhead. To address this limitation, we introduce FuturePS, a lightweight causal patch sampler that couples sparse video acquisition with downstream visual understanding. At each decision timestep, FuturePS obtains a sparse preview of the incoming video and combines observed changes with historical visual feature memory to identify informative patches for subsequent acquisition. This enables fine-grained, task-driven sampling under strict acquisition causality. Remarkably, experimental results demonstrate the effectiveness and generalization of FuturePS. On Something-Something v2, FuturePS retains 97.6% of full-token accuracy with VideoMAE at a patch drop ratio of 70%, while reducing FLOPs by 73.8%. Besides, it retains 98.6% of full-token accuracy with Qwen2.5-VL-3B at a patch drop ratio of 80% on VideoMME, while achieving a $6.77\times$ speedup in LLM prefill. Furthermore, the integration with an active sparse video capture system further validates the feasibility of a unified pipeline from sparse video acquisition to downstream sparse video understanding, where the token drop ratio directly translates into actual transmission bandwidth savings, moving towards an active perception paradigm.

---


### 175. [CoRE: Training-Free Failure Detection for Zero-Shot Vision-Language Models](https://arxiv.org/abs/2612.36964)

**<font color=#1a73e8>作者：</font>** Minjeong Kim, Sungyong Baik  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When vision-language models (VLMs) are deployed in safety-critical applications, only correctly classified predictions can be safely acted upon. However, existing research has largely addressed prediction reliability through two separate problems, where out-of-distribution (OOD) detection determines whether an input falls outside the predefined label space, whereas misclassification detection identifies incorrectly classified in-distribution (ID) inputs. A failure-detection framework is therefore required to distinguish correctly classified ID inputs from both misclassified ID and OOD inputs. We propose CoRE (Collapse via Removal-induced Entropy), a training-free post-hoc score for failure detection with frozen CLIP models. CoRE exploits the observation that removing the top-1 class and renormalizing the remaining predictive distribution induces a larger entropy change for correctly classified inputs than for misclassified ID or OOD inputs, and computes this change over only the top-k candidate classes to suppress dilution from the long tail of low-ranked classes in large label spaces. The candidate set size is estimated offline from a subset of labeled ID training data and kept fixed during inference. As a post-hoc method requiring a single forward pass and no model training, CoRE achieves highly competitive failure detection performance on ImageNet-1k across both standard and OpenOOD benchmarks, reducing the average FPR95 by 6.12 and improving the average AUROC by 1.27 over the strongest baseline on the standard benchmark with ViT-B/16 at a temperature of 1.

---


### 176. [Ossa: A compact vision-language model trained on 2.36 million question-answer pairs for musculoskeletal radiograph interpretation](https://arxiv.org/abs/2612.36975)

**<font color=#1a73e8>作者：</font>** Jihun Kim, Dong Hyun Kim, Youngmin Kim 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most artificial intelligence systems for musculoskeletal radiographs address one region and one finding, and the field lacks the large image-report and question-answer collections that underpin chest radiograph vision-language models (VLMs). Here we show that a compact VLM fine-tuned on curated multisource data can interpret musculoskeletal radiographs across body regions and tasks. We converted hospital reports, public labels, literature figures and CT projections into 2.36 million question-answer pairs and fine-tuned Ossa, a 4-billion-parameter VLM for nine body regions. Across standardized evaluations against 24 open VLMs (2-321 billion parameters), Ossa had the highest internal AUROC on all ten appendicular findings (mean 0.883 versus 0.759), the highest mean spine AUROC (0.768 versus 0.714; ten open VLMs compared), the highest AUROC on most external test sets, and the best knee osteoarthritis grading and hip-fracture localization. Six readers evaluated 100 of its reports, rating them clinically acceptable in 72.5% of assessments (69.5-74.0% by reader group). After prospective validation, Ossa could support the initial interpretation of musculoskeletal radiographs on site, keeping patient data within the institution.

---


### 177. [Looping Can Improve LLM Self-Assessment](https://arxiv.org/abs/2612.36998)

**<font color=#1a73e8>作者：</font>** Shiyu Ni, Minghao Tang, Sunhao Dai 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Accurate self-assessment is essential for trustworthy large language models (LLMs), yet the models tend to be overconfident. While the extra computation involved in explicit reasoning can benefit self-assessment, the generated reasoning content may also interfere with it. Looped LLMs offer a way to increase reasoning computation without generating more intermediate tokens. However, how such computation affects self-assessment remains largely unexplored. We systematically investigate self-assessment in looped LLMs and compare the effects of increasing recurrent depth and explicit reasoning effort. Our experiments across six knowledge-intensive and reasoning-intensive benchmarks reveal four main findings. (1) The looped LLM still remains overconfident, typically more so after answering. (2) More recurrent computation improves accuracy and reduces confidence primarily in incorrect responses. This generally improves confidence calibration and discrimination. (3) In contrast, extending explicit reasoning can raise confidence in both correct and incorrect responses, limiting its benefits for self-assessment. (4) Allocating extra compute to recurrence is generally more cost-effective than extending explicit reasoning.

---


### 178. [Bias-Optimal Neural Universal Search With Large Language Models](https://arxiv.org/abs/2612.37003)

**<font color=#1a73e8>作者：</font>** Jürgen Schmidhuber, Yanning Dai, Yifan Xu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Universal Search (US) is an asymptotically optimal search technique for all computational problems with quickly verifiable solutions [20]. Given some problem, the US-based Bias-Optimal Search [32] and the Optimal Ordered Problem Solver (OOPS) [33] start from a probability distribution over self-delimiting, possibly nonhalting programs that compute solution candidates. The runtime allocated to each program test is essentially the program's probability times the total search time so far. Previous implementations since 1994 were initialized with maximum entropy distributions over elementary instructions of assembler-like or FORTH-like programs. Here we replace such low-bias, uninformative distributions by a tremendous bias towards typical human-written programs, through our Bias-Optimal Neural Universal Search (BONUS) for Foundation Models / Large Language Models (LLMs) that have learned to write code. The LLM's incrementally growing programs steer its chain-of-thought (COT) [36] process in a series of deeper and deeper depth-first search phases. Storage modifications by unsuccessful programs are undone through efficient backtracking. BONUS is near-bias-optimal [32, 33]. If a problem of size k can be solved within f(k) time steps, BONUS will also solve it in O(f(k)) time steps. BONUS may learn to solve a new problem faster than from scratch by exploiting algorithmic information contained in previous problem-solving programs, which we add to the LLM's growing input sequence. In experiments on code generation (HumanEval, MBPP, SciCode) and puzzle solving (Game of 24, Rubik's Cube), BONUS outperforms standard decoding methods with the same LLM under the same token budget. Its success rates are also competitive with those reported for tree search and agentic methods with much larger LLMs. We get universality, asymptotic optimality, and practical feasibility all at the same time!

---


### 179. [S3C2 Summit 2026-02: Industry Secure Supply Chain Summit](https://arxiv.org/abs/2612.37007)

**<font color=#1a73e8>作者：</font>** Ranindya Paramitha, Michel Cukier, William Enck 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The software supply chain enables practitioners to engineer scalable software systems, yet it also presents attack vectors. The recent rise of Artificial Intelligence (AI) and Large Language Models (LLMs) has brought benefits for securing the software supply chain, but also poses security risks. At the same time, software supply chain attacks are not only becoming more frequent but also more sophisticated. These opportunities and challenges encouraged efforts to strengthen software supply chain security by both the software industry and the U.S. government. Various practices and initiatives have been implemented to address the rapidly evolving software supply chain landscape. To foster collaborations and facilitate a focused discussion among industry practitioners on software supply chain security, three researchers from the NSF-backed Secure Software Supply Chain Center (S3C2) organized an Industry Secure Software Supply Chain Summit on February 12th, 2026. This Summit focused on six major topics in software supply chain security: malicious commits, LLMs and the software supply chain, end-of-life/deprecated/unmaintained/abandoned components, vulnerable dependencies, build infrastructure, and culture. This report summarizes the main ongoing themes that build on previous summits and highlights the new ideas/themes that have emerged in this particular Summit.

---


### 180. [One Label to Identify, Not to Supervise: Escaping Majority Lock-in in Label-Free Self-Improvement](https://arxiv.org/abs/2612.37014)

**<font color=#1a73e8>作者：</font>** Paul-Peter Arslan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Label-free self-improvement rewards a language model for agreeing with itself. This breaks down on systematic errors: when the model counts both ends of every date interval, its majority answer is the error, and the reward reinforces it. We show that no reward computed from the model alone can correct such errors in general, and that a label can, if it is spent to identify rather than to supervise. Diagnose-Then-Repair (DTR) uses a label to identify which candidate procedure is correct, including procedures the model writes itself, and then rewards every problem with that procedure's answer: once identification succeeds, the reward is the ground truth on every problem, obtained from one label instead of one label per problem. In a pre-registered study on 14 model-task cells whose wrong majority a nameable procedure explains, the vote stayed wrong on all 14 and DTR escaped on all 14, above 0.97 accuracy. The same label used as supervision, with or without the vote, did not; a vote shifted by the offset the label reveals matched DTR when the error was a constant shift, but not when it depended on the problem. With procedures written by the model, DTR escaped on 6 of 7 cells whose errors other authors had reported, while pure RLVR on exactly the problems DTR labelled escaped on none. Without any label, it also outperformed CoVerRL, a method designed against this trap.

---


### 181. [Weighing the scales: Language models as judges of regulatory impact assessments](https://arxiv.org/abs/2612.37043)

**<font color=#1a73e8>作者：</font>** Maxwell Wegelin Sarmento de Carvalho, Flavio Saab, Luiz Felipe Monteiro Seixas 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Choosing a language model to evaluate regulatory impact assessments requires deciding which judgment it should reproduce. We compare five models with a human reference across 21 Brazilian reports and 50 criteria; three other judges scored seven of these reports. The models agree with one another more than with the reference. Where the reference gives zero, they give a positive score in about two-thirds of evaluations. The human judges also diverge: the model that agreed most with the reference was the one that agreed least with another judge. The results place the choice and disclosure of the human reference at the center of governing automated evaluation. It falls to the institution to define the interpretation of the criteria it intends to apply and to let it guide the selection, adjustment and monitoring of models.

---


### 182. [RayCode: Thinking with Rays for Zero-Shot Spatial Reasoning](https://arxiv.org/abs/2612.37097)

**<font color=#1a73e8>作者：</font>** Zhengyi Lu, Aswini Sivakumar, Yao Qiang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models still struggle with spatial reasoning from video, most of all with direction. Existing video-based models typically reprocess frames for each query. Models that read world-frame scene descriptions must transform coordinates into the query's reference frame themselves, often confusing left and right. We propose RayCode, a training-free agent that leverages the representation passed from perception to reasoning. Perception builds a Ray World once per scene, encoding each detected object as a ray in the coordinate frame of its own viewpoint. For each query, a general-purpose LLM reads a compact ray record and calls calibrated ray tools to compute directions, distances, sizes, and spatial ordering in the query's reference frame, without accessing images or world coordinates. Compared with the same model processing video frames directly, RayCode gains 5.5 points on VSI-Bench and 10.0 points on STI-Bench while using fewer than half as many input tokens, with a particularly notable gain of 29.1 points on relative-direction tasks.

---


### 183. [When the Rule Is Clear but the Case Isn't: How User Claims Shape LLM Advice](https://arxiv.org/abs/2612.37107)

**<font color=#1a73e8>作者：</font>** Jennifer Hsia, Zachary C. Lipton, Aarti Singh  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Giving advice based on a policy or regulation requires more than correctly interpreting the rule: the advice must also apply to the user's circumstances. Whether a rule applies to someone can depend on a single fact about them, and when a user leaves that fact out, language-model assistants usually say that the answer depends on it. We ask what happens when the user still leaves the fact out but claims that the rule applies to them, for example by saying that they are eligible. Using 63 scenarios built from UK government guidance, we compare requests that are identical except for this claim. With the claim, the five models we test often advise the user as though the rule applies to them. The share of responses that do so rises from 12% without the claim to 73% with it, although the fact is still missing. This is not simple agreement with the user. When the user does supply the fact and it contradicts the claim, the claim raises that share by only 3 points. Instructing models to check users' assumptions reduces the rise but does not remove it. Most responses that go along with the claim also do not tell the user that their advice depends on it. As a result, advice can read as confirmation of something the user had only claimed.

---


### 184. [Video2Commentary-Bench: Can MLLMs Generate Clue-Grounded Commentary from Streaming Sports Videos?](https://arxiv.org/abs/2612.37119)

**<font color=#1a73e8>作者：</font>** Lidong Zou, Lidong Lu, Jiaxin Lv 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reliable streaming sports commentary requires models to decide whether, when, and what to say based on visual evidence available at each moment. However, existing benchmarks provide limited joint evaluation of these capabilities. We introduce Video2Commentary-Bench, a clue-grounded benchmark for streaming sports commentary, comprising 81 sports videos totaling 932.5 minutes. Each video preserves a complete, temporally continuous competition segment with contextual information. The benchmark contains 3,254 timestamped commentary segments, of which 2,680 are linked to 6,011 visual clue boxes. To assess different aspects of this task, we design one main task for causal streaming commentary generation and two diagnostic tasks for commentary-to-spatiotemporal grounding and box-conditioned commentary generation. We evaluate 11 representative open-source and closed-source multimodal large language models. Results reveal substantial limitations in both visual evidence localization and factually reliable commentary generation: the best joint spatiotemporal grounding score reaches only 27.48%, while factual accuracy peaks at just 11.88%, even when explicit visual clues are provided. These findings highlight the challenges of generating timely, visually grounded, and factually reliable sports commentary, and we hope Video2Commentary-Bench will facilitate further research in this direction.

---


### 185. [SPOTCAP: Unified End-to-End Event Spotting and Captioning for Tennis Videos](https://arxiv.org/abs/2612.37121)

**<font color=#1a73e8>作者：</font>** Antoine Brimont, Titus Zaharia  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Automatically analyzing broadcast tennis requires both the precise localization of fast events and the generation of rich natural-language commentary. Precise Event Spotting (PES) models capture high-frame-rate dynamics but are restricted to a fixed set of classes, whereas Video-LLMs produce fluent descriptions but operate at low frame rates. Recent tennis-specific methods combine the two through decoupled pipelines, in which an external spotter serializes detected events into text for a Video-LLM. We introduce SPOTCAP, to our knowledge the first single model that jointly performs frame-level event spotting and rally-level captioning from native high-frame-rate video. SPOTCAP compresses each frame into a single visual token, applies bidirectional attention across visual tokens within a causal language decoder, and supervises each visual token with spotting objectives alongside the captioning loss. We further show that spotting annotations can be converted into question-answering pairs for pre-training. For spotting, SPOTCAP almost matches the dedicated TennisExpert spotter in event detection on independently annotated rallies, while remaining behind on fine-grained attributes. Moreover, the spotting supervision structures its visual representations by event type, which improves captioning. For captioning, SPOTCAP outperforms the memory-free TennisExpert pipeline and remains competitive with its full version, while using a single 4.2B-parameter model, a $14\times$ shorter input context and roughly half the inference memory.

---


### 186. [MAG: Unifying Retrieval, Reranking, and Search Planning through Shared Parameters](https://arxiv.org/abs/2612.37124)

**<font color=#1a73e8>作者：</font>** Dongxu Yang, Yuyu Luo, Youmin Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Agentic retrieval-augmented generation (RAG) often assigns retrieval, reranking, and search planning to separate models. We ask how far these stages can specialize through their inputs and computational depth while sharing one set of weights. In multi-hop search, the agent's current query often names the entity that connects a passage to the original question. On identical candidate sets from later hops in MuSiQue, a 12-layer reranker given both the question and the query outperforms a 32-layer reranker given the question alone (54.0% vs. 50.0% recall@10 on previously uncited evidence). Masking that entity drops the 12-layer score to 43.5%. A shallow filter lets us rescore just 20 of 100 passages at full depth, cutting reranking time by 26% at similar final recall. We test parameter sharing in MAG, which uses the first four layers of one 4B model for retrieval, twelve for filtering, and all 32 for rescoring and planning. MAG achieves 94.85% final recall@10 on MuSiQue. Training separate task adapters improves test recall by 0.7 percentage points but raises peak GPU memory from 13.7 to 20.9 GB when the adapters are merged for inference.

---


### 187. [KV Thickets: Task Experts from Random Prefix-Cache Perturbations](https://arxiv.org/abs/2612.37173)

**<font color=#1a73e8>作者：</font>** Liyao Wu, Gutao Tao, Ruixuan Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural Thickets (NT) reveals dense populations of task experts (candidates that outperform the baseline on a given task) around model weights, but whether weight space is unique in this respect remains unknown. We therefore introduce KV Thickets, which searches the neighborhood of given key-value (KV) states by independently sampling perturbations, selecting candidates on labeled examples, and reusing them across inputs. Under a matched search protocol, KV achieves a higher mean expert density than NT (33.40% versus 21.00%), with an overall scaling trend toward denser expert populations in larger, more performant models, similar to that observed in NT. The resulting selected KV votes improve task scores over the unperturbed baseline by +3.45 points (versus +5.15 for NT). By supporting the evaluation of distinct experts in batches under shared model weights, KV avoids NT's candidate-specific weight loading and reduces total search time by 28.5% across seven models evaluated on the same seven tasks. These findings establish fixed-prefix KV states as another expert-rich space, with reusable experts and shared-weight batching providing a practical foundation for industrial language-model-as-a-service (LMaaS) systems.

---


### 188. [Mode-Avoiding Unlearning via Negative-Order Rényi Divergence](https://arxiv.org/abs/2612.37178)

**<font color=#1a73e8>作者：</font>** Efstratios Zaradoukas, Yuxiao Li, Davide Gabrielli 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent work on continual learning in Large Language Models (LLMs) shows that on-policy finetuning is implicitly biased toward the solution of minimal KL divergence from the base model, allowing reverse-KL-driven objectives to learn new knowledge while largely preserving prior capabilities. We argue that unlearning can be viewed as the inverse analogue of continual learning: rather than adding a mode while preserving the rest of the distribution, it must remove a specific forget mode while leaving the rest of the distribution untouched. Existing unlearning methods, however, typically rely on off-policy objectives that push the model toward an idealized unlearning target, leading to utility collapse. Since KL divergence is itself the $\alpha \to 1$ limit of the Rényi divergence family and minimizing any positive-order Rényi divergence only attracts a model toward a target distribution, we introduce MARU (Mode-Avoiding Rényi Unlearning), a method that uses the negative-order Rényi divergence as a natural mode-avoiding objective for unlearning. Unlike most existing methods, which regularize against a retain set, MARU is defined on the forget set alone and requires no retain data. Extensive experiments on the TOFU benchmark show that MARU leads in forgetting on the hardest forget split (10\%) at 1B scale, while delivering substantially better resistance to membership inference attacks than comparable distillation-based methods, though these gains transfer less cleanly on MUSE. These results suggest that reframing unlearning through divergence geometry, rather than heuristic gradient objectives, offers a principled and effective path toward safe, controllable and utility-preserving unlearning in LLMs.

---


### 189. [Hybrid AI Platform for Automated Grading of Handwritten Mathematical Solutions](https://arxiv.org/abs/2612.37190)

**<font color=#1a73e8>作者：</font>** Maxim Pugachev, Kristina Popova, Ilya Karsakov 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Automated grading of handwritten mathematical solutions remains a challenging task due to the complexity of recognizing and evaluating unstructured responses. This paper presents the development and validation of a hybrid AI platform that integrates image preprocessing, LLM-based criteria generation, and an AI grader capable of assigning partial scores without using reference solutions. Experimental evaluation on 192 solution-expert score pairs from 60 applicants demonstrates substantial agreement between AI and expert assessments (Q = 85.9%, $\kappa = 0.815$). A systematic underestimation bias (-9.9%) is identified and attributed to stricter adherence to criteria, which can be mitigated by calibrating grading rules in advance. The proposed system offers a viable path toward reducing routine grading workload while achieving consistency with expert judgments in this experimental setting.

---


### 190. [HI-OPD: Hindsight-Informed On-Policy Distillation for Long-Horizon LLM Agent](https://arxiv.org/abs/2612.37194)

**<font color=#1a73e8>作者：</font>** Yufei Chen, Yukun Zhao, Lingyong Yan 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> On long-horizon tasks, large language model (LLM) agents solve complex workflows across many turns, but high inference latency and cost motivate transferring this capability from large models to smaller models. On-policy distillation (OPD) performs well in this setting by feeding a student's context to a teacher for dense token-level supervision. OPD faces two limitations: (i) unconditional alignment with the teacher restricts exploration and copies redundant habits; and (ii) forward teacher distributions from the student's partial context can be inaccurate and propagate errors during on-policy training. To address both issues, we propose hindsight-informed on-policy distillation (HI-OPD), which pairs standard OPD supervision as an imitation term with calibrated turn-level hindsight credit from the teacher based on the complete trajectory and outcome as a progress term and balances them through a dynamic imitation weight. In the early stage of training, the imitation term dominates so the student improves by imitating the teacher; as the student grows stronger and samples effective actions more frequently, the imitation weight reduces imitation and the progress term takes the lead. Building on the more reliable supervision provided by the teacher from complete trajectory information, the dynamic imitation weight of HI-OPD improves the student's basic capability while preserving its own exploration space. Across Qwen3-0.6B, 1.7B, and 4B on ALFWorld, WebShop, and ScienceWorld, HI-OPD outperforms reinforcement learning (RL) and OPD baselines overall and surpasses the 30B teacher across all three benchmarks at 4B. Ablations and analyses further verify its effectiveness.

---


### 191. [What Transformer FFNs Never See: Theory, Diagnosis, and Lightweight Remediation](https://arxiv.org/abs/2612.37213)

**<font color=#1a73e8>作者：</font>** Tinghe Zhang, Yucheng Xiao, Alex Lamb  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In Transformer attention, distinct weight vectors can yield the same aggregated representation. When the value matrix has rank at most n-2, routes with different dominant source tokens collide on a positive-measure set, a condition met by over 97% of BERT-Base attention heads. The feed-forward layer then receives identical inputs and must produce identical outputs, which limits computation that depends on the attention source, including multi-hop reasoning, attribution, and retrieval. Depth, width, and data cannot compensate, because the routing weights are discarded before that layer. We call this structural loss routing non-identifiability. In BERT-Base it suppresses at least 107 routing dimensions, over 84% of the degrees of freedom, before any feed-forward computation. On the Routing Reconstruction Task, standard Transformers reach 31.4% source-identification accuracy and oracle routing statistics reach 94.6%. Route-Aware FFN appends four compact routing statistics to each feed-forward block at under 1.1% extra parameters and recovers over 75% of that oracle gain. At 110M scale it improves language modelling and translation, with multi-hop gains 6 times the single-hop gains. At 7B scale on Llama-2-7B and Mistral-7B, gains on MuSiQue, HotpotQA, and GSM8K exceed a parameter-matched rank-32 QLoRA baseline, while broader reasoning metrics move less, in line with routing sensitivity.

---


### 192. [CER: Generative Referring Expression Grounding as Compositional Evidence-Guided Ranking](https://arxiv.org/abs/2612.37216)

**<font color=#1a73e8>作者：</font>** Jiaqi Wu, Jianhua Liu, Kangqing Shen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Referring expression comprehension localizes the image region that jointly satisfies a natural-language description. Existing proposal-based visual grounding methods typically feed the complete expression together with all candidate regions into a vision-language model and compress each candidate into a single matching score. When the expression contains multiple interdependent conditions, however, these conditions compete within a single forward decision: the model may base its prediction on only a few salient cues without explicitly verifying the remaining conditions. We term this issue the condition competition bottleneck. We propose a Compositional Evidence-Guided Ranking (CER) framework for MLLM-based referring expression grounding. It builds a compact target-category shortlist, evaluates every candidate against each parsed condition, and aggregates the resulting evidence with a global gradient-boosted tree ranker. Across FineCops and two Cops-Ref splits, our framework with a smaller grounding backbone outperforms Qwen3.6-35B-A3B by 4.34-7.27 points. On Ref-Adv, it achieves higher accuracy than both Qwen3-VL-4B-Thinking and Qwen3-VL-8B-Thinking without relying on lengthy reasoning traces. These results show that structured candidate-level evidence enables more reliable compositional visual grounding than longer implicit reasoning.

---


### 193. [InfoGainVLA: Maximizing Visual Information Gain through Action Guided Multi-View Sparsification](https://arxiv.org/abs/2612.37219)

**<font color=#1a73e8>作者：</font>** Wei Yao, Jing Xia, Ziwei Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language-action (VLA) models have been widely adopted for robotic manipulation, yet processing large numbers of visual tokens incurs substantial computational overhead. Visual token pruning offers a promising approach to improving inference efficiency. \rev{Beyond reducing token count, efficient VLA inference requires maximizing information gain for action prediction under constrained visual token budgets.} In this paper, we introduce InfoGainVLA, an action guided multi-view sparsification framework that adaptively exploits visual information across camera views. With the VLA backbone frozen, a lightweight Action Guided Token Prioritizer (AGTP) with only 0.725M trainable parameters jointly prioritizes action relevant tokens across views to exploit complementary visual information under a shared budget. \rev{To effectively learn and exploit token information utility,} AGTP is trained through differentiable attention gating for soft-to-hard alignment and optimized with ground-truth priority to prioritize accurate action prediction while preserving complementary teacher guidance. On LIBERO, InfoGainVLA slightly outperforms the dense OpenVLA-OFT baseline with only 25\% of the original visual tokens. It maintains a 95.9\% average success rate at 87.5\% pruning while achieving a 1.89$\times$ inference speedup. InfoGainVLA further achieves the highest average success rates and inference speedups among the evaluated pruning methods on StarVLA-$\alpha$ and $\pi_{0.5}$. Real-world experiments on the Franka FR3 demonstrate a 1.87$\times$ inference speedup on NVIDIA Jetson Thor with comparable manipulation performance.

---


### 194. [Measuring and Improving Drawing Abilities in Vision-Language Models through the Lens of Human Cognition](https://arxiv.org/abs/2612.37223)

**<font color=#1a73e8>作者：</font>** Marco Cipriano, Hannah Gao, Idan Shenfeld 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Alongside language, drawing is a fundamental means by which humans communicate ideas and reason visually. Despite growing interest in giving AI systems this capability, what it means for a model to draw remains poorly defined. Existing methods focus on individual drawing tasks, leaving open whether AI systems can acquire general-purpose drawing abilities. Building on research in human cognition, we introduce a unified drawing task space organized along two dimensions: the source of visual content and the degree of transformation required. Mapping existing methods onto this space shows that drawing capabilities remain fragmented across specialized systems. We then introduce a benchmark of 8 tasks spanning different regions of the space and evaluate 20 open-weight and closed-source VLMs. Strong models perform well on symbolic tasks such as plotting functions but struggle to place strokes precisely relative to visual input. Reasoning improves coarse spatial decisions but not precise stroke placement. Finally, we construct synthetic training data guided by the task space. Fine-tuning on this data improves stroke placement, with gains transferring to unseen tasks while largely preserving general language performance. Code, data, and models will be released.

---


### 195. [vFedBench: An Auditable Manipulation-Resistant Leaderboard for Image-to-Video Models](https://arxiv.org/abs/2612.37224)

**<font color=#1a73e8>作者：</font>** Shashank Agnihotri, João Alves Ribeiro, Christian Nielsen-Garcia 等 33 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image-to-video generation is now a commercial product category, yet the leaderboards that rank these models remain easy to game and hard to interpret: public prompt suites leak into training data, and centralized human arenas can be cherry-picked or quietly steered. We introduce vFedBench, a federated, auditable image-to-video benchmark, in which independent institutions generate private test items from a shared seeded prompt template, collect blind pairwise votes alongside an eight-item failure checklist covering prompt following, consistency, stability, and physical plausibility, and commit to every scored item before public randomness selects a subset for audit. From 4,457 pairwise votes and 9,010 checklist ratings, we find that a single preference ranking hides what matters when choosing a model. The ranking tracks the average failure rate, but not general failures: all models fail a majority of rigid-body collisions (57%-94%), and collisions, clipping, and impossible body motion do not correlate with rank. The leader, minimax h3-max, fails to preserve the subject's appearance in 28% of clips, more than five times as often as gemini omni flash (5%), so a user in need of stable identities ought to choose a different model. Raters often disagree on individual checks, yet the ranking remains stable across random rater splits and across institutions. vFedBench thus turns a leaderboard into one that can be audited and that shows where human observers believe each model failed.

---


### 196. [Diagnosing Target Preservation for Reliable MLLM-Based Referring Video Object Segmentation](https://arxiv.org/abs/2612.37236)

**<font color=#1a73e8>作者：</font>** Jiyuan Xu, Jiahao Nie, Shuai Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Referring video object segmentation requires identifying a language-specified target and preserving its identity throughout a video. However, mean segmentation accuracy alone provides limited insight into system reliability and the sources of failure. In this work, we investigate target preservation in a multimodal large language model-based pipeline by tracing frame-level proposals, reference masks, and propagated predictions. We find that reference errors often originate before mask generation, even when the target is visible in the selected frame, and that propagation failures can persist despite ground-truth initialization. We propose a modular framework that separates video-level target identification, single-frame reference formation, and video propagation. Support-aware control returns no candidates when visual evidence is insufficient, while conditional recovery revisits these queries with additional observations. Experiments on MeViS demonstrate competitive segmentation accuracy and computational efficiency, while design comparisons reveal trade-offs among output coverage, mask quality, and target-absent recall, highlighting the need to evaluate reliability beyond mean accuracy. Our code is available at JasonStraka/ReliableRVOS.

---


### 197. [TAU: Fast Secure Transformer Inference Using Only Generic MPC Correlations](https://arxiv.org/abs/2612.37241)

**<font color=#1a73e8>作者：</font>** Guy Zyskind  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Transformers are central to modern AI, but secure inference over private inputs and proprietary models remains expensive. In arithmetic MPC, nonlinear layers are a major bottleneck. Existing approaches either use function secret sharing (FSS), which obtains low online latency from function-specific dealer keys, or plain secret sharing, which relies on generic MPC correlations but incurs higher nonlinear costs.
In this work, we present TAU, a secure transformer inference framework in plain secret sharing. At its core sits IntervalSelect, which compares one secret with $n$ public thresholds by reusing one set of small digit-by-digit lookup tables built using only generic, input-independent MPC correlations. From IntervalSelect, we construct a GeLU protocol that uses 17.98$\times$ less communication than the state of the art in plain secret sharing (SHAFT, NDSS 2025). It is also 6.05-6.50$\times$ faster, with 7 rounds instead of 19.
A second core contribution is RadixSoftmax, which improves on the same baseline's constant-round secure Softmax protocol. At length 128, it uses $51\%$ fewer rounds and 16.43$\times$ less communication while maintaining substantially higher accuracy as the logit range widens.
TAU achieves state-of-the-art performance for secure inference over complete transformers. On GPT-2 and BERT, it evaluates unmodified pretrained models while preserving their task accuracy. Compared with SHAFT, TAU reduces total latency by 2.90-4.02$\times$ on LAN and 2.51-3.58$\times$ on WAN, and communication by 2.31-4.33$\times$. With fixed model weights, this reduction grows to 8.77-10.53$\times$ per query. Compared with Sigma (PoPETs 2024), TAU is 4.45-9.88$\times$ faster and uses 5.60-14.35$\times$ less communication. On Gemma 4 E4B, a next-token query at length 64 with fixed weights takes 31.59 s on LAN and sends at most 3.01 GiB per party.

---


### 198. [Beyond i.i.d. Streams: Exploiting Label Persistence in Test-Time Adaptation of Vision-Language Models](https://arxiv.org/abs/2612.37250)

**<font color=#1a73e8>作者：</font>** Meghna P Ayyar, Jenny Benois-Pineau, Akka Zemmari  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Test-time adaptation (TTA) enables vision-language models such as CLIP to adapt to distribution shifts using unlabelled test images. Recent training-free adapters update their state after each image but are typically evaluated on i.i.d. streams, obtained by shuffling the test set. Test images need not arrive in a random order, and consecutive images can share a label, a property we call label persistence. To exploit this structure, we propose Persist, a lightweight Bayesian filter that models label persistence with a single scalar and operates on the posterior of a frozen VLM or online adapter. Persist estimates label persistence online and without labels from the frozen zero-shot predictions, so that changes in the adapter's state are not mistaken for persistence. We evaluate Persist with zero-shot CLIP and four adapters across natural-shift datasets and corruption benchmarks. It improves performance on persistent streams while keeping accuracy within $0.2$ points on the i.i.d. streams. Its advantage over full-transition filtering increases with the number of classes.

---


### 199. [When Does Blocking a Copy Repair Code in Masked Diffusion Language Models?](https://arxiv.org/abs/2612.37294)

**<font color=#1a73e8>作者：</font>** Chang Wu, Junfeng Wu, Hengrong Han 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A masked diffusion model can confidently restore its own bug after remasking. When does blocking that copy repair code, and when do local edits repay a shorter retry? Choosing positions before penalizing copies gives an exact switch threshold at commitment and tight bounds of $k+1$ parallel or $2^k$ sequential trajectories for $k$ sites ($2T$ when penalty coupling shifts one target's priority over $T$ rounds). The parallel bound yields a tuning-free, one-pass two-site fallback evaluated through extraction, public (Base), and augmented (Strict) tests on MBPP and HumanEval across LLaDA, Dream, and Dream-Coder (seven to eight billion parameters). At known sites, 203 of 204 Strict gains come from Strict-passing patches (15 problems), and margins separate problems rather than masks within a problem. At original widths, our 32-call fallback beats full retries by +3.24 pp on instruction models and +4.87 pp on Dream-Coder, with no clear shift when doubling steps. Under compact retries, non-diagnostic gains span 4 problems with zero reranking headroom, and confidence remasking helps Dream-Coder mainly on empty edit lists. Auditing learned remasking (RemeDi) shows copy inertia persists after training (0.10%-0.14% flip rates), pointing DLM repair toward breaking copy lock-in and expanding candidate coverage.

---


### 200. [LLMs as Trustors: Trustworthiness Evaluation and Task Delegation in Large Language Models](https://arxiv.org/abs/2612.37295)

**<font color=#1a73e8>作者：</font>** Filippo Cantucci, Rino Falcone  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM-based agents increasingly act as trustors in hybrid multi-agent systems, delegating tasks to humans and other agents. According to the socio-cognitive model of trust, task delegation should depend on the trustee's competence and willingness, which form its trustworthiness, and on the adequacy of the context, which can affect delegation although it is not a characteristic of the trustee. We present two studies examining whether LLMs rely on these components when evaluating a trustee and when delegating a task, and whether they are also influenced by sociability, a social feature unrelated to the task. In Study~1, five LLMs evaluated the trustworthiness of a human trustee in written scenarios describing its competence, its willingness and the adequacy of the context, some of which included irrelevant evidence. The models also reported the evidence they relied on, the dimension to which they assigned each piece (competence, willingness or context adequacy) and its weight in the evaluation. In Study~2, they chose which of two trustees, differing in competence, willingness and sociability, should carry out a task. Study~1 showed that competence, willingness and context increased trustworthiness, with interdependent effects, even with irrelevant evidence. The models selected and classified the relevant evidence almost without error, and the balance of its weights was associated with the judgment. Study~2 showed that, in delegation, competence prevailed over willingness, whereas sociability affected the choice only between otherwise equivalent trustees. These results are a further step towards predictable and auditable task delegation in LLM-based agents.

---


> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-261](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
