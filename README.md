# PartSouq OEM Auto Parts List Cleaner & Bulk Price / Stock Extractor

Stop looking up OEM automotive part numbers one by one. Format messy spreadsheet part lists instantly and batch-extract live **USD pricing, real-time warehouse stock quantities, processing lead times, supersessions/replacements, and country of origin** from PartSouq (`partsouq.com`) across Toyota, Lexus, Honda, Nissan, Mitsubishi, Hyundai, Kia, and Subaru.

---

## 🚀 Quick Links (Try Free — No Coding Required)

* **🛠️ Free OEM Part Number List Formatter:** [https://parts.faultcodewiki.com](https://parts.faultcodewiki.com)
  * Paste messy Excel/CSV columns, strip hyphens/duplicates, and generate a clean JSON/CSV array in 1 click.
* **⚡ Live Bulk PartSouq Price & Stock Scraper (Apify Store):** [faultcodewiki/partsouq-scraper](https://apify.com/faultcodewiki/partsouq-scraper)
  * Export hundreds of genuine OEM & aftermarket replacement part prices directly to **Excel (`.xlsx`), CSV, or JSON** in seconds.

---

## 💡 Why Parts Wholesalers, Shops & Importers Use This

Checking bulk container orders or repair estimates manually on PartSouq takes hours. This toolkit acts as an instant **PartSouq API alternative**:

1. **Format Your Part List:** Paste your raw OEM part numbers into the [Free Web Formatter](https://parts.faultcodewiki.com).
2. **Run Batch Extraction:** Drop the cleaned list into the [PartSouq Apify Actor](https://apify.com/faultcodewiki/partsouq-scraper) (every Apify account includes $5.00/mo in free platform credits — check 300+ OEM parts monthly for $0.00).
3. **Download Excel/CSV:** Receive a clean, 1-level flat table comparing genuine OEM stock, supplier warehouses, unit prices (USD), weight, and shipping processing days.

---

## 📊 Sample Output Data (Excel / CSV / Flat JSON)

```json
{
  "queryPartNumber": "90915-YZZD1",
  "partNumber": "90915YZZD1",
  "brand": "TOYOTA",
  "partName": "FILTER SUB-ASSY, OIL",
  "unitPriceUSD": 5.42,
  "currency": "USD",
  "stockQty": 148,
  "inStock": true,
  "processingDays": "1-2 days",
  "weightKg": 0.26,
  "isReplacement": false,
  "url": "[https://partsouq.com/en/search/all?q=90915-YZZD1](https://partsouq.com/en/search/all?q=90915-YZZD1)"
}
