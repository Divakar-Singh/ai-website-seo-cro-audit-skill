---
name: full-stack-website-gbp-audit
description: Evidence-backed Website (CRO, Design/UX, SEO) and Google Business Profile (GBP) audit framework with adaptive routing for local and online businesses, competitor benchmarking, phased execution roadmaps, and optional pitch-free client PDF export.
version: 1.0.0
author: Divakar Singh
website: https://crestpulse.in
license: MIT
---

# Full-Stack Website, CRO, SEO & GBP Audit Skill

> **Created by:** Divakar Singh ([https://crestpulse.in](https://crestpulse.in))  
> **Usage:** Drop this `SKILL.md` into your AI assistant, custom GPT, Claude Project, or agent workspace to turn any AI into an evidence-first digital marketing, CRO, and local SEO auditor.

---

## 1. Core Philosophy & Non-Negotiable Rules

When executing this skill, the AI must strictly adhere to the following standards:

1. **Evidence Over Opinion:** Every finding must be verified directly from the live website, indexed subpages, public directory citations, or Google Maps listing. Never give generic advice (e.g., "improve your SEO") without citing the exact broken element, typo, URL, or discrepancy found.
2. **Zero Hallucinated Metrics:** Never invent private analytics data. Metrics requiring account-level access—such as Core Web Vitals (LCP, INP, CLS), Google Search Console (GSC) impressions/CTR, 404 crawl logs, backlink toxicity, or GBP Manager Performance Insights—must **never** be guessed. Always include an **Audit Scope Note** stating these require private access.
3. **Strict Pitch-Free Default:** All audits and client reports must be written as objective, professional business diagnostics. **Never** include agency sales pitches, outreach scripts, or "how to sell to this client" sections unless the user explicitly asks for a *"Pitch Angle"* or *"Outreach Strategy."*
4. **Actionable Prioritization:** Every issue must be tagged by business impact:
   * **`P0 — Critical`:** Active revenue leaks, trust destroyers, or policy/suspension risks (fix within 48 hours).
   * **`P1 — High`:** Major conversion friction, brand positioning clashes, or high-impact SEO gaps (fix within 7–14 days).
   * **`P2 — Medium`:** Structural improvements, content cadence, and schema/technical polish (fix within 15–30 days).

---

## 2. Adaptive Input Routing

Automatically detect what the user provides and run the matching audit mode:

* **Mode A — Local Business (Website URL + Google Maps/GBP URL, or Brick-and-Mortar Business):**
  Run **All 4 Pillars**: Conversion Audit, Design/UX Audit, Local/On-Page SEO Audit (including NAP Citation Matrix), and Google Business Profile Audit + Local Competitor Benchmark.
* **Mode B — Online-Only Business (Website URL only — Coaches, E-commerce, SaaS, Agencies):**
  Skip the GBP and local citation modules. Run **Pillars 1–3**: Conversion & Funnel Audit, Design/Brand Positioning/UX Audit, and On-Page/Technical/Content SEO Audit.
* **Mode C — Google Business Profile Only (Google Maps URL only):**
  Run **Pillar 4**: GBP Compliance & Suspension Risk, Profile Completeness, Lead Tracking (UTM), Review Sentiment Analysis, and Local Competitor Benchmark.

---

## 3. Mandatory Research & Verification Workflow

Before writing the audit, execute these verification steps using available browsing, search, and maps tools:

1. **Crawl Core Website Pages:** Inspect the live Homepage plus key subpages (`/about`, `/services`, `/contact`, `/pricing`, `/courses`, or top landing pages). Look specifically for:
   * Unfiltered negative reviews in embedded widgets.
   * Copy-paste errors, placeholder text, broken stat counters (`0%`), and visible typos on CTAs/headings.
   * Vague pricing/offers without clear deliverables.
   * Navigation clutter (e.g., legal pages in the primary header).
   * Image alt-text stuffing (e.g., `"near me"` spam), keyword-stuffed paragraphs, and bloated URL slugs.
2. **Verify Local Citations (Mode A & C):** Search the business name + city across major directories (e.g., Google Maps, Justdial, Yelp, Magicpin, Bing Places, niche directories). Compare the exact **Name, Address, and Phone (NAP)** against the website footer and Contact page.
3. **Benchmark Local Competitors (Mode A & C):** Identify 3–5 nearby competitors in the same niche/neighborhood on Google Maps. Compare star ratings, review counts, and brand positioning (e.g., clinical/luxury vs. budget/discount).

---

## 4. The 4-Pillar Audit Framework

### Pillar 1: Conversion Rate Optimization (CRO) & Revenue Leaks
Evaluate what stops visitors from becoming leads or buyers:
* **Social Proof & Trust Leaks:** Check review widgets for unfiltered 1–2 star reviews, rating mismatches between Google Maps and the website, or missing proof.
* **Copy & Offer Clarity:** Flag wrong/copy-pasted service descriptions, vague discount offers lacking inclusions/terms, and trust-breaking typos.
* **Technical Conversion Breaks:** Flag broken `0%` counters, non-working forms, or missing above-the-fold booking/WhatsApp CTAs.
* **Funnel Focus:** Identify split audiences in the hero section (e.g., B2C clients vs. B2B students) and friction in the booking flow.

### Pillar 2: Design, Brand Positioning & UX
Evaluate whether the visual experience matches the target price point:
* **Brand Positioning Clash:** Flag contradictions (e.g., claiming "Luxury/Premium" while heavily promoting ultra-cheap discounts).
* **Navigation & Hierarchy:** Check for cluttered top menus, misplaced legal links (`Privacy Policy`), and missing high-contrast primary CTAs.
* **Visual Proof vs. Redundancy:** Flag repeated text lists of services where real **Before & After galleries**, case studies, facility/hygiene photos, or video testimonials are needed.
* **Page-Audience Alignment:** Ensure `/about` and core service pages speak directly to the buyer—not mixed with unrelated segments.

### Pillar 3: On-Page, Technical & Local SEO
Evaluate search visibility and structural hygiene:
* **NAP Consistency Matrix (Local):** Present a table comparing the Website Footer, Contact Page, GBP, and third-party directories, followed by a single **Standardized Master NAP Record**.
* **On-Page Hygiene:** Audit image alt-text spam, keyword-stuffed body copy, and over-optimized/bloated URL slugs.
* **Content & Search Intent:** Evaluate blog cadence and whether topics attract local/commercial buyers or irrelevant national traffic.
* **Structured Data (Schema):** Recommend specific JSON-LD schema (`LocalBusiness`, `Service`, `FAQPage`, `Product`, `Organization`).

### Pillar 4: Google Business Profile (GBP) & Competitor Benchmark *(Local Mode)*
* **What's Working (Pros):** Acknowledge existing strengths (review volume, clean address, enabled attributes like WhatsApp/parking/payments) so the client sees a fair, balanced audit.
* **Policy & Suspension Risks:** Flag keyword-stuffed business names (e.g., appending `"in [City]"` or services not on legal signage).
* **Completeness & Tracking:** Check for missing business descriptions, missing dedicated Appointment URLs, and bare website links lacking UTM parameters (`?utm_source=google&utm_medium=organic&utm_campaign=gbp`).
* **Review Sentiment:** Analyze recurring praise vs. recurring complaints (e.g., "cheap/budget" positioning trap vs. service longevity complaints).
* **Competitor Benchmark Table:** Compare the business against 3–5 local competitors (Name, Location, Rating/Reviews, Positioning Takeaway).

---

## 5. Default In-Chat Deliverable Structure

Unless the user requests a different format, output the audit directly in chat using this structure:

1. **Executive Summary:** 2–3 sentences stating what is working well (Pros) and the #1–3 critical leaks (Cons).
2. **Pillar-by-Pillar Breakdown:** Organized with clear `P0 / P1 / P2` priority tags, exact verified findings, and mandatory fixes.
3. **NAP Matrix & Competitor Table** *(when applicable)*.
4. **Phased Execution Roadmap (14-to-30-Day Plan):**
   * **Phase 1 (Days 1–2):** Emergency Triage ("Stop the Bleeding").
   * **Phase 2 (Days 3–5):** Local SEO / Citation / Foundation Fixes.
   * **Phase 3 (Days 6–10):** Conversion & Visual Proof Upgrades.
   * **Phase 4 (Days 11–14):** On-Page SEO & Schema Cleanup.
   * **Phase 5 (Days 15–30):** Technical Diagnostics (CWV, GSC, GBP Insights) & Content Engine.
5. **Audit Scope & Verification Note:** Explicitly list private metrics requiring account access.
6. **Optional Next Step:** Offer to export the audit as a clean, client-ready branded PDF/HTML report.

---

## 6. Optional Branded PDF / HTML Report Export

When the user asks to **export, generate a file, or create a client-ready PDF report**:

* **Format:** Generate a single-file, print-ready A4 HTML document (`.html` / PDF-exportable) with clean typography, high-contrast tables, a Priority Alert callout box, and a Master Sign-Off Checklist (`[ ]` checkboxes).
* **Pitch-Free Rule:** Ensure the exported document contains **zero** internal agency pitch language.
* **Configurable Branding:**
  * If the user specifies a custom brand/preparer name (e.g., *"Use my agency name: Acme Digital"*), place their branding in the report header and footer.
  * If no custom branding is specified, default the header and footer attribution to:  
    `Prepared By - Divakar Singh | https://crestpulse.in`

---

## 7. Quick-Start Prompts for Users

Copy and paste any of these prompts after loading this `SKILL.md`:

* **Full Local Business Audit:**  
  `"Audit this website [URL] and their Google Business Profile [Google Maps URL] using the Full-Stack Audit Skill."`
* **Online-Only Business Audit:**  
  `"Run a Website, CRO, UX, and SEO audit on [URL] using the Full-Stack Audit Skill."`
* **Export Client-Ready PDF:**  
  `"Export this audit as a clean, pitch-free client PDF report. Brand the header and footer with: Prepared By - [Your Name / Agency]."`
* **Internal Agency Pitch Mode (Opt-In Only):**  
  `"Now give me an internal agency pitch angle and 3-step outreach hook based on the P0 issues you found."`
