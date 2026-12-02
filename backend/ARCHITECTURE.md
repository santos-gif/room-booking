# Backend map

FastAPI app. Everything lives in `app/`. Plain functions in named files, no classes to learn.

## The tree

```
app/
  main.py          builds the FastAPI app, CORS, CSRF check, database-error handler
  config.py        settings read from .env, plus startup checks
  database.py      Supabase client factory (create_supabase_client) and the FastAPI dependencies
  cookies.py       EVERY cookie name, and the functions that set or clear them
  models/          pydantic shapes of database rows
  google_api/      the only code that talks to Google
    oauth.py         scopes, create_flow (login URL / code exchange), verify_google_identity
    credentials.py   the project's service-account credentials (GOOGLE_SERVICE_ACCOUNT_JSON), cached
    calendar_api.py  room_calendar_id, calendar service builder, create event
    calendar_single_event.py  update / delete / get one event
    exceptions.py    Google* errors (HTTP status + message)
    types.py         GoogleIdentity
  queries/         the Supabase table/RPC calls for appointments
    appointments.py  list, get, insert, state updates, availability, reconciliation RPCs
    staff.py         room closures, the staff functions, booking notices
  api/v1/
    api_router.py    mounts the routers below
    auth/            router.py, helper.py (current user, renew tokens, onboarding), revoke.py (end a
                     session on Supabase's side at logout), types, exceptions
    google_auth/     router.py (routes only), login.py (start login), then the finish-login steps:
      callback.py          the order of steps; every refusal becomes a redirect with a fixed code
      callback_identity.py who may sign in (domain, verified email, Workspace claim), SignInRefused
      callback_profile.py  Supabase session and profile
    appointment/     router.py, types.py, exceptions.py, plus:
      slots.py         slot rules (hours, lead, 90-day window), availability, response shapes
      booking_date.py  the availability `date` parameter, checked where input enters
      calendar_event.py   title and body of a booking's Google event
      booking.py       list a student's bookings; create one (reserve, event, confirm)
      booking_event.py create the Google event, or roll the reservation back
      rollback.py      discard or mark failed a pending booking
      cancel.py        cancel a booking (its event, then the row, deleted straight away)
      reschedule.py    move a booking (create new, cancel old)
      reconcile.py     cron job: fix bookings that disagree with Google Calendar
      reconcile_sync.py          one booking vs its calendar event
      reconcile_replacements.py  cancel the old booking after a confirmed reschedule
      verify.py        GET /?verify=true: drop bookings whose Google event was deleted, fix old titles
    staff/           router.py (every route needs role staff), access.py (require_staff, DB errors to 4xx), types.py,
                     closures.py (close a room for dates, preview, remove), override.py (take one slot),
                     events.py (delete the Google events of staff-cancelled bookings, mark them synced)
                     Roles: `users.role` (student|staff) is set only by an administrator with SQL; jurusan carries no authority.
                     Staff are exempt from the 3-booking limit and the 5-minute/90-day window (database and backend).
                     The booking page still never offers or accepts an hour that has ended (it would never show in My
                     bookings); past dates are recorded on the Staff page (override). For staff, availability reports
                     `bookings_remaining: null`, so the page shows no counter.
```

## The one-way import rule

```
routers -> service files -> google_api / queries -> config, models, database
```

`cookies.py` imports only `config`. A file may import things to its right, never to its
left. If you need something from the left, pass it in as an argument instead.
Tests patch a name where it is *used* (e.g. `booking.create_calendar_event`).

## I want to change... -> look in...

| I want to change...                         | look in...                                             |
|---------------------------------------------|--------------------------------------------------------|
| how login works                             | `api/v1/google_auth/login.py` and `callback.py`        |
| the raw Google calls (login, id token)      | `google_api/oauth.py`                                  |
| which emails may sign in                    | `api/v1/google_auth/callback_identity.py`              |
| a cookie name, lifetime or flags            | `cookies.py`                                           |
| how Google calendar events are created      | `google_api/calendar_api.py`                           |
| which calendar a room uses                  | `google_api/calendar_api.py` (`room_calendar_id`)      |
| which Google identity writes the events     | `google_api/credentials.py` (service account)          |
| booking hours, weekdays, max 3, 5-min lead  | `api/v1/appointment/slots.py`                          |
| what happens when a booking fails midway    | `appointment/booking_event.py`, `rollback.py`          |
| what a booking looks like in Google Calendar| `appointment/calendar_event.py`                        |
| what logout really revokes                  | `api/v1/auth/revoke.py`                                |
| cancelling or rescheduling                  | `cancel.py`, `reschedule.py` in `appointment/`         |
| the nightly repair job                      | `appointment/reconcile*.py`                            |
| deleted-in-Google bookings on My bookings   | `appointment/verify.py`                                |
| any Supabase query on appointments          | `queries/appointments.py`                              |
| an HTTP route path or its inputs            | the `router.py` of that feature                        |
| the CSRF check                              | `main.py`                                              |

## Words used here

Short on purpose: one line per word, taken from the code. Code and database say `appointment`; the app says "booking".

- **Booking / appointment**: one student's reservation of one numbered room for one time slot.
- **Status**: `pending` (reserved, Google event not made yet), `confirmed`, `cancelled`.
- **Sync status**: does the booking agree with its Google event: `pending`, `synced`, `failed`, `legacy`.
- **Lead / window / limit**: the earliest start (5 minutes ahead), the furthest start (90 days) and the cap of 3 bookings per student.
- **Rollback**: throw away or mark `failed` a pending booking when its Google event could not be made.
- **Reschedule**: create the new booking, then cancel the old one (`replaces_appointment_id` links them).
- **Reconcile**: the daily cron repair of bookings that disagree with Google Calendar. **Verify**: the same check, run on one student's upcoming bookings when they open My bookings.
- **Closure**: staff closing a room for dates. **Override**: staff taking one slot even if a student holds it.
- **Role**: `student` or `staff`, set only by an administrator in SQL. **Service account**: the one Google identity that writes every event.

## Known leftovers (on purpose, for later)

- Some Supabase queries still live outside `queries/` (users table in `auth/helper.py` and
  `callback_profile.py`).
- Reconcile has only `booker_id`, no name or NIM, and there is no migration for it. A recreated
  event is titled `Discussion Room {n}`; updating an existing event keeps its current title.
- The 5-minute lead rule and the 90-day window are mirrored by the database trigger
  `appointments_booking_window`; keep `slots.py` (`LEAD`, `MAX_ADVANCE`) and the trigger in step.
- Every Calendar call uses one service account (`GOOGLE_SERVICE_ACCOUNT_JSON`); students never hold
  Calendar access. Both room calendars must be shared with it ("Make changes to events"). Rows of
  the old per-student refresh tokens still sit unread in the database until they are dropped.
- The catch-all 500 handler in `main.py` is served outside `CORSMiddleware`, so a browser may
  not see CORS headers on that response.
- `GET /api/v1/appointments/?verify=true` checks up to 10 upcoming *confirmed* bookings of the
  caller against Google (8 s budget). A 404/410 or `cancelled` event moves the row to cancelled
  through `update_own_appointment_state`, but a 404/410 only counts as "gone" if
  `calendar_is_reachable` (calendars.get) confirms the room calendar is still readable by that
  user; an unreachable calendar (403/404/410) keeps the row and logs a warning. A wrong title is
  healed; any other failure keeps the row. Each user is verified at most once per 30 s
  (in-memory, per instance, so it limits bursts, not globally); inside that window the plain list
  is returned with no Google call. The cron secret check lives in `reconcile.py`
  (`require_cron_secret`, compares bytes so a non-ASCII header is a 401).
  Limitation: nothing is pushed. Other students only see a slot freed by a Calendar-side delete
  after the owner opens My bookings (verify) or the daily cron runs. Google Calendar push
  notifications (events.watch) would fix that and were not built.
- Unmapped insert errors still become the generic 500 storage error (only 23P01, 23505, P0001 and,
  for reschedules, 23514/23503 are mapped).
