# 值班表 / Duty Roster

An interactive HTML clone of the `值班表.xlsx` shift-schedule spreadsheet. Pick a
year and month and the whole roster recalculates from a fixed 21-day rotation
cycle, with national holidays and rest-period selection built in.

## Live

<https://r0963033043.github.io/duty-roster>

Hosted on GitHub Pages from the `gh-pages` branch. The root `index.html` redirects to `duty-roster.html`.

## Features

- **Year/month selection** (2026–2031) — the calendar and all totals recompute
  automatically.
- **21-day rotation cycle** — each calendar day maps to a shift via
  `serial % 21`, so the schedule is fully deterministic from the date.
- **Shift types**
  - `07-19` / `19-07` — 12-hour shifts
  - `07-15` / `15-23` / `23-07` — 8-hour shifts
  - `-` — day off
- **National holidays** highlighted in red, including lunar-calendar holidays
  (New Year's Eve through 初三, 端午, 中秋) precomputed per year.
- **Rest-period picker** — choose up to 7 rest days and a time slot per day; the
  selected day's shift is overwritten and flagged with an amber background.
- **Derived totals** — 排休時數 (rest hours), 假日工時 (holiday work hours), and
  剩餘 (remaining), mirroring the source spreadsheet's formulas.

## Usage

Open `duty-roster.html` directly in any modern browser — there is no build step
and no dependencies. `index.html` is a redirect stub that forwards to it.

## How it works

Dates use the Excel 1900 serial system (`EPOCH = 1899-12-30`). A day's serial
number drives both the rotation lookup (`SHIFT_BY_MOD`) and holiday matching
(`holidaySet`). The calendar renders 42 cells (6 weeks, Monday-based) and only
counts in-month days toward the hour totals.

> Note: the source spreadsheet's "remaining hours" deduction sub-table had a
> type mismatch in its formulas and was effectively inert, so 剩餘 here stays at
> the baseline value rather than deducting selected rest hours.

## Files

| File               | Purpose                                     |
| ------------------ | ------------------------------------------- |
| `duty-roster.html` | The complete single-file app (HTML/CSS/JS). |
| `index.html`       | Redirect to `duty-roster.html`.             |
