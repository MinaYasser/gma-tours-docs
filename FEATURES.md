# GMA Tours — Complete Feature & Technical Specification

> Supplementary documentation for **[GMA Tours](https://gma-tours.com)** — Developed by **[Minova Enterprise](https://minovaenterprise.com/)**.

---

## 1. Public Storefront Modules

| Module | File / Route | Purpose |
| :--- | :--- | :--- |
| **Sticky Navigation & Controls** | `/` Top Bar | Brand mark (`Sharm & Red Sea`), smooth section links, `EUR / GBP / USD / EGP` switcher, instant `EN / IT` toggle, direct WhatsApp button |
| **Hero Showcase** | `#top` | Local edge-cached WebP reef backdrop (`41.8 KB`), primary CTAs (`Explore Value Bundles`, `Browse All Trips`), live FX preview strip |
| **Bundles Showcase** | `#bundles` | Compact 4-column desktop grid showcasing multi-excursion value packs (`PACCHETTO N. 1–4`), Weekly Flash spotlight frame, strikethrough & savings pricing, Child (`2–9`) rates, and direct clickable links under every included trip |
| **Excursions Directory** | `#trips` | Grouped 3-category excursion catalog (`Desert & Nature`, `Culture`, `Sea & Water Activities`), live keyword search, category pills, Adult/Child rates, multi-photo counter badges, and fixed bottom link to Terms & Conditions |
| **Interactive Modals** | Lazy Chunks | **BundleModal** (clean unobstructed image + full itinerary + Adults/Kids/Hotel WhatsApp builder), **TripModal** (multi-photo carousel + thumbnail strip + structured specs + WhatsApp booking), **TermsModal** (bilingual guidelines) |
| **About Us & Promise** | `#about`, `#why-us` | Dedicated bilingual agency story (`About us` / `Chi Siamo – GMA Sharm Tours`) & 4 value pillars |
| **Concierge & Footer** | `#reserve` | Tailor-made excursion WhatsApp form (`Adults`, `Children 2–9`, `Hotel Name`, notes), floating WhatsApp widget, PWA Install Prompt, and Minova Enterprise attribution |

---

## 2. Seeded Excursions Program Coverage (`19` Tours & `4` Packs)

### Category 1 — Desert & Nature Excursions
1. **Ras Mohamed by Land (Half Day)** — Coral reef snorkelling, Mangrove channel, Gate of Allah, Earthquake crack & Magic Lake *(6-photo gallery)*
2. **St Catherine + Dahab** — UNESCO Monastery visit + afternoon shopping & lunch in Dahab
3. **Mount Moses + St Catherine (Night)** — Overnight Sinai sunrise trek (`2,285 m`) + Monastery morning tour
4. **Coloured Canyon — Jeep Safari, Camel Ride & Snorkelling** — Granite mountains, coastal camel ride, Bedouin lunch, Salama Canyon Jeep Safari *(9-photo gallery + optional Blue Hole / Quad extras)*
5. **Sharm City Tour 1 — Old Market & Mosque** — Guided tour of Old Market, Al-Sahaba Mosque & café *(4-photo gallery)*
6. **Sharm City Tour 2 — Naama Bay, Papyrus & Farsha Café / Soho** — Seafront walk, Papyrus Museum & evening lounge/transfer options

### Category 2 — Culture Excursions
7. **Luxor by Air** — Return flights from Sharm, Karnak Temple, Hatshepsut Temple & Valley of the Kings *(full adult & child rate, under 2 free)*
8. **Cairo by Air** — Return flights from Sharm, Grand Egyptian Museum (GEM), Pyramids & Great Sphinx
9. **Cairo by Bus** — Full-day air-conditioned minibus/bus excursion to GEM & Giza Pyramids
10. **Petra by Bus & Ferry (Jordan)** — Taba to Aqaba Red Sea ferry crossing + Petra Siq & Treasury exploration
11. **Quad Bike Runner (Sunrise or Sunset)** — 90-minute Echo Valley desert ride & Bedouin tea *(5-photo gallery; Single, Double, 2p/4p Buggy + Camel, Bedouin Dinner Show & Telescope Stargazing options)*

### Category 3 — Sea Excursions & Water Activities
12. **Boat Trip to Tiran Island** — Reef snorkelling stops & Ras Um Sid with onboard lunch
13. **Boat Trip to Ras Mohamed & White Island** — Marine park snorkelling + White Island sandbar stop *(default Weekly Flash Offer spotlight)*
14. **VIP Dinner on the Boat with Live Show** — Evening sea cruise with seafood dinner & live oriental entertainment
15. **Semi-Submarine Coral & Fish Viewing** — Underwater panoramic observation hull cruise
16. **The Dolphin Show in Swimming Pool** — 45-minute live dolphin acrobatics show
17. **Swimming with Dolphins (15 Minutes)** — Direct guided pool swim encounter
18. **VIP Pirate Boat / Yacht to Ras Mohamed & White Island** — Luxury themed yacht cruise & seafood buffet
19. **Private Boat Trip to Ras Mohamed & White Island** — Exclusive private yacht charter (`up to 10` or `11–20` guests)

---

## 3. Admin Portal Capabilities (`/admin`)

- **Trips Manager (`إدارة الرحلات`):** Create/edit/hide/delete trips in large centered modal dialogs (`max-w-4xl`), assign categories, set Adult & optional Child (`2–9`) pricing, manage Multi-Photo WebP galleries (`<= 48 KB` auto-compression), toggle **Weekly Flash Offer**, and auto-translate EN → IT.
- **Bundles Manager (`إدارة الباندلز`):** Configure `bundle_code`, EN/IT `tagline`, strikethrough original price, sale price, child price, cover photo, **Weekly Flash Offer**, and pick trips with live auto-linked trip preview.
- **Terms & Conditions Editor (`الشروط والأحكام`):** Full visual bilingual editor (`English` & `Italiano`) for Section 1 (Useful Info & Conditions) and Section 2 (Safety & Access Conditions) with live storefront sync and 1-click default reset.
- **Global WhatsApp, FX & Social Card (`الإعدادات`):** Single WhatsApp number updates every button site-wide; live EUR base conversion rates (`GBP`, `USD`, `EGP`) with auto-sync toggle and manual fallback.
- **Staff RBAC Management (`المشرفين والصلاحيات` — Super Admin Only):** Provision new **Admin** or **Super Admin** users, manage permissions, reset passwords, suspend/reactivate, or delete accounts securely through `/api/admin-users`.

---

## 4. Speed, PWA & Security Checklist

| Dimension | Implemented Controls |
| :--- | :--- |
| **Performance** | `~43.6 KB` gzipped public entry chunk; lazy-loaded modals (`TripModal`, `BundleModal`, `TermsModal`) & `/admin`; local `41.8 KB` hero WebP preload; parallel `Promise.all` API & FX fetching; non-blocking font loading; CSS `content-visibility: auto`; compressed `<= 48 KB` gallery WebP images |
| **PWA** | Valid `/manifest.webmanifest`, `192×192` + `512×512` + adaptive `maskable` icons, `/sw.js` Service Worker (`NetworkFirst` navigations + `CacheFirst` immutable assets), interactive bottom install chip |
| **SEO** | Dynamic `EN/IT` meta description & OG tags, branded `1200×630` `og-image.jpg`, `canonical` & `hreflang` (`en`/`it`/`x-default`), dynamic build-time `sitemap.xml`, strict `robots.txt` blocking `/admin` & `/api/`, JSON-LD `@graph` (`TravelAgency`, `WebSite`, `FAQPage`) |
| **Security** | PostgreSQL RLS + `SECURITY DEFINER` checks; serverless Super Admin verification with UUID validation, sanitized errors, & rate limiting; raster-only `<= 512 KB` storage bucket constraint; CSP (`default-src 'self'`, `frame-ancestors 'none'`, `upgrade-insecure-requests`), HSTS preload, `COOP: same-origin`, `rel="noopener noreferrer"` on all external anchors |
