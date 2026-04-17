# Soyper — Bilingual SaaS E-Commerce Platform

## Overview
Soyper is a full-stack bilingual (Arabic/English) SaaS e-commerce platform inspired by Zid/Shopify, targeting Saudi/Arab merchants.

## Tech Stack
- **Frontend:** React 19 + Vite + TypeScript + TailwindCSS + shadcn/ui
- **Backend:** Express + TypeScript (pnpm workspace monorepo)
- **DB:** PostgreSQL via Drizzle ORM — 20 tables, all fully migrated
- **API Client:** Auto-generated with orval (`@workspace/api-client-react`) — TanStack Query v5 hooks
- **Charts:** Recharts
- **i18n:** Custom LanguageContext (Cairo/Inter fonts, RTL/LTR), default language: Arabic

## API Architecture
- OpenAPI spec at `lib/api-spec/openapi.yaml` (1960+ lines)
- Run `pnpm --filter @workspace/api-spec run codegen` to regenerate client after spec changes
- Run `cd lib/api-client-react && npx tsc --build --force` to rebuild declarations after regeneration
- All 15 dashboard pages use `getStoreId()` from `@/lib/api` — no hardcoded storeId
- Auth: `soyper_token` (JWT) + `soyper_store_id` stored in localStorage on login/register

## Database Tables (20 total)
merchants, stores, products, categories, customers, orders, payments, payment_providers,
shipping_carriers, shipping_zones, store_settings, store_users, themes, theme_configs,
activity, coupons, whatsapp_settings, whatsapp_templates, channel_connections, installed_apps

## Brand
- Primary: `#3CC7EB` (HSL 192 80% 58%)
- Secondary: `#1A9DBD`
- Fonts: Cairo (Arabic), Inter (English)

## Demo Credentials
- Email: `ahmed@soyper.com`
- Password: `demo123`
- Store ID: 1

## Theme Engine (2 Themes Only)
- **digital** — Inter font, indigo (#6366F1), 4 product cols, 16:9 images. Best for: courses, software, e-books, digital products
- **fashion** — Playfair Display serif, dark (#1C1C1E) + pink (#E91E63), 3 product cols, 3:4 images. Best for: fashion, jewelry, luxury goods

## Storefront (`/api/stores/:id/storefront`)
- Fully server-rendered HTML (no frontend framework needed)
- RTL/LTR support, both themes, responsive
- Features: hero banner, category filter, product grid, product detail page (JS-rendered), cart drawer (localStorage), checkout modal with coupon validation, social links in footer, trust bar, search
- Social links read from `store_settings` table (7 fields: instagram, twitter, tiktok, snapchat, whatsapp, facebook, youtube)

## Store Settings Social Links
- Added 7 social columns to `store_settings` table: `social_instagram`, `social_twitter`, `social_tiktok`, `social_snapchat`, `social_whatsapp`, `social_facebook`, `social_youtube`
- Settings API handles GET/PUT of all social fields
- Settings page has a dedicated "Social Media" tab with all 7 link fields

## Sidebar Navigation Structure (Zid-style)

### Main Navigation
| Route | Arabic | English |
|-------|--------|---------|
| `/` | لوحة التحكم | Dashboard |
| `/orders` | الطلبات | Orders |
| `/products` | المنتجات | Products |
| `/customers` | العملاء | Customers |
| `/marketing` | التسويق | Marketing |
| `/reports` | التحليلات | Analytics |

### المتجر الإلكتروني / Online Store
| Route | Arabic |
|-------|--------|
| `/store-builder` | مصمم المتجر (full-screen, bypasses AppLayout) |
| `/themes` | الثيمات |
| `/domain` | النطاق |

### الخدمات / Services (collapsible)
| Route | Arabic |
|-------|--------|
| `/payments` | المدفوعات |
| `/shipping` | الشحن |
| `/whatsapp` | الواتساب |
| `/growth` | النمو |

### Channels, Apps, Settings
- `/channels`, `/apps`, `/settings`, `/users`

## Pages Built
1. **Login** — Beautiful split-panel design; Arabic RTL form (left) + branded gradient panel (right); language toggle, password eye toggle, demo credentials box
2. **Register** — Split-panel design matching login; fields: nameAr, nameEn, email, phone, password
3. **Dashboard** — KPI cards, area chart, setup checklist, quick actions, top products, activity feed
4. **Products** — List with functional search + status filter, SAR (﷼) currency, translated status badges, hover-to-reveal Edit/Delete with confirmation modal, Export CSV
5. **Orders** — List with search, status filter, pagination, status/payment badges, clickable rows
6. **Customers** — List with search, Export CSV, delete with confirmation
7. **Marketing** — Coupon management, campaigns (email/SMS/push), SEO settings
8. **Store Builder** — Live CSS/color/font editor with iframe preview (Desktop/Tablet/Mobile) — full screen
9. **Store Preview** — Full store preview with viewport switching — full screen
10. **Domain** — Free subdomain + custom domain wizard + DNS records table with copy buttons
11. **Payments** — Payment providers (Mada, STC Pay, Tap, Stripe) toggle configuration + transactions tab
12. **Reports/Analytics** — Sales/customer reports, BarChart, Export CSV, period selector
13. **Shipping** — Carriers and zones with full CRUD (Add/Edit/Delete via dialogs)
14. **WhatsApp Business** — Auto-messaging templates & automation rules
15. **Growth** — Loyalty, referral, upsell, reviews, bundles, goals
16. **Channels** — Social media integrations (Instagram, Snapchat, TikTok, etc.)
17. **Apps** — App market with install/uninstall
18. **Settings** — Store info + localization tabs
19. **Themes** — 8 professional themes with visual customizer
20. **Users** — Team management

## Theme System
- 8 themes: classic, fashion, electronics, books, beauty, home, food, luxury
- 4 layout variants (not just color changes):
  - **standard** (classic, home): Centered gradient hero + stats + 4-col standard cards
  - **editorial** (fashion, luxury): Full-screen cinematic dark hero, huge typography, 3-col tall cards with hover overlay button
  - **lifestyle** (beauty, food): Split hero (text left + image right), rounded 4:3 lifestyle cards with bottom CTA
  - **tech** (electronics, books): Dark gradient hero with glowing accents, square-image cards with star ratings
- Product cards differ in structure: overlay hover (editorial), rounded with CTA (lifestyle), star ratings (tech), standard grid (classic)
- Footer: Real SVG social icons (Instagram, Twitter/X, Snapchat, TikTok, WhatsApp, Facebook) — no emojis
- Sidebar Channels: Real branded SVG icons (Instagram pink, Snapchat yellow, TikTok black, X black, Google multicolor)
- Page transitions: `page-enter` CSS animation (fade + translateY) on route change
- Theme config stored in DB (`theme_configs` table, `themeId TEXT`, `customCss`, `customJs`)
- Storefront: `GET /api/stores/:id/storefront` — fully dynamic HTML with theme CSS/JS
- Store builder saves theme config; storefront reflects changes in real-time

## Store Initialization (Auto-defaults on Register/Login)
When a new merchant registers OR an existing merchant logs in, `initializeStoreDefaults(storeId)` is called automatically to ensure their store has:
- **3 Shipping Zones**: Saudi Arabia (SAR 30), GCC Countries (SAR 50), International (SAR 100)
- **3 Payment Providers**: Cash on Delivery (enabled), Moyasar (disabled), Tap (disabled)
- **Store Settings**: 15% VAT, email notifications on
- **Theme Config**: Digital theme with brand color #3CC7EB

## Setup Status API (`GET /api/stores/:id/setup-status`)
Returns real DB-driven completion status for store setup checklist:
```json
{ "storeCreated": true, "hasProducts": false, "hasPaymentGateway": true,
  "hasShippingZone": true, "hasDesign": true, "hasDomain": false }
```
Dashboard `SetupChecklist` uses this to show progress. Hides entirely when all 6 tasks are done (shows celebration card instead).

## No Fake Data Policy
- All `Math.random()` calls removed from API routes and storefront
- `revenueGrowth/ordersGrowth/customersGrowth` = `null` (no fake percentages)
- `topProducts` shows real price only (no fake `totalSold`)
- Storefront review section: "كن أول من يقيّم" / "Be the first to review" (no fake count)
- `sidebar.tsx` skeleton widths use `Math.random()` — this is shadcn/ui standard skeleton UI behavior, intentional

## Auth Flow
- Registration → creates merchant + store → initializes defaults → returns `{ token, storeId, user }`
- Login → finds merchant's store → initializes any missing defaults → returns `{ token, storeId, user }`
- `soyper_store_id` in localStorage is set to the REAL storeId from API response (not hardcoded "1")

## API Endpoints
- `POST /api/auth/login` → returns `{ token, storeId, user }`
- `POST /api/auth/register` → creates merchant + store + defaults, returns `{ token, storeId, user }`
- `GET/PUT /api/stores/:storeId`
- `GET /api/stores/:storeId/setup-status` — real DB check for setup completion
- `GET /api/stores/:storeId/dashboard` + `/activity`
- `GET/POST /api/stores/:storeId/products` + `GET/PUT/DELETE /api/stores/:storeId/products/:id`
- `GET/POST /api/stores/:storeId/orders` + `GET/PUT /api/stores/:storeId/orders/:id`
- `GET/POST/DELETE /api/stores/:storeId/customers` + `/customers/:id`
- `GET/POST /api/stores/:storeId/themes` + `/themes/active` + `PUT /themes/config`
- `GET/POST/PUT/DELETE /api/stores/:storeId/payment-providers`
- `GET/POST/PUT/DELETE /api/stores/:storeId/shipping-carriers` + `/shipping-zones`
- `GET/POST /api/stores/:storeId/shipping-methods`
- `GET /api/stores/:storeId/reports/sales` + `/reports/customers`
- `GET/POST /api/stores/:storeId/users`
- `GET /api/stores/:storeId/storefront` — live HTML storefront
- **Coupons**: `GET/POST /api/stores/:id/coupons`, `PUT/DELETE /api/stores/:id/coupons/:couponId`, `POST /api/stores/:id/coupons/validate`
- **WhatsApp**: `GET/PUT /api/stores/:id/whatsapp/settings`, `GET /api/stores/:id/whatsapp/templates`, `PUT /api/stores/:id/whatsapp/templates/:id`
- **Channels**: `GET /api/stores/:id/channels`, `POST /api/stores/:id/channels/:channelId/toggle`
- **Apps**: `GET /api/stores/:id/apps/installed`, `POST /api/stores/:id/apps/:appId/install`, `DELETE /api/stores/:id/apps/:appId/uninstall`

## New DB Tables (real data)
- `coupons` — discount codes with type/amount/usage limits/expiry
- `whatsapp_settings` — per-store WhatsApp Business connection settings
- `whatsapp_templates` — 4 default auto-seeded message templates (order confirmed, shipped, review, abandoned cart)
- `channel_connections` — social channel connection state per store
- `installed_apps` — app market install/uninstall state per store

## Frontend API Utility
- `artifacts/soyper-dashboard/src/lib/api.ts` — typed API helper for all new endpoints (uses `soyper_token` from localStorage)

## Key Files
- `artifacts/soyper-dashboard/src/App.tsx` — all routes (FullScreenRoute for store-builder & store-preview)
- `artifacts/soyper-dashboard/src/components/layout/app-layout.tsx` — Zid-style collapsible sidebar
- `artifacts/soyper-dashboard/src/lib/i18n.tsx` — bilingual context, default: Arabic
- `artifacts/soyper-dashboard/src/index.css` — brand CSS variables + Cairo/Inter fonts
- `artifacts/api-server/src/routes/storefront.ts` — theme-aware storefront HTML builder
- `artifacts/api-server/src/db/schema.ts` — database schema
