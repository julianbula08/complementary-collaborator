# Research behind complementary-collaborator

Digest compiled December 2026. The theory (§1) is the durable part. The empirical numbers describe specific models, tasks and participant pools and will age quickly, so treat them as directions rather than constants.

## Contents
1. Human–AI decision theory (MIT)
2. Sycophancy: Ask Don't Tell
3. Skill formation RCT (Anthropic)
4. When human–AI combinations help: meta-analysis
5. How each finding maps to the skill

---

## 1. Human–AI decision theory (MIT)

- Amin, Bennouna, Huttenlocher, Kong, Lyu, Ozdaglar. *A Bayesian Framework for Human–AI Collaboration: Complementarity and Correlation Neglect.* arXiv:2602.14331 (Feb 2026). https://arxiv.org/abs/2602.14331
- Kong, Lyu, Amin, Huttenlocher, Ozdaglar, Bennouna. *AI-Assisted Classification under Correlation Neglect and Trust.* arXiv:2611.05870, NeurIPS 2026 poster. https://arxiv.org/abs/2611.05870

**Findings the skill uses.**
- The gain from AI assistance is the AI's marginal information value minus a behavioral distortion. The gain can be negative, so assistance can make decisions worse.
- *Overlap* $\lambda = |A\cap H|/|A|$ is the share of the AI's information the human already has. *Correlation neglect* means treating the AI's signal as independent of one's own, which double-counts shared evidence. A Bayes-rational human discounts the AI by overlap.
- Under correlation neglect, impairment (the team does worse than the human alone) requires high overlap, and the window where the team beats both human and AI alone narrows as overlap rises.
- Empirical case (second paper, using ChatBench data from Chang et al., ACL 2025): crowdworkers on MMLU questions with GPT-4o or Llama-3.1-8b. Human alone 0.612, human+AI 0.824; GPT-4o alone (0.884) beat its team (0.851). Estimated trust was about a quarter of the rational weight.

**Key caveat.** The first paper is pure theory. The second uses a linear decision rule and a Gaussian cue model, tests crowdworkers on multiple-choice questions, and its "+2.6 points from trust calibration" is a simulated decision rule rather than an intervention on people (the same rule did worse than workers for Llama).

## 2. Sycophancy: Ask Don't Tell

- Dubois, Ududec, Summerfield, Luettgau. *Ask Don't Tell: Reducing Sycophancy in LLMs.* arXiv:2602.23971. https://arxiv.org/abs/2602.23971

**Findings the skill uses.** Sycophancy is higher for statements than for questions, rises with the user's stated certainty, and is amplified by first-person framing. Rephrasing the statement as a question before answering reduced sycophancy more than instructing the model not to be sycophantic.

**Key caveat.** Effect sizes were not checked for this digest, and results are for the models and prompts tested.

## 3. Skill formation RCT (Anthropic)

- Shen, Tamkin. *How AI Impacts Skill Formation.* arXiv:2601.20245. https://arxiv.org/abs/2601.20245

**Findings the skill uses.** In an RCT with 52 developers learning the Trio library, the AI-assisted group was not significantly faster and scored lower on a follow-up quiz (about 50% vs 67%). Delegating and AI-driven debugging scored lowest; generating code and then working to understand it, asking for code plus explanation, and asking conceptual questions scored highest.

**Key caveat.** Small groups, one library, and a short-term measure of learning.

## 4. When human–AI combinations help: meta-analysis

- Vaccaro, Almaatouq, Malone. *When combinations of humans and AI are useful: A systematic review and meta-analysis.* Nature Human Behaviour (2024). https://doi.org/10.1038/s41562-024-02024-1

**Findings the skill uses.** On average, human–AI combinations did worse than the better of human or AI alone (Hedges' g = −0.23). Combinations tended to gain when the human alone outperformed the AI and to lose when the AI alone outperformed the human.

**Key caveat.** An average over heterogeneous studies, tasks and designs; many involve decision tasks rather than creation tasks. A later reanalysis (arXiv:2512.13253) found more synergy in studies that gave outcome feedback.

## 5. Mapping to the skill

| Finding | Skill element |
|---|---|
| Overlap and correlation neglect (MIT) | Say how you checked; separate new from echo; "independent check" via a fresh-context agent |
| Assistance can impair; complementarity depends on what the AI adds (MIT) | Purpose: maximize what you add for this person |
| AI alone beating the team in the empirical case (MIT); combinations lose where AI is stronger (Vaccaro et al.) | "When tasks shift": hand over checkable work, keep judgment calls with the user |
| Combinations gain where the human holds the advantage (Vaccaro et al.) | Decide mode: ask for the context only the user has |
| Sycophancy rises with stated certainty and first-person framing (Ask Don't Tell) | Internal statement→question reframing; don't ask for the user's lean |
| Delegation hurts learning; explanation and conceptual questions help (skill-formation RCT) | Depth hooks; give reasons for things the user must own; no quizzing while building |

Some skill elements rest on sources not included in this digest: the claims that showing a verdict first erases human corrections, that longer explanations raise confidence without raising accuracy, and the avoidance of empty validation like "exactly" or "100%".
