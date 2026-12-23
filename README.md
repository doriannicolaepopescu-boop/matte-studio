# Matte Studio link-in-bio page

One static page: `index.html` plus the `assets/` folder. No build step. To preview it, open `index.html` in a browser.

Live at https://doriannicolaepopescu-boop.github.io/matte-studio/

## Contact link

In `index.html`, find `CONTACT_URL` at the start of the script and put your contact link between the quotes, for example `https://wa.me/40...` or `mailto:...`. This turns on the "Message us" button. While it is empty, the card asks people to message the profile they came from.

## Add a product

1. Put its cover in `assets/`. Use a 1200x675 image (950x800 for wall art) so the cards line up. WebP keeps the page fast; JPG also works.
2. In `index.html`, find `PRODUCTS`, copy one `{ ... }` block, paste it after another one (keep a comma between blocks) and change the values. Set `price` to the full price: the page works out the discounted one.
3. Open the page, click the new button and check that Gumroad shows the discount. If the code doesn't cover that product, set `code: ""`.

## Hosting

GitHub Pages serves the `main` branch of this repository for free. Push a change to `main` and the page updates in a minute or two.

- `https://doriannicolaepopescu-boop.github.io/matte-studio/?lang=ro` opens the page in Romanian.
- When the codes expire (January 15, 2027, 23:59 Romanian time) the page switches to full prices by itself and drops the codes from the links. To extend the offer, change `OFFER_ENDS` and the dates in the text.
- If the address ever changes, update `og:url`, `og:image` and `canonical` at the top of `index.html`.
- Every product link carries `utm_source=linkinbio`.

Fonts: Cormorant Garamond and Inter, both under the SIL Open Font License (`assets/OFL.txt`).
