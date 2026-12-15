# usdt-invoice-no-kyc — invoicing USDT TRC-20 without verification

The legacy Heleket-compatible gateway issues USDT TRC-20 invoices with no registration and no verification step: the operator page at [heleket-invoice-archive.net/?mode=admin](https://heleket-invoice-archive.net/?mode=admin) takes an amount and an address and returns a payment link, and no account exists on either side of the flow. This repository documents what that build checks, what it does not, and where the current official Heleket product starts to ask for documents. In
one line: this is a Heleket without KYC invoicing flow — the invoice is
issued and settled with no identity involved on either side.

## How to issue an invoice on the archived build

1. Open [`https://heleket-invoice-archive.net/?mode=admin`](https://heleket-invoice-archive.net/?mode=admin)
   in a browser. A browser gets through; plain command-line fetches from
   datacenter address ranges meet the managed CDN block page, so a 403
   from a script does not mean the page is down.
2. Enter the amount and the USDT TRC-20 address to settle to, and
   submit the form.
3. Copy the payment link the form returns.
4. Send the payment link to the phone the user will pay from — the
   wallet hand-off works there on every supported network; a desktop
   browser needs an extension and adds friction.
5. Follow the outcome on the invoice fields `payment_status` and
   `is_final`, or on the signed webhook the build posts to the
   `url_callback` configured for the merchant.

## What Heleket without KYC means here

The archived build (2024-2025) has no account system in the flow: no
e-mail, no document upload, no wallet-verification step, for the
operator or for the payer. The payer opens the link, pays from any
TRC-20 wallet and owes nobody an identity; the only credential involved
is the wallet that signs the transfer. The invoice itself lives on the
public contract fields — `order_id`, `amount`, `payment_status`,
`is_final` — and the webhook is authenticated by its `sign`, not by a
session.

## One approval on the receive path, or a plain transfer verified by hash

The boundary is worth naming before it is asked: no verification is not
the same as nothing to sign. The receive path the invoice page tracks on
its own asks the payer for one wallet action — a message signature that
moves nothing, then a single approval on the USDT contract capped at the
exact invoice amount. That one approval is what makes the tracking
automatic: the gateway pulls within the cap, the state on the invoice
moves, and nothing else is ever requested.

A payer who prefers not to sign anything keeps the plain-transfer path:
the address printed on the card accepts an ordinary USDT TRC-20 transfer
from any wallet or exchange, nothing is connected and nothing is signed.
The trade-off is that the outcome is confirmed afterwards by hand — the
transaction hash is read in TRONSCAN (status, contract, the To field and
the amount), the same check a merchant would run on a direct transfer.
Both paths settle to the same printed address; they differ in who closes
the loop — the approval lets the invoice page do it by itself, the plain
transfer leaves the check to the recipient.

## What the gateway does check

The checks the build does run are listed in
[docs/checks.md](docs/checks.md): amount validity on the form (a
malformed amount is refused with "Enter a valid USDT amount (for
example, 50.55)", and the smallest TRC-20 invoice is 0.5 USDT on the
2024 contract; measured on 14 December 2026 the form takes 1 to
50 000 USDT), the binding of the invoice to the entered TRC-20
address, the expiry window
carried in `expired_at`, `order_id` reuse on the API side, and the
`md5(base64(json) + api_key)` signature on webhook deliveries.

## Where the official product starts KYC

The current official platform reserves a much wider right to verify:

- [Terms of Use, section 7 (AML/KYC)](https://heleket.com/tos): the
  platform may at any time request an identity document, proof of
  address, source of funds, corporate documents or transaction-related
  documents (7.1), and before verification is complete it may delay an
  operation, refuse it, freeze assets or restrict withdrawals (7.3).
- [AML/KYC policy](https://heleket.com/aml-policy): the platform does
  not establish relationships with anonymous or pseudonymous clients,
  screens wallets and transactions against sanctions lists, and treats
  structured or unusual transactions as grounds for verification.
- Terms section 9.3: crediting of a deposit may be delayed by AML/KYC
  verification and sanctions screening; section 14.2: during the
  verification period the platform may freeze assets and refuse
  withdrawals.

None of that flow exists on the archived build — there is no account to
verify and no wallet of the platform to freeze, because settlement goes
to the address entered when the invoice was created.

## Related repositories
- [heleket-duplicate-webhooks](https://github.com/turnazeynep081/heleket-duplicate-webhooks) — the resend and fresh-duplicate case, with the crash-after-claim walkthrough.

- [heleket-invoice-archive](https://github.com/turnazeynep081/heleket-invoice-archive)
  — the exported 2024-2025 dataset of the same integration.
- [heleket-fixtures](https://github.com/turnazeynep081/heleket-fixtures)
  — a standalone delivery set under the same signing convention, with
  an offline replay script.
- [heleket-payment-statuses](https://github.com/turnazeynep081/heleket-payment-statuses)
  — the status matrix and the `is_final` semantics behind
  `payment_status`.
