---
name: plotix-architecture-diagram
description: Draws or updates this repo's architecture diagram in Plotix through the Plotix MCP server (tools such as list_designs, read_design, apply_ops). Use when asked to draw, diagram, map or explain the architecture of the codebase, to update the diagram after code changes, or to check whether the diagram still matches the code.
---

# Draw and update the repo's architecture diagram with Plotix

Plotix keeps architecture diagrams as designs: tabs of typed boxes and labelled lines that a
person can open, edit and review at `https://plotix.io/d/<design id>`. You draw them through the
Plotix MCP server. Every box should point at the code it describes, so the diagram can be checked
against the repo later.

## Before you start

- Check that the Plotix tools are available (`list_designs`, `read_design`, `apply_ops`). If they
  are not, stop and tell the person to connect the server: make an agent key in Plotix under
  Settings → Connections → Coding agent, then add `https://plotix.io/mcp` with the header
  `Authorization: Bearer <key>` to this agent's MCP settings.
- A tool that fails with a read-only key error means the key cannot change designs. Tell the
  person; do not retry.

## 1. Find the design

1. Look in the README and `docs/` for a Plotix link (`https://plotix.io/d/dsn_...`). The part
   after `/d/` is the design id.
2. Otherwise call `list_designs` and pick the design whose title names this repo.
3. If there is none, call `create_design` with the repo's name as the title. Give the person the
   link it returns so they can watch it being drawn.
4. Call `read_design` before your first edit, and again whenever the person may have changed the
   design since. Follow its `preferences` and `tabPreferences` (detail, diagram types, tech tags,
   label language, instructions) unless the person asks otherwise.

## 2. Read the code first

Read what decides the shape of the system before drawing: the entry points, route and handler
files, the workspace or package manifests, configs (Docker Compose, Procfile, Terraform,
Kubernetes), database schemas and migrations, and the clients for outside services. Note the path
of each part you will draw. Do not draw from file names alone.

## 3. Draw

- **One question per tab.** Pick the tab kind by the question it answers: `component` (what talks
  to what), `deployment` (where it runs), `sequence` (in what order), `state` (states and
  transitions), `flow` (what happens when), `pipeline` (how data moves), `class` (code
  structure), `domain` (what the data is). Start with one `component` tab for the whole system;
  add others only when asked or when one flow needs explaining.
- **Keep a tab readable.** About 20 boxes at most. Split a crowded tab into an overview and
  detail tabs rather than shrinking the labels.
- **Use real elements.** `add_entity` needs an `element` the tab's kind admits (services as
  `component`, databases as `datastore`, queues as `queue`, outside services as
  `external-system`, people as `actor`). Call `list_catalog` when unsure; if nothing fits, the
  error lists the catalog.
- **Anchor every box.** Set `anchors` to the repo paths the part lives at, relative to the repo
  root, optionally with a symbol (`src/server/routes.ts#createRouter`). Only paths you have read.
- **Label the lines.** Use the kind that says what happens (`calls`, `emits`, `reads`, `writes`,
  `dependency`). `calls` and `emits` need a label: the endpoint, method or event name.
- **Batch the edits.** Send one `apply_ops` call with `add_tab`, then the `add_entity` ops, then
  the `add_relation` ops, then any `add_annotation` ops. Later ops see earlier ones. If some ops
  are refused, the reply lists them by index: fix and resend only those.
- **Lay out once.** Call `format_tab` once per tab when it is finished, not after every box.
- **Notes, not boxes, for open points.** Pin questions, constraints and decisions with
  `add_annotation` on the box, line or tab they are about.
- Optionally, `write_story` walks a reader through one request step by step on a tab.

## 4. Update after the code changed

1. `read_design` to see what the design says now.
2. Compare it with the code: new services, packages or stores; parts that were removed or
   renamed; anchors that point at moved files; calls that changed.
3. Change only what moved, with `update_entity`, `remove_entity`, `add_entity`,
   `update_relation` and so on, batched in one `apply_ops`. Boxes keep the positions the person
   gave them; do not call `format_tab` on a tab the person has arranged unless asked.
4. On Pro or Team, send the tracked files with `report_files` (the output of `git ls-files`).
   Boxes anchored at files that no longer exist are then flagged as drifted on the canvas and in
   `read_design`. Fix or remove those boxes. On Free, `report_files` is not available; check
   anchors against the files yourself.

## 5. Hand it back

- Tell the person what you drew or changed, tab by tab, and give the design link.
- For a review, call `share_design`: anyone with the link can view the design read-only and
  approve or request changes. Read the outcome later with `get_review`, and address requested
  changes before building on the design.
- To put the diagram in the README, the person can use Share → "Show it in a README" in Plotix,
  which copies a picture that opens the live design. On Pro or Team, `export_mermaid` returns one
  tab as Mermaid source instead.
- If the README has no Plotix link yet, offer to add one so the next run finds the design.

## Limits

Reads cost nothing. Each change counts as one MCP write, and `apply_ops` counts one per op. The
plan sets a monthly write cap; a refused call names the limit it hit. Tell the person rather than
retrying.
