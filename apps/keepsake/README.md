# Keepsake

Bundle ID: `me.ponchotang.Keepsake` · App Store name: Keepsake: Collection Tracker

| Page | File | Planned public path |
| --- | --- | --- |
| Privacy policy | `privacy.md` | `/keepsake/privacy` |
| Support | `support.md` | `/keepsake/support` |

No terms page: Keepsake has no accounts, no shared content and (for now) no paid
content, so Apple's standard EULA covers it.

## What the policy is based on

Checked against the app's code on 24 December 2026 (`develop` at v1.0.0):

- **Storage:** SwiftData on the device. iCloud sync uses CloudKit's *private*
  database, so the data sits in the person's own iCloud account.
- **Network:** only Apple services (CloudKit, MapKit place search and address
  lookup), plus opening a short Apple Maps or Google Maps link when the person
  pastes one, to read the place it points to.
- **Permissions:** camera (photograph items), location when in use (pin where an
  item was found). Photos are chosen with the system photo picker, which needs no
  library access; the date and place are read from the chosen photo on the device.
- **No** third-party SDKs, analytics, ads, crash reporting, accounts, or purchases.

Update `privacy.md` when any of that changes (for example an in-app purchase,
which would add a StoreKit section).

## Before publishing

- [ ] Fill in the support email (`{{SUPPORT_EMAIL}}` in both pages)
- [ ] Hosting decided and deployed
- [ ] URLs written into Keepsake's `appstore/metadata/en-AU/privacy_url.txt` and `support_url.txt`
