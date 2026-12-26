# HTML versions

Generated from the Markdown drafts in the parent directory. Two formats per post,
because Hostinger Website Builder needs different things depending on how you paste.

| File | Use it for |
| --- | --- |
| `<slug>.html` | Open it in a browser, select all, copy. Paste into the builder's blog editor and the formatting comes with it — headings, bold, lists, the rewards table, links. This is the one to use. |
| `<slug>.body.html` | The raw markup on its own, no wrapper or styling. Use this if you paste into an HTML or embed block instead of the rich-text editor. |

## Posts

| Slug | SEO title | Meta description |
| --- | --- | --- |
| `loyalty-app-launch` | 56 ch | 159 ch |
| `new-french-menu-items` | 46 ch | 160 ch |
| `free-delivery-dubai-creek-harbour` | 54 ch | 154 ch |

Both lengths sit inside what Google displays (roughly 60 and 160 characters).
The SEO title and meta description for each post are in the `<title>` and
`<meta name="description">` of its `.html` file, and in the Markdown front matter.

## Placeholders

The `{{PLACEHOLDER}}` tokens are still in here — 18 of them. Replace them before
publishing, or use the paste kit, which fills them into all three posts at once.
To list them:

```bash
grep -ohE '\{\{[A-Z_0-9]+\}\}' content/blog/html/*.body.html | sort -u
```

## Regenerating

These are generated files. Edit the Markdown in the parent directory, not these —
otherwise the two copies drift apart.
