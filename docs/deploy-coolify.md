# Deploy AFFiNE on Coolify

This repository already includes an upstream self-host recipe under `.docker/selfhost`, but that version is optimized for running `docker compose` manually on a server. For Coolify, use the root [`docker-compose.yml`](../docker-compose.yml) file instead.

## Why use the Coolify compose file

- It uses the official `ghcr.io/toeverything/affine` image instead of building this large monorepo inside Coolify.
- It replaces host-path mounts with named Docker volumes, which fit Coolify better.
- It removes fixed `container_name` and host port bindings so Coolify can manage networking and the public proxy.
- It keeps the required migration job that AFFiNE needs before the main app starts.

## Coolify setup

1. Create a new `Docker Compose` resource in Coolify from this repository.
2. Use `Docker Compose` as the build pack, not `Nixpacks`.
3. Set `Base Directory` to `/`.
4. Set `Docker Compose Location` to `docker-compose.yml`.
5. Add the environment variables from [`.env.coolify.example`](../.env.coolify.example).
6. Set `AFFINE_SERVER_EXTERNAL_URL` to the exact public URL you assign in Coolify, for example `https://affine.example.com`.
7. Generate a strong `DB_PASSWORD`.
8. After Coolify loads the services, assign your public domain to the `affine` service and include the internal port, for example `https://affine.example.com:3010`.

## Required variables

The compose file marks these variables as required, so Coolify should highlight them if they are empty:

- `AFFINE_SERVER_EXTERNAL_URL`
- `DB_USERNAME`
- `DB_PASSWORD`

## Persistent data

The stack defines named volumes for:

- Postgres data
- Redis data
- AFFiNE uploads and storage
- AFFiNE config

These volumes should remain attached across redeployments.

## Notes

- The compose file defaults to `stable`, but you can switch to `beta` or `canary` with `AFFINE_REVISION`.
- `AFFINE_INDEXER_ENABLED` is disabled to keep the self-host stack minimal.
- The one-shot migration service is excluded from Coolify healthchecks so it can stop normally after preparing the database.
- If you later want external Postgres or Redis managed by Coolify, you can replace the internal services and keep the same `DATABASE_URL` and `REDIS_SERVER_HOST` pattern.
