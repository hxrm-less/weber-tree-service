# Weber Tree Service — preview website

A one-page website for **Weber Tree Service** (Excelsior Springs, MO), built as a **preview**. It is not the
official site yet: the page shows a "Preview" ribbon and is hidden from Google.

Everything on the page comes from the business's public Google listing (name, phone,
city, rating, reviews, hours, photos). The service list is a draft for the owner to confirm.

Planned address: https://hxrm-less.github.io/weber-tree-service/

## How to launch

1. **Confirm the content.** Edit the service list in `index.html` so it matches what the
   business really offers, then delete the "Draft service list" note and the "Preview" ribbon
   (`<div class="ribbon">`) and the "Preview built by" footer line if wanted.
2. **Let Google index it.** In `index.html`, find the comment
   `<!-- LAUNCH: delete the next line to let Google index this site -->` and delete the
   `<meta name="robots" ...>` line right below it.
3. **Connect the contact form.** At the top of the script at the bottom of `index.html`:
   - Web3Forms (free): create an access key at web3forms.com using the owner's email, then set
     `FORM_ENDPOINT = "https://api.web3forms.com/submit"` and `FORM_ACCESS_KEY = "<the key>"`.
   - or Formspree: set `FORM_ENDPOINT = "https://formspree.io/f/<form id>"` and leave the key empty.
   Until `FORM_ENDPOINT` is set, the form sends and stores nothing.
4. **Custom domain (optional).** In the GitHub repo: Settings → Pages → Custom domain. Then update
   the `canonical`, `og:url`, `og:image` and JSON-LD `url` values in `index.html` to the new domain.

## Photo credits

- `work-1.webp`: photo from the business's public Google listing (uploader not recorded). Bucket truck with its boom raised into tall trees in a fenced back yard, cut branches on the ground.
- `work-2.webp`: photo from the business's public Google listing (uploader not recorded). Worker operating a yellow stump grinder in a back yard, with wood chips and dirt around it.

## Files

- `index.html`: the whole site (CSS and JS are inline; no external requests)
- ``: WebP photos
- `photos.json`: source file, width and quality for every image

Preview built by Ibrahim Ayyad · (816) 469-2662
