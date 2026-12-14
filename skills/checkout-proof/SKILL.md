---
name: checkout-proof
description: "Verify a checkout and its fulfillment, including duplicate events, recovery, and customer access, using authorized read-only evidence or a sandbox."
---

# Checkout Proof

1. Identify the public offer, amount, currency, billing interval, cancellation terms, and customer outcome. A payment link that opens is not proof these match.
2. In an approved sandbox, exercise successful and failed payment, duplicate completion, delayed delivery and one recovery. Check receipt or access independently from the payment redirect. Require evidence that duplicate events do not double-deliver.
3. In production, prefer an existing authorized receipt and configuration evidence; do not buy, use test cards, send customer updates, or change billing to satisfy this check.
4. Report public link, offer match, payment completion, durable receipt/access, and recovery as separate checks, each with its evidence and exact unverified boundary.

References: [Stripe Checkout fulfillment](https://docs.stripe.com/checkout/fulfillment) and [Stripe test mode](https://docs.stripe.com/testing).
