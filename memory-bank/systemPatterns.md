# System patterns

- Pages are hand-written HTML. Shared look comes from `style.css` plus the prebuilt `tailwind-built.css`. Do not add new Tailwind utility classes; they are not generated.
- New page CSS goes in `style.css` and uses the existing color variables.
- The contact form is a plain HTML POST to `https://api.web3forms.com/submit`. It uses no JavaScript. Web3Forms redirects successful submits to `https://builtbyblinken.com/thank-you.html`.
- Spam protection is the Web3Forms `botcheck` honeypot, hidden with CSS.
- The access key is public by design and lives in a hidden field in `index.html`. It only delivers mail to the address on the Web3Forms account.
- `thank-you.html` is `noindex` and is not in `sitemap.xml`.
- Chris commits and deploys. Do not run git writes or database migrations unless he asks.
