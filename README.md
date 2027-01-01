# Daya's Snow Cone — Free Static Website

Built Dec 5, 2026. A plain static site: 8 HTML pages, one shared stylesheet,
no JavaScript frameworks, no analytics, no tracking. All links are relative,
so the whole `website/` folder can be dropped on any static host as-is.

## Pages

| Page | What it is |
|---|---|
| `index.html` | Home. Hero photo (red strawberry pecan loaded cone), headline, Order Online / See the Menu buttons, Cash App + Square Pay Now buttons, top-seller callout, visit info. No reviews section. |
| `menu.html` | Full menu: 10 groups, verified prices. Line: "21 flavors on the menu, 50+ in the shop." Number 1 seller: strawberry with fresh strawberries and cream. Cash App banner at the bottom. |
| `order.html` | Order Online. Big Cash App button + Square Pay Now button, and the 4 order steps exactly as given. No cart, no checkout of our own. |
| `catering.html` | Parties and events. "Call or text (830) 351-5600 to book." No catering price anywhere. |
| `about.html` | One short paragraph: family shop in Luling since 2016, 50+ flavors, fresh fruit cups, mangonadas, elote. |
| `contact.html` | Address, phone, hours, Cash App. No contact form. |
| `hiring.html` | One line only: "Want to join the team? Call (830) 351-5600 or stop by 201 East Austin St." |
| `gallery.html` | 6 food photos only (see Assets). No photos of children. |

Shared on every page: dark header with the Daya's logo (color cup swirl on
black, on a dark background so it reads correctly), red nav bar, and a footer
with the hours.

## Assets (`assets/`)

Copies only — the originals were not moved.

- `dayas-logo.jpg` — favorite logo, color cup swirl on black (source:
  `~/workspace/dayas-snow-cone/assets/dayas-favorite-logo-black.jpg`)
- `dayas-pool-13.jpg` — hero + gallery: red strawberry pecan loaded cone in
  front of the DAYA'S backdrop
- `dayas-pool-01.jpg` — gallery: strawberry loaded cone, fresh strawberries
  and cream
- `dayas-pool-21.jpg` — gallery: blue cone with strawberries and cream
- `dayas-pool-03.jpg` — gallery: green apple chamoy cone in a white Styrofoam cup (replaced pool-12, which showed shave ice in a clear cup — snow cones go in white cups only)
- `dayas-pool-02.jpg` — gallery: mangonada cups
- `dayas-pool-23.jpg` — gallery: coconut ice cream cup

Photo sources: `~/workspace/dayas-snow-cone/marketing/photo-pool/`.

## Verified facts used (and only these)

- Name: Daya's Snow Cone. Slogan: "You Think It, We Make It!"
- Address: 201 East Austin St, Luling, TX 78648
- Phone: (830) 351-5600
- Cash App: $dayassnowconetx — https://cash.app/$dayassnowconetx
- Square Pay Now (real link from the live site):
  https://checkout.square.site/merchant/V3RMKKNDZMBE3/checkout/LTTDYZHBHHFTU7XRSXPFOEVM?src=sms
- Hours: Mon 12–7, Tue 12–6, Wed CLOSED, Thu–Sat 12–7, Sun 2–7
- Menu: Classic Baby 8 oz $4, Small 12 oz $5, Medium 16 oz $6, Large 20 oz $7;
  extra topping $0.90; add a scoop of vanilla ice cream $1.50. Loaded
  $6 / $7 / $8 / $9 mapped Baby / Small / Medium / Large. Italian ice
  $5.50–$8.50. Fruit cups $5–$8. Corn $5–$10. Snacks $4–$6.50. Pickles
  $3–$6.50. Drinks from $1.50. Milkshakes $8. Ice cream from $3.50.
- Number 1 seller: strawberry with fresh strawberries and cream.
- Order steps: 1. Order and pay on Cash App. 2. Park in any lane 3–12.
  3. Text your name and lane number to (830) 351-5600. 4. We bring it to
  your car.

Deliberately left OUT: no "award-winning", no "drive-thru", no phone
(830) 822-6359, no address 290 E Austin St, no fake reviews, no catering
price, no photos of children.

## Deploy steps (NOTES ONLY — do not do these steps yet)

These are the steps for later, when Daniel says go. Nothing here has been
deployed, no account was created, and DNS was not changed.

1. **Cloudflare Pages, free drag-and-drop deploy**
   - Go to Cloudflare Pages (dash.cloudflare.com → Workers & Pages).
   - Create a new Pages project, "Direct Uploads" (drag and drop).
   - Drag the whole `website/` folder in. Cloudflare gives it a free
     address like `dayas-snow-cone.pages.dev`.
   - Check every page on that free address first.

2. **Connect the domain dayasyouthinkitwemakeit.com**
   - In Cloudflare Pages, add a Custom Domain:
     `dayasyouthinkitwemakeit.com` (and `www` if wanted).
   - Cloudflare shows the CNAME record to add.
   - In GoDaddy (where the domain lives), go to the domain's DNS settings
     and add that CNAME record, pointing the domain at the Pages address.
   - Wait for DNS to update (usually minutes to a few hours), then check
     https://dayasyouthinkitwemakeit.com loads the new site.

3. **Do NOT cancel UENI until the new site is live and checked.**
   The live site at dayasyouthinkitwemakeit.com is still served by UENI
   (verified Dec 5, 2026). Cancelling UENI first would take the live site
   down before the new one is up.

4. **After go-live:** check every page on the real domain, test the Cash
   App and Square Pay Now buttons, and fix the live site's old prices
   ($5/$6/$7/$8 shave ice, open until 10:30 PM) by replacing them with
   this new site.


## Change log

- Jan 1, 2027: Square "Pay Now" button removed from Home and Order Online (Daniel approved). Online orders go through Cash App only.
