# aq — release artifacts

Public download host for **`aq`**, the [Aquanode](https://aquanode.io) control CLI.

`aq` is a laptop CLI for renting and managing GPU boxes: rent a box, get an SSH
alias, snapshot it, tear it down. There is no on-box service to supervise — it's
a single static binary.

> This repository contains **release artifacts only**. The source lives in
> `Aquanodeio/aq`, which is private.

## Install

```sh
curl -fsSL https://github.com/Aquanodeio/aq-releases/releases/latest/download/install.sh | sh
```

The installer detects your OS/arch, downloads the matching tarball plus
`checksums.txt`, **verifies the SHA-256 before installing**, and refuses to
install anything it cannot verify. It installs to `/usr/local/bin`, falling back
to `~/.local/bin` when that isn't writable.

Then:

```sh
aq version   # confirm the install
aq login     # pair the CLI to your Aquanode account
```

### Prefer to read the script first?

Sensible — it's piped into your shell. Download and inspect it before running:

```sh
curl -fsSL -O https://github.com/Aquanodeio/aq-releases/releases/latest/download/install.sh
less install.sh
sh install.sh
```

### Manual install

Grab the tarball for your platform from the [latest release](https://github.com/Aquanodeio/aq-releases/releases/latest),
verify it, and put the binary on your `PATH`:

```sh
tar -xzf aq_Darwin_arm64.tar.gz
sudo install -m 0755 aq /usr/local/bin/aq
```

### Installer options

| Variable | Purpose |
|---|---|
| `AQ_VERSION` | Pin a release tag (e.g. `v0.1.0`); default is the latest published release |
| `AQ_BIN_DIR` | Install directory (default `/usr/local/bin`, then `~/.local/bin`) |
| `AQ_RELEASES_REPO` | Repo hosting the artifacts (default `Aquanodeio/aq-releases`) |

## Supported platforms

| OS | Architectures |
|---|---|
| macOS | Apple Silicon (`arm64`), Intel (`amd64`) |
| Linux | `x86_64`, `arm64` |

## Verifying a download

Every release ships a `checksums.txt`. The installer checks it automatically; to
verify by hand:

```sh
shasum -a 256 -c checksums.txt --ignore-missing
```

## Reporting a security issue

Please **do not** open a public issue for a security vulnerability. Email
**hi@aquanode.io** and give us a chance to ship a fix before disclosure.

## Support

- Docs: <https://aquanode.io/docs>
- Console: <https://console.aquanode.io>
- Email: **hi@aquanode.io**

## License

`aq` is distributed under the **Apache License 2.0**.
