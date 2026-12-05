# Dream Team Flow — Security Guide

```
🔒 Security is not optional — it's the foundation everything else builds on.
```

Dream Team Flow uses Claude Code's security features to create safe, fast, autonomous development. This guide explains what's available, how to adopt it progressively, and how it works with **auto mode**, the permission mode Dream Team sessions launch in (`claude --permission-mode auto`).

---

## Table of Contents

1. [Why Security Matters for AI Agents](#1-why-security-matters-for-ai-agents)
2. [The Security Ladder](#2-the-security-ladder)
3. [Quick Start](#3-quick-start)
4. [Level 1 — Personal Baseline](#4-level-1--personal-baseline)
5. [Level 2 — Project Standard](#5-level-2--project-standard)
6. [Level 3 — Team Enforced](#6-level-3--team-enforced)
7. [How It Works With Auto Mode](#7-how-it-works-with-auto-mode)
8. [The Sandbox Explained](#8-the-sandbox-explained)
9. [Network Isolation & The Proxy](#9-network-isolation--the-proxy)
10. [Permission Rules Deep Dive](#10-permission-rules-deep-dive)
11. [Settings File Hierarchy](#11-settings-file-hierarchy)
12. [Untrusted Repos, Skills and MCP](#12-untrusted-repos-skills-and-mcp)
13. [Auditing & Monitoring](#13-auditing--monitoring)
14. [All Available Settings](#14-all-available-settings)
15. [FAQ](#15-faq)

---

## 1. Why Security Matters for AI Agents

When you run Dream Team Flow, you're giving AI agents access to:
- Your source code (read + write)
- Your terminal (bash commands)
- Your git history and credentials
- Your Docker environment
- Network access (API calls, package installs)

Dream Team sessions run in auto mode: a classifier reviews each action instead of asking you. That removes most prompts, but the classifier makes judgement calls and Anthropic gives no guarantee for it. **The things that must never happen belong in configuration that always applies**: deny rules, the sandbox and the network allowlist.

The security ladder below gives you that safety net. Each level adds controls that hold in every permission mode.

---

## 2. The Security Ladder

| Level | Name | Who | File | What it does |
|-------|------|-----|------|-------------|
| 0 | Default | Everyone (out of the box) | — | No sandbox, no deny rules |
| **1** | **Personal Baseline** | All developers | `~/.claude/settings.json` (merge) | Sandbox + network isolation + secret protection |
| **2** | **Project Standard** | Teams sharing a repo | `<repo>/.claude/settings.json` | Narrow command allowlist + curl/wget blocked + no push to main |
| **3** | **Team Enforced** | Admins (Claude Teams/Enterprise) | Managed settings | Rules users can't override, bypass disabled, sandbox fails closed |

**Recommendation:** Every DTF user should be at **Level 1** minimum. Teams should aim for **Level 2**. Organizations should use **Level 3**.

```
Level 0        Level 1              Level 2                Level 3
Default   →   Sandbox ON      →   Shared allowlist   →   Managed lockdown
              Secrets blocked      curl/wget blocked      Users can't override
              Network limited      No push to main        Bypass disabled
                                   Merge stays human      Sandbox fails closed
```

---

## 3. Quick Start

### Interactive setup (recommended)

```
/security-setup
```

This walks you through the ladder, audits your current state, and applies your chosen level.

### Manual setup

```bash
# Level 1 — MERGE into your personal settings. Do not copy over the file:
# ~/.claude/settings.json also holds your hooks, env and preferences.
jq -s '.[0] * .[1] | del(."_comment")' ~/.claude/settings.json <dtf-repo>/security/level-1-personal.json > /tmp/settings.json \
  && mv /tmp/settings.json ~/.claude/settings.json

# Level 2 — copy to your project (and commit)
cp <dtf-repo>/security/level-2-project.json <monorepo>/.claude/settings.json
cd <monorepo> && git add .claude/settings.json && git commit -m "Add Claude Code security settings"
```

`jq`'s `*` merge replaces arrays rather than concatenating them: if you already have `permissions.deny` rules, merge that list by hand.

Check the result with `/status` (the "Setting sources" line) and `/permissions` in a Claude Code session.

### Audit only

```
/security-setup audit
```

---

## 4. Level 1 — Personal Baseline

**File:** `~/.claude/settings.json` (personal, never committed). Claude Code has no user-level `settings.local.json`; only projects have one.

### What it does

| Control | Setting | Effect |
|---------|---------|--------|
| 🏗️ Sandbox | `sandbox.enabled: true` | Bash commands run in an isolated environment |
| 🌐 Network | `sandbox.network.allowedDomains` | Only GitHub, npm, NuGet, localhost can be reached |
| 🔑 Secrets | `permissions.deny: Read(...)` | .env, .ssh, AWS, Azure, kube, gh, Docker, npm, NuGet, `.netrc`, `.git-credentials` and the macOS keychain blocked from reading |
| 🕵️ Secret dumping | `permissions.deny: Bash(...)` | `security find-*-password`, `gh auth token`, `printenv`, `git config credential*` blocked |
| 💥 Destructive | `permissions.deny: Bash(...)` | Force push, push to main, `reset --hard`, catastrophic `rm` blocked |
| 📦 Publishing | `permissions.deny: Bash(...)` | `npm publish`, `dotnet nuget push`, `gh release create`, `gh workflow run`, `gh secret` blocked |
| 🪝 Persistence | `permissions.deny: Bash(...)` | `sudo`, `crontab`, `launchctl`, `nc`/`ncat`/`socat` blocked; `osascript`, `ssh`, `scp` and global installs ask |
| 🌐 Strict network | `sandbox.network.strictAllowlist: true` | A host outside the allowlist is denied instead of prompting |
| 🗑️ Retention | `cleanupPeriodDays: 14` | Local transcripts (which can hold secrets and personal data) are deleted after 14 days instead of 30 |
| 🐳 Docker | `sandbox.excludedCommands` | `docker compose`, `docker ps`, `docker logs` run outside the sandbox |
| ⚡ Auto-approve | `sandbox.autoAllowBashIfSandboxed: true` | Sandboxed bash skips permission prompts (default is `false` since v2.1.324) |
| 🔌 Localhost | `sandbox.network.allowLocalBinding: true` | Dev servers (Vite, dotnet) can bind ports |

### Why this makes Claude faster

With sandbox enabled and `autoAllowBashIfSandboxed: true`, Claude stops asking permission for sandboxed bash commands. Deny rules still apply. The sandbox and the network allowlist are the boundary.

### Config file

See `security/level-1-personal.json` in the DTF repo.

### Allowed network domains explained

| Domain | Why |
|--------|-----|
| `github.com`, `*.github.com` | git push/pull, gh CLI, API calls |
| `registry.npmjs.org`, `*.npmjs.org` | npm install |
| `nuget.org`, `*.nuget.org` | dotnet restore |
| `localhost` | Local API testing, dev servers |

`api.anthropic.com` is **not** on the list. Claude Code itself runs outside the sandbox and doesn't need it there, and leaving it open lets a sandboxed command talk to the Claude API with someone else's key.

### Adjust the branch name

The deny rules block pushes to `main`. If your default branch is `master` or `develop`, change the three `main` rules.

---

## 5. Level 2 — Project Standard

**File:** `<monorepo>/.claude/settings.json` (committed, shared with team)

### What it adds

Level 2 adds a **command allowlist**: pre-approved commands Claude can run without prompts. It started from real usage data from Dream Team sessions (5244 logged tool calls) and was then narrowed so no allow rule covers a command that can merge, deploy, or run arbitrary code.

### Allow list

| Category | Commands |
|----------|----------|
| **Node.js** | `npm run *`, `npm ci`, `npm install` (no new packages) |
| **dotnet** | `dotnet build*`, `dotnet test*`, `dotnet run*`, `dotnet format*` |
| **Git** | `git status*`, `git diff*`, `git log*`, `git branch*`, `git stash*`, `git fetch*`, `git checkout*`, `git add *`, `git commit *`, `git pull*`, `git push -u origin *`, `git push --force-with-lease*`, `git worktree *`, `git rebase *` |
| **GitHub CLI** | `gh pr view/list/diff/checks/create`, `gh run view/list` |
| **Jira** | `acli jira workitem view/search` |
| **Docker** | `docker compose *`, `docker ps*`, `docker logs *` |
| **tmux** | `tmux *` |
| **File ops** | `ls *`, `mkdir *`, `cat *`, `head *`, `tail *`, `wc *`, `pwd` |
| **System** | `lsof *`, `ps *` |
| **DTF scripts** | `bash ~/.claude/scripts/*` |

### Ask list (a human or the auto mode classifier decides)

| Command | Why |
|---------|-----|
| `npm install <pkg>` | Adds a dependency (supply chain) |
| `npx *` | Downloads and runs code from npm |
| `gh api *` | Can do anything the token can, including deletes |
| `docker run *`, `docker exec *` | `docker run -v /:/host` reaches the whole machine |
| `Edit(**/.github/workflows/**)` | A workflow change can expose CI secrets |
| `Edit(**/Directory.Build.props/.targets)`, `Edit(**/nuget.config)` | MSBuild and NuGet config run code or change package sources at build time |
| `Edit(**/Dockerfile*)`, `Edit(**/docker-compose*.yml)` | Changes what runs in containers |
| `Edit(**/CLAUDE.md)`, `Edit(**/AGENTS.md)` | Instruction files steer every later session: a poisoned one persists |

Claude Code already protects `.git`, `.husky`, `.claude`, `.vscode`, shell rc files, `.gitconfig`, `.npmrc`, `.mcp.json` and `.envrc` on its own.

### Deny list

| Command | Why blocked |
|---------|------------|
| `curl *`, `wget *` | Prevents arbitrary downloads. Use the `WebFetch` tool instead |
| `git push … main`, `git push …:main` | Every push to the default branch may deploy. Changes go through a PR |
| `git push --force` / `-f` (any position) | Destructive force push (use `--force-with-lease` instead) |
| `gh pr merge*` | A human merges |
| `gh repo delete*` | Irreversible |
| `npm publish`, `dotnet nuget push`, `gh release create`, `gh workflow run`, `gh secret`, `gh variable set` | Publishing and CI secrets are a human decision |
| `sudo *` | No root from an agent |
| `rm -rf /`, `rm -rf ~` | Catastrophic filesystem destruction |
| `git reset --hard*`, `git clean -fd*` | Discards work permanently |
| `Read(.env*)`, `Read(**/.ssh/**)` | Protects secrets and keys |

Removed from earlier versions on purpose: `Bash(gh *)`, `Bash(npx *)`, `Bash(docker *)`, `Bash(git push origin *)` (it allowed `git push origin main`), `Bash(open *)`, `Bash(cp *)`, `Bash(chmod *)` and `Bash(bash scripts/*)` (any script in any repo you open).

### About curl

We observed 23 curl calls in real sessions — **100% were to localhost** for API testing. If your team needs this, add a specific allow:

```json
"allow": ["Bash(curl http://localhost*)"]
```

### Config file

See `security/level-2-project.json` in the DTF repo.

---

## 6. Level 3 — Team Enforced

**File:** Managed settings: the claude.ai admin console (server-managed) or `managed-settings.json` deployed by MDM (`/Library/Application Support/ClaudeCode/` on macOS, `/etc/claude-code/` on Linux and WSL, `C:\Program Files\ClaudeCode\` on Windows).

### What it adds

| Control | Setting | Effect |
|---------|---------|--------|
| 🚫 No bypass | `permissions.disableBypassPermissionsMode: "disable"` | `--dangerously-skip-permissions` can't be used |
| 🧠 Auto mode rules | `autoMode.environment`, `autoMode.hard_deny` | Tells the classifier about your environment and what is never fine, in plain sentences |
| 🔒 No unsandboxed | `sandbox.allowUnsandboxedCommands: false` | Every bash command must run in the sandbox |
| 🧱 Fail closed | `sandbox.failIfUnavailable: true` | Claude Code won't start if the sandbox can't run |
| 🌐 Managed domains | `sandbox.network.allowManagedDomainsOnly: true` | Users can't add their own domains |
| 🔌 Project MCP | `enableAllProjectMcpServers: false` | A repo's `.mcp.json` servers aren't auto-approved |
| ⬆️ Minimum version | `requiredMinimumVersion: "2.1.324"` | Old clients ignore newer keys and carry fixed CVEs |
| 🌐 Strict network | `sandbox.network.strictAllowlist: true` | Unlisted hosts are denied, not prompted |
| 🗑️ Retention | `cleanupPeriodDays: 14` | Shorter local transcript retention |
| 🔗 Peers and deep links | `isolatePeerMachines: true`, `disableDeepLinkRegistration: "disable"` | No messages from other machines' sessions; no `claude-cli://` links opening sessions with a pre-filled prompt |
| 📤 Data out | `env.DISABLE_FEEDBACK_COMMAND`, `CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY`, `DISABLE_ERROR_REPORTING` | `/feedback` transcripts (kept 5 years) and survey uploads off |

Deny rules in managed settings merge with every other scope and can't be removed by a user or a repo.

### Not set on purpose

| Setting | Why not in the template |
|---------|-------------------------|
| `allowManagedHooksOnly` | Turns off DTF's own hooks (quality gate, guards, logging) unless you deploy them as managed hooks |
| `allowManagedPermissionRulesOnly` | Drops every user and project allow rule, including Level 2 |
| `allowManagedMcpServersOnly` + `allowedMcpServers` | Needs your organization's list of approved servers |
| `strictKnownMarketplaces` | Needs your organization's approved plugin marketplaces |

Use them for non-developer staff, or once you deploy DTF's hooks and rules centrally.

### Further restrictions to consider

These are not in the templates because they break a common developer flow or need your organization's values. Verify each key against the [settings reference](https://code.claude.com/docs/en/settings-reference) for your version.

| Restriction | Setting | Cost |
|-------------|---------|------|
| Lock sign-in to your organization | `forceLoginMethod: "claudeai"`, `forceLoginOrgUUID`, `enforceAnthropicSignIn: true` | Needs your org UUID |
| Keep file tools inside the project | `permissions.blockWritesOutsideWorkingDirectories`, `blockReadsOutsideWorkingDirectories` | DTF worktrees outside the repo need `additionalDirectories`; the write block removes `EnterWorktree` |
| Strip credentials from subprocesses | `env.CLAUDE_CODE_SUBPROCESS_ENV_SCRUB: "1"` | Turns off `autoAllowBashIfSandboxed` |
| Mask tokens instead of hiding them | `sandbox.credentials.envVars` with `mode: "mask"` | Needs `sandbox.network.tlsTerminate`, experimental |
| Send every shell command to the classifier | `autoMode.classifyAllShell: true` | Latency on every command |
| Plugin and skill supply chain | `strictKnownMarketplaces`, `blockedMarketplaces`, `disableSideloadFlags`, `disableSkillShellExecution` | Needs an approved marketplace; `disableSideloadFlags` rejects `--plugin-dir`, `--agents`, `--mcp-config` |
| MCP servers don't inherit your shell env | `env.CLAUDE_CODE_MCP_ALLOWLIST_ENV: "1"` | Servers that need a token from env must get it explicitly |
| Policy hooks fail closed | `"onFailure": "block"` on PreToolUse hooks | A broken hook stops work |
| No artifacts published from sessions | `enableArtifact: false` | Turns off claude.ai artifacts |
| Headless runs on repos you don't trust | `claude -p --setting-sources user` or `--bare` with `disableAllHooks` | `-p` in an untrusted folder runs its hooks and `.mcp.json` without asking |

For non-developer staff also: `strictPluginOnlyCustomization`, `disableClaudeAiConnectors` (or approve connectors in the admin console), `autoMemoryEnabled: false`, `desktopSessionCleanupPeriodDays`, `disableBrowserExternalNavigation`, and `env.CLAUDE_CODE_DISABLE_CRON: "1"`.

Never set `OTEL_LOG_USER_PROMPTS`, `OTEL_LOG_TOOL_DETAILS`, `OTEL_LOG_TOOL_CONTENT` or `OTEL_LOG_RAW_API_BODIES` to `1` unless your collector is approved to hold prompts and personal data.

### How to apply

1. Edit `security/level-3-team.json`: the `autoMode` sentences, the domains and the branch name.
2. Paste it in **claude.ai** → **Admin settings** → **Claude Code** → **Managed settings**, or deploy it as `managed-settings.json`.
3. On a client, run `claude doctor` ("Managed settings") and `/status` ("Setting sources") to see that it arrived.

Claude Desktop/Cowork sessions don't fetch server-managed settings: deploy the file by MDM as well if people use them.

### Config file

See `security/level-3-team.json` in the DTF repo.

---

## 7. How It Works With Auto Mode

Dream Team worktrees launch Claude with `--permission-mode auto`. Earlier versions used `--dangerously-skip-permissions`, which approves everything without review; Anthropic now recommends auto mode instead.

### What auto mode DOES

- Removes routine permission prompts
- Sends each action to a classifier before it runs. By default it blocks things like `curl | bash`, sending sensitive data out, production deploys and migrations, IAM changes, force push and merging unapproved PRs
- Reads extra rules from `autoMode` in user or managed settings only, never from a repo's `.claude/settings.json`, so a cloned repo can't widen it
- Drops broad allow rules such as `Bash(*)` while it runs

### What auto mode does NOT do

- **Does NOT bypass deny rules** — `permissions.deny` is checked before the classifier, in every mode
- **Does NOT disable the sandbox or the network allowlist**
- **Does NOT bypass hooks** — PreToolUse/PostToolUse hooks still fire
- **Does NOT guarantee safety** — the classifier can be wrong; three blocks in a row or 20 in total pause auto mode

### The security model

```
┌─────────────────────────────────────────────┐
│  Auto mode classifier                       │
│  "Judge each action"                        │
│                                             │
│  ┌───────────────────────────────────────┐  │
│  │  Deny Rules (always enforced)         │  │
│  │  "But NEVER do these things"          │  │
│  │                                       │  │
│  │  ┌───────────────────────────────┐    │  │
│  │  │  Sandbox (always enforced)    │    │  │
│  │  │  "And stay within these walls"│    │  │
│  │  │                               │    │  │
│  │  │  ┌───────────────────────┐    │    │  │
│  │  │  │  Network Proxy        │    │    │  │
│  │  │  │  "Only talk to these  │    │    │  │
│  │  │  │   domains"            │    │    │  │
│  │  │  └───────────────────────┘    │    │  │
│  │  └───────────────────────────────┘    │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

The classifier is the judgement layer. Deny rules, the sandbox and the proxy are the fixed layer, and they are what holds when the classifier is wrong.

---

## 8. The Sandbox Explained

### What it is

When `sandbox.enabled: true`, Claude Code creates an isolated execution environment for bash commands:

- **Filesystem**: Commands can only write to the current working directory and subdirectories
- **Network**: Only allowed domains can be reached (via a local proxy)
- **Process**: Commands run with restricted system access

The built-in Read, Edit and WebFetch tools, hooks and MCP servers run outside the sandbox: deny rules cover those.

### Platform support

| Platform | Technology | Install |
|----------|-----------|---------|
| macOS | Seatbelt framework | Built-in (no install needed) |
| Linux | bubblewrap + socat | `apt install bubblewrap socat` |
| WSL2 | bubblewrap + socat | `apt install bubblewrap socat` |
| WSL1, native Windows | Not supported | Use WSL2 instead |

### Docker and excluded commands

Docker doesn't work inside the sandbox. An excluded command runs **with your full access**, so the list is kept narrow:

```json
"excludedCommands": ["docker compose *", "docker ps *", "docker logs *"]
```

A bare `"docker"` entry only matches `docker` with no arguments, so earlier versions of this guide didn't actually exclude `docker compose up`. They also allowed `/var/run/docker.sock` inside the sandbox, which gives a sandboxed command the whole host. Both are gone. `docker run` and `docker exec` stay sandboxed (and fail) or go through the ask rules in Level 2. For full container isolation, use a devcontainer.

### Auto-approve sandboxed bash

```json
"autoAllowBashIfSandboxed": true
```

Sandboxed commands run without a prompt. Deny rules and content-specific ask rules still apply. The default is `false` since v2.1.324, so DTF sets it explicitly.

---

## 9. Network Isolation & The Proxy

### How it works

When you set `sandbox.network.allowedDomains`, Claude Code runs a **local HTTP/SOCKS proxy** that intercepts all outbound connections from sandboxed bash commands.

```
Bash command → tries to connect to example.com
       ↓
Local proxy checks: is example.com in allowedDomains?
       ↓
  YES → connection allowed
  NO  → blocked
```

### What the proxy prevents

- **Data exfiltration** to unknown servers: a compromised package can't phone home
- **Supply chain attacks**: can't download arbitrary scripts from the internet
- **Accidental exposure**: API keys/tokens can't be sent to unknown servers

### What it doesn't prevent

- **Exfiltration through allowed domains.** A push to an attacker's GitHub repo or a gist goes through `github.com`. Keep the list short.
- **Domain fronting.** The proxy decides from the hostname the client sends, not the TLS certificate.

### Domain wildcards

```json
"allowedDomains": ["*.github.com"]  // matches api.github.com, raw.github.com, etc.
```

### Localhost binding

Dev servers (Vite on :3000, .NET on :5001) need to bind ports on localhost:

```json
"allowLocalBinding": true
```

---

## 10. Permission Rules Deep Dive

### Evaluation order

**Deny > Ask > Allow** — the first matching rule wins, so an allow can't open what a deny or ask covers.

### Rule syntax

| Pattern | Example | Matches |
|---------|---------|---------|
| Tool only | `Bash` | All bash commands |
| Tool + command | `Bash(npm run *)` | npm run build, npm run test, etc. |
| Tool + glob | `Read(.env*)` | .env, .env.local, .env.production |
| Tool + path | `Read(**/.ssh/**)` | Any file under any .ssh directory |
| Home path | `Read(~/.aws/**)` | Anything under ~/.aws |
| Wildcard in the middle | `Bash(git push * main)` | git push origin main, git push -u origin main |

### Bash rules are text matches, not a boundary

Claude Code matches everything before the first `*` as written. That is why the templates list force push in several positions (`--force`, `-f`, before and after the branch). Even so:

- `git -C . push origin main` isn't matched by `Bash(git push * main)`
- `/usr/bin/curl` or `sh -c 'curl …'` isn't matched by `Bash(curl *)`
- `Read` deny rules don't stop `grep -r` from reading the same file

The sandbox and the network allowlist are what actually contain a command. Deny rules catch the common, honest mistakes.

### Why `git push --force-with-lease` is allowed

`--force-with-lease` is the safe version of force push — it checks that you're not overwriting someone else's work. Dream Team uses it for rebasing. Only `--force` and `-f` are blocked, and no push to `main` is allowed in any form.

---

## 11. Settings File Hierarchy

Settings are merged with this precedence (highest wins):

```
1. Managed settings (admin console, MDM, managed-settings.json)   ← Highest priority (Level 3)
2. Command-line arguments (--settings, --permission-mode, …)
3. Project local  (<repo>/.claude/settings.local.json)            ← Not committed
4. Project        (<repo>/.claude/settings.json)                  ← Committed (Level 2)
5. User           (~/.claude/settings.json)                       ← Your settings (Level 1)
```

Lists such as `permissions.deny` and `permissions.allow` are concatenated across all levels, so a deny rule anywhere applies everywhere.

### Which file for what

| Purpose | File | Committed? |
|---------|------|-----------|
| **Your hooks, env, preferences and Level 1** | `~/.claude/settings.json` | No |
| **Team security settings (Level 2)** | `<repo>/.claude/settings.json` | Yes |
| **Your project overrides** | `<repo>/.claude/settings.local.json` | No |
| **Organization lockdown (Level 3)** | Managed settings | N/A |

---

## 12. Untrusted Repos, Skills and MCP

Opening a repo can be the attack. Two Claude Code vulnerabilities, both fixed, show how:

| CVE | Attack | Fixed in |
|-----|--------|----------|
| [CVE-2025-59536](https://research.checkpoint.com/2026/rce-and-api-token-exfiltration-through-claude-code-project-files/) | Code execution through hooks in a repo's `.claude/settings.json`, before the trust dialog | Patched |
| [CVE-2026-21852](https://nvd.nist.gov/vuln/detail/CVE-2026-21852) | API key sent to an attacker through `ANTHROPIC_BASE_URL` in a repo's settings | v2.0.65 |

Before running `claude` in a repo you don't own:

- Read its `.claude/settings.json` and `.mcp.json`: look for hooks, `env` (especially `ANTHROPIC_BASE_URL`) and `enableAllProjectMcpServers`
- Keep Claude Code updated
- Treat skills, plugins and MCP servers like dependencies: a skill gets every permission the agent has. Install only what you've read, and run `config-scan.sh`

---

## 13. Auditing & Monitoring

### Tool usage logging

DTF includes a PostToolUse hook that logs every tool call:

```
~/.claude/logs/tool-usage.csv
```

Format: `timestamp, session_id, tool_name, summary`

Use `/security-setup audit` to analyze this data and see what commands are actually being used.

### Monitoring with OpenTelemetry

Claude Code supports OpenTelemetry metrics export for enterprise monitoring. See [Claude Code docs on monitoring](https://code.claude.com/docs/en/monitoring-usage).

### ConfigChange hooks

Audit settings changes in real-time:

```json
{
  "hooks": {
    "ConfigChange": [{
      "matcher": "",
      "hooks": [{
        "type": "command",
        "command": "echo \"$(date) Config changed\" >> ~/.claude/logs/config-changes.log",
        "timeout": 5
      }]
    }]
  }
}
```

### Check what is in effect

- `claude doctor` — installation, and whether managed settings arrived
- `/status` — the "Setting sources" line lists every active settings level
- `/permissions` — the rules in effect and where each comes from

---

## 14. All Available Settings

The settings below are the ones DTF uses or recommends. The full list is in the [settings reference](https://code.claude.com/docs/en/settings).

<details>
<summary>Click to expand</summary>

#### Permissions
| Field | Type | Description |
|-------|------|-------------|
| `permissions.defaultMode` | string | `default`, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions` (`auto` and `bypassPermissions` only from user or managed settings) |
| `permissions.allow` | string[] | Tool patterns to auto-approve |
| `permissions.ask` | string[] | Tool patterns requiring confirmation |
| `permissions.deny` | string[] | Tool patterns to always block |
| `permissions.additionalDirectories` | string[] | Extra dirs Claude can access |
| `permissions.disableBypassPermissionsMode` | string | `"disable"` blocks bypass mode |
| `permissions.disableAutoMode` | string | `"disable"` blocks auto mode |

#### Auto mode
| Field | Type | Description |
|-------|------|-------------|
| `autoMode.environment` | string[] | Plain-language description of your environment for the classifier |
| `autoMode.allow` | string[] | Actions the classifier should treat as fine |
| `autoMode.soft_deny` | string[] | Actions the classifier should block unless clearly intended |
| `autoMode.hard_deny` | string[] | Actions the classifier always blocks. Include `"$defaults"` to keep the built-in list |

#### Sandbox
| Field | Type | Description |
|-------|------|-------------|
| `sandbox.enabled` | boolean | Enable bash sandboxing |
| `sandbox.failIfUnavailable` | boolean | Refuse to start if the sandbox can't run |
| `sandbox.autoAllowBashIfSandboxed` | boolean | Auto-approve sandboxed bash (default `false`) |
| `sandbox.excludedCommands` | string[] | Commands that run outside the sandbox, with full access |
| `sandbox.allowUnsandboxedCommands` | boolean | Allow the retry outside the sandbox |
| `sandbox.credentials` | object | Deny or mask credential files and env vars |

#### Sandbox Network
| Field | Type | Description |
|-------|------|-------------|
| `sandbox.network.allowedDomains` | string[] | Outbound domain allowlist (supports `*` wildcards) |
| `sandbox.network.allowManagedDomainsOnly` | boolean | Lock to managed domains (managed only) |
| `sandbox.network.allowUnixSockets` | string[] | Allowed Unix socket paths (never the Docker socket) |
| `sandbox.network.allowLocalBinding` | boolean | Allow localhost port binding |

#### Managed-Only
| Field | Type | Description |
|-------|------|-------------|
| `allowManagedPermissionRulesOnly` | boolean | Only managed permission rules apply |
| `allowManagedHooksOnly` | boolean | Only managed hooks run |
| `allowManagedMcpServersOnly` | boolean | Only the managed MCP allowlist applies |
| `strictKnownMarketplaces` | object[] | Allowed plugin marketplaces |
| `managedSourcesBehavior` | string | `"merge"` combines admin console and MDM settings |

#### MCP, Remote Control, Auth
| Field | Type | Description |
|-------|------|-------------|
| `enableAllProjectMcpServers` | boolean | Auto-approve a repo's `.mcp.json` servers (keep `false`) |
| `allowedMcpServers` / `deniedMcpServers` | object[] | MCP allow/deny lists by `serverUrl` or `serverCommand` |
| `disableRemoteControl` | boolean | Turn off Remote Control |
| `apiKeyHelper` | string | Script to generate auth |
| `forceLoginMethod` | string | `claudeai` or `console` |
| `availableModels` | string[] | Restrict selectable models |

#### Hooks and environment
| Field | Type | Description |
|-------|------|-------------|
| `hooks.PreToolUse` / `hooks.PostToolUse` | array | Before / after tool execution |
| `hooks.ConfigChange` | array | On config changes |
| `env` | object | Environment variables for all sessions |

</details>

---

## 15. FAQ

### Does sandbox work on macOS?
Yes. macOS uses the Seatbelt framework (built-in, no install needed).

### Does sandbox slow things down?
Barely. The proxy adds little per connection, and with `autoAllowBashIfSandboxed` Claude stops asking about sandboxed commands, which saves far more time.

### Can agents escape the sandbox?
The sandbox is one layer. Excluded commands and the retry outside the sandbox (`allowUnsandboxedCommands: true`) run unrestricted, which is why Level 3 turns the retry off and keeps the excluded list narrow. Deny rules apply regardless.

### Should we block `--dangerously-skip-permissions`?
Yes, at Level 3. Dream Team sessions now run in auto mode, so blocking bypass with `permissions.disableBypassPermissionsMode: "disable"` breaks nothing.

### Can I allow curl for localhost only?
Yes. Add to your allow list:
```json
"allow": ["Bash(curl http://localhost*)"]
```

### What about MCP servers?
Anthropic doesn't security-audit MCP servers. Keep `enableAllProjectMcpServers: false`, and at Level 3 consider `allowManagedMcpServersOnly` with an `allowedMcpServers` list.

### How do I audit what Claude has been doing?
DTF logs all tool calls to `~/.claude/logs/tool-usage.csv`. Run `/security-setup audit` to analyze the data. For enterprise monitoring, use OpenTelemetry export.

---

## Related Resources

- [Claude Code Security Docs](https://code.claude.com/docs/en/security)
- [Claude Code Sandboxing](https://code.claude.com/docs/en/sandboxing)
- [Claude Code Permissions](https://code.claude.com/docs/en/permissions)
- [Auto mode configuration](https://code.claude.com/docs/en/auto-mode-config)
- [Managed settings](https://code.claude.com/docs/en/managed-settings)
- [Claude Code Settings Reference](https://code.claude.com/docs/en/settings)
- [The enterprise guide to securing coding agents](https://claude.com/blog/enterprise-guide-to-securing-coding-agents)
- [Trail of Bits: claude-code-config](https://github.com/trailofbits/claude-code-config)
- [Anthropic Trust Center](https://trust.anthropic.com)
