## JSON Feed

`to_json` writes [JSON Feed 1.1](https://www.jsonfeed.org/version/1.1/). The version field is `https://jsonfeed.org/version/1.1`.

The feed needs a title. Items may be an empty array. Each item that you add needs an id and HTML or plain text.

```rust
use rumenx_feed::{Feed, Item};

fn json_body() -> Result<String, rumenx_feed::Error> {
    let mut item = Item::new("Hello");
    item.guid = Some("https://example.com/hello".to_owned());
    item.content_text = Some("A post".to_owned());
    item.categories.push("notes".to_owned());

    let mut feed = Feed::new();
    feed.set_title("Blog")?
        .set_link("https://example.com")?
        .set_feed_url("https://example.com/feed.json")?
        .add_item(item)?;
    feed.to_json()
}
```

That document has `version`, `title`, `home_page_url`, `feed_url`, and one item. It has no `description`, because JSON Feed does not require one. RSS and Atom still do.

| Feed field | JSON name |
| --- | --- |
| `link` | `home_page_url` |
| `feed_url` | `feed_url` |
| `description` | `description` |
| image URL | `icon` |
| `favicon` | `favicon` |
| managing editor | `authors` |
| `expired` | `expired`, including `false` |
| hubs | `hubs` with `type` and `url` |

| Item field | JSON name |
| --- | --- |
| `guid`, then `link` | `id` |
| `link` | `url` |
| `external_url`, or the source URL | `external_url` |
| `content_html`, or an HTML description | `content_html` |
| `content_text`, or a plain description | `content_text` |
| `summary` | `summary` |
| `categories` | `tags` |
| enclosure and extra enclosures | `attachments` |

An attachment needs a URL and a MIME type. `length` becomes `size_in_bytes` when it is greater than 0. `duration` of `0` is omitted. A second enclosure with the same URL as the first is skipped.

`next_url` must not equal `feed_url`.

Extension keys start with `_` and a letter. The rest may be letters, digits, and `_`. The value is a JSON string. Nested JSON values are not in this beta.

Authors are an array. A string `email (name)` becomes a name plus `mailto:` URL. A bare email uses the mailbox as the name as well.
