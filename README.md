# App legal pages

Private source repository for the public legal and support pages used by Andy's
apps. Each app gets its own directory so policies do not get mixed together or
accidentally reused under the wrong product name.

This repository starts empty on purpose. The existing Passora site remains in
`ponchotang/walletpass-legal` and is not migrated here.

## Repository layout

```text
apps/
  <app-slug>/
    README.md
    privacy.md
    support.md
    terms.md
templates/
  privacy.md
  support.md
  terms.md
```

The Markdown files are the source of truth. A Pages or static-site deployment
can publish them at stable app-scoped URLs such as:

```text
https://<public-host>/<app-slug>/privacy
https://<public-host>/<app-slug>/support
https://<public-host>/<app-slug>/terms
```

## Adding an app

1. Copy the templates into `apps/<app-slug>/`.
2. Replace every placeholder with the app's actual data practices and contact
   details.
3. Record the bundle ID and public URLs in the app's README.
4. Validate the content and public deployment before entering the URLs in App
   Store Connect.

Never put API keys, signing material, or private user data in this repository.
