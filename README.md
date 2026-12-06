# MAGFIND-CXR project page

Served by GitHub Pages at https://pablomessina.github.io/magfind-cxr-project-page/ (repo
`PabloMessina/magfind-cxr-project-page`, Pages from the `main` branch, root folder). The
paper links to this URL at the end of its abstract (`\projectlink` in the
paper's `main.tex`).

Built from the [Academic Project Page Template](https://github.com/eliahuhorwitz/Academic-project-page-template),
starting from the CURE project page.

## Content

- `index.html`: title, authors, link buttons, teaser, abstract, acknowledgments,
  and a commented-out BibTeX block.
- `static/images/teaser.png`: Fig. 1 of the paper, rendered from page 1 of the
  arXiv PDF at 300 dpi.

## Updating

- Release a resource: in `index.html`, give its button an `href`, and remove the
  `is-coming-soon` class and the `coming soon` span.
- After arXiv: link the Paper and arXiv buttons, uncomment the BibTeX block with
  the arXiv id, and add `citation_pdf_url` and `citation_publication_date`.
- Keep the abstract and acknowledgments in sync with the paper.
- Until the paper is accepted, the page must not mention CVPR (CVPR 2027 author
  guidelines), and must not use Gradient Health's name or logo (ReXGradient
  licence, Sec. 11).
