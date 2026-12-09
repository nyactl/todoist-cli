# tdc for Todoist

[![Release](https://img.shields.io/github/v/release/nyactl/todoist-cli)](https://github.com/nyactl/todoist-cli/releases/latest)
[![CI](https://github.com/nyactl/todoist-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/nyactl/todoist-cli/actions/workflows/ci.yml)
[![Go Report Card](https://goreportcard.com/badge/github.com/nyactl/todoist-cli)](https://goreportcard.com/report/github.com/nyactl/todoist-cli)
[![License: MIT](https://img.shields.io/github/license/nyactl/todoist-cli)](LICENSE)

A fast, minimal command-line client for Todoist with a local SQLite cache. Designed for keyboard-driven workflows. Installed as `todoist-cli`; the examples use the alias `tdc`.

![Demo: listing today's tasks, switching project, kanban board view, label filter and stats](docs/demo.gif)

> **Unofficial tool** — tdc for Todoist is an independent open-source project. It is not created by, affiliated with, or supported by Todoist or [Doist](https://doist.com). See the [privacy policy](PRIVACY.md).

## Why this one?

Listing, filtering and searching read from a local SQLite cache, so they are instant and work offline. `show` fetches the latest details and comments, and falls back to the cached details when Todoist can't be reached. Syncing, changes and completed-task history use the Todoist API.

| | tdc for Todoist | [Official CLI](https://github.com/Doist/todoist-cli) |
|---|---|---|
| Runtime | Single Go binary | Node.js (npm) |
| Local cache for reads | SQLite | — |
| Kanban board view | `ls -b` | — |
| Fuzzy picker | `pick` (uses fzf) | — |
| Machine-readable output | `--json` on every read command | `--json`, `--ndjson` |
| Token storage | OS keychain | OS keychain |
| Signed releases | cosign (Sigstore) | — |

Prefer the official CLI if you want OAuth login, a read-only mode, an accessibility mode or its extension system.

## Install

**Via Homebrew:**

```sh
brew install nyactl/tap/todoist-cli
```

**Via Linux package (`.deb` / `.rpm`):**

Download the package for your architecture from the [releases page](https://github.com/nyactl/todoist-cli/releases) and install:

```sh
# Debian / Ubuntu
sudo dpkg -i todoist-cli_<version>_linux_amd64.deb

# Fedora / RHEL
sudo rpm -i todoist-cli_<version>_linux_amd64.rpm
```

**Via `go install`:**

```sh
go install github.com/nyactl/todoist-cli/cmd/todoist-cli@latest
```

**From source:**

```sh
git clone https://github.com/nyactl/todoist-cli
cd todoist-cli
make install   # installs to ~/.local/bin/todoist-cli
```

Add `~/.local/bin` to your `$PATH` if needed.

**Verify a release (optional):**

All releases are signed with [cosign](https://github.com/sigstore/cosign) via keyless Sigstore signing. See [RELEASING.md](RELEASING.md#verifying-release-signatures) for the full verification workflow.

## Auth

```sh
tdc auth login    # prompts for API token, stores it in system keychain
tdc auth logout   # remove token
tdc auth status   # verify stored token
```

Get your token from **Todoist → Settings → Integrations → Developer → API token**.

Tokens are stored in the system keychain — never written to disk:

| Platform | Storage |
|----------|---------|
| macOS | Keychain |
| Linux | Secret Service (GNOME Keyring / KWallet) |
| Windows | Credential Manager |

**Headless / WSL / CI** — set `TODOIST_TOKEN` in your environment instead:

```sh
export TODOIST_TOKEN=your_token_here
```

## Commands

`<task>` accepts a task ID, ID prefix, or exact task name — all commands resolve the same way. Tab completion completes by name. Short IDs in the output are the shortest prefix that is unique in your cache, so you can paste them back as `<task>`.

| Command | Description |
|---------|-------------|
| `sync` | Pull tasks, projects, labels, sections into local cache |
| `sync -p <project>` | Sync only one project (faster targeted sync) |
| `ls` | List today's and overdue tasks; or all tasks in active project grouped by section |
| `ls -b` | Board view — sections as side-by-side columns |
| `ls -r` | Include tasks from sub-projects of the active project, grouped by project |
| `ls -i` | Prepend the full task ID to each line (for scripting) |
| `ls -d [period]` | List completed tasks (live API call) |
| `ls -l <label>` | Filter by label across all active tasks regardless of due date (repeatable, AND logic) |
| `ls --not-label <label>` | Exclude tasks carrying a label (repeatable); composes with `-l`. Unknown labels error |
| `ls -P <1-4>` | Filter by priority (1=normal, 4=urgent) |
| `ls -g` / `ls --global` | Ignore the active project context for this run — search all projects (applies to `-l`, `-P`, `--done`) |
| `ls -p <project>` | List one project (name or ID) for this run without changing the active context; composes with the other `ls` flags, not with `-g` |
| `add <content>` | Create a task in the active project |
| `add -D <due>` | Natural language due date — e.g. `"tomorrow"`, `"every monday"` |
| `add --deadline <date>` | Set a deadline (strict `YYYY-MM-DD`, e.g. `2026-09-30`) |
| `add -p <project>` | Override project |
| `add -l <label>` | Attach label (repeatable) |
| `add -P <1-4>` | Set priority (1=normal, 4=urgent) |
| `add --parent <task>` | Create as subtask of the given task |
| `done <task>` | Mark a task complete |
| `edit <task>` | Edit content, due date, deadline, priority, description, labels or project |
| `edit <task> --deadline <date>` | Set a deadline (strict `YYYY-MM-DD`); pass `--deadline ""` to clear it |
| `edit <task> -l <label>` | Replace the entire label set (repeatable) |
| `edit <task> --add-label <label>` | Add labels, keeping existing ones (repeatable, idempotent) |
| `edit <task> --remove-label <label>` | Remove labels, keeping the rest (repeatable, idempotent) |
| `show <task>` | Show full task details — project, priority, due, deadline, labels, subtasks, and comments. Offline, shows the cached details without comments |
| `show <task> --json` | Emit the task as a machine-readable JSON object (id, content, project, section, priority, labels, due, deadline, created_at, url, subtasks, comments) for `jq`/scripting |
| `mv <task> <section>` | Move task to a different section within the current project |
| `mv <task> -p <project>` | Move task to a different project |
| `mv <task> -p <project> -s <section>` | Move task to a specific section in a different project |
| `rm <task>` | Delete a task |
| `cp <task>` | Copy task URL to clipboard |
| `open <task>` | Reopen a completed task |
| `search <query>` | Search tasks and subtasks by content or description across all projects |
| `search -i <query>` | Same, prepending the full task ID to each line (for scripting) |
| `comment <task> <text>` | Add a comment to a task |
| `comment ls <task>` | List a task's comments — id, timestamp, first line (tab-separated) |
| `comment show <comment-id>...` | Print the full body of one or more comments |
| `comment rm <comment-id>...` | Delete one or more comments by ID; echoes what was removed |
| `comment rm --all <task>` | Delete every comment on a task (prompts; `-f` skips) |
| `overdue` | Triage overdue tasks interactively (done, reschedule, skip) |
| `pick` | Fuzzy-pick a task with fzf — prints ID for shell composition |
| `pick -l <label>` | Pick from label-filtered tasks |
| `cd <project>` | Set active project context |
| `cd` | Clear project context |
| `context` | Print active project, empty if none |
| `projects` | List all projects |
| `projects add <name>` | Create a project |
| `projects add <name> --parent <project>` | Create a sub-project |
| `projects mv <project> <new-name>` | Rename a project (alias: `projects rename`) |
| `projects mv <project> --parent <parent>` | Move a project under a new parent; combine with a new name to rename and reparent at once |
| `projects mv <project> --parent ""` | Promote a project back to the top level |
| `projects rm <project>` | Delete a project — refuses if it or any sub-project still has tasks |
| `projects rm <project> -f` | Force-delete a project even if it (or a sub-project) has tasks |
| `sections` | List sections in the active project |
| `sections rm <section>` | Delete a section from the active project |
| `labels` | List all labels — `id`, `name`, `kind` (`personal`/`shared`); see [note](#personal-vs-shared-labels) |
| `labels rm <name>...` | Delete labels — prompts with the task count when in use |
| `labels rm <name> -f` | Force-delete without the confirmation prompt |
| `labels rm --unused` | Delete every label attached to no cached task |
| `labels rename <old> <new>` | Rename a label across every task carrying it (alias: `labels mv`) |
| `stats` | Overdue, due today, due this week, open total (+ completed if token available) |
| `--json` | Machine-readable output on every read command — see [JSON output](#json-output) |

### JSON output

Every read command takes `--json`: `ls` (all filters, plus `--done`), `search`, `show`, `projects`, `sections`, `labels`, `comment ls`, `comment show`, `stats` and `context`. Task objects use the same fields everywhere (`id`, `content`, `description`, `project`, `section`, `parent_id`, `priority`, `labels`, `due`, `deadline`, `url`), so one parser handles every command.

- Empty results print `[]` (or `null` for `context`), never a message.
- Hints and errors go to stderr; stdout is always valid JSON.
- IDs are always full IDs. `--board` and `--ids` are ignored.
- Absent values are `null`; `labels` is always an array. In `stats`, `done_today`/`done_week` are `null` when the completed-tasks call is unavailable.

```sh
tdc ls --json | jq -r '.[] | select(.priority == 4) | .content'   # urgent tasks
tdc search --json invoice | jq -r '.[0].id' | xargs tdc done      # complete the first match
tdc stats --json | jq .overdue                                     # for a prompt or status bar
```

### Periods for `--done`

`today`, `week`, `month`, `year`, `Nd`, `Nw`, `Nm` — e.g. `7d`, `2w`, `3m`. Every period starts at local midnight, so `7d` and `1w` cover the same days as `week`.

### Completed tasks are scoped to the active project

`ls --done` and the completed counters in `stats` are limited to the active `cd` context, just like the active-task views. With a context set, `ls --done` reports only that project's completions (and says so when there are none); `stats` shows the project name in its header. To review completions across **all** projects, clear the context first with `tdc cd`. Completions in archived projects are not included; Todoist leaves them out of the completed-tasks history.

### Personal vs shared labels

Todoist has two kinds of labels:

- **Personal** — the curated labels in your account, with a colour and an order. Created in the Todoist app or via the API.
- **Shared** — a label name that lives only on tasks, with no colour/order and no ID. Applying a not-yet-existing label to a task creates a shared one — **including this CLI's `add -l` and `edit --add-label`**.

Every label command treats a label the same way — **by name, across both kinds** — so there is no split where one command sees only personal labels and another only shared:

| Command | Behaviour |
|---------|-----------|
| `labels` | Lists both, with a `kind` column (`personal`/`shared`); shared rows have an empty `id` |
| tab-completion (`-l`, `--add-label`, `labels rm`/`rename`) | Suggests both, annotated with the kind |
| `add -l`, `edit -l/--add-label/--remove-label` | Attach/detach by name (creates a shared label if the name is new) |
| `ls -l <name>` | Filters by name — matches either kind |
| `labels rm` / `labels rename` | Resolve the name and route to the correct Todoist endpoint automatically (personal → `/labels/{id}`, shared → `/labels/shared/*`) |

So a label created from the CLI (shared) can be listed, completed, filtered, renamed, and deleted from the CLI just like a personal one. Run `sync` first so the cache reflects the current server state.

### Incremental label edits

`edit --add-label` / `--remove-label` compute the new label set from the **local cache**, then send it as a full replace. If the cache is behind the server (a label was added from another client since your last `sync`), that label isn't in the cache and would be dropped. Run `todoist-cli sync` first if you're unsure the cache is current. `edit -l` replaces the whole set from your input and is unaffected.

## Shell integration

### Composing with `pick`

`tdc pick` fuzzy-finds a task and prints its ID — compose it with any command that accepts `<task>`:

```sh
tdc done $(tdc pick)               # complete a task
tdc show $(tdc pick)               # show details
tdc cp $(tdc pick)                 # copy URL
tdc edit $(tdc pick) -D tomorrow   # reschedule
tdc pick -l urgent                 # pick from urgent tasks only
```

### Alias

```sh
alias tdc='todoist-cli'
```

The examples use `tdc` because the [official CLI](https://github.com/Doist/todoist-cli) installs a `td` command.

### Shell completion

**Zsh** (`~/.zshrc`):
```sh
source <(todoist-cli completion zsh)
```

**Bash** (`~/.bashrc`):
```sh
source <(todoist-cli completion bash)
```

**Fish** (`~/.config/fish/config.fish`):
```sh
todoist-cli completion fish | source
```

Or persist fish completions:
```sh
todoist-cli completion fish > ~/.config/fish/completions/todoist-cli.fish
```

### Prompt integration

`tdc context` outputs `id<TAB>name` when a project is active, nothing otherwise. Always exits 0.

**Starship** (`~/.config/starship.toml`):
```toml
[custom.todoist]
command = "todoist-cli context | cut -f2"
when = 'todoist-cli context | grep -q .'
format = "[✔ $output]($style) "
style = "fg:#8ec07c"
```

**Plain zsh** (`.zshrc`):
```zsh
_todoist_context() {
  local ctx=$(todoist-cli context 2>/dev/null | cut -f2)
  [[ -n "$ctx" ]] && print -n "%F{green}[✔ $ctx]%f "
}
RPROMPT='$(_todoist_context)'"$RPROMPT"
```

### Auto-sync on shell start (optional)

```sh
# ~/.zshrc
_todoist_bg_sync() {
    todoist-cli sync &>/dev/null &!
}
add-zsh-hook precmd _todoist_bg_sync
```

## Data

All data is stored in `~/.local/share/todoist-cli/` (XDG-compliant, override with `$XDG_DATA_HOME`):

- `todoist-cli.db` — SQLite cache (tasks, projects, labels, sections)
- `state.json` — active project context

The database is a read-through cache. Deleting the directory and running `tdc sync` is always safe — nothing is lost.

## Testing against the live API

`make test` runs offline against a stubbed API. `make test-live` runs the CLI end to end against the real Todoist API and needs two throwaway free accounts — never your real one, the tests create and delete data:

1. Create accounts A and B.
2. In A, create a project named `tdc-live-shared` and share it with B; accept the invite in B.
3. Export both API tokens (Settings → Integrations → Developer) and run:

```sh
TODOIST_TOKEN_A=… TODOIST_TOKEN_B=… make test-live
```

Each run works in its own `tdc-live-*` project and deletes it afterwards; leftovers from an aborted run are removed on the next one.

## Support

[![GitHub Sponsors](https://img.shields.io/github/sponsors/nyactl?style=flat&logo=github&label=Sponsor)](https://github.com/sponsors/nyactl)

If this tool saves you time, consider sponsoring — it helps keep the project maintained.
