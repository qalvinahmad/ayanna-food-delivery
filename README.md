<p align="center">
  <img src="assets/icon.png" width="96" alt="Ayanna Food icon" />
</p>

<h1 align="center">Ayanna Food</h1>

<p align="center">
  Food ordering and delivery app for a single kitchen — macaroni, fried chicken and milkshakes —
  with separate customer, admin and courier experiences and live courier tracking.
</p>

<p align="center">
  <a href="https://ayanna-fooddelivery.vercel.app/">Live web demo</a>
</p>

![Ayanna Food promo](promo.gif)

## What it does

**Customers**
- Browse the menu by category, search, and add items with notes
- Cart with distance-based delivery fee (base fee + per-km, capped)
- Save delivery addresses by picking a point on the map
- Pay cash on delivery or online through DOKU
- Follow the order status timeline and the courier's live location

**Admin**
- Incoming order dashboard: confirm, cook, mark ready and assign a courier
- Manage products, categories, prices and stock
- Store settings

**Courier**
- See orders that are ready for pickup and accept them
- Share location in real time while delivering, then mark as delivered

Order flow: `pending → confirmed → preparing → ready → delivering → delivered`

## Screenshots

| | |
|---|---|
| ![Welcome](assets/previews/preview-1.png) | ![Home](assets/previews/preview-2.png) |
| ![Menu](assets/previews/preview-3.png) | ![Mobile screens](assets/previews/preview-4.png) |
| ![Product detail](assets/previews/preview-5.png) | ![Orders](assets/previews/preview-6.png) |

Screenshots are from the web build running against sample seed data (demo customer, courier
and orders). Products in the seed have no photos yet, so cards show the letter placeholder.

[Watch the promo video](assets/promo.mp4)

## Tech stack

- **App:** Expo SDK 51, Expo Router, React Native 0.74, TypeScript
- **Styling:** NativeWind (Tailwind CSS for React Native)
- **State:** Zustand
- **Backend:** Supabase (Postgres, Auth, Realtime, Row Level Security, Edge Functions)
- **Maps:** Mapbox (native SDK on mobile, Mapbox GL on web)
- **Payments:** DOKU checkout + cash on delivery
- **Hosting:** Vercel (web export)

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source code

The source code lives in a private repository.

![Private repository](assets/source/private-repo.png)

## Author

Built by [Alvin Ahmad](https://github.com/qalvinahmad).
