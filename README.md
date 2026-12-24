# cherkva.dev

The developer website: the software projects that serve the Bulgarian Orthodox community.
One static page, in English with a Bulgarian switch. There is no build step.

## Adding a project

Copy the `<article class="project">` block in `index.html` and change its text and links.
English text is in the page itself. The Bulgarian is in the `data-bg` attribute of the same element.

## When the domain is connected

1. Set `cherkva.dev` as the custom domain in this repository's Pages settings.
2. In `index.html`, change `https://cherkva.github.io/` to `https://cherkva.org/`, including the calendar link.
