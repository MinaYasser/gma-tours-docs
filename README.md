# GMA Tours — Sharm El Sheikh Red Sea Excursions & Booking Platform

> **Live Website:** [https://gma-tours.com](https://gma-tours.com)  
> **Developed by:** [Minova Enterprise](https://minovaenterprise.com/)  
> **Platform Type:** Bilingual (**EN / IT**) PWA Storefront + Dual-Role Admin CMS (**AR / EN**)

**GMA Tours** is an ultra-fast, single-page Progressive Web App (PWA) and real-time tour management platform built for excursion operators in **Sharm El Sheikh, Sinai & Red Sea, Egypt**. Designed from the ground up to load instantaneously on mobile connections, run seamlessly on zero-cost cloud tiers, convert visitors directly via structured **WhatsApp booking templates**, and empower staff to control trips, bundles, pricing currencies, media, flash offers, and excursion terms without developer intervention.

---

## Visual Tour & Live Screenshots

### Desktop Experience

| Hero & Live Multi-Currency Strip | Featured Excursion Bundles (4-Column Grid & Weekly Flash Offer) |
| :---: | :---: |
| ![Hero Section](./screenshots/01-hero-desktop.png) | ![Bundles Section](./screenshots/02-bundles-desktop.png) |

| 3-Category Excursions Program & Filter Bar | Bundle Details Modal & Clickable Excursion Links |
| :---: | :---: |
| ![Excursions Section](./screenshots/03-excursions-desktop.png) | ![Bundle Details Modal](./screenshots/04-bundle-modal-desktop.png) |

| Multi-Photo Trip Gallery, Adult/Child Pricing & Specs | Bilingual Excursion Guidelines & Terms Modal |
| :---: | :---: |
| ![Trip Modal](./screenshots/05-trip-modal-desktop.png) | ![Terms Modal](./screenshots/06-terms-modal-desktop.png) |

| About Us & GMA Tours Promise | Custom Reservation Form & Footer |
| :---: | :---: |
| ![About Us Section](./screenshots/07-about-section-desktop.png) | ![Reservation & Footer](./screenshots/08-reservation-footer-desktop.png) |

### Mobile Responsive & Admin Portal

| Mobile Hero & PWA Install Prompt | Mobile Bundle Card (`0px` Horizontal Overflow) | Protected Staff Portal (`/admin`) |
| :---: | :---: | :---: |
| ![Mobile Hero](./screenshots/09-mobile-hero.png) | ![Mobile Bundle Card](./screenshots/10-mobile-bundle-card.png) | ![Admin Portal](./screenshots/11-admin-portal-login.png) |

---

## Core Platform Capabilities (المميزات الرئيسية)

### 1. Public Storefront & Guest Conversion (`/` — English & Italian)
- **Bilingual Experience (`EN` / `IT`):** Instant client-side switching between **English** and **Italian** across every heading, excursion program, bundle description, Terms & Conditions modal, WhatsApp message template, and dynamic SEO metadata (`og:locale`, `og:description`, `description`).
- **Live 4-Currency FX Engine (`EUR` Base + `GBP`, `USD`, `EGP`):** Uses **EUR (€)** as the authoritative base currency with automatic global exchange-rate synchronization (`open.er-api.com`, 6-hour cache) alongside manual override controls in the Admin Dashboard.
- **Structured Multi-Trip Value Bundles:**
  - Dedicated bundle showcase positioned at the top of the storefront with bundle codes (`PACCHETTO N. 1` .. `N. 4`), taglines, strikethrough original prices, Adult & Child (`2–9`) rates, savings badges, and direct clickable links beneath every included trip to inspect its full itinerary before returning to the bundle.
- **3-Category Excursions Directory (`19` Seeded Programs):**
  - Organized under clear category filter pills and grouped sections:
    1. **Desert & Nature Excursions** *(Ras Mohamed by Land, St Catherine + Dahab, Mount Moses Night Hike, Coloured Canyon Jeep Safari, Sharm City Tours)*
    2. **Culture Excursions** *(Luxor by Air, Cairo by Air, Cairo by Bus, Petra by Bus & Ferry, Quad Bike Runner)*
    3. **Sea Excursions & Water Activities** *(Tiran Island, Ras Mohamed & White Island, VIP Dinner Boat, Semi-Submarine, Dolphin Show, Swimming with Dolphins, VIP Pirate Boat, Private Yacht Charter)*
  - Every excursion supports **Multi-Photo Galleries** (`image_url` cover + unlimited compressed `gallery_urls`), explicit **Adult vs Child (`2–9`) pricing** (half price by default or fixed full price for exceptions like Cairo, Luxor by air, and Swimming with Dolphins; infants under 2 free), pick-up time, included/excluded items, packing list, optional add-ons, Facebook post link, and a fixed link to **Important Information & Tour Terms**.
- **Weekly Flash Offer Spotlight:**
  - Ability to highlight **1 featured Trip** and **1 featured Bundle** per week with an animated gold/crimson flash border, banner strip, and top spotlight bar controlled in one click from `/admin`.
- **Template-Driven WhatsApp Booking:**
  - Instant WhatsApp links (`https://wa.me/...`) across every Trip card, Trip modal, Bundle card, Bundle modal, Reservation form, and floating concierge button using exact structured EN/IT guest templates (`Tour / Package`, `Adults / Kids`, `Hotel Name`, estimated total, and editable site-wide WhatsApp number).

### 2. Progressive Web App (PWA) & Performance Engineering
- **Installable PWA:** Custom [manifest.webmanifest](./README.md#progressive-web-app-pwa--performance-engineering) + adaptive `192×192`, `512×512`, and `maskable` icon assets + offline-capable Service Worker (`/sw.js`) + non-intrusive floating `Install App` / iOS Share-to-Home prompt.
- **Ultra-Fast Load Budget:**
  - Zero third-party render-blocking requests in `<head>`; fonts load asynchronously without blocking First Contentful Paint.
  - Local edge-cached WebP hero backdrop (`41.8 KB` preloaded with `fetchpriority="high"`), parallel catalog + FX fetching (`Promise.all`), lazy-loaded modals & admin portal chunks (~`43.6 KB` gzipped critical public JS), and CSS `content-visibility: auto` on below-the-fold sections.
- **Extreme Client-Side Media Compression:**
  - Heavy photos dropped into the Admin Dashboard (single cover or multi-photo gallery drag-and-drop) are resized to max `960px` and iteratively compressed in-browser to **`<= 48 KB` WebP**, cutting storage footprint by `80%+` on free cloud tiers.

### 3. Role-Based Admin Dashboard (`/admin` — العربية & English)
- **Full Bilingual CMS (`العربية` RTL / `English` LTR):** Dedicated large centered modal editors for Trips & Bundles so admins edit cleanly without losing scroll position.
- **Two-Tier RBAC Security (`Super Admin` vs `Admin`):**
  - **Super Admin:** Complete control over trips, bundles, Weekly Flash Offers, WhatsApp number, currency FX engine, bilingual Terms & Conditions, catalog seeding, and creating/promoting/suspending Admin & Super Admin staff users via authenticated Serverless API (`/api/admin-users`).
  - **Admin:** Manages trips, bundles, and galleries (with optional permission flag for site settings & terms).
- **One-Click EN → IT Auto-Translation** & **Editable Terms & Conditions Manager** (dynamic Section 1 Useful Info & Section 2 Safety Conditions in EN & IT).

### 4. SEO & Hardened Security Posture
- **Search & Social SEO:** Bilingual `<meta>` / Open Graph tags syncing dynamically with language toggles, custom branded `og-image.jpg` (`1200×630`) for WhatsApp/Facebook previews, canonical & `hreflang` (`en`/`it`/`x-default`), dynamic build-time `sitemap.xml` (`<lastmod>`) & `robots.txt` (`Disallow: /admin`, `/api/`), and multi-entity Schema.org `@graph` JSON-LD (`TravelAgency`, `WebSite`, `FAQPage`).
- **Defense-in-Depth Security:**
  - Row Level Security (RLS) enforced across all database tables with `SECURITY DEFINER` role helpers.
  - Strict storage bucket policy (`<= 512 KB`, raster MIME types `webp/jpeg/png` only — blocks SVG XSS).
  - Strict CSP (`default-src 'self'`, `frame-ancestors 'none'`, `upgrade-insecure-requests`), HSTS preload, `Cross-Origin-Opener-Policy: same-origin`, UUID & URL sanitization, and per-user rate limiting on user provisioning endpoints.

---

## High-Level System Architecture

```
+-------------------------------------------------------------------------+
|   Guest Browser / Installable PWA (React 19 + Vite 8 + Tailwind CSS v4) |
|   - Edge-Cached Hero & Lazy-Loaded Modals                               |
|   - Client-Side REST Catalog Fetch (zero heavy auth SDK on "/")         |
|   - Service Worker (/sw.js) App Shell & Static Image Cache              |
+------------------------------------+------------------------------------+
                                     |
          +--------------------------+--------------------------+
          |                          |                          |
          v                          v                          v
+--------------------+   +----------------------+   +----------------------+
|  PostgreSQL + RLS  |   |   Object Storage     |   | Vercel Edge / API    |
|  - site_settings   |   |   - tour-images      |   | - /api/admin-users   |
|  - trips & bundles |   |     (<=512KB raster) |   |   (SuperAdmin RBAC)  |
|  - admin_profiles  |   +----------------------+   | - CSP & Security Hdr |
+--------------------+                              +----------------------+
```

---

## Repository Index

- **Private Source Repository:** Contains the full TypeScript/React codebase, Tailwind styles, database schemas & migrations, Vercel serverless API, and compressed WebP tour media assets.
- **Public Documentation Repository (`gma-tours-docs`):** This showcase — documenting features, system architecture, security controls, and visual previews (`./FEATURES.md`).
