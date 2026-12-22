# Hearth — Atensai Finance Manager

> **Your private finance home. With Folu inside.**

**Live showcase:** [hearth.atensai.com](https://hearth.atensai.com) — coming soon for iOS & Android, early-access list open

![Hearth — your private finance home](assets/hearth-hero.png)

## What it is

Hearth is a privacy-first personal finance app for iOS and Android. Your data stays on your device: no accounts, no cloud sync, no API keys.

It's built for the person who wants to be aware without being obsessive — the **committed outgoings layer**, periodic statement imports, and one short weekly synthesis from Folu.

## What's inside

- **Budgets** — set monthly limits per category and watch progress in real time
- **Goals** — savings targets with a date, pace tracking and gentle nudges
- **Loans & a payoff planner** — BNPL, personal loans, car finance, student loans, mortgage
- **Commitments & contracts** — tithe, family support, broadband, energy, insurance, gym, streaming, with 60-day and 30-day renewal alerts
- **Statement import** — import a PDF bank statement or map CSV columns; no bank login or credentials
- **Reports & backup** — export a PDF spending summary; back up and restore on your terms
- **Biometric lock** — Face ID or fingerprint before entering
- **Folu** — a weekly briefing, insight cards and small adoptable suggestions

## Meet Folu

Folu is Hearth's built-in finance guide. Once a week — or whenever you ask — Folu turns your totals into a plain-English briefing: what changed, how your budgets are doing, which goals are on pace, and one small move for the week ahead.

- Works from **aggregated totals** — category amounts, budget health, goal pace — never your individual transactions
- Uses on-device intelligence where your phone supports it — Apple Intelligence on iOS 26+, Gemini Nano on Android — with built-in private templates everywhere else
- A briefing with six simple parts: spending, budgets, goals, obligations, one-off items, and one thing to try

![Folu — the guide who lives on your phone](assets/hearth-folu.png)

*(Illustrative briefing from the showcase page.)*

## Privacy by design

- All financial data lives in an on-device SQLite database (Drift), with **SQLCipher encryption** in production builds
- No account required, no cloud sync, no API keys
- Core features make no network requests
- Folu works from aggregated totals, never raw transactions, merchant names, dates or locations
- Biometric lock, country-aware currency formatting, and GDPR controls — built in Ireland

## Tech stack

| Layer | Technology |
|---|---|
| UI | Flutter (Dart), Material 3 |
| State | Riverpod |
| Local database | Drift (SQLite) + SQLCipher |
| Charts | fl_chart |
| On-device AI | Apple Intelligence on iOS 26+, Gemini Nano on Android, private templates elsewhere |
| Notifications | flutter_local_notifications |

## Status

- **Live showcase page:** [hearth.atensai.com](https://hearth.atensai.com) — product tour and early-access list
- **Active build** for iOS and Android (Flutter) — **not downloadable yet**; join the early-access list on the showcase page
- Screenshots on the showcase page are illustrative

## Screens

The app is built around five tabs — **Home** (dashboard), **Activity** (transactions), **Loans / Commitments / Contracts**, **Folu** (AI insights), and **Accounts** (statement import and storage) — with onboarding, budgets, goals, reports and profile screens behind them.

## Source code

The source code for Hearth / Atensai Finance Manager is **private**. This repository is a public preview containing documentation and screenshots only.

For a demo or walkthrough, open an issue here or reach [@jidemobell on GitHub](https://github.com/jidemobell).

---

© 2026 Olajide Olaniyan (Atensai). All rights reserved. See [LICENSE](LICENSE).
