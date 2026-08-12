# eli100iq

[![skills.sh](https://skills.sh/b/TrystonPerry/eli100iq)](https://skills.sh/TrystonPerry/eli100iq)

An [Agent Skill](https://agentskills.io) that explains things the way a smart
adult actually wants them explained — not the training-wheels version
("ELI5"), not a jargon-dense academic wall of text. Plain language, no
unearned condescension, no unexplained jargon.

## Install

```bash
npx skills add TrystonPerry/eli100iq
```

## Use

In Claude Code, invoke it directly:

```
/eli100iq how does DNS actually resolve a domain name?
```

Or let it activate automatically when you ask Claude to explain, break down,
or demystify something.

## What it does

See [SKILL.md](./SKILL.md) for the full instruction set. In short:

- Leads with a one-sentence plain-language summary
- Defines any jargon it can't avoid, once, in place
- Uses analogies only when they map cleanly — never as a substitute for a
  direct explanation
- Matches explanation length to the actual complexity of the question
- Refuses to oversimplify into something misleading

## License

MIT
