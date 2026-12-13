# [Serviceman](https://github.com/bnnanet/serviceman-sh)

Cross-platform service management made easy.

```sh
serviceman add --name 'api' -- node ./server.js
```

# Table of Contents

-   [Why?](#why)
-   [Install](#install)
    -   [Webi](#webi)
    -   [Manual](#manual)
-   [Usage](#usage)
    -   [Help](#help)
    -   [add](#add)
-   [Changes in v1\.0](#changes-in-v10)

# Why?

To have a daemon manager that Just Works™

(because it sucks to debug `launchctl`, `systemd`, and `openrc`)

# Install

## Webi

```sh
curl -sS https://webi.sh/serviceman | sh
source ~/.config/envman/PATH.env
```

## Manual

1. Clone
    ```sh
    mkdir -p ~/.local/opt/
    git clone https://github.com/bnnanet/serviceman-sh ~/.local/opt/serviceman
    ```
2. Add to `PATH`
    ```sh
    echo 'export PATH="$HOME/.local/opt/serviceman/bin:$PATH"' >> ~/.profile
    ```

# Usage

```sh
serviceman add --name 'foo' -- foo --bar ./baz/
```

## Help

```text
USAGE
    serviceman <subcommand> --help

EXAMPLES
    serviceman add --name 'foo' -- ./foo-app --bar
    serviceman list --all
    serviceman logs 'foo'

    serviceman disable 'foo'
    serviceman enable 'foo'
    serviceman start 'foo'
    serviceman stop 'foo'
    serviceman restart 'foo'

    serviceman help
    serviceman version

GLOBAL FLAGS
    --help can be used with any subcommand
    --daemon (Linux, BSD default)  act as system boot service (sudo)
    --agent (macOS default)  act as user login service
```

## add

```text
USAGE
    serviceman add [add-opts] -- <command> [command-opts]

FLAGS
    --no-cap-net-bind (Linux only)  do not set cap net bind for privileged ports
    --dryrun  output service file without modifying disk
    --force  install even if command or directory does not exist
    --daemon (Linux, BSD default)  sudo/doas, install system boot service
    --agent (macOS default)  no sudo, install user login service
    --  stop reading flags (to prevent conflict with command)

OPTIONS
    --name <name>  the service name, defaults to binary, or otherwise workdir name
    --desc <description>  a brief description of the service
    --group <groupname>  defaults to 'staff'
    --path <PATH>  defaults to current $PATH value (set to '' to disable)
    --rdns <reverse-domain> (macOS only)  set launchctl rdns name
    --title <title>  the service name, stylized
    --url <link-to-docs>  link to documentation or homepage
    --user <username>  defaults to 'aj'
    --workdir <dirpath>  where the command runs, defaults to current directory

EXAMPLES
    caddy:   serviceman add -- caddy run --envfile ./.env --config ./Caddyfile --adapter caddyfile
    node:    serviceman add --workdir . --name 'api' -- node ./server.js
    pg:      serviceman add --workdir ~/.local/share/postgres/var -- postgres -D ~/.local/share/postgres/var -p 5432
    python:  serviceman add --name 'thing' -- python3 ./thing.py
    shell:   serviceman add --name 'foo' -- ./foo.sh --bar ./baz
```

# Sudo / Permissions

`serviceman add --daemon` uses `sudo` (or `doas`) internally for two categories of operations:

**File placement** — uses `install`. Can be granted `NOPASSWD`:

```sudoers
# /etc/sudoers.d/serviceman
%wheel ALL=(ALL) NOPASSWD: /usr/bin/install
```

```doas
# /etc/doas.conf
permit nopass :wheel cmd /usr/bin/install
```

**Service control** — always requires sudo/doas (these modify kernel/init state):

```sudoers
# OpenRC (Alpine, Gentoo, Devuan)
%wheel ALL=(ALL) NOPASSWD: /sbin/rc-service
%wheel ALL=(ALL) NOPASSWD: /sbin/rc-update

# systemd (Debian, Ubuntu, Arch, Fedora, etc.)
%wheel ALL=(ALL) NOPASSWD: /usr/bin/systemctl
```

```doas
# OpenRC (Alpine, Gentoo, Devuan)
permit nopass :wheel cmd /sbin/rc-service
permit nopass :wheel cmd /sbin/rc-update

# systemd (Debian, Ubuntu, Arch, Fedora, etc.)
permit nopass :wheel cmd /usr/bin/systemctl
```

With these in place, `serviceman add` runs without a password prompt from end to end.

# Env Files

Each service can optionally read ENVs / secrets from a per-service file.
A missing file is never fatal — the unit just starts without it.

| Platform | Location | Format |
| --- | --- | --- |
| systemd (system) | `/etc/serviceman/<name>.env` | `KEY=value` lines, no shell (no `export`, no command substitution) |
| systemd (user) | `~/.config/serviceman/<name>.env` | same |
| OpenRC | `/etc/serviceman/<name>.env` | `export KEY='value'` lines (sourced by the init script as root) |

For **secrets** on systemd: the `EnvironmentFile` is read as root *before*
`User=` is applied, so a root-owned `0600` file works and the service user
never needs read access:

```sh
sudo install -m 0600 -o root -g root /dev/null /etc/serviceman/<name>.env
# then add KEY=value lines as root
```

On OpenRC the init script sources the file as root, so use the same
root-owned `0600` convention — but note that sourcing executes arbitrary
shell as root, so only trusted users may edit it.

# Changes in v1.0

-   add OpenRC (Alpine Linux) support
-   rewritten as a POSIX script
-   `--agent` is the default for macOS
-   `--daemon` (previously `--system`) is the default for Linux
    -   `sudo` is used internally to add and manage service files
-   `$PATH` is mirrored by default

In short, this common pattern:

```sh
sudo env PATH="$PATH" \
    serviceman add --path "$PATH" --system --name 'foo' \
    -- foo --bar ./baz/qux
```

Becomes much simpler:

```sh
serviceman add --name 'foo' -- foo --bar ./baz/qux
```

# Legal

[serviceman](https://github.com/bnnanet/serviceman) |
MPL-2.0 |
[Terms of Use](https://therootcompany.com/legal/#terms) |
[Privacy Policy](https://therootcompany.com/legal/#privacy)

Copyright 2019-2024 AJ ONeal.
