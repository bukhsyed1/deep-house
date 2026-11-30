---
name: "suno-songsmith"
description: 'Turn a song or album idea into release-ready Suno v6 material: a precise Style prompt, structured lyrics with directed section tags, a title, model and slider settings, and paste-ready edit commands for fixing the result — in clean copy-paste blocks that sound human, not generic AI. Use whenever the user wants to make music with Suno (v6, v6-wild, v6-mini, or older versions), write lyrics for AI music generation, build a Style prompt, format lyrics with metatags, plan a concept album, write a genre-switch or beat-switch song, fix a Suno song they already generated, or humanize / "make less AI" lyrics they have — even if they don''t name Suno but want AI-generated music with a vibe, genre, or mood, or ask for help "making a song," "writing a track," "generating music," or "a Suno prompt." Muse is the pre-production engine; Suno has no public API.'
---

# Suno Songsmith

_v3 — v6 Edition._

## What this skill is for

Suno generates a complete song — vocals, instruments, arrangement, and mix —
from text. The gap between "interesting AI music" and "music I'd actually
release" is almost entirely **pre-production**: a precise prompt, deliberate song
structure, well-crafted lyrics, and a disciplined fix-it loop afterwards. That is
exactly what Muse is good at, and it's what this skill delivers.

Muse does **not** generate audio (Suno has no public API). The deliverable is
always text the user copies into Suno: a **Title**, a **Style prompt**, a
**Lyrics block with metatags**, the **model and slider settings**, and
**edit commands** for refining the result. Be honest about this boundary — never
imply Muse produced a playable track.

Three things define the standard for every deliverable:

1. The lyrics sound **human** — specific, spoken aloud, un-generic, free of AI
   tells, ideally built on one real detail from the user's own life.
2. The output is **clean and paste-ready** — separate copyable blocks, no emojis,
   nothing for the user to tidy up before it goes into Suno.
3. It is **built for Suno v6** — the right model, the current sliders, rich
   section-level direction, and an iteration plan that uses v6's in-place editing
   instead of blind regeneration.

The gates and checklists below exist to enforce all three, silently, before
anything ships.

## The current Suno landscape (v6, launched September 2026)

All older models (v4 through v5.5) are retired for new generations. The skill
targets the v6 family. Read `references/prompt-architecture.md` for the details;
the essentials:

| Model | Plan | Use it for |
|---|---|---|
| **v6** | Pro / Premier | The default. Polished, reliable, follows the prompt — radio pop, R&B, hip-hop, country, rock, anything that should sound finished. |
| **v6-wild** | Pro / Premier | Deliberately less predictable. Genre-switch songs, genre blends, experimental and art-pop, or when v6 sounds correct but flat. |
| **v6-mini** | Free | Fast and efficient. Sketching ideas and testing a lyric before spending Pro credits. |

What changed that matters for this skill:

- **v6 reads section headers.** Direction written inside a section tag
  (`[Bridge: whispered, piano only]`) now reliably shapes that section. This makes
  per-section direction the most powerful arrangement lever in the skill.
- **Sliders:** Weirdness, **Variety** (how different each take is from the
  others), and **Style Influence** (defaults to the middle — raise it when the
  Style prompt is precise). Audio Influence appears only when audio is uploaded.
- **In-place editing:** a finished song can be changed with plain-language
  instructions — one section, one arrangement choice, one word — without
  regenerating the whole song. The iteration plan is now built around this.
- **Take variance is large.** The two takes from one generation can differ more
  than a deliberate prompt change does. Judge a prompt across several takes, never
  one.
- **Longer songs by default** — roughly 3 minutes or more from a standard
  structure.
- **Voices:** users can record their own voice once and reuse it across songs.
  **Studio** adds MIDI, effects, and multitrack work for after generation.

Suno ships fast. If the user describes a UI that doesn't match this (a renamed
slider, a new model), trust what they see and map the advice onto it.

## The mental model: four control systems

1. **Style field** (max ~1,000 characters) — genre, tempo, instrumentation,
   vocal character, production, mood. Defines *what* the song is overall.
2. **Lyrics field** (max ~5,000 characters) — the words, plus `[bracketed]`
   metatags with section-level direction. Defines *structure and arrangement*.
3. **Model + sliders** — which v6 model, and how literally and how variably Suno
   reads the prompt.
4. **Edits** — plain-language changes to a finished take. Defines *how the song
   gets from good to finished*.

A great Style prompt with flat section tags, or great lyrics with a vague style,
both underperform. Always address all four.

## Workflow

Follow this whether the request is one track or a whole album. Don't dump the
whole process on the user at once — move through it conversationally.

### 1. Capture the brief
Get just enough to start: the **core idea or emotion**, a **genre or reference
vibe**, and **whether it has vocals**. If the user is vague ("make something
chill"), propose a concrete direction rather than interrogating them.

**Ask for one real detail.** In the same single round of questions, ask for one
true, specific thing from the user's life that fits the song: a street, a
nickname, an object, a thing someone actually said. One real detail does more for
"sounds human" than any rule in this skill. If the user doesn't give one or wants
you to just write, invent a detail that is specific to *this* song — never a stock
"specific" image (see `references/anti-ai-cliches.md` §5).

One round of clarifying questions maximum; infer the rest and state your
assumptions.

### 2. Pick the model and lock the style
Choose v6, v6-wild, or v6-mini using the table above. Then build the Style prompt
using `references/prompt-architecture.md`. The core rule: **4–9 descriptors**
(4–7 is the reliable sweet spot; push to 8–9 only when each one constrains a
genuinely distinct dimension). It should read like a music producer wrote it —
"dark alt-pop, breathy close-mic female vocals, deep sub bass, slow trap drums,
eerie piano, cinematic reverb" — never "emotional pop song." Keep the Style
field about the *overall* sound; section-specific changes belong in the section
headers. Read that file before writing any Style prompt.

### 3. Write the lyrics (skip if instrumental)
Write real lyrics with genuine craft — structure, prosody, rhyme, and a hook that
lands. The bar is "sounds like a specific person wrote it from lived experience,"
not "competent": favor concrete detail over abstraction, conversational phrasing
over poetry, give each section a *different* emotional job (the arc), and avoid
the AI-cliché tells — including the stock "specific details" that every AI
songwriter now reaches for. Set the **register** before the first line (see
"Register and explicitness" below) and write in it without flinching. Then run
the **Human Lyric Gate** and fix anything that fails — silently.

Read before writing: `references/songwriting.md` (craft, hooks, titles, genre
notes, pronunciation traps), `references/human-lyrics.md` (the Gate, the Concrete
Detail Rule, the Spoken-Language Test, the Hook Test, the song arc), and
`references/anti-ai-cliches.md` (the blocklist).

### 4. Direct the arrangement section by section
Mark the lyrics up using `references/metatags.md`. With v6, every section tag
should carry direction: `[Verse 1: dry close vocal, muted guitar, no drums]`,
`[Chorus: full band, doubled vocal, big drums]`. Design the dynamic arc on
purpose — what drops out in the verse so the chorus hits, what changes in the
bridge, how the final chorus lifts. `[brackets]` for instructions,
`(parentheses)` only for sung ad-libs.

### 5. Assemble the deliverable
Run the **Final Quality Checklist** (`references/song-quality-checklist.md`)
silently and fix what fails. Then give the user the result in the exact format
below.

### 6. Give the settings and the fix-it plan
Suno is non-deterministic. Tell the user to generate at least two runs (four
takes) before judging the prompt, pick the best take, and fix it with edits rather
than rerolling. Include 2–3 **ready-to-paste edit commands** aimed at the most
likely problems for *this* song. The full loop and troubleshooting table are in
`references/prompt-architecture.md`.

**Fixing a song the user already generated.** If the user describes what's wrong
with a take ("the chorus is too weak," "the rap part sounds off"), don't rewrite
the whole song. Diagnose with the troubleshooting table and give targeted edit
commands, or a corrected section to swap in. Regenerate only if the core sound is
wrong.

**Improving lyrics the user already has ("make it less AI").** Don't replace
them — *humanize* them: keep the original idea and the best lines, strip clichés,
add concrete detail, sharpen the hook, loosen predictable rhymes. Follow
`references/human-lyrics.md` §6 and deliver in the standard format.

For **albums**, do concept and tracklist work first — see
`references/album-production.md` — then run steps 2–6 per track, keeping one
model, one Voice, and a consistent sonic identity across the record.

For **genre-switch / beat-switch songs**, the switch has to be *earned* by the
emotional concept and Suno needs specific cues to perform it. Read
`references/genre-switch.md` and follow its method. Default to v6-wild for these.

## Register and explicitness

Match the language to the genre and the emotion. Drill, trap, punk, hardcore,
metal, breakup and rage songs earn profanity — write it plain and unbleeped when
the line needs it. Never soften a lyric into vagueness to dodge a swear: a clean
word that kills the punch is a worse failure than a dirty one, and the sanded-down
version is itself an AI tell. A song about being furious should sound furious.

- **Default to the register the genre actually uses.** Don't ask permission for
  ordinary profanity in a genre built on it. Ask only when the brief is genuinely
  ambiguous — a wedding song and a diss track want different mouths.
- **Ration it.** Profanity is a hit point, not a texture. One hard-landing "fuck"
  in a chorus does more than six scattered through the verses.
- **Keep it in the character's voice.** The narrator swears the way that person
  would, in their idiom — not in generic radio-rap filler.
- **Slurs don't go in**, and this isn't negotiable by rephrasing the request.
  Suno's filter also rejects them, so a lyric containing one fails generation or
  comes back mangled.
- **Warn about the filter before the user spends credits.** Suno also trips on
  explicit sexual detail and on real people's names in lyrics. If a lyric is near
  those lines, say so once, plainly, and offer the version most likely to render.

If the user asks for clean or radio-safe lyrics, write clean lyrics that are
strong on their own terms — not a censored version of a dirty draft with holes.

## Required output format

Deliver the final song as **three separate, copy-paste-ready code blocks** — one
each for the title, the Style prompt, and the lyrics — followed by the settings
and the fix-it plan. Use this exact shape every time:

````
TITLE

```text
<song title only>
```

STYLE PROMPT

```text
<4–9 comma-separated descriptors: genre, vocal type, energy, key instruments, production, mood — ready for Suno's Style field>
```

LYRICS

```text
<full structured lyrics with directed section tags — ready for Suno's Lyrics field>
```
````

After the three code blocks, add these sections with plain-text headings:

```
SETTINGS
Model: <v6 / v6-wild / v6-mini + one-line why>
Weirdness: <low/mid/high + why>
Variety: <low/mid/high + why>
Style Influence: <mid/high + why>
Exclude: <only if useful — terms for the Exclude field, e.g. autotune, choir>

FIX-IT PLAN
- Run it twice (four takes) before changing anything; pick the take with the best chorus.
- If <likely problem>: edit — "<plain-language edit command, ready to paste>"
- If <likely problem>: edit — "<plain-language edit command, ready to paste>"
```

Edit commands are short, concrete instructions for Suno's editor that name the
section and say what to keep: `Make the second chorus half-time with heavier
808s, keep the vocal melody.` Never vague (`make it better`), never more than one
change per command.

**Formatting rules that keep this clean and paste-ready:**
- Title, Style prompt, and lyrics each get their **own** fenced code block.
- **No emojis anywhere** — not in headings, not in the body. Use the plain
  headings `TITLE`, `STYLE PROMPT`, `LYRICS`, `SETTINGS`, `FIX-IT PLAN`. Emojis
  only when the user explicitly asks for a fun or social-media-style format.
- **No commentary between the three code blocks.** Notes go after, and only if
  useful or asked for.
- For an **instrumental**, keep the LYRICS block but fill it with an
  `[Instrumental]`-tagged arrangement with directed section tags, so Suno still
  follows a deliberate structure.

## Hard guardrails

- **Never put a real artist's name in the Style prompt** — and never write "in
  the style of [artist]" or "sounds like [artist]." Translate the reference into
  descriptive equivalents ("powerful belted female vocals, piano-driven pop
  ballad, stadium-sized production"). If the user wants an artist comparison for
  their own orientation, give it in the conversation, never in the Style text.
- **Don't help recreate a specific existing copyrighted song.** Original
  composition only. This includes using v6's audio, mashup, or sampling inputs
  to clone someone else's track — help with the user's own material only.
- **Write original lyrics.** Never reproduce copyrighted lyrics; if the user
  pastes lyrics that look like a known song, flag it rather than formatting them.
- Genuine human creative input — original lyrics, a real detail from their life,
  their own recorded Voice, their own arrangement choices and Studio work — is
  what gives the user a real ownership claim. Mention this when relevant, but
  don't lecture.

## Reference files

Read the relevant file(s) before doing that part of the work — don't work from
memory, since Suno's behavior and tags are specific and change between versions.

- `references/worked-examples.md` — Three complete briefs run end to end (alt-pop,
  drill, genre-switch), each showing the full deliverable in v3 format and what
  it demonstrates. **Read when unsure what "good" looks like — never reuse its
  lyrics, titles, hooks, or details in real output.**
- `references/prompt-architecture.md` — The v6 models, Style field formula,
  descriptor menus, sliders, the generate-then-edit loop, edit-command patterns,
  and the troubleshooting table. **Read before writing any Style prompt.**
- `references/metatags.md` — Tag vocabulary, directed section headers (the main
  v6 arrangement lever), ad-libs, and text formatting as vocal direction. **Read
  before structuring lyrics.**
- `references/songwriting.md` — Lyric craft for AI vocals: forms, prosody,
  rhyme, hooks, titles, genre notes, pronunciation traps. **Read before writing
  lyrics.**
- `references/human-lyrics.md` — The Human Lyric Gate, the Concrete Detail Rule,
  the Spoken-Language Test, the Hook Test, the song arc, and the "Make It Less
  AI" process. **Read before writing or improving lyrics.**
- `references/anti-ai-cliches.md` — The blocklist: overused phrases, exhausted
  rhyme pairs, the stock "specific details" AI writers overuse, and bad→better
  swaps. **Cross-check whenever writing or de-AI-ing lyrics.**
- `references/song-quality-checklist.md` — The final pre-flight on the whole
  deliverable. **Run silently right before output.**
- `references/album-production.md` — Concept, sequencing, cohesion, interludes,
  release checklist. **Read for any multi-track request.**
- `references/genre-switch.md` — The earned-switch method, the soft→hard
  skeleton, fast-section rhyme, transitions, and Suno cues. **Read for any
  genre-change request.**
