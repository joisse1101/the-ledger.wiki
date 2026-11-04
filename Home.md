# The Ledger

The Ledger is a dashboard for your local Claude Code sessions and projects.
Use these pages to run it, to learn each screen, or to change the code.

It shows Overview, Sessions (Live and All), and Projects. It is an API-only FastAPI backend (`api/`) plus a React + Vite frontend (`web/`). Another device on the same network can read it through a gateway, behind a shared access token. Terms such as "gateway" and "access token" are explained in the [Glossary](Glossary).

> **Edit these pages in the repo (`wiki/`), not on the GitHub wiki.** The wiki is a one-way mirror
> published on every push to `main`; edits made in the browser are overwritten.

## User guide

Start here to use the dashboard. Each page gives numbered steps for one task.

- [Getting started](Guide-Getting-Started): install, start, open the dashboard, sign in
- [Overview](Guide-Overview): counts, time, cost, tokens and working hours across projects
- [Live sessions](Guide-Live-Sessions): see running sessions, answer a prompt, auto-approve, compact badges
- [All sessions](Guide-All-Sessions): search, filter, sort, open and delete past sessions
- [Projects](Guide-Projects): browse projects, open their charts, delete one
- [Files](Guide-Files): move files between the PC and another device
- [Settings](Guide-Settings): worktree grouping and widget behavior
- [Remote access](Guide-Remote-Access): open the dashboard from a phone or another computer
- [Desktop widget](Guide-Widget): floating live-sessions window and break timer
- [Notifications](Guide-Notifications): toasts and chimes when a session finishes or needs you

## Contributor pages

Read these to change the code. Requirements live in `openspec/specs/`, not here.
Docs conventions are in [Coding standards](Coding-Standards).

### Getting started

- [Setup and run](Setup-And-Run): install, start, ports, history backup task
- [Testing](Testing): running the Python and frontend suites
- [Repository layout](Repository-Layout): folders, gitignored state, OpenSpec
- [Coding standards](Coding-Standards): what "human-understandable" means here
- [Glossary](Glossary): plain-English meanings of terms used across the pages

### Backend

- [Data layer](Backend-Data-Layer): SQLite snapshot, projects, transcripts, live sessions, context
- [History store](Backend-History-Store): durable history and the backup script
- [API routes](Backend-API-Routes): the route table and server startup
- [Security](Backend-Security): access token, local vs. remote, CSRF header
- [Live sessions and prompts](Backend-Live-Sessions-And-Prompts): live snapshot, pending decisions, Remote mode
- [Overview and queries](Backend-Overview-And-Queries): aggregation and filter/sort modules

### Frontend

- [API layer](Frontend-Api-Layer): stack, sign-in token, fetch client, query hooks
- [Shell and theme](Frontend-Shell-And-Theme): app shell, viewport classes, theme tokens, local-only Settings page
- [Sessions](Frontend-Sessions): Live and All pages, dialogs, prompts
- [Overview](Frontend-Overview): charts and summary stats
- [Projects](Frontend-Projects): project list, detail panel, delete
- [Files](Frontend-Files): file-drop page, upload, single-use download links
- [Shared components](Frontend-Shared-Components): responsive list, ButtonSelector, ConfirmDialog, formatting

### Services

- [Gateway](Gateway): LAN access through the Nginx container
- [Hooks](Hooks): toast hooks, relay hook, scheduled-task scripts
- [Widget](Widget): floating live-sessions widget, startup shortcut, process ownership

### Ideas

- [Alert tiering ideas](Alert-Tiering-Ideas): parked plan for sorting alerts by urgency

<!-- jois-init:docs begin -->
## Pages

- [Alert tiering ideas](Alert-Tiering-Ideas)
- [Backend: API routes](Backend-API-Routes)
- [Backend: data layer](Backend-Data-Layer)
- [Backend: history store](Backend-History-Store)
- [Backend: live sessions and prompts](Backend-Live-Sessions-And-Prompts)
- [Backend: overview and query modules](Backend-Overview-And-Queries)
- [Backend: security](Backend-Security)
- [Coding standards](Coding-Standards)
- [Frontend: API layer](Frontend-Api-Layer)
- [Frontend: files](Frontend-Files)
- [Frontend: overview](Frontend-Overview)
- [Frontend: projects](Frontend-Projects)
- [Frontend: sessions](Frontend-Sessions)
- [Frontend: shared components](Frontend-Shared-Components)
- [Frontend: shell and theme](Frontend-Shell-And-Theme)
- [Gateway](Gateway)
- [Glossary](Glossary)
- [Guide: All sessions](Guide-All-Sessions)
- [Guide: Files](Guide-Files)
- [Guide: Getting started](Guide-Getting-Started)
- [Guide: Live sessions](Guide-Live-Sessions)
- [Guide: Notifications](Guide-Notifications)
- [Guide: Overview](Guide-Overview)
- [Guide: Projects](Guide-Projects)
- [Guide: Remote access](Guide-Remote-Access)
- [Guide: Settings](Guide-Settings)
- [Guide: Desktop widget](Guide-Widget)
- [Hooks](Hooks)
- [Repository layout](Repository-Layout)
- [Setup and run](Setup-And-Run)
- [Testing](Testing)
- [Widget](Widget)
<!-- jois-init:docs end -->
