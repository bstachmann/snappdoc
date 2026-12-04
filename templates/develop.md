# Develop

> **Note for non-deployable nested components:** You may omit `develop.md` (and its entries in `README.md` and `zensical.toml`) for nested non-deployable components—such as internal Java packages or modules—that inherit their parent's toolchain, build, and test workflow with no component-specific steps.

Document how to set up a local development environment, run tests and linters, and contribute changes to this component.

> **Example:** `meter-svc` is a Python FastAPI service managed with `uv`, tested offline with `pytest` and recorded HTTP cassettes, and linted with `ruff`.

## Prerequisites & Local Setup

*(Optional — omit for non-deployable components that inherit their parent repository's toolchain and setup.)*

List required toolchains, runtimes, environment setup, and dependency installation steps for local development.

> **Example:**
>
> ```bash
> cd services/meter-svc
> uv sync --dev
> ```

## Running Locally

*(Optional — deployable components only. Omit for non-deployable components such as libraries or Java packages that cannot run standalone and are exercised through tests or their host application.)*

Show how to run this component locally for development (live reload, local or mocked dependencies).

> **Example:**
>
> ```bash
> uv run uvicorn meter_svc.main:app --reload --port 8006
> ```

## Testing & Quality Checks

Document how to run unit/integration tests (or scoped package/module tests for non-deployable components), linters, type checks, and formatting checks.

> **Example (deployable service):**
>
> ```bash
> cd services/meter-svc && uv run pytest -v && uv run ruff check
> ```
>
> **Example (non-deployable Java package):**
>
> ```bash
> ./mvnw test -Dtest="com.example.energy.tariff.**"
> ```

## Workflow & Conventions

*(Optional — omit if covered entirely by the parent's `develop.md` or `team.md`.)*

Document component-specific development workflows, test fixtures, code generation, or contribution conventions.

> **Example:**
>
> - Refresh offline smart-meter HTTP fixtures under `tests/cassettes/` rather than depending on live hardware in CI.
> - Link new requirement tests from the relevant `specs/<topic>.md` file using `*Validated by:*`.
