# <Name> (<Micro Service|Web UI|Library|Package|...>)

Summarize what this component does, its role in the system, and whether it is deployable on its own or packaged inside a host component (max 2–3 sentences). Omit low-level details such as ports or database names; reference other modules by their technical name (e.g., `controller-svc`).

> **Example:** The Meter Service (`meter-svc`) polls real-time grid power from a local smart meter and caches 1-minute snapshots in PostgreSQL. It is a standalone deployable microservice exposing grid consumption to `controller-svc` and `web-ui`, and diagnostics to `troubleshooting-svc`.

*(Optional, deployable system root only)* If the system has an [Emergency](emergency.md) page, link it in a prominent callout directly below the summary.

> **Example:** 🚨 **Emergency?** Follow [Emergency](emergency.md).

## System Context

Include the shared System Context diagram from `purpose.md` using a `pymdownx.snippets` directive (`--8<-- "<component-path>/purpose.md:system-context"`) on its own line so Overview and Purpose stay in sync from a single source.

> **Example:** `--8<-- "services/meter-svc/purpose.md:system-context"`

## Quick Start

*(Optional — omit this entire section for purely internal non-deployable components that have no direct consumer setup or usage entry point.)*

### Setup

*(Optional — deployable components or installable libraries only. Omit for non-deployable components such as internal Java packages or in-repo modules that require no standalone setup or installation; when omitted, place usage examples directly under `## Quick Start`.)*

List the minimal prerequisites, secrets, configuration, and startup or installation steps to get this component installed or running.

> **Example (deployable service):**
>
> 1. Create `secrets/meter_db_password.txt` (`chmod 600`) and set `METER_URL` in `.env`.
> 2. Start with `podman-compose up --build -d postgres meter-svc`.

### Usage

Show how to call, import, or use this component (minimal HTTP/CLI commands for deployable components, or code import/invocation snippets for libraries and packages).

> **Example (deployable service):**
>
> ```bash
> curl -s http://localhost:8006/api/v1/status | jq
> ```
>
> **Example (non-deployable library/package):**
>
> ```java
> TariffCalculator calc = new TariffCalculator(schedule);
> Money cost = calc.estimateCost(windowStart, windowEnd, kwh);
> ```

## Components

*(Optional)* For a system root or grouping directory, list each nested component that has its own documentation (either a multi-file `<component>/README.md` or a single-file `<component>.md` / `<component>/README.md`), indicating its type and whether it is deployable or non-deployable, with a one-line purpose and notes such as deployment order or host component. Omit this section for leaf components. Owners are listed in [Team](team.md#component-ownership), not here.

| Component | Type | Purpose | Notes |
| :--- | :--- | :--- | :--- |

> **Example:**
>
> | Component | Type | Purpose | Notes |
> | :--- | :--- | :--- | :--- |
> | [`meter-svc`](services/meter-svc/README.md) | Microservice *(deployable)* | Caches smart-meter grid power readings. | Deploy before `controller-svc`. |
> | [`controller-svc`](services/controller-svc/README.md) | Microservice *(deployable)* | Adjusts EV charging to solar surplus. | — |
> | [`tariff`](packages/tariff/README.md) | Java package *(non-deployable)* | Calculates time-of-use energy tariffs. | Bundled into `controller-svc`; uses single-file template. |

## Documentation

Include only the sections that apply to this component (omit optional files—and their links below—rather than creating empty or "not applicable" placeholders). For very small components, use the [Single-File Template](single-file.md) as a compact alternative to this multi-file layout:

- [Purpose](purpose.md) — Purpose, goals, system context, and *(optional)* constraints.
- [Functionality](functionality.md) — Use cases, *(optional)* domain objects, and *(optional)* non-functional requirements.
- [API](api.md) — *(optional)* Exposed REST/HTTP/CLI endpoints or public library/package interfaces (omit if none).
- [Events](events.md) — *(optional)* Produced and consumed asynchronous events (omit if none).
- [UI](ui.md) — *(optional)* User interfaces, views, and controls (omit for headless services and non-deployable libraries/packages).
- [Database](db.md) — *(optional)* Owned database schema, migrations, and retention (omit if stateless or no owned tables).
- [Operate](operate.md) — *(optional, deployable components only)* Runtime configuration, access, lifecycle, monitoring, maintenance, troubleshooting, and runbooks (omit for non-deployable libraries and packages).
- [Emergency](emergency.md) — *(optional, deployable system root)* Emergency procedures, contacts, escalation, and vendor support.
- [Develop](develop.md) — Local development setup, tests, linters, and contributor workflows *(optional for nested non-deployable components that inherit all setup, build, and test workflows from their parent)*.
- [Architecture](architecture.md) — Solution strategy, components, runtime, *(optional)* deployment, concepts, risks, and decisions *(optional single-page arc42 view: [arc42](arc42.md))*.
- [Compliance](compliance.md) — *(optional)* Applicable policies, requirement traceability, exceptions, and audit evidence.
- [Stakeholders](stakeholders.md) — *(optional)* Stakeholders and integration partners, contacts, outage impact, and change coordination.
- [Team](team.md) — *(optional, system root)* Roles, responsibilities, component ownership, duty roles, and way of working.
- [Legacy Systems](legacy.md) — *(optional)* Decommissioned predecessor systems and their archived data.
- [Glossary](glossary.md) — *(optional)* Domain and technical terms (omit if none).

*(Optional)* Detailed material lives as small single-topic files in subdirectories and is linked beneath the sections above: specifications in [`specs/`](specs/), runbooks in [`runbooks/`](runbooks/) (from [Operate](operate.md#runbooks)), concepts in [`concepts/`](concepts/) and decision records in [`adr/`](adr/) (both from [Architecture](architecture.md)).

> **Example:** Detailed specifications live under [`specs/`](specs/) ([Status Caching](specs/status-caching.md), [API Contracts](specs/api-contracts.md)).
