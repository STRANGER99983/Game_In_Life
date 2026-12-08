# System Requirements Specification: Game In Life

- **Project Name:** Game In Life
- **Student Name:** Daniel Reibarkh
- **Course:** Software Engineering — 12th Grade (883589)

---

## 1. User Roles & Permissions

1. **User (Regular Player — MVP):**
   - Browse venues on the map, view player profiles, view completed games, and view the global leaderboard.
   - Challenge opponents and schedule future offline matches by selecting a location and time slot.
   - Submit match results and optional game move logs upon match completion.
   - Update own profile details (subject to rate-limiting rules).
   - *(Stage 2 / Post-MVP)* Register for eligible open tournaments and file a dispute/appeal if submitted match results conflict.

2. **Organizer *(Stage 2 / Post-MVP)*:**
   - Includes all permissions of a **User**.
   - Create new tournaments with defined venue, schedule, ELO rating range, and participant capacity.
   - Remove participants from tournaments **they created**.
   - Cancel or finalize tournaments they created (entering missing match results if needed; tournaments with all matches completed finalize automatically).

3. **Admin (MVP + Stage 2 extensions):**
   - Includes all permissions of a **User**.
   - *(MVP)* Ban and unban user accounts for rule violations.
   - *(MVP)* Change user roles (promote a `User` to `Organizer` or revoke `Organizer` status).
   - *(MVP)* Cancel invalid matches.
   - *(Stage 2 / Post-MVP)* Remove participants from any tournament, cancel any tournament, and resolve disputed matches/cheating claims by reviewing submitted move logs and text explanations.

4. **Banned User Restrictions (MVP):**
   - A banned user (`is_banned = true`) can log into their account and view existing games and profiles (plus tournaments in Stage 2).
   - All creation, registration, editing, and submission actions are blocked on both the UI and server levels, displaying a clear error message stating that the action is forbidden because the account is banned.

---

## 2. Screens & User Flows

1. **Registration Screen (`/register`) — MVP:** Form for creating a new account (full name, nickname, email, password). Validates input rules and creates a `User` account.
2. **Login Screen (`/login`) — MVP:** Form for authenticating with email and password.
3. **Map & Matchmaking Screen (`/map`) — MVP:** Interactive map of Israel displaying approved offline game venues. Users can select a venue, pick a date/time slot, and find/challenge an opponent.
4. **Leaderboard Screen (`/leaderboard`) — MVP:** Read-only ranking of top players across the platform. Clicking on a player opens their profile screen.
5. **Player Profile Screen (`/profile/:id`) — MVP:** Displays player statistics, ELO ratings per game type, and full match history. Admins see an additional button to ban/unban the player.
6. **Settings Screen (`/settings`) — MVP:** Displays the logged-in user's account details and allows updating profile fields (limited to once every 24 hours).
7. **Open Tournaments List Screen (`/tournaments`) — *(Stage 2 / Post-MVP)*:** Displays all tournaments currently open for registration. Clicking a tournament opens its detail page.
8. **Tournament Details Screen (`/tournaments/:id`) — *(Stage 2 / Post-MVP)*:** Shows the organizer, participant list, exact venue address, clickable map link, and a "Join Tournament" button. Once completed, displays final tournament standings and all tournament matches. Organizers can cancel or finalize their tournament here; Admins can cancel the tournament or remove participants from this screen.
9. **Create Tournament Screen (`/tournaments/create`) — *(Stage 2 / Post-MVP)*:** Accessible only to `Organizer` accounts. Form to configure and publish a new tournament (name, game type, venue, date/time, min/max ELO, max participants).
10. **Scheduled Games & Tournaments Screen (`/my-schedule`) — MVP (tournaments in Stage 2):** Displays all upcoming matches the user is scheduled to play (and registered tournaments in Stage 2).
11. **Game Match Screen (`/games/:id`) — MVP (disputes in Stage 2):**
    - *When scheduled (`upcoming` — MVP):* Displays venue, date/time, game type, and the two players, along with options to cancel/forfeit or submit match completion.
    - *Upon completion (MVP):* Allows submitting the match winner and optional move records (generic text notation for any supported game, such as chess PGN or move coordinates).
    - *When completed (MVP):* Displays the recorded winner and moves (or a notice that moves were not saved).
    - *Dispute/Appeal flow (Stage 2 / Post-MVP):* Displays dispute status with an option to submit an appeal/text explanation for Admin review.

---

## 3. Input Validation & UI Feedback

- **Validation Rules:**
  - All required fields (such as match winner when finishing a game, registration fields, match date/venue) must be non-empty.
  - String fields enforce maximum character limits.
  - Specific formats are validated syntactically (e.g., email addresses must contain `@` and `.`; optional game move logs for any supported game—such as chess PGN or standard move notation—are checked for valid text syntax and length, **not** game-specific rule legality).
- **UI Feedback Notifications:**
  - **Success:** When valid data is submitted, a small green toast notification appears in the corner of the screen confirming that the data was saved and the requested action succeeded.
  - **Validation / Rule Failure:** When required fields are missing or validation fails, data is not sent/saved, and a red toast notification appears explaining specifically what the user missed or violated.

---

## 4. Business Rules

1. **Database Existence Check (MVP):** A game (or tournament in Stage 2) can only be cancelled or modified if it exists in the database.
2. **Slot Uniqueness / No Double-Booking (MVP):** A game (or tournament in Stage 2) can only be created if no other game or tournament is already scheduled at the exact same venue and time slot.
3. **Unique Email Registration (MVP):** Only one account can be registered per email address. Updating an email to one already used by another account is forbidden.
4. **Banned Account Restrictions (MVP):** Banned accounts can log in and view games (and tournaments in Stage 2), but cannot create games, modify profile data, or participate in Stage 2 tournaments.
5. **Profile Update Cooldown (MVP):** A user can update their profile details at most once every 24 hours.
6. **Strict Role Enforcement (MVP + Stage 2):**
   - Regular `User` and `Organizer` accounts cannot ban users or change roles (MVP).
   - Regular `User` and `Admin` accounts cannot create tournaments *(Stage 2)*.
   - Regular `User` accounts cannot remove other participants from a tournament *(Stage 2)*.
   - An `Organizer` can only manage/cancel tournaments that they personally created *(Stage 2)*.
7. **Match Result Submission & ELO Update (MVP):**
   - Recording game moves is optional.
   - In MVP, when a match result is submitted/confirmed, the game is marked `completed` and both players' ELO ratings update automatically based on the outcome.
8. **Tournament Eligibility & Capacity *(Stage 2 / Post-MVP)*:** A user can register for a tournament only if open spots remain (`participants < max_participants`) and the user's ELO rating falls within the tournament's allowed `[min_elo, max_elo]` range.
9. **Dual Result Confirmation, 24-Hour Timeout & Cheating Disputes *(Stage 2 / Post-MVP)*:**
   - Both participants submit the match outcome independently. If they match, the game completes and ELO updates.
   - If the second player does not submit a result within 24 hours of the first player's submission, the first player's result is automatically accepted (with the right for the second player to file an appeal).
   - If the two players submit conflicting results or file a cheating claim, the game status changes to `disputed`, ELO updates are frozen, and the case is sent to an `Admin`.
   - Evidence in disputes/appeals consists strictly of **text records** (submitted move logs and text explanations — no file/image uploads). The Admin reviews the text records, assigns the rightful winner, and may ban users who repeatedly submit false results.

---

## 5. Error Handling & Empty States

- **Empty States:** When a list has no records (e.g., no scheduled games, no match history on a profile, or no open tournaments in Stage 2), the screen displays a clear informational placeholder message (e.g., *"No scheduled games at the moment"*) rather than a blank screen or error.
- **Network & Server Errors:**
  - If the server is unreachable or a network interruption occurs, the client displays a red error banner stating that the server is not responding or a connection error occurred.
  - When the server rejects an invalid or unauthorized request, it returns a concise, human-readable error message explaining the reason (e.g., invalid field or missing permissions) without exposing passwords, stack traces, or internal database structure.

---

## 6. Non-Functional Requirements

- **Security:** User passwords are stored exclusively as cryptographic hashes (never in plain text). All role permissions and business rules are enforced on the server side upon every API request.
- **Performance:** The backend processes database queries asynchronously so multiple users can interact with the platform concurrently without blocking server operations.
- **Compatibility:** The web interface renders and functions properly across modern desktop browsers (Chrome, Firefox, Edge) at standard resolutions (1280×720 and above).

---

## 7. Release Scope

- **Stage 1 — Included in MVP:** User registration/login, profile settings with 24-hour cooldown, interactive map of Israel with conflict-free offline match booking, game match screen with result submission and optional move logs, automatic ELO rating updates, global read-only leaderboard, player profiles with match history, and basic Admin moderation (banning accounts, changing roles, cancelling invalid matches).
- **Stage 2 — Post-MVP (Planned Extension):** Local tournaments (`/tournaments`, `/tournaments/:id`, `/tournaments/create`), the `Organizer` role, dual-confirmation 24-hour auto-confirm timeout, and cheating/result dispute workflows.
- **Excluded from System:** Real-time online gameplay (board state synchronization/playing on the website), game-specific rule engines, file/image uploads, and any built-in AI features.

---

## 8. Numbered Requirements & Acceptance Criteria (R-01 to R-22)

| Req ID | Stage | Category | Requirement Description | Done / Verification Criteria |
| :--- | :--- | :--- | :--- | :--- |
| **R-01** | MVP | Auth | Users can register with full name, nickname, unique email, and password. | Valid registration creates an account with a hashed password and shows a green success message; duplicate email or invalid format shows a red error message. |
| **R-02** | MVP | Auth | Users can log in with valid credentials. | Correct email/password authenticates the user and grants role-appropriate access; invalid credentials show a red error without exposing system details. |
| **R-03** | MVP | Profile | Users can edit their profile data in Settings once every 24 hours. | Updating profile details succeeds and updates the timestamp; attempting a second edit within 24 hours or using an existing email is rejected with a red message. |
| **R-04** | MVP | Moderation | Banned users (`is_banned = true`) have read-only access. | A banned user can log in and view games, but any POST/PUT/DELETE action is blocked by the server with a ban error message. |
| **R-05** | MVP | Map & Venues | Users can view approved offline game venues on an interactive map of Israel. | Map screen loads venues with coordinates and addresses; clicking a venue displays its details and availability. |
| **R-06** | MVP | Matchmaking | Users can schedule a future offline match at a selected venue and time slot. | Valid match creation saves the game as `upcoming` and notifies the opponent; missing fields trigger a red validation error. |
| **R-07** | MVP | Business Rule | System prevents double-booking of the same venue and time slot. | Attempting to schedule a game at an occupied venue and time slot is rejected by the server with a conflict error message. |
| **R-08** | MVP | Leaderboard | Users can view a read-only global leaderboard and open player profiles. | Leaderboard displays players ranked by ELO; clicking a player opens their profile with stats and completed match history. |
| **R-09** | MVP | Schedule | Users can view all their upcoming matches (and registered tournaments in Stage 2). | `/my-schedule` lists all active registrations; if none exist, a clear empty-state message is displayed. |
| **R-10** | MVP | Match Results | Players can submit match results and optional move records for any supported game. | Valid submission saves the result; syntactic errors or missing winner selection show a red error; omitting moves saves the match without moves. |
| **R-11** | MVP | Match Results | Confirmed match results complete the game and update ELO ratings. | When a match result is finalized, status becomes `completed` and both players' ELO ratings update accordingly. |
| **R-12** | Stage 2 | Match Results | Unanswered result submissions auto-confirm after 24 hours. | If Player 2 does not submit within 24 hours of Player 1's submission, Player 1's result is accepted and status becomes `completed`. |
| **R-13** | Stage 2 | Disputes | Conflicting result submissions or cheating claims put the match into `disputed` status. | When submitted results disagree (or a dispute/appeal is filed), status becomes `disputed`, ELO updates freeze, and the game appears for Admin review. |
| **R-14** | Stage 2 | Disputes | Admins can resolve disputed matches using text/move records and ban cheaters. | Admin can review submitted move logs/text explanations, set the final winner (triggering ELO update) or cancel the match, and ban abusive accounts. |
| **R-15** | Stage 2 | Tournaments | Organizers can create tournaments with venue, schedule, ELO range, and capacity. | Valid submission on `/tournaments/create` creates the tournament; `User` and `Admin` roles are blocked from accessing this action. |
| **R-16** | Stage 2 | Tournaments | Users can browse open tournaments and view full tournament details. | `/tournaments` lists open events (or shows an empty-state notice); `/tournaments/:id` displays participants, venue link, and standings once finished. |
| **R-17** | Stage 2 | Tournaments | Eligible users can register for open tournaments. | Registration succeeds if spots are available and user ELO is within `[min_elo, max_elo]`; otherwise, the server rejects registration with a clear reason. |
| **R-18** | Stage 2 | Tournaments | Organizers can remove participants and cancel/finalize their own tournaments. | Organizer can manage only tournaments they created; if all matches are finished, the tournament finalizes automatically. |
| **R-19** | MVP | Admin | Admins can ban/unban users, change roles, and cancel invalid matches (plus tournaments in Stage 2). | Admin actions succeed on target entities and take effect immediately; non-admin requests to these endpoints are rejected by the server. |
| **R-20** | MVP | Security | Passwords are hashed and permissions are enforced on the server. | Plain-text passwords are never stored or returned; direct API calls bypassing the UI still enforce all role and ownership restrictions. |
| **R-21** | MVP | Performance | Server executes database operations asynchronously. | Concurrent requests from multiple users execute without blocking the server thread and handle errors gracefully. |
| **R-22** | MVP | Reliability | Network failures and empty data states are handled gracefully in the UI. | Network disconnection displays a red connection error toast; empty lists display informative text instead of blank screens. |