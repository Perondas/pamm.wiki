# pamm wiki

Admin guide for hosting a pamm mod repository.

pamm is an ARMA 3 mod manager for communities that host their own mods. An admin maintains a **server repo**, builds it into `www/`, and serves `www/` over HTTP. Players sync from that URL with the pamm GUI or CLI.

## Pages

1. [Installation](Installation)
2. [Repository Layout](Repository-Layout)
3. [Configuration Files](Configuration-Files)
4. [Packs and Addons](Packs-and-Addons)
5. [Building and Hosting](Building-and-Hosting)
6. [Deploying to a Game Server](Deploying-to-a-Game-Server)
7. [CLI Reference](CLI-Reference)

## Quick start

```sh
mkdir repos && cd repos
pamm_cli init                 # creates <repo name>/
cd <repo name>
pamm_cli add-pack             # creates <pack>/addons and <pack>/mpmissions
cp -r /path/to/@ace <pack>/addons/
pamm_cli build                # writes www/
# serve <repo>/www/ over HTTP, give players the URL
```
