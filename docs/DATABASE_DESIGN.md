# DATABASE_DESIGN.md — Sarjan Global Phase 2

Engine: MySQL 8 · Charset `utf8mb4` · Laravel migrations · Status: **PROPOSED**

## 1. Conventions

- Table names plural snake_case; primary key `id` (BIGINT unsigned) plus `uuid` (CHAR 36, unique) on records exposed in URLs or APIs.
- Timestamps `created_at`, `updated_at`; `deleted_at` (soft delete) on catalog and company data only. Quotes, orders and payments are **never** deleted.
- Money: `DECIMAL(14,2)` with a `currency` CHAR(3) column. Quantities: `DECIMAL(14,3)` (kg) or `INT` (pieces); the unit is stored beside every quantity.
- Status fields are VARCHAR backed by PHP enums, with an index.
- Product specs: typed columns for common filters, plus a JSON `specs` column for flexible attributes.
- Snapshots: RFQ, quote and order lines store a **JSON snapshot** of product specs at the time, so later edits do not rewrite history.
- Foreign keys use `ON DELETE RESTRICT` unless stated.

## 2. Entity overview

```mermaid
erDiagram
  USERS ||--o{ COMPANY_USER : joins
  COMPANIES ||--o{ COMPANY_USER : has
  COMPANIES ||--o{ ADDRESSES : has
  CATEGORIES ||--o{ PRODUCTS : contains
  PRODUCTS ||--o{ PRODUCT_VARIANTS : has
  PRODUCTS ||--o{ PRICE_TIERS : prices
  PRODUCTS ||--o{ PRODUCT_MEDIA : shows
  PRODUCTS ||--o{ PRODUCT_LINKS : links
  COMPANIES ||--o{ RFQS : submits
  RFQS ||--o{ RFQ_ITEMS : lists
  RFQS ||--o{ RFQ_MESSAGES : discusses
  RFQS ||--o{ QUOTES : answered_by
  QUOTES ||--o{ QUOTE_ITEMS : lists
  QUOTES ||--o| ORDERS : becomes
  ORDERS ||--o{ ORDER_ITEMS : lists
  ORDERS ||--o{ PAYMENT_MILESTONES : bills
  PAYMENT_MILESTONES ||--o{ PAYMENTS : settled_by
  ORDERS ||--o{ SHIPMENTS : ships
  ORDERS ||--o{ DOCUMENTS : has
  ORDERS ||--o{ PRODUCTION_UPDATES : tracks
  COMPANIES ||--o{ SAMPLE_REQUESTS : requests
```

## 3. Identity and company

### `users`
| Column | Type | Notes |
|---|---|---|
| id, uuid | | |
| name | varchar(150) | |
| email | varchar(190) unique | verified via OTP |
| phone | varchar(30) null | E.164, WhatsApp-capable flag below |
| phone_is_whatsapp | bool default false | |
| password | varchar null | staff only (buyers use OTP) |
| type | enum(`buyer`,`staff`) | |
| email_verified_at | timestamp null | |
| last_login_at | timestamp null | |
| locale | varchar(5) default `en` | |

Roles/permissions: spatie tables (`roles`, `permissions`, `model_has_roles`, etc.).

### `companies`
| Column | Type | Notes |
|---|---|---|
| id, uuid | | |
| name | varchar(190) | |
| legal_name | varchar(190) null | |
| country_code | char(2) | |
| gstin | varchar(20) null | domestic tax ID |
| tax_id | varchar(50) null | foreign tax/VAT/EIN |
| website | varchar(190) null | |
| business_type | varchar(50) | brand, exporter, wholesaler, manufacturer, corporate |
| status | enum(`pending`,`approved`,`blocked`) | gates wholesale pricing if enabled |
| credit_terms | json null | future |
| notes_internal | text null | |

### `company_user`
`company_id`, `user_id`, `role` (owner|member), unique(`company_id`,`user_id`).

### `addresses`
`id`, `company_id`, `type` (billing|shipping), `line1`, `line2`, `city`, `state`, `postal_code`, `country_code`, `is_default`.

### `otp_challenges`
| Column | Type | Notes |
|---|---|---|
| id | bigint | |
| email | varchar(190) index | |
| purpose | enum(`login`,`rfq`,`sample`,`contact`) | |
| code_hash | varchar(255) | store hash, never plain |
| draft_token | varchar(64) null | links to cached RFQ draft |
| attempts | tinyint default 0 | max 5 |
| ip_address | varchar(45) | |
| expires_at | timestamp | 15 min |
| consumed_at | timestamp null | |
Index: (`email`,`purpose`,`created_at`) for rate limiting (3/hour).

## 4. Catalog

### `categories`
`id`, `parent_id` null, `type` (fabric|garment), `name`, `slug` unique per type, `description`, `seo_title`, `seo_description`, `sort_order`, `is_active`, `image_path`.

### `products`
| Column | Type | Notes |
|---|---|---|
| id, uuid | | |
| type | enum(`fabric`,`garment`) | |
| category_id | FK | |
| name | varchar(190) | |
| slug | varchar(190) | unique per type + category |
| sku | varchar(60) unique | |
| summary | varchar(300) | |
| description | longtext | |
| status | enum(`draft`,`published`,`archived`) | |
| order_unit | enum(`kg`,`ton`,`roll`,`piece`,`dozen`) | |
| moq | decimal(14,3) | in `order_unit` |
| moq_per_color | decimal(14,3) null | garments |
| lead_time_min_days | smallint null | |
| lead_time_max_days | smallint null | |
| pricing_mode | enum(`public`,`login`,`quote_only`) | |
| base_price | decimal(14,2) null | reference price, optional |
| currency | char(3) default `INR` | |
| hs_code | varchar(12) null | export documentation |
| specs | json | flexible attributes (see below) |
| composition | varchar(150) null | filterable column |
| gsm | smallint null | filterable (fabric) |
| width_inches | smallint null | filterable (fabric) |
| finish | varchar(100) null | |
| is_dyed | bool null | dyed vs greige |
| seo_title, seo_description | | |
| published_at | timestamp null | |
Indexes: (`type`,`status`,`category_id`), (`gsm`), (`composition`), FULLTEXT optional (Meilisearch is primary).

**`specs` JSON examples**
```json
// fabric
{"shade_options":["White","Navy","Black"],"stretch":"2-way","care":"Machine wash cold","handfeel":"Soft"}
// garment
{"sizes":["S","M","L","XL","XXL"],"fit":"Regular","neck":"Polo collar","sleeve":"Short","customization":["print","embroidery","woven label"],"packing":"Polybag per piece"}
```

### `product_variants`
`id`, `product_id`, `sku`, `color_name`, `color_hex` null, `size` null (garments), `attributes` json, `is_active`, `stock_qty` null (only if stock tracking enabled), `min_qty` null (override), `sort_order`. Unique(`product_id`,`color_name`,`size`).

### `price_tiers`
`id`, `product_id`, `variant_id` null, `min_qty`, `max_qty` null, `unit_price` decimal(14,2), `currency`, `valid_from` null, `valid_to` null. Index(`product_id`,`min_qty`).

### `product_media`
`id`, `product_id`, `variant_id` null, `type` (image|video|document), `path`, `alt_text`, `sort_order`, `is_primary`, `width`, `height`.

### `product_links`
Garment↔fabric and related items: `id`, `product_id`, `linked_product_id`, `relation` (`made_from`,`related`,`alternative`).

### `saved_products`
`company_id`, `user_id`, `product_id`, unique triple.

## 5. RFQ and samples

### `rfqs`
| Column | Type | Notes |
|---|---|---|
| id, uuid | | |
| reference | varchar(20) unique | `RFQ-2026-000123` |
| company_id | FK null | set when account matched |
| user_id | FK null | |
| contact_name, contact_email, contact_phone | | captured after OTP |
| company_name_text | varchar(190) | as typed |
| country_code | char(2) | |
| destination_city | varchar(100) null | |
| incoterm | varchar(10) null | FOB, CIF, EXW, DDP |
| target_delivery_date | date null | |
| customization_notes | text null | |
| status | enum(`new`,`in_review`,`quoted`,`negotiating`,`accepted`,`declined`,`expired`,`closed`) | |
| source | varchar(50) | web, sample, alibaba, referral |
| assigned_to | FK users null | |
| verified_at | timestamp | always set (OTP gate) |
| utm_* | varchar null | marketing attribution |
Index(`status`,`assigned_to`,`created_at`).

### `rfq_items`
`id`, `rfq_id`, `product_id` null (custom item allowed), `title`, `unit`, `total_qty`, `matrix` json null (`{"Navy":{"M":100,"L":200}}`), `shade_list` json null, `customization` json null, `spec_snapshot` json, `notes`.

### `rfq_attachments`
`id`, `rfq_id`, `rfq_item_id` null, `path`, `original_name`, `mime`, `size`, `uploaded_by` null.

### `rfq_messages`
`id`, `rfq_id`, `author_type` (buyer|staff|system), `author_id` null, `body`, `attachments` json null, `is_internal` bool (staff notes).

### `sample_requests`
`id`, `reference`, `company_id` null, `contact_*`, `ship_to` json, `status` (new|approved|paid|shipped|delivered|cancelled), `fee_amount` null, `fee_currency` null, `courier`, `tracking_no`, `notes`, `verified_at`.
`sample_request_items`: `sample_request_id`, `product_id`, `variant_id` null, `qty`, `unit`.

## 6. Quotes

### `quotes`
`id`, `uuid`, `rfq_id`, `reference` (`Q-2026-000045`), `version` int, `status` (`draft`,`sent`,`viewed`,`changes_requested`,`accepted`,`declined`,`expired`,`superseded`), `currency`, `subtotal`, `discount_total`, `tax_total`, `shipping_total`, `grand_total`, `valid_until`, `incoterm`, `payment_terms` json (e.g. `[{"label":"Advance","percent":30},{"label":"Pre-shipment","percent":70}]`), `terms_text`, `lead_time_days`, `pdf_path` null, `sent_at`, `responded_at`, `buyer_comment` null, `created_by`.
Unique(`rfq_id`,`version`).

### `quote_items`
`id`, `quote_id`, `rfq_item_id` null, `product_id` null, `description`, `unit`, `qty`, `unit_price`, `discount_percent`, `line_total`, `tax_rate`, `tax_amount`, `spec_snapshot` json, `matrix` json null.

## 7. Orders, payments, shipping

### `orders`
`id`, `uuid`, `reference` (`SO-2026-000012`), `quote_id` unique, `company_id`, `user_id`, `status` (see `BUSINESS_LOGIC.md`), `currency`, `subtotal`, `tax_total`, `shipping_total`, `grand_total`, `amount_paid`, `incoterm`, `ship_to` json, `bill_to` json, `confirmed_at`, `expected_ship_date`, `completed_at`, `cancelled_at`, `cancel_reason`, `assigned_to`.

### `order_items`
Mirrors `quote_items` (copied at conversion): `order_id`, `product_id`, `description`, `unit`, `qty`, `unit_price`, `line_total`, `tax_rate`, `tax_amount`, `spec_snapshot`, `matrix`.

### `payment_milestones`
`id`, `order_id`, `label`, `sequence`, `percent`, `amount`, `due_rule` (on_confirmation|before_dispatch|on_delivery|date), `due_date` null, `status` (pending|due|partially_paid|paid|overdue|waived).

### `payments`
`id`, `uuid`, `order_id`, `milestone_id`, `method` (bank_transfer|razorpay|stripe|cheque|cash|lc), `gateway_ref` null, `amount`, `currency`, `status` (initiated|proof_submitted|verified|failed|refunded), `proof_path` null, `payer_reference`, `received_on` null, `verified_by` null, `verified_at` null, `raw_payload` json null.
Unique(`method`,`gateway_ref`) for idempotency.

### `production_updates`
`id`, `order_id`, `stage` (fabric_sourcing|cutting|stitching|finishing|qc|packing), `note`, `photo_paths` json null, `occurred_on`, `created_by`.

### `shipments`
`id`, `order_id`, `mode` (road|air|sea|courier), `carrier`, `tracking_no`, `tracking_url`, `incoterm`, `dispatched_on`, `eta`, `delivered_on`, `weight_kg`, `packages_count`, `status`.

### `documents`
`id`, `documentable_type`, `documentable_id`, `type` (proforma|commercial_invoice|packing_list|quote_pdf|coa|other), `number`, `path`, `issued_on`, `visibility` (buyer|internal), `created_by`.

## 8. Content, SEO, system

| Table | Key columns |
|---|---|
| `pages` | slug, title, blocks json, status, seo_*, published_at |
| `case_studies` | slug, title, client_name, body, images json, status |
| `faqs` | question, answer, group, sort_order |
| `redirects` | `from_path` unique, `to_path`, `status_code` (301), `hits`, `is_active` |
| `settings` | `key` unique, `value` json (company stats, certifications, contact details) |
| `notifications_log` | channel, template, recipient, status, provider_id, payload json |
| `activity_log` | subject_type/id, causer_id, event, properties json (spatie/laravel-activitylog) |
| `jobs`, `failed_jobs`, `cache`, `sessions` | Laravel defaults |
| `import_runs` | source (woocommerce|csv|alibaba), file, rows_ok, rows_failed, log json |

## 9. Status machines (summary)

- RFQ: `new → in_review → quoted → negotiating ↔ quoted → accepted | declined | expired → closed`
- Quote: `draft → sent → viewed → (changes_requested → superseded) | accepted | declined | expired`
- Order: see `BUSINESS_LOGIC.md` §8
- Payment: `initiated/proof_submitted → verified | failed`

Allowed transitions are enforced in code (state classes), not just by enums.

## 10. Indexing and performance notes

- Catalog list queries use Meilisearch for filters; MySQL indexes cover admin filters.
- Composite indexes on foreign key + status for inbox and portal queries.
- JSON columns are for display and snapshots; **filterable attributes must be real columns or indexed in Meilisearch**.
- Archive old `notifications_log` and `otp_challenges` (purge after 30–90 days).

## 11. Migration order

1. users, roles/permissions, companies, company_user, addresses, otp_challenges
2. categories, products, product_variants, price_tiers, product_media, product_links
3. rfqs, rfq_items, rfq_attachments, rfq_messages, sample_requests (+ items)
4. quotes, quote_items
5. orders, order_items, payment_milestones, payments, production_updates, shipments, documents
6. pages, case_studies, faqs, redirects, settings, notifications_log, activity_log, import_runs

## 12. Seed data

- Roles and permissions, default settings (company stats pending verification), category tree from the live site, sample products (3 fabrics, 3 garments) for development, test buyer and staff users.

## 13. Open data questions

1. Is per-variant stock needed? (If not, drop `stock_qty` use.)
2. Are prices stored per kg and per piece only in INR, with USD per quote? (Impacts `price_tiers.currency`.)
3. Do certifications need their own table (name, logo, validity, document)? Recommended: yes, once the four certifications are confirmed.