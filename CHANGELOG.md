# Changelog

All notable changes to this skill are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-07

### Added

- Phase 3-1: the agent asks the user for every rubric score (with a one-line reason) before writing the note. Before this, "record only the user's scores" had no step that asked for them
- Output rules: auto-save only inside a detected note vault, strip characters macOS / Windows / Obsidian reject from file names, never overwrite an existing note, fill only metadata the agent is sure of
- Template mapping for media without a template (dramas and anime → `movie`, comics and webtoons → `book`)

### Changed

- Phase 1 picks 5-7 of the template questions instead of sending all 11-12 at once, and Phase 0 skips what the user already said
- Anchor List hint fires when `_Anchor-{medium}.md` is missing, instead of on an undetectable "first note"
- Obsidian dataview example selects by `type`, because the tag rule drops `#book` inside `book/`
- Notion and Bear output applies on request only; their detection signals (`notion.toml`, `.notion`, `.bear-app`) were invented and are removed
- SKILL.md body drops the model-selection section, the 8-language trigger table and the duplicate trigger list (the body loads only after triggering, so they could not help selection), the duplicate emotion-vocabulary block and the rubric-variation essay (376 → 304 lines)

### Fixed

- KCD2 examples now use the 5D / 5-point game rubric throughout. The interview asked for 4D / 10-point scores while the finished note showed 5D scores the user never gave
- `templates/game.md`: the 5-point decimal scale has 41 steps, not 50; the unsourced "almost half of genres" claim is removed

### Note format (for `review-myblog-converter`)

- Frontmatter fields and template sections are unchanged
- New optional section at the end of a re-rated note: `## 재평가 (YYYY-MM-DD)` with the new scores; the original scores stay in frontmatter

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

[1.1.0]: https://github.com/rhino-ty/polymedia-review-skill/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/rhino-ty/polymedia-review-skill/compare/017d819...v1.0.0
