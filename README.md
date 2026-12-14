# groo-dev/skills

Agent skills for scaffolding and automating development workflows.

Works with any agent that supports the [open agent skills](https://agentskills.io) standard — Claude Code, Cursor, GitHub Copilot, Gemini CLI, Codex, and [40+ others](https://skills.sh).

## Installation

```bash
npx skills add groo-dev/skills
```

### Claude Code marketplace

This repo is also the `groo-dev` Claude Code plugin marketplace. It lists our own skills and pinned third-party plugins.

```
/plugin marketplace add groo-dev/skills
/plugin install groo@groo-dev
/plugin install ponytail@groo-dev
/plugin install archify@groo-dev
/plugin install security-audit@groo-dev
```

| Plugin | Contents | Upstream |
|--------|----------|----------|
| `groo` | `launchpad`, `feedback-sdk` | this repo |
| `ponytail` | 7 skills + 3 hooks (need `node` on PATH) | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `archify` | `archify`, `archify-pr` (need Node 18+) | [tt-a1i/archify](https://github.com/tt-a1i/archify) |
| `security-audit` | `security-audit` (needs Node) | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) |

#### Updating a third-party plugin

Third-party plugins are pinned to a commit `sha` in `.claude-plugin/marketplace.json`. To update one:

1. Review the upstream changes since the pinned commit, especially hooks and scripts.
2. Change the `sha` in a pull request.
3. Run `claude plugin validate .` before merging.

## Skills

### `/launchpad`

Scaffold flat multi-project repos with Cloudflare infrastructure. No monorepo tooling, no shared packages — each project gets its own dependencies.

| Project | Stack |
|---------|-------|
| **Web** | Vite + React + TanStack Router/Query + axios + date-fns + Tailwind |
| **API** | Hono + Drizzle on Cloudflare Workers with D1 |
| **Workers** | Minimal CF Workers for email, queues, cron |
| **iOS** | SwiftUI |
| **Android** | Kotlin |

Cloudflare resources are auto-named with the project prefix.

## Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

## License

MIT
