# cosmetic.premiumkr.com — Korean Cosmetics (K-Beauty + Clinic & Aesthetic Line) Wholesale — 234 SKUs

STOCKLOTKOREA / Premium Korea Export · Trading since 1996
Korean skincare bestsellers + the Bellmona · Ronas · Merikit Clinic & Aesthetic line sourced in Korea — serums &amp; ampoules, creams, toners &amp; pads, sunscreens, cleansing, sheet masks, cushions &amp; makeup, luxury sets and hair &amp; body — one order sheet.

- Live: https://cosmetic.premiumkr.com/  (GitHub Pages, CNAME `cosmetic.premiumkr.com`)
- Repo: https://github.com/premiumkr/cosmetic-premiumkr
- Preview: https://premiumkr.github.io/cosmetic-premiumkr/

## What is here

| Path | What |
| --- | --- |
| `index.html` | Single-page catalog: sticky category + brand tabs, 2-col (mobile) – 5-col (desktop) card grid, order-sheet modal (quantity tiers incl. Ask/quote, $500 free-delivery gauge, PI generator), partner 10% link generator, photo gallery |
| `order/<id>/index.html` | One share/SEO page per SKU — redirects to `/?order=<id>` (keeps `?ref=` partner code); `og:title` and price line show the item's actual price condition |
| `photos/<id>/front.png` | Product photo per SKU (400 px plates) |
| `assets/og-cosmetic.jpg` | Open Graph image (1200×630) |
| `assets/brand-logo-thumb.png` | Brand mark |
| `CNAME` | `cosmetic.premiumkr.com` |
| `sitemap.xml`, `robots.txt` | Home + 234 order URLs (235 URLs) |

## Catalog order (234 cards)

The 134 **Clinic & Aesthetic** SKUs (Bellmona → Ronas → Merikit) come **first**; the 100 K-Beauty bestsellers follow.

Category tabs: All (234) · **Clinic & Aesthetic (134)** · Serum &amp; Ampoule (63) · Cream, Toner &amp; Pad (66) · Sunscreen (19) · Cleansing (24) · Sheet Mask (33) · Cushion &amp; Makeup (13) · Luxury &amp; Hair/Body (16)
Brand tabs: **Bellmona (47) · Ronas (26) · Merikit (61)** · Anua (7) · Torriden (6) · Beauty of Joseon (6) · MEDIHEAL (5) · numbuzin (4) · SKIN1004 (4) · medicube (4) · Dr.G (4) · Round Lab (4) · Sulwhasoo (4) · VT Cosmetics (3) · celimax (3) · AESTURA (3) · Laneige (2) · COSRX (1)

## Pricing rule

- **1–9 pcs**: `usd_1_9` (sample price, air-shipping buffer included)
- **10–49 pcs**: `usd_10_49` (−7% vs 1–9)
- **50+ pcs**: Ask / quote — bulk **CIF any seaport** (WhatsApp quote; PI / Pay disabled on the quote tier)

Clinic line base (2026-12-30): FX 1 USD = 1,450 KRW, 50% gross margin incl. air shipping —
`usd_1_9 = ceil(2 × (supply_krw / 1450 + air_usd)) − 0.01`, `usd_10_49 = floor(usd_1_9 × 0.93) − 0.01`.
Air bracket by gross weight: ≤100g $1.50 · ≤200g $2.00 · ≤350g $2.60 · ≤600g $3.50 · ≤1,000g $5.00 · ≤1,500g $7.00 · >1,500g $9.00.
Gross weight = carton weight ÷ carton qty (Bellmona price list) or capacity net grams × 1.33 (N.G.C sheets).

## Shipping rule shown in the order sheet

- Items (ship mode `intl`): **FREE Worldwide Air Delivery on USD 500+** — live progress bar; under USD 500 shows `Add USD XXX more...`.
- 50+ pcs bulk orders: quoted on WhatsApp, **CIF any seaport**.

## Volume / pack

- Each SKU is one packed volume/pack (e.g. `50ml`, `10 sheets`, `150ml x2`) — shown in the order sheet as “Volume / Pack”, in the WhatsApp order message and on the Proforma Invoice line.

## Contacts / links

- WhatsApp: +82 10-9469-7255 · +82 10-9245-7255 (T/T bank fields: HANA BANK, account name KY INTERNATIONAL — shown only in the bank fields / PI)
- Cross-links: premiumkr.com · apparel.premiumkr.com · shoes.premiumkr.com · luxury.premiumkr.com · jumper.premiumkr.com · watch.premiumkr.com · mobile.premiumkr.com · general.premiumkr.com · retail.premiumkr.com · premiumkr.com/warehouse/
- Partner tracking: `?ref=CODE` on every page, partner link generator in `#partner`
