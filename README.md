# No Fluff Jobs Scraper: export to CSV or JSON with Python, Node.js or curl

Scrape IT job offers from No Fluff Jobs (nofluffjobs.com) in Poland: title, company, category, seniority, must have skills, work mode, city, salary from and to with currency and period, B2B or employment contract, date and link. Search by category, technology, city, level and contract.

This repository has ready scripts for the [No Fluff Jobs Scraper: Polish IT Jobs and Salaries](https://apify.com/v0iddo/nofluffjobs) Actor on Apify. The Actor does the
fetching, paging and cleaning; the scripts here run it with your input and save the results as a CSV or JSON file.

## Quick start

1. Create an Apify account and copy your API token from
   [Console > Settings > Integrations](https://console.apify.com/settings/integrations).
2. Install the client and run the script with the example input:

```bash
pip install "apify-client>=2"
export APIFY_TOKEN=your_token
python run.py input.json -o results.csv --max-items 50
```

Edit `input.json` for your own run. You can also run the Actor in the browser on its
[Apify page](https://apify.com/v0iddo/nofluffjobs), schedule it there, and connect its output to Google Sheets, Slack, Zapier or Make.

## Input

The example input (`input.json`):

```json
{
  "technologies": [
    "Python"
  ],
  "salaryOnly": true,
  "maxItems": 20
}
```

| Field | Type | What it does |
| --- | --- | --- |
| `technologies` | array | Technologies such as Python, Java, React, SQL or Spring Boot, one per line, as the site's technology filter. |
| `categories` | array | Optional site categories such as backend, frontend, fullstack, devops, data, testing, mobile or security, one per line. |
| `searchTerms` | array | Optional words such as data engineer or fintech, searched the way the site's search box does. |
| `location` | string | Optional city such as Warszawa, Krakow, Wroclaw, Gdansk or Poznan (Warsaw and Polish letters work too), or remote or hybrid. |
| `experienceLevels` | array | Optional. Only offers at these levels; empty means all. |
| `contractTypes` | array | Optional. Only offers with one of these contracts (B2B, employment contract UoP, mandate contract UZ, contract for specific work UoD); empty means all. |
| `minSalary` | integer | Optional. Only offers the site's own salary filter finds at this monthly amount in PLN or more. |
| `salaryOnly` | boolean | Leave out the offers whose salary range the employer shows only at an interview. |
| `sortBy` | string | The order of the site's listing: its default, newest first or highest salary first. |
| `offersPerSearch` | integer | Optional cap for each search, so one search does not use the whole run. |
| `splitLargeSearches` | boolean | The site lists the first 100 offers of a search. |
| `offerPages` | boolean | Off: one request reads up to 100 offers with the columns the listing shows (the first must have skills). |
| `searchUrls` | array | No Fluff Jobs listing pages copied from your browser, for example https://nofluffjobs.com/pl/warszawa/backend . |
| `maxItems` | integer | The run stops after this many result rows. |
| `onlyNew` | boolean | Skip rows that an earlier run with the same input already returned, so a scheduled run gives each new row once. |

## Output

One row per result. A real row from a run of the example input (more in
[`examples/sample-output.json`](examples/sample-output.json)):

```json
{
  "offerId": "SKQKAXAX",
  "title": "Senior Software Engineer with Python",
  "companyName": "CodiLime",
  "category": "Backend",
  "technology": "Python",
  "seniority": [
    "senior"
  ],
  "workMode": "remote",
  "skills": [
    "Python",
    "AI",
    "Testing"
  ],
  "niceToHaveSkills": null,
  "city": "Remote",
  "street": null,
  "locations": [
    "Warszawa"
  ],
  "latitude": null,
  "longitude": null,
  "salaryFrom": 20500,
  "salaryTo": 30000,
  "currency": "PLN",
  "salaryInterval": "month",
  "salaryType": "net",
  "contractType": "B2B",
  "contractTypes": [
    "B2B"
  ],
  "salaries": [
    {
      "contractType": "B2B",
      "from": 20500,
      "to": 30000,
      "currency": "PLN",
      "interval": "month",
      "type": "net"
    }
  ],
  "salaryVisible": true,
  "postedAt": "2026-11-18T23:01:38Z",
  "renewedAt": "2026-11-30T23:01:38Z",
  "expiresAt": null,
  "companySize": null,
  "recruitmentLanguages": null,
  "benefits": null,
  "onlineInterview": false,
  "openToUkrainians": false,
  "promoted": true,
  "companyLogo": "https://static.nofluffjobs.com/companies/logos/jobs_listing/pozostale_kanaly_20211005_124140.png",
  "companyUrl": null,
  "url": "https://nofluffjobs.com/pl/job/senior-software-engineer-with-python-codilime-remote-2",
  "searchUrl": "https://nofluffjobs.com/pl/?criteria=requirement%3DPython",
  "scrapedAt": "2026-12-02T02:42:01Z"
}
```

Fields: `offerId`, `title`, `companyName`, `category`, `technology`, `seniority`, `workMode`, `skills`, `niceToHaveSkills`, `city`, `street`, `locations`, `latitude`, `longitude`, `salaryFrom`, `salaryTo`, `currency`, `salaryInterval`, `salaryType`, `contractType`, `contractTypes`, `salaries`, `salaryVisible`, `postedAt`, `renewedAt`, `expiresAt`, `companySize`, `recruitmentLanguages`, `benefits`, `onlineInterview`, `openToUkrainians`, `promoted`, `companyLogo`, `companyUrl`, `url`, `searchUrl`, `scrapedAt`.

## Node.js

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('v0iddo/nofluffjobs').call({"technologies": ["Python"], "salaryOnly": true, "maxItems": 20});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

Full example: [`examples/node/run.mjs`](examples/node/run.mjs).

## Any language: one HTTP request

```bash
curl -X POST "https://api.apify.com/v2/acts/v0iddo~nofluffjobs/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"technologies": ["Python"], "salaryOnly": true, "maxItems": 20}'
```

The response is the JSON array of results.

## Cost

The Actor is paid per result: **$0.75 per 1,000 results**, nothing per run. `maxItems` caps the rows, and so the cost, of one run. A new Apify account gets $5 of platform credit every month.

## License

MIT for the code in this repository. Made by [vøiddo](https://voiddo.com/?src=gh).
