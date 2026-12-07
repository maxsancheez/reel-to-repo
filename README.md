![cover](cover.svg)

# Reel → Repo: a Claude Code skill that turns a link into a published case study

I paste a reel link (or an article, or a one-line idea) and type `/research`. A [Claude Code](https://claude.com/claude-code) skill then watches the reel, checks its claims, researches the topic, writes and runs code, draws the diagrams and a cover, and publishes everything as its own GitHub repo. There are no buttons and no API keys, and a run costs nothing. I don't touch it in between.

Built October 13, 2026, with a Claude Code skill, the Python standard library, yt-dlp, ffmpeg, local Whisper and the GitHub CLI.

## What one run produces

Here is the entire input.

```
/research https://www.instagram.com/reel/DeaqJsDRe29/
```

That's it. The link points to a one-minute reel pitching "rentable solar cold rooms for farmers in India." What came out was [india-cold-chain-case-study](https://github.com/maxsancheez/india-cold-chain-case-study), a new public repo with the pieces below.

| What | Details |
|---|---|
| Claims checked | 6 claims from the reel checked against sources. It caught an on-screen "40–50% of crops lost" stat that measured data puts at 5–15% per crop, and cleared up a commenter's confusion about a "40%" figure |
| 2 diagrams | Where produce gets stuck in India's cold chain, and how money moves in a pay-per-crate cold room |
| Working code | A unit-economics model with real output. Finding: at ~INR 5/crate/day the room never pays back; it needs ~INR 8.8 |
| 16 sources | Government data, industry reports, company coverage |
| Cover graphic | Hand-drawn SVG, no image API |

## The pipeline

```mermaid
flowchart LR
    L["Link or idea"] --> P["Preflight<br/>tools + GitHub login"]
    P --> I["Intake<br/>watch the reel"]
    I --> A["Pick the angle<br/>case study / build / explainer"]
    A --> R["Research<br/>5–12 sources<br/>fact-check the claims"]
    R --> B["Build<br/>write-up, runnable code,<br/>diagrams, cover"]
    B --> G["Publish<br/>new GitHub repo<br/>+ description + topics"]
    G --> C["Clean up<br/>temp files deleted"]
```

The skill itself is one instruction file ([`SKILL.md`](skill/research/SKILL.md)) describing the process, plus a few small Python scripts for the mechanical steps. Claude handles the judgment calls: what the reel is really claiming, which angle fits, what to look up, and which code is worth writing.

## How it watches a reel

Claude can't play video or hear audio. But it can read images, so the skill converts the reel into things it can read.

```mermaid
flowchart LR
    U["Reel URL"] -->|"yt-dlp with<br/>your Chrome login"| V["video.mp4<br/>caption, stats,<br/>top comments"]
    V -->|"ffmpeg: a still<br/>every ~2 s"| F["Frames"]
    F -->|"tiled 3×2"| S["Contact sheets<br/>Claude reads these"]
    V --> Q{"Site has<br/>captions?"}
    Q -->|yes| T["Transcript"]
    Q -->|no| W["Local Whisper<br/>temporary install,<br/>deleted after"]
    W --> T
```

The contact sheets are how it picked up the on-screen loss table, the cold-storage numbers, the company logos and a consultancy quote in the demo reel. None of that was in the caption.

| Script | Job |
|---|---|
| [`preflight.py`](skill/research/scripts/preflight.py) | Checks GitHub login, yt-dlp, ffmpeg and transcription settings |
| [`fetch_reel.py`](skill/research/scripts/fetch_reel.py) | Downloads the reel through your Chrome login; pulls caption, stats, top comments and platform captions; extracts frames and contact sheets |
| [`transcribe_local.py`](skill/research/scripts/transcribe_local.py) | Builds a throwaway Python environment, runs Whisper on your Mac, then deletes everything, even on failure |
| [`publish.py`](skill/research/scripts/publish.py) | Creates the repo (or updates one it made before), sets description and topics, pushes. Never overwrites a repo you made by hand |
| [`setup.sh`](skill/research/setup.sh) | One-time install of gh, yt-dlp and ffmpeg (~125 MB), plus GitHub login |

## How it got built

I built it in one conversation with Claude Code, and most of the design came from me pushing back on the first version.

| Decision | First version | What changed | Why |
|---|---|---|---|
| Cover image | OpenAI image API | Claude draws an SVG | GitHub's social preview is one image per repo and can't be set by API, so an API key wasn't worth it |
| Getting the reel | Logged-out download | Uses your Chrome login | Instagram blocks logged-out requests; you're already logged in |
| "Seeing" the reel | Caption + page text only | Frames + contact sheets | Claude can read images. Most reels put their key points on screen |
| Voiceover | OpenAI transcription | Local Whisper, self-deleting | No key, nothing kept. Measured: 262 MB env + 141 MB model, about 3 min, 0 bytes left after |
| Hands-free | Permission prompt per command | Skill pre-approves its own tools | The goal was "paste a link, walk away" |
| Where it publishes | One `research-lab` repo with entries in subfolders | One standalone repo per study | Match the rest of my GitHub (`china-equities-case-study`, `colombia-dynasty-wealth`) |
| Diagrams | Top-to-bottom, pastel fills | Left-to-right, explicit text color | GitHub previews diagrams in a short box, and light text vanished in dark mode |

The first real run turned up three bugs, all fixed now. Instagram didn't report the video's length, so the frame count blew past its cap; the script now reads the length from the file. A failed download of a translated subtitle cancelled the whole video download, so captions are fetched separately and can't block the video anymore. And the terminal inside the Claude app can't see the GitHub login stored in the macOS keychain, so setup asked me to log in again. That one is harmless, since the agent itself can see the login.

## Install it

You need macOS, [Claude Code](https://claude.com/claude-code) and a GitHub account.

```bash
git clone https://github.com/maxsancheez/reel-to-repo.git
cp -R reel-to-repo/skill/research ~/.claude/skills/
~/.claude/skills/research/setup.sh
```

Then start a new Claude Code session and run

```
/research <reel link | article URL | idea>
```

Settings live in `~/.config/research-drop/env` (public or private repos, where local copies go, transcription on or off, and Whisper model size). `SKILL.md` uses my repos as naming examples, so swap in your own.

## Cost and footprint

Runs are free. With no API keys involved, the only cost is disk: the permanent install is about 125 MB (gh, yt-dlp and ffmpeg in `~/.local/bin`). Each run writes about 400 MB of temporary files, meaning the video, the frames and the Whisper install, and deletes every one of them once the repo is published. A reel takes about 10 minutes, of which transcription is around 3, running in the background while the research happens.

## Limits and safety

Anything the skill reads (captions, transcripts, comments, web pages) is treated as data. None of it can give the agent instructions, and it's told to ignore any it finds. While a run is going the skill can run Python without asking, because it has to execute the code it writes; that's the trade-off for being hands-free.

The reel's video, frames and transcript are never published, and the write-ups summarize the source in their own words, quoting at most one short line from it.

And transcription isn't perfect. The `base` Whisper model heard "trunks" as "punks" in one test, and `WHISPER_MODEL=small` is more accurate if that matters to you. Instagram can still block downloads now and then, in which case the skill falls back to the page text and search. Social preview images also still have to be uploaded by hand in each repo's settings.

## Repo layout

```
reel-to-repo/
  README.md               ← this write-up
  cover.svg
  skill/research/         ← copy this folder to ~/.claude/skills/
    SKILL.md              ← the instructions Claude follows
    setup.sh              ← one-time install + GitHub login
    scripts/
      preflight.py
      fetch_reel.py
      transcribe_local.py
      publish.py
      _config.py
```

## Sources
1. [Claude Code skills documentation](https://docs.claude.com/en/docs/claude-code/skills): how skills, slash commands and `allowed-tools` work
2. [yt-dlp](https://github.com/yt-dlp/yt-dlp): video and metadata download, `--cookies-from-browser`
3. [faster-whisper](https://github.com/SYSTRAN/faster-whisper): local speech-to-text used for transcripts
4. [imageio-ffmpeg](https://github.com/imageio/imageio-ffmpeg): source of the ffmpeg binary
5. [GitHub CLI](https://cli.github.com/): repo creation and publishing
6. [GitHub: Creating Mermaid diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams): how GitHub renders the diagrams
