# Social Nexus
A mobile-first, static group-chat frontend for an external simulation engine. The included interface does not generate simulated messages independently. Three placeholder characters are supplied in a starter group.

## Run
Open `index.html` on a browser, or serve the folder using `python -m http.server 8000`. GitHub Pages can host the static file. Create a new repository named `social-nexus`, upload `index.html`, `README.md`, and `test.cjs`, then enable Settings > Pages > Deploy from a branch > main / (root). No repository was created by this delivery.

## ChatGPT subscription mode (manual)
Send a message or choose ChatGPT bridge. Copy its prompt into your own ChatGPT conversation (including your existing engine instructions there), then paste the returned JSON into the bridge and import replies. This works without an API key; it is not automatic account authentication. No passwords, session cookies, or API keys are requested. Remotely hosted Sign in with ChatGPT plan usage needs OpenAI access approval: https://developers.openai.com/siwc/request-client-id . API billing is separate. The app does not access ChatGPT memories automatically.

## Engine adapter (automatic)
Settings > Existing engine > HTTPS endpoint. Your server must accept a POST with JSON content type and permit the frontend origin via CORS. The interface sends this envelope:

```json
{"version":1,"reason":"user message","group":{"id":"group-uuid","name":"Room","context":"engine instructions","members":[{"id":"character-uuid","name":"Name","profile":"character data"}],"messages":[{"id":"message-uuid","characterId":null,"speaker":"You","text":"Hello","time":0}]},"prompt":"..."}
```

Respond with HTTP 200 and `{"replies":[{"characterId":"character-uuid","text":"Hey!"}]}`. Replies may be empty, at most 12 messages, each at most 4,000 characters. The app only accepts existing character IDs and validates the entire batch before appending anything. Requests include up to the most recent 100 messages. Your engine can handle long-term memory, personality, scheduling and relationships. This adapter does not implement those mechanics. Auto turns run every 15 seconds while the page is visible; background turns are not supported. For a private production engine implement authentication on your server, never put an OpenAI API key in this static site. The example adapter is unauthenticated and intended for a controlled endpoint.

## Data
Groups, members and message history are kept in browser localStorage, not cloud-synced or encrypted. DMs are separate rooms with copied character profiles at creation, not synchronized automatically with source profiles. Export JSON backup to transfer devices. Import resets connection settings and replaces the workspace. Avoid sharing private chat exports publicly.

## Verification
Run `node --test test.cjs` to verify prompt generation and reply validation. Both inline JavaScript scripts were syntax-checked. Live engine connectivity, mobile Safari rendering, and GitHub Pages deployment were not tested.
