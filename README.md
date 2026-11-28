# Flom

**Know what you can spend today.**

Flom is a personal finance app for Android that helps you plan your weekly budget, track everyday spending, and stay on top of bills, savings goals, and investment holdings.

This is Flom's public information and support repository. The app's source code is private and is not included here.

## Features

- **Weekly budgets and daily allowance** — Set a weekly spending plan, allocate money across custom categories, and track your remaining daily allowance.
- **Expense tracking** — Add and edit expenses, browse spending by date, or scan a receipt to suggest the merchant and amount. Receipt recognition works offline.
- **Bills and installments** — Track recurring obligations, due dates, installment terms, partial payments, and payment history, with optional reminders.
- **Savings goals and purchase checks** — Save toward goals and preview how a planned purchase affects your budget.
- **Portfolio tracking** — Record holdings and investment transactions, view available market quotes, and check USD/PHP exchange rates.
- **Insights and weekly reviews** — Review spending patterns, category breakdowns, completed weeks, and discipline streaks.
- **Home-screen widgets and quick actions** — Check budgets, daily allowance, bills, portfolio value, and discipline scores, or quickly log an expense.
- **Data exports** — Import expenses from CSV, export expenses and investment transactions, and save a copy of your financial records.
- **Security and appearance** — Optional PIN or biometric app lock, balance privacy controls, light and dark themes, and adaptive phone and tablet layouts.

## Getting started

Flom supports **Android 12 and later** on phones and tablets.

1. Open the app and complete the setup for your local profile and weekly budget.
2. Organize your spending categories and add any bills or savings goals.
3. Log expenses manually or scan a receipt.
4. Check your daily allowance and review your spending throughout the week.

Budget suggestions use your spending history and account for scheduled commitments. Review suggested allocations before applying them.

## Privacy and connectivity

Flom uses a local profile with no online account. Budgets, expenses, goals, bill history, and holdings stay in Android app storage. Core budgeting and receipt recognition work offline; market searches, quotes, exchange rates, and external asset images use an internet connection.

Market and image providers receive the relevant search terms or asset identifiers and your request IP address. Google ML Kit processes receipt images on-device and sends SDK diagnostics and usage information when connected. Read the full privacy policy in **Settings → About and credits → Privacy policy**.

Exported files can contain readable financial data. CSV exports cover expense or investment records, while the device backup feature saves a JSON copy of your records. The app currently does not provide a JSON restore flow.

## Feedback and support

Found a bug or have an idea for Flom? [Open an issue](https://github.com/Kwts30/Flom/issues) with a clear description and, for bugs, the steps to reproduce the problem, your Android version, and your Flom version.

The issue tracker is public. Remove personal and financial information from reports and screenshots.

Designed and developed by **Kawatskie**.
