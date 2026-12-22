# VeriChain | Try tapping the same tag twice

You can actually try this part without having an NFC tag lying around. We built a simulator for it.

The interesting bit is the difference between tapping the same product twice and sending a copy of the first tap. Both fresh taps should work. The copy should get rejected.

## The demo I'd show you

From the repo root, use Node.js 20.9 or newer and run `npm run setup`. Fill in `frontend/.env.local` with your own Supabase, Hedera testnet, Privy and World ID settings, then run `npm run dev`. Keep operator keys server-side.

The [local runbook](RUNBOOK.md) walks through Docker, the graph indexer and the test accounts. Use your own checkout folder wherever you see a local Windows path.

1. [Log in](http://localhost:3000/login) as a manufacturer and [create a batch](http://localhost:3000/manufacturer/batches/create).
2. Pick one product and [bind a tag](http://localhost:3000/manufacturer/nfc) to it.
3. Open the [simulator](http://localhost:3000/simulator), send a tap and check the transaction on HashScan.
4. Replay that tap. Then generate a fresh one and compare the results.
5. Revoke the tag and try one last fresh tap. Even that one should fail now.

We also reworked the manufacturer dashboard, login and tap animation here. If you're more interested in what happens after the product leaves the manufacturer, go to [`supplychain`](https://github.com/007Anmol/ETH_Online_2026/tree/supplychain).
