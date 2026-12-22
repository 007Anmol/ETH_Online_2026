# VeriChain | What if I want to sell my sneakers?

Say I bought a pair a year ago and now you want to buy them off me. I can send you a screenshot of the receipt, but you'd probably want to check a few things for yourself.

This is the part of VeriChain we built for the person on the other side of that conversation.

## The two wallet demo

You'll need two wallets funded with test HBAR and a product already minted to the first one. The [demo guide](frontend/CONSUMER_DEMO_GUIDE.md) walks through the setup and what you should see at each step.

From the repo root, install the frontend dependencies and start Next.js.

```sh
cd frontend
npm install
npm run dev
```

1. Connect the first wallet and open [My products](http://localhost:3000/consumer/products). Pick the pair you want to sell and list it.
2. Connect the second wallet and buy it on the [marketplace](http://localhost:3000/consumer/hedera-marketplace).
3. Check [Activity](http://localhost:3000/consumer/activity) and open the transaction on HashScan. The product should now show up in the buyer's wallet.
4. Switch back to the seller and withdraw the proceeds from My products.

If you're just giving the pair to a friend, you can transfer it directly and skip the listing altogether.

The transfers and sales use Hedera testnet. If something's wrong with the product, you can also [file a report](http://localhost:3000/consumer/hedera-grievances). We keep those in Supabase. The scan screen is a separate demo.

The [integration notes](frontend/CONSUMER_REAL_INTEGRATION_AUDIT.md) go into what we checked. If you came here from [consumer_frontend-hedera](https://github.com/007Anmol/ETH_Online_2026/tree/consumer_frontend-hedera), this is the branch with the wired-up wallet flows.
