# VeriChain | Building the landing page

If you're looking for the frontend and wondering where all the dashboards went, fair enough. This branch is just the page we used to introduce VeriChain.

## Running it locally

```sh
cd frontend
npm install
npm run dev
```

Open [localhost:3000](http://localhost:3000). Try the theme toggle and click through to the product identity section.

## Where I'd start in the code

[page.tsx](frontend/app/page.tsx) puts the whole page together. If you're here for the visual at the top, open [ThreeHero.tsx](frontend/components/landing/ThreeHero.tsx). If you're wondering where we explain what happens when a product changes hands, that's in [Lifecycle.tsx](frontend/components/landing/Lifecycle.tsx).

[`landing-page`](https://github.com/007Anmol/ETH_Online_2026/tree/landing-page) has the same code. For the dashboards, head to [`main`](https://github.com/007Anmol/ETH_Online_2026/tree/main), [`Manufacturing/Phase-4`](https://github.com/007Anmol/ETH_Online_2026/tree/Manufacturing/Phase-4) or [`consumer_frontend`](https://github.com/007Anmol/ETH_Online_2026/tree/consumer_frontend) depending on whose side of the transaction you want to see.
