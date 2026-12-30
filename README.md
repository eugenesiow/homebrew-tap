# eugenesiow/homebrew-tap

Homebrew formulae for [TritanDB](https://github.com/eugenesiow/tritandb-kt), the
high-performance time-series database in Rust.

## Install

```sh
brew install eugenesiow/tap/tritandb
```

This installs the `tritan-server` binary, a static build from the
[GitHub Releases](https://github.com/eugenesiow/tritandb-kt/releases), for macOS (Apple Silicon
and Intel) and Linux (x86_64 and arm64, with Homebrew on Linux).

## Run it as a service

```sh
brew services start tritandb
```

It listens on `127.0.0.1:8086` and stores data in `$(brew --prefix)/var/tritandb`. Logs go to
`$(brew --prefix)/var/log/tritandb.log`. Stop it with `brew services stop tritandb`.

To run it in the foreground instead:

```sh
tritan-server --dir ./data --listen 127.0.0.1:8086
```

`tritan-server --help` lists every option. The
[TritanDB README](https://github.com/eugenesiow/tritandb-kt#readme) shows how to write and query
data.

## How this tap is updated

Don't edit `Formula/tritandb.rb` by hand. Each TritanDB release regenerates it from
[`packaging/homebrew/tritandb.rb.in`](https://github.com/eugenesiow/tritandb-kt/blob/master/packaging/homebrew/tritandb.rb.in)
with that release's checksums, and pushes it here (the `after-release` workflow in
tritandb-kt). To change the formula, change the template there.
