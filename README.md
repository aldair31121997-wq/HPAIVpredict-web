# HPAIVpredict web · Beta 0.1

Static research portal prepared for the GitHub account `aldair31121997-wq`.

The beta includes a landing page, a viewer for H5/H7 validation and a viewer for transient RNA structures. The two original supplied HTML reports are preserved byte for byte in `docs/reports/`. Their embedded JavaScript handles their existing interactions. This release does not execute R or accept analysis submissions.

## Publish on GitHub Pages

1. Create a new public repository named `HPAIVpredict-web` under `aldair31121997-wq`. On GitHub Free, Pages requires a public repository.
2. Extract this archive and upload the contents of `hpaivpredict-beta` to the repository root. Keep the `docs` directory and its subdirectories together.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, branch **main**, folder **/docs**, then **Save**.
5. Once GitHub finishes deployment, open the URL shown by Pages. For the repository name above, the expected address is `https://aldair31121997-wq.github.io/HPAIVpredict-web/`.

That address is an expected destination, not a claim that the site has been deployed. If you choose a different repository name, its path changes accordingly. No paid domain is required. An owned custom domain can be connected later.

The empty `docs/.nojekyll` file disables Jekyll processing. No build command, dependency installation or GitHub Actions workflow file is needed for this version.

GitHub documentation:

- https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Preview locally

After extracting, open `docs/index.html` in your browser. If local iframe loading is restricted by your browser, serve the `docs` directory with a local HTTP server.

## Update the reports

Replace `docs/reports/h5-h7-validation.html` or `docs/reports/transient-rna-structures.html` with a new exported HTML. Keep these filenames to retain the existing links. Update dates, size labels, descriptive text and preview figures when relevant. GitHub Pages republishes after changes are pushed to the configured branch.

## Files

- `docs/index.html`: portal landing page.
- `docs/validation.html`: validation viewer and download links.
- `docs/structures.html`: RNA structures viewer and download links.
- `docs/reports/`: original supplied reports.
- `docs/assets/site.css`: shared responsive appearance.
- `docs/assets/*-figure.*`: original figures extracted for previews.
- `docs/assets/favicon.svg`: simple H monogram.

Relative URLs support deployment at the repository subpath above or a custom domain. Report contents are isolated in iframes to keep their existing styles and scripts intact. For a wider view, use **Open full report**.

The report exports include a runtime MathJax loader that may request `mathjax.rstudio.com` for mathematical typesetting; core figures, tables and the heatmap data are embedded in the reports. Source-accession links lead to NCBI. The portal itself adds no analytics or third-party assets.

The scientific reports retain their existing authorship. No additional license is assigned by this packaging.
