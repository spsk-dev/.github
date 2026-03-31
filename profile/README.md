```
 ███████╗██████╗ ███████╗██╗  ██╗
 ██╔════╝██╔══██╗██╔════╝██║ ██╔╝
 ███████╗██████╔╝███████╗█████╔╝
 ╚════██║██╔═══╝ ╚════██║██╔═██╗
 ███████║██║     ███████║██║  ██╗
 ╚══════╝╚═╝     ╚══════╝╚═╝  ╚═╝
```

Polished AI agent skills for Claude Code.

| Plugin | What It Does | Install |
|--------|-------------|---------|
| [tasteful-design](https://github.com/spsk-dev/tasteful-design) | 7-specialist design review with HTML reports | `claude plugins install tasteful-design@spsk` |
| [consensus](https://github.com/spsk-dev/consensus) | 3-model conclusion validation with type-aware rubrics | `claude plugins install consensus@spsk` |
| [code-review](https://github.com/spsk-dev/code-review) | 7-agent PR review with confidence scoring | `claude plugins install code-review@spsk` |

**Quick start:**

```bash
claude plugins marketplace add spsk-dev/marketplace
claude plugins install tasteful-design@spsk
```

Every plugin produces self-contained HTML reports. No external dependencies. Works offline.
