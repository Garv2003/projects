# Zero Hunger

A food and money donation platform that connects donors with organizations: donations, posts,
photos, feedback and real-time chat.

**Stack:** React (Vite) · Tailwind CSS · Express · MongoDB (Mongoose) · Socket.IO · Supabase Storage

## Layout

- `client/` — React web app
- `server/` — REST API (JWT auth)
- `socket/` — Socket.IO server for chat

## Run locally

Create a `.env` file in each folder:

| Folder | Variables |
|---|---|
| `client/` | `VITE_API_URL`, `VITE_APP_SOCKET_URL`, `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` |
| `server/` | `PORT`, `MONGO_URI`, `JWT_SECRET` |
| `socket/` | `PORT`, `CLIENT_URL` |

Then, in each folder:

```bash
pnpm install
pnpm dev
```

---
*Archived from the standalone `Zero-Hunger-App` repository.*
