[README.md](https://github.com/user-attachments/files/35894980/README.md)
# Zerxsy Streaming Suite
Windows Electron streaming dashboard. Requires Windows 10/11 for desktop loopback capture.

## Build an installer on GitHub
Create a repository and upload the contents of this folder (including hidden `.github`). Enable Actions. Run **Windows installer** using Run workflow, then download the artifact ZIP and run its EXE. To publish a release, push a version tag such as `v1.0.0`; the workflow attaches the EXE to the release. The installer is unsigned, so Windows may warn about the publisher. No installer is bundled in this source archive.

## Local development
Install Node.js 22, then run `npm install`, `npm start`. Run `npm run dist` on Windows to build the NSIS installer. `npm run check` checks JavaScript syntax.

## OBS
Keep the app open. Click Capture desktop audio and play sound. Copy the desired browser source URL into OBS. Use 1920x1080 or a size appropriate to the overlay. The local server starts automatically, binds only to loopback, and falls back to a free port if 3080 is occupied; update OBS URLs if the port changes. No audio is sent to OBS by the visualizer; configure OBS audio separately.

## Integrations
Spotify: supply an OAuth access token from your own Spotify developer application with `user-read-currently-playing` scope. The app polls the real currently-playing API every 15 seconds; expired tokens must be replaced manually. Spotify token is encrypted with Electron safeStorage when available. Twitch: supply a valid Helix token and matching client ID plus channel login. Kick: supply a valid official API bearer token with channel read access and channel slug. Both integrations query live channel status on demand. Automatic OAuth login, token refresh, live platform chat and follower/subscriber event ingestion are not implemented. Chat and alerts are manually triggered from the dashboard. The local overlay endpoint is readable by other local processes; do not enter private chat or secrets in overlay messages.

## Verification
Source syntax can be checked on any platform. Windows audio capture, installer execution and authenticated API calls require testing on a Windows machine with real credentials. No code signing is configured.
