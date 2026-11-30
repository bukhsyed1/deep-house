# PORTING-NOTES — suno-songsmith

## Source
- Repo: https://github.com/RealBombi/suno-songsmith
- Skill: `suno-songsmith`, v3 "v6 Edition"
- License: MIT
- Installed: 2026-11-25, from the quarantined shallow clone at
  `workspace/research_notes/claude-skills-test/suno-album-skills/source-repo/`
  (no re-clone; the `.skill` zip was never unpacked and nothing from the
  clone was executed).

## Gate history
- The first install attempt stopped at the skill-installer Step 2
  execution-risk gate: the shallow clone itself failed the check, even
  though the earlier read-only web-text audit
  (`workspace/research_notes/claude-skills-test/suno-album-skills/report.md`)
  found zero Claude-only parts.
- Syed gave his explicit go-ahead past that specific flag (Nov 25 ~11:56,
  his second Yes on this skill). The install then proceeded from the
  quarantined clone exactly as briefed.

## Kept verbatim (moved, never rewritten)
- `SKILL.md` (299 lines, 16,430 bytes) — identical to source except the four
  "Claude" → "Muse" rewords listed below.
- `references/` — all 9 files, byte-identical to source (`cmp` verified):
  `album-production.md`, `anti-ai-cliches.md`, `genre-switch.md`,
  `human-lyrics.md`, `metatags.md`, `prompt-architecture.md`,
  `song-quality-checklist.md`, `songwriting.md`, `worked-examples.md`.

## Dropped
- `.claude-plugin/plugin.json` — Claude Code plugin packaging, not usable in Muse.
- `suno-songsmith.skill` — the `.skill` zip; never unpacked.
- Top-level duplicate `suno-songsmith/` folder in the repo — byte-identical
  to `skills/suno-songsmith/` (verified with `diff -r`); the canonical
  `skills/suno-songsmith/` copy was installed.
- `README.md`, `.gitignore` — repo meta.

## Adaptations
- **Frontmatter: no conversion needed.** The earlier web-text audit recorded
  a Markdown-table frontmatter, but the cloned files carry proper open-spec
  YAML frontmatter already: `name: "suno-songsmith"` and a `description` of
  858 characters (within the 1,024 limit). Both are open-spec fields, so the
  frontmatter was kept as-is except for one reword inside the description.
- **"Claude" → "Muse" (4 mentions in SKILL.md, all reworded):**
  1. Frontmatter description: "Claude is the pre-production engine" →
     "Muse is the pre-production engine".
  2. "That is exactly what Claude is good at" → "…what Muse is good at".
  3. "Claude does **not** generate audio" → "Muse does **not** generate audio".
  4. "never imply Claude produced a playable track" → "…Muse produced…".
  No "Claude" mention remains in the installed skill (verified by grep).
  No Claude mention exists in any reference file.
- **Audit note on line counts:** the cloned `SKILL.md` is 299 lines and
  `album-production.md` 141 lines, vs 470 / 214 lines recorded in the
  web-text audit. The installed files were verified directly (see below), so
  the audit conclusion stands for the installed content; the web-text counts
  were likely inflated by page chrome in the fetched view.
- **Audit result (re-verified on the cloned files, plain-text reads only):**
  zero Claude-only parts. Grep for `$ARGUMENTS`, `${CLAUDE_`,
  `when_to_use`, `allowed-tools`, `AskUserQuestion`, `.claude/`, `MCP`,
  `subagent`: no matches. The only `hooks` matches are song hooks (lyrical
  hooks in `songwriting.md` / `human-lyrics.md` / `worked-examples.md`), not
  Claude hooks. No scripts, hooks, or binaries anywhere in the package.

## Syed's standing rules layered on top (take precedence over the skill's text)
- **Lyric rule override (critical conflict):** the skill's lyric philosophy
  is "concrete detail from the user's own life / conversational phrasing
  over poetry / sounds like a specific person wrote it from lived
  experience." That CONFLICTS with Syed's standing lyric rule — dreamy,
  poetic, deeper meaning, images over statements, real-world references as
  few as possible (the wolf test: "the wolves are running with me" is an
  image; "I run, the wolf runs with me" is too literal). **Syed's rule wins.**
  Same override as was recorded for suno-songwriter.
- **Album length:** the skill's advice ("a tight 6–8 track record usually
  beats a bloated one"; EP 4–6, album 8–12) does NOT match Syed's 20-track
  albums. The method (concept spine, anchor descriptors, energy-wave
  sequencing, midpoint pivot) applies; the length numbers do not.
- **Syed's standing Suno settings** (layer over the skill's defaults):
  Suno v6, Max Mode ON, Style Influence 80%, Weirdness 0, Variety Off,
  voice "vexa 2" (`43eafee1-d34d-402d-9c57-bd8b106163d4`), audio_influence
  1.0, vocal_gender female, titles "NN <Title> <Album>", vocals on beat one
  with the hook in the first 3 seconds.
- **Downloads:** Studio Export only. NEVER use a download that costs
  download credits — that includes the Suno MCP download, not just the
  website download (Syed, Nov 25).

## Step 6 verification (2026-11-25, all pass)
- Frontmatter valid (open-spec YAML: `name`, `description` only); folder
  name `suno-songsmith` matches the skill name.
- Every path referenced from SKILL.md exists in the installed folder (all 9
  `references/*.md` files present).
- Grep for Claude-only remnants over the installed skill files: zero real
  hits (see audit note above; "hooks" matches are song hooks only).
- All files end in a newline; no truncation (SKILL.md 299 lines, references
  141–299 lines each; tails re-read after writes).
- No scripts/binaries — Markdown-only skill, so no functional smoke test
  applies.
- Test run: `workspace/research_notes/claude-skills-test/suno-album-skills/test-deliverable.md`
  — a one-page album concept + tracklist + sequencing sketch drafted with
  the installed skill. No paid API calls, no Suno credits, no audio.
