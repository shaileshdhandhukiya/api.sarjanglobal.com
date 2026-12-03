# API_ENDPOINTS.md — Sarjan Global Phase 2

Base URL: `https://api.sarjanglobal.com/api/v1` · Format: JSON · Status: **PROPOSED**

## 1. Conventions

| Topic | Rule |
|---|---|
| Auth | Sanctum cookie session. Call `GET /sanctum/csrf-cookie` first, then send `X-XSRF-TOKEN` on state-changing requests. Send `credentials: include` from Next.js. |
| IDs in URLs | `uuid` for buyer-facing resources (RFQs, quotes, orders); `slug` for catalog |
| Pagination | `?page=1&per_page=24` → `{data:[], meta:{current_page,last_page,total}, links:{}}` |
| Sorting/filtering | `?sort=-created_at&filter[status]=new` |
| Dates | ISO 8601 UTC |
| Money | `{ "amount": "12500.00", "currency": "INR" }` |
| Quantities | `{ "value": "500.000", "unit": "kg" }` |
| Errors | RFC 7807-style (below) |
| Idempotency | `Idempotency-Key` header on `POST` that creates RFQs, orders, payments |
| Rate limits | Default 60/min per IP; OTP and RFQ endpoints stricter (below) |
| Versioning | URL prefix `/v1`; additive changes only inside a version |

**Error shape**
```json
{
  "message": "The given data was invalid.",
  "code": "validation_failed",
  "errors": { "items.0.matrix.Navy.M": ["Minimum per colour is 100 pieces."] },
  "request_id": "9f2c..."
}
```
Common codes: `validation_failed`, `unauthenticated`, `forbidden`, `not_found`, `otp_invalid`, `otp_expired`, `otp_rate_limited`, `moq_not_met`, `invalid_state_transition`, `payment_conflict`.

## 2. Public: catalog

| Method | Path | Purpose |
|---|---|---|
| GET | `/categories` | Tree; `?type=fabric|garment` |
| GET | `/categories/{type}/{slug}` | Category + SEO fields + facets |
| GET | `/products` | List/search. Filters: `type, category, gsm_min, gsm_max, composition, width, finish, moq_max, lead_time_max, q` |
| GET | `/products/{type}/{slug}` | Product detail (variants, tiers, media, links, specs) |
| GET | `/products/{type}/{slug}/related` | Related + fabric/garment links |
| GET | `/search/suggest?q=` | Typeahead (name, category, composition) |
| GET | `/facets?type=fabric` | Facet counts for filters |
| GET | `/sitemap/{section}` | URL lists for Next.js sitemaps (`fabrics`, `garments`, `pages`) |

**Example: product response (abridged)**
```json
{
  "data": {
    "uuid": "…", "type": "garment", "name": "Classic Piqué Polo", "slug": "classic-pique-polo",
    "category": { "slug": "polo-shirts", "name": "Polo Shirts" },
    "order_unit": "piece",
    "moq": "100", "moq_per_color": "50",
    "lead_time": { "min_days": 25, "max_days": 35 },
    "pricing": { "mode": "quote_only" },
    "specs": { "fit": "Regular", "sizes": ["S","M","L","XL","XXL"], "customization": ["print","embroidery","woven label"] },
    "variants": [{ "id": 101, "color_name": "Navy", "color_hex": "#1F2A5A" }],
    "price_tiers": [],
    "media": [{ "url": "https://cdn…/polo-1.avif", "alt": "Navy polo front", "primary": true }],
    "links": { "made_from": [{ "slug": "pique-cotton-220", "name": "Cotton Piqué 220 GSM" }] }
  }
}
```
(Values are illustrative placeholders, not real catalog data.)

## 3. Public: content

| Method | Path | Purpose |
|---|---|---|
| GET | `/pages/{slug}` | CMS page blocks + SEO |
| GET | `/case-studies`, `/case-studies/{slug}` | |
| GET | `/faqs?group=` | |
| GET | `/settings/public` | Verified stats, certifications, contact details |
| GET | `/redirects` | Active redirect rules (cached by Next.js) |
| POST | `/contact/otp/send`, `/contact/otp/verify` | Contact form with the same OTP gate |
| GET | `/health` | Uptime check |

## 4. Public: RFQ and samples (OTP-gated)

No database row is created until `verify` succeeds.

| Method | Path | Purpose | Limits |
|---|---|---|---|
| POST | `/rfq/drafts` | Validate payload, store draft in Redis (30 min), return `draft_token` | 20/hour/IP |
| POST | `/rfq/otp/send` | Email OTP for the draft | 3/hour per email and IP, 60 s resend cooldown |
| POST | `/rfq/otp/verify` | Verify OTP, create RFQ, send emails, return `{reference, uuid}` | 5 attempts per code |
| POST | `/rfq/attachments/sign` | Signed upload URL for artwork (before draft submit) | 10/hour/IP |
| POST | `/samples/drafts`, `/samples/otp/send`, `/samples/otp/verify` | Same pattern for sample requests | same |

**`POST /rfq/drafts` body**
```json
{
  "contact": { "name": "…", "email": "buyer@example.com", "phone": "+91…", "company": "…", "country": "AE" },
  "delivery": { "city": "Dubai", "incoterm": "FOB", "target_date": "2027-02-15" },
  "items": [
    { "product_id": "uuid", "unit": "piece",
      "matrix": { "Navy": { "M": 100, "L": 150 }, "Black": { "M": 100, "L": 100 } },
      "customization": { "print": "2-colour chest print", "label": "woven" },
      "attachments": ["upload_key_1"], "notes": "…" },
    { "product_id": "uuid", "unit": "kg", "total_qty": "1500", "shades": ["White", "Navy"] }
  ],
  "notes": "…",
  "honeypot": ""
}
```
Response `201`: `{ "draft_token": "…", "expires_in": 1800, "validation": { "totals": [...], "moq_ok": true } }`

**`POST /rfq/otp/verify` body:** `{ "draft_token": "…", "otp": "123456" }` → `201 { "reference": "RFQ-2026-000123", "uuid": "…" }`

## 5. Auth (buyer)

| Method | Path | Purpose |
|---|---|---|
| GET | `/sanctum/csrf-cookie` | CSRF cookie |
| POST | `/auth/otp/send` | `{email}`; same email returns generic response to avoid account enumeration |
| POST | `/auth/otp/verify` | `{email, otp}` → session cookie; creates user if new |
| POST | `/auth/logout` | |
| GET | `/me` | Current user + companies + permissions |
| PATCH | `/me` | Update profile |

## 6. Buyer portal (auth required, scoped to the buyer's company)

| Method | Path | Purpose |
|---|---|---|
| GET/PATCH | `/company` | Profile, GSTIN/tax ID |
| GET/POST/PATCH/DELETE | `/company/addresses` | |
| GET | `/dashboard` | Counts and next actions |
| GET | `/rfqs`, `/rfqs/{uuid}` | History and detail |
| GET/POST | `/rfqs/{uuid}/messages` | Thread (+ attachments) |
| POST | `/rfqs/{uuid}/duplicate` | Start a new draft from an old RFQ (reorder) |
| GET | `/quotes`, `/quotes/{uuid}` | Includes version history |
| POST | `/quotes/{uuid}/accept` | Body `{ "accepted_terms": true }`; idempotent; creates order |
| POST | `/quotes/{uuid}/request-changes` | `{ "comment": "…", "items": [...] }` |
| POST | `/quotes/{uuid}/decline` | `{ "reason": "…" }` |
| GET | `/quotes/{uuid}/pdf` | Signed URL |
| GET | `/orders`, `/orders/{uuid}` | Status, items, milestones, shipments, documents |
| GET | `/orders/{uuid}/timeline` | Status + production updates |
| POST | `/orders/{uuid}/payments/proof/sign` | Signed upload URL for proof |
| POST | `/orders/{uuid}/payments` | `{ milestone_id, method:"bank_transfer", amount, payer_reference, received_on, proof_key }` |
| POST | `/orders/{uuid}/payments/online` | Start Razorpay/Stripe session (Release 2) |
| GET | `/orders/{uuid}/documents` | Proforma, invoices, packing list |
| GET | `/samples`, `/samples/{uuid}` | |
| GET/POST/DELETE | `/saved-products` | |
| GET/PATCH | `/notifications/preferences` | |

## 7. Webhooks (Release 2)

| Method | Path | Verification |
|---|---|---|
| POST | `/webhooks/razorpay` | HMAC signature header |
| POST | `/webhooks/stripe` | `Stripe-Signature` + endpoint secret |
| POST | `/webhooks/email` | Bounce/complaint events from the email provider |

Handler rules: verify signature → store raw payload → enqueue → process idempotently by gateway reference → respond `200` quickly.

## 8. Admin and internal endpoints

Staff work in Filament, which talks to Eloquent directly. A small internal API exists only for:

| Method | Path | Purpose | Auth |
|---|---|---|---|
| POST (Laravel → Next.js) | `{WEB}/api/revalidate` | Revalidate tags/paths on product, category, page changes | Shared secret header |
| POST | `/internal/search/reindex` | Rebuild Meilisearch index | Staff token / CLI |
| POST | `/internal/imports/products` | Trigger CSV import (file already in S3) | Staff |

Artisan commands: `products:import`, `redirects:import`, `search:reindex`, `quotes:expire`, `sitemap:warm`.

## 9. Status transition endpoints (staff-side actions available in Filament)

| Action | Effect | Guard |
|---|---|---|
| Assign RFQ | sets `assigned_to`, status → `in_review` | role sales |
| Send quote | status → `sent`, PDF + email | quote complete, validity set |
| Revise quote | creates version n+1, previous → `superseded` | only from `changes_requested` or `sent` |
| Verify payment | payment → `verified`, milestone updates, order may advance | role accounts |
| Update order status | per allowed transitions | role merchandiser |
| Add shipment | creates shipment, optionally status → `shipped` | |

## 10. Rate limit table

| Group | Limit |
|---|---|
| Public GET | 120/min/IP (cached at edge) |
| `/auth/otp/send`, `/rfq/otp/send`, `/samples/otp/send` | 3/hour/email, 6/hour/IP, 60 s cooldown |
| `/*/otp/verify` | 5 attempts/code; 10/hour/IP |
| Authenticated API | 120/min/user |
| Uploads (sign) | 30/hour/user |

## 11. Frontend client notes (Next.js)

- Generate TypeScript types from an OpenAPI spec (`scribe` or `l5-swagger`); store spec at `/docs/openapi.json`.
- One `apiFetch` wrapper: base URL, CSRF handling, request-ID header, error normalisation.
- Server components forward the incoming `cookie` header for portal pages.
- Do not trust client totals; always display server-returned totals.

## 12. Testing

- Pest feature tests per endpoint group (auth, RFQ gate, quote accept idempotency, payment proof).
- Contract tests: OpenAPI schema vs responses.
- Playwright E2E: RFQ happy path, MOQ failure, OTP rate limit, quote accept.