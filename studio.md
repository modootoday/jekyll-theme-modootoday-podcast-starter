---
title: Studio & signal chain
description: How Example Radio captures, levels, edits, chapters, and publishes each episode from dynamic microphone to open RSS.
summary: A reproducible four-stage audio workflow targeting -16 LUFS stereo loudness, -1 dBTP true peak, chapter timestamps, and Markdown transcripts.
sources:
  - title: "Audio Engineering Society TD1008: Loudness Recommendations for Internet Audio"
    url: https://www.aes.org/technical/documentDownloads.cfm?docID=731
  - title: "Podcast Standards Project: Technical Specifications"
    url: https://podcaststandards.org/
author: Example Radio
date: 2026-12-11
---
Consistent sound keeps listeners comfortable across phones, headphones, and car speakers without touching the volume dial. This page documents the compact, repeatable signal chain behind every episode.

![Example Radio studio signal chain showing microphone capture, loudness leveling, editing, and RSS publishing above an audio waveform](/assets/images/studio-signal.svg)

## Four-stage production workflow

1. **Capture (48 kHz / 24-bit WAV).** Record close to a dynamic mic in a quiet room with a gentle `80 Hz` high-pass filter.
2. **Level and master (`-16 LUFS` stereo / `-19 LUFS` mono).** Normalize loudness with a `-1.0 dBTP` ceiling to prevent lossy clipping.
3. **Add notes & chapters.** Trim pauses, add chapters every 3–5 minutes, verify links, and publish a clean transcript excerpt.
4. **Publish to open feeds.** Record exact `audio_length` bytes so Jekyll regenerates [feed.xml](/feed.xml), [feed.json](/feed.json), and Markdown twins.

## Reference targets

| Parameter | Target | Notes |
| --- | --- | --- |
| Recording format | `48 kHz / 24-bit` WAV | Lossless master archive before distribution encode |
| Stereo loudness | `-16 LUFS` | Integrated loudness across the full episode |
| Mono loudness | `-19 LUFS` | Equivalent perceived level for single-channel voice |
| True-peak ceiling | `-1.0 dBTP` | Headroom for AAC and MP3 encoders |
| Chapter spacing | 3–5 minutes | Scannable jump points matching show notes |
| Feed enclosure | Accurate `audio_length` in bytes | Supports reliable seeking in podcast apps |

See the signal chain in action on [Episode 3: No framework](/episodes/3/), or learn about our publishing principles on [About Example Radio](/about/).
