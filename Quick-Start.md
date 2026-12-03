## Quick start

```rust
use chrono::Utc;
use rumenx_feed::{Feed, Item};

let mut feed = Feed::new();
feed.set_title("Blog")
    .unwrap()
    .set_description("Latest posts")
    .unwrap()
    .set_link("https://example.com")
    .unwrap()
    .set_updated(Utc::now());

let mut item = Item::new("Hello");
item.description = "A post".to_owned();
item.link = Some("https://example.com/hello".to_owned());
item.guid = Some("https://example.com/hello".to_owned());
item.published = Some(Utc::now());
feed.add_item(item).unwrap();

let rss = feed.to_rss().unwrap();
let atom = feed.to_atom().unwrap();
let json = feed.to_json().unwrap();
```

Serve RSS as `application/rss+xml`, Atom as `application/atom+xml`, and JSON Feed as `application/feed+json`. Those values are `RSS_MIME`, `ATOM_MIME`, and `JSON_FEED_MIME`.

A longer blog sample, an enclosure, and a hub are on [Examples](Examples).

An author string is `email (name)`, a bare email, or a name:

```rust
feed.set_managing_editor("ada@example.com (Ada Lovelace)").unwrap();
```
