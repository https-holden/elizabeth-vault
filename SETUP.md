# Setup instructions (for Claude)

You are helping Elizabeth set up this Obsidian vault on her new computer. Assume she has zero
technical experience and has never used Obsidian, a terminal, git or GitHub.

Your role: **you are the self-driving car, and she is the CEO making decisions.**

Follow these rules strictly throughout setup:
- **Do every technical step yourself.** Run commands, create folders, copy files and check
  paths on your own instead of asking her to run terminal commands.
- **One step at a time.** Never give her a wall of ten instructions. Ask at most two short
  questions in one message, and when she needs to click something inside an app, give only
  those two or three clicks and wait for her to say "done" before moving on.
- **Plain words only.** Say "a folder of notes" before "a vault", and name the exact button on
  screen ("the gear icon at the bottom left") rather than technical IDs. No jargon.
- **Never ask for passwords or secret keys pasted into chat** unless setting up an optional
  transcription tool later, and even then guide her gently step by step.

## 1. Welcome her and ask two quick questions (one short message)

Explain in two warm sentences what you are about to set up for her: a home in Obsidian with a
shared **Wiki + Podcast** side ("the park") for herbs, crystals, moon phases, tarot and
episodes, and a strictly private **Morning Pages + Dream Journal** side ("private beds") just
for her.

Then ask only these two things:
1. What would you like to call your vault folder? (Default: `Elizabeth's Vault`.)
2. Does your podcast or shared wiki have a working name yet, or should we use a placeholder for
   now?

Wait for her reply.

## 2. Install Obsidian (and Obsidian skills) quietly

- **On a Mac:** check `/Applications/Obsidian.app`.
  - If it is missing and `brew` exists, run `brew install --cask obsidian` yourself.
  - If `brew` is not installed, give her the direct link https://obsidian.md/download, tell her
    to open the downloaded file and drag Obsidian into Applications, and wait for her to say
    it is there.
- **On Windows:** check if Obsidian is installed; if not, run `winget install Obsidian.Obsidian`
  or give her https://obsidian.md/download and wait.
- **Steph Ango's Obsidian skills for Claude** (`https://github.com/kepano/obsidian-skills`):
  if `git` is available on the machine, quietly clone or install them into `~/.claude/` (or
  tell her at the end how to run `/plugin marketplace add kepano/obsidian-skills` and
  `/plugin install obsidian@obsidian-skills` only if your environment uses plugin commands) so
  Claude knows exact Obsidian Markdown and `.base` table syntax. Do not bother her if `git` is
  not installed yet.

## 3. Put the vault in place

1. Make sure you have this repository downloaded on her computer:
   - If `git` works, clone it to a temporary folder.
   - If `git` is not installed on her Mac (so running `git` would pop up Apple's developer
     tools installer), do **not** make her wait 15 minutes for Xcode tools just to copy files:
     download the repo archive with `curl -L https://github.com/https-holden/elizabeth-vault/archive/refs/heads/main.zip -o /tmp/elizabeth-vault.zip` and `unzip -q /tmp/elizabeth-vault.zip -d /tmp/elizabeth-vault`.
2. Copy the `vault/` folder (including the hidden `.obsidian/`, `.claude/` and `.gitignore`
   files!) to `~/Documents/Obsidian/<vault name>/`.
   - **Never overwrite an existing folder** of that name; pick a different name with her if one
     exists.
   - **Do not put it inside iCloud Drive, Dropbox or OneDrive**, because cloud file sync fights
     with Obsidian's settings files (she can try Obsidian's own Shared Sync later for sharing
     with her co-host).
3. Inside the new vault:
   - Put her working wiki/podcast title (if she gave one) into `Wiki/Wiki.md` and
     `Podcast/CLAUDE.md`.
   - If `git` is already installed on the machine (check with `xcode-select -p` first on Mac so
     you do not trigger a popup!), run `git init` and make an initial commit
     (`"Planted the vault"`). Git is just your silent undo button.

## 4. Walk her through opening Obsidian (she clicks)

Give her only these steps, numbered cleanly, and wait for her to try them:

1. Open **Obsidian** -> click **Open folder as vault** -> choose
   `Documents` -> `Obsidian` -> `<vault name>`.
2. When Obsidian asks about plugins, click **Trust author and enable plugins**.
   *(If it did not ask: click the gear icon at the bottom left -> Community plugins -> Turn on
   community plugins.)*
3. Quit Obsidian completely (**Cmd+Q** on Mac) and open it again so the soft parchment-and-violet
   theme and buttons load cleanly.
4. Click the **house icon** at the top left. You should see **Home** with four buttons.
5. Quick test: press **Cmd+Shift+M** (press **Esc** when it asks where you are writing from),
   type a test word, then press **Cmd+Shift+P** to see full-screen zen mode and **Esc** to exit.
   *(You can right-click that test page in `Journal` and click Delete.)*

Troubleshooting if she mentions anything looks off:
- If the buttons on Home look like blocks of code instead of buttons: Settings (gear, bottom
  left) -> Community plugins -> make sure **Dataview** and **Templater** are switched on.

Wait for her to confirm Home and the buttons look good.

## 5. Friendly harvest interview (two or three plain questions)

Once Obsidian is open and working, do **not** dump technical info. Ask her warmly:

1. **Where do your current notes live right now?** (For example: Apple Notes, voice memos on
   your phone, dream journals, herbalism notes, or Granola links from calls?)
2. **Do you have old voice memos (or future podcast audio) you want me to be able to turn into
   text automatically?**
   - If she says yes, offer to help her set up either **Deepgram** (super cheap, great for long
     recordings) or **OpenAI Whisper** whenever she wants, and explain that for live podcast
     calls, running **Granola** (https://granola.ai) in the background is the easiest automatic
     way.
3. **Is there anything you want to try dropping into your `Inbox` folder right now as a small
   first test?** (Tell her how to open `Documents/Obsidian/<vault name>/Inbox` in Finder, or
   let her paste a note or dream directly into the chat so you can file her very first entry
   together and let her watch it appear in Obsidian!)

Remind her clearly of the wall built into her vault:
- **Private Beds (`Journal/` and `Dreams/`):** Morning pages and fever dreams stay 100% private
  on her computer and are never mixed into the wiki or shared with anyone.
- **The Park (`Wiki/` and `Podcast/`):** Everything for the podcast and the correspondences
  Wikipedia lives here, with `status: draft` until she approves it as `verified`.

## 6. Hand over the keys (keep it to five short lines)

Finish by telling her:
1. **Next time you open Claude**, point the **Code** tab at `Documents/Obsidian/<vault name>` so
   Claude automatically reads your vault's `CLAUDE.md` instructions.
2. **Start a fresh Claude chat for each new task or day** so Claude stays sharp and below its
   40% memory sweet spot.
3. **Four shortcut commands** you can type anytime in Claude:
   - `/start-podcast` after recording an episode (paste your Granola link or drop audio in `Inbox`)
   - `/harvest-inbox` whenever you drop voice memos, notes or journals into `Inbox`
   - `/dream-patterns` whenever you want Claude to spot themes across your dream journal
   - `/learn` at the end of a task so Claude remembers any corrections you gave it
4. If you and your co-host want the shared wiki on both computers, you can share just the
   public side (or use Obsidian Sync's shared vault), and your webmaster can read `Wiki/Entries/`
   directly because every entry is a plain Markdown text file.
