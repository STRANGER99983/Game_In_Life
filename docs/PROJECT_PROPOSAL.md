# Project Proposal: Game In Life

- **Project Name:** Game In Life
- **Student Name:** Daniel Reibarkh
- **Course:** Software Engineering — 12th Grade (883589)

---

## 1. Project Overview & Idea
I want to build a web platform where people in Israel can organize and reserve offline board and strategy games (such as chess, Connect Four, etc.) in public places like parks. Users will be able to schedule a game against a friend, find new opponents, and (in Stage 2) register for local tournaments.

For the first version (**MVP — Stage 1**), the core features will be:
- Creating and managing user accounts.
- Registering and scheduling offline games (preventing double-bookings for the same location and time).
- A working ELO rating system that updates based on match results.

---

## 2. The Problem & Target Audience
- **Users (Hypothesis to be verified):** Finding a suitable time and place to play an offline game against a friend takes a lot of coordination, as both players may have conflicting schedules. To find a new opponent, a player currently has to search through scattered social media groups without any guarantee of finding someone suitable. Additionally, because there is no shared schedule for public venues, two pairs of players can accidentally plan a match at the same place and time, causing conflicts.
- **Organizers *(Stage 2 / Post-MVP — Hypothesis to be verified)*:** Organizing a local tournament requires manually finding and reserving a venue and inviting players across different channels.
- **Admins (Hypothesis to be verified):** Without centralized moderation tools, it is difficult to track rule violations, cancel problematic matches, and manage abusive users efficiently.

---

## 3. Main Users (Roles)
- **User (Regular Player — MVP):** Wants to quickly find a suitable opponent and choose an available place and time for an offline game, track their ELO rating, and view completed games.
- **Organizer *(Stage 2 / Post-MVP)*:** Wants to easily create and manage tournaments without spending excessive time searching for venues and manually announcing events to players.
- **Admin (MVP):** Wants to maintain order on the platform conveniently and efficiently (can block violating user accounts, cancel invalid games, and manage user roles; tournament/dispute moderation in Stage 2).

---

## 4. Core Actions (Main Use Cases)
- **Schedule / Play an offline game (User — MVP):** Choose a location and time slot to play with a friend or find an opponent; the system confirms the reservation if the slot is free or rejects it if a game is already scheduled there.
- **View completed games (User — MVP):** Browse and review past games played between users, including match outcomes and optional recorded move logs.
- **Moderate platform activity (Admin — MVP):** Block abusive accounts and cancel invalid games to keep the platform safe and orderly.

---

## 5. Data & Database Structure (4 Core Tables + 1 Junction Table)
The system will use a relational database consisting of 4 core data tables and 1 junction table:

1. **Users (MVP):** Stores `user_id` (PK), full name, email, password hash, nickname, role/status (`User`, `Admin`, and `Organizer` in Stage 2), ELO ratings per game type, `is_banned` flag, and `last_profile_update` timestamp.
2. **Locations (MVP):** Stores `location_id` (PK), venue name, exact street address, map coordinates (latitude/longitude), user ratings/comments, and popularity count (total games played at the venue).
3. **Games (MVP + Stage 2 extensions):** Stores `game_id` (PK), references to the two players (`player1_id`, `player2_id` — FKs to `Users`), their ELO ratings at the time of the match, `location_id` (FK to `Locations`), scheduled date/time, game status (`upcoming`, `completed`, `cancelled`, plus `disputed` in Stage 2), `player1_submitted_result`, `player2_submitted_result`, game data (optional recorded moves, winner), and Stage 2 fields (`dispute_reason`, `submitted_at`, and optional `tournament_id` FK).
4. **Tournaments *(Stage 2 / Post-MVP)*:** Stores `tournament_id` (PK), `organizer_id` (FK to `Users`), `location_id` (FK to `Locations`), date/time, `min_elo`, `max_elo`, `max_participants`, `winner_id` (FK to `Users`), and final standings/points.
5. **Tournament_Participants *(Junction Table — Stage 2 / Post-MVP)*:** Resolves the many-to-many relationship between `Users` and `Tournaments`, storing `tournament_id` (FK), `user_id` (FK), registration status, and individual tournament score.

---

## 6. Selected Extensions
Following the course guidelines (2 extensions from Group A + 2 extensions from Group B):

- **Group A (Core Extensions):**
  1. **Asynchronous database operations on the server:** Handling database queries asynchronously in the background without blocking server threads, including proper result handling and error recovery.
  2. **Maps and geolocation integration:** Displaying offline game venues on an interactive map and allowing users to view and select locations geographically.

- **Group B (Supplementary Extensions):**
  1. **Saving and loading data in JSON files:** Exporting and importing system data (e.g., match records or venue lists) in JSON format in addition to the relational database.
  2. **SQL Injection protection with tests:** Using parameterized queries for all database operations, supported by documentation and automated tests verifying that malicious SQL inputs are safely blocked.

---

## 7. Technical Challenges & Feasibility Check
- **Main Challenges:** Implementing asynchronous database operations on the server and integrating maps/geolocation features. Both are unfamiliar technologies and serve as core pillars of the platform.
- **Feasibility Check:** Before full-scale implementation, I will build small standalone prototypes and run targeted integration tests to verify that concurrent/asynchronous database requests prevent double-booking conflicts and that map coordinates render and filter accurately.

---

## 8. Out of Scope & Phased Delivery (Project Boundaries)
To keep Stage 1 (MVP) realistic and focused on core offline game coordination:
- **Deferred to Stage 2 (Post-MVP):** Local tournaments, the `Organizer` role, the 24-hour automatic result confirmation timeout, and cheating/result dispute resolution workflows.
- **Excluded from the system:**
  - **No real-time online gameplay:** The platform coordinates offline meetings and logs match results; it does not host live interactive board games. If neither player records the moves after a match, the system will simply mark the moves as not saved rather than attempting to reconstruct them.
  - **No built-in AI features:** AI move analysis, automated cheat detection, and AI matchmaking assistants will not be included.