# ErikaBioInfo.github.io

Source of my personal website: **https://erikabioinfo.github.io**

It is one static page with plain HTML, CSS and a little JavaScript. It has no framework and no build step. GitHub Pages serves the `main` branch as it is.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole page: styles, content and the scripts that draw the genome graphics |
| `photo.jpg` | Profile photo, 480 x 480 px |
| `.nojekyll` | Tells GitHub Pages to serve the files without running Jekyll |

## Edit the content

The content for experience, publications, projects and skills lives in JavaScript arrays at the bottom of `index.html` (`jobs`, `pubs`, `projects`, `skills`). To change an entry, edit its array.

The gene-arrow tracks and the circular genome map are drawn by the `geneTrack` function and the genome map code in the same script. They are illustrations, not real data.

## Preview locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy

Push to `main`. In the repository settings, under **Pages**, set the source to *Deploy from a branch*, branch `main`, folder `/ (root)`.

## Use of AI

I designed and built the page with help from Claude, an AI assistant. All the content comes from my CV. I reviewed every line and checked the links, and I tested the page in light and dark mode and at phone width.
