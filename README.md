# Niagara Event Finder

**A full-stack event discovery application for browsing, saving, and managing local events across the Niagara region.**

> **▶ Try it live: https://kyla-zeit.github.io/niagara-event-finder/** — no install or account needed to browse, search, filter, and stage guest favorites. The live demo is the frontend only: creating an account and persisting favorites through the API need the Spring Boot backend running locally (see [Run locally](#run-locally)), and the demo says so in the app.

Niagara Event Finder combines a mobile-first React interface with a Spring Boot backend to create a focused event-discovery experience. Users can browse curated Niagara events, search by title or location, filter by category, open detailed event views, create an account, and maintain a persistent favorites list.

The project pairs a polished consumer-facing UI with a Java backend for authentication and saved-event persistence.

## Product preview

<p align="center">
  <img src="docs/assets/discover.svg" alt="Niagara Event Finder discovery screen" width="46%" />
  &nbsp;&nbsp;
  <img src="docs/assets/event-detail.svg" alt="Niagara Event Finder event detail screen" width="46%" />
</p>

<p align="center">
  <strong>Discover</strong> — search, category filters, event cards, favorites, and mobile navigation.<br/>
  <strong>Event Detail</strong> — date, time, venue, description, interest count, save action, and ticket CTA.
</p>

<p align="center">
  <img src="docs/assets/favorites.svg" alt="Niagara Event Finder favorites screen" width="46%" />
  &nbsp;&nbsp;
  <img src="docs/assets/profile.svg" alt="Niagara Event Finder profile and authentication screen" width="46%" />
</p>

<p align="center">
  <strong>Saved Events</strong> — authenticated favorites backed by the Spring Boot API.<br/>
  <strong>Profile</strong> — sign-in/sign-up flow with validation and guest-to-account favorite migration.
</p>

> The portfolio previews above are source-faithful visualizations based directly on the current React UI, seeded event data, labels, layout, and colour system.

## Product at a glance

| Area | Implementation |
| --- | --- |
| Frontend | React 18 + TypeScript + Vite |
| Backend | Java 17 + Spring Boot 4 |
| API | Spring Web MVC REST endpoints |
| Authentication | Spring Security-backed sign-in and sign-up flow |
| Persistence | Spring Data JPA + file-based H2 database |
| Client data | TanStack React Query + localStorage for guest state |
| Validation | React Hook Form + Zod |
| UI | Tailwind CSS + shadcn/ui + Framer Motion + Lucide |
| Testing | Vitest (frontend); GitHub Actions lint, test, and build |

## Discovery workflow

```text
Browse Niagara Events
        ↓
Search by Title / Location
        ↓
Filter by Category
        ↓
Open Event Detail
        ↓
Save Event
        ↓
Guest? ── Yes ──→ Sign In / Create Account
  │                    ↓
  No             Migrate Guest Favorites
  │                    ↓
  └────────────→ Persist Favorites Through API
```

## Core features

### Event discovery

The main discovery experience is built around a compact mobile-first event grid.

- Search events by title or location
- Filter using categories including Music, Food & Wine, Arts, Sports, Comedy, and Family
- Responsive two-column event cards
- Animated card entry and detail transitions with Framer Motion
- Seeded Niagara-region event data with date, time, venue, price, description, coordinates, and interest counts

Current sample events include Niagara Music Festival, Falls Wine & Dine, Niagara Arts Walk, Jazz by the Vineyard, Niagara Falls Marathon, and Comedy Night Live.

### Event detail experience

Selecting an event opens a full-screen detail view with:

- Hero presentation
- Date and time
- Venue / location information
- Long-form event description
- Interested attendee count
- Favorite action
- Free-registration or ticket-price CTA

The current location panel is intentionally a visual placeholder for a future map integration.

### Authentication

The Profile workspace provides account creation and sign-in through the Spring Boot backend.

- Sign-in and sign-up tabs
- Client-side validation with Zod and React Hook Form
- Email and password validation
- Account creation through `POST /api/auth/signup`
- Sign-in through `POST /api/auth/signin`
- Signed-in profile state stored locally for the client session
- Sign-out support

### Favorites with guest-to-account migration

Favorites are designed around a more interesting workflow than a simple heart toggle.

For guests, favorite intent is staged locally. When authentication is required, Niagara Event Finder preserves the pending action and sends the user to the Profile screen. After a successful sign-in or sign-up, temporary favorites are migrated to the authenticated account.

The frontend uses these backend operations:

```text
GET    /api/favorites/{userId}
POST   /api/favorites/{userId}/{eventId}
DELETE /api/favorites/{userId}/{eventId}
POST   /api/favorites/{userId}/bulk
```

This allows authenticated favorites to remain persistent while preserving a smooth pre-login save flow.

## Architecture

```text
┌──────────────────────────────────────────────┐
│ React + TypeScript                           │
│ Search · Filters · Event Detail · Profile    │
│ Favorites · Mobile Navigation                │
└──────────────────────┬───────────────────────┘
                       │ /api proxy
                       ▼
┌──────────────────────────────────────────────┐
│ Spring Boot REST API                         │
│ Authentication · Favorites · Validation      │
└──────────────────────┬───────────────────────┘
                       │ JPA
                       ▼
┌──────────────────────────────────────────────┐
│ H2 File Database                             │
│ Users + persisted application data           │
└──────────────────────────────────────────────┘
```

The Vite development server proxies `/api` traffic from port `8080` to the Spring Boot API on port `8081`, keeping frontend API calls environment-neutral during local development.

## UI and interaction design

The interface uses a dark event-focused visual system built around:

- Deep violet / charcoal backgrounds
- Purple-to-magenta primary gradients
- Glass-style cards with subtle borders and blur
- Space Grotesk display typography with Inter body text
- Rounded mobile controls and persistent bottom navigation
- Framer Motion transitions for cards and event-detail overlays

The entire frontend is constrained to a phone-friendly maximum width, while remaining usable in a desktop browser for development and review.

## Current routes

| Route | Status | Purpose |
| --- | --- | --- |
| `/` | Implemented | Event discovery, search, filters, event details |
| `/favorites` | Implemented | Authenticated saved-event list |
| `/profile` | Implemented | Sign in, sign up, profile, favorite migration |
| `/tickets` | Scaffolded | Placeholder for future saved/purchased ticket workflow |
| `/map` | Scaffolded | Placeholder for future geographic event map |

The Tickets and Map views are intentionally present as product scaffolding and are not represented as completed integrations.

## Tech stack

### Frontend

- React 18
- TypeScript
- Vite
- React Router
- TanStack React Query
- Tailwind CSS
- shadcn/ui / Radix UI
- Framer Motion
- React Hook Form
- Zod
- Lucide React
- Vitest

### Backend

- Java 17
- Spring Boot 4
- Spring Web MVC
- Spring Security
- Spring Data JPA
- Spring Validation
- H2
- Maven Wrapper

## Run locally

### 1. Start the Spring Boot API

```bash
cd backend
./mvnw spring-boot:run
```

Windows:

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

The API runs at:

```text
http://localhost:8081
```

### 2. Start the React frontend

In another terminal:

```bash
cd frontend
npm ci
npm run dev
```

Open:

```text
http://localhost:8080
```

## Useful frontend commands

```bash
npm run dev
npm run build
npm run lint
npm test
npm run preview
```

## Development database

The backend uses a file-based H2 database for local development.

H2 Console:

```text
http://localhost:8081/h2-console
```

JDBC URL:

```text
jdbc:h2:file:./data/niagara_auth_db
```

Default development username:

```text
sa
```

The default development password is blank.

## Project structure

```text
niagara-event-finder/
├── frontend/
│   ├── src/
│   │   ├── components/     # event cards, detail UI, navigation, shared UI
│   │   ├── context/        # client context providers
│   │   ├── data/           # Niagara event seed data
│   │   ├── hooks/          # favorites/query hooks
│   │   ├── lib/            # auth, favorites API, navigation helpers
│   │   ├── pages/          # Discover, Tickets, Map, Saved, Profile
│   │   └── test/           # frontend tests
│   └── package.json
├── backend/
│   ├── src/
│   └── pom.xml
├── docs/
│   └── assets/             # README portfolio previews
└── README.md
```

## Scope

Niagara Event Finder is a portfolio-scale full-stack application. Event discovery currently uses curated local seed data rather than a live external events provider, and the Map and Tickets routes are scaffolded for future development. Authentication and favorites are wired through the Spring Boot application and local H2 persistence.

Potential next steps include a live events provider, production database, real interactive mapping, ticket-provider integrations, and session/token-based authentication. The frontend deploys to GitHub Pages from `main` through GitHub Actions; the backend is not hosted, which is why accounts are local-only for now. Sample events are curated seed data with illustrative dates, not a live listings feed, so check the venue before planning around any of them.