<!-- markdownlint-disable MD041 -->
Moving a server installed from upstream's tar.gz (the [binary install](https://manual.seafile.com/14.0/setup_binary/installation/)) to this package on the same host. The three databases stay where they are, the object store and `seahub-data` move to the package's locations, and the configuration moves to `/etc/seafile` in a different structure.

## Before You Start

- The package version must be the same as or newer than the installed one - `readlink /opt/seafile/seafile-server-latest` shows it (e.g. `seafile-server-12.0.14`). `seafile-migrate` upgrades older data on the first start.
- Paths below assume the manual's `/opt/seafile`; adjust to yours.
- Nothing is backed up automatically - back up the three databases and `/opt/seafile` first.

## Remove the Old Units

The manual's [autostart guide](https://manual.seafile.com/14.0/setup_binary/start_seafile_at_system_bootup/) creates `/etc/systemd/system/seafile.service` and `seahub.service`. A unit file in `/etc/systemd/system` takes precedence over the package's unit of the same name, so stop and remove them before installing:

```bash
sudo systemctl disable --now seahub seafile
sudo rm /etc/systemd/system/seahub.service /etc/systemd/system/seafile.service
sudo systemctl daemon-reload
```

The same goes for any other unit you wrote for seafile (e.g. `seaf-fuse.service`). Cron jobs calling the old `seaf-gc.sh` need replacing too, see [`seaf-gc`](Admin-Tools#seaf-gc).

## Install and Configure

Install the packages as in [Installation](Installation). An existing `seafile` user is kept as is: same UID, so file ownership carries over, but also its old home and login shell (see [Clean Up](#clean-up)).

Configure as in [Configuration](Configuration), with the values from the old install instead of new ones:

| Old install | Package |
|---|---|
| `conf/.env`: `JWT_PRIVATE_KEY`, `SEAFILE_SERVER_PROTOCOL`, `SEAFILE_SERVER_HOSTNAME` | Same variables in `seafile.env` |
| `[database]` in `conf/seafile.conf`: host, port, user, password, database name | `SEAFILE_MYSQL_DB_*` in `seafile.env`, including database names other than the defaults (e.g. `ccnet-db`) |
| `[Database]` in `conf/ccnet.conf`, `DATABASES` in `seahub_settings.py`, `[DATABASE]` in `seafevents.conf` | Not needed, every component reads `seafile.env` |
| `SECRET_KEY` in `conf/seahub_settings.py` | Same in `seahub_settings.py`; keeps sessions and tokens valid |
| `TIME_ZONE` in `conf/.env` | `TIME_ZONE` in `seahub_settings.py`; Seahub doesn't read it from the environment, so the old value never applied |
| `CACHES` in `conf/seahub_settings.py` | `CACHE_PROVIDER` with `REDIS_*` or `MEMCACHED_*` in `seafile.env`. Without `CACHES` the old Seahub used a file-based cache, so a memcached on the host wasn't necessarily in use |
| No `use_go_fileserver = true` in `conf/seafile.conf` (the C file server) | `ENABLE_GO_FILESERVER=true` in `seafile.env` runs the Go file server, which ignores `max_download_dir_size`; `false` keeps the C one |
| `enabled = true` in `conf/seafdav.conf` or `ENABLE_SEAFDAV=true` in `conf/.env` | `ENABLE_SEAFDAV=true` in `seafile.env` |

Carry over any other option you had added to `seafile.conf`/`seahub_settings.py`/`seafevents.conf` (e.g. the `[SEAHUB EMAIL]` and `[STATISTICS]` sections) into the package's files; don't replace them wholesale, they are structured differently (`seafile.conf`'s `[database]` block in particular must stay).

## Move the Data

`seahub-data/thumbnail` is a cache; thumbnails now regenerate into `/var/cache/seafile`. The data from a tar.gz install has no version stamp, write the old version into it (see [No Version Stamp](Upgrading#no-version-stamp)):

```bash
sudo install -d -o seafile -g seafile -m 0750 /var/lib/seafile
sudo mv /opt/seafile/seafile-data /opt/seafile/seahub-data /var/lib/seafile/
sudo rm -rf /var/lib/seafile/seahub-data/thumbnail
sudo chown -R seafile:seafile /var/lib/seafile/seafile-data /var/lib/seafile/seahub-data
sudo chmod -R u+rwX,g+rX,o-rwx /var/lib/seafile/seafile-data /var/lib/seafile/seahub-data
sudo -u seafile sh -c 'echo "12.0.14" > /var/lib/seafile/seafile-data/current_version'
```

To keep the data on another mount, point `SEAFILE_DATA_DIR`/`SEAHUB_DATA_DIR` at it or leave a symlink; both need the drop-ins described in [Directories](Configuration#directories).

## Start

```bash
sudo systemctl enable --now seafile.target
```

`seafile-migrate` reads the stamp and runs the schema upgrades from that version on, exactly as on a package upgrade.

Replace the old reverse proxy configuration with the package's, see [Network Access](Configuration#network-access-reverse-proxy). A `location /media` with `root /opt/seafile/seafile-server-latest/seahub` from the manual's nginx guide serves the old tree's assets and has to go.

## Clean Up

Once everything works, remove the old tree and point the `seafile` user at the package's home without a login shell:

```bash
sudo rm -rf /opt/seafile
sudo usermod -d /var/lib/seafile -s /usr/sbin/nologin seafile
```

## Verify

- Accounts and libraries are listed as before, files download with their original content.
- Avatars and a custom logo show up (served from `seahub-data`).
- Thumbnails appear again on first view.
