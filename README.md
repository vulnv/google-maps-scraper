# 🗺️ Google Maps Scraper (vulnv/google-maps-scraper)

Extract complete business data from **Google Maps**—names, addresses, phone numbers, websites, ratings, reviews, opening hours, and geo-coordinates. No API key, no limits.

> ▶️ **Run it now on Apify:** **[Google Maps Scraper](https://apify.com/vulnv/google-maps-scraper?fpr=redditscrapers)**

---

## 🚀 Features

- Scrape business **name, address, phone, website, category**
- Pull **ratings, review counts, price level, and opening hours**
- Get **latitude/longitude** for mapping and geo-analysis
- Works from any Google Maps **place URL**
- Structured JSON output—ready for CRMs and dashboards

---

## 💡 Example: Run via Apify API (Python)

```python
from apify_client import ApifyClient

# 1. Install:
# pip install apify-client

# 2. Initialize (get your token at https://apify.com?fpr=redditscrapers):
client = ApifyClient("<YOUR_API_TOKEN>")

# 3. Configure input:
run_input = {
    "urls": [
        "https://www.google.com/maps/place/Empire+State+Building"
    ],
    "maxItems": 50
}

# 4. Execute actor:
run = client.actor("vulnv/google-maps-scraper").call(run_input=run_input)

# 5. Fetch results:
dataset_id = run["defaultDatasetId"]
for item in client.dataset(dataset_id).iterate_items():
    print(item)
```

---

## 🔧 Input

| Parameter | Type | Description |
|-----------|------|-------------|
| `urls` | array | Google Maps place URLs to scrape |
| `includeErrors` | boolean | Include error entries in the dataset (default true) |
| `maxItems` | integer | Maximum number of results to return |

---

## 🔍 Output Example (JSON)

```json
[
  {
    "name": "Empire State Building",
    "address": "20 W 34th St, New York, NY 10001",
    "phone": "+1 212-736-3100",
    "website": "https://www.esbnyc.com",
    "rating": 4.7,
    "reviews_count": 95231,
    "category": "Tourist attraction",
    "latitude": 40.7484405,
    "longitude": -73.9856644
  }
]
```

---

## 🎯 Use Cases

- **Local lead generation**: build prospect lists of businesses by area
- **Competitor analysis**: track ratings and reviews of nearby rivals
- **Market research**: map business density and categories per region
- **Data enrichment**: append phone/website/geo to existing records

---

## 📡 Programmatic Access & API

- **Python / JavaScript SDK, CLI, and HTTP API** — see the [API docs](https://apify.com/vulnv/google-maps-scraper/api/python?fpr=redditscrapers)
- **OpenAPI** definition — [openapi](https://apify.com/vulnv/google-maps-scraper/api/openapi?fpr=redditscrapers)
- **MCP server** for real-time AI-agent integration — [MCP](https://apify.com/vulnv/google-maps-scraper/api/mcp?fpr=redditscrapers)

---

## 🧠 Why Choose This Actor?

- ✅ No login or platform API token required
- ✅ Clean, structured JSON output
- ✅ Export to **JSON, CSV, Excel, XML**
- ✅ Fully SDK & REST compatible via the Apify ecosystem
- ✅ Built-in Apify Proxy support to avoid blocks

---

## 📦 Getting Started

1. **[Create a free Apify account](https://apify.com?fpr=redditscrapers)**
2. Open the actor: **[Google Maps Scraper](https://apify.com/vulnv/google-maps-scraper?fpr=redditscrapers)**
3. Paste your input and click **Run** — or call it via the API above
4. Export your data in JSON, CSV, or Excel

---

## 🔗 Learn More

- ▶️ **[Run Google Maps Scraper on Apify](https://apify.com/vulnv/google-maps-scraper?fpr=redditscrapers)**
- 📘 [API & Python examples](https://apify.com/vulnv/google-maps-scraper/api/python?fpr=redditscrapers)
- 🤖 [MCP server for AI agents](https://apify.com/vulnv/google-maps-scraper/api/mcp?fpr=redditscrapers)
- 🆕 [Create your free Apify account](https://apify.com?fpr=redditscrapers)

---

*Powered by [Apify](https://apify.com?fpr=redditscrapers) — the full-stack web scraping & automation platform.*
