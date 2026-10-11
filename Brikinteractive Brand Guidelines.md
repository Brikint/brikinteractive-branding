# Brikinteractive — Charte de marque

> **Tout sa nou fè inspire de ou.**
> Tout ce que nous faisons est inspiré, par vous.

Brikinteractive is a Haitian software company (SaaS). Products: **Wifipam**, **BrikPOS**, **Wififlix**.
Reference board: `Brik Brand Board.dc.html` (boards 4a digital, 3a, 2b).

---

## 1. Logo

| File | Use |
|---|---|
| `brand/logo-full.svg` | Main logo ("bi" mark + "brikinteractive" wordmark) |
| `brand/mark-l1.svg` | Mark alone ("bi"): app icons, small spaces, card backs |

- Never redraw, recolor, stretch, or add effects. The logo is the only element that always carries its gradient.
- Clear space: at least the height of the "i" dot on all sides.
- Minimum width: 100 px on screen / 25 mm in print. Below that, use the mark.
- Always on a white or very light background (#FFFFFF, #F3F5FE).

## 2. Products

| Product | Role | Color | Logo |
|---|---|---|---|
| **Wifipam** | Guest Wi-Fi platform | Ocean `#1E94D2` (sky → ocean) | `brand/wifipam-logo.svg` / `brand/wifipam-logo-white.svg` |
| **BrikPOS** | Point of sale | Purple `#49419A` (soft purple → purple) | — |
| **Wififlix** | Wi-Fi entertainment | Teal `#3FB0C9 → #087D84` | `brand/wififlix-symbol-white.svg` |

- Endorsement line under each product name: **"powered by brikinteractive"**, preceded by the "bi" mark at 12 px.
- Product names are written in lowercase in wordmarks: `wifi`**pam**, `brik`**pos**, `wifi`**flix**, with the first part at 600 and the second at 300.

## 3. Colors

| Name | Hex | Role |
|---|---|---|
| Brik purple | `#49419A` | Text, logo, primary action, BrikPOS |
| Soft purple | `#6562AC` | Second word of names, secondary |
| Pressed purple | `#3A3480` | Pressed state of the primary button |
| Ocean | `#1E94D2` | Links, info, Wifipam, icons |
| Sky | `#2AACE3` | Bricks, accents |
| Light cyan | `#33C4F2` | Bricks, gradients |
| Ice | `#CDEAF7` | Light tints, corner blocks |
| Teal | `#039ABA` | Success, end of gradient |
| Wififlix teal | `#3FB0C9 → #087D84` | Wififlix only |
| Mist | `#F3F5FE` | Surfaces, section backgrounds |
| Ink | `#1C1B33` | Body text |
| Paper | `#FFFFFF` | Main background |

**Proportion:** 70% white / 20% ink / 10% brand color.
Gradients are reserved for the logo, app icons, and the entry button.

## 4. Typography

**Inter**, only. No other typefaces.

| Level | Size / line height | Weight |
|---|---|---|
| H1 | 40 / 48 | 600, tracking −3% |
| H2 | 24 / 32 | 500, tracking −2% |
| Body | 15 / 24 | 400 |
| Caption | 12 / 16 | 400 |
| Label | 11–12, spaced caps (+24%) | 400–500, ocean |
| Figures | Tabular (`font-variant-numeric: tabular-nums`) | 500 |

**Person and product names in two weights:** first word **600 Brik purple**, second word **300 soft purple**.
Example: **Nord** Guevara.

## 5. The "coin vif" rule (sharp corner)

Taken from the dot on the "i" in the logo: **the top-left corner is always sharp, the other three are rounded.**

- Interface (buttons, fields, cards): `border-radius: 0 8px 8px 8px`
- Swatches, round dots, favicon: `border-radius: 0 50% 50% 50%`
- Tags: `border-radius: 0 12px 12px 12px`
- Never four rounded corners on a brand element.

## 6. Graphic elements

### Corner blocks (2b grid)
- 3×3 cluster in the **top-right corner**, 40 px module (32 px on business cards, 20 px on letterhead).
- Only the outermost block (in the corner) is rounded, on its top-right corner.
- Colors: mist, sky, ocean / ice, soft purple / mist.

### Scattered bricks (3a)
- `brand/squares.svg`, in two diagonally opposite corners.
- Bricks get larger toward the corner and fade toward the center.
- Never behind text, never rotated.

### Map of Haiti
- `brand/haiti-outline.svg`: outline only, purple stroke.
- Opacity **~14%**, oversized, partly cropped off the edge, always behind content.

## 7. Digital interface

**Buttons** (44 px tall, corner 0 8 8 8)
- Primary: purple fill `#49419A`, white text → `#3A3480` on press.
- Secondary: 1.5 px purple outline on white.
- Tertiary: ocean text, no background.
- **Gradient button** (purple → teal, 52 px, full width): **once per screen**, for the entry action (sign in, sign up, payment).

**Fields:** 44 px, 1 px border `#D9DCEA`; on focus, purple border plus a 3 px halo `#E4E2F5`.

**Icons:** [Phosphor](https://phosphoricons.com), regular stroke. 24 px in the interface, 20 px inline with text. Ink by default; ocean or purple only to indicate the product.

## 8. App icons and favicon

- 1024 px, background in the product's gradient, symbol in white, small corner blocks in the top-right.
- Brikinteractive: white background, bricks, "bi" mark.
- **Favicon:** the "i" dot alone (sky → teal gradient), readable down to 16 px.

## 9. Stationery

- **Business card:** 3.5 × 2 in. Front: logo plus corner blocks. Back: name, title, contact details.
- **Letterhead:** Letter / A4. Logo top left, corner blocks top right, Haiti outline in the background, footer with contact details.
- **Email signature:** 600 px max. Logo, vertical separator, name in two weights, contact details, then the tagline in Kreyòl followed by French. Logo as a 2× PNG (240 px), never SVG. No banners, quotes, or extra social media icons.

## 10. Language and tone

- **French and Kreyòl.** Kreyòl first for the tagline, French for formal documents.
- Direct, warm, close to the customer. Examples: "Konekte", "Connexion", "Tout sa nou fè inspire de ou."
- French formatting: `12 480,00 HTG`, `07 · 10 · 2026`, a space before `?` and `:`.

## 11. Contact

**Nord Guevara**, PDG · Fondateur
info@brikint.com · +509 3925 8573 · brikint.com

---

# Part 2 — Brik UI (dashboards and apps)

One design language for Wifipam, BrikPOS, Wififlix and every client platform. Only the **logo** and the **accent color** change from one product to the next.

Reference files: `Brik UI Components.dc.html` (6a components, 6b example, 7 badge), `Brik UI Charts.dc.html` (5a), `Brik UI Login.dc.html` (8a–8d).
Code: `brik-tokens.css` (CSS variables) and `brik-tokens.json` (same values for other tools or mobile).

## 12. Tokens

```css
@import "brik-tokens.css";
:root { --accent: var(--accent-wifipam); } /* or --accent-brikpos, --accent-wififlix, a client color */
```

| Token | Value |
|---|---|
| Spacing | 4 · 8 · 12 · 16 · 24 · 32 · 48 · 64 (`--space-1` … `--space-8`) |
| Radius | `0 4 4 4` checkbox · `0 8 8 8` button/field/card · `0 12 12 12` tag/modal · `0 50% 50% 50%` avatar/dot |
| Elevation | `shadow-0` border only (cards, tables) · `shadow-1` menus, tooltips · `shadow-2` modals, toasts |
| Controls | sm 32 · md 40 · lg 48 px |
| Layout | Sidebar 248 px · top bar 72 px · content padding 24/32 px |

**UI text sizes:** page title 22/600 · card title 16/600 · body 14/400 · small 13 · caption 12 · label 11/500 in spaced caps.

## 13. App shell

- **Sidebar:** white, 1 px border `#E4E7F5`. Top: product logo plus two-weight name. Menu grouped under labels (CATALOGUE, STOCK…). The active item gets a light accent background (8%), accent text, and a 2 px bar on the left. Bottom: user, logout, then the "powered by brikinteractive" badge.
- **Top bar:** label (product · section) in ocean, then the page title. On the right: online status, language (Kreyòl / Français), notifications, secondary action, gradient action.
- **Background:** mist `#F3F5FE`, white cards with the `shadow-0` border.
- **One title per page.** Never repeat the title inside the content.

## 14. Components

**Buttons**: `gradient` (one per screen, entry action) · `primary` purple · `secondary` purple outline · `neutral` grey outline · `text` ocean · `danger` red. States: hover `#3A3480`, focus 2 px purple outline, loading spinner, disabled 45%.

**Fields**: 40 px (44 on login), `#D9DCEA` border; focus = 1.5 px purple border plus a 3 px `#E4E2F5` ring; error = red border plus a message with an icon under the field. Identifiers accept **email or phone number** (+509).

**Statuses (always as tags, never colored text alone)**

| Meaning | Text / background | Examples |
|---|---|---|
| Success | `#087D84` / `#DFF3F1` | Actif, Vendu, Payé |
| Warning | `#8A5A0F` / `#FBF1DC` | En attente, Stock faible |
| Error | `#C2410C` / `#FBE9E1` | Suspendu, Remboursé |
| Info | `#156A96` / `#E3F3FB` | Nouveau |
| Neutral | `#45445E` / `#F3F5FE` | Expiré, Brouillon |

**Alerts**: icon, bold title, one line of detail, close button. **Toast**: ink background, bottom right, 4 s, with an "Annuler" (undo) action when possible.

**Tables**: mist header in spaced caps; sortable column in purple; numbers right-aligned in tabular figures with the currency in the header ("Prix HTG"); status as a tag; actions in a ⋯ menu; pagination "1–10 sur 283". Active filters appear as removable chips above the table.

**Others**: tabs (2 px purple underline), segmented control (Jour / Semaine / Mois), breadcrumb in ocean, dropdown menu (`shadow-1`, destructive item in red at the bottom), confirmation modal (red icon, Annuler + Danger buttons).

## 15. Charts

- **Series order:** `#49419A` → `#1E94D2` → `#039ABA` → `#6562AC` → `#33C4F2` → `#CDEAF7`. Six at most; beyond that, group as "Autres".
- **Up / down / warning:** `#087D84` / `#C2410C` / `#B7791F`.
- Dotted grid `#E4E7F5`, solid zero axis, no frame around the chart.
- **Bars:** top-left corner sharp, top-right rounded 6 px.
- **Tooltip:** ink background, sharp corner, value in 600, follows the cursor.
- **Comparison period:** dashed line in sky.
- Amounts always with the currency: `104 200 HTG`.
- **KPI card:** label (never wrapped), large value plus unit, trend tag, sparkline, "vs hier".
- **Available types:** area/line, donut with total in the center, grouped bars, horizontal bars (top products), heatmap (peak hours), objective gauge, table with inline bars.
- **Empty state:** icon in a mist dot, message in Kreyòl ("Pa gen done ankò"), explanation in French. **Loading:** skeleton in mist.

## 16. Login page (shared template)

- **Desktop:** illustration on the left (product's choice) or bricks plus the Haiti outline; form on the right or centered.
- **Order:** product logo → title in Kreyòl ("Byenvini ankò") → Admin / Vendeur selector → email or phone → password ("Oublié ?") → "Rete konekte" → **Konekte** gradient button.
- **Errors:** alert above the form plus the field in red, with remaining attempts shown.
- **Forgotten password:** 6-digit code by SMS, resend timer.
- **Mobile:** illustration as a 220 px banner, form on a white sheet.
- Language selector at the top right. Brik badge at the bottom.

## 17. "powered by brikinteractive" badge (required)

On **every** deployed project, at the bottom of the page or the sidebar.

```html
<a href="https://brikint.com" target="_blank" rel="noopener" class="brik-badge">
  <span>powered by</span>
  <img src="brand/mark-l1.svg" alt="" height="14">
  <span><b>brik</b>interactive</span>
</a>
```

- Height 28 px, white background, 1 px `#E4E7F5` border, radius `0 8 8 8`, 12 px text `#6B6B85`. Wordmark: "brik" 600 `#49419A` + "interactive" 300 `#6562AC`. Hover: purple border.
- Placement: to the right of the client's copyright, or centered at the bottom on pages without a footer.
- Always lowercase. No "Designed and powered by", no "LLC".

## 18. Client white-label

The client can change: logo, accent color (`--accent`), login illustration, platform name.
Everything else stays Brik: layout, components, type, statuses, charts, "powered by" badge.

---

# Files and organization

```
brik-brand/
├── Brikinteractive Brand Guidelines.md   ← this guide
├── brik-tokens.css                       ← CSS variables (import into every project)
├── brik-tokens.json                      ← same values (mobile, Figma, scripts)
├── brand/
│   ├── logo-full.svg
│   ├── mark-l1.svg
│   ├── wifipam-logo.svg / wifipam-logo-white.svg
│   ├── wififlix-symbol-white.svg
│   ├── squares.svg
│   └── haiti-outline.svg
└── reference/                            ← visual boards (open in a browser)
    ├── Brik Brand Board.html
    ├── Brik UI Components.html
    ├── Brik UI Charts.html
    └── Brik UI Login.html
```

**Updating:** change `brik-tokens.css` and `brik-tokens.json` together, then this guide. Never edit the logos.
