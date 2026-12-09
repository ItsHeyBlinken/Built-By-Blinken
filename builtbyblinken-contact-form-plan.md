# builtbyblinken.com Contact Form: Implementation Brief for Cursor

**Repo:** ItsHeyBlinken/Built-By-Blinken · **Site:** https://builtbyblinken.com
**Prepared by:** Marcus (Dev Team Manager), Wed Dec 9, 2026 (CT)
**Status:** Plan only. Nothing in the repo has been changed: no branches, commits, or PRs. Chris builds this himself in Cursor.
**Changelog**
- **Dec 9, 2026 (v2):** (1) The four form fields now match the details asked for in the site's email template: Name, Email, "Business name or website" (optional), and "What do you need?" with the placeholder "What you sell or do, what you're looking for, and any timeline or deadline". The "Prefer email?" link opens the existing email template, unchanged. (2) Chris corrected the destination address to **services@bytesbyblinken.com**. Every address in this doc is now services@: submissions, the Web3Forms account and verification step, and the "Prefer email?" link. (3) services@ is an email alias, and a note on that is added in Part B. (4) Folded in the defaults Chris didn't object to: no auto-reply (the on-page success copy says "within 1–2 business days"), remove the JSON-LD `telephone` line and the "talk on the phone first" line in the `pricing.html` mailto links, and keep the 555 numbers in the sample templates.
- **Dec 9, 2026 (v3):** Chris chose a **redirect-only flow**. The form is now a plain HTML POST to Web3Forms with the hidden `redirect` field pointing to `https://builtbyblinken.com/thank-you.html`, so every visitor lands on the thank-you page after a successful submit. Removed: the fetch/JS submit handler, `js/contact-form.js`, the time-to-submit check (it needed JS), the custom JS validation and its error elements, the aria-live status line, and `novalidate`. Kept: the `botcheck` honeypot and HTML5 validation (`required`, `type="email"`, `minlength`, `maxlength`). `thank-you.html` is now required, not optional. A failed submission shows Web3Forms' own error page.

**Context checked:** Memory Bank (Bot Drive, last updated Dec 7, 2026), read-only. Repo read at commit `05e440f` (Oct 26, 2026). The live homepage is byte-identical to the repo's `index.html`.

> How to use this: paste this whole file into Cursor. Do the **one-time setup (Part B)** first so you have the Web3Forms access key. Then work through the **Cursor steps (Part C)** in order, and finish with the **manual test checklist (Part D)**.

---

## Part A: Summary, hosting findings, and options

### A1. Summary and recommendation

**Recommendation: Web3Forms, free plan.** The form posts straight from the browser to `https://api.web3forms.com/submit`, and Web3Forms emails each submission to **services@bytesbyblinken.com** (an alias; see Part B). After a successful submit, Web3Forms redirects every visitor to the site's own thank-you page (`thank-you.html`). The form uses no JavaScript.

Why:
- **The site is static HTML with no server.** A hosted form service is the only free option that needs no new server code, container, or hosting change.
- **It's free and has enough room.** The free plan allows 250 submissions a month, five times Formspree's or Basin's 50.
- **The key is meant to be public.** Web3Forms designs its access key to sit in client-side HTML, and it can only send to the email address linked to it.
- **It fits the page well.** It has a built-in honeypot (`botcheck`) and a custom redirect after a plain HTML submit, which is the flow Chris chose (v3). Its Reply-To is free, so you can hit Reply in the notification email and answer the visitor directly.
- **One gap: auto-reply isn't free on Web3Forms.** It's a Pro feature. FormSubmit.co is the only option in this comparison with a free auto-reply, but it only works with a normal full-page form post (no AJAX/fetch), and that post goes through a Google reCAPTCHA page. See A3 and A4.

### A2. How the site is built and hosted (evidence)

| Question | Finding | Evidence |
|---|---|---|
| Framework / build | Plain static HTML + CSS, a little vanilla JS. No framework, no build step, no `package.json` | `README.md` ("A static site built with HTML, CSS, and a small amount of JavaScript, with no build step or server-side code"); repo root has only `index.html`, `pricing.html`, `templates.html`, `style.css`, `tailwind-built.css`, `pricing.css`, `images/`, `Site Templates/`, `robots.txt`, `sitemap.xml` |
| Server-side runtime | None. No server code, API routes, or functions | No `package.json`, `Dockerfile`, `docker-compose`, `nginx.conf`, `netlify.toml`, `vercel.json`, `CNAME`, or `.github/workflows` in the repo tree |
| Web server | nginx 1.31.6 | `curl -I https://builtbyblinken.com` returns `server: nginx/1.31.6`, HTTP/2, `alt-svc: h3` |
| Host | Hostinger. The A record is `168.231.66.214`, which is in Hostinger's range (rdap: HOSTINGER-HOSTING). Nameservers are `ns1/ns2.dns-parking.com` (Hostinger) | DNS lookup via dns.google; rdap.org |
| Coolify / VPS | **Unverified.** The Memory Bank says "Chris's personal VPS hosts the live and testing sites (Docker and Coolify)." The DNS result points to Hostinger. The server could be a Hostinger VPS running Coolify, or Hostinger's own hosting. It doesn't change the plan, because either way the site is served as static files by nginx | Memory Bank section 5 (Hosting) |
| CSP / security headers | **None.** No `Content-Security-Policy` response header and no CSP `<meta>` in `index.html`, `pricing.html`, or `templates.html`. The page already loads third-party scripts inline (GA gtag, JSON-LD), Font Awesome from cdnjs, and Google Fonts via `@import` in `style.css` | `curl -I`; grep of the three HTML files and `style.css` |
| Email for bytesbyblinken.com | Hostinger Mail (MX `mx1/mx2.hostinger.com`, SPF `include:_spf.mail.hostinger.com`) | DNS lookup |
| Recent Work section | `<section id="recent-work">` in `index.html`, lines **270–316**. It ends at line 316, just before `<!-- =================== WHY WORK WITH US =================== -->` (line 318) | `index.html` |
| Existing contact form | None on the main site's three pages | grep for `<form` finds forms only inside `Site Templates/` |

**What this means for the form:** options that need a server route (sending through Gmail SMTP or Resend) don't fit without adding a new backend. Netlify Forms doesn't apply, because the site isn't on Netlify.

### A3. Comparison of free options

Provider limits were checked Dec 9, 2026 on each provider's official pricing or docs page, linked in the last column.

| Option | Free submissions / month | Free auto-reply to sender? | Key safe in client-side HTML? | Needs JS? | CSP impact (none today) | Fits this hosting? |
|---|---|---|---|---|---|---|
| **Web3Forms (recommended)** | 250 | **No.** Autoresponder is Pro only | **Yes.** The access key is designed to be public and only delivers to the linked email. Restricting it to a domain is Pro | No. Works as a plain HTML POST with a redirect to a thank-you page | If a CSP is added later: `form-action https://api.web3forms.com` | Yes |
| FormSubmit.co | No published limit ("free", no account needed) | **Yes**, with `_autoresponse`, but **not** with AJAX/fetch, and only with reCAPTCHA on | The endpoint contains your email, unless you swap in the random alias FormSubmit gives you after activation | No | `form-action https://formsubmit.co`; `connect-src` if using AJAX | Yes, but the free auto-reply means leaving the page (full-page POST through a reCAPTCHA page) |
| Formspree | 50 | No. Paid (Professional) only | Form ID in the URL is public by design | No | `connect-src`/`form-action https://formspree.io` | Yes, but the limit is low |
| Basin | 50 | No. Paid (Growth) only | Public endpoint | No | `*.usebasin.com` | Yes, but the limit is low |
| Forminit (formerly Getform) | 100 (the pricing page also says 250 in one place, so the number is **unverified**) | No. Paid (Pro) only | Public endpoint | No | `forminit.com` | Yes |
| Netlify Forms | n/a | n/a | n/a | n/a | n/a | **No.** The site isn't on Netlify |
| Own server route + Gmail SMTP or Resend free (3,000/mo, 100/day) | Resend free: 3,000 emails/mo | Yes, you'd code it | n/a (server-side secret) | No | Same origin | **No, not without new infrastructure.** The site has no server runtime, so this means adding a backend service or container. It's more to maintain and isn't justified for a contact form |

**Sources:**
- Web3Forms pricing: https://web3forms.com/pricing (Free: 250/month; Autoresponders listed under Pro)
- Web3Forms autoresponder: https://docs.web3forms.com/getting-started/pro-features/autoresponder ("This is a PRO feature")
- Web3Forms honeypot: https://docs.web3forms.com/getting-started/customizations/spam-protection/spam-protection (`botcheck` checkbox)
- Web3Forms AJAX example: https://docs.web3forms.com/getting-started/examples/ajax-contact-form-using-javascript
- Web3Forms FAQ (access key is public): https://docs.web3forms.com/getting-started/faq
- Web3Forms Reply-To: https://docs.web3forms.com/getting-started/customizations/custom-reply-to
- Formspree plans: https://formspree.io/plans/ (Free 50/month; Autoresponses from Professional)
- FormSubmit: https://formsubmit.co/ ("_autoresponse won't work with forms that are disabled reCAPTCHA and forms that are submitting through AJAX")
- Basin: https://usebasin.com/pricing and https://docs.usebasin.com/plan-comparison/ (Free 50/month; autoresponse from Growth)
- Forminit: https://forminit.com/pricing/
- Resend: https://resend.com/pricing

### A4. Decisions (settled defaults; Chris didn't object)

1. **Auto-reply to the sender: none.** Web3Forms' autoresponder is Pro only, so there's no automatic reply. The thank-you page tells the visitor Chris will reply within 1–2 business days. FormSubmit.co has a free auto-reply, but it requires a full-page POST through a Google reCAPTCHA page, so it isn't used.
2. **Where to put the form:** a new contact section **directly after Recent Work** (between `index.html` line 316 and line 318).
3. **Phone wording:** remove the JSON-LD `"telephone": "Contact via email"` line (`index.html:54`) and the "If you'd rather talk on the phone first, say so here." line in the `pricing.html` mailto links (lines 164 and 253). See C9.
4. **Sample templates:** keep the fake 555 numbers in `Site Templates/`. They're demo content for client sites.
5. **Destination email:** **services@bytesbyblinken.com**, which Chris confirmed. It's an email alias. The "Prefer email?" fallback link also uses services@.
6. **Fields (Chris, Dec 9):** the form asks for the same details as the site's email template, in four fields. See C3.
7. **After submit (v3):** redirect-only. Every visitor goes to `thank-you.html` after a successful submit. There's no inline success message and no JavaScript.

---

## Part B: One-time setup you do (outside Cursor)

1. **Create a free Web3Forms account** at https://web3forms.com using **services@bytesbyblinken.com**. There's no credit card. Bots don't sign up for accounts, so this step is yours.
2. **Verify the email** by clicking the link Web3Forms sends to services@.
   - **services@ is an email alias.** Web3Forms' access-key email, its verification email, and later every submission notification, arrives in whatever inbox the alias forwards to. Check that inbox, including its Spam folder.
3. **Copy the Access Key** from the email Web3Forms sends, or from the dashboard if you create one. It's safe to put in the page HTML (see A3).
4. **Optional dashboard settings:**
   - Set the notification subject to something like `New builtbyblinken.com contact form message`. The form also sends a hidden `subject` field (C3).
   - Set the From Name to `BytesByBlinken Media`.
5. **Env vars / server config: none.** The site is static, so there's nothing to set in Coolify or nginx. The access key goes in one hidden input in `index.html`.
6. **CSP / headers: no change needed.** The site sends no CSP today. If you add one later, include `form-action 'self' https://api.web3forms.com;`, because the form posts to Web3Forms. No `connect-src` entry is needed, because the form doesn't use fetch.
7. **Spam-folder check:** after the first test submission, check the inbox that the services@ alias forwards to, including its Spam folder. If the notification landed there, mark it "Not spam."

---

## Part C: Cursor-ready steps

> Cursor: this is a static site. Add no build step, framework, or server code. The contact form uses **no JavaScript at all**: don't create `js/contact-form.js` and don't add an inline `<script>`. Put all new CSS in `style.css`. Don't use new Tailwind utility classes, because `tailwind-built.css` is a prebuilt file and new classes won't exist in it. Match existing classes where they already exist.

### C1. Files to create or edit

| File | Action |
|---|---|
| `index.html` | **Edit.** Add the contact section after Recent Work (after line 316). No script tag |
| `style.css` | **Edit.** Add form styles at the end, using the existing CSS variables |
| `thank-you.html` | **Create (required).** The thank-you page every visitor lands on after a successful submit. Use `noindex` (C11) |
| `index.html` line 54 | **Edit.** Remove the JSON-LD `"telephone": "Contact via email",` line (see C9) |
| `pricing.html` lines 164 and 253 | **Edit.** Remove "If you'd rather talk on the phone first, say so here." from the mailto body, along with its surrounding `%0A%0A` blank-line spacing (see C9) |

### C2. Placement

Insert the new section **between the end of the Recent Work section and the "Why work with us" comment**:

```html
        </section>   <!-- end of #recent-work (index.html line 316) -->

        <!-- =================== CONTACT FORM (new) =================== -->
        ...new section here...

        <!-- =================== WHY WORK WITH US =================== -->
```

Section numbering: Recent Work is "02". Give the new section the eyebrow **"Contact"**, with no number, the same way the About section does. Don't renumber "03 · Why work with us" and the later sections.

### C3. Markup

**Fields, matched to the site's email template**

The homepage email links (`index.html` lines 140 and 537) open this template in the visitor's email app:

```
Hi,

Please share a few details so I can reply with next steps:

- Business name:
- What you sell or do:
- Timeline or deadline (if any):
- Link to your current site or social (if you have one):

Thanks!
```

The form covers the same details with four fields:

| # | Form field (label) | Required | `name` sent to Web3Forms | Covers this from the email template |
|---|---|---|---|---|
| 1 | Name | Yes | `name` | (who is writing) |
| 2 | Email | Yes | `email` | (how to reply; Web3Forms also uses it for Reply-To) |
| 3 | Business name or website | No | `business` | "Business name" and "Link to your current site or social" |
| 4 | What do you need? | Yes | `message` | "What you sell or do" and "Timeline or deadline (if any)". Placeholder: "What you sell or do, what you're looking for, and any timeline or deadline" |

The `name` attribute is what Web3Forms uses as the field label in the notification email, so the email will list `name`, `email`, `business`, and `message`. To get friendlier labels there, you can use `name="Business name or website"` and `name="What do you need?"` instead. Both work.

```html
<!-- =================== CONTACT FORM =================== -->
<section id="contact" class="py-16 md:py-20 border-t border-white/10" aria-labelledby="contact-heading">
    <div class="text-center mb-10 md:mb-12 max-w-3xl mx-auto">
        <span class="eyebrow eyebrow-center justify-center">Contact</span>
        <h2 id="contact-heading" class="font-display text-3xl md:text-4xl lg:text-5xl text-light mt-4 leading-tight font-semibold">
            Tell us what you need for <span class="text-accent">your business</span>.
        </h2>
        <p class="text-muted mt-5 text-base md:text-lg leading-relaxed">
            Send a short note. We reply by email within 1–2 business days.
        </p>
    </div>

    <form id="contact-form" class="contact-form" action="https://api.web3forms.com/submit" method="POST">
        <!-- Web3Forms -->
        <input type="hidden" name="access_key" value="YOUR_WEB3FORMS_ACCESS_KEY">
        <input type="hidden" name="subject" value="New builtbyblinken.com contact form message">
        <input type="hidden" name="from_name" value="builtbyblinken.com contact form">
        <!-- After a successful submit, Web3Forms redirects every visitor here. Must be a full https:// URL -->
        <input type="hidden" name="redirect" value="https://builtbyblinken.com/thank-you.html">

        <!-- Honeypot (Web3Forms botcheck). Must stay empty. -->
        <div class="contact-hp" aria-hidden="true">
            <label for="contact-botcheck">Leave this field empty</label>
            <input type="checkbox" id="contact-botcheck" name="botcheck" tabindex="-1" autocomplete="off">
        </div>

        <div class="contact-field">
            <label for="contact-name">Name <span class="contact-required" aria-hidden="true">*</span></label>
            <input type="text" id="contact-name" name="name" autocomplete="name" required
                   minlength="2" maxlength="100">
        </div>

        <div class="contact-field">
            <label for="contact-email">Email <span class="contact-required" aria-hidden="true">*</span></label>
            <input type="email" id="contact-email" name="email" autocomplete="email" inputmode="email" required
                   maxlength="254">
        </div>

        <div class="contact-field">
            <label for="contact-business">Business name or website <span class="contact-optional">(optional)</span></label>
            <input type="text" id="contact-business" name="business" autocomplete="organization" maxlength="200">
        </div>

        <div class="contact-field">
            <label for="contact-message">What do you need? <span class="contact-required" aria-hidden="true">*</span></label>
            <textarea id="contact-message" name="message" rows="5" required
                      minlength="10" maxlength="2000"
                      placeholder="What you sell or do, what you're looking for, and any timeline or deadline"></textarea>
        </div>

        <button type="submit" class="btn-cta contact-submit">Send message</button>

        <p class="contact-privacy text-muted text-sm">
            We'll only use your details to reply to your message. Prefer email?
            <a href="mailto:services@bytesbyblinken.com?subject=Website%20help%20for%20%5BYour%20Business%20Name%5D&body=Hi%2C%0A%0APlease%20share%20a%20few%20details%20so%20I%20can%20reply%20with%20next%20steps%3A%0A%0A-%20Business%20name%3A%20%0A-%20What%20you%20sell%20or%20do%3A%20%0A-%20Timeline%20or%20deadline%20%28if%20any%29%3A%20%0A-%20Link%20to%20your%20current%20site%20or%20social%20%28if%20you%20have%20one%29%3A%20%0A%0AThanks%21" class="text-accent hover:text-highlight transition-colors">services@bytesbyblinken.com</a>
        </p>
    </form>
</section>
```

**Accessibility notes**
- Every field has a visible `<label for>`. Don't rely on placeholders.
- Required fields are marked with `*` plus the HTML `required` attribute. The `*` is `aria-hidden`, so screen readers use `required` instead.
- **Validation messages:** the browser's built-in HTML5 messages appear when a required field is empty or the email is invalid. Screen readers announce these, and the browser moves focus to the first invalid field. Don't add `novalidate`.
- The honeypot wrapper is `aria-hidden="true"` and the input is `tabindex="-1"`, so keyboard and screen-reader users never reach it.
- **Placeholder:** the placeholder on "What do you need?" is only a hint. The visible label stays, because placeholders disappear while typing and some screen readers skip them.
- **Prefer email? link:** the `href` is copied exactly from the homepage email button (`index.html` line 140). It opens the same template, with the same subject and body. Don't change it.
- Keep a visible focus ring on inputs and the button. Use the site's indigo accent (`--accent-color: #6366F1`).

### C4. Validation rules (HTML5, no JavaScript)

The browser checks these before the form is sent. If a field fails, the browser shows its own message bubble and doesn't submit.

| Field | Required | HTML5 attributes | What the browser checks |
|---|---|---|---|
| Name | Yes | `required minlength="2" maxlength="100"` | Not empty; at least 2 characters; stops at 100 |
| Email | Yes | `type="email" required maxlength="254"` | Not empty; looks like an email address |
| Business name or website (`business`) | No | `maxlength="200"` | Nothing. Free text: a business name, a URL, or a social handle |
| What do you need? (`message`) | Yes | `required minlength="10" maxlength="2000"` | Not empty; at least 10 characters; stops at 2000 |

- The wording of the validation bubbles comes from the browser and differs between Chrome, Safari, and Firefox. The plan doesn't customize it.
- If a visitor turns off browser validation, Web3Forms still receives the submission and emails it.

### C5. Spam protection

1. **Honeypot (kept):** the `botcheck` checkbox, which is Web3Forms' documented honeypot. It's hidden with CSS (`.contact-hp`), `aria-hidden="true"` on its wrapper, and `tabindex="-1"`. If a bot checks it, Web3Forms drops the submission. This is checked on Web3Forms' side, so it works without JavaScript.
2. **Web3Forms' server-side spam check:** Web3Forms says it runs a server-side spam check on every submission (https://docs.web3forms.com/getting-started/customizations/spam-protection).
3. **Time-to-submit check: removed.** It needed JavaScript to record when the page loaded. Web3Forms documents no time-based field, so there's no no-JS version.
4. If spam becomes a problem, hCaptcha is free on Web3Forms, but it adds a third-party script. Only add it if needed. Web3Forms marks its honeypot as "deprecated" and less effective against advanced bots.

### C6. Submit behavior (plain HTML POST, then redirect)

1. The visitor clicks **Send message**. The browser runs the HTML5 checks (C4). If a field fails, the browser shows its message and nothing is sent.
2. If the fields pass, the browser sends a normal form POST to `https://api.web3forms.com/submit`. The page leaves the site briefly.
3. **Success:** Web3Forms emails the submission to services@ (the alias) and sends the visitor to `https://builtbyblinken.com/thank-you.html` (the hidden `redirect` field). The redirect URL must be the full `https://` URL, not a relative path (https://docs.web3forms.com/getting-started/customizations/redirection).
4. **Failure** (for example an invalid access key, or the monthly limit is reached): **the visitor sees Web3Forms' own error page**, not a page on builtbyblinken.com. The plan doesn't customize that page.
5. There's no JavaScript in this flow: no fetch, no loading state, and no inline success or error messages.

**Thank-you URL check:** the site's pages are named with `.html` (`pricing.html`, `templates.html`), and internal links and `sitemap.xml` use the `.html` form. So the file is `thank-you.html` in the repo root, and the redirect is `https://builtbyblinken.com/thank-you.html`. The live server also serves `pricing.html` at `/pricing` (checked Dec 9, 2026), but the plan uses the `.html` URL to match the rest of the site.

### C7. States and exact copy

| State | What the visitor sees |
|---|---|
| Idle | The form, with the "Send message" button |
| Validation error | The browser's built-in message on the first invalid field. Nothing is sent |
| Success | The visitor is redirected to `thank-you.html`: "Thanks! Your message was sent." / "Chris will reply within 1–2 business days." / "Back to home" link (C11) |
| Failure at Web3Forms | Web3Forms' own error page |

There's no inline status line on the form anymore.

### C8. Auto-reply to the sender

- **Web3Forms free: not available.** Autoresponder is Pro only (https://docs.web3forms.com/getting-started/pro-features/autoresponder).
- **Settled: no auto-reply.** The thank-you page gives the "1–2 business days" promise instead (A4, item 1).
- **Existing site copy says "48 hours"** (for example `index.html` lines 14, 25, 150, 332, 523, and 546). "1–2 business days" and "48 hours" can disagree over a weekend. Chris may want to align the wording. This is optional.

### C9. Phone: what exists and what to remove

**The main site (index, pricing, templates) has no phone number and no `tel:` link.** These are the related lines:

| File:line | Content | Suggested action |
|---|---|---|
| `index.html:54` | JSON-LD `"telephone": "Contact via email",` | **Remove the line** (settled). It isn't a real phone number, and a non-numeric `telephone` value is invalid structured data |
| `pricing.html:164` and `pricing.html:253` | mailto body includes "If you'd rather talk on the phone first, say so here." | **Remove the sentence** (settled), along with the blank line before it. Leave the rest of that mailto unchanged |
| `index.html:478`, `pricing.html:154` | "click-to-call" listed as a feature of *client* sites | Keep (it describes client sites), unless Chris wants it gone |
| `index.html:488`, `508`; `pricing.html:175`, `223` | "phone number" as an example of small client updates | Keep (same reason) |

**Sample templates (`Site Templates/`) contain fake 555 phone numbers and `tel:` links**, for example:
- `Site Templates/MedCare/medcare.html:24, 291` and `request-appointment.html:22, 145` (`tel:+15551234567`)
- `Site Templates/1 Automotive Repair/automotive-repair.html:148, 227`
- `Site Templates/2 Handyman/handyman-services.html:148, 227`
- `Site Templates/3 House Cleaning/house-cleaning.html:148, 227`
- `Site Templates/4 Landscaping/landscaping-lawn-care.html:148, 227`
- `Site Templates/5 Real Estate/real-estate-agent.html:206, 286`
- `Site Templates/6 Dream Weddings/Example.html:191`
- `Site Templates/ColorCraft/index.html:370`, `Pixel Perfect/index.html:248`, `EduConnect/index.html:184`, `OceanBreeze/index.html:323, 422`
- `Site Templates/LexCounsel/index.html:352, 470`, `FinConsult/index.html:311, 429`, `Vinyl Vault/index.html:393`

These are demo layouts, and the README says they're "sample layouts, not client work." **Keep them** (settled default, A4 item 4).

**`pricing.html` mailto change (lines 164 and 253).** The current decoded body is:

```
Hi,

I'm interested in the Website Starter ($250 setup + $50/month).

- Business name: 
- What you do: 
- Service area: 
- Current website or social (if any): 

If you'd rather talk on the phone first, say so here.

Thanks!
```

After the change:

```
Hi,

I'm interested in the Website Starter ($250 setup + $50/month).

- Business name: 
- What you do: 
- Service area: 
- Current website or social (if any): 

Thanks!
```

In the encoded `href`, delete `%0A%0AIf%20you%27d%20rather%20talk%20on%20the%20phone%20first%2C%20say%20so%20here.` (one occurrence in each link), which leaves `%0A%0AThanks%21` at the end. Don't touch the homepage email template (`index.html` lines 140 and 537).

**The new form must not include any phone field.** None is in the C3 markup.

### C10. Styling (match the site)

The site is dark: `--primary-color #111827`, `--secondary-color #1F2937`, `--accent-color #6366F1`, `--highlight-color #818CF8`, `--muted-color #9CA3AF`, `--light-color #F9FAFB`. Headings use Fraunces, body text uses Inter, and cards use `--border-radius: 12px`. The final CTA panel uses `bg-gradient-soft bg-secondary/50 rounded-3xl … border border-accent/20`. Add to the end of `style.css`:

```css
/* ===== Contact form ===== */
.contact-form {
    max-width: 42rem;
    margin: 0 auto;
    padding: 2rem;
    border-radius: 1.5rem;               /* matches rounded-3xl CTA panel */
    background-color: rgba(31, 41, 55, 0.5);
    border: 1px solid rgba(99, 102, 241, 0.2);
    box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.2);
}
.contact-field { margin-bottom: 1.25rem; }
.contact-field label {
    display: block;
    margin-bottom: 0.4rem;
    font-weight: 500;
    color: var(--light-color);
}
.contact-optional { color: var(--muted-color); font-weight: 400; font-size: 0.875rem; }
.contact-required { color: var(--highlight-color); }
.contact-field input,
.contact-field textarea {
    width: 100%;
    padding: 0.8rem 1rem;
    border-radius: var(--border-radius);
    background-color: var(--primary-color);
    color: var(--text-light);
    border: 1px solid rgba(255, 255, 255, 0.12);
    font: inherit;
    transition: border-color 0.2s ease, box-shadow 0.2s ease;
}
.contact-field textarea { resize: vertical; min-height: 8rem; }
.contact-field textarea::placeholder { color: var(--muted-color); opacity: 1; }
.contact-field input:focus-visible,
.contact-field textarea:focus-visible,
.contact-submit:focus-visible {
    outline: none;
    border-color: var(--accent-color);
    box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.45);
}
.contact-submit { width: 100%; }
.contact-privacy { margin-top: 1rem; text-align: center; }
/* Honeypot: visually hidden but still in the DOM */
.contact-hp {
    position: absolute !important;
    left: -10000px !important;
    width: 1px; height: 1px; overflow: hidden;
}
@media (min-width: 640px) { .contact-submit { width: auto; } }
```

Mobile: the form is single-column at every width. On phones the submit button is full width, and from 640px up it sizes to its label.

### C11. Thank-you page (required)

Create `thank-you.html` in the repo root. Copy the `<head>`, nav, and footer from `index.html`, set `<title>Thank you | BytesByBlinken Media</title>`, add `<meta name="robots" content="noindex">`, and use this body:

```html
<main class="container mx-auto px-4 pt-24 md:pt-28 flex-grow">
    <section class="py-16 md:py-20 text-center">
        <h1 class="font-display text-3xl md:text-4xl text-light font-semibold">Thanks! Your message was sent.</h1>
        <p class="text-muted mt-5 text-base md:text-lg">Chris will reply within 1–2 business days.</p>
        <a href="./index.html" class="btn-ghost mt-8"><span>Back to home</span></a>
    </section>
</main>
```

Don't add `thank-you.html` to `sitemap.xml`.

### C12. Optional links to the form

- Add `Contact` → `./index.html#contact` (or `#contact` on the homepage) to the header and footer nav. Optional.
- The hero's "See recent work" link (`href="#recent-work"`) stays as it is.

---

## Part D: Manual test checklist

Run locally, then again on the live site after deploy. Chris deploys. A local `file://` page may not be accepted by Web3Forms, and the redirect points to the live thank-you URL, so do the submit tests on the live site or a deployed preview. **(Unverified: whether Web3Forms accepts submissions from localhost.)**

- [ ] **Placement:** the form appears directly after Recent Work and before "Why work with us", and the layout matches the dark indigo style.
- [ ] **Fields:** there are exactly four: Name, Email, "Business name or website" (optional), and "What do you need?". The "What do you need?" placeholder reads "What you sell or do, what you're looking for, and any timeline or deadline".
- [ ] **No JavaScript:** view the page source and confirm there's no `contact-form.js`, no inline submit script, no `novalidate`, and no aria-live status line.
- [ ] **Happy path / redirect:** fill in name, email, and "What do you need?", then submit. The browser goes to Web3Forms and then lands on `https://builtbyblinken.com/thank-you.html`.
- [ ] **Thank-you page:** it shows "Thanks! Your message was sent.", "Chris will reply within 1–2 business days.", and a "Back to home" link that goes to the homepage. The page source has `<meta name="robots" content="noindex">`.
- [ ] **Email received:** the notification arrives through **services@bytesbyblinken.com**, and shows name, email, business (if given), and the message.
- [ ] **Alias forwarding:** services@ is an alias. Confirm the Web3Forms notification lands in the inbox the alias forwards to, and check that inbox's Spam folder too. Also confirm the Web3Forms access-key email arrived there during setup.
- [ ] **Reply-To:** in that notification, click Reply. It should address the visitor's email.
- [ ] **Auto-reply:** N/A. There's no auto-reply (settled). The thank-you page covers the "1–2 business days" promise.
- [ ] **Validation, empty:** submit with everything empty. The browser shows its message on Name, nothing is sent, and the page doesn't change.
- [ ] **Validation, email:** try `abc`, `a@b`, and `a@b.c`. Each is rejected by the browser. A valid address is accepted.
- [ ] **Validation, message length:** 9 characters is rejected; 10 is accepted.
- [ ] **Optional field:** submitting without "Business name or website" works. Also try it with a business name, a URL, and a social handle. Each is accepted and shows in the notification.
- [ ] **Max lengths:** you can't type past 100 (name), 254 (email), 200 (business), or 2000 (message).
- [ ] **Honeypot:** in DevTools, check the hidden `botcheck` box (or remove its hiding CSS first) and submit. **No email arrives.** Note what page the browser lands on (see Part E).
- [ ] **Web3Forms error:** temporarily change the access key to an invalid value and submit. The visitor sees Web3Forms' own error page. Restore the real key afterwards.
- [ ] **Mobile:** at 375px wide, the fields and button are full width, nothing overflows sideways, and inputs are at least 16px font (so iOS doesn't zoom). Check the thank-you page at 375px too.
- [ ] **Keyboard-only:** Tab moves through Name → Email → Business → Message → Send, never into the honeypot. Every stop has a visible focus ring. Enter submits.
- [ ] **Screen reader (optional):** the browser's validation message is announced.
- [ ] **Prefer email? link:** click it. It opens the existing email template to services@ with the subject "Website help for [Your Business Name]" and the same body as the homepage email button.
- [ ] **No phone:** view the page source of the new section and confirm there's no phone field, no `tel:` link, and no phone number. Confirm the JSON-LD `telephone` line is gone from `index.html`, and that the `pricing.html` mailto links no longer say "talk on the phone first".
- [ ] **Console:** no JS errors.
- [ ] **Other pages:** `templates.html` is unchanged. `pricing.html` differs only by the removed "talk on the phone first" line in its two mailto links.

---

## Part E: Unverified items

1. **Whether Coolify serves this site.** The Memory Bank says Chris's VPS runs Coolify. DNS and IP point to Hostinger. The repo has no Dockerfile or Coolify config. This doesn't change the plan.
2. **Forminit (Getform) free limit.** Its pricing page says both 250 and 100 submissions a month.
3. **FormSubmit limits and uptime.** FormSubmit publishes no quota or uptime commitment, and its own docs mention occasional "technical limitations" for bot filtering.
4. **What the browser shows when the honeypot is triggered.** Web3Forms drops the submission, but its docs don't say whether a plain HTML POST is then redirected to the thank-you page or shown an error. A live test will show it.
5. **Deliverability into the inbox that the services@ alias forwards to.** Only a live test (Part D) can confirm it.
6. **What Web3Forms' own error page looks like** for a plain HTML POST (invalid key, limit reached). Not checked.
