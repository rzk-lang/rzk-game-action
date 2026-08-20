# rzk-game-action

A GitHub Action that turns an [Rzk-game](https://github.com/rzk-lang/rzk-game) repo's data into a playable static site, so a game-project repo needs no Haskell toolchain — only its `game.yaml` and level files.

```yaml
# .github/workflows/deploy.yml in a game repo (e.g. rzk-lang/yoneda-game)
name: Deploy
on:
  push: { branches: [main] }
  workflow_dispatch:
permissions:
  contents: write
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: rzk-lang/rzk-game-action@v1
        with:
          game: game/game.yaml      # default
          engine-version: v0.1.0    # which rzk-game release to use
      - uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./public
```

The action fetches a pinned [`rzk-game`](https://github.com/rzk-lang/rzk-game) release — the engine (`app.wasm` + JS glue + static assets) and the native `rzk-game-bundle` — runs the bundler over the repo's `game/`, and assembles `./public` (engine + the freshly built `game.json`). The release artifacts are produced by `.github/workflows/release.yml` in the rzk-game repo.

The bundler is run with `RZK_GAME_SOURCE` set to the building commit, which it records in `game.json`. The game shows it in its footer and includes it in a crash report, so a report names the content it came from. Only CI knows this, so a bundle built locally carries nothing and the game says nothing. Engines older than v0.7.0 ignore the field.

## Inputs

| Input | Default | Description |
|---|---|---|
| `game` | `game/game.yaml` | Path to the game's table of contents. |
| `output-dir` | `public` | Directory to assemble the static site into. |
| `engine-version` | `latest` | The rzk-game release tag to fetch (e.g. `v0.1.0`), or `latest`. |
| `engine-repo` | `rzk-lang/rzk-game` | The repository publishing the release artifacts. |

It outputs `site` — the assembled directory — which you hand to a deploy step such as [`peaceiris/actions-gh-pages`](https://github.com/peaceiris/actions-gh-pages).

## Design decisions

- **The engine is fetched at runtime, not baked into the action.** A game repo pins its engine through `engine-version`, so a game's engine version is decoupled from the action's own version. The trade-off is one release download per build.
- **The bundler ships as a prebuilt `linux-x64` binary.** It is the only native piece the action needs; running it avoids any Haskell toolchain in the consumer repo. It is built with a stock ghcup GHC (not nix), so it records the standard ELF interpreter and links only the system glibc libraries present on GitHub-hosted `ubuntu` runners — the supported target. (A nix-built binary records a `/nix/store` interpreter and fails to execute on a vanilla runner.) The bundler has no `rzk` dependency, so it is small and quick to build.
- **A container action is deferred.** Packaging the bundler in a Docker image was considered, for portability across arbitrary (non-ubuntu, non-x64) runners. A prebuilt glibc binary on the supported ubuntu runners is simpler and adds no registry infrastructure. A static (musl) bundler or a prebuilt image can replace it later without changing the consumer interface.

## Status

The action is in place; first end-to-end validation runs against the first tagged `rzk-game` release. See `rzk-lang/yoneda-game` for a minimal consuming game.
