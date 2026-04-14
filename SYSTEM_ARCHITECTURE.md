# Customermates CRM: System Design and Architecture

This document outlines the high-level system design, architecture, workflows, and core concepts of the Customermates open-source CRM application.

## 1. System Architecture

The application is built using a modern, full-stack TypeScript architecture centered around Next.js.

*   **Framework:** Next.js (App Router). Capable of being deployed via Vercel (Cloud) or self-hosted via Docker Compose.
*   **Database:** PostgreSQL, accessed via the Prisma ORM.
*   **Dependency Injection:** InversifyJS is used extensively to manage dependencies and bind abstract repositories/services to their concrete implementations. The global container is configured in `core/dependency-injection/container.ts`.
*   **Authentication:** Better Auth is integrated for user authentication. It supports email/password and social logins (Google, Azure AD). Configuration is located in `core/auth/better-auth.ts`.
*   **State Management (Frontend):** MobX is used with React to provide reactive, class-based stores. These stores manage various parts of the application state (e.g., Modals, Cards, Widgets, Entities). The root store is configured in `core/stores/root.store.ts`.
*   **Internationalization (i18n):** Managed using `next-intl`.
*   **Styling:** TailwindCSS alongside HeroUI for component design.

## 2. Core Design Patterns

The backend architecture heavily relies on clean architecture principles to decouple HTTP transport, business logic, and database access.

*   **Interactor Pattern (Use Cases):** Business logic is decoupled from HTTP handlers and UI components into Interactors (e.g., `CreateContactInteractor`, `GetContactsInteractor`). Interactors implement an `invoke()` method to validate input, perform business logic, and delegate to repositories.
*   **Repository Pattern:** Database interactions are abstracted using repository interfaces (e.g., `GetContactsRepo`), which are implemented using Prisma (e.g., `PrismaContactRepo`). This allows the underlying database logic to be swapped or mocked.
*   **Decorator Pattern:** Decorators are used extensively to enforce cross-cutting concerns:
    *   `@TentantInteractor`: Enforces tenant scope and Role-Based Access Control (RBAC).
    *   `@Transaction`: Wraps repository operations in Prisma database transactions.
    *   `@Enforce`: Validates interactor inputs against Zod schemas.
*   **Tenant Context:** The application uses `node:async_hooks` (`AsyncLocalStorage`) to implicitly pass the tenant/user context (`core/decorators/tenant-context.ts`) across interactors and repositories without requiring explicit prop-drilling.

## 3. Key Workflows

### API Flow
1.  **API Route (`app/api/v1/...`)**: Receives an HTTP request (REST or MCP).
2.  **Interactor Execution**: The route handler retrieves the appropriate interactor from the dependency injection container and calls `invoke(data)`.
3.  **Decorator Interception**: Decorators like `@TentantInteractor` intercept the call to check the active user's permissions and set the tenant scope using `AsyncLocalStorage`.
4.  **Validation**: The `@Enforce` decorator validates the input data against predefined Zod schemas.
5.  **Business Logic & Repository**: The interactor coordinates the core logic and delegates database queries/mutations to the repository (e.g., `PrismaContactRepo`).
6.  **Response**: The result is serialized and returned to the client as a JSON response.

### Authentication Flow
1.  **Session Management**: Better Auth handles login sessions, social OAuth callbacks, and token issuance (`app/api/auth/[...all]/route.ts`).
2.  **Tenant Assignment**: Custom Better Auth database hooks intercept user creation to automatically inject tenant (`companyId`) context if the user registered via an invite token.

### MCP (Model Context Protocol) Flow
1.  **Endpoint**: The `/api/v1/mcp` endpoint serves as an MCP server using `mcp-handler`.
2.  **AI Agents**: AI Agents can interact with the API using structured tools (defined in `features/mcp-tools/...`). This allows Large Language Models (LLMs) to perform actions like batch-creating records, updating widget filters, or fetching configurations securely.

## 4. Application Features & Domain Logic

The application logic is organized by feature domains inside the `features/` directory:

*   **Entities:** Core CRM entities include Contacts, Organizations, Deals, Services, and Tasks. Each has its own module for CRUD operations and webhooks.
*   **Widgets & Dashboards:** Logic for dynamically filtering, grouping, aggregating, and displaying entity metrics (table, kanban, and chart widgets) on the user's dashboard.
*   **Webhooks:** An event-driven architecture allowing external integrations to subscribe to entity events (e.g., `contactCreated`, `dealUpdated`). Managed via `features/webhook`.
*   **Custom Columns:** Users can define custom fields (plain text, dates, currency, single select, etc.) for entities, supported dynamically by the schema.
*   **Role-Based Access Control (RBAC):** Read, write, and delete capabilities are defined per user role and enforced programmatically by the `@TentantInteractor` decorator.
*   **OpenAPI:** OpenAPI specifications are automatically generated based on the Zod validation schemas and Interactor definitions.

## 5. Development and Deployment Models

*   **Cloud / Managed (`ee/` directory):** Supports managed deployment (e.g., Vercel) with an external PostgreSQL database. Includes enterprise features such as billing integration (LemonSqueezy), audit logging, and managed AI Agent provisioning.
*   **Self-Hosting:** Users can deploy the application on their own infrastructure using `docker-compose.yml`, which orchestrates the Next.js server and PostgreSQL container. Setup and lifecycle scripts are provided in the `scripts/` directory (e.g., `selfhost-setup.sh`).
