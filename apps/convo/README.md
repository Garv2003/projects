# convo

A real-time 1:1 chat application — presence, typing indicators, message edit/delete, emoji, and
file/image sharing — shipped as both a web app and a packaged **desktop app**.

## Features

- **Real-time messaging** with online/offline **presence** and **typing indicators**.
- **Message CRUD** — send, edit, delete; emoji picker; file and image sharing.
- **Auth** — register / login, user search and directory.
- **Cross-platform** — runs in the browser and as an Electron desktop build.

## Architecture

```
React client ──▶ Appwrite (Account · Databases · Storage)
     │                • auth, presence, messages, file uploads
     └── Electron shell ── same app packaged as a desktop build
```

- **Frontend:** React 18 + Vite + TypeScript, TanStack Query, Zustand, React Hook Form + Zod,
  Radix UI + shadcn, `emoji-picker-react`, sonner.
- **Backend:** Appwrite (Account, Databases, Storage) — a ~340-line `actions.ts` layer handles
  auth, presence/typing, message CRUD, and file uploads.
- **Desktop:** Electron (electron-forge) wrapping the web app.

## Getting started

```bash
cd app && npm install && npm run dev       # web
# desktop:
npm run start                              # Electron shell (electron-forge)
```

Configure Appwrite endpoint/project/database/collection/bucket IDs via env vars.

## Project structure

```
convo/
├── app/        # React + Vite chat client (Appwrite actions, message UI, auth)
└── electron/   # Electron desktop wrapper
```

## Roadmap

- Group channels; end-to-end encryption; read receipts; push notifications.

---
*Archived from the standalone `convo` repository.*
