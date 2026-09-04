# Omarchy Shell: Bar, Plugins, and Idle

Read this before changing the status bar, notifications, shell plugins,
widgets, or idle/lock behavior.

The bar, notification daemon, settings panel, and assorted overlays all run
inside a single long-running Quickshell process (`omarchy-shell`).

```
~/.config/omarchy/shell.json             # User overrides: bar, plugins, idle
~/.config/omarchy/plugins/<plugin-id>/   # User-owned shell plugins
$OMARCHY_PATH/config/omarchy/shell.json  # Canonical defaults
```

The shell hot-reloads `shell.json` on save — no restart needed for layout
changes. `idle.screensaver` and `idle.lock` are seconds since user idle began.

**Commands:** `omarchy restart shell`, `omarchy refresh shell`

## Bar Layout

Use the `omarchy bar` group to move and manage widgets:

```bash
omarchy bar move omarchy.clock --section right
```

For layout edits beyond what the commands cover, edit the bar configuration
in `~/.config/omarchy/shell.json`; it hot-reloads on save.

## Customizing Built-In Plugins and Widgets

To customize a built-in bar widget, never edit `$OMARCHY_PATH/shell/plugins/`.
Clone it into the user plugin directory instead:

```bash
omarchy plugin clone omarchy.workspaces
# Then edit ~/.config/omarchy/plugins/<username>.workspaces/.
```

Cloning switches the bar to the cloned copy (e.g. `<username>.workspaces`),
which is yours to edit and survives updates.

## Applying a Plugin Code Change

Saving a QML file under `~/.config/omarchy/plugins/` logs a reload:

```
DEBUG qml: Local plugin changed, reloading: <plugin-id>
```

That line does not mean the change is on screen. The plugin *definition* is
reloaded, but an already-constructed panel or widget instance keeps running the
code it was built from. `omarchy-shell shell rescanPlugins` behaves the same
way. To load edited QML, restart the shell:

```bash
omarchy restart shell
```

It is cheap and non-destructive — the whole shell reloads from disk. Restart
before drawing conclusions about a plugin's behavior, or you risk debugging a
bug that is already fixed.

QML errors are silent: nothing raises, no exit code changes, and a plugin that
fails to load simply does not appear. Check the log after a restart:

```bash
grep -iE "error|warn" /run/user/$UID/quickshell/by-id/*/log.log | tail -20
```

`shell.json` does hot-reload on save; plugin code is a separate mechanism.

## Idle and Lock

Set `idle.screensaver` and `idle.lock` in `~/.config/omarchy/shell.json`,
in seconds since user idle began. Example: "lock after ten minutes" means
setting `idle.lock` to `600`.
