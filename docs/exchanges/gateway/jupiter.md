# Jupiter and Other Solana Routers

## 🛠 Connector Info

- **Folder**: <https://github.com/hummingbot/gateway/tree/development/src/connectors/jupiter>
- **Default Configs**: <https://github.com/hummingbot/gateway/blob/development/src/templates/jupiter.yml>

| Component | Status | Notes | 
| --------- | ------ | ----- |
| Router Connector | ✅ | DEX Aggregator |

## ℹ️ Exchange Info

- **Website**: <https://jup.ag>
- **API Docs**: <https://station.jup.ag/docs/apis/swap-api>
- **Chain**: Solana
- **Networks**: `mainnet-beta`, `devnet`

## 🏷 Platform Fee

Swaps that Gateway routes through Jupiter and DFlow carry a platform fee of **1 bps (0.01%)**, taken inside the route. It is the swap equivalent of the builder code on [Hyperliquid](../hyperliquid.md#builder-code).

- **Cost to you:** 1 bps of the swap, taken in the input token, or in the output token when the fee wallet has no account for the input token. The amounts in a quote are already net of the fee. Neither router takes a share of it.
- **Receiver:** Botcamp, at the Solana wallet `FwsdFh8oDUgoaJ6A6nfjrmN53JgzpdwDwqfjCc93g9Rx`.
- **Approval:** none needed, and there is nothing to sign. The fee is part of the swap transaction.
- **When no fee is taken:** if the fee wallet has no token account for either token in the swap, the swap goes through with no fee. A swap is never refused because of the fee.
- **Titan:** swaps through Titan carry no platform fee.

## 🔑 How to Connect

Jupiter operates on Solana networks.

| Chain | Networks | 
| ----- | -------- |
| `solana` | `mainnet-beta`, `devnet` |

See [Gateway Connect](../../gateway/commands.md#gateway-connect) for instructions on connecting your wallet to Gateway.

## Configuration

Configure Jupiter settings in `/conf/connectors/jupiter.yml`.

Below are the Jupiter configuration parameters and their default values:
```yaml
# Default slippage percentage for swaps (as a decimal, e.g., 1 = 1%)
slippagePct: 1

# Priority level for swap transaction processing
# Options: medium, high, veryHigh
priorityLevel: 'veryHigh'

# Maximum priority fee in lamports (for dynamic priority fees)
# Used when priorityLevel is set and no explicit priorityFeeLamports is provided
maxLamports: 1000000

# Restrict routing to only go through 1 market
# Default: false (allows multi-hop routes for better prices)
onlyDirectRoutes: false

# Restrict routing through highly liquid intermediate tokens only
# Default: true (for better price and stability)
restrictIntermediateTokens: true

# Jupiter API key (optional)
# For free tier, leave empty (uses https://lite-api.jup.ag)
# For paid plans, generate key at https://portal.jup.ag (uses https://api.jup.ag)
apiKey: ''
```

Starting with v2.18.0, a rejected `apiKey` (a `401` from Jupiter) is reported as an API key error. It was previously reported as "no route found".

## Other Solana Routers

Starting with Gateway v2.16.0, three additional Solana router connectors implement the same Router schema as Jupiter:

| Router | Connector Name | Folder |
| ------ | -------------- | ------ |
| **Titan** | `titan` | <https://github.com/hummingbot/gateway/tree/development/src/connectors/titan> |
| **DFlow** | `dflow` | <https://github.com/hummingbot/gateway/tree/development/src/connectors/dflow> |
| **OKX DEX** | `okx` | <https://github.com/hummingbot/gateway/tree/development/src/connectors/okx> |

Each router has its own configuration file in `/conf/connectors/` (e.g. `titan.yml`, `dflow.yml`, `okx.yml`).

### How to Change Routers

The `swapProvider` setting in the Solana network configuration determines which router Gateway uses for the unified `/trading/router` endpoints when a request names no `connector`. The default is `jupiter/router`.

To change it, edit `swapProvider` in `/conf/chains/solana/mainnet-beta.yml` and restart Gateway:

```yaml
# Options: jupiter/router, titan/router, dflow/router, okx/router
swapProvider: titan/router
```

Or run the [`gateway config`](../../gateway/commands.md#gateway-config) command in the interactive Hummingbot client, which takes effect without a restart:

```
gateway config solana-mainnet-beta update swapProvider titan/router
```

## Router Endpoints
*Jupiter DEX aggregator for optimal swap routing across Solana*

Since [v2.17.0](../../release-notes/2.17.0.md#unified-trading-route-surface), Gateway serves every connector through the unified `/trading` routes. Pass `connector=jupiter` and `chainNetwork` (for example `solana-mainnet-beta`) with each request.

- `/trading/router/quote-swap`
- `/trading/router/execute-quote`
- `/trading/router/execute-swap`

For more info, run Gateway in development mode and go to <http://localhost:15888> in your browser to see detailed documentation for each endpoint.