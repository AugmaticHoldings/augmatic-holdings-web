# Augmatic Holdings — website

Public site for **Augmatic Holdings LLC** → [augmaticholdings.com](https://augmaticholdings.com)

## Brand

| | |
|---|---|
| **Name** | Augmatic Holdings |
| **Line** | Technology holdings. Built to operate. |
| **Standard** | Augment. Automate. Operate. |
| **Positioning** | A New York private holdings company whose businesses augment, automate, and operate private AI hardware, private SaaS products, and private mobile applications. |
| **Mark** | AH monogram + snow-capped mountain peak (Obsidian tile, white A, Electric Cyan H) |
| **Palette** | Obsidian `#0B0D10` · White · Slate Titanium `#64748B` · Electric Cyan `#00CAFC` · Signal Cobalt `#2563EB` · Electric Violet `#6553F0` · Warm Amber `#F59E0B` |
| **Type** | Inter (headlines/body) + JetBrains Mono (labels) |
| **Contact** | purchasing@augmaticholdings.com |

## Theme

- **Default is soft light** (`color-scheme: light`, dawn canvas `#F2F5F9`, ink `#0A1119`, muted `#4F5F70`, accent `#0B7C99`, with violet `#6553F0` and amber `#F59E0B` highlights). Chosen for readability.
- **Dark toggle** in the header (`#themeToggle`) applies `html[data-theme="dark"]` and stores the choice in `localStorage` key `augmatic-theme`. An early head script applies it before paint (no flash).
- Theme tokens live in `:root` (light) and `html[data-theme="dark"]` (dark) inside `index.html` and `legal.css` — update both when changing colors.
- Hero "Augmatic standard" console, contact section, and footer ink band stay dark obsidian in both themes.
- Ambient background is intentionally minimal: masked engineered grid + three soft glow orbs (`.bg-decor`). A thin fixed `.scroll-progress` gradient rail tracks scroll. No side rails/frame/dots.
- Motion: snappy `.reveal` scroll-in transitions (fallback visible without JS), hero console canvas (signal waveform + orbit constellation, paused offscreen and under `prefers-reduced-motion`), pointer-responsive glints on `.console` and `.ink-band`, animated console meters, and a copy-email button in contact.

## Pages & homepage structure

| Page | Path |
|---|---|
| Home | `/` |
| Privacy Policy | `/privacy` |
| Terms of Service | `/terms` |

Homepage is a single-page vertical-scroll landing page in the Tech Forward style: **Hero (headline, single email CTA, "Augmatic standard" instrument console) → What we do (3 cards + "Also built: AI agents" line) → Consulting Services (4 numbered items 01–04 + Industries list) → Proof (single GLOW Ops card with abstract fleet-signal visual + one-line About) → Contact/Footer (dark ink band).** Header stays brand mark + theme toggle only. Don't re-add extra sections, process-step cards, fact grids, chips, or duplicate product panels without asking.

`/industries.html` is a redirect to `/#industries`, which is the **Industries we serve** block at the end of the Consulting Services section. Top navigation is intentionally omitted — brand mark + theme toggle only. Legal pages are linked in the footer of every page.

## Public-site rules

- **Never** put the street address, city, ZIP, phone number, or the owner's personal name on any public page (site copy, legal pages, meta tags, JSON-LD).
- No named vendor stack on public pages.
- Privacy & Terms are **holding-company scoped**: site + general communications only; product sites/products (GLOW Ops, Cards Everyday, etc.) are governed by their own policies; Terms are not a product/service/investment agreement. Venue = "State of New York" (no county).
- Privacy/Terms wording must match the PDFs in `D:\Augmatic Holdings LLC\01-Legal\Company-Documents\05-...` and `06-...` (update both, re-render PDFs, then deploy).

## SEO / previews

- `og.png` (1200×630) is the link-preview card; OG/Twitter meta and JSON-LD `Organization` schema are in `index.html` (no founder Person in schema). Regenerate `og.png` if tagline/brand changes.

## Logo assets

| File | Use |
|---|---|
| `logo-mark.png` | Header mark (transparent background, 512px) |
| `favicon.png` | Browser favicon |
| `logo-lockup.png` | Horizontal full lockup (icon + wordmark + underline) |
| `logo-stacked.png` | Vertical stacked lockup |
| `logo-wordmark.png` | Text-only wordmark |

Source pack: `D:\Augmatic Holdings LLC\03-Brand\`.

## Local

```bash
npm start
```

`serve.json` enables clean URLs (`/privacy`, `/terms`).

## Railway

Deploy from GitHub (`AugmaticHoldings/augmatic-holdings-web`, branch `master`). Start command is in `package.json`. Deploy step-by-step + verification: `D:\Augmatic Holdings LLC\Processes\03-website-updates.md`.
