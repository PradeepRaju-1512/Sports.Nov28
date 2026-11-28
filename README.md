<div align="center">

<img src="client/public/images/college.webp" alt="IIIT Tiruchirappalli Sports Hero Banner" width="100%" />

#  IIITT Sports Platform

**Official Campus Athletics, Club Inductions, Multi-Sport Live Scoring, IPL-Style Prothymos Auction & Permanent Sports Archive for Indian Institute of Information Technology Tiruchirappalli (IIIT Trichy)**


[Architecture](#-system-architecture--real-time-sse-sync) •
[Visual Showcase](#-visual-showcase--dual-theme-system) •
[Features](#-complete-feature-breakdown) •
[9-Sport Scorer](#-event-sourced-9-sport-live-scoring-engine) •
[Prothymos Auction](#-prothymos-multi-sport-auction--169-projector) •
[Database Schema](#-database-architecture-43-postgresql-tables) •
[Local Setup](#-local-development-setup) •
[Deploy](#-production-deployment-neon--render)

</div>

---

## 📖 Executive Overview

The **IIITT Sports & Prothymos Platform** replaces scattered spreadsheets, WhatsApp notices, and manual paper scorecards with a single vertically integrated PostgreSQL source of truth built specifically for **IIIT Tiruchirappalli**.

Every module connects end-to-end without manual re-entry:

```mermaid
flowchart LR
    A["🏅 Club Induction<br/>(Batch Trials & Approval)"] --> B["💰 Prothymos Auction<br/>or Captain Submission"]
    B --> C["📋 Verified Team<br/>Rosters & Tracks"]
    C --> D["⚡ Event-Sourced<br/>9-Sport Live Scorer"]
    D --> E["📊 Auto Standings<br/>(NRR / GD / Sets)"]
    D --> F["👤 Player Profiles<br/>& Career Stats"]
    E --> G["🏛️ Permanent IIITT<br/>Sports Archive"]
    F --> G

    style A fill:#161618,stroke:#D97706,color:#F5F2EB
    style B fill:#161618,stroke:#DC2626,color:#F5F2EB
    style C fill:#161618,stroke:#D97706,color:#F5F2EB
    style D fill:#1B1314,stroke:#DC2626,color:#F5F2EB
    style E fill:#161618,stroke:#10B981,color:#F5F2EB
    style F fill:#161618,stroke:#10B981,color:#F5F2EB
    style G fill:#161618,stroke:#F59E0B,color:#F5F2EB
```

---

## 🎨 Visual Showcase & Dual Theme System

The platform ships with a persistent **Dual Theme System** (`dark` editorial aesthetic + `light` Notion-inspired daylight mode persisted via `iiitt-theme`), complete with theme-aware hero photography and `-l` suffixed club artwork. The 16:9 auditorium broadcast route (`/live-auction/projector`) stays strictly locked to high-contrast `dark` mode.

### Campus Hero — Dark vs. Light Mode

<table>
  <tr>
    <td align="center" width="50%">
      <img src="client/public/images/college.webp" alt="Dark Mode Campus Hero" width="100%" /><br />
      <b>Dark Mode (<code>data-theme="dark"</code>)</b><br />
      <sub>Obsidian / Crimson / Gold • Oswald + Inter + JetBrains Mono</sub>
    </td>
    <td align="center" width="50%">
      <img src="client/public/images/college-l.jpeg" alt="Light Mode Campus Hero" width="100%" /><br />
      <b>Light Mode (<code>data-theme="light"</code>)</b><br />
      <sub>Clean Daylight Canvas • High-Contrast Badges, Banners & Popovers</sub>
    </td>
  </tr>
</table>

### All 9 Official IIITT Sports Clubs

<table>
  <tr>
    <th colspan="5">Outdoor &amp; Team Sports (5 Clubs)</th>
  </tr>
  <tr>
    <td align="center" width="20%">
      <img src="client/public/images/clubs/cricket.webp" alt="Cricket Club" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br />
      <b>Cricket</b><br />
      <sub><code>/clubs/cricket</code></sub>
    </td>
    <td align="center" width="20%">
      <img src="client/public/images/clubs/football.webp" alt="Football Club" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br />
      <b>Football</b><br />
      <sub><code>/clubs/football</code></sub>
    </td>
    <td align="center" width="20%">
      <img src="client/public/images/clubs/volleyball.webp" alt="Volleyball Club" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br />
      <b>Volleyball</b><br />
      <sub><code>/clubs/volleyball</code></sub>
    </td>
    <td align="center" width="20%">
      <img src="client/public/images/clubs/kabaddi.webp" alt="Kabaddi Club" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br />
      <b>Kabaddi</b><br />
      <sub><code>/clubs/kabaddi</code></sub>
    </td>
    <td align="center" width="20%">
      <img src="client/public/images/clubs/kho_kho.webp" alt="Kho Kho Club" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br />
      <b>Kho Kho</b><br />
      <sub><code>/clubs/kho_kho</code></sub>
    </td>
  </tr>
  <tr>
    <th colspan="5">Indoor Games (4 Clubs)</th>
  </tr>
  <tr>
    <td align="center" width="20%">
      <img src="client/public/images/clubs/badminton.webp" alt="Badminton Club" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br />
      <b>Badminton</b><br />
      <sub><code>/clubs/badminton</code></sub>
    </td>
    <td align="center" width="20%">
      <img src="client/public/images/clubs/table_tennis.webp" alt="Table Tennis Club" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br />
      <b>Table Tennis</b><br />
      <sub><code>/clubs/table_tennis</code></sub>
    </td>
    <td align="center" width="20%">
      <img src="client/public/images/clubs/carrom.webp" alt="Carrom Club" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br />
      <b>Carrom</b><br />
      <sub><code>/clubs/carrom</code></sub>
    </td>
    <td align="center" width="20%">
      <img src="client/public/images/clubs/chess.webp" alt="Chess Club" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br />
      <b>Chess</b><br />
      <sub><code>/clubs/chess</code></sub>
    </td>
    <td align="center" width="20%">
      <img src="client/public/images/college.webp" alt="IIITT Sports Council" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br />
      <b>9 Clubs Total</b><br />
      <sub><code>5 Outdoor · 4 Indoor</code></sub>
    </td>
  </tr>
</table>

<details>
<summary><b>Light-Mode Club Artwork Variants (<code>*-l.webp</code>)</b></summary>
<br />
<table>
  <tr>
    <td align="center" width="20%"><img src="client/public/images/clubs/cricket-l.webp" alt="Cricket Light" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br /><sub>Cricket</sub></td>
    <td align="center" width="20%"><img src="client/public/images/clubs/football-l.webp" alt="Football Light" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br /><sub>Football</sub></td>
    <td align="center" width="20%"><img src="client/public/images/clubs/volleyball-l.webp" alt="Volleyball Light" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br /><sub>Volleyball</sub></td>
    <td align="center" width="20%"><img src="client/public/images/clubs/kabaddi-l.webp" alt="Kabaddi Light" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br /><sub>Kabaddi</sub></td>
    <td align="center" width="20%"><img src="client/public/images/clubs/kho_kho-l.webp" alt="Kho Kho Light" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br /><sub>Kho Kho</sub></td>
  </tr>
  <tr>
    <td align="center" width="20%"><img src="client/public/images/clubs/badminton-l.webp" alt="Badminton Light" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br /><sub>Badminton</sub></td>
    <td align="center" width="20%"><img src="client/public/images/clubs/table_tennis-l.webp" alt="Table Tennis Light" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br /><sub>Table Tennis</sub></td>
    <td align="center" width="20%"><img src="client/public/images/clubs/carrom-l.webp" alt="Carrom Light" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br /><sub>Carrom</sub></td>
    <td align="center" width="20%"><img src="client/public/images/clubs/chess-l.webp" alt="Chess Light" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br /><sub>Chess</sub></td>
    <td align="center" width="20%"><img src="client/public/images/college-l.jpeg" alt="Light Theme Hero" width="120" height="120" style="object-fit: cover; border-radius: 8px;" /><br /><sub>Light Hero</sub></td>
  </tr>
</table>
</details>


### Application Screens (Optional Screenshot Gallery)

> Drop your app screenshots into `docs/screenshots/` using the filenames below to light up this live gallery on GitHub.

| Landing Page & Notices | Live Match Scorer (`/scorer`) |
| :---: | :---: |
| ![Home Screenshot](docs/screenshots/home.png) | ![Scorer Screenshot](docs/screenshots/scorer.png) |
| **Prothymos Live Auction (`/live-auction`)** | **16:9 Auditorium Projector (`/live-auction/projector`)** |
| ![Live Auction Screenshot](docs/screenshots/live-auction.png) | ![Projector Screenshot](docs/screenshots/projector.png) |
| **Dedicated Club Portal (`/clubs/:slug`)** | **Sports Archive Drill-Down (`/archive`)** |
| ![Club Page Screenshot](docs/screenshots/club-page.png) | ![Archive Screenshot](docs/screenshots/archive.png) |

---

## 🏗️ System Architecture & Real-Time SSE Sync

A single Express 4 + Vite 6 Node.js service powers the REST API, the shared Server-Sent Events (SSE) real-time hub, and the compiled React SPA—designed for campus-wide spikes on a single Neon PostgreSQL database.

```mermaid
flowchart TB
    subgraph Clients["Connected Campus Devices"]
        PUB["👀 Public Spectators<br/>(Read-Only Live Scores & Archive)"]
        STU["🎓 Students & Captains<br/>(Clubs, Registrations, War-Room)"]
        OPS["🎛️ Match Scorers &<br/>Auction Operators"]
        PROJ["📽️ 16:9 Auditorium<br/>Projector (Dark Locked)"]
    end

    subgraph Edge["Express 4 Server (server/index.ts)"]
        STATIC["Static Assets<br/>(Before Auth Middleware)"]
        SEC["Helmet • CORS • Rate Limiter<br/>(uid-keyed for Campus NAT)"]
        AUTH["JWT Cookie Auth &<br/>Scoped RBAC Guards"]
        ROUTES["Modular REST Routes<br/>auth • clubs • tournaments<br/>matches • auction • archive • roles"]
        SSE["Single Shared SSE Broker<br/>(/api/stream • 25s Heartbeat<br/>Per-User / Per-IP Caps)"]
    end

    subgraph Shared["Shared Pure Logic (shared/)"]
        RED["9-Sport Deterministic Reducers<br/>+ Scorecard & Standings Engine"]
        VAL["Zod Validators &<br/>Banner / Quota Rules"]
    end

    subgraph Data["Persistence & Media"]
        PG[("PostgreSQL (Neon / Local)<br/>43 Tables • Drizzle ORM<br/>FOR UPDATE • version • idempotency_keys")]
        STORE["Media Storage<br/>Local UPLOAD_DIR/players<br/>or S3 / R2 / Supabase"]
    end

    Clients -->|HTTPS REST| SEC
    Clients -->|Static WebP / JS| STATIC
    Clients <-->|Persistent SSE Stream| SSE

    SEC --> AUTH --> ROUTES
    ROUTES --> RED
    ROUTES --> VAL
    ROUTES <-->|ACID Transactions| PG
    ROUTES -->|Magic-Byte Verified Uploads| STORE
    ROUTES -->|Compact Delta Broadcast| SSE
```

---

## 🛡️ Authentication, Security & RBAC Hierarchy

- **Google OAuth2 (`@iiitt.ac.in`):** Server-side OAuth flow protected by CSRF state cookie (`iiitt_oauth_state`), issuing signed `HttpOnly; SameSite=Lax` JWT cookies (`iiitt_session`, `Secure` in production) and auto-linking unclaimed student/alumni `player_profiles`.
- **Frictionless Student Onboarding:** Fixed to `IIITT` with zero sports questions on signup—collects Name, Roll Number, Batch (`1ST`–`4TH`, `MTECH`), Branch (`CSE`, `ECE`, `ME`, `CE`, `AIDS`, `OTHER`), Semester, Gender Track (`BOYS` / `GIRLS`), and optional Hostel, while generating a unique Student QR ID (`qrCodeToken`).
- **Campus-NAT-Aware Rate Limiting & Upload Security:** Authenticated requests are rate-limited by `uid:<id>` so students sharing campus Wi-Fi NAT aren't blocked together; all uploads undergo magic-byte MIME verification (`JPEG`, `PNG`, `WebP`, `GIF`, `PDF`) to block spoofed SVG/HTML payloads.
- **Fail-Fast Production Boot Checks:** Startup guards (`validateProductionSessionSecret`, `validateProductionDemoConfig`, `validateProductionDeployConfig`, and `assertSafeDatabaseReset`) prevent weak secrets, block demo/test logins in production, validate `CORS_ORIGIN` & `GOOGLE_REDIRECT_URI`, and block accidental production database wipes unless `ALLOW_PROD_RESET=true`.
- **Non-Student Isolation:** `FACULTY_ADVISOR`, `EQUIPMENT_STAFF`, and `SUPER_ADMIN` accounts are strictly excluded from student rosters, role pickers, and auction player pools.

```mermaid
graph TD
    FA["🎓 FACULTY_ADVISOR<br/>(Global Oversight & Authority)"]
    SS["🏆 SPORTS_SECRETARY<br/>(Global Sports Authority)"]

    CS["🛡️ CLUB_SECRETARY<br/>(Sport-Scoped Club Lead)"]
    CC["📋 CLUB_COORDINATOR<br/>(Sport + Batch Scoped:<br/>1ST / 2ND / 3RD / 4TH / MTECH / ALL)"]
    CM["⭐ CLUB_MEMBER<br/>(Inducted Athlete • Auto CLUB Class)"]

    AO["🎛️ AUCTION_OPERATOR<br/>(Auction-Scoped Stage Controller)"]
    MS["⏱️ MATCH_SCORER<br/>(Match-Scoped Live Scorer)"]
    CAP["👑 CAPTAIN<br/>(Tournament/Franchise Scoped)"]

    STU["👤 STUDENT<br/>(@iiitt.ac.in Verified)"]
    PUB["🌐 PUBLIC_GUEST<br/>(Read-Only Scores, Clubs & Archive)"]

    FA --> SS
    SS --> CS
    SS --> AO
    SS --> MS
    SS --> CAP
    CS --> CC
    CS --> CM
    CC -.->|Logs Trial Evaluations| CM
    STU -.->|Applies for Induction| CM
    STU -.->|Registers / Submits Team| CAP
    PUB -.->|No Login Required| MS
```

---

## ✨ Complete Feature Breakdown

### 1. Navigation, Urgent Alerts & Adaptive PWA Shell
- **Conditional Urgent Top Alert Banner:** Strictly capped at **$\le 5$ words** on both frontend and backend (e.g., `CRICKET SEMIS LIVE NOW`), editable via `UrgentBannerEditor` by global sports admins and hidden completely when cleared.
- **Dynamic Nav Visibility:**
  - Shows pulsing crimson **`LIVE`** only when matches are live; automatically swaps to **`UPCOMING`** otherwise.
  - **`AUCTION`** and **`LIVE AUCTION`** tabs toggle dynamically via persisted `site_settings`.
  - **`MATCH SCORER`** appears only for assigned `MATCH_SCORER`s and global sports authorities.
- **Mobile PWA Experience:** Includes `manifest.webmanifest`, collapsible mobile drawer, and a fixed 5-tab bottom navigation bar (`Home`, `Clubs`, `Live`/`Matches`, `Archive`, `Profile`/`Sign In`) on screens `< 1024px`.
- **Real-Time Notifications & Toasts:** Unread notification counter synced over SSE with mark-read / mark-all-read and deduplicated toast feedback.

---

### 2. Sports Clubs & Batch-Wise Inductions (`/clubs`, `/clubs/:slug`)
- **9 Dedicated Club Portals:** Organized cleanly into **Outdoor & Team Sports (5)** and **Indoor Games (4)**.
- **Upcoming Club Activities:** Club Secretaries and Coordinators schedule `Practice`, `Induction`, `Meeting`, or custom `Other` sessions scoped by batch, gender category, date/time, and venue—automatically notifying relevant club members (and applicants for `Induction`) and validating external squads via `resolveClubActivitySquad`.
- **Public Privacy Sanitization:** Unauthenticated/public club responses scrub `trialNotes`, `evaluationScore`, `userId`, and `rollNumber`.
- **Approval-Gated Induction State Machine:**

```mermaid
stateDiagram-v2
    [*] --> APPLIED : Student applies to club
    APPLIED --> TRIAL_ATTENDED : Batch Coordinator logs trial evaluation
    APPLIED --> REJECTED : Club / Sports Secretary rejects
    TRIAL_ATTENDED --> INDUCTED : Club / Sports Secretary approves
    TRIAL_ATTENDED --> REJECTED : Club / Sports Secretary rejects
    REJECTED --> APPLIED : Student re-applies in next cycle
    INDUCTED --> [*] : Verified Club Badge + Auto CLUB Auction Class
```

---

### 3. Tournaments, Team Submissions & Automated Standings (`/overview`, `/tournaments/current`)
- **Semester Tournament Engine:** Supports IIITT's two flagship tournaments per academic year with configurable formats (`KNOCKOUT`, `LEAGUE`, `ROUND_ROBIN`, `GROUP_KNOCKOUT`), roster modes (`AUCTION` vs. `CAPTAIN_SUBMISSION`), and gender split modes (`COMBINED` vs. `SEPARATE_BOYS_GIRLS`).
- **Captain Team-List Workflow (Non-Auction Tournaments):** Students assemble real linked rosters through `DRAFT -> SUBMITTED -> CHANGES_REQUESTED | APPROVED | REJECTED -> LOCKED`, automatically granting/revoking tournament-scoped `CAPTAIN` roles on approval.
- **Automated Standings & Awards:** Completing a match (`LIVE -> COMPLETED`) automatically triggers `recomputeStandingsForTournamentSport` (calculating Points, NRR, Goal Difference, and Sets Won/Lost), alongside Man of the Match (MOTM), Man of the Tournament (MOTT), and official Sports Secretary score verification.

---

### 4. Event-Sourced 9-Sport Live Scoring Engine (`/scorer` & `/matches/:id`)

Every scoring tap writes an immutable row to `match_events` guarded by `X-Idempotency-Key`, optimistic `version` checks, and an inside-transaction `canScoreMatch` re-check after PostgreSQL `.for("update")` locking. Pure deterministic reducers (`shared/scoring/reducers/*`) fold the event stream from event `0` into live scores, scorecards, and standings.

```mermaid
flowchart LR
    TAP["📱 Scorer Action<br/>(Online or Offline Queue)"] -->|X-Idempotency-Key +<br/>expectedVersion| TX["🔒 PostgreSQL Transaction<br/>SELECT match FOR UPDATE<br/>Re-verify canScoreMatch()"]
    TX -->|Append / Void / Edit| LOG[("📜 match_events<br/>Immutable Event Log")]
    LOG --> FOLD["⚙️ Pure Sport Reducer<br/>(Replay from Seq 0)"]
    FOLD --> SNAP["Update Match Snapshot<br/>& Auto Standings (on FT)"]
    SNAP --> SSE["📡 SSE Delta Broadcast<br/>MATCH_EVENT / MATCH_CLOCK"]
    SSE --> UI["🖥️ Live Match Center<br/>(Summary • Scorecard • Commentary)"]
```

| Sport | Dedicated Scoring Controls & Automated Rules |
| :--- | :--- |
| **Cricket** | Ball-by-ball deliveries, extras (wides, no-balls, byes, leg-byes), strike rotation, free hits, wickets, full Batting/Bowling scorecards (`R`, `B`, `4s`, `6s`, `SR`, `O`, `M`, `R`, `W`, `ECON`, Did Not Bat, Extras), Top 3 leaders, and NRR |
| **Football** | Timestamp-anchored clock & periods, goals, assists, Yellow/Red cards, substitutions, penalty shootouts, Goal Difference, and player box scores (`Mins`, `G`, `A`, `YC`, `RC`, Sub In/Out) |
| **Volleyball** | Bo3/Bo5, Swap Sides, deciding-set 8-pt switch prompt, Set/Match Point banners, Confirm End Set, 1-tap scoring + non-blocking last-point tags (`Kill`, `Ace`, `Block`, `Opp Error`) & active-6 scorer chips, timeouts (`0/2`, 30s timer), subs (`0/6`), free Libero swaps, collapsible 6-Zone court rotation grid + Starting 6 editor, Penalty Shootout (Sudden Death), and sanctions (Yellow, Red +1 & Serve, Expulsion, DQ, Replay/Let) |
| **Kabaddi** | Match clock (`+5s`/`-5s`) & phases (`1H`, `HT`, `2H`, `TB`, `GR`, `FT`), live 30s Raid Timer with 5s warning pulse, toss & court swap, `7/7` On-Mat counter, Do-or-Die tracker, FIFO revival bench queue, auto Bonus & Super Tackle badges, Atomic Raid Builder (Empty, Tackled/Super Tackle, defender touch chips, Bonus, Raider Tackled Too, Technical points, auto All-Out +2 Lona), timeouts (`0/2`/half), dead-ball gated subs (`0/5`), and Green/Yellow/Red cards |
| **Kho Kho** | Innings & Turns (`T1`–`T4`), `9:00`/`7:00` toggle, toss/first chase, countdown turn clock with auto-hooter lock at `00:00` + rest timer, Active Batch of 3 tap-to-dismiss cards + Next 3 queue, dismissal methods (`Touch`, `Dive`, `Pole Dive`, `Out of Field`, `Late Entry`, `Self Out`), defender survival times, collapsible Active 9 Chasers grid (8 Sitting + 1 Attacker), chaser fouls, Yellow/Red cards, and subs |
| **Badminton** | Singles/Doubles, Bo3/1-Game KO, 21pt/15pt toggle, Swap Sides, 60s mid-game interval (at 11 pts) & 120s break timer, interactive Mini-Court diagram (Right/Even vs. Left/Odd service boxes), Game/Match Point alerts, Confirm End Game, Let/Replay, Shuttle Change counter, Yellow/Red/Black cards, and two-tap Retired/Walkover |
| **Table Tennis** | Singles/Doubles, Bo5/Bo7, Swap Ends, deciding-game 5-pt swap alert, automatic 2-pt serve alternation switching to 1-pt at Deuce, Doubles server/receiver tracker, 60s timeout (`0/1`) & break timer, Let/Replay, last-point tags (`Service Fault`, `Edge`, `Double Bounce`), Yellow / Y+R 1st (+1) / Y+R 2nd (+2) / Red cards, and Expedite System return counter (`0/13`) |
| **Carrom** | Pure deterministic reducer for piece pockets, Queen cover, fouls/penalties, and board scoring |
| **Chess** | Multi-board team fixture (`B1`–`B4+`), per-board `Live Board` vs. `Result-Only` toggle, `chess.js`-validated tap-to-move board with legal highlights & 4-piece promotion modal (`Q`/`R`/`B`/`N`), auto-detection of Check/Checkmate/Stalemate/Threefold/50-Move/Insufficient Material, Undo Move, Flip Board, manual FEN Sync/Edit, algebraic move strip, time control presets + arbiter `+2m` bonus + Flag Fall modal, `0/2` Illegal Move tracker (auto bonus & 2nd-move forfeit), Hybrid Final Result panel, Knockout tie-break + Armageddon Board spawner, and Spotlight/Multi-Board Spectator & Projector view |

- **Unified Match Center (`/matches/:id`):** 3-tab broadcast experience (`SUMMARY`, `SCORECARD`, `COMMENTARY`) with Player of the Match highlight, linked Team Squads, and a raw JSON event inspector modal.

---

### 5. Prothymos Multi-Sport Auction & 16:9 Projector (`/auction`, `/live-auction`, `/live-auction/projector`)

- **Guided 4-Step Lifecycle:** `REGISTRATION_OPEN -> FROZEN -> LIVE -> COMPLETED / PUBLISHED`, with a collapsible Sports Secretary Control Center (`CONFIG`, `FRANCHISES`, `ROUNDS`, `POOL`, `OPERATORS`).
- **Multi-Sport & Gender-Split Isolation:** Independent purses, squads, rounds, per-sport `CLUB`/`NON_CLUB` base price overrides, and `BOYS`/`GIRLS` tracks (`SEPARATE_BOYS_GIRLS`) propagated across team registrations, franchises, and published tournament teams.
- **Pre-Stage Session Launcher & Cryptographic Shuffle:** Operators launch sessions by choosing Sport & Gender Track via modal (switching tracks returns any staged player cleanly to `ELIGIBLE`) and shuffle remaining unsold players via `POST /api/auction/shuffle` using `crypto.randomInt`.
- **Server-Enforced Purse & Quota Guardrails:**
  $$\text{Max Allowed Bid} = \text{Remaining Purse} - \text{Required Reserve (Min Squad + CLUB / NON\_CLUB Quotas)}$$
  Franchises that violate purse or quota reserves are automatically locked from bidding server-side and highlighted on stage.
- **RTM, Undo & One-Click Roster Publishing:** Supports Right-to-Match eligibility, full sale undo/revert, Captain Watchlists, formula-injection-sanitized **CSV Export**, **Print Sheet**, and one-click **Publish Rosters to Current Tournament**.

```mermaid
sequenceDiagram
    actor OP as Auction Operator
    participant API as Express + PostgreSQL<br/>(FOR UPDATE + version)
    participant SSE as /api/stream (SSE)
    participant PROJ as 16:9 Auditorium Projector
    participant CAP as Captain War-Room

    OP->>API: Launch Session (Sport + Track) & Push Next Player [N]
    API->>SSE: Broadcast AUCTION_STAGE
    SSE-->>PROJ: Slide-in Player Card, Portrait & Base Price
    SSE-->>CAP: Update Active Player & Purse Guardrails

    loop Live Bidding
        OP->>API: Place Franchise Bid [1-8] or Jump [J]
        API->>API: Validate Remaining Purse & CLUB/NON_CLUB Reserve
        API->>SSE: Broadcast AUCTION_BID (Compact Delta)
        SSE-->>PROJ: Animate Bid Counter + Gold Glow on Leading Team
        SSE-->>CAP: Live Bid & Updated Max Allowed Bid
    end

    OP->>API: Trigger SOLD [S] / RTM [R] / UNSOLD [X]
    API->>API: Deduct Purse, Update Roster & Sync Tournament Team
    API->>SSE: Broadcast AUCTION_OUTCOME
    SSE-->>PROJ: Gavel-Stamp SOLD / UNSOLD Overlay
    SSE-->>CAP: Updated Squad Sheet & Remaining Purse
```

#### Operator Keyboard Shortcuts (`/live-auction`)
| Key | Action | Key | Action |
| :---: | :--- | :---: | :--- |
| `1` – `8` | Place next slab bid for Franchise 1–8 | `S` | Mark active player **SOLD** |
| `J` | Focus custom Jump Bid input | `X` | Mark active player **UNSOLD** |
| `U` / `Ctrl+Z` | Undo last bid / revert last action | `R` | Trigger **Right to Match (RTM)** |
| `N` | Pull next eligible player onto stage | `Space` | Pause / resume 16:9 projector |

---

### 6. Permanent Sports Archive & Player Profiles (`/archive`, `/players/:id`)
- **Year-to-Match Drill-Down (`/archive/:year/:tournamentId/:sportSlug`):**
  - **Top Podium:** Champions, 1st Runner-Up, 2nd Runner-Up + **Man of the Tournament (MOTT)** highlight.
  - **Middle:** Final Points Table (NRR / GD / Sets).
  - **Bottom Split View:** Matches ordered **Final down to Opening Match** on the left (clickable to full Match Center scorecards) and **Teams & Squads dropdown** on the right (clickable to Player Profiles).
- **Search, Filters & Legacy Records:** Search across year, tournament, sport, team, or player; filter by tournament type (`FLAGSHIP`, `PROTHYMOS`, `INTER_HOSTEL`, `OPEN`) and format; add pre-app historical records via `POST /api/archive/legacy` with `mediaUrl` scheme validation.
- **On This Day in IIITT Sports:** Bounded SQL historical moment served on the landing page via `/api/bootstrap`.
- **Decoupled Player Profiles (`/players/:id`):** Permanent athlete identities preserving alumni records even without login accounts, displaying verified club memberships, tournament appearances, match stats, awards, and Student QR ID.

---

## 🗄️ Database Architecture (43 PostgreSQL Tables)

Managed via Drizzle ORM (`server/db/schema.ts`) with composite indexes, row-level locks, optimistic `version` columns, and `idempotency_keys`.

```mermaid
erDiagram
    USERS ||--o| PLAYER_PROFILES : "links account to"
    USERS ||--o{ USER_ROLES : "holds scoped roles"
    USERS ||--o{ ROLE_REQUESTS : "submits"
    USERS ||--o{ NOTIFICATIONS : "receives"

    SPORTS ||--|| SPORTS_CLUBS : "has official club"
    SPORTS_CLUBS ||--o{ CLUB_MEMBERSHIPS : "inducts via trials"
    SPORTS_CLUBS ||--o{ CLUB_ACTIVITIES : "schedules"
    PLAYER_PROFILES ||--o{ CLUB_MEMBERSHIPS : "belongs to"

    TOURNAMENTS ||--o{ TOURNAMENT_SPORTS : "includes"
    SPORTS ||--o{ TOURNAMENT_SPORTS : "played in"
    TOURNAMENTS ||--o{ TEAMS : "registers"
    TEAMS ||--o{ TEAM_ROSTERS : "contains"
    PLAYER_PROFILES ||--o{ TEAM_ROSTERS : "plays for"
    TOURNAMENTS ||--o{ STANDINGS : "tracks"

    TOURNAMENTS ||--o{ MATCHES : "schedules"
    TEAMS ||--o{ MATCHES : "competes as A or B"
    MATCHES ||--o{ MATCH_EVENTS : "event-sourced log"
    MATCHES ||--o{ PLAYER_MATCH_STATS : "records stats"

    TOURNAMENTS ||--o| AUCTIONS : "hosts Prothymos"
    AUCTIONS ||--o{ AUCTION_ROUNDS : "runs"
    AUCTIONS ||--o{ AUCTION_FRANCHISES : "configures"
    AUCTIONS ||--o{ AUCTION_TEAM_REGISTRATIONS : "approves into franchises"
    AUCTIONS ||--o{ AUCTION_REGISTRATIONS : "enrolls player pool"
    AUCTION_REGISTRATIONS ||--o{ AUCTION_BIDS : "receives bids"
    AUCTION_FRANCHISES ||--o{ AUCTION_BIDS : "places bids"
    AUCTION_FRANCHISES ||--o{ CAPTAIN_WATCHLISTS : "shortlists"
    AUCTIONS ||--o{ RTM_ELIGIBILITY : "tracks RTM"
```

> **Schema-Ready Phase 3 Extensions:** The 43-table schema also provisions foundational tables for **Campus Facilities & Slot Booking**, **QR Sports Equipment Issuing**, and **Community / Pickup Games**, enabling future expansion with zero breaking schema migrations.

---

## 🗺️ Frontend Route Map

| Route | View & Access |
| :--- | :--- |
| `/` | Landing Page (Conditional $\le 5$-word urgent banner, theme-aware hero, notices, *On This Day*, 9 Sports Clubs) |
| `/login` | `@iiitt.ac.in` Google OAuth2 sign-in & dev/staging account switcher |
| `/overview` | Academic Sports Calendar, upcoming tournaments & Sports Secretary overview controls |
| `/clubs` & `/clubs/:slug` | 9-Club Directory & Dedicated Club Portals (upcoming activities, batch inductions, leadership, rosters) |
| `/tournaments/current` | Active Semester Tournament Hub (live matches, standings, captain team submissions, fixture admin) |
| `/matches` & `/matches/:id` | Live / Upcoming / Completed fixtures list & 3-tab Match Center (`SUMMARY`, `SCORECARD`, `COMMENTARY`) |
| `/scorer` | Event-sourced 9-Sport Live Scorer Console (read-only protected for unauthorized viewers) |
| `/auction` | Prothymos Multi-Sport Auction Hub (registration, 4-step control center, watchlist & Final Roster view) |
| `/live-auction` | Live Auction Stage, Keyboard-First Operator Console & Captain War-Room |
| `/live-auction/projector` | Full-bleed 16:9 dark auditorium broadcast screen (rendered outside `<Layout>`) |
| `/archive`, `/archive/:year`, `/archive/:year/:tournamentId/:sportSlug` | Permanent Multi-Year IIITT Sports Archive & Legacy Historical Record Entry |
| `/players/:id` | Account-Linked Player Profile, career history & Student QR ID |
| `/roles` | Campus Sports Governance, Scoped Role Directory & Approval Queue |

---

## 📂 Repository Structure

```text
.
├── client/
│   ├── public/
│   │   ├── manifest.webmanifest          # PWA manifest
│   │   └── images/
│   │       ├── college.webp              # Dark mode IIITT hero banner
│   │       ├── college-l.jpeg            # Light mode IIITT hero banner
│   │       └── clubs/                    # 9 sport crests (.webp + -l.webp)
│   └── src/
│       ├── App.tsx                       # Router + ErrorBoundary + Projector layout split
│       ├── index.css                     # Dark & Light theme tokens + broadcast animations
│       ├── context/AppContext.tsx        # Session, Theme, Shared SSE broker & Toasts
│       ├── hooks/useAuctionSync.ts       # Compact SSE delta sync + fallback reconnect
│       ├── lib/                          # api.ts (IST formatting), themeImages.ts
│       ├── components/                   # Layout, MatchCenterView, FinalRosterView,
│       │                                 # Sport Scorer Panels (Volleyball, Kabaddi, Kho Kho,
│       │                                 # Badminton, Table Tennis, Chess + Canvas/Spectator)
│       └── pages/                        # Home, Overview, Club, Tournament, Matches, Scorer,
│                                         # Archive, Auction, LiveAuction, PlayerProfile, Roles, Login
├── server/
│   ├── index.ts                          # Express app, static-before-auth, health & SIGTERM
│   ├── db/                               # Drizzle schema.ts (43 tables) + safe seed.ts
│   ├── lib/                              # security.ts, storage.ts, sse.ts, clubLeadership.ts
│   ├── middleware/                       # auth.ts (JWT cookies), rbac.ts
│   └── routes/                           # auth, bootstrap, clubs, tournaments, matches,
│                                         # auction, archive, players, roles
├── shared/
│   ├── validation.ts                     # Shared Zod & <= 5-word banner validators
│   └── scoring/                          # Pure 9-sport reducers, formatEvent, scorecard, standings
├── tests/                                # Automated unit & integration test suite (20/20 passing)
├── render.yaml                           # Render Web Service Blueprint
└── .env.example                          # Environment variables template
```

---

## 💻 Local Development Setup

### Prerequisites
- **Node.js 20+** and **npm**
- **PostgreSQL 15+** (local instance or free cloud [Neon](https://neon.tech) database)

### 1. Clone & Install
```bash
git clone [https://github.com/](https://github.com/)<YOUR_USERNAME>/<YOUR_REPO_NAME>.git
cd <YOUR_REPO_NAME>
npm install
```

### 2. Configure Environment Variables
```bash
cp .env.example .env
```
Edit `.env` with your local or Neon `DATABASE_URL` and a 32+ character `SESSION_SECRET`:
```dotenv
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/iiitt_sports
SESSION_SECRET=replace_with_strong_random_secret_at_least_32_chars
ENABLE_DEMO_SWITCHER=true
CORS_ORIGIN=http://localhost:3000
TRUST_PROXY=1
```

### 3. Push Schema, Seed IIITT Data & Launch
```bash
npm run db:push      # Push all 43 Drizzle tables & composite indexes
npm run db:seed      # Seed 9 clubs, personas, tournaments, matches & archive records
npm run dev          # Start Express API + Vite dev server
```
Open `http://localhost:3000` (or Vite dev port shown in terminal). With `ENABLE_DEMO_SWITCHER=true` locally, use the **Role** dropdown in the top bar to switch across Student, Captain, Club Secretary, Match Scorer, Auction Operator, Sports Secretary, and Faculty Advisor personas.

### 4. Verify Checks Before Pushing
```bash
npm run typecheck    # TypeScript strict check (tsc --noEmit)
npm test             # Run automated test suite (20/20 passing)
npm run build        # Build Vite client + esbuild server bundle
npm start            # Test production bundle locally on PORT 3000
```

---

## 🚀 Production Deployment (Neon + Render)

1. **Provision Persistent PostgreSQL on Neon:** Create a database at [neon.tech](https://neon.tech) and copy the connection string (`?sslmode=require`). Push the schema from your terminal once:
   ```bash
   DATABASE_URL="postgresql://..." npm run db:push
   ```
2. **Create a Render Web Service:** Connect your GitHub repository (or use the included `render.yaml` Blueprint):
   - **Build Command:** `npm install && npm run build`
   - **Start Command:** `npm start`
   - **Health Check Path:** `/api/health`
3. **Set Production Environment Variables on Render:**
   | Variable | Required in Prod | Description |
   | :--- | :---: | :--- |
   | `NODE_ENV` | Yes | `production` |
   | `DATABASE_URL` | Yes | Neon / Supabase PostgreSQL connection URL |
   | `SESSION_SECRET` | Yes | Strong random string (32+ chars; validated on boot) |
   | `ENABLE_DEMO_SWITCHER` | Yes | Must be `false` in production |
   | `CORS_ORIGIN` | Yes | Exact deployed origin (e.g., `https://your-app.onrender.com`, no wildcard) |
   | `TRUST_PROXY` | Yes | `1` (required behind Render reverse proxy for `Secure` cookies & IP limits) |
   | `GOOGLE_CLIENT_ID` / `SECRET` / `REDIRECT_URI` | Optional | Enables `@iiitt.ac.in` Google OAuth2 sign-in |
   | `UPLOAD_DIR` or `S3_*` | Recommended | Persistent disk path or S3/Cloudflare R2/Supabase bucket for player portraits |

---

## ✅ Audit & Verification Status

- **Build & Test Checks:** `npm run db:push`, `npm run typecheck` (`0` errors), `npm test` (`20/20` passing), and `npm run build` (`vite build` + `esbuild`) all verified green.
- **Hardening Verified:**
  - `track` (`BOYS` / `GIRLS` / `COMBINED`) propagated end-to-end across auction team registrations, franchises, and tournament teams.
  - Production reset protection (`assertSafeDatabaseReset`) blocks accidental DB wipes in production.
  - Inside-transaction `canScoreMatch` re-verification after `.for("update")` on live match event edits.
  - Unified `<UPLOADS_DIR>/players` storage path + S3-compatible support + magic-byte MIME validation.
  - Formula-injection sanitization on CSV roster exports and strict URL scheme validation on legacy archive media.

---

<div align="center">
  <sub>Built for <b>IIIT Tiruchirappalli (IIITT)</b> Sports Council &amp; Prothymos</sub>
</div>
