# Snap video by Monz

**An open-source agent skill that rebuilds a watermark-free video downloader inside your own Muse.**

Paste a link from TikTok, YouTube, Facebook, Bilibili, Instagram, or X — get the original video back, clean, with quality options up to 4K, delivered as an iPhone-ready MP4 (H.264 + AAC) that saves straight to the Photos library.

[🇻🇳 Tiếng Việt](README.vi.md)

## Why a skill, not an app?

Most downloaders ask you to trust a random website with your links. This package works the other way around: it is a single `SKILL.md` specification that your own AI agent reads and uses to build the tool for you, inside your own account, with your own history. Nothing to install, no third-party downloader site, no account to create.

## How to use

1. Send your Muse the link to this repo — no file download needed (GitHub's mobile site doesn't even show a ZIP download button).
2. Say: *"Read the skill in this link and build Snap video by Monz for me."*
3. Your Muse builds a dedicated Space in your account, verifies it against a real public link, and hands it over ready to use.

## Features

- **Six platforms** — TikTok, YouTube, Facebook, Bilibili, Instagram, and X
- **Watermark-free originals** — the source video, not a screen recording
- **Quality picker** — choose your resolution, up to 4K
- **iPhone-ready output** — MP4 with H.264 video + AAC audio, saves straight to Photos
- **Snap history** — every download is kept in a list for one-tap re-download
- **Honest errors** — failures report the real reason (private video, blocked platform, oversized file), never a generic "could not fetch"
- **Bilingual UI** — English / Tiếng Việt switch built into the tool

## How it works

The skill in [`snap-video-by-monz/SKILL.md`](snap-video-by-monz/SKILL.md) is the complete build specification: interface, backend behavior, and hard rules learned from running the tool in production. The backend it specifies runs on [yt-dlp](https://github.com/yt-dlp/yt-dlp) + [ffmpeg](https://ffmpeg.org/), resolves public links server-side, transcodes to H.264 + AAC when needed, and self-heals if yt-dlp disappears from the runtime.

## Limitations

- Public videos only, 80MB max per download
- Short clips (TikTok style) work best; long videos at high quality may need a lower quality setting
- Douyin is not supported — it blocks server-side downloads, and the tool says so clearly when it sees a Douyin link
- Bilibili metadata resolves, but its CDN may block downloads from some server IPs
- Your copy starts with an empty history and runs under your own Muse account

## License

[MIT](LICENSE) — built by [@tungzu89](https://github.com/tungzu89). Forks and reuse welcome; that is the point of publishing it as a skill.
