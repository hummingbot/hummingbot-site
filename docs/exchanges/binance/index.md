!!! tip "Foundation Partner"
    Binance is an [exchange partner](../../about/sponsors.md) of Hummingbot Foundation, so when you use Hummingbot to run bots on Binance, a portion of your fees goes to support the Foundation and our mission to democratize algo trading with open source software. To enable this, create an account using our [Binance referral link](https://accounts.binance.com/register?ref=CBWO4LU6) and enter that account's API keys into Hummingbot and run bots! Thanks for your support! 🙏


## 🛠 Connector Info

- **Exchange Type**: Centralized Exchange (**CEX**)
- **Market Type**: Central Limit Order Book (**CLOB**)

| Component | Status | Connector Version | V2 Strategies | Notes | 
| --------- | ------ | ----------------- |  ------------ | ----- |
| [🔀 Spot Connector](#spot-connector) | ✅ | v2.1 | Yes | Supports `MARKET` order type
| [🔀 Perp Connector](#perp-connector) | ✅ | v2.1 | Yes | Supports testnet
| [🕯 Spot Candles Feed](#spot-candles-feed) | ✅ | 
| [🕯 Perp Candles Feed](#perp-candles-feed) | ✅ |
| [📓 Connector Guide](../../blog/posts/using-binance-with-hummingbot/index.md) | ✅ | 

## ℹ️ Exchange Info

- **Website**: <https://www.binance.com>
- **CoinMarketCap**: <https://coinmarketcap.com/exchanges/binance/>
- **CoinGecko**: <https://www.coingecko.com/en/exchanges/binance>
- **Fees**: <https://www.binance.com/en/fee/schedule>
- **Supported Countries**: <https://www.binance.com/en/support/faq/115003824812>
- **Binance referral link:** <https://accounts.binance.com/register?ref=CBWO4LU6>


## 🏷 Broker Code

Hummingbot identifies the orders it sends to Binance with the Hummingbot Foundation's broker code. The code is a prefix on each client order ID.

- **Cost to you:** none. Hummingbot adds no fee on Binance. Binance pays the Foundation a share of the trading fees you already pay, out of its own revenue.
- **Receiver:** Hummingbot Foundation.
- **Approval:** none needed. The code is attached automatically to spot and perpetual orders.

## 🔑 How to Connect

!!! tip
    See the [Binance Connector Guide](../../blog/posts/using-binance-with-hummingbot/index.md) for details on create API keys on Binance.

From inside the Hummingbot client, run `connect binance`:

```
>>> connect binance

Enter your binance API key >>>
Enter your binance secret key >>>
```

If connection is successful:

```
You are now connected to binance
```

## 🔀 Spot Connector
*Integration to spot markets API endpoints*

- **ID**: `binance`
- **Connection Type**: WebSocket
- **API Docs**: <https://binance-docs.github.io/apidocs/spot/en/>
- **[Github Folder](https://github.com/hummingbot/hummingbot/tree/master/hummingbot/connector/exchange/binance)** 

### Order Types

This connector supports the following `OrderType` constants:

- `LIMIT`
- `LIMIT_MAKER`
- `MARKET`

### Paper Trading

Access the [Paper Trade](../../client/global-configs/paper-trade.md) version of this connector by running `connect binance_paper_trade` instead of `connect binance`.

If this is not available by default, you can configure Hummingbot to add this paper trade exchange. See [Adding Exchanges](../../client/global-configs/paper-trade.md#adding-exchanges) for more information.

## 🔀 Perp Connector
*Integration to perpetual futures markets API endpoints*

- **ID**: `binance_perpetual`
- **Connection Type**: WebSocket
- **[Github Folder](https://github.com/hummingbot/hummingbot/tree/master/hummingbot/connector/derivative/binance_perpetual)** 

### Usage

From inside the Hummingbot client, run `connect binance_perpetual`:

```
>>> connect binance_perpetual

Enter your binance_perpetual API key >>>
Enter your binance_perpetual secret key >>>
```

If connection is successful:

```
You are now connected to binance_perpetual
```

### Order Types

This connector supports the following `OrderType` constants:

- `LIMIT`
- `LIMIT_MAKER`
- `MARKET`

### Position Modes

This connector supports the following position modes:

- One-way
- Hedge

### Paper Trading

This perp exchange offers a paper trading mode: <https://testnet.binancefuture.com>

Afer you create an account and create the API keys, you can enter them by using the `connect binance_perpetual_testnet` command within the Hummingbot client. Once connected, you should be able to use the testnet with the available perpetual strategies / scripts.

**v2.13.0 Update:** Added support for Binance's `TRADIFI_PERPETUAL` contract type, which covers commodity and equity perpetuals (e.g., gold, oil, stock index futures). These markets use the same `binance_perpetual` connector — simply use the appropriate trading pair symbol. (PR [#8010](https://github.com/hummingbot/hummingbot/pull/8010))

## 🕯 Spot Candles Feed
*OHLCV candles data collector from spot markets*

- **ID**: `binance`
- **Supported Intervals**: 1s | 1m | 3m | 5m | 15m | 30m | 1h | 2h | 4h | 6h | 8h | 12h | 1d | 3d | 1w | 1M
- **API Docs**: <https://binance-docs.github.io/apidocs/futures/en/>
- **[Github Folder](https://github.com/hummingbot/hummingbot/tree/master/hummingbot/data_feed/candles_feed/binance_spot_candles)** 

### Usage

In a Hummingbot script, import `CandlesFactory` to create the candles that you want:
```python
    from hummingbot.data_feed.candles_feed.candles_factory import CandlesFactory
    candles = CandlesFactory.get_candle(connector="binance",
                                        trading_pair="ETH-USDT",
                                        interval="1m", max_records=50)
```

See [candles_example.py](https://github.com/hummingbot/hummingbot/blob/master/scripts/candles_example.py) for more details.

## 🕯 Perp Candles Feed
*OHLCV candles data collector from perpetual futures markets*

- **ID**: `binance_perpetual`
- **Supported Intervals**: 1s | 1m | 3m | 5m | 15m | 30m | 1h | 2h | 4h | 6h | 8h | 12h | 1d | 3d | 1w | 1M
- **[Github Folder](https://github.com/hummingbot/hummingbot/tree/master/hummingbot/data_feed/candles_feed/binance_perpetual_candles)** 

### Usage

In a Hummingbot script, import `CandlesFactory` to create the candles that you want:
```python
    from hummingbot.data_feed.candles_feed.candles_factory import CandlesFactory
    candles = CandlesFactory.get_candle(connector="binance_perpetual",
                                        trading_pair=trading_pair,
                                        interval="3m", max_records=50)
```

See [candles_example.py](https://github.com/hummingbot/hummingbot/blob/master/scripts/candles_example.py) for more details.
