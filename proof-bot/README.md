[![Deploy on Akash](https://raw.githubusercontent.com/akash-network/console/refs/heads/main/apps/deploy-web/public/images/deploy-with-akash-btn.svg)](https://console.akash.network/new-deployment?step=edit-deployment&templateId=akash-network-awesome-akash-proof-bot)

<p align="center">
  <a href="https://github.com/cmcclellan79/proofbot"><img src="https://img.shields.io/badge/GitHub-proofbot-black?logo=github" alt="GitHub"></a>
  <a href="https://huggingface.co/deepseek-ai/DeepSeek-Prover-V2-7B"><img src="https://img.shields.io/badge/Model-DeepSeek--Prover--V2--7B-yellow?logo=huggingface" alt="Model"></a>
  <a href="https://lean-lang.org"><img src="https://img.shields.io/badge/Lean-4-blue" alt="Lean 4"></a>
  <a href="https://github.com/cmcclellan79/proofbot/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-green" alt="MIT"></a>
</p>

<p align="center"><b>A theorem-proving agent whose answers are checked by the Lean kernel, not trusted from the model.</b></p>

## 1. Introduction

Proof Bot takes theorem statements written in Lean 4 and searches for proofs. An open-weight prover model proposes each attempt, and the Lean kernel checks it. Every result is either **verified** (the kernel accepted it) or a **draft** (it didn't). A model can hallucinate, but a bad proof never comes back marked verified.

It runs in two modes from one deployment:

- **Assurance:** a few important statements, such as properties of a chain module or an algorithm, searched patiently. Runs first.
- **Bulk:** thousands of statements with short time limits, such as generating machine-checked training data. Failures are discarded.

Source code, local setup and the full docs: [github.com/cmcclellan79/proofbot](https://github.com/cmcclellan79/proofbot).

## 2. How It Works

```
api ──► db ◄── worker ──► prover (GPU)
                  └─────► lean   (CPU)
```

| Service | What it does | Resources |
|---|---|---|
| `api` | Public HTTP API: submit jobs, read status, download proofs | 1 CPU, 1 GiB |
| `worker` | Runs the proof loop: propose → check in Lean → repair | 1 CPU, 2 GiB |
| `prover` | DeepSeek-Prover-V2-7B on vLLM | 1 GPU (24 GB+), 8 CPU, 32 GiB, 60 GiB persistent |
| `lean` | Lean 4 + Mathlib checker ([Kimina Lean Server](https://github.com/project-numina/kimina-lean-server)) | 4 CPU, 20 GiB |
| `db` | Postgres job queue and results | 1 CPU, 2 GiB, 20 GiB persistent |

Only `api` is exposed publicly. Before Lean sees an attempt, the worker rejects any that change the submitted statement or use `sorry`, `admit`, `axiom`, `native_decide` or `#eval`.

## 3. Deploy on Akash

Before deploying, replace the three placeholder secrets in the SDL. Each appears in more than one service, and the copies must match:

| Placeholder | Used by |
|---|---|
| `CHANGE_ME_API` | `api` (your API token) |
| `CHANGE_ME_DB` | `api`, `worker`, `db` |
| `CHANGE_ME_LEAN` | `worker`, `lean` |

Then:

1. Click **Deploy on Akash** above, or load `deploy.yaml` in [Akash Console](https://console.akash.network).
2. Replace the placeholders, accept a bid with a 24 GB+ NVIDIA GPU, and create the lease.
3. Wait for the prover to download the model (several minutes on first start) and check `https://<your-uri>/health`.

## 4. Using It

```bash
TOKEN=<your API token>
HOST=https://<your-uri>

# Submit a statement
curl -X POST $HOST/jobs -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"mode": "assurance", "statements": ["theorem add_zero_eq (n : ℕ) : n + 0 = n"]}'

# Check status (queued, running, verified, draft, failed)
curl $HOST/jobs/<job_id> -H "Authorization: Bearer $TOKEN"

# Download the proof: the first line says VERIFIED or DRAFT
curl $HOST/jobs/<job_id>/proof -H "Authorization: Bearer $TOKEN"
```

For bulk mode, send `"mode": "bulk"` with many statements in one request.

## 5. Settings

The worker and API are configured with environment variables in the SDL. The main ones:

| Variable | In this SDL | Meaning |
|---|---|---|
| `ASSURANCE_MAX_ATTEMPTS` / `ASSURANCE_TIMEOUT_S` | `256` / `1800` | Search budget per assurance job |
| `BULK_MAX_ATTEMPTS` / `BULK_TIMEOUT_S` | `16` / `120` | Search budget per bulk job |
| `WORKER_CONCURRENCY` | `8` | Jobs each worker runs at once |
| `PROVER_MODEL` / `PROVER_PROMPT_STYLE` | DeepSeek-Prover-V2-7B / `deepseek` | Prover model and its prompt format |

To scale bulk mode, raise the `count` of `lean` (Lean checking is usually the bottleneck), then `worker`, then `prover`.

A heavier variant running [Kimina-Prover-72B](https://huggingface.co/project-numina/Kimina-Prover-72B) on 4× 80 GB GPUs is in the [source repo](https://github.com/cmcclellan79/proofbot/tree/main/deploy).

## 6. Running Your Own Build

Akash pulls prebuilt images. If you change the code, build and push your own, then swap the tags in `deploy.yaml`:

```bash
git clone https://github.com/cmcclellan79/proofbot && cd proofbot
docker build -t ghcr.io/<you>/proofbot-orchestrator:dev ./orchestrator
docker build -t ghcr.io/<you>/proofbot-lean:dev ./lean
docker push ghcr.io/<you>/proofbot-orchestrator:dev
docker push ghcr.io/<you>/proofbot-lean:dev
```

## 7. Troubleshooting

| Symptom | Likely cause |
|---|---|
| No bids | No 24 GB+ GPU available at your price; raise the `prover` bid |
| Image pull errors on `api`, `worker` or `lean` | The image tag doesn't exist, or the GHCR package isn't public |
| `api` exits at startup | `API_TOKEN` not set |
| Jobs stay `queued` | `worker` can't reach `db`; check that `CHANGE_ME_DB` matches in all three services |
| Every job ends as `draft` with "unknown identifier" | Lean/Mathlib version doesn't match the prover model |
| Jobs fail with 401 errors from Lean | `LEAN_API_KEY` on `worker` doesn't match `LEAN_SERVER_API_KEY` on `lean` |
| Requests hang right after deploy | The prover is still downloading or loading the model |

## 8. What It Proves

Proof Bot proves the statement it is given, in Lean. It doesn't prove that the statement says what you meant, or that a Lean model of a system matches the deployed code. Review statements by hand, especially in assurance mode.

## 9. License

Proof Bot is [MIT](https://github.com/cmcclellan79/proofbot/blob/main/LICENSE). Kimina Lean Server is MIT. Check the prover model's license on its model card before commercial use.

## 10. Contact

Questions about Proof Bot itself go to its [GitHub repository](https://github.com/cmcclellan79/proofbot). Questions about deploying on Akash are welcome in the [Akash Discord](https://discord.akash.network).
