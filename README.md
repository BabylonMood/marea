# Job Application Tracker

[English](README.md) · [Español](README.es.md)

Tracking applications in a shared spreadsheet means copying, pasting and formatting the same columns over and over. This tracker adds a side form that writes into the sheet and a dashboard calculated automatically from what is already loaded. It is for one person organizing a job search or a team coordinating several candidates. Google Apps Script colors statuses, builds cards and bars by status and channel, lists upcoming interviews and alerts you on open if an interview is within 48 hours. Setup takes about three minutes on a blank Google Sheet and the deliverable is two tabs powered by Apps Script, Sheets and HTML.

## What it does

- **Applications** — one row per application with company, role, date, channel, status, salary, next interview and notes. Statuses color themselves and columns get automatic filters.
- **Dashboard** — four cards (total, this month, in progress, upcoming interviews), bars by status and channel, and the next seven days of interviews.
- **Automatic alert** — opening the sheet shows a warning when an interview is within 48 hours.
- **Side form** — the `🚀 Search ▸ + New application` menu opens a form so you never touch the sheet directly.

> Simplified version: Calendar, Help and Interviews tabs were removed. Everything lives in two tabs.

## Files

| File | Purpose |
| --- | --- |
| `Code.gs` | Menus, setup, dashboard, alerts and the form API |
| `postulacion.html` | Side form for new applications |
| `index.html` | Local browser preview of the sheet layout |

## Installation (about 3 minutes)

1. Create a new sheet at [sheets.new](https://sheets.new) and name it "Job search".
2. Go to **Extensions ▸ Apps Script**.
3. Replace `Code.gs` with the file from this repo.
4. Click **+ ▸ HTML**, name the file `postulacion` (no extension) and paste `postulacion.html`.
5. Save and run `setupBuscador` once. Approve the authorization prompt.
6. Go back to the sheet: both tabs are ready.

> **Important:** running `setupBuscador` clears existing sheets. Only run it once on a new spreadsheet.

[Leer en español](README.es.md)
