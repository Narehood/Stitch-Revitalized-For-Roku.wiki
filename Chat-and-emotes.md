# Chat, emotes and busy streams

Chat is available for live streams. VOD and clip chat replay is not supported.

## Enable, hide or fully disable chat

**Settings → Chat → Enable chat** defaults to **On**. Use the player's chat control to show or hide it. **Show chat when a stream starts** separately chooses whether the panel opens at startup; that setting defaults to Off.

To fully disable chat processing:

1. Open **Settings → Chat**.
2. Set **Enable chat** to **Off**.
3. Close and reopen chat, or reopen the stream, to apply the setting.

Off stops chat connections, emote loading/animation and chat-event work. If you open the panel while disabled, it displays:

> Chat is disabled in Settings.

You can leave **Enable chat** On and hide the panel during normal watching. Hidden chat stops its chat/emote workers; the master Off setting is the persistent choice when you want chat disabled.

## Busy streams and automatic chat pause

Fast-moving chat can use enough processing/rendering resources to affect some Roku TVs. This can happen on large streams, including rooms with tens of thousands of viewers. Message rate, emotes and device capability matter more than the viewer-count label.

Stitch limits chat work and can automatically pause chat **for the current stream session** when it sees both:

- Fresh, sustained measurements of expensive chat work.
- Playback stress that actually enters buffering/stall recovery.

The panel then shows:

> Chat is too fast for this TV. Chat is paused for this stream.

This session pause preserves your saved Enable chat preference and remains in effect through same-session quality changes or recovery. Leaving the player and opening a stream starts a new session; a busy room may trigger protection again.

**For a large stream that keeps stuttering, manually set Enable chat to Off.** Automatic protection is selective: ordinary network buffering alone does not trigger it, and it may not activate for every performance problem. No fixed 30k/40k/50k viewer threshold automatically turns chat off. Large-room stability is still being verified; improvements do not establish that every 720p or 1080p stall is fixed.

## Layout and timing

| Setting | What it does |
| --- | --- |
| Chat layout | **Beside video** uses a side panel; **Over video** keeps the video full size |
| Chat overlay position | Chooses one of four corners for Over video |
| Chat overlay background | Chooses 25%, 50%, 75% or 100% background opacity; text and emotes stay opaque |
| Chat text size | Scales messages, emotes and badges |
| Chat timing → Match video | Holds messages to follow the stream's playback delay; the default |
| Chat timing → Live (no added delay) | Shows new messages as they arrive, which may reveal reactions before the video |

Reopen chat after layout or timing changes. Live timing still processes incoming chat. To eliminate chat processing, use Enable chat → Off.

Connection notices distinguish connecting, reconnecting, waiting for messages and syncing with video. Very busy rooms can lose older queued messages as Stitch catches up.

## Emotes and animation

**Settings → Emotes** controls BetterTTV, 7TV and FrankerFaceZ providers. Each defaults to On. Twitch emotes and Unicode emoji are also supported, and unavailable images have readable fallbacks.

**Animate chat emotes** defaults to On. On supported devices, one visible BTTV/7TV animation or supported Twitch subscriber GIF attachment can animate at a time. Other emotes stay static. Device/resource limits or a failed animation use a static fallback.

You can turn animation off while keeping static emotes. Full chat Off also stops emote work.

## Chat events and optional banners

Subscription/resubscription, gift, incoming raid, Bits and Channel Points reward notices can appear in ordinary chat. An incoming raid notice is distinct from the unreleased [outgoing raid-handoff preview](Release-notes-and-preview#raid-handoff-preview).

Two optional experimental settings default to Off:

- **Hype Trains in chat** shows current level/progress.
- **Pinned messages in chat** shows a moderator's current pin. With player controls hidden, press **Down** to read its full text; **Back** or **Continue watching** closes it. Updates can be delayed.

Disabling or automatically pausing chat suppresses these chat features. **Twitch watch credit** is a separate Playback option and is not automatically disabled with chat. Its reward/recap limitations are described in [playback compatibility](Playback-and-compatibility#experimental-watch-credit).

For broken characters or emotes, include an exact text example when [reporting the issue](Troubleshooting#report-a-problem). Avoid posting private messages or account credentials.
