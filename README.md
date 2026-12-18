# Daniel (notnotnotnoone)

Grade 9 at WVSS. I build AI tools, web projects, and small AI models, mostly in Python, TypeScript, Go and C++.

Portfolio: [notnotnotnoone.github.io](https://notnotnotnoone.github.io)

**Jump to:** [flexrouter](#flexrouter) · [agent-eta](#agent-eta) · [Smarter Shuffle](#smarter-shuffle) · [STUDIO/0](#studio0) · [Santa's Workplace](#santas-workplace) · [Completionist](#completionist) · [Clamshell](#clamshell) · [Stash](#stash) · [Agora](#agora) · [ytphone](#ytphone) · [Agent tools](#agent-tools)

---

## Things I've built

### flexrouter

`Python` · [Code](https://github.com/notnotnotnoone/flexrouter) · [Interactive tour](https://notnotnotnoone.github.io/flexrouter/) · [14-second failover demo](https://github.com/notnotnotnoone/flexrouter/blob/HEAD/docs/assets/flexrouter-demo-readme.mp4)

flexrouter runs locally and puts several free-tier LLM APIs behind one OpenAI-compatible endpoint. Free tiers are useful, but each one caps you at a few dozen requests a minute before you get a 429. flexrouter pools them into named buckets. An app asks for `fast`, `smart` or `free`, and flexrouter picks a model that is under its rate limit and daily spend cap and can fit the prompt. If that model is rate-limited, slow or down, it retries on the next one before the app sees an error. It also rotates across multiple keys per provider and drops a key once it gets rejected.

Any tool or SDK that speaks `/v1/chat/completions` can point at `http://localhost:4891/v1` with no code changes. It has a live dashboard. It's built for apps and scripts, not coding agents. The project is feature-complete and lightly maintained: bug reports are welcome, and for broader provider coverage the README points to OmniRoute instead. Over 300 commits went into it, mostly building, reviewing and fixing. MIT licensed.

<img src="https://raw.githubusercontent.com/notnotnotnoone/flexrouter/HEAD/docs/assets/tour/overview.png" alt="flexrouter dashboard" width="800">

### agent-eta

`Python` · [Code](https://github.com/notnotnotnoone/agent-eta) · [Technical report](https://github.com/notnotnotnoone/agent-eta/blob/HEAD/docs/whitepaper.md)

agent-eta answers the question every coding-agent interface leaves out: how much longer? It's a local, model-agnostic ETA for live sessions in Claude Code, Codex CLI, OpenCode and Antigravity. It reads the session log your agent is already writing and predicts the remaining tokens, tool steps, seconds and cost, using three small models I trained, called **lynxhorizon-1** (lite, flash and pro). Flash and pro weights are coming later.

It never predicts wall-clock seconds directly. It predicts remaining work (tokens and steps), and a runtime layer converts that into time using generation and tool speed measured from the live session: `ETA = remaining_tokens / live_tok_per_s + remaining_steps × live_tool_s`.

On 5,104 held-out examples, **lynxhorizon-1 lite** (XGBoost over `bge-small` embeddings, about 1e10 FLOPs per query) posts the lowest token error, step error and median ETA error at 23.8 s. But it only beats a stats-only baseline (24.8 s) and an always-predict-the-median baseline (27.3 s) by a few seconds. A LoRA fine-tune of RWKV-7 1.5B (**pro**), with about 100x more compute, didn't beat lite on the full split. I'm publishing it as a measured negative result: the bigger model lost.

<img src="https://raw.githubusercontent.com/notnotnotnoone/agent-eta/HEAD/docs/figures/1_pareto_compute_frontier.png" alt="Inference-compute Pareto frontier: FLOPs per query versus median and mean ETA error" width="800">

### Smarter Shuffle

`Python` · `React` · `Modal GPUs` · [Code](https://github.com/notnotnotnoone/smarter-shuffle)

Smarter Shuffle queues songs on your active Spotify playback, picked by analyzing the audio itself. Each cycle it gathers candidates close to and far from your taste, runs them through a stack of audio models (MuQ-MuLan or CLAP embeddings, librosa for tempo, key and loudness so transitions line up, and custom "more like this, less like that" axes you define), and scores them. The winner goes into the queue. Optional extras add vocal, drum and bass separation and a second AI model's critique of the track.

**Requires a Spotify Premium account.** It controls your playback and queue, and Spotify limits that to Premium. Free accounts won't work.

It learns from how you listen. Replaying a song counts for it, skipping counts against it. A 3D Song Galaxy in the browser shows the clusters, a live Decision Log explains each pick, and a Wildcard option deliberately breaks the pattern. The heavy models can run on Modal T4 GPUs for 24/7 cloud mode, and a Discord bot can control it from your phone. Runs on Windows through `Start.bat` or `python3 start.py` on Mac and Linux, with a setup page at `127.0.0.1:8787`.

<img src="https://raw.githubusercontent.com/notnotnotnoone/smarter-shuffle/HEAD/docs/media/audio-forensics-pipeline.png" alt="Smarter Shuffle audio analysis and ranking pipeline" width="800">

### STUDIO/0

`React` · `TypeScript` · [Code](https://github.com/notnotnotnoone/studio0) · [Live demo](https://studio0-gamma.vercel.app)

STUDIO/0 is a study board you talk to. You speak a messy stream of schoolwork, deadlines and CAS hours into a voice pill, without sorting it first. A fast classifier places each item in about 220ms while you're still talking. When you stop, a second, stronger orchestrator hands the cleanup to a crew of cursors that move cards across the board, so you can watch every AI decision happen on screen.

The board has four frosted-glass folders (MATH, SCIENCE, ENGLISH and CAS). Each kind of task opens its own tool, 11 in total, including a split-flap counter for run totals, a ferrofluid dish for logging CAS hours, and a shear line for lining up work. The rule I built it around: nothing happens in the backend without something visibly happening on the frontend. It's React 18, TypeScript, Vite and Framer Motion.

<img src="https://raw.githubusercontent.com/notnotnotnoone/studio0/HEAD/docs/media/demo.gif" alt="STUDIO/0 walkthrough" width="800">

### Santa's Workplace

`HTML` · `CSS` · `JavaScript` · [Code](https://github.com/notnotnotnoone/santa-workplace) · [Play it](https://notnotnotnoone.github.io/santa-workplace/)

A 3D desk under the northern lights. Five objects on it each open a full app: a telescope that opens a star map of the December 2026 night sky over the North Pole (764 stars, a time scrubber, poster export); a ticker that opens telemetry from the sprint that built the desk; an atlas that lets you vote where Santa flies next on a shared Earth; a book that zooms from 16,000 km down to a single doorstep for the Wishlist Globe; and a laptop that opens ClausBook, Santa's computer, with four parody sites inside: Elfdeed, Sleddit, Elfipedia and Claus Street.

Plain HTML/CSS/JS with no build step and no CDN. Every third-party library is vendored, so it runs offline from a local file. Every app reads shared design tokens from one file so the desk feels like a single machine. I owned the project and its core. It was built in a week with Jeremy, Gretsky and Kherion, across 130+ pull requests.

<img src="https://raw.githubusercontent.com/notnotnotnoone/santa-workplace/HEAD/assets/readme/desk-3d-mug.gif" alt="Looking around Santa's desk and drinking his coffee" width="800">

### Completionist

`C++` · `Python` · [Code](https://github.com/notnotnotnoone/completionist) · [Prebuilt release](https://github.com/notnotnotnoone/completionist/releases)

System-wide VS Code-style autocomplete for every standard Windows text field. A native C++ Text Services Framework layer draws a glass suggestion list at your caret. A local Python engine, managed by uv, ranks the suggestions using English word frequency, the words just before your cursor, and your own typing habits. Tab accepts. Enter always stays Enter, so it never swallows a keystroke you meant to send.

It's fully offline for the word picker. Phrase continuation is optional and shows as grey text above the list, and it can use an AI model if you turn that on. Fields that hold passwords are left alone. Windows 10 or 11, 64-bit. MIT licensed.

<img src="https://raw.githubusercontent.com/notnotnotnoone/completionist/HEAD/assets/readme/proof/stills/popup-glass-dark.png" alt="Completionist suggestion list" width="460">

### Clamshell

`Go` · [Code](https://github.com/notnotnotnoone/clamshell)

A single Go binary (`coma.exe`) that keeps your coding agent alive when you shut the lid. By default Windows keeps the laptop at full tilt in a closed bag: the CPU boosts, background apps keep firing timers, orphaned browsers sit idle, and the phone hotspot drops after about 90 seconds. Clamshell fixes that in stages. In Coma (lid shut, battery above 20%) it caps the CPU at 25%, freezes background desktop apps, sends an 80-second keep-alive ping to the hotspot, and reaps idle headless browsers and dev servers after three minutes. Your terminal and coding agent stay running as the protected workload.

Deep Coma drops the CPU cap to 15% between 20% and 10% battery and switches the agent to text-only guidance. At 10% it thaws everything, restores your power plan and hibernates. A TUI shows live vitals and lets you manage agent processes. Early development, Windows 10 and 11 only. Prebuilt binaries are planned for v0.1, and you can build from source with Go.

<img src="https://raw.githubusercontent.com/notnotnotnoone/clamshell/HEAD/docs/assets/clamshell-hero.png" alt="Clamshell terminal interface" width="700">

### Stash

`Python` · `FastAPI` · `React` · [Code](https://github.com/notnotnotnoone/stash)

Personal AI inventory for storage boxes. You photograph what's in each box and an AI catalogs the contents. Then you ask in plain English: "do I own a kayak?" gets the exact box ID, not a guess. The answer has to cite a real item in your database. If the only match is a box of screws, it says so.

Retrieval fills the whole context budget with the nearest items instead of the usual top five, because a top-five cutoff often buries the right item. Multi-turn chat keeps follow-up questions in context without re-sending your whole inventory. Everything shows on an interactive 3D map with light, dark and simulation themes. It works with Ollama, Groq, OpenAI, OpenRouter or any OpenAI-compatible API. You can try it with 2,111 demo items across 85 boxes using `uv run web_app.py`, with no API key needed to explore the map.

<img src="https://raw.githubusercontent.com/notnotnotnoone/stash/HEAD/docs/demo-sim.gif" alt="Stash 3D item map" width="800">

### Agora

`TypeScript` · `Next.js` · [Code](https://github.com/notnotnotnoone/agora)

Agora sends one moral dilemma to every free model available through flexrouter and streams each model's vote and reasoning to the browser as it comes in. The first step frames the options (YES/NO, or up to six stances). Then every vote goes to the same bucket with a header that excludes models who already voted, so each model votes once. Slow calls race a second model, and failed calls retry with backoff. Once the vote is in, the minority debates the majority over five turns.

Agora has zero API keys and no provider code of its own. Everything routes through your local flexrouter. A recorded run used 14 free models across 3 providers and spent $0.00. Every run saves to local history. It's a live showcase for flexrouter, and it's useful for seeing where models disagree and why.

<img src="https://raw.githubusercontent.com/notnotnotnoone/agora/HEAD/docs/screenshot.png" alt="Agora votes and debate" width="800">

### ytphone

`Python` · [Code](https://github.com/notnotnotnoone/ytphone)

A minimal Windows terminal app built on yt-dlp. You paste a YouTube video or playlist link and it downloads the media, converts it to tagged MP3 with cover art, or to MP4, then shows a QR code. Scan it with your phone on the same Wi-Fi and the file comes straight over. Singles arrive as one MP3. Playlists are bundled into a zip of numbered tracks.

Downloads are resumable. Re-paste a playlist to skip finished tracks, and phone transfers support HTTP Range resume if a big zip drops mid-transfer. Deleted, private and region-locked videos are skipped instead of stopping the playlist. Install with `uv tool install` from the repo, and run `ytphone --doctor` to check everything. ffmpeg installs itself on first use.

<img src="https://raw.githubusercontent.com/notnotnotnoone/ytphone/HEAD/assets/readme/demo.gif" alt="ytphone downloading a playlist and showing a QR code" width="800">

## Agent tools

- **[ai-sync](https://github.com/notnotnotnoone/ai-sync)**: one hub that syncs MCP servers, skills and instructions across Claude, Codex, Gemini, Opencode and CommandCode. It's preview-first: nothing writes until you pass `--apply`. Skills are additive, so it never deletes files that only exist on the destination. Provider overlays let you ship a skill to one agent without leaking it to the rest. An optional allowlist manifest controls exactly which skills sync. It's at 0.1 beta, Windows-first.
- **[roadmap-gen](https://github.com/notnotnotnoone/roadmap-gen)**: a Git-versioned visual roadmap and task board for any repo, built so AI agents can update it and you can read it. It's zero-dependency: Python stdlib plus plain HTML, CSS and JS. The highway map shows versions as interchanges, subsystems as lanes and tasks as mile markers. The task board filters by status, milestone or keyword. Double-click the HTML file to open it offline. A validator runs as a pre-commit check.

---

## How I work

I use four AI coding agents. Most of these projects went through many rounds of building, reviewing and fixing, not one prompt.
