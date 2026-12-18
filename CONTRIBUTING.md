# Contributing

Thanks for helping. This repo holds the setup for Plotix's MCP server and an agent skill; the
server itself is run by Plotix and is not in this repo.

## What we take

- **Setup fixes.** A client changed its config format, or a setup line in the README no longer
  works. Say which client and version you tested with.
- **Setup for another client.** Add it to the README in the same shape as the others: one
  command or one config block, with `<your-key>` where the key goes.
- **Skill improvements.** Changes to `skills/plotix-architecture-diagram/SKILL.md` that make an
  agent draw better diagrams or waste fewer calls. Describe the repo you tried it on and what
  changed in the result.

## How

1. Open an issue first for anything bigger than a fix, so we can agree on it.
2. Keep pull requests to one change each.
3. Never put an agent key in an issue, a commit or a pull request. If you post one by mistake,
   revoke it in Plotix under Settings → Connections → Coding agent.

## Bugs in Plotix itself

Problems with the service, the tools or a diagram belong with Plotix, not here: write to
[hello@plotix.io](mailto:hello@plotix.io). Report security issues there too, privately, not in a
public issue.

By contributing you agree that your contribution is licensed under the [MIT License](LICENSE).
