# MVP_SCOPE.md — Sarjan Global Phase 2

## 1. MVP definition

> A buyer can find a fabric or garment, build a bulk order, request a quote with verified email, receive and accept a quote, and the team can turn it into an order and record payments, all on the new Next.js + Laravel platform, with no loss of SEO from the old WordPress site.

The MVP is **quote-led**. Online card payments and advanced portal features come after.

## 2. In scope for MVP

### 2.1 Public site
- Home, About, Manufacturing, OEM/ODM, Contact, FAQs, Terms, Privacy
- Fabrics hub → category → product
- Garments hub → category → product
- Search with core filters (type, category, GSM, composition, MOQ)
- Export/market pages: **at most 2–3 pilot pages** (e.g. UAE, UK) to prove the template
- Resources/blog: link out to existing WordPress blog (no migration yet)

### 2.2 Order building and RFQ
- Fabric builder (kg + shade) and garment builder (size × color matrix)
- MOQ validation, customization fields, file attachments
- RFQ flow with **email OTP gate** (no data stored before verification)
- Sample request flow
- Confirmation emails and RFQ reference numbers

### 2.3 Buyer accounts
- OTP login, company profile
- Dashboard, RFQ list/detail, quote list/detail (accept / request changes / decline), order list/detail, documents

### 2.4 Admin (Filament)
- Products, variants, tiers, media, categories, CSV import
- RFQ inbox and assignment, internal notes
- Quote builder with versions and PDF
- Orders with status pipeline and payment milestones
- Manual payment proof verification
- Users, companies, roles, audit log, redirects

### 2.5 Platform
- Cloudflare, S3 storage, Meilisearch, Redis queues (Horizon), transactional email
- Sitemaps, structured data, 301 redirect map, analytics tags
- Staging environment, backups, error tracking

## 3. Out of scope for MVP (parked)

| Item | Target |
|---|---|
| Razorpay and Stripe online payments | Release 2 |
| WhatsApp notifications | Release 2 |
| Team members under one company | Release 3 |
| Saved lists / reorder | Release 2 |
| Credit terms and approvals | Release 3 |
| Inventory by variant, ready-stock badges | Only if garments held in stock |
| Multi-currency display, multi-language | Release 3+ |
| Shipping carrier API and tracking sync | Release 3 |
| Alibaba automated sync | Not planned (ToS); CSV only |
| Native mobile apps | Not planned |

## 4. Release slices

| Release | Weeks | Contents | Exit criteria |
|---|---|---|---|
| **R0 Foundation** | 1–3 | Repos, CI, Laravel skeleton, auth/OTP, Filament, base models, WP product import, Next.js shell + tokens | Staging deploy; product import runs; OTP login works |
| **R1 Catalog + RFQ** | 4–7 | Catalog pages, search, order builders, RFQ flow, admin RFQ inbox, emails | End-to-end RFQ on staging; Lighthouse SEO ≥ 90 on catalog pages |
| **R2 Quotes + Orders** | 8–11 | Quote builder/PDF/versions, buyer accept flow, orders, milestones, portal basics | Quote → accepted → order on staging with real sample data |
| **R3 Money + Launch prep** | 12–14 | Manual payment proof flow, invoices/proforma PDFs, sample payments (if applicable), content pages, redirects | Full test script passes; redirects verified by crawl |
| **R4 Launch** | 15–16 | Load/security test, DNS cutover, monitoring, WordPress read-only fallback | Live; 404 rate < agreed threshold for 2 weeks |

Weeks assume one full-time developer; compress if the team grows.

## 5. Acceptance criteria (selected, by feature)

**Catalog**
- A product page shows spec table, MOQ in correct unit, gallery, lead time, breadcrumbs, JSON-LD, and a sticky "Request Quote" button.
- Changing a product in admin refreshes its public page within 60 seconds (on-demand revalidation).

**Order builder**
- Garment matrix totals update instantly; a color below its MOQ shows a rust-colored constraint message and blocks submission.
- Server rejects any submission whose totals or MOQ do not validate, regardless of client state.

**RFQ**
- No row exists in `rfqs` until OTP is verified. Verified OTP creates the RFQ, sends buyer + staff emails, and shows the reference number.
- Fourth OTP request within an hour for the same email is refused with a clear message.

**Quote**
- Staff can create version 2 of a quote; version 1 remains viewable but locked.
- Buyer "request changes" returns the quote to the sales queue with the buyer's comment.

**Order**
- Accepting a quote creates exactly one order (idempotent on double-click).
- Marking an advance payment verified moves the order to "In production queue" and notifies the buyer.

**SEO / migration**
- Every legacy URL in the inventory resolves via a single 301 to the correct new URL (automated crawl test).
- Sitemaps list only canonical, indexable URLs.

**Security**
- Portal routes unreachable without a session; admin reachable only by staff roles.
- Uploads restricted by type/size and served through signed URLs.

## 6. Cut-line (if time is short, drop in this order)

1. Export country pages (keep 1 pilot page)
2. Search synonyms/typo tolerance
3. Buyer–staff message thread (use email replies)
4. Production milestones (keep status only)
5. Dashboard widgets
6. Sample paid checkout (keep free sample request)

**Never cut:** OTP gate, server-side MOQ validation, redirects, backups, audit log, quote versioning.

## 7. Launch checklist (summary)

- [ ] All MVP acceptance criteria pass on staging
- [ ] Product data imported and reviewed (images, specs, MOQ, lead time)
- [ ] Verified company figures and certifications entered
- [ ] Legal pages approved
- [ ] SPF/DKIM/DMARC passing; test OTP and quote emails delivered to major inbox providers
- [ ] Redirect map loaded and crawl-tested
- [ ] Analytics, Search Console and Bing verified on new site
- [ ] Backups and restore tested
- [ ] Rollback plan: DNS can point back to WordPress within minutes
- [ ] Staff trained on RFQ → quote → order workflow

## 8. Dependencies from the business

| Needed | Used by | Owner |
|---|---|---|
| Final product list with specs, MOQ, lead time | Catalog | Product/factory team |
| Pricing model decision (public vs quote-only) | Product pages, builder | Owner |
| Verified stats and certifications | Home, About | Owner |
| Payment details (bank accounts, TT instructions) | Payments | Accounts |
| Legal copy (terms, privacy, sample policy) | Legal pages | Owner/legal |
| Email domain access for SPF/DKIM | Notifications | Developer + owner |
| Photography for top products | Catalog | Marketing |