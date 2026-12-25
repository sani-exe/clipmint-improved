<p align="center"><img src="web/icons/icon-192.png" width="88" alt="Clipmint"></p>

<h1 align="center">Clipmint</h1>

<p align="center"><b>A free, open-source AI video clipper for the web.</b><br>
Long video in. Captioned, reframed, vertical clips out.</p>

<p align="center">
  <a href="https://sani-exe.github.io/clipmint-improved/"><b>Open Clipmint in your browser</b></a>
</p>

## What it does

- Paste a YouTube or Twitch link in the original app integrations when available; otherwise drop a local video into the browser.
- Transcribe whole videos with Fast, Accurate or Best Whisper quality and cache the result for instant reopening.
- Find the best standalone moments and score each clip from 0–99 across hook, flow, value and trend.
- Reframe speakers to 9:16, 1:1 or 16:9 with face tracking, including split-screen framing for two speakers.
- Choose from 9 animated caption styles with AI keyword highlights, emojis, word editing and 10 caption languages.
- Apply pause removal, punch-in zooms, subtle sound effects, hook titles and progress bars.
- Search the transcript, highlight a passage and turn it into a clip.
- Use the AI coach for tips, hook-title variants, improved start/end points and post copy.
- Save reusable brand kits with logos, watermarks and end-card calls to action.
- Enhance voice, add music that ducks under speech and shape the final audio mix.
- Edit on a timeline: split, delete, drag to trim, change speed and volume, and undo or redo.
- Add titles, text, label pills, highlighters, lower thirds, number badges, part labels, arrows, circles, underlines, boxes, comment replies, subscribe/follow buttons and emoji stickers.
- Add B-roll images or videos as full-screen cutaways or picture-in-picture with a slow Ken Burns zoom.
- Adjust 8 color presets, brightness, contrast, saturation, vignette, film grain and cinematic bars.
- Apply transitions at cuts, including zoom punch, flash, whip, glitch and dip to black.
- Export 1080p MP4 or WebM, export all clips at once, and download cover images or SRT captions.
- Frame-render exported video for smooth H.264 output, with a real-time browser recording fallback where needed.
- Offer a gaming layout with the webcam above gameplay, adjustable framing and face positioning.
- Cache transcription models in the browser and reopen processed videos instantly.
- Keep transcripts, captions and edits saved locally in the browser for reopening without reprocessing.

## Privacy

Transcription, face tracking, editing and rendering run in the browser. Video files are not uploaded. If an optional AI provider is connected, only transcript text is sent to that provider.

## Requirements

- A recent Chrome, Edge, Firefox, Safari, Brave, Arc or Opera browser (2023 or newer).
- 8 GB of RAM is recommended for videos longer than an hour.
- Browsers with WebCodecs provide frame-perfect export; browsers without WebCodecs use real-time recording.
- Keep the tab visible while rendering. A 60-second clip takes approximately 60 seconds to export.

## Run locally

From the repository root:

```bash
cd web
python3 -m http.server 8080
```

Open `http://localhost:8080`.

## Deploy

Pushing to `main` deploys the contents of `web/` to GitHub Pages.

## AI providers

Optional AI providers improve clip picking and provide the AI coach. Providers are configured in the browser.

| Provider | Get a key |
| --- | --- |
| Groq (free tier) | [console.groq.com/keys](https://console.groq.com/keys) |
| Google Gemini (free tier) | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) |
| Claude API (Anthropic, paid) | [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys) |
| OpenAI (paid) | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) |
| OpenRouter (free models available) | [openrouter.ai/keys](https://openrouter.ai/keys) |

API keys are stored only in the browser and sent only to the selected provider.

## Credits

Built with Claude. Third-party components and licenses are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

MIT License.
