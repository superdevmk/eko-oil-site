# ЕКО ОИЛ — Static Site (MAREKO template)

Static Macedonian website for **ЕКО ОИЛ** / **ekooil.mk**, built from the MAREKO site structure.

## Quick start

Open `index.html` in a browser, or serve the folder locally:

```bash
npx serve .
```

## Configuration

Edit the `SITE` object at the top of `assets/js/main.js`:

- Company name, legal name, domain, email, phone, address
- Logo path, price list PDF, map coordinates
- `DOCUMENTS`, `PARTNERS`, and `SEARCH_INDEX` arrays

## Structure

```
eko-oil-site/
├── index.html
├── za-nas.html
├── kontakt.html
├── zachlenuvanje.html
├── dokumenti.html
├── partneri.html
├── sitemap.xml
├── robots.txt
└── assets/
    ├── css/styles.css
    ├── js/main.js
    ├── images/
    └── docs/
```

## TODO checklist

- [ ] Confirm full legal name in `SITE.legalName` (`ЕКО ОИЛ ДОО Скопје` is a placeholder)
- [ ] Replace `assets/images/ekooil-logo.svg` placeholder or use final vector logo
- [ ] Populate `PARTNERS` array in `main.js` when partner list is available
- [ ] Verify Google Maps embed coordinates for office location
- [ ] Deploy to hosting and point `ekooil.mk` DNS
- [ ] Remove loose source files from project root after deploy (original PDFs/images copied into `assets/`)

## Notes

- **No** `sobirni-mesta` or `web-pristap` pages (per requirements)
- Partners page shows a placeholder message until `PARTNERS` is filled in
- Theme colors match EKO OIL logo gold (`#eab308` palette)
- Mobile layout matches MAREKO responsive breakpoints
