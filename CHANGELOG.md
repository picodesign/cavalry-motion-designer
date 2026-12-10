# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [0.2.0-beta] - 2026-12-10

### Added
- `production-pitfalls.md`: pitfalls met in production (heavy scenes, keyframes, comp references, imported artwork, script UI, checks before delivery, tracked points).
- `SKILL.md`: pitfalls on node creation under a selected null, compensation scale, fonts, relative asset links and scene imports; optional companion skills.
- `deliverables-workflows.md` §4.5: verified method to turn a 16:9 comp into 4:5 and 9:16 variants (comp duplication, one scale group for the foreground, covering backgrounds, taller nested comps, longer guide lines, visual checks).
- `deliverables-workflows.md` §4.6: multi-deliverable pipeline (one ProRes 422 HQ master per comp, then ffmpeg presets for 4K / 1080p / Instagram in HQ and light versions), with naming and checks.
- `deliverables-workflows.md` §4.1: render queue scripting verified in production (generator ids, QuickTime and ProRes codec indexes, frame range mode, behaviour of `api.render` with MCP timeouts, `api.cancelRender`).

### Changed
- `SKILL.md` and `motion-principles.md`: style values are starting points, the project's direction comes first; warning about scale going below zero.
- `SKILL.md`: references table and verified pitfalls updated (comp duplication also duplicates nested comps, output folder must exist, `snapshot_layer` renders the active comp).
- Note on comps: a pre-comp reference can only crop a master; re-layout needs a duplicated comp.

## [0.1.0-beta] - 2026-10-28

First public beta.

### Added
- Entry point `SKILL.md`: role, working loop with the Cavalry MCP, procedural-first method, API rules and scene safety.
- `motion-principles.md`: the twelve principles applied to Cavalry, timing tables, easing by intention, safe zones and a review checklist.
- `deliverables-workflows.md`: briefing questions, scene structure with a control null, export notes and four procedural recipes.
- `nodes-catalogue.md`: nodes by category with verified attributes and an intent-to-node table.
- `mcp-hints-digest.md`: digest of text animation, sub-mesh, colour, loops, paths and data visualisation.
- `community-tips.md`: tips and pitfalls with sources and reliability tags.
- `install.sh` and `install.ps1` to copy the skill into the agent skills folder.
- Step-by-step install guide: MCP server connection for Claude Desktop and Claude Code, per-project install, verification, update and troubleshooting.
