---
description: Moved. Folder-jump aliases now live in the shell-aliases plugin; use z-aliases (or bash-aliases for command shortcuts).
---

# Moved to the `shell-aliases` plugin

Since 2026-11-30, shortcuts for jumping to a filesystem path are handled by the **`shell-aliases`**
plugin (https://github.com/danielrosehill/Shell-Aliases-Plugin):

- `shell-aliases:z-aliases`: name a folder and reach it with `z <name>` (zoxide + zalias). Preferred
  over `alias foo='cd /path'`: fuzzy matching, frecency, one listable place.
- `shell-aliases:bash-aliases`: a plain `~/.bash_aliases` alias, if the user specifically wants one.
- `shell-aliases:setup`: installs zoxide and zalias first if `z-aliases` finds them missing.

Install: `claude plugins install shell-aliases@danielrosehill`. Load and follow the matching skill.
