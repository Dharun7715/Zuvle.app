# Zuvle — Discover. Compare. Save.

Responsive shopping discovery website with product search, category filters, sorting, wishlist, product comparison, Tamil/English hero toggle, Flipkart offers API proxy and AdSense-ready slots.

## Run locally
Requires Node.js 20+.
```bash
npm start
```
Open http://localhost:3000

## Product catalogue
Edit `products.json`. Replace demo prices, ratings, images and retailer links with verified information and approved affiliate URLs before publishing. Empty product URLs intentionally do not send visitors to retailers.

## Flipkart live offers
Join the Flipkart Affiliate Program and obtain API credentials. Add `FLIPKART_AFFILIATE_ID` and `FLIPKART_AFFILIATE_TOKEN` to Render Environment settings. The server proxies the official offers endpoint and caches successful results for five minutes. API access depends on affiliate account eligibility.

## Amazon and other retailers
Add approved affiliate URLs to each product's `url` field. No automated Amazon API sync is included in this MVP.

## AdSense
Apply and get website approval first. Then set `ADSENSE_CLIENT_ID`, `ADSENSE_SLOT_TOP`, and `ADSENSE_SLOT_BOTTOM` in Render. Ads will not serve before approval.

## Render deployment
Create a new Blueprint using this repository and `render.yaml`. Add secrets only in Render Environment settings. Do not commit real API keys or publisher secrets.

## Important
The initial catalogue is sample/demo content, not live pricing. Privacy and Terms pages are starter drafts. Add real business contact details and review legal/privacy requirements before launch. No login, admin dashboard, shared wishlist, order processing or automated price tracking is included yet.