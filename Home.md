<!-- markdownlint-disable MD041 -->
Welcome to the **seafile-deb** wiki!

This wiki covers installing and configuring [Seafile Community Edition](https://www.seafile.com) from native Debian packages, without Docker. The [seafile-deb project](https://github.com/dionysius/seafile-deb) builds the server from source and integrates it with systemd — no bundled supervisor, no docker.

The guides here are focused on topics specific to these packages. For everything else, see the [official Seafile manual](https://manual.seafile.com/14.0/). Docker-specific instructions from the official documentation don't apply to this native install — use the guides here for package-specific setup instead.

## Getting Started

- [Installation](Installation) - Installing the packages
- [Configuration](Configuration) - Database setup, secrets, reverse proxy, starting the services
- [Admin Tools](Admin-Tools) - `seaf-gc`, `seaf-fsck`, `seahub-reset-admin`, `seahub-reset-admin-password`, `seaf-dbctl`
- [Upgrading](Upgrading) - What happens automatically, downgrades, troubleshooting a missing version stamp
- [Migrating from Docker](Migrating-from-Docker) - Moving an existing docker deployment to the package
- [Migrating from a Manual Install](Migrating-from-a-Manual-Install) - Moving an existing tar.gz install to the package

## Resources

- [Official Seafile Manual](https://manual.seafile.com/14.0/) - Feature and configuration reference
- [APT Repository](https://apt.crunchy.run/seafile/) - Package downloads and repository information
- [GitHub Repository](https://github.com/dionysius/seafile-deb) - Source code and releases

## Issues

As this package provides an alternative installation method, there may be differences from the official Docker images.

> [!IMPORTANT]
> Please verify any problems are also reproducible with the official Docker deployment before reporting upstream.

- [Seafile Forum](https://forum.seafile.com/) - For issues with Seafile itself
- [Issues](https://github.com/dionysius/seafile-deb/issues) and [Discussions](https://github.com/dionysius/seafile-deb/discussions) - For issues with or related to these packages
