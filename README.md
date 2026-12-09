# Secure payment backend — not enabled yet

This starter site currently sends service enquiries to WhatsApp. It does **not** collect payments, create customer accounts, or provide an order dashboard yet.

Before enabling Paystack, configure a server-side Netlify Function that:
1. Creates a Paystack transaction using `PAYSTACK_SECRET_KEY` (never expose this key in browser code).
2. Verifies the transaction with Paystack on the server.
3. Records the verified order in a database before marking it paid.
4. Sends the customer to WhatsApp only after verification.

Do not treat a browser redirect or a screenshot of payment as proof of payment.
