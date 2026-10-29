# Settings reference

Open Settings from the top navigation. The grouped panels are **Playback**, **Chat**, **Emotes**, **Browsing** and **Advanced**. Breadcrumbs show your location. **Back** or **Left** returns to the parent; **Up** from the first row also returns through the hierarchy.

Defaults below describe a new preference. Saved choices are retained, including a saved built-in splitter Off choice. Preferences are stored for the active profile.

**Released baseline: 3.2.0.** The Raids row is an unreleased PR #149 preview and will not appear in the released 3.2.0 ZIP.

## Playback

Choose startup quality, experimental lower latency and watch credit.

| Setting | Default | What it changes |
| --- | --- | --- |
| Video quality | Automatic | Choose the startup quality. A preferred resolution falls back to the nearest lower option, or the lowest available if none is lower. You can still change quality while watching. Choices: Automatic, Highest available, Lowest (uses less data), 2160p, 1440p, 1080p, 720p, 480p, 360p, 160p. |
| Lower live latency | Off | **Experimental.** Try to stay closer to the live broadcast. May cause more buffering on some devices or connections. Takes effect when opening a stream. |
| Twitch watch credit | Off | **Experimental.** report live viewing to Twitch while signed in. Rewards, watch streaks and recap credit are not guaranteed. Takes effect when opening a stream. |
| Raids | Ask to join | **Unreleased preview; see [raid status](Release-notes-and-preview#raid-handoff-preview).** Choose whether to ask before joining an outgoing raid, follow automatically, or stay here. Requires Twitch sign-in and Roku OS 16 or newer. Works independently of chat. Choices: Ask to join, Follow automatically, Off. |

## Chat

Control chat processing, layout, timing, text size and chat events.

| Setting | Default | What it changes |
| --- | --- | --- |
| Enable chat | On | Turn off to stop chat connections, emotes and chat events. Takes effect when chat opens. |
| Show chat when a stream starts | Off | Opens live chat using your chosen layout. You can show or hide chat while watching. Chat is available for live streams. |
| Chat layout | Beside video | Show chat beside the video or over the full-screen video. Takes effect when chat opens. Choices: Beside video, Over video. |
| Chat overlay position | Bottom right | Choose a corner for chat when Over video is selected. Choices: Top left, Top right, Bottom left, Bottom right. |
| Chat overlay background | 50% | Background opacity over video. Chat text and emotes stay fully visible. Choices: 25%, 50%, 75%, 100%. |
| Chat timing | Match video | Match video delays messages to follow the stream. Live shows new messages as they arrive and may reveal reactions before the video. Takes effect when chat opens. Choices: Match video, Live (no added delay). |
| Chat text size | Large (16) | Size of chat messages. Emotes and badges scale with it. Choices: Extra small (10), Small (12), Medium (14), Large (16), Extra large (18), Largest (20). |
| Hype Trains in chat | Off | **Experimental.** Show the current Hype Train level and progress in live chat. Experimental; updates may be delayed. Takes effect when opening a stream. |
| Pinned messages in chat | Off | **Experimental.** Show the current pinned message above live chat. Press Down when player controls are hidden to read its full text. Experimental; updates may be delayed. Takes effect when opening a stream. |

For large or fast-moving rooms, **Enable chat → Off** is the persistent manual way to stop chat work. Stitch can also pause chat for a stream session when sustained measured overload accompanies playback recovery. There is no viewer-count cutoff or guarantee that every stall triggers protection. Read [busy-chat guidance](Chat-and-emotes#busy-streams-and-automatic-chat-pause).

## Emotes

Choose emote providers and animation for live chat.

| Setting | Default | What it changes |
| --- | --- | --- |
| Animate chat emotes | On | Animate one visible emote at a time on supported Roku devices. Other emotes stay still. Takes effect when chat opens. |
| BetterTTV emotes | On | Show BetterTTV emotes in live chat. |
| 7TV emotes | On | Show 7TV emotes in live chat. |
| FrankerFaceZ emotes | On | Show FrankerFaceZ emotes in live chat. |

## Browsing

Choose stream card size and channel order.

| Setting | Default | What it changes |
| --- | --- | --- |
| Stream grid | Comfortable | Choose larger cards or fit more streams on screen. Takes effect when opening a content page. Choices: Comfortable, Compact. |
| Floating focus | Off | Move the highlight left and right across channel, video and category rows. Off keeps the highlight in its current fixed position. |
| Browse: live channel order | Viewers (High to Low) | How live channels are ordered on the Browse page. Choices: Recommended, Viewers (High to Low), Viewers (Low to High), Recently Started. |
| Following: offline channel order | Streamer Name | How offline channels you follow are ordered on the Following page. Choices: Streamer Name, Followers (High to Low), Followers (Low to High). |

## Advanced

Configure playback compatibility and optional diagnostics.

| Setting | Default | What it changes |
| --- | --- | --- |
| Built-in Enhanced Broadcasting Splitter | On | Play supported combined audio and video streams on this Roku without another computer. Changes take effect when opening a stream. |
| Demux service URL (optional) | Empty | Some Twitch streams package audio and video together in a way Roku can't play directly. If you run Stitch's optional demux service on your network, enter its address, for example http://192.168.1.20:8080. Leave empty to turn it off. |
| Optional diagnostics | Off | Share app usage and device details to help improve Stitch. Off by default. Changes take effect on next app start. |

## Applying changes

Read the description shown under each setting. Grid density applies when opening a content page; chat layout, timing and animation apply when chat opens; quality, lower latency, watch credit and service compatibility apply on subsequent playback setup as described. Optional diagnostics changes apply on the next app start.

**Sign out** is available for account management. It clears account credentials while preserving preferences and the independent device identity used for public browsing.

For practical examples, see [Using Stitch](Using-Stitch), [Chat and emotes](Chat-and-emotes) and [Playback compatibility](Playback-and-compatibility).
