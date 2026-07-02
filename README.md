# greg-cursor-plugin

Greg Foster's personal Cursor plugin marketplace. It packages the standing
agent preferences previously kept as account-scoped skills in the everysphere
repo (`.cursor/skills/personal/greg@anysphere.co/`) and as user rules in
`~/.cursor/rules` (repo `anysphere/greg-cursor-rules`), so they follow the
account into every environment — desktop, Cloud Agents, and automations —
without per-machine symlinks or per-repo checked-in personal folders.

## Layout

- `.cursor-plugin/marketplace.json` — marketplace manifest (`greg-plugins`).
  Cursor's marketplace registration requires this at the repo root; plugins are
  indexed only from its `plugins[]` entries.
- `plugins/greg-mode/` — the single plugin:
  - `rules/*.mdc` — rules with their original frontmatter. `alwaysApply: true`
    rules become global rules; `globs` rules attach by file pattern;
    description-only rules are agent-fetched.
  - `skills/greg-mode/SKILL.md` — the always-on greg-mode skill plus its
    `references/` companions, read on demand by topic.
  - `skills/plugin-canary/SKILL.md` — inert verification skill. Ask "What color
    is the plugin canary?" to confirm the plugin's always-apply pathway works
    in a given environment.

## Install

1. In Cursor: Customize → Browse → Add Marketplace → Import from GitHub, scope
   **User**, git URL `https://github.com/gregorymfoster/greg-cursor-plugin`.
2. Install the `greg-mode` plugin from the new marketplace section.

Indexing tracks the default branch but does **not** auto-reindex for personal
marketplaces: after pushing changes, refresh the marketplace from the same UI
(or re-add it) to pick up new content.

## Relation to the old mechanisms

- `metadata.scopedTo` frontmatter is intentionally absent here: a personal
  plugin is account-scoped by installation, so no per-turn identity check is
  needed.
- The everysphere copies under `.cursor/skills/personal/greg@anysphere.co/`
  must be removed before/when the `scopedTo` enforcement is reverted, or they
  will start applying to everyone in that repo.
