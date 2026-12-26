# Jonathan Peris

**Senior/Staff .NET Software Engineer** · `C#` · `ASP.NET Core` · `Azure & AWS` · `SQL Server` · `CQRS, DDD, Microservices` · **US Fintech** · **AI-Assisted Engineering**

10+ years designing, building, and modernizing mission-critical backend and full-stack systems in C#/.NET, SQL Server, Microsoft Azure, and AWS. Based in Itanhaém, SP, Brazil — working remotely with US engineering teams since 2021 (C1 English, Remote US Overlap).

**[Portfolio (jonathanperis.dev)](https://jonathanperis.dev/)** · **[Resume](https://jonathanperis.dev/resume/)** · **[Download CV (PDF)](https://jonathanperis.dev/cv_jonathan_peris.pdf)** · **[LinkedIn](https://www.linkedin.com/in/jonathan-peris)** · **[Buy Me a Coffee](https://buymeacoffee.com/jonathanperis)** · **[Email](mailto:jperis.silva@gmail.com)**

---

## What I Build & Lead

- **Derivative Path** *(Software Engineer · Remote, NY · Jul 2023 – Present)* — Core engineer building **General Ledger, Hedge Accounting, and Fiscal Calendar** modules for DerivativeEDGE, a US financial platform managing billions in notional value (`.NET 8`, `ASP.NET Core`, `AWS (SNS, SQS, RDS, CDK)`, `CQRS`, `Clean Architecture`, `SQL Server`, `Angular`, `Azure DevOps`).
- **T-Systems do Brasil / Mercedes-Benz** *(Principal & Senior .NET Developer · 2018 – 2021, 2023)* — Technical lead modernizing **SGP Eletrônica** (ECU mapping & parameterization for Mercedes-Benz trucks and buses) onto `ASP.NET Core`, `Blazor`, and `Microsoft Azure`; previously led factory and corporate `.NET Core` microservices (`T-Atendo`, `Multi Manager`, `T-Entrego`).
- **KnowFully Learning Group** *(Software Engineer · Remote, PA · Jun 2021 – Feb 2023)* — Owned full-cycle delivery across Azure microservices (`Azure Bicep` IaC), CQRS backends, and mobile for the ExamReview education platform, including a study CMS serving thousands of students via LMS and an RBAC Admin platform.
- **XP Inc.** *(DevOps Engineer · Remote, Miami · Jan 2021 – Jun 2021)* — Maintained `.NET Core` microservices, Azure infrastructure, SAGA workflows, RabbitMQ queues, and Docker CI/CD pipelines powering Brazil–US international wire transfers.
- **Earlier .NET Foundation** *(2013 – 2018)* — Delivered enterprise `.NET` and `SQL Server` applications across healthcare (**UnitedHealth Group / Amil**), nationwide retail (**Leroy Merlin**), and insurance (**Conecta**).

---

## Core Stack

| Category | Technologies |
| --- | --- |
| **Backend & .NET** | `C#`, `.NET 8 / 10 / 11 (C# 14)`, `.NET Core / Framework`, `ASP.NET Core`, `EF Core`, `Dapper`, `REST APIs`, `gRPC`, `Blazor`, `MAUI` |
| **Architecture** | `CQRS`, `DDD`, `Microservices`, `Clean & Hexagonal Architecture`, `Event-Driven Systems`, `SAGA Pattern` |
| **Cloud & DevOps** | `AWS` (`SNS`, `SQS`, `RDS`, `CDK`), `Microsoft Azure` (`App Service`, `Functions`, `Service Bus`, `Bicep`, `Key Vault`, `Entra ID`), `Azure DevOps`, `Docker`, `Kubernetes`, `CI/CD` |
| **Data & Messaging** | `SQL Server` (`T-SQL`, schema & index tuning), `PostgreSQL`, `RabbitMQ`, `OpenTelemetry` |
| **Frontend & Testing** | `Angular`, `TypeScript`, `Blazor`, `xUnit`, contract & integration test harnesses |
| **AI-Assisted Engineering** | `Claude Code`, `OpenAI Codex`, `GitHub Copilot`, `MCP` *(agentic refactoring, verification & review workflows)* |
| **Systems & Exploring** | `Blood`, `C11`, `LLVM 20`, `Rust`, `Three.js`, `Go`, `Python`, `WebAssembly` *(compilers, engines, simulations & open-source labs)* |

---

## Flagship Projects

| Project | Engineering Value | Stack | Links |
| --- | --- | --- | --- |
| **[csharpc](https://github.com/jonathanperis/csharpc)** | C# front-end for **LLVM 20** & **.NET 11 / C# 14** — standalone or drop-in `PublishAot=true` (`Csharpc.Sdk` NuGet); **28 KiB** ELF (47× smaller than NativeAOT), **2.8 ms** cold start, **24/24** CI wins vs JIT & wins/ties vs NativeAOT, **97.6%** TechEmpower ASP.NET Core metrics, **247/249** MS compat + 34/34 `dotnet/sdk`, 32/32 `nativeaot`, 59/59 `TrimmingTests`, plus WASI/Browser WASM. | `C#` `Roslyn` `LLVM 20` `.NET 11` | [Docs](https://jonathanperis.dev/csharpc/) · [Repo](https://github.com/jonathanperis/csharpc) |
| **[cpnucleo](https://github.com/jonathanperis/cpnucleo)** | Full-stack **.NET 11** architecture lab comparing FastEndpoints REST & gRPC, EF Core & Dapper on PostgreSQL, OIDC PKCE (`JWKS`, `Argon2id`), Astro/TypeScript UI, SSE, and OpenTelemetry. | `.NET 11` `gRPC` `PostgreSQL` | [Lab](https://jonathanperis.dev/cpnucleo/) · [App](https://app-cpnucleo.jonathanperis.dev/) · [Repo](https://github.com/jonathanperis/cpnucleo) |
| **[fletch](https://github.com/jonathanperis/fletch)** | Native 2D/3D game & graphics engine in **Blood `0.0.22`** (`v0.1.0-beta.2`, zero-FFI pure core, 7 backends incl. Metal/Vulkan/D3D11/zero-import Wasm32 WebGPU/WebGL2, 59 statically loop-proved zero-bounds-check kernels). | `Blood` `Wasm32` `Metal/Vulkan` | [Docs & Demos](https://jonathanperis.dev/fletch/) · [Repo](https://github.com/jonathanperis/fletch) |
| **[blazor-mudblazor-starter](https://github.com/jonathanperis/blazor-mudblazor-starter)** | **.NET 10** dual-host Blazor Server + offline-capable Blazor WebAssembly sandbox with MudBlazor 9 component gallery & page samples covering state, forms, APIs, SQLite, auth, and Docker. | `.NET 10` `Blazor` `MudBlazor 9` | [Demo](https://jonathanperis.dev/blazor-mudblazor-starter/demo/) · [Guide](https://jonathanperis.dev/blazor-mudblazor-starter/docs/) · [Repo](https://github.com/jonathanperis/blazor-mudblazor-starter) |
| **[itaverso](https://github.com/jonathanperis/itaverso)** | Illustrated live isometric map of Itanhaém (2,332 tiles on Cloudflare R2) backed by an Axum/Tokio binary WebSocket server streaming live aircraft, AIS ships, weather, and tides. | `Rust` `Bevy/WASM` `Axum` | [Live](https://jonathanperis.dev/itaverso/) · [Repo](https://github.com/jonathanperis/itaverso) |
| **[super-mango-whimsy](https://github.com/jonathanperis/super-mango-whimsy)** | Playable 5-phase 3D miniature clay diorama platformer built with Three.js WebGL2, pure-TS 2.5D physics, Blender 5.3 GLBs, PBR textures, and Bun. | `Three.js` `TypeScript` `Blender` | [Play](https://jonathanperis.dev/super-mango-whimsy/) · [Repo](https://github.com/jonathanperis/super-mango-whimsy) |

Additional interactive C11/raylib & WebAssembly labs — **solar-system-simulator** ([demo](https://jonathanperis.dev/solar-system-simulator/) · [repo](https://github.com/jonathanperis/solar-system-simulator)) and **super-mango-editor** ([demo](https://jonathanperis.dev/super-mango-editor/) · [repo](https://github.com/jonathanperis/super-mango-editor)) — are live at **[jonathanperis.dev](https://jonathanperis.dev/)**.

---

<p align="center">
  <b><a href="https://jonathanperis.dev/">Portfolio →</a></b> | <b><a href="https://jonathanperis.dev/resume/">Resume →</a></b> | <b><a href="https://www.linkedin.com/in/jonathan-peris">LinkedIn →</a></b> | <b><a href="https://buymeacoffee.com/jonathanperis">Buy Me a Coffee →</a></b> | <b><a href="mailto:jperis.silva@gmail.com">Email →</a></b>
</p>

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jonathanperis/jonathanperis/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/jonathanperis/jonathanperis/output/github-contribution-grid-snake.svg" />
  <img alt="github-snake" src="https://raw.githubusercontent.com/jonathanperis/jonathanperis/output/github-contribution-grid-snake-dark.svg" width="100%" />
</picture>

---

<p align="center">
  <sub>Itanhaém, SP, Brazil · Remote (US Overlap) · <a href="https://jonathanperis.dev/">jonathanperis.dev</a></sub><br />
  <sub>Workflows/automation: <a href="LICENSE">MIT</a> · Profile &amp; content: <a href="CONTENT-LICENSE.md">All Rights Reserved</a></sub><br /><br />
  <a href="https://github.com/jonathanperis/jonathanperis/actions/workflows/main-release.yml"><img alt="Main Release" src="https://github.com/jonathanperis/jonathanperis/actions/workflows/main-release.yml/badge.svg" /></a>
  <a href="https://github.com/jonathanperis/jonathanperis/actions/workflows/codeql.yml"><img alt="CodeQL" src="https://github.com/jonathanperis/jonathanperis/actions/workflows/codeql.yml/badge.svg" /></a>
</p>
