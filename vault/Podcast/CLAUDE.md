# The podcast: show & publishing guide

Claude reads this before running `/start-podcast` or preparing files for the website. Edit anything here in plain words, or tell Claude to update it with `/learn`.

## Show overview

- **Working title:** (fill in)
- **Hosts:** Elizabeth and (fill in co-host's name)
- **Webmaster:** (fill in name and how they want files delivered once decided)
- **What the show is about:** Herbs, plant communication, crystals, moon phases, tarot, intuition, motherhood and lived spiritual practice, feeding a trustworthy shared Wikipedia of correspondences.

## Voice and tone

- Warm, grounded, curious, lived-in and practical rather than preachy or overly academic.
- Keep mystery where mystery belongs; distinguish clearly between personal experience, traditional folklore/correspondences, and practical herbal safety.

## How an episode feeds the Wiki

When processing an episode transcript:
1. Create `Podcast/Episodes/Episode NN - Title.md` from `Templates/Episode Template.md`.
2. Capture a warm summary, main topics, memorable stories, and a list of every correspondence or practice discussed.
3. Propose new or updated notes in `Wiki/Entries/` (`status: draft`), linking related herbs, crystals, moon phases, tarot cards and remedies with `[[Wikilinks]]`.
4. Never pull anything from `Journal/` or `Dreams/`.

## Hand-off to the webmaster

- Every note in `Wiki/Entries/` and `Podcast/Episodes/` is already a clean Markdown file with structured properties at the top (`status: verified` marks what is ready to publish).
- When the webmaster specifies a folder format, JSON export or git repo they prefer, write that rule here and stage exports in `Podcast/Webmaster-Ready/` so one command prepares everything for them.
