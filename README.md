# Automated UK B2B Lead Generation Pipelines for n8n

Production-ready n8n workflow templates powered by official UK government registries via Apify:

1. **Daily UK New Companies & Active Directors (`uk-new-companies-pipeline.json`)** — Pulls newly incorporated UK limited companies from Companies House enriched with active directors and appends them to Google Sheets (`velveted_gerbera/uk-new-companies-enricher`).
2. **Daily UK Government Tenders & Procurement Alerts (`uk-public-tenders-pipeline.json`)** — Pulls live UK Contracts Finder opportunities with buyer emails and GBP contract values (`velveted_gerbera/uk-public-tenders-extractor`).

## Setup
1. Import either `.json` file into your n8n canvas.
2. Connect your **Apify API** credential and **Google Sheets** account.
3. Activate the daily schedule trigger.
