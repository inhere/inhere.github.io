---
title: "eget 1.17: a browser console, monorepo tags and manager-wide updates"
date: 2026-12-10T21:00:00
taxonomies:
  tags: [eget, cli, download, github, tools, web]
slug: eget-1-17-new-usage
extra:
  social_media_card: "img/blog/eget-1-17-poster.png"
---

`eget` is a downloader and installer for release assets: **it reads the binaries and installers that projects already publish on GitHub, GitLab, Gitea/Forgejo, SourceForge, any download URL or a local file**, picks the asset that matches the current OS and architecture, downloads it, verifies it, then unpacks an archive or hands the file to an installer: command line tools land in the target directory, Windows installers run when asked, macOS `.app` bundles go to the applications folder, and no central index is involved.

The six months since v1.8.x added a few capabilities around one question: releases keep getting faster, so how should the install and update step keep up?

- **Web console**: `eget web` starts a local HTTP service for browsing packages, checking for updates, installing, updating and uninstalling, managing cache and SDKs, and serving the cache mirror protocol.
- **System package managers included**: packages installed by npm, pnpm, uv, pipx, cargo, bun or scoop can join `list` and `update`, so you stop switching tools to keep a machine current.
- **Monorepo tag rules**: `--tag "PRE:tool-v"` matches release tags by prefix, suffix or regex, and `tag_policy = "pattern"` makes `update` resolve the newest match every time.
- **Works on restricted networks**: proxy exclude rules, loopback and private addresses always going direct, reusing or disabling the local `gh`/`git` login, and a LAN mirror.

![eget 1.17: console, external package managers and a LAN mirror](/img/blog/eget-1-17-poster.png)

<!-- more -->

eget is a single binary under the MIT license, for Windows, Linux and macOS (amd64 / arm64 / 386).

- Repository: [github.com/inherelab/eget](https://github.com/inherelab/eget)
- Releases: [v1.17.2](https://github.com/inherelab/eget/releases)
- Documentation: [README.md](https://github.com/inherelab/eget/blob/master/README.md)

## Install

```bash
# Linux / macOS
curl -fsSL https://raw.githubusercontent.com/inherelab/eget/master/.github/install.sh | sh
```

```powershell
# Windows
iwr https://raw.githubusercontent.com/inherelab/eget/master/.github/install.ps1 -UseB | iex
```

```bash
# With a Go toolchain
go install github.com/inherelab/eget/cmd/eget@latest
```

## Quick start

```bash
eget config init                 # writes ~/.config/eget/eget.toml
eget install junegunn/fzf        # install one GitHub release
eget list --outdated             # see which packages have new versions
eget update --all                # update all of them
```

## Demo: one command to start the console

```bash
$ eget serve -p 0 --no-auth --no-cache-index --cache-root pkg
Serving eget web console on http://127.0.0.1:65258
 - config: ~/.config/eget/eget.toml (found)
 - cache dir: ~/.cache/eget (mirror scope: pkg)
 - cache mirror: /manifest.json, /download/*, /files/*
 - auth: disabled (loopback only)
 - mode: read-write
```

`serve` is an alias of `eget web` and runs the same command. `-p 0` asks the OS for a free port, and the real address shows up in the startup output.

## Running it from the browser

The command line is fine for one request after another, but questions like "should this batch of outdated packages go out together, and what is actually using cache space" are easier to answer in a table. `eget web` is built for those:

- The package list, outdated checks, single and batch updates, uninstall with a purge option.
- Paged browsing of cache files, plus views for SDKs and external managers.
- Editing `eget.toml` in the page, keeping the existing comments and any untouched content when saving.
- Installs, updates and uninstalls go through a task queue with progress and logs at the bottom of the page, and they survive navigating away.

It listens on `127.0.0.1:8787` by default, generates a token on startup and prints it to stderr (naming its source but never the value). Serving other machines on the LAN needs an explicit address and token:

```bash
eget web --host 0.0.0.0 --token "$EGET_WEB_TOKEN" --allow-host 192.168.1.10
```

- A non-loopback listen without an explicit token refuses to start.
- Write endpoints on a non-loopback listen need `--allow-mutations` as well, otherwise the console stays read-only.
- The Host header accepts localhost, loopback addresses and the current listen value; remote access has to be listed in `--allow-host` (or `[web].allow_host`).
- `--no-auth` only works on loopback.

All of that can live in the config file, after which `eget web` alone is enough:

```toml
[web]
host = "0.0.0.0"
token = "<token>"
allow_host = ["*"]
```

## One product out of a monorepo

When one repository holds several products and each publishes under its own tag prefix, `latest` often points at the wrong product. `--tag` can treat the tag as a pattern:

```bash
eget install --tag "PRE:cua-driver-rs-v" trycua/cua
eget install --tag "REG:^tool-[0-9]" acme/mono
```

A plain value is an anchored prefix match, not a substring match. `SUF:` matches the end of the tag and `REG:` takes a Go regular expression. After the install, `tag_policy` decides how `update` follows it:

```toml
[packages.cua-driver]
repo = "trycua/cua"
tag = "PRE:cua-driver-rs-v"
tag_policy = "pattern"    # latest | tag | pattern
```

- `latest` follows the newest release of the repository as a whole.
- `tag` pins that exact tag.
- `pattern` re-resolves the newest tag matching the pattern on every update.

`--track-tag` records the tag this install picked, and later updates follow it. For the other case, a static URL package with no tag to compare, `ignore_update = true` keeps it out of outdated checks until you run `eget update <name>` for it explicitly.

## Alongside system package managers

A machine rarely holds only tools installed by eget. There is usually an npm, cargo or scoop set as well. Those packages stay out of `eget list` and `eget update` by default, and one flag brings them in:

```bash
eget list --with-ext npm                 # eget packages + npm packages
eget list --outdated --with-ext npm,uv   # outdated check across both
eget update --all --with-ext npm         # update everything together
eget update --ext npm                    # only the npm ones
eget update npm:agent-browser            # update a single external package
eget ext list                            # manager availability and package counts
eget ext upgrade uv                      # hand a whole upgrade back to the manager
```

External packages are not written into eget's install records. Every check asks the manager itself, so there is no stale snapshot. To include every configured manager by default:

```toml
[global]
ext_package_mode = "on"
```

## A LAN mirror and restricted networks

Packages one machine has downloaded can be reused by the others. `eget web` also speaks the cache mirror protocol: `/manifest.json` is the machine readable index, `/download/path-md5:<key>` and `/files/<path>` serve the files themselves.

```bash
# the machine serving the mirror
eget web --host 0.0.0.0 --token "$EGET_MIRROR_TOKEN" --cache-root pkg
```

```toml
# the machines using it
[cache_mirror]
enable = true
url = "http://<mirror-host>:8787"
timeout = 5
fallback = true
```

With it on, `install`, `download` and `sdk install` try the LAN cache first and fall back to the origin. The mirror only speeds up downloads; anything with a configured checksum is still verified.

Machines behind a walled network get two more things:

- Proxy exclude rules: `[http_proxy].exclude` matches hosts, domain suffixes and CIDR ranges, and host lists in `NO_PROXY` merge into the same rules. Loopback, private and link-local addresses always go direct, so local servers and LAN services need no extra rule.
- GitHub API authentication: eget reuses a login already stored by `gh auth token` or `git credential`, which avoids the unauthenticated limit of 60 requests per hour. When GitHub rejects that token with a 401, eget retries the request anonymously and warns once, so commands that work without a login keep working.

To skip the local login entirely:

```bash
export EGET_DISABLE_EXTERNAL_TOKEN=1
```

```toml
[global]
disable_external_token = true
```

## Details around the install step

- **Read-only archives still update**: some projects ship executables as `r-xr-xr-x`, and the next update used to fail with `permission denied`. Installed executables now carry the owner write bit, and files installed as read-only by older versions get the bit added before the rewrite.
- **macOS app bundles**: a `.app` lands in the GUI directory (macOS defaults to `~/Applications`) instead of `~/.local/bin`.
- **Windows installers**: `--gui` treats the selected `.exe` or `.msi` as an installer, and a file name containing `portable` switches to the portable mode. The console only downloads and unpacks by default and does not start installers; a request with `silent` runs an MSI unattended with `msiexec /qn /norestart`, and EXE installers need their silent flags in the package's `install_args`.
- **File filters**: `--file` takes comma separated names, globs and Go regexes (`REG:`), and `^` marks an exclusion. For example `--file '*.exe,^*x86*,^*.sig'` keeps executables other than x86 and drops signature files.
- **One directory less**: when an archive wraps everything in an extra directory of the same name, `--extract-all` removes it instead of making you write `--strip-components 1`.
- **Config that moves**: `eget config export` and `import` carry `[packages.*]`, `[pkg_templates.*]`, `[sdk.*]` and `[ext.*]` to a new machine, while machine specific paths under `[global]` stay behind by default.

## What it is and what it is not

eget covers the part where a file has already been published and needs to reach this machine and be installed: sources can be mixed, the rules can live in your project, and updates can run in batches. It does not resolve dependencies, register system services or run complex post-install scripts; that work belongs to a system package manager.

## How it compares

- **scoop / Homebrew**: mature ecosystems with maintained formulas and complete dependency and upgrade handling, which makes them a good primary package manager. eget goes the other way: no central index to maintain, and a repository name or download URL is the entry point, so a release published an hour ago, a file on an internal share and a project that only ships a zip all work right away.
- **pkgx / binstall / cargo-binstall**: all of them install binaries from releases, and the difference is coverage. eget also handles GitLab, Gitea/Forgejo, SourceForge and direct URLs, and `[pkg_templates.*]` turns an internal naming convention into one rule that covers a whole batch of packages.
- **Package manager plugins**: the rules for a set of tools usually end up spread across formulas, buckets and manifests. eget keeps those rules in its own config file, which travels with the project repository.
