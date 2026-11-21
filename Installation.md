# Installation

Download from [GitHub Releases](https://github.com/Perondas/pamm/releases).

| Platform | CLI | GUI |
|---|---|---|
| Linux | `.deb`, `.rpm`, `.tar.gz` | bundle |
| Windows | `.zip` | bundle |

- The CLI binary is `pamm_cli`.
- Admins need the CLI: `init`, `pack add`, `build` and `deploy` are CLI-only.
- Run `pamm_cli --help` or `pamm_cli <command> --help` for flags. The `.deb` and `.rpm` packages also install man pages.

## Building from source

```sh
cargo build --release -p pamm_cli   # -> target/release/pamm_cli
```
