# TaskBoard — Simple Task Management Dashboard

This project is a small Single Page Application (SPA) built with React + Vite. It implements a simplified Trello/Asana-like dashboard that shows Projects and Tasks fetched from a free public API and allows adding/managing tasks locally.

Features
- Dashboard: list of projects with task counts
- Project page: three columns (To Do / In Progress / Done) with task cards
- Add Project and Add Task forms (local state)
- Move tasks between columns and delete tasks (local only)
- Persists user-added projects/tasks to `localStorage`

API
- Uses JSONPlaceholder (https://jsonplaceholder.typicode.com) to fetch projects (`/users`) and tasks (`/posts`).

Run locally
1. Install dependencies:

```bash
npm install
npm install react-router-dom
```

2. Start dev server:

```bash
npm run dev
```

Notes
- No backend required — adds/edits/deletes are handled in client state and saved to `localStorage`.
- UI libraries are not used (no Material UI / Ant). Styling is CSS-based.

Team roles (example)
- Member 1: Routing & Layout
- Member 2: UI Components
- Member 3: API & State Logic
- Member 4: Forms

If you want, I can also:
- Add drag-and-drop (bonus)
- Add search or dark mode
