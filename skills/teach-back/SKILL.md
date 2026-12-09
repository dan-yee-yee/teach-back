---
name: teach-back
description: Teach a concept by first testing the lesson on a weaker learner model until it passes a quiz, then teaching the user the version that worked. Use when the user runs /teach-back, or says "explain to a subagent until it gets it", "test the explanation on a dumber model first", or similar.
argument-hint: <concept or question>
---

# Teach-back

Goal: the user gets an explanation that has already been proven to work on a learner who knew nothing.

## Inputs

- **Concept:** the argument, or the question the user is stuck on.
- **Context:** anything already in the conversation (files, papers, earlier confusion). Note exactly where the user got lost; the lesson must fix that point.

## Loop

1. **Answer key.** Write 4–6 quiz questions and their correct answers. Keep them to yourself. Cover:
   - What it is.
   - Why it exists (the problem it solves). This is the one lessons most often miss.
   - How it relates to the neighbouring parts.
   - When it is *not* used.
   - One "apply it" question in a new situation.
   - The user's own confusion, as a question.
2. **Lesson v1.** Write a short lesson (max ~15 lines). Plain words. One analogy at most. No jargon without a one-line definition.
3. **Test.** Spawn the `teach-back:learner` agent (fall back to `learner` if that name is not found). Send only the lesson and the quiz, never the answer key. Spawn a **fresh** learner every round, so it cannot remember earlier lessons.
4. **Grade.** Pass only if both are true:
   - Every answer matches the answer key in substance.
   - No "Lesson doesn't say", no "Guess:", and "Still unclear" is "Nothing".
5. **Revise.** On fail, list each gap, rewrite the lesson to close it (use the learner's "Sentence I'd change" when it is right), and go back to step 3. Keep the quiz the same.
6. **Stop.** Max 3 rounds. If round 3 still fails, teach the best version and say which gap is still open.

Tell the user one short line while it runs, e.g. "Testing the lesson on the learner (round 2)."

## Teach the user

On pass, reply with:

1. The final lesson, tightened, aimed at the user's exact confusion.
2. One line: what the earlier versions were missing, e.g. "v1 never said *why* the decoder is needed." This shows the user the hard part.

Follow the user's own formatting preferences (memory, CLAUDE.md, other skills) if they have any. Do not show the quiz, the transcripts, or the round-by-round grading unless asked.
