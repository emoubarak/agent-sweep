# Settings

Nothing is required. `~/.config/agent-sweep/config.toml` (or the file named by `AGENT_SWEEP_CONFIG`) replaces the defaults key by key. A list replaces the default list, so repeat the entries you want to keep. `{uid}` and `~` are expanded.

```toml
[browsers]
names = ["chrome", "chrome-headless-shell", "headless_shell", "chromium", "chromium-browser"]
min_age_minutes = 120
keep_profiles = ["~/.config", "~/.var", "~/snap"]   # never touched

[sessions]
root = "/tmp/claude-{uid}"
project_globs = ["-*", "s"]
transcripts = ["~/.claude/projects"]                 # add the folder of each other agent profile
idle_hours = 48

[tmp]
root = "/tmp"
idle_hours = 6
keep = ["*/.X11-unix/*", "*/.ICE-unix/*", "*/tmux-*", "*.lock"]

# Helper daemons to stop when the browser they drive is gone (none by default).
[[daemons]]
arg = "browser_harness.daemon"   # an argument that identifies the daemon
url_env = "BU_CDP_URL"           # environment variable holding its DevTools URL
name_env = "BU_NAME"             # optional, shown in the report
```

`CLAUDE_CONFIG_DIR/projects` is added to the transcript folders when that variable is set. A timer does not inherit it: list those folders in `transcripts`.
