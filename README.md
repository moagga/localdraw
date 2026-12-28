# localdraw

[Excaliself](https://github.com/maciekzygmunt/excaliself) (self-hosted Excalidraw) on your machine, served at `https://draw.local` through Caddy, with drawings stored in Postgres.

```
browser -> Caddy (:443) -> excaliself (:3000) -> Postgres (:5432)
```

Only Caddy publishes ports, and only on `127.0.0.1`.

## Layout

```
localdraw/
├── docker-compose.yml
├── Caddyfile
├── env.example
├── .env           # your secrets, do not commit
└── data/          # Postgres files (data/excaliself)
```

## First-time setup

Needs Docker with Compose v2, and ports 80 and 443 free.

### 1. Create `.env`

Run this once, from `localdraw/`. It overwrites any existing `.env`.

```bash
cat > .env <<EOF
POSTGRES_PASSWORD=$(openssl rand -hex 24)
BETTER_AUTH_SECRET=$(openssl rand -base64 32)
EXCALISELF_VERSION=latest
EOF
```

Keep the password hex, because it goes into a connection URL. Postgres sets it only when the database is first created, so editing `.env` later does not change it.

### 2. Add the hosts entry

macOS/Linux (skip if it is already there):

```bash
echo "127.0.0.1 draw.local" | sudo tee -a /etc/hosts
```

Windows: add `127.0.0.1 draw.local` to `C:\Windows\System32\drivers\etc\hosts` as administrator.

### 3. Start

```bash
docker compose up -d
docker compose ps
```

### 4. Trust Caddy's local certificate

```bash
docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt ./caddy-root.crt
```

macOS:

```bash
sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain caddy-root.crt
```

Restart the browser. Chrome and Firefox on Linux, and Firefox elsewhere, may need the certificate imported in their own settings.

### 5. Create the admin account

Open `https://draw.local`. The first visitor becomes the admin, so do this right away.

## Daily use

| Task | Command |
| --- | --- |
| Start | `docker compose up -d` |
| Stop | `docker compose down` |
| Status | `docker compose ps` |
| App logs | `docker compose logs -f excaliself` |
| Proxy logs | `docker compose logs -f caddy` |

## Backup and restore

Back up:

```bash
docker compose exec -T db pg_dump -U excaliself -Fc excaliself > excaliself-$(date +%F).dump
```

Restore (replaces current database contents):

```bash
docker compose stop excaliself
docker compose exec -T db pg_restore -U excaliself -d excaliself --clean --if-exists < excaliself-YYYY-MM-DD.dump
docker compose start excaliself
```

Keep a copy of `.env` with your backups. Don't copy `data/` while Postgres is running.

## Update

Back up first, then:

```bash
docker compose pull
docker compose up -d
```

The app applies database migrations on startup. To control when you upgrade, set `EXCALISELF_VERSION` in `.env` to a release number instead of `latest`.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Compose says "set in .env" | `.env` is missing or a value is empty |
| Port 80 or 443 already in use | Stop the other web server or proxy |
| Certificate warning | Redo step 4 and restart the browser |
| Sign-in fails | Use exactly `https://draw.local`, which must match `BASE_URL` |
| Password authentication failed | `.env` password differs from the one the database was created with |
| `draw.local` is slow to resolve | `.local` is also used by mDNS; `draw.test` avoids it (change the hosts entry, `Caddyfile` and `BASE_URL`) |

## Notes

- `docker compose down -v` deletes Caddy's certificate authority, so you would need to trust it again. It does not delete `data/`.
- If you ran the earlier ExcaliDash setup here, start with `docker compose up -d --remove-orphans`. Its files in `data/pgdata` are left untouched.
