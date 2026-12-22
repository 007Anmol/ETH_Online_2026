# VeriChain | What happens between two scans?

Say a shipment gets scanned in Mumbai and 10 minutes later in Delhi. I'd probably double check the scans before paying anyone.

This is the part of VeriChain where we tried getting the app to do that too.

## Follow one shipment

## Running it locally

```sh
cd frontend
npm install
npm run dev
```

Open [localhost:3000](http://localhost:3000). Go to [Shipments](http://localhost:3000/shipments), open a shipment and look at its checkpoints. Then check [Escrow](http://localhost:3000/escrow) to see what's happening with the money.

One detail I like here is that the [shared scoring function](packages/shared/risk.ts) gives that impossible trip 50 points. It takes 61 to flag a freeze. If Delhi wasn't even on the route, that's another 30 and now we're at 80.

The [agent](services/agent/src/agent.ts) handles the decision to record an anomaly and freeze the funds. The [escrow contract](contracts/src/VeriChainEscrow.sol) is where you can see who can resolve it and when the payment can go through.

## Trying the logic locally

From the repo root you can run the agent tests separately from the dashboard.

```sh
cd services/agent
npm install
npm test
```

Live writes need Supabase and a configured Hedera operator and contracts. See the [data flow](docs/HLD.md) for the setup behind the screens.

This branch and [`main`](https://github.com/007Anmol/ETH_Online_2026/tree/main) had the same app code when I wrote this. Head there for the list of branches.
