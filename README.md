# PartSouq OEM Auto Parts List Cleaner & Bulk Price / Stock Extractor

Stop looking up OEM automotive part numbers one by one. Clean and format up to **5,000** messy spreadsheet or ERP part numbers instantly, then batch-extract live **USD pricing, warehouse stock quantities, normalized availability status, dispatch lead times, country of origin (`Made in`), and compatible cross-reference replacements** from PartSouq (`partsouq.com`) across Toyota, Lexus, Honda, Nissan, Mitsubishi, Hyundai, Kia, Mercedes-Benz, BMW, and global aftermarket brands.

---

## 🚀 Quick Links (Try Free — No Coding Required)

- **🛠️ Free OEM Part Number List Formatter (Up to 5,000 SKUs):** [https://parts.faultcodewiki.com](https://parts.faultcodewiki.com)
  - Paste messy Excel/ERP columns—automatically strips header rows (`Part Number`, `SKU`), inline quantity notes (`(QTY 4)`, `x2`), Unicode dashes, brand prefixes, and duplicates to generate a ready-to-run JSON payload in 1 click.
- **⚡ Live Bulk PartSouq Price & Stock Scraper (Apify Store):** [faultcodewiki/partsouq-scraper](https://apify.com/faultcodewiki/partsouq-scraper)
  - Export up to 5,000 genuine OEM & aftermarket replacement part prices per run directly to **Excel (`.xlsx`), CSV, or JSON**—with **$0.00 billing** for out-of-stock, discontinued, and unmatched part numbers by default.
- **🌏 MegaZip Japan & UAE OEM Warehouse Tool:** [https://parts.faultcodewiki.com/megazip.html](https://parts.faultcodewiki.com/megazip.html)
  - Compare Japan vs. UAE fulfillment pricing and stock when parts are unavailable on PartSouq.

---

## 💡 Why Parts Wholesalers, Shops & Importers Use This

Checking bulk container orders or repair estimates manually on PartSouq takes hours. This toolkit serves as a ready-to-use **PartSouq API alternative**:

1. **Format Your Part List:** Paste up to 5,000 raw OEM or aftermarket part numbers into the [Free Web Formatter](https://parts.faultcodewiki.com).
2. **Run Batch Extraction:** Drop the cleaned list or JSON payload into the [PartSouq Apify Actor](https://apify.com/faultcodewiki/partsouq-scraper) (every Apify account includes **$5.00/mo in free platform credits**—enough to extract 300+ in-stock OEM parts monthly for $0.00).
3. **Download Excel / CSV (or Sync via Python):** Receive a clean 14-column flat table comparing `Exact Match` OEM stock, `Replacement / Cross-Ref` alternatives, unit prices (USD), country of origin (`made_in`), and warehouse dispatch lead times. Python developers can also use `apify-client` or `pip install partsouq-api`.

---

## 📊 Sample Output Data (14-Column Excel / CSV / Flat JSON)

```json
{
  "search_query": "04152-YZZD1",
  "match_type": "Exact Match",
  "brand": "Toyota",
  "part_number": "04152YZZD1",
  "title": "ELEMENT KIT OIL",
  "price_usd": 7.71,
  "in_stock_qty": 42459,
  "stock_status": "In Stock",
  "availability_raw": "42459",
  "lead_time": "2-3 days",
  "made_in": null,
  "product_id": "1234567",
  "search_url": "https://partsouq.com/en/search/all?q=04152-YZZD1",
  "scraped_at": "2026-12-22T01:04:55Z"
}
```
