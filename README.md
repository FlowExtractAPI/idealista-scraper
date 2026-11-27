**[Idealista Scraper](https://apify.com/dz_omar/idealista-scraper?fpr=smcx63)** searches **Idealista Spain, Portugal and Italy with filters instead of URLs**. Type a place, choose buy or rent and tick the filters you need — price, size, bedrooms, bathrooms, features, energy rating, publication date and more — and get every matching listing as clean JSON, CSV or Excel.

It covers **all 10 Idealista property types** — homes, new homes, rooms in shared flats, offices, commercial premises, business transfers, garages, land, storage rooms and whole buildings — each with the filters Idealista itself offers for that type. Perfect for **real estate investors**, **agencies** and **market analysts** who want repeatable searches without copying URLs from the website.

## What does Idealista Scraper do?

- **No URLs needed** — pick a country, a location and your filters in a simple form.
- **140+ filter options** — everything the Idealista app offers: house types, bedrooms, bathrooms, condition, occupancy (vacant, tenanted, bare ownership…), floor, energy rating, 27 features, listing extras, publication date.
- **Every property type** — including the ones most scrapers skip: rooms in shared flats (flatmates, smoking, pets, bed, couples…), offices (coworking, workstations), premises (business activity, deal type, position), business transfers, land types.
- **Spain, Portugal and Italy** — country-specific filters included (Portuguese quintas and manor houses, Italian auctions, casali and garage types, sea views).
- **Past the 2,500-listing cap** — large areas are split into districts and neighbourhoods automatically, so you can collect a whole city.
- **12 sort orders** — newest, price, price per m², biggest price drop, size, floor.
- **Smart filter handling** — a filter that doesn't exist for your property type is skipped and noted in the log; the run keeps going.

### What data can you extract from Idealista?

| Category | Fields |
|---|---|
| Listing | listing ID, URL, title, description, property type, operation, status, agency reference |
| Price | price, price per m², price details and price drops |
| Property | size, bedrooms, bathrooms, floor, exterior, lift, parking, features (pool, terrace, AC, garden, storage) |
| Location | address, neighbourhood, district, town, province, country, latitude, longitude, location ID |
| Media | main photo, photo count, photos and videos, floor plan, 3D tour, 360° photos |
| Advertiser | agency or private name, phone number, advertiser type, agency logo |
| Search | the filters that found each listing (`searchQuery`) and when it was scraped |

### Why use Idealista Scraper on Apify?

Running it on Apify gives you **API access**, **scheduling** (daily new listings, price-drop tracking), **monitoring** and **integrations** with Make, Zapier, n8n, Google Sheets and webhooks — no servers, no proxies to manage.

## How to scrape Idealista with filters

1. Open [Idealista Scraper](https://apify.com/dz_omar/idealista-scraper?fpr=smcx63) in Apify Console.
2. Choose the **Country**, **Buy or rent** and the **Property type**.
3. Add one or more **Locations** — a town, district or province as written on Idealista (`Madrid`, `Chamberí, Madrid`, `Lisboa`, `Milano`).
4. Set **Max listings per location** (start small: `50`) and open the sections you need: price and size, homes, rooms, offices, premises, land.
5. Click **Start**, then download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape Idealista?

You pay per listing delivered plus a small fee per location searched. Listings are collected by the [Idealista Scraper API](https://apify.com/dz_omar/idealista-scraper-api?fpr=smcx63) search engine, which runs in your account and bills its standard search price; this Actor bills the location search.

| Event | Billed by | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|---|
| Listing delivered | Idealista Scraper API | $0.003 | $0.00055 | $0.0005 | $0.0005 |
| Location searched | Idealista Scraper | $0.01 | $0.003 | $0.002 | $0.0015 |
| Actor start | Idealista Scraper | $0.005 | $0.002 | $0.001 | $0.001 |
| Search engine start (once per session) | Idealista Scraper API | $0.01 | $0.002 | $0.001 | $0.001 |

- **1,000 listings from one location** cost about **$0.50** on SILVER or GOLD, **$0.56** on BRONZE and **$3.03** on FREE.
- The location and Actor-start fees apply from **1 December 2026**; until then you pay only the search engine's listing price.
- Locations with no matching listings, places that can't be found and rejected filters are not billed.
- **Max cost per run** covers both parts: the Actor sizes each search so the listings and location fees together stay under your limit.
- Test with **Max listings per location: 20** first.

## Input and output examples

### Input

```json
{
    "country": "es",
    "operation": "sale",
    "propertyType": "homes",
    "locations": ["Madrid", "Chamberí, Madrid"],
    "maxItems": 200,
    "minPrice": 250000,
    "maxPrice": 900000,
    "bedrooms": ["2", "3"],
    "features": ["lift", "terrace"],
    "energyRating": ["high", "medium"],
    "publishedWithin": "lastMonth",
    "sortBy": "newest"
}
```

| Input | What it does |
|---|---|
| `locations: ["Madrid"]` | Idealista's best match (Madrid city) — the log shows which place was used |
| `locations: ["0-EU-ES-28-07-001-079"]` | An Idealista location ID, used as is |
| `propertyType: "bedrooms"` | Rooms in shared flats (always rent) with the flat-share filters |
| `maxItems: 10000` | Large city: the search is split into smaller areas automatically |

### Output

One row per listing (plus a short notice row when a location has no results or can't be found):

```json
{
    "_source": "listing",
    "propertyCode": "34994874",
    "url": "https://www.idealista.pt/imovel/34994874/",
    "price": 1490000,
    "priceByArea": 9198,
    "propertyType": "flat",
    "operation": "sale",
    "size": 162,
    "rooms": 3,
    "bathrooms": 4,
    "floor": "3",
    "hasLift": true,
    "address": "T3 flat in Pinhais da Foz, Aldoar - Foz do Douro - Nevogilde",
    "district": "Pinhais da Foz",
    "province": "Porto",
    "country": "pt",
    "latitude": 41.14919,
    "longitude": -8.6626158,
    "numPhotos": 12,
    "contactInfo": {
        "commercialName": "Savills Portugal – Residencial",
        "phone1": { "phoneNumberForMobileDialing": "+351220989794" },
        "userType": "professional"
    },
    "features": { "hasSwimmingPool": false, "hasTerrace": false, "hasBoxRoom": true },
    "searchQuery": {
        "country": "pt",
        "operation": "sale",
        "propertyType": "homes",
        "location": "Porto, Porto",
        "locationId": "0-EU-PT-13-12"
    },
    "scrapedAt": "2026-11-17T19:21:49.044Z"
}
```

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[Idealista Scraper API](https://apify.com/dz_omar/idealista-scraper-api?fpr=smcx63)** | Any Search URL, No Result Cap & France |
| **[Zimmo Scraper](https://apify.com/dz_omar/zimmo-scraper?fpr=smcx63)** | Belgian Real Estate Extractor |
| **[ImmoScout24 Scraper](https://apify.com/dz_omar/immobilienscout24-scraper?fpr=smcx63)** | Price Drops & Monitoring |
| **[realestate.com.au Scraper](https://apify.com/dz_omar/realestate-com-au-scraper?fpr=smcx63)** | Buy, rent & sold listings from any search URL with agent contacts, inspections & photos |
| **[Domain.com.au Scraper](https://apify.com/dz_omar/domain-scraper?fpr=smcx63)** | Australian listings with agent contacts, nearby schools, market insights & floor plans |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Can I still use Idealista search URLs?

This Actor works with filters only. For URLs — search pages, drawn map areas or single listings — use [Idealista Scraper API](https://apify.com/dz_omar/idealista-scraper-api?fpr=smcx63). An old saved input with URLs ends with a short notice explaining this instead of an error.

### Which filters work for which property type?

The form groups filters by property type. If you tick something that Idealista doesn't offer for your choice (for example "Lift" for land, or "Bare ownership" for rentals), it is skipped and listed in the log — the rest of the search runs normally.

### How do I get more than 2,500 listings for a city?

Set **Max listings per location** above 2,500. The Actor splits the location into districts and neighbourhoods, collects each one and removes duplicates.

### Why does "Last 48 hours" sometimes mean 24 hours?

Idealista offers "last 48 hours" for sales but "last 24 hours" for rentals, rooms and business transfers. The Actor picks the right one for your search.

### Why did my run return fewer listings than I asked for?


| Situation | What you see | What to do |
|---|---|---|
| Fewer listings match than your limit | All matching listings, log says how many match | Widen the filters |
| No listings match | A `no_results` notice row | Remove a filter or two |
| Place not found | A `location_not_found` notice row | Write the town or province as on Idealista, or paste a location ID |
| Your maximum cost per run was reached | The log says how many listings the limit allows | Raise the limit |

### Do I need an Idealista account?

No. The Actor collects public listings only — no login, no cookies.

### Is it legal to scrape Idealista?

The Actor collects publicly available listing data. Make sure your use complies with Idealista's terms and with data-protection law (GDPR) for any personal data such as advertiser phone numbers. This is not legal advice.

### Can I use it in Make, Zapier, n8n or my own code?

Yes — through the Apify API, the JavaScript and Python clients, or the Make, Zapier and n8n integrations. Schedule it daily to track new listings and price drops.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — processes publicly available data.
- **Rate limiting** — respects source-service limits and terms of use.
- **Data protection** — no storage of personal information or unauthorized data collection.
- **Commercial use** — suitable for business intelligence and research.
- No affiliation with or endorsement by Idealista is implied.

---

*Idealista Scraper — by FlowExtract API. Turn any website into structured data.*
