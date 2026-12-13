# An apothecary, podcast and second brain vault

An Obsidian starter vault for a shared herbalism and metaphysics Wikipedia (herbs, crystals,
moon phases, tarot, remedies and practitioners), a podcast workflow, and a private home for
morning pages and dream journaling. Made by Holden for Elizabeth, from Holden's own vault.

- **New here?** [START-HERE.md](START-HERE.md)
- **Claude setting it up?** [SETUP.md](SETUP.md)
- **The vault itself:** [`vault/`](vault). Its `Readme.md` is the human guide; its `CLAUDE.md`
  is how Claude works inside it.

## What's in it

- **The Park (shared / public-ready):**
  - `Wiki/` holds your shared Wikipedia of correspondences (Herbs, Crystals, Moon and
    Astrology, Tarot, Remedies and Practices, Practitioners), each in a sortable table with an
    `idea` / `draft` / `verified` status gate so AI drafts never overwrite what you have
    confirmed.
  - `Podcast/` holds your episode notes, show guide, and a `Webmaster-Ready/` folder so your
    webmaster can take plain Markdown files straight into the website whenever you are ready.
- **Private Beds (yours alone, never shared or published):**
  - **Morning pages** (`Journal/`): Cmd+Shift+M makes a dated page, asks where you are writing
    from, and drops the cursor in. 750-word goal with a soft glow when you reach it, plus
    Cmd+Shift+P for full-screen zen mode.
  - **Dream journal** (`Dreams/`): for nightly dreams and waking voice memos, kept private so
    Claude can spot recurring symbols and patterns whenever you ask without you having to
    reread every entry.
- **Bringing things in (`Inbox/`):** drop voice memos, Granola transcripts, Apple Notes, PDFs
  or old journals into `Inbox/`. Claude transcribes audio if needed, files everything, keeps
  the originals safe, and links correspondences together.
- **Four built-in Claude skills:**
  - `/start-podcast` turns a Granola link, transcript or recording into episode notes and draft
    wiki entries, then shows you a numbered checklist to approve or correct.
  - `/harvest-inbox` brings in voice memos, old notes and journals from `Inbox/`.
  - `/dream-patterns` reads your private dream entries and highlights recurring themes, symbols
    and arcs.
  - `/learn` teaches Claude from whatever you corrected in today's session so you can start a
    fresh thread next time.
- **The look:** the Analog theme (soft parchment, serif, violet accent, light and dark), spell
  check off.

Community plugins included: Templater, Dataview, ProZen, Typewriter Mode, Canvas Send to Back.
The rest are small plugins written for Holden's vault: Home Button, Word Goal Glow, Zen
Typewriter, Link Search, Auto Alias, Date Mentions, Quiet Properties, Resting View, Sticky
Bullets, Image Caption, HEIC Convert, Manual Modified.
