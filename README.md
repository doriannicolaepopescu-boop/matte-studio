# Matte Studio link-in-bio page

One static page: `index.html` plus the `assets/` folder. No build step. To preview it, open `index.html` in a browser.

Live at https://doriannicolaepopescu-boop.github.io/matte-studio/

## Service links

The three cards at the top (website audit, AI receptionist, portfolio) take their addresses from `SERVICE_URLS`, at the start of the script in `index.html`, as `[English, Romanian]`. The page adds `utm_source=linkinbio`. When the pages move, change them there. The same addresses are also in the cards' `href`, used only when JavaScript is off.

## Contact link

The "Message us" link in the Services section uses `CONTACT_URL`, at the start of the script in `index.html`. The email address in the footer is separate, so change both if it changes. If `CONTACT_URL` is empty, the link hides and the section asks people to message the profile they came from.

## Add a product

1. Put its cover in `assets/`. Use a 1200x675 image (950x800 for wall art) so the cards line up. WebP keeps the page fast; JPG also works.
2. In `index.html`, find `PRODUCTS`, copy one `{ ... }` block, paste it after another one (keep a comma between blocks) and change the values. Set `price` to the full price: the page works out the discounted one.
3. Open the page, click the new button and check that Gumroad shows the discount. If the code doesn't cover that product, set `code: ""`.

For a product sold only on Etsy, use `group: "etsy-3d"` (3D printed), `"etsy-business"` (small businesses and makers) or `"etsy"` (printables), put the listing number in `etsy` instead of `link`, give the price in EUR and leave `code: ""`. Use a 1200x900 cover. The text above that group and the footer say that only the 3D printed items are shipped, so change both if you add another kind of physical product.

## Mărțișoare for companies

`martisoare-firme/index.html` is a separate Romanian page (images in `assets/martisoare/`). Prices appear in the hero, the table, the meta description, the `og:description` and the JSON-LD block, and on the card in the main `index.html`, so change them together. The last order day, 12 February 2027, is in the text and in the JSON-LD. After that date, remove the card or update the page. `sitemap.xml` lists both pages.

## Google Search Console

`googleebc6fc2374705a71.html` proves to Google that we own the site. Keep it, or the property loses its verification.

## Hosting

GitHub Pages serves the `main` branch of this repository for free. Push a change to `main` and the page updates in a minute or two.

- `https://doriannicolaepopescu-boop.github.io/matte-studio/?lang=ro` opens the page in Romanian.
- When the codes expire (January 15, 2027, 23:59 Romanian time) the page switches to full prices by itself and drops the codes from the links. To extend the offer, change `OFFER_ENDS` and the dates in the text.
- If the address ever changes, update `og:url`, `og:image` and `canonical` at the top of `index.html`.
- Every product link carries `utm_source=linkinbio`.

Fonts: Cormorant Garamond and Inter, both under the SIL Open Font License (`assets/OFL.txt`).
