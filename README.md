# hnt-video-pipeline

**Grok Bot agents that turn a history topic into a fact-checked, published video for [History Not Taught](https://historynottaught.com).**

This repository is a public overview of the workflow I run with Grok / Grok Bot — agents, subagents, routines, and browser automation — from a story idea to YouTube, Facebook, and the History Not Taught website. The production source code stays private. What you see here is the architecture, live results, and sample frames from videos that have already been published.

## What it does

A topic moves through one pipeline:

**story / topic → research + fact-check → script → TTS voice → visuals (public-domain archives + AI / Veo clips) → edit + captions → multi-platform upload**

1. **Topic** — an under-told history story, often timed to a news hook.
2. **Research and fact-check** — every claim is checked against reliable sources (archives, official records, and reputable reporting) before it enters the script.
3. **Script** — a narration built only from sourced facts.
4. **TTS voice** — a synthetic narration track, disclosed when the video is published.
5. **Visuals** — public-domain and Creative Commons archival photographs and footage (U.S. National Archives, presidential libraries, official military media, Wikimedia Commons) mixed with AI-generated cinematic clips, including Veo / Flow. Recreations are labeled on screen as dramatizations, and archival stills carry on-screen credits.
6. **Edit and captions** — picture, captions, loudness, and music are cut into a finished video. The same research supports both long-form videos and vertical reels / Shorts.
7. **QA** — a final pass on facts, credits, AI labels, captions, and audio.
8. **Upload** — YouTube, the History Not Taught Facebook Page, and a sourced article on [historynottaught.com](https://historynottaught.com).

## How Grok Bot orchestrates it

I run the pipeline with Grok Bot:

- **Agents and subagents** — separate workers handle research, scripting, voice, archival image gathering, AI clip generation, and the final render, so those jobs do not block each other.
- **Routines** — recurring publishing and channel-check work runs on a schedule.
- **Browser automation** — a browser-capable worker generates cinematic shots in Flow and carries out site or social steps that only exist in a logged-in web UI.

I stay in the loop for topic choice, fact-sensitive calls, and anything that goes live.

## Architecture

```mermaid
flowchart TD
    T[Topic / news hook] --> R[Research and fact-check]
    R --> S[Script]
    S --> V[TTS voice]
    S --> A[Public-domain archives<br/>NARA, presidential libraries,<br/>official military media, Wikimedia]
    S --> I[AI / Veo / Flow clips<br/>labeled as dramatizations]
    V --> E[Edit, captions, loudness]
    A --> E
    I --> E
    E --> Q[QA]
    Q --> YT[YouTube]
    Q --> FB[Facebook Reels / Page]
    Q --> WEB[historynottaught.com]

    subgraph Orchestration["Grok Bot orchestration"]
        R
        S
        V
        A
        I
        E
        Q
    end
```

Agents, subagents, routines, and browser automation sit around this flow. The production code that wires them together is not in this repository.

## Results

Live channels and recent work:

- Facebook Page: [History Not Taught on Facebook](https://www.facebook.com/profile.php?id=61595936894589)
- Facebook Reels: [reel/2708523182930054](https://www.facebook.com/reel/2708523182930054), [reel/2221410621780025](https://www.facebook.com/reel/2221410621780025)
- Website: [historynottaught.com](https://historynottaught.com)
- YouTube: [youtube.com/@historynottaughtyt](https://www.youtube.com/@historynottaughtyt)
- Intro video: [The History They Skipped](https://youtu.be/3ppJZpy6hYE)

Facebook Page Insights, as of 3 December 2026:

| Metric | Result |
| --- | --- |
| Followers | about 6,678 |
| Views in last 28 days | about 519,533 (100% organic) |
| Views from non-followers | 97.8% |
| Top audience | United States 85.8% |

Top Facebook videos in November 2026: USS Houston (~187K views), SS United States (~124K), Edmund Fitzgerald (~56.7K).

YouTube Studio, 28 days ending 5 December 2026 (6–7 December had not landed in Studio yet):

| Metric | Result |
| --- | --- |
| Views | 23,843 |
| Watch time | 370.7 hours |
| Subscribers | 20 → 52 in a few weeks |

History Not Taught YouTube channel:

![History Not Taught YouTube channel](docs/youtube-channel.png)

History Not Taught homepage:

![History Not Taught homepage](docs/historynottaught-homepage.png)

Intro video thumbnail:

![The History They Skipped](docs/intro-video-thumbnail.jpg)

Sample frames from published 9:16 reels (archival stills and footage, on-screen captions, source credits, and HNT end-card):

<p align="center">
  <img src="docs/frame-pearl-harbor-arizona.jpg" alt="Pearl Harbor reel frame: USS Arizona, 7 December 1941, National Archives" width="220">
  <img src="docs/frame-pearl-harbor-second-wave.jpg" alt="Pearl Harbor reel frame: second wave, National Archives" width="220">
  <img src="docs/frame-hormuz-f16.jpg" alt="Strait of Hormuz reel frame: F-16" width="220">
  <img src="docs/frame-vincennes-tomcat.jpg" alt="Strait of Hormuz reel frame: F-14 Tomcat, U.S. Navy footage, 1988" width="220">
</p>

Short demo cut from the Pearl Harbor 85th-anniversary reel:

![Demo clip from the Pearl Harbor 85th-anniversary reel](docs/demo-pearl-harbor.gif)

## Tech stack

- **Orchestration:** Grok / Grok Bot — agents, subagents, routines, and browser automation
- **Edit and media:** Python and ffmpeg
- **Voice:** text-to-speech narration, disclosed as synthetic
- **Visuals:** public-domain and Creative Commons archives (NARA, presidential libraries, official military media, Wikimedia Commons); AI cinematic clips (Veo / Flow), labeled as dramatizations
- **Publishing:** YouTube, Facebook, and the History Not Taught website

## Repository layout

```text
.
├── README.md          # This overview
├── LICENSE            # MIT
└── docs/              # Screenshots, reel frames, and a short demo GIF
    ├── demo-pearl-harbor.gif
    ├── frame-hormuz-f16.jpg
    ├── frame-pearl-harbor-arizona.jpg
    ├── frame-pearl-harbor-second-wave.jpg
    ├── frame-vincennes-tomcat.jpg
    ├── historynottaught-homepage.png
    ├── intro-video-thumbnail.jpg
    └── youtube-channel.png
```

This repository does not include production source code, credentials, or publishing keys.

## Roadmap

- More 15+ minute long-form videos, especially U.S. history and politics topics that already keep viewers watching
- Vertical reels and Shorts cut from the same research, with a link back to the long-form video
- Keep the research-to-publish loop tight so a timely history story can ship the same day as the news hook

## Author

**Bharat Lal Hirwani** — engineer in India. I built and run History Not Taught.

- X: [@bharattech43](https://x.com/bharattech43)
- YouTube: [@historynottaughtyt](https://www.youtube.com/@historynottaughtyt)
- Site: [historynottaught.com](https://historynottaught.com)

## License

The documentation and media in this repository are licensed under the MIT License. See [LICENSE](LICENSE). This repository does not include the production pipeline's source code.
