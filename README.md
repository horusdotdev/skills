# skills

Agent skills by [horus.dev](https://horus.dev).

## Install

```sh
npx skills add horusdotdev/skills
```

Or with [Vite+](https://viteplus.dev):

```sh
vpx skills add horusdotdev/skills
```

Install a single skill:

```sh
npx skills add horusdotdev/skills --skill horus-mcp
```

### Antigravity

To load all global `~/.agents/skills` in Antigravity, add `~/.gemini/config/skills.json` using an **absolute path** (`~/` is not expanded):

```json
{
  "entries": [
    { "path": "/Users/<you>/.agents/skills" }
  ]
}
```

## Skills

- [`high-refresh-animations`](skills/high-refresh-animations/SKILL.md) helps build and measure smooth web animations and gestures using native scrolling, CSS timelines, and high-refresh rendering on iOS Safari.
- [`product-concepts`](skills/product-concepts/SKILL.md): explore and iterate on product concepts visually with mockups, interactive prototypes, and paced walkthrough videos.
- [`usability-review`](skills/usability-review/SKILL.md): audit an app against Nielsen's 10 Usability Heuristics with live captures, code inspection, a verified interactive HTML report, and optional PR follow-up.

### personal

- [`horus-mcp`](skills/personal/horus-mcp/SKILL.md): use the `horus` Code Mode MCP server first when looking for MCP tools.
