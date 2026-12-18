# Privacy Policies

This repository hosts the privacy policies for the mobile applications published by **George Mathias** ([@Mathi031](https://github.com/Mathi031)). The policies are served as static pages through GitHub Pages.

## Apps Covered

| App | English | Español |
|-----|---------|---------|
| QR Scanner | [Privacy Policy](https://mathi031.github.io/privacy-policies/qrscanner/) | [Política de Privacidad](https://mathi031.github.io/privacy-policies/qrscanner/es) |
| Manzanero Maps | [Privacy Policy](https://mathi031.github.io/privacy-policies/manzanero-maps/) | [Política de Privacidad](https://mathi031.github.io/privacy-policies/manzanero-maps/es) |
| Rutas de Arequipa | [Privacy Policy](https://mathi031.github.io/privacy-policies/rutas-arequipa/) | [Política de Privacidad](https://mathi031.github.io/privacy-policies/rutas-arequipa/es) |

## Repository Structure

```
privacy-policies/
├── README.md          This file
├── _config.yml        Jekyll configuration (jekyll-theme-cayman)
├── index.md           Landing page listing covered apps
├── qrscanner/
│   ├── index.md       QR Scanner — Privacy Policy (English, default)
│   └── es.md          QR Scanner — Política de Privacidad (Spanish)
├── manzanero-maps/
│   ├── index.md       Manzanero Maps — Privacy Policy (English, default)
│   └── es.md          Manzanero Maps — Política de Privacidad (Spanish)
└── rutas-arequipa/
    ├── index.md       Rutas de Arequipa — Privacy Policy (English, default)
    └── es.md          Rutas de Arequipa — Política de Privacidad (Spanish)
```

Each app gets its own folder. The English policy lives in `index.md` (served at the folder root) and the Spanish translation in `es.md`.

## Maintenance

The **"Last updated"** date at the top and bottom of each policy must be revised whenever the policy content changes. Update the policy when any of the following happens:

- **Data practices change** — the app starts collecting, storing, or transmitting any new category of data, or stops doing so.
- **SDKs or dependencies change** — a new third-party SDK or library is added (especially analytics, advertising, crash reporting, or anything that makes network calls), or one is removed.
- **Permissions change** — the app requests a new runtime or manifest permission, or drops one.
- **New legal requirements** — a regulation (GDPR, CCPA, COPPA, Google Play policy, etc.) introduces new disclosure obligations that affect the app.

When updating, change the "Last updated" date in **both** the English and Spanish versions to keep them in sync.
