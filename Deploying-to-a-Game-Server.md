# Deploying to a Game Server

`deploy` sets up a dedicated Arma 3 server to run one pack from the same repo. Players download from `www/`, and the server loads the same files straight from the repo source.

## Prerequisites

- The server repo is on the same machine as the Arma server.
- `server_dir` is set in [`server.config.json`](Configuration-Files#serverconfigjson).
- `<server_dir>/keys/` and `<server_dir>/mpmissions/` exist.
- Run on Linux (or Windows with symlink permissions).

## Usage

Run in the repo root (key paths are resolved against the current directory):

```sh
pamm_cli deploy <pack>
```

## What it does

1. **Links the repo**: `<server_dir>/pamm/<repo name>` → repo root. `<repo name>` is `name` from `repo.config.json`.
2. **Resolves addons**: the pack's non-optional addons plus all parent packs' non-optional addons. [Workshop addons](Packs-and-Addons#workshop-addons) are loaded from the repo too, like every other addon.
3. **Links keys**: every `@addon/keys/*.bikey` → `<server_dir>/keys/`. Existing links with the same name are replaced. Old keys are **not** removed.
4. **Links missions**: removes every symlink in `<server_dir>/mpmissions/` that points into this repo, then links all files from `<pack>/mpmissions/` and from parent packs. Missions not managed by pamm are left alone.
5. **Builds the mod parameter**, with paths relative to `server_dir`:
   ```
   "-mod=pamm/<repo name>/<pack>/addons/@ace;pamm/<repo name>/core/addons/@cba_a3"
   ```
   If the pack has `enabled_cdlc`, its folder (e.g. `gm`) is appended.
6. **Renders script templates**. Each output file is overwritten and made executable.
7. **Runs `post_deploy_commands`** in order. It stops at the first one that fails.
8. If `file_owner_uid` or `file_group_gid` is set (Unix), it sets ownership on the created links and scripts.

Deploy does not build. Run `pamm_cli build` separately.

## Script templates

`script_templates` maps output path → template text. Placeholders:

| Placeholder | Replaced with |
|---|---|
| `{MOD_LAUNCH_PARAM}` | The quoted `"-mod=..."` parameter. A warning is logged if it's missing. |
| `{DEPLOYED_PACK}` | Pack name. |
| `{DATESTAMP}` | Deploy date, `YYYY-MM-DD` (UTC). |

Example:

```json
"script_templates": {
  "/srv/arma3/start.sh": "#!/bin/sh\ncd /srv/arma3\n# {DEPLOYED_PACK} @ {DATESTAMP}\nexec ./arma3server_x64 -config=server.cfg {MOD_LAUNCH_PARAM}\n"
}
```

The template is stored inline as a JSON string, so use `\n` for line breaks and escape `"` as `\"`.

## Typical flow

```sh
cd /srv/pamm/MyCommunity
# update addons / missions
pamm_cli build
pamm_cli deploy event_x     # e.g. with post_deploy_commands: ["systemctl restart arma3"]
```
