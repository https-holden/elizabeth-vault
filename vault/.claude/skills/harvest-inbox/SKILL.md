---
name: harvest-inbox
description: Inspect files dropped into Inbox/ (voice memos, waking dream recordings, Apple Notes exports, Granola notes, PDFs, articles, old journals), transcribe any audio via Deepgram or Whisper, propose a numbered filing plan, and seed them into the right side of the vault (strictly separating private Dreams/ and Journal/ from public Wiki/ and Podcast/). Use when Elizabeth types /harvest-inbox or says "bring in what's in Inbox" or "import my voice memos / notes".
---

# Harvest Inbox: transcribe, sort and seed raw material

Read `CLAUDE.md` and check every template in `Templates/` first.

## 1. Look inside `Inbox/` first (change nothing yet)

List every file in `Inbox/` (ignoring `Drop files here.txt`).

- **If there are audio files (`.m4a`, `.mp3`, `.wav`, `.aac`, `.caf`):**
  - Check if a transcription tool (Deepgram API key, OpenAI Whisper API, or local Whisper) is
    already configured.
  - If not yet configured, explain in two plain sentences that you can turn all her voice memos
    into text automatically with **Deepgram** (pennies per hour) or **Whisper**, and walk her
    through setting it up once, step by step, doing every command yourself.
  - Transcribe the audio files into temporary text so you can tell her what each voice memo is
    actually about!
- **If there are `.docx`, `.rtf`, `.pages`, `.html` or `.pdf` files:** read or convert them
  (`textutil -convert txt` on Mac handles Word/RTF cleanly) to see what is inside.

## 2. Propose a numbered plan (respecting The Park vs. Private Beds)

Show Elizabeth one numbered list in plain words. For each item in `Inbox/`, state:
1. What it is (for example: *"Voice memo from Tuesday morning: waking fever dream about a flooded
   greenhouse"*, or *"Apple Note on mugwort and lavender sleep tea"*).
2. Which side of the vault it belongs to:
   - **Private Bed (`Dreams/` or `Journal/` or `Notes/`):** dreams, morning pages, family or
     personal reflections. **Never** propose putting personal or dream material into `Wiki/`.
   - **The Park (`Wiki/Entries/` or `Podcast/Episodes/`):** herbalism, plant communication notes,
     crystals, moon phases, tarot, remedies or podcast transcripts (always `status: draft` until
     she verifies).

Wait for her go (she can approve all, skip numbers, or redirect where an item goes).

## 3. File, link and clean up

On her approval:
- **Private dreams** -> `Dreams/YYYY-MM-DD Title.md` from `Templates/Dream Template.md`, keeping
  her exact words (or exact voice-memo transcript) intact and filling `symbols`, `themes`, `mood`
  and `summary` in properties.
- **Old morning pages** -> `Journal/` with `type: morning-pages`, `categories: ["[[Morning Pages]]"]`
  and the original date, completely unedited.
- **Wiki material** -> keep a read-only copy of the raw source in `Wiki/Sources/`, then create or
  update linked notes in `Wiki/Entries/` (`status: draft`), connecting related herbs, crystals,
  moon phases and practices with `[[Wikilinks]]`.
- Remove the processed files from `Inbox/` (leaving `Drop files here.txt` in place) so `Inbox/`
  is clean for next time.
- No em dashes or en dashes anywhere.
- If the vault is a git repository, commit quietly (`"Harvested Inbox items"`).

End with a short, warm summary of what landed where.
