# Building and Hosting

## Build

Run in the repo root:

```sh
pamm_cli build                  # all packs
pamm_cli build <pack>           # one pack only
pamm_cli build --copy           # copies instead of symlinks
pamm_cli build --force-refresh  # ignore index cache, re-hash everything
pamm_cli build --silent         # minimal output
```

Build does the following:
1. Links (or copies) `<pack>/addons/` and `<pack>/pack.config.json` into `www/<pack>/`. [Workshop addons](Packs-and-Addons#workshop-addons) are left out.
2. Indexes every `@` addon (cached in `<pack>/addons/.cache/`, keyed on size and mtime) and writes `www/<pack>/indexes/`, again without workshop addons.
3. Syncs the `addons` list in `pack.config.json` with the folders on disk.
4. Publishes `repo.config.json`, `version.pamm` and `media/`.
5. Removes stale entries from `www/`: deleted packs, deleted files, v1 leftovers.

**Rebuild after every change**: addons, configs or media.

## Symlink vs copy

| Mode | Use when |
|---|---|
| Symlink (default) | Fastest, no extra disk use. The web server must follow symlinks. Symlinks are relative, so the repo folder can be moved. |
| `--copy` | The web server can't follow symlinks, `www/` is on another filesystem, or you're on Windows without Developer Mode. |

## Hosting

- Point the web server's document root at `<repo>/www/`, **never** at `<repo>/`. Otherwise `server.config.json` gets exposed.
- The server must support **HTTP range requests, including multiple ranges per request**. Tested with Caddy.
- Players add the repo using the URL of `www/`, e.g. `https://mods.example.com/`.

Example Caddyfile:

```
mods.example.com {
    root * /srv/pamm/MyCommunity/www
    file_server
}
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| Clients say the remote is outdated or not rebuilt | Run `pamm_cli build` after the migration. |
| Addon missing on clients | Folder name doesn't start with `@`, or you didn't rebuild. |
| Players can't launch, "Could not find addon ... (workshop item ...)" | They haven't subscribed to a workshop addon yet, or Steam hasn't finished downloading it. Syncing lists the links. |
| Index seems wrong | `pamm_cli build --force-refresh`. |
| 404 on addon files | The web server isn't following symlinks: enable it or use `--copy`. |
