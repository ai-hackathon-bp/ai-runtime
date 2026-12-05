# Shopping Twin optional local AI runtime

The application now defaults to server-side DeepSeek through OpenRouter. This repository is optional for the legacy local mode; cloud setup is owned by database/docs/CLOUD_AI.md and needs no device model or GPU. Model pins and volumes are preserved.

One Ollama process runs Qwen3-VL 2B Instruct Q4_K_M for image transcription and bounded catalog matching. No cloud API key is needed. The Spring Boot backend owns prompts, JSON validation, authorization, catalog constraints and business calculations. This repository owns the runtime and model lock, not a second application backend.

Clone `frontend`, `backend`, `database` and `ai-runtime` from https://github.com/ai-hackathon-bp as sibling directories. The complete app is started from the `database` repository:

```powershell
# Windows Docker Desktop with WSL2 and NVIDIA GPU
./scripts/start-local-ai.ps1
# If port 8080 is used by another app
./scripts/start-local-ai.ps1 -BackendPort 8081
# CPU-only alternative (slower; 180-second inference limit still applies)
./scripts/start-local-ai.ps1 -Cpu
```

Linux/macOS CPU: `sh scripts/start-local-ai.sh` from database. Linux NVIDIA: install NVIDIA Container Toolkit, then `sh scripts/start-local-ai.sh -f ../ai-runtime/compose.nvidia.yaml`. Docker on Apple Silicon uses the CPU configuration; this stack does not expose Metal acceleration.

Open http://localhost:5173. The first run downloads the Docker image and approximately 1.9 GB of model weights. Allow up to 30 minutes for the initial download/build. Model files persist in `baskettwin_models`; database and private images use their existing volumes. Do not delete these volumes to restart or upgrade.

## Runtime contract

- `compose.yaml` defines CPU services, no published Ollama port. `compose.nvidia.yaml` adds GPU access. Compose v2.30+ is required for `gpus`.
- The backend reaches `http://ollama:11434` on the Compose network. Only the backend has browser-facing API routes.
- Image and model are pinned in `model.lock.json`. The initializer verifies the local manifest hash and fails closed if the upstream tag changes. Ollama verifies downloaded blob SHA-256 values. Ollama 0.40.21 adds the upstream manifest as a layer, so its local manifest hash differs from the registry hash; both are recorded.
- Existing correct models are reused without a registry request. Inference is local after initial setup; `OLLAMA_NO_CLOUD=1`. Map tiles and opt-in data adapters are separate network features.
- One loaded model, one concurrent inference, 4096-token context, maximum image edge 1280 pixels. Backend rejects unreadable/oversized decoded images and limits inference to 180 seconds (55 seconds for text/catalog calls).
- A Quadro T1000 4 GB with 32 GB system RAM is the initial target. CPU-only Compose configuration is supplied, but The 2026-12-05 CPU check on an i7-1165G7/16 GB host completed the three-item personalized Hungarian list in about 44 seconds (warm/no-history run about 15 seconds). Longer lists or images can still hit timeouts. Do not promise accuracy or latency without measurement on the target machine.

## Operations

Run all operational commands from `database` with the same Compose files as startup:

```sh
docker compose -f compose.yaml -f compose.ai.yaml -f ../ai-runtime/compose.nvidia.yaml ps -a
docker compose -f compose.yaml -f compose.ai.yaml -f ../ai-runtime/compose.nvidia.yaml exec ollama ollama ps
docker compose -f compose.yaml -f compose.ai.yaml -f ../ai-runtime/compose.nvidia.yaml logs --tail 40 ollama
```

Use the CPU form by omitting the NVIDIA file. Model initialization exits successfully; it is not a permanent running service. Model unavailable/busy/invalid responses produce explicit recoverable errors, never synthetic success. Saved lists remain manually editable; new free-text extraction in local-AI mode also needs the runtime. Explicit demo buttons remain labeled synthetic.

Model upgrades require a task, review of quality/latency, updated image and both model hashes, tests and a handoff. Never commit model binaries, receipts, `.env`, credentials or private logs. No automatic model upgrades.

Official references: [Ollama Docker](https://docs.ollama.com/docker), [structured outputs](https://docs.ollama.com/capabilities/structured-outputs), [model and Apache-2.0 license](https://ollama.com/library/qwen3-vl:2b-instruct-q4_K_M), [Windows GPU support](https://docs.docker.com/desktop/features/gpu/).

Agents: read [AGENTS.md](AGENTS.md), [context](docs/CONTEXT.md), [architecture](docs/ARCHITECTURE.md), active tasks and latest handoffs before work.

The initializer now performs a short warmup before backend startup; the model stays resident until Ollama stops (keep_alive=-1). This avoids repeated cold starts during the demo. Stop the Ollama service to release its GPU memory.


For full live catalogs plus personalized local AI, use `sh scripts/start-live-data.sh` (Windows `./scripts/start-live-data.ps1`) from the database repository. This now includes the AI overlay by default. Runtime pins/weights are unchanged; backend supplies owner-scoped context and validates catalog IDs. See [AI integration](https://github.com/ai-hackathon-bp/database/blob/main/docs/AI_INTEGRATION.md) and `frontend/scripts/verify-personalized-ai.mjs` for the real-model check.

## Shopping Twin upgrade

The current personal profile, priced matching, durable semantic learning and bounded ingestion contract is in [database/docs/SHOPPING_TWIN.md](https://github.com/ai-hackathon-bp/database/blob/main/docs/SHOPPING_TWIN.md). Read [the task](docs/tasks/2026-12-05-shopping-twin-02.md) and [handoff](docs/handoffs/2026-12-05-shopping-twin-02.md) before further agent work. The default live deployment uses server-side `deepseek/deepseek-v4.1-flash` through OpenRouter; the local Ollama runtime remains optional.

## Unified basket compatibility

The unified catalog/store-basket release requires no runtime or model change. Server-side DeepSeek remains the default; optional Ollama is unchanged. Backend code owns canonical product identity, bounded semantic substitution batches, owner/context cache invalidation and deterministic pricing. No model generates or persists retailer prices. See [the canonical basket contract](https://github.com/ai-hackathon-bp/database/blob/main/docs/CANONICAL_BASKETS.md).
