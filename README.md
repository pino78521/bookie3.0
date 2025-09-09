# Moneyline Bookie Balancer — Pro (Multi‑Market)

A professional‑style, client‑only tool for **fun** (no real money). Manage many markets at once via a sidebar selector.

## What’s new
- **Multi‑Market Manager**: sidebar to add, duplicate, delete, reset markets; dropdown to switch markets.
- **Per‑market state**: each market keeps its own odds, tickets, limits, settlement, and audit log.
- **Audit Log**: auto‑logs key actions (setup changes, bets, auto‑adjust, settlement); export or clear it.
- **Persistence**: everything saved to `localStorage` so your session survives refresh.

## Betting logic (corrected & safe)
- Auto‑adjust odds using liability imbalance with **capped shifts** (3pp/update).
- Preserve **target hold**; de‑vig and re‑vig properly.
- Ticket odds are **frozen at bet time**.
- Odds **clamped** to `[-2000, +2000]` and kept sign‑correct (fav negative, dog positive).
- Limits: per bet, per bettor, and market handle (Cap or Reject behavior).

## Deploy on GitHub Pages
1. Create a repo (e.g., `multimarket_pro_multi`).
2. Upload these files at the repo root.
3. Enable Pages: Settings → Pages → Source: your default branch.
4. Visit: `https://<your-user>.github.io/<repo>/`

## Files
- `index.html` – UI with sidebar multi‑market manager
- `style.css` – professional dark theme
- `app.js` – logic, persistence, auto‑adjust, audit
- `.nojekyll` – ensure static serve
