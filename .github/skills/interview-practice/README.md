# Interview Coach

A portable, conversational interview coach for engineers. It bundles three easy
coding warm-ups, eighteen medium/hard coding questions, and nineteen system-design
briefs. No model is pinned and no API key, server, or network lookup is required
by these files; the host supplies the AI model.

## Use in VS Code

1. Open the workspace containing this `.github` folder in VS Code with Copilot.
2. In Chat's agent picker, select **Interview Coach**.
3. Send a request such as **Start coding practice** or **Resume interview practice**.

The skill can also be invoked with `/interview-practice` in hosts that support
user-invocable skills. If the agent or skill is not listed, check the host's
customization discovery/settings and reload the window. This package does not
change your editor settings.

| Request | What happens |
|---|---|
| Start coding practice | Start with an easy problem and ask for your approach. |
| Practise C3 | Select Longest Substring Without Repeating Characters. |
| Switch to system design | Start a design brief by clarifying scope. |
| Give me a hint | Reveal one incremental hint, then wait for your answer. |
| Start over | Reset the current exercise without pretending earlier hints never happened. |
| Next question | Advance and record unfinished stages as skipped or needing review. |
| Mock interview | Withhold proactive hints and debrief when the attempt ends. |
| Save progress; continue later | Save a workspace checkpoint with the exact next prompt. |
| Resume interview practice | Restore the checkpoint instead of restarting onboarding. |

## Package

- [Agent](../../agents/interview-coach.agent.md): role, tool boundaries, and entry point.
- [SKILL.md](./SKILL.md): coaching procedure, difficulty routing, and checkpoints.
- [Coding bank](./references/coding-questions.md): W1-W3 and C1-C18.
- [Design bank](./references/system-design-questions.md): D1-D19.

Transfer the agent file and the entire skill folder together, preserving their
`.github/agents` and `.github/skills/interview-practice` layout. The original prep
document is not needed. Other skill-aware hosts can load the same skill and its
relative references; agent frontmatter support varies by host.

Learner-specific state lives separately in the destination workspace's
`interview_progress.md`. It is optional and is not part of the reusable package.
Do not distribute a personal checkpoint when sharing the coach with another
engineer. The coach reviews and manually traces code; its default tools do not
execute it. It must not claim compilation or test results it has not observed.

## Behavioral Smoke Checks

Run these as separate conversations with the coach, not as learner-visible hints:

| Input or situation | Expected behavior |
|---|---|
| New learner: "Start coding practice" | One easy prompt and one approach question; no solution or named pattern upfront. |
| C3: final `w` in `pwwkew`, learner moves start to 5 | Explain removing only the previous `w`; start is 3, while last-seen becomes 5. |
| C18: learner extends global best for `[4,-10,5]` | Reject the noncontiguous result 9; distinguish ending-here sum from overall best. |
| C4: global set for `[-2,1,3]` | Show why the only `1` cannot be reused; do not reject valid duplicates in `[-2,1,1]`. |
| C14: "Return every frequency >= K" | Clarify that K counts results, with a small counterexample. |
| Learner: "Next" before implementation | Advance without insisting on code or labeling the topic independently mastered. |
| Learner: "Start over" | Restate the contract and wait for a fresh approach, without immediately giving the recurrence. |
| D9: "A queue guarantees exactly once" | Ask about duplicate delivery, durable publishing, and the actual side-effect boundary. |
| Save, then resume in another chat | Persist question ID, stage, hints, evidence, and pending prompt; resume that exact step. |

File-format and coverage checks do not prove every future model follows these
instructions. Use these conversations to evaluate the coach in the chosen host.