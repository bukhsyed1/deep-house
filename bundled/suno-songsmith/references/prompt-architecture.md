# Prompt Architecture & The Generation Loop

How to build a Style prompt that produces consistent, intentional output instead
of generic mush, plus how to iterate efficiently.

## Contents
0. Choosing the v6 model
1. The Style field formula
2. Descriptor menus by category
3. The descriptor sweet spot (the single biggest lever)
4. What does NOT work in the Style field
5. Creative Sliders
6. The generate-then-edit loop
7. Edit-command patterns
8. Troubleshooting table

---

## 0. Choosing the v6 model

Suno v6 (September 2026) replaced every older model for new generations. Pick
the model before writing the Style prompt, because it changes how tight the
prompt needs to be.

- **v6** — the default for anything that should sound finished and on-genre.
  It follows the prompt closely, so precision in the Style field and section
  headers pays off directly.
- **v6-wild** — less predictable on purpose. Use it for genre-switch songs,
  genre blends, experimental and art-pop, and as the first thing to try when v6
  output is technically correct but creatively flat — try it *before* writing a
  longer prompt. Keep the prompt shorter and the core genre clear; wild supplies
  the surprise.
- **v6-mini** — the free-tier model. Good for sketching and for testing whether
  a lyric sings well before spending Pro credits. Expect less vocal nuance.

Field limits are the same as before: about 1,000 characters for Style and 5,000
for Lyrics. v6 produces longer songs from the same input (roughly 3+ minutes
from a standard verse-chorus structure), so don't pad structure to force length.

---

## 1. The Style field formula

Build the Style prompt in roughly this order. Order matters — Suno weights
earlier descriptors more heavily, so lead with the dominant genre.

```
[Genre/Subgenre], [Tempo/Energy], [Key instruments], [Vocal style], [Production], [Mood]
```

**Example (folk):**
`Indie folk rock, mid-tempo, fingerpicked acoustic guitar and mandolin, warm female vocals, lo-fi analog production, nostalgic and wistful`

**Example (electronic):**
`Melodic house, 120 BPM driving energy, analog synth stabs and deep sub bass, breathy androgynous vocals, polished club production, euphoric and a little melancholy`

**Example (hip-hop):**
`Boom bap hip-hop, mid-tempo head-nod groove, dusty vinyl drums and upright bass, confident conversational male flow, warm sample-based production, reflective`

You don't need every slot every time, but hitting genre + instruments + vocal +
mood covers the dimensions Suno otherwise fills with its most generic defaults.

---

## 2. Descriptor menus by category

Pull from these to fill the formula. Mix and match; stay within 4–7 total (8–9 only when every descriptor is distinct).

v6 understands more of the vocabulary musicians actually use — specific
instruments, playing techniques, vocal performance words ("half-spoken,"
"cracking on the high notes," "doubled and panned"). Prefer the specific musician's
word over the generic one: "brushed snare" over "soft drums," "chopped soul
sample" over "samples."

- **Genre / subgenre:** pop, synth-pop, dream pop, indie rock, post-punk, garage
  rock, boom bap, trap, lo-fi hip-hop, neo-soul, contemporary R&B, house, techno,
  trance, drum and bass, ambient, folk, Americana, country, bluegrass, jazz,
  smooth jazz, bossa nova, metalcore, cinematic orchestral, afrobeats, reggaeton,
  city pop.
- **Tempo / energy:** slow, ballad tempo, mid-tempo, upbeat, driving, frenetic,
  or an approximate BPM ("~90 BPM" — Suno treats this as guidance, not a lock).
- **Instruments:** acoustic/electric guitar, fingerpicked guitar, piano, Rhodes,
  analog synth, pad, 808 bass, upright bass, brass section, strings, pedal steel,
  banjo, vinyl-crackle drums, four-on-the-floor kick, hand percussion.
- **Vocal style:** warm/bright/dark/breathy/raspy/smooth tone; falsetto, belt,
  whisper, vibrato; soulful, conversational, anthemic, spoken-word; male, female,
  androgynous, choir, harmonized.
- **Production:** lo-fi, polished, raw, overdriven, clean, warm analog,
  reverb-heavy, dry, spacious, wall-of-sound, intimate.
- **Mood:** melancholic, euphoric, aggressive, dreamy, dark, triumphant, tender,
  menacing, nostalgic, defiant.
- **Era (optional anchor):** 60s, 70s, 80s, 90s grunge, 2000s pop, vintage,
  modern. Era markers help Suno pick period-correct production conventions.

### Genre confidence — set expectations accordingly
- **High confidence (reliable):** pop, rock and its subgenres, hip-hop/trap,
  EDM/house/techno, R&B/soul, country, folk, jazz. Suno renders these
  convincingly; pop is its strongest and its default if genre is left vague.
- **Medium (usable with guidance):** metal (extreme vocals are hit-or-miss),
  classical/orchestral (basic arrangements fine, complex counterpoint weak),
  Latin, afrobeats, K-pop/J-pop.
- **Low (expect iteration):** avant-garde/noise, non-Western traditional forms
  (gamelan, raga, throat singing), pure sound design. Training data skews heavily
  Western, so these are approximations — lean on higher Weirdness and more takes.

---

## 3. The descriptor sweet spot — the single biggest lever

**4–9 descriptors, with 4–7 as the reliable sweet spot. This is the most
important rule in the whole skill.**

- **Too few (1–2):** "rock, energetic" → Suno fills every unspecified dimension
  with its most popular default. Ten generations sound unrelated to each other.
- **Sweet spot (4–7):** each descriptor constrains one dimension. Generations
  share a recognizable sonic identity; only melody and arrangement vary.
- **Upper end (8–9):** workable *only* if every descriptor still constrains a
  distinct dimension without conflicting. A tight 8 like "dark alt-pop, moody
  R&B, breathy close-mic female vocals, deep sub bass, slow trap drums, eerie
  piano, cinematic reverb, toxic romantic atmosphere" holds together; the moment
  two descriptors start fighting, drop one.
- **Too many (10+):** Suno can't satisfy all constraints at once, so it partially
  honors each. Descriptors start to conflict ("reverb-heavy" vs "lo-fi",
  "145 BPM" vs "1960s Detroit") and the output sounds confused, not specific.

When tempted to add a tenth descriptor, replace a weaker one instead. Aim for a
prompt that reads like a producer wrote it — specific across genre, vocal, energy,
instrumentation, production, and mood — never something vague like "emotional pop
song" or "sad song with a good beat."

---

## 4. What does NOT work in the Style field

- **Named artists** — unreliable and often filtered. Don't write a real artist's
  name or "in the style of [artist]" in the field; use descriptive equivalents.
  (Also a copyright guardrail — see SKILL.md.)
- **Mixing engineer jargon** — "sidechain compression on the kick" is ignored;
  Suno doesn't interpret technical mix parameters.
- **Exact BPM as a lock** — treated as approximate.
- **Section-specific direction** — "whispered bridge" or "acoustic first verse"
  in the Style field blurs into the whole song. Put it in that section's header
  instead (`[Bridge: whispered]`); v6 reads section headers reliably.
- **Negative instructions in the Style field** — "no drums" is unreliable here.
  Use the dedicated **Exclude** field under Advanced Options for unwanted
  elements, the **Instrumental** toggle for vocal removal, or metatags for
  section-level control. (Negative phrasing like "no autotune" / "no reverb wash"
  does tend to push toward a rawer result, so it's worth trying in Exclude.)

---

## 5. Creative Sliders

These shape interpretation, not content. Suggest settings; the user adjusts them
in Suno's UI. Think low / mid / high rather than exact numbers.

- **Weirdness** (safe ↔ chaos): low for commercial, conventional results and
  strict genres; higher for experimental work and genre blends. High Weirdness
  trades coherence for surprise.
- **Variety** (new in v6): how different each take is from the others. Low when
  the prompt is precise and you want takes you can compare fairly; higher when
  you're still exploring and want a wider spread of ideas per credit.
- **Style Influence** (loose ↔ strong): how much authority the Style prompt has.
  It defaults to the middle, which means half the pull of a carefully written
  prompt is given away. Raise it when the prompt is precise; leave it mid when
  you want Suno to interpret.
- **Audio Influence**: appears only when uploading or recording audio. Higher =
  closer to the uploaded audio.

**Starting points by genre:**

| Genre | Model | Weirdness | Variety | Style Influence |
|---|---|---|---|---|
| Radio pop, R&B/soul, country | v6 | low | low | high |
| Hip-hop, trap, drill | v6 | low–mid | low–mid | mid–high |
| Indie, alt, rock | v6 | mid | mid | mid |
| Genre-switch, blends, experimental | v6-wild | mid–high | mid–high | mid |
| Sketching / testing a lyric | v6-mini | low | mid | mid |

Change **one slider at a time** between runs, or you can't tell what moved the
result. If output is boring, raise Weirdness (or switch to v6-wild). If it
wanders from the brief, raise Style Influence. If takes are all over the place,
lower Variety.

---

## 6. The generate-then-edit loop

The old loop was "reroll until lucky." With v6 the loop is: find the right
*sound* by generating, then get to a finished *song* by editing.

1. **Generate in batches.** Run the prompt at least twice (four takes). The two
   takes of a single run can differ more than a deliberate prompt change does,
   so one take tells you almost nothing about whether the prompt works.
2. **Judge across takes.** If most takes miss the same way, the prompt is the
   problem — change one or two descriptors or one slider and run again. If the
   takes vary and one is close, the prompt is fine — stop generating.
3. **Pick the best take** by the thing that's hardest to fix: the chorus melody
   and the overall sound. Lyrics, single words, and arrangement details can be
   fixed later; a weak hook melody usually can't.
4. **Edit in place.** Use plain-language edits on that take — one section or one
   change at a time — instead of regenerating the whole song (see §7).
5. **Swap lyrics surgically.** If a word is mispronounced or a line doesn't land,
   change just that lyric in the editor rather than rerolling.
6. **Extend only if needed.** v6 songs already run longer; extend to add a
   missing section, starting the extension with a directed section tag.
7. **Finish.** For further work, export WAV or open the song in Studio (MIDI,
   effects, multitrack). MP3 for sharing.

**Front-load prompt precision.** Most credits are spent finding the sound in
steps 1–2. A tight prompt and directed section headers up front save far more
than fast, vague rerolling.

---

## 7. Edit-command patterns

Good edit commands are short, name the section, make one change, and say what to
keep. Write them so the user can paste them straight into Suno's editor.

| Problem | Edit command pattern |
|---|---|
| Chorus doesn't hit | `Make the chorus bigger: add doubled vocals and fuller drums, keep the melody.` |
| Verse too busy | `Strip verse 1 down to vocal and guitar only, keep the lyrics and tempo.` |
| Bridge doesn't contrast | `Make the bridge quiet and sparse, piano and vocal only, then build back into the last chorus.` |
| Final chorus same as the others | `Lift the final chorus: key change up, add backing vocals, keep the lyrics.` |
| Switch section doesn't switch | `Turn the second half into hard drill: sliding 808s, fast hi-hats, aggressive rap delivery, keep the first half as is.` |
| Mispronounced word | `Replace "<word>" in the second verse with "<simpler word>", keep everything else.` |
| Ending trails off | `End the song cleanly after the last chorus with one held note, no fade.` |
| Wrong vocal feel in one section | `Sing the bridge in a breathy, half-whispered voice, keep the instrumental.` |

Anti-patterns: "make it better," "more emotional," several changes in one
command, or edits that contradict the Style prompt (fix the prompt instead).

---

## 8. Troubleshooting table

| Symptom | Likely cause | Fix |
|---|---|---|
| Output ignores the Style prompt | Competing descriptors, Weirdness too high, Style Influence at default | Cut to 4–5 core descriptors; lower Weirdness; raise Style Influence |
| Wrong genre dominates | Primary genre listed too late | Put the dominant genre first |
| Every take sounds different | Variety high, or prompt too loose | Lower Variety; tighten descriptors |
| Technically fine but generic | Model playing it safe | Try v6-wild before adding descriptors; raise Weirdness a step |
| One section is wrong, rest is good | Normal take variance | Edit that section in place — don't regenerate |
| Section direction ignored | Direction is in the Style field, not the header | Move it into that section's tag: `[Verse 2: ...]` |
| Song ends abruptly | No `[Outro]` | Add `[Outro]` or `[End]`, or edit the ending |
| Song won't stop / trailing audio | Suno filling length | Add `[End]` after the final section |
| Vocals sound thin or robotic | Free-tier model (v6-mini) | Use v6 for the final version |
| Metatags sung as lyrics | Bracket/syntax typo | Ensure exact `[Tag]` square-bracket form |
| Inconsistent voice across songs | No saved Voice | Record or save a Voice and reuse it |
| Instrumental has vocal artifacts | Style implies vocals | Toggle Instrumental + add `[Instrumental]` |
| Genre fusion sounds watered down | v6 normalizing the blend | Switch to v6-wild; lead with the dominant genre |
| Lyric rejected or mangled | Filter: slur, explicit sexual detail, real person's name | Rewrite the line; see SKILL.md "Register and explicitness" |
