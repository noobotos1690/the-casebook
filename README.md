# The Casebook

**Two great TV detectives, every case broken down, and a conversation between them.**

The Casebook is a free study guide to how fictional detectives think. It takes two of the best-loved detective shows, BBC's *Sherlock* and CBS's *The Mentalist*, and breaks down every episode: what the detective noticed, how he reasoned from it, what got in his way and how he cracked the case. Each file ends with one technique you can practise in daily life.

Then it puts the two in the same room. In the [crossover](crossover/README.md), Sherlock (who reads *things*) and Patrick Jane (who reads *people*) argue, compare notes and learn from each other's cases, in original dialogues written for this project.

> Unofficial, non-commercial fan project. Not affiliated with or endorsed by the BBC, Hartswood Films, CBS, Warner Bros. or the Conan Doyle Estate. Everything is written in our own words: no transcripts, scripts or images. See [NOTICE.md](NOTICE.md).

## What's inside

| Folder | What it is | Size |
|---|---|---|
| [`sherlock-casebook/`](sherlock-casebook/README.md) | BBC *Sherlock* (2010-2017), every episode including the special | 13 episode files + methods guide |
| [`mentalist-casebook/`](mentalist-casebook/README.md) | CBS *The Mentalist* (2008-2015), all seven seasons | 151 episode files + methods guide |
| [`crossover/`](crossover/README.md) | Sherlock and Jane in conversation, comparing methods on real cases | 4 dialogues + an AI persona prompt |

```
the-casebook/
├── README.md              you are here
├── LICENSE                MIT
├── NOTICE.md              fan-project notice and terms of use
├── CONTRIBUTORS.md        who made this, including the AI contributor
├── CONTRIBUTING.md        how to add or fix content
├── CLAUDE.md              rules for Claude Code and other AI agents
├── .claude/commands/      /crossover and /new-episode slash commands
├── sherlock-casebook/
│   ├── README.md          episode list and how to use it
│   ├── methods.md         15 recurring techniques, linked to episodes
│   └── episodes/          one file per episode
├── mentalist-casebook/
│   ├── README.md          episode list by season, Red John reading order
│   ├── methods.md         13 recurring techniques, linked to episodes
│   └── episodes/          one file per episode
└── crossover/
    ├── README.md          the dialogues and a side-by-side table
    ├── persona-prompt.md  paste into any AI to run the two detectives
    └── dialogues/         four original conversations
```

## How it works

**1. Every episode file follows the same layout.** A fact box (air date, writer, director), the case in one paragraph, then numbered deductions. Each deduction is split into *what he saw*, the *reasoning chain* and the *result*, so you can see the thinking and not only the answer. Then the obstacles, the turning point, and one exercise.

**2. Each casebook has a methods guide.** [Sherlock's methods](sherlock-casebook/methods.md) and [Jane's methods](mentalist-casebook/methods.md) group the recurring techniques (cold reading, elimination, the mind palace, the trap, spotting the wrong detail…) and link each one to every episode where it shows up. Both end with a list of the detective's **mistakes**, because knowing where a method fails is part of learning it.

**3. The crossover makes the two methods talk.** Sherlock reasons from traces on objects; Jane reasons from how people react. Each dialogue picks a pair of cases, lets the two detectives compare how they'd handle them, and ends with a short summary and an exercise.

**4. The persona prompt lets you continue the conversation.** Paste [persona-prompt.md](crossover/persona-prompt.md) into any AI assistant, give it a case (an episode file from here, or your own mystery), and it writes a new conversation between the two, in original words.

## Use it with Claude Code

This repo is set up so [Claude Code](https://claude.com/claude-code), Anthropic's coding agent, can read it, run the crossover and extend the casebooks for you.

- [`CLAUDE.md`](CLAUDE.md) tells Claude Code the house rules: own words only, no invented plot facts, the file layouts and the two detectives' voices.
- [`.claude/commands/`](.claude/commands) holds two ready-made slash commands.

**1. Get the repo and open Claude Code in it**

```bash
git clone https://github.com/noobotos1690/the-casebook.git
cd the-casebook
claude
```

**2. Have Sherlock and Jane talk about any case**

```text
/crossover sherlock-casebook/episodes/s02e02-the-hounds-of-baskerville.md and mentalist-casebook/episodes/s01e18-russet-potatoes.md
```

Claude Code reads the persona prompt and both episode files, writes a new numbered dialogue in `crossover/dialogues/`, and adds it to the crossover table. You can also give it a method ("the trap") or your own mystery ("someone keeps eating my lunch at work").

**3. Add or fix an episode**

```text
/new-episode mentalist s01e19 A Dozen Red Roses
```

It copies the layout of the neighbouring files, checks the plot against public sources, and updates the README table and the methods guide.

**4. Just ask**

You can talk to it in plain words too, for example *"Compare how Sherlock and Jane use memory techniques, with episode links"* or *"Make a Bangla version of the Sherlock methods guide"*. Review the changes, then commit and open a pull request.

No Claude Code? Paste [`crossover/persona-prompt.md`](crossover/persona-prompt.md) into any AI chat instead.

## How to use it

1. **Watch first, read after.** Watch an episode, pause before the reveal, say your guess out loud, then read the file and compare.
2. **Separate seeing from concluding.** For anything you notice, write: *I see…* → *which suggests…* → *so I'll check…*
3. **One method a week.** Pick a technique from a methods guide and do its exercise every day for a week.
4. **Read the crossover** when you want to see the two styles side by side.
5. **Use it ethically.** Reading people is for understanding them, not manipulating them.

## Made with AI, openly

This project was written by **Ashfaq Ahmed Abir** ([Resting Desires](CONTRIBUTORS.md)) with **Claude, an AI assistant made by Anthropic**, as a credited contributor. The AI helped research and draft; the author directed and reviewed. Plot facts were checked against public episode lists and recaps, and where a detail couldn't be confirmed, the file says so instead of guessing. Found a mistake? Open an issue.

## Contributing

Fixes, missing details, new crossover dialogues and translations are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first: the main rule is *your own words only*, never transcripts or script excerpts.

## License

The original text, analysis, dialogues and prompts in this repository are released under the [MIT License](LICENSE). That license covers this project's own writing only. It gives no rights in the shows, characters or trademarks discussed, which belong to their owners. See [NOTICE.md](NOTICE.md) for the full notice and terms of use.
