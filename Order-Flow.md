<img height="500" alt="order flow visualisation" src="https://github.com/user-attachments/assets/441711ae-0776-46be-80ba-e85f787f25b6" />

1. User clicks **"Kostenpflichtig bestellen"** in the shop frontend.
2. Frontend calls `POST /api/order`.
3. Backend creates the order and directly notifies **Middleware** with a `create order` call, forwarded to **Odoo** — independent of payment outcome.
4. Order-creation confirmation flows back to the frontend and triggers **Clear Basket** — still before any payment happens.
5. Frontend hands off to **Mollie's Payment-Flow**.
6. Mollie resolves as **Success** or **Canceled** — both routed to the same **Order-Success-Page** (no distinct `cancelUrl` is configured, so Mollie falls back to `redirectUrl` for cancellations too).
7. Mollie also fires a **webhook**. We process those webhooks in our shop backend by updating the order payment status and queuing jobs — this applies uniformly to `paid`, `canceled`, `failed`, and `expired`: every status change syncs to Middleware/Odoo per sub-order, while only `paid` additionally queues the order-confirmation email.

## Problems

1. Basket cleared before payment confirmed — tied to the `/api/order` response, not the Mollie outcome.
2. Odoo notified of the order before payment is confirmed — the order-creation push to Middleware happens right after order creation, before the Mollie payment even exists.
3. Canceled/Failed webhooks *are* synced to Middleware/Odoo today, but there's no customer-facing notification for these outcomes. No "payment didn't go through" email is ever sent, and the frontend doesn't surface the failure at all.
4. Success and Cancel converge on the same `Order-Success-Page` with no differentiated messaging — the page fetches `order.paymentStatus` but never branches its UI on it beyond a generic "still waiting for payment" polling state.
6. Single Mollie redirect target for all outcomes — `createMolliePayment(...)` only sets `redirectUrl`, never the `cancelUrl` that Mollie's Payments API supports for distinguishing explicit cancellations.

## Suggested Improvements

1. Gate `Clear Basket` on the payment-success webhook or success-redirect, not on the `/api/order` response.
2. Delay the Middleware/Odoo order-creation push until payment succeeds, rather than pushing eagerly and relying solely on the later webhook-driven status sync to correct it.
3. Use the existing Canceled/Failed webhook handling to also queue a customer-facing "payment didn't go through" notification (email and/or on-page messaging).
4. Split the return page by outcome: a real success confirmation vs. a "payment was cancelled/failed" screen with one-click retry.
5. Give Mollie a distinct `cancelUrl` separate from the success `redirectUrl`, routing cancellations straight back to checkout with the basket intact.