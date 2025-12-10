---
stepsCompleted: [1, 2, 3, 4, 5]
inputDocuments: []
workflowType: 'product-brief'
lastStep: 5
project_name: 'todo-bmad'
user_name: 'Dave'
date: '2025-12-09'
---

# Product Brief: todo-bmad

**Date:** 2025-12-09
**Author:** Dave

---

## Executive Summary

A lightweight field service work order system designed for small teams who currently operate with no formal process. Bridges the gap between chaotic post-it notes and expensive enterprise software by providing just enough structure to ensure technicians have complete information to execute work without chasing down dispatchers.

---

## Core Vision

### Problem Statement

Small field service teams lack any formal system for managing work orders. Dispatchers assign work through scattered post-it notes, text messages, and phone calls. Technicians receive incomplete information and waste time tracking down details they need to execute.

### Problem Impact

- Technicians interrupted mid-job to call for missing details
- Dispatchers constantly fielding "what did you mean by..." questions
- No record of what was assigned, when, or to whom
- Work falls through the cracks
- Tribal knowledge trapped in people's heads

### Why Existing Solutions Fall Short

- **No system (current state):** Chaos, lost information, constant interruptions
- **Generic todo apps:** Too anemic - lack fields for location, equipment, instructions
- **Enterprise field service software:** Expensive, complex, overkill for small teams

### Proposed Solution

A two-role work order system where:
- **Dispatchers** create rich work orders with all execution details (location, customer, equipment, instructions, parts needed)
- **Technicians** receive complete assignments and mark them done with notes and time logged
- **Both** have visibility into work status without phone calls

### Key Differentiators

- **Right-sized for small teams:** Just enough process, no bloat
- **Information completeness by design:** Required fields ensure technicians get what they need
- **Zero learning curve:** Simple enough to replace post-it notes on day one
- **Affordable:** No enterprise pricing for a 3-person team

---

## Target Users

### Primary Users

**Mike (Dispatcher/Lead Tech)**
- Owner-operator of a small general services crew (landscaping, handyman, hauling, odd jobs)
- Wears both hats: dispatches work AND takes jobs himself
- Dispatches from his truck between jobs - not sitting at a desk
- Phone constantly interrupted by customers and crew needing information
- Knows the most about every job but can't be everywhere at once
- Needs to assign work quickly with enough detail that his guys don't call him back

**Carlos x2 (Core Technicians)**
- Reliable veterans, 5+ years with the crew
- Can handle any job independently if they have complete information
- Hate showing up to a customer site unprepared - it looks unprofessional
- Currently get assignments via texts and calls, often missing key details
- Need: address, customer info, what's being done, any gotchas

**Tyler (New Technician)**
- 3 months in, still learning the ropes
- Needs more detailed instructions than the veterans
- Gets frustrated when he has to call Mike for basic info he should have had
- Higher risk of mistakes or no-shows if information is incomplete
- Retention risk if the chaos makes the job harder than it needs to be

### Secondary Users

**Future Hires**
- Team is actively growing (hiring #5)
- New hires will onboard faster with a system vs. tribal knowledge
- Structured work orders reduce training burden on Mike

### User Journey

1. **Morning** - Mike reviews jobs for the day, assigns to Carlos, Carlos, and Tyler via the app
2. **Assignment** - Each tech sees their work orders with full details: address, customer, scope, special notes
3. **En Route** - Tech reviews job info in the truck, knows what tools/materials to bring
4. **On Site** - Tyler checks step-by-step notes Mike added; Carlos just needs the basics
5. **Completion** - Tech marks done, logs time, adds notes (e.g., "customer wants quote for fence")
6. **End of Day** - Mike sees status of all jobs without making calls

---

## Success Metrics

### Demo Success Criteria

The product succeeds when it can simulate "A Monday" for Mike's crew:

1. **Work Order Creation** - Mike can create work orders with:
   - Customer and location info
   - Job description and instructions
   - Job type (hourly or fixed price)
   - Assignment to a specific tech

2. **Assignment Visibility** - Techs can:
   - See their assigned work orders for the day
   - View all details without calling Mike
   - Mark jobs as "in progress" when starting

3. **Progress Logging** - At end of day, techs can:
   - Log hours worked (for hourly jobs)
   - Mark complete (for fixed price jobs)
   - Add completion notes

4. **Status Visibility** - Mike can:
   - See status of all jobs without making calls
   - Know which hourly jobs have time logged
   - Know which fixed jobs are complete and ready to invoice

### Learning Objectives

- Experience the full BMAD workflow (Brief → PRD → Architecture → Stories → Code)
- Practice agentic coding patterns with AI assistance
- Build a working demo that proves the concept

### Key Performance Indicators

| KPI | Target |
|-----|--------|
| Work order creation | < 2 minutes for Mike to create a complete work order |
| Information completeness | Tech has everything needed without callbacks |
| End-of-day logging | < 1 minute per job to log progress |
| Status clarity | Mike knows job status at a glance

---

## MVP Scope

### Core Features

**Work Order Management**
- Create work orders with: customer name, location/address, job description, detailed instructions, job type (hourly or fixed price), due date, assigned technician
- Checklist items within work orders for step-by-step task tracking
- Status workflow: Unassigned → Assigned → In Progress → Complete

**Dispatcher View (Mike)**
- Create and assign work orders
- See all jobs and their current status at a glance
- Filter/view by status, technician, or due date
- Know which jobs are complete and ready to invoice

**Technician View (Carlos, Tyler)**
- See assigned work orders with full details
- Mark jobs as "in progress" when starting
- Check off checklist items as work progresses
- Log hours worked (hourly jobs)
- Mark complete (fixed-price jobs)
- Add completion notes

**Technical Implementation**
- React + TypeScript + Vite frontend
- SQLite database for local development
- Role switching within single app (no authentication for MVP)
- Zustand for state management

### Out of Scope for MVP

- User authentication/login (simulate with role switching)
- Collaboration/sharing between organizations
- Photo attachments
- Multi-device sync
- Priority levels
- Recurring work orders
- Push notifications/reminders
- Categories/tags
- Customer database (inline customer info per work order)

### MVP Success Criteria

The MVP is successful when we can demo "A Monday":
1. Mike creates 3-4 work orders with full details, checklists, and due dates
2. Assigns them to Carlos and Tyler
3. Techs view their assignments without needing to call Mike
4. Techs mark in progress, check off items, log time or mark complete
5. Mike sees end-of-day status without making calls

### Future Vision

If successful, future versions could add:
- Real authentication and multi-user support
- Customer database with history
- Recurring work orders for maintenance contracts
- Mobile-optimized or native app
- Invoicing integration
- Route optimization
- Photo documentation
- Inventory/parts tracking
