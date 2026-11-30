# PORTING-NOTES.md — cinematic-director

- **Source:** https://github.com/wuwangzhang1216/DirectorSKILL (v2.1.0, MIT, LICENSE file verified). Re-fetched Nov 25, 2026 as a GitHub tarball (no `.git` in the source at all) because the earlier `/tmp/skills-src/` copy did not include this repo.
- **Installed:** Nov 25, 2026, with Syed's explicit go-ahead (voice call 13:21 CST). Files-only copy, no git operations, no scripts executed.
- **What it does:** the director layer. 13-step pipeline: intake → script/subtext → beat map → director's book → blocking & staging → shot list with coverage → keyframe strategy → tool adapter → video prompts → sound & dialogue → edit & assembly → QC & repair. Includes continuity geometry (axis of action, 30° rule, screen direction, eyeline match), lens/focal-length psychology, 20 optional director-style lenses, and coded failure modes F1–F19 with a cost ladder.

## Adaptations for Syed / Roman (Nebula Audio)

- **No LTX adapter:** the skill's tool adapters cover Runway / Veo / Kling / Luma / Jimeng / Dreamina / Seedance — there is NO LTX adapter. Use this skill for the directing layer only (modes A–E, G, I, J: beats, director's book, blocking, shot list, continuity bible, edit plan, QC). For Mode F (video prompts), use the LTX prompt shape from `ltx23-videogen` + `ai-drama-production` instead.
- **Defaults for this user:** 9:16 vertical. Its defaults already fit Syed's constraints: 3–5s for character performance, 8–12s environmental, camera locked or slow push-in when continuity is fragile, one subject action + one camera behavior + one environmental motion per clip. LTX split honored: 2.5 = B-roll, 2.3 = lip-sync.
- **Director lenses are opt-in:** Syed's own style is the default; a named director lens (Spielberg, Kurosawa, etc.) only when he asks for one.
- **Role split:** `cinematic-director` is the directing authority (blocking, coverage, continuity geometry, failure diagnosis). `ai-drama-production` is the production-bible / prompt-pack authority. Do not run both for the same artifact.
- **Dropped on install:** `.github/` (CI workflows) and `evals/` (test harness) — not needed for use. No `$ARGUMENTS` or `.claude/` references in the SKILL.md itself.
- **Scripts:** none. Pure Markdown (SKILL.md + assets/ + references/). Zero code to audit.
