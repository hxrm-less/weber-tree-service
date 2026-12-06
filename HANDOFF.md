# Handoff: Weber Tree Service

Live preview: https://hxrm-less.github.io/weber-tree-service/
Repo: https://github.com/hxrm-less/weber-tree-service

Plain steps for Ibrahim. Do part A for every sale. Do part B only for the $299 "own it" plan.

| Plan | Price | Who holds the site | Who holds the domain |
| --- | --- | --- | --- |
| Managed | $199 a year | Stays in the hxrm-less GitHub; you make changes | You buy it; renew it from the yearly fee |
| Own it | $299 one time | Transferred to the owner's GitHub | Bought in the owner's name |

Get paid before you remove the preview.

## A. Every sale

### 1. Confirm the content with the owner (5 min, on the phone)
- Read them the service list. In `index.html`, edit the cards under "What we can help with" so they match what the business really does, then delete the line `Draft service list — owner confirms before launch`.
- Ask for the email address where website messages should go.
- Ask what domain name they want (for example `weber-tree-service.com`).

### 2. Remove the preview parts (`index.html`)
Edit on GitHub: open the repo, click `index.html`, click the pencil icon, make the change, click **Commit changes**.
- Delete the line `<div class="ribbon" role="note">...` (the orange "Preview" bar).
- Find `<!-- LAUNCH: delete the next line to let Google index this site -->` and delete the `<meta name="robots" ...>` line right under it. Google can now index the site.
- Optional: delete the footer line `Preview built by Ibrahim Ayyad ...` (or change it to "Site by Ibrahim Ayyad").

### 3. Send the contact form to the owner's email (free)
1. Go to https://web3forms.com, enter the **owner's** email, and click Create Access Key. The key is emailed to the owner, so ask them to read it to you (or sit with them).
2. In `index.html`, near the bottom, set:
   - `const FORM_ENDPOINT = "https://api.web3forms.com/submit";`
   - `const FORM_ACCESS_KEY = "the-key-from-the-email";`
3. Commit, wait 1 minute, send a test message from your phone, and confirm the owner got it.
(Formspree works too: set `FORM_ENDPOINT` to `https://formspree.io/f/<form id>` and leave the key empty.)

### 4. Add a real domain
1. **Buy the domain.** Cloudflare Registrar, Porkbun or Namecheap all sell a `.com` for about $10–15 a year. Managed plan: buy it in your account. Own-it plan: see part B first, then buy it in the owner's name.
2. **Point the domain at GitHub.** In the registrar's DNS settings add:
   - `CNAME` record: name `www`, value `hxrm-less.github.io` (after a transfer: `<owner-username>.github.io`)
   - Four `A` records for the bare domain (name `@`): `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - If you use Cloudflare DNS, set these records to "DNS only" (grey cloud), not proxied.
3. **Tell GitHub.** Repo → **Settings** → **Pages** → **Custom domain**: type `www.theirdomain.com`, click **Save**. GitHub creates a `CNAME` file in the repo.
4. **Turn on HTTPS.** Wait until the DNS check shows a green tick (minutes to a few hours), then tick **Enforce HTTPS** on the same page.
5. **Update the links in `index.html`** from `https://hxrm-less.github.io/weber-tree-service/` to `https://www.theirdomain.com/`: the `canonical` link, `og:url`, `og:image`, and the `url` in the JSON-LD block. (Use your editor's find-and-replace.)
6. Recommended: verify the domain under your GitHub **Settings** → **Pages** → **Add a domain**, so nobody else can claim it.

### 5. Put it on Google
Ask the owner to add the new web address to their Google Business Profile (Edit profile → Contact → Website). This is the step that gets them calls from the site.

## B. Own-it plan ($299): hand everything over

1. **The owner makes a free GitHub account** at https://github.com/signup and sends you their username.
2. **Transfer the repo.** Repo → **Settings** → **General** → scroll to **Danger Zone** → **Transfer ownership** → type their username → confirm. They accept the email from GitHub. GitHub redirects the old repo link to the new one.
3. **Re-check Pages in their repo.** In their repo: **Settings** → **Pages**: source is `Deploy from a branch`, branch `main`, folder `/ (root)`; the custom domain should still be filled in. If not, type it again and Save.
4. **Update DNS** if you used the `www` CNAME: change its value from `hxrm-less.github.io` to `<their-username>.github.io`. The four `A` records stay the same.
5. **Domain in their name.** Easiest: buy the domain in an account the owner creates at the registrar (they enter their own payment details). If you already bought it in your account, use the registrar's "push domain to another account" feature (Porkbun and Namecheap have it), or give them the transfer (EPP) code so they can move it to their own registrar.
6. Send them this file and the logins checklist: GitHub account, registrar account, Web3Forms key (emailed to them). After this they own and pay for everything; changes after handoff are a new job.

## Facts on this site (receipts rule)
Everything comes from the public Google listing: name, phone, city, rating, review count, review text, hours and photos. The service list is a draft until the owner confirms it. Prices are never shown on the site.
