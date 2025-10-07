## AI LangTutor

An end‑to‑end voice language tutor that runs a realtime AI agent over LiveKit. The project includes a Flask backend for issuing LiveKit access tokens, an agents worker that powers the tutoring persona, and a React + Vite frontend that connects your browser to the LiveKit room with a clean UI and live transcription.

### Project structure

- `Backend/`
  - `server.py`: Flask service exposing `/getToken` to mint LiveKit tokens
  - `agents.py`: LiveKit Agents worker entrypoint (the tutor agent logic)
  - `prompts.py`: Agent and session instructions
  - `requirements.txt`: Python dependencies
- `frontend/`
  - React app (Vite) with LiveKit components UI and a simple voice assistant

### Prerequisites

- Python 3.10+
- Node.js 18+ and npm 9+
- A LiveKit Cloud project (recommended) or a self‑hosted LiveKit server
  - You need `LIVEKIT_API_KEY` and `LIVEKIT_API_SECRET`

### Environment variables

Create a `.env` file inside `Backend/` with your LiveKit credentials:

```env
LIVEKIT_API_KEY=lkc_...
LIVEKIT_API_SECRET=...
```

If you are using a self‑hosted LiveKit server, also export the appropriate environment variables required by `livekit-agents` (e.g., `LIVEKIT_URL`). Refer to LiveKit Agents docs if needed.

### Install and run

Open two terminals (or panes): one for the backend/agents and one for the frontend.

1. Backend API (Flask)

```bash
cd Backend
python -m venv .venv
# Windows (Git Bash):
source .venv/Scripts/activate
# macOS/Linux:
# source .venv/bin/activate
pip install -r requirements.txt
python server.py
# The token endpoint will be available at http://localhost:5001/getToken
```

2. Agents worker (realtime tutor)

In another terminal, with the same `.env` in place:

```bash
cd Backend
source .venv/Scripts/activate  # or bin/activate on macOS/Linux
python agents.py
```

3. Frontend (React + Vite)

```bash
cd frontend
npm install
npm run dev
# App will start at the Vite dev server URL (typically http://localhost:5173)
```

### How it works

- The frontend requests a JWT from the backend via `GET /getToken?name=<displayName>&room=<optionalRoomName>`.
- The backend creates a LiveKit access token using `LIVEKIT_API_KEY` and `LIVEKIT_API_SECRET`. If no `room` is provided, it generates a unique one and grants `room_join` for that room.
- The agents worker joins the same room and runs the tutoring persona defined in `prompts.py`.
- The user connects from the browser, streaming audio to the room; the agent responds in realtime with voice and on‑screen transcriptions.

### Key files

- `Backend/server.py`: token service using `flask[async]`, `livekit-api`
- `Backend/agents.py`: defines `Assistant` agent using LiveKit Agents and Google Realtime model, with noise cancellation enabled and `SESSION_INSTRUCTION` priming
- `Backend/prompts.py`: persona (`AGENT_INSTRUCTION`) and session kickoff instructions
- `frontend/src/components/SimpleVoiceAssistant.jsx`: UI to start/stop and visualize audio, plus live transcriptions

### API

- `GET /getToken`
  - Query params:
    - `name` (optional): display name; defaults to "my name"
    - `room` (optional): target room; if omitted a new room name is generated
  - Response: JWT string for LiveKit

### Development notes

- CORS is enabled for all origins in the token server for local development. Tighten this for production.
- The agents worker uses LiveKit Agents plugins (e.g., noise cancellation). Ensure your environment has network access to LiveKit and your selected LLM provider.

### Troubleshooting

- Token request fails
  - Verify `.env` in `Backend/` contains valid `LIVEKIT_API_KEY` and `LIVEKIT_API_SECRET`.
  - Ensure the Flask server is running on port 5001 and reachable from the browser.
- Cannot join room / no audio
  - Confirm the agents worker is running and connected to the same room.
  - Check browser microphone permissions.
  - If self‑hosting LiveKit, verify `LIVEKIT_URL` and server reachability.
- Build issues in frontend
  - Delete `frontend/node_modules` and `package-lock.json`, then `npm install` again.

### Scripts

- Backend
  - `python server.py`: start token server at `http://localhost:5001`
  - `python agents.py`: start the agents worker
- Frontend
  - `npm run dev`: start Vite dev server
  - `npm run build`: production build
  - `npm run preview`: preview build locally

### License

This project is provided as‑is for educational purposes. Check licenses of third‑party dependencies before production use.
