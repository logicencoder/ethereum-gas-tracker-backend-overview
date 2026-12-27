# Ethereum Gas Tracker Backend

![Ethereum Gas Tracker page fed by this backend: three fee tiers with ETH and USD cost, network context and fee history](assets/ethereum-gas-tracker-backend-live-fees.png)

Live: [logicencoder.com/ethereum-gas-tracker](https://logicencoder.com/ethereum-gas-tracker/)

Other gas trackers did not have everything I wanted, so I built my own. It was also my test bed for server-side rendering and search-engine optimisation.

This is the service behind the page. It reads the fees from the Ethereum network about once per block and gives out three fee levels in gwei with the cost in ETH and dollars. It remembers up to 30 days, works out what 18 common kinds of transaction would cost, and lets you set a gwei level at which you want to be told. So you know whether to go now or wait.

## Tech stack

| Layer | Technologies |
|---|---|
| Service | Python, FastAPI, WebSocket, Web3.py |
| Data | Ethereum network, price of ether |
| History | SQLite |
| Publishing | JSON API and a live WebSocket feed |

## Fee tiers

There are three levels, Base Route, Standard Way and Faster Inclusion. Each is in gwei, and next to it you see what a plain transfer would cost you in ETH and in dollars at the latest ETH price. They change about every 12 seconds, as often as a new block comes, and arrive in the open page by themselves over a WebSocket.

And because most people only want to know whether to send it now, there is a hint for that too: it compares the current Standard Way fee with the recent average and with where the fees are going.

## Network context

A fee alone does not tell you why it is high. So the page also shows how full the blocks are, a pressure index, and a spike score that notices a short surge. All of it is put together into low, normal or high, with an explanation in plain words. The Gas Intelligence Hub has it in one panel with the recent averages. These numbers describe what the network is doing now; they do not promise how fast your transaction will get in.

## History and statistics

The backend remembers up to 720 hours, which is 30 days, and you can ask for any part of it. The history of the ETH price is kept next to the fees. The statistics and a heatmap by hour and day come from the same data. The heatmap is the quickest way to see which hours of the week used to be cheap, and it turns the average fee into ETH and dollars for a transfer of 21,000 gas. The charts draw several levels together.

![Send recommendation, best and worst time of the day and hourly fee averages, calculated from the history of this backend](assets/ethereum-gas-tracker-backend-hourly-averages.png)

## Transaction cost estimates

Gwei means little to most people. What will my swap cost? That is why the live fee is turned into a price for 18 kinds of transaction:

- ETH and token transfers, token approvals and multi-send
- DEX swaps, bridging, adding and removing liquidity
- borrowing, lending, staking, unstaking, reward claims and compounding
- NFT sales and mints, governance votes and contract deployment

Each has one typical amount of gas and is priced at all three levels, so you see how much more you pay in ETH and dollars for being faster. The amounts are fixed typical values, not a simulation of your own transaction.

![Cost estimates for common transactions and fee statistics for a chosen window](assets/ethereum-gas-tracker-backend-costs.png)

## Alerts

You do not have to keep looking. Set a level in gwei, over or under, and every new reading is compared with it. When it is reached, a message appears in the page, and a browser notification too if you allowed it. You can see your alerts in a list and delete them one by one. They belong to your browser session and work while the page is open.

## Public pages

The pages themselves are made by a WordPress plugin: the tracker, and the information pages about today's gas fees, the best time to send, swap fees, the mempool, the state of the network, price history and more. They all take the same live numbers, so somebody who comes from a search sees what is true now.

---

Private code: [ethereum-gas-tracker-backend](https://github.com/logicencoder/ethereum-gas-tracker-backend)

[WordPress gas dashboard](https://github.com/logicencoder/ethereum-gas-tracker-plugin-overview)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
