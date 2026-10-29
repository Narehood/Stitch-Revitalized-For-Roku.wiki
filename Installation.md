# Install or update Stitch

Use the packaged ZIP from [Releases](https://github.com/Narehood/Stitch-Revitalized-For-Roku/releases). The old beta invitation expired in May 2025 and is no longer the installation route documented here.

## Requirements

- A Roku running **OS 15.1 or later**.
- Developer mode enabled on that Roku.
- A computer on the same local network with a web browser.
- The release asset named **Stitch-Revitalized-For-Roku.zip**. Keep it zipped. GitHub's “Source code” archive is a different download.

The latest published package is [Stitch 3.2.0](https://github.com/Narehood/Stitch-Revitalized-For-Roku/releases/download/v3.2.0/Stitch-Revitalized-For-Roku.zip).

## Enable developer mode

From the Roku Home screen, enter this remote sequence:

**Home ×3, Up ×2, Right, Left, Right, Left, Right.**

Follow the developer setup screen to enable its installer, accept Roku's agreement, set your own installer password and restart. Record the local address shown by the Roku.

[Roku's developer-mode and sideloading guide](https://developer.roku.com/dev/docs/developer-setup) provides the platform instructions. A Roku has one sideloaded application slot; installing another development app replaces the current one.

## Install the release ZIP

1. Download the release asset above.
2. Open the Roku's local address in a browser on the same network.
3. Sign in to the Development Application Installer with username **rokudev** and the password you created.
4. Upload **Stitch-Revitalized-For-Roku.zip** and complete the installer action.
5. Wait for installation to finish and Stitch to launch.

Use the actual address of your Roku. Developer mode and the installer password are separate from your Twitch sign-in.

## First launch and Twitch sign-in

You can browse and watch public content without signing in. Anonymous Following shows public recommendations rather than an account's followed channels.

For account features, open the sign-in page and follow the Twitch code or QR instructions displayed on the TV. If the code expires, request a new one. Stitch obtains its device identity separately; an account login is not a requirement for ordinary public playback.

## Update an existing sideload

Download the new release ZIP and upload it through the same installer. Sideloaded copies need a manual package update. Installing the same ZIP again does not add new features.

Settings are stored on the Roku; sign-out preserves preferences. Avoid deleting the app or clearing its data as a routine update step. Registry retention can depend on the package/developer identity, so do not assume every replacement preserves account data.

The released 3.2.0 ZIP does **not** include the raid-handoff preview. See [release and preview status](Release-notes-and-preview).

## Build from source

For contributors, the [repository build instructions](https://github.com/Narehood/Stitch-Revitalized-For-Roku#build) cover Node.js 24, dependencies, checks and packaging. The resulting channel ZIP is `out/Stitch-Revitalized-For-Roku.zip`.

Keep private device settings outside tracked configuration files. Building a package does not deploy it to a TV.
