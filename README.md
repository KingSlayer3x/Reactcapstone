# Little Lemon — Table Reservation App

[![React](https://img.shields.io/badge/React-19-61dafb?logo=react&logoColor=black)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-7-646cff?logo=vite&logoColor=white)](https://vite.dev)
[![React Router](https://img.shields.io/badge/React_Router-7-ca4245?logo=reactrouter&logoColor=white)](https://reactrouter.com)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Vitest](https://img.shields.io/badge/Vitest-4-6da55f?logo=vitest&logoColor=white)](https://vitest.dev)

🌐 **Live Demo:** [kingslayer3x.github.io/Reactcapstone](https://kingslayer3x.github.io/Reactcapstone/)

![Little Lemon home page](docs/preview.jpg)

A React and Vite capstone project for the **Little Lemon** restaurant. The app presents the restaurant landing page, weekly menu specials, customer testimonials and about content, plus a complete table-booking flow where guests choose a date, time, party size and occasion.

## Features

- Responsive Little Lemon landing page with hero, specials, testimonials, about and footer sections
- Client-side routing with React Router
- Booking form built with React Hook Form — date, time, guest count and occasion
- Date-based available time slots powered by a `useReducer` state flow
- Submit flow that navigates to a confirmed booking page
- Local mock API for booking availability and submission (no backend required)
- Unit tests with Vitest and React Testing Library

## Routes

| Route               | Page                                                        |
| ------------------- | ----------------------------------------------------------- |
| `/`                 | Home — hero, weekly specials, testimonials, about, footer   |
| `/BookingPage`      | Table reservation form                                      |
| `/ConfirmedBooking` | Booking confirmation                                        |

## Tech Stack

| Layer      | Technology                                |
| ---------- | ----------------------------------------- |
| UI         | React 19                                  |
| Build tool | Vite 7                                    |
| Routing    | React Router 7 (`BrowserRouter`)          |
| Styling    | Tailwind CSS 4 (via `@tailwindcss/vite`)  |
| Forms      | React Hook Form                           |
| Icons      | Lucide React, React Icons                 |
| Testing    | Vitest 4, React Testing Library, jsdom    |

## Local Mock API

The capstone brief expects API-style functions for fetching available booking times and submitting a reservation. Because there is no real backend connected to this project, the API is mocked locally in [public/api.js](public/api.js):

- `fetchAPI(date)` — returns a seeded, deterministic list of available times for the selected date
- `submitAPI(formData)` — returns `true` to simulate a successful booking submission

The mock is loaded in [index.html](index.html) before the React app starts:

```html
<script src="./api.js"></script>
```

The React code then reads `window.fetchAPI` from [src/components/timeReducer.js](src/components/timeReducer.js) and `window.submitAPI` from [src/components/BookingPage.tsx](src/components/BookingPage.tsx). This keeps the app fully functional without requiring a server, database or external API account.

## Getting Started

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

Run tests:

```bash
npm test
```

## Deployment

The app is deployed to GitHub Pages through a GitHub Actions workflow ([.github/workflows/deploy.yml](.github/workflows/deploy.yml)) that installs dependencies with `npm ci`, builds the Vite app, copies `dist/index.html` to `dist/404.html` as an SPA fallback for client-side routes, and publishes the artifact with `actions/deploy-pages`.

Because the site is served from a project subpath, `vite.config.js` sets `base: '/Reactcapstone/'` and `src/main.jsx` passes the matching basename to `BrowserRouter`.

## Project Structure

```text
public/
  api.js                 Local mock API for booking data
  *.jpg, *.svg, *.png    Compressed restaurant photos, icons and logo

src/
  App.jsx                Routes and booking state
  main.jsx               React entry point (Router basename)
  style.css              Global styles and Tailwind import
  components/            Page sections, booking form and time reducer
  utils/                 Static data for cards, reviews and nav links
  tests/                 Vitest setup

docs/
  preview.jpg            README preview screenshot
```

## Notes

- The project is front-end only; booking data is mocked locally instead of being fetched from a live backend.
- `fetchAPI` uses a seeded random function so each date always returns the same predictable time slots.
- Images in `public/` were resized and compressed to keep the bundle and repository light.

## License

MIT © Ali Alomar — see [LICENSE](LICENSE).
