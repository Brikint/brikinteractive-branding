# brik-brand

Brikinteractive brand and Brik UI design language: Wifipam, BrikPOS, Wififlix and client platforms.

> Tout sa nou fè inspire de ou.

## Contents

| Path | Purpose |
|---|---|
| `Brikinteractive Brand Guidelines.md` | Full guide: brand, products, Brik UI, charts, login page, "powered by" badge |
| `brik-tokens.css` | CSS variables. Import them into every project |
| `brik-tokens.json` | The same values, for mobile, Figma and scripts |
| `brand/` | Official logos and graphic elements (SVG). **Never modify these.** |
| `reference/` | Visual boards. Open them in a browser; they work offline |

## Use in a project

```html
<link rel="stylesheet" href="brik-tokens.css">
<style>:root { --accent: var(--accent-wifipam); }</style>
```

Change `--accent` for each product (`--accent-brikpos`, `--accent-wififlix`) or set a client's color.

## Required on every deployed project

```html
<a href="https://brikint.com" target="_blank" rel="noopener">powered by brikinteractive</a>
```

See section 17 of the guide for the badge's exact style.

## Update

1. Change `brik-tokens.css` **and** `brik-tokens.json`.
2. Update the guide.
3. Commit with a clear message, e.g. `tokens: new warning color`.

Contact: info@brikint.com · +509 3925 8573 · brikint.com
