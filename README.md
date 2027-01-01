# Lorenzo Toti — Security Research

This repository contains the English-language personal cybersecurity research portfolio for Lorenzo Toti, also known as **sp1nn4k3r**. The static site presents public research, responsible disclosure, official acknowledgements and community participation.

## Repository structure

- `index.html` — production homepage, inline responsive CSS, SEO metadata and Schema.org JSON-LD.
- `favicon.svg` — lightweight browser and Apple touch icon.
- `social-preview.svg` — editable source for the social preview artwork.
- `social-preview.png` — locally hosted 1200 × 630 social preview image.
- `apple-touch-icon.png` — 180 × 180 Apple touch icon.
- `robots.txt` — public crawler policy and sitemap location.
- `sitemap.xml` — canonical indexable page URLs.
- `llms.txt` — supplementary, factual overview of the public site.

## GitHub Pages deployment

GitHub Pages publishes this repository's root directly. The site has no build step, framework, third-party runtime dependency or JavaScript requirement; edits to `index.html` and the root assets are served as static files after publication.

## SEO and structured data

The homepage contains its canonical URL, search and social metadata, Google Search Console verification tag and JSON-LD `WebSite`, `ProfilePage` and `Person` entities. The structured data describes only information presented on the page and links to public research and acknowledgement references. `robots.txt` and `sitemap.xml` are published from the same root.

## Updating research and acknowledgements

Edit the visible research and recognition sections in `index.html` when adding or correcting disclosures or public acknowledgements. Keep attribution joint where applicable, distinguish official acknowledgements from personal posts and participation, and use stable public source URLs. Update the JSON-LD references and `llms.txt` alongside relevant visible content so all representations remain consistent. If you change the social artwork, update `social-preview.svg` and regenerate `social-preview.png` at 1200 × 630 pixels.

## Google Search Console

The exact Google Search Console verification meta tag is in the initial HTML `<head>` of `index.html`. After GitHub Pages publishes the update, complete ownership verification in Google Search Console; no Google account access is performed by this repository.

## Sitemap submission

After publication, add `https://sp1nn4k3r.github.io/` as a property in Google Search Console and submit `https://sp1nn4k3r.github.io/sitemap.xml`. In Bing Webmaster Tools, add or import the site and submit the same sitemap URL. Search engine discovery and indexing remain subject to each service's policies.
