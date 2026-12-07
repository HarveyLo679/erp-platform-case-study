**English** | [繁體中文](README.zh-TW.md)

# ERP Platform

ERP Platform is a multi-tenant, modular, subscription-based ERP web application for small and medium-sized businesses. In the isolated environment, expenses can be created, submitted and approved, and the print page can be viewed. Formal posting is not enabled, end-to-end acceptance is incomplete, and the project is paused.

> This repo is a case study only and **contains no source code** (proprietary software).

## Main study: can an ORM preserve the database security settings?

**Question**: when the ERP database is rebuilt from an ORM's schema definitions, are tenant isolation (forced row-level security and policies) and per-table grants preserved? If the ORM owns the schema, CI, new environments and disaster recovery rebuild the database from the ORM's migration history, and settings missing from that history are missing from the rebuilt database.

**Method**: We used handwritten SQL to create a baseline PostgreSQL database covering eleven categories of DDL examined in the experiment (row-level security, policies, per-table grants, triggers, CHECK constraints, composite primary and foreign keys, column comments, partial indexes and others). Four ORMs (Prisma 6.19.3, Drizzle ORM 0.38.4, MikroORM 6.6.16, TypeORM 0.3.31) each rebuilt the same schema from their own schema definitions into a separate database, and the same script then counted the objects in each category.

**Results and decision**:

| Category | Hand-written SQL | Prisma | Drizzle | MikroORM | TypeORM |
|---|---|---|---|---|---|
| Tables with row-level security enabled | 5 | 0 | 5 | 0 | 0 |
| Tables with forced row-level security | 5 | 0 | 0 | 0 | 0 |
| Policies | 5 | 0 | 5 | 0 | 0 |
| Per-table grants | 6 | 0 | 0 | 0 | 0 |

Under the tested versions and settings, none of the four rebuilds preserved forced row-level security or per-table grants. Drizzle kept row-level security enabled and the policies, but without FORCE the table owner is not bound by row-level security. In addition, when migration status was checked against a database that already had these security settings, one tool reported migrations as up to date, although its migration history did not cover those settings.

Accordingly, schema and permissions stay in hand-written SQL migrations, and the ORM is used only for typed queries; replacing the ORM affects only the query layer, not the data or the DDL. Drizzle was later chosen for the query layer, based on a separate retest of query paths.

**Limitations**: the conclusion applies to the versions, rebuild method and ERP-specific settings tested at the time. It evaluates the architecture option "the ORM owns the schema", not the overall quality of each ORM; none of them is designed to manage security DDL. Product-level verification reached expense operations in the isolated environment; full end-to-end acceptance is not done.

## Background and requirements

- **Problem domain:** small businesses that can only use a generic off-the-shelf ERP. The interface must be usable by people without accounting training. Pricing is per-seat tiers, and customers select the modules they need.
- **Data isolation:** data must not leak between tenants. The project treats cross-tenant leakage as the one defect that cannot be undone.
- **Ledger correctness:** the legal ledger must be append-only, and every entry must balance.
- **Modular subscription:** modules can be added or dropped, with module dependencies enforced.
- **Authorization and approval:** access depends on position, scope and data sensitivity; expenses go through a multi-step approval workflow.

## ERP design

- **Layers:** a platform core (tenants, identity and organization, authorization, subscriptions, audit, notifications and files); a shared business core that cannot be unsubscribed (approval engine, general ledger); business modules that customers add or drop; and country-specific rules on top (the first is Taiwan). Module dependencies are enforced by the subscription system.
- **Organization and authorization:** a position only provides defaults. What a person can see and do is decided by capabilities, data scope and sensitivity classification together. The owner is not an all-powerful role; the company selects who is responsible for each area, and the system applies a safe role and scope.
- **Expense approval workflow:** a returned expense can be edited and resubmitted, and a rejected one is closed. After approval it is tracked through payment, posting and bank reconciliation.
- **Ledger input:** users do not select accounts. They choose an expense category, and a mapping layer converts it into accounts.
- **Money:** amounts are stored as integers in the currency's smallest unit, with each currency's number of decimals looked up from a table.
- **Rules from the old system:** each rule is classified as generic, parameterizable, or specific to one organization; the last kind is not carried over.

## Architecture

```mermaid
flowchart LR
  user["Browser users"] --> web
  subgraph app["Application"]
    web["Web app<br/>UI only"] --> uc["Application layer<br/>use cases, transactions,<br/>authorization"]
    worker["Background worker<br/>event delivery, scheduled jobs"] --> uc
    uc --> dom["Domain<br/>ledger, expenses, organization,<br/>authorization, subscriptions"]
  end
  uc --> dbp["Data access<br/>tenant set per transaction"]
  dbp --> pg[("PostgreSQL<br/>row-level security per tenant,<br/>append-only ledger")]
```

- The domain layer imports nothing; the web app and worker are thin shells. A dependency checker fails the build when the direction is violated.
- The tenant is set inside each transaction. The few operations that must cross tenants or act as another identity (ledger posting, event delivery, sign-in identity lookup, notifications) each have their own entry point and database role.
- Events are written in the same transaction as the business data and delivered by a background worker. Handlers must be idempotent and have a "same event delivered twice" test; permanent failures go to a dead-letter queue.

| Layer | Technology |
|---|---|
| Language / runtime | TypeScript, Node.js 24 |
| Frontend | Next.js, React, Tailwind CSS, Radix UI components |
| Database | PostgreSQL; handwritten SQL migrations (dbmate); Drizzle as a typed query layer only |
| Code layout | pnpm workspace: web app, background worker, and domain / application / data access / event contract packages |
| Checks | Node's built-in test runner, ESLint, Prettier, dependency-cruiser, DB-level test scripts, GitHub Actions, Docker |

## Key decisions

### 1. Tenant isolation: one shared database, enforced by the database

- **Decision**: all customers share one database. Isolation is enforced by row-level security (forced, with write checks), a runtime role that does not own tables and cannot bypass the policies, and a tenant set inside each transaction. An automated schema check fails the build if a table lacks any of these.
- **Alternatives**: a dedicated database per customer (kept as a later option); customer self-hosting (excluded from the first version); for the background worker that must read across tenants, a role that bypasses row-level security (rejected).
- **Rationale**: per-seat pricing for small customers does not cover dedicated infrastructure, and operating complexity must stay low for a small team. A table missing its policy fails the build instead of exposing data.
- **Cost**: the worker that delivers events across tenants needs its own narrow role and decision record, and every new table must pass the schema check.

### 2. Schema and permissions in SQL; the ORM only runs queries

- **Decision**: migrations are handwritten SQL and the only source of truth for tables, row-level security and grants. The ORM only builds typed queries.
- **Alternatives and rationale**: letting an ORM own the schema; see the main study above for the method and results.
- **Cost**: no generated migrations; the decision record notes that replacing the ORM would still require rewriting the query layer.

### 3. The general ledger is append-only, written through one restricted entry

- **Decision**: the runtime role can only read the legal ledger. Entries are created through one restricted posting function, called by a dedicated role when a business event arrives. The database rejects unbalanced debit and credit entries at commit and blocks TRUNCATE, even for the table owner. Drafts, posting requests and ledger entries are three different kinds of data.
- **Alternatives**: letting the runtime role insert into the ledger tables directly; keeping editable drafts inside the ledger.
- **Rationale**: the rule is stated as what must never be possible and is enforced by database permissions and triggers rather than application code. Review found two blocking contradictions in the first version of the rule; they were fixed before adoption.
- **Cost**: every posting path must go through the single entry and its dedicated roles, which adds roles to maintain and review.

### 4. Negative tests for key architecture rules

- **Decision**: formatting, lint and type checking run as ordinary checks. Key architecture rules also have negative tests: each test prepares a deliberate violation that the checker is expected to reject. If the checker rejects it, the negative test passes; if the checker misses it, the negative test fails and so does CI. Examples: tenant isolation in the schema, module boundaries in the code, and the ledger's balance and append-only guards in the database.
- **Alternatives**: written rules enforced by review only.
- **Rationale**: a check that has never failed may pass for the wrong reason; one early check turned out to compare something that was always true.
- **Cost**: more CI steps and deliberate-violation test cases to maintain.

## Development and verification

- Development rules and architecture decision records (ADRs) precede implementation. Agents read them, and the module's work log, before changing code.
- Key design rules are enforced by automated checks, including the deliberate-violation tests described in decision 4.
- AI coding agents implement and review. Each batch of work has its own folder: the author agent writes the log and handoff, and a different agent writes the review. Work happens on short-lived branches, and agents cannot push to the main branch or force-push.
- After a review by a non-author agent passes, the project lead decides whether to merge. Review has found defects in the first versions of the tenant-isolation example and of the ledger rules, and both were revised.

## Results and current status

In the isolated environment, an expense can be created, submitted and approved, and its print page viewed. Formal posting is not enabled, full end-to-end acceptance is not complete, and the project is paused.

**Merged, not enabled**
- Formal posting to the ledger, go-live, and any use beyond demo data are not enabled.

**Not done**
- Not deployed to production.
- A parallel run against the existing system and use with real company data were not allowed.
- Sign-in uses seeded test accounts; real identity handling was not built.
- Pages for bank reconciliation, organization structure, authorization settings and profit and loss exist but were not accepted end to end.

**Technical details**
- Database-level test scripts exist for the ledger, expenses, organization structure, the people directory, module subscriptions and expense-to-ledger posting.
- Local result at the time (early November 2026): the full local test run had 52 passed, 0 failed and 18 skipped as standard.

## Author contribution

The author posed the research question for the ORM experiment and asked for the comparison to be extended to four ORMs; defined the business rules, approved the architecture proposals, and made the merge and acceptance decisions. AI coding agents assisted with design, implementation, documentation and review. Each batch of work came with a manual acceptance procedure, run by the author.

## Screenshots

### New expense claim

![New expense claim with sample line items](screenshots/01-expense-form.jpg)

### Approval status after submission

![The same demo expense claim shown as under review](screenshots/02-expense-approval.jpg)
