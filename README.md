# Two Minds

An agent skill that brings an optimist and a pessimist into a decision you are still weighing.
You stay in the conversation: interrupt, talk to one of them, add evidence or call a witness.

- Both speakers share one session by default. Ask for independent first opinions to hear what each notices before seeing the other’s answer.
  If the host cannot start independent sessions, the agent says so and offers a labeled single-assistant role-play.
- Imagined witnesses are labeled as role-based inference and get no invented experience or credentials.
- The speakers hand the floor back to you after one issue.
- Ordinary requests for advice or pros and cons stay in the usual assistant voice.

## Install

The skill is the folder `skills/two-minds/`, in the `SKILL.md` skill format.

```bash
git clone https://github.com/korenl137/two-minds.git ~/src/two-minds
mkdir -p ~/.claude/skills ~/.agents/skills
ln -s ~/src/two-minds/skills/two-minds ~/.claude/skills/two-minds    # Claude Code
ln -s ~/src/two-minds/skills/two-minds ~/.agents/skills/two-minds    # Codex
```

## Use

Ask in your own language:

- "Bring in the optimist and the pessimist on whether I should run this book club weekly."
- "낙관이 비관이 불러봐."

The speakers answer in your language.

## Status and cost

Early draft.
It was tried by hand with Korean requests in temporary projects:

- Codex: calling the pair, calling it without a topic, and calling a witness.
- Claude Code: a witness called by the user, then one called by a speaker.

Other hosts have not been tried.
[Evaluation scenarios](skills/two-minds/evals/scenarios.json) list the expected behavior; they are checked by hand.

Running two extra agent sessions uses more of your model quota than a single answer.

## License and AI assistance

[MIT](LICENSE).
Developed with OpenAI Codex and Claude Code assistance.
