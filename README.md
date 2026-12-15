# Geminids 2026 — Night-to-Sunrise Over Hyderabad

Astrophotography showcase from the peak night of the **2026 Geminids Meteor Shower** (**13–14 Dec 2026**, Hyderabad, India • `17.47° N, 78.31° E`), captured with a fixed **Canon EOS 600D** (`18mm f/3.5`, `15s` exposures, `1,617` night-to-dawn frames) paired with a GoPro 4K sunrise sequence.

## Live Site
- GitHub Pages: **https://neilghosh.github.io/geminids-2026/**

## Adding YouTube Video Links
Large `.mp4` masters are kept locally and excluded via `.gitignore` (`.mp4` > GitHub's 100 MB limit). After uploading any video to YouTube, paste its share URL (`https://youtu.be/...`, `https://www.youtube.com/watch?v=...`, or `https://youtube.com/shorts/...`) into `youtube_url` inside [`videos.json`](videos.json) and push:

```json
{
  "id": "labeled-sunrise",
  "youtube_url": "https://youtu.be/YOUR_VIDEO_ID"
}
```

`index.html` automatically extracts the video ID and embeds a responsive privacy-enhanced YouTube player (`youtube-nocookie.com`).
