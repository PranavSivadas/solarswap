# SolarSwap ☀️

**Give solar a second life.**

SolarSwap is a demo marketplace for buying and selling pre-owned solar equipment in India. It helps extend the useful life of solar panels, batteries, inverters, and accessories by making reuse easier.

## Features

- Browse a seeded marketplace of pre-owned solar equipment
- Search, filter, and sort listings
- Save favourite listings
- Add items to a shopping cart and complete a demo checkout
- Publish a new equipment listing
- Get budget-based, rule-driven product recommendations and starter bundles
- Responsive storefront UI

## Tech stack

- React
- Vite
- CSS utility classes bundled with the project

## Getting started

### Requirements

- Node.js 18 or newer (includes npm)

### Install dependencies

```bash
npm install
```

### Run locally

```bash
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

### Create a production build

```bash
npm run build
npm run preview
```

## Important demo notes

- Product listings are sample data.
- Checkout is a front-end demonstration. No real payment or order is processed.
- The “AI Solar Assistant” uses rule-based recommendations from listing prices and condition; it is not connected to an AI model or external service.
- No backend or user authentication is configured.

## Project structure

```text
solarswap/
├── public/
├── src/
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── .gitignore
├── index.html
├── package.json
└── README.md
```

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Open a pull request.

## License

Add a license before distributing or reusing this project publicly.
