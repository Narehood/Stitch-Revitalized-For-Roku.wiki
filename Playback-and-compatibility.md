# Playback and compatibility

## Roku and quality requirements

The published app requires **Roku OS 15.1 or newer**. Codec, resolution and available memory vary by device. Quality options also depend on what the streamer broadcasts and what Twitch exposes.

Stitch keeps 1080p, 1440p and 2160p preferences where offered and supported. A high-resolution entry in Settings is not proof that every Roku or stream can play that rendition. Wider 1440p and device coverage remain under verification.

**Settings → Playback → Video quality** sets startup preference. You can change quality in the player without removing the higher supported options.

## Enhanced Broadcasting and the built-in splitter

Some Twitch streams combine audio and video in a CMAF format Roku cannot play directly. Stitch's **Built-in Enhanced Broadcasting Splitter**, under **Settings → Advanced**, separates supported streams on the Roku. It defaults to On; a saved Off choice remains Off.

Supported clear AVC/AAC streams can use this path without a separate computer. Splitting changes packaging, not the codec. Unsupported codecs or layouts can still fail.

## Optional audio/demux service

For streams needing the external service:

1. Run the service on a computer reachable from the Roku.
2. Enter that computer's address in **Settings → Advanced → Demux service URL (optional)**.
3. Keep the computer/service running while it is used.

A local example is `http://192.168.1.50:8080`; use the address of your own computer. `localhost` on the Roku points to the Roku. The service's `/health` endpoint should report healthy status.

Leave the URL empty to disable the external service. Docker is optional; a direct Python installation is supported. See the [service setup and compatibility guide](https://github.com/Narehood/Stitch-Revitalized-For-Roku/blob/main/fmp4-demux-proxy/README.md) for current commands and supported versions.

The service separates tracks without transcoding. It cannot make an unsupported video codec playable. Mixed MPEG-TS ads inside separated CMAF are a known limitation.

## Lower live latency

**Settings → Playback → Lower live latency** is experimental and defaults to Off. It tries to keep playback closer to the broadcast by adjusting the live playlist window. Reopen the stream after changing it.

A shorter window can reduce buffering headroom. If playback reloads or stutters, turn it Off while investigating. Delay varies by stream, Roku, network and ad transitions; no particular match to a phone or desktop is guaranteed.

## Ads and recovery

Some Roku-only playback paths briefly stop at ad transitions and reconnect. Seamless ad handling remains under investigation.

Stitch uses bounded recovery for playback errors, frozen streams and long buffering. Repeated failures can show Try again/Back. Lower quality can reduce bandwidth or decoding load, but chat and network issues can also affect 720p.

See [Troubleshooting](Troubleshooting) for checks that separate chat workload from ordinary buffering.

## Experimental watch credit

**Settings → Playback → Twitch watch credit** defaults to Off and requires Twitch sign-in. It reports supported live-viewing progress while playback advances; paused/stalled time does not count.

A bounded test observed progress for one reward campaign. Drops, Channel Points, watch streaks and annual recap credit are **not guaranteed**. Turning chat off does not turn off this separate preference.

Watch credit, Hype Train and pin interfaces are undocumented and may change. The [technical evidence and limitations](https://github.com/Narehood/Stitch-Revitalized-For-Roku/blob/main/docs/TWITCH_WATCH_CREDIT.md) record what has been checked.

## Privacy and account data

**Optional diagnostics** in Advanced defaults to Off and concerns app usage/device details. Keep Twitch credentials, installer passwords and signed stream URLs private.

Sign-out preserves saved preferences and the separate device identity used for anonymous browsing.
