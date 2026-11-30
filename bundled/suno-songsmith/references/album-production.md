# Album Production

Scaling from one track to a body of work. An album isn't a playlist of unrelated
generations — it's a sequenced whole with a through-line. Do the concept and
sequencing work *first*, then produce each track with the per-track workflow
while holding a consistent identity across the record.

## Contents
1. Concept development
2. Building the tracklist
3. Sonic cohesion (the sound that ties it together)
4. Sequencing & pacing
5. Interludes, intros, outros
6. Per-track production within the album
7. Release checklist

---

## 1. Concept development

Start with a spine the whole record hangs on. One of:

- **Narrative / story album:** a beginning-to-end arc (a journey, a relationship,
  a single night). Each track is a scene or beat in the story.
- **Thematic album:** one subject explored from many angles (a place, an emotion,
  a question) without a strict plot.
- **Mood / sonic album:** unified primarily by feel and palette rather than a
  lyric theme — common for instrumental, ambient, or electronic records.

Lock these before writing songs:
- **The premise** in one sentence.
- **The emotional arc** — where the listener starts and where they end up.
- **The sonic palette** — genre, era, instrumentation, and production style that
  will recur (this becomes the backbone of every Style prompt).
- **Length** — an EP is 4–6 tracks (~15–25 min); a full album is 8–12 (~35–50
  min). For AI music, a tight 6–8 track record usually beats a bloated one.

---

## 2. Building the tracklist

For each track, sketch a one-line entry before writing any lyrics:

```
Track 3 — "Title" — role in the arc — tempo/energy — genre lean — emotional beat
```

Aim for **variety within unity**: the tracks should clearly belong together but
not feel like the same song nine times. Vary tempo, energy, and which instrument
leads, while keeping the core palette constant. Plan at least one obvious single
(the most immediate, hook-forward track) and one change-of-pace track (a ballad
on an up-tempo record, or vice versa).

---

## 3. Sonic cohesion

This is what makes nine separate Suno generations sound like one album. Hold a
few elements constant across every track's Style prompt:

- **Anchor descriptors:** keep 2–3 descriptors identical on every track — e.g.,
  the same production style ("warm analog production") and era ("late-70s"). Vary
  the genre lean, tempo, and lead instrument around that constant.
- **Vocal continuity:** for a single-artist feel, use one Suno **Voice** across
  the whole record — either the user's own recorded voice (strongest for
  ownership and identity) or one saved from a track they like — so the singer
  sounds like the same person throughout.
- **One model per album:** make every track on the same v6 model (v6 or
  v6-wild) so production character stays consistent. Mixing models across a
  record is audible.
- **Recurring motifs (optional, advanced):** reusing a lyric phrase, an image, or
  a melodic idea across tracks — e.g., a line from track 1 returning in the
  finale — creates a satisfying sense of a closed loop.
- **Key/tempo relationships:** adjacent tracks in compatible tempos and keys
  transition more naturally; jarring jumps can be intentional but should be a
  choice.

---

## 4. Sequencing & pacing

Track order is an artistic decision, not alphabetical. Classic principles:

- **Open strong** — track 1 establishes the sound and earns attention; it doesn't
  have to be the single, but it sets the contract.
- **Front-load a high point** — often the single lands at track 2 or 3.
- **Manage the energy curve** — don't stack all the ballads or all the bangers;
  alternate so the listener doesn't fatigue. Think of it as a wave, not a ramp.
- **Use the midpoint** — track 4–5 on a longer record is a natural place for a
  pivot, an interlude, or the emotional low point.
- **Close with intention** — the final track is the lasting impression: a
  resolution, a question, or the biggest emotional payoff.

---

## 5. Interludes, intros, outros

Short connective pieces (20–90 seconds) make a collection feel like an album:

- **Intro track:** sets mood before the first full song.
- **Interlude:** a palette-cleanser or scene-change at the midpoint — often
  instrumental, ambient, or spoken word.
- **Outro / reprise:** echoing an earlier track's motif at the end closes the
  loop.

Generate these with `[Instrumental]` structure tags and a short, atmospheric
Style prompt; they don't need full song structure.

---

## 6. Per-track production within the album

For each track, run the standard single-track workflow (Style prompt → lyrics +
metatags → deliverable → iteration), but:

- Start each Style prompt from the album's **anchor descriptors**, then add the
  2–4 track-specific ones.
- Keep the same output format per track so the user can batch-paste into Suno.
- Track which Voice, model, and slider settings (Weirdness, Variety, Style Influence) worked, and reuse them for
  consistency.

Deliver an album as: the concept summary + tracklist first, then each track's
full block, clearly numbered.

---

## 7. Release checklist

Practical steps once the tracks exist (offer these; don't assume the user wants
to release):

- **Export WAV** (Pro/Premier) for any mastering; MP3 for sharing.
- **Loudness:** streaming platforms normalize around -14 LUFS integrated; a
  consistent loudness across tracks keeps the album from lurching in volume.
- **Sequencing & gaps:** confirm track order and consistent gaps/crossfades.
- **Metadata:** title, artist name, track titles, album title, year, genre.
- **Artwork:** a single cover concept tying to the album's theme.
- **Rights reality check:** commercial use requires a Suno paid plan, and purely
  AI-generated work has limited copyright protection — adding genuine human
  creative input (original lyrics, real recorded elements, arrangement choices in
  a DAW) strengthens any ownership claim. Don't overstate what the user owns.
