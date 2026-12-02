# Kothon Theme for Blogger

Kothon is a light, Bootstrap-free theme for Blogger. Version 1.2.5 (release tag 1.2.6).

## Files

| File | Purpose | Where it goes |
|---|---|---|
| `kothon.min.js` | Theme scripts (dark mode, menu, search, related posts, pagination, comments) | This GitHub repository, release tag `1.2.6` |
| `kothon.min.xml` | Theme template (layout and styles) | Blogger → Theme → Edit HTML |
| `LICENSE` | Usage terms | This repository |

The XML loads the script from jsDelivr:

```
https://cdn.jsdelivr.net/gh/maker12kb/kothon-theme@1.2.6/kothon.min.js
```

The XML also contains a Subresource Integrity hash, so the browser only runs the exact file that was published:

```
sha384-StqGsWP2NQoUjkFXZk/Rl/7LWiNS5YgtxwklteYi5Y/fwfruDyRq6Csr/KJklyVu
```

If you change `kothon.min.js`, you must publish a new tag, update the version in the XML, and update the hash.

## Install

1. Publish `kothon.min.js` in this repository and create the release tag `1.2.6`.
2. Open Blogger → Theme → Edit HTML, replace everything with the contents of `kothon.min.xml`, then click Save.
3. Open Theme → Customize to set your analytics ID (optional) and other settings.
4. Open Layout to edit the hero text, footer text and menu links.

## Limits

- The domain check only allows `kothontheme.blogspot.com`. On any other domain the theme shows a notice.
- Client-side code can always be read or copied. The license is the main protection.

## License

See [LICENSE](LICENSE).
