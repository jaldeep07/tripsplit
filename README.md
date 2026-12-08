# TripSplit — Collaborative Group Trip Planner & Smart Expense Settlement

**Live Deployed App:**https://tripsplit-psi-dun.vercel.app *(replace with your exact Vercel link after deploying)*

## Overview
TripSplit is a mobile-first, real-time collaborative web app for planning multi-stop group trips, tracking shared multi-currency expenses with late-joiner/early-leaver fairness, and generating deterministic, minimized end-of-trip settlements.

## Core Features
- **Trip & Group Management:** Create trips with base currency, shareable invite links/join codes, Admin & Member roles, mid-trip join timestamps, early-leaver cutoff dates, and Close Trip settlement locks.
- **Multi-Stop Route Planner:** Add, edit, reorder, and insert intermediate stops mid-route using fractional indexing (`orderIndex`), with per-leg travel modes (`Car/Cab`, `Train`, `Bus`, `Flight`, `Bike`, `Walking`), arrival/departure times, duration, and notes.
- **Smart Expense Tracking:** Supports Equal, Exact, Percentage (`%`), and Shares splits, upfront fixed costs, and live running balances.
- **End-of-Trip Analysis & Settlement:** KPI metrics, Category Doughnut chart, Day-wise Bar chart, Paid vs. Consumed comparison chart, and minimized settlement transfers.

## Extra Features Implemented
1. **1-Click "Rajasthan Trip" Demo Sandbox + Role Switcher:** Pre-populated sample scenario (`RAJ2026`) allowing instant testing of Admin vs. Member views.
2. **Interactive OpenStreetMap Route Visualization (Leaflet.js):** Color-coded route legs with Haversine distance & mode-adjusted ETA pills.
3. **Multi-Currency Expense Entry:** Log bills in `INR`, `USD`, `EUR`, `GBP`, `AED`, `THB`, `SGD`, or `JPY` with editable FX conversion rates.
4. **Live Trip Budget & Daily Pacing Bar:** Tracks budget usage and remaining daily allowance.
5. **Collaborative Group Polls & Shared Packing Checklist:** Vote on trip decisions and check off shared essentials in real time.
6. **UPI QR & Deep-Link Payments + WhatsApp Summary + CSV Export:** Instant QR code generation, 1-tap reminders, and formula-injection-safe CSV export.
7. **Built-in 12-Test Automated Math & Security Verifier (`Verify Math`):** Live browser unit-test suite validating all edge cases.

## How the Core Logic Works
- **Late-Joiner & Early-Leaver Filtering:** Each expense checks `joinedAt <= expenseDate <= leftAt` in `YYYY-MM-DD` format. Members outside this window are excluded automatically unless a Trip Admin enables the explicit override.
- **Deterministic Integer-Unit Rounding:** All amounts are stored in integer minor units (paise/cents). Equal splits distribute `floor(total / N)` plus `+1` minor unit to the first `total % N` sorted participants; Percentage/Shares splits use the Largest-Remainder (Hamilton) method so splits always sum to `totalMinor` with zero drift.
- **Minimized Debt Simplification:** Net balances (`paid - consumed`) separate members into Creditors (`> 0`) and Debtors (`< 0`), sorted descending, greedily matching the largest debtor with the largest creditor to collapse circular debts (`A → B → C → A`) into the minimum number of transfers.

## Tech Stack
- **Frontend:** HTML5, Tailwind CSS, Vanilla ES Modules, Lucide Icons, Chart.js, Leaflet.js
- **Backend & Real-Time Sync:** Firebase Firestore & Anonymous Authentication (with automatic local fallback)
- **Build & Hosting:** Vite + Vercel

## Local Setup
1. Clone the repo: `git clone https://github.com/jaldeep07/tripsplit.git && cd tripsplit`
2. Copy `.env.example` to `.env` and fill in your Firebase web config values.
3. Install & run: `npm install && npm run dev`
