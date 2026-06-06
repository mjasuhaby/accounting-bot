# Accounting Bot - Telegram Financial Assistant

Telegram bot for personal and business accounting — track income, expenses, categories, and generate reports.

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4)
![License](https://img.shields.io/badge/License-MIT-yellow)

## Features

- **Income & Expense tracking** — quick entry via Telegram messages
- **Categories** — customizable expense/income categories
- **Multi-currency** — USD, EUR, UAH, USDT with auto-conversion
- **Reports** — daily, weekly, monthly summaries with charts
- **Export** — CSV/Excel export for accountants
- **Multi-user** — owner + helper roles with different permissions
- **Budget alerts** — notifications when spending exceeds limits
- **Receipt scanning** — photo → OCR → auto-categorize (AI-powered)

## Commands

```
/add 500 food        — Add expense $500 in "food" category
/income 2000 salary  — Add income
/today               — Today's summary
/month               — Monthly report
/categories          — List/manage categories
/export              — Download CSV
/budget food 1000    — Set monthly budget for category
```

## Architecture

```
User → Telegram → aiogram Bot → SQLite DB
                      ↓
              Report Generator
              (charts, CSV, PDF)
```

## Tech Stack

- Python 3.12, aiogram 3.x
- SQLite (aiosqlite)
- Matplotlib (charts)
- Tesseract OCR (receipt scanning)
- Multi-role access control

## Author

Available for custom Telegram bot development — trading bots, accounting, automation.
GitHub: https://github.com/mjasuhaby
