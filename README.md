# Case Study: X Gari (xGari) — Verified Used Car Marketplace & Service Platform

> **"Buy, Sell & Service Used Cars in Bangladesh — Simple, Transparent & Secure."**

> [!IMPORTANT]
> **My Role: Frontend Engineer**  
> Owned the end-to-end **Frontend Engineering & UI/UX Implementation** — building the responsive Next.js 16 App Router interface, Tailwind CSS v4 design system, Framer Motion animations, interactive inspection & service map components, and SEO metadata.

> [!NOTE]
> **Source Code Availability**  
> Due to company policy, the source code for this project cannot be made publicly available. If you would like to review the code or request a walkthrough, please reach out via email at **[hello@mehedi-hasan.me](mailto:hello@mehedi-hasan.me)**.

- **Target Domain:** `https://xgari.com`
- **Role:** **Frontend Engineer** (UI/UX Implementation, Next.js App Router, Interactive Animations & Responsive Design)
- **Architecture:** Next.js 16 Standalone Application + Multi-Stage Docker + Nginx Reverse Proxy + GitHub Actions CI/CD

---

## 1. Project Overview & Problem Statement

The used car market in Bangladesh is often hindered by opaque vehicle histories, inconsistent mechanical evaluations, and fragmented servicing options across cities.

**X Gari (xGari)** was built to establish a high-trust automotive marketplace and service platform tailored for Bangladesh—combining verified **150-point vehicle inspections**, transparent confidence scoring, curated luxury and daily-driver listings in BDT (`৳`), an interactive nationwide **service center network map**, and instant **WhatsApp** inquiry workflows.

---

## 2. Tech Stack

| Layer | Technologies & Tools |
| :--- | :--- |
| **Framework & Runtime** | **Next.js 16.2** (App Router, `output: "standalone"`), **React 19.2**, **TypeScript 5**, **Bun** |
| **Styling & Design** | **Tailwind CSS v4** (`@tailwindcss/postcss`), `tw-animate-css`, Google Fonts (`Outfit`, `JetBrains Mono`) |
| **Motion & UI Feedback** | **Framer Motion v12**, **Lucide React**, **React Icons**, **Sonner** (toast notifications) |
| **Analytics & SEO** | **@next/third-parties/google** (`GoogleAnalytics`), Next.js `Metadata` API (OpenGraph, Twitter Cards, `robots.ts`) |
| **Containerization** | **Docker** (3-stage build: `oven/bun:latest` deps & builder → `node:20-alpine` non-root runner), **Docker Compose** |
| **Reverse Proxy & Hosting** | **Nginx** (`xgari.conf` proxying `xgari.com` / `www.xgari.com` → `127.0.0.1:3000`) |
| **CI/CD Pipeline** | **GitHub Actions** (`.github/workflows/deploy.yml` — Docker Hub build/push with Buildx registry cache + SSH/SCP VPS deployment) |

---

## 3. Project Architecture

```text
xgari/
├── .github/workflows/
│   └── deploy.yml          # Automated Docker build, push & VPS deployment
├── nginx/
│   └── xgari.conf          # Nginx reverse proxy config for xgari.com
├── src/
│   ├── app/
│   │   ├── globals.css     # Tailwind v4 & custom glass/gradient utilities
│   │   ├── layout.tsx      # Root layout, Outfit/JetBrains Mono fonts, SEO metadata, GA4
│   │   ├── page.tsx        # Main landing experience & floating WhatsApp CTA
│   │   └── robots.ts       # Search engine crawl directives
│   └── components/
│       ├── Navbar.tsx      # Responsive navigation header
│       ├── Hero.tsx        # Animated vehicle showcase carousel with live inspection scores
│       ├── FeaturedCars.tsx# Curated verified inventory cards (BDT pricing, mileage, score)
│       ├── Inspection.tsx  # 150-point diagnostic breakdown (ECU, Transmission, Battery, etc.)
│       ├── ServiceMap.tsx  # Interactive Bangladesh service network map (Dhaka HQ, Chattogram, Sylhet, Khulna)
│       ├── CTA.tsx         # Conversion call-to-action section
│       ├── Footer.tsx      # Brand & navigation footer
│       └── Logo.tsx        # Brand logo component
├── Dockerfile              # Multi-stage Bun build → Node 20 Alpine standalone runtime
├── docker-compose.yml      # Production container orchestration (port 3000, json-file log rotation)
└── next.config.ts          # Next.js standalone output configuration
```

---

## 4. Key Features Implemented

1. **Dynamic Hero Showcase (`Hero.tsx`):**
   - Interactive Framer Motion vehicle carousel featuring verified cars (e.g., Mercedes-Benz S-Class, Range Rover Velar, Lexus LC 500, Genesis G70 Sport, BMW X5 xDrive) with confidence scores, BDT pricing, and active service status badges.
2. **Verified Featured Inventory (`FeaturedCars.tsx`):**
   - High-contrast vehicle cards displaying model year, odometer reading (`km`), fuel type, BDT (`৳`) pricing, and verification score badges with interactive toast feedback.
3. **150-Point Deep-Scan Inspection Breakdown (`Inspection.tsx`):**
   - Transparent diagnostic overview highlighting 6 core inspection pillars (**Engine & ECU**, **Transmission**, **Battery & Electrical**, **Suspension & Brakes**, **Body & Paint**, **Safety Systems**) and key trust metrics (`150` inspection points, `12 min` digital report, AI-assisted scoring).
4. **Interactive Nationwide Service Map (`ServiceMap.tsx`):**
   - Projected Bangladesh city map highlighting **Dhaka HQ** (Full Service, 15 min response) alongside regional branches (**Chattogram**, **Sylhet**, **Khulna**, etc.) with live status indicators and capacity details.
5. **Instant Conversion & WhatsApp Support (`page.tsx`, `CTA.tsx`):**
   - Persistent floating WhatsApp action button (`https://wa.me/8801997722696`) for immediate buyer/seller inquiries.
6. **SEO & Production Observability (`layout.tsx`, `robots.ts`):**
   - Full OpenGraph, Twitter Card, and Googlebot metadata configuration targeting Bangladesh automotive search keywords, paired with Google Analytics (`@next/third-parties/google`).

---

## 5. Containerization & Automated CI/CD Pipeline

To ensure fast, reproducible, and lightweight production deployments on a VPS:

- **Multi-Stage Docker Build (`Dockerfile`):**
  - **Stage 1 (`deps`):** Installs dependencies deterministically with `bun install --frozen-lockfile` on `oven/bun:latest`.
  - **Stage 2 (`builder`):** Builds the Next.js standalone bundle via `bun run build`.
  - **Stage 3 (`runner`):** Runs `.next/standalone/server.js` on `node:20-alpine` under a non-root `nextjs:nodejs` user (`UID/GID 1001`), minimizing image footprint and attack surface.
- **GitHub Actions (`deploy.yml`):**
  - On push to `main` or `master`, builds and pushes the Docker image to Docker Hub using registry-backed Buildx caching (`mode=max`), copies `nginx/xgari.conf` and `docker-compose.yml` to the VPS via SCP, and executes zero-config container rollout over SSH.
- **Reverse Proxy & Logging:**
  - Nginx routes HTTP traffic for `xgari.com` and `www.xgari.com` to `127.0.0.1:3000` with WebSocket upgrade headers, while `docker-compose.yml` enforces `json-file` log rotation (`10m` max-size, `3` files).
