# PROJECT_OVERVIEW.md — Sarjan Global Phase 2

> Status: Draft v0.1 · Owner: Shailesh · Stack: Next.js + Laravel 12 + Filament
> Legend used across all docs: **[CONFIRMED]** stated by the business, **[PROPOSED]** recommended by this plan, **[TO CONFIRM]** needs a business answer before build.

---

## 1. Product vision

Turn sarjanglobal.com from a brochure-plus-inquiry-form WordPress site into a **B2B bulk ordering platform** where buyers can browse fabrics and ready-made garments, build a bulk order (kg or size × color matrix), request and negotiate quotes, pay in milestones, and track production and shipping, while Sarjan Global's sales and operations team manage everything from one admin panel.

**One-line positioning:** *A manufacturer you can order from like a platform, without losing the manufacturer relationship.*

## 2. Business context

| Item | Detail | Status |
|---|---|---|
| Company | Sarjan Global, Ahmedabad, India | CONFIRMED |
| Business | Knit fabric manufacturing, ready-made garments (bulk), OEM/ODM | CONFIRMED |
| Current site | WordPress + Elementor (Glozin theme), WooCommerce catalog, bulk inquiry form (6 steps + email OTP), general enquiry form, MOQ snippet | CONFIRMED |
| Other channel | Alibaba storefront (SARJAN ENTERPRISE) running in parallel | CONFIRMED |
| Growth goal | Build Sarjan Global into a ₹200 Cr business | CONFIRMED |
| Fabric categories on live site | Cotton, Poly-Cotton, Fleece, French Terry, Rib & Collar, Matty, Custom GSM | CONFIRMED (live site) |
| Garment lines | Polo shirts, T-shirts, hoodies, sweatshirts, corporate wear | CONFIRMED (earlier plan) |

## 3. The problem Phase 1 leaves unsolved

1. **Garments have no real product pages.** Knitwear is one page, so there is nothing to rank or link to.
2. **Inquiries are free text.** Sales re-types details into emails and spreadsheets.
3. **No quote workflow.** Negotiation, revisions and acceptance happen in email/WhatsApp, with no history.
4. **No order visibility for buyers.** Repeat buyers must ask for status manually.
5. **Messaging inconsistency.** Retail-style theme text (free shipping, free returns) conflicts with a bulk B2B model.
6. **Two businesses on one site.** Fabrics (sold by kg/GSM) and garments (sold by piece/size/color) need different order experiences.
7. **Fragile form stack.** Contact Form 7 problems led to custom AJAX handlers; this logic needs a proper backend.

## 4. Goals

| # | Goal | Measure (targets TO CONFIRM) |
|---|---|---|
| G1 | Generate more *qualified* inquiries | RFQs/month, RFQ → quote rate |
| G2 | Cut sales effort per inquiry | Time from RFQ to first quote |
| G3 | Make repeat ordering easy | % orders from returning buyers |
| G4 | Rank for B2B garment and fabric searches | Organic sessions, indexed product pages |
| G5 | Give buyers order visibility | Support requests for "order status" |
| G6 | Create a foundation for expansion | New category or market added without code rewrite |

## 5. Users

| Persona | Needs | Primary surfaces |
|---|---|---|
| **Brand buyer** (apparel brand, wholesaler) | Spec clarity, MOQ, lead time, quote, reorder | Catalog, RFQ, portal |
| **Garment manufacturer / exporter buying fabric** | GSM/width/composition, kg pricing, swatches | Fabric catalog, RFQ |
| **Corporate uniform buyer** | Customization, embroidery, repeat batches | Garments, OEM/ODM, RFQ |
| **International buyer** | Incoterms, documents, currency clarity | Export pages, RFQ, portal |
| **Sales executive (staff)** | RFQ inbox, quote builder, follow-ups | Filament admin |
| **Merchandiser / production (staff)** | Order status, production milestones | Filament admin |
| **Accounts (staff)** | Payment proof checks, invoices | Filament admin |
| **Admin / owner** | Reporting, roles, content | Filament admin |

## 6. Scope summary

**In scope (Phase 2):** public catalog (fabrics + garments), SEO site, OTP-gated RFQ and sample request, buyer accounts, quotes with revisions, orders with payment milestones, admin panel, notifications, WordPress migration with redirects.

**Out of scope for now [PROPOSED]:** multi-currency checkout, multi-language, full ERP/inventory, mobile apps, marketplace/multi-vendor, automated Alibaba sync (manual CSV mapping only; Alibaba ToS blocks scraping).

Detail is in `MVP_SCOPE.md`.

## 7. Guiding principles

1. **Quote-first, not cart-first.** The primary conversion is a qualified RFQ; direct payment is for samples and accepted quotes.
2. **Server owns the rules.** MOQ, tier pricing and totals are always computed and validated in Laravel.
3. **No data before OTP.** No lead is written and no admin notification is sent until email OTP succeeds. This carries over from Phase 1 [CONFIRMED].
4. **Two catalogs, one model.** Fabrics and garments share a base product model with typed specs and different order units.
5. **SEO is a feature.** Server-rendered pages, clean URLs, structured data, 301 redirects from every old URL.
6. **Strangler migration.** Run new and old side by side; cut over only when redirects and RFQ flow are verified.
7. **Deliver complete, deployable units.** Whole files and migrations, not fragments.
8. **Namespace design tokens.** Keep the `sg-` prefix convention (CSS variables and component class names) from Phase 1 [CONFIRMED].

## 8. Key risks

| Risk | Impact | Mitigation |
|---|---|---|
| Missing business data (MOQs, price rules, certifications, capacity) | Blocks catalog and copy | Collect via the fabric/garment data collector; track in `TASK_TRACKER.md` |
| SEO drop at cutover | Lost leads | Full URL inventory, one-to-one 301 map, crawl test, Search Console monitoring |
| Scope creep into ERP | Delays launch | MVP cut-line in `MVP_SCOPE.md` |
| Payment complexity (domestic and export) | Rework | Milestone model; manual TT proof flow before gateway automation |
| Email deliverability | Missed OTPs and quotes | Transactional provider from day one; SPF/DKIM/DMARC |
| Single developer capacity | Slow delivery | Phase gates, Filament to avoid hand-built admin |

## 9. Open decisions (affect everything)

1. Public prices, or "request quote" only? **[TO CONFIRM]**
2. Garments: made-to-order only, or also ready stock? **[TO CONFIRM]**
3. Domestic only at launch, or international buyers too? **[TO CONFIRM]**
4. Retain WordPress for blog only, or move content to Laravel? **[TO CONFIRM]**
5. Verified company figures (capacity, certifications, "since" year: live site shows both 2008 and 2018). **[TO CONFIRM]**

## 10. Document map

| # | File | Purpose |
|---|---|---|
| 1 | PROJECT_OVERVIEW.md | This file |
| 2 | PROJECT_REQUIREMENTS.md | Functional and non-functional requirements |
| 3 | MVP_SCOPE.md | What ships first |
| 4 | SYSTEM_ARCHITECTURE.md | Laravel + Next.js design |
| 5 | DATABASE_DESIGN.md | Tables and relationships |
| 6 | API_ENDPOINTS.md | REST API contract |
| 7 | BUSINESS_LOGIC.md | Core B2B rules |
| 8 | UI_UX_GUIDELINES.md | Design system and UX rules |
| 9 | LOCAL_SETUP.md | Developer setup |
| 10 | TASK_TRACKER.md | Progress and open items |

Related Figma assets: Phase 1 WordPress and Phase 2 architecture boards (FigJam), and the Phase 2 "App Structure" page tree in the Sarjan Global design file.