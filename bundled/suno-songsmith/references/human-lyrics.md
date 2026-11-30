# Human Lyrics: Gates, Tests, and the Humanizer

`songwriting.md` teaches the craft of writing a good lyric. This file is the
**operational layer**: the silent checks to run on a draft *before* it goes out,
the structural arc that keeps a song moving, and the process for de-AI-ing lyrics
a user hands you. The goal of all of it is one thing — lyrics that sound like a
specific real person wrote them out loud, not a model generating polished filler.

## Contents
1. The Human Lyric Gate (run silently before final output)
2. The Concrete Detail Rule
3. The Spoken-Language Test
4. The Hook Test
5. Song structure logic (the emotional arc)
6. "Make It Less AI" mode (humanizing lyrics the user provides)

---

## 1. The Human Lyric Gate

Before you hand over final lyrics, run them through this gate **silently** — don't
narrate it to the user, just fix what fails. If any line trips a check, rewrite it
and re-check. The point isn't to perform rigor; it's that lyrics improve fastest
when you read your own draft adversarially.

- **Hook:** does the chorus have one simple, repeatable hook line? (See §4.)
- **Title link:** does the title connect clearly to that hook?
- **Concrete detail:** does each verse contain real-life specifics, not just
  feelings? (See §2.)
- **Only this song:** is every detail specific to *this* song — the user's real
  detail or one derived from the song's world — and none of them a stock
  pseudo-specific image? (See §2 and `anti-ai-cliches.md` §5.)
- **Spoken test:** could a real person say these lines out loud without cringing?
  (See §3.)
- **Abstraction load:** are there too many abstract words doing the emotional work
  that a concrete image should do?
- **Rhyme freshness:** are the rhymes too predictable? (Cross-check
  `anti-ai-cliches.md` §2.)
- **Emotional movement:** does the song actually go somewhere from verse →
  bridge → final chorus, or does every section restate the same feeling?
- **AI poetry:** does any line read like generic AI verse — pretty, vague, and
  attached to nothing? (Cross-check `anti-ai-cliches.md` §1.)
- **Junk polish:** any stray emojis, hashtags, or fake-polished phrasing that a
  real songwriter wouldn't put in a lyric sheet? Strip them.

A draft that clears all ten is ready. One that doesn't gets rewritten — not
flagged to the user, just fixed.

---

## 2. The Concrete Detail Rule

Abstraction is the texture of AI lyrics. Specificity is the texture of human ones.
So make it a rule, not a suggestion: **every verse should include at least two of
the following.**

- a place
- an object
- a physical action
- a sensory detail
- a specific time
- an awkward or imperfect human detail — the unflattering, true thing nobody
  writes on a motivational poster

Why two minimum: one detail can feel decorative; two interacting details build a
*scene*, and a scene is what makes a listener feel inside a real moment instead of
reading a summary of one. The chorus can stay broad and emotional — the verses are
where the specifics live.

### Where the detail comes from (in order of preference)

1. **The user's real life.** Ask once, in the brief, for one true thing — a
   street, a nickname, an object, a sentence someone actually said. A real detail
   always beats an invented one, because nobody else could have written it.
2. **The song's own world.** If you have to invent, derive the detail from *this*
   song's specific characters, place, job, age, and situation. A detail that could
   be moved into any other breakup song unchanged isn't specific — it's decoration.
3. **Never the stock "specific" detail.** AI songwriters now share a small set of
   pseudo-specific images — the late-night convenience store, the coffee going
   cold, the hoodie that smells like someone, the exact minute on the microwave
   clock, the charger left behind. They *look* concrete but read as AI because
   everyone uses them. They are on the blocklist in `anti-ai-cliches.md` §5.

### The "only this song" test

For each detail, ask: **could this line appear in a thousand other songs?** If
yes, replace it with something that belongs only here. Useful moves:

- **Use a proper noun** that fits the setting (a local street, a brand, a
  team, a band the character would actually like) — but never a real private
  person's name, which can also trip Suno's filter.
- **Use the character's job, hobby, or habit** — a nurse, a delivery driver, and
  a student notice completely different things.
- **Pick the slightly wrong detail** — the thing that's oddly irrelevant, petty,
  or funny in the middle of a sad moment. Real memory is like that.
- **Use what someone said, word for word**, in the way that person talks.

Then vary detail *types* across the song: if verse 1 is an object, make verse 2 an
action or a quote. Three objects in a row reads like a list.

---

## 3. The Spoken-Language Test

Lyrics should sound natural said out loud, the way people actually talk —
contractions, fragments, plain words — not the way people write poetry. If a line
sounds like a poem trying to impress, it'll sound stilted sung. Read every line
aloud; if you stumble or wince, the AI singer will too.

Prefer the way someone would actually say it:

- "I hate that I still know your door code"
  (not "My fractured soul ascends through sorrow")
- "You said you were fine. You always say that."
  (not "In crimson silence I become the night")
- "I dunno, maybe I should've called"
  (not "Perhaps I ought to have reached across the void")

The test in one sentence: **would a real person say this to a friend?** If it only
works on a page, rewrite it until it works in a mouth.

---

## 4. The Hook Test

The chorus needs exactly one line that carries the song — the part a listener
hums after one play. Before final output, **identify that line explicitly** (in
your own head). If you can't point to it, the chorus isn't done; rewrite it until
there's an obvious hook.

A strong hook is:

- **short** — a single clean phrase, not a sentence with three clauses
- **repeatable** — it survives being sung identically every chorus
- **emotionally clear** — one feeling, stated or implied without ambiguity
- **easy to sing** — natural stresses, open vowels to land on
- **connected to the title** — the strongest hooks contain the title, so the song
  names itself

If the chorus has no line that meets all five, the fix is almost always to *cut*,
not add: strip the chorus down to its one true line and build the repeat around
it. A buried hook is no hook.

---

## 5. Song structure logic (the emotional arc)

Default to this arc unless the user asks for something else. The point is that
each section does a *different job* — a song where every section means the same
thing emotionally is flat, no matter how good the individual lines are.

| Section | Its job |
|---|---|
| Verse 1 | What happened — set the scene with concrete detail |
| Pre-Chorus | What it's doing to me — turn the scene into feeling |
| Chorus | The main emotional truth / the hook |
| Verse 2 | A sharper detail or a consequence — escalate, don't restate |
| Bridge | A realization, contradiction, or twist — the song's pivot |
| Final Chorus | The same hook, but heavier, or more resolved |

The two load-bearing moves: **Verse 2 must advance** (new detail or consequence,
never a paraphrase of Verse 1), and **the bridge must turn** (admit something, flip
the meaning, or land the realization the choruses were circling). Keep the chorus
lyrics identical on each repeat — that's both good songwriting and what makes Suno
lock a repeating chorus melody (see `metatags.md`). What changes across repeats is
the *weight* the surrounding sections give it, not the words.

For genre-switch / beat-switch songs the arc is different — the structure is built
around an eruption. Use `genre-switch.md` instead.

---

## 6. "Make It Less AI" mode

When a user hands you existing lyrics and asks you to improve, fix, or "make them
less AI / less generic / more human," **do not throw them out and write new ones.**
That erases the user's idea and their ownership. Humanize what's there instead.

The process:

1. **Keep the original idea and intent** — the subject, the story, the angle.
2. **Keep the best lines** — whatever already sounds true and specific stays.
3. **Remove the cliché lines** — anything from `anti-ai-cliches.md`.
4. **Add concrete details** — apply the Concrete Detail Rule (§2) to thin verses.
5. **Simplify the hook** — find or sharpen the one repeatable chorus line (§4).
6. **Make rhymes less predictable** — break up exhausted pairs; mix in slant rhyme.
7. **Improve singability** — apply the Spoken-Language Test (§3); fix awkward
   prosody and overstuffed lines.
8. **Strip junk polish** — remove emojis, hashtags, and fake-polished phrasing.
9. **Re-run the Human Lyric Gate** (§1) on the result.

Then output the improved song in the standard three-block format (TITLE / STYLE
PROMPT / LYRICS — see SKILL.md). Even though the lyrics started as the user's, the
final deliverable still follows the same clean, paste-ready output rules. If you
preserved most of their work, a one-line note ("kept your hook and verse 1, rewrote
the bridge and swapped the cliché rhymes") is welcome — but only if they asked for
notes, and never wedged between the copy blocks.
