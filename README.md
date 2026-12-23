# trout-hello

A tiny demo package for the [`trout:public`](https://github.com/petal-labs/trout-index)
registry. It shows a package with verified contracts, tests and a signed, trusted-publishing
release.

```trout
clamp(42, 0, 10) == 10
bump(41) == 42
```

Releases are published by pushing a `v*` tag; `.github/workflows/publish.yml` builds,
checks, signs (Sigstore) and releases the package, and the index admits it.

Licensed under either of Apache License, Version 2.0 (`LICENSE-APACHE`) or MIT license
(`LICENSE-MIT`) at your option.
