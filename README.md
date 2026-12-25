# cherkva.dev

The developer website: the software projects that serve the Bulgarian Orthodox community.
One static page, in English with a Bulgarian switch. There is no build step.

The fonts in `fonts/` are [Sofia Sans](https://github.com/lettersoup/Sofia-Sans), unchanged, under the [SIL Open Font License](fonts/OFL.txt).

## Adding a project

Copy the `<article class="project">` block in `index.html` and change its text and links.
English text is in the page itself. The Bulgarian is in the `data-bg` attribute of the same element.
State a licence only when the project's repository has one.

GitHub Pages shows `404.html` for a wrong address at any depth, so its links begin with `/`.

## Sharing

The `og:` tags in `index.html` and the picture in `social/` are what Facebook and the like show beside a link.
The picture is drawn by `social/make.js` in [cherkva/calendar](https://github.com/cherkva/calendar). Give a changed picture a new name, because Facebook keeps the old one under the old address.

## The domain

`cherkva.dev` is set in this repository's Pages settings and in the `CNAME` file, so keep that file.
Its DNS is at GoDaddy. Keep the two TXT records there that start with `_gh-` and `_github-pages-challenge-`:
they are how GitHub knows the domain belongs to this organization.
