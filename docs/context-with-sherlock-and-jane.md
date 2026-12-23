# Solving Claude Code context problems with Sherlock and Jane

A long Claude Code session slowly fills its context window. When it gets close to full, answers get slower and vaguer, and Claude Code starts compacting on its own at a moment you didn't choose. This guide shows how to use the two detectives from this repo to work out **what is filling the window** and **what to do about it**, with a worked example on a different project: a class routine app.

The idea in one line: **Sherlock diagnoses, Jane cleans up the habits, and the working session stays plain.**

> A conversation between two characters costs tokens too. Use the personas in a short, separate session (or a single question) to read the problem. Don't keep them talking inside the session that's doing the real work.

---

## 1. Read the evidence: `/context`

Run `/context` in the session that feels heavy. It shows how the window is split. Here is a typical picture from a long build session (rounded numbers, for illustration):

| Part | Tokens | What it is |
|---|---|---|
| Messages | ~200K | Everything said and every tool result so far |
| MCP tools (loaded) | ~22K | Tool definitions from connected servers that are in use |
| System tools | ~22K | Claude Code's built-in tools |
| MCP server instructions | ~14K | Each connected server's own instructions |
| System prompt | ~12K | Claude Code's base instructions |
| Skills | ~10K | Short descriptions of installed skills |
| Autocompact buffer | ~33K | Room kept free for automatic compaction |
| Free | ~53K | What's left |
| MCP tools (deferred) | ~870K | Tools that exist but are **not** loaded |

## 2. Sherlock reads it

Ask the `sherlock` skill something like:

```text
/sherlock Read my /context output like a crime scene. What is actually filling the window, what is a red herring, and what should I do first? Keep it short.
[paste your /context output]
```

What a good Sherlock read looks like:

- **The real weight is the messages.** Long tool outputs, file dumps and finished investigations stay in the conversation until you compact or start fresh.
- **The big deferred number is a red herring.** Deferred tools cost nothing until they are loaded. Don't panic about them.
- **But every connected server still pays rent.** Each one adds its instructions, and any tool you've used stays loaded.
- **Act at a clean break.** Finish the current step, then compact with a clear focus, or hand over to a fresh session.

## 3. Jane fixes the habits

Ask the `jane` skill:

```text
/jane What habits are making my sessions this heavy, and what's the simplest setup change for this project?
```

What a good Jane answer looks like:

- **One lean setup per project.** A class routine app doesn't need your design, video or finance connectors switched on.
- **Add a tool back only when you miss it.** If nothing breaks for a week, you didn't need it here.
- **Don't let the session become the memory.** Decisions belong in `CLAUDE.md` or a docs file, so a fresh session can pick them up.

## 4. The three prompts

These are plain prompts for the **working** session. No personas needed. They are written for the class routine example; change the bracketed parts for your project.

### Prompt 1: compact with a focus

Run this at a natural break, after a step is finished.

```text
/compact Keep: the current plan for [the class routine app], decisions I've approved (for example the timetable data format and the clash-detection rule), the list of files changed, any database migrations, failing tests with their error lines, and the very next step. Drop: raw tool output, full file contents, search results, and investigation that is already finished.
```

### Prompt 2: hand over to a fresh session

When compacting isn't enough, write a handover, then start a new session.

In the old session:

```text
Write a handover for a fresh session working on [the class routine app]. Five lines only: what's done, what's left, migrations run or pending, failing tests, and the next step. Then list the project rules from CLAUDE.md that the next session must follow. Save it to docs/HANDOVER.md and stop.
```

In the new session:

```text
Read CLAUDE.md and docs/HANDOVER.md first. Then give me a 5-line status (done, left, migrations, failing tests, next step) and restate the project rules. Stop and wait for my OK before changing anything.
```

### Prompt 3: make a lean setup for this project

Do this once per project, in a fresh session.

```text
Run /context and /mcp. List every MCP server, plugin and skill that is active here, with a rough token cost for each. Mark each one keep or off for [the class routine app] only. Then show me how to turn the "off" ones off for this project without removing them from my account. Wait for my OK. After I approve, apply it and show the /context numbers before and after.
```

Then open a new session in the same project and run `/context` again to check the savings held.

## 5. Worked example: a class routine app

Say you're building a class routine app (courses, rooms, teachers, a weekly timetable, clash warnings) and the session is at 80%.

1. **Diagnose (short, separate):** paste `/context` into `/sherlock`. He points out that messages are most of the weight because the session read the whole timetable CSV twice and ran the test suite with full output five times.
2. **Act (working session):** finish the current step (say, the room-clash check), then run Prompt 1. The plan, the timetable format decision and the failing test stay; the CSV dumps and old test logs go.
3. **Still heavy?** Run Prompt 2, start fresh, and continue from `docs/HANDOVER.md`.
4. **Fix the habit (once):** ask `/jane` what to change, then run Prompt 3. For a routine app you probably keep a code host connector and maybe a database tool, and switch off the rest for this project.
5. **Prevent it next time:** ask Claude Code to show only the failing tests, to read files in parts instead of whole, and to write decisions into `CLAUDE.md` as soon as you approve them.

## 6. Quick rules

- Check `/context` before it hurts, not after.
- Compact at a clean break, with a focus line. Don't wait for auto-compact.
- Deferred tools are free; connected servers and loaded tools are not.
- Keep decisions in files, not only in the chat.
- Use Sherlock and Jane to **think about** the session, not to **run** it.

---

*Part of [The Casebook](../README.md), an unofficial fan project. Claude Code commands and menus can change between versions; if a command here behaves differently, check `/help` in your version.*
