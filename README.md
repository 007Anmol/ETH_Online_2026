# VeriChain | Giving each product an identity

Say a manufacturer makes 500 pairs of the exact same shoe. Knowing which batch they came from is useful, but how do you tell one pair from the other?

This is where we worked on that. The manufacturer creates a batch, each item gets its own record and an NFC tag gets linked to that particular item.

We ended up doing quite a bit of the Hedera work on this branch too. If you're looking for the code behind the [`phase2completed`](https://github.com/007Anmol/ETH_Online_2026/tree/phase2completed) results, you're in the right place.

## Trying it out

From `frontend`, copy `.env.example` to `.env.local` and fill in your own Supabase and Hedera testnet settings. Keep the operator key server-side.

```sh
cd frontend
npm install
npm run dev
```

Open [Batches](http://localhost:3000/manufacturer/batches), create a batch and pick one item from [Products](http://localhost:3000/manufacturer/products). Link a tag under [NFC](http://localhost:3000/manufacturer/nfc) and try it in the [simulator](http://localhost:3000/simulator).

The [manufacturing code](frontend/lib/manufacturing) handles the batch, the [NFC code](frontend/lib/nfc) handles the tag and the [registry](contracts/src/VeriChainRegistry.sol) keeps track of the link on Hedera.

For the later version with manufacturer login, see [`Manufacturing/phase-3`](https://github.com/007Anmol/ETH_Online_2026/tree/Manufacturing/phase-3).
