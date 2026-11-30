# Metatag Reference

Metatags are `[bracketed]` directives in the **Lyrics** field. Suno reads them as
arrangement instructions, not as words to sing. They're the difference between a
rambling AI song and a structured, produced-sounding track. Tags are
case-insensitive (`[Chorus]` = `[chorus]`).

Why they matter: without tags, Suno infers structure from line breaks and guesses
where sections change. A 3-minute song then has ~6–8 structural decisions made by
Suno's defaults. With tags, those decisions are yours.

## Contents
1. Structural tags
2. Numbered sections
3. Vocal tags
4. Instrumental & solo tags
5. Dynamic / production tags
6. Directed section headers (the main v6 lever)
7. Parentheses — ad-libs & backing vocals
8. Text formatting as vocal direction
9. A worked example

---

## 1. Structural tags

| Tag | Role |
|---|---|
| `[Intro]` | Opening; usually sparse/instrumental, sets tone |
| `[Verse]` / `[Verse 1]` | Narrative section, moderate energy, varied melody |
| `[Pre-Chorus]` | Builds tension into the chorus |
| `[Chorus]` | The hook — peak energy, fullest instrumentation, repeats |
| `[Post-Chorus]` | Holds energy after the chorus, eases back down |
| `[Bridge]` | Contrast — new chords/energy, breaks the pattern |
| `[Breakdown]` | Stripped-back, creates space |
| `[Build]` / `[Build-Up]` | Progressive intensity ramp (common in EDM) |
| `[Drop]` | High-energy payoff after a build |
| `[Hook]` | Short, catchy repeated phrase |
| `[Interlude]` | Connective instrumental passage |
| `[Outro]` | Winds down, brings closure |
| `[End]` | Hard stop — prevents trailing audio |

---

## 2. Numbered sections

Number repeated section types so Suno gives verses *different* melodies while
repeating the *same* chorus melody:

```
[Verse 1]
first verse lyrics
[Chorus]
the hook
[Verse 2]
different lyrics, same melodic slot
[Chorus]
the same hook lyrics (encourages melodic repetition)
```

Keeping chorus lyrics identical on each repeat is what makes Suno lock in a
recognizable, repeating chorus melody.

---

## 3. Vocal tags

Place inside the lyrics, right before the line(s) they affect. For a consistent
voice across the whole song, put the descriptor in the Style field instead;
use these tags for *changes* within the song.

| Tag | Effect |
|---|---|
| `[Male Vocal]` / `[Female Vocal]` | Switch lead vocal |
| `[Duet]` | Two trading vocal parts |
| `[Harmony]` / `[Backing Vocals]` | Layered/background vocals |
| `[Choir]` | Choral group vocal |
| `[Rap]` | Rapped delivery |
| `[Spoken Word]` | Spoken, not sung |
| `[Whisper]` | Whispered delivery |
| `[Belted]` | Powerful, full-voice delivery |
| `[Scream]` | Screamed/shouted (metal, punk, hardcore) |
| `[Ad-lib]` | Improvised vocal flourishes |
| `[Humming]` | Wordless hummed melody |

You can stack a structural and a delivery tag: `[Chorus] [Belted]`.

---

## 4. Instrumental & solo tags

| Tag | Effect |
|---|---|
| `[Instrumental]` | Section with no vocals |
| `[Instrumental Intro]` / `[Instrumental Break]` | No-vocal opening / mid-song break |
| `[Guitar Solo]` / `[Piano Solo]` / `[Bass Solo]` / `[Drum Solo]` / `[Saxophone Solo]` / `[Synth Solo]` | Feature one instrument |
| `[Strings Rise]` | Swelling string line |
| `[Percussion Break]` | Rhythm-focused breakdown |

For an instrumental track, still sketch the arrangement with these tags so Suno
follows a deliberate structure rather than meandering.

---

## 5. Dynamic / production tags

| Tag | Effect |
|---|---|
| `[Fade In]` / `[Fade Out]` | Gradual volume change |
| `[Crescendo]` / `[Decrescendo]` | Building / easing intensity |
| `[Silence]` | Brief pause |
| `[Tempo: slow]` | Section-level tempo shift |
| `[Key Change]` | Harmonic modulation (classic final-chorus lift) |

---

## 6. Directed section headers (the main v6 lever)

Add a colon and direction inside a structural tag to control *that section
only* — without touching the global Style field. v6 reads these headers far more
reliably than older models did: in testing, detail written only in a section
header (a whispered bridge in another language) showed up in the result even
though the Style field never mentioned it. Treat every header as a short brief to
the band for that section.

```
[Verse 1: dry close-mic vocal, muted guitar, no drums]
[Pre-Chorus: kick enters, vocal climbs, tension building]
[Chorus: full band, doubled vocal, big open drums]
[Bridge: piano only, half-whispered, slower]
[Final Chorus: key change up, gang vocals, everything in]
[Outro: guitar alone, fading, last line spoken]
```

**What a good header contains** (pick 2–4, not all):
- **Instrumentation** — what plays, and especially what *drops out*.
- **Vocal delivery** — whispered, belted, half-spoken, cracking, doubled, rapped
  fast, sung lazy behind the beat.
- **Energy / dynamics** — sparse, building, peak, collapse, held back.
- **A change** — tempo, key, beat switch, language, a new voice entering.

**Rules that keep headers working:**
- **Keep each header under ~12 words.** Long headers get partially ignored or,
  worse, sung.
- **Direct changes, not the obvious.** `[Chorus: full band]` after a sparse verse
  is useful; `[Chorus: catchy]` is wasted.
- **Don't fight the Style field.** The Style prompt sets the world; headers vary
  it. A header asking for "acoustic folk" inside a drill Style prompt usually
  loses — for a real genre change use the method in `genre-switch.md`.
- **Plan the arc before writing headers.** Decide where the song is quietest and
  loudest, then write headers that get it there. Most flat AI songs are flat
  because every section is directed the same way, or not at all.
- **Two voices:** name who sings in the header (`[Verse 2: male vocal, low and
  rough]`, `[Chorus: both voices, harmonized]`) instead of relying on a separate
  vocal tag line.

Some guides use a pipe syntax (`[Bridge | whispered, piano only]`). Either form
works; the colon form is the default in this skill for consistency.

---

## 7. Parentheses — ad-libs & backing vocals

Where `[brackets]` are silent instructions, `(parentheses)` are *sung* — Suno
treats text in parentheses as a secondary vocal layer: ad-libs, harmonies,
echoes, or call-and-response. This is one of the biggest tools for making a track
feel produced and alive rather than a flat single vocal.

```
I'm never going back (never going back)
We made it to the top (yeah, yeah)
Shine on me (shine on me)
Running out of time (time, time)
```

Best practices:
- Keep them short — 1–5 words max. Long sentences in parentheses get garbled.
- Place at the end of a line or on their own line between sections.
- Echo the main lyric for backing harmonies; use short stock ad-libs for energy
  and bounce: `(yeah)`, `(uh)`, `(oh)`, `(hey)`, `(woo)`, `(come on)`, `(mmm)`.
- Genre-tune them: hip-hop `(skrrt)`, `(let's go)`; trap `(brrr)`, `(what)`.
- Don't use parentheses for stage directions like `(sing louder)` — those get
  sung. Use a bracket tag for delivery instead.

## 8. Text formatting as vocal direction

Suno's vocal engine reacts to how the text itself is written. Use these to shape
delivery without any tags:

- **ALL CAPS** → emphasis / louder, more intense delivery. Use sparingly:
  `I SAID I'M DONE`.
- **Ellipses `...`** → a pause, breath, or drawn-out trailing delivery:
  `And I just... let go`.
- **Dashes `—`** → rhythmic breaks or stuttered phrasing: `I ran—and then I
  stopped`.
- **Commas** → natural micro-pauses and breath points.
- **Stretched vowels** → nudge a sustained note: `looove`, `sooo long`, `noooo`.
- **Onomatopoeia / doubled sounds** → influence cadence: `na na na`, `ba-dum`.
- **Line breaks** → each new line maps roughly to one vocal phrase. Break lines
  where you want the singer to breathe.

## 9. A worked example

This shows the structure only — the arc, the headers, the tags. The lyrics are
deliberately plain placeholders for the shape; real songs get the full craft from
`songwriting.md` and `human-lyrics.md`.

```
[Intro: one guitar, room noise, no vocal]

[Verse 1: dry close-mic vocal, guitar only]
You left the porch light on for me
Like that was gonna fix it

[Pre-Chorus: kick drum enters, vocal climbs]
And I stood there with my keys out
Counting to ten

[Chorus: full band, doubled vocal, big open drums]
I don't live here anymore
I just know the code
I don't live here anymore (anymore)

[Verse 2: bass and light drums, vocal more tired]
Your mom still texts me happy birthday
Two days late, every year

[Pre-Chorus: kick drum enters, vocal climbs]
And I never know what to send back
So I send a heart

[Chorus: full band, doubled vocal, big open drums]
I don't live here anymore
I just know the code
I don't live here anymore (anymore)

[Bridge: piano only, half-whispered, slower]
Maybe that's the part I can't get over
Not you, just knowing the way in

[Final Chorus: key change up, backing vocals, everything in]
I don't live here anymore
I just know the code
I don't live here anymore (anymore)

[Outro: guitar alone, last line spoken]
I should really change it
[End]
```

Note: identical chorus lyrics on every repeat (melodic lock), identical
pre-chorus headers so Suno treats them as the same section, every header
directing a *change*, a bridge that strips down so the final chorus can lift,
and `[End]` so the track stops cleanly.
