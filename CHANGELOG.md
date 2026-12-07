# Changelog

All notable changes to this skill are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-07

First versioned release. Development from 2026-04-28 to 2026-06-05 (maieutic interview,
per-medium templates, 5D game rubric, note-system adapters for Obsidian / Logseq / Notion / Bear /
plain markdown) was unversioned; see `git log` for that history.

### Added

- `.claude-plugin/plugin.json`, so the skill installs as a Claude Code plugin from the `rhino-ty/skills` marketplace.

- `metadata.version` in the SKILL.md frontmatter
- "When to use" section in SKILL.md holding the full 8-language trigger table, the five trigger signals, and the do-not-trigger list

### Changed

- SKILL.md `description` shortened from about 2,500 to under 1,024 characters (agentskills.io limit)
- Model recommendation now names a tier ("the most capable model you have, e.g. Claude Opus") instead of pinned versions, with "Last verified: 2026-12"
- README install section lists both `-g` (all projects) and project-scope commands
- LICENSE copyright holder is now "Taeyeon Yoon (rhino-ty)"

### Fixed

- README rubric section described a 4D / 10-point rubric for every medium. Games use 5D (+`systems`, `rewatch` → `replay`) on a 5-point scale with one decimal, as SKILL.md and `templates/game.md` already said

[1.0.0]: https://github.com/rhino-ty/polymedia-review-skill/compare/017d819...HEAD
