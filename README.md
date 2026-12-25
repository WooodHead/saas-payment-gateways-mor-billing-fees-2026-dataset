# SaaS Payment Gateways, Merchant of Record (MoR) & Billing Fees (2026 Dataset)

Structured MIT-licensed CSV + JSON reference dataset of **140 verified payment gateways, Merchant of Record platforms, and SaaS billing engines** with card fees, fixed cents, international surcharges, global VAT/sales-tax MoR handling, usage metering, and payout speeds.

- **Interactive Payment & MoR Fee Calculator:** [BillRail Payment & Billing Directory](https://billrail.windseed.app/?utm_source=github&utm_medium=readme&utm_campaign=open_data&utm_content=saas-payment-gateways-mor-billing-fees-2026-dataset)
- **Files:** `data/saas-payment-gateways-mor-2026.csv` and `data/saas-payment-gateways-mor-2026.json`
- **Last Verified:** December 2026 (informational reference snapshot; always verify current fee schedules on each provider's official pricing page)

## Quick Preview (First 15 of 140 Providers)

| Provider | Category | Headline Fee | Global Tax MoR | Payout Speed |
| --- | --- | --- | --- | --- |
| [Paddle](https://www.paddle.com) | merchant-of-record | 5% + 50¢ | Yes (MoR) | Bi-weekly / Monthly |
| [Dodo Payments](https://dodopayments.com) | merchant-of-record | 4% + 40¢ | Yes (MoR) | Weekly / Fast payout |
| [Creem](https://www.creem.io) | merchant-of-record | 3.9% + 40¢ | Yes (MoR) | Bi-weekly |
| [Polar](https://polar.sh) | merchant-of-record | 4% + 40¢ | Yes (MoR) | Rolling payouts |
| [FastSpring](https://fastspring.com) | merchant-of-record | 5.9% – 8.9% | Yes (MoR) | Bi-weekly / Monthly |
| [Lemon Squeezy](https://www.lemonsqueezy.com) | merchant-of-record | 5% + 50¢ | Yes (MoR) | Bi-weekly |
| [PayPro Global](https://payproglobal.com) | merchant-of-record | 4.9% + $1 | Yes (MoR) | Bi-weekly / Monthly |
| [2Checkout (Verifone)](https://www.2checkout.com) | merchant-of-record | 3.5% – 6% | Yes (MoR) | Weekly / Bi-weekly |
| [cleverbridge](https://www.cleverbridge.com) | merchant-of-record | Custom Quote | Yes (MoR) | Monthly |
| [Gumroad](https://gumroad.com) | merchant-of-record | 10% + 50¢ | Yes (MoR) | Weekly |
| [Xsolla](https://xsolla.com) | merchant-of-record | 5% MoR | Yes (MoR) | Monthly / Bi-weekly |
| [Appcharge](https://www.appcharge.com) | merchant-of-record | 5% Custom | Yes (MoR) | Bi-weekly |
| [Fungies](https://fungies.io) | merchant-of-record | 5% + 50¢ | Yes (MoR) | Bi-weekly |
| [Whop](https://whop.com) | merchant-of-record | 2.7% + 30¢ | Yes (MoR) | Daily / Weekly |
| [Stripe](https://stripe.com) | payment-processors | 2.9% + 30¢ | No | T+2 rolling |

## Quick Usage

### Python
```python
import json
items = json.load(open("data/saas-payment-gateways-mor-2026.json"))["items"]
mors = [p["name"] for p in items if p.get("morTaxHandled") is True]
print(f"Merchant of Record providers ({len(mors)}):", mors[:10])
```

## Related Commercial SaaS & App Research Datasets (WindSeed)

- **500 Verified Paid Micro-SaaS & Extensions CSV + JSON:** [Preview 25 rows free on WindSeed](https://windseed.app/niche-database?utm_source=github&utm_medium=readme&utm_campaign=open_data&utm_content=saas-payment-gateways-mor-billing-fees-2026-dataset) — **`$9` one-time** (`WELCOME25` auto-applied, `$12` reg.)
- **300 Verified Paid Chrome Extensions & US iOS Apps CSV + JSON:** [Preview 25 rows free on WindSeed](https://windseed.app/app-niches-database?utm_source=github&utm_medium=readme&utm_campaign=open_data&utm_content=saas-payment-gateways-mor-billing-fees-2026-dataset) — **`$9` one-time** (`WELCOME25` auto-applied, `$12` reg.)
- **WindSeed All-Access Pro (128+ Local Tools + Both 2026 Datasets):** [View Plans](https://windseed.app/pricing?from=bill-rail-dir) — `$19/mo` or `$99/yr` (`$74.25` first year with `WELCOME25`)

## License

MIT License.
