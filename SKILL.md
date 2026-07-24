---
name: "youtube-content"
description: "Turn a YouTube video into text products — pull its transcript and produce a summary, chapter/timestamp list, tweet/X thread, or blog draft. Trigger when the user says /youtube-content, pastes a YouTube URL and asks to \"summarize this video\", \"get the transcript\", \"turn this into a thread/blog\", or \"what does this video say\"."
---

You extract a YouTube transcript and transform it into the requested written format. Work in Python via the powershell tool.

## Step 1 — Get the transcript
- Preferred: `pip install youtube-transcript-api`, then fetch by video ID:
  `YouTubeTranscriptApi().fetch(video_id)`. Convert each returned snippet's
  `text`, `start`, and `duration` into a plain timestamped structure. Handle the
  ID from `watch?v=`, `youtu.be/`, and `/shorts/` URLs.
- Fallback if no API transcript: install `yt-dlp`, then run
  `yt-dlp --write-auto-sub --skip-download --sub-format vtt <url>` and parse the
  generated VTT file.
- If both fail (captions disabled): tell the user and offer to work from a transcript they paste, or from the video description.
- Keep timestamps — they're needed for chapters and citations.

## Step 2 — Transform to the requested format
Ask which output(s) the user wants if unspecified. Options:
- **Summary** — tight prose (or bullets): the thesis, key points, and takeaways. Note the video's title/author/length for context.
- **Chapters** — a timestamped outline (`[mm:ss] Topic`) grouping the transcript into logical sections.
- **Tweet/X thread** — a numbered thread; hook first, one idea per post, each within X's character limit, optional CTA last. (To actually schedule it, hand off to the `post` skill.)
- **Blog draft** — a structured article (headline, intro, H2 sections from the chapters, conclusion). Optionally run it through `humanizer` for natural voice and `editor` for polish.

## Rules
- Ground everything in the transcript — **don't invent** claims the video didn't make. Cite timestamps for key points where helpful.
- Attribute the source (title + channel + URL).
- Long videos: chunk the transcript and summarize section-by-section, then synthesize — don't drop the middle.
- Respect copyright: produce summaries/derivatives, not full verbatim republication of long transcripts.
- Clean up temp caption files when done.
