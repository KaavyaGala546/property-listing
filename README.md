<div align="center">

# Plush Abodes: Property Listing Platform

**A full-stack real-estate app.** Search and filter listings, switch between a grid and an interactive map, save favourites, and get recommendations based on what you saved.

![Next.js](https://img.shields.io/badge/Next.js_15-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![Tailwind](https://img.shields.io/badge/Tailwind_4-06B6D4?logo=tailwindcss&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?logo=leaflet&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?logo=jest&logoColor=white)
[![CI](https://github.com/KaavyaGala546/property-listing/actions/workflows/main.yml/badge.svg)](https://github.com/KaavyaGala546/property-listing/actions/workflows/main.yml)

**[Live demo](https://property-listing-amber.vercel.app)** · <sub>the API runs on a free Render instance, so the first load can take ~30 s</sub>

<img src="docs/home.gif" alt="Scrolling through the Plush Abodes landing page" width="860">

</div>

---

## Features

- **Search and filters:** keyword, location, type (sale / rent / investment), bedrooms and price range, all synced to the URL so results can be shared.
- **Grid or map:** a paginated card grid, or a Leaflet map with a marker per listing that fits its bounds to the results.
- **Property pages** with a gallery, key facts, description and features.
- **Accounts:** sign up and log in with bcrypt-hashed passwords and JWT sessions.
- **Saved properties** per user.
- **Recommendations** from your saved listings: other properties of the same type or in the same locations, topped up with other listings when there are few matches.
- **Mock mode:** `DB_MOCK_MODE=true` runs the whole app without MongoDB, using bundled sample data.

## Screenshots

<table>
<tr>
<td width="50%"><img src="docs/grid.jpg" alt="Listings grid with search and filters"><br><sub><b>Listings</b>: search, filters and a paginated grid</sub></td>
<td width="50%"><img src="docs/map.jpg" alt="Listings on a map"><br><sub><b>Map view</b>: every result as a marker</sub></td>
</tr>
<tr>
<td colspan="2"><img src="docs/detail.jpg" alt="Property detail page"><br><sub><b>Property page</b>: gallery, facts and features</sub></td>
</tr>
</table>

<sub>Listings shown are generated sample data.</sub>

## Architecture

```
client/  Next.js 15 (App Router) + Tailwind
  app/            landing, /properties, /properties/[id], /auth, /profile
  components/     search, filters, property cards, map (react-leaflet), recommendations
  services/api.js fetch wrapper for the API
        │  REST (JWT in Authorization header)
        ▼
server/  Express + Mongoose
  routes/ → controllers/ → models/ (User, Property, Cart)
  GET  /api/properties           list, filter, paginate
  GET  /api/properties/:id
  POST /api/auth/signup | /login, GET /api/auth/me
  GET|POST|DELETE /api/cart       saved properties
  GET  /api/recommendations       based on saved properties
```

## Run it locally

```bash
git clone https://github.com/KaavyaGala546/property-listing.git
cd property-listing
npm run install:all

# API: copy the env file, then either point MONGO_URI at MongoDB or set DB_MOCK_MODE=true
cp server/.env.example server/.env
npm run dev:server      # http://localhost:5005

# Web (second terminal)
npm run dev:client      # http://localhost:3000
```

To seed MongoDB with generated listings, run `npm run seed`.

## Tests and quality

- **API tests** (Jest + Supertest against an in-memory MongoDB): sign-up, login, wrong password, list and fetch properties. Run with `npm run test:server`.
- **ESLint + Prettier** across the monorepo, and **GitHub Actions CI** on Node 20 and 22.

## Credits

The original app was started by [@underxcore](https://github.com/underxcore). [Kaavya Gala](https://github.com/KaavyaGala546) added pagination, the controller/service restructure, saved-property recommendations, the map view, the test suite, CI and the tooling.

## License

MIT, see [LICENSE](LICENSE).
