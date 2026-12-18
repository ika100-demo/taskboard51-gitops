---
spec_id: 001-persistent-tasks-and-web-task-board
title: Persistent tasks and web task board
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks and web task board

## Problem

The Task API keeps tasks in memory: every restart or redeploy of the API loses all tasks, and with more than one API instance each instance holds and lists its own tasks. The web site is a fresh template with no task pages, so people can only reach tasks by calling the API directly. Durable storage and a task board in the browser make the taskboard usable by people, not only by API clients.

## Stories

As a taskboard user, I want the tasks I recorded to still be there after the API restarts or is redeployed, so that I can rely on the board as a record of work.
**Repos:** taskboard51-api, taskboard51-gitops

As a taskboard user, I want to see all tasks on a page in the web site, so that I can see what has been recorded without calling the API.
**Repos:** taskboard51-web, taskboard51-api, taskboard51-gitops

As a taskboard user, I want to create a task with a title and an optional due date from that page, so that I can record work in the browser.
**Repos:** taskboard51-web, taskboard51-api

## Acceptance criteria

- **AC-001.1** Given tasks "A", "B" and "C" were created through `POST /tasks` in that order, when every instance of the Task API is restarted or redeployed and a client then sends `GET /tasks`, then the response is `200` with those three tasks in creation order, each with the same `id`, `title` and `due_date` its create response returned.
- **AC-001.2** Given the Task API runs with 2 instances, when a client creates a task through `POST /tasks` and the create answered `201`, then every following `GET /tasks`, whichever instance answers it, lists that task.
- **AC-001.3** Given the Task API cannot reach its database, when a client sends `GET /tasks` or `POST /tasks`, then the response is `503` with a JSON body holding `detail`, and a create sent during the outage does not appear in `GET /tasks` after the database is reachable again.
- **AC-001.4** Given tasks exist, when a person opens the web site's task board, then the page lists every task the Task API returns, in creation order, each showing its title and its due date as `YYYY-MM-DD` or the text "No due date" when it has none.
- **AC-001.5** Given no task exists, when a person opens the task board, then the page shows the text "No tasks yet." and the create form.
- **AC-001.6** Given the task board is open, when a person enters the title "Write report" and the due date 2027-01-15 and submits the form, then the task appears in the board's list without a manual page reload, the form is emptied, and `GET /tasks` on the Task API lists a task with `title` "Write report" and `due_date` "2027-01-15".
- **AC-001.7** Given the task board is open, when a person submits the form with an empty or whitespace-only title, or a title longer than 200 characters, then the page shows the message "Enter a title of 1 to 200 characters." at the title field, keeps the entered values, and no new task is created.
- **AC-001.8** Given the Task API is unreachable or answers an error, when a person opens the task board, then the page shows "Tasks could not be loaded. Try again later." instead of the list; and when a person submits the create form in that state, then the page shows "The task could not be saved. Try again." and keeps the entered values.

## Non-goals

- Changing, completing or deleting tasks, in the API or in the web site.
- Filtering, sorting options and paging of the list.
- Authentication, users or per-user task lists: as decided for the Task API (its spec 001), every caller that reaches the system may list and create all tasks.
- Carrying over tasks held in memory by the running API at the switch to the database.
- Live updates of the board when another person creates a task (a page reload shows them).
- Database backups and restore.

## Assumptions

- **A1** Tasks are kept in one PostgreSQL database declared as a resource of the system and used by the Task API only; the web site reads and writes tasks only through the Task API (other option: the web site reads the database directly; affects AC-001.1–AC-001.8).
- **A2** The Task API contract stays as it is (`POST /tasks`, `GET /tasks`, fields `id`, `title`, `due_date`, title trimmed and 1 to 200 characters, `422` on invalid input); only its storage changes (other option: a versioned or extended contract; affects AC-001.1, AC-001.2, AC-001.6, AC-001.7).
- **A3** Tasks held in memory by the running API when the database version is deployed are not carried over; they are lost as on any restart today (other option: a one-time export and import; affects AC-001.1).
- **A4** A database outage answers `503` with a `detail` field, and the API's readiness check reports not ready while the database is unreachable (other option: `500`; affects AC-001.3).
- **A5** The task board is the web site's start page `/` (other option: a separate `/tasks` page with a link from the start page; affects AC-001.4–AC-001.8).
- **A6** The web form checks the title with the same rule as the API (trimmed, 1 to 200 characters) before sending, and shows the API's `422` with the same message if it gets through (other option: rely on the API's check alone; affects AC-001.7).
- **A7** Due dates are entered with a date picker, shown as `YYYY-MM-DD`, may lie in the past, and may be left empty (other option: localised date format; affects AC-001.4, AC-001.6).
- **A8** The texts of the board are in English and fixed as quoted in the criteria (other option: other wording or language; affects AC-001.5, AC-001.7, AC-001.8).
- **A9** No access control on the board, following the access answer recorded in the Task API's spec 001 (every caller may create and list) (other option: a login before the board; affects AC-001.4–AC-001.6).
- **A10** The feature runs in every environment the components run in; no environment is excluded (other option: dev only; affects all criteria).

## Open questions

None.

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-18 created
- 2026-12-18 priority P1 proposed: P1: normal bug or feature
- 2026-12-18 approved
- 2026-12-18 building
- 2026-12-18 done
