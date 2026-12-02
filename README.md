# Code Pulse Mirror

A QR-paired phone-camera mirror for desktop browsers.

## What it does
- The desktop page creates a one-time pairing link and QR code.
- Scan it with a phone, open the link, and tap **Start phone camera**.
- The phone camera streams to the desktop over WebRTC.
- Phone controls send mirror effects, zoom, and horizontal flip to the desktop.

## Run it
1. Publish this repository with GitHub Pages (Settings → Pages → Deploy from a branch → `main` / `/(root)`).
2. Open the HTTPS Pages URL on your computer.
3. Scan the QR code with your phone and open the link.
4. Allow camera access and keep the phone page open.

## Technical notes
- Static frontend: no app server or database is required for this prototype.
- Video travels peer-to-peer using WebRTC via PeerJS.
- PeerJS's public cloud signaling server is used to establish the peer connection. It is a third-party service, not operated by Code Pulse.
- Some networks block direct peer-to-peer connections. In that case the connection may fail; a production version should use a managed TURN relay.
- Camera access requires HTTPS (or localhost) and explicit browser permission.
- The page does not record or upload video to an application storage bucket. Network routing depends on the WebRTC connection and may use a relay if one is configured.
- External browser libraries are loaded from public CDNs.

## Privacy and safety
Anyone with the active QR link can attempt to join the session, so only scan/share it with someone you trust. The desktop checks a random session key before accepting a call. Refresh the desktop page to rotate the pairing key and peer ID.
