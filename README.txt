Air Adjust Parts Finder - static site
=====================================

Contents
  index.html   the whole site (page, styles and script)
  data.json    diagrams, hotspots, parts and list prices
  img/         31 diagram images and their thumbnails

To put it online
  Upload these files, keeping the img/ folder beside index.html, to any
  static web host (GitHub Pages, Netlify, Cloudflare Pages, or a folder on
  a web server). No server code or database is needed.

To view it on your own computer
  Opening index.html by double-click will not load the catalog, because
  browsers block a page from reading data.json off the disk. Serve the
  folder instead, for example:
      python -m http.server 8000
  then open http://localhost:8000

Notes
  - Demo storefront: the cart takes no payment and sends no orders.
  - The page loads its fonts from Google Fonts; without internet access it
    falls back to system fonts.
  - Diagrams and part data come from the 2940 Air Adjust operator's manual
    (2565-983 Rev F). Prices come from the 2026-2027 Catalog Price List
    Rev B (09-25-26). Get the manufacturer's permission before publishing.
