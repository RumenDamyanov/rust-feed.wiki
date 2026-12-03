## Validation

Setters and `add_item` return `rumenx_feed::Error` and leave the feed unchanged when a check fails.

| Error | When |
| --- | --- |
| `InvalidUrl` | The value is not an absolute `http` or `https` URL |
| `Required` | A required text field is blank |
| `InvalidExtension` | A JSON Feed extension key does not start with `_` and a letter |
| `DuplicateItemId` | Two items use the same JSON Feed id |
| `NextUrlMatchesFeedUrl` | `next_url` and `feed_url` are the same address |

`to_rss` and `to_atom` also require a title, a description, and a link. `to_atom` requires `set_updated`. `to_json` requires a title, and each item needs an id plus HTML or plain text.

A title by itself is enough to store an item. JSON Feed still rejects that item until it has content. Atom rejects an item whose title is blank, even when the body is present.

Relative URLs are rejected. Blank text is rejected.

```rust
let mut feed = rumenx_feed::Feed::new();
assert!(feed.set_link("/blog").is_err());
assert!(feed.link().is_empty());
```

`set_link` did not store `/blog`. A later `set_link("https://example.com")` can succeed.
