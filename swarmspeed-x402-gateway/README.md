# SwarmSpeed x402 & MCP Tool Gateway (37 Deterministic Tools)

Self-hosted or managed pay-per-call MCP (Model Context Protocol) and HTTP `x402` gateway offering 37 deterministic tools for autonomous AI agents:
- **Security & MCP Auditing:** Rug-pull & prompt-injection scanner (`/v1/security/mcp-rugpull-check`), HTTP security headers, container SBOM audit.
- **LLM Context Optimization:** 75–92% JSON/HTML/log token compressor (`/v1/context/compress`), clean web-to-Markdown extractor (`/v1/markdown`).
- **Quant & DeFi Guardrails:** Kelly criterion position sizer (`/v1/polymarket/kelly`), POPCNT signal filter (`/v1/analyze`), trading kill-switch (`/v1/trading/guardian`).
- **Industrial B2B:** GOST / DIN / AISI / China GB steel & alloy cross-reference (`/v1/industrial/cross-ref`), RFQ audit, and marketplace unit economics.

## Quick Test
```bash
curl -H "X-Demo-Key: swarm-trial-2026" http://<YOUR_AKASH_PROVIDER_HOST>/v1/radar
```
