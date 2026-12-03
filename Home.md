## rumenx-feed

`rumenx-feed` builds RSS 2.0, Atom 1.0, and JSON Feed 1.1 in Rust. It checks URLs when you set them. It does not serve HTTP.

This is beta `0.1.0-beta.1`. It needs use in real projects before a stable 0.1.0.

Repository: [RumenDamyanov/rust-feed](https://github.com/RumenDamyanov/rust-feed)

### Start here

- [Installation](Installation)
- [Quick start](Quick-Start)
- [Formats](Formats)
- [Examples](Examples)
- [JSON Feed](JSON-Feed)
- [Validation](Validation)
- [Serving the file](Serving)
- [Laravel Rust](Laravel-Rust)
- [Development](Development)

### How this crate differs

- RSS and Atom require a title, a description, and a home page. JSON Feed requires a title.
- The updated time stays unset until you set it. Atom will not render without it.
- The Atom self link is the feed URL you set. It is omitted when that URL is absent.
- RSS dates are RFC 1123 in UTC.
- `false` and `0` are written for the expired flag and the RSS TTL.
- Extension values are JSON strings. iTunes and Dublin Core are not in this beta.
- There is no framework adapter. [Serving](Serving) shows a file and an Axum route. [Laravel Rust](Laravel-Rust) shows routes in a Laravel Rust 0.1 application.

The other feed packages are [php-feed](https://github.com/RumenDamyanov/php-feed), [npm-feed](https://github.com/RumenDamyanov/npm-feed), and [go-feed](https://github.com/RumenDamyanov/go-feed). The other Rust crates are [rust-sitemap](https://github.com/RumenDamyanov/rust-sitemap), [rust-calendar](https://github.com/RumenDamyanov/rust-calendar), [rust-vcard](https://github.com/RumenDamyanov/rust-vcard), and [rust-seo](https://github.com/RumenDamyanov/rust-seo). Each has its own API.
