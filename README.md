# Qarats

Qarats is a static, single-page brand presentation for a contemporary jewellery label. It introduces the brand's visual identity and showcases jewellery imagery and collection categories. The current implementation is a promotional front end, not a transactional online store.

## Project Overview

The site gives visitors a visual introduction to Qarats through a video-led hero, brand messaging, editorial imagery, a collection carousel, and contact details. Its purpose is to present the brand and its products; there is no product purchasing, account management, or order workflow in the source.

The intended audience is people discovering the Qarats brand and its jewellery collections.

## Screenshots

### Landing page

![Qarats landing page and hero](qarats1.webp)

### Collection carousel

![Jewellery collection carousel](qarat3.webp)

### Brand message

![Brand message and editorial imagery](qarats2.webp)

### Brand campaign section

![Made to be noticed campaign section](qarats4.webp)

### New collection section

![New collection layout](qarats5.webp)

These are the five screenshots supplied in this documentation folder. They show sections of the same landing page, not separate application routes.

## Features

- Single-page jewellery brand presentation with a video hero and responsive layout.
- Brand messaging and editorial image sections.
- Jewellery carousel with previous/next controls and responsive slide counts.
- Bootstrap off-canvas navigation layout for smaller screens.
- Footer with displayed contact details and social labels.
- Basic scroll-aware navbar styling and smooth scrolling helper code.
- Page title, description, and social-sharing metadata in the HTML.

The account and shopping-bag icons, most navigation and footer links, and the carousel's “Discover all” labels are placeholders (`href="#"`). They do not provide account, shopping, or collection-page functionality. No forms are present in the page.

## Technologies Used

### Frontend

- HTML5
- CSS3
- JavaScript

### Backend

- None. The site is served as static files.

### Database

- None.

### Frameworks & Libraries

- Bootstrap 5.3.3 for responsive layout, navigation, and the off-canvas component.
- Bootstrap Icons 1.11.3 for interface icons.
- Swiper 12 for the jewellery carousel.
- Local Bricolage Grotesque and Kunstler font files. The stylesheet also imports Inter, Montserrat, and Playfair Display from Google Fonts.

The page also loads jQuery 3.7.1, but no project code using jQuery was found. AOS 2.3.1 and a helper for assigning AOS attributes are included; the AOS startup is behind a loading-overlay check, and the corresponding overlay elements are absent from the current HTML, so active AOS animations are not verified.

### Tools & APIs

- External CDN assets from jsDelivr, unpkg, code.jquery.com, and Google Fonts.
- No application API or third-party business integration was found.

## Project Structure

```text
.
├── index.html                 # Single-page markup and inline Swiper setup
├── css/
│   └── style.css              # Brand styling, local font declarations, and responsive rules
├── js/
│   ├── 1-aos-random-animations.js # Helper that assigns AOS attributes
│   ├── 2-handleScrollTo.js    # Smooth in-page scroll helper
│   ├── script.js              # Application startup and optional feature hooks
│   └── script/
│       ├── 1-navbar-shrink.js # Adds/removes navbar styling on scroll
│       └── 4-loading-overlay.js # Optional loading overlay/AOS setup
├── images/                    # Logo, campaign, product, and video assets
├── font/fonts/                # Local font files used by the stylesheet
└── documentation/
    ├── README.md
    └── *.webp                 # Supplied project screenshots
```

## Application Architecture

This is a browser-only static site. The browser loads `index.html`, which supplies the page sections and initializes Swiper inline. It loads custom styles from `css/style.css`, local media and fonts from `images/` and `font/`, and Bootstrap, Bootstrap Icons, and Swiper from CDNs. There are no server routes, controllers, models, middleware, or persistence layer.

The navbar-shrink script is initialized by `js/script.js`; `js/2-handleScrollTo.js` installs a delegated smooth-scroll helper. The startup file also checks for optional callbacks named `setupHeroBadgeScrollRotation` and `setupWhatsAppForms`, but no definitions for those callbacks are present in the project. The loading-overlay helper returns without doing anything unless `.pageSpeed` and `.loading_website` elements exist; neither appears in the current HTML.

## How It Works

Visitors scroll through a single landing page containing the hero, brand statement, editorial image, jewellery carousel, campaign section, new-collection layout, and footer. The carousel shows one, two, or three slides at configured viewport breakpoints and loops through the supplied product imagery. Its arrow controls navigate the slides.

Bootstrap provides the responsive navigation/off-canvas behavior and layout utilities. Custom CSS adds the brand colors, typography, and a small-screen adjustment at widths up to 500px. The page uses root-relative asset URLs (for example, `/images/logo.webp`), so serve the project from its root directory rather than opening `index.html` directly from disk.

## Installation & Setup

### Prerequisites

- Python 3 (for its built-in local static file server).
- A modern web browser.
- Internet access for the CDN-hosted stylesheets, scripts, and Google Fonts.

There is no package manifest, dependency installation step, build command, environment file, database, or migration setup in the project.

### Run locally

From the project root, run:

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000> in a browser. Stop the server with `Ctrl+C`.

## Configuration

No environment variables or runtime configuration files are defined. Page content, visible contact details, links, and CDN versions are specified directly in `index.html`, `css/style.css`, and the JavaScript files. The page depends on external CDNs being reachable.

## Main Features Explained

### Brand and editorial presentation

The hero combines a local video asset with Qarats branding. Additional sections use local product and campaign imagery with text overlays to introduce the brand and a “New Collection” presentation.

### Jewellery carousel

Swiper is initialized for `.mySwiper` in `index.html`. It loops through the supplied Parure, Necklace, and Rings slides, with custom previous/next controls. Its configured breakpoints show one slide below 768px, two from 768px, and three from 992px.

### Responsive navigation and layout

Bootstrap's responsive navbar and off-canvas components provide the navigation layout. The custom stylesheet adds responsive typography and layout rules, including a targeted rule at 500px and below. No device-specific QA results are included in the repository.

### Scroll behavior

The navbar-shrink helper applies a CSS class when the page is scrolled more than 50 pixels. A smooth-scroll helper is loaded, although the main navigation links currently point to `#` rather than section targets.

## Database Design

There is no database schema, migration, or seeder in this project.

## API Documentation

There are no application API endpoints. The project is a static site and has no authentication or API authorization requirements. The references to external CDNs serve frontend assets, not application APIs.

## Future Improvements

These are suggestions only; they are not implemented:

- Connect account and shopping-bag controls to real customer and commerce flows, if e-commerce is intended.
- Replace placeholder `#` links with working navigation and collection destinations.
- Add a real product catalog and product detail pages if the site is intended to support browsing beyond the carousel.
- Replace the placeholder campaign copy with approved brand content.
- Align the page metadata with the Qarats brand and provide the referenced social-sharing image.
- Add accessibility, link, and responsive-layout checks.

## Author

No individual author or maintainer is identified in the project. The HTML's `author` metadata says “Paradise Events,” which conflicts with the Qarats branding and title content; it is not sufficient to identify the project author.

## Verification Notes

- The document title and description currently identify “Paradise Events,” while the page content and screenshots identify Qarats.
- The HTML references `/images/og_logo.webp` for social sharing, but that file is not present in the supplied project files.
- The contact details and social links are displayed as page content; the social links use `#`, and the listed phone numbers use zero placeholders.
- The screenshots document the visual landing-page sections only. They do not demonstrate account, shopping, checkout, or other backend functionality.
