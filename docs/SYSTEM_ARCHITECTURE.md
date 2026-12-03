# SYSTEM_ARCHITECTURE.md — Sarjan Global Phase 2

## 1. Architecture at a glance

```
                          Cloudflare (DNS, CDN, WAF)
                                     │
        ┌────────────────────────────┴────────────────────────────┐
        │                                                         │
 www.sarjanglobal.com                                   api.sarjanglobal.com
 Next.js (App Router)                                   Laravel 12 API
 • SSR/ISR catalog + SEO pages                          • Sanctum cookie auth
 • RFQ + order builder                                  • Domain modules
 • Buyer portal                                         • Horizon queues (Redis)
        │                                               • MySQL 8, S3, Meilisearch
        │                                                         │
        └──────────── REST/JSON + signed URLs ────────────────────┘
                                     │
 admin.sarjanglobal.com ── Filament (same Laravel app) ── staff only
 cms.sarjanglobal.com   ── WordPress, blog only, headless (optional)
```

| Domain | Runs | Audience |
|---|---|---|
| `www.sarjanglobal.com` | Next.js | Public + buyers |
| `api.sarjanglobal.com` | Laravel REST API | Next.js, admin |
| `admin.sarjanglobal.com` | Filament (same Laravel codebase) | Staff only |
| `cms.sarjanglobal.com` | WordPress (optional) | Content editors |

Status: **PROPOSED** (nothing in this document is deployed yet).

## 2. Technology choices

| Layer | Choice | Reason |
|---|---|---|
| Frontend | Next.js (App Router), React, TypeScript, Tailwind | SSR/ISR for SEO, rich client interactions for builder/RFQ |
| Data fetching | Server components + TanStack Query for client state | Fast first paint; cache control per route |
| Forms | React Hook Form + Zod | Shared validation patterns |
| Backend | Laravel 12, PHP 8.3 | Mature, fast to build B2B workflows |
| Admin | Filament | CRUD and workflows without a separate admin app |
| Auth | Laravel Sanctum (cookie/SPA mode) | Secure HTTP-only cookies, CSRF |
| Authorization | spatie/laravel-permission (roles/permissions) | Standard RBAC |
| Database | MySQL 8 | Team familiarity, JSON columns for specs |
| Cache/queue | Redis + Laravel Horizon | Background jobs with visibility |
| Search | Meilisearch via Laravel Scout | Fast filters and typo tolerance |
| Storage | S3-compatible (AWS S3, Cloudflare R2, etc.) | Images, attachments, PDFs |
| PDF | barryvdh/laravel-dompdf or Browsershot | Quotes, invoices, packing lists |
| Email | Amazon SES, Postmark or Resend | Deliverability and logs |
| Monitoring | Sentry + uptime monitor + Horizon dashboard | Errors, jobs, availability |
| CI/CD | GitHub Actions | Lint, test, build, deploy |

## 3. Repository layout

Recommended: two repos (or a monorepo with two apps).

```
sarjan-api/                 # Laravel 12
├─ app/
│  ├─ Domain/               # business modules (see §4)
│  ├─ Http/Controllers/Api/V1/
│  ├─ Http/Resources/
│  ├─ Filament/Resources/
│  ├─ Jobs/  Notifications/  Policies/
├─ database/migrations  seeders  factories
├─ routes/api.php  routes/web.php
└─ tests/

sarjan-web/                 # Next.js
├─ app/                     # routes (see page tree in Figma)
├─ components/              # ui, catalog, builder, rfq, portal
├─ lib/                     # api client, zod schemas, seo helpers
├─ styles/                  # tokens (sg- namespaced)
└─ tests/ (Playwright)
```

## 4. Backend module map (Laravel)

| Module | Responsibility |
|---|---|
| Identity | Users, OTP challenges, sessions, roles |
| Company | Companies, addresses, membership |
| Catalog | Categories, products, variants, specs, media, price tiers, fabric↔garment links |
| Search | Scout indexing, filter facets |
| Rfq | RFQs, items, attachments, messages, OTP gate |
| Quote | Quotes, versions, items, PDF, acceptance |
| Order | Orders, items, status machine, production milestones |
| Payment | Milestones, transactions, proof uploads, gateway adapters, webhooks |
| Shipment | Shipments, tracking, documents |
| Sample | Sample requests and fees |
| Content | Pages, case studies, FAQs, redirects, SEO meta |
| Notification | Email templates, channels, logs |
| Audit | Activity log |

Rules for modules: no controller contains business logic; use **Actions/Services** (e.g. `CreateRfqAction`, `ReviseQuoteAction`); state transitions go through a state machine class; policies guard every resource.

## 5. Key request flows

### 5.1 Public catalog page (ISR)
1. Browser requests `/garments/polo-shirts/classic-pique-polo`.
2. Cloudflare serves cached HTML if fresh; otherwise Next.js regenerates.
3. Next.js server component calls `GET /api/v1/products/{slug}` (internal network or public API).
4. Laravel returns product + variants + tiers + media URLs + related items.
5. When staff save the product in Filament, Laravel calls `POST /api/revalidate` on Next.js with a signed secret; Next revalidates that product, its category and hubs.

### 5.2 RFQ with OTP gate
```
Browser → POST /rfq/drafts            (stores nothing permanent; returns draft token held in cache/Redis, TTL 30 min)
Browser → POST /rfq/otp/send          (rate-limited; email OTP, 15-min expiry)
Browser → POST /rfq/otp/verify        (verifies OTP + draft token)
Laravel → creates RFQ + items + company/user link in one DB transaction
Laravel → dispatches jobs: buyer confirmation email, staff alert, search/audit entries
```
Principle: **drafts live only in cache; the database gets the RFQ only after verification.**

### 5.3 Quote revision loop
Staff create quote v1 → PDF job → email → buyer opens portal → "request changes" → quote status `changes_requested`, task to sales → staff create v2 (v1 locked) → loop until `accepted`.

### 5.4 Payment proof
Buyer uploads proof (signed upload URL → S3) → `payments` row `proof_submitted` → accounts verify in Filament → milestone `paid` → order status advances → notifications.

## 6. Authentication and authorization

- **Buyers:** email OTP login → Sanctum session cookie on `.sarjanglobal.com` (SameSite=Lax, Secure, HttpOnly). Next.js calls the API with `credentials: 'include'`; CSRF cookie via `/sanctum/csrf-cookie`.
- **Staff:** Filament login with password + 2FA (recommended), restricted to staff roles and optional IP allow-list at Cloudflare.
- **Roles:** `admin`, `sales`, `merchandiser`, `accounts`, `content`, `buyer`.
- **Policies:** buyers can only see records of their own company; staff access by permission.
- **Server components** forward the incoming cookie to the API for personalised portal pages.

## 7. Data and caching strategy

| Data | Cache |
|---|---|
| Catalog HTML | Next.js ISR (1 h) + on-demand revalidation; Cloudflare edge cache |
| Catalog API | HTTP cache headers + Redis cache keyed by product version |
| Portal API | No shared cache; per-user only |
| Search | Meilisearch index; reindex on product save via queue |
| Sessions, OTP counters, RFQ drafts | Redis |

## 8. Queues and jobs

| Queue | Jobs |
|---|---|
| `critical` | Send OTP email |
| `default` | Notifications, PDF generation, webhook processing |
| `search` | Scout indexing |
| `media` | Image resizing/conversion |
| `low` | Reports, cleanup, sitemap rebuilds |

Retries with backoff, failed job table, Horizon alerts, idempotency keys on webhook handlers.

## 9. File storage

- Public bucket (or CDN path) for product images (processed variants).
- **Private** bucket for artwork, payment proofs, invoices, quotes. Access via short-lived signed URLs only.
- Upload flow: client requests signed URL → uploads to S3 → confirms with API → API validates mime/size and records metadata.

## 10. Environments and deployment

| Env | Purpose |
|---|---|
| Local | Docker Compose (see `LOCAL_SETUP.md`) |
| Staging | Mirrors production; protected by basic auth and `noindex` |
| Production | Live |

Deployment targets **[TO CONFIRM]**: VPS/AWS for Laravel (PHP-FPM + Nginx + supervisor/Horizon), Vercel or Node server (PM2) for Next.js. Zero-downtime deploys with Laravel Envoy/Deployer or container images.

CI pipeline: lint (Pint, ESLint) → static analysis (PHPStan/Larastan, tsc) → tests (Pest, Vitest) → build → deploy to staging → manual approval → production. Playwright smoke tests run against staging.

## 11. Security

- HTTPS everywhere, HSTS; Cloudflare WAF and rate rules for `/otp/*` and `/rfq/*`.
- Rate limiting in Laravel (OTP: 3/hour per email and per IP; login; API default).
- Validation with Form Requests; mass-assignment protection; output escaping.
- File uploads: allow-list extensions (pdf, png, jpg, ai/eps/zip optional), size caps, virus scan hook (optional ClamAV), randomised storage keys.
- Webhooks: verify signatures (Razorpay/Stripe), store raw payload, idempotent handling.
- Secrets via environment/secret manager, never committed.
- Audit log for quote/order/payment/user changes.
- Backups: daily DB snapshots, 30-day retention, quarterly restore drill.
- Privacy: minimal PII, retention policy, data export/delete process.

## 12. Observability

- Sentry for Laravel and Next.js; release tracking.
- Structured logs with request IDs propagated from Next.js to Laravel.
- Uptime checks on `/`, `/api/v1/health`, admin login page.
- Alerts: failed jobs > threshold, queue latency, 5xx rate, email bounce rate.

## 13. SEO architecture

- Metadata via Next.js `generateMetadata`; JSON-LD helpers per page type.
- Sitemaps generated from API (`sitemap-fabrics.xml`, `sitemap-garments.xml`, `sitemap-pages.xml`), cached.
- Faceted filters: `noindex, follow` except a curated allow-list.
- Redirect manager in Laravel; Next.js middleware fetches redirect rules (cached) or Cloudflare Redirect Rules for the static legacy map.

## 14. WordPress migration architecture

1. Export WooCommerce products, categories, images (REST API or CSV).
2. Import into Laravel via `products:import` command (idempotent, logs unmapped fields).
3. Crawl old site, build URL inventory, create redirect map in DB.
4. Run both sites; point staging to new stack.
5. Cut over DNS; keep WordPress at a private URL (read-only) for 2 weeks.
6. Optionally keep WordPress as `cms.` for blog only.

## 15. Decision log (initial)

| # | Decision | Alternatives | Reason |
|---|---|---|---|
| D1 | Next.js + Laravel split | WooCommerce, monolithic Laravel + Blade | SEO + rich UX + clean API for future apps |
| D2 | Filament admin | Custom React admin | Speed; same codebase |
| D3 | Quote-first model | Standard cart/checkout | Matches B2B bulk negotiation |
| D4 | OTP gate before persistence | Store then verify | Prevents junk leads; carried from Phase 1 |
| D5 | Manual TT proof before gateways | Gateway first | Export orders often settle by bank transfer |
| D6 | Meilisearch | MySQL FULLTEXT | Better filters and relevance |
| D7 | Monolith API, no microservices | Services | Team size; simpler ops |

## 16. Open architecture questions

1. Hosting provider and region (latency for India vs international buyers).
2. Whether Next.js is hosted on Vercel or self-hosted.
3. Headless WordPress retained or content moved into Laravel.
4. Cloudflare plan (WAF/rate-limit features).
5. Email provider choice and sending domain.