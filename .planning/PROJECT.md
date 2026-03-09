# Bug Reporter

## What This Is

An internal developer tool for Firehawk Analytics — an embeddable bug reporting widget that can be added to any Firehawk application via a script tag or npm package. Users click a floating button, walk through a guided form flow (describe bug, capture screenshot/recording, describe expected behavior), and submit a report that lands in Supabase and triggers a Slack notification. Built as a monorepo with a Hono API backend, Preact IIFE widget, and an npm package for deeper context capture.

## Core Value

Developers and testers in any Firehawk app can report bugs with rich context (screenshots, recordings, console logs, user identity, git commit) in under 60 seconds, without leaving the app.

## Requirements

### Validated

<!-- Shipped and confirmed valuable. -->

(None yet — ship to validate)

### Active

<!-- Current scope. Building toward these. -->

- [ ] Monorepo with npm workspaces + Turborepo (apps/backend, apps/widget, packages/bug-reporter)
- [ ] Hono API server with TypeScript strict mode on Node.js
- [ ] Supabase database with projects and bug_reports tables, RLS policies
- [ ] Per-project API key authentication (X-API-Key header, SHA-256 hashed)
- [ ] Origin validation against project's allowed_origins
- [ ] Bug report submission endpoint (POST /api/reports)
- [ ] Presigned URL upload endpoint for screenshots/recordings (direct to Supabase Storage)
- [ ] Slack webhook notifications on new bug reports
- [ ] Preact widget bundled as single IIFE via Vite lib mode
- [ ] Widget mounted in Shadow DOM for CSS isolation
- [ ] Double-load guard via window.__BUG_REPORTER_LOADED__
- [ ] Floating bug button (bottom-right corner)
- [ ] Screenshot capture via html2canvas (lazy loaded on first click, captured BEFORE panel opens)
- [ ] Screen recording via MediaRecorder + getDisplayMedia
- [ ] Recording pill as pure DOM (not Preact) on document.body to survive framework re-renders
- [ ] Console log capture in 50-entry circular buffer (in-memory only)
- [ ] Conversation state machine: idle, greeting, capture_choice, screenshot_preview, recording, recording_preview, expected_behavior, submitting, done, error
- [ ] Chat-panel slide-out UI (380px wide, right side)
- [ ] User explicitly submits report (not auto-submit)
- [ ] @firehawk/bug-reporter npm package with initBugReporter() entry point
- [ ] npm package: auto-captures unhandled errors, user identity, git commit, environment
- [ ] npm package: loads widget UI from hosted backend
- [ ] npm package: IndexedDB retry queue for failed submissions
- [ ] npm package: beforeSend hook for filtering/modifying reports
- [ ] npm package: published to GitHub Packages
- [ ] Widget config read from script tag data attributes (data-api-key)
- [ ] Backend serves widget.js (built artifact from apps/widget)
- [ ] CORS configured for registered project origins

### Out of Scope

- AI/LLM-powered chat — keeping it as a structured form flow for v1
- Dashboard UI for viewing/managing bug reports — use Supabase Table Editor for now
- Admin panel for project management — create projects via SQL for now
- Real-time updates — Supabase Realtime deferred
- Mobile-specific widget UI — web-first
- Annotation/drawing on screenshots — keep/retake/discard only
- Multi-tenant auth for dashboard — internal tool, single-team access

## Context

- This is an internal tool for Firehawk Analytics, building alongside DairySync, Venture Insights, Playbook, and Firehawk Connect
- GitHub org: Firehawk-Analytics-Dev
- First integration target: Playbook (internal React/Vite app, npm package integration)
- Second target: DairySync (script tag first, npm later)
- Detailed development guide exists at `bug_reporter_development_guide.docx` with code samples, schema, and component specs
- Widget states form a finite state machine managed by useReducer in the root App component
- Supabase region: ap-southeast-2 (Sydney)
- Storage bucket: bug-attachments (private, 50MB max file size)

## Constraints

- **Tech stack**: Hono (not Express), Preact (not React), npm (not pnpm/yarn) — bundle size matters for the widget
- **Build**: Widget must compile to a single IIFE file (no chunks, no external deps)
- **Hosting**: Railway for backend, Supabase for everything else
- **Domain**: bugs.firehawk.com.au — must be configured before any embeds go live
- **TypeScript**: Strict mode everywhere
- **Security**: API keys SHA-256 hashed in DB, presigned URLs for uploads (never proxy through API), RLS on all tables
- **Widget isolation**: Shadow DOM with closed mode, z-index 2147483647
- **Console buffer**: In-memory circular buffer only — no localStorage/sessionStorage
- **Commits**: Conventional commits (feat(), fix(), refactor())

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Hono over Express | Lighter, faster, better TypeScript support, Web Standard APIs | -- Pending |
| Preact over React | ~3KB vs ~40KB — widget bundle size is critical for embeds | -- Pending |
| Shadow DOM (closed) | Complete CSS isolation from host apps, no style leakage | -- Pending |
| Presigned uploads | Widget uploads directly to Supabase Storage, no file proxy through API server | -- Pending |
| Pure DOM recording pill | Must survive React/framework re-renders in host app | -- Pending |
| IndexedDB retry queue | Offline resilience for npm package error capture | -- Pending |
| GitHub Packages (not npmjs) | Internal package, private registry, org-scoped | -- Pending |

---
*Last updated: 2026-03-09 after initialization*
