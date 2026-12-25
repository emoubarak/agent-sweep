# agent-sweep

<p align="center"><img src="docs/banner.svg" alt="agent-sweep: clear what coding agents and browser automation leave behind" width="640"></p>

[![tests](https://github.com/emoubarak/agent-sweep/actions/workflows/test.yml/badge.svg)](https://github.com/emoubarak/agent-sweep/actions/workflows/test.yml)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![No dependency](https://img.shields.io/badge/dependencies-none-brightgreen)

**Free the memory and `/tmp` space that dead headless browsers and old agent sessions still hold on your Linux machine.**

- **It lists first.** Nothing is stopped or deleted until you add `--apply` or enable the timers.
- **It spares what is in use.** Active session folders, browsers with a live parent and profiles under `~/.config` are [not touched](#what-is-never-touched).
- **It stays local.** One Python file reading `/proc`: no network, no account, no model.

```text
$ agent-sweep ram
[dry run] orphaned browser: pid 41213, 9 processes, 0.14 GB, profile /tmp/pw-4f2a
[dry run] idle session folder: /tmp/claude-1000/-home-ada-app/2f6c... (212 MB)
[dry run] total: 0.35 GB (RAM, swap and temp files)
$ agent-sweep tmp
[dry run] stale file: /tmp/export-ada.csv
[dry run] 1 files, 0.0 MB; 0 empty folders
```

(Illustrative output with made-up values.)

## Install

Linux, Python 3.11 or later, no dependencies.

```sh
git clone https://github.com/emoubarak/agent-sweep
mkdir -p ~/.local/bin
ln -s "$PWD/agent-sweep/agent-sweep" ~/.local/bin/agent-sweep
agent-sweep install     # writes the commented config and the systemd user units, enables nothing
agent-sweep doctor
agent-sweep ram         # lists, stops nothing
agent-sweep tmp
```

`~/.local/bin` must be on your `PATH`. Update with `git pull`.

## What it does

Clears what coding agents and browser automation leave behind on a Linux machine: headless browsers whose script died, helper daemons with nothing to talk to, and session scratch folders and temp files that stay in `/tmp`, which on many distributions is held in RAM.

For people who run coding agents or browser automation for days on the same machine.

## Use

Both commands only list what they would do. Add `--apply` to do it (`tmp --apply` then prints counts, not every file).

| Command | What it removes |
|---|---|
| `ram` | Orphaned Chrome or Chromium started with `--headless` or `--remote-debugging-port`, older than 2 hours, with no DevTools client connected (and its profile if it is in `/tmp`). Daemons you declare, when their browser no longer answers. Agent session folders idle for 48 hours. |
| `tmp` | Your files in `/tmp` untouched for 6 hours (`--hours N`) that no process of yours holds open, then empty folders. Browsers left by a finished agent session. |

To run them on a timer (`ram` every 15 minutes, `tmp` every hour). The timers run with `--apply`, so read a dry run first:

```sh
agent-sweep install --enable
```

`agent-sweep uninstall` removes the units it wrote; a unit you edited is kept. `agent-sweep status` shows their state.

## What is never touched

- A browser whose parent process is alive, or that is the main process of a systemd service.
- A browser whose profile is under `~/.config`, `~/.var`, `~/snap` or a path you add.
- Anything inside a session folder that is still active: a recently changed file, a process working there, or a recent transcript (subagent ones included) named after the folder or mentioning its path. The folder is judged as a whole, so old notes in a live session stay. A folder with no transcript of its name waits at least `sessions.idle_hours` (48), even under `tmp`.
- Other users' processes and files.

## Configuration

`~/.config/agent-sweep/config.toml`, or `config.toml` in the folder `AGENT_SWEEP_HOME`, or the file named by `AGENT_SWEEP_CONFIG`. See [docs/instance.md](docs/instance.md).

## Scope

- Owns the clean-up of leftovers of the current user: orphaned automation browsers, declared helper daemons, idle agent session folders and stale files in the temp folder.
- Leaves services to systemd and containers to their engine. Does not manage other users' processes or files (see [What is never touched](#what-is-never-touched)).
- Works with Claude Code's session folders and transcripts if present. Without them, the browser and temp file cleanup still runs.
- Works with systemd if present: timers, and a check that spares a service's main process. Without `systemctl`, run it by hand; that check is skipped, so read the dry run first.

## Data sources

Local only, no network, no account, no model.

- Running processes, open files and TCP connections: local `/proc`.
- Service main PIDs: local `systemctl show`.
- Temp files and session folders: local files under `/tmp` (configurable).
- Session activity: local agent transcripts (`.jsonl`), searched for session folder paths.
- Helper daemons: their environment variables, and a connection test on `127.0.0.1`.

## Works with

- Any coding agent that keeps transcripts in a folder: list it in `sessions.transcripts`. The default is Claude Code's, and so is the session folder layout (`sessions.root`).
- The saddlery installer, if you use it: it reads `tool.toml`. Without it, nothing changes.

## Tests

```sh
python3 -m unittest discover -s tests
```

They use a temporary root and fake processes with a unique name. The orphan tests are skipped where orphaned processes are adopted by something other than init or `systemd --user`.

## Design

One Python file reading `/proc`. "Orphaned" is decided from the parent process, not from age or CPU use. A service's main process also has systemd as parent, so it is checked against the unit's `MainPID`.

## Known limits

- A browser you start on purpose with `nohup` or `setsid`, headless, with no client connected, looks orphaned. Protect its profile path or run it as a service.
- Any file in `/tmp` older than the limit and not held open goes, whoever in your session wrote it. Run without `--apply` first.
- Open files and working directories are only visible for your own processes.
- A session that stays silent longer than the delay, with no process in its folder, counts as finished. Transcripts kept outside `~/.claude/projects` must be listed in the config.
- The session layout is Claude Code's (`/tmp/claude-<uid>/<project>/<session>/`); other agents need their paths in the config.

## License

MIT
