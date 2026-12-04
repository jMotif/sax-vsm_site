# SAX-VSM website

Source of the SAX-VSM project site, published at
<https://jmotif.github.io/sax-vsm_site/>. The library itself lives in
[jMotif/sax-vsm_classic](https://github.com/jMotif/sax-vsm_classic).

The site is built with [Hugo](https://gohugo.io/) (extended edition; CI uses 0.163.3)
from plain Markdown under `content/`. It shares its design system
(`assets/css/main.css`) with the GrammarViz site; `params.accent = "saxvsm"` in
`hugo.toml` selects the accent color.

## Layout

```
hugo.toml              site config (baseURL is the GitHub Pages subpath)
content/               page content (Markdown)
  _index.md              home
  algorithm/             the primer: z-normalization, PAA, SAX, tf·idf, cosine, SAX-VSM …
  patterns/              motif and discord discovery
  classification/        classifying with the SAX-VSM jar
  clustering/            k-means and hierarchical clustering
assets/css/main.css    the design system (shared with GrammarViz)
layouts/               templates, partials, shortcodes, render hooks
static/images/         figures (and cp95.pdf)
```

## Build and preview

```
hugo server            # live preview at http://localhost:1313/sax-vsm_site/
hugo --gc --minify     # static site written to public/
```

## Deployment

The GitHub Actions workflow `.github/workflows/hugo.yml` builds the site with
`hugo --gc --minify` and deploys it to GitHub Pages on every push to `master`.
Pull requests run the same build but do not deploy. There is no `gh-pages` branch.

## Writing content

- Figures: `{{< fig src="name.png" w="800" alt="…" >}}` (images in `static/images/`).
- Math: `$$ … $$` (display) and `\( … \)` (inline); MathJax loads on pages that contain math.
- Cross-page links use `{{< ref "/algorithm/sax" >}}`.
- Release version: `{{< param maven >}}` gives the Maven coordinate and `{{< version >}}` its version part, both from `params.maven` in `hugo.toml`; they also work inside code blocks. A release bump edits that one line. The sentence in `content/classification/_index.md` that names the jar the transcripts came from is literal on purpose: change it only after re-checking the transcripts.
- The algorithm primer is ordered by each page's `weight`.
