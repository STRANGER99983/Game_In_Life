# System Requirements Specification: Game In Life

- **Project Name:** Game In Life
- **Student Name:** Daniel Reibarkh
- **Course:** Software Engineering — 12th Grade (883589)

---

## 1. User Roles & Permissions

1. **User (Regular Player):**
   - Browse venues on the map, view open tournaments, view player profiles, and view the global leaderboard.
   - Challenge opponents and schedule future offline matches by selecting a location and time slot.
   - Register for eligible open tournaments.
   - Submit match results and optional game moves upon match completion, or file a dispute/appeal if results conflict.
   - Update own profile details (subject to rate-limiting rules).

2. **Organizer:**
   - Includes all permissions of a **User**.
   - Create new tournaments with defined venue, schedule, ELO rating range, and participant capacity.
   - Remove participants from tournaments **they created**.
   - Cancel or finalize tournaments they created (entering missing match results if needed; tournaments with all matches completed finalize automatically).

3. **Admin:**
   - Includes all permissions of a **User**.
   - Ban and unban user accounts for rule violations or repeated false match submissions.
   - Change user roles (promote a `User` to `Organizer` or revoke `Organizer` status).
   - Remove participants from any tournament and cancel any tournament or invalid match.
   - Resolve disputed matches by reviewing submitted move logs/text explanations, assigning the valid outcome, or voiding the match.

4. **Banned User Restrictions:**
   - A banned user (`is_banned = true`) can log into their account and view existing games, tournaments, and profiles.
   - All creation, registration, editing, and submission actions are blocked on both the UI and server levels, displaying a clear error message stating that the action is forbidden because the account is banned.

---

## 2. Screens & User Flows

1. **Registration Screen (`/register`):** Form for creating a new account (full name, nickname, email, password). Validates input rules and creates a `User` account.
2. **Login Screen (`/login`):** Form for authenticating with email and password.
3. **Map & Matchmaking Screen (`/map`):** Interactive map of Israel displaying approved offline game venues. Users can select a venue, pick a date/time slot, and find/challenge an opponent.
4. **Leaderboard Screen (`/leaderboard`):** Read-only ranking of top players across the platform. Clicking on a player opens their profile screen.
5. **Player Profile Screen (`/profile/:id`):** Displays player statistics, ELO ratings per game type, and full match history. Admins see an additional button to ban/unban the player.
6. **Settings Screen (`/settings`):** Displays the logged-in user's account details and allows updating profile fields (limited to once every 24 hours).
7. **Open Tournaments List Screen (`/tournaments`):** Displays all tournaments currently open for registration. Clicking a tournament opens its detail page.
8. **Tournament Details Screen (`/tournaments/:id`):** Shows the organizer, participant list, exact venue address, clickable map link, and a "Join Tournament" button. Once completed, displays final tournament standings and all tournament matches. Organizers can cancel or finalize their tournament here; Admins can cancel the tournament or remove participants from this screen.
9. **Create Tournament Screen (`/tournaments/create`):** Accessible only to `Organizer` accounts. Form to configure and publish a new tournament (name, game type, venue, date/time, min/max ELO, max participants).
10. **Scheduled Games & Tournaments Screen (`/my-schedule`):** Displays all upcoming matches and tournaments the user is registered for.
11. **Game Match Screen (`/games/:id`):**
    - *When scheduled (`upcoming`):* Displays venue, date/time, game type, and the two players, along with options to cancel/forfeit or submit match completion.
    - *Upon completion:* Allows both players to submit the match winner and optional move records (e.g., PGN text).
    - *When completed/disputed:* Displays the recorded winner, moves (or a notice that moves were not saved), or dispute status with an option to submit an appeal/text explanation for Admin review.

---

## 3. Input Validation & UI Feedback

- **Validation Rules:**
  - All required fields (such as match winner when finishing a game, registration fields, tournament date/venue) must be non-empty.
  - String fields enforce maximum character limits.
  - Specific formats are validated syntactically (e.g., email addresses must contain `@` and `.`; optional game move logs like PGN are checked for valid text syntax and length, **not** chess/game rule legality).
- **UI Feedback Notifications:**
  - **Success:** When valid data is submitted, a small green toast notification appears in the corner of the screen confirming that the data was saved and the requested action succeeded.
  - **Validation / Rule Failure:** When required fields are missing or validation fails, data is not sent/saved, and a red toast notification appears explaining specifically what the user missed or violated.

---

## 4. Business Rules

1. **Database Existence Check:** A game or tournament can only be cancelled or modified if it exists in the database.
2. **Slot Uniqueness (No Double-Booking):** A game or tournament can only be created if no other game or tournament is already scheduled at the exact same venue and time slot.
3. **Unique Email Registration:** Only one account can be registered per email address. Updating an email to one already used by another account is forbidden.
4. **Banned Account Restrictions:** Banned accounts can log in and view games/tournaments, but cannot create games, register for tournaments, create tournaments, or modify profile data.
5. **Tournament Eligibility & Capacity:** A user can register for a tournament only if open spots remain (`participants < max_participants`) and the user's ELO rating falls within the tournament's allowed `[min_elo, max_elo]` range.
6. **Profile Update Cooldown:** A user can update their profile details at most once every 24 hours.
7. **Strict Role Enforcement:**
   - Regular `User` and `Admin` accounts cannot create tournaments.
   - Regular `User` and `Organizer` accounts cannot ban users or change roles.
   - Regular `User` accounts cannot remove other participants from a tournament.
   - An `Organizer` can only manage/cancel tournaments that they personally created.
8. **Dual Result Confirmation, 24-Hour Timeout & Disputes:**
   - Both participants submit the match outcome independently. Recording game moves is optional.
   - If both players submit matching results, the game is marked `completed` and ELO ratings update automatically.
   - If the second player does not submit a result within 24 hours of the first player's submission, the first player's result is automatically accepted (with the right for the second player to file an appeal).
   - If the two players submit conflicting results, the game status changes to `disputed`, ELO updates are frozen, and the case is sent to an `Admin`.
   - Evidence in disputes/appeals consists strictly of **text records** (submitted move logs such as PGN and text explanations — no file/image uploads). The Admin reviews the text records, assigns the rightful winner, and may ban users who repeatedly submit false results.

---

## 5. Error Handling & Empty States

- **Empty States:** When a list has no records (e.g., no open tournaments, no scheduled games, or no match history on a profile), the screen displays a clear informational placeholder message (e.g., *"No tournaments available at the moment"*) rather than a blank screen or error.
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

- **Included in Release:** All 11 screens described in Section 2, role-based access control (`User`, `Organizer`, `Admin`), interactive map of Israel with venue scheduling, dual-confirmation match results with 24-hour auto-confirm and Admin text-based dispute resolution, tournament creation/management, and ELO rating updates.
- **Excluded from Release:** Real-time online gameplay (board state synchronization/playing on the website), automated chess/game rule engines, file/image uploads, and any built-in AI features.

---

## 8. Numbered Requirements & Acceptance Criteria (R-01 to R-22)

| Req ID | Category | Requirement Description | Done / Verification Criteria |
| :--- | :--- | :--- | :--- |
| **R-01** | Auth | Users can register with full name, nickname, unique email, and password. | Valid registration creates an account with a hashed password and shows a green success message; duplicate email or invalid format shows a red error message. |
| **R-02** | Auth | Users can log in with valid credentials. | Correct email/password authenticates the user and grants role-appropriate access; invalid credentials show a red error without exposing system details. |
| **R-03** | Profile | Users can edit their profile data in Settings once every 24 hours. | Updating profile details succeeds and updates the timestamp; attempting a second edit within 24 hours or using an existing email is rejected with a red message. |
| **R-04** | Moderation | Banned users (`is_banned = true`) have read-only access. | A banned user can log in and view games/tournaments, but any POST/PUT/DELETE action is blocked by the server with a ban error message. |
| **R-05** | Map & Venues | Users can view approved offline game venues on an interactive map of Israel. | Map screen loads venues with coordinates and addresses; clicking a venue displays its details and availability. |
| **R-06** | Matchmaking | Users can schedule a future offline match at a selected venue and time slot. | Valid match creation saves the game as `upcoming` and notifies the opponent; missing fields trigger a red validation error. |
| **R-07** | Business Rule | System prevents double-booking of the same venue and time slot. | Attempting to schedule a game or tournament at an occupied venue and time slot is rejected by the server with a conflict error message. |
| **R-08** | Leaderboard | Users can view a read-only global leaderboard and open player profiles. | Leaderboard displays players ranked by ELO; clicking a player opens their profile with stats and match history. |
| **R-09** | Schedule | Users can view all their upcoming matches and registered tournaments. | `/my-schedule` lists all active registrations; if none exist, a clear empty-state message is displayed. |
| **R-10** | Match Results | Both players can submit match results and optional move records (e.g., PGN). | Valid submission saves the player's result; syntactic errors or missing winner selection show a red error; omitting moves saves the match without moves. |
| **R-11** | Match Results | Matching submissions complete the game and update ELO ratings. | When both players submit the same winner, status becomes `completed` and both players' ELO ratings update accordingly. |
| **R-12** | Match Results | Unanswered result submissions auto-confirm after 24 hours. | If Player 2 does not submit within 24 hours of Player 1's submission, Player 1's result is accepted and status becomes `completed`. |
| **R-13** | Disputes | Conflicting result submissions or appeals put the match into `disputed` status. | When submitted results disagree (or an appeal is filed), status becomes `disputed`, ELO updates freeze, and the game appears for Admin review. |
| **R-14** | Disputes | Admins can resolve disputed matches using text/move records and ban cheaters. | Admin can review submitted PGN/text explanations, set the final winner (triggering ELO update) or cancel the match, and ban abusive accounts. |
| **R-15** | Tournaments | Organizers can create tournaments with venue, schedule, ELO range, and capacity. | Valid submission on `/tournaments/create` creates the tournament; `User` and `Admin` roles are blocked from accessing this action. |
| **R-16** | Tournaments | Users can browse open tournaments and view full tournament details. | `/tournaments` lists open events (or shows an empty-state notice); `/tournaments/:id` displays participants, venue link, and standings once finished. |
| **R-17** | Tournaments | Eligible users can register for open tournaments. | Registration succeeds if spots are available and user ELO is within `[min_elo, max_elo]`; otherwise, the server rejects registration with a clear reason. |
| **R-18** | Tournaments | Organizers can remove participants and cancel/finalize their own tournaments. | Organizer can manage only tournaments they created; if all matches are finished, the tournament finalizes automatically. |
| **R-19** | Admin | Admins can ban/unban users, change roles, remove participants, and cancel tournaments. | Admin actions succeed on any target entity and take effect immediately; non-admin requests to these endpoints are rejected by the server. |
| **R-20** | Security | Passwords are hashed and permissions are enforced on the server. | Plain-text passwords are never stored or returned; direct API calls bypassing the UI still enforce all role and ownership restrictions. |
| **R-21** | Performance | Server executes database operations asynchronously. | Concurrent requests from multiple users execute without blocking the server thread and handle errors gracefully. |
| **R-22** | Reliability | Network failures and empty data states are handled gracefully in the UI. | Network disconnection displays a red connection error toast; empty lists display informative text instead of blank screens. |