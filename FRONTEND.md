# Daleel API — Frontend Integration Guide

Everything the Next.js app needs to talk to the backend. Written against API version `0.2.0`.

Local base URL: `http://localhost:8000`. Set it once as `NEXT_PUBLIC_API_URL` and never
hard-code it — the production host differs and cookies are scoped to it.

---

## 1. The five things that will bite you

Read these before writing any code. Each one produces a failure that looks like something
else.

1. **Every request needs `credentials: 'include'`.** The session lives in an `HttpOnly`
   cookie. Without this flag the browser won't send it and every call returns `401`, which
   looks exactly like "the user isn't logged in."
2. **Sign-in must be a full page navigation.** `window.location.href = '.../auth/login'`.
   Not `fetch`, not `router.push`. The OAuth flow is a chain of cross-origin redirects and
   XHR cannot follow it.
3. **`/ask` is a POST that streams.** `EventSource` only does GET, so it is unusable here.
   Use `fetch` + `response.body.getReader()`. Parser provided in §7.
4. **The API must be called from an allowed origin.** `http://localhost:3000` and
   `http://127.0.0.1:3000` are allowed by default. These are *different* origins to the
   browser — pick one and stay on it, or the cookie won't be found.
5. **You never see the session token.** It's `HttpOnly` by design. There is no token to put
   in `localStorage`, no `Authorization` header to build. If you're looking for one, the
   answer is that cookies handle it.

---

## 2. Auth flow

```
  ┌──────────┐  1. click "Sign in"      ┌──────────┐
  │ Next.js  │ ───────────────────────▶ │ /auth/   │
  │          │   full page navigation   │  login   │
  └──────────┘                          └────┬─────┘
                                             │ 302
                                             ▼
                                       Google consent
                                             │ 302 back with ?code
                                             ▼
                                       ┌───────────────┐
                                       │ /auth/callback│  sets HttpOnly cookie
                                       └──────┬────────┘
                                              │ 302
                                              ▼
                              your frontend at ?redirect_to (default "/")
```

### Starting a login

```tsx
const API = process.env.NEXT_PUBLIC_API_URL!;

export function signIn(returnTo = "/chat") {
  window.location.href =
    `${API}/auth/login?redirect_to=${encodeURIComponent(returnTo)}`;
}
```

`redirect_to` must be a **path on your own site**, starting with `/`. Anything else — a full
URL, a protocol-relative `//evil.com` — is silently replaced with `/`. That's an open-redirect
guard, not a bug.

### Handling the return

After a successful login the browser lands on `FRONTEND_URL + redirect_to` with the cookie
already set. There is nothing to parse. Just call `/auth/me`.

On failure it lands on `FRONTEND_URL/?auth_error=<message>`. The message is human-readable and
safe to display:

```tsx
const params = useSearchParams();
const authError = params.get("auth_error");
// "Sign-in was cancelled." | "Your Google account's email address is not verified." | ...
```

### Reading the current user

```tsx
const res = await fetch(`${API}/auth/me`, { credentials: "include" });
if (res.status === 401) { /* signed out */ }
const { user, quota } = await res.json();
```

### Signing out

```tsx
await fetch(`${API}/auth/logout`, { method: "POST", credentials: "include" });
```

The cookie is cleared server-side. Follow it with a router refresh so server components
re-render as signed out.

---

## 3. Endpoint reference

`Auth` column: **—** public, **✓** requires a signed-in user.

| Method | Path | Auth | Purpose |
|---|---|:--:|---|
| `GET` | `/health` | — | Liveness. Adds `chunks` count when signed in |
| `GET` | `/documents` | — | Corpus list, for a document filter |
| `GET` | `/auth/login?redirect_to=` | — | 302 to Google. **Navigate, don't fetch** |
| `GET` | `/auth/callback` | — | Google calls this. Never call it yourself |
| `GET` | `/auth/me` | ✓ | Current user + quota |
| `POST` | `/auth/logout` | ✓ | Revoke session, clear cookie |
| `GET` | `/sessions` | ✓ | Conversation list for the sidebar |
| `POST` | `/sessions` | ✓ | Create an empty conversation |
| `GET` | `/sessions/{id}` | ✓ | Full transcript |
| `DELETE` | `/sessions/{id}` | ✓ | Delete a conversation |
| `POST` | `/ask` | ✓ | **SSE stream.** Costs 1 message |
| `POST` | `/retrieve` | ✓ | Retrieval only, no generation. Free of daily quota |

### `GET /documents`

```json
[
  { "slug": "constitution", "title": "Constitution of Pakistan, 1973",
    "short": "Constitution", "unit": "Article", "as_of": "2025-11-13" },
  { "slug": "ppc", "title": "Pakistan Penal Code (Act XLV of 1860)",
    "short": "Penal Code", "unit": "Section", "as_of": "2024-01-01" }
]
```

`unit` is the word to use in your UI — "Article 19A" vs "Section 302". Don't hard-code either;
they differ per document and the list will grow.

### `GET /auth/me`

```json
{
  "user": { "id": "0f4c…", "email": "a@b.com", "name": "Afnan", "picture": "https://…" },
  "quota": { "limit": 5, "used": 2, "remaining": 3,
             "resets_at": "2026-09-07T19:00:00+00:00" }
}
```

`resets_at` is UTC ISO-8601 but the boundary is **midnight Asia/Karachi**. Render it with
`toLocaleString()`; don't compute "tomorrow" yourself.

### `GET /sessions`

```json
{ "sessions": [
  { "session_id": "8b1…", "title": "What is the punishment for theft?",
    "turns": 3, "created_at": "…", "updated_at": "…" }
]}
```

`title` is the first question asked, or `"New conversation"` if empty. Newest first, capped at 50.

### `GET /sessions/{id}`

```json
{ "session_id": "8b1…", "turns": [
  { "question": "What does 19A cover?", "rewritten": null, "answer": "Article 19A …" },
  { "question": "What are its limits?",
    "rewritten": "What are the limits of Article 19A?", "answer": "…" }
]}
```

When `rewritten` is non-null, show it. It's how a user notices their follow-up resolved to the
wrong subject — otherwise invisible. Something like *"interpreted as: …"* under the question.

Transcripts hold the last 20 turns. Sources are **not** stored — they arrive live on `/ask`
and you should keep them in client state for the current session.

### `POST /retrieve`

Same body as `/ask`. Returns passages with no generated answer. Useful for a "show sources"
panel or a debug view. Does not spend daily quota; limited to 60/hour.

```json
{ "query": "punishment for theft", "route": "semantic", "best_distance": 0.2431,
  "passages": [ /* same shape as the `sources` event below */ ] }
```

---

## 4. `POST /ask` — the main call

### Request

```json
{
  "question": "What is the punishment for theft?",
  "session_id": "8b1…",        // optional; omitted creates a new conversation
  "document": "ppc",           // optional; "constitution" | "ppc" — omit to search all
  "k": 8                       // optional, 1–50, default 8
}
```

`question` is 1–2000 characters. Longer is a `422`.

### Response

`Content-Type: text/event-stream`, plus quota headers:

```
X-Quota-Limit: 5
X-Quota-Remaining: 2
X-Quota-Reset: 2026-09-07T19:00:00+00:00
```

Trust these over any count you keep locally. Another tab, a retry or a reconnect will drift
your number, and a UI reading "2 left" against a server that says 0 is worse than no counter.

### Event sequence

Events arrive in this order. `rewrite`, `warning` and `error` are conditional.

| # | Event | Payload | Notes |
|---|---|---|---|
| 1 | `session` | `{ "session_id": "8b1…" }` | Capture it — this is how you learn the id of a conversation you didn't create |
| 2 | `quota` | `{ limit, used, remaining, resets_at }` | After this message was charged |
| 3 | `rewrite` | `{ "question": "…" }` | Only when a follow-up was resolved. Display it |
| 4 | `meta` | see below | **Arrives before the first token** |
| 5 | `token` | `{ "text": "…" }` | Many. Append in order |
| 6 | `sources` | `[ Passage, … ]` | Always after the tokens |
| 7 | `warning` | `{ "warning": "turn_not_saved" }` | Rare. The answer is fine; history wasn't saved |
| 8 | `error` | `{ "code": "generation_failed", … }` | Quota is auto-refunded; a second `quota` event follows |
| 9 | `done` | `{}` | Close the reader |

**`meta`** lands before any text, which is the point of it — you know immediately whether
you're rendering an answer or a refusal:

```json
{ "refused": false, "confidence": "high", "route": "semantic", "best_distance": 0.2431 }
```

- `refused: true` → no tokens of substance follow. Render a refusal state, not a chat bubble.
- `confidence` is `"high"` | `"low"` | `""`. On `"low"`, show a caution — the retrieval was
  weak enough that the answer may not be grounded.
- `route` is `"direct"` (matched a citation like "Article 19A"), `"semantic"`, `"hybrid"`, or
  `"none"`.

**`sources`** — each passage:

```json
{
  "citation": "Section 379",
  "document": "ppc",
  "heading": "Punishment for theft",
  "distance": 0.2431,
  "verification": "verified",
  "differs_from_official": false,
  "as_of": "2024-01-01",
  "url": "https://pakistani.org/…",
  "route": "semantic"
}
```

**`differs_from_official` is not decoration.** `true` means this text did not match the
official published version — usually a spelling convention, occasionally expired transitional
text still present in the source. These users act professionally on this output. Show a visible
warning badge on the citation, not a tooltip.

`verification` is `"verified"`, `"differs_from_official"`, `"too_short_to_verify"`, or
`"unverified"`. **Every Penal Code section is currently `"unverified"`** — no official
comparison has been run for that document yet. Treat `unverified` as "not checked", which is
weaker than verified and different from `differs_from_official`.

---

## 5. Errors

Every error shares one shape:

```json
{ "error": { "code": "quota_exceeded", "message": "You have used all 5 messages for today." } }
```

Branch on `code`. `message` is safe to display but not stable enough to match on.

| Status | `code` | What to do |
|---|---|---|
| 401 | `unauthenticated` | Send the user to sign-in |
| 403 | `origin_required` / `origin_rejected` | Bug: you're calling from an origin the server doesn't allow. Check §8 |
| 404 | `session_not_found` | Conversation is gone or isn't theirs. Drop it from the sidebar |
| 400 | `unknown_document` | Bad `document` slug — use `/documents` |
| 429 | `quota_exceeded` | Out of messages. Body carries `quota`; header carries `Retry-After` (seconds) |
| 429 | `rate_limited` | Too many `/retrieve` this hour |
| 429 | `too_many_attempts` | Too many sign-in attempts from this IP |
| 503 | `oauth_unconfigured` | Server has no Google credentials. Not a client bug |
| 422 | *(FastAPI default)* | Validation failure. Shape is `{"detail": [...]}`, not the above |

A `429` from `/ask` also carries the full quota object:

```json
{ "error": { "code": "quota_exceeded", "message": "…" },
  "quota": { "limit": 5, "used": 5, "remaining": 0, "resets_at": "…" } }
```

**Note on 429 vs streaming:** the quota check runs *before* the stream opens, so a rejected
`/ask` is an ordinary JSON response, not an SSE `error` event. Check `res.ok` before you start
reading the body.

---

## 6. Quota rules

- **5 messages per user per day.** Configurable server-side; read `limit` from `/auth/me`
  rather than hard-coding 5.
- The day ends at **midnight Asia/Karachi**.
- A message is charged when `/ask` is accepted, **before** generation. Disconnecting
  mid-stream does not refund it.
- **Refusals count.** A question the corpus can't answer still spends the message.
- Server errors *are* refunded automatically, and a second `quota` event carries the
  corrected numbers.
- `/retrieve`, `/sessions`, `/documents` and `/auth/me` cost nothing.

Suggested UI: a persistent "3 of 5 today" chip fed from `/auth/me` on load and updated from
the `quota` event on every ask. Disable the composer at 0 and show `resets_at` as a local time.

---

## 7. A working SSE client

`EventSource` can't POST, so parse the frames yourself. This handles the one thing naive
implementations get wrong: **a chunk boundary can land in the middle of an event**, so you
must buffer until you see the blank-line terminator.

```ts
export type AskEvent =
  | { type: "session"; session_id: string }
  | { type: "quota"; limit: number; used: number; remaining: number; resets_at: string }
  | { type: "rewrite"; question: string }
  | { type: "meta"; refused: boolean; confidence: string; route: string; best_distance: number }
  | { type: "token"; text: string }
  | { type: "sources"; passages: Passage[] }
  | { type: "warning"; warning: string }
  | { type: "error"; code: string; detail?: string }
  | { type: "done" };

export async function* ask(
  body: { question: string; session_id?: string; document?: string; k?: number },
  signal?: AbortSignal,
): AsyncGenerator<AskEvent> {
  const res = await fetch(`${process.env.NEXT_PUBLIC_API_URL}/ask`, {
    method: "POST",
    credentials: "include",                       // ← without this: 401
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(body),
    signal,
  });

  if (!res.ok) {
    const err = await res.json().catch(() => null);
    throw Object.assign(new Error(err?.error?.message ?? res.statusText), {
      status: res.status,
      code: err?.error?.code,
      quota: err?.quota,
    });
  }

  const reader = res.body!.getReader();
  const decoder = new TextDecoder();
  let buffer = "";

  while (true) {
    const { done, value } = await reader.read();
    if (done) break;
    buffer += decoder.decode(value, { stream: true });

    // Frames are separated by a blank line. Anything after the last one is a partial
    // frame and stays in the buffer.
    const frames = buffer.split("\n\n");
    buffer = frames.pop() ?? "";

    for (const frame of frames) {
      let event = "message";
      const data: string[] = [];
      for (const line of frame.split("\n")) {
        if (line.startsWith("event:")) event = line.slice(6).trim();
        else if (line.startsWith("data:")) data.push(line.slice(5).trim());
      }
      if (!data.length) continue;
      const payload = JSON.parse(data.join("\n"));
      yield (Array.isArray(payload)
        ? { type: "sources", passages: payload }
        : { type: event, ...payload }) as AskEvent;
    }
  }
}
```

Note the `sources` event: its payload is a bare **array**, not an object, which is why it's
special-cased above.

### Using it

```tsx
const [text, setText] = useState("");
const [meta, setMeta] = useState<AskEvent & { type: "meta" } | null>(null);
const [sources, setSources] = useState<Passage[]>([]);

async function send(question: string) {
  setText(""); setSources([]); setMeta(null);
  try {
    for await (const ev of ask({ question, session_id: sessionId ?? undefined })) {
      switch (ev.type) {
        case "session": setSessionId(ev.session_id); break;
        case "quota":   setQuota(ev); break;
        case "rewrite": setRewrite(ev.question); break;
        case "meta":    setMeta(ev); break;
        case "token":   setText(t => t + ev.text); break;
        case "sources": setSources(ev.passages); break;
        case "warning": toast("Your history could not be saved."); break;
        case "error":   toast.error("Something went wrong. Your message was refunded."); break;
      }
    }
  } catch (e: any) {
    if (e.status === 401) signIn(window.location.pathname);
    else if (e.code === "quota_exceeded") showQuotaDialog(e.quota);
    else toast.error(e.message);
  }
}
```

### Server components

Server-side fetches don't carry the browser's cookie automatically — forward it:

```ts
import { cookies } from "next/headers";

export async function getMe() {
  const res = await fetch(`${process.env.API_URL}/auth/me`, {
    headers: { cookie: (await cookies()).toString() },
    cache: "no-store",              // never cache a per-user response
  });
  return res.ok ? res.json() : null;
}
```

`cache: "no-store"` matters. Next.js caches `fetch` by default, and a cached `/auth/me` will
serve one user's identity to another.

---

## 8. Local setup

### Google Cloud console

1. APIs & Services → **Credentials** → Create credentials → **OAuth client ID** → Web
   application.
2. **Authorised redirect URI:** `http://localhost:8000/auth/callback` — the backend, not the
   frontend. Must match byte for byte, trailing slash included.
3. On the OAuth consent screen, scopes `openid`, `email`, `profile` are enough. While the app
   is in "Testing", add each tester's Google account explicitly or they get `access_denied`.
4. Copy the client ID and secret into the backend's `.env`.

### Backend `.env`

```ini
GOOGLE_API_KEY=<gemini key>
DATABASE_URL=postgresql+psycopg://daleel:daleel@localhost:5433/daleel

GOOGLE_CLIENT_ID=<...>.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=<...>

DALEEL_ENV=development
PUBLIC_BASE_URL=http://localhost:8000
FRONTEND_URL=http://localhost:3000
# COOKIE_SECURE defaults to false in development so cookies work over plain http.
```

### Frontend `.env.local`

```ini
NEXT_PUBLIC_API_URL=http://localhost:8000
API_URL=http://localhost:8000
```

### Running

```bash
docker compose up -d
uv run python -m daleel.migrate          # creates the auth, quota and session tables
uv run uvicorn daleel.api:app --port 8000 --reload
```

### Checking it without a browser

```bash
curl localhost:8000/health
curl -c jar.txt -L "localhost:8000/auth/login"   # then complete in a browser
```

For scripted testing, mint a token in Python and use `Authorization: Bearer <token>` —
Bearer requests skip the Origin check, because a browser never attaches that header on its
own and so there's no CSRF risk to defend against.

```python
from daleel import auth
print(auth._issue_session("<user-uuid>"))
```

---

## 9. Production checklist

- `DALEEL_ENV=production`. The server then **refuses to start** if `COOKIE_SECURE` is off,
  if any allowed origin is plain `http://`, or if the OAuth client isn't configured. That's
  deliberate — each of those fails silently at runtime otherwise.
- `PUBLIC_BASE_URL` and `FRONTEND_URL` set to real HTTPS origins; add the production callback
  URL to the Google console.
- `ALLOWED_ORIGINS` — comma-separated, exact origins, no wildcards.
- `ALLOWED_HOSTS` — comma-separated hostnames for `Host` header validation.
- Behind a reverse proxy: set `TRUST_PROXY=true` **and** make sure the proxy overwrites
  `X-Forwarded-For`. Leaving it off means every client shares one rate-limit bucket; turning
  it on without a proxy lets any caller forge unlimited buckets.
- If the API is on a different subdomain from the frontend (`api.daleel.pk` /
  `daleel.pk`), set `COOKIE_DOMAIN=.daleel.pk`. Different *sites* would need
  `COOKIE_SAMESITE=none`, which is worth avoiding — keep them on one registrable domain.
- Run `uv run python -m daleel.auth` and `-m daleel.limits` periodically (cron) to purge
  expired sessions, spent OAuth states and old rate-limit windows.

---

## 10. Known limitations worth designing around

- **No refresh tokens, no silent renewal.** Sessions last 30 days, then the user signs in
  again. Handle `401` on any call by redirecting to sign-in.
- **Sources aren't persisted.** Reloading an old conversation gives you questions and answers
  but no citations. Either keep them client-side or accept the gap.
- **Penal Code text is unverified.** See §4. This is a real correctness gap, not a formality.
- **Cancelling a stream doesn't stop the work.** `AbortSignal` closes your reader; the server
  finishes generating. The message stays charged.
- **No websocket, no push.** Everything is request/response or SSE over POST.
