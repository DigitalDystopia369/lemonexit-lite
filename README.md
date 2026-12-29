# LemonExit Lite — Offline Lemon Squeezy Migration Audit CLI

Free, zero-dependency **Python 3.10+ stdlib CLI** to audit Lemon Squeezy CSV & JSON:API exports completely offline ahead of the **March 31, 2027** shutdown.

- **Zero uploads / zero telemetry:** Runs 100% locally on your machine.
- **Flags PayPal & non-card subscriptions:** Identifies continuing subscriptions with PayPal or blank `card_brand` (PayPal billing agreements do **not** auto-migrate and require manual resubscription).
- **Fee comparison CLI:** Illustrative net take-home estimates across Polar.sh Starter, Gumroad Direct/Discover, Payhip Free, itch.io Collected (with 30% US withholding toggle for non-treaty countries like Malaysia), and Stripe MY.
- **Synthetic fixtures included:** Test safely on sample orders, subscriptions, and license keys (incl. formula-injection & missing-email anomalies).

## Downloads

- **Free Lite Edition (`$0+` ZIP — CLI + synthetic sample fixtures):** [Download on Gumroad](https://jiongmalone.gumroad.com/l/wcvegf)
- **Full Pro Edition (`$59` Solo / `$99` Agency):** [Get LemonExit Pro on Gumroad](https://jiongmalone.gumroad.com/l/iccoqs)
  - Adds the single-file 100% offline HTML migration dashboard & fee calculator (`dashboard/index.html`)
  - Zero-dependency Node.js ES module adapters (`webhook-adapter.mjs` for LS HMAC + Polar Standard Webhooks, dual-mode `license-client.mjs` with `2027-03-31` cutoff guard, offline Ed25519 `self-hosted-license.mjs`)
  - 5 paste-ready outreach & 90-day cutover templates (`templates/`)
  - Automated Python (`19/19`) and Node (`25/25`) test suites

## Quickstart (after unzipping Lite)

```bash
python -m lemonexit lite \
  --orders samples/orders_sample.json \
  --subscriptions samples/subscriptions_sample.json \
  --licenses samples/license_keys_sample.json \
  --out readiness_report.json \
  --markdown readiness_report.md
```

## Honest Notes
- PayPal billing agreements cannot be automatically transferred — customers must re-approve on the new merchant.
- Not legal, tax, or accounting advice; always confirm live processor fees, FX spreads, and tax-treaty withholding rules directly with your provider.
