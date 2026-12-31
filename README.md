# DISPUTE365

Credit report scanner + FCRA/FDCPA dispute letter engine by HSW365 Media LLC.

Live: https://hsw365.github.io/DISPUTE365/

- `index.html` — app (GitHub Pages). Reports are parsed in-browser with pdf.js.
- Backend: the free HSW365 helper on Render (`chat-relay/d365.js` in HSW365/HSW365MEDIA): accounts, plans, paid letters, round tracker. Payments are confirmed on the owner payments page (`promo/payments.html`).
- Payments: CashApp/Zelle via `hsw_payments` (approve in HSW365 Payments console) or Stripe card.
- Plans: Basic $9.99/mo, Pro $14.99/mo. Owner emails have permanent free Pro.
