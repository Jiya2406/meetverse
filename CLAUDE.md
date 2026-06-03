# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project Summary

**MeetVerse** is a full-stack video conferencing app with live transcription and AI-generated meeting recaps.

- **Frontend:** Next.js 15 (App Router, Turbopack) + React 19 + TypeScript + Tailwind CSS. Auth via Clerk. Media via native WebRTC.
- **Backend (`/server`):** Node.js + Express 5 + Socket.IO 4. Mongoose/MongoDB for persistence. Groq SDK for LLM summaries. `googleapis` for Calendar integration.
- The frontend and backend are **two separate Node projects** with two separate `package.json` files and two separate `node_modules`. Always install/run them independently.

## Repository Layout

```
app/                Next.js App Router pages (auth groups: (auth), (root))
components/         React UI (MeetingRoom, MeetingTypeList, MeetingModal, ui/*)
hooks/              useWebRTC.ts (live call), useGetCalls.ts (history)
utils/              Client-side helpers
server/             Express + Socket.IO backend
  index.js          Entrypoint — signaling, REST APIs, Google Calendar
  db.js             Mongoose connection
  models/           Meeting, Transcript, Summary, GoogleToken
  services/         summaryService (Groq), googleCalendar (OAuth + events)
middleware.ts       Clerk auth middleware (protects all non-static routes)
```

## Running Locally

Two terminals are required:

```bash
# Terminal 1 — frontend (port 3000)
npm run dev

# Terminal 2 — backend (port 3001)
cd server && npm start
```

Always open the app at `http://localhost:3000`. Browsers block `getUserMedia` over plain HTTP from an IP address — using the machine's LAN IP will break video.

## Build & Lint

| Command | What it does |
| --- | --- |
| `npm run dev` | Next.js dev server (Turbopack) |
| `npm run build` | Production build — note `--no-lint` is set in `package.json` |
| `npm run lint` | ESLint (Next.js config) |
| `npm run start` | Production Next.js server |

The backend has no build step. There are no tests configured for either project.

## Environment Variables

The app reads two separate `.env` files. Both are gitignored.

**Root `.env.local`** (Next.js / frontend):
- `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`
- `NEXT_PUBLIC_SOCKET_URL`, `NEXT_PUBLIC_API_URL` (default to `http://localhost:3001`)

**`server/.env`** (Express):
- `MONGODB_URI` — without it, the server starts in degraded mode (in-memory fallback for meetings only; transcripts and recaps will not persist).
- `GROQ_API_KEY` — required for `/api/meeting/generate-summary`.
- `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI` — required only for the Calendar integration.
- `FRONTEND_URL` — used for OAuth redirects (default `http://localhost:3000`).

Never commit either env file. Never expose `CLERK_SECRET_KEY`, `GROQ_API_KEY`, or `GOOGLE_CLIENT_SECRET` to client code.

## Architectural Notes

### WebRTC mesh, not SFU
`hooks/useWebRTC.ts` establishes a full mesh — every participant opens an `RTCPeerConnection` to every other participant. This is fine for small calls but does not scale beyond a handful of participants. Don't recommend adding "more polish" to the mesh; if scale is needed, the right move is an SFU (mediasoup, LiveKit, etc.), not optimizing the mesh.

### Captions are Web-Speech-API only
Live captions come from `webkitSpeechRecognition` running locally in each participant's browser. This is Chromium-only and requires network access (the API uses Google's servers). The hook has explicit retry-with-backoff handling for `network` errors — keep that intact when editing `useWebRTC.ts:255`.

### Transcript persistence is server-side
Every final caption is emitted as a `transcript` event to the signaling server. The server **atomically upserts** into `Transcript` via a MongoDB aggregation pipeline (`$concat` + `$concatArrays`) so two simultaneous speakers don't race. Do not replace this with a read-modify-write pattern.

### Summaries are upserted, not appended
`/api/meeting/generate-summary` calls `Summary.findOneAndUpdate(..., { upsert: true })`. Regenerating a recap **overwrites** the previous one for that `meetingId`. Duplicate-key errors (`11000`) are intentionally swallowed because upsert races are harmless.

### Groq response format is strict JSON
`summaryService.js` uses `response_format: { type: "json_object" }` and a system prompt that demands strict JSON. The output shape is:

```json
{ "summary": "...", "key_points": [], "action_items": [], "decisions": [] }
```

The Mongo schema field names are camelCase (`keyPoints`, `actionItems`) — there's a translation at the boundary in `server/index.js`. Preserve that mapping.

### Google Calendar tokens
OAuth tokens are stored per-user in `GoogleToken`. `getAuthedClient` returns `newTokens` when a refresh happened — those must be persisted back. See `server/index.js:321-331` for the pattern.

### MongoDB-optional design
Several endpoints (`/api/meetings`, `/api/meetings/:id`) gracefully fall back to an in-memory array when `mongoose.connection.readyState !== 1`. Keep this fallback when modifying these handlers — it keeps the dev experience working without a DB.

## Code Conventions

- App Router pages are TypeScript (`.tsx`). The backend is plain CommonJS JavaScript (`require` / `module.exports`).
- Tailwind utility classes only — no CSS modules. Global styles live in `app/globals.css`.
- UI primitives in `components/ui/` follow the shadcn/Radix pattern (`Slot`, `class-variance-authority`).
- The middleware matcher excludes static assets and `_next/*`; auth is enforced for everything else.
- Build is `next build --no-lint` — lint errors do not block builds. Run `npm run lint` manually when touching frontend code.

## Files Currently in Flux (per `git status`)

A meaningful migration is in progress: the project is moving **away from the Stream Video SDK** to a self-hosted WebRTC + Socket.IO stack. Several Stream-era files are deleted on the working tree (`actions/stream.action.ts`, `app/api/stream/token/route.ts`, `components/EndCallButton.tsx`, `components/MeetingSetup.tsx`, `hooks/useGetCallById.ts`, `providers/StreamClientProvider.tsx`), and new pieces are landing (`hooks/useWebRTC.ts`, `server/`, `utils/`, `app/(root)/(home)/recaps/`, `app/(root)/(home)/schedule/`, `app/api/transcribe/`).

When editing in this repo: **assume the WebRTC + Socket.IO stack is the source of truth**, not anything that still imports from `@stream-io/*`. If you find a residual Stream import, it's safe to flag for removal.

## What NOT to Do

- Don't reintroduce `@stream-io/video-react-sdk` — it has been intentionally removed.
- Don't change the transcript upsert to a read-modify-write — it races.
- Don't add new env-var reads inside React Server Components without prefixing with `NEXT_PUBLIC_` if they are needed on the client.
- Don't `cd` into `server/` and run `npm install` of a frontend package, or vice versa. The two projects are separate.
- Don't commit anything in `.next/`, `node_modules/`, `.env*`, or `server/.env`.

## Useful Pointers

- **Auth flow** — `middleware.ts` → Clerk middleware → routes in `app/(auth)/`.
- **Live call** — `app/(root)/meeting/[id]/page.tsx` → `components/MeetingRoom.tsx` → `hooks/useWebRTC.ts`.
- **Recap generation** — recap page → `POST /api/meeting/generate-summary` → `server/services/summaryService.js` → Groq.
- **Calendar scheduling** — `app/(root)/(home)/schedule/` → `GET /api/google/auth` → OAuth callback → `POST /api/google/schedule/:meetingId` → `server/services/googleCalendar.js`.
