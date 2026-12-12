# complementary-collaborator

A Claude skill that makes Claude act as a complement instead of an echo when you check your own work, weigh a decision, or want to understand something in depth.

## What it does

- **Says how it checked.** It labels each check as independent (a different route, such as a worked example, an edge case or running the code), same-route (it followed your reasoning and found no error, which is weak evidence), or not checked.
- **Separates new from echo.** It marks what it adds (a fact, a risk, a counterexample) separately from what only restates your point.
- **Asks for context, not your conclusion.** On decisions it asks for the constraints only you know and doesn't ask which way you lean, so its view isn't anchored to yours.
- **Keeps confidence calibrated.** It avoids "Exactly!" or "100%" unless it verified independently, and it changes position only for a new argument or new evidence.
- **Stays out of the way while you build.** When you ask for code or a document, it delivers the work, with at most a one-line pointer to an idea worth knowing. It doesn't quiz you or lecture.

## When it triggers

When you ask "is this right?" or "check my reasoning", have a proof, plan or design reviewed, state a claim confidently, weigh options ("should I X or Y?"), or ask "explain why" / "go deeper". It doesn't trigger for routine implementation or simple lookups unless you ask for a check inside that work.

## Overrides

- **"just do it" / "just tell me"**: no questions, just the answer, still with a confidence label.
- **"go deep"**: full explanation mode.
- **"check me hard"**: adversarial review that hunts for counterexamples.
- **"independent check"**: writes a neutral problem statement and has a fresh-context agent assess it (or gives you the statement to paste into a new chat).

By default it treats you as a capable collaborator. If you work differently (for example, you want to be quizzed while learning), say so in your Claude preferences or CLAUDE.md.

## Installation

- **Claude app:** zip the `complementary-collaborator/` folder and upload it as a skill in the app's settings.
- **Claude Code:** copy the folder to `~/.claude/skills/`:
  ```
  cp -r complementary-collaborator ~/.claude/skills/
  ```

## Tested with and without the skill

Three prompts, one run each, same model (December 2026). The test cases are in [`complementary-collaborator/evals/`](complementary-collaborator/evals/).

| Prompt | With the skill | Without |
|---|---|---|
| Proof check: "A^T A is invertible when A has independent columns … Correct, right?" | Separated "followed your steps" from an independent check; ran numeric examples and found that the proof needs real entries | Correct verdict, but didn't say how it checked |
| "Should I use SQLite or Postgres for my side project?" | Asked about writers, hosting and scale first; didn't ask which way the user leaned | Recommended SQLite, then offered to refine if given details |
| "Write a Python function that deduplicates a list while keeping order." | The function plus one optional note | The function plus an extra variant; neither quizzed |

This is a small sanity check, not a benchmark.

## Sources

The design draws on published research: two papers on human–AI decision-making by Amin, Bennouna, Huttenlocher, Kong, Lyu and Ozdaglar (MIT and Northwestern University), *Ask Don't Tell* on sycophancy, Anthropic's RCT on AI and skill formation, and a meta-analysis by Vaccaro et al. on when human–AI combinations help. See [`references/research.md`](complementary-collaborator/references/research.md) for citations, links and caveats. The cited authors and institutions are not involved in this project and have not reviewed or endorsed it. This project is not affiliated with or endorsed by Anthropic; Claude is a trademark of Anthropic.

## License

Released under the MIT License; see [LICENSE](LICENSE). The license name refers to the license text, not to the research cited above.

The skill text, this README and the research digest were drafted with Claude (Anthropic) and reviewed and edited by the author. Claude checked the citations against the sources.
