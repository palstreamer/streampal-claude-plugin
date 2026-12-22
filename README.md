# Streampal Clip Editor for Claude

Make vertical clips for TikTok, Shorts and Reels by asking Claude.

- "Find xqc's newest Kick clips and set the first one up for TikTok."
- "Trim this clip to the first 20 seconds, square, with the caption HE SAID WHAT."

Claude finds the clip, sets the trim, shape, caption and speed, and gives you a link. Open it, check the preview and press Render. Your own device makes the video.

## What it costs

Nothing, and you need no account. Free exports carry a small Streampal watermark, and a paid clip plan removes it. A free [Streampal](https://streampal.gg) account adds captions written from speech and saves your edits.

## Use it in Claude

In Claude's connector settings, add a custom connector with this address. Leave the sign in options as they are, because it needs none:

    https://streampal.gg/api/mcp

In Claude Code, install the plugin instead:

    /plugin marketplace add palstreamer/streampal-claude-plugin
    /plugin install streampal-clip-editor@streampal

## What is in it

- One skill, `make-a-clip`, that tells Claude how to set a clip up.
- One connector to `https://streampal.gg/api/mcp`, with two read only tools. `find_kick_clips` lists a Kick channel's public clips. `open_in_clip_editor` makes the editor link.

It runs no code on your computer and installs nothing else.

## What it sends

Claude sends the connector the channel name or clip link you ask about, and the settings you want, such as the trim and the caption. Streampal looks the clip up on Kick and puts the settings in the link. It does not save them to a Streampal account or database.

The connector never sees your Streampal account, and Claude never receives the finished video. It loads Kick clips by link. For any other video, add the file in the editor yourself.

Streampal is not affiliated with Kick or TikTok.

Privacy: https://streampal.gg/privacy. Help: https://streampal.gg/help or support@streampal.gg.

## License

MIT, for the files in this repository. The Streampal editor and website are not part of it.
