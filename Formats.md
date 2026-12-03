## Formats

| Method | Result |
| --- | --- |
| `to_rss` | RSS 2.0 |
| `to_atom` | Atom 1.0 |
| `to_json` | JSON Feed 1.1 |

### RSS

The channel needs a title, a description, and an absolute home-page link. Each item needs a title or a description. Dates are RFC 1123 in UTC, such as `Sun, 01 Mar 2026 15:04:05 GMT`. `lastBuildDate` is omitted when `set_updated` was not called.

After the [quick start](Quick-Start), `to_rss` includes:

```xml
<rss version="2.0">
  <channel>
    <title>Blog</title>
    <description>Latest posts</description>
    <link>https://example.com</link>
    <lastBuildDate>Sun, 01 Mar 2026 15:04:05 GMT</lastBuildDate>
    <item>
      <title>Hello</title>
      <description>A post</description>
      <link>https://example.com/hello</link>
      <guid>https://example.com/hello</guid>
    </item>
  </channel>
</rss>
```

The date in that snippet is illustrative. Your `set_updated` value replaces it.

`set_ttl(0)` writes `<ttl>0</ttl>`. The channel image needs a URL, a title, and a link. Width and height are optional, and `0` is written when set.

RSS writes `item.enclosure` only. `item.enclosures` is for JSON Feed.

### Atom

Atom needs the RSS channel fields and `set_updated`. Each entry needs a title and an id. The id is `guid`, then `link`. An entry without its own time uses the channel updated time.

The alternate link is the home page. The self link is `feed_url`, and it is omitted when that URL is unset. The generator is `rumenx-feed`.

HTML content uses `content type="html"`. Plain text uses `content type="text"`. A plain description is also the summary. An HTML description is not copied into the summary.

### What this beta leaves out

iTunes tags, Dublin Core, custom XML namespaces, caching, and framework adapters are not in `0.1.0-beta.1`.
