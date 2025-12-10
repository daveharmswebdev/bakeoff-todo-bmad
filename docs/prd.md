---
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11]
inputDocuments:
  - docs/analysis/product-brief-todo-bmad-2025-12-09.md
documentCounts:
  briefs: 1
  research: 0
  brainstorming: 0
  projectDocs: 0
workflowType: 'prd'
lastStep: 11
project_name: 'todo-bmad'
user_name: 'Dave'
date: '2025-12-09'
---

# Product Requirements Document - todo-bmad

**Author:** Dave
**Date:** 2025-12-09

---

## Executive Summary

A lightweight field service work order system designed for small teams who currently operate with no formal process. This MVP bridges the gap between chaotic post-it notes and expensive enterprise software by providing just enough structure to ensure technicians have complete information to execute work without chasing down dispatchers.

**The Goal:** Build a working demo to show the team - something tangible they can react to and provide feedback on.

### What Makes This Special

- **Right-sized for small teams:** Just enough process, no bloat
- **Information completeness by design:** Required fields ensure technicians get what they need upfront
- **Zero learning curve:** Simple enough to replace post-it notes on day one
- **Two job types:** Hourly (log time) and fixed price (mark complete → ready to invoice)
- **Demo-first mindset:** Get something real in front of users fast

## Project Classification

**Technical Type:** web_app (Next.js 14+ fullstack)
**Domain:** general (field service / task management)
**Complexity:** low
**Project Context:** Greenfield - new project

This is a learning project for the BMAD methodology and agentic coding, with a practical output: a demo that simulates "A Monday" for a small landscaping/handyman crew.

---

## Success Criteria

### User Success

**Primary Metric:** Intuitive adoption - users understand how to use it without training or explanation.

- Mike can create and assign a work order on first use
- Techs can view assignments and update status without asking "how do I...?"
- The interface is self-explanatory - no manual, no onboarding tutorial needed
- Workflow mirrors how they already think about work (just digital instead of post-its)

### Business Success

**Demo Success:** The team sees it, gets it, and can imagine using it.

- Team members can use the app within 60 seconds of seeing it
- Feedback is about features they want, not confusion about how it works
- Proves the concept is viable for further development

**Learning Success:**
- Complete the full BMAD methodology workflow
- Practice agentic coding patterns with AI assistance
- Produce a working, demonstrable application

### Technical Success

**Development Discipline:**
- **TDD (Test-Driven Development):** Tests written before implementation
- **No commit without passing tests:** CI gate - all tests green before merge
- **Modular code:** Clear separation of concerns, single responsibility
- **Unit testable:** Components and functions designed for isolated testing
- **DRY (Don't Repeat Yourself):** Shared logic extracted, no copy-paste code

**Code Quality:**
- Clean, maintainable React + TypeScript code
- SQLite persistence that works reliably
- Responsive enough to use on phone or desktop
- No crashes or data loss during demo

### Measurable Outcomes

| Outcome | Target |
|---------|--------|
| Time to first work order | < 60 seconds (no guidance) |
| Tech understands their view | Immediate (self-explanatory) |
| Status update workflow | Obvious, no hunting for buttons |
| Demo reaction | "I could use this" not "How does this work?" |
| Test coverage | Tests for all business logic |
| Build status | Green before every commit |

---

## Product Scope

### MVP - Minimum Viable Product

**"A Monday" Demo Scenario:**
- Mike creates 3-4 work orders with details, checklists, due dates
- Assigns to Carlos and Tyler
- Techs see their jobs, mark in progress, check off items
- Log hours (hourly) or mark complete (fixed price)
- Mike sees all status at end of day

**Core Capabilities:**
- Work order CRUD (create, read, update, delete)
- Two job types: hourly and fixed price
- Checklist items within work orders
- Due dates
- Status workflow: Unassigned → Assigned → In Progress → Complete
- Role switching (Dispatcher / Technician views)

### Growth Features (Post-MVP)

- Real user authentication
- Customer database with history
- Recurring work orders
- Mobile-optimized views

### Vision (Future)

- Multi-team support
- Invoicing integration
- Route optimization
- Inventory/parts tracking

---

## User Journeys

### Journey 1: Mike's Monday Morning - Setting Up the Week

Mike pulls into the Starbucks parking lot at 6:45 AM, coffee in hand, truck running. He's got 15 minutes before the crew meets at the shop. He opens the app on his phone.

He sees the jobs he roughed in over the weekend - Mrs. Patterson's lawn cleanup, the Henderson fence repair (fixed price), and that new commercial account that needs weekly maintenance. He taps into each one, adds the details he knows the guys will need: "Gate code is 4521, dog is friendly but loud. Mower's acting up so use the backup."

He assigns the Henderson job to Carlos - it's straightforward and Carlos knows that neighborhood. The commercial account goes to the other Carlos - he's good with the business clients. Tyler gets Mrs. Patterson's place with extra notes: "She's particular about the edging. Take your time, do it right. Call me if she starts hovering."

By 7:00 AM, all three techs have their assignments. Mike finishes his coffee and heads to his own job - a tricky irrigation repair he wants to handle himself.

**Journey reveals requirements for:**
- Quick work order creation from mobile
- Assignment to specific techs
- Detailed instructions field
- Job type designation (hourly/fixed)
- Due dates

---

### Journey 2: Carlos Gets His Assignment - The Veteran Flow

Carlos is already at the shop at 7:05 when his phone buzzes. He opens the app and sees one job assigned: Henderson fence repair, fixed price.

He taps it open and scans the details - address, what needs doing, any gotchas. Mike added: "Posts are in the truck. They want the old fence hauled away - dump run after."

Carlos nods. He knows what to bring. He grabs the posts, throws the trailer on, and heads out. No call to Mike needed.

At 11:30, he's done. He opens the app, checks off the tasks on the checklist (remove old fence, set new posts, attach panels, cleanup, haul away). He marks the job complete and adds a note: "Customer asked about staining - might be a follow-up."

Done. On to lunch.

**Journey reveals requirements for:**
- Tech sees only their assigned jobs
- Full details visible without calling dispatcher
- Checklist items to mark off
- Mark complete (for fixed price jobs)
- Completion notes field

---

### Journey 3: Tyler's First Solo Job - The New Guy Needs Details

Tyler's nervous. It's his second week flying solo and Mrs. Patterson is... particular. He checks the app three times on the drive over, re-reading Mike's notes: "She's particular about the edging. Take your time, do it right."

He gets there, starts the work, and Mrs. Patterson comes out to watch. Tyler keeps his head down, focuses on the edging like Mike said. Halfway through, he's not sure if he should trim the hedges too - the work order just says "lawn cleanup."

He almost calls Mike, but then checks the checklist: "Mow front and back, edge all beds, blow walkways." No hedges. He finishes the checklist items one by one, marking each as he goes.

When he's done, he logs his hours (3.5) and adds a note: "Mrs. P asked about hedge trimming for next time." He marks the job complete and heads to the next one - feeling like he actually knows what he's doing.

**Journey reveals requirements for:**
- Detailed instructions visible on job
- Checklist provides clarity on scope
- Hours logging (for hourly jobs)
- Notes capture follow-up opportunities

---

### Journey 4: Mike's End of Day - Status at a Glance

It's 5:30 PM. Mike's just finished his irrigation job and he's sitting in his truck, exhausted. He opens the app.

Dashboard shows: 3 jobs complete, 0 in progress, 0 stuck. Green across the board.

He taps into each one to scan the notes:
- Carlos: "Customer asked about staining" - Mike makes a mental note to call Henderson tomorrow
- Tyler: "Mrs. P asked about hedge trimming" - good, Tyler's learning to capture these
- Other Carlos: Commercial account done, 4 hours logged

Mike knows what got done without making a single call. He knows what's billable (Henderson fence is complete - invoice tomorrow). He knows the hours for the commercial account.

He heads home. Good Monday.

**Journey reveals requirements for:**
- Dashboard showing all job statuses
- Filter/view by status
- See completion notes from all techs
- Know which jobs are ready to invoice
- Hours visible for hourly jobs

---

### Journey Requirements Summary

| Capability | Revealed By |
|------------|-------------|
| Work order creation (mobile-friendly) | Mike's Morning |
| Assignment to specific tech | Mike's Morning |
| Job type: hourly vs fixed | Mike's Morning, Tyler's Job |
| Due dates | Mike's Morning |
| Detailed instructions | All journeys |
| Checklist items | Carlos's Job, Tyler's Job |
| Tech sees only their jobs | Carlos's Job, Tyler's Job |
| Mark in progress | (implied in workflow) |
| Mark complete | Carlos's Job, Tyler's Job |
| Log hours | Tyler's Job |
| Completion notes | All tech journeys |
| Dashboard/status view | Mike's End of Day |
| Filter by status/tech | Mike's End of Day |

---

## Web App Specific Requirements

### Project-Type Overview

Next.js fullstack application with React Server Components, API routes, and SQLite persistence. True 3-tier architecture in a single deployable package.

### Technical Architecture Considerations

**Framework:** Next.js 14+ (App Router)
- Server Components for data fetching
- API Routes for backend logic (`/app/api/*`)
- Client Components where interactivity needed

**Database:** SQLite + Prisma ORM
- Local file-based database for development
- Prisma for type-safe database access
- Easy migration path to Postgres for production

**State Management:** Minimal client state
- Server Components reduce need for client state
- React hooks for local UI state
- No Zustand needed (Server Components handle data)

**Browser Support:** Modern browsers only
- Chrome, Safari, Firefox, Edge (latest)
- No legacy browser support

**SEO Strategy:** Not applicable
- Private application, no public discovery needed

### Responsive Design

**Target Devices:**
- Desktop (primary for Mike when creating work orders)
- Mobile (primary for techs in the field)

**Breakpoints:**
- Mobile: 375px+
- Tablet: 768px+
- Desktop: 1024px+

### Performance Targets

| Metric | Target |
|--------|--------|
| Initial load | < 3 seconds |
| API response | < 500ms |
| Navigation | Near-instant (App Router) |

### Real-Time Behavior

**Approach:** Manual refresh
- No WebSocket implementation
- Server Components re-fetch on navigation
- Acceptable for demo and small team usage

### Accessibility

**Level:** Basic compliance
- Semantic HTML elements
- Readable contrast ratios
- Keyboard navigation for core flows

### Implementation Considerations

**What This Means for Development:**
- Single repo, single deploy (Vercel)
- API routes colocated with frontend
- Prisma schema defines data model
- Server Components for data-heavy views
- Client Components for interactive forms
- TDD applies to both API routes and components

---

## Project Scoping & Phased Development

### MVP Strategy & Philosophy

**MVP Approach:** Experience MVP - Deliver the key user experience with minimal but complete functionality

**Goal:** A working demo that simulates "A Monday" for Mike's crew - something tangible they can react to and provide feedback on.

**Resource Requirements:** Solo developer (Dave) with AI-assisted development (agentic coding)

### MVP Feature Set (Phase 1)

**Core User Journeys Supported:**
- Mike's Monday Morning (dispatch and assign)
- Carlos's Assignment (veteran tech flow)
- Tyler's First Solo (new guy with detailed instructions)
- Mike's End of Day (status dashboard)

**Must-Have Capabilities:**

| Capability | Description |
|------------|-------------|
| Work Order CRUD | Create, read, update, delete work orders |
| Tech Assignment | Assign work orders to specific technicians |
| Job Types | Hourly (log time) and Fixed Price (mark complete) |
| Checklist Items | Task breakdown within work orders |
| Due Dates | When the job should be completed |
| Status Workflow | Unassigned → Assigned → In Progress → Complete |
| Hours Logging | Techs log time spent on hourly jobs |
| Completion Notes | Capture follow-up opportunities and job details |
| Dashboard View | Mike sees all job statuses at a glance |
| Role Switching | Toggle between Dispatcher and Technician views |

**Explicitly Out of Scope for MVP:**
- Real user authentication (use role switching)
- Customer database with history
- Recurring work orders
- Real-time updates (manual refresh acceptable)
- Photo attachments
- Push notifications
- Multi-team support

### Post-MVP Features

**Phase 2 (Growth):**
- Real user authentication and login
- Customer database with job history
- Recurring work orders for maintenance contracts
- Mobile-optimized progressive web app

**Phase 3 (Expansion):**
- Multi-team support
- Invoicing integration
- Route optimization
- Inventory/parts tracking
- Photo documentation

### Risk Mitigation Strategy

**Technical Risks:**
- *Risk:* New to Next.js patterns
- *Mitigation:* Lean on AI assistance, keep architecture simple, stick to well-documented patterns

**Market Risks:**
- *Risk:* Team doesn't adopt the tool
- *Mitigation:* Get early demo feedback, iterate based on real user reactions

**Resource Risks:**
- *Risk:* Scope creep extends timeline
- *Mitigation:* Strict MVP boundaries defined above - anything not listed is Phase 2+

---

## Functional Requirements

### Work Order Management

- FR1: Dispatcher can create a new work order with title, description, and instructions
- FR2: Dispatcher can specify job type (hourly or fixed price) for a work order
- FR3: Dispatcher can set a due date for a work order
- FR4: Dispatcher can add customer name and address to a work order
- FR5: Dispatcher can edit an existing work order's details
- FR6: Dispatcher can delete a work order
- FR7: Dispatcher can view a list of all work orders
- FR8: Dispatcher can filter work orders by status
- FR9: Dispatcher can filter work orders by assigned technician

### Checklist Management

- FR10: Dispatcher can add checklist items to a work order
- FR11: Dispatcher can edit checklist items on a work order
- FR12: Dispatcher can remove checklist items from a work order
- FR13: Technician can mark checklist items as complete
- FR14: Technician can see progress of checklist completion

### Assignment

- FR15: Dispatcher can assign a work order to a specific technician
- FR16: Dispatcher can reassign a work order to a different technician
- FR17: Dispatcher can unassign a work order (return to unassigned)
- FR18: Technician can view only work orders assigned to them

### Status Workflow

- FR19: Work orders have a status (Unassigned, Assigned, In Progress, Complete)
- FR20: Technician can mark an assigned work order as "In Progress"
- FR21: Technician can mark an in-progress work order as "Complete"
- FR22: Dispatcher can view current status of all work orders

### Time & Completion Tracking

- FR23: Technician can log hours worked on an hourly job
- FR24: Technician can add completion notes when finishing a job
- FR25: Dispatcher can view hours logged on hourly jobs
- FR26: Dispatcher can view completion notes from technicians
- FR27: Dispatcher can identify which fixed-price jobs are complete and ready to invoice

### User & Role Management

- FR28: System supports multiple technician profiles (Mike, Carlos, Carlos, Tyler)
- FR29: User can switch between Dispatcher view and Technician view
- FR30: Technician view shows only that technician's assigned work orders
- FR31: Dispatcher view shows all work orders and all technicians

### Dashboard

- FR32: Dispatcher can see a summary count of jobs by status
- FR33: Dispatcher can see at-a-glance status of all jobs (dashboard view)

---

## Non-Functional Requirements

### Performance

- NFR1: Page loads complete within 3 seconds on 4G mobile connection
- NFR2: API responses return within 500ms under normal load
- NFR3: Form submissions provide feedback within 1 second
- NFR4: Navigation between views feels instant (< 300ms perceived)

### Reliability

- NFR5: No data loss - all work order data persists to database
- NFR6: Application handles network interruption gracefully (error message, not crash)
- NFR7: Database operations are atomic (no partial saves)

### Usability

- NFR8: Interface is usable on mobile screens (375px minimum width)
- NFR9: Core workflows completable with touch input only (no keyboard required)
- NFR10: Visual feedback for all user actions (loading states, success/error)

### Accessibility

- NFR11: Semantic HTML structure for screen reader compatibility
- NFR12: Sufficient color contrast ratios (WCAG AA minimum)
- NFR13: Core flows navigable via keyboard

### Development Quality

- NFR14: All business logic covered by automated tests
- NFR15: No commits allowed with failing tests
- NFR16: TypeScript strict mode enabled (no `any` types)
- NFR17: Code passes ESLint rules without warnings
