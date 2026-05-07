# Deploy AFFiNE on Coolify

This repository already includes an upstream self-host recipe under `.docker/selfhost`, but that version is optimized for running `docker compose` manually on a server. For Coolify, use the root [`docker-compose.yml`](../docker-compose.yml) file instead.

## Why use the Coolify compose file

- It uses the official `ghcr.io/toeverything/affine` image instead of building this large monorepo inside Coolify.
- It replaces host-path mounts with named Docker volumes, which fit Coolify better.
- It removes fixed `container_name` and host port bindings so Coolify can manage networking and the public proxy.
- It keeps the required migration job that AFFiNE needs before the main app starts.

## Coolify setup

1. Create a new `Docker Compose` resource in Coolify from this repository.
2. Leave the compose file path at Coolify's default, so it picks up `docker-compose.yml`.
3. Add the environment variables from [`.env.coolify.example`](../.env.coolify.example).
4. Set `AFFINE_SERVER_EXTERNAL_URL` to the exact public URL you assign in Coolify, for example `https://affine.example.com`.
5. Generate a strong `DB_PASSWORD`.
6. Expose the `affine` service on port `3010` in Coolify's service settings.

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
- If you later want external Postgres or Redis managed by Coolify, you can replace the internal services and keep the same `DATABASE_URL` and `REDIS_SERVER_HOST` pattern.
