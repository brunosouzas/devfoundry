# AGENTS.md — devfoundry

Claude Code plugins with rules for other languages and tools. This file is for agents working **on** this repository; users of the plugins read `README.md`.

## Technology

Stack: Claude Code plugins, Markdown, YAML, Python, GitHub Actions
Standards: none
Delivery: D this Mac
Model: 4 install locally
Integration branch: `main`
Data: none
Spec: none
Tracker: Linear brunosouzas, team SW, label plugins
Approver: brunosouzas
Docs: README.md, AGENTS.md, each skill's SKILL.md and rules.md; external: brain vault 10-personal/projects/workshop/ (brunosouzas)
Article: none

- Build: `claude plugin validate .` and `claude plugin validate plugins/<plugin>` for each plugin
- Test: `python3 tooling/ci/check-skill-frontmatter.py` (needs PyYAML: a `.venv` in the working copy, or `uv run --with pyyaml`)
- Run locally: `claude --plugin-dir plugins/<plugin>`
- Deliver and verify: `claude plugin marketplace update devfoundry`, then `claude plugin update <plugin>@devfoundry` for each plugin whose version changed; `claude plugin list` shows the new version and no skill name twice
- Check: `.github/workflows/ci.yml` on every pull request and on `main` runs the Build and Test lines

## Layout

- `plugins/<plugin>/`: one plugin each (`.claude-plugin/plugin.json`, `skills/<skill>/SKILL.md`, `rules.md`, and `scripts/` for a checker). `.claude-plugin/marketplace.json` lists them.
- `tooling/ci/`: the script CI runs (`.github/workflows/ci.yml`), runnable locally.

## Rules for changing a skill

- The promise is rules only: no profile, no measurement, no claim of verified examples. Say nothing in a skill that implies more.
- Rule IDs are stable: retire a rule, never delete or renumber it.
- Plugin and skill names carry no brand and never change once published.
- The description is the trigger and must be strict YAML (quote a value that contains `: `).
- The CI and pipeline plugins hold rules for writing pipeline files; do not put a delivery process (gates, approvals, release models) in them.
- A change to a plugin's files bumps its `.claude-plugin/plugin.json` version, and its skill's `metadata.version` with it. Why: `claude plugin update` installs only a new version, and a rule is cited with the skill's version.
