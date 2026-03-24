# ft_transcendence

Real-time multiplayer game platform built around Pong, chat, tournaments, OAuth authentication, and a secondary websocket game service.

Project made by:
- **Gabriel Pereira** - [gneto-cpereira](https://github.com/gneto-cpereira)
- **Yaroslav Derevenskyi** - [yadereve](https://github.com/yadereve)
- **Diogo Santos** - [magalvo](https://github.com/Magalvo)
- **João Gonçalo** - [JoaoGoncal0](https://github.com/JoaoGoncal0)

## Stack

- Frontend: TypeScript, Vite, Tailwind, Babylon.js, Nginx
- API services: Node.js, Fastify, Socket.IO
- Database: SQLite (inside Docker volume)
- Infra: Docker Compose + Make

## Demonstrantion

<img width="1920" height="1080" alt="Screenshot 2026-03-24 134758" src="https://github.com/user-attachments/assets/d71b7e3b-bc90-4458-9cfe-62886d1b6e4f" />

https://github.com/user-attachments/assets/c77ed5ca-38e3-4173-a986-1d3f06133603

https://github.com/user-attachments/assets/fa93f358-3202-4eb7-9506-07f7ee0d6856

https://github.com/user-attachments/assets/056681e1-bf05-4d65-8b6c-b0c78a5f3f6c


## Architecture

The project runs with Docker Compose and starts these services:

- Frontend (Nginx, TLS termination)
- Gateway (Fastify reverse proxy)
- Auth/API service (Fastify + Socket.IO + SQLite)
- SpacedOut service (websocket game backend)
- Mailpit (development SMTP + inbox UI)

## Prerequisites

- Docker with Compose plugin
- GNU Make
- OpenSSL (used by Makefile setup to generate runtime secrets)

## Quick Start

1. Clone and enter the project.

```bash
git clone https://github.com/gneto-cpereira/ft_transcendence.git
cd ft_transcendence
```

2. Start the full stack.

```bash
make
```

What this does automatically:

- creates backend/Auth/.env if missing
- creates .secrets/jwt_secret.txt if missing
- creates .secrets/google_client_secret.txt if missing (empty by default)
- builds and starts all containers

## Access

- App (HTTPS): [https://localhost:8443](https://localhost:8443)
- Mailpit UI: [http://localhost:8025](http://localhost:8025)

Notes:

- HTTPS uses a self-signed certificate generated in the frontend image.
- If you use Google OAuth, set a real value in .secrets/google_client_secret.txt.

## Common Commands

```bash
make          # setup + docker compose up -d --build
make down     # stop and remove containers
make logs     # show logs
make logs-f   # follow logs
make status   # docker compose ps
make build    # rebuild images without cache
make re       # restart stack and prune dangling images
make dbre     # recreate auth database volume
make fclean   # full cleanup (volumes/images/networks)
```

## Project Layout

```text
backend/
  Auth/      # auth, chat, game, tournaments, sqlite schema
  Gateway/   # API proxy layer
frontend/    # SPA client + static build served by Nginx
SpacedOut/   # additional websocket game backend
shared/      # shared types/utilities
```
