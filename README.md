# Shopify Store Products, SKUs & Inventory API

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify%20Store-00C853?style=for-the-badge&logo=apify)](https://apify.com/tuca/shopify-store-products-scraper)
[![Pricing](https://img.shields.io/badge/Pricing-%240.90%20%2F%201%2C000%20products-blue?style=for-the-badge)](https://apify.com/tuca/shopify-store-products-scraper)

Ultra-fast **pure-HTTP** scraper & API for **any Shopify store worldwide** — extract full product catalogs, variant SKUs, real-time in-stock availability, prices, compare-at discounts, auto-detected currency, vendors, tags, and store analytics in seconds.

> **Live hosted Actor (no browser, no proxies, $0.90 / 1,000 items):**
> 👉 **https://apify.com/tuca/shopify-store-products-scraper**

---

## Key Features

- **Any Domain, Collection, or Product URL**: Feed `https://www.allbirds.com`, `/collections/mens`, or `/products/...` — handles pagination up to 250 products per single JSON call.
- **Products Mode & Flattened Variants/SKU Mode**: Output 1 row per product (with embedded `variants[]`) or 1 flat row per SKU/size/color ready for CSV/Excel/ERP import.
- **Auto Currency & Discount Analytics**: Automatically detects store currency (`USD`, `EUR`, `GBP`, `CAD`, `AUD`, `JPY`, etc.) and computes `onSale` + `discountPct`.
- **Pre-Charge Filtering**: Filter by `keywords`, `vendors`, `tags`, `inStockOnly`, `onSaleOnly`, `minPrice`, and `maxPrice` **before billing**.
- **Built-In Store Summary**: Computes total items, in-stock %, on-sale %, min/median/avg/max price, and top vendors in Key-Value Store `SUMMARY`.

---

## Quick Start (Python)

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("tuca/shopify-store-products-scraper").call(run_input={
    "storeUrls": [
        "https://www.allbirds.com",
        "https://www.brooklinen.com",
    ],
    "outputMode": "products",
    "inStockOnly": True,
    "onSaleOnly": False,
    "maxItemsPerStore": 100,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["storeDomain"], "|", item["title"], "|", item["price"], item["currency"], "| inStock:", item["inStock"])
```

## Quick Start (Node.js)

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('tuca/shopify-store-products-scraper').call({
  storeUrls: ['https://www.allbirds.com'],
  outputMode: 'variants',
  inStockOnly: true,
  maxItemsPerStore: 100,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items[0]);
```

## Sample Output

```json
{
  "storeDomain": "allbirds.com",
  "title": "Anytime No Show Heel Grip Sock - Blizzard",
  "vendor": "Allbirds",
  "price": 14,
  "compareAtPrice": null,
  "discountPct": 0,
  "currency": "USD",
  "inStock": true,
  "availableVariantsCount": 4,
  "totalVariantsCount": 4,
  "primarySku": "A12729U001"
}
```

---

## More Fast Pure-HTTP Data APIs by [Tuca](https://apify.com/tuca)

- 💼 **[Greenhouse, Lever & Ashby Jobs Scraper](https://apify.com/tuca/greenhouse-lever-ashby-jobs-scraper)** — 56 top AI/Tech/Fintech career boards & salaries
- 🚗 **[AutoScout24 Europe Cars Scraper](https://apify.com/tuca/autoscout24-europe-cars-scraper)** — Used cars across 8 EU countries, deal ratings & dealer contacts
- 🔨 **[Yahoo! Auctions Japan Scraper](https://apify.com/tuca/yahoo-auctions-japan-scraper)** — Live auctions & historical sold comps
- 🏷️ **[Yahoo! Shopping Japan Scraper](https://apify.com/tuca/yahoo-shopping-japan-scraper)** — Prices, PayPay cashback & JAN/EAN barcodes
