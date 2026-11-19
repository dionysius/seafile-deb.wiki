<!-- markdownlint-disable MD041 -->
This guide covers installing Seafile using the Debian packages from [apt.crunchy.run](https://apt.crunchy.run/seafile/).

## Prerequisites

- A Debian-based system (Debian stable/testing, or Ubuntu LTS)
- Root or sudo access
- A MySQL/MariaDB server, reachable from this host (local or remote) - see [Configuration](Configuration#database-setup)

## Installation

```bash
sudo apt install curl
curl -fsSL https://apt.crunchy.run/seafile/install.sh | sudo bash -
sudo apt install seafile-server
```

This installs:

- `seafile-server` - the compiled daemons (`seaf-server`, the Go file server and notification server) and the Seahub web frontend, with its background tasks and WebDAV support
- `seafile-server-data` - the architecture-independent Seahub application (pulled in automatically as a dependency)

Optionally, for the read-only FUSE filesystem presenting libraries as regular files:

```bash
sudo apt install seafile-fuse
```

Optionally, the thumbnail server, which adds thumbnails for more file types (set up in [Configuration](Configuration#thumbnail-server)).

On Ubuntu, add the [xtradeb PPA](https://launchpad.net/~xtradeb/+archive/ubuntu/apps) first: it provides `chromium-headless-shell`, which Ubuntu itself only ships as a snap. The PPA carries many more packages, including libraries that would replace Ubuntu's, so pin it to Chromium only. The Chromium record must come first, apt applies the first matching one:

```bash
sudo tee /etc/apt/preferences.d/xtradeb-chromium <<'EOF'
Package: chromium*
Pin: release o=LP-PPA-xtradeb-apps
Pin-Priority: 500

Package: *
Pin: release o=LP-PPA-xtradeb-apps
Pin-Priority: -1
EOF
sudo apt install software-properties-common
sudo add-apt-repository -y ppa:xtradeb/apps
```

```bash
sudo apt install seafile-thumbnail-server
```

> [!NOTE]
> Chromium, currently only used for sdoc thumbnails, recommends packages meant for desktop systems: printing, notification and power services such as avahi-daemon and CUPS helpers. To leave out only Chromium's recommended packages, install it on its own first:
>
> ```bash
> sudo apt install --no-install-recommends chromium-headless-shell
> sudo apt install seafile-thumbnail-server
> sudo apt-mark auto chromium-headless-shell
> ```

## Alternative: Pre-built Packages

Download packages directly from the [releases section](https://github.com/dionysius/seafile-deb/releases) and verify signatures with the [signing key](https://github.com/dionysius/seafile-deb/blob/main/signing-key.pub):

```bash
sudo dpkg -i seafile-server_*.deb seafile-server-data_*.deb
sudo apt install -f  # install any missing dependencies
```

## Post-Installation

The server is installed disabled and nothing starts after a fresh install - it needs a database and secrets configured first, then you enable it.

**Next step:** see [Configuration](Configuration) to set up the database, secrets and reverse proxy, then start the services.
