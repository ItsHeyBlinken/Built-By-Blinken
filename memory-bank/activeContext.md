# Active context

Contact form implementation from `builtbyblinken-contact-form-plan.md` is in the working tree and not committed.

Decisions Chris confirmed on Dec 9, 2026:

- Add Contact to the header and footer.
- Use friendly Web3Forms field names for the business and message fields.
- Change existing “48 hours” / “48-hour reply guarantee” copy to “1–2 business days” on the homepage, pricing, and templates pages.

On phones, the header stacks the logo above the links so Home, Templates, Pricing, and Contact all fit. That rule is in `style.css` under `max-width: 767px`.

Chris confirmed on Dec 9, 2026 that the live form is working and Reply on the notification goes to the visitor.

Next step is Chris’s: commit when ready. The honeypot check in Part D is still optional.
