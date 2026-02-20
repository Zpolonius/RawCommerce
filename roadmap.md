# RawCommerce Roadmap

Denne roadmap følger "no bullshit, rå performance" filosofien med fokus på en lynhurtig headless arkitektur og tæt Bring-integration.

## Fase 1: Fundament & Database (Maskinrummet)
Målet er at etablere infrastrukturen, så Next.js og Django kan kommunikere fejlfrit.
- [x] **Monorepo Opsætning:** Next.js (Frontend) og Django (Backend) initialiseret.
- [ ] **PostgreSQL Integration:** Skift fra SQLite til PostgreSQL lokalt og konfiguration af `settings.py`.
- [ ] **CORS & Sikkerhed:** Konfiguration af `django-cors-headers` til at tillade Next.js (port 3000) at tilgå Django (port 8000).

## Fase 2: Datamodeller & OMS (Django Core)
Opbygning af systemets hjerne og datastrukturer.
- [ ] **Produkt-modellen:** Tabeller til `Product`, `Category` og `ProductVariant` (SKU, lager, vægt/dimensioner til Bring).
- [ ] **Ordre-modellen:** Implementering af `Order` og `OrderItem`.
- [ ] **Bring-felter:** Specifikke felter til fragtmetode, `bring_pickup_point_id`, fragtomkostninger og tracking.
- [ ] **Django Admin (OMS):** Registrering af modeller for et visuelt kontrolpanel til produkt- og ordrestyring.

## Fase 3: API'et (Django Ninja)
Broen mellem database og frontend.
- [ ] **Katalog API:** Lynhurtige endpoints (`/api/products`) til hentning af produkter.
- [ ] **Bring Integration (Backend):** Intern Python-service til opslag i Brings Shipping Guide API (priser og pakkeshops baseret på vægt/postnr).
- [ ] **Checkout/Ordre API:** Sikkert endpoint (`/api/checkout/submit`) til modtagelse af ordrer fra Next.js.

## Fase 4: Det Rå Designsystem (Next.js & Tailwind)
Visuel identitet og lynhurtig frontend-base.
- [ ] **RÅ Tailwind Opsætning:** Farvepalet (zinc-950, hvid, elektrisk blå) og typografi (Inter/JetBrains Mono).
- [ ] **Base Komponenter:** Knapper, inputs (Zod-validering) og rå Skeleton Loaders.
- [ ] **Indkøbskurv (Zustand):** Letvægts global state med LocalStorage-synkronisering.

## Fase 5: Det Perfekte Checkout (DAWA & Bring)
Konverteringsmotoren med Brings Best Practice for Danmark.
- [ ] **Trin 1 (Kontakt):** Formular med React Hook Form og DAWA-integration til adresse-autoudfyldelse.
- [ ] **Trin 2 (Fragt):** Dynamisk visning af Brings leveringsmuligheder i radio-cards.
- [ ] **Pakkeshop-vælger:** Liste over nærmeste udleveringssteder baseret på afstands-data fra Bring.
- [ ] **Trin 3 (Betaling):** Forberedelse til Stripe/QuickPay integration.

## Fase 6: Polish & Launch
De sidste detaljer for et ægte showcase.
- [ ] **Optimistic UI:** Øjeblikkelig respons på "Læg i kurv" handlinger.
- [ ] **Ordrebekræftelse:** `/success` side med Bring leveringsestimater.
- [ ] **Deployment:** Next.js på Vercel og Django på Render/Heroku/Fly.io.
