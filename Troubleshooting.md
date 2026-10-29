# Troubleshooting

Start by recording your **Stitch version**, **Roku model**, **Roku OS version**, stream/channel and selected quality. Use the [current release package](https://github.com/Narehood/Stitch-Revitalized-For-Roku/releases) when reproducing a release issue.

## Buffering, stuttering or repeated reloads

1. If chat is open, try **Settings → Chat → Enable chat → Off**, then reopen the stream. This fully stops chat work.
2. If automatic protection paused chat, note the “Chat is too fast for this TV” notice. The saved chat preference remains unchanged.
3. Turn **Lower live latency** Off if enabled.
4. Try a lower available quality and compare another channel.
5. Check the local network and whether the same stream has problems elsewhere.

Automatic chat pause needs sustained measured overload together with accepted playback recovery. It does not trigger on viewer count alone and is not guaranteed to catch every stall. Large-room verification is still open, including 30k–50k viewer rooms. Buffering at 720p can also have causes beyond resolution.

If playback still fails with chat fully Off, include that result in the report. **Live (no added delay)** changes message timing and continues processing chat.

## “Chat is disabled in Settings”

Set **Settings → Chat → Enable chat → On**, then reopen chat or the stream. **Show chat when a stream starts** controls initial visibility separately.

## “Chat is too fast for this TV”

Stitch has paused chat for this stream session to protect playback. You can continue watching. Leaving the player and reopening starts a new session, but a very busy room may trigger the pause again. Use Enable chat → Off for a persistent manual choice.

## Missing quality choices or playback errors

- Available choices depend on the stream's renditions and the Roku's codec support.
- Preferred quality falls back when the selected resolution is unavailable.
- Keep the built-in splitter enabled for supported Enhanced Broadcasting streams.
- For audio/format errors, check [compatibility and optional service setup](Playback-and-compatibility).
- Expired, removed or subscriber-only VODs can require a different recording or a valid Twitch subscription.

## Following navigation looks different

**Settings → Browsing → Floating focus** controls whether selection moves across cards or stays in its fixed position while content shifts. It defaults to Off. This setting is separate from title text scrolling.

**Stream grid** controls three-column Comfortable versus four-column Compact. Reopen the page after changing it. If you see persistent blank gaps or missing selection, report the page, layout and focus setting.

## Blurry thumbnails, text or missing player details

Use the latest package; 3.2.0 includes preview-decoding, player-detail and title-scrolling fixes. Individual Twitch thumbnails can still reflect a low-quality source image.

For a new problem, identify whether it affects a card thumbnail, title, player controls, category art or the video itself. Include whether it starts immediately or only after a quality change. A photo with the affected area can help.

## Broken chat characters or missing emotes

Provide a short exact text/emote example and the affected channel. Note enabled providers and animation settings. Current improvements do not prove the cause of every missing character; reproducible examples help distinguish incoming text, offsets, fonts and image failures.

## Sign-in or installation problems

- Expired sign-in code: request a new code and follow the current TV instructions.
- Cannot reach the Roku installer: check the displayed local address, developer mode and network connectivity.
- Upload rejected: use the packaged release ZIP, not a source archive.
- Old beta invite: use [sideload installation](Installation); the 2025 invite has expired.

## Report a problem

Search [existing issues](https://github.com/Narehood/Stitch-Revitalized-For-Roku/issues), then include:

- Stitch version and whether it is a release or preview build.
- Roku model and OS version.
- Channel/VOD/clip and approximate time.
- Selected quality and whether lower latency is enabled.
- Chat enabled/visible state, timing mode, animation state and any automatic-pause notice.
- Steps to reproduce and what happens with chat fully Off.
- A safe screenshot or short text example if useful.

Do not post OAuth tokens, passwords or signed playlist URLs. Use ordinary channel links rather than private playback URLs.
