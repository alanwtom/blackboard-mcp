# blackboard-mcp — agent guide

The guide for every coding agent. `CLAUDE.md` only points here.

A local MCP connector that lets Claude read a Syracuse student's own Blackboard: what's due,
grades, announcements, and the files and links professors post. Students install it as a
one-click Claude Desktop extension. The README's "Development" section covers the tools, links,
configuration and platforms.

Alan's rules for every project (how to talk to him, commit format, long tasks) are in
`~/.claude/CLAUDE.md`. Claude Code loads them automatically; other agents should read that file
first.

## Checks

```bash
npm run typecheck
npm test             # fully mocked; also fails if dist/ is stale
npm run build        # after any change under src/
npm run bundle       # builds release/blackboard-mcp.mcpb for a release
```

`npm run setup` strips dev tools from `node_modules`; run `npm install` again before developing.

## Rules

- **Read-only, always.** It never submits, posts or changes anything in Blackboard. That's the
  promise on the README and the install screen, and every tool is marked read-only.
- **Admit gaps; don't engineer around them.** When a source can't be read (YouTube transcripts
  are Alan's example, 2026-09-24), the tool says so in the same chat and tells the student what
  to do instead. Report it through the shared `limitations` list, and add a permanent gap to the
  server instructions and the README's "What it can't see". Don't propose browser extensions or
  bot-detection workarounds; Alan declined that for YouTube. Students should never be misled by
  a partial answer that looks complete.
- **`dist/` is committed on purpose.** Students run it directly, and setup installs only runtime
  packages, which keeps their download small. Commit `dist/` in the same commit as the `src/`
  change it comes from.
- **Releases:** attach the bundle to a GitHub release under exactly the name
  `blackboard-mcp.mcpb`, or the README's "latest" download link breaks for students.
- Alan's own Blackboard sign-in lives in `~/.blackboard-mcp` (browser profile and
  `browser-state.json`). Reading those files is blocked in `.claude/settings.json`; they hold his
  login.
