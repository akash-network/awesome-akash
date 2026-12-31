# Awesome Akash <!-- omit in toc -->

Awesome Akash is a curated list of awesome resources people can use to familiarize themselves with [Akash](https://akash.network) and includes examples of several applications they can deploy on the platform. Please submit a pull request if you know any resources that might be helpful to other developers.

Instructions on how to deploy the SDL files in this repository can be found in the [deployments overview](https://akash.network/docs/developers/deployment/#overview).

Join our [Discord](https://discord.akash.network) if you have questions or concerns. Our team is always eager to hear from you.
Also, follow [@akashnet](https://x.com/akashnet) to stay in the loop with updates and announcements.

## Contributing

See our [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines on adding new templates and resources.

To add a new template/resource:

1. **Create a New Folder:**
   - Name your folder using lowercase, hyphen-separated naming (e.g., `my-template`).
   - Place it in the root directory.

2. **Required Files:**
   - `deploy.yaml` — Main deployment SDL.
   - `README.md` — Include instructions for setup, usage, and details about your template/resource.
   - *(Optional)* `config.json` — Custom configuration (e.g., logo). Must follow the schema in `config.schema.json`. See [DeepSeek-R1/config.json](DeepSeek-R1/config.json) for an example.

3. **Update Table of Contents:**
   - Add your template/resource in the appropriate category section in the Table of Contents below, maintaining alphabetical order within the category.
   - Use the format: `[Display Name](#folder-name)` where "folder-name" matches your actual folder name.
   - Note: The console API has a 5-minute cache, so changes may take up to 5 minutes to appear.

## Table of Contents <!-- omit in toc -->

- [Official](#official)
- [AI - CPU](#ai---cpu)
- [AI - GPU](#ai---gpu)
- [Blogging](#blogging)
- [Built with Cosmos-SDK](#built-with-cosmos-sdk)
- [Chat](#chat)
- [Machine Learning](#machine-learning)
- [CI/CD, DevOps](#cicd-devops)
- [Data Visualization](#data-visualization)
- [Databases and Administration](#databases-and-administration)
- [DeFi](#defi)
- [Benchmarking](#benchmarking)
- [Blockchain](#blockchain)
- [Business](#business)
- [Games](#games)
- [Game Servers](#game-servers)
- [Hosting](#hosting)
- [Media](#media)
- [Search Engines](#search-engines)
- [Mining - CPU](#mining---cpu)
- [Mining - GPU](#mining---gpu)
- [Mining Pools](#mining-pools)
- [Peer-to-peer File Sharing](#peer-to-peer-file-sharing)
- [Project Management](#project-management)
- [Social](#social)
- [Tools](#tools)
- [Network](#network)
- [Video Conferencing](#video-conferencing)
- [Wallet](#wallet)
- [Web Frameworks](#web-frameworks)

### Official

- [Lunie Wallet for Cosmos SDK](lunie-lite)
- [Cosmos SDK Node](https://github.com/ovrclk/akash-on-akash)
- [Ubuntu SSH](ssh-ubuntu)

### AI - CPU
- [SwarmSpeed x402 & MCP Gateway](swarmspeed-x402-gateway/README.md) — 37 deterministic pay-per-call MCP & HTTP x402 tools for AI agents

- [Alpaca.cpp](alpaca-cpp)
- [Agent Zero](agent-zero)
- [AI Dev Box](ai-dev-box)
- [Auto-GPT](auto-gpt)
- [BabyAGI](babyagi)
- [BabyAGI-UI](babyagi-ui)
- [Bark small](bark-small)
- [Bifrost](bifrost)
- [Botpress](botpress)
- [Buzz Agent](Buzz-Agent)
- [Buzz Goose Agent](Buzz-Goose-Agent)
- [Buzz OpenCode Agent](Buzz-OpenCode-Agent)
- [ChatChat](chatchat)
- [Claude Code](claude-code)
- [Daila](daila)
- [Dify](dify)
- [Eliza AI Agent](Elizaos-ai_Agents)
- [Faster Whisper](faster-whisper-cpu)
- [Flowise](flowise)
- [Hermes Agent](Hermes-Agent)
- [InvokeAI](invoke-ai-cpu)
- [Langfuse](langfuse)
- [Langflow](langflow)
- [LiteLLM Proxy](litellm)
- [Morpheus Lumerin Node](morpheus-lumerin-node)
- [Ollama](ollama-cpu)
- [OpenClaw](openclaw)
- [Open WebUI](open-webui-cpu)
- [Paperclip](paperclip)
- [Piper TTS](Piper-TTS)
- [PrivateGPT](privategpt-cpu)
- [Phoenix](phoenix)
- [Serge](serge-cpu)
- [Space Agent AI](Space-Agent)
- [Stable Diffusion](stable-diffusion-ui)
- [Terminal GPT](tgpt)
- [Venice-ElizaOS](Venice-ElizaOS)
- [Weaviate](weaviate)
- [Chromadb](chromadb)
- [Whisper ASR](whisper-asr-cpu)
- [Whisper GUI](whisper-gui-cpu)

### AI - GPU

- [Ace Music AI](Ace-Music-AI)
- [Autoresearch](autoresearch)
- [Autoresearch at Home](autoresearch-at-home)
- [AI-Image-App](AI-Image-App)
- [Akash-AI-Music-Generator](akash-music-ai-generator)
- [AUTOMATIC1111](AUTOMATIC1111)
- [Axolotl AI](axolotlai)
- [BERT](bert)
- [BERT Sentiment Analysis](bert-sentiment-analysis)
- [Blender + AkashML](blender-ai)
- [ChatGLM-6B](ChatGLM-6B)
- [Chatterbox](Chatterbox)
- [ComfyUI](comfyui)
- [DeepSeek-Janus](DeepSeek-Janus)
- [DeepSeek-R1](DeepSeek-R1)
- [DeepSeek-R1-0528](DeepSeek-R1-0528)
- [DeepSeek-R1-Distill-Qwen-7B](DeepSeek-R1-Distill-Qwen-7B)
- [DeepSeek-R1-Distill-Qwen-1.5B](DeepSeek-R1-Distill-Qwen-1.5B)
- [DeepSeek-R1-Distill-Qwen-14B](DeepSeek-R1-Distill-Qwen-14B)
- [DeepSeek-R1-Distill-Qwen-32B](DeepSeek-R1-Distill-Qwen-32B)
- [DeepSeek-R1-Distill-Llama-70B](DeepSeek-R1-Distill-Llama-70B)
- [DeepSeek-R1-Distill-Llama-8B](DeepSeek-R1-Distill-Llama-8B)
- [DeepSeek-V3.1](DeepSeek-V3.1)
- [Dria](dria)
- [Dolly-v2-12b](dolly-v2-12b)
- [Falcon-7B](Falcon-7B)
- [FastChat](FastChat)
- [Faster Whisper](faster-whisper-gpu)
- [Flan-T5 XXL](flan-t5-xxl)
- [FLock Validator](FLock-validator)
- [FLock-Training-Node](FLock-training-node)
- [Gemma 3 4B](gemma3-4b)
- [Gensyn RL Swarm](gensyn-rl-swarm)
- [GPT-Neo](gpt-neo)
- [GPUStack](gpustack)
- [GPUStack Worker](gpustack-worker)
- [Grok](grok)
- [Hermes-4-405B-FP8](Hermes-4-405B-FP8)
- [Insanely-Fast-Whisper-AI-CLI+API](Insanely-Fast-Whisper-AI-CLI+API)
- [InvokeAI](invoke-ai-gpu)
- [Kimi-K2-Thinking](Kimi-K2-Thinking)
- [Llama-2-70B](Llama-2-70B)
- [Llama-3-8B](Llama-3-8B)
- [Llama-3-Groq-8B-Tool-Use](Llama-3-Groq-8B-Tool-Use)
- [Llama-3-70B](Llama-3-70B)
- [Llama-3.1-8B](Llama-3.1-8B)
- [Llama-3.1-405B-AWQ-INT4](Llama-3.1-405B-AWQ-INT4)
- [Llama-3.1-405B-BF16](Llama-3.1-405B-BF16)
- [Llama-3.1-405B-FP8](Llama-3.1-405B-FP8)
- [Llama-3.2-3B](Llama-3.2-3B)
- [Llama-3.2-11B-Vision-Instruct](Llama-3.2-11B-Vision-Instruct)
- [Llama-3.2-90B-Vision-Instruct](Llama-3.2-90B-Vision-Instruct)
- [Llama-3.3-70B](Llama-3.3-70B)
- [LLaMA-Factory](llama-factory)
- [Llama-3_3-Nemotron-Super-49B-v1](Llama-3_3-Nemotron-Super-49B-v1)
- [Llama-4-Maverick-17B-128E-Instruct-FP8](Llama-4-Maverick-17B-128E-Instruct-FP8)
- [Llama-4-Scout-17B-16E-Instruct](Llama-4-Scout-17B-16E-Instruct)
- [Mistral-7B](Mistral-7B)
- [Ollama](ollama-gpu)
- [Ollama TEE](ollama-tee)
- [Open GPT](open-gpt)
- [Open WebUI](open-webui-gpu)
- [OpenAI gpt-oss-120b](openai-gpt-oss-120b)
- [OpenJev](openjev)
- [Parakeet](Parakeet)
- [Pluralis-Node](Pluralis-Node)
- [PrivateGPT](privategpt-gpu)
- [Proof Bot](proof-bot)
- [Qwen3-235B-A22B-FP8](Qwen3-235B-A22B-FP8)
- [Qwen3-235B-A22B-Instruct-2507](Qwen3-235B-A22B-Instruct-2507)
- [Qwen3-235B-A22B-Instruct-2507-FP8](Qwen3-235B-A22B-Instruct-2507-FP8)
- [Qwen3-235B-A22B-Thinking-2507](Qwen3-235B-A22B-Thinking-2507)
- [Qwen3-235B-A22B-Thinking-2507-FP8](Qwen3-235B-A22B-Thinking-2507-FP8)
- [Qwen3-Coder-480B-A35B-Instruct](Qwen3-Coder-480B-A35B-Instruct)
- [Qwen3-Next-80B-A3B-Instruct](Qwen3-Next-80B-A3B-Instruct)
- [Qwen3.5-27B](Qwen3.5-27B)
- [Qwen3.5-35B-A3B](Qwen3.5-35B-A3B)
- [Qwen3.5-9B](Qwen3.5-9B)
- [Qwen-QwQ-32B](QwQ-32B)
- [Razer-AIKit](Razer-AIKit)
- [RedPajama-INCITE-7B-Instruct](redpajama-incite-7b-instruct)
- [Semantra](semantra)
- [Serge](serge-gpu)
- [SCDO DiLoCo Worker](scdo-diloco-worker)
- [Stable Diffusion](stable-diffusion-ui)
- [Stable Diffusion Webui](stable-diffusion-webui)
- [StableStudio](StableStudio)
- [StableSwarmUI](stableswarmui)
- [TTS](TTS)
- [Unsloth AI](unsloth-ai)
- [vllm](vllm)
- [Whisper ASR](whisper-asr-gpu)
- [Whisper GUI](whisper-gui-gpu)
- [XLM-RoBERTa](XLM-RoBERTa)
- [YuE2 AI Music Generator](YuE2)

### Blogging

- [SteemCN](steemcn)
- [Ghost](ghost)
- [Ghost with Filebase Backup](ghost-filebase-backup)
- [Grav](Grav)
- [Wordpress](wordpress)
- [Confluence](confluence)
- [Drupal](drupal)
- [Wiki.js](wikijs)
- [Nitropage](nitropage)

### Built with Cosmos-SDK

- [Big Dipper](big-dipper)

### Chat

- [Buzz Relayer](Buzz-Relayer)
- [Mattermost](mattermost)
- [Status](status)

### Machine Learning
- [Akash Trainer](akash-trainer)
- [Doccano](doccano)
- [Gradio](gradio-demo)
- [Handwritten Digits Recognition Application](tensorflow-webapp-mnist)
- [Jupyter Notebook](jupyter)
- [Jupyter Notebook with ezkl](tensorflow-jupyter-ezkl)
- [Jupyter Notebook with Python Kernel](tensorflow-jupyter-mnist)
- [MLflow](mlflow)
- [Ray Cluster](ray)
- [TensorFlow Serving MNIST CNN Model](tensorflow-serving-mnist)

### CI/CD, DevOps

- [Jenkins](jenkins)
- [Bitbucket](bitbucket)
- [Azure Devops Agent](azure-devops-agent)
- [Github Runner](ghrunner)
- [Radicle](radicle)
- [Automatic Deployment and CICD Template](automatic-deployment-CICD-template)
- [Micro-services Example](micro-services-example)
- [Gitea](gitea)
- [Gogs](gogs)

### Data Visualization

- [Metabase](metabase)
- [Redash Data Charts for Akash Analytics](Redash)
- [UFO Sightings](ufo-data-vis)

### Databases and Administration

- [adminer](adminer)
- [CockroachDB](CockroachDB)
- [CouchDB](couchdb)
- [DefraDB](defradb)
- [InfluxDB](influxdb)
- [json-server](json-server)
- [mongoDB](mongoDB)
- [MySQL](MySQL)
- [neo4j](neo4j)
- [pgAdmin](pgadmin4)
- [postgresSQL](postgres)
- [Postgres S3 Backup](postgres-s3-backup)
- [Qdrant](qdrant)
- [redis](redis)
- [Supabase](supabase)
- [SurrealDB](SurrealDB)

### DeFi

Awesome DeFi apps you can deploy on Akash

- [Uniswap](uniswap)
- [Pancake Swap](pancake-swap)
- [Bancor](bancor)
- [Balancer](balancer)
- [SushiSwap](sushiswap)
- [Uma Protocol](uma-protocol)
- [Yearn.finance](Yearn.finance)
- [ThorChain BEPSwap](Thorchain-BEPSwap)
- [Curve](curve)
- [Synthetix.Exchange](synthetix.exchange)
- [Ren Protocol](renprotocol)
- [yfii](yfii)
- [Osmosis DEX](osmosis-fe)

### Benchmarking

- [Fast.com by Netflix](fast)
- [Flexible IO Tester](fio)
- [Geekbench 5](geekbench)
- [iPerf3](iperf3)
- [LibreSpeed](librespeed)
- [MonkeyTest](monkeytest)
- [OpenSpeedTest](openspeedtest)
- [Phoronix](phoronix)
- [Serverbench](serverbench)
- [Speedtest by Ookla](speedtest-cli)
- [Speedtest Tracker](speedtest-tracker)
- [Persistent Storage benchmarking tool](persistent-storage-performance-testing)

### Blockchain

- [AvalancheGo](avalanche)
- [Bitcoin](bitcoin)
- [Bitcoin Knots and mempool UI](bitcoin-knots-mempool-ui)
- [Centrifuge](centrifuge)
- [Concordium node](concordium)
- [dcrpulse](dcrpulse)
- [Ethereum 2.0](Ethereum_2.0)
- [Fuse Network Node](fuse-network-node)
- [Handshake](handshake)
- [Injective](injective)
- [Kadena](Kadena)
- [Logos Blockchain Node](logos-blockchain-node)
- [Metal Validator](metal-validator)
- [Nano Node](nano-node)
- [Near Node](near)
- [POKT Network](pokt-network)
- [Polkadot](polkadot)
- [Prysm Beacon](prysm-beacon)
- [Starknet Node by Juno](juno)
- [Substrate Node](substrate-node)
- [Solana Node](solana-rpc-node)
- [Witness Chain Watchtower](witnesschain-watchtower)
- [Thus Spoke Zakura (Regtest)](thus-spoke-zakura)
- [Zcash - Zakura](zcash-zakura)
- [Zcash - Zebra](zcash-zebra)

### Business

- [Baserow](baserow)
- [Chatwoot](Chatwoot)
- [Odoo](odoo)
- [Open-Project](Open-Project)
- [OpenSEO](OpenSEO)
- [RAIR-Dapp](RAIR-Dapp)
- [n8n](n8n)

### Games

- [Minecraft](minecraft)
- [Tetris](tetris)
- [Pac-Man](pacman)
- [Supermario](supermario)
- [Minesweeper](minesweeper)
- [Tetris2](tetris2)
- [MemoryGame](MemoryGame)
- [Snake Game](snake-game)

### Game Servers

- [Counter-Strike: Global Offensive](csgo)
- [Holdfast: Nations At War](holdfastnaw)
- [Mordhau](mordhau)
- [Squad](squad)
- [SteamCMD](steamcmd)
- [SteamPipe](steampipe)
- [Team Fortress 2](tf2)

### Hosting

- [Caddy](caddy)
- [Flame](flame)
- [Grafana](grafana)
- [Nginx Let's Encrypt Proxy](nginx-letsencrypt-proxy)

### Media


### Search Engines

- [Elasticsearch](elasticsearch)
- [Whoogle Search](whoogle-search)
- [Presearch](presearch)
- [YaCy](yacy)

### Mining - CPU

- [Chia Bladebit](chia-bladebit)
- [Chia Bladebit Disk](chia-bladebit-disk)
- [Chia Madmax](chia-madmax)
- [Honeygain](honeygain)
- [IPRoyal Pawns](iproyal-pawns)
- [Iron Fish](iron-fish)
- [MoneroOcean CPU with XMR payout](moneroocean)
- [PacketStream](packetstream)
- [pkt.cash](pkt-miner)
- [RainbowMiner CPU](rainbowminer)
- [Raptoreum](raptoreum-miner)
- [Traffmonetizer](traffmonetizer)
- [XMRig CPU](xmrig)

### Mining - GPU

- [Bminer](bminer-c11)
- [BzMiner](bzminer-c11)
- [CryptoDredge](cryptodredge-c11)
- [GMiner](gminer-c11)
- [lolMiner](lolminer-c11)
- [MoneroOcean GPU with XMR payout](xmrig-moneroocean-c11)
- [Nanominer](nanominer-c11)
- [NBMiner](nbminer-c11)
- [OneZeroMiner](onezerominer-c11)
- [RainbowMiner GPU](rainbowminer-c11)
- [Rigel](rigel-c11)
- [SRBMiner-MULTI](srbminer-multi-c11)
- [T-Rex](t-rex-c11)
- [WildRig Multi](wildrig-multi-c11)
- [XMRig GPU](xmrig-c11)

### Mining Pools

- [monero-pool by jtgrassie](monero-pool)
- [Meowcoin Pool](kawpow-pool-meowcoin)
- [Neoxa Pool](kawpow-pool-neoxa)
- [Ravencoin Pool](kawpow-pool-ravencoin)

### Peer-to-peer File Sharing

- [qBittorrent](qbittorrent)

### Project Management

- [Jira Software](jira)
- [Redmine](redmine)
- [Kanboard](kanboard)

### Social

- [Discourse](discourse)
- [TeamSpeak](teamspeak)
- [Waku](waku)

### Decentralized Storage

- [Akave](akave)
- [Codex](codex)
- [IPFS](ipfs)

### Tools

- [anubis](anubis)
- [authsteem](authsteem)
- [Blender](blender)
- [Code-Server](code-server)
- [CodiMD](CodiMD)
- [dart-hello](dart)
- [Folding@home](folding-at-home)
- [Hashicorp Vault](hashicorp-vault)
- [LibreTranslate](libretranslate)
- [Matomo](matomo)
- [Memory Vault](memory-vault)
- [Memos](memos)
- [microbox](microbox)
- [Nextcloud](nextcloud)
- [Onetimepad](onetimepad)
- [owncloud](owncloud)
- [PeerJS Server](peerjs-server)
- [Periodic Table Creator](Periodic-Table-Creator)
- [Swagger UI](swagger-ui)
- [Quill editor](quill-editor)
- [Uptime Kuma](uptime-kuma)
- [Webtop](webtop)
- [Zammad](zammad)
- [Budibase](budibase)
- [Keycloak IAM](keycloak-iam)
- [vaultwarden](vaultwarden)
- [Shiori](shiori)

### Network

- [SoftEther VPN](softether-vpn)
- [Sentinel dVPN node](Sentinel-dVPN-node)
- [V2RAY](v2ray)
- [X-UI](x-ui)
- [Tor Proxy](tor-proxy)
- [CJDNS PKT](cjdns-pkt)

### Video Conferencing

- [Jitsi Meet](jitsi-meet)

### Wallet

- [MyEtherWallet](MyEtherWallet)
- [tronwallet](tronwallet)

### Web Frameworks

- [GIN](gin)
- [NextJS](nextjs)
- [React](react)
- [Ruby on Rails](ruby-on-rails)
