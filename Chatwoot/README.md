[![Deploy on Akash](https://raw.githubusercontent.com/akash-network/console/refs/heads/main/apps/deploy-web/public/images/deploy-with-akash-btn.svg)](https://console.akash.network/new-deployment?step=edit-deployment&templateId=akash-network-awesome-akash-chatwoot)

# Chatwoot

[Chatwoot](https://www.chatwoot.com/) is an open-source customer support platform, an alternative to Intercom and Zendesk. Website live chat, email, WhatsApp, Telegram, Facebook, Instagram, Line, SMS and API channels land in one shared inbox. It also includes a help center, canned responses, automation rules, reports, and Slack and Linear integrations.

This template runs Chatwoot on Akash. Its built-in AI writing tools (reply suggestions, summaries, rewrite and tone changes) use [AkashML](https://akashml.com) for inference
## What gets deployed

| Service | Image | Purpose | Resources |
|---|---|---|---|
| `chatwoot` | `chatwoot/chatwoot:v4.20.3` | Rails web app + Sidekiq background worker (one container, shared file storage) | 2 CPU, 4 GiB RAM, 20 GiB persistent |
| `postgres` | `pgvector/pgvector:pg16` | Database (Chatwoot requires the `vector` extension) | 1 CPU, 2 GiB RAM, 20 GiB persistent |
| `redis` | `redis:7-alpine` | Job queue and cache (not persisted) | 0.5 CPU, 512 MiB RAM |
| `llm-proxy` | `ghcr.io/berriai/litellm:v1.113.4` | Routes Chatwoot's AI requests to AkashML | 0.5 CPU, 1 GiB RAM |

Only `chatwoot` is exposed publicly (port 80). Postgres, Redis and the LLM proxy are reachable only from the `chatwoot` service.

Persistent volumes use storage class `beta3`, so the deployment will only receive bids from providers that offer persistent storage.

## Before you deploy

Replace every `CHANGE_ME` in `deploy.yaml`. Generate the secrets locally:

```bash
openssl rand -hex 64   # SECRET_KEY_BASE
openssl rand -hex 24   # POSTGRES_PASSWORD (same value in chatwoot and postgres)
openssl rand -hex 24   # REDIS_PASSWORD    (same value in chatwoot and redis)
openssl rand -hex 24   # LITELLM_MASTER_KEY, and the same value in CAPTAIN_OPEN_AI_API_KEY
```

| Variable | What it is |
|---|---|
| `SECRET_KEY_BASE` | Rails secret used to sign sessions. |
| `POSTGRES_PASSWORD` | Database password. Must match in `chatwoot` and `postgres`. |
| `REDIS_PASSWORD` | Redis password. Must match in `chatwoot` and `redis`. |
| `LITELLM_MASTER_KEY` / `CAPTAIN_OPEN_AI_API_KEY` | A password you make up that lets Chatwoot use the internal LLM proxy. Use the same value for both. **This is not an OpenAI key.** |
| `AKASHML_API_KEY` | Your API key from [playground.akashml.com](https://playground.akashml.com). Only needed for the AI tools. |
| `AKASHML_MODEL` | Any chat model ID from `https://api.akashml.com/v1/models`. Default: `openai/gpt-oss-120b`. |
| `FRONTEND_URL` | The public URL of your deployment, used in email links and the website chat widget. |

### Custom domain

Uncomment the `accept:` block under `chatwoot` → `expose`, set your hostname, and point a CNAME record at the provider ingress URI shown in Akash Console. Set `FRONTEND_URL` to the same `https://` address.

Without a custom domain, deploy once, copy the URI that Akash Console shows for the `chatwoot` service, set `FRONTEND_URL=http://<that-uri>`, and update the deployment.

### Email (recommended)

Chatwoot needs SMTP to send agent invitations, password resets and email-channel replies. Uncomment the `SMTP_*` and `MAILER_SENDER_EMAIL` variables and fill in your provider's details.

## First run

The first boot takes a few minutes. Chatwoot waits for Postgres, creates the database schema, and then starts the web server and the worker. The logs show:

```
Preparing database (creates schema on first boot, migrates afterwards)...
Loading Installation config
Seeding Captain LLM settings...
* Listening on http://0.0.0.0:3000
```

A single `relation "installation_configs" does not exist` error in the Postgres logs during the first boot is expected. Chatwoot checks for its settings table before creating it.

Then open the deployment URI. You'll be asked to create the first administrator and account.

To start receiving conversations, add an inbox under **Settings → Inboxes**. The **Website** channel gives you a live-chat widget snippet to paste into your site.

## AI features

Chatwoot's free AI tools appear as a **purple sparkle button** at the top of the reply box when a conversation is open. They include:

- Suggest a reply
- Summarize the conversation
- Rewrite: improve, fix spelling and grammar, or change the tone

**How it works:** Chatwoot hard-codes OpenAI model names (for example `gpt-6-luna`). The `llm-proxy` service (LiteLLM) maps each of those names to the AkashML model in `AKASHML_MODEL`, and Chatwoot is pointed at the proxy. The container writes `CAPTAIN_OPEN_AI_ENDPOINT` and `CAPTAIN_OPEN_AI_API_KEY` into Chatwoot's settings on every boot. Any changes made to those two settings in the Super Admin screen are overwritten on restart.

**Not available with this setup:**

- **Captain AI agent** (the bot that answers customers by itself), Copilot, and related features: these require a paid Chatwoot Enterprise plan.
- **Help center semantic search and document/FAQ features**: these need an embeddings API, and AkashML does not offer one.
- **Audio transcription**: needs a speech-to-text API, which AkashML does not offer.

To check that the proxy can reach AkashML, open a shell on the `chatwoot` service in Akash Console and run:

```bash
wget -qO- --header="Authorization: Bearer $CAPTAIN_OPEN_AI_API_KEY" \
  --header="Content-Type: application/json" \
  --post-data='{"model":"gpt-6-luna","messages":[{"role":"user","content":"Say hi"}]}' \
  http://llm-proxy:4000/v1/chat/completions
```

A JSON response means AI is working. `401` means `CAPTAIN_OPEN_AI_API_KEY` and `LITELLM_MASTER_KEY` don't match.

**Without AI:** delete the `llm-proxy` service (along with its `profiles`, `pricing` and `deployment` entries) and the two `CAPTAIN_OPEN_AI_*` variables. Everything else works the same.

## Notes

- **File storage:** uploads are stored on the `chatwoot` persistent volume. To run the web app and the worker as separate services, or to scale out, switch to S3-compatible storage: set `ACTIVE_STORAGE_SERVICE=s3_compatible` and the `STORAGE_*` variables described in the comments of `deploy.yaml`.
- **Redis is not persisted.** Queued background jobs are lost if the Redis container restarts. Conversations and settings are stored in Postgres and are unaffected.
- **Upgrades:** change the `chatwoot/chatwoot` image tag and update the deployment. Database migrations run automatically on boot. Check the [Chatwoot release notes](https://github.com/chatwoot/chatwoot/releases) before jumping major versions.
- **Backups:** Postgres data lives on the provider's persistent volume. Take regular backups; see the [postgres-s3-backup](../postgres-s3-backup) template.
- **Pricing:** the bid caps in `deploy.yaml` are maximums in `uact` per block. Providers bid below them.

## Links

- [Chatwoot documentation](https://developers.chatwoot.com)
- [Chatwoot environment variables](https://developers.chatwoot.com/self-hosted/configuration/environment-variables)
- [Chatwoot on GitHub](https://github.com/chatwoot/chatwoot)
- [AkashML documentation](https://akashml.com/docs)
