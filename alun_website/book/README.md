# Bookdown project: `book/`

This folder contains a Bookdown project for project write-ups. The book is configured to output to `docs/book` so it can be served by GitHub Pages.

Build locally (RStudio or R):

```r
options(repos = c(CRAN = "https://cloud.r-project.org"))
setwd("book")
bookdown::render_book("index.Rmd", "bookdown::gitbook")
```

Preview the built site at: `docs/book/index.html` (or `http://127.0.0.1:8000/docs/book/index.html` when running a local server).
# Bookdown project: `book/`

This folder contains a minimal Bookdown scaffold to author project write-ups using R Markdown.

Files added:
- `_bookdown.yml` — Bookdown configuration (output directory set to `book/_book`).
- `index.Rmd` — Minimal starting page.

Quick setup (macOS / zsh):

1. Install R (if needed):

```zsh
brew install --cask r
```

2. Install required R packages (one-time):

```zsh
Rscript -e 'install.packages(c("bookdown","rmarkdown"))'
```

Build the book locally:

```zsh
Rscript -e 'bookdown::render_book("book/index.Rmd", "bookdown::gitbook")'
```

By default this outputs to `book/_book`. To preview the built site while the project server is running, open:

```
http://127.0.0.1:8000/book/_book/index.html
```

Notes and next steps:
- Add more `.Rmd` files for chapters and list them in `_bookdown.yml` under `rmd_files`.
- Consider a CI workflow to build and publish the site (e.g., GitHub Actions + `gh-pages` or writing to `docs/`).
