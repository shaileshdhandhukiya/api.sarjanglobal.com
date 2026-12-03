# PROJECT_REQUIREMENTS.md — Sarjan Global Phase 2

Priority key: **M** = must (MVP), **S** = should (post-MVP, near term), **C** = could (later).
Status key: CONFIRMED / PROPOSED / TO CONFIRM (see `PROJECT_OVERVIEW.md`).

---

## 1. Catalog (CAT)

| ID | Requirement | Pri | Status |
|---|---|---|---|
| CAT-1 | Two product types: **fabric** and **garment**, sharing a base model with type-specific specs | M | PROPOSED |
| CAT-2 | Fabric specs: composition/blend, GSM, width, finish, dyed/greige, shade/color list, notes | M | CONFIRMED (earlier plan) |
| CAT-3 | Garment specs: style, fabric used, size range, colors, customization options, packing | M | CONFIRMED |
| CAT-4 | Hierarchical categories (fabrics: Cotton, Poly-Cotton, Fleece, French Terry, Rib & Collar, Matty, Custom GSM; garments: T-shirts, Polo, Hoodies, Sweatshirts, Corporate Wear) | M | CONFIRMED |
| CAT-5 | Product gallery (multiple images, optional video later) | M | PROPOSED |
| CAT-6 | MOQ per product (and optionally per color), unit-aware (kg or pieces) | M | CONFIRMED (MOQ snippet in Phase 1) |
| CAT-7 | Quantity-tier pricing per product or variant, or "quote only" flag | M | PROPOSED |
| CAT-8 | Lead time per product (days range) | M | PROPOSED |
| CAT-9 | Link garment ↔ fabric used ("made from this fabric", "fabric used") | S | PROPOSED |
| CAT-10 | Size chart per garment | S | PROPOSED |
| CAT-11 | Stock availability badge (only if garments are held in ready stock) | C | TO CONFIRM |
| CAT-12 | Bulk product import via CSV (also used to migrate WooCommerce data and Alibaba listings mapped manually) | M | PROPOSED |
| CAT-13 | Draft/published/archived states with scheduled publish | S | PROPOSED |

## 2. Search and discovery (SRC)

| ID | Requirement | Pri |
|---|---|---|
| SRC-1 | Full-text search across name, category, composition, SKU | M |
| SRC-2 | Filters: type, category, GSM range, composition, width, finish, MOQ range, lead time | M |
| SRC-3 | Filter state in URL (shareable); only curated filter combos are indexable | M |
| SRC-4 | Typo tolerance and synonyms ("tee", "t-shirt", "single jersey") | S |
| SRC-5 | Related products and "also made from this fabric" modules | S |

## 3. Order builder (ORD-B)

| ID | Requirement | Pri |
|---|---|---|
| OB-1 | **Fabric builder:** quantity in kg/ton/roll (unit configurable), shade selection, optional finish | M |
| OB-2 | **Garment builder:** size × color quantity matrix, live per-color and total quantity | M |
| OB-3 | Live MOQ validation with clear messages (rust accent only for constraints) | M |
| OB-4 | Live tier price indicator when pricing is public | S |
| OB-5 | Customization options: print, embroidery, labels, packing, notes | M |
| OB-6 | Attach artwork/tech pack files (type and size restricted) | M |
| OB-7 | Save builder state locally until submission | S |
| OB-8 | "Add to RFQ list" so buyers can combine multiple products in one RFQ | M |

## 4. RFQ and sample requests (RFQ)

| ID | Requirement | Pri | Status |
|---|---|---|---|
| RFQ-1 | Multi-step RFQ form pre-filled from product context | M | PROPOSED |
| RFQ-2 | **Nothing is stored and no admin notification is sent until email OTP is verified** | M | CONFIRMED |
| RFQ-3 | OTP: 15-minute expiry, rate limit 3 per hour per email/IP, resend cooldown | M | CONFIRMED (Phase 1 values) |
| RFQ-4 | Honeypot + lightweight anti-bot in addition to OTP; server-side validation always | M | CONFIRMED (pattern) |
| RFQ-5 | RFQ reference number (e.g. `RFQ-2026-000123`) shown and emailed | M | PROPOSED |
| RFQ-6 | RFQ line items preserve product snapshot (specs at time of request) | M | PROPOSED |
| RFQ-7 | Guest RFQ allowed; RFQ auto-linked to account on first login with same verified email | M | PROPOSED |
| RFQ-8 | Sample request flow (free or paid per rule) with courier address | M | PROPOSED |
| RFQ-9 | Buyer-staff message thread on each RFQ with attachments | S | PROPOSED |
| RFQ-10 | Confirmation email to buyer, new-RFQ email to sales team | M | CONFIRMED (Phase 1 pattern) |

## 5. Quotes (QUO)

| ID | Requirement | Pri |
|---|---|---|
| QUO-1 | Staff build quote from RFQ: lines, unit price, quantity, taxes, shipping, validity date, terms | M |
| QUO-2 | Quote **versioning**: every revision creates a new version; history is read-only | M |
| QUO-3 | Quote PDF generation (branded) and email delivery | M |
| QUO-4 | Buyer actions: accept, request changes (with comments), decline | M |
| QUO-5 | Quote expiry with reminder notifications | S |
| QUO-6 | Currency per quote (INR or USD at MVP) | S |
| QUO-7 | Internal approval step for discounts above a threshold | C |

## 6. Orders (ORD)

| ID | Requirement | Pri |
|---|---|---|
| ORD-1 | Accepted quote converts to order (one click, copies lines and terms) | M |
| ORD-2 | Order status pipeline (see `BUSINESS_LOGIC.md`) | M |
| ORD-3 | Payment milestones per order (advance, pre-shipment, balance) | M |
| ORD-4 | Production milestones with dates and notes | S |
| ORD-5 | Shipment records (courier/forwarder, tracking number, Incoterm) | M |
| ORD-6 | Reorder: duplicate a past order into a new RFQ | S |
| ORD-7 | Order cancellation rules and audit trail | M |

## 7. Payments and invoicing (PAY)

| ID | Requirement | Pri | Status |
|---|---|---|---|
| PAY-1 | Manual bank transfer / TT with proof upload and staff verification | M | PROPOSED |
| PAY-2 | Razorpay for domestic online payments | S | TO CONFIRM |
| PAY-3 | Stripe for international card payments | S | TO CONFIRM |
| PAY-4 | Verified webhooks, idempotent processing, full payment event log | M (when gateways go live) | PROPOSED |
| PAY-5 | Proforma invoice, commercial invoice, packing list PDFs | M | PROPOSED |
| PAY-6 | GST handling for domestic orders (GSTIN capture, tax lines) | M | TO CONFIRM |
| PAY-7 | Credit terms for approved buyers | C | TO CONFIRM |

## 8. Accounts and portal (ACC)

| ID | Requirement | Pri |
|---|---|---|
| ACC-1 | Passwordless login via email OTP (password optional later) | M |
| ACC-2 | Company profile: legal name, GSTIN/tax ID, addresses, contacts | M |
| ACC-3 | Dashboard: open RFQs, quotes awaiting action, active orders, payments due | M |
| ACC-4 | RFQ, quote, order, sample and document history | M |
| ACC-5 | Saved products and reorder lists | S |
| ACC-6 | Team members under one company with roles | C |
| ACC-7 | Approval flag for wholesale pricing visibility | S |

## 9. Admin panel (ADM, Filament)

| ID | Requirement | Pri |
|---|---|---|
| ADM-1 | Product/variant/tier/media management with CSV import and export | M |
| ADM-2 | RFQ inbox: filters, assignment, status, notes, SLA indicators | M |
| ADM-3 | Quote builder with PDF preview and revision history | M |
| ADM-4 | Order management, milestones, payment verification, shipments | M |
| ADM-5 | Company/user management, role-based access | M |
| ADM-6 | Content management: pages, case studies, FAQs, banners, SEO fields | S |
| ADM-7 | Redirect manager | M |
| ADM-8 | Dashboard widgets: RFQs this week, quote conversion, orders by status | S |
| ADM-9 | Activity/audit log viewer | M |
| ADM-10 | Email template editor (limited) | C |

Roles: `admin`, `sales`, `merchandiser`, `accounts`, `content` (permissions in `BUSINESS_LOGIC.md`).

## 10. Content and SEO (SEO)

| ID | Requirement | Pri |
|---|---|---|
| SEO-1 | Server-rendered or ISR pages for all public routes | M |
| SEO-2 | Unique title/description per page, canonical URLs, Open Graph | M |
| SEO-3 | JSON-LD: Organization, Product, BreadcrumbList, FAQPage | M |
| SEO-4 | XML sitemaps split by section, `robots.txt` | M |
| SEO-5 | 301 redirect map from all legacy WordPress URLs | M |
| SEO-6 | Blog and resources (WordPress headless or in-app) | S |
| SEO-7 | Country/market landing pages | S |
| SEO-8 | Image optimization (AVIF/WebP, sizes, lazy loading) | M |

## 11. Notifications (NTF)

| ID | Requirement | Pri |
|---|---|---|
| NTF-1 | Transactional email: OTP, RFQ received, quote sent/revised/expiring, order confirmed, payment received, shipped | M |
| NTF-2 | Staff alerts: new RFQ, buyer response to quote, payment proof uploaded | M |
| NTF-3 | WhatsApp notifications via provider | C (TO CONFIRM provider) |
| NTF-4 | In-portal notification center | C |

## 12. Integrations (INT)

| ID | Integration | Pri | Status |
|---|---|---|---|
| INT-1 | Transactional email (SES, Postmark or Resend) | M | TO CONFIRM provider |
| INT-2 | Razorpay | S | TO CONFIRM |
| INT-3 | Stripe | S | TO CONFIRM |
| INT-4 | S3-compatible storage | M | PROPOSED |
| INT-5 | Meilisearch | M | PROPOSED |
| INT-6 | Cloudflare (DNS, CDN, WAF) | M | PROPOSED |
| INT-7 | Shipping/logistics API | C | TO CONFIRM |
| INT-8 | WhatsApp provider | C | TO CONFIRM |
| INT-9 | Google Analytics, Search Console, Bing Webmaster | M | CONFIRMED (Site Kit in use) |
| INT-10 | Alibaba catalog sync | C | CSV mapping only; scraping not allowed |

## 13. Non-functional requirements (NFR)

| ID | Category | Requirement |
|---|---|---|
| NFR-1 | Performance | Public pages LCP < 2.5 s on mid-range mobile; ISR for catalog; API p95 < 400 ms for catalog reads |
| NFR-2 | Availability | Target 99.5% for public site; background jobs retryable |
| NFR-3 | Security | HTTPS only, cookie-based auth (Sanctum), CSRF, rate limiting, input validation, signed upload URLs, RBAC, audit log |
| NFR-4 | Privacy | Collect only needed buyer data; document retention; consent and privacy page |
| NFR-5 | Accessibility | WCAG 2.1 AA for forms, matrix, navigation |
| NFR-6 | SEO | Core Web Vitals pass, structured data valid, no index bloat from filters |
| NFR-7 | Reliability | Daily DB backups, tested restore, queue failure alerts |
| NFR-8 | Observability | Error tracking, request logs, queue dashboard (Horizon), uptime checks |
| NFR-9 | Maintainability | Typed code, tests on pricing/MOQ/status rules, CI on every PR |
| NFR-10 | Scalability | Stateless web tier, horizontal scale for Next.js; read replicas/caching before sharding |
| NFR-11 | Email | SPF, DKIM, DMARC configured; bounce handling |
| NFR-12 | Browser support | Latest two versions of Chrome, Edge, Safari, Firefox; iOS Safari and Android Chrome |

## 14. Constraints and assumptions

1. Single development team at start; Filament used to avoid hand-built admin screens.
2. Hosting provider not yet chosen (VPS/AWS/managed) **[TO CONFIRM]**.
3. Product data quality depends on factory input; a data-collection tool/process is required.
4. Legal pages (terms, privacy, return/sample policy) must be supplied by the business.
5. Verified company statistics and certification details must be provided before publishing.

## 15. Traceability

Each requirement ID is referenced by tasks in `TASK_TRACKER.md` and by acceptance criteria in `MVP_SCOPE.md`.