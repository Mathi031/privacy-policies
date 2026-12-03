# Manzanero Maps — Privacy Policy

Last updated: December 3, 2026

🌐 [Versión en español](./es)

## 1. Introduction

Manzanero Maps is developed by George Miguel Puma Salcedo ([georgepuma.dev](https://georgepuma.dev)), an individual developer. This privacy policy applies to the **Manzanero Maps** mobile application (application ID `dev.mathi031.inkamapsfield`) distributed through Google Play and/or the App Store.

The app shows a field map for Arequipa using the **InkaMaps** map API, **MapLibre** rendering, and drive route previews via **OSRM**. It does not create user accounts or sync personal data to an app-owned backend.

## 2. Summary (TL;DR)

- No accounts or user profiles in Manzanero Maps.
- Location (When In Use) is optional and used on-device for the location puck and route origin.
- Dropped destinations and reverse geocode live in session memory; there is no cloud history owned by this app.
- Offline Arequipa map tiles are stored only on the device and can be deleted from the in-app menu.
- Internet is required for online map, geocode, and routing; the offline pack reduces network need for pan/zoom in Arequipa.
- No first-party analytics, ads, or app trackers.

## 3. Data the app handles

| Data | Use | Retention |
|------|-----|-----------|
| Device location (When In Use) | Show your position and compute drive route previews | On-device while using the feature; not uploaded to Manzanero Maps servers |
| Coordinates of places you mark | Reverse geocode and route preview | Session memory only |
| Downloaded offline map tiles | View the map offline | Local storage; removable from the menu |

## 4. Third-party services

- **InkaMaps** (base map and geocode): style/tile/geocode requests with an API key embedded in the build. See InkaMaps’ own policy as well.
- **OSRM** (public demo or a configured endpoint): drive route geometry. Requires network; not part of the offline pack.
- **MapLibre**: open-source rendering engine on the device.

## 5. Permissions

- **Location (approximate/precise, while in use):** optional. Without it the map remains usable; there is no “My location” puck or GPS origin for routes.
- **Internet:** required for online map, geocode, and routing.

## 6. Children

The app is not directed at children under 13 and does not knowingly collect children’s data.

## 7. Contact

Privacy questions: [georgepuma.dev](https://georgepuma.dev) or the Manzanero Maps store listing.
