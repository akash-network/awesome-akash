# SCDO DiLoCo Worker

[![Deploy on Akash](https://raw.githubusercontent.com/akash-network/console/refs/heads/main/apps/deploy-web/public/images/deploy-with-akash-btn.svg)](https://console.akash.network/new-deployment?step=edit-deployment&templateId=akash-network-awesome-akash-scdo-diloco-worker)

[SCDO Autoresearch Pool](https://github.com/SCDO-MEL/scdo-autoresearch-pool) runs DiLoCo collaborative training across consumer GPUs. This template starts one DiLoCo worker on an Akash GPU. The worker joins open rounds at the public coordinator, trains the assigned shard, and submits a compressed pseudo-gradient.

Public dashboard: https://scdo.com.au/autoresearch-pool/

## What this deployment does

1. Starts the public `pytorch/pytorch:2.11.0-cuda12.8-cudnn9-runtime` image, pinned by digest.
2. Installs `git` if needed and clones `https://github.com/SCDO-MEL/scdo-autoresearch-pool` at tag `v1.1.0`.
3. Runs `python worker/diloco_worker.py --watch --device auto`.

The published GHCR image `ghcr.io/scdo-mel/scdo-autoresearch-worker-gpu` is the Nosana TRAIN/VERIFY worker. It copies `worker/` but not the `coordinator/` modules that `diloco_worker.py` imports, so this template clones the repository instead.

The worker does not serve HTTP. Port 8080 is declared only because Akash SDL templates include an `expose` block, and it is not published globally.

## Prerequisites

- An Akash account with enough balance for a GPU lease.
- A worker token. An operator can issue `COORD_WORKER_TOKEN`, or SCDO Wallet can mint one through wallet registration.
- Optional: a public SCDO payout address (`0x` followed by 40 hex characters). Leave `PAYOUT_ADDRESS` empty if you do not have one.

Do not put a real token in a committed SDL. Fill `WORKER_TOKEN` only in the deployment you are about to create.

## Environment

| Variable | Required | Meaning |
| --- | --- | --- |
| `COORD_URL` | yes | Coordinator base URL. Default: `https://scdo.com.au/autoresearch-pool` |
| `WORKER_TOKEN` | yes | Mapped to `COORD_WORKER_TOKEN` for the worker process |
| `WORKER_ID` | no | Worker name. Default: `akash-diloco-worker` |
| `PAYOUT_ADDRESS` | no | Mapped to `WORKER_PAYOUT_ADDRESS` when set |

## Deploying

1. Open [deploy.yaml](deploy.yaml).
2. Set `WORKER_TOKEN` to your worker token.
3. Optionally set `WORKER_ID` and `PAYOUT_ADDRESS`.
4. Deploy with Akash Console or the CLI.
5. Watch the deployment logs for `SCDO_DILOCO` JSON lines. `event` is `idle` while no round is open, and `completed` after a successful submit.

## Resources

- Source: https://github.com/SCDO-MEL/scdo-autoresearch-pool
- DiLoCo notes: https://github.com/SCDO-MEL/scdo-autoresearch-pool/blob/main/docs/DILOCO_TRAINING.md
- Public status: https://scdo.com.au/autoresearch-pool/api/v1/diloco/status
