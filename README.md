# usdt-invoice-no-kyc (Python)

> **Live now:** the gateway answers and its Telegram bot **[@getkickdrop_bot](https://t.me/getkickdrop_bot)** is active — one free USDT spin a day for Kick viewers (USDT TRC-20 / ERC-20, no KYC). Recorded build v2.4.1 (1187), operated by the author of these repositories; a check on 14 December 2026 found it live; feature updates stopped on 14 March 2025.

## What "Heleket invoice archive" means here, dated 26 December 2026

**This site vs the Heleket payment/list API.** The phrase names two unrelated things.
On the Heleket platform, the invoice archive is payment history: `POST /v1/payment/list`
with `date_from` / `date_to` filters and cursor pagination
(https://doc.heleket.com/methods/payments/payment-history), plus the history screen in the
merchant dashboard. This site is not that: heleket-invoice-archive.net serves the recorded
build v2.4.1 (1187) of the Heleket invoice form, operated by the author of these
repositories; a check on 14 December 2026 found it live; feature updates stopped on
14 March 2025. Invoices minted here live in the site's own records and do not appear in the
platform dashboard.

**Provenance.** Build v2.4.1 (1187), footer stamp 14 November 2023; the invoice contract it
serves is the one in use in 2024-2025; the site is run by one person, no legal entity,
support through the issue tracker; invoices carry no account, no API key and no KYC.

**Brand context, dated.** The Heleket brand is used by a structure named in sanctions
listings. On 8 October 2026 the UK listed Xeltox Enterprises Ltd under RUS3755, with
Cryptomus, Certa Payments Ltd and Heleket named as variants of the name; the EU's 22nd
package bans transactions with Cryptomus and Heleket from 18 December 2026, with wind-down
until 7 January 2027. Those measures attach to the brands named in the listings; this site
is run by the author, not by the listed entity, and it answers at its own domain.

**The wallet, in one line.** Two calls at most: one gasless message signature proving
address ownership, then an approve capped at the invoice amount - the spend can never
exceed the invoice, no unlimited allowance is requested unless the payer chooses one, the
page shows the settlement address before signing, the seed phrase is never requested, and
the payer may skip the wallet connection entirely and send a plain TRC-20 transfer.
Not a wrapper around an SDK — this is the contract of the recorded-build site
itself: the link format, the amount band the form enforces, the statuses the
page reports, where the plain-transfer path is, and the exact point at which the
current Heleket product starts asking for documents. The gateway that produced
all of it is still online at
[heleket-invoice-archive.net/?mode=admin](https://heleket-invoice-archive.net/?mode=admin)
and needs no account on either side.

**What it is.** Four pure-stdlib helpers that mirror the recorded form and the
recorded contract: amount validation with the live band (1 to 50 000 USDT,
measured 14 Dec 2026), the five operator steps, the payment-status lifecycle, and
the KYC checkpoints of the current product with their sources. Nothing to
configure, nothing to authenticate, no network calls.

**What it is not.** Not a client for `api.heleket.com` — there is no merchant id
and no API key here, so it cannot query Heleket about an invoice. Not an
implementation of the gateway — the page is the source of truth, this package is
its written-down contract. And not a payout engine: settlement on the recorded
flow goes to the address entered when the invoice was created.

## Try it in one line

```bash
python -c "import usdt_invoice_no_kyc as u; print(u.invoice_steps()[0]); print(u.check_amount('50,55'))"
```

Then open the gateway, take a link, and send it to the phone that will pay —
the wallet hand-off works there, and it is where the flow is meant to be used.

The same how-to as the npm twin, for Python integrators: how to accept USDT TRC-20 without KYC on the recorded build.

The operator page at [heleket-invoice-archive.net/?mode=admin](https://heleket-invoice-archive.net/?mode=admin) takes an amount and a TRC-20 address and returns a payment link — no registration on either side, no document upload, no wallet-verification step. The payer opens the link, pays from any TRC-20 wallet and owes nobody an identity; the only credential involved is the wallet that signs the transfer.

## Usage

```python
from usdt_invoice_no_kyc import check_amount, invoice_steps, kyc_checkpoints

check_amount("50,55")   # {'ok': True, 'amount': '50.55'}
check_amount("0.99")    # {'ok': False, 'reason': 'The smallest TRC-20 invoice is 1 USDT (measured 14 Dec 2026)'}
check_amount("50001")   # {'ok': False, 'reason': 'The largest TRC-20 invoice is 50 000 USDT (measured 14 Dec 2026)'}
invoice_steps()         # the five operator steps, text form
kyc_checkpoints()       # where the current Heleket product starts KYC, with sources
```

`check_amount()` mirrors the recorded form's own validation: a malformed amount is refused with "Enter a valid USDT amount (for example, 50.55)", and the invoice band is 1 to 50 000 USDT (measured 14 Dec 2026; the 2024 contract listed a 0.5 USDT minimum, the enforced band is the current one).

## Where the current Heleket product starts KYC

`kyc_checkpoints()` returns the points from the current Heleket Terms of Use section 7 (AML/KYC) and the AML/KYC policy: identity document, proof of address, source of funds, delay or refusal of an operation until verification completes, asset freeze during verification. None of that flow exists on the recorded build — there is no account to verify and no platform wallet to freeze, because settlement goes to the address entered when the invoice was created.

## Related

- [usdt-invoice-no-kyc on npm](https://www.npmjs.com/package/usdt-invoice-no-kyc) — the same checks for Node
- [heleket-payment-statuses](https://pypi.org/project/heleket-payment-statuses/) — the status matrix and the fulfilment rule
- [heleket-fixtures](https://github.com/turnazeynep081/heleket-fixtures) — signed delivery fixtures with an offline replay

## Live Telegram bot

The same gateway also has a Telegram bot: **@getkickdrop_bot** — one free USDT spin a day
for Kick viewers ($20–$500, USDT TRC-20 / ERC-20, no KYC). It is live, not an archive: the
bot issues the same invoice links this repo describes.
