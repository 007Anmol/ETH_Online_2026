# VeriChain

Saachi, Snigdha, Varad, Harsheel and I built VeriChain at ETHOnline 2026.

Say you buy a pair of sneakers, scan the QR code on the box and it says they're authentic. What's stopping someone from printing that very same QR code and sticking it on another box?

That was pretty much where we started.

We gave each product its own identity on Hedera and linked it to an NFC tag. The idea was that if someone copied the data from a tap that had already gone through, we could tell when they tried using it again.

Then we got to the bit I personally found quite interesting. Say the same pair gets scanned in Mumbai and 10 minutes later in Delhi. Something's clearly off. Do you still release the payment?

We built an agent that checks things like how far apart the scans were and whether the shipment followed its route. If the risk is high enough, it can freeze the payment in escrow while someone looks into it.

And say a year later you decide to sell those sneakers. We wanted the next person to be able to check their history too. So we built a resale flow where the ownership record changes hands along with the sale.

## Where's the rest of it?

We worked on different branches during the hackathon. If you clone just `main`, you'll see the landing page and the supply chain work. The manufacturer and consumer demos live on their own branches.

| Branch | What you'll find |
| --- | --- |
| [`main`](https://github.com/007Anmol/ETH_Online_2026/tree/main) | Start here for the dashboard, shipments, verification and escrow. |
| [`supplychain`](https://github.com/007Anmol/ETH_Online_2026/tree/supplychain) | Follow a suspicious checkpoint through the agent and into the escrow contract. Same app code as main at the time of writing. |
| [`Manufacturing/Phase-1`](https://github.com/007Anmol/ETH_Online_2026/tree/Manufacturing/Phase-1) | Creating batches, registering products and binding tags. |
| [`phase2completed`](https://github.com/007Anmol/ETH_Online_2026/tree/phase2completed) | Testnet results from getting the registry working on Hedera. |
| [`Manufacturing/phase-3`](https://github.com/007Anmol/ETH_Online_2026/tree/Manufacturing/phase-3) | Manufacturer login, organisation access and tap verification. |
| [`Manufacturing/Phase-4`](https://github.com/007Anmol/ETH_Online_2026/tree/Manufacturing/Phase-4) | The manufacturer demo, including the tap simulator. Start here to try it. |
| [`consumer_frontend-hedera`](https://github.com/007Anmol/ETH_Online_2026/tree/consumer_frontend-hedera) | The earlier consumer screens, mock data and Solidity contracts. |
| [`consumer_frontend`](https://github.com/007Anmol/ETH_Online_2026/tree/consumer_frontend) | The wallet demo for transfers, resale and seller withdrawals on Hedera testnet, plus reports stored in Supabase. |
| [`landing-page`](https://github.com/007Anmol/ETH_Online_2026/tree/landing-page) | A quick way to see how we explained the idea. |
| [`Frontend`](https://github.com/007Anmol/ETH_Online_2026/tree/Frontend) | The same landing page, with a guide to the components. |

## Running it locally

```sh
cd frontend
npm install
npm run dev
```

Open [localhost:3000](http://localhost:3000). Head to [the dashboard](http://localhost:3000/dashboard) and pick a shipment.

For live transactions you'll need your own Supabase project, Hedera credentials and deployed contracts. The [architecture notes](docs/HLD.md) explain how the pieces talk to each other, including the x402 payment for verification. The [API notes](docs/API.md) cover the requests.
