# Customer Acquisition Cost Calculator

Finds the most you can pay in ads for a new customer, for a lead and for a click, from your margin and repeat purchases in the first 12 months. With your actual spend it also shows whether your paid CAC is inside that limit.

Web version, no sign-up: https://staspirogov.pro/tools/customer-acquisition-cost-calculator/

This repository holds the same formulas as the web page, as one TypeScript function with no runtime dependencies. It reads nothing and sends nothing: you pass numbers in, you get numbers back.

## Use it

Requires Node.js 20 or newer.

```
git clone https://github.com/stanislav-2026/customer-acquisition-cost-calculator.git
cd customer-acquisition-cost-calculator
npm ci
npm test
```

`npm test` builds the code and runs 6 worked examples from `test/cases.json`.

```js
import { calculate } from './dist/index.js';

const result = calculate({
  "currency": "USD",
  "order_value": 1000,
  "gross_margin_pct": 40,
  "orders_12m": 1.5,
  "close_rate_pct": 20,
  "conversion_rate_pct": 3,
  "customers": 20,
  "shipping": 0,
  "fees_returns_pct": 0,
  "monthly_fee": 0,
  "income_tax_pct": 0,
  "ad_share_pct": 30
});
console.log(result);
```

Output (unrounded, shortened to the main fields):

```json
{
  "ok": true,
  "formula_version": "1.0.0",
  "currency": "USD",
  "metrics": {
    "contribution_per_order": 400,
    "contribution_12m": 600,
    "max_paid_cac": 180,
    "first_order_limit": 120,
    "max_cpl": 36,
    "max_cpc": 1.08,
    "leads_needed": 100,
    "clicks_needed": 3333.3333333333,
    "budget_limit": 3600,
    "max_cac_with_fee": 180,
    "profit_after_marketing": 8400,
    "profit_after_tax": 8400
  },
  "warnings": []
}
```

The full result also carries `warning_details` with a plain explanation of each warning and `assumptions`, the list of what the numbers take for granted. Bad input does not throw: you get `{ ok: false, error: { code, field, message } }`.

## Inputs

Percent fields end in `_pct` and use a 0 to 100 scale: 3 means 3%. Money is a plain number in one currency, with no currency sign. An empty field and a zero are different things: leave a field out if you do not know the value.

| Field | Type | Required | What it is |
|---|---|---|---|
| `currency` | string | no, default USD | ISO 4217 code for every money field, for example USD. All money values use one currency; nothing is converted. |
| `order_value` | number | yes | Average order value before sales tax. Money in major units, without a currency sign. |
| `gross_margin_pct` | number | yes | Gross margin on an order. Percent on a 0 to 100 scale: 3 means 3%. |
| `shipping` | number | no, default 0 | Shipping and packaging the business pays per order. Money in major units, without a currency sign. |
| `fees_returns_pct` | number | no, default 0 | Payment fees and returns as a share of order value. Percent on a 0 to 100 scale: 3 means 3%. |
| `orders_12m` | number | yes | Average number of purchases one new customer makes in the first 12 months. At least 1. |
| `ad_share_pct` | number | yes | Share of the customer contribution the business is ready to spend on advertising. Percent on a 0 to 100 scale: 3 means 3%. |
| `close_rate_pct` | number | no | Share of leads that become customers. Percent on a 0 to 100 scale: 3 means 3%. |
| `conversion_rate_pct` | number | no | Share of clicks that become leads. Percent on a 0 to 100 scale: 3 means 3%. |
| `customers` | number | no | New customers wanted per month. |
| `monthly_fee` | number | no, default 0 | Monthly cost of the marketer or agency. Money in major units, without a currency sign. |
| `income_tax_pct` | number | no, default 0 | Rough tax rate applied to a positive result only. A simplification, not tax advice. Percent on a 0 to 100 scale: 3 means 3%. |
| `actual_spend` | number | no | Actual ad spend of the channel for the period. Use together with actual_new_customers. Money in major units, without a currency sign. |
| `actual_new_customers` | integer | no | New customers the channel brought in the same period. Use together with actual_spend. Whole number. |

`inputSchema()` returns the same table as JSON Schema.

## Results

| Metric | Unit |
|---|---|
| `contribution_per_order` | currency per order |
| `contribution_12m` | currency per customer, first 12 months |
| `max_paid_cac` | currency per customer |
| `first_order_limit` | currency per customer |
| `max_cpl` | currency per lead |
| `max_cpc` | currency per click |
| `leads_needed` | leads per month |
| `clicks_needed` | clicks per month |
| `budget_limit` | currency per month |
| `max_cac_with_fee` | currency per customer |
| `profit_after_marketing` | currency, 12-month cohort |
| `profit_after_tax` | currency, 12-month cohort |
| `actual_paid_cac` | currency per customer |
| `actual_cac_with_fee` | currency per customer |
| `actual_zone` | safe | max | over | loss |

A metric that cannot be calculated is `null` and comes with a warning code.

## Formulas

Percent inputs are already divided by 100 in the formulas below.

```
contribution_per_order = order_value × (gross_margin − fees_returns) − shipping
contribution_12m       = contribution_per_order × orders_12m
max_paid_cac           = max(0, contribution_12m × ad_share)
first_order_limit      = max(0, contribution_per_order × ad_share)
max_cpl                = max_paid_cac × close_rate          (when close_rate_pct is given)
max_cpc                = max_cpl × conversion_rate          (when both rates are given)
```

`NON_POSITIVE_CONTRIBUTION` is raised when the contribution per order is zero or negative.

With `customers` (`N`, new customers wanted per month):

```
leads_needed           = N / close_rate
clicks_needed          = leads_needed / conversion_rate
budget_limit           = N × max_paid_cac
max_cac_with_fee       = max_paid_cac + monthly_fee / N
profit_after_marketing = N × contribution_12m − budget_limit − monthly_fee
profit_after_tax       = profit_after_marketing × (1 − income_tax)   (tax applies to a positive result only)
```

With `actual_spend` and `actual_new_customers` (both or neither):

```
actual_paid_cac     = actual_spend / actual_new_customers
actual_cac_with_fee = actual_paid_cac + monthly_fee / actual_new_customers
actual_zone = safe   if actual_paid_cac ≤ first_order_limit
              max    if ≤ max_paid_cac
              over   if ≤ contribution_12m
              loss   otherwise
```

With zero actual new customers the three actual metrics are `null` (`NO_NEW_CUSTOMERS`).

Nothing is rounded. Round for display in your own interface.

## Limits

The limit uses contribution from the first 12 months, not the whole customer lifetime. Paid CAC is the media spend of one channel; company-wide CAC includes other sales and marketing costs. The tax estimate is one flat rate applied to a positive result and is not tax advice.

This is arithmetic on the numbers you provide. It is not financial, tax or legal advice and it does not promise business results.

## Versioning

`formula_version` in every result is `1.0.0`. It changes whenever the same input would give a different result.

## Author

Stanislav Pirogov, performance marketing specialist. https://staspirogov.pro/about/

## License

MIT. See [LICENSE](LICENSE).
