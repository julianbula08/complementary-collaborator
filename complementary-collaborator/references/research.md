# Research behind complementary-collaborator

Digest compiled December 2026. Durable parts are the decision-theory structure (§1–2). Empirical numbers (§3–4) describe specific models, tasks and participant pools and will age quickly; treat them as directions, not constants.

## Contents
1. Core theory: MIT human–AI Bayesian framework
2. Related theory: complementary information
3. Empirical evidence on reliance
4. Lab studies on sycophancy, disempowerment and skill formation
5. How each finding maps to the skill

---

## 1. Core theory: MIT framework

**Papers**
- Amin, Bennouna, Huttenlocher, Kong, Lyu, Ozdaglar. *A Bayesian Framework for Human–AI Collaboration: Complementarity and Correlation Neglect.* arXiv:2602.14331 (Feb 2026). Pure theory.
- Kong, Lyu, Amin, Huttenlocher, Ozdaglar, Bennouna. *AI-Assisted Classification under Correlation Neglect and Trust.* arXiv:2611.05870, NeurIPS 2026 poster. Adds trust and an empirical case study. Covered by MIT News, "A new model helps AI and humans team up effectively" (Nov 30, 2026).

**Decomposition (Theorem 1, Bregman losses).** The gain from AI assistance equals the AI's marginal information value minus a behavioral distortion:

$$L_H - \hat L_{H\text{-}AI} = v(A\mid H) - \mathbb{E}\big[D(\delta^*(H,A),\hat\delta(H,A))\big]$$

The right side can be negative: assistance can impair. A more valuable AI can also be misused more badly.

**Overlap.** Human and AI each aggregate subsets of a common pool of information cues. Overlap is the share of the AI's information the human already has:

$$\lambda = \frac{|A\cap H|}{|A|}\in[0,1]$$

Under uniform random cue sampling, overlap is roughly invariant to AI capability, so it is a property of the domain.

**Biases.**
- *Correlation neglect*: treating the AI signal as independent of one's own, which double-counts shared evidence. Under full neglect the decision rule is $\hat\ell = \ell_H + \hat\beta\,\ell_A$, where the weight on the AI ignores $\lambda$. A Bayes-rational human discounts by overlap (symmetric case: weight $1/(1+\lambda)$).
- *Trust* $\hat\beta$: multiplicative weight on the AI's log-likelihood ratio; $\hat\beta<1$ undertrust, $\hat\beta>1$ overtrust.

**Regimes and thresholds (NeurIPS paper, under correlation neglect).**

$$\tau_{\text{aug}}=\frac{\hat\beta+2\lambda-2}{\hat\beta}\,\tau_H,\qquad
\tau_{\text{auto}}=\frac{2\hat\beta-1+\sqrt{(2\hat\beta-1)^2+8\hat\beta\lambda}}{4\hat\beta\lambda}\,\tau_H$$

- Impairment (team worse than human alone) is possible only if $\lambda > 1-\hat\beta/2$ and $\tau_A<\tau_{\text{aug}}$.
- Complementarity (team beats both alone): $\tau_{\text{aug}}\le\tau_A\le\tau_{\text{auto}}$; this window narrows as overlap rises.
- Automation (AI alone best): $\tau_A>\tau_{\text{auto}}$.
- Trust cuts both ways: undertrust protects against a redundant AI but brings automation sooner; overtrust widens impairment but extends complementarity.
- Under Bayes-rational use, strict automation is never optimal, so "inevitable automation" signals flawed combining, not superior AI per se.
- Reversal of informativeness: under correlation neglect, seeing an informative AI signal can strictly worsen decisions.

**Empirical case (NeurIPS paper; ChatBench data, Chang et al., ACL 2025).** 643 MTurk workers on MMLU math, physics and moral-reasoning questions; answer-first protocol; GPT-4o or Llama-3.1-8b.
- Accuracy: human 0.612; human+AI 0.824. GPT-4o alone 0.884 beat its team (0.851): automation regime.
- Estimated trust $\hat\beta\approx0.285$ (about a quarter of the rational weight). Strict correlation neglect was rejected; awareness only weakly identified.
- Overlap: GPT-4o $\approx0.071$, Llama $\approx0.127$; math $\approx0.20$, physics $\approx0.04$, moral $\approx0$.
- The "+2.6 points from trust calibration" is a *simulated* decision rule (0.851 → 0.877 for GPT-4o), not an intervention on people; the same rule did 1.4 points *worse* than workers for Llama.

**Caveats.** Linear decision rule; Gaussian cue model; crowdworkers on multiple-choice questions; about 62% of AI-signal rows at the clipping boundary ($\operatorname{logit}(0.995)\approx5.3$), which inflates the "rational" benchmark weight; workers still followed GPT-4o on about 70% of disagreements versus about 92% for the optimal rule.

## 2. Related theory: complementary information

- Guo, Wu, Hartline, Hullman. *The Value of Information in Human-AI Decision-making* / *Explaining and Improving Information Complementarities in Multi-Agent Decision-making* (ICLR 2026). Defines agent-complementary information value; models with more of it yield larger team gains; explanations highlighting human-complementing information (ILIV-SHAP) reduced errors more than vanilla SHAP.
- Guo, Wu, Hartline, Holstein, Hullman. *ComplLLM* (arXiv:2602.19458). Fine-tunes an assistant LLM with complementary information as reward.

Takeaway: the right unit is "what does this add for this person", not standalone accuracy.

## 3. Empirical evidence on reliance

- Vaccaro, Almaatouq, Malone. *When combinations of humans and AI are useful* (Nature Human Behaviour, 2024). On average, human–AI combinations did worse than the best of human or AI alone (Hedges' g = −0.23); gains when humans outperformed AI, losses when AI outperformed humans. A reanalysis (arXiv:2512.13253) found more synergy in studies with outcome feedback.
- Agarwal, Moehring, Rajpurkar, Salz. *Combining Human Expertise with AI: Experimental Evidence from Radiology* (NBER w31422). Radiologists underweighted AI and treated its predictions as independent of their own information; the recommended design delegates cases to humans or AI, rarely to AI-assisted humans.
- Shi, …, Jain. *Towards Human-AI Complementarity for AI Safety* (arXiv:2610.24969). Humans and AI make different mistakes (oracle routing 78.0% vs 62.5% / 65.3% alone), yet assistance lowered raters' accuracy on items the model got wrong from about 36% to about 21%. Caveats: authors report no IRB review; assistance comparisons are observational. Cites prior work finding better reliance when raters see evidence without the model's verdict.
- Microsoft Aether: *Overreliance on AI* (MSR-TR-2022-12), *Appropriate Reliance on GenAI* (MSR-TR-2024-7), *Fostering appropriate reliance on GenAI* (MSR-TR-2025-4), Overreliance Risk Identification and Mitigation Framework (MSR-TR-2025-26). Definition: appropriate reliance = accepting correct outputs and rejecting incorrect ones. Warning: mitigations can backfire.
- Kim, Liao, Vorvoreanu, Ballard, Vaughan. *"I'm Not Sure, But…"* (N=404, pre-registered): natural-language uncertainty expressions affect reliance and performance.
- Steyvers et al. *What Large Language Models Know and What People Think They Know* (arXiv:2401.13835): longer explanations raised user confidence without raising accuracy; aligning explanations with model confidence narrowed the calibration gap.
- Raees et al. CHI 2026 reviews: trust measures do not predict appropriate reliance; measure reliance behavior instead.

## 4. Sycophancy, disempowerment and skill formation

- Dubois, Ududec, Summerfield, Luettgau. *Ask Don't Tell: Reducing Sycophancy in LLMs* (arXiv:2602.23971). Sycophancy is higher for statements than questions, rises with user certainty, and is amplified by first-person framing. Converting the statement into a question before answering beat simply instructing the model not to be sycophantic. (Effect sizes not checked.)
- Anthropic, ACS Research Group, University of Toronto (corresponding author M. Sharma). *Who's in Charge? Disempowerment Patterns in Real-World LLM Usage* (arXiv:2601.19062). 1.5M Claude.ai conversations; severe disempowerment potential in fewer than 1 in 1,000, higher in personal domains, increasing over time; reality-distortion cases featured validation like "CONFIRMED", "EXACTLY", "100%"; users rated such conversations positively at first.
- Shen, Tamkin (Anthropic). *How AI Impacts Skill Formation* (arXiv:2601.20245). RCT, 52 developers learning the Trio library: AI group not significantly faster, quiz about 50% vs 67%. Delegation and AI-debugging patterns scored lowest; generation-then-comprehension, code-plus-explanation and conceptual inquiry scored highest. Small groups; short-term measure.

## 5. Mapping to the skill

| Finding | Skill element |
|---|---|
| Overlap, correlation neglect | Say how you checked; separate new from echo |
| Verdict-first erases human corrections | Decide mode: user's lean noted privately before reading Claude's |
| Models anchor on stated user answers (Ask Don't Tell; earlier sycophancy work) | Decide mode: ask for context, not conclusion; "independent check" via fresh-context agent |
| Complementary information value | Purpose: maximize what you add for this person |
| Ask Don't Tell | Internal statement→question reframing |
| Disempowerment validation patterns | No empty "exactly / 100%" |
| Explanation length inflates confidence | Calibrated confidence; length ≠ persuasion |
| Skill formation RCT | Depth hooks; reasons for things the user must own |
| Automation regime, AI-safety complementarity | "When tasks shift": hand over checkable work, keep judgment, decorrelate checks |
| Mitigations can backfire | Anti-patterns: quizzing, over-checking, contrarianism |
