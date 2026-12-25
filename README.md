# Ansari Bilal

I build small tools that fix one thing properly. Mostly things I needed and could not buy: a way to run Linux developer tools on an Android phone, a command file that keeps a project's commands in one place, an installer that puts the right AI agent skills on the right machine.

I am self-taught, based in Ahmedabad, India, and I build at night around a full-time job. Everything listed here is public and still running.

- [ansaribilal.com](https://ansaribilal.com) — my writing and project notes
- [ansaribilal.art](https://ansaribilal.art) — an archive of AI image and video prompts, organised into collections and credited to their creators

## On PyPI

Seven packages, all installable with `pip`, all MIT.

| Package | What it does |
|---|---|
| [`lotr-skills`](https://pypi.org/project/lotr-skills/) | A catalogue of 26,582 AI agent skills (365 canonical, 12 kingdoms) and a command that installs the ones you need into Claude Code, Cursor, Cline, Codex or Antigravity: `lotr find` searches, `lotr add` installs. `pip install lotr-skills` (v1.6.2) |
| [`agent2drive`](https://pypi.org/project/agent2drive/) | Connects an agent to your Google Drive in one command, with hash-verified uploads and a scope that only touches files it created. `pip install agent2drive` |
| [`imgagent`](https://pypi.org/project/imgagent/) | Takes a query from search to ranked, validated, downloaded images with a manifest, deterministic and with no LLM in the loop. `pip install imgagent` |
| [`ytagent-cli`](https://pypi.org/project/ytagent-cli/) | A YouTube downloader for cloud agents: a chain of download methods, every file verified, and the real error from each method when they all fail. `pip install ytagent-cli` |
| [`xthread-agent`](https://pypi.org/project/xthread-agent/) | Any public X/Twitter status URL in, the reconstructed thread and its media as JSON and files out. No login, no API keys, no browser. `pip install xthread-agent` |
| [`agent-video-downloader`](https://pypi.org/project/agent-video-downloader/) | `yt-dlp` for agents: TikTok, Instagram, Douyin, Rednote, Reddit and X.com through one command, with a job queue and a dead-letter path. `pip install agent-video-downloader` |
| [`agent-video-studio`](https://pypi.org/project/agent-video-studio/) | A content brief plus source TikToks becomes one finished 16:9 YouTube compilation, blurred background and centred source, no editor involved. `pip install agent-video-studio` |

## Worth a look

- **[MomoStack](https://momoverse.cv/apps/momostack)** — offline-first Android vault for links, screenshot OCR and notes. Zero telemetry, signed releases; live on the [Indus/PhonePe Appstore](https://indusapp.store/lot5plt4) and [APKPure](https://apkpure.com/momostack/com.momostack.app), listed on [Product Hunt](https://www.producthunt.com/products/momostack); Google Play closed testing. Source: [momostack-android](https://github.com/Bilal140202/momostack-android).
- **[perfect-srt](https://ansaribilal.com/blog/perfect-srt-subtitle-fixer-gates-2026/)** — subtitle quality pipeline with protected names and pass/fail gates; produces broadcast-ready English subtitle files from foreign-language video.
- **[Nisa Silk Fab](https://nisasilkfab.com)** — our family textile business in Ahmedabad; I run its online presence (WooCommerce, Amazon.in, Flipkart).

- **[linuxify](https://github.com/Bilal140202/linuxify)** — runs Linux developer tools and AI coding CLIs (Cline, Codex, Aider) on an Android phone through Termux and proot. No root, no Docker.
- **[snip](https://github.com/Bilal140202/snip)** — keeps a project's commands in one committable `.snips` file instead of in someone's memory. Fuzzy matching, variable prompts, auto-detection from eleven file types.
- **[the-lord-of-the-skills](https://github.com/Bilal140202/the-lord-of-the-skills)** — installs AI agent skills for whichever coding tool you use (Claude Code, Cursor, Cline, Aider, Codex, Antigravity) from one catalogue of 26,582 skills. `pip install lotr-skills`, then `lotr find` / `lotr add`.
- **[agent2drive](https://github.com/Bilal140202/agent2drive)** — connects an AI agent to Google Drive in one command, with size, MD5 and SHA-1 verification on every upload and a scope that only touches the files it created.
- **[momotts](https://github.com/Bilal140202/momotts)** — an Android speech studio that runs entirely on the phone: on-device voice models, no cloud, no upload.
- **[AuraGallery](https://github.com/Bilal140202/AuraGallery)** — search a photo library by describing what is in it. On-device image search, no account, no upload.
- **[universal-transcriptor](https://github.com/Bilal140202/universal-transcriptor)** — turns a video or audio file into an English transcript and subtitle file, with a QA pass instead of a best guess.
- **[comet-x-browser](https://github.com/Bilal140202/comet-x-browser)** — a mobile browser for Android with an AI agent inside it that can drive the page, and a switch that hands control back to you.

If you want the longer version of who I am and how I got here, [the About page on my site](https://ansaribilal.com/about/) has it.

Built and maintained with help from [Muse](https://muse.ai/join), my personal AI agent — try it via my invite (referral code `1RPZ2J`; redeem in Settings within 48 hours of joining and we both get 1 billion Muse tokens).
