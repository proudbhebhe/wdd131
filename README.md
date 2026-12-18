# WDD 131 - Dynamic Web Fundamentals

This repository contains Proud Bhebhe's WDD 131 coursework and web-development practice projects. It uses HTML, CSS, and vanilla JavaScript with no build step or framework.

The repository includes course exercises, responsive pages, interactive JavaScript demos, and two more complete static websites:

- **Alphatron Web Services** - a multi-page business website
- **HomeGoods** - a multi-page home-appliance website

## Main Landing Page

[index.html](index.html) introduces the course and Proud Bhebhe, provides links to his LinkedIn and BYU-Pathway resources, and links to the repository's projects.

The landing page uses:

- [styles/base.css](styles/base.css) for layout and responsive styling
- [scripts/getdates.js](scripts/getdates.js) for the current year and last-modified date
- Google Fonts and local images

## Repository Structure

| Path | Description |
| --- | --- |
| [index.html](index.html) | WDD 131 course landing page |
| [styles/](styles/) | Styles for the course landing page and course assignments |
| [scripts/](scripts/) | JavaScript for forms, filtering, place data, temples, and footer dates |
| [week01/](week01/) | Basic page structure and layout exercise |
| [week02/](week02/) | Mobile navigation and basic JavaScript exercises |
| [week03/](week03/) | Responsive design and media-query examples |
| [week04/](week04/) | Lazy loading, JavaScript objects, tables, and spending-record exercises |
| [project/](project/) | HomeGoods site plan and implementation |
| [homegoods/](homegoods/) | HomeGoods website pages and assets |
| [alphatron-website-v2/](alphatron-website-v2/) | Responsive Alphatron Web Services website |
| [terryavant-design-site/](terryavant-design-site/) | Terryavant design website |
| [images/](images/) | Shared portraits, flags, temples, weather icons, and location assets |

## Course Assignments

- [temples.html](temples.html) displays a responsive temple album with mobile navigation.
- [filtered-temples.html](filtered-temples.html) generates and filters temple cards by age and area using JavaScript.
- [place.html](place.html) presents responsive information and weather details for New York City.
- [form.html](form.html) contains a product-review form that submits to [review.html](review.html).
- [week01/basic-layout.html](week01/basic-layout.html), [week02/](week02/), [week03/](week03/), and [week04/](week04/) contain focused exercises for page structure, responsive behavior, DOM interaction, and JavaScript data.

## Featured Websites

### Alphatron Web Services

[alphatron-website-v2/index.html](alphatron-website-v2/index.html) is a polished, responsive multi-page business website.

It includes:

- Services, process, digital-care, about, FAQ, contact, privacy, and terms pages
- Dark and light themes with preference saved in `localStorage`
- Responsive mobile navigation
- A demo project-enquiry form
- Current-year footer updates
- Local branding and social-media assets

The project README in [alphatron-website-v2/README.txt](alphatron-website-v2/README.txt) lists contact details, form handling, legal content, and case studies that should be replaced before publishing.

### HomeGoods

[project/index.html](project/index.html) is the implemented HomeGoods appliance website, with supporting pages for products, about, and contact information.

It demonstrates:

- Product cards generated from JavaScript data
- Product category filtering
- Saved category preferences with `localStorage`
- A simulated contact form
- Responsive navigation and layouts
- A written site plan in [project/siteplan.html](project/siteplan.html)

[homegoods/](homegoods/) also contains a separate HomeGoods-style implementation.

## Viewing the Projects

Open [index.html](index.html) directly in a browser, or serve the repository from a local HTTP server:

```bash
cd wdd131
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.

Individual project entry pages include:

- `http://localhost:8000/alphatron-website-v2/index.html`
- `http://localhost:8000/project/index.html`
- `http://localhost:8000/homegoods/index.html`

## Notes

- This repository is primarily educational and some forms are demonstrations rather than connected to a backend.
- External images and links in the course assignments may require an internet connection.
- [LICENSE](LICENSE) contains the repository license.
