# Songwriting Craft (for AI Vocals)

Good Suno output still needs good songs. Structure tags tell Suno *where* the
chorus is; this file is about making the chorus *worth* repeating. It also covers
the quirks of writing for a singer that is actually a model.

## Contents
1. Song forms
2. The hook
3. Prosody — making words sing
4. Rhyme
5. Point of view & lyrical specificity
6. Sounding human, not machine (the AI-tell graveyard)
7. Titles
8. Genre-specific lyric notes
9. Writing for an AI singer (pronunciation traps)

---

## 1. Song forms

Pick a form before writing. The most reliable, and the structures Suno is
trained hardest on:

- **Verse–Chorus (pop/rock standard):**
  Intro · V1 · Chorus · V2 · Chorus · Bridge · Chorus · Outro.
  The workhorse. Suno's training is pop-weighted, so this is the "stickiest"
  structure and the safest default.
- **AABA (32-bar, classic/jazz/standards):** two verses, a contrasting bridge,
  return to the verse. Good for ballads and timeless feels.
- **Verse–Refrain (folk/singer-songwriter):** narrative verses ending in a
  repeated line rather than a big chorus. Intimate, story-driven.
- **Hip-hop:** Intro · Verse (16 bars) · Hook · Verse · Hook · Bridge/Verse ·
  Hook · Outro. The hook carries the song; verses carry the content.
- **EDM/electronic:** Intro · Build · Drop · Breakdown · Build · Drop · Outro.
  Energy architecture matters more than verse/chorus lyrics; lyrics are often
  sparse vocal hooks.

Keep most songs to 2.5–4 minutes and 2–3 distinct sections of lyrics. AI vocals
and listeners both reward tight, repeating structure over sprawl.

---

## 2. The hook

The hook is the line (and melody) people remember. It usually lives in the
chorus or, in hip-hop/dance, is the chorus.

- **Make it concrete and repeatable.** One clear image or idea, not three.
- **Keep chorus lyrics identical on every repeat** — this is both good songwriting
  and the trigger for Suno to repeat the melody (see metatags reference).
- **Title-drop.** The strongest hooks contain the song title; it makes the track
  memorable and self-naming.
- **Contrast verse and chorus.** If verses are wordy and low, make the chorus
  open, high, and spacious. Suno mirrors lyrical density in its melodic phrasing.

---

## 3. Prosody — making words sing

Prosody is the fit between words and music: stressed syllables landing on strong
beats, line lengths that breathe. It's what separates lyrics that sing from
lyrics that read like a paragraph.

- **Match syllable counts across parallel lines.** Verse lines that mirror each
  other in length (roughly equal syllables) give Suno a consistent rhythmic grid
  to set. Wildly uneven lines force awkward cramming or stretching.
- **Put natural stress on the downbeat.** Say the line out loud; the words you'd
  naturally emphasize should be the ones that want to land on the beat. "beTWEEN
  the LINES" sings; fighting the natural stress sounds forced.
- **Leave room to breathe.** End lines on open vowels for held notes; use shorter
  lines where you want space. Don't pack every bar full.
- **Front-load the emotional word.** The most important word in a line often
  works best at the start or end, not buried in the middle.

A practical check: read each section aloud in rhythm. If you stumble, Suno will
too.

---

## 4. Rhyme

- **Perfect rhyme** (night/light) feels resolved and classic. **Slant rhyme**
  (home/alone, time/mind) feels modern and less sing-songy. Mixing them keeps
  things from sounding nursery-rhyme simple.
- **Common schemes:** AABB (couplets — punchy, simple), ABAB (alternating —
  smoother, more sophisticated), ABCB (only lines 2 and 4 rhyme — natural,
  understated, great for folk/narrative).
- **Don't sacrifice meaning for rhyme.** A strong near-rhyme that keeps the line
  honest beats a perfect rhyme that forces a clumsy phrase. Listeners forgive
  slant rhymes; they notice nonsense.
- **Internal rhyme** (rhymes inside a line) adds momentum and is central to most
  rap flows.
- **Multisyllabic rhyme chains** — rhyming whole 2–3 syllable clusters and
  sustaining the same sound across several consecutive lines — make a dense
  section feel relentless and deliberate rather than random. This is the single
  biggest lever for a fast/rap section; see `genre-switch.md` for a worked
  example.

---

## 5. Point of view & lyrical specificity

- **Pick a POV and hold it.** First person (intimate), second person (direct,
  conversational), or third person (narrative). Switching mid-song without reason
  reads as a mistake.
- **Specific beats generic.** "The coffee went cold on the windowsill" lands
  harder than "I was sad that day." Concrete sensory detail in verses, broader
  emotional payoff in the chorus, is a reliable pattern.
- **Show the feeling through image and action;** let the chorus name it. Verses
  that explain the emotion outright leave the chorus nowhere to go.

---

## 6. Sounding human, not machine (the AI-tell graveyard)

Technical formatting is worthless if the words read like a machine wrote them.
The goal of every lyric is to feel like a specific person wrote it from lived
experience. Two halves: avoid the tells, and use the techniques.

> This section is the craft background. The **operational** versions live in two
> companion files you should actually run a draft against: `human-lyrics.md` (the
> Human Lyric Gate, Concrete Detail Rule, Spoken-Language Test, Hook Test) and
> `anti-ai-cliches.md` (the full, current blocklist of phrases and rhyme pairs).
> When they go deeper than the summary below, defer to them.

**Red-flag imagery — the AI cliché graveyard.** These words and images are so
overused by AI lyric generators that they instantly signal machine-written
content. They aren't literally forbidden, but if you reach for one, treat it as a
signal you're being generic — replace it with something specific and earned:
*neon, shadows, whispers, echoes, flames/fire (as a passion metaphor),
shattered, crumbling, unraveling, tapestry, canvas, ocean/waves (as lazy emotion
metaphors), stars/constellations, scars, fortress/walls (around the heart),
ignite/spark, ethereal, embers,* and anything in the *digital/cipher/code/
algorithm/neon-frontier/horizon* family. Stacking abstract metaphors that don't
connect to anything real is the deeper tell underneath the word list.

**Structural tells to avoid:** every line the same length and rhythm; perfect
end-rhyme on every couplet; abstract emotion with zero concrete detail; lyrics
that summarize feelings instead of showing them; verses that read like
motivational posters; "you know that feeling when…" universals; a tone so
consistent there's no emotional messiness.

**Techniques that make lyrics human:**
- **Show, don't summarize.** Not "I was heartbroken" but "I still flinch when
  a blue Corolla pulls into the lot." The concrete image carries the
  feeling.
- **Mundane specificity.** Name a real place, brand, street, or small action
  that belongs to *this* song's world. Oddly specific reads as true — but avoid
  the stock pseudo-specific images every AI writer now uses (see
  `anti-ai-cliches.md` §5).
- **Conversational phrasing.** Hit songs sound like someone talking, not writing
  poetry — contractions, fragments, the way people actually speak: "I dunno,
  maybe I should've called," "God, I hate that I still check your page."
- **Emotional contradiction.** Real people feel opposite things at once: "I don't
  miss you, I miss who I was when I was with you." Admit the unflattering truth,
  not just polished sadness.
- **Develop, don't repeat.** Verse 2 should deepen, subvert, or advance what
  Verse 1 set up — new detail, not the same emotion restated.

---

## 7. Titles

The title is the first impression and the thing that sticks. Real hit titles are
short, conversational, and human — usually 1–4 words, and most current hits put
the title inside the chorus so the song names itself.

**Patterns that work:** short and punchy ("Stay," "Flowers"); conversational
phrases ("Don't Start Now," "As It Was"); emotionally direct ("Happier Than
Ever"); specific and unexpected ("Watermelon Sugar," "Cardigan"); one weighty
word ("Royals," "Toxic"); a question or fragment ("What Was I Made For?").

**The test:** would a real person say this to a friend describing the song? "It's
called 'drivers license'" sounds real; "it's called 'Luminous Descent into
Fractured Memories'" does not. Pull the title from the hook or a standout line.

**Title red flags (instant AI tells):** sci-fi/fantasy compound nouns ("Neon
Frontier," "Digital Dreams," "Quantum Heart"); [Adjective] + [Abstract Noun]
formulas ("Crimson Solitude," "Velvet Silence," "Midnight Reverie"); overwrought
metaphor titles ("Ashes of Tomorrow," "Echoes of Oblivion"); anything that reads
like a fantasy-novel chapter or an AI image prompt.

---

## 8. Genre-specific lyric notes

Quick guidance on what each genre's lyrics need. Match the language to the lane.

- **Hip-hop:** flow and cadence first — lyrics must be *rappable*, not just
  readable. Internal rhyme and wordplay over neat end-rhymes; real cultural
  detail; verse-centric with a simple repeatable hook; ad-libs essential.
- **Trap:** dark, minimal, riding the beat. Repetition is a feature; short
  phrases with space; melodic (sung) or percussive (hard); ad-libs fill the gaps.
- **Pop:** chorus is king — immediately singable. Universal feelings in specific,
  conversational language; pre-chorus builds, post-chorus extends the high;
  bridge delivers the twist.
- **Indie pop:** imagery-driven and slightly poetic but still conversational;
  imperfect rhyme and unconventional structure are assets; small moments over
  grand declarations; wry, understated.
- **R&B:** intimate and sensual; fewer words per line to leave room for melisma
  and runs; second-person address ("you," "baby"); romantic specificity.
- **Soul:** emotionally raw, testimony-style; gospel-influenced call-and-response;
  can be more verbose and narrative; repetition for emphasis, not filler.

---

## 9. Writing for an AI singer (pronunciation traps)

Suno sings what it sees, phonetically. A few things to watch:

- **Numbers and symbols:** write "twenty twenty-six," not "2026"; "and," not
  "&"; "percent," not "%". Digits get read unpredictably.
- **Acronyms:** spell out how you want them sung — "en-why-see" vs "N.Y.C." vs
  "New York City."
- **Ambiguous spellings:** homographs like "tears" (crying vs ripping) or "live"
  (verb vs adjective) may be sung the wrong way. Rephrase if it matters.
- **Made-up words and heavy slang:** sound them out or expect odd results.
- **Stylized spelling for delivery:** lengthening a vowel ("staaay") can coax a
  held note; use sparingly — overdoing it confuses the model.
- **Punctuation shapes phrasing.** Commas and line breaks create natural pauses;
  use them to control where the singer breathes. Ellipses can suggest a trailing
  delivery.

When in doubt, read the lyric aloud exactly as spelled. If you'd mispronounce it,
so will Suno — respell it phonetically.
