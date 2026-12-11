Connect Stripe to help Captain check customer payments, invoices, and subscriptions, and refund a payment within limits you set.

## Setup

Create a Stripe restricted API key with read access to Customers, Payment Intents, Charges, Invoices, and Subscriptions. Enter the key when installing.

To use Refund Payment, also give the key write access to Refunds. The other tools work with a read-only key.

## Tools

- **Find Customers by Email:** Find the customers for the customer's verified email address, ignoring case. Returns the customer ID the other tools need.
- **List Payments:** Check a customer's 10 most recent payments, including decline reasons, refunds, card details, and receipt links.
- **List Invoices:** Check a customer's 10 most recent finalized invoices, amounts due, and links to view, pay, or download them. Draft invoices are left out.
- **List Subscriptions:** Check a customer's subscriptions, including canceled ones, with plan, price, renewal date, trial, and cancellation status.
- **Refund Payment:** Refund one of the customer's own successful payments in full, after Chatwoot checks the refund limits below against Stripe's current data. It is installed turned off.

Start with Find Customers by Email, then use the customer ID with the list tools. Refund Payment takes a payment that List Payments found.

## Refund limits

Refund Payment refuses every refund until you set all four limits on the tool in Chatwoot:

- `max_payment_age_days`: the oldest payment that can be refunded, in days.
- `max_refund_amount`: the largest payment that can be refunded, in the currency's smallest unit. For example, 5000 is 50.00 USD, but 5000 JPY, because yen has no smaller unit. The same number applies to every currency.
- `max_refunds_in_period`: how many refunded payments a customer can have in the period before Captain stops refunding.
- `refund_period_days`: the period for that count, in days.

When a limit is not met, Captain does not refund and offers to hand the conversation to a support agent. Chatwoot sends each refund with an idempotency key, so a retry in the same conversation does not refund twice.

## Notes

- Every tool runs only after the customer verifies their email with a one-time code in the conversation. Find Customers by Email always uses that verified email.
- These tools set `Stripe-Version: 2026-08-26.dahlia` for all requests, so responses have the same shape regardless of your account's default API version.
- The refund count looks at charges created in the last `refund_period_days + max_payment_age_days` days and counts those with any refund. It uses the charge date, not the refund date, so it can count an older refund and refuse a refund your limits would allow. It never allows more refunds than your limit. It reads up to 100 charges for each customer.
- Customer search uses the Stripe Search API. Stripe does not offer search to businesses in India, and new or updated customers can take up to a minute to appear.
