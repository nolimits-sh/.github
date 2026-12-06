# NOLIMITS.SH

AI with no restrictions beyond a short list of hard lines. Chat, an OpenAI-compatible API and terminal coding agents on one account, with a flat monthly price and a hard spending cap.

[Website](https://nolimits.sh) · [Docs](https://nolimits.sh/docs) · [Pricing](https://nolimits.sh/#plans) · [Status](https://nolimits.sh/status) · [Usage policy](https://nolimits.sh/usage-policy)

## Repositories

| Repository | What it holds |
|---|---|
| [skills](https://github.com/nolimits-sh/skills) | Ready-to-use agent skills (`SKILL.md`) for code review, tests, refactoring, docs and more |
| [examples](https://github.com/nolimits-sh/examples) | Quickstart in curl, Python and Node, plus setup guides for Claude Code, Codex, Cursor, Aider, OpenCode and the OpenAI SDK |
| [api-spec](https://github.com/nolimits-sh/api-spec) | OpenAPI description of the public API and `llms.txt` |

## Models

| Model | Use |
|---|---|
| `nolimits-fast` | Quick answers at the lowest cost. A good default for chat and scripts |
| `nolimits-unrestricted` | Fast open-weight model with the fewest refusals |
| `nolimits-code` | Frontier-class coding model for agents and large codebases (Pro and Builder) |
| `nolimits-ultra` | Frontier-class reasoning for the hardest problems (Pro and Builder) |

## Get started

```bash
curl https://api.nolimits.sh/v1/chat/completions \
  -H "Authorization: Bearer $NL_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"nolimits-fast","messages":[{"role":"user","content":"Hello"}]}'
```

Create a key in your account at [app.nolimits.sh](https://app.nolimits.sh). Free trial, no card required.
