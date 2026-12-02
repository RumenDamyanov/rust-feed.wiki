## Installation

Rust 1.85 or newer.

`cargo add` skips prereleases. Pin the beta:

```toml
[dependencies]
rumenx-feed = "0.1.0-beta.1"
```

The crate depends on `thiserror`, `chrono`, and `url`. It does not depend on Tokio, Axum, or a web framework.

After publication, the same version is also on [docs.rs](https://docs.rs/rumenx-feed).
