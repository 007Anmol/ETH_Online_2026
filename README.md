# VeriChain | Who gets to link a tag?

Say two manufacturers use VeriChain. If I log in as one of them, I should only be able to link tags to my own products. And if someone sends the exact same tap twice, the second one shouldn't go through.

Those are the two things I'd try on this branch.

## Getting it running

From the repo root, use Node.js 20.9 or newer and run `npm run setup`. Fill in `frontend/.env.local` with your own Supabase, Hedera testnet, Privy and World ID settings, then run `npm run dev`. Keep operator keys server-side.

Start at [login](http://localhost:3000/login). Once you're in, create a batch from the [manufacturer dashboard](http://localhost:3000/manufacturer) and link a tag to one product.

Open the [simulator](http://localhost:3000/simulator). Try a fresh tap, then replay the same data. A second fresh tap is fine. Reusing the proof from the first one is what we're checking for.

If you're curious how we tell the difference, [verify-tap.ts](frontend/lib/nfc/verify-tap.ts) checks the tag's signature and asks the Hedera registry to mark the one-time value as used. The [authentication code](frontend/lib/auth) handles who signed in.

The earlier test results are on [`phase2completed`](https://github.com/007Anmol/ETH_Online_2026/tree/phase2completed). For the updated screens and full demo guide, see [`Manufacturing/Phase-4`](https://github.com/007Anmol/ETH_Online_2026/tree/Manufacturing/Phase-4).
