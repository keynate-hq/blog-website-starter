# blog-website-starter

A dependency-free, accessible blog starter in a single `index.html`: post list, tag filtering, search, a reading view, estimated reading time, and dark mode. This is a new open-source project with no claimed users or adoption.

## Quick start

```bash
git clone https://github.com/keynate-hq/blog-website-starter.git
cd blog-website-starter
python3 -m http.server 8000
```

Open http://localhost:8000, or open `index.html` directly. No build step, no dependencies.

## Features

- Semantic HTML, skip link, keyboard-friendly controls, and `prefers-color-scheme` support.
- Sample posts with tags; click a post to read it without leaving the page.
- Live search across titles, excerpts, and tags.
- Reading-time estimate calculated from post length.

## Customizing

Edit the blog title and author line in `index.html`, colors in the `:root` CSS variables, and the `POSTS` array in the script. For real content, load posts from a CMS or a JSON file with `fetch()` using the same fields: `title`, `date`, `tags`, `excerpt`, and `body` (an array of paragraphs).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Disclosure

Maintained by Kanhaiya Kumar, founder of Keynate (https://keynate.com). The starter itself is fully open source.

## License

[MIT](LICENSE)
