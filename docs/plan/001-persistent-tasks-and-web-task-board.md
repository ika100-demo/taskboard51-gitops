---
plan_id: 001-persistent-tasks-and-web-task-board
spec: 001-persistent-tasks-and-web-task-board
feature: Tasks stored in PostgreSQL and a task board on the web site's start page
gitops_app: ika100-demo/taskboard51-gitops
status: draft
repos:
  - id: taskboard51-gitops
    shape: gitops-app
    summary: Postgres for the Task API, two API instances in dev, and the API address for the web site
    acs: [AC-001.1, AC-001.2, AC-001.4]
    order: before-merge
    gitops:
      - {resource: postgres}
      - {uses: postgres, component: taskboard51-api}
      - {replicas: 2, component: taskboard51-api, instance: dev}
      - {env: {API_URL: 'http://taskboard51-api'}, component: taskboard51-web}
    arguments: |
      The API reads DATABASE_URL (and PG*) from the postgres resource's connection Secret; the web site reads API_URL.
      dev is the only instance of both components today; staging/prod get the same wiring when they are added (A10).
    depends_on: []
    done: false
  - id: taskboard51-api
    shape: service-python
    summary: Store tasks durably in PostgreSQL
    acs: [AC-001.1, AC-001.2, AC-001.3, AC-001.5, AC-001.6, AC-001.7]
    criteria:
      - "Given tasks \"A\", \"B\" and \"C\" were created through `POST /tasks` in that order, when the service is restarted against the same database and a client sends `GET /tasks`, then the response is `200` with those three tasks in creation order, each with the same `id`, `title` and `due_date` its create response returned (system AC-001.1)"
      - "Given two instances of the service use the same database, when a client creates a task through `POST /tasks` on one instance and gets `201`, then `GET /tasks` on the other instance lists that task (system AC-001.2)"
      - "Given the service cannot reach its database, when a client sends `GET /tasks` or `POST /tasks`, then the response is `503` with a JSON body whose `detail` is a non-empty string, and `GET /ready` answers `503` until the database is reachable again (system AC-001.3)"
      - "Given the database was unreachable while a client sent `POST /tasks` (answered `503`), when the database is reachable again and a client sends `GET /tasks`, then that task is not listed (system AC-001.3)"
      - "Given no task is stored in the database, when a client sends `GET /tasks`, then the response is `200` with an empty JSON array `[]` (system AC-001.5) (replaces AC-001.4)"
      - "Given a running service with a reachable database, when a client sends `POST /tasks` with `{\"title\": \"Write report\", \"due_date\": \"2027-01-15\"}`, then the response is `201` and a following `GET /tasks` lists a task with that `id`, `title` \"Write report\" and `due_date` \"2027-01-15\" (system AC-001.6)"
      - "Given a running service with a reachable database, when a client sends `POST /tasks` with a `title` that is missing, empty, only whitespace or longer than 200 characters after trimming, then the response is `422` with a `detail` entry whose `loc` ends in `title`, and a following `GET /tasks` lists no new task (system AC-001.7)"
    arguments: |
      Mark the non-goal "Durable storage: tasks are lost when the service restarts, and each replica holds its own tasks"
      of spec 001 superseded by this spec. Keep the HTTP contract of spec 001 unchanged (A2); only the store changes.
      Creation order must hold across instances: order by a database-assigned sequence, not by process-local state.
      The schema is created by the service itself (idempotent at startup or a migration tool of the repo's choice).
      Tests need a real PostgreSQL (e.g. testcontainers or a devbox service); the 503 case can use an unreachable DSN.
    depends_on: []
    done: false
  - id: taskboard51-web
    shape: web-nextjs
    summary: Task board on the start page
    acs: [AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8]
    criteria:
      - "Given `GET /tasks` on the Task API returns tasks, when a person opens `/`, then the page lists every returned task in the order returned, each showing its `title` and its `due_date` as `YYYY-MM-DD`, or the text \"No due date\" when `due_date` is `null` (system AC-001.4)"
      - "Given `GET /tasks` returns `[]`, when a person opens `/`, then the page shows the text \"No tasks yet.\" and the create form with a title field and a date-picker due date field (system AC-001.5)"
      - "Given the board is open, when a person enters the title \"Write report\" and the due date 2027-01-15 and submits, then `POST /tasks` is sent with `{\"title\": \"Write report\", \"due_date\": \"2027-01-15\"}`, and on `201` the returned task appears in the list without a page reload and both fields are emptied (system AC-001.6)"
      - "Given the board is open, when a person submits a title with an empty due date, then `POST /tasks` is sent with `due_date` `null` and on `201` the task appears showing \"No due date\" (system AC-001.6)"
      - "Given the board is open, when a person submits an empty or whitespace-only title or a title longer than 200 characters after trimming, then the page shows \"Enter a title of 1 to 200 characters.\" at the title field, keeps the entered values and sends no `POST /tasks` (system AC-001.7)"
      - "Given the board is open, when `POST /tasks` answers `422` with a `detail` entry whose `loc` ends in `title`, then the page shows \"Enter a title of 1 to 200 characters.\" at the title field and keeps the entered values (system AC-001.7)"
      - "Given `GET /tasks` cannot be reached, times out or answers anything but `200` with a JSON array, when a person opens `/`, then the page shows \"Tasks could not be loaded. Try again later.\" instead of the list (system AC-001.8)"
      - "Given `POST /tasks` cannot be reached, times out or answers anything but `201` or a `422` naming `title`, when a person submits the form, then the page shows \"The task could not be saved. Try again.\" and keeps the entered values (system AC-001.8)"
    arguments: |
      The board is the start page `/` (A5), texts in English as quoted (A8), no login (A9).
      The site calls the Task API from the server only (Server Component for the list, a Server Action or route
      handler for the create), at the base URL in env API_URL (in the cluster http://taskboard51-api); never from the browser.
      Show `due_date` as the API's string; do not parse it into a Date (time-zone shifts).
    depends_on: []
    done: false
gitops_pin:
  - service: taskboard51-api
    overlay: dev
    apply_after: taskboard51-api
    note: the database-backed API goes to dev as soon as it merges; the postgres resource and DATABASE_URL are already in place (before-merge entry)
  - service: taskboard51-web
    overlay: dev
    apply_after: merge_of_all
    note: the board is pinned once the database-backed API is merged, so the dev board shows durable tasks from its first deploy
---

## taskboard51-gitops — Postgres for the Task API, two API instances in dev, and the API address for the web site

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.2, AC-001.4 · **Depends on:** []

Durability (AC-001.1) and one shared list across instances (AC-001.2) need one PostgreSQL database that the API uses (A1): the entry declares the `postgres` resource and adds it to `taskboard51-api`'s `uses`, which gives the API `DATABASE_URL` and `PG*` from the resource's connection Secret. AC-001.2 states two API instances, so the dev instance of the API runs `replicas: 2`. The board (AC-001.4) reaches the API only through `API_URL`, set on `taskboard51-web` to the in-cluster address `http://taskboard51-api`. The entry lands before the components merge, so each finds its wiring in place when its image is pinned.

## taskboard51-api — Store tasks durably in PostgreSQL

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3, AC-001.5, AC-001.6, AC-001.7 · **Depends on:** []

The in-memory `TaskStore` of spec 001 is replaced by a PostgreSQL-backed store behind the same HTTP contract. The API owns durability and ordering across restarts and instances (AC-001.1, AC-001.2), the `503` outage answer and the not-ready readiness (AC-001.3, A4), the empty list the board shows as "No tasks yet." (AC-001.5), the stored create (AC-001.6) and the title rule as the provider (AC-001.7). Its spec 001 criterion AC-001.4 ("no task was created since the service started") no longer holds with a database and is replaced; the non-goal "tasks are not stored durably" is superseded.

## taskboard51-web — Task board on the start page

**Shape:** `web-nextjs` · **Criteria:** AC-001.4, AC-001.5, AC-001.6, AC-001.7, AC-001.8 · **Depends on:** []

The site is a fresh template; it gets the board at `/`: the list, the empty state, the create form with its own title check before sending (A6) and the error states. It needs no API code change to start: the contract below is the existing API contract plus the `503`, so both repos build in parallel.

One decomposition: storage lives only in the API (A1), the web site talks only to the API, and all deployment wiring is one gitops entry. No shared library: the contract has two endpoints and three fields.

## Contract

The existing Task API contract (taskboard51-api spec 001) stays as it is (A2); this plan adds the `503` outage answer and the readiness behaviour. Both endpoints exchange `application/json`; no authentication. Base URL for the web site: env `API_URL` (`http://taskboard51-api` in the cluster; no trailing slash).

Task object: `{"id": string (UUID, server-generated, non-empty), "title": string (trimmed, 1 to 200 characters), "due_date": "YYYY-MM-DD" | null}`.

`GET /tasks`

- `200` → JSON array of task objects in creation order (oldest first), unpaged; `[]` when none is stored.
- `503` → `{"detail": string}` when the database cannot be reached.

`POST /tasks`

- Request body: `{"title": string, "due_date": "YYYY-MM-DD" | null}`. `due_date` optional (absent = `null`), a real calendar date, past dates accepted; unknown fields ignored.
- `201` → the created task object (title trimmed). The task is stored and listed by every following `GET /tasks` on any instance.
- `422` → FastAPI's native body, nothing stored: `{"detail": [{"loc": ["body", "<field>"], "msg": string, "type": string}, ...]}`, `<field>` is `title` or `due_date`.
- `503` → `{"detail": string}` when the database cannot be reached; nothing is stored.

`GET /ready` → `200 {"status": "ready"}` when the database answers, else `503`. `GET /health` stays `200` regardless of the database (liveness must not restart pods over a database outage).

The web site sends `due_date` from its date picker as `YYYY-MM-DD` or `null` and shows the returned `due_date` string unchanged.

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    code: missing
    provider: taskboard51-api
    consumers: [taskboard51-web]
  - id: title-min
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    code: value_error
    provider: taskboard51-api
    consumers: [taskboard51-web]
  - id: title-max
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    code: value_error
    provider: taskboard51-api
    consumers: [taskboard51-web]
```

The title is trimmed of leading and trailing whitespace before both length rules, on both sides: a whitespace-only title violates `title-min`. `due_date` must be `null`, absent or a real calendar date `YYYY-MM-DD`; the web site's date picker can only produce those, so it is no shared rule.

### Errors

`service-python` provider:

```yaml
errors:
  status: 422
  body: {list: detail, field: loc, rule: type, message: msg}
  unlisted: {message: "The task could not be saved. Try again."}
  shown: {taskboard51-web: fixed}
```

The web site shows its fixed text "Enter a title of 1 to 200 characters." at the title field for a `422` whose `detail` names `title` (A6, A8). Any other answer to `POST /tasks` (a `422` naming another field, `503`, any other status, a body that is not JSON, a network error or timeout) shows "The task could not be saved. Try again." and keeps the entered values. Any answer to `GET /tasks` other than `200` with a JSON array (including `503`, network errors and timeouts) shows "Tasks could not be loaded. Try again later." instead of the list. The web site logs the status and the API's `detail` through its logger; it does not put them on the page.

### Timeouts

- web → `GET /tasks`: 5 s; on timeout or connection error the board shows "Tasks could not be loaded. Try again later.". No retry.
- web → `POST /tasks`: 5 s; on timeout or connection error the form shows "The task could not be saved. Try again." and keeps the values. No automatic retry, because a create is not idempotent.
- API → PostgreSQL: connect timeout 3 s and statement timeout 3 s, so the API answers within the web site's 5 s; when either is exceeded or the connection fails, the request answers `503` with `detail`, and a create is rolled back (not stored). The API starts even when the database is down (readiness reports `503`) and recovers without a restart when it comes back.
- `/ready` checks the database with a timeout of at most 2 s.

## gitops-app PR

The entry PR (before any component merges) declares `postgres`, adds it to `taskboard51-api`'s `uses`, sets the API's dev replicas to 2 and sets `API_URL=http://taskboard51-api` on `taskboard51-web`; `devbox run render` regenerates the dev overlays and the database addon. After Argo reconciles: the CloudNativePG cluster in dev is healthy and its `-app` Secret exists; two API pods run (the current in-memory image ignores `DATABASE_URL`, harmless until the new image lands).

Pins: `taskboard51-api` in dev right after its PR merges; `taskboard51-web` in dev after all merge. After each reconciles, verify with `/instance:verify dev`: `GET /ready` on the API answers `200`; tasks created through `POST /tasks` survive a `kubectl rollout restart` of the API and are listed by both pods; the start page of `taskboard51-web.taskboard51-dev.localhost` shows the board and creates a task. Tasks held in memory by the old API are not carried over (A3).
