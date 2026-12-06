# homebrew-sevenzip

A Homebrew tap with one formula, `sevenzip`: the same 7-Zip as homebrew-core's `sevenzip`, built with the RAR decoder so that `7zz x archive.rar` works.

## Why this exists

homebrew-core's `sevenzip` formula deletes the unRAR sources (`rm_r(Dir["CPP/7zip/Compress/Rar*"])`) and builds with `DISABLE_RAR_COMPRESS=1`. The resulting `7zz` still recognises RAR archives and lists their contents, because the archive handler is built, but it has no decompression codecs, so extraction fails with:

```
ERROR: Unsupported Method : ...
```

This tap builds the same upstream source without those two changes.

## Install

```sh
brew uninstall sevenzip                      # the two formulae install the same executables
brew install suiboli314/sevenzip/sevenzip
```

It builds from source (a few minutes, needs the Xcode Command Line Tools). There are no bottles. `brew upgrade` follows the tap as it syncs with homebrew-core.

To switch back: `brew uninstall sevenzip && brew install sevenzip`.

## How the sync works

`.github/workflows/sync.yml` runs daily (and on demand):

1. `scripts/sync_formula.py` downloads homebrew-core's current `sevenzip.rb` and rewrites it: renames it to `sevenzip`, drops the bottle block, drops the unRAR removal and the `DISABLE_RAR*` make flag, adds `conflicts_with "sevenzip"`, and adds a build-time check that the RAR decoder was actually compiled.
2. If `Formula/sevenzip.rb` changed, the workflow builds and tests it on a macOS (Apple silicon) runner.
3. Only if that passes is the new formula committed to `main`.

Because the formula is derived from upstream rather than copied, version bumps, new checksums and build-recipe changes come along automatically. If upstream changes in a way the script does not recognise, the script exits with an error instead of writing a formula that might lack RAR support. The run is then marked failed, GitHub emails you, and the last good formula stays in place.

Run it by hand: Actions tab -> "Sync with homebrew-core" -> Run workflow. Or locally: `python3 scripts/sync_formula.py`.

`Formula/sevenzip.rb` is generated. Edit the script, not the formula.

## Licensing note

The unRAR code in 7-Zip is under the LGPL plus the "unRAR restriction" (it must not be used to build a RAR-compatible compressor). 7-Zip only uses it to extract, and the official 7-Zip builds include it. Homebrew leaves it out as non-free. This tap compiles it on your own machine.

This tap was built for my own use. I'm sharing it as-is, without warranty or support, and it is not an official 7-Zip or Homebrew project. It publishes no binaries, only the recipe to build them locally. If you plan to redistribute binaries built from it, read 7-Zip's license first.
