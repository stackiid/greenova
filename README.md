# Greenova

![HTML5](https://img.shields.io/badge/HTML-5-E34F26)
![CSS3](https://img.shields.io/badge/CSS-3-1572B6)
![JavaScript](https://img.shields.io/badge/JavaScript-none-lightgrey)
![License](https://img.shields.io/badge/license-MIT-green)

Greenova is a responsive, single-page marketing website for a renewable energy company. Visitors can explore solar, wind, energy storage and consulting services, then browse three sample projects in California, Texas and Nevada.

The site uses plain HTML5 and CSS3. A checkbox and the CSS `:has()` selector control the mobile menu. No JavaScript or build step is required.

## Live Demo

[https://stackiid.github.io/greenova/](https://stackiid.github.io/greenova/)

## Table of Contents

- [Features](#features)
- [Page Sections](#page-sections)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Design System](#design-system)
- [Responsive Design](#responsive-design)
- [Accessibility](#accessibility)
- [SEO](#seo)
- [Performance Considerations](#performance-considerations)
- [Browser Support](#browser-support)
- [Known Limitations](#known-limitations)
- [License](#license)
- [Acknowledgements](#acknowledgements)

## Features

- Sticky navigation with a translucent background and a CSS-only mobile menu
- Hero with an **Explore Solutions** link, a scroll indicator and a floating information card
- A three-part feature strip covering sustainability, reliability and responsibility
- Four service cards for solar energy, wind energy, energy storage and consulting
- Company statistics in **About Us** and a separate impact section with a highlighted emissions figure
- A project gallery with one tall photograph beside two stacked cards
- Two **Get Started Today** links leading to the contact section
- Three article previews with topic labels and photographs
- A footer with quick links, service links, social icons and contact details
- Shared CSS custom properties and fluid typography and spacing with `clamp()`

## Page Sections

| Order | Section              | Anchor                                                         | Content                                                          |
| ----- | -------------------- | -------------------------------------------------------------- | ---------------------------------------------------------------- |
| 1     | Navigation           |                                                                | Logo, five section links, Search and Contact Us                  |
| 2     | Hero                 | [`#home`](https://stackiid.github.io/greenova/#home)           | Headline, supporting copy, Explore Solutions and a floating card |
| 3     | Feature strip        |                                                                | Sustainable, Reliable and Responsible                            |
| 4     | About                | [`#about`](https://stackiid.github.io/greenova/#about)         | Company introduction, three highlights and three statistics      |
| 5     | Solutions            | [`#solutions`](https://stackiid.github.io/greenova/#solutions) | Solar, wind, energy storage and consulting                       |
| 6     | Impact               |                                                                | Three sample metrics and a wind farm photograph                  |
| 7     | Projects             | [`#projects`](https://stackiid.github.io/greenova/#projects)   | Solar, wind and hybrid installations with locations              |
| 8     | Call to action       |                                                                | Ready to Switch to Clean Energy?                                 |
| 9     | Why choose us        |                                                                | Four reasons to work with the company                            |
| 10    | Blog                 | [`#blog`](https://stackiid.github.io/greenova/#blog)           | Article previews on solar power, wind power and storage          |
| 11    | Final call to action | [`#contact`](https://stackiid.github.io/greenova/#contact)     | Be Part of the Clean Energy Movement                             |
| 12    | Footer               |                                                                | Brand summary, navigation, contact details and legal links       |

The company information, project descriptions, statistics and contact details are sample content.

## Tech Stack

| Category      | Technology                                                                                                 |
| ------------- | ---------------------------------------------------------------------------------------------------------- |
| Markup        | Semantic HTML5 using `header`, `nav`, `main`, `section`, `article` and `footer`                            |
| Styling       | CSS3 with custom properties, Grid, Flexbox, `clamp()`, `:has()`, `position: sticky`, and `backdrop-filter` |
| Fonts         | Plus Jakarta Sans for headings and Inter for body text, served by Google Fonts                             |
| Icons         | Font Awesome from cdnjs                                                                                    |
| Images        | Unsplash photographs, a local favicon and a local sharing image                                            |
| JavaScript    | None                                                                                                       |
| Build tooling | None                                                                                                       |

## Project Structure

| Path                                                            | Purpose                                                                                        |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| [`index.html`](./index.html)                                    | Page content, navigation and search metadata                                                   |
| [`styles/style.css`](./styles/style.css)                        | Design tokens, layout, components and responsive rules                                         |
| `assets/favicon.png`                                            | Browser tab icon                                                                               |
| `assets/greenova.png`                                           | Full-page screenshot for reference                                                             |
| `assets/social-preview.jpg`                                     | Image used by Open Graph and X cards                                                           |
| [`sitemap.xml`](./sitemap.xml) and [`robots.txt`](./robots.txt) | Canonical page listing and crawler directives                                                  |
| [`docs/`](./docs/)                                              | [Editing content](./docs/CONTENT_MANAGEMENT.md) and [deploying the site](./docs/DEPLOYMENT.md) |

See [Contributing](./CONTRIBUTING.md) for review steps and [Support](./SUPPORT.md) for help with the demo.

## Prerequisites

- A browser that supports CSS `:has()` for the mobile menu.
- Internet access for the fonts, icons and photographs.
- Python 3 for the optional local server, or another static file server.

## Getting Started

Clone the repository and enter the project folder.

```bash
git clone https://github.com/stackiid/greenova.git
cd greenova
```

If you downloaded the ZIP, extract it and open the folder containing `index.html`. You can open that file directly in a browser or start a local server from the same folder.

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

On Windows, replace `python3` with `py -3`. Visit [the local site](http://127.0.0.1:8000/) and select **Explore Solutions** to reach the service cards. Press `Ctrl+C` in the terminal to stop the server.

## Design System

The `:root` block in [`styles/style.css`](./styles/style.css) defines the shared design tokens. The main palette pairs a warm background (`#FAF8F2`) with dark green (`#12321F`), primary green (`#1F5C39`) and a lighter accent (`#4C8C5B`).

| Group           | Examples                                                                                                                                                            |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Colors          | `--color-bg`, `--color-bg-alt`, `--color-dark`, `--color-primary`, `--color-accent`, `--color-accent-light`, `--color-text`, `--color-text-muted`, `--color-border` |
| Typography      | `--font-display`, `--font-body`, `--fs-body`, `--fs-lead`, `--fs-small`, `--fs-eyebrow`                                                                             |
| Spacing         | `--space-3xs` to `--space-xl`, `--section-padding`, `--section-padding-mobile`, `--container-width`, `--container-pad`                                              |
| Shape and depth | `--radius-sm` to `--radius-full`, `--shadow-sm`, `--shadow-md`, `--shadow-lg`                                                                                       |
| Motion          | `--transition-fast`, `--transition`                                                                                                                                 |

Reusable classes such as `.container`, `.btn`, `.btn-primary`, `.eyebrow`, and `.section-heading` are shared across sections.

## Responsive Design

Typography, spacing and corner radii scale with the viewport. The layout also changes at five breakpoints.

| Breakpoint          | Behavior                                                                                                 |
| ------------------- | -------------------------------------------------------------------------------------------------------- |
| 1800px and wider    | Container maximum width increases to 1320px                                                              |
| 1024px and narrower | The hero, About, Why Choose Us, Projects and the call-to-action banner stack vertically                  |
| 860px and narrower  | The mobile toggle replaces the desktop links and Search button                                           |
| 480px and narrower  | The hero and About cards return to normal flow. The featured impact figure returns to its standard size. |
| 340px and narrower  | Navigation actions and feature items use tighter gaps                                                    |

### Mobile Menu

The menu label targets `#nav-toggle`. Checking it activates `.navbar:has(.nav-toggle-input:checked)`, which expands the navigation panel and replaces the hamburger icon with a close icon. Select the icon again to collapse the panel. Both layouts use the same navigation links.

## Accessibility

- The page declares `lang="en"` and uses semantic landmarks.
- The primary navigation, search control, menu label and social links have accessible names.
- Decorative navigation icons use `aria-hidden`. Each inline photograph has alternative text.
- The stylesheet defines `:focus-visible` outlines for links, buttons and inputs.

The mobile menu has a keyboard limitation. Its checkbox is visually hidden and marked `aria-hidden`, and focus on the checkbox has no visible indicator on the menu label.

## SEO

The [public page](https://stackiid.github.io/greenova/) is the canonical URL. Its six section links share one entry in the [sitemap](./sitemap.xml).

The HTML includes a title, description, Open Graph tags, an X large-image card and JSON-LD describing the website and page. Both sharing formats use the 2400 × 1260 JPEG in `assets/`. The [deployment guide](./docs/DEPLOYMENT.md) covers the public addresses and preview checks.

## Performance Considerations

- One local stylesheet handles the layout, controls and transitions.
- Google Fonts requests use preconnect hints and `display=swap`.
- The page uses 11 inline photographs and a background photograph for the final banner. All load from Unsplash.
- The 1920 × 7831 screenshot is a reference asset. Only the landscape JPEG appears in the sharing metadata.

## Browser Support

The desktop navigation uses standard links. At 860 pixels and below, opening the menu requires CSS `:has()` support. In browsers without that selector, the panel stays collapsed.

The [review checklist](./CONTRIBUTING.md#check-the-layout) covers the menu, breakpoints and section links.

## Known Limitations

- The Search button is a visual example. No search function is connected.
- **Contact Us** and **Get Started Today** lead to the final banner. The sample contact details are in the footer. There is no form or backend.
- Service, project and article links lead to sections on this page. The demo contains previews only.
- The mobile menu stays open after a visitor follows a section link.
- Social icons and legal links use `#` placeholders.
- Fonts, icons and photographs depend on external hosts.

## License

This project is licensed under the MIT License. See the [LICENSE](./LICENSE) file for details.

Copyright (c) 2026 Ubaid Ahmad

## Acknowledgements

- Photographs from [Unsplash](https://unsplash.com)
- Plus Jakarta Sans and Inter from [Google Fonts](https://fonts.google.com)
- Icons from [Font Awesome](https://fontawesome.com)
