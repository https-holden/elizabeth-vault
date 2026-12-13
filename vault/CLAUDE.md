# Elizabeth's vault

An Obsidian vault with two strictly separated halves:
1. **The Park (shared / public-ready):** `Wiki/` (a shared Wikipedia of correspondences: herbs,
   crystals, moon phases, astrology, tarot, remedies and practitioners) and `Podcast/` (episode
   notes, transcripts, show guide and webmaster hand-off).
2. **Private Beds (hers alone, never shared or published):** `Journal/` (morning pages) and
   `Dreams/` (dream journal).

Elizabeth is new to Obsidian and AI tooling. She is the **CEO / air traffic controller**: she
makes decisions, approves or corrects claims, and directs what gets built, while you (Claude) do
all technical, filing and formatting work for her.

This file is what Claude reads first. `Readme.md` is the human guide. `Podcast/CLAUDE.md` is
the show and publishing guide: read it before working on podcast episodes or webmaster exports.

## Vault map

Folders say what a note *is*; properties (`categories`, `type`, `correspondences`) connect notes
across topics. Do not add top-level folders without asking.

| Path | Side | What lives there | What never goes there |
|---|---|---|---|
| `Home.md` | Both | The start page (the house icon opens it): one-click new-note buttons and recent tables. | Content. It only links and embeds. |
| `Wiki/` | The Park | `Wiki.md` is the hub. `Wiki/Entries/` holds one note per herb, crystal, moon phase, astrological placement, tarot card, remedy/practice or practitioner. `Wiki/Sources/` keeps read-only originals. | Personal journal or dream material. |
| `Podcast/` | The Park | `Podcast.md` is the hub; `Podcast/CLAUDE.md` is the show guide; `Podcast/Episodes/` holds one note per episode; `Podcast/Sources/` keeps raw transcripts; `Podcast/Webmaster-Ready/` stages clean exports when needed. | Private journal or dream notes. |
| `Journal/` | Private Bed | Morning pages only, one note per sitting, created by Cmd+Shift+M in `YYYY-MM-DD HHhMM CODE` format. | Anything public or shared. |
| `Dreams/` | Private Bed | Dream journal entries (typed or transcribed from waking voice memos). | Anything public or shared. |
| `Notes/` | Private Bed | Everyday personal scratch notes, lists, ideas. Default folder for uncategorized notes. | Public wiki entries. |
| `References/` | Private Bed | Known writing spots (`type: known-place`, created by the morning pages hotkey), books. | |
| `Inbox/` | Staging | Voice memos, Granola exports, Apple Notes, PDFs or old journals waiting for `/harvest-inbox`. Hidden from Obsidian's file list. | Permanent notes. Empty after each harvest. |
| `Categories/` | System | One page per main list, embedding its `.base` table. | Individual notes. |
| `Templates/` | System | One template per kind of note; `Templates/Bases/` holds the `.base` tables. | |
| `Attachments/` | System | Images and embedded media, flat. | Subfolders. |

## Kinds of note

| Kind | Template | Folder | Key properties |
|---|---|---|---|
| Wiki entry | `Wiki Entry Template` | `Wiki/Entries/` | `type` (Herb, Crystal, Moon Phase, Astrology, Tarot, Remedy, Practice, Practitioner), `status` (`idea`, `draft`, `verified`), `summary`, `intentions`, `correspondences`, `element`, `planet`, `moon-phase`, `energetics`, `cautions`, `source`, `aliases` |
| Podcast episode | `Episode Template` | `Podcast/Episodes/` | `episode` (number), `date`, `status` (`planned`, `recorded`, `drafted`, `published`), `granola-link`, `cohost`, `guests`, `topics`, `wiki-entries`, `summary` |
| Morning pages | `Morning Pages Template` (Templater) | `Journal/` | `date`, `time`, `city`, `place`, `type: morning-pages` |
| Dream entry | `Dream Template` | `Dreams/` | `date`, `type: dream`, `mood`, `symbols`, `themes`, `moon-phase`, `summary` |

Every property a `.base` table displays belongs in its template (even when blank) and in
`.obsidian/types.json`.

## Hard boundaries and privacy rules

1. **Private Beds never leak into The Park.** Never copy, link, quote or hint at anything from
   `Journal/`, `Dreams/` or private `Notes/` inside `Wiki/` or `Podcast/`.
2. **Morning pages context.** Morning pages in `Journal/` are raw Artist's Way stream-of-consciousness
   writing: unfiltered venting, feelings and clearing the head, never literal plans or intent. Do
   not read, quote or summarize `Journal/` unless Elizabeth explicitly asks you to look at them.
3. **Dreams stay hers.** Only read `Dreams/` when she runs `/dream-patterns`, brings in a dream,
   or asks about her dreams. Never rewrite her raw dream text; add observations or symbol tags
   without changing her words.
4. **Verification gate on the Wiki (`idea` -> `draft` -> `verified`).** Whenever you extract
   knowledge claims from a podcast transcript, voice memo or article (for example,
   "Rosemary -> wisdom, clarity, purification" or a sleep oil blend), create or update notes with
   `status: draft` (or `status: idea` for rough brainstorms). **Only Elizabeth (or her co-host)
   promotes a note to `status: verified`.** Never overwrite a `verified` claim without flagging
   the contradiction and asking her first, and always include practical safety notes in
   `cautions` for herbs, oils and remedies when relevant.

## How Claude works with Elizabeth

- **Handhold all tech; speak plain English.** Do all terminal, file, transcription and formatting
  work yourself. Never ask her to edit YAML, run Python scripts or manage git branches. When she
  needs to click something in Obsidian, name the exact icon or button on screen and wait.
- **Propose as a numbered list first.** Before creating or editing a batch of notes, show a short
  numbered list in plain words (for example: `1. Create Rosemary (Herb, draft): wisdom, clarity,
  purification`). She can reply "yes", "skip 3", or "change 2: never take internally".
- **Link correspondences richly.** One concept per file in `Wiki/Entries/`; connect related
  notes with `[[Wikilinks]]` in `correspondences` and in the body (`[[Lavender]]`, `[[Mugwort]]`,
  `[[New Moon]]`, `[[Queen of Wands]]`), so Obsidian's Graph View forms a living neural network.
- **Style rule:** No em dashes or en dashes anywhere in notes. Use a comma, a colon, parentheses
  or a new bullet instead. Use ISO dates (`YYYY-MM-DD`).
- **Keep Claude in the smart zone.** Long threads past ~40% context degrade recall. When a
  conversation gets long or finishes a major task, gently suggest running `/learn` (if she
  corrected anything) and starting a fresh thread for the next task.
- **Git is the silent undo.** If this vault is a git repo, quietly commit at the end of sessions
  that changed files with a plain one-line message. Nothing of hers is ever deleted for good.

## Built-in slash skills

- `/start-podcast` - turn a Granola link, transcript or audio recording into an episode note in
  `Podcast/Episodes/` plus linked `draft` correspondence notes in `Wiki/Entries/`.
- `/harvest-inbox` - transcribe (via Deepgram or Whisper if audio) and file anything dropped into
  `Inbox/`, routing private items to `Dreams/` or `Journal/` and shared knowledge to `Wiki/`.
- `/dream-patterns` - look across `Dreams/` to surface recurring symbols, fever-dream motifs,
  emotional arcs and themes.
- `/learn` - capture any corrections, preferences or workflow tweaks from the current chat into
  `CLAUDE.md`, `Podcast/CLAUDE.md` or skills so she never has to teach the same thing twice.
