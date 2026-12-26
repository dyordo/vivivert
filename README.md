# ViviVert

[ViviVert](https://vivivert.com/) is a free audio and image converter that runs in your browser. You don't need an account, and the files you convert are processed on your own device instead of being uploaded to a server.

This repository is the public home for ViviVert's documentation, changelog, and user feedback. **The ViviVert website itself is closed source.** This repo does not contain the site's source code. It holds:

- a guide for checking, with your browser's developer tools, that your files are not uploaded ([PRIVACY-VERIFICATION.md](PRIVACY-VERIFICATION.md))
- the changelog ([CHANGELOG.md](CHANGELOG.md))
- an issue tracker for bug reports and format requests

## What it does

### Audio

- **Convert** WAV, FLAC, M4A (including iPhone Voice Memos), OGG, AAC, OPUS (including WhatsApp voice notes), WEBM, MP3, and the audio track of MP4 videos.
- **Output** MP3 at 128, 192, 256, or 320 kbps, or uncompressed 16-bit PCM WAV.
- **Adjust** the sample rate (Original, 44.1, 48, or 22.05 kHz) and channels (Original, Stereo, or Mono).
- **[Trim](https://vivivert.com/audio-trimmer/)** on a waveform, with fade in/out and optional normalization.
- **[Boost or normalize volume](https://vivivert.com/audio-normalizer/)**: peak and RMS analysis, automatic normalization to -0.5, -1, or -3 dB, manual gain, and a soft limiter.
- **Batch**: drop several files at once and download the results as one ZIP.

### Images

- [WebP to PNG](https://vivivert.com/webp-to-png/) (keeps transparency) and [WebP to JPG](https://vivivert.com/webp-to-jpg/)
- [HEIC/HEIF to JPG or PNG](https://vivivert.com/heic-to-jpg/)
- [PNG to JPG](https://vivivert.com/png-to-jpg/), [JPG to WebP](https://vivivert.com/jpg-to-webp/), [SVG to PNG](https://vivivert.com/svg-to-png/)
- [Compress and resize](https://vivivert.com/image-compressor/): set the quality, a maximum width (1920, 1280, or 800 px), or a target size (100 KB, 200 KB, 500 KB, or 1 MB), and export as PNG, JPG, or WebP.
- Image input formats: WebP, HEIC/HEIF, PNG, JPG, GIF, BMP.

The interface is available in English, [简体中文](https://vivivert.com/zh/), [日本語](https://vivivert.com/ja/), [Español](https://vivivert.com/es/), [Deutsch](https://vivivert.com/de/), and [Français](https://vivivert.com/fr/).

## How local processing works

Decoding, resampling, and encoding happen inside the browser tab:

- **WebAudio API** decodes and processes audio.
- **lamejs** encodes MP3.
- **FFmpeg WebAssembly**, loaded only when a format needs it, handles formats the browser can't decode natively.
- **HTML5 Canvas** draws, resizes, and re-encodes images.
- **A HEIC decoder**, also loaded on demand, reads iPhone HEIC/HEIF photos.

Your files stay in the browser's memory while they are converted. The site does load its own static files, and it uses Google Analytics 4 for basic traffic statistics. [PRIVACY-VERIFICATION.md](PRIVACY-VERIFICATION.md) shows how to tell those requests apart from a file upload, using the Network panel in Chrome or Firefox.

## Feedback

- **Bugs**: [open a bug report](https://github.com/dyordo/vivivert/issues/new?template=bug_report.md). Please don't attach private files; describe the file type and settings instead.
- **New formats or features**: [open a format request](https://github.com/dyordo/vivivert/issues/new?template=format_request.md).
- **Support, privacy, or DMCA**: [support@vivivert.com](mailto:support@vivivert.com)
- **Business, press, or partnerships**: [hello@vivivert.com](mailto:hello@vivivert.com)

ViviVert is meant for files you own or have the right to use. It does not support DRM removal.
