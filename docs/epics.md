---
stepsCompleted: [1, 2, 3, 4]
status: complete
completedAt: '2025-12-10'
inputDocuments:
  - docs/prd.md
  - docs/architecture.md
  - docs/ux-design-specification.md
---

# todo-bmad - Epic Breakdown

## Overview

This document provides the complete epic and story breakdown for todo-bmad, decomposing the requirements from the PRD, UX Design, and Architecture into implementable stories.

## Requirements Inventory

### Functional Requirements

**Work Order Management (FR1-FR9):**
- FR1: Dispatcher can create a new work order with title, description, and instructions
- FR2: Dispatcher can specify job type (hourly or fixed price) for a work order
- FR3: Dispatcher can set a due date for a work order
- FR4: Dispatcher can add customer name and address to a work order
- FR5: Dispatcher can edit an existing work order's details
- FR6: Dispatcher can delete a work order
- FR7: Dispatcher can view a list of all work orders
- FR8: Dispatcher can filter work orders by status
- FR9: Dispatcher can filter work orders by assigned technician

**Checklist Management (FR10-FR14):**
- FR10: Dispatcher can add checklist items to a work order
- FR11: Dispatcher can edit checklist items on a work order
- FR12: Dispatcher can remove checklist items from a work order
- FR13: Technician can mark checklist items as complete
- FR14: Technician can see progress of checklist completion

**Assignment (FR15-FR18):**
- FR15: Dispatcher can assign a work order to a specific technician
- FR16: Dispatcher can reassign a work order to a different technician
- FR17: Dispatcher can unassign a work order (return to unassigned)
- FR18: Technician can view only work orders assigned to them

**Status Workflow (FR19-FR22):**
- FR19: Work orders have a status (Unassigned, Assigned, In Progress, Complete)
- FR20: Technician can mark an assigned work order as "In Progress"
- FR21: Technician can mark an in-progress work order as "Complete"
- FR22: Dispatcher can view current status of all work orders

**Time & Completion Tracking (FR23-FR27):**
- FR23: Technician can log hours worked on an hourly job
- FR24: Technician can add completion notes when finishing a job
- FR25: Dispatcher can view hours logged on hourly jobs
- FR26: Dispatcher can view completion notes from technicians
- FR27: Dispatcher can identify which fixed-price jobs are complete and ready to invoice

**User & Role Management (FR28-FR31):**
- FR28: System supports multiple technician profiles (Mike, Carlos, Carlos, Tyler)
- FR29: User can switch between Dispatcher view and Technician view
- FR30: Technician view shows only that technician's assigned work orders
- FR31: Dispatcher view shows all work orders and all technicians

**Dashboard (FR32-FR33):**
- FR32: Dispatcher can see a summary count of jobs by status
- FR33: Dispatcher can see at-a-glance status of all jobs (dashboard view)

### NonFunctional Requirements

**Performance (NFR1-NFR4):**
- NFR1: Page loads complete within 3 seconds on 4G mobile connection
- NFR2: API responses return within 500ms under normal load
- NFR3: Form submissions provide feedback within 1 second
- NFR4: Navigation between views feels instant (< 300ms perceived)

**Reliability (NFR5-NFR7):**
- NFR5: No data loss - all work order data persists to database
- NFR6: Application handles network interruption gracefully (error message, not crash)
- NFR7: Database operations are atomic (no partial saves)

**Usability (NFR8-NFR10):**
- NFR8: Interface is usable on mobile screens (375px minimum width)
- NFR9: Core workflows completable with touch input only (no keyboard required)
- NFR10: Visual feedback for all user actions (loading states, success/error)

**Accessibility (NFR11-NFR13):**
- NFR11: Semantic HTML structure for screen reader compatibility
- NFR12: Sufficient color contrast ratios (WCAG AA minimum)
- NFR13: Core flows navigable via keyboard

**Development Quality (NFR14-NFR17):**
- NFR14: All business logic covered by automated tests
- NFR15: No commits allowed with failing tests
- NFR16: TypeScript strict mode enabled (no `any` types)
- NFR17: Code passes ESLint rules without warnings

### Additional Requirements

**From Architecture:**
- Starter Template: create-next-app with TypeScript, Tailwind, ESLint, App Router (Epic 1 Story 1)
- Post-init setup: shadcn/ui, Prisma with SQLite
- Data validation: Zod ^4.x + Prisma constraints
- Role switching: React Context + localStorage (no real auth for MVP)
- API pattern: Next.js Server Actions (not REST routes)
- State management: Server Components + React Context
- Form handling: React Hook Form + Zod
- Testing: Vitest + React Testing Library
- ActionResult<T> pattern for all Server Actions
- Database seed script for demo data (4 techs, 8-10 work orders)

**From UX Design:**
- Touch targets: 44px minimum height, 48px for primary actions
- Mobile-first responsive design (375px baseline)
- Bottom navigation for mobile
- Kanban board for dispatcher desktop view (md+ breakpoints)
- Card-based work order representation
- Status indicators: ○ unassigned, ◐ assigned, ◑ in progress, ● complete
- Job type badges: Blue for hourly, Green for fixed price
- Progress rings/bars for checklist completion
- Swipe gestures for quick actions
- Pull-to-refresh for data reload
- Consumer-grade fluidity (TikTok/Instagram-level responsiveness)

### FR Coverage Map

| FR | Epic | Description |
|----|------|-------------|
| FR1 | Epic 1 | Create work order with title, description, instructions |
| FR2 | Epic 1 | Specify job type (hourly/fixed) |
| FR3 | Epic 1 | Set due date |
| FR4 | Epic 1 | Add customer name and address |
| FR5 | Epic 1 | Edit work order details |
| FR6 | Epic 1 | Delete work order |
| FR7 | Epic 1 | View list of all work orders |
| FR8 | Epic 2 | Filter by status |
| FR9 | Epic 2 | Filter by technician |
| FR10 | Epic 1 | Add checklist items |
| FR11 | Epic 1 | Edit checklist items |
| FR12 | Epic 1 | Remove checklist items |
| FR13 | Epic 2 | Tech marks checklist items complete |
| FR14 | Epic 2 | Tech sees checklist progress |
| FR15 | Epic 1 | Assign to technician |
| FR16 | Epic 1 | Reassign to different technician |
| FR17 | Epic 1 | Unassign work order |
| FR18 | Epic 1 | Tech views only their assigned jobs |
| FR19 | Epic 1 | Status enum (Unassigned, Assigned, In Progress, Complete) |
| FR20 | Epic 2 | Tech marks "In Progress" |
| FR21 | Epic 2 | Tech marks "Complete" |
| FR22 | Epic 2 | Dispatcher views all statuses |
| FR23 | Epic 2 | Log hours on hourly jobs |
| FR24 | Epic 2 | Add completion notes |
| FR25 | Epic 2 | Dispatcher views hours logged |
| FR26 | Epic 2 | Dispatcher views completion notes |
| FR27 | Epic 2 | Identify invoice-ready jobs |
| FR28 | Epic 1 | Multiple technician profiles |
| FR29 | Epic 1 | Switch between roles |
| FR30 | Epic 1 | Tech view shows only their jobs |
| FR31 | Epic 1 | Dispatcher view shows all |
| FR32 | Epic 2 | Summary count by status |
| FR33 | Epic 2 | At-a-glance dashboard |

## Epic List

### Epic 1: Foundation & Core Work Order System

**Goal:** The app is running, roles work, and dispatchers can create, edit, and assign complete work orders. Mike can set up a day's worth of jobs and assign them to techs. Technicians can see their assigned jobs.

**FRs covered:** FR1-7, FR10-12, FR15-19, FR28-31 (22 FRs)

**What's delivered:**
- Project setup (Next.js, Prisma, shadcn/ui, Vitest)
- Database schema and seed data (4 technicians)
- Role switching (Dispatcher/Technician views)
- Work order CRUD with all fields (customer, address, job type, due date, instructions)
- Checklist management (add/edit/remove items)
- Assignment to technicians (assign/reassign/unassign)
- Work order list views (all jobs for dispatcher, my jobs for tech)
- Basic status display (Unassigned, Assigned)

**User Journeys Enabled:**
- Mike's Monday Morning: Create and assign work orders

---

### Epic 2: Job Execution & Dispatcher Oversight

**Goal:** Technicians can execute jobs (work checklists, update status, log hours, add notes) and Mike can see everything at end of day. The full "Monday" demo scenario works end-to-end.

**FRs covered:** FR8-9, FR13-14, FR20-27, FR32-33 (11 FRs)

**What's delivered:**
- Checklist interaction (mark items complete, see progress)
- Status workflow transitions (In Progress → Complete)
- Hours logging for hourly jobs
- Completion notes
- Dashboard with status summary counts
- Filtering by status and technician
- Invoice-ready identification for fixed-price jobs

**User Journeys Enabled:**
- Carlos's Assignment: View job, work checklist, mark complete
- Tyler's First Solo: Detailed instructions, checklist confidence, log hours
- Mike's End of Day: Dashboard overview, review all completion details

---

## Epic 1: Foundation & Core Work Order System

**Goal:** The app is running, roles work, and dispatchers can create, edit, and assign complete work orders. Mike can set up a day's worth of jobs and assign them to techs. Technicians can see their assigned jobs.

### Story 1.1: Project Initialization & Database Schema

As a **developer**,
I want **the project initialized with all required tooling and database schema**,
So that **I have a working foundation to build features on**.

**Acceptance Criteria:**

**Given** no project exists
**When** the initialization script is run
**Then** a Next.js 14+ project is created with TypeScript, Tailwind, ESLint, and App Router
**And** shadcn/ui is initialized with Button, Card, Badge, Checkbox, Input, Textarea, Select, and Dialog components
**And** Prisma is configured with SQLite
**And** Vitest and React Testing Library are configured
**And** the database schema includes WorkOrder, Technician, and ChecklistItem models
**And** the database is seeded with 4 technicians (Mike, Carlos, Carlos, Tyler)
**And** the database is seeded with 8-10 sample work orders in various states
**And** `npm run dev` starts the application without errors
**And** `npm run test` runs without configuration errors

---

### Story 1.2: Role Switching & App Shell

As a **user**,
I want **to switch between Dispatcher and Technician roles**,
So that **I can access the appropriate view for my current task**.

**Acceptance Criteria:**

**Given** I open the application
**When** I view the header/navigation area
**Then** I see a role switcher component

**Given** I am in any role
**When** I select "Dispatcher" from the role switcher
**Then** the app displays "Dispatcher" as my current role
**And** I see navigation appropriate for dispatchers

**Given** I am in any role
**When** I select a technician (e.g., "Carlos") from the role switcher
**Then** the app displays that technician's name as my current role
**And** I see navigation appropriate for technicians

**Given** I have selected a role
**When** I close and reopen the browser
**Then** my role selection is preserved (localStorage)

**Given** I am on mobile (< 768px)
**When** I view the app
**Then** I see a bottom navigation bar within thumb reach (64px height)

---

### Story 1.3: Work Order Creation

As a **dispatcher**,
I want **to create a new work order with all required details**,
So that **technicians have complete information to execute the job**.

**Acceptance Criteria:**

**Given** I am in Dispatcher role
**When** I tap "+ New Work Order" button
**Then** I see a work order creation form

**Given** I am on the work order form
**When** I view the form fields
**Then** I see fields for: Customer Name (required), Address (required), Job Type toggle (Hourly/Fixed Price, required), Due Date (defaults to today), Description (required), Instructions (optional)

**Given** I have filled in all required fields
**When** I tap "Save"
**Then** the work order is created with status "Unassigned"
**And** I am returned to the work order list
**And** the new work order appears in the list

**Given** I have not filled in a required field
**When** I tap "Save"
**Then** I see inline validation errors on the missing fields
**And** the form is not submitted

**Given** I am filling out the form
**When** a field loses focus with invalid data
**Then** I see an immediate validation error below that field

---

### Story 1.4: Checklist Management

As a **dispatcher**,
I want **to add, edit, and remove checklist items on a work order**,
So that **technicians know exactly what tasks to complete**.

**Acceptance Criteria:**

**Given** I am creating or editing a work order
**When** I view the checklist section
**Then** I see an "+ Add Item" button

**Given** I am in the checklist section
**When** I tap "+ Add Item"
**Then** a new empty checklist item input appears
**And** the cursor is focused in the new input

**Given** I have added a checklist item
**When** I type text and tap away or press Enter
**Then** the item is saved and another "+ Add Item" button appears

**Given** I have existing checklist items
**When** I tap on an item's text
**Then** I can edit the text inline

**Given** I have existing checklist items
**When** I tap the delete icon on an item
**Then** the item is removed from the checklist

**Given** a work order has checklist items
**When** I view the work order
**Then** I see all checklist items listed in order

---

### Story 1.5: Work Order List & Detail Views

As a **dispatcher**,
I want **to view all work orders and see full details of any work order**,
So that **I can manage and review jobs**.

**Acceptance Criteria:**

**Given** I am in Dispatcher role
**When** I navigate to the Jobs page
**Then** I see a list of all work orders as cards

**Given** I am viewing the work order list
**When** I look at a work order card
**Then** I see: Customer Name, Address, Status Badge, Job Type Badge, Due Date, and Checklist progress (e.g., "0/4")

**Given** I am viewing the work order list
**When** I tap on a work order card
**Then** I navigate to the work order detail view

**Given** I am on the work order detail view
**When** I view the page
**Then** I see all work order fields: Customer Name, Address, Job Type, Due Date, Description, Instructions, Checklist items, Status, Assigned Technician (if any)

**Given** I am on mobile
**When** I view work order cards
**Then** cards are full-width with 44px minimum touch targets

---

### Story 1.6: Work Order Edit & Delete

As a **dispatcher**,
I want **to edit or delete existing work orders**,
So that **I can correct mistakes or remove cancelled jobs**.

**Acceptance Criteria:**

**Given** I am viewing a work order detail
**When** I tap "Edit"
**Then** I see the work order form pre-filled with current values

**Given** I am editing a work order
**When** I change field values and tap "Save"
**Then** the work order is updated with new values
**And** I am returned to the detail view
**And** I see the updated information

**Given** I am viewing a work order detail
**When** I tap "Delete"
**Then** I see a confirmation dialog asking "Delete this work order?"

**Given** I see the delete confirmation dialog
**When** I tap "Delete Work Order"
**Then** the work order is permanently deleted
**And** I am returned to the work order list

**Given** I see the delete confirmation dialog
**When** I tap "Cancel"
**Then** the dialog closes and the work order is not deleted

---

### Story 1.7: Technician Assignment

As a **dispatcher**,
I want **to assign, reassign, and unassign work orders to technicians**,
So that **techs know which jobs are theirs**.

**Acceptance Criteria:**

**Given** I am viewing or editing a work order
**When** I see the Assignment field
**Then** I see a dropdown with all technicians and an "Unassigned" option

**Given** a work order is Unassigned
**When** I select a technician from the dropdown
**Then** the work order is assigned to that technician
**And** the status changes to "Assigned"
**And** the technician's name appears on the work order

**Given** a work order is assigned to Carlos
**When** I select a different technician (Tyler)
**Then** the work order is reassigned to Tyler
**And** Carlos no longer sees it in his jobs

**Given** a work order is assigned to a technician
**When** I select "Unassigned" from the dropdown
**Then** the work order status changes to "Unassigned"
**And** no technician is assigned

**Given** I assign a work order
**When** the assignment is saved
**Then** I see immediate visual feedback (success indicator)

---

### Story 1.8: Technician "My Jobs" View

As a **technician**,
I want **to see only my assigned work orders**,
So that **I know exactly what jobs I need to complete**.

**Acceptance Criteria:**

**Given** I am in Technician role as "Carlos"
**When** I open the app or navigate to My Jobs
**Then** I see only work orders assigned to Carlos

**Given** I have assigned jobs
**When** I view the My Jobs list
**Then** I see work order cards with: Customer Name, Address, Status Badge, Job Type Badge, Due Date, Checklist progress

**Given** I am viewing My Jobs
**When** I tap on a work order card
**Then** I see the full work order detail with all information needed to execute the job

**Given** I am viewing a work order detail as a technician
**When** I view the page
**Then** I see: Customer Name, Address (with "Navigate" link), Job Type, Due Date, Description, Instructions section (prominent), Checklist items with completion status

**Given** no jobs are assigned to me
**When** I view My Jobs
**Then** I see an empty state message: "No jobs assigned yet"

**Given** I am on mobile as a technician
**When** I view the app
**Then** all job information is visible without horizontal scrolling
**And** touch targets are at least 44px

---

## Epic 2: Job Execution & Dispatcher Oversight

**Goal:** Technicians can execute jobs (work checklists, update status, log hours, add notes) and Mike can see everything at end of day. The full "Monday" demo scenario works end-to-end.

### Story 2.1: Checklist Interaction & Progress

As a **technician**,
I want **to mark checklist items complete and see my progress**,
So that **I know exactly what's done and what's left**.

**Acceptance Criteria:**

**Given** I am viewing a work order detail as a technician
**When** I see the checklist section
**Then** each item has a checkbox that I can tap

**Given** a checklist item is unchecked
**When** I tap the checkbox
**Then** the item is marked complete with a visible checkmark
**And** the progress indicator updates immediately (e.g., "2/4" becomes "3/4")

**Given** a checklist item is checked
**When** I tap the checkbox again
**Then** the item is marked incomplete
**And** the progress indicator updates accordingly

**Given** a work order has checklist items
**When** I view the work order card in the list
**Then** I see a progress indicator showing completion (e.g., "3/4" or a progress ring)

**Given** all checklist items are complete
**When** I view the progress indicator
**Then** it shows 100% complete with a visual distinction (green color, checkmark)

---

### Story 2.2: Status Workflow - Start & Complete Jobs

As a **technician**,
I want **to update job status as I work**,
So that **the dispatcher knows my progress**.

**Acceptance Criteria:**

**Given** I am viewing a work order with status "Assigned"
**When** I tap "Start Job" button
**Then** the status changes to "In Progress"
**And** I see immediate visual feedback (status badge updates)

**Given** a work order is "In Progress"
**When** I view the work order detail
**Then** I see a "Mark Complete" button instead of "Start Job"

**Given** a work order is "In Progress"
**When** I tap "Mark Complete"
**Then** I am prompted for completion details (hours for hourly jobs, optional notes)

**Given** I complete the completion prompt
**When** I confirm completion
**Then** the status changes to "Complete"
**And** I see a success indicator
**And** I am returned to My Jobs list

**Given** a work order is "Complete"
**When** I view it in My Jobs
**Then** it shows a completed state (green indicator, ● filled circle)

---

### Story 2.3: Hours Logging for Hourly Jobs

As a **technician**,
I want **to log hours worked on hourly jobs**,
So that **the dispatcher knows how much time to bill**.

**Acceptance Criteria:**

**Given** I am completing an hourly job
**When** I tap "Mark Complete"
**Then** I see an hours input field (required for hourly jobs)

**Given** I am on the hours input
**When** I focus the field
**Then** a numeric keyboard appears

**Given** I have entered hours
**When** I submit the completion
**Then** the hours are saved to the work order
**And** the work order shows the logged hours (e.g., "3.5 hrs")

**Given** I am completing a fixed-price job
**When** I tap "Mark Complete"
**Then** I do NOT see an hours input field (hours not required)

**Given** a work order has logged hours
**When** I view the work order detail
**Then** I see the hours displayed prominently

---

### Story 2.4: Completion Notes

As a **technician**,
I want **to add notes when completing a job**,
So that **I can capture follow-up opportunities and job details**.

**Acceptance Criteria:**

**Given** I am completing any job (hourly or fixed)
**When** I see the completion prompt
**Then** I see an optional notes text field

**Given** I am in the notes field
**When** I type notes
**Then** the text is captured (multi-line supported)

**Given** I have entered completion notes
**When** I submit the completion
**Then** the notes are saved to the work order

**Given** a work order has completion notes
**When** I view the work order detail
**Then** I see the completion notes displayed

**Given** I do not enter notes
**When** I submit the completion
**Then** the job completes successfully (notes are optional)

---

### Story 2.5: Dispatcher Dashboard

As a **dispatcher**,
I want **to see a dashboard with status summary**,
So that **I can see at a glance how the day is going**.

**Acceptance Criteria:**

**Given** I am in Dispatcher role
**When** I navigate to the Dashboard
**Then** I see summary stat cards showing counts by status: Unassigned, Assigned, In Progress, Complete

**Given** I am viewing the dashboard
**When** I look at the stat cards
**Then** each card shows the count and is color-coded (gray, amber, blue, green)

**Given** I am on desktop (1024px+)
**When** I view the dashboard
**Then** I see a Kanban board view with four columns (Unassigned, Assigned, In Progress, Complete)
**And** work orders appear as compact cards in their respective columns

**Given** I am on mobile
**When** I view the dashboard
**Then** I see the stat cards prominently
**And** I can tap a stat card to filter the job list by that status

**Given** jobs change status
**When** I view the dashboard
**Then** the counts reflect the current state (updated on page load/refresh)

---

### Story 2.6: Work Order Filtering

As a **dispatcher**,
I want **to filter work orders by status and technician**,
So that **I can quickly find specific jobs**.

**Acceptance Criteria:**

**Given** I am viewing the work order list as dispatcher
**When** I look for filter options
**Then** I see filter controls for Status and Technician

**Given** I am on the work order list
**When** I select a status filter (e.g., "In Progress")
**Then** only work orders with that status are displayed

**Given** I am on the work order list
**When** I select a technician filter (e.g., "Carlos")
**Then** only work orders assigned to that technician are displayed

**Given** I have filters applied
**When** I select "All" or clear filters
**Then** all work orders are displayed again

**Given** I apply both status and technician filters
**When** I view the list
**Then** work orders matching BOTH criteria are displayed

**Given** no work orders match my filter
**When** I view the list
**Then** I see an empty state: "No jobs match your filters"

---

### Story 2.7: Dispatcher Job Review & Invoice Ready

As a **dispatcher**,
I want **to review completion details and identify invoice-ready jobs**,
So that **I can bill customers and follow up on opportunities**.

**Acceptance Criteria:**

**Given** I am viewing a completed work order as dispatcher
**When** I see the detail view
**Then** I see: logged hours (for hourly jobs), completion notes (if any), completed checklist items

**Given** a fixed-price job is complete
**When** I view it in the list or detail
**Then** I see an "Invoice Ready" indicator/badge

**Given** I am viewing the dashboard or job list
**When** I look at completed jobs
**Then** I can distinguish between hourly (shows hours) and fixed-price (shows "Invoice Ready")

**Given** I filter by "Complete" status
**When** I view the list
**Then** I see all completed jobs with their completion details visible on cards

**Given** a technician added completion notes
**When** I view the work order
**Then** I can read the full notes (e.g., "Customer asked about staining - might be a follow-up")

