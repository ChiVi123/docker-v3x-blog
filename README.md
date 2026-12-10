# TẠP. Docker Compose

One-command local deployment of **TẠP.**, a full-stack blog: Next.js frontend, NestJS API and PostgreSQL.

- Frontend: [fe-v3x-blog](https://github.com/ChiVi123/fe-v3x-blog)
- Backend: [be-v3x-blog](https://github.com/ChiVi123/be-v3x-blog)

## Architecture

```
Browser ──► client (Next.js, :3000) ──/api/*──► server (NestJS, :4000, internal only) ──► postgres-db (PostgreSQL 16)
```

| Service | Image / build | Exposed |
|---|---|---|
| `client` | built from `../fe-v3x-blog` (multi-stage, standalone Node 22) | `${NEXTJS_PORT}` -> 3000 |
| `server` | built from `../be-v3x-blog` (multi-stage, Node 22 runtime) | internal only (`expose: 4000`) |
| `postgres-db` | `postgres:16-alpine` with a named volume | internal only |

Only the frontend is published. The browser reaches the API through the frontend's `/api/*` proxy, so the API and database are not reachable from outside the Docker network. The database has a health check and the API waits for it before starting. The API applies database migrations automatically on startup.

## Quick start

Requirements: Docker with Compose v2.

1. Clone the three repositories **side by side** (the compose file builds from sibling folders):

   ```bash
   git clone https://github.com/ChiVi123/be-v3x-blog.git
   git clone https://github.com/ChiVi123/fe-v3x-blog.git
   git clone https://github.com/ChiVi123/docker-v3x-blog.git
   cd docker-v3x-blog
   ```

2. Create a `.env` file (see the table below). Example with throwaway values:

   ```env
   COMPOSE_PROJECT_NAME=tap-blog
   NEXTJS_PORT=3000
   POSTGRES_USER=tap
   POSTGRES_PASSWORD=change-me
   POSTGRES_DB=tap_blog
   NESTJS_JWT=change-me-to-a-long-random-string
   CLOUDINARY_CLOUD_NAME=
   CLOUDINARY_API_KEY=
   CLOUDINARY_API_SECRET=
   CLOUDINARY_FOLDER=tap-blog
   ```

3. Build and start:

   ```bash
   docker compose up -d --build
   ```

4. Open `http://localhost:3000` (or your `NEXTJS_PORT`).

Public registration creates regular users only. To get an admin account, run the seed script of the backend or promote a user directly in the database.

## Environment variables

| Variable | Required | Purpose |
|---|---|---|
| `COMPOSE_PROJECT_NAME` | yes | Prefix for project and container names |
| `NEXTJS_PORT` | yes | Host port for the frontend |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | yes | Database credentials, also used to build the API's `DB_URL` |
| `NESTJS_JWT` | yes | JWT signing secret for the API |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | for image upload | Without them, image upload returns an error; everything else works |
| `CLOUDINARY_FOLDER` | no | Cloudinary folder for uploads |
| `API_INTERNAL_URL` | no | API URL seen by the frontend container. Defaults to `http://server:4000` |

Next.js rewrites are resolved at build time. The frontend image is built with `API_URL=http://server:4000` by default, which matches the compose service name.

## Common commands

```bash
docker compose logs -f server          # follow API logs
docker compose up -d --build client    # rebuild only the frontend
docker compose down                    # stop (keeps database data)
docker compose down -v                 # stop and delete the database volume
```

## Notes

- Secrets live in `.env`, which is git-ignored. Never commit it.
- To publish the API port for debugging, uncomment the `ports` block of the `server` service and set `NESTJS_PORT`.
- Back up the database before destructive changes: `docker compose exec postgres-db pg_dump -U <user> -d <db> -Fc > backup.dump`.

## Related repositories

- Frontend: [fe-v3x-blog](https://github.com/ChiVi123/fe-v3x-blog)
- Backend: [be-v3x-blog](https://github.com/ChiVi123/be-v3x-blog)