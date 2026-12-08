# Trotsky Ray

**Full-Stack Software Engineer at Universidad UNE**

I build software for higher education on both sides of the admissions process. I work on public websites where prospective students explore programs, estimate tuition, and start enrollment, as well as internal tools for the teams that manage campaigns, review applications, and report on outcomes.

**Core stack:** Astro, Next.js, React, TypeScript, Python, FastAPI, PostgreSQL

## Featured Projects

### Universidad UNE — Institutional Website

The university’s main website brings academic offerings, campus information, and admissions together. The migration from Odoo Website Builder to Astro gave the team more control over page templates, content structure, and performance.

- A responsive catalog covers multiple education levels and helps visitors find programs, explore campuses, and reach the appropriate admissions form.
- On-demand PDF generation lets visitors download study plans from the program pages.
- Shared layouts support consistent navigation, metadata, and presentation across campus and program pages.

**Stack:** Astro, TypeScript, Tailwind CSS, pdf-lib  
**Live site:** [universidad-une.com](https://www.universidad-une.com/)

### Licenciaturas UNE

A dedicated site for exploring degree programs by academic area. Prospective students can move from a broad field of interest to a specific program, review its curriculum, and estimate tuition before contacting an advisor.

- **Catalog-driven pages:** Astro generates individual program pages from structured catalog data and shared templates. Program pages display semester or four-month terms according to the selected study plan.
- **Study-plan downloads:** The browser generates a PDF from the selected curriculum, including courses and credits, without requiring visitors to submit contact details.
- **Scholarship calculator:** A guided form uses published tuition and eligibility rules to estimate costs by program, campus, study mode, and schedule. The selected scenario carries over into the WhatsApp inquiry so an advisor can review it.
- **End-to-end coverage:** Playwright tests cover key interactions such as the scholarship calculator.

**Stack:** Astro, React, TypeScript, Tailwind CSS, pdf-lib, Playwright

### UNE En Línea — Online Programs & Enrollment

A public site for exploring UNE’s online programs, downloading study plans, and submitting enrollment requests.

- **Enrollment delivery:** A Node.js service validates requests and stores them in SQLite before a background worker delivers them to Google Forms through Apps Script. The worker retries failed deliveries without asking the applicant to fill out the form again.
- **In preview:** A graduate employability survey uses branching questions and connects to SPARK for reporting.

**Stack:** Astro, Tailwind CSS, Node.js, SQLite, Google Apps Script  
**Live site:** [une-enlinea.com](https://www.une-enlinea.com/)

### SPARK — Marketing Operations & Analytics

An internal workspace where university teams plan campaigns, coordinate events, and review results alongside their day-to-day work.

- **Campaigns and events:** Teams track budgets, manage public event registrations, and review scan activity from dynamic QR codes.
- **Operational workflows:** Kanban boards organize tasks and tickets, with category-specific forms and approval steps for requests that need review.
- **Analytics:** The graduate survey module provides filters and charts. Acquisition-cost reporting breaks results down by campus and month and exports detailed Excel workbooks.

**Stack:** Next.js, React, TypeScript, FastAPI, PostgreSQL

### UNE Commercial Management System

An internal system for admissions teams to manage program availability, tuition, and scholarships alongside enrollment and advisor performance.

- **Enrollment review:** Staff can review submissions flagged as possible duplicates, validate records, and track progress by campus and reporting period.
- **Targets and commissions:** The system tracks campus and advisor targets, applies commission rules, and preserves commission results when a month closes.
- **Reporting:** Individual advisor evaluations feed campus-level PDF reports, while a Meta Ads integration groups campaign conversations by campus and month.
- **API contracts:** FastAPI exposes catalog data, and OpenAPI-generated frontend types help keep the Next.js client aligned with the backend.

**Stack:** Next.js, TypeScript, TanStack Query, FastAPI, PostgreSQL, SQLAlchemy, Alembic

### Liceo UNE

A responsive site for exploring Liceo UNE’s disciplines, meeting its instructors, and browsing event coverage.

- A faculty directory and redesigned contact page help visitors find instructors, disciplines, and directions.
- Event galleries support filtering, keyboard and touch navigation, and photo downloads. Video playback uses a React-based player within Astro pages.

**Stack:** Astro, React, TypeScript, Tailwind CSS, Video.js
