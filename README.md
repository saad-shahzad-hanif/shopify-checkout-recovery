# Shopify checkout recovery

**Saad Shahzad** · n8n · Shopify Admin GraphQL · Brevo · 22 nodes

A customer leaves checkout and returns later to pay. How can a store avoid sending a reminder after the purchase? This workflow checks Shopify again just before handing the email to Brevo and records the result in an n8n Data Table.

> **Demo mode** · The workflow is inactive. The sender and recipient are placeholders. No store credentials or customer records are included.

## Follow a checkout

```mermaid
flowchart TD
 A[Manual or scheduled run] --> B[Read up to 20 checkouts]
 B --> C[Filter by age and completion]
 C --> D[Keep latest checkout per email]
 D --> E[Check log and create pending record]
 E --> F[Prepare email and recheck Shopify]
 F --> G{Still open?}
 G -->|Yes| H[Send via Brevo]
 G -->|No or unverifiable| I[Log skip]
 H --> J[Record acceptance or error]
```

| Fictional example | Expected behaviour |
|---|---|
| Checkout updated 5 minutes ago | Wait until at least 15 minutes have passed |
| Two eligible checkouts for one email | Keep the most recently updated one in this batch |
| Customer paid before the final check | Skip the reminder |
| Brevo accepts the message | Store the provider ID and timestamp. Delivery and recovered revenue remain unconfirmed |

## Preview the email

Open [sample.html](sample.html) locally in a browser. The workflow generated this example from fictional data. Its button points to a non-deliverable test domain.

> **DEVTRICA CHECK**  
> **Still thinking about it?**  
> Hi Ayesha,  
> We noticed you haven't completed your checkout yet. You can return to your checkout using the link below.  
> **Your checkout value · PKR 4,250.00**  
> Complete My Purchase

## Try it without a store

Run `node check.cjs` from this directory. The local script reads the included workflow, exercises selected JavaScript nodes with mock inputs and regenerates the sample. It makes no network requests. Only run it with trusted workflow code.

## Configure a test store

1. Import [workflow.json](workflow.json) into n8n. Keep the schedule off. Replace the store hostname in all Shopify HTTP nodes. Supply the app ID and secret through secure runtime configuration. The export targets API version 2026-10. The products query is a separate diagnostic branch.
2. Create one n8n Data Table. Use text fields for deduplication_key, checkout_id, customer_email, campaign_type, status, provider_message_id and error_message. Use a number for reminder_number and a date/time for sent_at. Reconnect all table nodes and verify row matching.
3. Connect a Brevo header credential and verified sender. Set the recipient to an inbox you control. Update the branding in Create Pending Email Record1, the node that builds the HTML.
4. Run manually with fictional checkouts. Test a paid checkout, a rejected request and a repeated run. Inspect the log before scheduling.

## Before live use

- The age filter accepts incomplete checkouts updated 15 minutes to 24 hours ago. The query reads one page only.
- The exported cooldown filter contains a timestamp but no explicit greater-than comparison. Configure sent_at after the 24-hour cutoff and test across separate runs. Do not assume a daily limit is enforced.
- Confirm consent and suppression rules, restrict recovery links to trusted store domains and verify that failures do not leave pending rows blocking retries.
- The failure branch currently writes error text into status. Separate the error message from status before reporting on failures.
- The recipient is intentionally fixed for testing. Only restore dynamic addressing after validating recipient eligibility and the full workflow.
