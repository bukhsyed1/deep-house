# Porting Notes - suno-songwriter

## Source
- Repo: https://github.com/regiellis/suno-songwriter-agent-skill
- Release: v1.2.1
- License: MIT (LICENSE file kept in this folder)
- Target: Suno v6; explicitly portable and harness-agnostic per the author
- Installed: 2026-11-25, after Syed's explicit go-ahead on the call. The install was first blocked by a system execution-risk check on the downloaded clone; it proceeded only after that go-ahead.

## Audit (done before install)
- SKILL.md frontmatter holds only open-spec fields: name, license, description. Zero Claude-only frontmatter fields.
- Text search found zero hits for $ARGUMENTS, ${CLAUDE_*} variables, allowed-tools, when_to_use, hooks, MCP packaging, or backtick-bang command injection. The word "hook" appears only in the songwriting sense.
- One bundled script, scripts/package_skill.py: read, not run. It builds/verifies the ZIP served by the author's docs site from the skill's own markdown/YAML files. It is not needed to use the skill.

## Kept verbatim
- SKILL.md (14,346 bytes)
- references/ (31 Markdown files)
- LICENSE (MIT notice retained with the skill)

## Dropped
- agents/openai.yaml - Codex adapter file; not used by Muse.
- scripts/package_skill.py - docs-site packaging script; read only, never executed, not copied.
- README.md, CHANGELOG.md, docs/, evals/, .git - upstream repo material, not needed to use the skill.

## How to use with Syed's standing Suno settings
The skill's settings guidance is generic ("match settings to the user's actual Suno surface"). Layer these standing settings on top of every generation that uses this skill:
- Voice: "vexa 2" for Vexa Vertex (voice_id 43eafee1-d34d-402d-9c57-bd8b106163d4). For Talia Ash use voice_id 1d01629f-7fb9-4871-a83c-622520122e22 + workspace_id de7195e7-855f-4a25-849b-73848b5cff8c.
- Max Mode: ON
- Style Influence: 80%
- Weirdness: 0
- Variety: 0
- Vocals on beat one; hook in the first 3 seconds
- Style block opens with the vocal-first instruction, and every track gets its own distinct opening line (Suno weights the first ~200 characters most)
- Titles: "NN Title Album"
- Vocal Gender: female for Vexa (NEUTRAL is rejected by the Suno API)
- Downloads: Studio Export only, never the regular download (protects the 62 download credits)
- House rule from the skill itself: no em dashes or en dashes anywhere in its output (lyrics, prompts, titles, notes). Use commas, periods, colons, or plain hyphens.

## Relationship to the existing suno_album_packages skill
suno-songwriter is for single-song drafting, revisions, and Suno packages. suno_album_packages stays the skill for full album packages (measure the reference pole first, one personality per track, hook list before delivery). When both apply, the album skill's rules govern the album and this skill's output contract (Title / Style / Excluded Styles / Lyrics) governs each song's fields.
