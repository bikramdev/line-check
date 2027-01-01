# Line Check — Food Processing QC & Calibration Log

Live Demo: bikramdev.github.io/line-check/

A mobile-first, offline-ready **MVP prototype** designed for food processing plants and quality labs to replace paper-based shift logs with structured Critical Control Point (CCP) tracking, calibration alerts, CAPA blockers, and audit-ready shift verification.

> **Status:** Interactive MVP Prototype (Simulated IndexedDB/local storage & mock data; PostgreSQL + FastAPI backend architecture planned).

## Key Features

- **Shift Dashboard (Shifts A / B / C):** Tracks CCP completion progress, passing/failing checks, open CAPA counts, and overdue/upcoming calibration alerts using a high-contrast industrial light theme (Green = Pass/Synced, Amber = Pending/Warning, Red = Fail/Overdue/Blocker).
- **QC Log Entry & Range Checks:** Supports parameter selection (`Cooker core temperature`, `Blast chiller temperature`, `Sauce acidity`, `Sanitizer strength`), live min–max limit checks, photo-backed failure handling, and auto-CAPA workflow.
- **Calibration Log & QR Flow:** Tracks instruments (`TH-01 Probe thermometer`, `PH-02 pH meter`, `SC-03 Platform scale`) with camera/simulated QR selection, overdue indicators, and automatic next-due-date calculation.
- **Shift Verify Lock:** Lists missing CCPs and open CAPAs with direct re-check navigation, blocking shift locking until compliance blockers are resolved.
- **Offline Queue, Audit Summary & EN/BN Toggle:** Simulates offline queueing with reconnect sync logs, one-tap Audit Summary (with CSV export), and English/Bangla (`বাংলা`) UI switching.

## Screenshots

| Shift Dashboard | CCP Status & Sync | QC Log Entry | Calibration Log | Shift Verify Lock |
| :-: | :-: | :-: | :-: | :-: |
| ![Shift Dashboard](Dashboard.png) | ![CCP Status](cpp-list.png) | ![QC Log Entry](log-reading.png) | ![Calibration Log](Calibration.png) | ![Shift Verify](Shift-verify.png) |

## Planned Backend Architecture

- **Database:** Normalized PostgreSQL schema (7 core tables with audit-safe, append-friendly logs).
- **API:** FastAPI endpoints for idempotent offline sync (`client_temp_id`), auto-CAPA triggers, and transactional shift verification (`FOR UPDATE` + open CAPA/missing CCP checks).

```mermaid
flowchart LR
  A[Shift A/B/C CCP Check] --> B{In Range?}
  B -- Yes --> C[PASS Log]
  B -- No --> D[FAIL + Auto-CAPA]
  C & D --> E[Offline Queue / Sync]
  E --> F{Blockers Clear?}
  F -- No --> G[Lock Shift Blocked]
  F -- Yes --> H[Audit Summary & CSV]
```


## Project Structure

```text
line-check/
├── index.html
├── README.md
└── screenshots/
    ├── dashboard.png
    ├── ccp-list.png
    ├── log-reading.png
    ├── calibration.png
    └── shift-verify.png
