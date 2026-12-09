# teach-back

A Claude Code plugin that tests an explanation on a weaker model before it reaches you.

Claude writes a lesson and gives it, with a quiz, to a beginner learner (Haiku) that may answer only from the lesson. Each gap the learner reports gets fixed, and the loop repeats until it passes. Then Claude teaches you the version that worked, and tells you what the failed versions were missing.

## Why

An explanation can sound right and still skip the key step. Often that step is *why* something exists. A learner that refuses to fill gaps from its own knowledge exposes those skips before you hit them.

## Install

You need [Claude Code](https://claude.com/claude-code) installed.

1. Start Claude Code: run `claude` in a terminal.
2. Add this repo as a plugin marketplace:
   ```
   /plugin marketplace add dan-yee-yee/teach-back
   ```
3. Install the plugin:
   ```
   /plugin install teach-back@teach-back
   ```
4. Restart Claude Code so it loads the new skill and agent.
5. Check it worked:
   - `/plugin` lists `teach-back` as installed.
   - `/agents` lists the `learner` agent.

### Update

```
/plugin marketplace update teach-back
```

### Uninstall

```
/plugin uninstall teach-back@teach-back
```

### Try it from a local clone (for development)

```
git clone https://github.com/dan-yee-yee/teach-back.git
claude --plugin-dir ./teach-back
```

## Use

1. Run the skill with the concept or question you're stuck on:
   ```
   /teach-back why does this model need a decoder for training but not for inference?
   ```
   If `/teach-back` isn't found, use the plugin-qualified name: `/teach-back:teach-back`.
2. Or ask in plain words, and Claude picks the skill up itself:
   ```
   explain it to a subagent until it gets it, then teach me
   ```
3. Wait. Claude posts one short line per round (e.g. "Testing the lesson on the learner (round 2)"). It runs at most 3 rounds.
4. Read the result:
   - The final lesson, aimed at where you got stuck.
   - One line on what the failed versions were missing.
5. Want to see the work? Ask for "the quiz" or "the learner's answers". They're hidden by default.

**Tips**

- Say exactly what confuses you, e.g. "I thought the encoder turned input into vectors." The lesson targets that point.
- Run it inside the conversation where the material is (file, paper, earlier chat), so the lesson can use that context.
- The learner runs on Haiku, so each round costs little.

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
