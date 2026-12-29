# cosmetic.premiumkr.com — Korean Cosmetics (K-Beauty) Wholesale — 100 SKUs

STOCKLOTKOREA / Premium Korea Export · Trading since 1996
Korean skincare bestsellers sourced in Korea — serums &amp; ampoules, creams, toners &amp; pads, sunscreens, cleansing, sheet masks, cushions &amp; makeup, luxury sets and hair &amp; body — one order sheet.

- Live: https://cosmetic.premiumkr.com/  (GitHub Pages, CNAME `cosmetic.premiumkr.com`)
- Repo: https://github.com/premiumkr/cosmetic-premiumkr
- Preview: https://premiumkr.github.io/cosmetic-premiumkr/

## What is here

| Path | What |
| --- | --- |
| `index.html` | Single-page catalog: sticky category + brand tabs, 2-col (mobile) – 5-col (desktop) card grid, order-sheet modal (quantity tiers incl. Ask/quote, $500 free-delivery gauge, PI generator), partner 10% link generator, photo gallery |
| `order/<id>/index.html` | One share/SEO page per SKU — redirects to `/?order=<id>` (keeps `?ref=` partner code); `og:title` and price line show the item's actual price condition |
| `photos/<id>/front.(jpg\|png)` | Product photo per SKU (400 px plates) |
| `assets/og-cosmetic.jpg` | Open Graph image (1200×630) |
| `assets/brand-logo-thumb.png` | Brand mark |
| `CNAME` | `cosmetic.premiumkr.com` |
| `sitemap.xml`, `robots.txt` | Home + 100 order URLs (101 URLs) |

## Tabs (100 cards)

All (100) · Serum &amp; Ampoule (24) · Cream, Toner &amp; Pad (20) · Sunscreen (15) · Cleansing (10) · Sheet Mask (10) · Cushion &amp; Makeup (10) · Luxury &amp; Hair/Body (11)
Brand tabs: Anua (7) · Torriden (6) · Beauty of Joseon (6) · MEDIHEAL (5) · numbuzin (4) · SKIN1004 (4) · medicube (4) · Dr.G (4) · Round Lab (4) · Sulwhasoo (4) · VT Cosmetics (3) · celimax (3) · AESTURA (3) · Laneige (2) · COSRX (1)

## Pricing rule

- **1–9 pcs**: `usd_1_9` (sample price, air-shipping buffer included)
- **10–49 pcs**: `usd_10_49` (−7% vs 1–9)
- **50+ pcs**: Ask / quote — bulk **CIF any seaport** (WhatsApp quote; PI / Pay disabled on the quote tier)

## Shipping rule shown in the order sheet

- Items (ship mode `intl`): **FREE Worldwide Air Delivery on USD 500+** — live progress bar; under USD 500 shows `Add USD XXX more...`.
- 50+ pcs bulk orders: quoted on WhatsApp, **CIF any seaport**.

## Volume / pack

- Each SKU is one packed volume/pack (e.g. `50ml`, `10 sheets`, `150ml x2`) — shown in the order sheet as “Volume / Pack”, in the WhatsApp order message and on the Proforma Invoice line.

## Contacts / links

- WhatsApp: +82 10-9469-7255 · +82 10-9245-7255 (T/T bank fields: HANA BANK, account name KY INTERNATIONAL — shown only in the bank fields / PI)
- Cross-links: premiumkr.com · apparel.premiumkr.com · shoes.premiumkr.com · luxury.premiumkr.com · jumper.premiumkr.com · watch.premiumkr.com · mobile.premiumkr.com · general.premiumkr.com · retail.premiumkr.com · premiumkr.com/warehouse/
- Partner tracking: `?ref=CODE` on every page, partner link generator in `#partner`
