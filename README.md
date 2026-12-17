# pridkett/homebrew-tap

Homebrew formulae for [Patrick Wagstrom](https://github.com/pridkett)'s tools.

```bash
brew install pridkett/tap/slidepack
brew install pridkett/tap/ghostty-tap
```

`brew` expands `pridkett/tap` to this repository, so no explicit `brew tap` is
needed.

## Formulae

| Formula | What it is |
|---|---|
| [`slidepack`](https://github.com/pridkett/slidepack) | Packs a presentation directory into a single self-contained HTML file, and expands it back again. |
| [`ghostty-tap`](https://github.com/pridkett/ghostty) | Fork of the Ghostty terminal for macOS that plays Terminal Audio Protocol sound. Builds from source. |

## How these are maintained

Except for `ghostty-tap`, formulae here are **generated, not hand-edited**. Each project's release
workflow renders its formula from a template in its own repository and pushes
the result here after a tagged release has been published and verified. Edits
made directly in this repository will be overwritten by the next release.

For `slidepack`, the template lives at
[`.github/homebrew/slidepack.rb.tmpl`](https://github.com/pridkett/slidepack/blob/main/.github/homebrew/slidepack.rb.tmpl)
and is rendered by
[`scripts/render-formula.sh`](https://github.com/pridkett/slidepack/blob/main/scripts/render-formula.sh).

### `ghostty-tap`

This formula is edited here by hand. To release a new version:

1. In `pridkett/ghostty`, tag the commit `tap-vX.Y.Z` and push the tag. Don't use
   a plain `vX.Y.Z` tag, which starts Ghostty's own release workflow.
2. In `Formula/ghostty-tap.rb`, change the tag in `url`, and set `sha256` to the
   output of
   `curl -fsSL https://github.com/pridkett/ghostty/archive/refs/tags/tap-vX.Y.Z.tar.gz | shasum -a 256`.
3. If Ghostty's version in `build.zig.zon` has changed, update `1.4.1` in the
   formula to match.
