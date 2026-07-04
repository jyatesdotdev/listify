# Listify

Listify is a personal seller tool that catalogs a physical DVD collection and lists it
on eBay. It is a private, single-seller application (Python CLI + self-hosted inventory
backend); this repository hosts its public description.

## What it does

- **Catalogs** a physical media collection (~500 DVDs) in a self-hosted inventory
  service, including cover photography.
- **Matches** each item to eBay's product catalog by UPC/EPID (Commerce Catalog +
  Taxonomy APIs) so listings are created against structured catalog data.
- **Prices** items with market research: searches active comparable listings (Browse
  API; same product, used condition, fixed price) and computes robust statistics —
  outlier-trimmed quartiles — to suggest a competitive price.
- **Lists** items on eBay (Sell Inventory API: inventory items, offers, publish) with
  seller business policies (Account API) and photos uploaded to eBay Picture Services
  (Trading API).

## API usage & compliance

- All eBay API calls relate to creating and maintaining the owner's own listings.
- Browse API results are used transiently for pricing decisions; eBay data is not
  stored long-term, redistributed, or exposed to any third party.
- Listing volume is intentionally capped (~250 new listings/month).
- The application respects API rate limits and uses conservative, per-item call
  patterns (typically a few hundred calls/day; ~10–15k/month across all APIs).

## Status

Live in production: the application has published real eBay listings. The source is
maintained in a private repository; this page exists as the application's public
point of reference. Contact: via GitHub profile.
