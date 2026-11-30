# Confessions of a Happy Ragamuffin

Daily devotionals from the *365 Happy Verses* list, written by Pop. It uses the same "Gallery" look as the Fireside Bible reader.

The site opens to today's devotional. If nothing is posted for today yet, it opens to the most recent one. Readers can move between days with the arrows, a swipe, or the left and right arrow keys. The menu lists every entry by month and has a search box. Each devotional also has its own link, such as `#2026-11-30`.

## Files

- `index.html` is the whole reader, in one file.
- `devotionals.json` holds every devotional.

## Adding a devotional

Add an entry to the `devotionals` list in `devotionals.json`:

```json
{
  "date": "2026-12-01",
  "title": "Title here",
  "ref": "Isaiah 64:4",
  "verse": "Verse text without surrounding quotes",
  "listDate": "12-May",
  "body": ["First paragraph.", "Second paragraph."],
  "prayer": "Prayer text. In Jesus' name, amen."
}
```

- Use `*word*` for italics and `**word**` for bold.
- An entry stays hidden until its date arrives, so you can load devotionals ahead of time.
- If two devotionals share a date, the second one's link ends in `-2`, the third's in `-3`, and so on.

## Publishing on GitHub Pages

Go to Settings → Pages → Deploy from a branch → `main` / root.
