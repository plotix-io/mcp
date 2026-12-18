# Plotix MCP server

Architecture diagrams for coding agents. Connect Claude Code, Cursor, Codex, VS Code or any MCP
client to [Plotix](https://plotix.io/?ref=github), and your agent can draw, read and update your
system's architecture diagrams from your repo: component, deployment, sequence, state, flow,
pipeline, class and domain diagrams, plus C4 views.

This repo holds the setup for Plotix's remote MCP server and an agent skill that tells a coding
agent how to keep a repo's architecture diagram up to date. The server itself runs at
`https://plotix.io/mcp`; there is nothing to install or host.

- **Endpoint:** `https://plotix.io/mcp` (streamable HTTP)
- **Auth:** an agent key, sent as `Authorization: Bearer <key>`
- **Tools:** 34, from `list_designs` and `read_design` to `add_entity`, `apply_ops` and
  `report_files`. The full list with arguments is in
  [plotix.io/llms-full.txt](https://plotix.io/llms-full.txt).

## Get an agent key

1. Sign in at [plotix.io](https://plotix.io/?ref=github).
2. Open **Settings → Connections → Coding agent** and press **New key**.
3. Copy the key. It starts with `plxd_` and is shown once, together with the setup line for your
   agent.

A key can be read only (the agent sees only the tools that change nothing) and can expire. Keys
are stored hashed, so a lost key is regenerated, not recovered.

## Install

Replace `<your-key>` with your agent key.

### Claude Code

```sh
claude mcp add --transport http plotix https://plotix.io/mcp --header "Authorization: Bearer <your-key>"
```

### Cursor

Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "plotix": {
      "url": "https://plotix.io/mcp",
      "headers": { "Authorization": "Bearer <your-key>" }
    }
  }
}
```

### Codex

Add to `~/.codex/config.toml` (the CLI, the IDE extension and the app share it):

```toml
[mcp_servers.plotix]
url = "https://plotix.io/mcp"
http_headers = { Authorization = "Bearer <your-key>" }
```

### VS Code

```sh
code --add-mcp '{"name":"plotix","type":"http","url":"https://plotix.io/mcp","headers":{"Authorization":"Bearer <your-key>"}}'
```

Or, to be asked for the key instead of keeping it in a file, add to `.vscode/mcp.json`:

```json
{
  "inputs": [
    { "type": "promptString", "id": "plotix-key", "description": "Plotix agent key", "password": true }
  ],
  "servers": {
    "plotix": {
      "type": "http",
      "url": "https://plotix.io/mcp",
      "headers": { "Authorization": "Bearer ${input:plotix-key}" }
    }
  }
}
```

### Any other MCP client

```text
URL:       https://plotix.io/mcp
Header:    Authorization: Bearer <your-key>
Transport: streamable HTTP
```

Then ask your agent: *"Read this repo and draw its architecture in Plotix."* It answers with a
link to the design, which you can open and watch as it is drawn.

## The agent skill

[`skills/plotix-architecture-diagram/SKILL.md`](skills/plotix-architecture-diagram/SKILL.md)
tells a coding agent how to draw a repo's architecture diagram with these tools, anchor each box
to the code it describes, and update the diagram when the code changes. For Claude Code, copy the
folder into `.claude/skills/` in your project (or `~/.claude/skills/` for all projects):

```sh
mkdir -p .claude/skills && cp -r skills/plotix-architecture-diagram .claude/skills/
```

## Gallery

Diagrams of well-known open source projects, drawn from their code by Plotix's agent with the
same tools this server serves. Each opens its page on plotix.io, where every tab can be read,
played step by step and opened as a design of your own.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://plotix.io/gallery/supabase/supabase"><picture>
<source media="(prefers-color-scheme: dark)" srcset="https://plotix.io/gallery/supabase/supabase/self-hosted.dark.svg">
<img src="https://plotix.io/gallery/supabase/supabase/self-hosted.svg" alt="Supabase self-hosted services architecture diagram">
</picture></a>
<br><b><a href="https://plotix.io/gallery/supabase/supabase">Supabase</a></b>: the Docker services
of a self-hosted Supabase stack and how requests reach them.
</td>
<td width="50%" valign="top">
<a href="https://plotix.io/gallery/mastodon/mastodon"><picture>
<source media="(prefers-color-scheme: dark)" srcset="https://plotix.io/gallery/mastodon/mastodon/main.dark.svg">
<img src="https://plotix.io/gallery/mastodon/mastodon/main.svg" alt="Mastodon system overview architecture diagram">
</picture></a>
<br><b><a href="https://plotix.io/gallery/mastodon/mastodon">Mastodon</a></b>: the server
processes, the stores they share, and the outside systems they talk to.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://plotix.io/gallery/outline/outline"><picture>
<source media="(prefers-color-scheme: dark)" srcset="https://plotix.io/gallery/outline/outline/main.dark.svg">
<img src="https://plotix.io/gallery/outline/outline/main.svg" alt="Outline system structure architecture diagram">
</picture></a>
<br><b><a href="https://plotix.io/gallery/outline/outline">Outline</a></b>: the browser app,
server processes, data stores and outside services.
</td>
<td width="50%" valign="top">
<a href="https://plotix.io/gallery/calcom/cal-com"><picture>
<source media="(prefers-color-scheme: dark)" srcset="https://plotix.io/gallery/calcom/cal-com/main.dark.svg">
<img src="https://plotix.io/gallery/calcom/cal-com/main.svg" alt="Cal.com apps and packages architecture diagram">
</picture></a>
<br><b><a href="https://plotix.io/gallery/calcom/cal-com">Cal.com</a></b>: how the apps and
packages fit together and what each one calls.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://plotix.io/gallery/plausible/analytics"><picture>
<source media="(prefers-color-scheme: dark)" srcset="https://plotix.io/gallery/plausible/analytics/architecture.dark.svg">
<img src="https://plotix.io/gallery/plausible/analytics/architecture.svg" alt="Plausible Analytics architecture diagram">
</picture></a>
<br><b><a href="https://plotix.io/gallery/plausible/analytics">Plausible Analytics</a></b>: the
tracker, web app, ingest path, stores and background jobs.
</td>
<td width="50%" valign="top">
<a href="https://plotix.io/gallery/honojs/hono"><picture>
<source media="(prefers-color-scheme: dark)" srcset="https://plotix.io/gallery/honojs/hono/main.dark.svg">
<img src="https://plotix.io/gallery/honojs/hono/main.svg" alt="Hono architecture diagram">
</picture></a>
<br><b><a href="https://plotix.io/gallery/honojs/hono">Hono</a></b>: the core, routers,
built-in features and runtime adapters.
</td>
</tr>
</table>

More in the [gallery](https://plotix.io/gallery).

## Plans

Every plan can use the MCP server. Reads are free; each change an agent makes counts as one
write (`apply_ops` counts one per op).

| Plan | Agent keys | MCP writes a month |
| --- | --- | --- |
| Free | 1 per editor | 200 |
| Pro, $10/mo billed yearly ($12 monthly) | 3 | 5,000 |
| Team, $20/editor/mo billed yearly ($24 monthly) | 1 per editor, plus 2 bot keys | 20,000 |

`report_files` (drift against the repo's files) and `export_mermaid` need Pro or Team. See
[pricing](https://plotix.io/#pricing).

## Contributing

Corrections to the setup lines and improvements to the skill are welcome; see
[CONTRIBUTING.md](CONTRIBUTING.md). Questions about the service itself go to
[hello@plotix.io](mailto:hello@plotix.io).

## License

[MIT](LICENSE)
