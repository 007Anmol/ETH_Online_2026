# VeriChain | The first version of the resale flow

We'd spent quite a bit of time figuring out how a product gets to you. What happens when you decide to sell it to someone else?

This is where we put together the screens for that. You can go through your products, transfer one to a friend, put it up for sale or report an issue.

## Trying the screens

```sh
cd frontend
npm install
npm run dev
```

Start at [My products](http://localhost:3000/consumer/products), pick an item and try listing it. Then open the [marketplace](http://localhost:3000/consumer/marketplace) to see the buyer's side.

There's a slightly confusing bit with the branch names. This one has the [ownership NFT](contracts/src/VeriChainConsumerNFT.sol) and [marketplace contract](contracts/src/VeriChainMarketplace.sol), but the screens here also use [mock providers](frontend/lib/consumer/mock). Seeing a sale in the UI alone doesn't mean anything moved on Hedera.

For the demo where you actually connect two wallets, buy the product and withdraw the proceeds on testnet, head to [consumer_frontend](https://github.com/007Anmol/ETH_Online_2026/tree/consumer_frontend).

The [API notes](frontend/CONSUMER_API_PLAN.md) cover how we planned to connect the screens to the backend.
