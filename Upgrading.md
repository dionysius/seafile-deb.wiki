<!-- markdownlint-disable MD041 -->
```bash
sudo apt update && sudo apt upgrade seafile-server seafile-server-data
```

Schema migration happens automatically: `seafile-migrate.service` runs before the `seafile.target` units start, and applies whatever schema changes are needed for the new version - nothing to run by hand. **Databases are not backed up automatically before an upgrade** - back up `ccnet_db`/`seafile_db`/`seahub_db` and the object store yourself first if you want a rollback path.

## From 13.0.25-1~alpha11 or Earlier

`seafile.service` is now `seafile-server.service`, and the server units are bundled in `seafile.target`. The upgrade carries the enabled and running state over by itself. A drop-in made with `systemctl edit seafile` (e.g. `ReadWritePaths` for a relocated data directory) does not follow - move it to the new name:

```bash
sudo mv /etc/systemd/system/seafile.service.d /etc/systemd/system/seafile-server.service.d
sudo systemctl daemon-reload
sudo systemctl restart seafile.target
```

## Downgrades

Downgrading the *package* itself is fine (`apt install seafile-server=<older-version>`). What's refused is running an older package's migration against data that's already ahead of it - if you downgrade the package but keep the same data directory, the services will refuse to start until you either reinstall the newer package version or restore a backup that actually matches the older one.

## No Version Stamp

The data directory's schema version is tracked in a stamp file (`$SEAFILE_DATA_DIR/current_version`, alongside the object store). If `seafile-migrate` finds existing data (populated databases) but no stamp file at all, it refuses to guess which schema version it's actually at, rather than risk running the wrong migration:

```
existing $SEAFILE_DATA_DIR data has no version stamp
```

The stamp is the same file the official docker deployment maintains, so data taken from docker carries it already (see [Migrating from Docker](Migrating-from-Docker)). Data from a manual tarball install has none. If you know exactly which Seafile version that data was last run against, write it into the stamp file yourself and retry:

```bash
sudo -u seafile sh -c 'echo "12.0.15" > /var/lib/seafile/seafile-data/current_version'
sudo systemctl restart seafile.target
```

Get the version wrong here and the schema upgrade will be applied incorrectly - if you're not certain, treat this as a fresh restore instead (start from a known-good backup with its own correct stamp).
