# Speak Duet support and privacy pages

Prepared locally for the Commerce build. This directory has not been published.
It is a self-contained static site: `index.html` is support, `privacy.html` is
the policy, and `assets/` holds the existing app icon and shared CSS. No build
step, JavaScript, external fonts, analytics, or contact-form backend is required.

Preview from the repository root:

```sh
python3 -m http.server 8765 --bind 127.0.0.1 --directory distribution/speak-duet
```

Before publication:

- Confirm the dedicated support email or private contact-form URL. Current
  pages use TestFlight's Send Beta Feedback as the beta contact route. Add the
  confirmed private support route before the public App Store release; do not
  publish personal email addresses, phone numbers, or private review contacts.
- Hosting platform selected: GitHub Pages under Ahana's account. Suggested
  separate public repository: `ahana-roy-builds/speak-duet-support`. Create it
  with a README, upload `index.html`, `privacy.html`, and `assets/` at the root,
  then select Settings → Pages → Deploy from a branch → main → /(root).
  The policy includes GitHub's hosting disclosure and privacy-policy link.
  Do not reuse the original LocalLingo site's owner, URL, or no-accounts policy.
- Recheck the policy against the final Commerce archive's aggregated SDK
  privacy report and configured provider behavior. The pinned Google Sign-In
  SDK declares more data types than the app's own manifest; see the
  [TestFlight tracker](../../docs/speak-duet-testflight.md) for the inventory.
- Publish only these site files and verify public HTTPS URLs. Then set the
  actual root URL as `SUPPORT_URL` and its `privacy.html` URL as
  `PRIVACY_POLICY_URL` in the ignored Commerce override and App Store Connect.

The pages deliberately have no invented public hostname or contact address.
