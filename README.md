# one-odd-choice

**Makes your agent commit to one deliberate creative decision before it draws the usual thing.**

```bash
claude plugin marketplace add gok8lp/one-odd-choice && claude plugin install one-odd-choice@one-odd-choice
```

Then: "Use one-odd-choice. Make a page for my bicycle repair shop."

Built with AI coding agents (Claude Code, Codex, Gemini); designed, tested and used daily by me.

## Why

Ask an agent for something creative and you get the average of everything it has seen. Asking for "more creative" gets you decoration. What helps is a decision with a reason: one unexpected thing that does a job, and quiet around it.

## A real run

The same brief twice, Claude Code with the Sonnet model, one run each, nothing changed by hand. The brief: a one-page site for a bicycle repair shop, with opening hours, two prices, an address and a phone number ([full text](docs/example/brief.txt)).

| Without the skill | With the skill |
|---|---|
| ![A cream page with a green pill button, two rounded price cards and an opening hours table](docs/example/without.png) | ![A page like a workshop repair tag: a huge red 8 EUR above everything, black rules, one monospace font, a line that says whether the shop is open now](docs/example/with.png) |

What the agent handed over with the second page:

- **Direction:** a workshop repair tag. Someone with a flat tyre needs a blunt answer.
- **The odd choice:** a huge "8 EUR" comes before the shop name. Without it, the page no longer answers the first question of a person with a puncture.
- **Its own check found:** closed days shown as struck-through opening hours, a line that repeated the table, and that "Open now" uses the visitor's clock.

The first page is not bad. It is clear, and it would fit any shop. The second one is about this shop, and not everyone will like it. Both files: [without](docs/example/without.html), [with](docs/example/with.html). In this run the agent could not start a second agent, so it checked its own work, and it said so.

## How it works

1. Make it concrete: who sees it, where, and which real material exists. Nothing invented.
2. Three directions, each from a real thing outside software, each with its risk. Choose one, with a reason.
3. One odd choice that does a job. Test: remove it. If only decoration is lost, choose again.
4. Limits: number of colours, one type family, one material rule.
5. A fresh reader asks: could this belong to any other project?

It works for text, names, slides and posters too. The whole method is one file: [SKILL.md](skills/one-odd-choice/SKILL.md).

## What it does not do

- It does not check contrast, touch targets or broken controls. Use a user interface skill after it, for example [unslop-anything](https://github.com/erkamyaman/unslop-anything).
- It does not follow your brand by itself. Name your colours and fonts in the request, and they become the limits.

## Install

**Claude Code** (as a plugin):

```bash
claude plugin marketplace add gok8lp/one-odd-choice
claude plugin install one-odd-choice@one-odd-choice
```

**Any agent** (copy the folder):

```bash
git clone https://github.com/gok8lp/one-odd-choice
mkdir -p ~/.claude/skills && cp -r one-odd-choice/skills/one-odd-choice ~/.claude/skills/
```

| Agent | Folder for the copy |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.codex/skills/` |
| Gemini CLI | `~/.gemini/skills/` |
| Cursor | `~/.cursor/skills/` |

For one project only, use the same folder name inside the project. Folder names change between versions of these tools; if the skill does not show up, check your tool's documentation.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Related

- [agent-crew-skills](https://github.com/gok8lp/agent-crew-skills): five Turkish skills for running several agents as a team
- [ai-workspace-kit](https://github.com/gok8lp/ai-workspace-kit): a complete setup with memory, skills and hooks

## License

MIT

