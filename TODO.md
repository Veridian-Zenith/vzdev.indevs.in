# Veridian Zenith — Implementation Progress

## ✅ Foundation

- [x] Vite 7 + React 19 + TypeScript Scaffolding
- [x] Tailwind CSS v4 Configuration (Modern Utility-First)
- [x] Design Tokens (Amber, Red, Gold, Black)
- [x] Multi-page Routing (Home, About, Projects, AUR, Contact)
- [x] Floating Navbar with AUR stats navigation
- [x] Subtle terminal usage hint on Home Page
- [x] Enhanced Terminal with WIP note and runic gimmicks (fortune, neofetch, ascii, matrix, joke, etc.)
- [x] Centralized AUR Repository Showcase with real-time stats (Votes, Pop, Version)
- [x] Detailed paru installation guide on AUR page
- [x] Updated contact information (Architect email: <daedaevibin@ik.me>)
- [x] Design Philosophy: Function-First (not minimalism) - all designs serve purpose

## ✅ Components & UI

- [x] Common: `AnimatedCard`, `InteractiveButton`
- [x] Hero Section: Floating text, particle system, responsive layout
- [x] Navigation: Floating glassmorphism Navbar with mobile rune menu
- [x] Projects Section: Dedicated page with project-specific iconography
- [x] Contact Section: Professional profile with Discord community integration
- [x] Skills Section: Technical capabilities, work experience, education, and resume download
- [x] Footer: Persistent floating branding pill
- [x] Loading Screen: Real-time latency diagnostics & mystical progression (first visit only)
- [x] Terminal Emulator: Enhanced with expanded command set and easter eggs (desktop-only by design)

## 🏺 Arcane Artifacts (Implemented)

- [x] AxiomOS integration
- [x] Voix integration
- [x] Meshiji integration
- [x] Peguni Draem'la integration
- [x] Misc (Sandbox) integration

## 🛠 Features (Implemented)

- [x] Production-ready build system (TSC checked)
- [x] Interactive Terminal Emulator for artifact invocation (Easter egg)
- [x] Fixed-screen landing experience (Zero scroll Home Page)

## ✅ Polish & Future Runes

- [x] Project Migration to Bun (Package Manager & Build)
- [x] React 19 Purity & Effect Stability (Lint Resolved)
- [x] AUR Repository Showcase (Simplified to static display)
- [x] Rosemary Font Integration (Full font-face support)
- [x] Iosevka Font Integration (Google Fonts)
- [x] SEO & Structured Data (Meta tags & OpenGraph)
- [x] Horizontal Swipe for project cards on mobile
- [x] Implement Horizontal scroll indicators for mobile cards
- [x] Perform a full Accessibility (A11y) audit and implement ARIA landmarks
- [x] Create dedicated technical sub-pages for major artifacts (AxiomOS, Voix) (postponed until further notice)
- [x] Add "Atmosphere" selector (Midnight Void, Blood Moon, Golden Zenith)
- [x] Implement PWA support for offline access and installation (single source of truth via vite-plugin-pwa manifest)
- [x] Implement lazy loading for off-screen project cards and components
- [x] Fix Content-Security-Policy blocking third-party embeds (jsdelivr allowlisted)
- [x] GA4 via gtag.js: Consent Mode v2, `ads_data_redaction`, DNT/GPC hard block, consent prompt, manual SPA page views
- [x] Add robots.txt, sitemap.xml, canonical URL & absolute OpenGraph image
- [x] Split i18n resources into per-language bundles, lazy-loaded on demand
- [x] Harden contact form against spam (server-side schema validation + honeypot/timing check)
- [x] GA4 traffic analytics confirmed: measurement ID wired from `VITE_FIREBASE_MEASUREMENT_ID`, page views sent once per route change
- [x] Dependency audit: Astro, GSAP, PostCSS, Autoprefixer, `@studio-freight/lenis` and `firebase-tools` removed
- [x] Single CI home: GitHub Actions runs lint, build, CodeQL and deploy
