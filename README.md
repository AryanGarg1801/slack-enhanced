# Slack Enhanced - Smart Response Tracker
Academic MERN prototype: five routes, channel and direct messaging, CRUD, rule-based question detection, responses, status lifecycle, search, filters and analytics. Demo users are seeded automatically. No real authentication: do not expose sensitive data or deploy publicly without adding authentication and authorization.

## Run locally (Node 20+ and MongoDB required)
1. Start local MongoDB, or create an Atlas database and obtain its URI.
2. In backend, copy .env.example to .env and set MONGO_URI if using Atlas.
3. In a terminal: cd backend; npm install; npm start
4. In another terminal: cd frontend; npm install; npm run dev
5. Open the URL printed by Vite (usually http://localhost:5173).

## Architecture
React + Tailwind + React Router -> Axios JSON REST API -> Express + Mongoose -> MongoDB. Collections: users, channels, messages (embedded responses). API: /api/users, /api/channels, /api/messages, /api/questions, /api/analytics. Message POST/PATCH/DELETE demonstrate CRUD; question response POST and status PATCH implement tracking.

## Demo
Send a question in general, switch user, answer it in Response Tracker, switch back to author, resolve it, then inspect Analytics. Edit and delete your own messages. Search and filter questions. Reopen a resolved question. Direct messages are filtered by selected demo identity, which is not secure authentication.

## Limitations
Polling rather than WebSockets; heuristic question detection; single workspace; no file upload or real authentication. Local prototype; deployment not performed. Frontend API URL can be configured via VITE_API_URL. Keep .env out of Git.
