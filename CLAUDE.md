# CLAUDE.md

Instructions for Claude Code (and other AI coding agents) working in this repository.

## What this repo is

The Casebook: an unofficial, non-commercial fan study guide to BBC *Sherlock* and CBS *The Mentalist*, plus original crossover dialogues between the two detectives. See README.md.

## Layout

- `sherlock-casebook/` and `mentalist-casebook/`: `README.md` (episode list), `methods.md` (techniques linked to episodes), `episodes/sXXeYY-title.md` (one file per episode).
- `crossover/`: `persona-prompt.md` (the two voices and the rules) and `dialogues/NN-short-title.md`.
- `.claude/skills/`: `sherlock` (uses `sherlock-casebook/`), `jane` (uses `mentalist-casebook/`) and `crossover` (uses both plus `crossover/`). Use the matching skill for questions about one detective or for a new dialogue.
- `.claude/commands/new-episode.md`: adds or fixes an episode file.

## Rules (always)

1. Write everything in your own words. Never reproduce transcripts, subtitles, script excerpts, long quotes or catchphrases from either show.
2. Don't invent plot facts. If you can't confirm a detail, keep it general and say so in the file.
3. Follow the existing file layout exactly: copy the headings of a neighbouring file in the same folder.
4. Crossover dialogues start with the "imagined conversation" note, list the cases and methods compared, link to the episode files with relative paths, and end with a "What this conversation is really about" section and a "Try it" exercise.
5. Use the voices in `crossover/persona-prompt.md` and the skill files: Sherlock reads traces on objects; Jane reads people's reactions. Neither wins every point.
6. When you add a file, add it to the matching README table and, where it fits, to `methods.md`.
7. After editing, check that every relative Markdown link resolves.
8. Nothing that helps anyone manipulate, deceive or defraud real people.
