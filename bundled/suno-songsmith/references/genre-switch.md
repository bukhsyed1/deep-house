# Genre-Switch / Beat-Switch Songs

A genre switch (e.g. soft pop that erupts into a fast rap, or vice versa) is one
of the most striking things Suno can do — and one of the hardest to land. The
difference between a gimmick and a great one is whether the switch is **earned**.
This file is the method for writing them. Read it whenever the user wants a song
that changes genre, a "beat switch," a half-and-half song, or a track that
"starts X and turns into Y."

## Contents
1. The core principle
2. Step 1 — emotion before genres
3. Step 2 — a metaphor that holds both halves
4. Step 3 — the skeleton
5. Step 4 — writing the soft side
6. Step 5 — writing the hard/fast side
7. Step 6 — engineering both transitions
8. Step 7 — making Suno actually perform the switch
9. Reusable checklist

---

## 1. The core principle

**The second genre must be the moment the feeling breaks open** — it should *be*
the climax of the song, not decoration. A switch works only when the song gives
it an emotional reason to happen. Find a concept that genuinely *needs* two modes
to express it, and the switch becomes inevitable rather than arbitrary.

---

## 2. Step 1 — emotion before genres

Don't start from "pop and rap." Start from a feeling with a **breaking point** —
something that builds from calm to eruption:

- composed → overwhelmed
- holding it together → falling apart
- sweet → unhinged
- quiet → can't shut up

Then assign the two halves: the **surface** is the softer/slower genre; **what's
underneath** is the faster/harder genre. Same emotion, two volumes.

---

## 3. Step 2 — a metaphor that holds both halves

The strongest switch songs hang on a single image that describes **both the theme
and the structure**. A title like "Overflow" describes the emotion (too much
feeling) *and* the shape of the song (it fills up, then pours out fast), and
becomes the chorus hook.

**The test:** can your title explain why the song speeds up halfway through? If
yes, you have the right concept.

---

## 4. Step 3 — the skeleton

A reliable structure for a soft→hard switch:

| Section | Job |
|---|---|
| Intro | Establish the calm, intimate mood |
| Verse 1 → Pre-Chorus → Chorus | Build the soft world; plant the metaphor |
| Verse 2 | Raise the pressure — hint the surface is cracking |
| Build | The pot boiling: short, repeating, accelerating lines |
| Beat Switch (hard section) | The eruption — the climax |
| Pre-Chorus (return) | The snap back — instant release |
| Chorus + Outro | Resolution; the feeling is finally out |

The two load-bearing moments are the **Build** (just before the switch) and the
**snap back** (just after). They're what make the switch feel like a release
instead of a random gear-grind.

---

## 5. Step 4 — writing the soft side

- **Specific, sensory images**, not abstractions ("a slow Sunday morning," "soft
  light through the window").
- **State the emotion plainly** — pop melodies carry simple language well.
- **A hook you can repeat** — the chorus is the simplest, catchiest part.
- **Plant the pressure early.** Even in calm sections, drop lines hinting at the
  coming eruption ("something inside me building up underneath") so the switch
  feels inevitable.

---

## 6. Step 5 — writing the hard/fast side

The fast section lives or dies on rhyme density. Three techniques do the work:

1. **Internal rhyme** — rhymes *inside* the line, not just at the end.
2. **Multisyllabic rhyme chains** — rhyme whole 2–3 syllable clusters and
   *sustain the same sound across several consecutive lines*. This is the
   headline move; the repetition is what makes a fast verse feel relentless and
   intentional. Example (note the repeated *-ush…-it* cluster every line):
   > stuck in the **rush of it**, look at it / I'm a glutton for **punishment** /
   > I'm thinkin' 'bout **touchin' it** / hooked on the buzz, I'm a **lush off it**
3. **Breathless momentum** — high word count per bar, few pauses, so it sounds
   like thoughts outrunning the mouth.

Two rules: **keep it on-theme** (the hard section is the *same feeling* as the
soft one, just unfiltered), and **escalate** (start the fast part relatively
controlled and let it get wilder — for a long version, split into Part 1 and a
faster Part 2 to make the climb obvious).

---

## 7. Step 6 — engineering both transitions

Transitions are directional: **ramp in, cut out.**

- **Into the hard section** — a short build of shrinking, repeating lines with
  rising urgency, so the listener feels the ramp coming:
  > It's coming up, it's coming up / Faster now, can't hold it up / Faster now,
  > faster now— / (Here it comes)
- **Out of the hard section** — don't ease out, *cut* out. Drop straight from the
  frantic section into a soft line mid-thought. That whiplash is what makes the
  release land.

---

## 8. Step 7 — making Suno actually perform the switch

**A) Style prompt:** describe the **dominant** genre, **explicitly name the
switch**, and give a BPM. Example:
> Warm retro pop-rock that breaks into a dramatic mid-song beat switch — a hard,
> fast double-time hip-hop section — then snaps back to the soaring pop chorus.
> Pop sections ~92 BPM, rap break double-time.

**B) Metatags do the structural work.** A loud, descriptive section tag triggers
the flip:
> `[Beat Switch - fast rap, double-time, aggressive, breathless]`

**Reality checks (set these expectations with the user):**
- **Use v6-wild** for genre switches. Plain v6 tends to smooth a blend into one
  genre; wild is built for exactly this kind of jump. Weirdness and Variety
  mid–high, Style Influence mid.
- Genre switches are the single hardest thing for Suno — generate **4–6 takes**
  to land a clean flip; it won't reliably happen first try.
- If it won't speed up, make the tag louder: `[HARD BEAT SWITCH] [very fast
  double-time rap]`.
- **If one take has a great soft half but a weak switch, edit — don't reroll.**
  Keep the take and use a plain-language edit on the switch section, e.g.
  `Turn the beat switch into fast double-time hip-hop with hard drums and an
  aggressive rap delivery, keep the first half and the final chorus as they are.`
- If it still ignores the switch, generate the hard section as its own clip and
  extend or replace the section in the editor.
- Never put real artist names in the Style box — Suno filters them. Describe the
  sound instead.

---

## 9. Reusable checklist

1. Pick an emotion with a **breaking point** (calm → eruption).
2. Assign **surface = soft genre**, **underneath = hard genre**.
3. Find a **one-word metaphor** that explains both the theme and the speed-up.
4. Structure: establish soft world → raise pressure → **build** → switch →
   **snap back** → resolve.
5. Soft sections: warm, specific, simple; plant the pressure early.
6. Hard section: internal + **multisyllabic** rhyme, breathless, on-theme,
   escalating.
7. Transitions: **ramp in, cut out.**
8. For Suno: v6-wild, dominant genre + named switch + BPM in the Style box,
   loud section tags in the lyrics, generate many takes, then fix the switch
   with an edit instead of rerolling.

The magic isn't the switch itself — it's making the listener feel *why* the song
had to change.
