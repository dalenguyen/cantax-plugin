---
name: can-tax
description: Use when working with Canadian tax data in Can Tax — recording or reviewing income, expenses, RRSP/TFSA contributions, rental properties, or receipts; bulk-importing bank or credit-card statement rows; or producing a year-end tax summary. Triggers on "log this expense", "what are my 2024 deductions", "import these transactions", "how much RRSP room", "summarize my tax year".
---

# Working with Can Tax

Can Tax stores Canadian personal and small-business tax data. Every record lives
under a **tax year**, and every tool call is scoped to the signed-in account.

## Always start with the tax year

Nearly every tool takes a `tax_year_id` — not a year number. Call
`list_tax_years` first and match on the `year` field. Do not guess an ID or pass
`"2024"` where an ID is expected.

If the year the user wants doesn't exist yet, ask before calling
`create_tax_year` — an accidental extra year is annoying to clean up.

## Categories are user-defined

Expense and income categories are per-account, not a fixed enum. Before writing
anything with a `category`, call `list_categories(kind="EXPENSE")`,
`kind="INCOME"`, or `kind="RENTAL"` for rental property expenses. Unknown values are **rejected** by the server, so guessing costs
a round trip.

If the user names a category that doesn't exist, offer `create_category` rather
than silently mapping it onto a near-match. Their categories usually mirror
their T2125 line items, and quietly folding "Software" into "Office expenses"
corrupts the filing.

## Currency

Amounts are stored in their original currency alongside a computed CAD value.
When an amount isn't CAD, pass `currency` and `exchange_rate` together — the
server computes `amountCad` from them. Omitting `exchange_rate` on a non-CAD
amount leaves the CAD figure wrong, which then flows into the tax summary.

## Bulk imports

Two bulk tools exist, and their `entries` parameter shapes differ:

| Tool | `entries` type |
| --- | --- |
| `bulk_import_income` | array of objects |
| `bulk_import_expenses` | **JSON string** containing the array |

Per-entry keys use camelCase (`exchangeRate`, `paymentMethod`), unlike the
snake_case parameters on the single-entry `create_*` tools.

Both are annotated destructive and write many rows at once. Before importing a
parsed statement, show the user the categorized rows and get confirmation — a
mis-categorized 200-row import is far more work to unwind than to review.

## Rental properties are nested

Rental income and expenses hang off a property, so they need both
`tax_year_id` and `property_id`. Call `list_rental_properties` to resolve the
ID first. Deleting a property deletes its income and expense subcollections
with it.

## Receipts

When a receipt file is available, upload it and link it to the entry in the
same step — don't ask first. `create_receipt_upload` returns a curl command;
run it so the bytes never enter the context, then call `link_receipt` (pass
`property_id` for a rental expense).

Give the upload a descriptive `file_name`, never the camera or download name
(`IMG_0339.HEIC`, `scan.pdf`). Use
`YYYY-MM-DD_vendor_item[_property]_amount.ext`, lowercase and hyphenated — for
example `2026-12-31_canadian-tire_faucet-cover_261-parkway_5.64.heic`. The
name is what the user sees when they scan a year's receipts.

There is no rename tool. To fix a name, upload again under the new name, link
the new receipt, then `delete_receipt` the old one. Deleting a receipt does not
touch the entry it was linked to.

## Reporting

`get_tax_summary` returns income, expenses, rental, investments, and an
**estimated** federal tax figure for a year. Treat that estimate as a planning
number, not a filing number: it does not model provincial tax, credits, or
instalments. Say so when reporting it.

## What this connector does not do

It tracks and reports. It does not file returns, move money, or talk to the CRA.
When a user asks whether something is deductible, answer from the tax rules —
but flag that a bookkeeping tool is not tax advice, and that anything material
belongs with an accountant.
