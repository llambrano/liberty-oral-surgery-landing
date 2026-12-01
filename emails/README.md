# Lead follow-up emails (GoHighLevel)

Two emails for the wisdom teeth landing page lead flow. Leads from the consultation form go to the Vitals GoHighLevel account.

| File | When it sends | Subject | Preview text |
|---|---|---|---|
| `email1-thank-you-health-history.html` | Right after the consultation form is submitted | Next step for your wisdom teeth consultation | Complete your health history so we can schedule your appointment. |
| `email2-health-history-received.html` | After the patient submits the health history form | We received your health history | Someone from our practice will contact you soon to schedule your appointment. |

## How to use
- Paste each file's HTML into a GoHighLevel email (custom HTML / code editor).
- Merge field: `{{contact.first_name}}` (GoHighLevel contact first name).
- Email 1 button links to the health history form: `https://llambrano.github.io/liberty-health-history-form/` — update this URL if the form moves to its final address.
- Phone in both emails: new-patient tracking line (509) 822-2774 (`tel:5098222774`).
- Header logo is the Nelva logo already hosted in GoHighLevel storage.

## Previews
Desktop and phone renders are in `previews/`.

## Updates
Pull the latest from this repo; the HTML files here are the current versions.
