# <Name> (<Library|Package|Module|Micro Service|CLI|...>)

> **Alternative template (very small components):** Use this single-file template instead of the multi-file structure (`README.md`, `purpose.md`, `functionality.md`, `develop.md`, `architecture.md`) for very small components—such as internal Java/Python/TypeScript packages, small utility libraries, or tiny standalone helpers—where splitting documentation across multiple files would add overhead without value.
>
> **How to use:** Copy this file as `<component>/README.md` (or `<component>.md` inside a grouping folder), replace the blockquote (`> **Example:**`) examples with your content, and **omit any optional section that does not apply** (especially deployable-only sections for non-deployable packages or libraries). Link this file from the parent's `README.md` (**Components** table). When the file grows past ~150–200 lines or needs dedicated `api.md`, `db.md`, `operate.md`, `specs/`, `runbooks/`, or `arc42.md` pages, split it into the standard multi-file structure.

Summarize what this component does, its role in the parent system, and whether it is deployable on its own or packaged inside a host component (max 2–3 sentences).

> **Example:** The Tariff package (`com.example.energy.tariff`) calculates hourly electricity import costs and feed-in credits from spot-price schedules. It is a non-deployable Java package compiled into `controller-svc` with no standalone runtime or persistence.

## Purpose & Context

List 2–3 concise goals (and any component-specific constraints beyond the parent). Optionally include a compact C4-styled Mermaid `flowchart TB` (`layout: elk`) diagram showing the enclosing host/parent component and immediate callers or collaborators—or list the interactions as bullets if a diagram would be overkill.

> **Example:**
>
> - **Deterministic cost estimation:** Compute charging window costs with exact `BigDecimal` arithmetic and zero external I/O.
> - **Constraint:** Must stay dependency-free beyond the JDK so it can be reused by both `controller-svc` and offline simulations ([Parent Constraints](../../purpose.md#constraints)).
>
> ```mermaid
> ---
> config:
>   layout: elk
> ---
> flowchart TB
>     subgraph controller_svc["Surplus Controller [Container]"]
>         planner["Charging<br/>Planner<br/><small>[Component]</small>"]:::c4Component
>         tariff["Tariff<br/>Package<br/><small>[Component]</small>"]:::c4Component
>     end
>     planner -->|"Requests<br/>window cost"| tariff
>
>     classDef c4Component fill:#5b9bd5,stroke:#3c73a8,color:#ffffff
>     classDef c4Boundary fill:none,stroke:#6e7681,stroke-width:1.5px,stroke-dasharray:6 4
>     class controller_svc c4Boundary
> ```

## Quick Start

*(Optional — omit this entire section for purely internal non-deployable components with no direct consumer entry point.)*

### Setup

*(Optional — deployable components or installable libraries only. Omit for non-deployable internal packages or modules that require no standalone setup or installation; when omitted, place usage examples directly under `## Quick Start`.)*

List minimal prerequisites, installation, configuration, or startup steps.

> **Example (installable library):** Add `com.example.energy:tariff-calc:1.2.0` as a Maven/Gradle dependency.
>
> **Example (tiny deployable CLI):** Set `TARIFF_FEED_URL` in `.env` and run `docker compose up -d tariff-sync`.

### Usage

Show a minimal example of how to import, call, or run this component.

> **Example:**
>
> ```java
> TariffCalculator calc = new TariffCalculator(schedule);
> Money cost = calc.estimateCost(windowStart, windowEnd, kwh);
> ```

## Functionality

List the primary use cases, key domain objects *(optional)*, and any component-specific non-functional requirements *(optional — omit if covered by the parent)*.

> **Example:**
>
> - **Estimate Charging Cost:** Calculates total import cost or export credit for a given time interval and energy profile.
> - **Find Cheapest Window:** Selects the contiguous charging slot within a deadline that minimizes net cost.
> - **Domain Object — `TariffSlot`:** Immutable half-hour or hourly price entry with UTC interval and price per kWh.
> - **NFR — Thread Safety:** All public types are immutable and safe for concurrent reads across scheduler threads.

## Interface

*(Optional — omit if this component exposes no public library/package API, HTTP endpoints, events, UI, or owned persistence. Split into dedicated `api.md`, `events.md`, `ui.md`, or `db.md` files if this section grows large.)*

Summarize the public interface (exported classes/functions, endpoints, events, or tables) and error semantics.

| Operation / Entry Point | Input / Output | Description & Errors |
| :--- | :--- | :--- |

> **Example:**
>
> | Operation / Entry Point | Input / Output | Description & Errors |
> | :--- | :--- | :--- |
> | `TariffCalculator.estimateCost(...)` | `(Instant, Instant, BigDecimal)` → `Money` | Computes interval cost; throws `IncompleteScheduleException` if any slot is missing. |
> | `TariffCalculator.cheapestWindow(...)` | `(Duration, Instant)` → `TimeWindow` | Returns lowest-cost slot before deadline; throws `IllegalArgumentException` if duration exceeds window. |

## Architecture

Briefly explain the solution strategy and link the key source files or classes. Include **Runtime**, **Deployment**, **Concepts**, **Risks**, or **Decisions** sub-bullets only where relevant.

> **Example:**
>
> Pure functional calculation over sorted, non-overlapping `TariffSlot` intervals; no I/O, caching, or mutable state.
>
> - **Key implementations:** [`TariffCalculator.java`](src/main/java/com/example/energy/tariff/TariffCalculator.java) (cost and window algorithms), [`TariffSlot.java`](src/main/java/com/example/energy/tariff/TariffSlot.java) (immutable value object).
> - **Decision — `BigDecimal` over `double`:** Prevents floating-point rounding drift when reconciling invoices.

*(Optional — deployable components only)* Describe how and where this component is deployed. Omit for non-deployable packages or libraries packaged into a host component.

## Develop

*(Optional — omit this entire section if the component inherits all toolchain, setup, build, and test workflows from its parent's `develop.md` without component-specific commands.)*

Document only component-specific prerequisites *(optional)*, local run commands *(optional — deployable components only)*, or scoped test/lint commands.

> **Example:** Inherits the Maven toolchain from [`controller-svc`](../../develop.md). Run scoped unit tests with:
>
> ```bash
> ./mvnw test -Dtest="com.example.energy.tariff.**"
> ```

## Operate

*(Optional — deployable components only. Omit for non-deployable libraries, packages, or modules without standalone runtime operations.)*

List essential runtime configuration/secrets, lifecycle commands, health checks, and troubleshooting hints.

> **Example:** Configured via `TARIFF_FEED_URL` (required) and `SYNC_INTERVAL_MINUTES` (default `60`). Check `journalctl -u tariff-sync` if prices stop updating.

## References

*(Optional — omit if none.)* Link parent documentation (such as [Team](../../team.md), [Emergency](../../emergency.md), or [Architecture](../../architecture.md)) and any component-specific detail files (`specs/`, `adr/`) without duplicating them.

> **Example:** Owned by the Energy Platform Team ([Component Ownership](../../team.md#component-ownership)); detailed edge cases in [Tariff Calculation Spec](specs/tariff-calculation.md).
