---
name: start-podcast
description: Turn a podcast episode (a Granola share link, pasted transcript, or an audio recording dropped in Inbox/) into a clean Episode note in Podcast/Episodes/ plus linked draft correspondence entries in Wiki/Entries/. Use whenever Elizabeth types /start-podcast, pastes a Granola link from a podcast call, or says "we just recorded an episode" or "feed this episode into our wiki".
---

# Start Podcast: turn an episode into show notes and wiki entries

Read `CLAUDE.md`, `Podcast/CLAUDE.md`, `Templates/Episode Template.md` and
`Templates/Wiki Entry Template.md` first. Never read `Journal/` or `Dreams/`.

Elizabeth is the CEO / air traffic controller. Do all technical, fetching, transcription and
filing work yourself, speak in plain everyday English, and keep questions short.

## 1. Get the episode transcript

Check what she gave you:

1. **If she pasted a Granola link or transcript:** read or fetch it directly. (If a Granola web
   link needs to be copied as text because of sign-in, tell her in one sentence where to click
   "Copy transcript" or "Copy notes" in Granola and paste it here.)
2. **If she dropped an audio file into `Inbox/` (because Granola wasn't running):**
   - Look in `Inbox/` for `.m4a`, `.mp3`, `.wav` or `.mp4` files.
   - Transcribe it yourself using Deepgram (cheapest and fastest for hour-long episodes) or
     OpenAI Whisper. If neither is set up on her computer yet, walk her through setting it up one
     tiny step at a time, save the setup so she never has to do it again, and run the
     transcription for her.
3. **If she ran `/start-podcast` with nothing attached yet:** warmly ask for the Granola link (or
   tell her she can paste the transcript or drop the audio file into `Inbox/`), plus the episode
   number or working title if she has one.

Save a read-only copy of the raw transcript in `Podcast/Sources/YYYY-MM-DD Episode NN Transcript.md`
so the original words are always safe.

## 2. Propose the plan as one numbered list (wait for her go)

Read the transcript carefully alongside existing notes in `Wiki/Entries/` (so you update existing
herbs, crystals, moon phases, tarot cards or remedies instead of creating duplicates, and never
silently contradict a `status: verified` entry).

Present **one clean, scannable report** in plain words:

1. **Episode note to create:** `Podcast/Episodes/Episode NN - Title.md` with a two-sentence
   summary and main topics.
2. **Wiki entries to create or update (numbered `1`, `2`, `3`...):**
   - Name, type (`Herb`, `Crystal`, `Moon Phase`, `Astrology`, `Tarot`, `Remedy`, `Practice`,
     `Practitioner`), whether it is *New* or *Adds to existing note*, and the exact claims or
     correspondences in one line (for example: `1. Rosemary (Herb, new draft): wisdom, clarity,
     purification; pairs with Clear Quartz`).
   - Flag anything that sounded like a joke, hyperbole or safety question so she can confirm or
     cut it before it lands in the wiki.

Ask her: *"Reply 'all good' to file all of these as drafts, tell me any numbers to skip or tweak,
and tell me if any of these should go straight to `verified`!"*

## 3. Write and link the notes

Once she approves:

1. Write the episode note in `Podcast/Episodes/` using `Templates/Episode Template.md`, filling
   `episode`, `date`, `status: drafted`, `granola-link`, `topics`, `wiki-entries` (as
   `[[Wikilinks]]`) and `summary`, plus web-ready show notes in the body.
2. Create or update each approved note in `Wiki/Entries/` using `Templates/Wiki Entry Template.md`:
   - Set `status: draft` (unless she explicitly told you to mark specific ones `verified`).
   - Connect related herbs, crystals, moon phases, tarot cards and remedies with `[[Wikilinks]]`
     in `correspondences` and in the body, and list the episode under `## Sources & Episodes`
     (`[[Episode NN - Title]]`).
   - Fill `cautions` on herbs, essential oils and remedies whenever practical safety applies.
   - No em dashes or en dashes anywhere.
3. If `Podcast/CLAUDE.md` specifies a webmaster export format, offer to copy or export the
   verified items into `Podcast/Webmaster-Ready/`.
4. If the vault uses `git`, make a quiet commit (`"Seeded Episode NN into Podcast and Wiki"`).

## 4. Wrap up

Give her a 3-line summary of what was created, remind her she can view the new connections in
Obsidian's [[Wiki]] table or Graph View, and ask if there is anything she wants you to `/learn`
from how this episode went before starting a fresh chat next time.
