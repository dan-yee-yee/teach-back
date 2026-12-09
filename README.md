# teach-back

A Claude Code plugin that tests an explanation on a weaker model before it reaches you.

Claude writes a lesson and gives it, with a quiz, to a beginner learner (Haiku) that may answer only from the lesson. Each gap the learner reports gets fixed, and the loop repeats until it passes. Then Claude teaches you the version that worked, and tells you what the failed versions were missing.

## Why

An explanation can sound right and still skip the key step. Often that step is *why* something exists. A learner that refuses to fill gaps from its own knowledge exposes those skips before you hit them.

## Install

```
/plugin marketplace add dan-yee-yee/teach-back
/plugin install teach-back@teach-back
```

## Use

```
/teach-back why does this model need a decoder for training but not for inference?
```

Or just say "explain it to a subagent until it gets it, then teach me."

## What's inside

| Path | What it is |
|---|---|
| `skills/teach-back/SKILL.md` | The loop: answer key → lesson → test → grade → revise → teach |
| `agents/learner.md` | The learner: Haiku, answers only from the lesson, reports gaps |
| `.claude-plugin/plugin.json` | Plugin manifest |
| `.claude-plugin/marketplace.json` | Lets this repo be added as a marketplace |

## Example

```
you:     /teach-back why the brain model needs a decoder
round 1: learner: "Lesson doesn't say why the encoder's vectors can't be graded directly"
round 2: pass
you get: "You can only learn from something you can grade. The decoder turns
          vectors into guesses that can be checked; in real use nothing is graded,
          so it's thrown away."
         + "v1 never said why the vectors couldn't be graded on their own."
```

## License

MIT
