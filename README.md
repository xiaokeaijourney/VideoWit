<!--
Maintained by hand for the GitHub repository page. The site (https://videowit.com) is the source of truth
for tools and limits; update this file when a tool is added or a limit changes.
-->

# VideoWit — Free Browser Video Tools (No Upload)

[![Website](https://img.shields.io/badge/Website-videowit.com-0ea5e9)](https://videowit.com)
[![Tools](https://img.shields.io/badge/Tools-8-635bff)](https://videowit.com/#tools)
[![No upload](https://img.shields.io/badge/No%20upload-files%20stay%20on%20your%20device-10b981)](https://videowit.com/about)

**VideoWit** is a set of free, single-purpose video tools that run entirely in your browser. Convert video to GIF or MP3, compress a video, or turn audio into a video. The work happens on your device with ffmpeg.wasm (and WebCodecs where supported), so your files are never uploaded. No install, no sign-up, no watermark.

- **Website**: https://videowit.com
- **All tools**: https://videowit.com/#tools
- **About**: https://videowit.com/about
- **Privacy**: https://videowit.com/privacy
- **Terms**: https://videowit.com/terms
- **Contact**: support@videowit.com

---

## Tools

| Tool | What it does | Desktop / phone limit | Page |
| --- | --- | --- | --- |
| **MP4 to GIF Converter** | Trim a clip, pick 8–24 fps and 320–720 px, get a looping GIF | 250 MiB / 100 MiB | https://videowit.com/video-to-gif |
| **Video to MP3 Converter** | Extract an audio track as MP3 at 64–320 kbps, with trimming | 500 MiB / 100 MiB | https://videowit.com/video-to-mp3 |
| **Video Compressor** | Target size (10, 25, 50 MiB or custom), CRF quality, scale and audio options; exports MP4 (H.264) | 500 MiB / 100 MiB | https://videowit.com/video-compressor |
| **MP3 to MP4 Converter** | Put an audio track over a cover image (or black) and export MP4 for YouTube, Shorts or Reels | 100 MiB | https://videowit.com/audio-to-video |
| **MOV to GIF Converter** | iPhone and Mac MOV files to GIF, including HEVC clips | 250 MiB / 100 MiB | https://videowit.com/mov-to-gif |
| **MOV to MP3 Converter** | Pull the audio out of iPhone / QuickTime MOV files | 500 MiB / 100 MiB | https://videowit.com/mov-to-mp3 |
| **AVI to MP4 Converter** | Convert AVI (Xvid, DivX, MJPEG) to MP4 with H.264 + AAC | 500 MiB / 100 MiB | https://videowit.com/avi-to-mp4 |
| **WAV to MP3 Converter** | Convert WAV to MP3 at 128, 192 or 320 kbps | 500 MiB / 100 MiB | https://videowit.com/wav-to-mp3 |

Each page does one job. Format pages (MOV, AVI, WAV) reuse their family's engine with format-specific copy and presets, so a new input format is a new page rather than a different converter.

---

## How it works

1. **Pick a tool.** One page, one task.
2. **Choose a file.** Drag it in or pick it from the file dialog.
3. **Set the options.** Trim, frame rate and width for GIF; bitrate and audio track for MP3; target size, CRF, scale and audio for compression; resolution and cover image for audio-to-video.
4. **Convert locally.** The first run downloads the FFmpeg engine (about 32 MB); later runs reuse the cached copy.
5. **Download.** The result is saved from the browser — no upload or download round trip.

---

## Why run it in the browser

- **Private by design.** The file is read locally and handed back as a download; nothing is sent to a server.
- **No install, no sign-up.** Open the page and convert.
- **One task per page.** Clear steps and sensible defaults instead of a timeline editor.
- **Works on phones.** Safari and Chrome on iPhone and Android are supported, with a 100 MiB cap.
- **Two engines where they help.** The compressor uses WebCodecs when the browser supports the codec, and falls back to FFmpeg.wasm once; the other tools use FFmpeg.wasm.

---

## Formats and limits

- **GIF**: input MP4, MOV, WebM, MKV, AVI and most other video formats; output is an animated GIF that loops. GIF is limited to 256 colors per frame, so size grows quickly with length, frame rate and width.
- **MP3**: reads the audio stream from MP4, MOV, WebM, MKV and most other containers, and re-encodes with LAME. Videos with several audio tracks let you choose one. Silent videos have nothing to extract.
- **Compression**: output is always MP4 with H.264 video and fast-start indexing. Audio can be kept, re-encoded to AAC or removed. "Target Size" budgets the bitrate, checks the finished bytes and reports whether the target was met; a target that is too tight can still miss.
- **Audio to video**: MP3, WAV, M4A, AAC, FLAC, OGG and Opus are accepted; the result is an MP4 with H.264 video and AAC audio, with the picture repeated for the length of the track.
- **Memory**: the browser holds the whole file in memory, so a file under the limit can still exhaust memory. Limits are 250 MiB for GIF, 500 MiB for MP3 extraction and compression, and 100 MiB for audio-to-video; phones are capped at 100 MiB.
- **Not a video editor**: there is no timeline, so you cannot join clips, add subtitles or apply filters.

One MiB is 1,048,576 bytes. A service that advertises "25 MB" may mean 25,000,000 bytes, so choose a slightly smaller custom target and check the actual output.

---

## Technology

- **Frontend / server**: TanStack Start (React SSR) + Vite, deployed on Cloudflare Workers.
- **Processing**: FFmpeg 0.12.9 compiled to WebAssembly, single-threaded (no COOP/COEP), served from Cloudflare R2 and cached by the browser; WebCodecs + Mediabunny for supported compression tasks, with an FFmpeg fallback.
- **Data**: Cloudflare D1 for optional accounts, error reports and telemetry; the FFmpeg core lives outside the Worker bundle in R2.
- **Auth (optional)**: Better Auth on D1 — email/password, password reset and Google sign-in. No account is needed to use a tool.
- **Analytics**: Plausible, Ahrefs and consent-based GA4. Events carry tool slugs and reasons, never file names or personal data.
- **Errors**: browser errors are posted to `/api/beacon` and kept for 30 days.

---

## FAQ

**Does VideoWit upload my videos?**
No. The tools run ffmpeg.wasm in your browser and your files stay on your device. Only anonymous usage events and error reports are sent.

**Is it free?**
Yes. Every tool is free, with no watermark and no sign-up.

**Do I need an account?**
No. An account is optional and only adds conveniences such as sign-in across visits.

**How big can my files be?**
250 MiB for GIF creation, 500 MiB for MP3 extraction and video compression, and 100 MiB for audio-to-video on a computer. Phones are capped at 100 MiB for every tool.

**Why is the first conversion slower?**
The browser downloads the FFmpeg engine (about 32 MB) the first time. It is cached afterwards, so later conversions skip the download — encoding still takes time.

**Does it work on a phone?**
Yes, in Safari or Chrome on iPhone and Android, up to 100 MiB. Long or high-resolution clips are slow on phones; trim first.

**Will I lose quality?**
A GIF is limited to 256 colors per frame; the converter builds a palette from your clip to keep gradients and skin tones clean. MP3 quality depends on the bitrate you choose. Compression re-encodes by design — high-quality CRF settings stay close to the original, while smaller targets soften detail.

**Can I join clips or add subtitles?**
No. VideoWit is a set of single-purpose converters, not a timeline editor.

---

<!--
Suggested GitHub repository settings (not rendered):

Description:
Free browser video tools — video to GIF, video to MP3, video compressor and audio to video. Files never leave your device.

Website:
https://videowit.com

Topics:
video-converter, video-to-gif, video-to-mp3, video-compressor, audio-to-video, ffmpeg-wasm, webcodecs, browser-based, no-upload, privacy, cloudflare-workers, tanstack-start
-->
