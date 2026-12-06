# Social Nexus
A mobile-first, static group-chat frontend for an external simulation engine. The included interface does not generate simulated messages independently. A Naruto campaign starter is supplied.

## Run
Open `index.html` on a browser, or serve the folder using `python -m http.server 8000`. GitHub Pages can host the static file. The source files are committed to `tyronhuggins32-cmd/Group-chat`. Enable Settings > Pages > Deploy from a branch > main / (root) to publish. Pages deployment is not yet verified.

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

## Naruto: Children of the Third War (v0.2)
The first workspace now starts with a Third Shinobi World War room. Existing workspaces get one new Naruto room without erasing their history. The four original Leaf NPCs are public introductions from the supplied NPC engine (seed 42, population 32). World Narrator is a separate speaker for roleplay scene updates. The player chooses their own character and actions. The new room contains a condensed prompt based on the five supplied engines, with the December chakra patch taking precedence over older eight-replacement rules (8/14/20 by rank). The browser does not execute the full NPC, war, power or battle engines yet; it can pass instructions through the manual ChatGPT bridge. Do not treat generated text as an engine-validated combat outcome. The raw supplied engine archives and hidden GM records have not been published in this public repo.

Deployment: enable Pages at https://github.com/tyronhuggins32-cmd/Group-chat/settings/pages using main / (root). Automatic account authentication is not configured.
