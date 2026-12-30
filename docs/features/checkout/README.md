# Checkout

## Overview

Checkout lets a buyer turn selected storefront items into one or more orders through a backend-owned quote, then complete payment by card or cash on delivery.

The feature covers both cart checkout and buy-now checkout. It supports authenticated buyers and guest buyers, with different identity and address inputs but the same quote-first order creation boundary.

The checkout quote is a pricing checkpoint only: it freezes totals, shipping, discounts, and item snapshots, but it does not reserve stock. Each Order reserves and owns its own stock hold at order creation.

Checkout is buyer-facing order creation. It is not seller order management, post-purchase fulfillment, refund handling, payment reconciliation, or catalog price authoring.

## Diagrams

| Diagram | Answers |
|---|---|
| [Checkout Main Flow](diagrams/checkout-main-flow.html) | How a buyer turns a checkout quote into an order with either card or cash payment, including stock holds and payment session readiness. |
| [Checkout Quote and Order Reservation Flow](diagrams/checkout-reservation-quote.html) | How quote creation checkpoints pricing and advisory availability while order creation owns the stock reservation and its `RESERVATION_FAILED` recovery path. |
| [Order and Inventory Event Flow](diagrams/checkout-order-inventory-event.html) | How order creation persists an `order.created` inventory outbox event that is published through RabbitMQ and consumed by the inventory service. |
| [Card Payment Session Flow](diagrams/checkout-payment-session.html) | How card checkout creates a provider session inline or via the worker, then consumes or releases the reservation on payment success, expiry, or cleanup. |
| [Checkout Reservation Lifecycle](diagrams/checkout-reservation-lifecycle.html) | The reservation states a hold moves through from quote and order creation to held, pending payment, sold, failed, or released. |
| [Cart Checkout](diagrams/cart-checkout.html) | How cart checkout prices only selected cart items and creates orders from the returned `quote_id`. |
| [Buy-Now Checkout](diagrams/buy-now-checkout.html) | How buy-now checkout starts from a temporary cart and follows the same quote-then-order boundary. |
| [Authenticated Buyer](diagrams/authenticated-buyer.html) | How an authenticated buyer uses a saved address, `/me` checkout routes, and readiness polling for pending card sessions. |
| [Guest Buyer](diagrams/guest-buyer.html) | How a guest buyer supplies shipping address and email, then tracks created orders through guest lookup. |
| [Recoverable Failure Flow](diagrams/recoverable-failure.html) | How the storefront handles quote expiration, cart or price changes, stock and reservation failures, readiness timeouts, and other backend errors. |
| [Async Card Checkout](diagrams/async-card-checkout.html) | How card order creation tries an inline session pass with a 1500 ms timeout and falls back to worker processing plus readiness polling. |

## Goals

- Let buyers review shipping, payment, shop notes, promo codes, and final totals before order creation.
- Keep final money amounts owned by the backend checkout quote.
- Create orders from a `quote_id`, not from client-authored totals.
- Route card payments to a payment-provider checkout session.
- Confirm cash orders immediately after local order creation.
- Give guest buyers enough information to track the created order shops.
- Recover clearly when the quote expires, the cart changes, or inventory can no longer be reserved at order creation.

## Scope

In scope:

- Storefront cart checkout from selected cart items.
- Storefront buy-now checkout from a temporary cart id.
- Authenticated checkout with a saved user address.
- Guest checkout with a shipping address and email.
- Checkout quote creation before order creation.
- Card and cash payment choices.
- Success page behavior for card return and cash order confirmation.
- Checkout failure handling for expired quotes, changed carts, and inventory reservation failures.

Out of scope:

- Seller-facing order management.
- Order cancellation, support requests, fulfillment, and review workflows after purchase.
- Payment webhook processing details.
- Stripe session creation internals.
- Quote persistence schema details.
- Catalog pricing and FX administration.
- Tax remittance and accounting policy.

## Users

- Authenticated buyer: checks out using account identity and a saved address.
- Guest buyer: checks out using shipping address and email, then tracks orders through guest lookup.

## Entry Points

- Cart page to cart checkout: `/cart` -> `/cart/checkout`.
- Buy-now action to buy-now checkout: `/checkout?c=:cart_id`.
- Card payment return to success page: `/success?session_id=:checkout_session_id`.
- Cash order confirmation to success page with in-memory order shops for authenticated buyers.
- Guest cash order confirmation to success page with guest email, ZIP, and order numbers.

## Main Flow

API paths are written without the API global prefix; every checkout and order route is served under `/v1`.

1. Buyer enters checkout from cart or buy-now.
2. Storefront collects or confirms shipping address.
3. Storefront collects payment type.
4. Storefront shows review and confirmation.
5. Storefront submits a checkout quote request.
6. API resolves checkout currency, totals, shipping, discounts, and item snapshots.
7. API returns `quote_id`, quoted totals, quoted items, checkout currency, and expiration.
8. Storefront submits order creation with `payment_type` and `quote_id`; the API reloads the quote and validates ownership, expiration, cart match, and shipping deliverability, copies accepted shipping onto the orders without repricing, and reserves one stock hold per Order inside this transaction. Cash Orders consume the hold immediately.
9. For card payment, API commits local orders and a checkout outbox event, then tries to create the payment checkout session once inline.
10. If the card checkout session is ready, storefront redirects externally; if it is pending for an authenticated buyer, storefront polls readiness by order ids until the session URL is available.
11. For cash payment, API returns created order shops and storefront routes to success.
12. Success page displays created order shops and gives the buyer a view or track order action.

Quote and reuse rules:

- Checkout has one shared boundary for cart and buy-now: the storefront creates a quote first, then creates orders from the returned `quote_id`.
- Checkout quote creation owns checkout currency, totals, per-shop shipping charge and estimate, discounts, and item snapshots; a quote expires 30 minutes after its anchor instant.
- The storefront reuses an accepted quote while the cart, address, shop adjustments, and shipping fingerprint still match, and re-quotes on the review step when they change.
- Quote reuse is based on fingerprint match and expiry.

## Checkout Modes

### Cart Checkout

Cart checkout starts from selected cart items.

The quote request may include:

- saved user address id for authenticated buyers
- guest shipping address for guest buyers
- guest presentment currency
- shop-level promo codes
- shop-level notes

The current storefront route is `/cart/checkout`.

### Buy-Now Checkout

Buy-now checkout starts from a temporary cart id passed as `c` in the checkout route.

The quote request may include:

- temporary cart id
- saved user address id for authenticated buyers
- guest shipping address for guest buyers
- guest presentment currency
- promo codes
- note

The current storefront route is `/checkout?c=:cart_id`.

### Authenticated Checkout

Authenticated checkout uses the current user session and a saved address id. The order creation request does not need guest identity.

After cash order creation, the buyer goes to the success page and can view orders from the authenticated orders route.

### Guest Checkout

Guest checkout sends a full shipping address during quote creation and guest email during order creation.

After cash order creation, the success page preserves guest email, ZIP, and order numbers so the buyer can track created orders through guest order lookup.

## Payment Behavior

### Card Payment

Card order creation uses a transactional outbox with an inline fast path:

- Card order creation reserves one stock hold per Order without consuming it, persists local orders as `CHECKOUT_PENDING` / `checkout_pending`, and writes an `order.checkout-session-requested` event in the checkout outbox in the same transaction.
- After commit, API tries to process that outbox event once inline with a 1500 ms timeout.
- If the payment-provider session is ready within the inline timeout, the response includes `checkout_session_url` and storefront redirects immediately.
- If the session is still pending, the response includes `checkout_pending: true` and `order_shops`; a Redis-gated worker claims pending events every 5 seconds, and authenticated storefront checkout polls `/me/checkout/session/readiness?order_ids=...` every second for up to 30 seconds until `checkout_session_url` is available.

Guest card checkout currently depends on the inline fast path; guest-safe readiness polling is not part of the current contract.

### Cash Payment

Cash payment creates local orders without a payment-provider checkout session.

Cash order creation reserves one stock hold per Order inside the same transaction, persists orders as `pending`, consumes the hold, and confirms after local order creation returns created order shops. With the default `local` driver the API consumes the reservation in that transaction; with the `remote` driver it only checks that the reservation is `ACTIVE`, and `inventory-service` consumes it when it processes `order.created`.

After order creation succeeds, the storefront stores returned order shops in checkout state and routes to the success page.

### Inventory Service Integration

- When `INVENTORY_RESERVATION_DRIVER=remote`, checkout uses the Go `inventory-service` as the stock reservation owner over HTTP; with the default `local` driver the API owns the same accounting in its own database.
- Checkout quote creation is a pricing and advisory-availability checkpoint; it does **not** reserve stock and does **not** own a reservation.
- Stock is reserved at order creation, inside the order transaction: one hold is created per Order via `POST /inventory/reservations/order`; `RESERVATION_FAILED` remains the single reserve failure code and is surfaced at order creation, so a buyer can fail after reviewing because the quote no longer holds stock.
- Card order creation reserves the hold but does not consume it; the hold stays active until payment resolves.
- Each Order owns its reservation. The `order.created` inventory outbox event is written once per Order at order creation for cash orders, and once per Order after payment success for card orders.
- The inventory outbox publisher publishes `order.created` through RabbitMQ, and `inventory-service` consumes it to move the matching reservation to `SOLD`.
- Payment success consumes the reservation per Order; payment session expiry or abandonment releases the Order's hold through `POST /inventory/reservations/release` with reason `order_session_expired`; the delayed job `order.cleanup-expired-order-reservations` acts as the fallback release when the provider expiry webhook never arrives.
- Order cancellation restores a consumed sale through `POST /inventory/reservations/restore-sale`.
- If the remote reservation is missing, inactive, expired, released, or mismatched, checkout returns the reservation-unavailable recovery path.

## UI States

### Default

- Checkout shows stepper navigation for address, payment, and review.
- Buyer can continue only after a checkout address is selected or entered.
- Review step submits final order creation.

### Loading

- Create order button shows pending state while quote and order creation are in progress.
- Authenticated card checkout keeps the create-order pending state while polling checkout session readiness.
- Success page shows a loading state when resolving order shops by card checkout session id.
- Success page shows a server wake-up state for transient `502`, `503`, or `504` responses while loading session order shops.

### Empty

- Cart checkout should not proceed when there are no selected or available cart items.
- Success page returns a not-found error when it has neither a checkout session id nor in-memory order shops.

### Error

- Expired quote shows quote-expired copy and refreshes cart data.
- Changed cart shows cart-changed copy and refreshes cart data.
- Stock unavailable shows stock failure copy and refreshes cart data.
- Released reservation shows reservation failure copy and refreshes cart data.
- Unknown backend failures show backend error text when available.

### Success

- Card success resolves order shops from checkout session id.
- Cash success displays order shops returned from order creation.
- Authenticated buyers can navigate to orders.
- Guest buyers can navigate to guest order tracking.

## Key Invariants

- Checkout quote is the pricing checkpoint between mutable cart state and immutable order state.
- Storefront may request a quote, but it does not author final totals.
- Order creation must consume a `quote_id`.
- Payment creation must use quote-owned totals.
- A quote belongs to the correct authenticated user or guest session context.
- Expired quotes cannot create orders.
- Cart checkout order creation must reject cart changes that invalidate the quoted selection.
- Card checkout must not mark success until created orders can be resolved from payment session or local order state.
- Every selected Inventory Item references a Product Variant, including a zero-selection Default Product Variant for a no-option Product.
- Reservations remain attached to their original inventory identities. A seller configuration change that supersedes reserved inventory is rejected; it cannot silently reassign reservations to replacement combinations.
- Current catalog label edits do not rewrite purchase-time selected-option labels in confirmed Order Item Snapshots. Structural replacement must retain historical inventory references.
- Current Product, Product Variant, and inventory eligibility remains authoritative; a projected option matrix does not itself authorize a purchase.

## Edge Cases

- Quote expires after review but before order creation.
- Buyer changes selected cart items, quantities, promo codes, notes, or shipping inputs after quote creation.
- Inventory is no longer available or reservation is released.
- Card checkout session URL is not ready before the inline checkout timeout.
- Authenticated card checkout readiness polling times out before the worker creates a session.
- Payment provider redirects back before success page can resolve order shops.
- Guest buyer loses browser state after cash order creation.
- Backend wakes up slowly while the success page resolves card order shops.
- Buyer refreshes success page after in-memory cash order shops are cleared.

## Responsive And Accessibility Notes

- Checkout steps should remain usable on mobile, tablet, and desktop.
- Primary actions should have disabled and loading states that do not shift layout.
- Payment options should be keyboard reachable and screen-reader understandable.
- Error toasts should use specific recovery copy and should not rely only on color.
- Success actions should clearly distinguish authenticated order viewing from guest order tracking.

## Implementation Notes

- Storefront checkout routes are CSR according to the storefront Nuxt route rules.
- Cart checkout uses `/checkout/cart/quote` then `/checkout/cart` for guest APIs, and the corresponding authenticated `me` order mutations for signed-in buyers.
- Buy-now checkout uses `/checkout/buy-now/quote` then `/checkout/buy-now` for guest APIs, and the corresponding authenticated `me` order mutations for signed-in buyers.
- Quote responses include `quote_id`, presentment currency, checkout currency, totals, expiration, and item snapshots.
- Order responses may include `checkout_session_url`, `checkout_pending`, and created `order_shops`; authenticated pending card checkout polls readiness by returned `order_shops[].id`.
- Backend quote ownership is documented in [Checkout Quote Design](../../../apps/api/api/docs/features/checkout-quote-design.md).
- Backend card side-effect durability is documented in [Transactional Outbox For Checkout](../../../apps/api/api/docs/features/checkout-transactional-outbox.md).
- Pricing boundaries are documented in [Multi-Currency Pricing](../multi-currency-pricing/README.md).
- Seller transformation and reservation boundaries are documented in [Product Variant Design](../product-variant-design/README.md).

## Acceptance Criteria

- [ ] Cart checkout creates a quote before creating an order.
- [ ] Buy-now checkout creates a quote before creating an order.
- [ ] Authenticated checkout sends saved address identity during quote creation.
- [ ] Guest checkout sends shipping address during quote creation and email during order creation.
- [ ] Order creation sends `quote_id` and `payment_type`.
- [ ] Card checkout redirects when a checkout session URL is available; authenticated pending card checkout polls readiness by order ids before redirecting.
- [ ] Cash checkout routes to success after order shops are returned.
- [ ] Guest success path preserves enough lookup context for order tracking.
- [ ] Quote-expired, cart-changed, stock-unavailable, and reservation-unavailable failures show specific recovery copy; stock and reservation failures are surfaced at order creation because the quote does not hold stock.
- [ ] Cart data refreshes after recoverable checkout invalidation failures.
- [ ] Success page can resolve card-created order shops from checkout session id.

## Open Questions

- [ ] Should card checkout expose asynchronous `CHECKOUT_PENDING` behavior to the storefront, or keep the current synchronous `checkout_session_url` facade?
- [ ] If asynchronous card checkout is adopted, which endpoint should the storefront poll for checkout session readiness?
- [ ] Should quote totals be rendered from the quote response on review, rather than only relying on cart display totals before submission?
- [ ] How long should guest success lookup context remain available after browser state is cleared?
- [ ] Should checkout support order recovery when a guest cash success page is refreshed without query parameters?
