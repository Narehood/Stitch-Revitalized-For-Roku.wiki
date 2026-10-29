# Release notes and preview features

The current published package is **[3.2.0](https://github.com/Narehood/Stitch-Revitalized-For-Roku/releases/tag/v3.2.0)**, published October 28, 2026. See [all releases](https://github.com/Narehood/Stitch-Revitalized-For-Roku/releases) for package downloads and earlier changes.

## 3.2.0

- Grouped Settings: Playback, Chat, Emotes, Browsing and Advanced, with breadcrumbs and parent navigation.
- Optional floating focus, Off by default, plus Comfortable/Compact grids across stream directories.
- Clearer thumbnail previews and player text, with live duration, category name/art and repeating long titles.
- Player metadata retained across quality changes and missing recent-channel titles filled.
- Restored Enable chat control, On by default, with a disabled-panel notice.
- Bounded chat parsing/rendering and a session-only automatic pause when measured chat overload accompanies playback recovery.
- Emote-cache, nested Settings and title-marquee fixes, plus shorter redundant regression runs.

## Features carried forward

Earlier modernization added local channel pins, the recent sidebar, player channel actions, preferred startup quality, VOD bookmarks, chat layout/timing controls, third-party emotes and bounded animation. It also added optional Hype Train/pinned-message banners, experimental watch credit, built-in supported-stream splitting and an optional external demux service.

Feature presence does not establish every device or workload: heavy chat, ad transitions, unsupported formats and reward reporting have [documented limits](Playback-and-compatibility).

## Raid handoff preview

**Not included in the published 3.2.0 ZIP.** Work is tracked in [PR #149](https://github.com/Narehood/Stitch-Revitalized-For-Roku/pull/149). An open PR or passing tests do not mean it has been released.

The preview adds **Settings → Playback → Raids**:

| Choice | Behavior |
| --- | --- |
| Ask to join — default | Shows **Join raid / Stay here** for a detected outgoing raid |
| Follow automatically | Opens the detected destination without asking when the player can safely hand off |
| Off | Does not start raid detection |

Detection uses Twitch's outgoing raid event and runs independently of chat. It requires Twitch sign-in and the native WebSocket API documented for **Roku OS 16 or later**. Older/anonymous viewing retains ordinary playback. An incoming raid notice in chat does not redirect playback.

With a connected watcher, a finished/error-ended video can wait up to two minutes for a raid. Back leaves immediately. Join releases the old playback owner before opening the destination; Stay after playback has ended returns to browsing. Another active dialog can defer the offer.

Controlled notifications on an OS 15.3 TV verified the native prompt, Stay, Join, return to browsing and both raid/error arrival orders. A native Task probe checked cleanup execution with placeholder resources. **Genuine Twitch delivery and real TLS socket cleanup on supported OS 16 hardware remain unverified.** A simulated notification does not establish live EventSub delivery.

No viewer needs to wait in a busy channel merely to test the prompt. Actual delivery still needs a real outgoing raid, or a controlled supported transport test followed by real-world acceptance.
