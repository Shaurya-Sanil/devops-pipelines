Testing the CI pipeline

## docker/

Docker practice projects:

| Folder | What it shows |
|---|---|
| `hello-docker` | Smallest Node image |
| `react-docker` | React + Vite app in a container, non-root user, layer caching |
| `vite-project` | Same app with `docker compose` and watch mode for live reload |
| `mern-docker` | MongoDB + Express API + React frontend with compose |
| `next-docker` | Next.js app with MongoDB via compose |

Run any of them with `docker compose up --build` (or `docker build` + `docker run` for the single-image ones).
