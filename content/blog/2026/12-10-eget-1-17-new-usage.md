---
title: eget 1.17 新用法：控制台、monorepo 和系统包管理器之外的工具
date: 2026-12-10T21:00:00
taxonomies:
  tags: [eget, cli, download, github, tools, web]
slug: eget-1-17-new-usage
extra:
  social_media_card: "img/blog/eget-1-17-poster.png"
---

`eget` 是 release asset 的下载与安装器：**直接读取 GitHub、GitLab、Gitea/Forgejo、SourceForge、任意下载 URL 或本地文件里已经发布的二进制和安装包**，挑一个匹配当前系统和架构的资产，下载、校验，再解压归档或运行安装器：命令行工具装进目标目录，Windows 安装器按需运行，macOS `.app` 放进应用目录，全程不经过中心仓库。

自 v1.8.x 起的半年里增强扩展了一些能力，都围绕同一个问题：工具发布得越来越快，安装和更新这一步该怎么跟上。

- **Web 控制台**：`eget web` 起一个本地 HTTP 服务，在浏览器里看包、检查过期、安装、更新、卸载，管缓存和 SDK，同时对外提供缓存镜像协议。
- **外部包管理器一起算**：npm、pnpm、uv、pipx、cargo、bun、scoop 装的包能参与 `list` 和 `update`，不用来回切工具。
- **monorepo 标签规则**：`--tag "PRE:tool-v"` 按前缀、后缀或正则挑 release 标签，`tag_policy = "pattern"` 让 `update` 每次重新解析最新匹配。
- **受限网络可用**：代理排除规则、回环与私网自动直连、复用本机 `gh`/`git` 登录或显式关掉、局域网镜像。

![eget 1.17：控制台、外部包管理器与局域网镜像](/img/blog/eget-1-17-poster.png)

<!-- more -->

`eget` 是单文件二进制，MIT 许可，支持 Windows、Linux、macOS（amd64 / arm64 / 386）。

- 项目主页：[https://github.com/inherelab/eget](https://github.com/inherelab/eget)
- 最新版本：[v1.17.2](https://github.com/inherelab/eget/releases)
- 中文文档：[README.zh-CN.md](https://github.com/inherelab/eget/blob/master/README.zh-CN.md)

## 快速安装

```bash
# Linux / macOS
curl -fsSL https://raw.githubusercontent.com/inherelab/eget/master/.github/install.sh | sh
```

```powershell
# Windows
iwr https://raw.githubusercontent.com/inherelab/eget/master/.github/install.ps1 -UseB | iex
```

```bash
# 有 Go 环境时
go install github.com/inherelab/eget/cmd/eget@latest
```

## 快速开始

```bash
eget config init                 # 生成 ~/.config/eget/eget.toml
eget install junegunn/fzf        # 装一个 GitHub release
eget list --outdated             # 看看哪些包有新版本
eget update --all                # 批量更新
```

## 演示：一条命令把控制台开起来

```bash
$ eget serve -p 0 --no-auth --no-cache-index --cache-root pkg
Serving eget web console on http://127.0.0.1:65258
 - config: ~/.config/eget/eget.toml (found)
 - cache dir: ~/.cache/eget (mirror scope: pkg)
 - cache mirror: /manifest.json, /download/*, /files/*
 - auth: disabled (loopback only)
 - mode: read-write
```

`serve` 是 `eget web` 的别名，两个名字跑的是同一条命令。`-p 0` 让系统分配空闲端口，实际地址在启动信息里。

## 场景一：在浏览器里运维

命令行适合连着敲，但“这批过期的包要不要一起更新、缓存里到底是什么占了空间”这类事，看表更省事。`eget web` 就是为这个准备的：

- 包列表、过期检查、单个/批量更新、卸载（带 purge 选项）。
- 缓存文件分页浏览，SDK 与外部管理器的视图。
- 直接在页面里编辑 `eget.toml`，保存时保留原有注释与未改动的内容。
- 安装、更新、卸载都走任务队列，进度和日志在页面底部，离开当前页也不会丢。

默认只监听 `127.0.0.1:8787`，启动时自动生成 token 并打印到 stderr（只提示来源，不回显明文）。要给局域网里别的机器用，必须显式指定监听地址和 token：

```bash
eget web --host 0.0.0.0 --token "$EGET_WEB_TOKEN" --allow-host 192.168.1.10
```

- 非 loopback 监听没有显式 token 会拒绝启动。
- 写入接口在非 loopback 上需要额外加 `--allow-mutations`，否则只读。
- Host 头默认只接受 localhost、回环地址和当前监听值，远程访问要把它加进 `--allow-host`（或 `[web].allow_host`）。
- `--no-auth` 只允许在 loopback 上使用。

这些都可以写进配置，之后 `eget web` 一个词就够：

```toml
[web]
host = "0.0.0.0"
token = "<token>"
allow_host = ["*"]
```

## 场景二：monorepo 里只取一个产品

一个仓库放多个产品、每个产品用自己的标签前缀发布时，`latest` 往往指不到目标产品。`--tag` 支持把标签当模式匹配：

```bash
eget install --tag "PRE:cua-driver-rs-v" trycua/cua
eget install --tag "REG:^tool-[0-9]" acme/mono
```

普通值按锚定的前缀匹配，不会变成子串包含；`SUF:` 匹配后缀，`REG:` 走 Go 正则。装过之后，用 `tag_policy` 决定 `update` 怎么跟：

```toml
[packages.cua-driver]
repo = "trycua/cua"
tag = "PRE:cua-driver-rs-v"
tag_policy = "pattern"    # latest | tag | pattern
```

- `latest` 跟随仓库级最新 release。
- `tag` 钉住那个精确标签。
- `pattern` 每次更新重新解析匹配模式的最新标签。

`--track-tag` 会把本次选的标签记进安装记录，之后 `update` 就跟着它走。反过来，静态 URL 那种没有标签可比的包，可以用 `ignore_update = true` 让它安静地跳过过期检查，需要时再显式 `eget update <name>`。

## 场景三：和系统包管理器共存

机器上通常不只有 eget 装的工具，还有 npm、cargo、scoop 那一套。这些包默认不参与 eget 的 `list` / `update`，加上开关就会一起算：

```bash
eget list --with-ext npm                 # eget 的包 + npm 的包
eget list --outdated --with-ext npm,uv   # 过期检查一并看
eget update --all --with-ext npm         # 一起更新
eget update --ext npm                    # 只更新 npm 的
eget update npm:agent-browser            # 更新单个外部包
eget ext list                            # 管理器是否可用、包数量
eget ext upgrade uv                      # 交回管理器自己做整体升级
```

外部包不写进 eget 的安装记录，每次检查直接问对应管理器，所以不会有过期快照。想让默认行为就包含全部管理器：

```toml
[global]
ext_package_mode = "on"
```

## 场景四：局域网镜像与受限网络

一台机器拉过的包，可以让别的机器直接复用。`eget web` 同时提供缓存镜像协议：`/manifest.json` 是机器可读索引，`/download/path-md5:<key>` 和 `/files/<path>` 提供文件。

```bash
# 提供服务的一侧
eget web --host 0.0.0.0 --token "$EGET_MIRROR_TOKEN" --cache-root pkg
```

```toml
# 使用镜像的一侧
[cache_mirror]
enable = true
url = "http://<mirror-host>:8787"
timeout = 5
fallback = true
```

开启后 `install`、`download`、`sdk install` 先试局域网缓存，miss 了再回源。镜像只是下载加速，配了 checksum 的流程照旧校验。

出网受限的机器上还有两件事：

- 代理排除：`[http_proxy].exclude` 按主机、域名后缀、CIDR 匹配；`NO_PROXY` 里的主机列表会合并进同一份规则。回环、私网和链路本地地址始终直连，本机和局域网内的服务不需要额外写规则。
- GitHub API 认证：默认复用本机 `gh auth token` 或 `git credential` 里已保存的登录，避开未认证请求 60 次/小时的限额；token 被 GitHub 拒绝（401）时自动匿名重试并只提示一次，不会再让本来能匿名工作的命令失败。

不想复用本机登录就给个开关：

```bash
export EGET_DISABLE_EXTERNAL_TOKEN=1
```

```toml
[global]
disable_external_token = true
```

## 场景五：安装这一步的细节

- **只读归档也能更新**：有些项目把可执行文件打成 `r-xr-xr-x`，以前装完下一次更新会 `permission denied`。现在可执行文件装出来带 owner 写位，旧版本装成只读的文件也会在更新时先放开写位再重写。
- **macOS 应用包**：`.app` 会装进 GUI 目录（macOS 默认 `~/Applications`），不塞进 `~/.local/bin`。
- **Windows 安装器**：`--gui` 会把选中的 `.exe` / `.msi` 当安装器处理，文件名包含 `portable` 时自动按免安装模式。控制台里默认只下载与解压，不启动安装器；请求里带 `silent` 时 MSI 用 `msiexec /qn /norestart` 无人值守安装，EXE 的静默参数要在包配置的 `install_args` 里给。
- **文件筛选**：`--file` 支持逗号分隔、glob 和 Go 正则（`REG:`），`^` 表示排除，例如 `--file '*.exe,^*x86*,^*.sig'` 只留 x86 之外的可执行文件、去掉签名文件。
- **少一层目录**：`--extract-all` 遇到归档里多套一层同名目录时自动去掉，不用再手写 `--strip-components 1`。
- **配置可迁移**：`eget config export` / `import` 把 `[packages.*]`、`[pkg_templates.*]`、`[sdk.*]`、`[ext.*]` 搬去新机器，`[global]` 段里的机器相关路径默认不带走。

## 它是什么，不是什么

`eget` 负责“文件已经发布了，把它拿到本机并装好”这一段：来源可以很杂，规则可以写在项目里，更新可以批量。它不解析依赖，不注册系统服务，也不执行复杂的 post-install 脚本；这几件事交给系统包管理器。

## 和同类工具比

- **scoop / Homebrew**：生态成熟，公式有专人维护，依赖和升级处理得完整，适合作为主力包管理器。eget 的做法相反：不维护中心索引，仓库名或下载地址就是入口，所以仓库刚发的版本、内网目录里的文件、只提供 zip 的项目都能直接用。
- **pkgx / binstall / cargo-binstall**：这几类工具都能从 release 装二进制，取舍在于覆盖面。eget 同时处理 GitHub 之外的 GitLab、Gitea/Forgejo、SourceForge 和直接 URL，还能用 `[pkg_templates.*]` 把公司内部的命名规则固化成一条规则带一批包。
- **包管理器插件**：装一批工具的规则常常散落在 formula、bucket、manifest 里。eget 把这些规则留在自己的配置文件里，跟着项目仓库走。
