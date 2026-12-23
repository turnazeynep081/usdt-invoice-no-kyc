# usdt-invoice-no-kyc (Python)

> **Live now:** the gateway answers and its Telegram bot **[@getkickdrop_bot](https://t.me/getkickdrop_bot)** is active — one free USDT spin a day for Kick viewers (USDT TRC-20 / ERC-20, no KYC). Third-party legacy build, not Heleket's official API.

Not a wrapper around an SDK — this is the contract of the legacy gateway
itself: the link format, the amount band the form enforces, the statuses the
page reports, where the plain-transfer path is, and the exact point at which the
current Heleket product starts asking for documents. The gateway that produced
all of it is still online at
[heleket-invoice-archive.net/?mode=admin](https://heleket-invoice-archive.net/?mode=admin)
and needs no account on either side.

**What it is.** Four pure-stdlib helpers that mirror the archived form and the
archived contract: amount validation with the live band (1 to 50 000 USDT,
measured 14 Dec 2026), the five operator steps, the payment-status lifecycle, and
the KYC checkpoints of the current product with their sources. Nothing to
configure, nothing to authenticate, no network calls.

**What it is not.** Not a client for `api.heleket.com` — there is no merchant id
and no API key here, so it cannot query Heleket about an invoice. Not an
implementation of the gateway — the page is the source of truth, this package is
its written-down contract. And not a payout engine: settlement on the archived
flow goes to the address entered when the invoice was created.

## Try it in one line

```bash
python -c "import usdt_invoice_no_kyc as u; print(u.invoice_steps()[0]); print(u.check_amount('50,55'))"
```

Then open the gateway, take a link, and send it to the phone that will pay —
the wallet hand-off works there, and it is where the flow is meant to be used.

The same how-to as the npm twin, for Python integrators: how to accept USDT TRC-20 without KYC on the legacy Heleket-compatible build.

The operator page at [heleket-invoice-archive.net/?mode=admin](https://heleket-invoice-archive.net/?mode=admin) takes an amount and a TRC-20 address and returns a payment link — no registration on either side, no document upload, no wallet-verification step. The payer opens the link, pays from any TRC-20 wallet and owes nobody an identity; the only credential involved is the wallet that signs the transfer.

## Usage

```python
from usdt_invoice_no_kyc import check_amount, invoice_steps, kyc_checkpoints

check_amount("50,55")   # {'ok': True, 'amount': '50.55'}
check_amount("0.99")    # {'ok': False, 'reason': 'The smallest TRC-20 invoice is 1 USDT (measured 14 Dec 2026)'}
check_amount("50001")   # {'ok': False, 'reason': 'The largest TRC-20 invoice is 50 000 USDT (measured 14 Dec 2026)'}
invoice_steps()         # the five operator steps, text form
kyc_checkpoints()       # where the official product starts KYC, with sources
```

`check_amount()` mirrors the archived form's own validation: a malformed amount is refused with "Enter a valid USDT amount (for example, 50.55)", and the invoice band is 1 to 50 000 USDT (measured 14 Dec 2026; the 2024 contract listed a 0.5 USDT minimum, the enforced band is the current one).

## Where the official product starts KYC

`kyc_checkpoints()` returns the points from the current Heleket Terms of Use section 7 (AML/KYC) and the AML/KYC policy: identity document, proof of address, source of funds, delay or refusal of an operation until verification completes, asset freeze during verification. None of that flow exists on the archived build — there is no account to verify and no platform wallet to freeze, because settlement goes to the address entered when the invoice was created.

## Related

- [usdt-invoice-no-kyc on npm](https://www.npmjs.com/package/usdt-invoice-no-kyc) — the same checks for Node
- [heleket-payment-statuses](https://pypi.org/project/heleket-payment-statuses/) — the status matrix and the fulfilment rule
- [heleket-fixtures](https://github.com/turnazeynep081/heleket-fixtures) — signed delivery fixtures with an offline replay

## Live Telegram bot

The same gateway also has a Telegram bot: **@getkickdrop_bot** — one free USDT spin a day
for Kick viewers ($20–$500, USDT TRC-20 / ERC-20, no KYC). It is live, not an archive: the
bot issues the same invoice links this repo describes.
