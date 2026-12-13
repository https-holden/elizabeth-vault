# How this vault works

Obsidian keeps every note as a plain text file inside one folder on your computer (your *vault*).
Nothing is locked into a company's cloud, and if you ever want to move or publish your notes
somewhere else, it takes an afternoon. Notes connect to each other with `[[double square brackets]]`,
which builds the neural-network Graph View automatically.

The **house icon** at the top left always brings you back to [[Home]].

## Two halves: The Park vs. Private Beds

- **The Park (`Wiki/` and `Podcast/`):** your shared Wikipedia of correspondences (herbs,
  crystals, moon phases, astrology, tarot, remedies and practitioners) and your podcast episodes.
  Safe to share with your co-host and easy for your webmaster to publish.
- **Private Beds (`Journal/` and `Dreams/`):** your Artist's Way morning pages and your dream
  journal. Claude is instructed never to mix, quote or link anything from here into the public
  wiki or podcast notes.

## Keys inside Obsidian

| Key | What it does |
|---|---|
| **Cmd+Shift+M** | Start a new morning pages entry from anywhere |
| **Cmd+Shift+P** | Full-screen zen mode on and off (Esc also leaves) |
| **Cmd+Shift+H** | Return to [[Home]] |
| **Cmd+O** | Jump to any note by typing part of its name |
| **Cmd+E** | Switch a note between reading view and editing view |
| `[[` | Link to another note (for example `[[Rosemary]]` or `[[Lavender]]`) |
| `@today` | Type `@` and a word (`@today`, `@fri`) to drop in a date |

*(On Windows, use Ctrl instead of Cmd.)*

## Morning pages and Dream journal

- **Morning pages:** press **Cmd+Shift+M**. Press **Esc** if you want to skip the location
  prompt. Press **Cmd+Shift+P** for distraction-free zen mode: spell check is off on purpose, and
  at **750 words** (roughly three pages) the screen gives a soft glow. All entries live in
  [[Morning Pages]].
- **Dream journal:** click **+ New dream entry** on [[Home]], or record a quick 90-second voice
  memo on your phone when you wake up, drop the audio file into `Inbox/`, and tell Claude
  `/harvest-inbox`. Whenever you want to see recurring symbols and fever-dream themes without
  rereading old entries yourself, type `/dream-patterns` in Claude. All entries live in
  [[Dreams]].

## Your Podcast and Correspondences Wiki

Everything shared lives on [[Wiki]] and [[Podcast]]:

1. **Harvest:** run **Granola** during every podcast call so it captures the transcript
   automatically (or drop an audio recording / voice memo into `Inbox/` if you forgot to run
   Granola).
2. **Seed:** open a fresh chat in Claude (pointed at this vault folder) and type
   `/start-podcast`. Paste your Granola link or transcript. Claude drafts the episode summary in
   `Podcast/Episodes/` and proposes new or updated entries for `Wiki/Entries/` (such as
   `[[Rosemary]]` -> wisdom, clarity, purification) as a numbered list.
3. **Live in it:** you are the CEO. Approve or correct what Claude drafted ("skip #3", "change
   #2"), ask questions of your vault ("my neighbor is having trouble sleeping, what herbs or oils
   have we talked about?"), and mark entries you stand behind as `status: verified`. Only
   `verified` entries are treated as ready for your website.

## Four Claude commands to remember

Always start a **new thread** in Claude for each new day or task so Claude stays sharp:

- `/start-podcast` - turn a podcast transcript or recording into episode notes + wiki entries.
- `/harvest-inbox` - transcribe and file voice memos, Apple Notes, PDFs or journals from `Inbox/`.
- `/dream-patterns` - find recurring symbols, themes and patterns across your dream journal.
- `/learn` - run this at the end of a session whenever you corrected Claude or taught it a new
  preference, so it updates its own instructions for next time.

## Markdown cheat sheet (you barely need it, Claude writes it for you)

- `**bold words**` makes **bold words**
- `# Heading` makes a title (`##` and `###` make smaller headings)
- `- item` (dash + space) makes a bullet point
- `[[Rosemary]]` links straight to your Rosemary note
