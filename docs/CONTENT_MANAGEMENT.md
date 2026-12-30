# Editing Greenova content

Open [index.html](../index.html) and search for the section ID or class in the table below. The page stores its copy directly in the markup. Save the file and refresh the [local site](../README.md#getting-started) to review changes.

## Section links

| Visible link                     | Target       | What it opens                                 |
| -------------------------------- | ------------ | --------------------------------------------- |
| Home                             | `#home`      | Main heading, introduction and hero image     |
| Solutions and Explore Solutions  | `#solutions` | Four service cards                            |
| About Us                         | `#about`     | Company background, highlights and statistics |
| Projects                         | `#projects`  | Three project photographs and locations       |
| Resources                        | `#blog`      | Three article previews                        |
| Contact Us and Get Started Today | `#contact`   | Closing banner above the footer               |

The header uses the same list for desktop and mobile navigation. The footer has its own list. If a section ID changes, update links in both places, the buttons in the page body and the [README](../README.md#page-sections).

## Services and projects

Each `.solution-card` contains an icon, heading, summary and link. The service names appear again in the footer’s **Solutions** column. Keep both sets in the same order.

The projects section places one tall solar photograph beside a pair of smaller cards. To replace the wind project, find **Wind Energy Project** in `.project-card-group`. Update the image source, alternative text, project name and location together. Check the crop and the contrast between the caption and photograph.

## Statistics

The About section uses `.about-stats-card` for years of experience, completed projects and client satisfaction. The separate `.impact-stats` group shows project volume, avoided emissions and customer count. The card with the `featured` class receives the dark background.

Treat these numbers as examples. When adapting the page for an organization, check the time period and scope of each figure. In particular, **Projects Completed** and **Clean Energy Projects** have different sample totals.

## Photographs and article previews

Each `.blog-card` pairs a photograph with a topic, headline and **Read More** link. Update all four when replacing an article. If a full article becomes available, link to its published address.

The closing banner uses a background image in the `.final-cta::before` rule in [style.css](../styles/style.css). The hero references the same Unsplash photograph at a different width in the HTML. Check both locations when changing that photograph.

The social preview is a separate asset. Follow the [deployment guide](./DEPLOYMENT.md#verify-the-preview) when replacing it.
