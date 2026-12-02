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


## NUIV Intelligent AI Assistant

The multi-model assistant lives in `/assistant/` so it does not overwrite the existing root experience.

After GitHub Pages publishes the main branch, open:

`https://nightmare702.github.io/nuiv/assistant/`

### Connect models
1. Open **Model & API settings**.
2. Create an OpenRouter API key at https://openrouter.ai/keys.
3. Paste the key into the assistant and save it.
4. Select a model from the live catalogue, or use Auto.
5. Use **Compare models** to send one prompt to several provider families.

The assistant supports models available through OpenRouter, including OpenAI, Anthropic, Google, DeepSeek and others. A real provider request requires a valid key and may incur charges. The key is saved in this browser's local storage and is never committed to this repository. Do not use this on a shared device.

### Current assistant scope
- Working model-backed chat and provider/model selection.
- Multi-model comparison.
- Browser-local conversation history and editable memory.
- Planning mode and approval-first design.
- No arbitrary computer, filesystem, email, or account actions are enabled yet.
- The assistant is a static GitHub Pages app; model requests go directly from the browser to OpenRouter. For production-grade secret isolation, move requests behind a server-side API before using it on shared/public devices.
