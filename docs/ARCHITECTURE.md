# Repository boundaries and inference flow

Browser -> frontend Nginx -> Spring Boot -> private Ollama -> local Qwen3-VL.

1. Backend authenticates the user, checks upload ownership and reads only that user's stored image.
2. ImageIO decodes a bounded image and strips metadata by rendering to JPEG; maximum edge 1280.
3. Ollama receives the image or a bounded catalog candidate list with a JSON schema. Untrusted image text cannot grant tool access: no model tools are registered.
4. Backend validates field types/ranges and candidate IDs. Explicit choices, rejected products, dietary constraints and confirmed purchase evidence remain deterministic rules.
5. User reviews/corrects extraction before shopping or receipt confirmation. Financial arithmetic and preference evidence are backend calculations.

Named demo buttons deliberately call deterministic providers with mocked metadata. Uploaded images always use actual inference when AI_PROVIDER=ollama, including images that happen to match an old demo fixture. AI_PROVIDER=mock is an explicit test/demo configuration and never a silent outage fallback.

Compose services: ollama (persistent), model-init (one-shot), plus existing backend/frontend/mariadb. Model-init must exit zero before backend starts. Startup health verifies the runtime process, not model accuracy; the frontend real-inference smoke script verifies actual behavior.

Agent changes: one task and branch; coordinate backend prompt/schema changes in its repo, runtime/version changes here, integration/ports in database, UI timing/labels in frontend. Shared contract changes need review. Link every affected repo commit in the handoff.
