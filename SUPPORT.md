# Support

Greenova demonstrates a renewable energy website. The project examples, impact figures and contact information are sample content. Use the [live site](https://stackiid.github.io/greenova/) to compare a local copy with the published page.

## Navigation

**How do I close the menu on a phone?**

Select the close icon in the header. Following a link moves to its section and leaves the menu open. The menu requires a browser with CSS `:has()` support.

**Why does Resources open a section called Latest Insights and News?**

**Resources** links to [the blog section](https://stackiid.github.io/greenova/#blog), which contains three article previews. **Read More** returns to the same section. The project and service cards also use links within the landing page.

**Where does Contact Us lead?**

The link goes to [the closing banner](https://stackiid.github.io/greenova/#contact). The sample phone number, address and email appear in the footer below it. There is no submission form.

## Troubleshooting

| Symptom                                         | Check                                                                                                                                                                      |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The server displays a file listing              | Follow [Getting Started](./README.md#getting-started) from the folder containing `index.html`.                                                                             |
| The page displays plain text without its layout | Check that `styles/style.css` is present and that the browser loads it successfully.                                                                                       |
| Icons, fonts or photos are missing              | Inspect the Network panel for failed requests to cdnjs, Google Fonts or Unsplash.                                                                                          |
| The menu icon is missing on a phone             | Check the Font Awesome stylesheet and font files. The control uses icons for both states.                                                                                  |
| A shared link shows an old image                | Check the [published preview](https://stackiid.github.io/greenova/assets/social-preview.jpg) and follow the [verification steps](./docs/DEPLOYMENT.md#verify-the-preview). |

## Report an issue

Use the [repository issue tracker](https://github.com/stackiid/greenova/issues). Include the section link, browser, viewport width and steps to reproduce the problem. State whether it happens locally, on the live page or both. For a loading problem, include the affected resource URL and response status.
