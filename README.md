# There's a Tool for That

I got tired of telling agents to look for existing tools before every task, so I made this skill.

`find-tools` has your agent check for existing tools, libraries, services and AI skills before it builds something itself, and keeps it from giving up after one search.

## Install

Claude Code (one line at a time):

```text
/plugin marketplace add kwonzweig/there-is-a-tool-for-that
/plugin install find-tools@there-is-a-tool-for-that
```

Codex:

```bash
codex plugin marketplace add kwonzweig/there-is-a-tool-for-that
codex plugin add find-tools@there-is-a-tool-for-that
```

Other agents, with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add kwonzweig/there-is-a-tool-for-that
```

## What the agent does

1. Checks what you already have and keeps searching when you ask for alternatives.
2. For adoption or replacement decisions, reads practitioner comparisons and real usage accounts to understand recurring approaches and widely used options.
3. Weighs adoption and independent experience alongside the actual docs, code or `SKILL.md`, using the same standard for established and niche tools.
4. Ranks options by your criteria. GitHub stars can break a tie between equally suitable repositories.
5. Explains how that evidence affected the shortlist and choice, including what it couldn't verify.

It uses [sources suited to the kind of tool](skills/find-tools/references/known-sources.md) and searches beyond them. For AI skills it also follows the discovery procedure in Vercel's [find-skills](https://github.com/vercel-labs/skills/tree/main/skills/find-skills) when available.

The full instructions are in [SKILL.md](skills/find-tools/SKILL.md).

## License

MIT
