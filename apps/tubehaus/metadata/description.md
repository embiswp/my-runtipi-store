TubeHaus is a private YouTube client: the familiar YouTube layout without a Google account, ads or tracking. Your devices only talk to your server, which fetches videos from YouTube itself through Cloudflare WARP.

#### Features
- YouTube-style home grid, player and keyboard shortcuts, plus a remote-friendly TV mode
- Subscriptions, history and playlists stored on your server, shared across all devices
- Own accounts (one library per person), guests and optional single sign-on
- Live captions for live streams (whisper.cpp), send to TV, Calm mode

#### First start
1. Open the app. A new server asks for a **6-digit setup code**, which is printed in the logs of the `tubehaus-server` container.
2. Choose how it will be used (*just me*, *family*, *anyone* or *no sign-in*) and create your account.
3. Everything else is under **Settings → Server settings**.

If the app is exposed to the internet, choose *just me* or *family* — with *no sign-in* everyone shares one library.

The native apps (Android, TV, desktop, iPad/iPhone) can connect to this server under Settings → *TubeHaus server*.

Source and docs: https://github.com/biolend83/tubehaus — independent open-source software, not affiliated with YouTube or Google.
