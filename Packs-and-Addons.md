# Packs and Addons

## Create a repo

```sh
cd <parent dir>
pamm_cli init          # prompts for name and description, creates ./<name>/
```

## Add a pack

Run in the repo root:

```sh
pamm_cli pack add
```

It prompts for:
- **Name**: unique, not a [reserved name](Repository-Layout#reserved-names).
- **Description**.
- **Client params**: default `-noSplash -skipIntro`, space-separated.
- **Parent pack**: optional, ESC to skip.
- **CDLC**: optional, ESC to skip. See [CDLC](#cdlc).

This creates `<pack>/pack.config.json`, `<pack>/addons/` and `<pack>/mpmissions/`, and adds the pack to `repo.config.json`.

## Add addons

1. Copy the addon folder into `<pack>/addons/`.
2. **The folder name must start with `@`**, e.g. `@ace`, `@cba_a3`. Folders without `@` are ignored by indexing and never reach clients.
3. Keep the standard addon structure: `addons/*.pbo`, `keys/*.bikey`, and optionally `mod.cpp`/`meta.cpp`.
4. Run `pamm_cli build`.

Build adds the addon to `pack.config.json` as required (`is_optional: false`).

```
<pack>/addons/
├── @ace/
│   ├── addons/*.pbo
│   ├── keys/ace_3.x.bikey
│   └── mod.cpp
└── @cba_a3/
```

## Update an addon

Replace the files in place, then run `pamm_cli build`. Only changed files are re-indexed. Clients download only the changed parts (delta patching of PBOs).

## Remove an addon

Delete the folder, then run `pamm_cli build`. The entry is removed from `pack.config.json`.

## Optional addons

Set `"is_optional": true` for the addon in `<pack>/pack.config.json`, then run `pamm_cli build`.

- Players choose whether to enable it (GUI, or `pamm_cli optionals toggle <pack>`).
- Optional addons are **not** loaded on the game server by `deploy`.

## Workshop addons

Addons from the Steam workshop can be part of a pack without being served from `www/`. Players subscribe to them on the Steam workshop, and pamm loads them from Steam's workshop folder.

1. Add the addon to `<pack>/addons/` like any other addon. The game server loads it from there on deploy.
2. Run `pamm_cli build`, so the addon shows up in `pack.config.json`.
3. Set `"workshop_id"` for the addon to its workshop ID (the `id=` in the workshop URL):
   ```json
   "@cba_a3": { "is_optional": false, "workshop_id": "450814997" }
   ```
4. Run `pamm_cli build` again. The addon is left out of `www/` and the published indexes.

For players:
- Syncing lists every workshop addon they are missing, with a link to subscribe (CLI and GUI).
- A pack with a missing workshop addon shows as not up to date.
- Launching fails until every workshop addon of the pack is found.

Workshop addons can be optional too: set `is_optional` as usual.

## CDLC

Set `enabled_cdlc` in `pack.config.json`, or pick one in `pack add`.

- Players load the CDLC when launching the pack. Players who don't own it get the CDLC's compat mod from the Steam workshop loaded instead. Like a [workshop addon](#workshop-addons), they are pointed at it when syncing if they haven't subscribed.
- On deploy, the CDLC is added to the server's `-mod` parameter.

## Parent packs

Set `"parent": "<pack>"` in `pack.config.json`, or pick one in `pack add`.

- The child gets all of the parent's addons, recursively up the chain.
- On deploy, the parent's missions are included too.
- Typical setup: one `core` pack, plus small event packs with `core` as their parent.
- Avoid cycles.

## Missions

Put mission files (`*.pbo`) in `<pack>/mpmissions/`. They are not published to clients; they are only linked into the game server by [deploy](Deploying-to-a-Game-Server).

## Icons and banners

1. Put the image files in `<repo>/media/`.
2. Reference them by file name in `customization` in `repo.config.json` or `pack.config.json`.
3. Run `pamm_cli build`.

## Remove a pack

1. Remove the name from `packs` in `repo.config.json`.
2. Delete the `<pack>/` folder.
3. Run `pamm_cli build`. Stale `www/<pack>/` is removed.

Make sure no other pack uses it as `parent`.
