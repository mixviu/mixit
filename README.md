# mixit

`mixit` is a single static Linux binary of [Mix](https://github.com/mixviu/mixviu),
MixViu's shell and scripting language, with the MixViu setup scripts built in.
It runs on any recent Linux, x86_64 or aarch64, with no installed libraries.

```sh
chmod +x mixit-VERSION-x86_64-linux
sudo ./mixit-VERSION-x86_64-linux try
```

See [Try MixViu](https://mixviu.ai/try/) for what `try` does.

## How it is built

This repository holds no Mix source of its own yet. `mixviu/` is a git
submodule pinned to a [mixviu/mixviu](https://github.com/mixviu/mixviu) commit,
and the GitHub workflow builds its `mix` engine with the `quickstart` feature:

```sh
cargo build --release --locked -p mix --bin mix --features quickstart \
  --target x86_64-unknown-linux-musl   # or aarch64-unknown-linux-musl
```

with `RUSTFLAGS="-C target-feature=+crt-static"`, natively on GitHub's x86_64
and arm runners. Each binary is checked to have no program interpreter and no
shared libraries, and to run `--version`.

A `v*` tag makes a draft release with both binaries, `SHA256SUMS` and a GitHub
build-provenance attestation for each binary. Verify a download with:

```sh
sha256sum -c SHA256SUMS --ignore-missing
gh attestation verify mixit-VERSION-x86_64-linux --repo mixviu/mixit
```

Each MixViu release bumps the submodule to its release commit and tags
`mixit` with the same version.

## Plans

Later, mixit becomes a thin crate of its own on top of `mix-shell`, with its
setup scripts (`try`, `check`, `install`, `doctor`) living here so they can
change without a MixViu release.

## Licence

MIT or Apache-2.0, at your option: [LICENSE-MIT](LICENSE-MIT),
[LICENSE-APACHE](LICENSE-APACHE).
