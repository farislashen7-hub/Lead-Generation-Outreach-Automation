# Lead Generation & Outreach Automation (n8n)

An n8n workflow that automates the full lead pipeline: discover businesses on Google Maps, enrich their contact data, clean and deduplicate it, generate personalized messages in multiple languages, and deliver them via WhatsApp and email.

## Problems it solves

- Manual prospecting is slow and inconsistent
- Contact details are scattered across websites and need copy-pasting
- Duplicate leads get contacted more than once
- Phone numbers come in inconsistent formats per country
- Outreach messages are generic or written by hand each time
- No single place to track who is new and who was contacted

## Features

- **Lead discovery**: Google Maps scraping via Apify (niche, city, country, max results)
- **Contact enrichment**: emails, phone numbers, and WhatsApp links extracted from websites via Firecrawl
- **Data cleaning**: country-aware phone normalization, junk email filtering, category filtering
- **Deduplication**: by Place ID and phone number against existing Google Sheets data
- **Personalized messages**: 7 languages (AR, EN, ES, FR, DE, PT, IT) using lead name, rating, and review count. Language is selected from the website's lang/locale when available, otherwise from the domain suffix, otherwise English
- **Multi-channel delivery**: WhatsApp (Evolution API) and email (Gmail), one message per loop with randomized 1-15s delays
- **Tracking**: Google Sheets as the lead database with a `Status` column

## Architecture

```
Form trigger
  -> Search config
  -> Apify (Google Maps)
  -> Firecrawl (website scrape)
  -> Extract contacts / pick primary email
  -> Read existing leads -> Remove duplicates
  -> Clean + map fields -> Save new leads (Google Sheets)
  -> Read leads with Status = New
  -> Build message -> Validate contact data -> Normalize phone
       |-> WhatsApp: filter -> loop -> random delay -> wait -> send (Evolution API) -> mark contacted
       |-> Email:    filter -> loop -> build email -> random delay -> wait -> send (Gmail)
```

## Tech stack

n8n, JavaScript (Code nodes), Apify, Firecrawl, Google Sheets, Evolution API, Gmail, REST APIs

## Setup

1. **Import** `lead-gen-workflow.json` into n8n (Workflows > Import from file).
2. **Create credentials** in n8n and re-link them on the nodes:
   - Apify: Header Auth (`Authorization: Bearer <APIFY_TOKEN>`)
   - Firecrawl: Header Auth (`Authorization: Bearer <FIRECRAWL_API_KEY>`)
   - Google Sheets OAuth2
   - Gmail OAuth2
   - Evolution API: Header Auth (`apikey: <EVOLUTION_API_KEY>`)
3. **Google Sheet**: create a sheet with these columns: `Place ID, Title, Category, City, State, Address, Phone, Website, Rating, Reviews Count, Google Maps URL, Status, EMAIL`. Select it in the Sheets nodes.
4. **Evolution API**: run an instance and set `HOST` and `INSTANCE` in the Code nodes that build the send/check URLs.
5. **Sender details**: replace the placeholder WhatsApp number and sender name in the email builder node.
6. Open the form trigger URL, enter the search parameters, and run.

## Configuration

| Field | Example | Description |
|---|---|---|
| `search_strings` | `Dentists` | Google Maps search term |
| `city` | `London` | Target city |
| `country_code` | `gb` | ISO country code |
| `max_per_search` | `100` | Max places per search |

## Notes

- Messages are generated with `outreach_status: pending_review`, so you can review before sending.
- Use responsibly: cold outreach is regulated (e.g. GDPR/PECR in the UK/EU). Include an opt-out, respect opt-outs, and keep volumes low. Unofficial WhatsApp connections can be banned.
- Never commit real credentials, sheet IDs, or personal phone numbers.

## Author

Faris Lashen
[LinkedIn](https://linkedin.com/in/farislashen) · [Portfolio](https://farislashen7-hub.github.io/portfolio)
