# replit.md

## Overview

This is an enterprise-grade **Purchase Management System (ERP)** for "The Hills Rehab Chiangmai" (by Nakara Hospital Co., Ltd.). It manages the full procurement lifecycle including Purchase Requests (PR), Purchase Orders (PO), Goods Receipts (GR), Inventory Management, Accounting Integration (double-entry journals), supplier management, and dashboard analytics. The system is built as a full-stack TypeScript application with a React frontend and Express backend, using PostgreSQL for data storage.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Monorepo Structure
The project follows a three-directory monorepo pattern:
- **`client/`** — React SPA frontend
- **`server/`** — Express API backend
- **`shared/`** — Shared TypeScript types, schemas, and route definitions used by both client and server

### Frontend (`client/src/`)
- **Framework**: React with TypeScript, bundled by Vite
- **Routing**: Wouter (lightweight client-side router)
- **State/Data fetching**: TanStack React Query for server state management
- **UI Components**: shadcn/ui component library (New York style) built on Radix UI primitives
- **Styling**: Tailwind CSS with CSS variables for theming (enterprise blue theme)
- **Fonts**: Inter (body) and Outfit (display headings)
- **Forms**: React Hook Form with Zod resolvers for validation
- **Charts**: Recharts (for dashboard analytics)
- **Key custom hooks**:
  - `use-auth.ts` — Wraps Replit Auth session checking
  - `use-erp.ts` — All ERP data hooks (products, suppliers, PRs, POs, warehouses, dashboard stats)
- **Path aliases**: `@/` maps to `client/src/`, `@shared/` maps to `shared/`

### Backend (`server/`)
- **Framework**: Express.js with TypeScript, run via `tsx`
- **Database**: PostgreSQL with Drizzle ORM
- **Schema definition**: All tables defined in `shared/schema.ts` using Drizzle's `pgTable`
- **Database connection**: `server/db.ts` creates a `pg.Pool` from `DATABASE_URL` environment variable
- **Storage pattern**: `server/storage.ts` implements an `IStorage` interface with a `DatabaseStorage` class — all database operations go through this layer
- **Authentication**: Replit Auth (OpenID Connect) via `server/replit_integrations/auth/` — uses passport with OIDC strategy, sessions stored in PostgreSQL via `connect-pg-simple`
- **PDF Generation**: PDFKit for generating Purchase Order PDFs
- **API structure**: All routes defined in `server/routes.ts`, with shared route contracts in `shared/routes.ts`

### Shared Layer (`shared/`)
- **`schema.ts`** — Drizzle ORM table definitions and Zod insert schemas for: users, sessions, roles, userRoles, products, suppliers, warehouses, purchaseRequests, purchaseRequestItems, purchaseOrders, purchaseOrderItems, goodsReceipts, goodsReceiptItems, inventory, inventoryMovements, journalEntries, journalEntryLines, chartOfAccounts
- **`routes.ts`** — Typed API route contracts with Zod validation schemas for request/response
- **`models/auth.ts`** — User and session table definitions (required by Replit Auth)

### Database Schema
Uses PostgreSQL with Drizzle ORM. Key tables:
- **Auth**: `users`, `sessions` (mandatory for Replit Auth)
- **RBAC**: `roles`, `user_roles`
- **Master data**: `products`, `suppliers`, `warehouses`
- **Procurement**: `purchase_requests`, `purchase_request_items`, `purchase_orders`, `purchase_order_items`, `pr_approvals` (3-person approval tracking)
- **Inventory**: `goods_receipts`, `goods_receipt_items`, `inventory`, `inventory_movements`
- **Accounting**: `journal_entries`, `journal_entry_lines`, `chart_of_accounts`
- UUIDs are used as primary keys throughout
- Schema migrations managed via `drizzle-kit push` (no migration files, direct push to DB)

### Build System
- **Development**: `tsx server/index.ts` with Vite dev server middleware (HMR)
- **Production build**: Custom `script/build.ts` that runs Vite build for client and esbuild for server, outputting to `dist/`
- **Production start**: `node dist/index.cjs`

### Security (`server/security/`)
- **`rateLimiter.ts`** — Database-persisted login rate limiting with escalating lockout. 5 failed attempts = 5-minute lockout, each subsequent lockout doubles duration. Tracks by both IP address and username. Persists across server restarts via `login_rate_limits` table.
- **`auditLog.ts`** — Security audit logging. Records all login attempts (success/failure/blocked), logout events with IP address, user agent, and timestamps. Stored in `security_audit_log` table. Admin-only API endpoint at `/api/auth/audit-log`.
- **`headers.ts`** — Security headers middleware: X-Content-Type-Options, X-Frame-Options (DENY), X-XSS-Protection, Referrer-Policy, Permissions-Policy, CSP (environment-aware: stricter in production, permissive for Vite in dev), HSTS (production only).
- **Session security** — 8-hour session TTL, 2-hour inactivity timeout, httpOnly + secure + sameSite=strict cookies, custom session name.

### Procurement Domain Services (`server/services/`)
- **`procurement.ts`** — Enterprise-grade procurement state machine service:
  - **PR State Machine**: draft → submitted → partially_approved → approved → partially_ordered → fully_ordered → closed
  - **PO State Machine**: draft → submitted → approved → sent → partially_received → fully_received → closed
  - **PO from PR**: Transactional PO creation linked to approved PR with quantity validation, row-level locking (SELECT FOR UPDATE), and auto-cascading PR status updates
  - **Standalone PO**: Backward-compatible PO creation without PR linkage
  - **GR with 3-way matching**: Over-receipt prevention, auto PO status updates (partially_received/fully_received), inventory updates, and double-entry accounting journal entries
  - **Quantity tracking**: `orderedQuantity` on PR items tracks how much has been ordered; `receivedQuantity` on PO items tracks how much has been received
  - **Concurrency safety**: All critical operations use database transactions with row-level locking
- **`pdf.ts`** — PDFKit-based PDF generation for POs and PRs

### Key Design Decisions
1. **Shared route contracts** — Route paths, HTTP methods, and Zod schemas are defined once in `shared/routes.ts` and used by both frontend hooks and backend handlers, ensuring type safety across the stack.
2. **Storage abstraction** — All DB operations go through an `IStorage` interface, making it possible to swap implementations.
3. **Local Auth only** — Authentication uses local username/password with bcrypt hashing. Default admin `passwordpress` seeded on startup. Sessions stored in PostgreSQL.
4. **No separate migration files** — Uses `drizzle-kit push` to sync schema directly to the database.
5. **PR 3-Person Approval** — Purchase Requests require approval from 3 users with the `master_manager` role. Each Master Manager approves individually. PR moves through `draft`/`submitted` -> `partially_approved` -> `approved` (after 3rd approval). The `pr_approvals` table tracks each approval with a unique constraint on (pr_id, approver_id). Approved PRs can be downloaded as PDF with all 3 signature lines.
6. **Cybersecurity** — Login rate limiting (5 attempts = 5-min escalating lockout), security headers (CSP, HSTS, XSS, clickjacking protection), audit logging, session inactivity timeout, anti-data-theft measures (no-store cache, strict CSP, httpOnly cookies).
7. **Procurement State Machines** — PR and PO status transitions are enforced by a state machine in `server/services/procurement.ts`. Invalid transitions are rejected with specific error codes. PO creation from PR validates quantities against remaining PR item quantities and uses database transactions with row-level locking for concurrency safety. GR creation validates against PO quantities to prevent over-receipt.
8. **PR-PO-GR Quantity Tracking** — `purchase_request_items.ordered_quantity` tracks cumulative PO quantities; `purchase_order_items.received_quantity` tracks cumulative GR quantities; `purchase_order_items.pr_item_id` links each PO line to its PR source. Auto-cascading status: PR→partially_ordered/fully_ordered; PO→partially_received/fully_received.
9. **Digital Signatures for PO Approval** — When a PO is approved, it is automatically digitally signed using RSA-2048 with SHA-256 hashing. Private keys are AES-256-CBC encrypted using SESSION_SECRET as master key (required). Document hash is deterministic (no timestamps) enabling tamper detection on verification. PO is locked after signing (`lockedAt` timestamp set). Signature verification recomputes hash from current PO data and compares against stored hash + cryptographic signature validation. PDF download is restricted to approved POs only. Tables: `po_signatures` (stores signature data, hash, certificate info), `user_signing_keys` (per-user RSA keypairs). Service: `server/services/signing.ts`.

## External Dependencies

### Database
- **PostgreSQL** — Primary data store, connected via `DATABASE_URL` environment variable
- **Drizzle ORM** — Query builder and schema definition
- **connect-pg-simple** — Session storage in PostgreSQL

### Authentication
- **Local Auth** (username/password) — Handles user authentication with bcrypt password hashing. Default admin user `passwordpress` is seeded on startup. Only local username/password login is supported. Sessions stored in PostgreSQL via `connect-pg-simple`.

### Key NPM Packages
- **Express** — HTTP server
- **PDFKit** — PDF generation for Purchase Orders and Purchase Requests
- **Zod** — Runtime validation for API inputs/outputs
- **React Query** — Client-side server state management
- **shadcn/ui + Radix UI** — UI component system
- **Recharts** — Dashboard charts
- **date-fns** — Date formatting
- **bcrypt** — Password hashing (used in seed script)
- **react-hook-form** — Form state management with `@hookform/resolvers` for Zod integration

### Environment Variables Required
- `DATABASE_URL` — PostgreSQL connection string
- `SESSION_SECRET` — Secret for Express sessions