# AI endpoint (proxy) setup — Phase 4

JARVIS never contains an API key. It sends each command to **your own HTTPS endpoint**; that small
server holds the real Claude API key and the app's access token. Below: a free Cloudflare Worker.
(UNTESTED — written without a build or a live deploy. If something fails, paste the error to Claude.)

## What the app sends (POST, JSON, `Authorization: Bearer <token>`)
```json
{"command":"Open Chrome then search weather","language":"en","history":[{"role":"user","text":"..."},{"role":"assistant","text":"..."}],"model":"optional","test":true}
```
## What the app expects back (JSON; code fences are tolerated)
```json
{"reply":"Opening Chrome and searching.","tasks":[
  {"type":"OPEN_APP","params":{"app":"Chrome"},"requiresConfirmation":false},
  {"type":"WEB_SEARCH","params":{"query":"weather"},"requiresConfirmation":false}]}
```
Types: OPEN_APP(app) · SEND_MESSAGE(app,contact,text) · WEB_SEARCH(query) · YOUTUBE_SEARCH(query) ·
CALL_CONTACT(contact) · SPEAK(text). The app forces confirmation for SEND_MESSAGE and CALL_CONTACT.
Max 10 tasks. Tasks are only *queued* until Phase 7.

## Cloudflare Worker (worker.js)
Secrets to set in the Worker settings: `ANTHROPIC_API_KEY`, `APP_TOKEN` (any long random text you invent;
type the same text in the app's "Access token"). Variable: `MODEL` (a current model name from
docs.claude.com; the Worker ignores the app's model field so nobody can pick an expensive model).

```js
export default {
  async fetch(request, env) {
    if (request.method !== "POST") return new Response("POST only", { status: 405 });
    if (!env.APP_TOKEN || request.headers.get("Authorization") !== `Bearer ${env.APP_TOKEN}`)
      return new Response("unauthorized", { status: 401 });
    let body;
    try { body = await request.json(); } catch { return new Response("bad json", { status: 400 }); }
    const command = String(body.command || "").slice(0, 2000);
    if (!command) return new Response("empty", { status: 400 });
    const bn = body.language === "bn";
    const messages = [];
    for (const h of (Array.isArray(body.history) ? body.history : []).slice(-12)) {
      const role = h.role === "assistant" ? "assistant" : "user";
      if (messages.length === 0 ? role !== "user" : messages[messages.length - 1].role === role) continue;
      messages.push({ role, content: String(h.text || "").slice(0, 2000) });
    }
    if (messages.length && messages[messages.length - 1].role === "user") messages.pop();
    messages.push({ role: "user", content: command });
    const system =
`You are the planner for JARVIS, a phone voice assistant. Reply with ONE JSON object only, no other text:
{"reply":"short spoken answer","tasks":[{"type":"...","params":{...},"requiresConfirmation":false}]}
Allowed types: OPEN_APP(app), SEND_MESSAGE(app,contact,text), WEB_SEARCH(query), YOUTUBE_SEARCH(query), CALL_CONTACT(contact), SPEAK(text).
Use [] for tasks if the user only chats. Never invent contacts or message text. At most 10 tasks.
Write "reply" in ${bn ? "Bangla (বাংলা)" : "English"}. Keep it under 2 sentences.`;
    const r = await fetch("https://api.anthropic.com/v1/messages", {
      method: "POST",
      headers: { "content-type": "application/json", "x-api-key": env.ANTHROPIC_API_KEY, "anthropic-version": "2023-06-01" },
      body: JSON.stringify({ model: env.MODEL, max_tokens: 600, system, messages }),
    });
    if (!r.ok) return new Response("upstream " + r.status, { status: 502 });
    const data = await r.json();
    const text = (data.content || []).filter(b => b.type === "text").map(b => b.text).join("");
    return new Response(text, { headers: { "content-type": "application/json" } });
  },
};
```
## Steps (phone browser)
1. dash.cloudflare.com → create a free account → Workers & Pages → Create → Worker → paste the code → Deploy.
2. Worker → Settings → Variables and Secrets: add `ANTHROPIC_API_KEY` (secret), `APP_TOKEN` (secret), `MODEL` (text).
3. Copy the Worker URL (https://….workers.dev) into JARVIS → AI Configuration, add the token, Save, tap **Test connection**.
## Privacy
Your command text and the last 6 exchanges go to your Worker and then to Anthropic. Nothing else is sent. No audio is sent by JARVIS (Android's speech service may send audio to Google, as before).
