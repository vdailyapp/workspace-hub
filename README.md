# Workspace Hub

[![npm](https://img.shields.io/npm/v/workspace-hub?label=npm)](https://www.npmjs.com/package/workspace-hub)
[![release](https://img.shields.io/github/v/release/vdailyapp/workspace-hub)](https://github.com/vdailyapp/workspace-hub/releases/latest)

A local web hub for a multi-repo workspace. One native binary serves a browser UI on `127.0.0.1` that puts your
repos, terminals, AI coding agents, docs and logs in one place.

This repository is the public home of Workspace Hub: report bugs, request features, ask questions, download
releases and read the guides here. The source code is developed in a separate repository.

## Links

- **npm:** [`workspace-hub`](https://www.npmjs.com/package/workspace-hub) (launcher) ·
  [`workspace-hub-linux-x64`](https://www.npmjs.com/package/workspace-hub-linux-x64) ·
  [`workspace-hub-linux-arm64`](https://www.npmjs.com/package/workspace-hub-linux-arm64) ·
  [`workspace-hub-darwin-x64`](https://www.npmjs.com/package/workspace-hub-darwin-x64) ·
  [`workspace-hub-darwin-arm64`](https://www.npmjs.com/package/workspace-hub-darwin-arm64)
- **Releases:** [latest](https://github.com/vdailyapp/workspace-hub/releases/latest) ·
  [all releases](https://github.com/vdailyapp/workspace-hub/releases) ·
  [install script](https://github.com/vdailyapp/workspace-hub/releases/latest/download/install.sh)
- **Help:** [issues](https://github.com/vdailyapp/workspace-hub/issues) ·
  [discussions](https://github.com/vdailyapp/workspace-hub/discussions) ·
  [wiki](https://github.com/vdailyapp/workspace-hub/wiki)

## What it does

- **Git and review:** diff and stage changes across every repo in the workspace, browse history, leave line comments,
  and follow GitLab merge requests and GitHub pull requests.
- **Terminal:** web terminal over tmux, session templates, SSH hosts and tunnels, serial ports.
- **AI agents:** run Claude Code, Codex or OpenCode sessions in tmux, give agents profiles, tasks and shared memory,
  and hand them review notes. A bundled MCP server (`hub-mcp`) lets agents use the hub.
- **Code:** text search with ripgrep, a symbol index, and go-to-definition through language servers.
- **Docs and data:** Markdown / MDX docs editor, flow graphs, whiteboards (Excalidraw), a `.http` REST client,
  log search with live tail.
- **Ops:** Docker and Portainer monitoring, backups with rclone / rsync, git worktrees, virtual `$HOME` profiles.
- **Plugins:** extra pages and MCP tools that run as separate processes.

Linux and macOS, x64 and arm64.

## Install

With Node.js 18 or newer:

```bash
npx workspace-hub init my-workspace   # creates apps/ docs/ api/ logs/ .state/hub
cd my-workspace
npx workspace-hub                      # serves http://127.0.0.1:7700
```

Open the login link printed in the log (`/api/login?token=…`).

npm packages: install only [`workspace-hub`](https://www.npmjs.com/package/workspace-hub), the launcher. npm adds the
package with the binaries for your platform on its own:

| Package | Platform |
| --- | --- |
| [`workspace-hub`](https://www.npmjs.com/package/workspace-hub) | launcher (`npx workspace-hub`), any platform |
| [`workspace-hub-linux-x64`](https://www.npmjs.com/package/workspace-hub-linux-x64) | Linux x64 (glibc) |
| [`workspace-hub-linux-arm64`](https://www.npmjs.com/package/workspace-hub-linux-arm64) | Linux arm64 (glibc) |
| [`workspace-hub-darwin-x64`](https://www.npmjs.com/package/workspace-hub-darwin-x64) | macOS Intel |
| [`workspace-hub-darwin-arm64`](https://www.npmjs.com/package/workspace-hub-darwin-arm64) | macOS Apple silicon |

`--omit=optional` / `--no-optional` skips the platform package, and the launcher then stops with an error.

Without Node.js, download the archive for your platform from
[Releases](https://github.com/vdailyapp/workspace-hub/releases) (`workspace-hub-<target>.tar.gz`, checked against
`SHA256SUMS`), or use the install script:

```bash
curl -fsSL https://github.com/vdailyapp/workspace-hub/releases/latest/download/install.sh | sh
```

`git` is required. Some pages also use `tmux`, `rg`, `docker`, `ssh`, `rclone` / `rsync`, `glab`, `claude` or `bun`
when they are installed.

| Command | |
| --- | --- |
| `workspace-hub [serve]` | Run the hub for the workspace (nearest parent with `.state/hub`, else the current folder) |
| `workspace-hub init [dir]` | Create the workspace layout; never overwrites files |
| `workspace-hub mcp` | MCP stdio server for agents; `init` adds it to `.mcp.json` |
| `--port <n>` / `--strict-port` / `--root <dir>` | Port (default 7700), fail instead of moving to a free port, workspace root |
| `workspace-hub --version` | Print the version |

## Get help

- **Bug:** [open a bug report](https://github.com/vdailyapp/workspace-hub/issues/new?template=bug_report.yml).
- **Idea:** [request a feature](https://github.com/vdailyapp/workspace-hub/issues/new?template=feature_request.yml).
- **Question or setup help:** [Discussions](https://github.com/vdailyapp/workspace-hub/discussions).
- **Security issue:** see [SECURITY.md](SECURITY.md). Please do not open a public issue.

More in [CONTRIBUTING.md](CONTRIBUTING.md).
