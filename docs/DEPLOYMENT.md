# GitHub Pages deployment

Greenova is published at [stackiid.github.io/greenova/](https://stackiid.github.io/greenova/). The repository contains the files served by the browser. There is no build output to generate.

## Publish the site

1. Extract the archive and locate the folder containing `index.html`. Place that folder’s contents at the root of the [Greenova repository](https://github.com/stackiid/greenova).
2. Keep `assets/` and `styles/` alongside `index.html`. Include `sitemap.xml` and `robots.txt` at the same level.
3. Complete the [layout checks](../CONTRIBUTING.md#check-the-layout) and push the reviewed files to the branch used for GitHub Pages. For a branch-based setup, select the branch root as the publishing source.
4. Once published, open [Projects](https://stackiid.github.io/greenova/#projects) directly and reload. Check that the stylesheet, icons and project photographs load.

An extra directory above `index.html` would move the public files below the intended path.

## Search metadata

The canonical link, `og:url` and JSON-LD website and page addresses use the same URL, including the trailing slash. The [sitemap](https://stackiid.github.io/greenova/sitemap.xml) lists that URL once. The six section fragments identify locations within the page.

The [included crawler file](../robots.txt) is served under the project path. Crawlers look for rules at the host root, `https://stackiid.github.io/robots.txt`. The project sitemap can be submitted directly using its public address.

## Verify the preview

1. Open the [published JPEG](https://stackiid.github.io/greenova/assets/social-preview.jpg) in a new tab. It should show the Greenova wordmark, wind turbines, solar panels and a battery cabinet.
2. View the HTML source. Check that `og:image`, `twitter:image` and the JSON-LD image URL all point to the same absolute HTTPS address.
3. Compare the actual dimensions with the Open Graph and JSON-LD values. If the artwork changes, update the image descriptions for both sharing formats.
4. Check a shared link after publication. A platform may retain the earlier preview until it fetches the page again.

| Placement         | Image            | Destination                       |
| ----------------- | ---------------- | --------------------------------- |
| Website links     | 2400 × 1260 JPEG | `assets/social-preview.jpg`       |
| GitHub repository | 1280 × 640 PNG   | Repository social preview setting |
| Portfolio project | 1000 × 658 WebP  | Portfolio project image directory |

The original `assets/greenova.png` is a full-page reference screenshot. Keep it separate from the landscape sharing image.

## Moving to a new address

Update the canonical URL, Open Graph URL, image links and JSON-LD identifiers in the HTML. Revise the sitemap, crawler file and documentation links together. Verify the new page and image addresses from a browser before sharing them.
