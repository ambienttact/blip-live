# BLIP-Live Website

Static research website for BLIP-Live / Salesforce AI Research.

## Local preview

Run from this directory:

```sh
python3 -m http.server 8771 --bind 127.0.0.1
```

Open http://127.0.0.1:8771/.

## Contents

HTML, CSS, JavaScript, the 4K overview video and poster, ten carousel PNGs, the framework image,
the evaluation radar SVG and favicon. Research resource buttons are placeholders until release.
Full-size carousel links use the same original-resolution PNGs.

## GitHub Pages

This project is published from the repository's `main` branch at
https://bliplive.salesforceresearch.ai/blip-live/.

The family-level custom domain is owned by the `ambienttact.github.io`
repository, so this project repository intentionally does not contain a
`CNAME` file. The `.nojekyll` file allows the static assets to be served
directly. No build process or package installation is required.
