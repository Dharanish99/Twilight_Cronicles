# Twilight Chronicles documentation index
Twilight Chronicles is a two-player conversation game. The web app renders the player experience. The realtime service owns room state and checks player actions before broadcasting updates.
## Where to look
| Area | Source | What it explains |
| --- | --- | --- |
| Setup, deployment and privacy | [Project README](../README.md) | Node/pnpm, Redis, realtime URL and two-player walkthrough |
| Web client | [Next.js app](../apps/web) | Game and room screens |
| Realtime service | [Server entry point](../apps/realtime/src/index.ts) | Socket.IO, health endpoints and Redis readiness |
| Shared packages | [Workspace packages](../packages) | Message types and conversation content |
| Deployment | [Render config](../render.yaml) and [Docker Compose](../docker-compose.yml) | Process and service boundaries |
## Demo and verification
Follow the README smoke check with two independent sessions. Observe an action in both clients. Check that a local Redis fallback is identified as development-only. The audited web and service builds passed, with 12 local tests covering prompt selection, turn behavior and snapshot reconciliation. Hosted multiplayer and the two-client Doodle test remain pending. Review current dependency advisories and validate Redis-backed rooms before treating the hosting configuration as production-ready.
