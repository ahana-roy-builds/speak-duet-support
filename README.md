# Speak Duet support and privacy

Static support and privacy pages for the Speak Duet iPhone app and its
TestFlight beta, published with GitHub Pages under Ahana's account.

## Site URLs

Once GitHub Pages is enabled and its deployment completes:

- Support: https://ahana-roy-builds.github.io/speak-duet-support/
- Privacy: https://ahana-roy-builds.github.io/speak-duet-support/privacy.html

The beta contact route is TestFlight → Speak Duet → Send Beta Feedback.
A dedicated support alias or private contact form is still needed before the
public App Store release. Personal email addresses and review-contact details
are not included in these pages.

## Repository layout

```text
index.html
privacy.html
assets/
  app-icon.png
  site.css
.nojekyll
```

Both HTML pages use relative `assets/` URLs so they work at this GitHub Pages
project URL and when served locally. Keep the directory structure intact.
`.nojekyll` tells GitHub Pages to serve these static files without Jekyll.
There are no package dependencies or build commands.

## Enable GitHub Pages

1. Open repository Settings → Pages.
2. Under Build and deployment, choose Deploy from a branch.
3. Select branch `main` and folder `/(root)`, then Save.
4. Wait for the Pages deployment to complete and use Visit site.

[GitHub Pages publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Preview locally

Run from this repository's root:

```sh
python3 -m http.server 8765 --bind 127.0.0.1
```

Open http://127.0.0.1:8765/ and check both pages. Changes committed and pushed to
`main` publish automatically after Pages is enabled with the settings above.

## Update the pages

Edit the HTML or shared CSS, check navigation and phone layouts, then commit
and push the changes. Keep the privacy policy aligned with the shipped app's
account providers, subscription behavior, and provider data disclosures.

This public repository contains only website assets and documentation. The
app's Firebase configuration, Apple keys, provisioning files, and private
review contacts belong outside this repository.
