
### `export keys`

Displays API keys, secret keys and wallet details in the command output pane.

```
>>>  export keys

Enter your password >>> *****

Warning: Never disclose API keys or private keys. Anyone with your keys can steal any assets held in your account.

API keys:
binance_api_key:
binance_api_secret:

# Additional decrypted values (wallets, other secrets) appear here depending on your setup.

```

### `export trades`

Exports all trades in the current session to a .csv file.

```
>>>  export trades

Enter a new csv file name >>> trade_list
Successfully exported trades to logs/trade_list.csv

```

The CSV includes the exchange trade ID (`Id`), side, price, and amount for each exported fill. It does not include per-fill fees or the client order ID. The `Timestamp` column uses the Hummingbot process's local time and shows whole seconds without a timezone offset.

The client stores fill prices and amounts with up to six decimal places. Values with more precision are truncated before they reach the CSV. If you need exact prices or amounts, fees, full execution timestamps, or history beyond this session, keep the exchange's execution records and reconcile them with the CSV.
