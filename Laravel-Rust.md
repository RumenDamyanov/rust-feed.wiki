## Laravel Rust

[Laravel Rust](https://laravel.com/rust) 0.1 is a separate framework. `rumenx-feed` does not depend on it, and this beta does not ship a service provider. The application adds the feed crate beside the framework it already uses.

The route below follows the [responses](https://laravel.com/rust/docs/responses) and [routing](https://laravel.com/rust/docs/routing) guides for Laravel Rust 0.1.

### The application dependency

In the application's `Cargo.toml`, pin the beta. `cargo add` skips prereleases.

```toml
[dependencies]
rumenx-feed = "0.1.0-beta.1"
```

Leave the application's existing `laravel-rust` dependency as it is. Do not add `laravel-rust` to `rumenx-feed`.

The application must use the Rust version Laravel Rust requires. This feed crate itself stays on Rust 1.85.

### RSS and JSON routes

```rust
use laravel::prelude::*;
use rumenx_feed::{Feed, Item, JSON_FEED_MIME, RSS_MIME};

fn sample() -> Feed {
    let mut feed = Feed::new();
    feed.set_title("Example")
        .expect("title")
        .set_description("Notes")
        .expect("description")
        .set_link("https://example.com")
        .expect("link")
        .set_feed_url("https://example.com/feed.xml")
        .expect("feed URL")
        .set_updated(chrono::Utc::now());

    let mut item = Item::new("Hello");
    item.description = "A post".to_owned();
    item.link = Some("https://example.com/hello".to_owned());
    item.guid = Some("https://example.com/hello".to_owned());
    feed.add_item(item).expect("item");
    feed
}

pub async fn rss() -> Response {
    sample()
        .to_rss()
        .expect("rss")
        .with_header("content-type", RSS_MIME)
}

pub async fn json_feed() -> Response {
    sample()
        .to_json()
        .expect("json feed")
        .with_header("content-type", JSON_FEED_MIME)
}
```

Register both handlers from `src/routes/web.rs`:

```rust
use laravel::prelude::*;

use crate::http::handlers::feed;

pub fn routes(route: &mut Router) {
    route.get("/feed.xml", feed::rss);
    route.get("/feed.json", feed::json_feed);
}
```

`src/app.rs` mounts that file for a normal Laravel Rust app:

```rust
Application::configure().with_routing(|routing, _| {
    routing.web(routes::web::routes);
})
```

Atom is the same shape: call `to_atom` and send `ATOM_MIME`. Atom needs `set_updated` and `set_feed_url` if you want the self link.

### An adapter crate, later

A published adapter would be a third crate. It would depend on `laravel-rust` with `default-features = false`, implement `laravel::foundation::ServiceProvider`, and register the routes from `register` with `app.routing().web(...)`. That is the pattern in the [package guide](https://laravel.com/rust/docs/packages). This beta does not publish that adapter, so application routes are the supported integration.

[rust-sitemap](https://github.com/RumenDamyanov/rust-sitemap) is the sitemap crate. It is separate from this feed.
