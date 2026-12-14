# What the gateway checks before a payment link is issued

Notes from the archived build, kept next to the walkthrough in the
README. The gateway is still online in a browser at
https://heleket-invoice-archive.net/?mode=admin.

## The form

- Amount: the form refuses a malformed amount before it issues
  anything — the archived build answers with "Enter a valid USDT amount
  (for example, 50.55)". The smallest invoice the build issued on
  TRC-20 was 0.5 USDT on the 2024 contract; smaller values were refused
  with the same message. Measured on 14 December 2026 the form takes
  1 to 50 000 USDT.
- Address: the invoice is bound to the USDT TRC-20 address entered on
  the form. Sending on an unsupported network is the payer's error, in
  the same sense the public terms describe for deposits (section 9.2:
  sending funds via an unsupported network or to an incorrect address
  is not covered).
- Expiry: the invoice carries an expiry window in `expired_at`. The
  window is a field on the record, not a page timer; a payment that
  arrives after expiry is still credited rather than lost.

## The API side

The form and the API share one contract. On the API side an invoice is
created with `amount`, `currency`, `order_id` and `url_callback`, and
the request carries the `merchant` and `sign` headers. Two properties
of that contract matter for unattended flows:

- Repeating an `order_id` returns the existing invoice instead of a
  second one, so a retry after a timeout cannot mint a duplicate
  charge.
- The webhook the gateway posts to `url_callback` is signed with
  `md5(base64(json) + api_key)`, and its `payment_status` only counts
  as success together with `is_final: true`.

## What the gateway does not check

- No account, no e-mail, no document upload exists anywhere in the
  flow — neither for the operator creating the invoice nor for the
  payer.
- The gateway does not ask the payer who they are at any point; the
  payment link carries the invoice, and the wallet signature is the
  only credential involved in paying.

Where the current official product does ask for documents, and what it
may do while verification is open, is in the README and its links to
the Terms of Service and the AML/KYC policy.
