# Contributing to Greenova

Greenova is a single HTML page with one stylesheet. Open the [local site](./README.md#getting-started) before editing and identify the section you want to change.

## Make a focused change

| Task                  | Where to work                                                    | What to review                                                                  |
| --------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Edit a service        | `.solutions-grid` in [index.html](./index.html)                  | Compare the card title with the corresponding footer link.                      |
| Update a project      | `.projects-media` in [index.html](./index.html)                  | Check the caption, location, crop and alternative text together.                |
| Adjust a shared style | `:root` or the component rule in [style.css](./styles/style.css) | Check another section that uses the same property.                              |
| Change a section ID   | The section and every link to its fragment                       | Test the header, footer, buttons and [README links](./README.md#page-sections). |

Keep navigation usable with JavaScript disabled. When replacing a photograph, include its source in the pull request. The [content guide](./docs/CONTENT_MANAGEMENT.md) lists related edits that are easy to miss.

## Check the layout

The page has no build or test command. Use the browser's responsive view to check each breakpoint affected by a change.

| Viewport widths   | Expected change                                                   |
| ----------------- | ----------------------------------------------------------------- |
| 340px and 341px   | Navigation and feature gaps tighten at 340px.                     |
| 480px and 481px   | At 480px the hero and About cards move into normal flow.          |
| 860px and 861px   | The mobile toggle gives way to desktop links and Search at 861px. |
| 1024px and 1025px | The hero, About and Projects return to two columns at 1025px.     |
| 1799px and 1800px | The maximum container width increases from 1200px to 1320px.      |

At phone width, open the menu, choose **Projects** and close the panel. Confirm the address ends in `#projects`. On desktop, follow **Resources** to `#blog`. Use `Tab` to check focus outlines on the links.

## Submit a pull request

Run `git diff --check` and review `git diff`. Describe the change, list the sections affected and note which widths you checked. For changes to public URLs or share cards, complete the [deployment checks](./docs/DEPLOYMENT.md#verify-the-preview).
