<!-- markdownlint-disable MD041 -->
## Initial Setup

### Configuration Files

All configuration lives under `/etc/seafile/`, mode `0500` owned by `seafile:seafile` (only the service user and root can read it):

- `seafile.env` - secrets, database connection, cache, hostname, feature toggles. Loaded as environment variables by every seafile systemd service.
- `seafile.conf` - `seaf-server`/file server tuning (upload limits, quotas, history retention, library trash expiry).
- `seahub_settings.py` - Seahub (Django) settings: email, self-registration, session policy, thumbnails, and more.
- `gunicorn.conf.py` - the gunicorn server running Seahub.

These are managed with `ucf`, so local edits survive package upgrades (a three-way merge, same as `dpkg`'s own conffile handling).

### Database Setup

Seafile needs three MySQL/MariaDB databases: `ccnet_db`, `seafile_db`, `seahub_db`. The server refuses to start until these and the connection details in `seafile.env` are configured.

Create a dedicated user, then either let the package create the databases for you, or create them yourself:

**Option A - grant `CREATE`, let the package set up the databases:**

```sql
CREATE USER 'seafile'@'127.0.0.1' IDENTIFIED BY 'choose-a-strong-password';
GRANT ALL PRIVILEGES ON `ccnet_db`.* TO 'seafile'@'127.0.0.1';
GRANT ALL PRIVILEGES ON `seafile_db`.* TO 'seafile'@'127.0.0.1';
GRANT ALL PRIVILEGES ON `seahub_db`.* TO 'seafile'@'127.0.0.1';
FLUSH PRIVILEGES;
```

A database-scoped `GRANT ALL PRIVILEGES` works even before the database exists - MySQL/MariaDB records it, and the grantee can then `CREATE DATABASE` that specific name. The first start of `seafile.service` creates the databases and loads the schema automatically.

**Option B - create the databases yourself** (if you'd rather not grant `CREATE` to the application user):

```sql
CREATE DATABASE ccnet_db CHARACTER SET utf8mb4;
CREATE DATABASE seafile_db CHARACTER SET utf8mb4;
CREATE DATABASE seahub_db CHARACTER SET utf8mb4;
CREATE USER 'seafile'@'127.0.0.1' IDENTIFIED BY 'choose-a-strong-password';
GRANT ALL PRIVILEGES ON ccnet_db.* TO 'seafile'@'127.0.0.1';
GRANT ALL PRIVILEGES ON seafile_db.* TO 'seafile'@'127.0.0.1';
GRANT ALL PRIVILEGES ON seahub_db.* TO 'seafile'@'127.0.0.1';
FLUSH PRIVILEGES;
```

Either way, set the connection details in `seafile.env`:

```bash
sudo -e /etc/seafile/seafile.env
```

```ini
SEAFILE_MYSQL_DB_HOST=127.0.0.1
SEAFILE_MYSQL_DB_PORT=3306
SEAFILE_MYSQL_DB_USER=seafile
SEAFILE_MYSQL_DB_PASSWORD=<the password you chose above>
```

The `SEAFILE_MYSQL_DB_CCNET_DB_NAME`/`SEAFILE_MYSQL_DB_SEAFILE_DB_NAME`/`SEAFILE_MYSQL_DB_SEAHUB_DB_NAME` variables only need changing if you used different database names than the defaults shown above.

### Generate Secrets

Two secrets must be set before Seahub will start, both 32+ byte random hex strings:

```bash
openssl rand -hex 32
```

- `JWT_PRIVATE_KEY` in `seafile.env` - signs the tokens exchanged between `seaf-server`, the file server, the notification server and Seahub. Changing it later invalidates all running sessions between components.
- `SECRET_KEY` in `seahub_settings.py` - Django's secret key.

### Start the Services

```bash
sudo systemctl restart seafile seafile-fileserver seafile-notification seahub
```

`seafile-migrate.service` runs automatically before `seafile`/`seahub` start - it creates the database schema on first start (or applies schema upgrades after a package upgrade) and is safe to re-run on every start; it's a no-op once the data is already at the installed version.

Create the first admin account once the services are up - see [Admin Tools](Admin-Tools#seahub-reset-admin).

## Basic Configuration

### Network Access (Reverse Proxy)

Every service binds to `127.0.0.1` only - a reverse proxy is required for clients to reach the server. The proxy only forwards HTTP: it needs no access to any file or directory of the `seafile` user, and its own user (e.g. `www-data`) needs no extra group membership.

Set the public address clients use in `seafile.env`, then restart the services - upload/download links and the notification websocket are generated from it:

```ini
SEAFILE_SERVER_PROTOCOL=https
SEAFILE_SERVER_HOSTNAME=seafile.example.com
NOTIFICATION_SERVER_URL=wss://seafile.example.com/notification
```

Route:

| Path | Backend | Notes |
|---|---|---|
| `/` | `127.0.0.1:8000` | Seahub (gunicorn) - needs the original `Host` and `X-Forwarded-Proto`, or logins fail with a CSRF error |
| `/seafhttp/` | `127.0.0.1:8082` | File server (upload/download) - strip the `/seafhttp` prefix |
| `/notification/` | `127.0.0.1:8083` | Notification server - strip the `/notification` prefix, needs WebSocket (`Upgrade`/`Connection` headers) proxying |

A complete nginx site (adjust domain and certificate paths):

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    listen [::]:80;
    server_name seafile.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name seafile.example.com;

    ssl_certificate     /etc/letsencrypt/live/seafile.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/seafile.example.com/privkey.pem;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_read_timeout 1200s;
    }

    # the trailing slashes strip the path prefix
    location /seafhttp/ {
        proxy_pass http://127.0.0.1:8082/;
        client_max_body_size 0;
        proxy_request_buffering off;
        proxy_read_timeout 36000s;
        proxy_send_timeout 36000s;
    }

    location /notification/ {
        proxy_pass http://127.0.0.1:8083/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
    }
}
```

The [official manual's nginx guide](https://manual.seafile.com/13.0/setup_binary/https_with_nginx/) additionally serves `/media` straight from the install directory. That block does not apply as-is: Seahub serves `/media` itself, and the files behind it are split between `/usr/lib/seahub/seahub/media` (everything shipped, including the collected assets) and `seahub-data` (uploaded avatars, custom branding), the latter readable by the `seafile` user only.

Optionally, let nginx serve the shipped part directly (all CSS/JS bundles, images, fonts) and fall back to Seahub for the uploaded part - add inside the `443` server block:

```nginx
    location /media/ {
        root /usr/lib/seahub/seahub;
        try_files $uri @seahub;
    }
    location @seahub {
        proxy_pass http://127.0.0.1:8000;
    }
```

### Service Management

| Unit | Purpose |
|---|---|
| `seafile.service` | `seaf-server` - the core storage/sync daemon |
| `seafile-fileserver.service` | Go file server (upload/download); only runs while `ENABLE_GO_FILESERVER=true` in `seafile.env` |
| `seafile-notification.service` | Real-time notification server; only runs while `ENABLE_NOTIFICATION_SERVER=true` |
| `seahub.service` | The web frontend |
| `seafevents.service` | Background tasks: async email, search indexing, statistics, library auto-expiry |
| `seafile-migrate.service` | Database schema init/upgrade one-shot; not meant to be managed directly |
| `seafile-fuse.service` | Optional read-only FUSE mount (`seafile-fuse` package only), disabled by default |

For a headless server, disable `seahub`:

```bash
sudo systemctl disable --now seahub
```

## Advanced Configuration

### Administrative Commands

See [Admin Tools](Admin-Tools) for `seaf-gc` (garbage collection), `seaf-fsck` (integrity check/repair), and `seahub-reset-admin` (create/reset an admin account).

### Directories

| Path | Contents | Set by |
|---|---|---|
| `/var/lib/seafile/seafile-data` | Library objects (the actual file content), `current_version` schema stamp | `SEAFILE_DATA_DIR` in `seafile.env` |
| `/var/lib/seafile/seahub-data` | Avatars, custom branding (logo, favicon, login background, template overrides) | `SEAHUB_DATA_DIR` in `seafile.env` |
| `/var/lib/seafile/ccnet` | `seaf-server` runtime state | fixed |
| `/var/cache/seafile` | Thumbnails - regenerated on demand, safe to delete at any time | fixed |
| `/usr/lib/seafile`, `/usr/lib/seahub` | Programs and the shipped web assets, read-only | fixed |

Back up the two `*-data` directories together with the three databases. To relocate one of them (e.g. to `/srv`), stop the services, move the directory, point the variable at the new location and allow the sandboxed units to write there:

```bash
sudo systemctl stop seafile seafile-fileserver seafile-notification seahub seafevents
sudo mv /var/lib/seafile/seahub-data /srv/seahub-data
sudo -e /etc/seafile/seafile.env   # SEAHUB_DATA_DIR=/srv/seahub-data
sudo systemctl edit seahub seafile-migrate
```

```ini
[Service]
ReadWritePaths=/srv/seahub-data
```

`SEAFILE_DATA_DIR` works the same way, with the drop-in on `seafile`, `seafile-fileserver` and `seafile-migrate`.

### Custom Branding

Logo, favicon and login background are uploaded in System Admin > Settings and stored in `seahub-data/custom/`. Templates can be overridden by copying them from `/usr/lib/seahub/seahub/seahub/templates/` to `seahub-data/custom/templates/` under the same relative path, e.g. `seahub-data/custom/templates/shibboleth/success.html`.

### Modifying Systemd Units

Don't edit the shipped unit files directly - use `systemctl edit <unit>` to add a drop-in override instead, so your changes survive package upgrades. Every unit's own comments document the sandboxing options and what each `StateDirectory`/`ConfigurationDirectory` entry is for.

## Next Steps

See [Upgrading](Upgrading) for what happens automatically on a package upgrade, and [Admin Tools](Admin-Tools) for day-to-day maintenance commands.

## Troubleshooting

### Login fails with "CSRF verification failed"

The reverse proxy doesn't pass the original `Host` header or `X-Forwarded-Proto` to Seahub - see the [nginx site](#network-access-reverse-proxy) above.

### Uploads or downloads fail, or links point to `localhost`

`SEAFILE_SERVER_PROTOCOL`/`SEAFILE_SERVER_HOSTNAME` in `seafile.env` don't match the public address, or the proxy forwards `/seafhttp` without stripping the prefix.

### Permission denied in the proxy's error log for files under `/var/lib/seafile`

The proxy is configured to read files directly (an `alias`/`root` pointing into `/var/lib/seafile`). Remove that block; proxying to Seahub is enough.

### Services refuse to start with "not configured yet"

`seafile-migrate` checks `SEAFILE_MYSQL_DB_PASSWORD`, `JWT_PRIVATE_KEY` and `SECRET_KEY` before doing anything. Check `journalctl -u seafile-migrate` for exactly which one is still missing.

### Access denied creating the database

If you used Option A above but the grant didn't take effect, double check you ran `FLUSH PRIVILEGES` and that the grant's host part (`'seafile'@'127.0.0.1'`) matches `SEAFILE_MYSQL_DB_HOST` exactly - a mismatch (e.g. `localhost` vs `127.0.0.1`) is treated as a different user by MySQL/MariaDB.
