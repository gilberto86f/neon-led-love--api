# General TODO list

- images are saved with a duplicated extension. E.g.: `/uploads/products/1779083138137-7ct6jiv-i-have-a-crush-on-you.png.png`. Notice the duplicated '.png'.
- Create a new Endpoint to that when called, it should get all images that are **NOT** used in any product, quote, category or slide.
- implement `sortBy` and `sortDirection` to Orders GET list - `sortBy` options should be: 'id' | 'client' | 'createdAt' | 'updatedAt'
- Implement `forgot-password` endpoint

## Found during business-overview audit (2026-09-16)

- **[CRITICAL, cross-repo]**. `POST /orders` is staff-only (`authorize("super","admin")`), but the APP's checkout (`checkout.ts` in the frontend repo) calls exactly this endpoint to create the order for real customers, who get a 403. The real customer-facing order-creation path is `POST /payments/create-intent` (which creates the order server-side via `findOrCreateOrder`). Either fix the frontend to stop calling `POST /orders` directly, or decide whether `POST /orders` should also allow `client` for some flow — needs a product decision, not just a code fix.
- No stock decrement anywhere in the codebase (checked all of `src/services/*.ts` for `stock` usage) — it's validated/compared during cart validation and order creation but never reduced, including in the Stripe `payment_intent.succeeded` webhook handler. No inventory reservation exists; concurrent orders can oversell the same variant.
- `GET /orders/:id/status-history` appears unused by both frontends — confirm it's still needed or drop it.
- `GET /payments/order/:orderId` appears unused by both frontends (only `create-intent` is called) — confirm it's still needed or drop it.
- `POST /auth/logout` works correctly (invalidates the stored refresh-token hash) but neither frontend ever calls it — both apps' "logout" is client-side-only (clears local storage). A "logged out" refresh token stays valid until its 30-day TTL expires. Worth flagging to the frontend team even though the fix is frontend-side.
- No `wishlist` model/routes exist at all — the frontend has a whole optimistic-UI wishlist feature with no real backend behind it (frontend currently fakes it with hardcoded data). Needs a real `Wishlist` model + CRUD routes if this is meant to ship.
- No `Address` model/routes exist at all — same situation, the frontend's "manage addresses" profile section has nothing real to call. Needs a real `Address` model + CRUD routes if this is meant to ship.
- No `/dashboard` or `/analytics` route exists at all — the CMS has a fully built 6-category analytics dashboard (ApexCharts) with zero real data behind it. Needs real aggregation endpoints (sales, orders/production, customers, marketing, inventory) if the CMS dashboard is meant to go live.
- Quote lifecycle: there are no dedicated `/quotes/:id/open`, `/close`, `/send`, or `/convert-to-order` endpoints — everything goes through the generic `PUT /quotes/:id`, with no state-machine validation (any status can be set from any status). If quote lifecycle actions need real backend support (the CMS UI already assumes some of these exist), consider adding dedicated endpoints with transition validation, mirroring `ORDER_STATUS_TRANSITIONS`.
- Quote → Order conversion (`CONVERTED_TO_ORDER` status) has no implementation anywhere — no code creates an `Order` from a `Quote`, and there's no relation field linking the two models in `schema.prisma`. Needs actual implementation if this is a real business requirement.
