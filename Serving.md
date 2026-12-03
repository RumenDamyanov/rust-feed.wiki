## Serving the file

`rumenx-feed` returns a `String`. It does not open a socket. Pick the content type in the application that sends the bytes.

| Method | Constant | Content type |
| --- | --- | --- |
| `to_rss` | `RSS_MIME` | `application/rss+xml` |
| `to_atom` | `ATOM_MIME` | `application/atom+xml` |
| `to_json` | `JSON_FEED_MIME` | `application/feed+json` |

Add `; charset=utf-8` when the server lets you set parameters. The constants are the media types without a charset.

### Write a file

```rust
use std::fs;
use std::path::Path;

fn write_feed(path: &Path, feed: &rumenx_feed::Feed) -> std::io::Result<()> {
    fs::write(path, feed.to_rss().expect("feed can render"))
}
```

Build the feed with the samples on [Examples](Examples) before writing it. `to_rss` returns `Err` when the title, description, or link is missing.

### One route, three formats

A query flag is enough when you do not want three crates:

```rust
fn render(feed: &rumenx_feed::Feed, format: &str) -> Result<(String, &'static str), rumenx_feed::Error> {
    match format {
        "atom" => Ok((feed.to_atom()?, rumenx_feed::ATOM_MIME)),
        "json" => Ok((feed.to_json()?, rumenx_feed::JSON_FEED_MIME)),
        _ => Ok((feed.to_rss()?, rumenx_feed::RSS_MIME)),
    }
}
```

`to_json` does not require a description. `to_rss` and `to_atom` do. Build one feed that satisfies RSS, then all three methods can succeed.

### Axum

Axum is not a dependency of this crate. An application that already uses Axum 0.7 or 0.8 can return the body with a content type:

```rust
use axum::routing::get;
use axum::Router;
use rumenx_feed::{Feed, RSS_MIME};

async fn rss() -> impl axum::response::IntoResponse {
    let feed = sample_feed();
    let body = feed.to_rss().unwrap_or_else(|error| error.to_string());
    ([("content-type", RSS_MIME)], body)
}

fn app() -> Router {
    Router::new().route("/feed.xml", get(rss))
}

fn sample_feed() -> Feed {
    let mut feed = Feed::new();
    feed.set_title("Example").expect("title");
    feed.set_description("Notes").expect("description");
    feed.set_link("https://example.com").expect("link");
    feed.set_updated(chrono::Utc::now());
    feed
}
```

A Laravel Rust application is a different crate. That route is on [Laravel Rust](Laravel-Rust).
