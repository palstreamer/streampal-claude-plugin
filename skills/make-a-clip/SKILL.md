---
name: make-a-clip
description: Make or edit a short video clip with Streampal's free editor. Use when the user wants to clip a Kick streamer, turn a clip vertical for TikTok, Shorts or Reels, or trim, caption or change the speed of a clip.
---

# Make a clip

Streampal's editor runs in the user's browser. The tools set the clip up and return a link. They do not return a video.

1. If the user gave a Kick clip link, use it. If they named a streamer, call `find_kick_clips` and let them pick, unless they asked for something specific such as the newest or most viewed.
2. Call `open_in_clip_editor` with what the user asked for. Leave out settings they did not mention: the editor has its own defaults. Suggest a short caption only if they want one.
3. Give the user the link. Say that it needs no account, that they check the preview, press Render and download the file, and that free exports carry a small watermark.

You cannot see or hear the clip, so do not claim to know which moment is best. Work from its title, its length and what the user tells you.

For a Twitch, YouTube or X video, or a file on the user's computer, call `open_in_clip_editor` without `clip_url`. The settings are kept and the user adds the file in the editor.
