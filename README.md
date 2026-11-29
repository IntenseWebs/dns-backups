# dns-backups

Backup copies of BIND (named) configuration and zone files, plus a small script that copies those files into place.

GitHub description was empty. The last commit message (25 July 2026) says the NS1 and NS2 copies were updated.

## What's here

- `dnsbackup.sh` — copies a set of `named.conf*` files, zone files, and related host files from `/etc/bind` into the current directory, with `ns1-` or `ns2-` prefixes depending on the machine's hostname.
- Named configuration files (`named.conf`, `named.conf.local`, `named.conf.options`, `named.conf.default-zones`) and zone-file backups, including separate `ns1-` and `ns2-` copies.

This repository is a backup of live name-server configuration. Review it before treating any file as current.

## License

The repository includes [GNU General Public License version 3](LICENSE) (`LICENSE` and `COPYING`).
