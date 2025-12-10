---
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8]
inputDocuments:
  - docs/prd.md
  - docs/ux-design-specification.md
workflowType: 'architecture'
lastStep: 8
status: 'complete'
completedAt: '2025-12-10'
project_name: 'todo-bmad'
user_name: 'Dave'
date: '2025-12-10'
---

# Architecture Decision Document

_This document builds collaboratively through step-by-step discovery. Sections are appended as we work through each architectural decision together._

## Project Context Analysis

### Requirements Overview

**Functional Requirements:**
33 requirements across 6 domains:
- **Work Order Management (FR1-FR9):** Full CRUD with job types (hourly/fixed), due dates, customer info, filtering by status and technician
- **Checklist Management (FR10-FR14):** Add/edit/remove checklist items, tech can mark complete, progress visibility
- **Assignment (FR15-FR18):** Assign/reassign/unassign technicians, tech-filtered views
- **Status Workflow (FR19-FR22):** Four-state workflow (Unassigned → Assigned → In Progress → Complete)
- **Time & Completion Tracking (FR23-FR27):** Hours logging for hourly jobs, completion notes, invoice-ready identification
- **User & Role Management (FR28-FR31):** Multiple tech profiles, role switching, role-based views
- **Dashboard (FR32-FR33):** Summary counts by status, at-a-glance job overview

**Non-Functional Requirements:**
- **Performance:** < 3s page load, < 500ms API response, < 300ms perceived navigation
- **Reliability:** Zero data loss, atomic operations, graceful error handling
- **Usability:** Mobile-first (375px+), touch-only completable, visual feedback on all actions
- **Accessibility:** WCAG AA (semantic HTML, contrast ratios, keyboard navigation)
- **Development Quality:** TDD, no failing commits, TypeScript strict, ESLint compliance

**Scale & Complexity:**
- Primary domain: Full-stack web application
- Complexity level: Low
- Estimated architectural components: ~15-20 (API routes, React components, database models)

### Technical Constraints & Dependencies

**Framework Constraints (from PRD):**
- Next.js 14+ with App Router (Server Components + Client Components)
- SQLite + Prisma ORM for persistence
- Tailwind CSS + shadcn/ui for design system
- TypeScript strict mode required

**Explicit Exclusions for MVP:**
- No real user authentication (role switching only)
- No real-time updates (manual refresh)
- No offline mode
- No photo attachments
- No push notifications

### Cross-Cutting Concerns Identified

1. **Role-based UI filtering** - Dispatcher sees all, Technician sees only assigned
2. **Optimistic updates** - UI responds immediately, syncs with server
3. **Form validation** - Inline validation with immediate feedback
4. **Loading states** - Skeleton screens, inline spinners
5. **Error handling** - Graceful network failures, retry options
6. **Responsive layouts** - Mobile-first with tablet/desktop breakpoints

## Starter Template Evaluation

### Primary Technology Domain

Full-stack web application (Next.js monolith with embedded API routes and SQLite database)

### Starter Options Considered

| Option | Assessment |
|--------|------------|
| **create-next-app** | Official Next.js starter with TypeScript, Tailwind, ESLint, App Router. Minimal, well-maintained, aligns with PRD specifications. |
| **create-t3-app** | Full-stack typesafe starter with tRPC, Prisma, NextAuth. Overkill for MVP - adds unnecessary complexity (tRPC, auth) when simple API routes suffice. |
| **Custom/Manual** | Full control but unnecessary setup overhead for well-defined requirements. |

### Selected Starter: create-next-app

**Rationale for Selection:**
- Official Next.js path ensures compatibility and latest features
- Minimal baseline allows adding exactly what's needed (Prisma, shadcn/ui)
- Avoids T3's tRPC abstraction - direct API routes are simpler for this MVP scope
- PRD explicitly specifies Next.js 14+, which create-next-app targets directly

**Initialization Command:**

```bash
npx create-next-app@latest todo-bmad --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
```

**Post-Initialization Setup:**

```bash
# Add shadcn/ui
npx shadcn@latest init

# Add Prisma with SQLite
npm install prisma --save-dev
npm install @prisma/client
npx prisma init --datasource-provider sqlite
```

### Architectural Decisions Provided by Starter

**Language & Runtime:**
- TypeScript with strict mode configuration
- Node.js 20.9+ required

**Styling Solution:**
- Tailwind CSS pre-configured
- PostCSS processing included
- shadcn/ui added post-init (copy-paste components, full ownership)

**Build Tooling:**
- Turbopack for development (fast refresh)
- Next.js optimized production builds
- Automatic code splitting

**Testing Framework:**
- Not included in starter - will configure in architecture decisions

**Code Organization:**
- `/src` directory enabled for cleaner separation
- `/app` router structure for pages and API routes
- `@/*` import alias for clean imports

**Development Experience:**
- Fast Refresh with Turbopack
- TypeScript error checking in IDE
- ESLint for code quality
- Tailwind IntelliSense support

**Note:** Project initialization using this command should be the first implementation story.

## Core Architectural Decisions

### Decision Priority Analysis

**Critical Decisions (Block Implementation):**
- Data validation strategy (Zod + Prisma)
- API design pattern (Server Actions)
- Testing framework (Vitest + Testing Library)

**Important Decisions (Shape Architecture):**
- State management approach (Server Components + React Context)
- Form handling (React Hook Form + Zod)
- Role switching mechanism (React Context + localStorage)

**Deferred Decisions (Post-MVP):**
- Production deployment strategy (local demo for MVP)
- Caching strategy (not needed for demo scale)
- Real authentication (Phase 2)

### Data Architecture

**Database: SQLite + Prisma ORM** (from PRD)
- Version: Prisma ^6.x (latest)
- Local file-based database at `prisma/dev.db`
- Migration-based schema management
- Type-safe database client

**Data Validation: Zod ^4.x + Prisma**
- Zod schemas for API input validation (runtime type checking)
- Prisma constraints for database-level validation
- Shared type inference between Zod and TypeScript
- Rationale: UX spec requires inline validation with immediate feedback - Zod provides better error messages than database-level validation alone

**Prisma Client Singleton Pattern:**
```typescript
// src/lib/db.ts
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

export const prisma = globalForPrisma.prisma ?? new PrismaClient();

if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma;
```

### Authentication & Security

**MVP Approach: Role Switching (No Real Auth)**
- No user authentication for MVP (per PRD exclusions)
- Role switching via React Context + localStorage
- Persists selected role/technician across browser sessions
- Clean URLs (no role parameters exposed)

**Role Context Structure:**
```typescript
type Role = 'dispatcher' | 'technician';
type RoleContext = {
  role: Role;
  technicianId: string | null; // null when dispatcher
  setRole: (role: Role, techId?: string) => void;
};
```

**Security Considerations:**
- No sensitive data in MVP (demo data only)
- API routes validate role context for filtering
- No CORS configuration needed (same-origin)

### API & Communication Patterns

**Primary Pattern: Next.js Server Actions**
- Direct function calls from Client Components
- No separate API routes needed for CRUD operations
- Built-in error handling and loading states
- Progressive enhancement support

**Rationale:**
- Simpler than REST routes for this MVP scope
- Reduces boilerplate (no fetch calls, response parsing)
- Better TypeScript integration (type-safe function calls)
- Aligns with Next.js 14+ recommended patterns

**Server Action Structure:**
```typescript
// src/actions/work-orders.ts
'use server'

import { prisma } from '@/lib/db';
import { workOrderSchema } from '@/lib/schemas';

export async function createWorkOrder(data: unknown) {
  const validated = workOrderSchema.parse(data);
  return prisma.workOrder.create({ data: validated });
}
```

**Error Handling Standard:**
- Zod validation errors returned as structured objects
- Database errors caught and returned as user-friendly messages
- No unhandled exceptions reaching the client

### Frontend Architecture

**State Management: Server Components + React Context**
- Server Components for data fetching (work orders, technicians)
- React Context for UI state only (current role, selected technician)
- No external state libraries (Redux, Zustand) needed
- Rationale: Server Components eliminate most client state needs

**Form Handling: React Hook Form + Zod**
- React Hook Form for form state and validation UX
- Zod schemas shared between client validation and server actions
- Inline validation with immediate feedback (per UX spec)
- Optimistic UI updates where appropriate

**Component Architecture:**
- Server Components as default (data fetching)
- Client Components only where interactivity required
- shadcn/ui components customized for touch targets (44px minimum)
- Colocation: components near their routes

**Routing Strategy:**
- App Router with file-based routing
- Simple routes with role-based filtering (no route groups)
- Role filtering via RoleContext, not route separation

### Testing Strategy

**Testing Framework: Vitest + React Testing Library**
- Vitest ^2.x for test runner (fast, Vite-native)
- React Testing Library ^16.x for component testing
- @testing-library/user-event for interaction simulation

**Installation:**
```bash
npm install -D vitest @vitejs/plugin-react jsdom @testing-library/react @testing-library/dom @testing-library/user-event vite-tsconfig-paths
```

**Testing Approach: Unit + Integration Focus**
- Unit tests for Zod schemas and utility functions
- Integration tests for Server Actions (database operations)
- Component tests for interactive Client Components
- E2E tests deferred (Playwright for Phase 2)

**TDD Workflow:**
1. Write failing test for new functionality
2. Implement minimum code to pass
3. Refactor with tests green
4. No commits with failing tests (CI gate)

**Test File Organization:**
```
__tests__/               # Tests mirror src structure
  actions/
  components/
  lib/
src/
  actions/
  components/
  lib/
```

### Infrastructure & Deployment

**MVP: Local Development Only**
- SQLite file-based database (no external DB setup)
- `npm run dev` for local development
- Demo runs on localhost:3000
- Rationale: Production deployment adds complexity without demo value

**Deferred for Post-MVP:**
- Vercel deployment (requires Turso or Postgres for production SQLite)
- CI/CD pipeline setup
- Environment configuration management

**Development Scripts:**
```json
{
  "dev": "next dev --turbopack",
  "build": "next build",
  "test": "vitest",
  "test:watch": "vitest --watch",
  "lint": "next lint",
  "db:push": "prisma db push",
  "db:studio": "prisma studio"
}
```

### Decision Impact Analysis

**Implementation Sequence:**
1. Project initialization (create-next-app + Prisma + shadcn)
2. Database schema and seed data
3. Server Actions for CRUD operations
4. Role context and switching UI
5. Work order components and views
6. Testing infrastructure and initial tests

**Cross-Component Dependencies:**
- Zod schemas shared between: forms, server actions, API validation
- Prisma types shared between: server actions, components
- Role context consumed by: all route layouts, server actions for filtering
- shadcn/ui components extended by: all custom components

## Implementation Patterns & Consistency Rules

### Pattern Categories Defined

**Critical Conflict Points Identified:** 15 areas where AI agents could make different choices, now standardized below.

### Naming Patterns

**Database Naming (Prisma):**
- Tables: PascalCase singular (`WorkOrder`, `Technician`, `ChecklistItem`)
- Columns: camelCase (`createdAt`, `technicianId`, `jobType`)
- Foreign keys: `{relation}Id` format (`technicianId`, `workOrderId`)
- Enums: PascalCase (`Status`, `JobType`)

```prisma
model WorkOrder {
  id           String   @id @default(cuid())
  title        String
  technicianId String?
  technician   Technician? @relation(fields: [technicianId], references: [id])
  status       Status   @default(UNASSIGNED)
  jobType      JobType
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt
}

enum Status {
  UNASSIGNED
  ASSIGNED
  IN_PROGRESS
  COMPLETE
}

enum JobType {
  HOURLY
  FIXED
}
```

**File Naming:**
- Components: PascalCase (`WorkOrderCard.tsx`, `StatusBadge.tsx`)
- Utilities/hooks: camelCase (`useRole.ts`, `formatDate.ts`)
- Server Actions: camelCase (`workOrders.ts`, `technicians.ts`)
- Test files: `*.test.ts` or `*.test.tsx`

**Variable Naming (TypeScript):**
- Variables/functions: camelCase (`workOrder`, `getWorkOrders`)
- Types/interfaces: PascalCase (`WorkOrder`, `CreateWorkOrderInput`)
- Constants: SCREAMING_SNAKE_CASE only for true constants (`DEFAULT_STATUS`)
- Boolean variables: `is/has/can` prefix (`isComplete`, `hasChecklist`)

### Structure Patterns

**Project Organization:**
```
src/
├── app/                    # Next.js App Router
│   ├── dashboard/          # Dispatcher dashboard
│   ├── jobs/               # Work order list and details
│   │   └── [id]/           # Individual work order
│   ├── my-jobs/            # Technician view (filtered by role)
│   ├── layout.tsx          # Root layout with providers
│   └── page.tsx            # Landing/redirect
├── components/
│   ├── ui/                 # shadcn/ui base components
│   └── work-order/         # Domain components
├── actions/                # Server Actions
│   └── work-orders.ts
├── lib/
│   ├── db.ts              # Prisma client singleton
│   ├── schemas.ts         # Zod schemas
│   └── utils.ts           # Utility functions
└── contexts/              # React Contexts
    └── role-context.tsx

__tests__/                  # Tests mirror src structure
├── actions/
├── components/
└── lib/
```

**Routing: Simple Routes with Role Filtering**
- No route groups - single route structure for both roles
- Role filtering happens in components via RoleContext, not via routes
- Both dispatcher and technician access same pages, see different data
- Rationale: Simpler architecture for MVP where roles share functionality

**Test Organization:**
- Tests in separate `__tests__/` directory mirroring `src/` structure
- Integration tests for Server Actions in `__tests__/actions/`
- Component tests in `__tests__/components/`

**Component Organization:**
- Group by domain feature, not by type
- Colocate related components (`work-order/WorkOrderCard.tsx`, `work-order/WorkOrderForm.tsx`)
- shadcn/ui components stay in `components/ui/`

### Format Patterns

**Server Action Response Format:**
```typescript
// Standard response type
type ActionResult<T> =
  | { success: true; data: T }
  | { success: false; error: string };

// Usage in Server Actions
export async function createWorkOrder(input: unknown): Promise<ActionResult<WorkOrder>> {
  try {
    const validated = createWorkOrderSchema.parse(input);
    const workOrder = await prisma.workOrder.create({ data: validated });
    return { success: true, data: workOrder };
  } catch (error) {
    if (error instanceof z.ZodError) {
      return { success: false, error: error.errors[0].message };
    }
    return { success: false, error: 'Failed to create work order' };
  }
}
```

**Date/Time Handling:**
- Database: Store as DateTime (Prisma handles timezone)
- API: ISO 8601 strings in JSON
- UI: Format using `Intl.DateTimeFormat` or date-fns
- Display format: "Dec 10, 2025" for dates, "3:30 PM" for times

**Zod Schema Location:**
- All schemas in `src/lib/schemas.ts`
- Export both schema and inferred type
```typescript
// src/lib/schemas.ts
export const createWorkOrderSchema = z.object({
  title: z.string().min(1, 'Title is required'),
  customerName: z.string().min(1, 'Customer name is required'),
  // ...
});

export type CreateWorkOrderInput = z.infer<typeof createWorkOrderSchema>;
```

### Process Patterns

**Loading States: Pragmatic Approach**
- SQLite is local and fast - don't add Suspense/Skeletons everywhere
- Use Suspense only for: initial page loads, operations expected > 200ms
- For fast operations: let the UI render directly
- Rationale: Avoid flash of skeleton for instant local database queries

```tsx
// Use Suspense for page-level data loading
// src/app/dashboard/page.tsx
import { Suspense } from 'react';

export default function DashboardPage() {
  return (
    <Suspense fallback={<DashboardSkeleton />}>
      <Dashboard />
    </Suspense>
  );
}

// Skip Suspense for fast inline operations
// Individual status updates, checklist toggles - no skeleton needed
```

**Error Handling:**
- Server Actions: Return `ActionResult` (never throw to client)
- Components: Display errors via form state or toast notifications
- Validation: Zod errors mapped to field-level messages

**Form Pattern with React Hook Form:**
```tsx
'use client';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { createWorkOrderSchema, type CreateWorkOrderInput } from '@/lib/schemas';
import { createWorkOrder } from '@/actions/work-orders';

export function WorkOrderForm() {
  const form = useForm<CreateWorkOrderInput>({
    resolver: zodResolver(createWorkOrderSchema),
  });

  async function onSubmit(data: CreateWorkOrderInput) {
    const result = await createWorkOrder(data);
    if (!result.success) {
      // Handle error - show toast or set form error
    }
  }
  // ...
}
```

### Enforcement Guidelines

**All AI Agents MUST:**
1. Follow file naming conventions exactly (PascalCase components, camelCase utilities)
2. Use the `ActionResult<T>` return type for all Server Actions
3. Put Zod schemas in `src/lib/schemas.ts` with exported types
4. Use RoleContext for filtering, not route-based separation
5. Never throw errors from Server Actions - always return result objects
6. Place tests in `__tests__/` directory mirroring source structure

**Pattern Enforcement:**
- ESLint rules for naming conventions
- TypeScript strict mode catches type mismatches
- PR review checklist includes pattern compliance
- Test failures indicate structural issues

### Pattern Examples

**Good Examples:**
```typescript
// ✅ Correct: Server Action with ActionResult
export async function updateWorkOrderStatus(
  id: string,
  status: Status
): Promise<ActionResult<WorkOrder>> {
  // ...
}

// ✅ Correct: Component file naming
// src/components/work-order/WorkOrderCard.tsx

// ✅ Correct: Test file location
// __tests__/components/work-order/WorkOrderCard.test.tsx

// ✅ Correct: Simple routing with role filter
// src/app/jobs/page.tsx (both roles, filtered by context)
```

**Anti-Patterns:**
```typescript
// ❌ Wrong: Throwing from Server Action
export async function createWorkOrder(data: unknown) {
  const validated = schema.parse(data); // Throws on invalid!
  return prisma.workOrder.create({ data: validated });
}

// ❌ Wrong: Route groups for role separation
// src/app/(dispatcher)/jobs/page.tsx  -- Don't do this
// src/app/(technician)/jobs/page.tsx  -- Duplicates logic

// ❌ Wrong: Test file next to source
// src/components/WorkOrderCard.test.tsx -- Use __tests__/ folder

// ❌ Wrong: Over-engineered loading for fast queries
<Suspense fallback={<Skeleton />}>
  <ChecklistItemToggle />  // This is instant, no skeleton needed
</Suspense>
```

## Project Structure & Boundaries

### Complete Project Directory Structure

```
todo-bmad/
├── .env.local                    # Local environment (DATABASE_URL)
├── .env.example                  # Template for environment variables
├── .gitignore
├── README.md
├── package.json
├── package-lock.json
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
├── postcss.config.js
├── vitest.config.ts              # Vitest configuration
├── components.json               # shadcn/ui configuration
│
├── prisma/
│   ├── schema.prisma             # Database schema
│   ├── seed.ts                   # Demo data seeding script
│   └── dev.db                    # SQLite database file (gitignored)
│
├── src/
│   ├── app/
│   │   ├── globals.css           # Tailwind imports + custom styles
│   │   ├── layout.tsx            # Root layout with RoleProvider
│   │   ├── page.tsx              # Landing page (redirects based on role)
│   │   │
│   │   ├── dashboard/
│   │   │   ├── page.tsx          # Dispatcher dashboard (Server Component)
│   │   │   └── loading.tsx       # Dashboard skeleton
│   │   │
│   │   ├── jobs/
│   │   │   ├── page.tsx          # Work order list (all jobs)
│   │   │   ├── new/
│   │   │   │   └── page.tsx      # Create work order form
│   │   │   └── [id]/
│   │   │       ├── page.tsx      # Work order detail view
│   │   │       └── edit/
│   │   │           └── page.tsx  # Edit work order form
│   │   │
│   │   └── my-jobs/
│   │       └── page.tsx          # Technician's assigned jobs
│   │
│   ├── actions/
│   │   ├── work-orders.ts        # Work order CRUD Server Actions
│   │   ├── checklists.ts         # Checklist item Server Actions
│   │   └── technicians.ts        # Technician data Server Actions
│   │
│   ├── components/
│   │   ├── ui/                   # shadcn/ui components
│   │   │   ├── button.tsx
│   │   │   ├── card.tsx
│   │   │   ├── badge.tsx
│   │   │   ├── checkbox.tsx
│   │   │   ├── input.tsx
│   │   │   ├── textarea.tsx
│   │   │   ├── select.tsx
│   │   │   ├── dialog.tsx
│   │   │   ├── toast.tsx
│   │   │   └── skeleton.tsx
│   │   │
│   │   ├── layout/
│   │   │   ├── Header.tsx        # App header with role indicator
│   │   │   ├── BottomNav.tsx     # Mobile bottom navigation
│   │   │   └── RoleSwitcher.tsx  # Role/technician selector
│   │   │
│   │   ├── work-order/
│   │   │   ├── WorkOrderCard.tsx           # Card for list views
│   │   │   ├── WorkOrderCardCompact.tsx    # Compact card for dashboard
│   │   │   ├── WorkOrderDetail.tsx         # Full detail view
│   │   │   ├── WorkOrderForm.tsx           # Create/edit form
│   │   │   ├── StatusBadge.tsx             # Status indicator
│   │   │   ├── JobTypeBadge.tsx            # Hourly/Fixed badge
│   │   │   ├── ChecklistProgress.tsx       # Progress ring/bar
│   │   │   ├── ChecklistItem.tsx           # Single checklist item
│   │   │   ├── ChecklistEditor.tsx         # Add/edit checklist items
│   │   │   ├── HoursLogForm.tsx            # Log hours component
│   │   │   ├── CompletionNotes.tsx         # Notes on completion
│   │   │   └── AssignmentPicker.tsx        # Tech assignment dropdown
│   │   │
│   │   └── dashboard/
│   │       ├── Dashboard.tsx               # Main dashboard component
│   │       ├── DashboardSkeleton.tsx       # Loading skeleton
│   │       ├── StatCard.tsx                # Status count card
│   │       └── KanbanBoard.tsx             # Desktop Kanban view
│   │
│   ├── contexts/
│   │   └── role-context.tsx      # Role state (dispatcher/technician)
│   │
│   └── lib/
│       ├── db.ts                 # Prisma client singleton
│       ├── schemas.ts            # Zod validation schemas
│       ├── types.ts              # ActionResult<T> and shared types
│       └── utils.ts              # Utility functions (cn, formatDate)
│
├── __tests__/
│   ├── setup.ts                  # Vitest setup (cleanup, mocks)
│   │
│   ├── actions/
│   │   ├── work-orders.test.ts   # Server Action integration tests
│   │   ├── checklists.test.ts
│   │   └── technicians.test.ts
│   │
│   ├── components/
│   │   ├── work-order/
│   │   │   ├── WorkOrderCard.test.tsx
│   │   │   ├── StatusBadge.test.tsx
│   │   │   └── WorkOrderForm.test.tsx
│   │   └── dashboard/
│   │       └── StatCard.test.tsx
│   │
│   └── lib/
│       ├── schemas.test.ts       # Zod schema validation tests
│       └── utils.test.ts
│
└── public/
    └── favicon.ico
```

### Architectural Boundaries

**API Boundaries (Server Actions):**
- `work-orders.ts`: All work order CRUD + status changes + assignment
- `checklists.ts`: Checklist item CRUD + toggle completion
- `technicians.ts`: Get technicians list, get technician by ID

All Server Actions return `ActionResult<T>` - no direct throws to client.

**Component Boundaries:**
- `components/ui/`: Base shadcn/ui components - never contain business logic
- `components/work-order/`: Domain components - contain work order business logic
- `components/dashboard/`: Dashboard-specific compositions
- `components/layout/`: App shell components - navigation, role switching

**Data Boundaries:**
- All database access through Prisma client (`src/lib/db.ts`)
- All input validation through Zod schemas (`src/lib/schemas.ts`)
- Role state through React Context (`src/contexts/role-context.tsx`)

### Requirements to Structure Mapping

**Work Order Management (FR1-FR9):**
- Create: `src/app/jobs/new/page.tsx` → `src/actions/work-orders.ts#createWorkOrder`
- Read: `src/app/jobs/page.tsx`, `src/app/jobs/[id]/page.tsx`
- Update: `src/app/jobs/[id]/edit/page.tsx` → `src/actions/work-orders.ts#updateWorkOrder`
- Delete: `src/actions/work-orders.ts#deleteWorkOrder`
- Filter: Query params on list pages, filtered in Server Components

**Checklist Management (FR10-FR14):**
- Add/Edit/Remove: `src/components/work-order/ChecklistEditor.tsx` → `src/actions/checklists.ts`
- Toggle Complete: `src/components/work-order/ChecklistItem.tsx` → `src/actions/checklists.ts#toggleChecklistItem`
- Progress: `src/components/work-order/ChecklistProgress.tsx`

**Assignment (FR15-FR18):**
- Assign/Reassign: `src/components/work-order/AssignmentPicker.tsx` → `src/actions/work-orders.ts#assignWorkOrder`
- Tech View Filter: `src/app/my-jobs/page.tsx` filters by `technicianId` from context

**Status Workflow (FR19-FR22):**
- Status Display: `src/components/work-order/StatusBadge.tsx`
- Status Change: `src/actions/work-orders.ts#updateWorkOrderStatus`
- Status enum: `prisma/schema.prisma` (UNASSIGNED, ASSIGNED, IN_PROGRESS, COMPLETE)

**Time & Completion (FR23-FR27):**
- Hours Logging: `src/components/work-order/HoursLogForm.tsx` → `src/actions/work-orders.ts#logHours`
- Completion Notes: `src/components/work-order/CompletionNotes.tsx`
- Invoice Ready: Derived from `status === COMPLETE && jobType === FIXED`

**User & Role (FR28-FR31):**
- Role Context: `src/contexts/role-context.tsx`
- Role Switcher UI: `src/components/layout/RoleSwitcher.tsx`
- Technician List: `src/actions/technicians.ts#getTechnicians`

**Dashboard (FR32-FR33):**
- Status Counts: `src/components/dashboard/StatCard.tsx`
- Overview: `src/app/dashboard/page.tsx` with `src/components/dashboard/Dashboard.tsx`

### Integration Points

**Internal Communication:**
- Server Components fetch data directly via Prisma
- Client Components call Server Actions for mutations
- Role state flows via React Context (client-side only)
- Page navigation via Next.js Link/router

**Data Flow:**
```
User Action → Client Component → Server Action → Prisma → SQLite
                                      ↓
                              ActionResult<T>
                                      ↓
                              Client Component → UI Update
```

### File Organization Patterns

**Configuration Files:**
- Root level: `next.config.js`, `tailwind.config.ts`, `tsconfig.json`, `vitest.config.ts`
- shadcn/ui: `components.json`
- Environment: `.env.local` (local), `.env.example` (template)

**Source Organization:**
- Feature-based component grouping (`components/work-order/`, `components/dashboard/`)
- Flat actions directory (small enough scale)
- Centralized schemas and utilities in `lib/`

**Test Organization:**
- `__tests__/` mirrors `src/` structure
- Integration tests for Server Actions
- Component tests for interactive UI
- Schema tests for validation logic

## Architecture Validation Results

### Coherence Validation ✅

**Decision Compatibility:**
All technology choices are compatible and well-tested together:
- Next.js 14+ with App Router + Prisma 6.x (standard fullstack pattern)
- Server Actions + Zod validation (seamless type-safe data flow)
- React Hook Form + Zod (via @hookform/resolvers)
- Vitest + React Testing Library (modern testing standard)
- shadcn/ui + Tailwind CSS (designed to work together)

**Pattern Consistency:**
- Naming conventions align with framework conventions (Prisma PascalCase, TypeScript camelCase)
- ActionResult<T> pattern applied uniformly across all Server Actions
- File organization follows React/Next.js ecosystem standards

**Structure Alignment:**
- Project structure enables Server Components for data fetching
- Component boundaries support role-based filtering via RoleContext
- Actions directory scale-appropriate for MVP (~3 files)

### Requirements Coverage Validation ✅

**Functional Requirements (33 FRs):**
All 33 functional requirements across 7 categories have explicit architectural support:
- Work Order Management (FR1-FR9): Full CRUD + filtering via Server Actions
- Checklist Management (FR10-FR14): Dedicated actions and components
- Assignment (FR15-FR18): AssignmentPicker + Server Actions
- Status Workflow (FR19-FR22): Prisma enum + StatusBadge component
- Time & Completion (FR23-FR27): HoursLogForm + CompletionNotes components
- User & Role (FR28-FR31): RoleContext + RoleSwitcher
- Dashboard (FR32-FR33): Dashboard + StatCard + KanbanBoard components

**Non-Functional Requirements:**
- Performance: Server Components + local SQLite ensure < 3s loads
- Reliability: Prisma transactions + ActionResult error handling
- Usability: Mobile-first Tailwind, 44px touch targets
- Accessibility: shadcn/ui provides semantic HTML foundation
- Development Quality: Vitest + TDD workflow enforced

### Implementation Readiness Validation ✅

**Decision Completeness:**
- All critical technologies specified with versions
- Initialization commands fully documented
- Development scripts defined in package.json format
- Code snippets provided for all major patterns

**Structure Completeness:**
- Complete 50+ file directory tree specified
- Every FR mapped to specific file paths
- All routes and their page components defined
- Test file locations mirror source structure

**Pattern Completeness:**
- Comprehensive naming conventions
- Error handling with examples
- Form pattern fully documented
- Loading state guidance provided
- Good/bad examples for enforcement

### Gap Analysis Results

**Critical Gaps:** None

**Important Gaps (addressed in implementation):**
1. Database seed script - Create demo data for "A Monday" scenario (4 techs, 8-10 work orders)
2. Toast notification pattern - Use shadcn/ui toast on ActionResult errors

**Deferred to Post-MVP:**
- Keyboard shortcuts
- PWA manifest
- Error boundary examples

### Architecture Completeness Checklist

**✅ Requirements Analysis**
- [x] Project context thoroughly analyzed
- [x] Scale and complexity assessed (Low - MVP demo)
- [x] Technical constraints identified (from PRD)
- [x] Cross-cutting concerns mapped (6 concerns)

**✅ Architectural Decisions**
- [x] Critical decisions documented with versions
- [x] Technology stack fully specified
- [x] Integration patterns defined (Server Actions)
- [x] Performance considerations addressed (pragmatic loading)

**✅ Implementation Patterns**
- [x] Naming conventions established (database, files, variables)
- [x] Structure patterns defined (feature-based components)
- [x] Communication patterns specified (ActionResult<T>)
- [x] Process patterns documented (error handling, forms)

**✅ Project Structure**
- [x] Complete directory structure defined (50+ files)
- [x] Component boundaries established (ui/, work-order/, dashboard/, layout/)
- [x] Integration points mapped (Server Actions ↔ Components ↔ Prisma)
- [x] Requirements to structure mapping complete (all 33 FRs)

### Architecture Readiness Assessment

**Overall Status:** READY FOR IMPLEMENTATION

**Confidence Level:** High

**Key Strengths:**
- Clear, consistent patterns that AI agents can follow
- Complete file structure with no ambiguity
- Every requirement mapped to specific implementation locations
- Technology choices are proven, well-documented combinations
- Simple architecture appropriate for MVP scope

**Areas for Future Enhancement:**
- Real authentication (Phase 2)
- Production deployment to Vercel + Turso
- E2E testing with Playwright
- Real-time updates if needed

### Implementation Handoff

**AI Agent Guidelines:**
- Follow all architectural decisions exactly as documented
- Use ActionResult<T> for ALL Server Actions - no exceptions
- Place tests in `__tests__/` mirroring source structure
- Use RoleContext for filtering, never route-based separation
- Refer to this document for all architectural questions

**First Implementation Priority:**
```bash
npx create-next-app@latest todo-bmad --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
```

Then: Prisma setup → shadcn/ui init → Database schema → Seed data → Core components

## Architecture Completion Summary

### Workflow Completion

**Architecture Decision Workflow:** COMPLETED
**Total Steps Completed:** 8
**Date Completed:** 2025-12-10
**Document Location:** docs/architecture.md

### Final Architecture Deliverables

**Complete Architecture Document**
- All architectural decisions documented with specific versions
- Implementation patterns ensuring AI agent consistency
- Complete project structure with all files and directories
- Requirements to architecture mapping
- Validation confirming coherence and completeness

**Implementation Ready Foundation**
- 12+ architectural decisions made (database, validation, API, frontend, testing, etc.)
- 15+ implementation patterns defined (naming, structure, format, process)
- 50+ architectural components specified (files, routes, components)
- 33 functional requirements fully supported

**AI Agent Implementation Guide**
- Technology stack with verified versions
- Consistency rules that prevent implementation conflicts
- Project structure with clear boundaries
- Integration patterns and communication standards

### Implementation Handoff

**For AI Agents:**
This architecture document is your complete guide for implementing todo-bmad. Follow all decisions, patterns, and structures exactly as documented.

**First Implementation Priority:**
```bash
npx create-next-app@latest todo-bmad --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
```

**Development Sequence:**
1. Initialize project using documented starter template
2. Set up development environment per architecture (Prisma, shadcn/ui, Vitest)
3. Implement core architectural foundations (database schema, RoleContext, types)
4. Build features following established patterns
5. Maintain consistency with documented rules

### Quality Assurance Checklist

**Architecture Coherence**
- [x] All decisions work together without conflicts
- [x] Technology choices are compatible
- [x] Patterns support the architectural decisions
- [x] Structure aligns with all choices

**Requirements Coverage**
- [x] All functional requirements are supported
- [x] All non-functional requirements are addressed
- [x] Cross-cutting concerns are handled
- [x] Integration points are defined

**Implementation Readiness**
- [x] Decisions are specific and actionable
- [x] Patterns prevent agent conflicts
- [x] Structure is complete and unambiguous
- [x] Examples are provided for clarity

### Project Success Factors

**Clear Decision Framework**
Every technology choice was made collaboratively with clear rationale, ensuring all stakeholders understand the architectural direction.

**Consistency Guarantee**
Implementation patterns and rules ensure that multiple AI agents will produce compatible, consistent code that works together seamlessly.

**Complete Coverage**
All project requirements are architecturally supported, with clear mapping from business needs to technical implementation.

**Solid Foundation**
The chosen starter template and architectural patterns provide a production-ready foundation following current best practices.

---

**Architecture Status:** READY FOR IMPLEMENTATION

**Next Phase:** Begin implementation using the architectural decisions and patterns documented herein.

**Document Maintenance:** Update this architecture when major technical decisions are made during implementation.

