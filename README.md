# Job Board — Vite + React + react-window

This project is a small job-board demo built with Vite + React. It includes:
- Search (debounced)
- Virtualized list using `react-window`
- Save / Unsave jobs (global state via Context + reducer)
- Local fallback data: `public/jobs.json`

## Setup (local)

1. Ensure Node.js (v16+) and npm/yarn are installed.
2. Extract the ZIP and open a terminal in the project folder.
3. Run `npm install`
4. Run `npm run dev`
5. Open the URL printed by Vite (typically http://localhost:5173)

## Notes
- The app fetches `/jobs.json` (local file) by default. To use the remote API, edit `src/components/JobBoard.jsx` and set `API` to `https://jsonplaceholder.typicode.com/posts`.
- Saved jobs are stored only in memory (no persistence). To persist, you can add `localStorage` sync in the context reducer.

Enjoy — if you'd like, I can also:
- Push this to a new GitHub repo for you (I can provide instructions or a ready `git` command list).
- Add localStorage persistence and unit tests.
