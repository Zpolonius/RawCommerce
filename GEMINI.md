# RawCommerce Project Context

Dette projekt er en højtydende, headless e-commerce platform bygget med en "no bullshit, rå performance" filosofi. Det er struktureret som et monorepo med en Next.js frontend og en Django backend.

## Projekt Oversigt
- **Arkitektur:** Monorepo
- **Frontend:** Next.js (App Router), TypeScript, Tailwind CSS, ESLint.
- **Backend:** Django, Django Ninja (API), Django CORS Headers, PostgreSQL (forberedt).
- **Domæne:** E-commerce / Headless Commerce.

## Mappestruktur
- `/frontend`: Next.js applikation.
- `/backend`: Django projekt (`rawcommerce_core`) og apps (f.eks. `oms`).

## Byg og Kør Kommandoer

### Frontend
Gå til `/frontend` mappen:
- **Kør i udvikling:** `npm run dev`
- **Byg til produktion:** `npm run build`
- **Start produktion:** `npm run start`
- **Linting:** `npm run lint`

### Backend
Gå til `/backend` mappen og aktiver virtual environment (`.\venv\Scripts\activate` på Windows):
- **Kør server:** `python manage.py runserver`
- **Migrationer:** `python manage.py makemigrations` og `python manage.py migrate`
- **Opret superuser:** `python manage.py createsuperuser`

## Udviklingskonventioner
- **Frontend:** Brug `src` biblioteket. Overhold strikt TypeScript typer. Brug Tailwind CSS til styling.
- **Backend:** Brug Django Ninja til API definitioner for at sikre type-sikkerhed og performance.
- **Kodestil:** Følg standard ESLint regler for frontend og PEP8 for backend.
- **Performance:** Prioriter altid minimal overhead og hurtig svartid.
