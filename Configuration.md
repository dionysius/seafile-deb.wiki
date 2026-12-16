<!-- markdownlint-disable MD041 -->
## Initial Setup

### Configuration Files

All configuration lives under `/etc/seafile/`, mode `0500` owned by `seafile:seafile` (only the service user and root can read it):

- `seafile.env` - secrets, database connection, cache, hostname, feature toggles. Loaded as environment variables by every seafile systemd service.
- `seafile.conf` - `seaf-server`/file server tuning (upload limits, quotas, history retention, library trash expiry).
- `seahub_settings.py` - Seahub (Django) settings: email, self-registration, session policy, thumbnails, and more.
- `gunicorn.conf.py` - the gunicorn server running Seahub.
- `seafevents.conf` - background tasks: email notifications, statistics, file history, library auto-expiry.
- `seafdav.conf` - the WebDAV address shown in the user profile; the WebDAV server itself is set up in `seafile.env`.
- `seafile_ai_config.yaml` - empty, only present so Seahub doesn't warn about it missing; Seafile AI isn't part of these packages.
- `thumbnail-server.env` - limits and worker counts of the thumbnail server (`seafile-thumbnail-server` package only), see [Thumbnail Server](#thumbnail-server).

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

A database-scoped `GRANT ALL PRIVILEGES` works even before the database exists - MySQL/MariaDB records it, and the grantee can then `CREATE DATABASE` that specific name. The first start of `seafile.target` creates the databases and loads the schema automatically.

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

### Cache Backend

The shipped `seafile.env` uses the local redis installed with the package (`redis-server` is a recommended dependency). For an external redis, install with `--no-install-recommends` and set `REDIS_HOST`/`REDIS_PORT`/`REDIS_PASSWORD`. `CACHE_PROVIDER=memcached` still works for Seahub only and loses the features that depend on redis; upstream: "We strongly recommend switching to Redis if you are currently using Memcached."

The cache holds nothing that needs to survive, so switching between the two is safe at any time: change `seafile.env`, then `systemctl restart seafile.target`.

### Generate Secrets

Two secrets must be set before Seahub will start, both 32+ byte random hex strings:

```bash
openssl rand -hex 32
```

- `JWT_PRIVATE_KEY` in `seafile.env` - signs the tokens exchanged between `seaf-server`, the file server, the notification server and Seahub. Changing it later invalidates all running sessions between components.
- `SECRET_KEY` in `seahub_settings.py` - Django's secret key.

### Start the Services

The server is installed disabled. Once the database and secrets are configured, enable it - this starts it now and at every boot:

```bash
sudo systemctl enable --now seafile.target
```

`seafile-migrate.service` runs automatically before the server starts - it creates the database schema on first start (or applies schema upgrades after a package upgrade) and is safe to re-run on every start; it's a no-op once the data is already at the installed version.

Create the first admin account once the services are up - see [Admin Tools](Admin-Tools#seahub-reset-admin).

## Basic Configuration

### Network Access (Reverse Proxy)

Every service binds to `127.0.0.1` only - a reverse proxy is required for clients to reach the server. Any proxy works; it only forwards HTTP and needs no access to any file or directory of the `seafile` user, and its own user (e.g. `www-data`) needs no extra group membership.

Set the public address clients use in `seafile.env`, then `systemctl restart seafile.target` - upload/download links and the notification websocket are generated from it:

```ini
SEAFILE_SERVER_PROTOCOL=https
SEAFILE_SERVER_HOSTNAME=seafile.example.com
NOTIFICATION_SERVER_URL=wss://seafile.example.com/notification
```

What the proxy has to do, independent of which one:

| Path | Backend | Requirements |
|---|---|---|
| `/` | `127.0.0.1:8000` | Seahub - pass the original `Host` and `X-Forwarded-Proto`, or logins fail with a CSRF error |
| `/seafhttp/` | `127.0.0.1:8082` | File server - strip the `/seafhttp` prefix, no request body size limit, long timeouts |
| `/notification`, `/notification/ping` | `127.0.0.1:8083` | Notification server - strip the `/notification` prefix (`/notification` → `/`, `/notification/ping` → `/ping`), WebSocket (`Upgrade`/`Connection`) proxying |
| `/seafdav/`, `/:dir_browser/` | `127.0.0.1:8080` | WebDAV, only with `ENABLE_SEAFDAV=true` - keep the path, no request body size limit, long timeouts; `/:dir_browser/` serves the assets of the directory listing in a browser |
| `/thumbnail/` | `127.0.0.1:8088` | Thumbnail server, only with the `seafile-thumbnail-server` package - keep the path; without it Seahub serves `/thumbnail/` itself, see [Thumbnail Server](#thumbnail-server) |

Pass `X-Forwarded-For` as well - Seahub's API rate limiting and the file server use it for the client address.

Tested configurations ship with the package in `/usr/share/doc/seafile-server/examples/` for nginx, Caddy and Apache ([debian/examples](https://github.com/dionysius/seafile-deb/tree/main/debian/examples) in the repository); the nginx one is also exercised by this package's CI. Install your proxy (`apt install nginx`, `caddy` or `apache2`), copy the example, and adjust the domain and certificate paths - each file's header says where it goes and which modules it needs.

If the proxy runs on the same host, you can order it after the seafile services: `systemctl edit seahub seaf-fileserver seaf-notification-server` and add `Before=nginx.service` (or your proxy's unit) under `[Unit]`.

The [official manual's nginx guide](https://manual.seafile.com/14.0/setup_binary/https_with_nginx/) additionally serves `/media` straight from the install directory. Here Seahub serves `/media` itself; the shipped files (everything under `/usr/lib/seahub/seahub/media`, including the collected assets) are world-readable, while uploaded avatars and custom branding in `seahub-data` are readable by the `seafile` user only. To let nginx serve the shipped part directly and fall back to Seahub for the rest, uncomment the `/media/` block at the end of the nginx example.

### Service Management

`seafile.target` is the server: start, stop and restart it as a whole. It is installed disabled and starts at boot once enabled (see [Start the Services](#start-the-services)).

```bash
sudo systemctl restart seafile.target
```

| Unit | Purpose |
|---|---|
| `seafile.target` | Bundles the units below up to `seafevents`, `seafdav` and `seaf-thumbnail-server` |
| `seaf-server.service` | `seaf-server` - the core storage/sync daemon |
| `seaf-fileserver.service` | Go file server (upload/download); only runs while `ENABLE_GO_FILESERVER=true` in `seafile.env` |
| `seaf-notification-server.service` | Real-time notification server; only runs while `ENABLE_NOTIFICATION_SERVER=true` |
| `seahub.service` | The web frontend |
| `seafevents.service` | Background tasks: async email, statistics, library auto-expiry |
| `seafile-migrate.service` | Database schema init/upgrade one-shot; not meant to be managed directly |
| `seafdav.service` | WebDAV server; only runs while `ENABLE_SEAFDAV=true`, which also shows the WebDAV password option in the user profile. Library names carry an id suffix |
| `seaf-thumbnail-server.service` | Thumbnail server (`seafile-thumbnail-server` package only) |
| `seaf-fuse.service` | Optional read-only FUSE mount (`seafile-fuse` package only), outside `seafile.target` and disabled by default |

The bundled units can still be managed individually: `seafile.target` only starts its members while they are enabled, so `systemctl disable <unit>` takes one out of it.

## Advanced Configuration

### Administrative Commands

See [Admin Tools](Admin-Tools) for `seaf-gc` (garbage collection), `seaf-fsck` (integrity check/repair), `seahub-reset-admin` (create an admin account), and `seahub-reset-admin-password` (change an admin's password).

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
sudo systemctl stop seafile.target
sudo mv /var/lib/seafile/seahub-data /srv/seahub-data
sudo -e /etc/seafile/seafile.env   # SEAHUB_DATA_DIR=/srv/seahub-data
sudo systemctl edit seahub seafile-migrate
```

```ini
[Service]
ReadWritePaths=/srv/seahub-data
```

`SEAFILE_DATA_DIR` works the same way, with the drop-in on `seaf-server`, `seaf-fileserver`, `seafile-migrate` and `seafdav`. A symlink left in place of the directory needs the same drop-ins, naming the symlink's target.

### FUSE Mountpoint

`seaf-fuse.service` mounts the libraries on `/var/lib/seafile/seafile-fuse`, inside the `0750` state directory, so only the `seafile` user reaches them, `allow_other` or not. To export the tree (Samba, NFS, other local users), mount it elsewhere with a drop-in (`sudo systemctl edit seaf-fuse`):

```ini
[Service]
Environment=SEAFILE_FUSE_OPTS="-o allow_other"
StateDirectory=
StateDirectory=seafile
ExecStart=
ExecStart=/usr/lib/seafile/bin/seaf-fuse -f -F %E/seafile -c %S/seafile/ccnet -d ${SEAFILE_DATA_DIR} -l - $SEAFILE_FUSE_OPTS /srv/seafile-fuse
ExecStopPost=
ExecStopPost=-/usr/bin/fusermount -uz /srv/seafile-fuse
```

Create the mountpoint with `sudo install -d -o seafile -g seafile /srv/seafile-fuse` and allow `allow_other` with `user_allow_other` in `/etc/fuse.conf`.

### Thumbnail Server

The optional `seafile-thumbnail-server` package (see [Installation](Installation)) adds thumbnails for more file types and takes over generating them for the web interface; the desktop and mobile clients keep getting theirs from Seahub. Both share the cache in `/var/cache/seafile`, so switching between them needs no cleanup.

Once the package is installed, it runs as part of `seafile.target`. Turn it on in Seahub and route `/thumbnail/` to it:

1. Set `ENABLE_THUMBNAIL_SERVER = True` in `/etc/seafile/seahub_settings.py` (commented in the shipped file). This makes the web interface request the thumbnail types only the thumbnail server can generate.
2. Route `/thumbnail/` to `127.0.0.1:8088` in the reverse proxy: uncomment the thumbnail server block in the shipped example and reload the proxy.
3. `sudo systemctl restart seafile.target`

The official manual's `ENABLE_VIDEO_THUMBNAIL = True` has no effect in 14.0, Seahub derives it from `ENABLE_THUMBNAIL_SERVER`. Limits (file sizes, memory) and worker counts are set in `/etc/seafile/thumbnail-server.env`.

Some thumbnails are screenshots of Seahub's preview pages, which load the file through the public file server address, so the server must be able to reach its own public hostname (`SEAFILE_SERVER_HOSTNAME`). If DNS or NAT doesn't allow that from inside your network, point the hostname at the reverse proxy in `/etc/hosts`.

Thumbnails that render text use the fonts installed on the system for any font a file doesn't embed. Text in a script that no installed font covers can't be rendered correctly, so install fonts for the scripts your users write in.

### Custom Branding

Logo, favicon and login background are uploaded in System Admin > Settings and stored in `seahub-data/custom/`. Templates can be overridden by copying them from `/usr/lib/seahub/seahub/seahub/templates/` to `seahub-data/custom/templates/` under the same relative path, e.g. `seahub-data/custom/templates/shibboleth/success.html`.

### Modifying Systemd Units

Don't edit the shipped unit files directly - use `systemctl edit <unit>` to add a drop-in override instead, so your changes survive package upgrades. Every unit's own comments document the sandboxing options and what each `StateDirectory`/`ConfigurationDirectory` entry is for.

## Next Steps

See [Upgrading](Upgrading) for what happens automatically on a package upgrade, and [Admin Tools](Admin-Tools) for day-to-day maintenance commands.

## Troubleshooting

### Login fails with "CSRF verification failed"

The reverse proxy doesn't pass the original `Host` header or `X-Forwarded-Proto` to Seahub - see the [nginx site](#network-access-reverse-proxy) above. If the proxy can't pass the original `Host`, list the public origin in `CSRF_TRUSTED_ORIGINS` in `seafile.env`.

### Uploads or downloads fail, or links point to `localhost`

`SEAFILE_SERVER_PROTOCOL`/`SEAFILE_SERVER_HOSTNAME` in `seafile.env` don't match the public address, or the proxy forwards `/seafhttp` without stripping the prefix.

### Permission denied in the proxy's error log for files under `/var/lib/seafile`

The proxy is configured to read files directly (an `alias`/`root` pointing into `/var/lib/seafile`). Remove that block; proxying to Seahub is enough.

### Services refuse to start with "not configured yet"

`seafile-migrate` checks `SEAFILE_MYSQL_DB_PASSWORD`, `JWT_PRIVATE_KEY` and `SECRET_KEY` before doing anything. Check `journalctl -u seafile-migrate` for exactly which one is still missing.

### Access denied creating the database

If you used Option A above but the grant didn't take effect, double check you ran `FLUSH PRIVILEGES` and that the grant's host part (`'seafile'@'127.0.0.1'`) matches `SEAFILE_MYSQL_DB_HOST` exactly - a mismatch (e.g. `localhost` vs `127.0.0.1`) is treated as a different user by MySQL/MariaDB.
