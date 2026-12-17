---
name: "op-spell"
description: "Turn a rage prompt, rant or rough dictated idea into a finished expert prompt. Use for \"op spell\", \"rage prompt\", \"translate this prompt\", \"reframe this\" or \"sharpen this\"."
---

# OP spell

Rough words in, one finished prompt out. The idea stays the user's; the vocabulary becomes an expert's.

This writes the prompt. It doesn't do the task. Stop at the handoff unless the user says to run it.

## 1. Hear it

Read past the heat. Typos, swearing, caps and repetition are signal: whatever gets repeated or shouted is what matters most, so rank the demands by it.

- Keep every concrete demand, number, reference and limit.
- Say the goal back in one plain sentence.
- If the words fit two different jobs, ask one question and wait. Otherwise take the likeliest reading and name it.

Use what is already in the chat or attached (files, images, links) before asking for anything.

## 2. Reframe: find the expert words

Find the terms a professional would use for what the user described. Work in whatever field the request belongs to: photography, image or motion prompting, web, code, games, writing, agents.

- Pick 5 to 12, ranked by how much each one changes the result.
- For each: the word, its meaning in one plain line, and which of the user's words it replaces.
- Look sideways. Take one to three from other fields that solved the same kind of problem, and say where the comparison stops working.
- Name anything important the user left out.

Point to a real example only after opening it. If you can't check one, leave it out.

Then rewrite the request with those words.

## 3. Sharpen: deeper, not bigger

Same scope, more depth. Work out four things and write them into the prompt:

- what the best person in this field would insist on that the user never mentioned
- the original material to work from, rather than someone's summary of it
- the methods and tools that person would reach for
- a check that can prove the result, so it doesn't rest on anyone's opinion

For a choice that a quick test can settle, tell the agent to try the options and recommend one. Leave choices of taste to the user.

Lock only what has to hold: the user's demands, the limits and the check. Leave the rest open, because an over-specified prompt takes away the room where the model does its best work.

## 4. Hand it back

1. **The prompt**, in one code block, ready to paste. Write it in the user's voice, direct and specific, with the deliverable last. Keep it as short as the job allows.
2. **New words**: the three to six terms that did the most work, one line each.
3. **Your call**: up to three taste choices left open. Skip this when there are none.

Tell the user to run it in a new chat, so the finished prompt starts clean without this conversation around it.

If the user comes back with a result, keep what worked, name what drifted, and change one thing per round.

## Credit

Method from the `reframe` and `sharpen` skills by Lauren Tan (@poteto), MIT licensed: https://github.com/cursor/plugins/tree/main/pstack/skills. Combined and reworded here.