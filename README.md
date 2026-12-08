# Livewave — private livestream studio

Upload this folder's contents to the root of your GitHub repository. GitHub Pages is not sufficient: the app requires a Node.js server.

## Deploy from GitHub to Render
1. Create a GitHub repository (private recommended), then upload these files.
2. In Render create a Web Service and connect your repository.
3. Runtime: Node; build command: `npm install`; start command: `npm start`.
4. Set environment variables: `HOST=0.0.0.0`, `ROOM_CODE` to a strong private random passphrase, and optionally `GEMINI_API_KEY` to a new key. Never commit keys. Render provides PORT automatically.
5. Deploy and open the HTTPS service URL. Share only with trusted invitees.

Gemini model can be configured with `GEMINI_MODEL` to a supported generateContent model. AI comments and viewer counts are explicitly labeled. Screen vision is opt-in; use only non-sensitive content. See LOCAL-SETUP.txt for limitations and optional TURN configuration. This is a private prototype with in-memory state, not a moderated public platform. Free hosting may sleep or restart. Cross-network media may require TURN; no relay service is included.
