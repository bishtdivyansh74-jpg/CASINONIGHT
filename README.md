# Fest Casino Night — Syntax & Stakes 2.0

A play-money college fest casino web platform built for **SYNTAX & STAKES 2.0 (Round 2: Build in Chaos)**.

> **Play money only. Chips have no cash value.**

## Features
- **5 Playable Games & 10 Live Tables:** Roulette (Red/Black/Odd/Even 1:1, Single # 35:1), Baccarat (Player 1:1, Banker 0.95:1, Tie 8:1, standard third-card rules), Blackjack (Hit/Stand, Dealer stands on 17, 3:2 Blackjack), Craps (Pass Line), and 5-Card Poker Showdown (2+ players).
- **Sign-Up, Login & Chip Ledger:** Name + Email + 4-digit PIN with duplicate email check, 1,000 starting chips, and atomic chip ledger (`adjustChips`).
- **Live Availability & Leaderboard:** 3-second live seat polling with pulsing `LIVE` indicator, atomic seat claiming, and Top 10 leaderboard (ties broken by earliest sign-up).
- **Drop 1 — The Commentator:** Meet **Chippy the Pit Boss**, reacting to 7 visitor actions (click, scroll to bottom, typing, image hover, copy, double-click, resize) with non-repeating mood-matched commentary, 2s cooldown, 3s fade-out, and a **Runaway Button** (dodges 3x on mouse hover, never blocks keyboard `Tab` + `Enter`).
- **Drop 2 — Mood Swings (3D Edition):** True CSS 3D mascot with 4 animated moods (**HAPPY**, **BORED** after 15s idle, **MISSED YOU** on tab return via `visibilitychange`, and **ANNOYED** from chasing the Runaway Button).
- **Drop 3 — Hire or Fire: Interview Showdown:** Verbal battle between **Chippy** and rival **BoreBet Corp**'s **Sir Ledger** with Confidence/Patience shake meters, typewriter questions, 8 shuffled platform questions, Easy/Normal/Hard timers, 3x Witty Combo, Counter-Question super move, persistent win/loss record, and an unlockable **CEO Crown + Employee of the Month** badge.

## Run Locally or Deploy
- **Instant Local Run:** Open `index.html` directly in any browser.
- **GitHub Pages:** Upload `index.html` and `README.md` to a GitHub repo → **Settings → Pages → Deploy from `main` branch (`/root`)**.
- **Vercel:** Import the GitHub repo on [vercel.com](https://vercel.com) → Deploy (zero config needed).
