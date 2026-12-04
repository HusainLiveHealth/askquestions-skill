---
name: askquestions
description: Put every open decision to the user as clickable multiple-choice questions (the AskUserQuestion tool), never as a numbered list of "decisions I need from you" in prose. Use whenever a proposal, design, plan or review ends with choices only the user can make, or when the user types /askquestions.
argument-hint: "[optional: what the decisions are about]"
---

# Ask decisions as questions

Decisions the user must make go to them as **questions they can click**, not as a list at the
end of a long message that they have to answer by typing.

## When

- Any time a reply would otherwise end with open decisions that are genuinely the user's to make
  (priority, scope, naming, people, money, anything customers will see, taste).
- When the user types `/askquestions`: collect every open decision from the conversation so far
  (or about the topic in the argument) and ask them now.

Not for things you can settle yourself from the code, the data or an obvious default. Decide
those, say what you chose in one line, and move on. Never ask "should I proceed?" or "is the
plan OK?".

## How

1. **Context first, in the message.** Put what the user needs to choose well (the proposal, the
   tree, the trade-off) in normal text above the questions. Keep the questions short.
2. **Call `AskUserQuestion`.** Up to 4 questions per call. With more, ask the ones that block
   the most work first, then the rest in a second call after the answers.
3. **Each question:**
   - `question`: one plain sentence ending in "?" that names the thing being decided. It must
     stand on its own; the user may see only the dialog.
   - `header`: 12 characters or fewer ("Depth", "Owner", "Stages").
   - 2–4 `options`. Put your recommendation **first**, with " (Recommended)" on its label.
   - Each option's `description`: what happens if they pick it, including the cost. One or two
     sentences.
   - Use `preview` when options are easier to compare visually (a tree, a layout, a data shape,
     a snippet). Keep previews short.
   - `multiSelect: true` only when the choices genuinely combine.
   - Don't add an "Other" option. The tool always offers one.
4. **Plain language.** Short sentences, no jargon.
5. **After the answers:** restate the choices in one or two lines, then act on them. If an answer
   was "Other" with free text, follow the text. If it raises a new decision, ask it the same way.

## Example

A project-tree design with four open decisions (keep a customer label? how deep? owner
required? is the tree right?). All four go in one `AskUserQuestion` call. The draft tree sits in
the message text, and the last question offers "Looks right (Recommended)" vs "I'll edit it",
with the tree as a preview.
