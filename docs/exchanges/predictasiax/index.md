## 🛠 Connector Info

- **Exchange Type**: Centralized Exchange (**CEX**)
- **Market Type**: Central Limit Order Book (**CLOB**), binary prediction markets

| Component | Status | Notes |
| --------- | ------ | ----- |
| [🔀 Spot Connector](#spot-connector) | ✅ | Each outcome of a YES/NO market is a spot pair against USDT |
| 🔀 Perp Connector | Not available |
| 🕯 Spot Candles Feed | Not available |
| 🕯 Perp Candles Feed | Not available |

## ℹ️ Exchange Info

- **Website**: <https://predictasiax.com>
- **API Docs**: <https://docs.predictasiax.com>
- **Fees**: <https://docs.predictasiax.com/fee-architecture>
- **Market makers**: <https://docs.predictasiax.com/market-makers>

PredictAsiaX lists binary YES/NO event markets settled in USDT. Prices are probabilities, from 0.001 to 0.999.

## 🔑 How to Connect

### Generate API Keys

The connector needs one live API key (`sk_live_...`).

1. Apply with the form at <https://docs.predictasiax.com/request-access>, or send `POST https://api.predictasiax.com/v1/apply`. Every field is optional.
2. The response contains the live API key. It is shown once, so save it.
3. Deposit USDT to the account before trading. Orders placed with the key use the account's USDT balance on PredictAsiaX.

See [Builders](https://docs.predictasiax.com/builders) for the application flow.

### Connecting to Hummingbot

From inside the Hummingbot client, run `connect predictasiax`:

```
>>> connect predictasiax

Enter your PredictAsiaX API key (sk_live_...) >>>
```

If connection is successful:

```
You are now connected to predictasiax.
```

## 🔀 Spot Connector

*Integration to spot markets API endpoints*

- **ID**: `predictasiax`
- **Connection Type**: REST / WebSocket
- **Trading Pair Format**: `<MARKET>_YES-USDT` and `<MARKET>_NO-USDT`, where `<MARKET>` is the market id in upper case, with every character other than a letter or digit replaced by `_`. Market `btc-200000-hit-2026` gives `BTC_200000_HIT_2026_YES-USDT` and `BTC_200000_HIT_2026_NO-USDT`.
- **Folder**: <https://github.com/hummingbot/hummingbot/tree/master/hummingbot/connector/exchange/predictasiax>

Buying the base asset buys shares of that outcome; selling sells shares you hold.

### Order Types

This connector supports the following `OrderType` constants:

- `LIMIT`
- `LIMIT_MAKER` — sent as a post-only order
- `MARKET` — sent as an immediate-or-cancel limit order priced from the local order book

Limit and post-only prices must sit on the tick grid: 0.01 steps from 0.04 to 0.96, and 0.001 steps below 0.04 and above 0.96. The order value (size × price) must be between 1 and 100,000 USDT; a sell of a whole position is accepted below 1 USDT.

### Order Book and Trades

- The order book comes from the public WebSocket channel `book:<market>`: a snapshot, then sequenced updates. A gap in the sequence requests a fresh snapshot.
- The YES book of a market includes the liquidity of the NO side at 1 − price, and the NO pair is its exact complement, so both pairs show the same depth.
- Public trades come from the same channel. A trade on the YES pair appears on the NO pair at 1 − price, in the opposite direction.

### Fees

- Resting (maker) orders pay no fee.
- Takers pay a fee that depends on the price, read from `GET /v1/fees/estimate`. Until it is read, estimates use the ceiling of 0.25% of notional.

### Rate Limits

Orders and cancels are sent over a signed-in WebSocket when the API key can use it, at the per-second limits the exchange reports at sign-in. Otherwise they are sent over REST, which allows 30 orders and 60 cancels per minute per key at the lowest volume tier. See [Rate limits](https://docs.predictasiax.com/rate-limits).
