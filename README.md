# IMD PICKS — Beyond the Odds

| Deliverable | Frame size | Duration | Frame rate |
| --- | --- | --- | --- |
| [Landscape master](artifacts/video.mp4) | 3840 × 2160 (16:9) | 60 seconds | 24 fps |
| [Portrait cut](video-9x16.mp4) | 2160 × 3840 (9:16) | 60 seconds | 24 fps |

Both exports use H.264 with 4:2:0 chroma, AAC-LC stereo at 48 kHz, and MP4 fast start. English subtitles are burned in. The portrait cut uses shot-by-shot reframing and repositions the website captures, subtitles, and title cards for a vertical screen.

The landscape master is 59.36 MiB and the portrait cut is 7.62 MiB. The portrait cut is compressed to fit the 8 MiB source upload limit, which reduces fine detail in fast action. Each export contains 1,440 video frames. The landscape mix measures −16.5 LUFS integrated with a −2.2 dBTP peak.

The edit follows the existing preview from the beach-volleyball save to the sports montage, coin flip, Swarm research, product demo, and logo reveal. It uses a new generated rear-angle opening image with a slow camera move, then cuts to the original athlete-recovery footage. The sports shots are trimmed from the preview's generated source footage and upscaled for the 4K masters. [Original preview and source pull request](https://github.com/identity-md-launches/launch-3580-imd-picks/pull/1)

The English male narration uses a synthetic neural voice, directed phrase by phrase with changes in pace, pitch, and pauses. The original stereo score and sound design add surf, a coin accent, rhythmic impacts, and a logo sting. The score ducks under dialogue.

The demo uses captures of the live homepage, wallet prompt, sports selection interface, price tiers, and a verified public report on four NHL games. The report shows a completed historical payment and delivery. During capture, the site could not retrieve upcoming ESPN schedules and no funded wallet was available for a fresh purchase, so the demo ends the checkout sequence at the real pricing panel before cutting to the historical report. The live price is 1 IMD for 1–4 events, 1.5 IMD for 5–9, or 2 IMD for 10–14, plus Ethereum gas. The narration reflects those separate starting-price and event-cap claims. [Live site](https://imdpicks.com/) · [Public four-game report](https://imdpicks.com/#/r/0xc2f1dc5a545184c011abf99c458c403f8fa5a0e33f370555f08ba9a11752342f/26523980)

Both delivered exports were checked with FFprobe and fully decoded with FFmpeg.
