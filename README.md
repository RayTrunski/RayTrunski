# Trotsky Ray

**Full-Stack Software Engineer · Web Platforms & Business Systems**

I build web applications that connect user-facing experiences with business operations. At Universidad UNE, I work on public education platforms, enrollment systems, internal management tools, and analytics solutions.

My engineering focus includes maintainable frontend architectures, backend services, data-driven workflows, and reliable integrations.

[Selected Work](#selected-work) · [Additional Projects](#additional-projects) · [Technical Stack](#technical-stack)

## Engineering Focus

| Area | Focus |
| :--- | :--- |
| Frontend | Component-based architectures, responsive interfaces, interactive forms |
| Backend | REST APIs, data validation, persistence, background processing |
| Business Systems | Operational workflows, admissions, reporting, business rules |
| Integrations & Quality | External APIs, workflow automation, typed API contracts, end-to-end testing |

## Selected Work

### SPARK — Marketing Operations & Analytics

*Internal business platform · Full-stack development*

A centralized workspace for university teams to manage marketing campaigns, coordinate events, organize operational tasks, and analyze results.

**Engineering highlights**

- Campaign budgets, event registrations, and dynamic QR code scan tracking.
- Kanban-based task and ticket workflows with category-specific forms and approval steps.
- Graduate survey analytics and acquisition-cost reporting by campus and month, with Excel exports.

**Stack:** Next.js · React · TypeScript · FastAPI · PostgreSQL

---

### UNE Commercial Management System

*Internal admissions platform · Full-stack development*

A business system that connects academic catalogs, tuition and scholarship rules, enrollment management, and advisor performance.

**Engineering highlights**

- Enrollment validation and review of potential duplicate submissions, with campus and period tracking.
- Target and commission workflows that preserve calculated commission results after monthly closure.
- Campus-level PDF reporting and Meta Ads integration for campaign conversation analysis.
- OpenAPI-generated frontend types to align the Next.js client with FastAPI contracts.

**Stack:** Next.js · TypeScript · TanStack Query · FastAPI · PostgreSQL · SQLAlchemy · Alembic

---

### Licenciaturas UNE

*Public-facing platform · Academic discovery & admissions*

A degree exploration platform that allows prospective students to review academic programs, download curricula, and estimate tuition before contacting an advisor.


**Engineering highlights**

- Catalog-driven program pages using structured data and reusable Astro templates, supporting semester and four-month study plans.
- Client-side curriculum PDF generation without requiring contact information.
- Scholarship and tuition estimation based on program, campus, study mode, and schedule, with contextual WhatsApp inquiries.
- Playwright end-to-end tests for critical interactions, including the scholarship calculator.

**Stack:** Astro · React · TypeScript · Tailwind CSS · pdf-lib · Playwright

## Additional Projects

### Universidad UNE — Institutional Website

Migration from Odoo Website Builder to Astro, providing greater control over page templates, content structure, and performance. Includes a responsive academic catalog, reusable campus and program layouts, and on-demand study-plan PDFs.

**Stack:** Astro · TypeScript · Tailwind CSS · pdf-lib  
[Live website](https://www.universidad-une.com/)

### UNE En Línea — Online Programs & Enrollment

An online education platform with a reliable enrollment delivery workflow: a Node.js service validates and persists requests in SQLite before a background worker sends them to Google Forms through Apps Script. Failed deliveries can be retried without requiring applicants to resubmit their information.

A branching graduate employability survey connected to SPARK is currently in preview.

**Stack:** Astro · Tailwind CSS · Node.js · SQLite · Google Apps Script  
[Live website](https://www.une-enlinea.com/)

### Liceo UNE

A responsive platform featuring an instructor directory, contact information, and event galleries with filtering, keyboard and touch navigation, photo downloads, and integrated video playback.

**Stack:** Astro · React · TypeScript · Tailwind CSS · Video.js

## Technical Stack

| Category | Technologies |
| :--- | :--- |
| Languages | TypeScript, Python, Java, Kotlin |
| Frontend | Astro, Next.js, React, Tailwind CSS, TanStack Query |
| Backend | FastAPI, Node.js, Google Apps Script |
| Databases & ORM | PostgreSQL, SQLite, SQLAlchemy, Alembic |
| Testing & API contracts | Playwright, OpenAPI |
| Document generation & media | pdf-lib, Video.js |
