---
name: todo
description: Work items off todo.md, one at a time, with one commit per finished item. Use when asked to work on the todos, to do the next todo, or when handed a todo item by name.
allowed-tools: Read, Edit, Write, Grep, Glob, Bash, Agent
---

## The list

!`cat todo.md 2>/dev/null || echo "No todo.md at the repo root."`

`todo.md` at the repo root is the backlog. `[ ]` is open and `[x]` is done. Done items stay in the file as a record.

A list line with no checkbox (`- item`) is open too. Before the first item, add `[ ]` to every such line, so that each item can be ticked. Commit that change with the first item.

Arguments, if any, name which items to take (a number, a keyword, "all"). With no arguments, take the **topmost open item** and keep going down the list. If a later item is a prerequisite for an earlier one, do it first and say so in its commit body.

## One item = one subagent

Your context stays clean: you pick the items, dispatch them and report. The subagent reads the code and does the work.

For each item, start one fresh general-purpose subagent (not a fork, which inherits your context). Wait for it to finish before you start the next one, because all items share one working tree and `todo.md`. Its prompt contains:

- the item, word for word, and anything the user said about it
- if you moved the item forward as a prerequisite, that fact, for the commit body
- the instruction to read `${CLAUDE_SKILL_DIR}/SKILL.md` and do the steps under "One item = one commit" itself, for this item only
- the instruction to return only the commit hash and the three points under "Reporting". If the item needs a decision from the user, it undoes its own edits and returns the question instead.

When it returns a commit, check that the commit exists, the item is ticked and the working tree has no leftovers from the item. If not, send the same subagent back to finish.

## One item = one commit

The subagent does these steps in order:

1. **Read the item as a bug report, not a spec.** Most entries are one line of the user's shorthand. Find the actual code before deciding what the fix is: the symptom is usually a small piece of a shared code path.
2. **Locate it.** The project's CLAUDE.md maps the folders. Follow the change through every layer and platform it touches. Where two builds mirror each other, both change in the same commit.
3. **Implement.** Follow [develop-like-christian-grail](../develop-like-christian-grail/SKILL.md) and every constraint in CLAUDE.md that the change touches.
4. **Verify.** Run every headless check CLAUDE.md names. A new or changed behavior gets one test that fails without it.
5. **Changelog and docs**, as that skill says. A changed invariant, or a rule a future edit could break, goes into the matching section of CLAUDE.md. A bug fix that changes no rule needs none of them.
6. **Tick the item** in `todo.md`: `[ ]` → `[x]`. A follow-up the user should decide on becomes a new `[ ]` line.
7. **Commit everything for the item together:** code, tests, `todo.md`, the changelog and docs. Push when CLAUDE.md says to. If the push is rejected because the branch moved, rebase, run the checks again and push as a normal push.

## Reporting

After each subagent returns, tell the user in two or three lines:

- what the item turned out to be
- what changed
- **what to check by hand**: the device and browser checks you left to them

Then start the next subagent without asking. Stop only when the list is empty, when an item needs a decision only the user can make, or when you run out of room.
