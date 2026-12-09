# Tech context

- Static files served by nginx. No `package.json`, framework, or server runtime in this repo.
- Web3Forms free plan: 250 submissions a month. Autoresponder is a paid feature and is not used.
- Destination address: services@bytesbyblinken.com (an alias).
- Form field names sent to Web3Forms: `name`, `email`, `Business name or website`, `What do you need?`.
- Hidden fields: `access_key`, `subject`, `from_name`, `redirect`, and the `botcheck` honeypot.
- Preview locally with a static server. A `file://` page is not a reliable Web3Forms test. The success redirect points at the live thank-you URL, so the full submit test happens after deploy.
