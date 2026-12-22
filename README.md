# onetick-coding-skills

A **plugin marketplace** for Claude Code, Codex and Cursor delivering OneTick coding skills. Currently ships one plugin:

| Plugin | What it does |
|---|---|
| **onetick-py-coding** | Write, debug, and review `onetick.py` (`otp`) code against the OneTick tick database, and set up onetick-py to work with OneTick Cloud. Bundles the full onetick-py API reference (every function/class/method as a lookup-able markdown file), curated examples, and the coding rules that prevent common mistakes. |

The plugin contains two skills:

| Skill | Triggers on |
|---|---|
| `onetick-py-coding` | Writing / fixing / optimizing `onetick.py` code. |
| `onetick-py-webapi-configuration` | Installing and configuring onetick-py for OneTick Cloud (WebAPI): Python/venv setup, `onetick-py[webapi]` install, persistent `OTP_*` config, first-run check. |

## Install (end users)

### Claude Code

In Claude Code, add the marketplace then install the plugin. **Use a full git URL ending in `.git`**
(the bare `owner/repo` shorthand is GitHub-only, and a URL without `.git` is treated as a direct
manifest link and fails):

```
# SSH (recommended)
/plugin marketplace add git@github.com:onemarketdata/onetick-coding-skills.git
/plugin install onetick-py-coding@onetick-coding-skills
```

HTTPS works too (note the trailing `.git`; append `#master` to pin the branch):

```
/plugin marketplace add https://github.com/onemarketdata/onetick-coding-skills.git
/plugin install onetick-py-coding@onetick-coding-skills
```

Or from a local clone (most reliable — no network/auth dependency):

```
git clone git@github.com:onemarketdata/onetick-coding-skills.git
/plugin marketplace add ./onetick-coding-skills
/plugin install onetick-py-coding@onetick-coding-skills
```

After install, the `onetick-py-coding` skill triggers automatically whenever you ask Claude to write
or fix OneTick / `onetick.py` code. Verify it's loaded with `/plugin` (Manage plugins) or by asking
an otp question and watching it consult the bundled reference.

To set up a `onetick-py` environment for OneTick Cloud, ask *"configure me onetick-py to work with OneTick Cloud"* —
the `onetick-py-webapi-configuration` skill walks you through venv setup, install, and config, then runs a
demo query. It asks before changing your environment and pauses while you fill in your Client ID /
Secret yourself.

> Gotchas: the bare `owner/repo` form only works for GitHub; for self-hosted GitLab use the full
> git URL **with the `.git` suffix** (without it, Claude Code treats the URL as a direct
> `marketplace.json` link — the cause of *"Invalid marketplace schema from URL"*).

### Codex

Codex reads this marketplace's Claude manifests as they are. In a terminal:

```
codex plugin marketplace add onemarketdata/onetick-coding-skills
codex plugin add onetick-py-coding@onetick-coding-skills
```

Or interactively: run `codex`, then `/plugins`, pick **onetick-coding-skills** and install `onetick-py-coding`. The
skills load in the next Codex session. To update: `codex plugin marketplace upgrade onetick-coding-skills`. To
remove: `codex plugin remove onetick-py-coding@onetick-coding-skills`.

### Cursor

Clone the repo and copy the plugin folder into `~/.cursor/plugins/local/` (copy, don't symlink: Cursor ignores
symlinks to folders outside that directory).

```
git clone git@github.com:onemarketdata/onetick-coding-skills.git
mkdir -p ~/.cursor/plugins/local
cp -r onetick-coding-skills/plugins/onetick-py-coding ~/.cursor/plugins/local/
```

Then run **Developer: Reload Window** (`Ctrl/Cmd+Shift+P`). To update, `git pull` and copy again.

Both skills are plain skills with no hooks, agents or MCP servers, so they work the same in all three tools.

## What's inside

```
onetick-coding-skills/                         (this repo = the marketplace)
├── .claude-plugin/
│   └── marketplace.json                        # marketplace manifest (lists plugins); Codex reads it too
├── .cursor-plugin/
│   └── marketplace.json                        # the same marketplace for Cursor
└── plugins/
    └── onetick-py-coding/                       (a plugin)
        ├── .claude-plugin/
        │   └── plugin.json                      # plugin manifest: name, version, description
        ├── .cursor-plugin/
        │   └── plugin.json                      # Cursor manifest: name only
        └── skills/
            ├── onetick-py-coding/               (the coding skill)
            │   ├── SKILL.md                     # entry point: workflow + when to use
            │   ├── coding-rules.md              # distilled otp coding rules ("avoid common mistakes")
            │   ├── INDEX.md                     # index of all 548 reference files (title + purpose)
            │   ├── reference/
            │   │   ├── docs/                     # onetick-py API reference + guides (auto-generated)
            │   │   └── examples/                 # curated, hand-written onetick.py examples
            │   └── scripts/
            │       ├── build_index.py            # regenerates INDEX.md
            │       └── sync.sh                   # maintainer: refresh reference from upstream
            └── onetick-py-webapi-configuration/ (the setup skill)
                └── SKILL.md                     # install `onetick-py` for OneTick Cloud workflow
                                                 # (links into ../onetick-py-coding/reference/)
```

To add more OneTick skills later, drop another plugin under `plugins/<name>/` and add an entry to
`.claude-plugin/marketplace.json`. For Cursor, also add `plugins/<name>/.cursor-plugin/plugin.json` with the
`name` only, and an entry with `name`, `source` and the same `description` to `.cursor-plugin/marketplace.json`.
Codex needs nothing more. `python3 tools/check_manifests.py` (CI job `manifests-check`) checks all three agree.

## Consumers that pin a version

- **Support Assistant** (`solutions/py-onetick/support-assistant`) gives its agent this skill as the
  `document_sources/onetick-coding-skills` submodule, pinned at tag `last-combined-with-surv` (`cadd0a3`) — the
  last version with the surveillance material (LLM-1685). Do not move or delete that tag; changes here reach the
  Support Assistant only when its submodule is bumped. It cannot execute code, so it skips the workflow's "Run
  it and iterate" step.
