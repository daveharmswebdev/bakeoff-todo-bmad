# Story 1.1: Project Initialization & Database Schema

Status: ready-for-dev

## Story

As a **developer**,
I want **the project initialized with all required tooling and database schema**,
So that **I have a working foundation to build features on**.

## Acceptance Criteria

1. **Given** no project exists **When** the initialization script is run **Then** a Next.js 14+ project is created with TypeScript, Tailwind, ESLint, and App Router
2. **Given** the project is initialized **When** shadcn/ui is installed **Then** Button, Card, Badge, Checkbox, Input, Textarea, Select, and Dialog components are available
3. **Given** the project is initialized **When** Prisma is configured **Then** SQLite database is configured and working
4. **Given** the project is initialized **When** Vitest is configured **Then** tests can be run without configuration errors
5. **Given** the database schema is created **When** models are inspected **Then** WorkOrder, Technician, and ChecklistItem models exist with correct relationships
6. **Given** the database needs seed data **When** seed script runs **Then** 4 technicians (Mike, Carlos, Carlos, Tyler) are created
7. **Given** the database needs seed data **When** seed script runs **Then** 8-10 sample work orders exist in various states
8. **Given** all setup is complete **When** `npm run dev` is executed **Then** application starts without errors
9. **Given** all setup is complete **When** `npm run test` is executed **Then** test runner executes without configuration errors

## Tasks / Subtasks

- [ ] **Task 1: Initialize Next.js Project** (AC: 1)
  - [ ] Run `npx create-next-app@latest todo-bmad --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"`
  - [ ] Verify Node.js 20.9+ is installed
  - [ ] Verify `npm run dev` starts successfully
  - [ ] Verify TypeScript strict mode is enabled in tsconfig.json

- [ ] **Task 2: Install and Configure shadcn/ui** (AC: 2)
  - [ ] Run `npx shadcn@latest init` (use defaults)
  - [ ] Add required components: `npx shadcn@latest add button card badge checkbox input textarea select dialog`
  - [ ] Verify components exist in `src/components/ui/`

- [ ] **Task 3: Configure Prisma with SQLite** (AC: 3, 5)
  - [ ] Run `npm install prisma --save-dev && npm install @prisma/client`
  - [ ] Run `npx prisma init --datasource-provider sqlite`
  - [ ] Create database schema (see Dev Notes below)
  - [ ] Create Prisma client singleton at `src/lib/db.ts`
  - [ ] Run `npx prisma db push` to create database

- [ ] **Task 4: Configure Vitest + React Testing Library** (AC: 4)
  - [ ] Run `npm install -D vitest @vitejs/plugin-react jsdom @testing-library/react @testing-library/dom @testing-library/user-event vite-tsconfig-paths`
  - [ ] Create `vitest.config.ts` configuration file
  - [ ] Create `__tests__/setup.ts` for test cleanup
  - [ ] Add test scripts to package.json
  - [ ] Create a simple smoke test to verify setup

- [ ] **Task 5: Create Database Seed Script** (AC: 6, 7)
  - [ ] Create `prisma/seed.ts` with demo data
  - [ ] Add 4 technicians: Mike, Carlos, Carlos (yes, two Carlos), Tyler
  - [ ] Add 8-10 work orders in various states (Unassigned, Assigned, In Progress, Complete)
  - [ ] Configure seed script in package.json
  - [ ] Run `npx prisma db seed` to verify

- [ ] **Task 6: Final Verification** (AC: 8, 9)
  - [ ] Run `npm run dev` - verify no errors
  - [ ] Run `npm run test` - verify no errors
  - [ ] Run `npm run build` - verify no errors
  - [ ] Verify database file created at `prisma/dev.db`

## Dev Notes

### CRITICAL: Project Structure (from Architecture)

```
todo-bmad/
├── .env.local                    # DATABASE_URL="file:./dev.db"
├── prisma/
│   ├── schema.prisma             # Database schema
│   ├── seed.ts                   # Demo data seeding script
│   └── dev.db                    # SQLite database (gitignored)
├── src/
│   ├── app/
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/
│   │   └── ui/                   # shadcn/ui components
│   └── lib/
│       └── db.ts                 # Prisma client singleton
├── __tests__/
│   └── setup.ts                  # Vitest setup
├── vitest.config.ts
└── package.json
```

### CRITICAL: Database Schema (EXACT)

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")
}

model Technician {
  id         String      @id @default(cuid())
  name       String
  workOrders WorkOrder[]
  createdAt  DateTime    @default(now())
  updatedAt  DateTime    @updatedAt
}

model WorkOrder {
  id             String          @id @default(cuid())
  title          String
  customerName   String
  address        String
  description    String
  instructions   String?
  jobType        JobType
  status         Status          @default(UNASSIGNED)
  dueDate        DateTime        @default(now())
  hoursLogged    Float?
  completionNotes String?
  technicianId   String?
  technician     Technician?     @relation(fields: [technicianId], references: [id])
  checklistItems ChecklistItem[]
  createdAt      DateTime        @default(now())
  updatedAt      DateTime        @updatedAt
}

model ChecklistItem {
  id          String    @id @default(cuid())
  text        String
  isComplete  Boolean   @default(false)
  workOrderId String
  workOrder   WorkOrder @relation(fields: [workOrderId], references: [id], onDelete: Cascade)
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt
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

### CRITICAL: Prisma Client Singleton (EXACT)

```typescript
// src/lib/db.ts
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined;
};

export const prisma = globalForPrisma.prisma ?? new PrismaClient();

if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma;
```

### CRITICAL: Vitest Configuration (EXACT)

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'
import tsconfigPaths from 'vite-tsconfig-paths'

export default defineConfig({
  plugins: [tsconfigPaths(), react()],
  test: {
    environment: 'jsdom',
    setupFiles: ['./__tests__/setup.ts'],
  },
})
```

### CRITICAL: Test Setup File

```typescript
// __tests__/setup.ts
import { cleanup } from "@testing-library/react";
import { afterEach, vi } from "vitest";
import "@testing-library/jest-dom/vitest";

afterEach(() => {
  cleanup();
  vi.clearAllMocks();
});
```

### CRITICAL: Package.json Scripts

```json
{
  "scripts": {
    "dev": "next dev --turbopack",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "test": "vitest",
    "test:watch": "vitest --watch",
    "db:push": "prisma db push",
    "db:studio": "prisma studio",
    "db:seed": "tsx prisma/seed.ts"
  },
  "prisma": {
    "seed": "tsx prisma/seed.ts"
  }
}
```

### CRITICAL: Seed Data Requirements

**Technicians (4):**
| Name | Notes |
|------|-------|
| Mike | Dispatcher/Lead Tech |
| Carlos | Veteran Tech |
| Carlos | Another Veteran Tech (yes, two Carlos) |
| Tyler | New Tech |

**Work Orders (8-10 minimum):**
- Mix of HOURLY and FIXED job types
- Distribute across all 4 statuses (UNASSIGNED, ASSIGNED, IN_PROGRESS, COMPLETE)
- Include sample checklist items (2-5 per work order)
- Some complete jobs should have hoursLogged and completionNotes
- Due dates should include today, yesterday, and tomorrow

### Latest Technical Versions (December 2025)

| Package | Version | Notes |
|---------|---------|-------|
| Next.js | 15.x (latest) | Uses React 19, App Router |
| Prisma | 6.x | JSON/enum support in SQLite |
| shadcn/ui | latest | Use `npx shadcn@latest` |
| Vitest | 2.x | With React Testing Library |
| TypeScript | 5.x | Strict mode |

### npm Installation Notes

If using npm with React 19, you may need `--legacy-peer-deps` for shadcn/ui:
```bash
npx --legacy-peer-deps shadcn@latest init
```

Alternatively, use pnpm/yarn/bun which handle peer deps better.

### Project Structure Notes

- Follow the architecture document EXACTLY for folder structure
- Tests go in `__tests__/` directory mirroring `src/` structure
- shadcn/ui components stay in `src/components/ui/`
- All source code in `src/` directory

### References

- [Source: docs/architecture.md#Starter-Template-Evaluation]
- [Source: docs/architecture.md#Project-Structure-and-Boundaries]
- [Source: docs/architecture.md#Testing-Strategy]
- [Source: docs/prd.md#Technical-Architecture-Considerations]
- [Source: docs/epics.md#Story-1.1]

## Dev Agent Record

### Context Reference

Story created by create-story workflow with comprehensive artifact analysis.

### Agent Model Used

Claude Opus 4.5 (claude-opus-4-5-20251101)

### Completion Notes List

- Story is ready for implementation
- All technical decisions documented in architecture.md
- Latest package versions researched and noted
- Database schema includes all fields needed for MVP

### File List

Files to be created:
- `prisma/schema.prisma`
- `prisma/seed.ts`
- `src/lib/db.ts`
- `vitest.config.ts`
- `__tests__/setup.ts`
- `.env.local`

Files to be modified:
- `package.json` (add scripts)
- `tsconfig.json` (verify strict mode)
