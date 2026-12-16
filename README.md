# Augmatic Holdings — website

Public site for **Augmatic Holdings LLC** → [augmaticholdings.com](https://augmaticholdings.com)

## Brand

| | |
|---|---|
| **Name** | Augmatic Holdings |
| **Line** | Technology holdings. Built to operate. |
| **Standard** | Augment. Automate. Operate. |
| **Mark** | AH monogram + snow-capped mountain peak (Obsidian tile, white A, Electric Cyan H) |
| **Palette** | Obsidian `#0B0D10` · White · Slate Titanium `#64748B` · Electric Cyan `#00CAFC` · Signal Cobalt `#2563EB` |
| **Type** | Inter (headlines/body) + JetBrains Mono (labels) |
| **Contact** | purchasing@augmaticholdings.com |

## Pages

| Page | Path |
|---|---|
| Home (hero, Industries, Contact) | `/` |
| Privacy Policy | `/privacy` |
| Terms of Service | `/terms` |

The Industries section lives on the home page at `/#industries`; `/industries.html` is a redirect to it. Top navigation is intentionally omitted — brand mark only. Legal pages are linked in the footer of every page.

## Logo assets

| File | Use |
|---|---|
| `logo-mark.png` | Header mark (transparent background, 512px) |
| `favicon.png` | Browser favicon |
| `logo-lockup.png` | Horizontal full lockup (icon + wordmark + underline) |
| `logo-stacked.png` | Vertical stacked lockup |
| `logo-wordmark.png` | Text-only wordmark |

Source pack: `d:\Augmatic Holdings LLC\Brand\new-logo-pack\`.

## Local

```bash
npm start
```

`serve.json` enables clean URLs (`/privacy`, `/terms`).

## Railway

Deploy from GitHub (`AugmaticHoldings/augmatic-holdings-web`, branch `master`). Start command is in `package.json`.
