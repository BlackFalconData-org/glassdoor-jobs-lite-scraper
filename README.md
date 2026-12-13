# Glassdoor Jobs Scraper Lite [Just 💰$0.05]

Extract structured data from [glassdoor.com](https://glassdoor.com) — Glassdoor job listings by keyword, location, search URL or job ID, from $0.05 per 1,000 jobs. Salary estimates and employer ratings on every job, optional full job details and company data. All 21 Glassdoor markets. No login needed.

**[Glassdoor Jobs Scraper Lite [Just 💰$0.05] on Apify →](https://apify.com/blackfalcondata/glassdoor-jobs-lite-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by 🌍 country, 💼 job type, 🏠 remote filter, and more.

**Detail enrichment** — Fetch full descriptions, salary data, employer profiles, contact information for each listing.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Cap description length per ${NOUN} to control output size and cost.

**Result cap** — Stop after N listings. Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from glassdoor.com on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from glassdoor.com.

**Compensation benchmarking**
Aggregate salary ranges across roles, industries, and locations on glassdoor.com to inform pricing decisions, hiring plans, or candidate negotiations.

**Lead generation**
Extract contact details alongside ${NOUNS} to build targeted outreach lists for sales teams, partnerships, or B2B prospecting.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "software engineer",
  "country": "US",
  "location": "New York",
  "maxResults": 10
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Job search keywords. Use JSON array for multi-query. |
| `location` | string | — | City, state, or region. Use JSON array for multi-location. |
| `country` | enum | `"US"` | Which Glassdoor domain to search (21 markets). |
| `maxResults` | integer | `100` | Maximum total job listings to return. There is no upper limit: set a high number to get every job the search finds. If both maxResults and maxPages are set, the lower cap wins. Runs default to 256 MB memory up to 2,000 results and 512 MB above that. |
| `startUrls` | array | — | Glassdoor search pages, job detail pages, or a company's jobs page (e.g. https://www.glassdoor.com/Jobs/PCL-Construction-Jobs-E7823.htm). |
| `jobIds` | array | — | Glassdoor job listing IDs to fetch directly (the number after jl= in a job link). |
| `postedDays` | integer | — | Only return jobs posted within this many days. Snapped to nearest valid: 1, 3, 7, 14, or 30. |
| `jobType` | enum | — | Filter by employment type. |
| `remoteFilter` | enum | — | Filter by remote work arrangement. |
| `radius` | integer | — | Radius around the location in miles/km (5, 10, 15, 25, 35, 50, or 100). Snapped to nearest valid value. |
| `sort` | enum | `"relevance"` | Sort results by relevance or posting date. |
| `easyApply` | boolean | — | Return only jobs marked as Easy Apply. Detail enrichment is enabled automatically when this filter is used. |
| `minRating` | number | — | Return only jobs whose employer rating is at least this value. Requires detail enrichment. |
| `employerSizes` | array | — | Return only jobs whose employer size text matches one of these values, e.g. '1001 to 5000'. Requires detail enrichment. |
| `minSalary` | integer | — | Only jobs paying at least this much per year, in the local currency. Applied by Glassdoor's own search. |
| `maxSalary` | integer | — | Only jobs paying at most this much per year, in the local currency. Applied by Glassdoor's own search. |
| `seniority` | array | — | Only jobs at these seniority levels. Pick several to combine them. |
| `industry` | array | — | Only jobs at companies in these industries. Pick several to combine them. |
| `jobFunction` | array | — | Only jobs in these job functions. Pick several to combine them. |
| `excludeCompanies` | array | — | Drop jobs whose company name contains any of these words (case-insensitive), e.g. staffing agencies. |
| `salaryOnly` | boolean | `false` | Drop jobs that show no pay range. Off by default: all matching jobs are returned. |
| `titleMatch` | boolean | `false` | Keep only jobs whose title contains every word of your search keyword (case-insensitive). Glassdoor also returns loosely related roles; turn this on to drop them. |
| `excludeKeywords` | array | — | Drop jobs whose title, company or description contains any of these words (case-insensitive). |
| `excludeJobIds` | array | — | Skip known Glassdoor job keys or emitted jobIds. |
| `lat` | number | — | Latitude of a search centre. Pair with lon (and radiusKm) to keep only jobs within a set distance; every returned job is then stamped with its distance from this point. |
| `lon` | number | — | Longitude of the search centre. Pair with lat. |
| `radiusKm` | integer | — | Keep only jobs within this many kilometres of the centre (lat, lon). Leave lat/lon blank to disable. Each returned job carries its distance from the centre in the distanceKm field. Coordinates are detail-only on Glassdoor, so setting this (with lat/lon) automatically enables Include Full Details. |
| `includeDetails` | boolean | `true` | Fetch each job's detail page for full description, salary data, and company info. |
| `includeCompanyProfile` | boolean | `false` | Fetch company overview pages for industry, headcount, and more. |
| `compact` | boolean | `false` | Output only 12 core fields (jobId, title, company, location, salary, dates, URL). Ideal for AI agents and MCP workflows to reduce token usage. |
| `descriptionMaxLength` | integer | `0` | Truncate job descriptions to this many characters. Set to 0 for full descriptions. Useful for reducing output size in AI/LLM pipelines. |
| `descriptionFormat` | enum | `"all"` | Pick a single description representation. `all` keeps every variant; `text` / `html` / `markdown` drop the others. |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `maxPages` | integer | — | Optional cap on search pages per source (30 jobs per page). Leave empty to fetch as many pages as maxResults needs. If both are set, the lower cap wins. |
| `cityName` | string | — | City name (e.g. "Paris", "Lyon"). Resolved to the nearest known city. |

---

## Output fields

Every listing returns the same 76-field schema. Missing values are `null` — never omitted.

- `jobId`
- `jobKey`
- `title`
- `company`
- `companyUrl`
- `location`
- `description`
- `descriptionHtml`
- `descriptionLength`
- `salaryText`
- `salaryMin`
- `salaryMax`
- `salaryMedian`
- `salarySource`
- `salaryCurrency`
- `salaryType`
- `employmentType`
- `jobAge`
- `postedDate`
- `validThrough`
- `canonicalUrl`
- `applyUrl`
- `requirements`
- `benefits`
- `skills`
- `portalUrl`
- `sourceUrl`
- `sourceCountry`
- `sourceDomain`
- `searchQuery`
- `searchUrl`
- `isSponsored`
- `locationCity`
- `locationRegion`
- `locationCountry`
- `postalCode`
- `isRemote`
- `isEasyApply`
- `locationFormatted`
- `companyRating`
- `companyReviewsCount`
- `companyLogoUrl`
- `scrapedAt`
- `detailFetched`
- `contentQuality`
- `extractedEmails`
- `extractedPhones`
- `extractedUrls`
- `socialProfiles`
- `contactEmail`
- `contactPhone`
- `contactName`
- `applyEmail`
- `companyLinkedIn`
- `latitude`
- `longitude`
- `distanceKm`
- `companyIndustry`
- `companyEmployeeRange`
- `companyEmployeeRangeRaw`
- `companySectorNames`
- `companyRevenue`
- `companyFoundedYear`
- `companyHeadquarters`
- `companyWebsite`
- `companyOpenJobsCount`
- `companyDescription`
- `companyCeo`
- `companyType`
- `companySubRatings`
- `companyId`
- `normalizedTitle`
- `locationId`
- `locationType`
- `educationLevels`
- `experienceYears`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "jobId": "42ee4efbb7cc7d250b730c4b9b86cbe8c89e72529721d9927b719582d3044a5d",
  "jobKey": "1010290185148",
  "title": "Agentic Software Engineer I",
  "company": "Deloitte",
  "companyUrl": "https://www.glassdoor.com/Overview/W-EI_IE2763.htm",
  "location": "New York, NY",
  "description": "Our Deloitte Customer team empowers organizations to build deeper relationships with customers through innovative strategies, advanced analytics, Generative AI, transformative tech…",
  "descriptionHtml": "<div>Our Deloitte Customer team empowers organizations to build deeper relationships with customers through innovative strategies, advanced analytics, Generative AI, transformative…",
  "descriptionLength": 5466,
  "salaryText": "USD 61,700–121,500 ANNUAL",
  "salaryMin": 61700,
  "salaryMax": 121500
}
```

*Truncated — full records contain 76 fields. See Output fields for the complete schema.*

**[Try Glassdoor Jobs Scraper Lite [Just 💰$0.05] now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/glassdoor-jobs-lite-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.00005 |
| Job | $0.00005 |

See the [actor on Apify](https://apify.com/blackfalcondata/glassdoor-jobs-lite-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape glassdoor.com?**
Use this actor on Apify to extract structured data from glassdoor.com. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get glassdoor.com data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape glassdoor.com?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check glassdoor.com's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for ${NOUNS} extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [Djinni Scraper](https://apify.com/blackfalcondata/djinni-scraper?fpr=1h3gvi) — Ukraine & CEE tech jobs with salary and English level
- [Work.ua Scraper](https://apify.com/blackfalcondata/work-ua-scraper?fpr=1h3gvi) — Ukraine's work.ua job listings
- [NoFluffJobs Scraper](https://apify.com/blackfalcondata/nofluffjobs-scraper?fpr=1h3gvi) — Poland & CEE IT jobs with transparent salary ranges
- [OLX Jobs Scraper](https://apify.com/blackfalcondata/olx-jobs-scraper?fpr=1h3gvi) — OLX job listings across 7 CEE countries
- [Prace.cz Scraper](https://apify.com/blackfalcondata/prace-scraper?fpr=1h3gvi) — Czech Republic's prace.cz job board
- [Profession.hu Scraper](https://apify.com/blackfalcondata/profession-scraper?fpr=1h3gvi) — Hungary's profession.hu job board

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Glassdoor Jobs Scraper Lite [Just 💰$0.05]](https://apify.com/blackfalcondata/glassdoor-jobs-lite-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 12*
