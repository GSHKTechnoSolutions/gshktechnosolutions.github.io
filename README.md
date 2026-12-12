# GSHK Techno Solutions - website

Plain HTML, CSS and a little JavaScript. No build step.

## Run it on your computer (localhost)
Open a terminal in this folder, then use ONE of these:

    npx serve .            (needs Node; open the address it prints, usually http://localhost:3000)
    py -m http.server 8080 (Windows with Python; open http://localhost:8080)

Or double-click `index.html`. That works too, but the fonts and links behave best through a server.
Fonts (Bricolage Grotesque and Instrument Sans) load from Google Fonts when you are online; offline it falls back to system fonts.

## Pages
- `index.html`: company home (about, how we work, our products, director, contact). Nothing about Yaadghar here except its entry in "Our products".
- `yaadghar.html`: the Yaadghar product page (the Yaadghar link in "Our products" opens this)
- `legal/`: Yaadghar privacy policy, terms and delete-account pages (copies from the app)

## Things to change later
- Director's note: `index.html`, section `#director` (there is a comment where to add more).
- Contact email: `support.yaadghar@gshktechnosolutions.in` appears in `index.html` and `yaadghar.html`. Replace with your company email once you have a domain.
- The contact form opens the visitor's email app. To receive messages on the site itself you would need a form service or server.
- The `legal/` pages name GSHK Techno Solutions as the operator and match the app (copied from the app's `legal/site` folder). After any change to the app's policy text, run `node legal/build.js` there and copy the pages here again.
- Add your registered office address and CIN to the footer once the company is registered.
- To add a new app: copy a `tag` block in `index.html` (section `#products`) and make a new page like `yaadghar.html`.

## Logo and colours
Domain: the CNAME file holds gshktechnosolutions.in (keep it, or GitHub Pages loses the custom domain).

Logo: the GSHK hexagon mark. Files: `assets/logo-mark.png` (header), `assets/logo-full.png` (with name), `assets/favicon-32.png`, `assets/apple-touch-icon.png`, `assets/og.png` (link preview). Company name on the site: GSHK Techno Solutions LLP.
Colours (in `css/style.css`): navy #0B3D91 and deep navy #082A66, teal #00A884, orange #FF8A00.

## Security notes
- The site has no server, no database and no logins. The contact form only opens the visitor's own email app.
- `_headers` holds recommended security headers (content security policy and others). They apply on Netlify or Cloudflare Pages. GitHub Pages ignores this file.
- Fonts load from Google Fonts. That sends visitors' IP addresses to Google. Before launch, download the two fonts and serve them from `assets/` (then remove the two Google addresses from `_headers`).
- Turn on two-step sign-in for your domain registrar, your hosting account and GitHub. A hijacked domain is the biggest real risk for a website like this.

## Products (superseded note)
The Products section on the home page now lists MandiDay and Clickmela as Upcoming, beside Yaadghar. They have no detail pages yet. To add one later, copy the Yaadghar card pattern, link it to a new page, and change the label.

## Product pages
Yaadghar, MandiDay and Clickmela each have a card in Our products (all marked Coming soon to Google Play) and a detail page: `yaadghar.html`, `mandiday.html`, `clickmela.html`. MandiDay and Clickmela have no policy pages yet; add privacy and terms pages and footer links before launch. Text on both pages is written from their design documents and should be checked before it goes public.


## Pre-launch version
This copy shows the three products as 'Coming soon' with no links. The detail pages (yaadghar.html, mandiday.html, clickmela.html) and the policy copies in legal/ are kept in the private full version and are added back at launch.
