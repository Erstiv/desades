# Desades — Project Handoff
**Last updated:** March 27, 2026

---

## What Is Desades?

**Desades** (deh-SAH-dez) is a movie night companion app. AI-powered film identification, cinematography analysis, multiplayer party games, and Plex/Radarr/Sonarr download integration.

**Name layers:** Decades + Marquis de Sade + Marquee + Decadent.

**Domain:** desades.com (available, not yet registered).

**Brand colors:** Cinematic red `#E94560`, midnight blue `#0F3460`, gold `#D4A857`, dark surface `#0A0A0F`.

**Fonts:** Playfair Display (headings/display), Inter (body/UI).

---

## Current State

**Status:** Functional prototype. Rebranded from "Snap & Grab." All features work locally but the app has NOT been deployed. No `node_modules`, no `.env`, no npm install has been run.

**Stack:**
- Node.js + Express (CommonJS, no build step)
- Gemini 2.5 Flash via `@google/generative-ai` SDK
- WebSocket (ws) for real-time multiplayer
- QR code generation (qrcode)
- Single-page app: one `index.html` + inline CSS/JS
- No database — all state is in-memory (rooms Map, download queue Map)
- Docker-ready (Dockerfile exists)

**Port:** 3010 (also reserved as `snap.quietferal.com` on Filou nginx)

---

## File Structure

```
desades/
  package.json          ← 5 deps: express, @google/generative-ai, dotenv, ws, qrcode
  .env.example          ← Template for env vars
  Dockerfile            ← node:20-slim, port 3010
  src/
    server.js           ← 879 lines — ALL backend logic (Express + WebSocket + Gemini)
  public/
    index.html          ← 1101 lines — ALL frontend (HTML + CSS + JS, single file)
```

No build step. No framework. No database. Pure Node + vanilla JS.

---

## Features — What's Built

### Solo Tools (4)
Each takes a photo (camera or upload), sends base64 to Gemini, renders results.

| Tool | Endpoint | What It Does |
|------|----------|-------------|
| **What Am I Watching?** | `POST /api/identify` | Identifies movie/TV from a screen photo, poster, DVD cover. Checks Plex library + Radarr/Sonarr status. "Grab It" button for downloads. |
| **Who's That?** | `POST /api/whos-that` | Identifies an actor from a screen photo. Returns filmography with Plex library cross-reference. |
| **Trope Spotter** | `POST /api/trope` | Identifies movie tropes/cliches in a scene. Origins, other examples. |
| **Director's Eye** | `POST /api/directors-eye` | Cinematography analysis: shot type, lighting, color palette, composition, technique, mood, similar scenes. |

### Party Games (8)
All multiplayer via WebSocket. Host creates a room (4-digit code), players join via code or QR scan.

| Game | Endpoint(s) | How It Works |
|------|-------------|-------------|
| **What Happens Next?** | `POST /api/what-next/start`, `/reveal` | Host snaps a scene. AI generates 5 choices (1 correct). Players vote via WebSocket. Points for correct answer. |
| **Movie Bingo** | `POST /api/bingo/generate` | AI generates 40 movie-specific prompts. Each player gets a unique 5x5 card (24 + free space). Tap to claim. First to complete a line wins. |
| **Rate the Scene** | `POST /api/rate/start`, `/reveal` | Host describes a scene. Players rate 1-10 via slider. Reveals average + outlier. |
| **Drinking Game** | `POST /api/drinking-game/generate` | AI generates trigger rules (common/moderate/rare frequency). Alcohol Mode vs Snack Mode buttons (replaced old `confirm()` dialog). |
| **Six Degrees** | `POST /api/six-degrees` | Snap an actor, choose a target (default: Kevin Bacon). AI traces the connection chain. |
| **Quote Catcher** | `POST /api/quote` | Snap subtitles/dialogue on screen. AI identifies the quote, speaker, quotability score, cultural impact. |
| **Prediction Market** | `POST /api/predictions/generate`, `/score` | AI generates 8-10 pre-movie prediction questions. Players lock in guesses. Score after movie. |
| **Desades Mode** | `POST /api/desades-mode/start`, `/reveal` | THE SIGNATURE GAME. See below. |

### Desades Mode — The Signature Game
- AI knows the movie, assigns each player a **unique secret trigger** (e.g., "A character enters a room," "There's a close-up of hands")
- When your trigger happens on screen, you tap "It Happened!" and perform your chosen **forfeit** (Sip, Shot, Strip, Dare, Truth, Custom)
- **Evil Host Mode:** Host gets a trigger that sounds plausible but almost never happens in that specific movie — they stay untouched all night. The reveal at the end is the punchline.
- **Inverse Punishment:** One unlucky player secretly gets the most frequent trigger
- Live feed shows hits as they happen, end-game reveal exposes everything

### Download Integration
- `POST /api/request` — Admin PIN holders auto-add to Radarr/Sonarr. Guests queue for approval.
- `GET /api/pending?pin=X` — Admin views pending requests
- `POST /api/approve/:id` — Admin approves/denies with `{pin, action: "approve"|"deny"}`
- Talks to Radarr v3 API (movie lookup + add) and Sonarr v3 API (series lookup + add)

---

## Multiplayer Architecture

```
Host creates room → 4-digit code → Players join via code or QR
                                          ↓
                            WebSocket connection (ws://)
                                          ↓
                            Server-side room state (Map)
                                  ↓              ↓
                           Game rounds        Broadcasts
                           (per-game)        (to all players)
```

- Rooms auto-cleanup after 4 hours (hourly interval)
- Each player has: `{ ws, score }` in the room's players Map
- Game-specific state lives on the room object (`whatNextRound`, `rateRound`, `bingoCards`, `predictions`, `desadesMode`)
- `broadcast()` sends to all players except sender; `sendTo()` sends to one player (used for secret Desades triggers)

---

## Environment Variables

```env
GEMINI_API_KEY=         # Google AI Studio — Gemini 2.5 Flash
RADARR_URL=             # e.g., http://178.156.251.26:7878
RADARR_API_KEY=         # 9008a9c7473d47d3a43e026731568f06 (from Thea .env)
SONARR_URL=             # e.g., http://178.156.251.26:8989
SONARR_API_KEY=         # e068e976a5704fd0a74a4abc7bbb393c (from Thea .env)
PLEX_URL=               # http://99.116.182.99:32400
PLEX_TOKEN=             # PQAmJ4YXSKexz1ubB-Cb
PORT=3010
ADMIN_PIN=1234          # Change for production
```

Note: Radarr/Sonarr URLs need to be reachable from wherever Desades runs. If on Filou, use `http://localhost:7878` / `http://localhost:8989`. If remote, use Filou's IP.

---

## Deployment Plan (Not Yet Done)

Target: `desades.com` or `snap.quietferal.com` on Filou (178.156.251.26)

```bash
# On Filou:
mkdir -p /var/www/desades
# scp files or git clone
cd /var/www/desades
npm install
cp .env.example .env
# Fill in .env values
pm2 start src/server.js --name desades
# Nginx reverse proxy: desades.com → localhost:3010
# certbot --nginx -d desades.com
```

PM2 ecosystem config doesn't exist yet — create one following the Marilyn pattern (port 3002) or Thea panel pattern (port 3005).

---

## What's Different from Snap & Grab

The original Snap & Grab codebase lives at `project-thea/snap-and-grab/`. Desades is the rebranded version with these changes:

1. **Name/branding** — "Snap & Grab" → "Desades" throughout
2. **Visual identity** — Cinematic red/midnight blue/gold color scheme, Playfair Display headings
3. **Drinking Game** — `confirm()` dialog replaced with Alcohol Mode / Snack Mode buttons
4. **Rate the Scene** — `prompt()` replaced with inline text input
5. **Six Degrees** — `prompt()` replaced with inline text input + target actor field
6. **Desades Mode** — Fully built (wasn't in original Snap & Grab)
7. **Gemini model** — Updated to `gemini-2.5-flash`

---

## Known Issues & Gaps

### UX / Frontend
- [ ] **Single-file frontend** — 1101-line `index.html` with inline CSS + JS. Works but unmaintainable. Should be split into components if the app grows.
- [ ] **No responsive testing** — Phone-first CSS exists but needs real device testing
- [ ] **No offline handling** — WebSocket disconnect shows a toast but doesn't reconnect
- [ ] **No loading states for room operations** — Creating/joining room has no spinner
- [ ] **Prediction Market scoring is broken** — `submitPredictions()` sends empty array `[]` instead of actual selections
- [ ] **No persistent sessions** — Refresh = start over (no localStorage for room state)

### Backend
- [ ] **In-memory everything** — Rooms, scores, download queue all vanish on restart
- [ ] **No authentication** — Admin PIN is the only gate. No user accounts.
- [ ] **Radarr quality profile hardcoded** — `qualityProfileId: 1` in `addToArr()`. Should use profile ID 4 (HD-1080p) per Thea setup.
- [ ] **No error handling on Arr calls** — `addToArr()` doesn't check response status
- [ ] **checkRadarr() fetches ALL movies** — Loads entire Radarr library into memory on every identify call. Should use search endpoint instead.
- [ ] **No rate limiting** — Gemini calls have no throttle

### Missing Features (from Product Plan)
- [ ] Register desades.com
- [ ] Deploy to Filou
- [ ] Responsive layout polish (phone + desktop side-by-side)
- [ ] Persistent rooms (survive server restart)
- [ ] User accounts / named players
- [ ] Game history / stats
- [ ] Decades Mode (movie trivia by decade)
- [ ] Film Club mode (async, not real-time)
- [ ] Watch Party sync (synchronized Plex playback)

---

## How to Run Locally

```bash
cd ~/Documents/Elliot\ Projects/CoWork\ Projects/desades
npm install
cp .env.example .env
# Edit .env with real API keys
npm run dev    # or: node src/server.js
# Open http://localhost:3010
```

For camera features to work on phone, you need HTTPS (camera API requires secure context). Local dev on desktop can use file upload instead.

---

## Relationship to Project Thea

Desades is a **companion app** to the Thea media system. It connects to the same infrastructure:
- **Plex** — checks if identified movies are in the library
- **Radarr** — checks monitoring status, adds movie download requests
- **Sonarr** — checks monitoring status, adds TV download requests

Desades does NOT talk to Overseerr or the Thea Control Panel. It goes directly to the Arr APIs.

---

## Product Plan Documents

Two versions of the product plan exist:
- `/Users/JERS/Downloads/Desades-Product-Plan.docx` (v1, 21KB)
- `/Users/JERS/Downloads/Desades-Product-Plan v2.docx` (v2, 28KB)

These were created during the March 21 Cowork session. They cover brand identity, all features, the 4-phase build plan, and future possibilities. The v2 is the most current.

---

## Session History

### March 21, 2026 (Cowork — Chat)
- Named the project "Desades"
- Created product plan (v1 + v2 .docx)
- Rebranded Snap & Grab codebase → Desades
- Built Desades Mode (the signature game)
- Replaced all `confirm()`/`prompt()` dialogs with inline UI
- Applied visual identity (colors, fonts, CSS)
- Updated Gemini model to 2.5 Flash

### Pre-March 21 (Snap & Grab era)
- Original prototype built as part of Project Thea planning
- Basic identify/analyze/party features working
- No deployment, local dev only

---

## Key Decisions Made

1. **Gemini, not OpenAI** — All AI features use Google Gemini (2.5 Flash). Consistent with Marilyn and other Elliot projects.
2. **No framework** — Vanilla JS frontend, Express backend. Keeps it simple and deployable anywhere.
3. **Phone-first** — Primary use case is people holding phones during movie night. Desktop is secondary.
4. **Admin PIN model** — Simple auth for now. Full user accounts are a future phase.
5. **Direct Arr API** — Bypasses Overseerr for download requests. Desades is its own interface to the media system.
