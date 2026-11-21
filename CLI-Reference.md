# CLI Reference

Global: `--log-level <info|debug|error|...>`. Every command has `--help`.

## Admin commands

Run in the server repo root (except `init`).

| Command | Description |
|---|---|
| `init` | Create a new server repo in a new folder in the current directory (interactive). |
| `pack add` | Register a new pack (interactive). |
| `build [pack] [--copy\|--symlink] [-f\|--force-refresh] [-s\|--silent]` | Build `www/`. See [Building](Building-and-Hosting). |
| `deploy <pack>` | Deploy a pack to the game server. See [Deploying](Deploying-to-a-Game-Server). |

## Client commands

For testing your repo as a player.

| Command | Description |
|---|---|
| `init-remote <url>` | Create a client repo from a remote `www/` URL. |
| `sync <pack> [-f] [-y] [-s]` | Download or update a pack and its parents. Lists the [workshop addons](Packs-and-Addons#workshop-addons) that still need subscribing to. |
| `sync-this-only <pack>` | Legacy: sync without parents. |
| `launch <pack> [--no-optionals] [--launch-type <steam\|file>]` | Launch Arma with the pack. `file` (start the executable directly) is Windows only. |
| `status [pack]` | Show local repo status, or details about one pack. |
| `pack clear <pack>` | Delete a pack's downloaded content from disk. |
| `optionals toggle <pack>` | Enable or disable optional addons. |
| `externals ...` | Manage external (non-repo) addons. |
| `local ...` | Manage local packs. |
| `linux ...` | Linux only: Steam/Proton setup and tools. |
