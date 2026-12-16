<!-- markdownlint-disable MD041 -->
A few admin commands ship on `PATH`, alongside the systemd-managed services. All of them require running as root (or as the `seafile` system user directly) - they re-exec as `seafile` themselves if invoked as anyone else, so `sudo` is enough.

## seahub-reset-admin

Creates a new administrator account; it fails if the email is already in use. To change the password of an existing administrator, use [`seahub-reset-admin-password`](#seahub-reset-admin-password). Needs `seaf-server.service` running (it talks to `seaf-server` over its RPC socket).

Interactively:

```bash
sudo seahub-reset-admin
```

Non-interactively (e.g. for provisioning scripts):

```bash
sudo seahub-reset-admin --noinput --username=admin --email=admin@example.com --password='choose-a-strong-password'
```

There's no automatic first-run admin account - run this once after the services are up, whether it's your very first admin or an additional one later.

`--password=-` reads the password from stdin, which keeps it out of the process list.

## seahub-reset-admin-password

Changes the password of an existing administrator whose account is stored in Seafile's own database. Prompts for the new password, so it needs a terminal. Needs `seaf-server.service` running, like `seahub-reset-admin`.

```bash
sudo seahub-reset-admin-password admin@example.com
```

## seaf-gc

Garbage-collects orphaned blocks from the object store (deleted libraries, expired trash, etc.).

```bash
sudo systemctl stop seafile.target
sudo seaf-gc
sudo systemctl start seafile.target
```

`seaf-gc` refuses to run while `seaf-server.service`, `seaf-fileserver.service`, `seahub.service`, `seaf-fuse.service` or `seafdav.service` are active (stop `seaf-fuse` too if you use it) - it needs exclusive access to the object store. This is a limitation of the community edition itself, not something this packaging can work around, and there's no automatic schedule - run it by hand or set up your own cron job, on whatever cadence suits your library sizes and churn.

Common options: `--dry-run`/`-D` (report without deleting), `--rm-deleted`/`-r` (also remove libraries deleted by users), `--rm-fs`/`-R` (also remove unreferenced fs objects, not only blocks).

## seaf-fsck

Checks (and optionally repairs) object store integrity, per-library. Same running-stack restriction as `seaf-gc` above.

```bash
sudo systemctl stop seafile.target
sudo seaf-fsck              # check only
sudo seaf-fsck --repair     # check and repair
sudo systemctl start seafile.target
```

## seaf-dbctl

Manages the `ccnet`/`seafile`/`seahub` database schema - initial load, versioned upgrades, and the data's version stamp (`$SEAFILE_DATA_DIR/current_version`). Normally invoked automatically by `seafile-migrate.service` on every start; you shouldn't need to run it directly.

The one time you would: recovering from an interrupted upgrade (a crash or timeout mid-upgrade). The version stamp is updated after each individual schema step, not just once at the end, so simply running it again resumes from wherever it left off:

```bash
sudo seaf-dbctl upgrade
```

A schema step that fails with a real SQL error (anything other than a statement that was already applied) stops `seafile-migrate` before the stamp advances, and the services stay down, `seaf-fuse` included. `journalctl -u seafile-migrate` shows the failing statement. Fix the cause and restart `seafile.target` to retry the same step, then start `seaf-fuse` again if you use it. If the statement can't succeed as written, apply the change by hand and write that step's version into the stamp, the same way as for a [missing stamp](Upgrading#no-version-stamp).

If your data directory has no version stamp at all but already contains data (e.g. a restored backup that predates this packaging), `seaf-dbctl`/`seafile-migrate` refuse to guess - see [Upgrading](Upgrading#no-version-stamp) for how to resolve that.
