# Hi, I'm Daniel 👋

I'm a Grade 9 student at WVSS. I build tools for problems I run into: free AI APIs that run out, shuffle that keeps playing the same songs, a laptop that cooks itself in my bag.

**Jump to:** [flexrouter](#flexrouter) · [Smarter Shuffle](#smarter-shuffle) · [STUDIO/0](#studio0) · [Santa's Workplace](#santas-workplace) · [Completionist](#completionist) · [Clamshell](#clamshell) · [Stash](#stash) · [Agora](#agora) · [ytphone](#ytphone) · [Dev tools](#tools-for-working-with-ai-agents)

---

## flexrouter

**Many free LLM APIs behind one local, OpenAI-compatible endpoint.** Free tiers run out fast, so flexrouter pools them. An app asks for a "bucket" of models instead of a specific one, and flexrouter picks a healthy model that is under its rate limit and spend cap and can fit the prompt. If that model fails, it retries on the next one. It also rotates between multiple API keys and has a live dashboard. It's built for apps and scripts, not coding agents.

`Python` · [Code](https://github.com/notnotnotnoone/flexrouter) · [Interactive tour](https://notnotnotnoone.github.io/flexrouter/) · [14-second failover demo](https://github.com/notnotnotnoone/flexrouter/blob/HEAD/docs/assets/flexrouter-demo-readme.mp4)

<img src="https://raw.githubusercontent.com/notnotnotnoone/flexrouter/HEAD/docs/assets/tour/overview.png" alt="flexrouter dashboard" width="800">

## Smarter Shuffle

**Picks your next Spotify song by actually analyzing the audio.** It gathers candidates close to and far from your taste, runs them through a stack of audio models, scores them, and adds the winner to your queue. It learns from how you listen: replaying a song counts for it, and skipping it counts against it.

| Layer | What it tells the ranker |
|---|---|
| **MuQ-MuLan** (CLAP as backup) | What the song sounds like, as an embedding |
| **librosa** | Tempo, key and loudness, for smooth transitions |
| **Vibe axes** | Which direction a song leans on custom "more like this, less like that" scales |
| **TikTok edit canary** | Whether a track has lots of "slowed" or "sped up" edits |
| **Music Flamingo** (optional) | A second AI model's critique of the track |
| **HTDemucs** (optional) | Vocals, drums, bass and the rest, analyzed separately |

`Python` · `React` · `Modal GPUs` · [Code](https://github.com/notnotnotnoone/smarter-shuffle)

<img src="https://raw.githubusercontent.com/notnotnotnoone/smarter-shuffle/HEAD/docs/media/audio-forensics-pipeline.png" alt="Smarter Shuffle audio analysis and ranking pipeline" width="800">

<details>
<summary>See it running</summary>
<img src="https://raw.githubusercontent.com/notnotnotnoone/smarter-shuffle/HEAD/docs/media/galaxy-demo.gif" alt="Smarter Shuffle live view" width="800">
</details>

## STUDIO/0

**A study board you talk to.** Say a messy list of homework, deadlines and CAS hours. A fast model sorts it while you're still speaking, then a second, stronger model hands the cleanup to worker agents that move and rewrite cards on screen. Each kind of task opens its own interactive tool, 11 in total.

`React` · `TypeScript` · [Code](https://github.com/notnotnotnoone/studio0) · [Live demo](https://studio0-gamma.vercel.app)

<img src="https://raw.githubusercontent.com/notnotnotnoone/studio0/HEAD/docs/media/demo.gif" alt="STUDIO/0 walkthrough" width="800">

## Santa's Workplace

**Santa's 3D desk under the northern lights, where every object opens an app:** a star map, a Santa tracker, a globe of wishlists and Santa's own computer. It runs offline with no build step. I owned the project and its core, and built it in a week with Jeremy, Gretsky and Kherion across 130+ pull requests.

`HTML` · `CSS` · `JavaScript` · [Code](https://github.com/notnotnotnoone/santa-workplace) · [Play it](https://notnotnotnoone.github.io/santa-workplace/)

<img src="https://raw.githubusercontent.com/notnotnotnoone/santa-workplace/HEAD/assets/readme/desk-3d-mug.gif" alt="Looking around Santa's desk and drinking his coffee" width="800">

## Completionist

**Code-editor style autocomplete in ordinary Windows text boxes.** Press Tab to accept, and Enter still works like Enter. Suggestions come from English word frequency, the words just before your cursor and your own typing habits. It works offline, stays off in password fields, and can optionally use AI to finish phrases.

`C++` · `Python` · [Code](https://github.com/notnotnotnoone/completionist)

<img src="https://raw.githubusercontent.com/notnotnotnoone/completionist/HEAD/assets/readme/proof/stills/popup-glass-dark.png" alt="Completionist suggestion list" width="460">

## Clamshell

**Lets a coding agent keep working with the laptop lid shut.** It limits CPU power, freezes other desktop apps, keeps the phone hotspot connected and closes abandoned background processes. When the battery gets critical, it restores everything and hibernates. Early development.

`Go` · [Code](https://github.com/notnotnotnoone/clamshell)

<img src="https://raw.githubusercontent.com/notnotnotnoone/clamshell/HEAD/docs/assets/clamshell-hero.png" alt="Clamshell terminal interface" width="700">

## Stash

**Ask "do I own a kayak?" and get the box it's in.** Photograph your storage boxes, turn the photos into an item list with any vision chatbot, then search it in plain English. Answers have to cite a real item, and everything shows up on a 3D map.

`Python` · `FastAPI` · `React` · [Code](https://github.com/notnotnotnoone/stash)

<img src="https://raw.githubusercontent.com/notnotnotnoone/stash/HEAD/docs/demo-sim.gif" alt="Stash 3D item map" width="800">

## Agora

**AI models vote on a moral dilemma, then argue about it.** Every free model available through flexrouter gets one vote, with its reasoning. Then the minority debates the majority.

`TypeScript` · `Next.js` · [Code](https://github.com/notnotnotnoone/agora)

<img src="https://raw.githubusercontent.com/notnotnotnoone/agora/HEAD/docs/screenshot.png" alt="Agora votes and debate" width="800">

## ytphone

**YouTube to your phone over Wi-Fi, with no cable or phone app.** Paste a video or playlist link, let it convert to MP3 or MP4, and scan the QR code. It skips unavailable videos and can resume interrupted downloads.

`Python` · [Code](https://github.com/notnotnotnoone/ytphone)

<img src="https://raw.githubusercontent.com/notnotnotnoone/ytphone/HEAD/assets/readme/demo.gif" alt="ytphone downloading a playlist and showing a QR code" width="800">

## Tools for working with AI agents

- **[ai-sync](https://github.com/notnotnotnoone/ai-sync):** keeps skills, tool servers and instructions in sync across coding agents. It previews changes before writing and backs up the originals.
- **[roadmap-gen](https://github.com/notnotnotnoone/roadmap-gen):** adds a visual roadmap and task board to any repo. Agents update it, and you open it offline in a browser.

---

## How I build

I work with four AI coding agents. These projects weren't one-shot: flexrouter alone has over 300 commits of building, reviewing and fixing.
