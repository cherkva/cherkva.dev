# cherkva.dev

The developer website: the software projects that serve the Bulgarian Orthodox community.
One static page, in English with a Bulgarian switch. There is no build step.

## Adding a project

Copy the `<article class="project">` block in `index.html` and change its text and links.
English text is in the page itself. The Bulgarian is in the `data-bg` attribute of the same element.

## The domain

`cherkva.dev` is set in this repository's Pages settings and in the `CNAME` file, so keep that file.
Its DNS is at GoDaddy. Keep the two TXT records there that start with `_gh-` and `_github-pages-challenge-`:
they are how GitHub knows the domain belongs to this organization.

## When cherkva.org is connected

In `index.html`, change `https://cherkva.github.io/` to `https://cherkva.org/`, including the calendar link.
