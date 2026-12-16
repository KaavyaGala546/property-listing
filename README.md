<div align="center">

# Plush Abodes

**A full-stack real-estate listings platform**

Search and filter listings, switch between a grid and an interactive map, save properties to an account, and receive recommendations based on what you saved.

![Next.js](https://img.shields.io/badge/Next.js_15-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![Tailwind](https://img.shields.io/badge/Tailwind_4-06B6D4?logo=tailwindcss&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?logo=leaflet&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?logo=jest&logoColor=white)
[![CI](https://github.com/KaavyaGala546/property-listing/actions/workflows/main.yml/badge.svg)](https://github.com/KaavyaGala546/property-listing/actions/workflows/main.yml)

**[Live demo](https://property-listing-amber.vercel.app)** · <sub>the API runs on a free Render instance, so the first load can take about 30 seconds</sub>

<img src="docs/home.gif" alt="Scrolling through the Plush Abodes landing page" width="860">

</div>

---

## Contents

- [Features](#features)
- [Architecture](#architecture)
- [Recommendation logic](#recommendation-logic)
- [API](#api)
- [Screenshots](#screenshots)
- [Getting started](#getting-started)
- [Testing and quality](#testing-and-quality)
- [Project structure](#project-structure)
- [Credits](#credits)

## Features

| Feature | Details |
|---|---|
| **Search and filters** | Keyword, location, listing type (sale, rent, investment), bedrooms and price range. Filters live in the URL, so any result set can be shared. |
| **Grid and map views** | A paginated card grid, or a Leaflet map with one marker per listing that fits its bounds to the current results. |
| **Property pages** | Image gallery, key facts, description and feature tags. |
| **Accounts** | Sign-up and login with bcrypt-hashed passwords and JWT sessions. |
| **Saved properties** | A per-user shortlist stored in MongoDB. |
| **Recommendations** | Suggestions derived from the shortlist (see below). |
| **Mock mode** | `DB_MOCK_MODE=true` runs the whole application without MongoDB, using bundled sample data. |

## Architecture

```mermaid
flowchart LR
    subgraph Client["Client: Next.js 15 App Router (Vercel)"]
        PAGES["Pages<br/>landing, properties, property detail,<br/>auth, profile"]
        COMP["Components<br/>search, filters, cards,<br/>map (react-leaflet), recommendations"]
        SVC["services/api.js<br/>fetch wrapper"]
        PAGES --> COMP --> SVC
    end

    subgraph Server["API: Express (Render)"]
        MW["auth middleware<br/>JWT verification"]
        ROUTES["routes"]
        CTRL["controllers<br/>properties, auth, cart,<br/>recommendations"]
        MODELS["Mongoose models<br/>User, Property, Cart"]
        ROUTES --> MW --> CTRL --> MODELS
    end

    DB[("MongoDB")]
    TILES["OpenStreetMap tiles"]

    SVC -- "REST + Bearer token" --> ROUTES
    MODELS --> DB
    COMP -. map tiles .-> TILES
```

## Recommendation logic

Recommendations are content-based and explainable: they come from the attributes of properties the user has already saved.

```mermaid
flowchart TD
    A["GET /api/recommendations"] --> B{"Signed in with<br/>saved properties?"}
    B -- yes --> C["Collect the types and locations<br/>of saved properties"]
    C --> D["Find unsaved listings that share<br/>a type or a location (max 6)"]
    B -- no --> E
    D --> E{"Fewer than 3 results?"}
    E -- yes --> F["Top up with the newest listings"]
    E -- no --> G["Return results"]
    F --> G
```

## API

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/properties` | | List with filters and pagination |
| `GET` | `/api/properties/:id` | | Single property |
| `POST` | `/api/auth/signup` | | Create an account |
| `POST` | `/api/auth/login` | | Obtain a JWT |
| `GET` | `/api/auth/me` | JWT | Current user |
| `GET` | `/api/cart` | JWT | Saved properties |
| `POST` | `/api/cart` | JWT | Save a property |
| `DELETE` | `/api/cart/:propertyId` | JWT | Remove a saved property |
| `GET` | `/api/recommendations` | JWT | Personalised suggestions |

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

## Getting started

**Requirements:** Node 20 or later. MongoDB is optional thanks to mock mode.

```bash
git clone https://github.com/KaavyaGala546/property-listing.git
cd property-listing
npm run install:all

# API: point MONGO_URI at MongoDB, or set DB_MOCK_MODE=true
cp server/.env.example server/.env
npm run dev:server      # http://localhost:5005

# Web, in a second terminal
npm run dev:client      # http://localhost:3000
```

To seed MongoDB with generated listings, run `npm run seed`.

## Testing and quality

| Check | Tooling |
|---|---|
| API tests | Jest and Supertest against an in-memory MongoDB: sign-up, login, rejected password, list and fetch properties. Run with `npm run test:server`. |
| Static analysis | ESLint and Prettier across the monorepo |
| Continuous integration | GitHub Actions on Node 20 and 22: install, lint, test |

## Project structure

```
client/
  app/              App Router pages: landing, properties, properties/[id], auth, profile
  components/       search, filters, property cards, map, recommendations
  services/api.js   API client
server/
  routes/           Express routers
  controllers/      request handling and business logic
  models/           Mongoose schemas: User, Property, Cart
  middleware/       JWT authentication
  scripts/          seed and listing generator
  tests/            Jest + Supertest
```

## Credits

The original application was started by [@underxcore](https://github.com/underxcore). [Kaavya Gala](https://github.com/KaavyaGala546) added pagination, the controller and service restructure, saved-property recommendations, the map view, the test suite, CI and tooling.

## License

MIT. See [LICENSE](LICENSE).
