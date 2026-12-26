# Nur Al-Haramain: Religious Tourism Website

Static single-page website for a religious tourism and travel agency (Hajj, Umrah and tours).
Built with HTML5, Bootstrap and jQuery plugins, with bilingual content toggled through
`data-i18n` attributes.

## Site structure

<p align="center"><img src="docs/diagrams/religious_tourism_site.png" alt="Static website structure" width="669"></p>

## Repository layout

| Path | Purpose |
|---|---|
| `index.html` | Single page with navigation, hero, packages, gallery, blog and contact sections |
| `assets/css/` | Bootstrap, animate.css, hover.css, Owl Carousel, datepicker, bootsnav and site styles |
| `assets/js/` | jQuery plugins and site scripts |
| `assets/fonts/` | FontAwesome and Glyphicons web fonts |
| `assets/images/` | Gallery, packages, blog and testimonial images |
| `assets/logo/` | Logo and favicon |
| `License.txt`, `Readme.txt` | Template license and original template notes |

## Template credit

The layout is based on the TourNest HTML5 template (ThemeSINE). See `Readme.txt` and
`License.txt` for the original template information.

## Running locally

Open `index.html` in a browser, or serve the folder with any static server:

```bash
python3 -m http.server 8080
```

## Deployment

Live at `religious-tourism.vercel.app` (static hosting on Vercel).
