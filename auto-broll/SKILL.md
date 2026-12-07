---
name: auto-broll
description: Edit talking-head videos with human-style pacing, Pixabay vertical B-roll cutaways, HyperFrames animated overlays, and FFmpeg compositing.
---
# Auto B-Roll & Retention Video Editor

When editing a video in the current folder:
1. **A-Roll Pacing:** Inspect the source video with `ffprobe`/`ffmpeg`, remove dead air and long breath pauses, and apply subtle 108% punch-in zooms on emphatic hook or CTA sentences.
2. **Intent-Driven B-Roll Rules:** Keep the speaker's face on screen during emotional claims, direct hooks, and CTAs. Insert B-roll or UI overlays ONLY when showing visual proof of a claim (e.g., missed notifications, slow websites, AI automation workflows).
3. **Fetch Vertical B-Roll via Pixabay:** Query `https://pixabay.com/api/videos/?key=$PIXABAY_API_KEY&q=<encoded_query>&orientation=vertical&per_page=3` using `curl`, extract the `videos.medium.url` or `videos.large.url` MP4 link, and download 2–3 second cutaway clips into `./assets/broll/`.
4. **Custom Motion Assets:** Use `hyperframes` (or HTML/PNG overlays composited via FFmpeg) to generate clean notification cards, stat pills, or chat UI mockups in `./assets/overlays/`.
5. **Final Render:** Composite A-roll, B-roll cutaways (scaled/cropped to `1080x1920` 30fps without stretching), overlays, and mobile-safe captions (leaving bottom 25% clear for Reels/TikTok UI) into `final-reel.mp4`.
