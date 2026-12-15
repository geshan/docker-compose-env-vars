# docker-compose-env-vars

Companion Compose v2 examples for the blog post: [Docker Compose Environment Variables and .env Files: Precedence and Examples](https://geshan.com.np/blog/2023/08/docker-compose-environment-variables/).

## Setup

Copy `.env.example` to `.env` before running the `.env` and `env_file` examples:

```bash
cp .env.example .env
```

## Examples

| File | What it demonstrates | Verify with |
| :--- | :--- | :--- |
| `docker-compose.yml` | Inline `environment` attribute in Compose v2 | `docker compose config` |
| `docker-compose-02-env-file.yml` | Substituting `${VAR}` from `.env`, shell, or `--env-file` | `docker compose -f docker-compose-02-env-file.yml config` |
| `docker-compose-03-env-file-attr.yml` | Service-level `env_file` with `required: true` and optional `.env.local` | `docker compose -f docker-compose-03-env-file-attr.yml config` |
| `compose-04-interpolation-defaults.yaml` | Fallback defaults (`${VAR:-default}`) and required checks (`${VAR:?err}`) | `docker compose -f compose-04-interpolation-defaults.yaml config` |

To test an alternate interpolation file with `--env-file`:

```bash
docker compose --env-file .env.test -f docker-compose-02-env-file.yml config
```
