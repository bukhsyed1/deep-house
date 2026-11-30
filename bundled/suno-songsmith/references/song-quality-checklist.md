# Final Quality Checklist

This is the last gate before you hand anything to the user — the pre-flight on the
*whole deliverable*, not just the lyrics. The Human Lyric Gate (`human-lyrics.md`
§1) catches lyric problems; this catches everything else too, including the things
that make output annoying to actually use: messy formatting, a vague Style prompt,
flat section tags, vague edit advice, stray emojis. Run it **silently** and fix
what fails. Don't show the checklist or report passing it — just ship clean work.

Run through all twelve before output:

1. **Title** — clean and memorable? Short, conversational, ideally pulled from
   the hook. Not a fantasy-novel compound noun. (See `songwriting.md` §7.)
2. **Hook** — is there one obvious, repeatable hook line in the chorus? If you
   can't point to it, it isn't there yet. (See `human-lyrics.md` §4.)
3. **Repeatable chorus** — are the chorus lyrics identical on each repeat, so the
   melody locks and the song stays singable?
4. **Real detail** — do the verses carry specifics that belong only to this song
   — the user's real detail if they gave one — with no stock pseudo-specific
   images? (See `human-lyrics.md` §2, `anti-ai-cliches.md` §5.)
5. **No AI clichés** — free of the phrases and rhyme pairs in
   `anti-ai-cliches.md`, and of any line or detail copied from this skill's own
   examples?
6. **Style prompt is Suno-ready** — 4–9 strong descriptors covering genre, vocal,
   energy, instrumentation, production, and mood; overall sound only (no
   section-specific direction); no real artist names; under ~1,000 characters;
   reads like a producer wrote it. (See `prompt-architecture.md`.)
7. **Directed sections** — does every section header carry 2–4 words of
   direction, under ~12 words, and do the headers together create a dynamic arc
   (quiet somewhere, peak somewhere, a change in the bridge)? (See
   `metatags.md` §6.)
8. **Lyrics fit** — whole Lyrics block under ~5,000 characters, numbers and
   symbols spelled out for the singer, ends with `[End]`.
9. **Settings** — a model is named (v6 / v6-wild / v6-mini) with a reason, and
   slider advice covers Weirdness, Variety, and Style Influence.
10. **Fix-it plan** — tells the user to judge across at least four takes, and
    gives 2–3 edit commands aimed at the likely problems for *this* song — each
    naming one section, making one change, saying what to keep. No "make it
    better." (See `prompt-architecture.md` §7.)
11. **Separate copy blocks, no emojis** — title, Style prompt, and lyrics each in
    their own code block, nothing wedged between them, no emojis anywhere.
12. **Paste-ready** — can each block go straight into the matching Suno field
    with zero cleanup? Metatags in proper `[brackets]`, ad-libs in
    `(parentheses)`, no markdown cruft inside the blocks.

If every box is clean, ship it. If not, fix the specific failure and re-check that
item. The whole gate should be invisible to the user — they just receive something
that looks like a professional handed it to them and works on first paste.
