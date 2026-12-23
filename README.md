# hq 🏰

One alias to rule them all. Everything you've set up on this Mac, in one place, so nothing gets lost. Needs `uv` and `fzf`.

    hq                  pick anything and go
    hq ls               everything at a glance (exits 1 if something needs a look)
    hq logs <name>      watch a background helper's log
    hq restart <name>   restart (or start) a background helper

## What it shows

- **🧰 Your tools**: projects you run by typing a command. hq finds the command by itself: one on your PATH that links into the project (say, from `npm link`), or an alias in `~/.zshrc` that points into it.
- **📱 Your apps**: projects you open, or that run by themselves: ones with a Mac app of the same name in `/Applications`, web pages (an `index.html` and no command; `⏎` opens its GitHub Pages address, or its custom domain from `CNAME`), and ones that are only a background helper with no command.
- **✻ Claude skills & plugins**: projects with a `.claude-plugin/plugin.json`, a `SKILL.md`, or skills in `skills/*/SKILL.md`. Claude Code loads these itself, so `⏎` opens the folder.

  All three sections cover every project in `~/code` (and in folders of tools like `~/code/tools`). Each shows what it is (the first line of its README), how to start it, its background helpers, when you last committed and any uncommitted changes.
- **🤖 Background helpers**: every launchd job in `~/Library/LaunchAgents`, named after the project it belongs to. Each one shows whether it's running, when it runs and the last thing it logged. 🟢 fine, 🟡 stopped, 🔴 needs a look, ⚪ ignored.
- **🌐 Running servers**: dev servers you've left running (Python, Node and friends listening on a port), with the folder each one is serving and how long it's been up.
- **⚡ Shortcuts**: your other aliases from `~/.zshrc`, each with the comment above it as its description. hq flags any alias that points at something that no longer exists.

## Keys in the picker

| Key | Tool / app | Helper | Server | Shortcut |
| --- | --- | --- | --- | --- |
| `⏎` | start it (or open the page) | watch its log | open in browser | run it |
| `^R` | | restart | | |
| `^X` | | stop (asks first) | stop (asks first) | |
| `^E` | open folder | open folder | open folder | jump to its line in `.zshrc` |

Type to search everything at once; `esc` to leave. The preview on the right shows details and recent log lines.

## Settings

Nothing to set up: hq finds everything on whichever Mac it runs on. To tweak it, make `~/.config/hq/config.toml` (or point `HQ_CONFIG` somewhere else):

```toml
code = "~/projects"               # where your projects live (default ~/code)
skip = ["archive"]                # folders in it that aren't tools
quiet = ["com.example.cleanup"]   # background jobs to list but never count as a problem

[icons]                           # an emoji for a project; the rest get a random (but always the same) one
myapp = "🌞"
```
