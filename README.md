# Google Maps Extractor - Scrape Google Places Data, Business Listings and Contacts

Fast Google Maps Extractor on Apify for structured Google Places data and local business listings. Extract business names, categories, addresses, websites, phone numbers, ratings, review counts, opening hours, popular times, coordinates, Google Place IDs, CIDs, Google Maps URLs, and optional public website contacts from keywords, Google Maps URLs, Place IDs, or selected map areas.

Pricing starts from **$1.50 per 1,000 saved places on paid Apify plans** and **$3.00 per 1,000 saved places on the Free plan**. Optional filters, place details, and website contact enrichment are charged only when they are enabled for saved output.

Use the hosted actor on Apify: [Google Maps Extractor](https://apify.com/x_guru/google-maps-extractor)

Console source and builds: [x_guru/google-maps-extractor](https://console.apify.com/actors/2A4RTA5PjN7McqJXx/source)

![Real Google Maps search results for bike repair shops in Portland](https://api.apify.com/v2/key-value-stores/RgWfy9bTkPpSqNzrV/records/google-maps-extractor-real-google-maps.png?signature=1c5HpULMOkoXKSytZxW0G)

## What This Google Maps Extractor Does

This actor is built for fast Google Maps place extraction, local business lead generation, local SEO research, competitor mapping, store locator data, directory building, and CRM enrichment.

Start from:

- Google Maps search terms, such as `restaurant`, `dentist`, `bike repair shop`, `hotel`, or `pet shelter`
- a location, such as `Portland, Oregon, USA`, `New York, USA`, or `Berlin, Germany`
- direct Google Maps search URLs
- direct Google Maps place URLs
- Google Place IDs
- a selected map area for broad visible-place collection

The actor focuses on place and business data. It keeps the input simpler than a full all-in-one scraper while still supporting useful add-ons for filters, extra place details, and website contact enrichment.

## Data You Can Extract

| Data group | Example fields |
| --- | --- |
| Business identity | `title`, `subTitle`, `description`, `categoryName`, `categories`, `price`, `rank`, `isAdvertisement` |
| Address and location | `address`, `street`, `neighborhood`, `city`, `state`, `postalCode`, `countryCode`, `location`, `plusCode` |
| Contact data | `website`, `phone`, `phoneUnformatted`, `emails`, `additionalPhones` |
| Social links | `facebooks`, `instagrams`, `linkedIns`, `twitters`, `youtubes`, `tiktoks` |
| Ratings | `totalScore`, `reviewsCount`, `reviewsDistribution`, `reviewsTags` |
| Opening and details | `openingHours`, `additionalOpeningHours`, `popularTimesHistogram`, `menu`, `servicesLink`, `reserveTableUrl` |
| Hotels and fuel | `hotelStars`, `hotelDescription`, `checkInDate`, `checkOutDate`, `hotelAds`, `gasPrices` |
| Google identifiers | `placeId`, `cid`, `fid`, `kgmid`, `url`, `searchPageUrl`, `searchPageLoadedUrl` |
| Add-on metadata | `additionalInfo`, including `companyContacts`, `webResults`, and `insidePlaces` when enabled |

Not every Google Maps listing exposes every field. The actor returns public data that Google Maps or the business website makes available for each place.

## Popular Use Cases

- Build Google Maps lead lists with names, websites, phones, emails, social links, addresses, and coordinates.
- Find restaurants, hotels, dentists, clinics, shops, contractors, agencies, real estate offices, and local service providers by city or region.
- Create a local business directory or store locator dataset with Place IDs, CIDs, addresses, coordinates, and Google Maps URLs.
- Compare local competitors by category, rating, review count, website availability, and open/closed status.
- Enrich CRM records that already contain Google Maps URLs or Google Place IDs.
- Collect business websites from Google Maps before running email, SEO, sales, or enrichment workflows.

## Pricing

The actor uses Apify pay-per-event pricing. The base event is one saved Google Maps place. Add-ons are charged separately only when they are requested.

| Event | Free plan | Paid Apify plans |
| --- | ---: | ---: |
| Scraped place | $3.00 / 1,000 saved places | $1.50 / 1,000 saved places |
| Filter applied | $0.80 / 1,000 saved places | $0.35 / 1,000 saved places |
| Additional place details | $1.50 / 1,000 enriched places | $0.75 / 1,000 enriched places |
| Website contacts enrichment | $1.50 / 1,000 enriched places | $0.45 / 1,000 enriched places |
| Actor start | $0.00005 per start event | $0.00001 per start event |

Set `maxTotalChargeUsd` in Apify run options for controlled runs. The actor respects the available budget, reduces the target when needed, and finishes gracefully when no more paid output can be saved.

## Input Options

### Search by keyword and location

```json
{
  "searchStringsArray": ["bike repair shop"],
  "locationQuery": "Portland, Oregon, USA",
  "maxCrawledPlacesPerSearch": 100,
  "language": "en"
}
```

### Filter by category, rating, and website availability

```json
{
  "searchStringsArray": ["restaurant"],
  "locationQuery": "Austin, Texas, USA",
  "maxCrawledPlacesPerSearch": 50,
  "categoryFilterWords": ["Italian restaurant", "pizza"],
  "placeMinimumStars": "four",
  "website": "withWebsite",
  "language": "en"
}
```

### Scrape Google Maps URLs

```json
{
  "startUrls": [
    {
      "url": "https://www.google.com/maps/search/restaurants+near+New+York,+NY"
    }
  ],
  "maxCrawledPlacesPerSearch": 100,
  "language": "en"
}
```

### Enrich exact Place IDs

```json
{
  "placeIds": ["ChIJN1t_tDeuEmsRUsoyG83frY4"],
  "maxCrawledPlacesPerSearch": 1,
  "scrapePlaceDetailPage": true,
  "scrapeContacts": true
}
```

### Scrape all visible places in a selected area

```json
{
  "locationQuery": "SoHo, New York, USA",
  "allPlacesNoSearchAction": "all_visible",
  "allPlacesZoom": 16,
  "maxCrawledPlacesPerSearch": 500
}
```

This mode works best with concrete local areas. Country-only and very broad locations should be split into smaller runs.

## Main Input Fields

| Field | Purpose |
| --- | --- |
| `searchStringsArray` | One or more Google Maps search terms. |
| `locationQuery` | Free-text location for all search terms. |
| `maxCrawledPlacesPerSearch` | Target number of places per search term or URL. |
| `language` | Google Maps language code. |
| `startUrls` | Google Maps search URLs, direct place URLs, CID URLs, or app/share URLs. |
| `placeIds` | Google Place IDs or compatible values. |
| `categoryFilterWords` | Free-text category filter matched against returned categories. |
| `placeCategories` | Predefined Google Business Profile category filters. |
| `searchMatching` | Keep all places, only query-name matches, or exact-name matches. |
| `placeMinimumStars` | Minimum Google rating filter. |
| `website` | `allPlaces`, `withWebsite`, or `withoutWebsite`. |
| `skipClosedPlaces` | Exclude closed places when Google exposes the status. |
| `countryCode`, `city`, `state`, `county`, `postalCode` | Structured search area fields. |
| `customGeolocation` | Custom area geometry for bounded scraping. |
| `strictLocationBounds` | Keep results inside the resolved or custom search area when coordinates are available. |
| `allPlacesNoSearchAction` | Enables all-visible-place mode for a concrete area. |
| `allPlacesZoom` | Optional map zoom for all-visible-place mode. |

## Add-ons

### Place details

Enable `scrapePlaceDetailPage` when you need richer Google Maps detail fields, such as opening hours, plus code, menu links, services links, popular times, related web results, inside places, table reservation URLs, order-online URLs, hotel fields, and fuel fields.

Related fields:

- `scrapePlaceDetailPage`
- `scrapeTableReservationProvider`
- `scrapeOrderOnline`
- `includeWebResults`
- `scrapeDirectories`

### Website contacts

Enable `scrapeContacts` to visit public business websites after Google Maps places are collected and extract available emails, extra phone numbers, and social profile links from public website pages.

For large contact-enrichment jobs, combine `scrapeContacts: true` with `website: "withWebsite"` so the actor focuses on places that have a website.

## Output Example

```json
{
  "title": "Example Bike Repair",
  "categoryName": "Bicycle repair shop",
  "address": "123 Main St, Portland, OR 97205",
  "city": "Portland",
  "countryCode": "US",
  "website": "https://example.com",
  "phone": "+1 503-555-0100",
  "totalScore": 4.8,
  "reviewsCount": 142,
  "placeId": "ChIJ...",
  "cid": "1234567890",
  "url": "https://www.google.com/maps/place/...",
  "location": {
    "lat": 45.5152,
    "lng": -122.6784
  },
  "scrapedAt": "2026-06-02T00:00:00+00:00",
  "language": "en"
}
```

Export the dataset from Apify as JSON, CSV, Excel, XML, HTML table, or through the Apify Dataset API.

## API Usage

Start a run:

```bash
curl -X POST "https://api.apify.com/v2/acts/x_guru~google-maps-extractor/runs?token=$APIFY_TOKEN&maxTotalChargeUsd=1" \
  -H "Content-Type: application/json" \
  -d '{
    "searchStringsArray": ["plumber"],
    "locationQuery": "Phoenix, Arizona, USA",
    "maxCrawledPlacesPerSearch": 100,
    "language": "en",
    "scrapeContacts": true
  }'
```

For small synchronous runs:

```bash
curl -X POST "https://api.apify.com/v2/acts/x_guru~google-maps-extractor/run-sync-get-dataset-items?token=$APIFY_TOKEN&clean=true&maxTotalChargeUsd=1" \
  -H "Content-Type: application/json" \
  -d '{
    "searchStringsArray": ["coffee shop"],
    "locationQuery": "Seattle, Washington, USA",
    "maxCrawledPlacesPerSearch": 25
  }'
```

## Best Practices

- Use one clear business category per search term.
- Use a concrete city, neighborhood, postal code, or custom map area.
- Start with a small limit, check result quality, then scale.
- Enable only the add-ons you need.
- Use `maxTotalChargeUsd` for spend control.
- Use `categoryFilterWords` for quick category narrowing and `placeCategories` for predefined Google Business Profile categories.
- Use direct `startUrls` or `placeIds` when you already know the exact businesses to enrich.

## Related Actors and Skills

- Hosted actor: [Google Maps Extractor](https://apify.com/x_guru/google-maps-extractor)
- AI-agent skill: [apify-google-maps-extractor-agent-skill](https://github.com/hundevmode/apify-google-maps-extractor-agent-skill)
- Main discovery and add-on actor: [Google Maps Scraper](https://apify.com/x_guru/google-maps-scraper)
- Reviews-only actor: [Google Maps Reviews Scraper](https://apify.com/x_guru/google-maps-reviews-scraper)

## Related Keywords

Google Maps extractor, Google Maps data extractor, Google Maps scraper, Google Places scraper, Google Places data, Google Maps business data, local business extractor, Google Maps leads, business contacts extractor, Google Maps emails, local SEO data, competitor research, store locator data, Google Business Profile data, Apify Google Maps actor, scrape Google Maps places.

## License

This repository contains documentation for the hosted Apify actor. Use of the actor is governed by the Apify Store listing and Apify platform terms.
