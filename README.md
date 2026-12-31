# Matte Studio link-in-bio page

One static page: `index.html` plus the `assets/` folder. No build step. To preview it, open `index.html` in a browser.

Live at https://doriannicolaepopescu-boop.github.io/matte-studio/

## Logo

`assets/logo.svg` is the official logo (M with a dot, #b7b7b7 and #030707). Do not change its shape, proportions or colours; on a dark background put it on a white surface. The browser icons (`favicon.svg`, `favicon-48.png`, `apple-touch-icon.png`) and the share image (`share-logo.png`) use it on white. `accounts/source/render.sh` in the matte-marketing repository renders the PNG files.

## Service links

The three cards at the top (website audit, AI receptionist, portfolio) take their addresses from `SERVICE_URLS`, at the start of the script in `index.html`, as `[English, Romanian]`. The page adds `utm_source=linkinbio` and passes on the visitor's `utm_campaign` and `utm_content`. When the pages move, change them there. The same addresses are also in the cards' `href`, used only when JavaScript is off.

## First cards

The cards with `group: "top"` open the page, under "Start 2027 here", in the order they have in `PRODUCTS`: New Year's Eve pack, free Friday savings sheet, Reset 2027 bundle. A product with `until: "2026-12-31"` is last shown on that day, Romanian time, so from January 1 the New Year's Eve pack leaves the page and the free sheet comes first, in a full row above the bundle. A product with `price: 0` shows "Free", and if it is on Gumroad the small print starts with "Free: type 0 at checkout" (added by the script, because Gumroad makes buyers type the 0). The cover of the free sheet is made from its real PDF pages.

The free one-page calendar (`one-page-calendar`, Gumroad `/l/tsotd`) is the first card in `group: "holiday"`. Its cover is also made from the real PDF pages. The optional `content` field sets `utm_content`; without it the link uses the product's `id`. The 2027 Home Planner Bundle comes before it, in a full row. Until December 31 the calendar and the table decoration share the next row; after that the calendar has the row to itself.

## Contact link

The "Message us" link in the Services section uses `CONTACT_URL`, at the start of the script in `index.html`. The email address in the footer is separate, so change both if it changes. If `CONTACT_URL` is empty, the link hides and the section asks people to message the profile they came from.

## Add a product

1. Put its cover in `assets/`. Use a 1200x675 image (950x800 for wall art) so the cards line up. WebP keeps the page fast; JPG also works.
2. In `index.html`, find `PRODUCTS`, copy one `{ ... }` block, paste it after another one (keep a comma between blocks) and change the values. Set `price` to the full price: the page works out the discounted one.
3. Open the page, click the new button and check that Gumroad shows the discount. If the code doesn't cover that product, set `code: ""`.

One card alone in a group shows its image and text side by side on wide screens.

For a bundle, add `includes` with the `id` of each product inside. The card takes the full row and works out the savings from those products' current prices, so keep their `price` and `code` correct. Reset 2027 was checked on its Gumroad page on 25 December 2026: 14.90 USD, or 22.80 USD separately. During the offer the same code also covers the three products, so the card compares discounted prices (10.43 and 15.96).

Two Gumroad bundles took the place of the cards of the products inside them on 27 December 2026:

- `home-planner-bundle` (`/l/bzmmvh`, 14.90 USD, first in `group: "holiday"`) replaced `calendar`, `savings`, `meals`, `chores`, `goals-kit` and `resolutions-journal`.
- `small-business-bundle` (`/l/wbxzs`, 23.90 USD, `group: "business"`) replaced `receptionist` and `coldemail`. The Wi-Fi sign keeps its own card, because that one leads to Etsy. Do not promote the AI receptionist or SMS on this card, and do not link this bundle from the search pages.

Their `includes` list has names instead of ids, and `apart` (full prices added up) and `save` (percent) are copied from Gumroad: change them together with the price. No code applies to them, so keep `code: ""`. The old blocks are in the git history and their images are still in `assets/`. Both covers are crops of the Gumroad covers.

Optional: `campaign` replaces the default `utm_campaign` (`launch2027`), and `medium` fixes `utm_medium`, whatever profile the visitor came from.

For a product sold only on Etsy, use `group: "etsy-business"` (small businesses and makers) `"etsy"` (printables) or `"etsy-3d"` (3D printing), put the listing number in `etsy` instead of `link`, give the price in EUR and leave `code: ""`. Use a 1200x900 cover. An optional `note` adds small print under the button; use it to say when an image is a render.

The page sells digital files only. The three 3D printed items (WiFi sign, door sign, phone stand) were removed on 23 December 2026, because we take no orders for physical products until the company has a production activity code. Their blocks are in the git history and their images are still in `assets/`.

The double headphone stand file (`#suport-casti`) is written in the HTML, above the other 3D files, with its own full Etsy link and price (4.90 EUR). Under the button it has a small Gumroad link (4.50 USD, `utm_campaign=3d-files`) with the code MATTE3D30 and the "-30%" note, like the controller stand. If the Etsy listing is closed, move the button to Gumroad. Do not say it was printed or tested; keep the lines that say it is a digital file and that the images are renders.

The seed spacing ruler (`#rigla-semanat`, 3.90 EUR) and the PAY / FILE / DONE document holder (`#suport-acte`, 4.90 EUR) follow the same rules. Their covers are AI scenes based on renders of the exact model; keep the line that says so. The ruler sits in the "For the garden" group (`#garden`), next to the printable seed packets (`#pliculete-seminte`, 3.50 EUR). The packets cover is a digital mockup made from the real PDF pages, not an AI scene. Do not say the packets or the ruler were printed or tested.

The two-name tray (`#tava-doua-nume`, 4.50 EUR) is the second card in "Valentine's Day" (`#valentine`) and follows the same rules as the other 3D files. Its cover is a plain 3D render. Keep the lines that say the names are examples and that buyers add their own in Bambu Studio.

The three tulips in an "I love you" vase (`#lalele-valentine`, 4.90 EUR) open "Valentine's Day" and follow the same rules. The card shows a silent loop (`tulips-clip-short.mp4`, the last 6.4 seconds of the approved clip) over its cover, `tulips-clip.webp`. Both are cropped to 2:3 so the flowers and the text in the clip stay whole. It plays only on screen, has a Pause button and stays on the cover with reduced motion. Keep the lines that say it is a 3D render, not a photo, that the gift box is decor, that the vase does not hold water and that we have not printed the parts yet. When we do print them, change these lines here and on the guide page. It has the small Gumroad link with the code MATTE3D30, like the two stands. The card also mentions March 8: after February 14 rename the section or move both cards to `#new-3d` (then check the row layout), and remove the menu link.

The stepped stand for cards in rigid cases (`#suport-carduri`, 4.90 EUR) is in "3D printing" (`#new-3d`) and follows the same rules. Its cover is a plain 3D render; only the empty floor and wall at the sides were widened to fit the card. Do not name card games or case brands on the card. Under the Etsy button it has a small Gumroad link with the code MATTE3D30. The note "-30% until Jan 15" (`data-offer`) and the code in that link are removed by the script after `OFFER_ENDS`.

The two-controller stand with names (`#suport-controllere`, 4.90 EUR) opens the group and follows the same rules. It has the same small Gumroad link and code. Its cover is a crop of the plain render. Do not name consoles, and keep "example names" in the small print. The group has four fixed cards, in two rows of two on a computer.

The Wi-Fi sign (`wifi-sign-stl` in `PRODUCTS`, 4.20 EUR) is the first of the nine cards under the fixed ones. The button goes to Etsy (`utm_content=etsy`). Its `gumroad` field adds two small links, for the standard license (4.50 USD, `utm_content=standard`) and the commercial one (17 USD, `utm_content=commercial`), with the code MATTE3D30. The code and the "-30%" note are left out after `OFFER_ENDS`. The cover is a crop of the first Gumroad render. If the Etsy listing is closed, change the button to the Gumroad standard license. Gumroad must not cost more than Etsy: compare the two when either price changes.

The section "New on Etsy" (`#new-etsy`, under the first cards) has two fixed cards, each with its own full Etsy link and price: the halftone texture pack (`#texturi-halftone`, 12.90 EUR) and the craft fair signs (`#semne-targ`, 6.90 EUR). The menu link "For designers" goes to the texture card. That card also has a small "Also on Gumroad" link (`utm_content=gumroad`) under the Etsy button (`utm_content=card`), to compare clicks until 10 January 2027. The signs cover is a 3D render that shows real pages from the PDF. Keep the lines that say the files are digital, that the signs are in English and that the photos and fonts in the texture image are not included.

The section "Product studios for Blender" (`#blender`, after the first cards) has two fixed cards for Gumroad products priced in EUR: the free sample (`/l/product-viz-studio-sample`) and the Product Viz Studio Pack (`/l/product-viz-studio-pack`, 29 EUR). They are written in the HTML, because `PRODUCTS` shows Gumroad prices in USD. No discount code applies to them. Their links keep `utm_source=github`, `utm_medium=referral`, `utm_campaign=blender-pack`: `utm_content=home` on the cards, `home-text` on the two text links under "Digital tools on Gumroad". The script does not change these links. Covers are the approved renders, only resized. Keep the lines that say the files are digital, the speaker is our test product and is not included, and an AI assistant wrote the scripts.

## Recent work

The cards come from `WORK`, at the start of the script in `index.html`. Each one appears on its `from` day (Romanian time, checked in the page) and stays; the section and its menu link stay hidden until the first one. The links go to Contra with `utm_medium=card` and the card's own `campaign`, so the visitor's `utm_campaign` is not passed on here, as it is on the service links.

Each card needs `assets/work/<file>.mp4` and a `<file>.webp` cover, both 720x900 (4:5), the clip without sound and under 1.5 MB. The clips load only on screen, have a Pause button, and do not start by themselves for visitors who ask for reduced motion. Keep the line that says the project is practice, for an invented client, made with AI tools.

The 3D product film card under them (`#film-3d`) is written in the HTML, with its own full Contra link. Its price is the "Starting at" one on the Contra page (450 USD on 25 December 2026): when it changes there, change it here in both languages. Clip and cover are `assets/work/product-film.*`, cut from the approved speaker film. Keep the line that says it is a demo with a concept product, made with AI help.

## 2027 Friday Savings Challenge page

`friday-savings-challenge-2027/index.html` is an English page written for search engines. It explains the challenge, has a tracker with all 53 Fridays (ticks stay in the visitor's browser) and sends people to the free sheet on Gumroad, then to the Reset 2027 bundle and the Home Planner Bundle (`utm_campaign=bundles`). Its links use `utm_source=seo-page`. The dates and amounts match the PDF files; if the sheet changes, change them here too. The questions appear twice, in the text and in the JSON-LD: keep both the same. When you edit the page, update `dateModified`.

The free one-page calendar (`/l/tsotd`) has one text link on this page, above the tracker, and one on the 3 paycheck months page, under the date tables. Both use `utm_medium=link` and `utm_campaign=calendar-2027`, with `utm_content=friday-page` and `paycheck-page`. They are hidden when the page is printed.

## Seed storage and spacing guide page

`seed-storage-and-spacing-guide/index.html` is an English page written for search engines. It covers storing seeds, how long they keep, what to write on a packet, and sowing depth and spacing for 20 vegetables. Links use `utm_source=seo-page` and `utm_campaign=seminte-ghid`. Every number comes from the sources listed at the bottom of the page: a range is the lowest to the highest number among them, and "See what each guide says" shows each one. If you change a number, change it in the chart, the source table and the depth drawing (`--a` and `--b` are cm), and never add one without a source. The packet pictures (`seed-guide-*.webp`) are digital mockups made from our PDF artwork. The questions appear twice, in the text and in the JSON-LD: keep both the same. When you edit the page, update `dateModified`.

## Google Sheets bookkeeping page

`google-sheets-bookkeeping-small-business/index.html` is an English page written for search engines. It shows how to log income and expenses, one invented month for a candle studio, and how to track unpaid invoices. Links use `utm_source=seo-page` and `utm_campaign=contabilitate-simpla`. The numbers depend on each other: if you change one row, recalculate the totals, profit, balance, cost bars, formula results and the preview at the top, and also the text behind the "Copy the example" button. The page is not tax advice, so keep that note and add no tax rule without an official source. The prices of the two sheets are written in the HTML: when they change on Etsy, change them here too. The questions appear twice, in the text and in the JSON-LD: keep both the same. When you edit the page, update `dateModified`.

## Toploader thickness chart page

`toploader-thickness-chart/index.html` is an English page written for search engines. It lists the outside thickness of toploaders, magnetic holders and graded slabs, with the slot each one needs, and leads to the stepped card stand. Links use `utm_source=seo-page` and `utm_campaign=suport-carduri-ghid`. Keep the title, H1 and H2s: they come from Matte SEO.

- The pt value is the card that fits, never the thickness of the case. Keep the two in separate columns.
- "Slot, at least" is the outside thickness (for slabs, the larger of the two sources) plus 0.4 mm, rounded up to 0.1. The calculator uses the same rule. The stand limits (4.0, 6.0 to 8.8, 6.0 to 10.8 mm) come from the SPECS.txt of the model.
- Every row has a source. Maker and grader names appear only in the tables. Do not name card games.
- The supplier pages of BCW refuse scripts, so open those links by hand when you check them.
- The page says that we have not measured the cases and have not printed the stand. Change that only after it really happens.
- The Gumroad code and its note disappear by script after January 15, 2027. The date is in the page's own script. The price is written in the HTML.
- The questions appear twice, in the text and in the JSON-LD: keep both the same.

## 3D printed Valentine's Day gifts page

`3d-printed-valentines-day-gifts/index.html` is an English page written for search engines. It gives the print time, filament and latest start for the tulips, the two-name tray and the controller stand. Etsy links use `utm_source=seo-page`, `utm_campaign=valentine-ghid` and the product in `utm_content`. Keep the title, H1 and H2s: they come from Matte SEO. The tulips section plays the whole 10-second clip (`tulips-clip.mp4`), with the same cover and rules as the card on the main page. Under it are five questions about the vase (`#tulip-faq`), with text and numbers from Matte 3D Print. Both question lists share one `FAQPage` in the JSON-LD: keep it the same as the visible text. The links there use `utm_campaign=valentines` and `utm_content=tulip-faq`.

- Times and grams come from the SPECS.txt of each model. They are slicer estimates: keep that line and the printer settings beside the table, and write "not listed" where SPECS gives no value.
- Latest start = the start of February 14, minus 24 hours, minus the print time. It appears in the table, in the calculation and in the bars (`--o` is the start and `--l` the length, in percent of 60 hours from February 12). Change all three together.
- "STL files" stays beside every product link. The page says that we have not printed the models and that the controller fit is unchecked. Change that only after it really happens.
- The Gumroad code and its note disappear by script after January 15, 2027. The tray has no Gumroad link yet. Prices are written in the HTML.
- The questions appear twice, in the text and in the JSON-LD: keep both the same.

## Headphone stand page

`3d-printed-headphone-stand-desk-clamp/index.html` is an English page written for search engines, for the same file as the card `#suport-casti`, which links to it. All its links use `utm_campaign=headphone-stand` and `utm_content=headphone-stand-faq`.

- The five questions (`#headphone-stand-faq`) are written word for word in the text and in the JSON-LD: keep both the same, and do not copy them to the main page.
- Prices (4.90 EUR on Etsy, 4.50 USD on Gumroad) are in the HTML twice and in the JSON-LD. Both Gumroad buttons carry the code MATTE3D30; the code and the note "-30% until Jan 15" (`data-offer`) are removed by the page's own script after January 15, 2027. The JSON-LD keeps the full price and the link without the code.
- The images are the approved renders, cropped. The size lines and numbers are HTML and SVG over the render without text. Keep the lines that say they are 3D renders and that we have not printed the stand, until we really do.

## 3 paycheck months 2027 page

`3-paycheck-months-2027/index.html` is an English page written for search engines. It lists the 2027 pay dates for both biweekly Friday schedules, has a calculator for any first payday (nothing is sent or saved) and sends people to the 2027 Budget Tracker on Gumroad. Links use `utm_source=seo-page` and `utm_campaign=paycheck-2027`, except the Home Planner Bundle link (`utm_campaign=bundles`). After January 15, 2027, 23:59 Romanian time, the page shows the full price and drops the code from the links by itself; to extend the offer, change the date in `offer()` and in the text. The calendar picture (`paycheck-2027*.webp`) is a 3D render with the real January 1 schedule. The questions appear twice, in the text and in the JSON-LD: keep both the same. When you edit the page, update `dateModified`.

## Mărțișoare for companies

`martisoare-firme/index.html` is a separate Romanian page (images in `assets/martisoare/`). It is an interest list only: no orders, no advance payment, no delivery dates. The button opens an email with a consent line; keep that line, and use those addresses only to say that orders are open. The prices are indicative and appear only in the table and the text under it. The JSON-LD has no offer on purpose. `sitemap.xml` lists all nine pages.

## Google Search Console

`googleebc6fc2374705a71.html` proves to Google that we own the site. Keep it, or the property loses its verification.

## IndexNow

The `.txt` file with a long name in this folder is the IndexNow key, which lets us tell Bing about new pages. Keep it where it is.

## Hosting

GitHub Pages serves the `main` branch of this repository for free. Push a change to `main` and the page updates in a minute or two.

- `https://doriannicolaepopescu-boop.github.io/matte-studio/?lang=ro` opens the page in Romanian.
- When the codes expire (January 15, 2027, 23:59 Romanian time) the page switches to full prices by itself and drops the codes from the links. To extend the offer, change `OFFER_ENDS` and the dates in the text.
- If the address ever changes, update `og:url`, `og:image` and `canonical` at the top of `index.html`.
- Every product card link carries `utm_source=linkinbio`. The text links under the 2027 cards (`.plan`) are in the HTML so search engines see them without JavaScript. The four money links are plain on purpose. The vision board kit link (`/l/gfqfpv`) has its own row and `utm_medium=text`, `utm_campaign=bundles`, `utm_content=vision-board-link`; the kit has no card, because the Home Planner Bundle includes it.

Fonts: Cormorant Garamond and Inter, both under the SIL Open Font License (`assets/OFL.txt`).
