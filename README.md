# Titan Metal Buildings website

Static four-page site (Home, Why Titan, Buildings, Contact Us, plus 404; about.html and portfolio.html redirect to the new pages) built by DesignKings.

- Preview: https://design-kings.github.io/titan-metal-buildings-website/ (noindex, robots Disallow, "PREVIEW FOR REVIEW" bar)
- Final domain: to be decided (the Facebook cover shows TitanMetalDFW.com). Add canonical and og:url tags at launch.
- `assets/site.css` is linked with `?v=3` and `assets/site.js` with `?v=2`. Bump the number on all pages whenever either file changes.
- Theme: charcoal #272926 and lime #CDDC29 from the logo; Big Shoulders Display for headings, Archivo for body text.
- Photos in `assets/img/gallery/` come from the Titan Facebook page. Originals as pulled are in `assets/img/fb/`.
- Contact form posts to Web3Forms; set the access key in `contact.html` (data-access-key). Until then it asks people to call.

## Before launch
1. Web3Forms key.
2. Remove the preview bar and the noindex tag; set robots.txt to Allow and add a sitemap.
3. Custom domain in GitHub Pages and DNS, and switch the og:url, og:image and twitter:image tags from the preview address to the final domain (share image: assets/img/share.jpg).
4. Confirm hours, service area and project names with the client.
