# Mikhail Rosochinskiy

Performance Marketing & Tracking Engineer

Thailand · UTC+7 · Remote · European business hours overlap

rosochinskiy@gmail.com | https://github.com/rosochinskiy

I run paid acquisition and own the tracking behind it: web and server-side GTM, GA4, conversion APIs, Consent Mode and CRM offline conversions. From April 2025 to November 2026 I owned this on contract for a European B2B fintech. I also build products around it: a real-estate lead-generation platform, a Telegram commerce stack and reporting pipelines.

## Core expertise

**Advertising platforms:** Meta, LinkedIn, Reddit, X (Twitter), Telegram Ads, Quora, VK.

**Analytics & tracking:** Web and server-side GTM (first-party sGTM); GA4 custom dimensions, key events and Explorations; Meta CAPI and other conversion APIs with browser-server deduplication; CRM offline conversions; CM360 Floodlight; Consent Mode v2 and CMP tracking; dataLayer specs and Preview QA.

**Analysis & automation:** CPL, CPA and ROAS modelling; multi-touch attribution; P&L and unit economics; SQL, BigQuery, Python, TypeScript / Node.js, REST APIs, Google Apps Script and Google Sheets.

**Product delivery:** Next.js, React, PostgreSQL, Supabase, SQLite, Docker, nginx, DigitalOcean and Cloudflare. AI-assisted development with ownership of architecture, debugging, testing and code review.

## Experience

### Performance Marketing & Tracking · Contract

Multi-site healthcare client · Confidential | Nov 2026 - Present

- Run Meta Ads and own tracking, analytics and attribution for four websites across the EU, UK, US and Canada.

### Performance Marketing & Tracking Engineer · Contract

European B2B fintech · Confidential | Apr 2025 - Nov 2026

Company identity and commercial metrics are confidential.

- Owned paid acquisition for two B2B product lines across Meta, LinkedIn, Reddit, X, Telegram Ads and Quora: multilingual Meta campaigns, a 12-week LinkedIn programme, X Ads financial-services pre-authorisation and a Telegram acquisition bot.
- Owned monthly reporting on the sign-up, KYC and contract funnel; reconciled Meta and CRM mid-funnel data, explaining the gap through view-through attribution; built a multi-touch attribution model in BigQuery on the GA4 export.
- Owned and extended the production web and server-side GTM stack (first-party loader, sGTM, CRM offline webhook stream); replaced broad click triggers with one allowlist-driven CTA tag and added GA4 dimensions for page path, locale, client type and CTA type.
- Implemented Meta CAPI with browser-server event_id deduplication and set up ad-platform conversions in GTM; built Quora Pixel and CAPI from CRM stages; fixed duplicated CM360 Floodlight events.
- Detected an affiliate's obfuscated GTM script that injected invisible iframes to hijack Meta attribution; had the tag disabled and a Sec-Fetch-Dest check added to the tracking endpoint.
- Built a unit-tested server-side PII redaction layer in sGTM for GA4 and Google Ads, deployed without a client-portal release.
- Fixed a consent race condition in Consent Mode v2 tracking and diagnosed why sign-ups were attributed to Direct.

### Reporting Automation Engineer · Contract

Short-term rental management company | Apr - May 2026

- Built a Python sync from the Hospitable API into per-villa financial reports for 18 villas, with a one-click launcher for staff; replaced manual booking entry.
- Designed the villa and management-company P&L model, corrected commission and VAT calculations and reconciled co-host splits against actual payouts.

### Performance Marketer · Freelance

Real estate, e-commerce, education, tourism and local services | 2022 - 2026

- Owned paid acquisition and lead generation from audience research and offers to creatives, landing pages and optimisation, with monthly budgets from $500 to $50,000 across the CIS, Europe and Asia.
- Delivered campaigns for retail, walking tours in Barcelona and Amsterdam, yacht rentals, a theatre production in Bali, online AI courses and membership communities.
- Ran Meta Ads for a junior tennis player's Instagram growth: ThruPlay-to-retargeting funnel, audience tests (1% lookalike plus interest gave followers about 4x cheaper than a 10% lookalike) and an Apps Script dashboard.

## Selected ventures

### Founder · Welldoma

New-build property catalog and lead-generation platform for Thailand | Sep 2026 - Present

- Built a bilingual (RU/EN) catalog and lead-generation platform with a four-agent AI engineering team: per-agent repositories, hooks enforcing file zones and PR review; 139 merged PRs in six weeks.
- Architected consent-gated tracking for nine ad and analytics platforms with country-based Consent Mode (strict or Advanced with cookieless pings) and cookieless first-party stats.
- Built server-side CRM-stage conversions (Meta CAPI Conversion Leads, Google Data Manager API, TikTok Events API) with a deterministic event_id per lead and stage, hashed identifiers and click IDs stored only after consent.
- Designed an AI-first CRM: lead dedupe, a partner portal with hidden client contacts, nurture flows, Twilio calls, data erasure and a red-teamed Claude assistant.

Next.js, TypeScript, PostgreSQL, Playwright, Docker, Claude API · On hold, pre-launch

### Technical co-founder · Milf Tea

Specialty tea commerce and operations software | 2025 - Present

- Built and run the Telegram commerce stack: Mini App storefront, admin panel, bot and inventory accounting; achieved a 69% gross margin.
- Fixed accounting defects: a SQL bug that understated one month's profit by THB 27,624, inflated write-offs and double-paid referral commissions.
- Fixed an auth fallback that let customers without Telegram init data see each other's orders; added server-side init data verification.
- Built nine CRM segments for broadcasts and a six-partner referral programme with recurring commissions.

TypeScript, Node.js, React, SQLite, Telegram Bot API, DigitalOcean, Cloudflare

### Founder · Hosta

Financial-reporting SaaS for short-term rental operators | Feb - Jul 2026

- Built the MVP: villa finance with month lock and payouts, an owner portal, Hospitable, Hostaway and iCal integrations, staff tasks and an AI guest concierge in Telegram.
- Ran customer discovery with a 20-villa operator and analysed 10 competing platforms.

Next.js, TypeScript, Supabase · MVP, paused

## Earlier experience

**Media Buyer · Atlas** | Jun - Oct 2021

Mobile app acquisition through Facebook and Instagram.

**Media Buyer · Lion Agency** | Jan - May 2021

Real estate lead generation through VK, Facebook, Instagram and landing pages.

**Founder · Boutique hotel** | 2018 - 2019

Ran operations, staff, occupancy and the hotel's own lead generation.

**Real Estate Agent · CN Piter** | Oct 2017 - Sep 2022

Real estate agency work in St Petersburg.

**Air Traffic Controller · Pulkovo Airport** | 2015 - 2022

Managed live air traffic in a safety-critical environment.

## Education

St. Petersburg State University of Civil Aviation · Air Traffic Control · 2015

## Languages

Russian - Native · English - C1 (advanced)
