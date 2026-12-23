# Nano Node

[![Deploy on Akash](https://raw.githubusercontent.com/akash-network/console/refs/heads/main/apps/deploy-web/public/images/deploy-with-akash-btn.svg)](https://console.akash.network/new-deployment?step=edit-deployment&templateId=akash-network-awesome-akash-nano-node)

Run your own [Nano](https://nano.org) (XNO) node on Akash Network. Nano is a feeless, block-lattice cryptocurrency with sub-second confirmations. This template runs the official [`nanocurrency/nano`](https://hub.docker.com/r/nanocurrency/nano) image (V28.2, built from [nano-node](https://github.com/nanocurrency/nano-node)) as a **non-voting node**: it joins the live network, keeps a full copy of the ledger and serves the standard [Nano RPC](https://docs.nano.org/commands/rpc-protocol/) to you.

| File | Network | Resources |
|---|---|---|
| `deploy.yaml` | live (mainnet) | 4 vCPU, 8 GiB RAM, 400 GiB persistent SSD |

The resources are the minimum the Nano docs recommend for a non-voting node ([hardware recommendations](https://docs.nano.org/running-a-node/overview/#hardware-recommendations)). A Principal Representative needs more (16 GiB RAM, 400 GB+ SSD).

## Ports

| Port | Use | Published |
|---|---|---|
| 7075/tcp | Peering and bootstrapping | yes (global) |
| 7076/tcp | JSON-RPC | no |
| 7078/tcp | WebSocket | no |

Akash forwards 7075 to a random public port on the provider; the node still syncs through its outgoing connections.

## Quick start

1. **Deploy** `deploy.yaml` and accept a bid.
2. **Wait for the ledger to sync.** The node bootstraps from its peers; a fresh sync of the full ledger takes many hours.
3. **Check progress** from the **Shell** tab. The image is a minimal Ubuntu 22.04 without `curl`, so install it once:

   ```sh
   apt-get update && apt-get install -y curl
   curl -s localhost:7076 -d '{"action":"block_count"}'
   ```

   `count` is how many blocks the node has; `cemented` is how many are confirmed. Compare them with a block explorer such as [Nanexplorer](https://nanexplorer.com) to see how far the node is behind.

4. Other read-only calls, for example:

   ```sh
   curl -s localhost:7076 -d '{"action":"version"}'
   curl -s localhost:7076 -d '{"action":"peers"}'
   curl -s localhost:7076 -d '{"action":"account_balance","account":"nano_3t6k35gi95xu6tergt6p69ck76ogmitsa8mnijtpxm9fkcm736xtoncuohr3"}'
   ```

## RPC access

The image ships with RPC enabled on all interfaces and **control-level calls disabled** (`enable_control = false` in `config-rpc.toml`), so wallet, send and stop calls are refused. The RPC port is still not published by this template, following the Nano docs' advice to keep RPC and WebSocket local to the node ([Docker management](https://docs.nano.org/running-a-node/docker-management/)). If you want a public read-only RPC endpoint, add `7076` to `expose` (for example `as: 80`, `to: - global: true`) and put rate limiting in front of it: some read calls are expensive.

## Storage

The node keeps its ledger and configuration in `/root/Nano`, mounted on a persistent `beta3` volume, so it survives restarts and updates. Configuration files (`config-node.toml`, `config-rpc.toml`) are created there on first start; edit them from the Shell tab and restart the deployment to apply changes. See [Node configuration](https://docs.nano.org/running-a-node/configuration/).

## Links

- Nano docs: https://docs.nano.org
- Node source: https://github.com/nanocurrency/nano-node
- RPC reference: https://docs.nano.org/commands/rpc-protocol/
