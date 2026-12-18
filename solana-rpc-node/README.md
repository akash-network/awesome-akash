# Solana RPC Node

[![Deploy on Akash](https://raw.githubusercontent.com/akash-network/console/refs/heads/main/apps/deploy-web/public/images/deploy-with-akash-btn.svg)](https://console.akash.network/new-deployment?step=edit-deployment&templateId=akash-network-awesome-akash-solana-rpc-node)

Run your own Solana RPC node on Akash Network. The template runs [Agave](https://github.com/anza-xyz/agave), the main Solana validator client, as a **non-voting RPC node**: it follows the chain and serves the standard Solana JSON-RPC and WebSocket APIs, without voting or needing any SOL.

| File | Cluster | Resources |
|---|---|---|
| `deploy.yaml` | mainnet-beta | 32 vCPU, 256 GiB RAM, 2 TiB NVMe |
| `deploy-testnet.yaml` | testnet | 16 vCPU, 64 GiB RAM, 300 GiB NVMe |

Anza no longer publishes a prebuilt `agave-validator` binary, so on first start the container builds the release in `AGAVE_VERSION` from the official source and keeps it on the persistent volume. Restarts reuse it.

## Quick start

1. **Deploy** `deploy.yaml` or `deploy-testnet.yaml` and accept a bid.
2. **Wait for startup.** On first start the node builds Agave (about 7 minutes), downloads a snapshot and loads it. On testnet the whole startup takes about 30 minutes; mainnet takes longer. The RPC URL returns errors until the snapshot is loaded.
3. **Set the TVU address** (required, see below). Without it the node stays at its snapshot slot.
4. **Wait for it to catch up**, then check its health from the **Shell** tab:

   ```sh
   curl -s localhost:8899 -H content-type:application/json -d '{"jsonrpc":"2.0","id":1,"method":"getHealth"}'
   ```

   `{"result":"ok"}` means the node is in sync.

## Setting the TVU address

The node receives new blocks on port 8002/udp. Akash forwards that port to a random public port, so you need to tell the node which address to announce.

1. In Console, open the lease's **URIs / Forwarded ports** and find the port forwarded to **8002/udp**, e.g. `provider.example.com:31037`.
2. Apply it from the **Shell** tab. It takes effect without a restart:

   ```sh
   agave-validator -l /data/ledger set-public-address --tvu provider.example.com:31037
   ```

3. Save the same value in the `PUBLIC_TVU_ADDRESS` env variable so it's applied after restarts. Updating the deployment restarts the node.

To watch progress, run `agave-validator -l /data/ledger monitor`. **Processed Slot** should start rising. Press Ctrl+C to exit.

## Using the RPC

- **HTTP JSON-RPC**: the lease's HTTPS hostname, e.g. `https://xxxx.ingress.provider.example.com`
- **WebSocket**: `ws://provider.example.com:<port forwarded to 8900>`

```sh
curl https://xxxx.ingress.provider.example.com -H content-type:application/json -d '{"jsonrpc":"2.0","id":1,"method":"getSlot"}'
```

Transaction history is off, so `getSignaturesForAddress` and lookups of old transactions don't work. To enable them, add `--enable-rpc-transaction-history` to `EXTRA_ARGS` and add more storage.

> The RPC endpoint is public and has no authentication. For anything beyond personal use, put it behind a proxy with authentication or rate limiting.

## Configuration

| Variable | Default | What it does |
|---|---|---|
| `SOLANA_CLUSTER` | `mainnet-beta` / `testnet` | `mainnet-beta`, `testnet` or `devnet` |
| `AGAVE_VERSION` | `v4.5.0` | [Agave release](https://github.com/anza-xyz/agave/releases) to build. Changing it rebuilds on the next start. |
| `BUILD_JOBS` | `16` / `8` | Parallel compile jobs for the build |
| `ACCOUNTS_INDEX_LIMIT` | `100GB` / `25GB` | RAM for the accounts index; the rest stays on disk. `25GB` to `800GB`, or `unlimited`. |
| `LIMIT_BLOCKSTORE_SIZE` | `100000000` | Shreds kept in the ledger before old ones are pruned (minimum `100000000`) |
| `MIN_SNAPSHOT_DOWNLOAD_SPEED` | `10485760` | Bytes/s. Slower snapshot sources are skipped. |
| `PUBLIC_TVU_ADDRESS` | empty | `host:port` forwarded to 8002/udp |
| `EXTRA_ARGS` | empty | Any other `agave-validator` flags |

## Troubleshooting

| Symptom | Fix |
|---|---|
| `ERROR: this provider caps open files at 65535; Agave needs 1000000.` | Agave needs a higher open-files limit than this provider allows. Close the deployment and choose a different provider. |
| Logs repeat `Standstill <slot>` and Processed Slot doesn't move | Set the TVU address. If you already did, check that you used the port forwarded to 8002/udp, not the one for 8900. |
| RPC URL returns errors or 503 | The node is still building or loading the snapshot. Check the logs. |
| `getHealth` returns `Node is unhealthy` | The node is still catching up. Compare your `getSlot` with `https://api.testnet.solana.com` or `https://api.mainnet-beta.solana.com`. |
| Container restarts while loading the snapshot | Out of memory. Raise `memory: size` or lower `ACCOUNTS_INDEX_LIMIT`. |

## Links

- [Agave docs](https://docs.anza.xyz/)
- [Agave RPC node setup](https://docs.anza.xyz/operations/setup-an-rpc-node)
- [Validator requirements](https://docs.anza.xyz/operations/requirements)
- [Solana JSON-RPC API](https://solana.com/docs/rpc)
- [Akash Network docs](https://akash.network/docs/)
