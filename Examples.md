## Examples

These examples use the library only. Serving the bytes is on [Serving](Serving) and [Laravel Rust](Laravel-Rust).

### A blog in all three formats

```rust
use chrono::Utc;
use rumenx_feed::{Feed, Item};

fn blog() -> Result<Feed, rumenx_feed::Error> {
    let mut feed = Feed::new();
    feed.set_title("Example Blog")?
        .set_description("Notes from the workshop")?
        .set_link("https://example.com")?
        .set_language("en")?
        .set_feed_url("https://example.com/feed.xml")?
        .set_managing_editor("ada@example.com (Ada Lovelace)")?
        .set_updated(Utc::now())?;

    let mut item = Item::new("Lathe setup");
    item.description = "How the bed was leveled.".to_owned();
    item.link = Some("https://example.com/lathe-setup".to_owned());
    item.guid = Some("https://example.com/lathe-setup".to_owned());
    item.author = Some("Ada Lovelace".to_owned());
    item.published = Some(Utc::now());
    item.categories.push("workshop".to_owned());
    feed.add_item(item)?;
    Ok(feed)
}
```

`blog()?.to_rss()`, `to_atom()`, and `to_json()` all read that same value. Atom uses `feed_url` as the self link. JSON Feed uses the managing editor as an author and the category as a tag.

### HTML body

A description that contains both `<` and `>` is HTML. JSON Feed writes it as `content_html`. Atom writes `<content type="html">`.

```rust
let mut item = Item::new("Gallery");
item.description = "<p>Three benches.</p>".to_owned();
item.link = Some("https://example.com/gallery".to_owned());
item.guid = Some("https://example.com/gallery".to_owned());
```

Set `content_html` when the HTML body is separate from a plain `description`. Set `content_text` for a plain body that should not be sniffed as HTML.

### An enclosure

RSS writes `item.enclosure` only. Extra values in `enclosures` become JSON Feed attachments.

```rust
use rumenx_feed::{Enclosure, Item};

let mut item = Item::new("Lathe setup");
item.enclosure = Some(Enclosure {
    url: "https://example.com/audio/lathe.mp3".to_owned(),
    mime_type: "audio/mpeg".to_owned(),
    length: 4_096,
    title: Some("Lathe setup".to_owned()),
    duration: Some(180),
});
```

`length` is the size in bytes. JSON Feed omits `size_in_bytes` when the length is `0`, and it omits `duration_in_seconds` when the duration is `0` or unset. RSS still writes the length you stored.

### A channel image and a hub

```rust
use rumenx_feed::{Hub, Image};

let mut feed = blog()?;
feed
    .set_image(Image {
        url: "https://example.com/icon.png".to_owned(),
        title: "Example".to_owned(),
        link: "https://example.com".to_owned(),
        width: Some(32),
        height: Some(32),
    })?
    .set_favicon("https://example.com/favicon.ico")?
    .set_expired(false)
    .set_hubs(vec![Hub {
        hub_type: "websub".to_owned(),
        url: "https://example.com/hub".to_owned(),
    }])?;
```

`set_expired(false)` is written as `"expired": false`. The image URL is the JSON Feed `icon`. The favicon is separate.

### An extension

```rust
feed.add_extension("_workshop", "lathe")?;
item.extensions
    .push(("_bench".to_owned(), "3".to_owned()));
```

The key starts with `_` and a letter. The value is a JSON string. Nested JSON objects are not in this beta.
