**English** | [Tiếng Việt](README-vi.md)

# StudentBot — Driving School Management on Telegram

A multi-teacher Telegram bot for driving instructors: students, lesson schedules, tuition payments and debt, exam dates, training vehicles, automatic reminders, and reports — running entirely on **Google Apps Script** with **Google Sheets** as the database. No server, no infrastructure cost.

Each teacher gets their **own Google Sheet**; an admin manages teachers and sees school-wide aggregates, all inside Telegram.

<!-- TODO: add demo screenshot/GIF here (bot conversation + sample Sheet) -->

## Features

- **Students** — guided add flow with input validation (phone, national ID, dates, money), paginated list, search by code/name/phone/ID, detail screen with inline actions (schedule, payment, progress, edit 14 fields, delete with confirmation)
- **Lesson scheduling** — 5-step booking that understands "today"/"tomorrow"; today / this-week / per-student views
- **Payments & debt** — 3-step tuition collection parsing Vietnamese money formats (`12tr`, `19 triệu`, `19.000.000`); paid/outstanding balances update automatically; debt list sorted by amount
- **Exam schedule** — theory/practice/driving-test dates with upcoming-exam views
- **Vehicles** — duplicate-plate protection, maintenance mileage and inspection-expiry tracking
- **Automatic reminders** (time triggers, per teacher) — lesson starting within 30 minutes, weekly debt summary (Mon 09:00), vehicle maintenance due within 500 km, inspection expiring within 30 days
- **Reports** — overview statistics plus five detailed reports (students, finance, schedule, exams, vehicles)
- **Multi-teacher model** — one bot, one Sheet per teacher; admin adds/locks teachers, can open any teacher's data, and gets school-wide totals

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Google Apps Script (V8, `Asia/Ho_Chi_Minh`) |
| Interface | Telegram Bot API (webhook, inline keyboards) |
| Database | Google Sheets (8 tabs per teacher) |
| State | Apps Script `CacheService` (30-minute conversation state) |
| Tests | Node.js with Apps Script stubs |

## Architecture

```
Telegram ──webhook──▶ Code.gs (doPost: dedupe, authorize, set user context)
                         │
                         ├─ teachers.gs   admin/teacher registry, getDb() routing
                         ├─ student.gs / schedule.gs / payment.gs
                         ├─ exam.gs / vehicle.gs / reports.gs
                         └─ telegram.gs   Bot API wrapper (4096-char splitting)
Time triggers ────────▶ reminders.gs ──▶ each teacher's Sheet
```

Business modules only touch data through `getDb()`, so the same code serves every teacher against their own Sheet. Authorization is checked by sender user ID, so the bot stays safe even in group chats.

## Getting Started

1. Create a Google Sheet → **Extensions → Apps Script** → add all files from `appscript/` (paste manually or `clasp push`).
2. Run `setupAllSheets` in `create-sheets.gs` to create the 8 data tabs.
3. Create a bot with **@BotFather** and get its token.
4. In **Project Settings → Script Properties** set `TELEGRAM_BOT_TOKEN`, `TEST_CHAT_ID` (your Telegram user ID), optional `ADMIN_NAME` / `ADMIN_IDS`.
5. **Deploy → Web app** (execute as *me*, access *anyone*); save the URL as `WEB_APP_URL`.
6. Run `setWebhook` in `Code.gs`, then `installReminderTriggers` in `reminders.gs`.
7. Send `/setcommands` to BotFather with the command list, then message `/start` to your bot.

Full step-by-step guides (admin, teacher, development) live in [`docs/`](docs/).

## Testing

```bash
node tests/test_teachers.js appscript
node tests/test_edit_student.js appscript
```

Plus `dryRunWebhook` in the Apps Script editor: pushes 29 commands/callbacks through the real handler with all Telegram calls blocked — no messages sent, no Sheet writes.

## Limitations

- Apps Script free quotas (~20,000 URL fetches/day, 6 min/execution); replies take 2–4 s due to cold starts.
- Time triggers fire within the chosen hour window, not to the minute.
- Do not rename Sheet tabs or column headers — the bot reads by column position.

## Security

Tokens and configuration live in Script Properties, never in source. Only the admin and active teachers can use the bot; each teacher only ever touches their own Sheet.

## License

MITNC-1.0 (source-available, not OSI-approved; earlier releases keep old license) - see LICENSE.
