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

![Example Radio studio signal chain showing microphone capture, loudness leveling, editing, and RSS publishing above an audio waveform](/assets/images/studio-signal.svg){: width="960" height="360"}

## Four-stage production workflow

1. **Capture (48 kHz / 24-bit WAV).** Record close to a cardioid dynamic microphone in a quiet room with soft furnishings. Apply a gentle `80 Hz` high-pass filter to reduce desk rumble without thinning vocal warmth.
2. **Level and master (`-16 LUFS` stereo / `-19 LUFS` mono).** Normalize integrated loudness to match internet audio standards with a `-1.0 dBTP` true-peak ceiling so speech stays intelligible without clipping during lossy encoding.
3. **Edit show notes, chapters, and transcript.** Cut long pauses, add chapter timestamps every three to five minutes, verify source links, and publish a clean transcript excerpt alongside the audio player.
4. **Publish to open feeds.** Export the final audio asset, record its exact byte length in `audio_length`, and let Jekyll regenerate [feed.xml](/feed.xml), [feed.json](/feed.json), and the episode's Markdown twin automatically.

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
