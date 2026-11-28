
# IIITT Sports Platform —  Project Summary

---

## Section 1: Executive Summary & Architecture Overview

The **IIITT Sports & Prothymos Platform** is a full-stack campus athletics, tournament management, live multi-sport scoring, and IPL-style player auction system built for **Indian Institute of Information Technology Tiruchirappalli (IIIT Trichy / IIITT)**.

### Tech Stack
- **Frontend:** React 18, TypeScript, Vite 6, React Router v7, Tailwind CSS 3, Lucide Icons, `qrcode.react`, `chess.js`
- **Backend:** Node.js, Express 4, TypeScript (`tsx` in dev, `esbuild` bundle in production), Zod 4, Multer (memory storage, 2 MB cap), Helmet, Compression, Cookie-Parser, CORS
- **Database & ORM:** PostgreSQL with Drizzle ORM (`drizzle-orm` + `drizzle-kit`), `pg` connection pool, composite indexes, row-level `FOR UPDATE` locking, optimistic `version` concurrency control, and `idempotency_keys`
- **Real-Time Sync:** Single shared Server-Sent Events (SSE) stream (`/api/stream`) with per-user/per-IP connection caps, 25s heartbeats, uncompressed delivery, and compact delta payloads for live auction bidding and match scoring
- **Storage:** Configurable local `UPLOAD_DIR` / unified `PLAYER_UPLOADS_DIR` (`<UPLOADS_DIR>/players`) with optional S3-compatible object storage (`S3_BUCKET`, `S3_ENDPOINT`, `S3_REGION`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_PUBLIC_URL`) and magic-byte MIME validation

### Core Architecture & Modules
1. **Authentication, Sessions & RBAC (`server/middleware/auth.ts`, `server/middleware/rbac.ts`, `server/routes/auth.ts`, `server/lib/security.ts`):**
   - `HttpOnly; SameSite=Lax` signed JWT session cookies (`iiitt_session`) with `Secure` enabled in production.
   - Production fail-fast boot checks (`validateProductionSessionSecret`, `validateProductionDemoConfig`, `validateProductionDeployConfig`) enforcing strong `SESSION_SECRET`, blocking `ENABLE_DEMO_SWITCHER` and direct email/test logins in production, and validating `CORS_ORIGIN` and `GOOGLE_REDIRECT_URI`.
   - `@iiitt.ac.in` Google OAuth2 server-side flow with CSRF `state` cookie (`iiitt_oauth_state`) plus automatic linking of unclaimed alumni/student player profiles.
   - Strict role-based access control: `FACULTY_ADVISOR` and `SPORTS_SECRETARY` (`hasGlobalSportsAuthority`), `CLUB_SECRETARY`, batch-scoped `CLUB_COORDINATOR` (`1ST`–`4TH`, `MTECH`, `ALL`), match-assigned `MATCH_SCORER`, auction-scoped `AUCTION_OPERATOR`, tournament-scoped `CAPTAIN`, and `CLUB_MEMBER` / `STUDENT`. Non-student accounts (`FACULTY_ADVISOR`, `EQUIPMENT_STAFF`, `SUPER_ADMIN`) are excluded from student rosters, roles, and auction pools (`assertStudentCandidate`, `getExcludedNonStudentIds`).

2. **Database Schema (`server/db/schema.ts`):**
   - 43 PostgreSQL tables covering users, player profiles, roles & role requests, 9 sports & sports clubs, club memberships & activities, tournaments & tournament sports, teams, team rosters, standings, matches, event-sourced `match_events`, `player_match_stats`, Prothymos auctions (`auctions`, `auction_rounds`, `auction_franchises`, `auction_team_registrations`, `auction_registrations`, `auction_bids`, `rtm_eligibility`, `captain_watchlists`), facilities/equipment/community tables, announcements, notifications, `site_settings`, `audit_logs`, and `idempotency_keys`.
   - Composite indexes across `matches`, `teams`, `auction_bids`, `auction_registrations`, `auction_franchises`, `club_memberships`, `role_requests`, `announcements`, and `tournaments`.

3. **9 Sports Clubs & Batch-Wise Inductions (`server/routes/clubs.ts`, `client/src/pages/ClubPage.tsx`):**
   - Covers Outdoor (`cricket`, `football`, `volleyball`, `kabaddi`, `kho_kho`) and Indoor (`badminton`, `table_tennis`, `carrom`, `chess`) clubs.
   - Atomic induction state machine: `APPLIED -> TRIAL_ATTENDED -> INDUCTED | REJECTED` (and `APPLIED -> REJECTED`, `REJECTED -> APPLIED`), with batch-scoped coordinator trial evaluation and Club/Sports Secretary final decisions.
   - Public endpoints sanitize `trialNotes`, `evaluationScore`, `userId`, and `rollNumber`.

4. **Tournaments, Rosters, Standings & Archive (`server/routes/tournaments.ts`, `server/routes/archive.ts`, `client/src/pages/TournamentPage.tsx`, `client/src/pages/ArchivePage.tsx`):**
   - Supports `AUCTION` and `CAPTAIN_SUBMISSION` roster modes and `COMBINED` / `SEPARATE_BOYS_GIRLS` gender split modes.
   - Captain team submission/resubmission workflow (`DRAFT`, `SUBMITTED`, `CHANGES_REQUESTED`, `APPROVED`, `LOCKED`, `REJECTED`), automatic `CAPTAIN` role grant/revocation, MOTM & Man of the Tournament (MOTT) tracking, and permanent historical sports archive (`/archive/:year/:tournamentId/:sportSlug`) plus legacy archive entry (`POST /api/archive/legacy`).

5. **Event-Sourced 9-Sport Live Scoring (`/scorer`, `shared/scoring/`, `server/routes/matches.ts`, `client/src/pages/ScorerPage.tsx`):**
   - Pure deterministic reducers (`shared/scoring/reducers/*`) for Cricket, Football, Volleyball, Badminton, Table Tennis, Kabaddi, Kho Kho, Carrom, and Chess (`chess.js`), plus scorecard builders (`shared/scoring/scorecard.ts`) and standings engine (`shared/scoring/standings.ts`).
   - Timestamp-anchored match clock (`clockRunning`, `clockAnchorMs`, `clockAccumulatedMs`) with `serverNowMs` drift compensation, offline action queue, per-action `X-Idempotency-Key`, optimistic `version` checks, `LIVE`-only event voiding/editing, and match-scoped lineups.

6. **Prothymos Multi-Sport & Gender-Split Auction + 16:9 Projector (`server/routes/auction.ts`, `client/src/pages/AuctionPage.tsx`, `client/src/pages/LiveAuctionPage.tsx`):**
   - Pre-stage operator session launcher (Sport + Gender Track when `SEPARATE_BOYS_GIRLS`), `crypto.randomInt` pool shuffling, purse & `CLUB`/`NON_CLUB` quota guardrails (`computeMaxAllowedBid`), RTM eligibility & undo/revert with automatic tournament roster sync, Captain Watchlist, and CSV roster export with formula-injection sanitization.
   - Full-bleed 16:9 `/live-auction/projector` route rendered outside `<Layout>` and locked to `data-theme="dark"`.

7. **Dual Theme System (`dark` + `light`) & Real-Time UI (`client/src/context/AppContext.tsx`, `client/src/index.css`, `client/src/lib/themeImages.ts`):**
   - Persistent `iiitt-theme` (`"dark" | "light"`), theme-aware hero/club imagery (`/images/college.webp` vs `/images/college-l.jpeg`, `/images/clubs/<slug>.webp` vs `/images/clubs/<slug>-l.webp`), high-contrast banners/badges/popovers, and responsive desktop + mobile navigation.

---

## Section 2: Complete Log of What We Did With Antigravity (Chronological Build, Audit & Fix Summary)

1. **Pre-Stage Operator Session Launcher & Live Pool Shuffle:**
   - Replaced inline `BOYS TRACK` / `GIRLS TRACK` buttons on `/live-auction` with a focused **"Launch Live Auction Session"** modal selecting Sport and Gender Track (when `SEPARATE_BOYS_GIRLS`), plus a **Shuffle Remaining Unsold Players** (`POST /api/auction/shuffle`) action using `crypto.randomInt`.

2. **Theme System Evolution & Asset Wiring:**
   - Implemented multi-theme CSS variables and per-theme hero/club images, fixed Light mode contrast (amber counts, induction status pills, notification/role/archive popovers, top alert banners), wired `-l` suffixed club assets, consolidated strictly to **2 themes** (`dark` and `light`, removing `college` mode and locking `/live-auction/projector` to `dark`), added the `IIIT TRICHY SPORTS` hero heading, and cleaned up redundant subtitle/footer chrome.

3. **Full-Repository Read-Only Audit:**
   - Audited all server routes, middleware, DB schema/seed, shared reducers/validators, client pages/hooks/styles, and deployment configs across Security/RBAC, Database/Concurrency, Domain State Machines, and UI/UX/Assets.

4. **Batch 1 & Batch 2 Fixes:**
   - **B1:** Propagated `track` (`BOYS` / `GIRLS` / `COMBINED`) from `auction_team_registrations` to `auction_franchises` on approval and onto `teams` in `syncSoldPlayerToTournamentTeam` and `POST /api/auction/publish-rosters`.
   - **H1:** Added `assertSafeDatabaseReset()` in `server/db/seed.ts` blocking `resetDatabase()` / `runSeed({ reset: true })` in `NODE_ENV === "production"` unless `ALLOW_PROD_RESET=true`.
   - **H2:** Unified `PLAYER_UPLOADS_DIR` to `path.join(UPLOADS_DIR, "players")` in `server/lib/storage.ts`, removed stray `uploads/1.c`, and updated `.gitignore` (`uploads/*`, `!uploads/.gitkeep`).
   - **H3:** Added `recomputeStandingsForTournamentSport` on `LIVE -> COMPLETED` match transitions in `server/routes/matches.ts`.

5. **Batch 3 & Batch 4 Verification & Hardening:**
   - Verified Batch 3 campus-scale protections already in place (`express.static` before `attachSession`, bounded SQL "On This Day" + public `/api/bootstrap` cache, consolidated `/api/stream` SSE with per-user/per-IP caps & compact auction deltas, composite DB indexes, S3-compatible + `UPLOAD_DIR` storage, production deploy checks, and clean `package.json`).
   - Applied remaining Batch 4 hardening & polish fixes:
     - Extracted `resolveClubActivitySquad` in `server/routes/clubs.ts` so `PATCH /api/clubs/:slug/activities/:activityId` validates and updates `selectedSquadJson` when `selectedPlayerProfileIds` is supplied.
     - Validated `mediaUrl` scheme (`/uploads/...` or `http(s)://...`) in `POST /api/archive/legacy` (`server/routes/archive.ts`).
     - Re-verified `canScoreMatch(req.actor, match.scorerUserId)` inside `db.transaction` after `.for("update")` in `PATCH /api/matches/:id/events/:seq` (`server/routes/matches.ts`).
     - Standardized `:id` / `:year` / `:tournamentId` route param parsing with `parsePositiveIntId` in `server/routes/players.ts` and `server/routes/archive.ts`.
     - Updated `POST /api/auction/context` (`server/routes/auction.ts`) to also clear `activePlayerId` (returning the staged player to `"ELIGIBLE"`) on track-only switches (`switchingTrack`).
     - Updated `getHeroImagePaths("light")` in `client/src/lib/themeImages.ts` to point directly to `/images/college-l.jpeg` to avoid a 404 on missing `college-l.webp`.
   - Verified `npm run db:push`, `npm run typecheck` (`tsc --noEmit`), `npm test` (20/20 passing), and `npm run build` (`vite build` + `esbuild`).
