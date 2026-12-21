# Atensai Finance Manager (Hearth)

> **Your private finance home. With Folu inside.**

**Status:** Active build — iOS and Android app built with Flutter

## What it is

A privacy-first personal finance app for iOS and Android. Your data stays on your device: no accounts, no cloud sync, no API keys.

## What it does

- **Track** — transactions, income and expenses by category, with search and filters
- **Budget** — set monthly limits and see progress in real time
- **Goals** — save toward targets with pace tracking
- **Loans & Commitments** — track debt payoff, recurring obligations (tithe, giving, family support, other) and a payoff planner
- **Contracts** — track broadband, mobile, TV, energy, insurance, gym and streaming contracts, with 60-day and 30-day renewal alerts
- **Bank statement import** — import PDF statements or map CSV columns to transactions
- **Reports** — export a PDF spending summary
- **Folu** — an on-device AI weekly briefing (Apple Intelligence on iOS 26+, Gemini Nano on Android, Dart templates everywhere else)

## Privacy by design

- All financial data lives in an on-device SQLite database (Drift), with **SQLCipher encryption** in production builds
- **No network requests** for any core feature
- **Folu runs entirely on-device** — no prompts sent externally
- On-device AI receives only aggregated totals, never raw transactions
- Biometric lock, country-aware currency formatting, and GDPR controls

## Tech stack

| Layer | Technology |
|---|---|
| UI | Flutter (Dart), Material 3 |
| State | Riverpod |
| Local database | Drift (SQLite) + SQLCipher |
| Charts | fl_chart |
| iOS AI | FoundationModels — Apple Intelligence (iOS 26+) |
| Android AI | MediaPipe LlmInference — Gemini Nano |
| Notifications | flutter_local_notifications |

## Screens

The app is built around five tabs — **Home** (dashboard), **Activity** (transactions), **Loans / Commitments / Contracts**, **Folu** (AI insights), and **Accounts** (statement import and storage) — with onboarding, budgets, goals, reports and profile screens behind them.

Screenshots and a demo build are available on request.

## Source code

The source code for Atensai Finance Manager is **private**. This repository is a public preview containing documentation only.

For a demo or walkthrough, open an issue here or reach [@jidemobell on GitHub](https://github.com/jidemobell).

---

© 2026 Olajide Olaniyan (Atensai). All rights reserved. See [LICENSE](LICENSE).
