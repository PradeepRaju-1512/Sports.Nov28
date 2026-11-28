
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

# IIITT Sports & Prothymos Platform — Complete Feature Breakdown for `README.md`

The **IIITT Sports & Prothymos Platform** is a full-stack web application and mobile-responsive PWA built for **Indian Institute of Information Technology Tiruchirappalli (IIIT Trichy / IIITT)**. Everything runs on a single vertically integrated PostgreSQL source of truth: **Club Induction $\rightarrow$ Prothymos Auction (or Captain Team Submission) $\rightarrow$ Verified Squad Roster $\rightarrow$ Match Lineup $\rightarrow$ Event-Sourced 9-Sport Live Scoring $\rightarrow$ Automated Standings & Player Profiles $\rightarrow$ Permanent Sports Archive**.

---

## 1. Tech Stack & Core Architecture

| Layer | Technologies & Implementation Details |
| --- | --- |
| **Frontend** | React 18, TypeScript, Vite 6, React Router v7, Tailwind CSS 3, Lucide Icons, `qrcode.react`, `chess.js`, PWA `manifest.webmanifest`, route-level & feature-level `ErrorBoundary` isolation |
| **Backend** | Node.js, Express 4, TypeScript (`tsx` in dev, `esbuild` bundle in production), Zod 4 request validation, Multer (memory storage, 2 MB upload cap), Helmet, Compression, Cookie-Parser, strict CORS |
| **Database & Concurrency** | PostgreSQL + Drizzle ORM (`drizzle-orm` + `drizzle-kit`), `pg` pool, **43 normalized tables**, composite indexes (`matches`, `teams`, `auction_bids`, `auction_registrations`, `auction_franchises`, `club_memberships`, `role_requests`, `announcements`, `tournaments`), row-level `FOR UPDATE` locks, optimistic `version` checks, and `idempotency_keys` |
| **Real-Time Transport** | Single shared Server-Sent Events stream (`/api/stream`) with per-user/per-IP connection caps, 25s heartbeats, uncompressed delivery, compact typed delta payloads, jittered auto-reconnect sync, and 30s fallback polling only when disconnected |
| **Media & Storage** | Configurable local persistent disk (`UPLOAD_DIR` / unified `<UPLOADS_DIR>/players`) with optional S3-compatible object storage (`S3_BUCKET`, `S3_ENDPOINT`, `S3_REGION`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_PUBLIC_URL`) and magic-byte MIME validation |

---

## 2. Authentication, Onboarding, Security & RBAC

* **Google OAuth2 (`@iiitt.ac.in`) & Session Cookies:** Server-side Google OAuth2 flow protected by a CSRF `state` cookie (`iiitt_oauth_state`), issuing signed `HttpOnly; SameSite=Lax` JWT cookies (`iiitt_session`, `Secure` in production) and automatically linking unclaimed student/alumni player profiles upon login.
* **Frictionless Student Onboarding Modal:** Fixed to `IIITT`, asking **zero sports questions** on signup—only Name, Roll Number, Batch/Year (`1ST`–`4TH`, `MTECH`), Branch (`CSE`, `ECE`, `ME`, `CE`, `AIDS`, `OTHER`), Semester (`1–8` B.Tech / `1–4` M.Tech), Gender Track (`BOYS` / `GIRLS`), and optional Hostel, while generating a unique Student QR ID (`qrCodeToken`).
* **Demo Persona Switcher & Local Testing Controls:** Environment-gated (`ENABLE_DEMO_SWITCHER=true`) one-click role switcher in the navbar and mobile drawer for local demos across all roles (including Public Guest), automatically disabled and blocked in production.
* **Fail-Fast Production Hardening:** Startup validators (`validateProductionSessionSecret`, `validateProductionDemoConfig`, `validateProductionDeployConfig`) enforce strong `SESSION_SECRET`, block demo switchers and direct test logins in production, validate `CORS_ORIGIN` and `GOOGLE_REDIRECT_URI`, and block accidental production database resets (`assertSafeDatabaseReset` unless `ALLOW_PROD_RESET=true`).
* **Granular Scoped Role-Based Access Control (RBAC):**
* **Global Sports Authority:** `FACULTY_ADVISOR` and `SPORTS_SECRETARY` (`hasGlobalSportsAuthority`).
* **Club Leadership:** Sport-scoped `CLUB_SECRETARY` and sport + batch-scoped `CLUB_COORDINATOR` (`1ST`, `2ND`, `3RD`, `4TH`, `MTECH`, `ALL`; multiple coordinators allowed per batch).
* **Event-Scoped Officials:** Match-assigned `MATCH_SCORER` (re-verified inside PostgreSQL transactions after `.for("update")`), auction-scoped `AUCTION_OPERATOR`, and tournament-scoped `CAPTAIN` (auto-granted/revoked with team approval).
* **General Users & Isolation:** `CLUB_MEMBER`, `STUDENT`, and read-only `PUBLIC_GUEST`; non-student accounts (`FACULTY_ADVISOR`, `EQUIPMENT_STAFF`, `SUPER_ADMIN`) are excluded from student rosters, student role pickers, and auction pools (`assertStudentCandidate`, `getExcludedNonStudentIds`).


* **Privacy, Sanitization & Auditability:** Decouples `Users` from `PlayerProfiles` (preserving alumni records without login accounts), scrubs private fields (`trialNotes`, `evaluationScore`, `userId`, `rollNumber`) from public endpoints, and records administrative overrides in `audit_logs`.



---

## 3. Navigation, Dual Theme System & Real-Time UI

* **Dual Theme System (`dark` & `light`):** Persistent `iiitt-theme` switcher (`ThemeMenu`) offering **Dark** (high-contrast obsidian/crimson/gold editorial aesthetic) and **Light** (clean Notion-inspired daylight theme with tuned contrast on badges, banners, and popovers), while locking `/live-auction/projector` strictly to `data-theme="dark"`.
* **Theme-Aware Imagery (`themeImages.ts`):** Dynamically serves theme-matched campus hero banners (`/images/college.webp` in Dark vs. `/images/college-l.jpeg` in Light) and club cards (`/images/clubs/<slug>.webp` vs. `/images/clubs/<slug>-l.webp`) with automatic fallbacks.
* **Conditional Urgent Top Alert Banner (`UrgentBannerEditor.tsx`):** Strictly capped at **$\le 5$ words** on both client and server (e.g., `PROTHYMOS AUCTION LIVE NOW`), editable by global sports admins and hidden completely when cleared.
* **Adaptive Desktop Header & Mobile PWA Bottom Bar (`Layout.tsx`):**
* **Desktop:** `Home`, `Overview`, `Archive` (year dropdown), `Current Tournament`, conditional `Auction` and `Live Auction` tabs (controlled by persisted Sports Secretary switches in `site_settings`), dynamic `Live` (pulsing crimson indicator only when matches are live) vs. `Upcoming`, role-gated `Match Scorer`, `Clubs`, and `Governance` (`/roles`).
* **Mobile (`< 1024px`):** Collapsible navigation drawer plus a fixed 5-tab bottom bar (`Home`, `Clubs`, `Live`/`Matches`, `Archive`, `Profile`/`Sign In`).


* **Live Notification Bell & Toasts:** Unread badge synced over SSE, clickable notification drawer with mark-as-read / mark-all-read, and deduplicated global toast alerts.



---

## 4. Sports Clubs & Batch-Wise Inductions (`/clubs`, `/clubs/:slug`)

* **9 Official Campus Clubs:** Organized into **Outdoor & Team Sports** (`Cricket`, `Football`, `Volleyball`, `Kabaddi`, `Kho Kho`) and **Indoor Games** (`Badminton`, `Table Tennis`, `Carrom`, `Chess`).
* **Approval-Gated Induction State Machine:** Enforces `APPLIED -> TRIAL_ATTENDED -> INDUCTED | REJECTED` (plus `APPLIED -> REJECTED` and re-apply `REJECTED -> APPLIED`). Batch-scoped `CLUB_COORDINATOR`s log trial evaluations for their batch, while `CLUB_SECRETARY` / `SPORTS_SECRETARY` issue final induction decisions.
* **Club Member Pipeline:** Inducted members receive a verified Club Member badge on their profile and are automatically tagged as `CLUB` class in that sport's Prothymos auction.
* **Upcoming Club Activities & External Squads:** Authorized club leaders schedule `Practice`, `Induction`, `Meeting`, or custom `Other` activities scoped by target batch, gender category, date/time, and venue—automatically notifying relevant club members (and induction applicants) and validating selected squads on both creation and updates (`resolveClubActivitySquad`).



---

## 5. Tournaments, Team Submissions & Standings (`/overview`, `/tournaments/current`, `/roles`)

* **Semester Tournament Management:** Built around IIITT's two flagship tournaments per year with configurable formats (Knockout, League, Round Robin, Group + Knockout, Best-of Series), `AUCTION` vs. `CAPTAIN_SUBMISSION` roster modes, and `COMBINED` vs. `SEPARATE_BOYS_GIRLS` gender split tracks.
* **Captain Team-List Submission (Non-Auction Tournaments):** Any eligible student can form a team and submit real linked student accounts through `DRAFT -> SUBMITTED -> CHANGES_REQUESTED | APPROVED | REJECTED -> LOCKED`, automatically granting/revoking tournament-scoped `CAPTAIN` status upon Sports Secretary approval.
* **Match Lifecycle & Automated Points Tables:** Supports scheduling, editing, and deleting fixtures, match-specific squad/lineup adjustments without mutating tournament rosters, `UPCOMING -> LIVE -> COMPLETED` transitions, automatic standings recalculation (`recomputeStandingsForTournamentSport` computing Points, NRR, Goal Difference, and Sets Won/Lost), MOTM / Man of the Tournament (MOTT) tracking, and official Sports Secretary score verification.
* **Governance & Role Requests (`/roles`):** Central portal for role management, role requests, and student-only searchable user directories.



---

## 6. Event-Sourced 9-Sport Live Scoring Engine (`/scorer`) & Match Center (`/matches/:id`)

Every match uses an **immutable event-sourced log (`match_events`)** folded through pure deterministic sport reducers (`shared/scoring/reducers/*`), featuring tombstone **Undo**, `LIVE`-only inline **Event Edit** with full replay from event 0, local offline action queuing, per-action `X-Idempotency-Key`, optimistic `version` concurrency control, timestamp-anchored clocks with `serverNowMs` drift compensation, and strict read-only lockouts for unauthorized viewers.

### Sport-Specific Scoring Capabilities

| Sport | Built-In Rules, Controls & Live Analytics |
| --- | --- |
| **Cricket** | Ball-by-ball deliveries, extras (wides, no-balls, byes, leg-byes), automatic strike rotation, free hits, wickets, full Batting/Bowling tables (`R`, `B`, `4s`, `6s`, `SR`, `O`, `M`, `R`, `W`, `ECON`, Did Not Bat, Extras), Top 3 Batters/Bowlers, and NRR |
| **Football** | Live match clock & period controls, goals/assists, yellow & red cards, substitutions, penalty shootouts, Goal Difference, and player box scores (`Mins`, `G`, `A`, `YC`, `RC`, Sub In/Out) |
| **Volleyball** | Bo3/Bo5 toggle, Swap Sides, deciding-set 8-point switch prompt, Set/Match Point alerts, Confirm End Set, 1-tap scoring + non-blocking last-point tags (`Kill`, `Ace`, `Block`, `Opp Error`) & active-6 player scorer chips, timeouts (`0/2`, 30s timer), substitutions (`0/6`), free Libero swaps, collapsible 6-position court rotation grid (Zones 1–6) + Starting 6/Libero editor, Penalty Shootout (with Sudden Death), and sanctions (Yellow, Red +1 & Serve, Expulsion, Disqualification, Replay/Let) |
| **Kabaddi** | Match clock (`+5s`/`-5s`) & phases (`1H`, `HT`, `2H`, `TB`, `GR`, `FT`), live 30s Raid Clock with 5s warning pulse, toss & court swap, On-Mat counter (`7/7`), Do-or-Die raid counter, FIFO revival bench queue, auto Bonus Active & Super Tackle Active badges, Atomic Raid Builder (Empty, Tackled/Super Tackle, defender touch chips, Bonus, Raider Tackled Too, Technical points, auto All-Out +2 Lona), timeouts (`0/2` per half), dead-ball gated subs (`0/5`), and Green/Yellow/Red cards |
| **Kho Kho** | Innings & Turns (`T1`–`T4`), `9:00`/`7:00` turn toggle, toss/first chase, countdown turn clock with auto-hooter lock at `00:00` + rest countdown, Active Batch of 3 tap-to-dismiss cards + Next 3 queue, dismissal methods (`Touch`, `Dive`, `Pole Dive`, `Out of Field`, `Late Entry`, `Self Out`), defender survival times, collapsible Active 9 Chasers grid (8 Sitting + 1 Attacker), chaser foul log, Yellow/Red cards, and substitutions |
| **Badminton** | Singles/Doubles, Bo3/1-Game KO, 21pt/15pt toggle, Swap Sides, 60s mid-game interval (at 11 pts) & 120s break timer, interactive Mini-Court diagram (Right/Even vs. Left/Odd service boxes), Game/Match Point alerts, Confirm End Game, Let/Replay, Shuttle Change counter, Yellow/Red/Black cards, and two-tap Retired/Walkover |
| **Table Tennis** | Singles/Doubles, Bo5/Bo7 toggle, Swap Ends, deciding-game 5-point end swap alert, automatic 2-point serve alternation switching to 1-point at Deuce, Doubles server/receiver pairing tracker, 60s timeout (`0/1`) & game break timer, Let/Replay, last-point tags (`Service Fault`, `Edge`, `Double Bounce`), Yellow / Y+R 1st (+1) / Y+R 2nd (+2) / Red cards, and Expedite System return counter (`0/13`) |
| **Carrom** | Pure reducer handling piece pockets, Queen cover, fouls/penalties, and board scoring |
| **Chess** | Multi-board team fixture (`B1`–`B4+`) with auto team score aggregation, per-board `Live Board` vs. `Result-Only` toggle, `chess.js`-validated interactive tap-to-move board with legal move highlights & 4-piece pawn promotion popup (`Q`/`R`/`B`/`N`), auto-detection of Check/Checkmate/Stalemate/Threefold/50-Move/Insufficient Material, Undo Move, Flip Board, manual FEN Sync/Edit modal, scrollable algebraic move strip, time control presets + arbiter `+2m` bonus + Flag Fall modal, `0/2` Illegal Move infraction tracker (auto bonus time & 2nd-move forfeit), always-visible Hybrid Final Result panel, Knockout tie-break + Armageddon Board spawner, and Spotlight/Multi-Board Spectator & Projector view |

### Unified Match Center (`/matches`, `/matches/:id`)

* **3-Tab Broadcast Breakdown (`MatchCenterView.tsx`):** `SUMMARY` (headline scores, Player of the Match highlight, top performers, toss/venue metadata), `SCORECARD` (sport-specific full tables + linked Team Squads), and `COMMENTARY` (ball-by-ball / point-by-point timeline with a raw JSON event inspector modal).



---

## 7. Prothymos Multi-Sport IPL-Style Auction & 16:9 Projector (`/auction`, `/live-auction`, `/live-auction/projector`)

* **Guided Auction Hub (`/auction`):**
* 4-step lifecycle (`REGISTRATION_OPEN -> FROZEN -> LIVE -> COMPLETED/PUBLISHED`) with a collapsible Sports Secretary Control Center (`CONFIG`, `FRANCHISES`, `ROUNDS`, `POOL`, `OPERATORS`).
* **Zero Hardcoding & Per-Sport Isolation:** Configurable `CLUB` vs. `NON_CLUB` base prices, per-sport price overrides, bid increment slabs, gender-split `BOYS`/`GIRLS` tracks (`SEPARATE_BOYS_GIRLS`), separate per-sport purses/squads, custom rounds (`MAIN`, `ACCELERATED`, `UNSOLD`, `RTM`), and event-scoped `AUCTION_OPERATOR` assignment/revocation.
* **Self-Service Player & Team Registration:** Students enroll per sport with multiple playing positions, experience, achievements, and portrait photo upload (auto-classified `CLUB` vs. `NON_CLUB` from club memberships); Sports Secretaries can also directly add or inline-edit pool players. Captains can submit auction team registrations (`PENDING_APPROVAL -> APPROVED | CHANGES_REQUESTED | REJECTED`) which propagate `track` cleanly to franchises on approval.
* **Captain Watchlist:** Franchise captains save priority notes and max target bids on players ahead of the live auction.


* **Live Stage & Operator Console (`/live-auction`):**
* **Pre-Stage Session Launcher Modal:** Operators choose the active Sport and Gender Track before pushing players live (switching tracks safely clears any staged player back to `ELIGIBLE`).
* **Cryptographic Pool Shuffle:** `POST /api/auction/shuffle` randomizes remaining unsold players using `crypto.randomInt`.
* **Keyboard-First Single-Writer Console:** Hotkeys (`1–8` franchise bids, `J` jump bid, `U`/`Ctrl+Z` undo, `S` SOLD, `X` UNSOLD, `N` next player, `R` RTM, `Space` pause/resume projector).
* **Server-Enforced Purse & Quota Guardrails:** Computes $\text{Max Allowed Bid} = \text{Remaining Purse} - \text{Required Reserve}$ covering remaining mandatory squad slots and `CLUB`/`NON_CLUB` quotas, locking ineligible franchises automatically.
* **RTM & Atomic Roster Sync:** Supports Right-to-Match eligibility, full sale undo/revert, and live synchronization of sold players to tournament teams.


* **16:9 Auditorium Projection Mode (`/live-auction/projector`):** Rendered full-bleed outside `<Layout>` and locked to dark mode—showing player portrait, bio/stats, giant animated bid counter, leading franchise glow, gavel-stamp `SOLD`/`UNSOLD` overlays, and live franchise purse/squad cards.
* **Final Roster Sheet & Exports (`FinalRosterView.tsx`):** Displays per-sport/per-track squad sheets and unsold players with **Print Sheet**, formula-injection-sanitized **CSV Export**, and one-click **Publish Rosters to Current Tournament**.



---

## 8. Permanent Sports Archive & Player Profiles (`/archive`, `/players/:id`)

* **Structured Archive Drill-Down (`Year -> Tournament -> Sport -> Match`):** Searchable by year, tournament, sport, team, or player and filterable by tournament type (`FLAGSHIP`, `PROTHYMOS`, `INTER_HOSTEL`, `OPEN`) and format (`GROUP_KNOCKOUT`, `ROUND_ROBIN`, `KNOCKOUT`, `LEAGUE`).
* **Archive Sport Page (`/archive/:year/:tournamentId/:sportSlug`):** Displays the **Top Podium** (Champions, 1st Runner-Up, 2nd Runner-Up), **Man of the Tournament (MOTT)** highlight, **Final Points Table**, and a split bottom section with **Matches ordered from Final down to Opening Match** on the left (clickable to full Match Center scorecards) and a **Teams & Squads dropdown** on the right (clickable to Player Profiles).
* **Legacy Historical Record Entry (`POST /api/archive/legacy`):** Allows Sports Secretaries/Faculty Advisors to enter pre-app historical tournaments with completeness indicators (`VERIFIED`, etc.) and validated `mediaUrl` schemes.
* **On This Day in IIITT Sports:** Bounded SQL historical moment highlight served via `/api/bootstrap`.
* **Account-Linked Player Profiles (`/players/:id`):** Permanent sports identity linking club memberships, tournament appearances, match history, awards, and Student QR ID.



---

## 9. Route Map & Future-Ready Database Modules

### Frontend Routes

| Route | Purpose |
| --- | --- |
| `/` | Landing page (conditional urgent banner, theme-aware hero, notices, On This Day, 9 Sports Clubs directory) |
| `/login` | `@iiitt.ac.in` Google OAuth sign-in & dev/staging test account switcher |
| `/overview` | Upcoming tournaments schedule & campus sports overview |
| `/clubs`, `/clubs/:slug` | 9-club directory & dedicated club portals (activities, inductions, leadership, roster) |
| `/tournaments/current` | Active semester tournament hub (live matches, standings, captain submissions, fixture admin) |
| `/matches`, `/matches/:id` | Live/Upcoming/Completed matches list & 3-tab Match Center scorecard |
| `/scorer` | Event-sourced 9-sport live scorer (Mobile thumb layout + PC command desk) |
| `/auction` | Prothymos multi-sport auction hub, registration, config, watchlist & Final Roster view |
| `/live-auction` | Real-time auction stage, keyboard-first Operator Console & Captain War-Room |
| `/live-auction/projector` | Full-bleed 16:9 dark auditorium broadcast screen |
| `/archive`, `/archive/:year`, `/archive/:year/:tournamentId/:sportSlug` | Permanent multi-year IIITT Sports Archive & legacy record entry |
| `/players/:id` | Public/student Player Profile & career history |
| `/roles` | Governance, scoped role management & role request workflows |

### Schema-Provisioned for Future Expansion

The 43-table PostgreSQL schema already includes foundational tables for **Campus Facility Slot Bookings**, **QR Sports Equipment Issuing**, and **Community / Pickup Games**, allowing those Phase 3 modules to be added without breaking schema migrations.

---

## 10. Quick Reference: Scripts & Required Production Env Vars (For Your README Setup Section)

* **NPM Scripts:** `npm run dev` (dev server), `npm run db:push` (push Drizzle schema), `npm run db:seed` (seed sample data), `npm run typecheck` (`tsc --noEmit`), `npm test` (20/20 test suite), `npm run build` (`vite build` + `esbuild`), `npm start` (production server).
* **Core `.env` Variables:** `NODE_ENV`, `PORT`, `DATABASE_URL`, `SESSION_SECRET` (32+ chars), `ENABLE_DEMO_SWITCHER` (`false` in prod), `CORS_ORIGIN`, `TRUST_PROXY`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`, and either `UPLOAD_DIR` or S3-compatible credentials (`S3_BUCKET`, `S3_ENDPOINT`, `S3_REGION`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_PUBLIC_URL`).
