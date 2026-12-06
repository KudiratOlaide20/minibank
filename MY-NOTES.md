# MiniBank: my Docker lab notes

This repo is my fork of a learning lab from my intern program (original: https://github.com/masterminders-maker/minibank). The app and Dockerfiles are from the original. These notes are my own: what I ran, what I learned, and what broke.

## What it is

A small banking app split into six containers that run together with Docker Compose. I ran it locally, traced a transfer through every service, broke it on purpose to practise debugging, and pushed the four images I built to Docker Hub.

Docker Hub images: https://hub.docker.com/u/kudirat

## Architecture

| Service | Job | Built with |
|---|---|---|
| frontend | The website and a reverse proxy to the APIs | Nginx |
| accounts-api | Accounts and balances | Python (Flask) |
| transactions-api | Records transfers | Node.js (Express) |
| notifier | Prints a fake SMS alert for each transfer | Python |
| db | Stores the data | PostgreSQL |
| redis | A queue between transactions-api and the notifier | Redis |

How a transfer flows:

    browser -> frontend -> transactions-api -> accounts-api -> db
                                  |
                                  v
                                redis -> notifier -> "SMS sent"

Two networks limit who can talk to whom. The frontend is on `frontend-net` only, so it cannot reach the database. The APIs sit on both networks. The database, Redis and notifier are on `backend-net` only.

## How to run it

1. Create a `.env` file in the project root with `POSTGRES_USER`, `POSTGRES_PASSWORD` and `POSTGRES_DB` (the `.env` file is not in the repo because it holds a password).
2. Start everything:

        docker compose up -d --build

3. Open http://localhost:8080 and make a transfer between two accounts.
4. See the alert: `docker compose logs notifier`
5. Stop it, keeping the data: `docker compose down`
6. Stop it and delete the data: `docker compose down -v`

## What I learned

- **Images vs containers.** An image is the packaged blueprint. A container is a running copy of it.
- **Volumes keep data.** After `docker compose down` and `up`, my accounts were still there. After `down -v`, the data reset to the two starter accounts.
- **Layer caching.** I changed only `app.py` and rebuilt. The `pip install` step was marked CACHED, because `requirements.txt` had not changed.
- **Networks control access.** The frontend could not resolve the name `db`, while accounts-api could, because they do not share a network.
- **Services find each other by name.** Compose gives containers a private network where a service name works as an address.

## Problems I hit

**1. The page loaded, but no accounts appeared**

- Symptom: I stopped the database with `docker compose stop db`. The site still loaded, but the account dropdowns were empty.
- Cause: the accounts-api log showed `could not translate host name "db" to address`. The database container was not running, so its name no longer resolved.
- Fix: `docker compose start db`, then wait for it to report healthy.
- Lesson: a page can look fine while the layer behind it is down. The logs name the failing part.

**2. A transfer that never finished**

- Symptom: after `docker compose stop redis`, the transfer spinner kept going and never completed.
- What I found: when I started Redis again and refreshed, the transfer had already gone through. The money had moved and been recorded, but I never saw a success message.
- Likely cause: the request seems to wait on the Redis step, which comes after the money moves, and nothing limits how long it waits.
- Lesson: a failure in a side feature (the SMS alert) froze the main feature (the transfer), and as a user I could not tell whether my money had moved.

## What I would improve

- Put a timeout on the Redis call, or make the notification fail quietly without blocking the transfer.
- Add a `package-lock.json` and use `npm ci` in the transactions-api Dockerfile, so builds are fully reproducible.
- Use the existing `/health` endpoints as health checks in Compose. They exist but nothing uses them yet.
- In the accounts-api Dockerfile, move the `useradd` line above `COPY app.py`, so it stays cached when only the code changes.
- Next steps: build and push the images automatically with GitHub Actions, then run them on AWS (ECR and ECS) and Kubernetes.