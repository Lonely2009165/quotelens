# QuoteLens

Decision support for procurement quotations: compare supplier bids on weighted criteria (MCDA) and work out how many units to buy under budget and demand constraints (integer linear programming).

Live: https://lotfy-ahmed.github.io/quotelens/

## What it does

- **Weighted scoring (MCDA)** — set criteria weights, score each supplier per criterion, get a normalised ranking with a full breakdown of every contribution.
- **Quantity optimisation (ILP)** — given unit prices, a budget, minimum order quantities and demand, the solver picks the order quantities that minimise total cost (or maximise value) and shows the binding constraints.
- **Financial summary** — per-supplier totals, savings against the highest bid, and the cost of the chosen plan.
- **Bilingual UI** — Arabic (RTL) and English, light and dark themes, mobile and desktop layouts.

No machine learning, no external model calls: the ranking is a weighted sum, the quantities come from an exact solver.

## Run it

The published build is a single self-contained `index.html` — open it in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000    # then open http://localhost:8000
```

## Develop

```bash
npm install
npm run build      # rebuilds index.html from design/ + src/engine
npm test           # 13 page tests
cd server && npm install && npm test   # 32 backend tests
```

- `design/QuoteLens_final_mobile_cards_fixed.html` — the design source of truth (layout, colours, spacing, typography).
- `src/engine/` — the scoring and ILP engine (framework-free, unit tested).
- `scripts/` — build, inline-engine, and UI patch scripts.
- `server/` — the optional Node backend (quotations, suppliers, projects) kept for a future hosted deployment.

## Accounts

Accounts are stored in the browser (PBKDF2-hashed, per-account storage isolation). The app ships a Firebase config and uses Firestore when the project's database exists; until then it runs in local mode and says so.

## Licence

Course project, 2026. Shared for review.
