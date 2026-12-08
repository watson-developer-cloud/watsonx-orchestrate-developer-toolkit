# Genesys iframe — watsonx Orchestrate Agent Assist

Reference implementation for the token-exchange server required when embed security is enabled for the watsonx Orchestrate agent assist dashboard in Genesys.

## Usage

1. Place your RSA private key file in the `keys/` directory (the example key is for local development only)
2. Open `src/create-jwt.js` and update:
   - `PRIVATE_KEY` — update the filename to match your key file
   - `ALLOWED_ORG_IDS` — replace with your Genesys organization ID(s)
   - `ALLOWED_ENVIRONMENTS` — optionally restrict which Genesys environments are accepted (e.g. `mypurecloud.com`)
3. Install dependencies: `npm install`
4. Start the server: `node src/server.js` (runs on port 3100)

The server must be reachable over HTTPS at a public URL.

## Configuring `agentAssistEmbed-genesys.html`

Set `EMBED_HOST_URL` at the top of `agentAssistEmbed-genesys.html` to the default origin where `agentAssistEmbed.html` is hosted.

You can also override this value dynamically at runtime by passing a `hostUrl` or `embedHost` query parameter to the loader iframe. The correct dashboard path (`/agentAssist` or `/wxochat`) is automatically resolved based on the host URL.

The Genesys login page cannot be shown in an iframe. When an agent's Genesys session has expired, the loader shows a sign-in button that opens the login page in a popup. For this to work, the iframe sandbox options of the Genesys integration must include `allow-popups` and `allow-popups-to-escape-sandbox`.

Refer to the [Genesys integration docs](https://www.ibm.com/docs/en/watsonx/watson-orchestrate/base?topic=platform-integration-genesys#configuring-agent-assist-mode) for more information.
