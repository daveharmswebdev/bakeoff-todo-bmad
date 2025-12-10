---
project_name: 'todo-bmad'
user_name: 'Dave'
date: '2025-12-10'
sections_completed: ['technology_stack', 'implementation_rules', 'anti_patterns', 'structure']
status: 'complete'
rule_count: 18
optimized_for_llm: true
---

# Project Context for AI Agents

_Critical rules and patterns for implementing todo-bmad. Read before writing any code._

---

## Technology Stack & Versions

**Core:**
- Next.js 14+ (App Router, Server Components)
- TypeScript (strict mode required)
- Prisma 6.x + SQLite
- Tailwind CSS + shadcn/ui

**Validation & Forms:**
- Zod 4.x
- React Hook Form + @hookform/resolvers/zod

**Testing:**
- Vitest 2.x
- React Testing Library 16.x
- @testing-library/user-event

---

## Critical Implementation Rules

### Server Actions (MUST FOLLOW)

- **ALWAYS** return `ActionResult<T>` - never throw errors to client
- **NEVER** use bare `schema.parse()` - wrap in try/catch
- Put `'use server'` directive at top of action files

```typescript
// ✅ CORRECT
export async function createWorkOrder(input: unknown): Promise<ActionResult<WorkOrder>> {
  try {
    const validated = schema.parse(input);
    const data = await prisma.workOrder.create({ data: validated });
    return { success: true, data };
  } catch (error) {
    if (error instanceof z.ZodError) {
      return { success: false, error: error.errors[0].message };
    }
    return { success: false, error: 'Operation failed' };
  }
}

// ❌ WRONG - throws to client
export async function createWorkOrder(input: unknown) {
  const validated = schema.parse(input); // THROWS!
  return prisma.workOrder.create({ data: validated });
}
```

### Component Patterns

- **Server Components** by default - only use `'use client'` when interactivity required
- **RoleContext** for filtering - never use route groups for role separation
- **44px minimum** touch targets on interactive elements
- shadcn/ui components go in `src/components/ui/`

### File Organization

- Components: **PascalCase** (`WorkOrderCard.tsx`)
- Utilities/hooks: **camelCase** (`useRole.ts`, `formatDate.ts`)
- Server Actions: **camelCase** (`work-orders.ts`)
- Tests: `__tests__/` directory mirroring `src/` structure

### Zod Schemas

- **ALL** schemas in `src/lib/schemas.ts`
- Export both schema AND inferred type

```typescript
export const createWorkOrderSchema = z.object({...});
export type CreateWorkOrderInput = z.infer<typeof createWorkOrderSchema>;
```

### Testing Rules

- TDD workflow: write failing test first
- Tests in `__tests__/` mirroring source structure
- No commits with failing tests
- Integration tests for Server Actions, component tests for UI

### Prisma Patterns

- Use singleton pattern from `src/lib/db.ts`
- PascalCase model names (`WorkOrder`, `Technician`)
- camelCase column names (`createdAt`, `technicianId`)
- Status enum: `UNASSIGNED | ASSIGNED | IN_PROGRESS | COMPLETE`

---

## Anti-Patterns to AVOID

- ❌ Throwing from Server Actions
- ❌ Route groups for role separation (`(dispatcher)/`, `(technician)/`)
- ❌ Test files next to source files
- ❌ Suspense/Skeletons for fast SQLite operations
- ❌ Schemas scattered across files
- ❌ Direct Prisma imports (use `@/lib/db`)

---

## Project Structure Reference

```
src/
├── app/          # Pages and routes
├── actions/      # Server Actions (3 files max for MVP)
├── components/
│   ├── ui/       # shadcn/ui (no business logic)
│   ├── work-order/
│   ├── dashboard/
│   └── layout/
├── contexts/     # React Contexts (RoleContext)
└── lib/          # db.ts, schemas.ts, types.ts, utils.ts

__tests__/        # Mirrors src/ structure
```

---

## Quick Reference

| Pattern | Convention |
|---------|------------|
| Server Action return | `ActionResult<T>` |
| Validation | Zod in `lib/schemas.ts` |
| Role filtering | RoleContext, not routes |
| Tests | `__tests__/` folder |
| Components | PascalCase files |
| Touch targets | 44px minimum |

---

**Full architecture:** See `docs/architecture.md` for complete decisions and rationale.
