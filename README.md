# Bitdull documentation

The organisation's GitHub Pages landing page at [docs.bitdull.org](https://docs.bitdull.org/).

Documentation is built and published by each project's repository, not by this
repository. GitHub Pages serves those sites beneath the organisation's custom
domain, for example `/httpsign/`.

The landing page and project documentation sites share the [Bitdull branding](main.css)
and [logo](logo.svg), hosted at the root of `docs.bitdull.org`.

## Pages configuration

Publish from the root of the `main` branch. The custom domain is
`docs.bitdull.org`; configure it in repository Pages settings and verify the
domain in the organisation's Pages settings. The DNS CNAME record for `docs`
points to `bitdull.github.io`.

## Discovery files

The root [robots.txt](robots.txt) permits crawling and points to the
[sitemap index](sitemap.xml). The index references the homepage sitemap and each
project's own sitemap, generated automatically by its Sphinx HTML build.
[llms.txt](llms.txt) provides a concise documentation index for AI tools.

When adding a project, update `index.html`, `sitemap.xml` and `llms.txt`,
and ensure the project's documentation build publishes a `sitemap.xml`.

## Licence

Copyright © 2026 Neil Smith.

The material in this repository is licensed under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE) licence.
Documentation published by individual project repositories remains subject to those projects' respective licences.
