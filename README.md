# hnt-video-pipeline

How my Grok Bot agents turn a history topic into a fact-checked, published video.

This repository is a public overview of the workflow I use for [History Not Taught](https://historynottaught.com). It documents the stages, tools, and rules. The production pipeline itself is private.

## Overview

I write or pick a history topic. Grok Bot agents then research it, fact-check every claim, write a script, generate a synthetic voice track, edit the video with public-domain or Creative Commons archival photos, run a quality check, and publish it with an AI/synthetic-media label.

A finished example is the [History Not Taught intro](https://youtu.be/3ppJZpy6hYE): real archival photos, sourced facts, and a disclosed synthetic voice. No AI-generated images.

## Pipeline

```mermaid
flowchart TD
    A[Topic] --> B[Research and fact-check]
    B --> C[Script]
    C --> D[Synthetic voice]
    D --> E[Archival photos]
    E --> F[Edit, captions, and loudness]
    F --> G[QA]
    G --> H[Publish with AI label]

    E -.- I[Public domain or CC sources<br/>Wikimedia Commons, NARA<br/>Credits tracked]
```

1. **Topic** — a history story worth telling, usually one that is lightly covered or often skipped.
2. **Research and fact-check** — claims are checked against reliable sources before anything is written into the script.
3. **Script** — a narration script based only on sourced facts.
4. **Synthetic voice** — a generated narration track. This is always disclosed at publish time.
5. **Archival photos** — public-domain or Creative Commons photographs, with credits tracked. No AI-generated images are used for history videos.
6. **Edit, captions, and loudness** — picture, captions, and audio levels are assembled into a finished cut.
7. **QA** — a final check that facts, credits, captions, and audio are in order.
8. **Publish with AI label** — the video goes to YouTube, Facebook, and/or Instagram, with the required synthetic-media label.

## Tools

- Grok Bot agents for research, fact-checking, scripting, and orchestration
- Python for supporting tools around the edit
- ffmpeg for video and audio processing
- Wikimedia Commons and the U.S. National Archives (NARA) for archival stills

## Rules

- No AI-generated images in history videos. Photographs come from public-domain or Creative Commons archival sources, and credits are tracked.
- Every fact in the script is sourced.
- Synthetic voice is disclosed when the video is published.

## Demo

- Site: [historynottaught.com](https://historynottaught.com)
- Intro video: [youtube.com/watch?v=3ppJZpy6hYE](https://youtu.be/3ppJZpy6hYE)
- YouTube: [Bharat Hirwani Tech](https://www.youtube.com/@techwithbharathirwani)
- X: [@bharattech43](https://x.com/bharattech43)

## Screenshots

History Not Taught homepage:

![History Not Taught homepage](docs/historynottaught-homepage.png)

History Not Taught YouTube channel:

![History Not Taught YouTube channel](docs/youtube-channel.png)

Intro video thumbnail:

![History Not Taught intro thumbnail](docs/intro-video-thumbnail.jpg)

## License

The README and files in `docs/` in this repository are licensed under the MIT License. See [LICENSE](LICENSE). This repository does not include the production pipeline's source code.
