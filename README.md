# OEM Auto, Motorcycle & Marine Parts Bulk List Cleaner & Price Extraction Tools (PartSouq + MegaZip)

Free browser-based OEM part-number sanitization utilities and Python/API integration guides for **PartSouq** (Dubai/UAE global OEM hub) and **MegaZip** (Japan & UAE multi-warehouse OEM fulfillment).

Built by **Industrial Data Labs** for automotive, motorcycle, powersports, and outboard marine parts distributors, wholesale importers/exporters, eBay Motors sellers, and repair shop ERP procurement teams.

---

## 1. Free Web Utilities (Up to 5,000 SKUs — Zero Login)

Clean messy Excel/CSV pastes—automatically stripping spreadsheet header rows, parenthetical notes (`(Front, Left)`), quantity suffixes (`QTY: 2`, `x4 pcs`), full-width characters, and duplicate SKUs—before running bulk price & stock lookups:

| Tool | Target Catalog | Live Web Cleaner | Apify Cloud Scraper / API |
| :--- | :--- | :--- | :--- |
| **PartSouq OEM Tool** | Global Automotive OEM Parts (Toyota, Nissan, Hyundai, Kia, BMW, Mercedes, Ford, etc.) | [parts.faultcodewiki.com](https://parts.faultcodewiki.com/) | [faultcodewiki/partsouq-scraper](https://apify.com/faultcodewiki/partsouq-scraper) |
| **MegaZip OEM Tool** | 13 Japanese & Korean Auto, Motorcycle & Marine Catalogs (Toyota, Lexus, Honda, Yamaha, Suzuki, Kawasaki, Subaru, Tohatsu, etc.) | [parts.faultcodewiki.com/megazip](https://parts.faultcodewiki.com/megazip) | [faultcodewiki/megazip-scraper](https://apify.com/faultcodewiki/megazip-scraper) |

*(Looking for factory automation / MRO components? See our companion **[MISUMI USA BOM Cleaner & Volume Tier Price Tool](https://bom.faultcodewiki.com/)**.)*

---

## 2. Why Cross-Compare PartSouq vs. MegaZip?

Wholesale OEM buyers frequently cross-shop **Dubai (UAE)** and **Japan** fulfillment hubs on the same Bill of Materials (BOM) to minimize landed container or air-freight costs:

- **Shared `snake_case` Output Columns:** Both scrapers align core fields (`search_query`, `match_type`, `brand`, `part_number`, `title`, `price_usd`, `stock_status`, `lead_time`, `scraped_at`) so you can join PartSouq and MegaZip exports directly in Excel, Google Sheets, or Python/Pandas.
- **Different Sizes:** PartSouq exports have 14 columns, MegaZip exports 28. MegaZip keeps the price without a coupon in `price_usd` and the promotion in `coupon_code` and `price_with_coupon_usd`.
- **Multi-Warehouse & Supersession Support:** Automatically tracks discontinued OEM part numbers forward to active factory replacements (`Superseded Replacement`) and compares Japan vs. UAE warehouse dispatch windows on MegaZip.
- **Zero Dataset Billing on Missing / Sold-Out SKUs:** By default (`includeOutOfStock: false`), only purchasable in-stock parts (`price_usd > 0`) are billed to your output Dataset. Missing 404s, sold-out items, spreadsheet headers, and unsupported brands are logged free of charge in `RUN_SUMMARY`.

---

## 3. Quick Python Example (`apify-client`)

### MegaZip Bulk Lookup (Japan & UAE Warehouses — Up to 5,000 Queries)

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_API_TOKEN")

run_input = {
    "partNumbers": [
        "04465-33471",
        "15400-PLM-A02",
        "Yamaha 5GH-13440-71-00",
        "16510-07J00",
    ],
    "defaultBrand": "",            # "" = auto-detect across all 13 OEM brands
    "followSupersessions": True,   # Follow discontinued OEM parts to active replacements
    "includeOutOfStock": False,    # Only save & pay for purchasable in-stock items
    "multiBrandMode": "best_offer",
    "maxItems": 0,                 # 0 = unlimited (up to 5,000 queries per run)
}

run = client.actor("faultcodewiki/megazip-scraper").call(run_input=run_input)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(
        f"{item['brand']} {item['part_number']} | "
        f"Best: ${item['price_usd']} ({item['ships_from']}) | "
        f"All Hubs: {item['warehouse_summary']}"
    )
```

### PartSouq Bulk Lookup (Global Automotive OEM)

```python
run = client.actor("faultcodewiki/partsouq-scraper").call(
    run_input={
        "partNumbers": ["04465-33471", "15400-PLM-A02"],
        "includeOutOfStock": False,
    }
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(f"{item.get('brand')} {item.get('part_number')} | ${item.get('price_usd')} | {item.get('stock_status')}")
```

---

## 4. Google Sheets Zero-Code Sync

Schedule either Actor in Apify Console and pull live CSV output straight into Google Sheets cell `A1`:

```excel
=IMPORTDATA("https://api.apify.com/v2/acts/faultcodewiki~megazip-scraper/runs/last/dataset/items?token=YOUR_API_TOKEN&format=csv")
```

---

## 5. Free B2B Sample Conversion (Up to 50 OEM Part Numbers)

Prefer a ready-made Excel comparison sheet before integrating the API? Email up to **50 OEM auto, motorcycle, or marine part numbers** to **[parts@faultcodewiki.com](mailto:parts@faultcodewiki.com)** and receive a clean Excel price & lead-time export free of charge.

---

*Independent B2B procurement utilities maintained by Industrial Data Labs. Not affiliated with PartSouq, MegaZip, or any vehicle/marine equipment manufacturer.*
