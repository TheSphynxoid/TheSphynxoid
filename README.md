## The Sphynx

Software engineer in Nabeul, Tunisia. I build backends, developer tools and systems code, and I host what I build myself.

Most of my work falls into three layers:

- **Tools for developers**: libraries and orchestrators that other code runs on.
- **Systems**: caches, engines and data layouts in C++, measured against the established options.
- **Applications**: backends with audit trails, signed admin actions and telemetry built in, deployed on my own infrastructure.

### Projects

**Developer tools**

- [**stepwise**](https://github.com/TheSphynxoid/stepwise): a React library for interactive explainers (step-through players, guided tours, scroll lessons, glossary tooltips) on one shared cursor. Published on npm as [`@sphynxoid/stepwise`](https://www.npmjs.com/package/@sphynxoid/stepwise), with CI and [live demos](https://stepwise.thesphynx.net).
- [**Sweave**](https://github.com/TheSphynxoid/Sweave): a self-hosted multi-agent orchestration platform. Persistent specialist agents work in isolated git worktrees, with model routing, long-term memory and a built-in zero-dependency agent engine. Python and FastAPI.

**Systems**

- [**Furrballs**](https://github.com/NuAtlas/Furrballs): a NUMA-aware concurrent cache in C++20, with per-node lock-free tables and pluggable eviction (LRU, ARC, S3-FIFO). It started as a study of why sharded production caches stay on LRU.
- [**Hubris Engine**](https://github.com/TheSphynxoid/Hubris-Engine): a C++20, Vulkan-first engine. It's a rewrite of my older [Sphynx Engine](https://github.com/TheSphynxoid/Sphynx-Engine) (C++, OpenGL, embedded Mono scripting).

**Applications**

- [**Prospector**](https://github.com/TheSphynxoid/Prospector): an always-on opportunity finder. It pulls jobs and gigs from a dozen sources, ranks them in two stages (local embeddings, then an LLM) and sends a daily digest. In production behind Cloudflare Access.
- [**DataMart**](https://github.com/TheSphynxoid/datamart): an auditable Excel-to-PostgreSQL import pipeline in .NET. Every write follows human verification and is journaled at batch and row level.
- [**Esprit Market**](https://github.com/TheSphynxoid/Esprit-PIDEV-4SE1-2526-EspritMarket): a team marketplace (Angular, Spring Boot, PostgreSQL, a FastAPI ML service, Kubernetes) where I led the technical side and owned DevOps.

### How I ship

My projects run under `thesphynx.net` on servers I run myself: Docker Compose, Caddy, Cloudflare Tunnel and Access, and Tailscale between machines, with Prometheus and Grafana where a project needs them.

### Stack

C++ · Go · Python · TypeScript · C# · Java
FastAPI · .NET · Spring Boot · React · SvelteKit · Angular
PostgreSQL · SQLite · Docker · Kubernetes · Vulkan · CMake / vcpkg

### Elsewhere

[LinkedIn](https://www.linkedin.com/in/thesphynx) · [Portfolio](https://portfolio.thesphynx.net)
