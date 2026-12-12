# Exercise 2.11 — Containerized Development Environment

## Overview
I containerized the local development environment for my full-stack web project (React frontend, Node.js backend, and PostgreSQL database) using Docker Compose so the entire stack starts with a single command without installing runtimes or databases directly on the host machine.

## What Was Done
- **Live-Reloading Containers (Bind Mounts):** Mounted local source folders (`./frontend:/usr/src/app` and `./backend:/usr/src/app`) into the dev containers so saving files in the editor automatically triggers hot-reload without rebuilding images.
- **Preserved Container Dependencies:** Used a named volume (`node_modules:/usr/src/app/node_modules`) so the local bind mount does not overwrite dependencies installed inside the container.
- **Containerized PostgreSQL:** Added a `postgres:16-alpine` service with a persistent volume (`pgdata:/var/lib/postgresql/data`) on the internal Compose network instead of running a local database server.

## `docker-compose.yaml` Used in the Project
```yaml
services:
  frontend:
    build: ./frontend
    command: npm run dev
    ports:
      - 5173:5173
    volumes:
      - ./frontend:/usr/src/app
      - node_modules:/usr/src/app/node_modules

  backend:
    build: ./backend
    command: npm run dev
    ports:
      - 8000:8000
    volumes:
      - ./backend:/usr/src/app
    environment:
      - DATABASE_URL=postgresql://postgres:postgres@db:5432/appdb
    depends_on:
      - db

  db:
    image: postgres:16-alpine
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
      - POSTGRES_DB=appdb
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  node_modules:
  pgdata:
```
