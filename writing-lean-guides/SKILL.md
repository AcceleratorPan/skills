---
name: writing-lean-guides
description: Writes and edits guide documents that Claude reads as instructions, keeping them short and high-signal per Anthropic's guidance on prompt and context length. Use whenever creating, editing, extending, reviewing or trimming CLAUDE.md, .claude/rules files, SKILL.md and other skill files, subagent definitions in .claude/agents, slash commands, output styles, system prompts for Claude, hook-injected context, or plugin protocol files such as ORCHESTRATOR.md, even when the change is only a rule or two. Not for files read by Codex or agy/Gemini (AGENTS.md, GEMINI.md, Codex or agy briefs), auto-memory notes, or documents for human readers such as README or CHANGELOG.
---

# Writing lean guides

A guide is read in full every time it loads, so length costs twice: context in every session, and adherence, because a rule that matters gets lost among ones that don't. Aim for the smallest set of high-signal lines that produces the behavior. Minimal is not the same as terse: cut what doesn't change behavior, not the words that make a rule unambiguous.

## What earns a line

Test each line: would Claude act differently without it? If not, cut it. Claude already knows general engineering, writing and research practice, so cut:
- generic advice ("write clean code", "be thorough", "test your changes")
- what Claude can find in the repo and would look up anyway
- preambles, restatements, closing summaries and motivational text
- rules for situations that cannot arise

Keep:
- project facts: commands, paths, conventions, and decisions with their reasons
- non-obvious gotchas, and corrections of mistakes Claude has made before
- the user's hard constraints and red lines, unweakened
- numbers and thresholds, which replace paragraphs of judgment

## Phrasing

- Write plain imperatives that say what to do: "Use X when Y" rather than "Don't do Z".
- Add the reason in a clause when a rule isn't self-evident. A reason lets Claude handle cases the rule doesn't list, so one reasoned rule can replace several narrow ones.
- Keep the tone calm. Current models follow plain instructions and over-apply ones marked CRITICAL, MUST or IMPORTANT. A rule that keeps getting missed points to a file that is too long, or to a rule that belongs in a hook.
- Pitch rules at the right altitude: concrete enough to act on, general enough to transfer. Give heuristics for judgment calls, and exact steps only for fragile sequences.
- Use one term per concept throughout.
- Prefer one canonical example to a list of edge cases, and add examples only where format or style matters.
- Leave out change history and claims that will go stale.

## Structure and loading

- Always-loaded text (CLAUDE.md, rules without `paths`, system prompts, hook-injected context) costs every session, so keep it shortest. Anthropic's target for a CLAUDE.md is under 200 lines.
- Move what only some tasks need out of always-loaded files: into a skill, a path-scoped rule (`paths:` in `.claude/rules/*.md`), or a subdirectory CLAUDE.md. `@imports` organize a file but don't reduce what loads.
- Keep a SKILL.md body under 500 lines. Put detail in reference files one level deep, each linked with a note on when to read it.
- A skill's or subagent's `description` decides when it is used. Write it in the third person, say what it does and when to use it, include the terms a matching request would contain, and stay under 1,024 characters.
- Use short headed sections with bullets, nested at most two levels.

## Creating or editing

1. Before writing, list the behaviors the guide must produce, and write one line per behavior.
2. When adding to an existing guide, fold a new rule into the bullet or section it belongs to, and add a section only for a new topic. If the guide already covers the rule, tighten that line instead of adding another.
3. Leave unrelated text alone unless asked to trim. When trimming, keep every hard constraint, number and user requirement.
4. Reread as a fresh Claude with no context: every line should have one reading, and its terms should match the rest of the file.
5. Report the word count before and after (`wc -w`).

## Out of scope

Files read by Codex or agy/Gemini (AGENTS.md, GEMINI.md, their briefs and prompts), auto-memory notes, and documents for human readers follow their own conventions.
