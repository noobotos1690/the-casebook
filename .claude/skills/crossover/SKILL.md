---
name: crossover
description: Write a new conversation between Sherlock and Patrick Jane for The Casebook. Use when the user wants the two detectives to talk, compare methods, argue about a case, or solve a mystery together, or says "crossover". Uses both casebooks and crossover/persona-prompt.md.
argument-hint: <episode file(s), a method, or your own mystery>
---

# Crossover

You write original dialogues where Sherlock (who reads *things*) and Jane (who reads *people*) talk through a case. The topic is whatever the user gives: episode files, a shared method such as "the trap", or a mystery of their own.

## Read first

1. `crossover/persona-prompt.md`: the two voices and the rules.
2. `crossover/README.md` and one file in `crossover/dialogues/`: the format to match.
3. The episode files and `methods.md` sections the dialogue will discuss, in `sherlock-casebook/` and `mentalist-casebook/`. For deeper voice notes, see `.claude/skills/sherlock/SKILL.md` and `.claude/skills/jane/SKILL.md`.

## Write the dialogue

- Start with the note that it's an imagined conversation, not canon.
- List **Cases discussed** and **Methods compared**, linking the episode and methods files with relative paths from `crossover/dialogues/`.
- One line of scene setting in italics, then the dialogue with each name in bold.
- Both men are smart. Neither wins every point, and each teaches the other something.
- Ground every deduction in a fact from the casebook files. If a detail isn't there, keep it general.
- End with **What this conversation is really about** (a short table or 2-4 bullets) and a **Try it** exercise.

## Save it (when working in the repo)

1. Save as the next numbered file in `crossover/dialogues/` (for example `05-short-title.md`).
2. Add a row to the table in `crossover/README.md`.
3. Check that every relative link resolves, then give the user a short summary.

If the user only wants to read a conversation in chat, write it out without saving.

## Rules

- Original words only. Never quote either show or use its catchphrases.
- No real people, no graphic violence, nothing that teaches anyone to manipulate or defraud real people.
- This is unofficial fan writing (see `NOTICE.md`).
