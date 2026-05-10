# DirectApply Ops MVP

A manual-assisted job application operations platform for remote/camp jobs, mining, lodges, construction, contractors, and other direct employer career pages.

This version is intentionally frontend-only and demo-ready. It gives you the core workflow without pretending to be a fully automated ATS-bypassing bot.

## What is built

- Client intake profiles with consent and do-not-claim notes
- Resume and cover letter generator using verified intake facts
- Document library for uploaded/generated materials
- Direct employer job database
- Job CSV export and paste-import
- Prototype jobs map with clickable markers
- Application queue with lanes: email, assisted, manual
- Email-only application packet generator
- Editable email queue with mark-sent tracking
- Autofill assistant field-mapping screen
- Admin review/compliance checklist
- Shopify integration boundary notes
- Local persistence through browser localStorage
- Supabase/Postgres starter schema in `src/schema/supabase.sql`

## What this MVP does not do yet

- It does not actually send emails.
- It does not connect to Shopify yet.
- It does not upload files to cloud storage yet.
- It does not call an LLM API yet.
- It does not bypass CAPTCHA or auto-submit hidden applications.
- It does not scrape live company job boards yet.

Those are production integrations to add after the workflow is proven.

## Run locally

```bash
npm ci
npm run dev
```

## Build check

```bash
npm run build
```

This project was verified with a clean `npm ci` followed by `npm run build`.

## Recommended production architecture

Keep Shopify as the payment/customer/order system. Use this app as the operational fulfillment system.

1. Shopify order paid webhook creates a client record.
2. Client fills intake and uploads base docs.
3. Admin/operator imports or syncs direct employer jobs.
4. System generates application packet.
5. Email-only jobs create email packets.
6. Assisted jobs create a field map for browser-assisted autofill.
7. Manual/hard ATS jobs are reviewed by an operator.
8. Submission proof and blockers are logged.

## CSV job import headers

The importer accepts a simple CSV paste with headers like:

```csv
company,title,industry,location,latitude,longitude,ats,applyUrl,applyEmail,description
Northern Ridge Mining,Haul Truck Trainee,Mining,Elko NV,40.8324,-115.7631,Custom form,https://example.com/careers,,Entry level mine operations role
```

## Next build steps

- Add Supabase client and authentication
- Add encrypted resume/document storage
- Add Shopify paid-order webhook endpoint
- Add LLM API route for resume/cover-letter generation
- Add Mapbox map component with clustering and filters
- Add browser extension or Playwright-assisted operator browser
- Add a real company career-page ingestion pipeline
