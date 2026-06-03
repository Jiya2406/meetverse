# MeetVerse — Video Conferencing App

Real-time video meetings with live transcription, AI-generated recaps, and Google Calendar follow-ups.

MeetVerse is a full-stack web app built on **Next.js 15** and a **Node.js + Socket.IO** signaling server. Video and audio are streamed peer-to-peer over **WebRTC**, conversations are transcribed live using the **Web Speech API**, and meeting transcripts are summarized by **Groq's Llama 3.3** model into structured recaps (key points, action items, decisions). Action items can then be pushed straight into **Google Calendar** with one click.

---

## Features

- **Instant meetings** — Start a meeting with a single click; share the generated link with anyone.
- **Scheduled meetings** — Pick a date/time and store the meeting in MongoDB for later.
- **HD peer-to-peer video** — WebRTC mesh with Google STUN servers; no media server required.
- **Live captions** — On-device Web Speech API captures speech and broadcasts captions to every participant in real time.
- **Persistent transcripts** — Every spoken segment is streamed to the backend and atomically appended to a MongoDB transcript document.
- **AI meeting recaps** — Groq's `llama-3.3-70b-versatile` model produces a summary, key points, action items, and decisions in strict JSON.
- **Meeting Recaps page** — Browse every past meeting's recap, with transcript + summary.
- **Google Calendar integration** — OAuth-connect Google Calendar and schedule extracted action items as calendar events in one click.
- **Authentication** — Clerk-powered sign-up / sign-in with middleware-level route protection.
- **Personal room** — Each user has a stable, personal meeting URL.
- **Responsive UI** — Tailwind CSS + Radix UI primitives, dark theme, mobile-friendly navigation.

---

## Tech Stack

**Frontend**
- Next.js 15 (App Router, Turbopack)
- React 19
- TypeScript 5
- Tailwind CSS 3.4 + `tw-animate-css`
- Radix UI (Dialog, Dropdown Menu, Slot)
- `lucide-react` icons, `sonner` toasts, `react-datepicker`
- Clerk (`@clerk/nextjs`) for auth
- `socket.io-client` for signaling
- Native browser WebRTC + Web Speech API

**Backend (`/server`)**
- Node.js + Express 5
- Socket.IO 4 (WebRTC signaling + transcript relay)
- Mongoose 9 / MongoDB (meetings, transcripts, summaries, Google tokens)
- Groq SDK (`groq-sdk`) for LLM summarization
- `googleapis` for Google Calendar OAuth & event creation
- `cors`, `dotenv`

---

## Project Structure

```
Video-Conferencing-App/
├── app/                          # Next.js App Router pages
│   ├── (auth)/                   # Clerk sign-in / sign-up routes
│   ├── (root)/
│   │   ├── (home)/               # Authenticated home shell
│   │   │   ├── page.tsx          # Dashboard
│   │   │   ├── personal-room/    # User's personal meeting room
│   │   │   ├── previous/         # Past meetings
│   │   │   ├── upcoming/         # Scheduled meetings
│   │   │   ├── recording/        # Recordings (if enabled)
│   │   │   ├── recaps/           # AI-generated meeting recaps list
│   │   │   └── schedule/         # Smart Schedule + Google Calendar
│   │   ├── meeting/[id]/         # In-call experience
│   │   ├── recap/[meetingId]/    # Single recap detail
│   │   └── summary/              # Standalone summary view
│   ├── api/transcribe/           # Frontend transcribe proxy route
│   ├── constants/                # Sidebar links, avatar images
│   └── layout.tsx                # Root layout (Clerk provider, fonts)
├── components/                   # Reusable React components
│   ├── MeetingRoom.tsx           # The live call UI
│   ├── MeetingTypeList.tsx       # "Start / Join / Schedule" cards
│   ├── MeetingModal.tsx          # Shared modal for meeting actions
│   ├── CallList.tsx              # Past/upcoming meeting list
│   ├── Navabar.tsx, Slider.tsx   # Top nav + sidebar
│   └── ui/                       # Radix-based primitives
├── hooks/
│   ├── useWebRTC.ts              # Local stream, peer connections, captions
│   └── useGetCalls.ts            # Fetches meeting history from the API
├── server/                       # Node.js backend
│   ├── index.js                  # Express + Socket.IO entrypoint
│   ├── db.js                     # Mongoose connection
│   ├── models/                   # Meeting, Transcript, Summary, GoogleToken
│   └── services/
│       ├── summaryService.js     # Groq LLM summary generation
│       └── googleCalendar.js     # OAuth + calendar event creation
├── utils/summary.ts              # Client-side summary helpers
├── middleware.ts                 # Clerk auth middleware
├── tailwind.config.ts
└── next.config.ts
```

---

## How It Works

1. **Sign in** with Clerk. The Clerk middleware (`middleware.ts`) protects every non-static route.
2. **Start a meeting** from the home page — a unique meeting ID is generated and routed to `/meeting/[id]`.
3. The `useWebRTC` hook (`hooks/useWebRTC.ts`):
   - Requests camera & microphone via `getUserMedia`.
   - Connects to the signaling server at `http://localhost:3001`.
   - Joins a Socket.IO room, exchanges SDP offers/answers + ICE candidates with every other participant, and builds a full WebRTC peer mesh.
   - Starts the Web Speech API; final transcripts are emitted over the same socket.
4. The signaling server (`server/index.js`):
   - Relays WebRTC signaling between peers.
   - On each `transcript` event, atomically upserts the segment into the `Transcript` MongoDB document for that meeting.
5. **Generate a recap** — `POST /api/meeting/generate-summary` sends the transcript to Groq's `llama-3.3-70b-versatile` model, which returns strict JSON (`summary`, `key_points`, `action_items`, `decisions`). The result is upserted into `Summary`.
6. **Schedule action items** — On the recap page, the user clicks "Schedule in Google Calendar". `POST /api/google/schedule/:meetingId` uses the stored OAuth tokens to create one Calendar event per action item.

---

## Prerequisites

- Node.js ≥ 18
- npm (or pnpm/yarn)
- A MongoDB connection string (Atlas or local)
- A Clerk application (publishable + secret keys)
- A Groq API key
- *(Optional)* Google Cloud OAuth credentials for the Calendar integration

---

## Setup & Installation

### 1. Clone the repository

```bash
git clone https://github.com/HetviShukla18/Video-Conferencing-App.git
cd Video-Conferencing-App
```

### 2. Install frontend dependencies

```bash
npm install
```

### 3. Install backend dependencies

```bash
cd server
npm install
cd ..
```

### 4. Configure environment variables

**Frontend — `.env.local`** (in the project root):

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_xxx
CLERK_SECRET_KEY=sk_test_xxx

# URL where the backend signaling server is running
NEXT_PUBLIC_SOCKET_URL=http://localhost:3001
NEXT_PUBLIC_API_URL=http://localhost:3001
```

**Backend — `server/.env`**:

```env
# Server
PORT=3001
FRONTEND_URL=http://localhost:3000

# MongoDB
MONGODB_URI=mongodb+srv://<user>:<pass>@<cluster>/zinkup

# Groq (LLM summaries)
GROQ_API_KEY=gsk_xxx

# Google Calendar OAuth (optional)
GOOGLE_CLIENT_ID=xxxx.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=xxxx
GOOGLE_REDIRECT_URI=http://localhost:3001/api/google/callback
```

### 5. Run the application

You need **two terminals** — one for the Next.js frontend and one for the signaling server.

```bash
# Terminal 1 — frontend
npm run dev
# → http://localhost:3000

# Terminal 2 — backend
cd server
npm start
# → http://localhost:3001
```

Open `http://localhost:3000` in your browser. **Important:** browsers block `getUserMedia` over plain HTTP from an IP address — always use `localhost`.

---

## Available Scripts

**Frontend** (run from project root):
| Script | Purpose |
| --- | --- |
| `npm run dev` | Start Next.js in dev mode (Turbopack) |
| `npm run build` | Production build (`next build --no-lint`) |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint |

**Backend** (run from `server/`):
| Script | Purpose |
| --- | --- |
| `npm start` | Start the Express + Socket.IO server |
| `npm run dev` | Same as start (no nodemon configured) |

---

## API Reference (backend)

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/meetings` | Create a scheduled meeting |
| `GET` | `/api/meetings` | List all scheduled meetings |
| `GET` | `/api/meetings/:id` | Get a single meeting |
| `POST` | `/api/meeting/generate-summary` | Generate a recap from a transcript (Groq) |
| `GET` | `/api/recaps` | List all meeting recaps |
| `GET` | `/api/recaps/:meetingId` | Get a single recap |
| `GET` | `/api/google/auth` | Start Google OAuth flow (`?userId=...`) |
| `GET` | `/api/google/callback` | OAuth callback (handled automatically) |
| `GET` | `/api/google/status/:userId` | Check whether a user has connected Google Calendar |
| `POST` | `/api/google/schedule/:meetingId` | Schedule a meeting's action items into Google Calendar |

**Socket.IO events** (port 3001):
- `join-room` / `existing-users` / `user-joined` / `user-left`
- `offer` / `answer` / `ice-candidate` (WebRTC signaling)
- `transcript` (broadcast + persist)

---

## Troubleshooting

- **Camera/mic permission error** — Open the app at `http://localhost:3000`, not via your machine's IP. Browsers block `getUserMedia` over insecure origins.
- **"MONGODB_URI not found"** — The server boots without a DB and falls back to in-memory storage for scheduled meetings, but transcripts and recaps will not be saved. Set `MONGODB_URI` in `server/.env`.
- **Captions not appearing** — The Web Speech API is Chromium-only. Use Chrome, Edge, or Brave. Also requires an active mic.
- **Groq returns 500** — Verify `GROQ_API_KEY` is set in `server/.env` and not exposed to the frontend.
- **Backend crashes on start** — Re-run `npm install` inside `server/`; the parent `node_modules` does not cover backend deps.

---

## License

This project is for educational purposes. Add your preferred license here.
