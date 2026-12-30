# Rutas de Arequipa — Privacy Policy

Last updated: December 30, 2026

[Versión en español](./es)

## Introduction

Rutas de Arequipa (`pe.rutasarequipa.app`) is developed by George Miguel Puma Salcedo. For questions or requests about your data, email [mathi0369@gmail.com](mailto:mathi0369@gmail.com) or use the [developer site](https://georgepuma.dev).

## Location

If you grant permission, the app shows your location on the map and uses it to orient the trip. When you start guidance, Android may keep updating location while you switch apps or lock the phone. Trip tracking ends when you tap «Finalizar» (Finish). You can set a manual origin and confirm guidance stages in the app. The full GPS history of the trip is processed on the device and is not sent to our server.

## Map, search, and walking

In versions later than 0.5.4, the street map is included in the app, and viewing it sends no data to any map provider. In version 0.5.4 and earlier, OpenFreeMap receives tile requests for the visible area. Photon receives the text you type and a reference area in Arequipa. Search may also use the Android geocoder as a fallback. OSRM/FOSSGIS receives over HTTPS the start and end of each walking leg, which may include a point derived from your location. These queries are used to suggest results or calculate directions and, in version 0.5.4 and earlier, to show the map.

The device stores your theme, saved places, and up to fifteen recent places. You can remove saved places in the app. To clear all local storage, use Android settings or uninstall the app.

## Voluntary reports

If report submission is available, you may add a comment about a line, its sign, or a boarding/alighting area. Supabase receives over HTTPS the comment, the line and direction, the point on the route when relevant, and an anonymous session identifier. When app verification is active, submission and withdrawal go through our server, which checks a short-lived installation token. Reports include a date and review status. This version does not request or send photos. Avoid writing names, contact details, or other personal information in your comment.

We use reports to correct and corroborate transit information. Only approved observations are shown publicly. You can withdraw a report from «Acerca de Rutas de Arequipa» → «Mis aportes». Withdrawal removes the published observation and leaves the report pending purge. Pending reports expire after 30 days. Approved observations are kept while they support the catalog or until withdrawn.

## Advertising and purchases

The app may show an opening ad (App Open) when the process starts, not during trip guidance. Ads are served by Google AdMob. AdMob may process the device advertising ID, technical device data, and interactions with the ad, according to [Google's policies](https://policies.google.com/privacy). You can turn ads off with a one-time in-app purchase («Quitar anuncios») managed by Google Play Billing. Purchase status is restored with your Google Play account.

In some countries, for example those in the European Economic Area, the United Kingdom, and Switzerland, Google may ask you when you open the app to choose how your data is used for ads. We use Google's User Messaging Platform (UMP) to show that form and check the status of your choice. In versions later than 0.5.4, the app only requests ads when that status allows it and, where applicable, you can change your choice in "About Rutas de Arequipa" → "Ad privacy choices". The map, the routes, and the guide work the same whatever you choose. If you bought "Remove ads", the app does not request ads or show that form when it opens.

When the purchase is verified on our server, the app sends the Google Play purchase token. The server asks Google for the status of that order, stores the token to recognize the purchase and refunds, and returns a signed receipt that the phone stores. That receipt does not include your name or email.

## App integrity and catalog

Trip guidance and the route catalog work offline. The catalog travels encrypted inside the app and is decrypted on the phone. If there is a network connection, the app may ask our server whether a newer catalog is available and, if so, download it through a temporary URL. That request does not send your location or destination.

To protect purchases, contributions, and catalog updates, the store version may ask Google Play for an integrity token of the device and the installation. The token is sent to our server, which verifies it with Google and issues a short-lived permit. If that check fails or there is no network, the map and guidance remain available. We do not use that check to block looking up buses.

We do not use our own usage-analytics SDK. To request access, correction, or deletion of contribution data, email [mathi0369@gmail.com](mailto:mathi0369@gmail.com). If you keep a contribution code, include it so we can locate the record. Keep your credentials and session codes private.
