---
name: new-runtipi-app
description: Create a new Runtipi app in this app store from a Docker image (e.g. "/new-runtipi-app ghcr.io/foo/bar:1.2.3"). Researches the image, asks about anything unclear, scaffolds apps/<id>/ following Runtipi conventions, leaves it uncommitted for review, then commits once approved.
argument-hint: <docker image, e.g. owner/name[:tag]>
disable-model-invocation: true
---

# Create a Runtipi app from a Docker image

Input: `$ARGUMENTS` is a Docker image reference (Docker Hub `owner/name`, `ghcr.io/...`, `lscr.io/...`, etc.), optionally with a tag. If empty, ask for it.

Repo root is the git root (`git rev-parse --show-toplevel`); all paths below are relative to it. Always use absolute paths or `git -C <root>`, since the shell cwd may differ.

## Target structure

```
apps/<id>/
├── config.json
├── docker-compose.yml
├── metadata/
│   ├── description.md
│   └── logo.jpg
└── data/<dir>/.gitkeep        # only for bind-mounted dirs that must exist (optional)
```

`<id>` is lowercase kebab-case (usually the project name), and must equal the folder name, `config.json` `id`, and the compose service / `container_name`.

## Workflow

### 1. Research (do this before asking anything)

- Inspect existing apps in `apps/` first and mimic them (`config.json` key order, quoting style, description layout). Use `apps/calibre-web-automated` and `apps/freshrss-oidc` as references.
- Find out about the image: Docker Hub / GHCR page, the upstream GitHub repo (README, docs, example `docker-compose.yml`, `.env.example`). Use `WebFetch`/`WebSearch`, or `gh` for GitHub repos.
- Determine:
  - **Latest stable version tag** — verify the tag actually exists (e.g. `docker manifest inspect <image>:<tag>` or the registry tags API). Prefer a pinned version tag over `latest`; never pick pre-release/`rc`/`nightly` tags. `config.json` `version` should match the image tag used in the compose file.
  - **Supported architectures** (`docker manifest inspect` → `arm64`, `amd64`).
  - **Internal (container) web port** (`EXPOSE`, docs).
  - **Volumes/paths** that need persistence (config, data, media).
  - **Environment variables**: required ones, secrets, and which need user input vs. sensible defaults. Note PUID/PGID/TZ conventions if it's a linuxserver-style image.
  - **Dependencies** (database, redis, etc.) — these become additional services in the same compose file.
  - **Category**, short description, author URL, source URL, default credentials / first-run steps.
  - **Logo** (see step 4).
- Pick a **host port** (`port`): scan every `apps/*/config.json` and choose an unused number in the 8000–9000 range; prefer the one the upstream project uses by default if free.

### 2. Ask about what's unclear

Use `AskUserQuestion` (batch up to 4 questions per call) only for things you could not determine or that are a genuine user choice, e.g.:

- app `id`/display name if ambiguous;
- which variant/tag if there are several (alpine vs. debian, etc.);
- optional services (bundled DB vs. external), whether to expose form fields for optional env vars;
- which secrets to ask the installer for (`form_fields`);
- whether the app should be `exposable` (default yes for web UIs) and whether it needs `force_expose`/`no_gui`/`url_suffix` etc.

Show what you've already decided in one short summary so the user can correct it. Don't ask about things with a conventional default.

### 3. Create the files

**`config.json`** — copy the key order/style of existing apps:

```json
{
  "$schema": "../app-info-schema.json",
  "name": "Display Name",
  "available": true,
  "exposable": true,
  "dynamic_config": true,
  "port": 8xxx,
  "id": "app-id",
  "tipi_version": 1,
  "version": "x.y.z",
  "categories": ["utilities"],
  "description": "Longer plain-text description (use \\n for line breaks). Include first-run steps/default credentials if any.",
  "short_desc": "One-line summary",
  "author": "https://author-or-project-url",
  "source": "https://github.com/owner/repo",
  "form_fields": [],
  "supported_architectures": ["arm64", "amd64"],
  "created_at": <ms epoch now>,
  "updated_at": <ms epoch now>,
  "min_tipi_version": "v4.5.0"
}
```

Rules:
- `categories` must be from the Runtipi set: `network`, `media`, `development`, `automation`, `social`, `utilities`, `photography`, `security`, `featured`, `books`, `data`, `music`, `ai`, `gaming`.
- `created_at`/`updated_at`: epoch **milliseconds** (`python3 -c 'import time;print(int(time.time()*1000))'`).
- `tipi_version` starts at `1` for a new app.
- `form_fields` types: `text`, `password`, `email`, `number`, `fqdn`, `ip`, `fqdnip`, `url`, `random` (`min` = length, no `required`), `boolean`. Each has `label`, `env_variable`, and optionally `required`, `hint`, `placeholder`, `default`. Env variable names should be prefixed with the app name (e.g. `MYAPP_DB_PASSWORD`) and referenced in compose as `${MYAPP_DB_PASSWORD}`. Use `random` for generated secrets/keys, `password` for user-supplied secrets.
- Trailing newline at end of file; 2-space indentation.

**`docker-compose.yml`** — Runtipi schema v2:

```yaml
services:
  app-id:
    image: owner/name:x.y.z
    container_name: app-id
    restart: unless-stopped
    volumes:
      - ${APP_DATA_DIR}/data/config:/config
    environment:
      - TZ=${TZ}
    x-runtipi:
      is_main: true
      internal_port: 8080

x-runtipi:
  schema_version: 2
```

Rules:
- Exactly one service has `is_main: true` and `internal_port` (the container port, not the host port). Do **not** add a `ports:` mapping for the main service; Runtipi's reverse proxy handles it.
- Persistent data uses `${APP_DATA_DIR}/data/<dir>` bind mounts. Use `${APP_DATA_DIR}` — never absolute host paths. Other available vars: `${TZ}`, `${APP_ID}`, `${APP_DOMAIN}`, `${APP_HOST}`, `${LOCAL_DOMAIN}`, `${ROOT_FOLDER_HOST}`, `${INTERNAL_IP}`.
- Pin the image tag to the same version as `config.json`.
- Always `restart: unless-stopped`; always set `container_name`.
- Extra services (db/redis): no `is_main`, own volumes under `${APP_DATA_DIR}/data/<service>`, referenced via `depends_on`, and use `healthcheck` where the image supports one. Secrets shared between services come from `form_fields` env vars.
- Don't hardcode secrets; use `form_fields` (`random`/`password`).
- Use `PUID`/`PGID` `1000` and `TZ=${TZ}` for linuxserver-style images.

**`metadata/description.md`** — Markdown: short intro of the app, notable features, first-run steps / default credentials if any, link to docs. Concise and accurate; don't copy giant READMEs with relative links/images that would break (rewrite or drop them).

**`data/<dir>/.gitkeep`** — create one for bind-mounted dirs that the container expects to already exist (follow `calibre-web-automated`). Skip if the image creates them itself.

### 4. Logo

`metadata/logo.jpg` is required (square, ideally 512×512, **JPEG**). Try in order: the upstream repo's logo/icon, the `selfh.st` icons CDN (`https://cdn.jsdelivr.net/gh/selfhst/icons/png/<name>.png`), the GitHub org avatar (`https://github.com/<owner>.png?size=512`). Download into the scratchpad directory, then convert with `sips -s format jpeg in.png --out logo.jpg` (macOS). If a transparent PNG becomes black on a JPEG, flatten onto white (e.g. ImageMagick `magick in.png -background white -flatten -resize 512x512 logo.jpg`, if available). Verify by viewing the result with `Read`. If no logo can be found, tell the user instead of committing a placeholder silently.

### 5. Validate

- `python3 -m json.tool apps/<id>/config.json` parses.
- `docker compose -f apps/<id>/docker-compose.yml config -q` if docker is available (set dummy `APP_DATA_DIR`, `TZ`, and form-field env vars); otherwise validate the YAML with `python3 -c 'import yaml,sys;yaml.safe_load(open(sys.argv[1]))'` if PyYAML exists.
- `id` / folder / service name / `container_name` agree; `port` is unique across apps; every `${VAR}` in compose is either a Runtipi built-in or defined by a `form_fields` `env_variable`; image tag exists.

### 6. Stop for review — do NOT commit yet

Leave all files **uncommitted and unstaged** (don't `git add`). Then:

1. Print the list of created files (`git status --short`) and the content of `config.json` and `docker-compose.yml` (short enough to show inline; mention that description.md and logo.jpg are there).
2. Call out assumptions, things you couldn't verify, and anything you'd want the user to double-check (version tag, port, env vars, logo source).
3. Tell the user they can inspect/edit the files, and ask them to reply when they're happy (or with change requests). Apply requested changes, re-validate, and repeat.

### 7. Commit (only after the user approves)

Once the user confirms the review is OK, commit automatically without asking again:

- Stage only `apps/<id>/` (`git add apps/<id>`), never `git add -A`.
- Message style matches the repo history: `Add <Display Name>` (or `chore: <Display Name>` — follow the recent `git log --oneline` style), followed by the attribution trailer required by the session's commit instructions.
- Don't push. Report the commit hash.

If the user's edits changed files after approval, include them (they're under `apps/<id>/`). If there are unrelated uncommitted changes, leave them alone.
