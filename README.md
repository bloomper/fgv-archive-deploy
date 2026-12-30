# Spexarkiv Deploy

Docker Compose setup for running Spexarkiv (API, worker, web and MySQL) on a single host, next to
[spexregister-deploy][1] and [fgv-infra-deploy][2], which runs Keycloak, the mail relay on staging and the shared
network `fgv-<DEPLOY_ENV>`.

Cloudflare is used on staging only. Production uses its own reverse proxy for `WEB_HOST` and `API_HOST` (see
*Production*). There is no media hostname: files are served by the API and streamed by the web.

```
Staging:
Browser ──https──▶ Cloudflare ──tunnel──▶ cloudflared ─┬─▶ archive-web:3000             (WEB_HOST)
                                                       └─▶ archive-api:8080             (API_HOST)

archive-web ──▶ archive-api ──▶ archive-mysql
                archive-worker ──▶ archive-mysql                 (reads text, renders previews)
                archive-api ──▶ keycloak-server, spexipedia-api, spexify-api, mail relay (fgv network)
                spexipedia-api ──▶ archive-api (spexipediaLinks, /api/sync/notify)   (fgv network)
```

- The web goes through the Cloudflare Tunnel like Spexregister. Documents are not media in the sense of Cloudflare's
  CDN terms, so no DNS-only hostname is needed. Uploads are tus chunks of at most 50 MB through the web, below the
  request limit of Cloudflare's free plan.
- The web streams files, previews and zips from the API with the user's token, or a share link's token, passing byte
  ranges on so that pdf.js loads large PDFs page by page. Share link pages (`/share/<token>`) need no login.
- `archive-worker` is the API's image with `API_WORKER_ENABLED=true`: it reads new files' page counts and text for
  search, and renders their first-page previews, one at a time.

## Files

| File                          | Purpose                                                                    |
|-------------------------------|----------------------------------------------------------------------------|
| `compose.yaml`                | `archive-mysql`, `archive-api`, `archive-worker`, `archive-web`            |
| `compose.tunnel.yaml`         | `cloudflared` connector for `WEB_HOST` and `API_HOST`, staging only        |
| `staging.env.example`, `production.env.example` | Templates for `.env`                                     |
| `bin/init-secrets.sh`         | Generates secrets into `secrets/` and copies the client secrets from `fgv-infra-deploy` |
| `bin/backup-db.sh`            | Backs up the database with restic, encrypted, keeping 14 days       |
| `bin/backup-files.sh`         | Backs up the archive's files (`MEDIA_DIR/files/`) with restic              |

| `.env` variable | Image                         | Source repo          |
|-----------------|-------------------------------|----------------------|
| `API_IMAGE`     | `bloomper/fgv-archive-server` | `fgv-archive-server` (API and worker) |
| `WEB_IMAGE`     | `bloomper/fgv-archive-web`    | `fgv-archive-web`    |

## 1. Host

- `fgv-infra-deploy` running with a realm that has the `fgv-archive` and `fgv-archive-service` clients. Its `.env`
  names this deployment's `WEB_HOST` as `ARCHIVE_WEB_HOST`.
- `fgv-spexipedia-deploy` running: Spexarkivet copies spex, numbers, characters and instruments from Spexipedia's
  change feed. Its sample data adds Spexarkivet as a recipient of change notices; in production an admin adds it under
  *Administration → Mottagare av ändringar* (`fgv-archive-service`, `http://archive-api:8080/api/sync/notify`).
- `fgv-infra-deploy`'s `bin/seed-users.sh` run, for the sample users and their roles.
- Optionally `fgv-spexify-deploy`, for *Listen in Spexify* on arrangements; the realm then gives `fgv-archive-service` the
  role `ARCHIVE` on `fgv-spexify`.
- Disk for the files: the whole archive is expected to stay well below 100 GB.

## 2. Cloudflare (staging only)

Only staging uses Cloudflare. On production, skip this section and point `WEB_HOST` and `API_HOST` at production's
reverse proxy (see *Production*).

1. Create a tunnel (Networking → Tunnels → *Create a tunnel* → Cloudflared), e.g. `fgv-archive-staging`, and copy
   its token.
2. On the tunnel's **Routes** tab, add a published application for each row below. `API_HOST` serves the whole API
   (GraphQL under `/api/graphql`, uploads, downloads, share links under `/api/share/*`) and its reference documentation
   under `/docs`; the web reaches the API on the shared network.

   | Hostname     | Service URL                |
   |--------------|----------------------------|
   | `WEB_HOST`   | `http://archive-web:3000`  |
   | `API_HOST`   | `http://archive-api:8080`  |

3. Restrict `WEB_HOST` to testers with Cloudflare Access, as `spexregister-deploy`'s README describes, but leave
   `WEB_HOST/share/*` and `WEB_HOST/api/share/*` open, since share links work without logging in. Leave `API_HOST`
   unprotected: API clients can't complete an Access login, and the API already requires a Keycloak token, or a share
   link's token for `/api/share/*`.

Cloudflare's own request logs on staging hold share link addresses with their tokens and cannot be masked; staging's
share links are sample data or testers' own.

## 3. Checkout and configuration

```shell
git clone https://github.com/bloomper/fgv-archive-deploy.git
cd fgv-archive-deploy

cp staging.env.example .env          # set the hostnames
bin/init-secrets.sh                  # copies the client secrets from ../fgv-infra-deploy
nano secrets/cloudflared.env         # staging only: TUNNEL_TOKEN=<token from step 2>
nano secrets/SMTP_PASSWORD           # production: the mail relay's password
mkdir -p data/api/log_data data/worker/log_data data/archive data/imports
sudo chown -R 1000:1000 data
docker compose up -d
```

`bin/init-secrets.sh` looks for `fgv-infra-deploy` next to this checkout, or one level further up when the repos are
grouped per application; set `INFRA_DEPLOY` to its path if it is elsewhere. It also generates
`secrets/API_MEDIA_SIGNING_KEY`, which signs the links to first-page previews that Spexipedia's spex pages show
(under `API_HOST/media/`); without it Spexipedia shows documents without their previews. An existing deployment runs the
script again to get it.

| Variable                          | Purpose                                                                      |
|-----------------------------------|------------------------------------------------------------------------------|
| `WEB_HOST`                        | Spexarkiv's address; also the links in the emails about access requests    |
| `API_HOST`                        | Public address of the API: GraphQL, uploads, downloads, share links and `/docs` |
| `KEYCLOAK_HOST`, `KEYCLOAK_REALM` | Keycloak's public address and realm                                          |
| `WORKER_CPUS`                     | CPUs the worker may use                                                      |
| `SMTP_*`, `MAIL_FROM`             | The mail relay for requests for access to restricted files; Mailpit on staging |
| `SPEXIPEDIA_GRAPHQL_URL`          | Spexipedia's GraphQL endpoint on the shared network: spex and the change feed |
| `SPEXIPEDIA_WEB_URL`              | Spexipedia's web: editors' *Edit in Spexipedia* for numbers, and the application switcher |
| `SPEXIFY_GRAPHQL_URL`, `SPEXIFY_WEB_URL` | Spexify, for *Listen in Spexify* on arrangements (`http://spexify-api:8080/api/graphql` when unset; empty without Spexify); also the application switcher |
| `SPEXREGISTER_WEB_URL`, `REVIVAL_WEB_URL`, `SPEXFLIX_WEB_URL`, `SPEXGRAM_WEB_URL` | The other applications, for the application switcher |
| `MEDIA_DIR`                       | The host's folder for the archive's files and previews (default `./data/archive`); see *Media on another disk* |
| `API_IMPORT_SAMPLE_DATA`          | `true` on staging only: replaces all data at every start                     |
| `API_SAMPLE_DATA_SIZE`            | `small` or `large`                                                           |
| `SUPPORT_EMAIL`, `FEEDBACK_EMAIL` | Shown on the Support and About pages                                         |
| `UMAMI_WEBSITE_ID`                | Umami website for `WEB_HOST`; without it the web sends no statistics. Share link pages are never tracked |

For visitor statistics, run `bin/configure-umami.sh` in `fgv-infra-deploy` (see *Umami* in its README). It adds a
website `ARCHIVE_NAME` for `ARCHIVE_WEB_HOST` and prints its ID; put that ID in `UMAMI_WEBSITE_ID`.

The editors are told about access requests by email; the settings in the web can name the recipients instead. Reading
the editors from Keycloak needs `realm-management`'s `view-users` and `view-clients` on `fgv-archive-service`.

## Storage

Everything lies under `MEDIA_DIR` (`data/archive/` by default), mounted into the API and the worker:

| Folder      | Content                                                | Back up |
|-------------|--------------------------------------------------------|---------|
| `files/`    | The uploaded files, by version and file id             | Yes, `bin/backup-files.sh` |
| `previews/` | First-page previews; the `FILE_BACKFILL` job remakes missing ones | No |
| `uploads/`  | Unfinished uploads, deleted after 24 hours             | No      |

### Media on another disk

`MEDIA_DIR` in `.env` moves the archive's files and previews to another disk or a network share, e.g. `MEDIA_DIR=/mnt/media/fgv/archive`.
Without it they lie in `data/archive/`. The database, imports and logs stay on the local disk;
databases don't belong on a network share.

```shell
sudo mkdir -p /mnt/media/fgv/archive
sudo chown -R 1000:1000 /mnt/media/fgv/archive
```

The containers write as UID 1000. An NFS server may refuse `chown` from root; set the owner on the server then.

Use a folder below the mount point, not the mount point itself. Docker doesn't create a missing `MEDIA_DIR`, so the
containers fail to start when the disk isn't mounted instead of writing to the local disk. Docker doesn't try again by
itself, so let it wait for the mount when the host starts, with `sudo systemctl edit docker`:

```ini
[Unit]
RequiresMountsFor=/mnt/media
```

To move an existing deployment: `docker compose down`, copy with `sudo rsync -aH data/archive/ <MEDIA_DIR>/`, set
`MEDIA_DIR`, and `docker compose up -d`. Delete the old folder when everything works.

## First start

The API creates its tables, copies the spex from Spexregister, and on staging (`API_IMPORT_SAMPLE_DATA=true`) replaces
all data with sample data built on Spexipedia's sample spex, which the worker then reads; see *Sample data* and *Test
credentials* in `fgv-archive-server`'s getting started guide for the users (`fgv-infra-deploy`'s) and the sample share
links.

## Memory

Every application shares the host, so the Java processes have memory limits and MySQL is kept small. The API's Java heap
is half of its memory limit and uses the serial garbage collector, which suits small heaps and gives memory back. An
`OutOfMemoryError` ends the process and Docker starts it again, so look for restarts (`docker compose ps`) and raise the
limit if they happen. MySQL runs without the Performance Schema and the binary log (backups use `mysqldump`), which
halves its memory.

| Variable | Default | Purpose |
|---|---|---|
| `API_MEMORY` | `768m` | The API's memory limit |
| `WORKER_MEMORY` | `1g` | The worker's memory limit; its heap is 60% of it, as PDFBox and Tika work inside the JVM |
| `MYSQL_BUFFER_POOL_SIZE` | `128M` | InnoDB's buffer pool; raise it when the database outgrows it |

## Backups

`bin/backup-db.sh` and `bin/backup-files.sh` back up to restic, which encrypts everything. Schedule both nightly in cron as
`fgv-infra-deploy`'s *Backups with restic* describes, which also covers the repository and its password. `BACKUP_KEEP_DAYS` sets how
many days of database backups to keep (default 14). To restore the latest dump:

```shell
restic dump --tag archive-db --path /archive-mysql.sql latest archive-mysql.sql | docker compose exec -T archive-mysql \
  sh -c 'MYSQL_PWD=$(cat /run/secrets/MYSQL_ROOT_PASSWORD) mysql -uroot "$MYSQL_DATABASE"'
```

## Production

- `.env` from `production.env.example`: `DEPLOY_ENV=production` (the API then refuses sample data),
  `API_IMPORT_SAMPLE_DATA=false`, and images pinned to release versions.
- No Cloudflare: `COMPOSE_FILE` leaves out `compose.tunnel.yaml` and needs no `secrets/cloudflared.env`. Production's
  own reverse proxy terminates TLS and forwards `WEB_HOST` to `archive-web:3000` and `API_HOST` to `archive-api:8080` (tus
  chunks of up to 50 MB on both).
- The reverse proxy's access logs must not keep share link tokens, on `WEB_HOST` or `API_HOST`: a token in
  `/share/<token>` or `/api/share/<token>/…` (and in a `Referer` naming such a page) opens what the link shares to
  whoever reads the log.
  Mask it (see *Share link tokens in access logs*). The web and the API never log tokens themselves.
- `bin/backup-db.sh` and `bin/backup-files.sh` in cron (see *Backups*).
- Existing material is moved in once with `fgv-archive-migration`.

## Share link tokens in access logs

Production's reverse proxy writes `WEB_HOST`'s and `API_HOST`'s requests to its access log. Replace the token with a placeholder there,
in the address and in the `Referer` (the share pages send none, but browsers before them might).

Caddy (2.8 or later):

```caddyfile
(masked_log) {
    log {
        output file /var/log/caddy/{args[0]}.log
        format filter {
            request>uri regexp "(/share/)[^/?]+" "${1}REDACTED"
            request>headers>Referer regexp "(/share/)[^/?]+" "${1}REDACTED"
        }
    }
}

archive.example.org {
    import masked_log archive
    request_body {
        max_size 60MB
    }
    reverse_proxy archive-web:3000
}

archive-api.example.org {
    import masked_log archive-api
    request_body {
        max_size 60MB
    }
    reverse_proxy archive-api:8080
}
```

nginx:

```nginx
map $request_uri $masked_uri {
    ~^(?<before>.*/share/)[^/?]+(?<after>.*)$  $before[token]$after;
    default                                    $request_uri;
}
map $http_referer $masked_referer {
    ~^(?<before>.*/share/)[^/?]+(?<after>.*)$  $before[token]$after;
    default                                    $http_referer;
}
log_format masked '$remote_addr - $remote_user [$time_local] "$request_method $masked_uri $server_protocol" '
                  '$status $body_bytes_sent "$masked_referer" "$http_user_agent"';

server {
    server_name archive.example.org;
    access_log /var/log/nginx/archive.log masked;
    location / {
        proxy_pass http://archive-web:3000;
        client_max_body_size 55m;
    }
}

server {
    server_name archive-api.example.org;
    access_log /var/log/nginx/archive-api.log masked;
    location / {
        proxy_pass http://archive-api:8080;
        client_max_body_size 55m;
    }
}
```

## Troubleshooting

| Symptom                                            | Cause                                                                      |
|----------------------------------------------------|----------------------------------------------------------------------------|
| Files have no preview and search finds no text     | `archive-worker` is down; see its log                                      |
| Editors get no email about access requests         | The mail relay refuses (see the API's log), or `fgv-archive-service` lacks `view-clients` and no recipients are set |
| Share links ask for a login (staging)              | Cloudflare Access covers `/share/*` and `/api/share/*`                     |
| Login fails with "Invalid parameter: redirect_uri" | `ARCHIVE_WEB_HOST` in `fgv-infra-deploy` doesn't match `WEB_HOST`         |

[1]: https://github.com/bloomper/spexregister-deploy
[2]: https://github.com/bloomper/fgv-infra-deploy
