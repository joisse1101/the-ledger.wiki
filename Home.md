# The Ledger

The Ledger is a dashboard for your local Claude Code sessions and projects.
Use these pages to run it, to learn each screen, or to change the code.

It shows Overview, Sessions (Live and All), and Projects. It is an API-only FastAPI backend (`api/`) plus a React + Vite frontend (`web/`). Another device on the same network can read it through a gateway, behind a shared access token. Terms such as "gateway" and "access token" are explained in the [Glossary](Glossary).

> **Edit these pages in the repo (`wiki/`), not on the GitHub wiki.** The wiki is a one-way mirror
> published on every push to `main`; edits made in the browser are overwritten.

## User guide

Start here to use the dashboard. Each page gives numbered steps for one task.

- [Getting started](User-Guide-Getting-Started): install, start, open the dashboard, sign in
- [Overview](User-Guide-Navigating-The-Ledger-Overview): counts, time, cost, tokens and working hours across projects
- [Live sessions](User-Guide-Navigating-The-Ledger-Live-Sessions): see running sessions, answer a prompt, auto-approve, compact badges
- [All sessions](User-Guide-Navigating-The-Ledger-All-Sessions): search, filter, sort, open and delete past sessions
- [Projects](User-Guide-Navigating-The-Ledger-Projects): browse projects, open their charts, delete one
- [Files](User-Guide-Navigating-The-Ledger-Files): move files between the PC and another device
- [Terminals](User-Guide-Navigating-The-Ledger-Terminals): start Claude Code sessions in the browser, pair a phone
- [Settings](User-Guide-Navigating-The-Ledger-Settings): worktree grouping and widget behavior
- [Remote access](User-Guide-Navigating-The-Ledger-Remote-Access): open the dashboard from a phone or another computer
- [MCP server](User-Guide-Additional-Services-MCP-Server): let Claude Code ask the Ledger about your sessions, here or from another device
- [Desktop widget](User-Guide-Additional-Services-Widget): floating live-sessions window and break timer
- [Notifications](User-Guide-Additional-Services-Notifications): toasts and chimes when a session finishes or needs you

## Contributor pages

Read these to change the code. Requirements live in `openspec/specs/`, not here.
Docs conventions are in [Coding standards](Contributing-Coding-Standards).

### Set up

- [Setup and run](Contributing-Setup-And-Run): install, start, ports, history backup task
- [Install and release](Contributing-Install-And-Release): the release package, tagging a release, downloading a pull request build
- [Testing](Contributing-Testing): running the Python and frontend suites
- [Repository layout](Contributing-Repository-Layout): folders, gitignored state, OpenSpec, how the wiki is organized
- [Coding standards](Contributing-Coding-Standards): what "human-understandable" means here

### Backend

- [Data layer](Backend-Data-Layer): SQLite snapshot, projects, transcripts, live sessions, context
- [History store](Backend-History-Store): durable history and the backup script
- [API routes](Backend-API-Routes): the route table and server startup
- [Security](Backend-Security): access token, local vs. remote, CSRF header
- [Live sessions and prompts](Backend-Live-Sessions-And-Prompts): live snapshot, pending decisions, Remote mode
- [Stats and queries](Backend-Stats-And-Queries): aggregation and filter/sort modules
- [MCP server](Backend-MCP-Server): the `/api/mcp` endpoint, its tools, the message reader, MCP keys
- [Logging](Backend-Logging): the log record, the request ID, `log_event`, redaction

### Frontend

- [API layer](Frontend-Api-Layer): stack, sign-in token, fetch client, query hooks
- [Shell and theme](Frontend-Shell-And-Theme): app shell, viewport classes, theme tokens, local-only Settings page
- [Shared components](Frontend-Shared-Components): responsive list, ButtonSelector, ConfirmDialog, formatting
- [Overview page](Frontend-Overview-Page): charts and summary stats
- [Sessions page](Frontend-Sessions-Page): Live and All pages, dialogs, prompts
- [Projects page](Frontend-Projects-Page): project list, detail panel, delete
- [Files page](Frontend-Files-Page): file-drop page, upload, single-use download links
- [Terminals pages](Frontend-Terminals-Page): session list, terminal view, devices tab, device proofs

### Services

- [Gateway](Services-Gateway): LAN access through the Nginx container
- [Hooks](Services-Hooks): toast hooks, relay hook, scheduled-task scripts
- [Widget](Services-Widget): floating live-sessions widget, startup shortcut, process ownership

## About the docs

- [Writing the docs](Writing-The-Docs): page kinds, audience, readability rules, glossary and certainty labels
