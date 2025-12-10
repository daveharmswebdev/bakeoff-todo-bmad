---
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14]
inputDocuments:
  - docs/prd.md
  - docs/analysis/product-brief-todo-bmad-2025-12-09.md
workflowType: 'ux-design'
lastStep: 14
project_name: 'todo-bmad'
user_name: 'Dave'
date: '2025-12-09'
status: 'complete'
completedAt: '2025-12-09'
---

# UX Design Specification todo-bmad

**Author:** Dave
**Date:** 2025-12-09

---

## Executive Summary

### Project Vision

A right-sized work order system for small field service teams. Not a stripped-down enterprise tool - purpose-built for crews of 3-5 who currently operate on post-it notes and phone calls. The measure of success: technicians have everything they need to execute work without calling the dispatcher.

### Target Users

**Mike (Dispatcher/Lead Tech)** - The hub of information. Creates work orders between jobs from his truck. Success means quick dispatch with enough detail that his phone stops ringing with "what did you mean by..." questions.

**Carlos x2 (Veteran Techs)** - Give them complete info and get out of the way. They know what to do - they just need the where, who, and any gotchas. Friction is the enemy.

**Tyler (New Tech)** - Needs more scaffolding. Detailed instructions, clear checklists, and visual confirmation that he's done everything expected. His anxiety about looking unprofessional at a customer site drives his need for completeness.

### Key Design Challenges

1. **Mobile creation complexity** - Work order creation is inherently data-heavy (customer, location, instructions, checklist, assignment). Must feel fast on mobile without sacrificing the completeness that makes the system valuable.

2. **Dual persona tension** - Veterans want speed and minimal friction. New techs want detail and reassurance. The interface must serve both without mode-switching.

3. **Zero training adoption** - Must be instantly comprehensible to non-technical field workers replacing informal processes.

### Design Opportunities

1. **Completion confidence UX** - Progress states and checklist visualization that give technicians (especially Tyler) psychological certainty they haven't missed anything.

2. **Glanceable dashboard** - Transform complex work order state into simple visual signals Mike can scan in 30 seconds at end of day.

3. **Progressive disclosure** - Show Carlos the essentials upfront, let Tyler expand for details - same job, different depth levels.

## Core User Experience

### Defining Experience

The core experience is **information completeness at the moment of need**.

For dispatchers: every field filled is an investment against future phone interruptions.
For technicians: every job should be immediately actionable without follow-up questions.

The magic moment: a tech opens their assignment and has everything they need. No call to Mike. No hunting for details. Just: address, customer, scope, gotchas - go.

### Platform Strategy

**Web-first responsive application:**
- Next.js fullstack with responsive design
- Mobile-first priority for technician flows (375px baseline)
- Desktop-optimized for work order creation (1024px+ for complex forms)
- Touch-friendly throughout - all core actions achievable with thumb navigation
- No offline mode for MVP - acceptable given demo context

**Device Context:**
- Mike: Phone or tablet in truck for quick dispatch, occasional desktop for batch creation
- Carlos/Tyler: Phone in the field, always portrait orientation, often one-handed

**User Tech Fluency:**
These are TikTok/WhatsApp/Instagram-native users. They don't need hand-holding - they need an app that respects their time and matches the fluidity of consumer apps they use daily. If it feels slower or clunkier than Instagram, it's already failed.

### Effortless Interactions

**Zero-friction actions:**
- Role switching: One tap toggle, no confirmation dialogs
- Status updates: Single tap to advance workflow (Assigned → In Progress → Complete)
- Checklist items: Tap to check, visible progress indicator updates automatically
- Assignment view: "My jobs today" loads immediately on tech view entry

**Consumer-app patterns they already know:**
- Swipe gestures for quick actions (swipe to complete, swipe to call customer)
- Pull-to-refresh for latest data
- Long-press for secondary options
- Visual feedback on every interaction (haptic-style response, state changes)
- Bottom navigation within thumb reach

**Automatic behaviors:**
- Assignment auto-sets status to "Assigned"
- Hours logging defaults to today's date
- Completion prompt appears when all checklist items checked
- Dashboard counts update in real-time as jobs progress

### Critical Success Moments

1. **First work order creation** - Mike finishes in under 60 seconds and thinks "that was easier than I expected"
2. **Tech opens assignment** - All information visible without scrolling on mobile; gut reaction is "I know what to do"
3. **Checklist completion** - Tyler checks the last item and feels confident he's done everything expected
4. **End-of-day dashboard** - Mike scans for 30 seconds and knows exactly what got done, what didn't, and who's ready to invoice

### Experience Principles

1. **Consumer-grade fluidity** - Match the speed and polish of TikTok, WhatsApp, Instagram. These users have high standards for app quality - clunky = abandoned.

2. **Complete at dispatch** - Every work order should contain everything needed for execution. Missing information is a UX failure, not a user failure.

3. **Glanceable over interactive** - Status, progress, and key info should be visible without tapping. Visual hierarchy over text labels.

4. **One-handed, one-thumb** - Design for the thumb zone. These guys are holding tools, not sitting at desks. Every core action reachable without hand gymnastics.

5. **Zero learning curve** - If it needs explanation, redesign it. These users learn apps by using them, not by reading instructions.

6. **Instant feedback** - Every tap gets immediate visual response. Lag = distrust. The app should feel alive.

## Desired Emotional Response

### Primary Emotional Goals

**For Dispatchers (Mike):**
- **In control** - The day is visible and manageable, not a chaotic jumble of obligations
- **Efficient** - Time spent in the app is time saved later (fewer phone interruptions)
- **Closure** - End of day brings clarity, not lingering uncertainty about what got done

**For Technicians (Carlos/Tyler):**
- **Respected** - The app doesn't waste their time with unnecessary steps or hunting for info
- **Confident** - They know exactly what to do and that they've done it all
- **Capable** - Even Tyler on his first solo feels set up for success, not set up to fail

### Emotional Journey Mapping

| Stage | Emotional Goal | Design Implication |
|-------|---------------|-------------------|
| **Morning dispatch** | Control, organized | Dashboard shows day at a glance; quick creation flow |
| **Assignment received** | Informed, ready | All details visible immediately; no hunting |
| **During work** | Focused, uninterrupted | Checklist guides without nagging; easy progress updates |
| **Job completion** | Accomplished, certain | Clear completion state; visual confirmation |
| **End of day** | Relief, closure | Status summary; nothing left ambiguous |

### Micro-Emotions

**Actively cultivate:**
- Confidence (I know what to do)
- Trust (the app won't lose my data)
- Accomplishment (I'm making progress)
- Efficiency (every tap has purpose)

**Actively prevent:**
- Confusion (where am I? what do I do?)
- Anxiety (did I miss something? did it save?)
- Frustration (why is this taking so long?)
- Inadequacy (I feel dumb using this)

### Design Implications

| Emotion | Design Approach |
|---------|-----------------|
| **Confidence** | Clear visual hierarchy; obvious next actions; consistent patterns throughout |
| **Trust** | Immediate save feedback; no data loss scenarios; undo where possible |
| **Accomplishment** | Progress indicators; satisfying check animations; completion celebrations (subtle) |
| **Efficiency** | Minimal taps to complete actions; smart defaults; no unnecessary confirmations |
| **Control** | Dashboard overview; filter/sort options; no surprises in the UI |

### Emotional Design Principles

1. **Earn trust in the first 30 seconds** - First impressions set emotional tone. Fast load, obvious purpose, immediate value.

2. **Progress over perfection** - Show users they're moving forward. Checked items, status changes, and visual momentum.

3. **Fail gracefully, recover quickly** - Errors happen. The emotional response to failure matters as much as success. No blame, clear recovery path.

4. **Celebrate completion, not effort** - Don't gamify work. The reward is finishing and knowing you're done, not points or streaks.

5. **Invisible is ideal** - The best emotional state is when users don't notice the app at all - it just works, and they focus on their actual job.

## UX Pattern Analysis & Inspiration

### Inspiring Products Analysis

**Trello (Primary Inspiration)**
The card-based Kanban mental model is proven and familiar. Cards as discrete work units, columns as workflow stages, checklists nested inside cards. Users already understand this pattern.

*What they do well:*
- Visual workflow with glanceable status columns
- Progressive disclosure: card preview → tap for full details
- Checklists as first-class citizens inside cards
- Labels/colors for quick categorization
- Satisfying "movement" when work progresses

*What doesn't work for field service:*
- Too flexible - requires configuration and setup
- Desktop-first design (drag-drop is mouse-centric)
- No role separation (everyone sees everything)
- No field-specific features (address, hours, customer contact)
- Overwhelming options for simple use cases

**WhatsApp (Interaction Patterns)**
- Status indicators (checkmarks for sent/delivered/read) → adapt for job status
- List-based navigation with tap for details
- Instant, reliable feel - no lag, no uncertainty

**Consumer App Fluidity (TikTok/Instagram)**
- Swipe gestures for primary navigation
- Visual feedback on every interaction
- Zero learning curve - patterns feel intuitive
- Speed and responsiveness as baseline expectation

### Transferable UX Patterns

**From Trello:**
- Card-based work order representation
- Column-based status visualization (Dispatcher dashboard)
- Checklists nested within work order cards
- Color coding for job type (hourly vs fixed price)
- Tap to expand for full details

**From WhatsApp:**
- Status checkmarks adapted for job state (○ unassigned, ◐ in progress, ● complete)
- List view for technician's "my jobs" screen
- Immediate visual feedback on all actions

**From Consumer Apps:**
- Swipe gestures for quick status changes
- Bottom navigation for thumb-friendly access
- Pull-to-refresh for latest data
- Progress rings/indicators for checklist completion

### Anti-Patterns to Avoid

1. **Configuration required before use** - Trello requires setup. Our app works immediately with zero configuration.

2. **Desktop-first interaction design** - Drag-drop, hover states, small click targets. Design for thumbs, not mice.

3. **Feature bloat** - Power-ups, integrations, custom fields. Strip to essentials only.

4. **Same view for everyone** - Role-based views are critical. Techs don't need to see other techs' jobs.

5. **Flexibility as a feature** - For this use case, constraints are features. One workflow, one way of working.

### Design Inspiration Strategy

**Adopt directly:**
- Card-based work order representation (Trello pattern)
- Checklists inside cards (Trello pattern)
- Status checkmark visual language (WhatsApp pattern)
- Pull-to-refresh and swipe gestures (consumer app patterns)

**Adapt for context:**
- Column view for dispatcher only; list view for techs
- Swipe-to-change-status instead of drag-to-column
- Color coding simplified to job type (not arbitrary labels)
- Mobile-first card sizing and touch targets

**Actively avoid:**
- Any configuration or setup screens
- Desktop-centric interactions (drag-drop, hover)
- Power-user features (filters, saved views, integrations)
- Flexibility in workflow stages (fixed: 4 statuses only)

## Design System Foundation

### Design System Choice

**Primary System:** Tailwind CSS + shadcn/ui

A utility-first CSS framework paired with copy-paste React components that you own and control completely.

### Rationale for Selection

1. **Ownership over dependency** - shadcn/ui components are copied into your codebase, not imported from a package. Full control, no version lock-in, no fighting library opinions.

2. **Consumer-grade polish achievable** - Tailwind's utility classes enable the fine-grained visual control needed to match TikTok/Instagram-level refinement. Every spacing, color, and animation is tunable.

3. **Mobile-first by design** - Tailwind's responsive prefixes (`sm:`, `md:`, `lg:`) make mobile-first the natural development pattern. Write for 375px, enhance for desktop.

4. **Trello-like cards out of the box** - shadcn/ui's Card, Button, Checkbox, and Badge components map directly to our work order UI patterns.

5. **Solo developer friendly** - Copy a component, tweak it, done. No learning a complex theming API or fighting CSS-in-JS specificity.

6. **Next.js native** - Both Tailwind and shadcn/ui are first-class citizens in the Next.js ecosystem. Zero configuration friction.

### Implementation Approach

**Setup:**
- Initialize Tailwind CSS with Next.js (built-in support)
- Install shadcn/ui CLI and initialize with default configuration
- Copy components as needed: Card, Button, Badge, Checkbox, Input, Select, Dialog

**Component Strategy:**
- Use shadcn/ui components as starting points
- Customize aggressively for mobile touch targets (minimum 44px tap areas)
- Build composite components for work order cards, status badges, checklist items

**File Structure:**
```
/components
  /ui          # shadcn/ui base components (Button, Card, etc.)
  /work-order  # Domain components (WorkOrderCard, StatusBadge, etc.)
  /layout      # App shell components (Navigation, RoleSwitcher, etc.)
```

### Customization Strategy

**Design Tokens (tailwind.config.js):**
- Custom color palette for job types (hourly = blue, fixed = green)
- Status colors (unassigned = gray, assigned = yellow, in-progress = blue, complete = green)
- Touch-optimized spacing scale
- Font sizes tuned for mobile readability

**Component Modifications:**
- Larger touch targets than shadcn/ui defaults
- Swipe gesture integration where needed
- Status indicator variants (checkmarks, progress rings)
- Card variants for different contexts (list view vs. detail view)

**Mobile Optimizations:**
- Bottom navigation component (not in shadcn/ui by default)
- Pull-to-refresh wrapper
- Swipeable card component for quick actions

## Defining Experience

### The Core Moment

**"Open job → everything is there → work → done."**

The defining experience of todo-bmad is the moment a technician opens their assigned job and immediately knows: where they're going, what they're doing, and any gotchas - without scrolling, hunting, or calling Mike.

If this moment works perfectly, everything else follows:
- Dispatchers trust the system (their phone stops ringing)
- New techs feel confident (everything they need is visible)
- Veterans respect the app (it doesn't waste their time)
- End-of-day visibility works (because techs actually use the system)

### User Mental Model

**From scattered to complete:**

Users currently operate with information scattered across texts, calls, sticky notes, and memory. The mental model shift we're enabling:

| Current Mental Model | New Mental Model |
|---------------------|------------------|
| "I need to piece together info from multiple sources" | "Everything about this job is in one place" |
| "I should call Mike to make sure" | "If it's not in the app, I don't need it" |
| "What did he mean by...?" | "Instructions are clear and complete" |
| "Did I forget anything?" | "Checklist shows exactly what's expected" |

**The job card IS the complete work packet.** This is the core mental model we're establishing.

### Success Criteria

**The defining experience succeeds when:**

1. **Glanceability** - Tech understands the job in under 5 seconds
2. **Completeness** - Zero follow-up calls needed for information
3. **Actionability** - Obvious next step is always visible (navigate, start, complete)
4. **Confidence** - Tyler doesn't second-guess whether he has everything he needs

**Failure indicators:**
- Tech calls Mike for clarification → information was incomplete or unclear
- Tech hesitates on what to do next → UI didn't communicate the action
- Tech misses a checklist item → visibility or interaction failed

### Novel vs. Established Patterns

**Approach: Established patterns, perfect execution**

We're not inventing new interaction paradigms. We're executing proven patterns flawlessly for this specific context:

| Pattern | Source | Our Application |
|---------|--------|-----------------|
| Card = work unit | Trello | Job card = complete work order |
| Tap to expand | Universal mobile | Card preview → full details |
| Checklist = scope | Task management | Checklist items define job scope |
| Status badges | Universal | Visual job state (assigned, in progress, complete) |
| Swipe for action | Consumer apps | Quick status changes without tapping into details |

**Our innovation is constraint:** We're building exactly what a 4-person field crew needs. The power is in what we *don't* include.

### Experience Mechanics

**1. Initiation - Opening the Job**
- Tech opens app → lands on "My Jobs" list
- Today's assigned jobs are immediately visible
- Tap any job card to see full details
- No login, no navigation, no configuration

**2. Interaction - Viewing the Complete Assignment**
- Full job details visible without scrolling (mobile)
- Key info hierarchy: Customer → Address → What to do → Gotchas
- Checklist visible with current progress
- Action buttons prominent: "Start Job" / "Mark Complete"

**3. Feedback - Knowing It's Working**
- Tap checklist item → immediate visual check + progress update
- Status change → instant visual confirmation
- Save operations → no spinner anxiety, optimistic updates
- Error states → clear message, obvious recovery

**4. Completion - Job is Done**
- All checklist items checked → completion prompt appears
- Log hours (hourly) or mark complete (fixed) → one tap
- Add notes (optional) → simple text field
- Job moves to "Complete" → satisfying visual state change
- Back to job list → ready for next assignment

## Visual Design Foundation

### Color System

**Palette: Workwear Blue**

Professional, trustworthy, and built for outdoor visibility.

| Role | Color | Hex | Usage |
|------|-------|-----|-------|
| Primary | Work Blue | `#2563EB` | Primary actions, selected states, links |
| Primary Hover | Dark Blue | `#1D4ED8` | Hover/pressed states |
| Secondary | Slate | `#475569` | Secondary text, borders, icons |
| Background | Off-white | `#F8FAFC` | App background |
| Surface | White | `#FFFFFF` | Cards, modals, input backgrounds |
| Text Primary | Slate 900 | `#0F172A` | Headings, primary content |
| Text Secondary | Slate 500 | `#64748B` | Secondary content, placeholders |

**Status Colors:**

| Status | Color | Hex | Icon |
|--------|-------|-----|------|
| Unassigned | Gray | `#9CA3AF` | ○ empty circle |
| Assigned | Amber | `#F59E0B` | ◐ half-filled |
| In Progress | Blue | `#3B82F6` | ◑ mostly filled |
| Complete | Green | `#22C55E` | ● filled circle |

**Job Type Colors:**

| Type | Color | Hex |
|------|-------|-----|
| Hourly | Blue | `#3B82F6` |
| Fixed Price | Green | `#22C55E` |

**Semantic Colors:**

| Role | Color | Hex |
|------|-------|-----|
| Success | Green | `#16A34A` |
| Warning | Amber | `#D97706` |
| Error | Red | `#DC2626` |
| Info | Blue | `#2563EB` |

### Typography System

**Font Stack:**
```
font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
```

System fonts for zero load time and native platform feel.

**Type Scale:**

| Level | Size | Weight | Line Height | Usage |
|-------|------|--------|-------------|-------|
| Display | 24px | 700 | 1.2 | Dashboard header |
| H1 | 20px | 600 | 1.3 | Page titles, customer names |
| H2 | 18px | 600 | 1.3 | Section headers |
| H3 | 16px | 600 | 1.4 | Card titles |
| Body | 16px | 400 | 1.5 | Primary content |
| Body Small | 14px | 400 | 1.4 | Secondary info |
| Caption | 12px | 500 | 1.3 | Labels, badges |

### Spacing & Layout Foundation

**Base Unit: 4px**

| Token | Value | Usage |
|-------|-------|-------|
| `space-1` | 4px | Icon-text gaps |
| `space-2` | 8px | Inline spacing |
| `space-3` | 12px | Component padding |
| `space-4` | 16px | Card padding, list spacing |
| `space-5` | 20px | Section spacing |
| `space-6` | 24px | Major breaks |
| `space-8` | 32px | Page margins |

**Touch Targets:**
- Minimum: 44px height
- Preferred: 48px for primary actions
- Gap: 8px minimum between targets

**Layout Rules:**
- Single column on mobile
- Cards fill width with 16px horizontal margins
- Bottom nav: 64px fixed height
- Safe area padding for notched devices

### Accessibility Considerations

**Color Contrast:**
- All text meets WCAG AA minimum (4.5:1 body, 3:1 large)
- Primary blue on white: 4.6:1 ✓
- Status indicators use color + shape + text (never color alone)

**Motor Accessibility:**
- 44px minimum touch targets
- No hover-only interactions
- Swipe gestures have tap alternatives

**Visual Accessibility:**
- System high-contrast mode respected
- No information conveyed by color alone
- Clear focus states for keyboard navigation

## Design Direction Decision

### Design Directions Explored

Generated interactive design direction showcase exploring:
- Tech list view variations (card-based vs. compact)
- Job detail view with checklist interaction
- Dispatcher dashboard (Kanban vs. list)
- Density comparisons (spacious vs. compact)

See `docs/ux-design-directions.html` for interactive exploration.

### Chosen Direction

**Technician Views:**
- **List View:** Spacious card-based layout showing customer, address, status badge, job type, and checklist progress at glance
- **Detail View:** Full information visible without scrolling - customer/address header with navigate link, instructions section, interactive checklist, prominent action button

**Dispatcher Views:**
- **Desktop:** Kanban board with four status columns (Unassigned, Assigned, In Progress, Complete) plus summary stats
- **Mobile:** Compact list grouped by technician with tab filters (All, Today, Unassigned)

### Design Rationale

1. **Spacious for techs** - Field workers with 2-5 daily jobs benefit from larger touch targets and visible progress indicators. Reduces anxiety and prevents "did I miss something?" moments.

2. **Kanban for dispatcher desktop** - Mike needs visual workflow overview. Trello-inspired columns provide glanceable status across all jobs and techs.

3. **Compact for dispatcher mobile** - When Mike's in his truck, he needs to see more jobs at once. Grouped by tech helps him track his crew.

4. **Role-appropriate density** - Different information needs require different density. Tech view optimizes for confidence; dispatcher view optimizes for oversight.

### Implementation Approach

**Component Hierarchy:**
- `WorkOrderCard` - Spacious version for tech list view
- `WorkOrderCardCompact` - Compact version for dispatcher mobile
- `WorkOrderDetail` - Full detail page with checklist
- `KanbanBoard` - Desktop dispatcher dashboard
- `StatusBadge` - Consistent status visualization
- `JobTypeBadge` - Hourly (blue) vs Fixed (green) indicator

**Responsive Strategy:**
- Mobile-first for all views
- Kanban board only renders on md+ breakpoints
- Dispatcher mobile view is default on small screens

## User Journey Flows

### Journey 1: Work Order Creation (Dispatcher)

**Goal:** Mike creates a complete work order in under 60 seconds

**Entry Point:** "+ New Work Order" button (always visible in dispatcher view)

```mermaid
flowchart TD
    A[Tap + New Work Order] --> B[Work Order Form]
    B --> C{Required Fields Complete?}
    C -->|No| D[Highlight Missing Fields]
    D --> B
    C -->|Yes| E[Save Work Order]
    E --> F{Assign Now?}
    F -->|Yes| G[Select Technician]
    G --> H[Confirm Assignment]
    H --> I[Return to Job List]
    F -->|No| I
    I --> J[Job Appears in List/Kanban]
```

**Form Structure:**
1. Customer name (required)
2. Address (required)
3. Job type toggle: Hourly | Fixed Price (required)
4. Description (required)
5. Instructions (optional, expandable)
6. Checklist items (dynamic add/remove)
7. Due date (defaults to today)
8. Assign to (optional dropdown)

**Key Behaviors:**
- Auto-save draft as user types
- Inline validation with helpful messages
- Checklist: "+ Add item" appears after each entry
- Assignment optional at creation (can assign later)

### Journey 2: Tech Job Execution

**Goal:** Tech sees job, starts work, completes with confidence

**Entry Point:** App opens to "My Jobs" list

```mermaid
flowchart TD
    A[Open App] --> B[My Jobs List]
    B --> C[Tap Job Card]
    C --> D[Job Detail View]
    D --> E{Job Status?}
    E -->|Assigned| F[Tap 'Start Job']
    F --> G[Status → In Progress]
    E -->|In Progress| H[Work the Checklist]
    H --> I[Tap Items to Check]
    I --> J{All Items Done?}
    J -->|No| H
    J -->|Yes| K[Completion Prompt Appears]
    K --> L{Job Type?}
    L -->|Hourly| M[Log Hours Input]
    M --> N[Add Notes - Optional]
    L -->|Fixed| N
    N --> O[Tap 'Mark Complete']
    O --> P[Status → Complete]
    P --> Q[Return to Job List]
```

**Key Behaviors:**
- Single tap to start job (no confirmation needed)
- Checklist items: tap to toggle, immediate visual feedback
- Progress indicator updates with each check
- Hours logging: numeric keyboard, defaults to reasonable estimate
- Notes: optional but visible, captures follow-up opportunities

### Journey 3: New Tech Confidence Flow

**Goal:** Tyler feels set up for success, not failure

**Entry Point:** Tap on assigned job card

```mermaid
flowchart TD
    A[Tap Job Card] --> B[Full Detail View]
    B --> C[Customer + Address Prominent]
    C --> D['Navigate' Link Visible]
    D --> E[Instructions Section]
    E --> F[Checklist with Progress]
    F --> G{Confident to Start?}
    G -->|Yes| H[Tap 'Start Job']
    G -->|Need Clarification| I[Call via Phone Link]
    I --> G
    H --> J[Check Items as Working]
    J --> K[See Progress Ring Fill]
    K --> L[All Items Complete]
    L --> M[Celebratory State]
    M --> N[Complete with Confidence]
```

**Design for Confidence:**
- All information visible without scrolling
- Instructions section visually prominent (not collapsed)
- Checklist shows "0/4" before starting
- Progress ring provides continuous feedback
- Completion state is visually distinct and rewarding

### Journey 4: End-of-Day Status Review

**Goal:** Mike knows what got done in 30 seconds

**Entry Point:** Open app in dispatcher mode

```mermaid
flowchart TD
    A[Open App] --> B[Dashboard Stats Visible]
    B --> C[Scan Status Counts]
    C --> D{All Complete?}
    D -->|Yes| E[Green Indicators]
    E --> F[Optional: Review Notes]
    D -->|No| G[See What's Pending]
    G --> H[Filter by Status]
    F --> I[Close App - Day Done]
    H --> I
```

**Glanceable Design:**
- Stats row: Unassigned | Assigned | In Progress | Complete
- Color-coded counts (green for complete)
- Tap any stat to filter view
- Completion notes visible when drilling in
- Invoice-ready indicator on fixed-price jobs

### Journey Patterns

**Navigation Patterns:**
- Bottom nav on mobile (Jobs | History | Settings)
- Tab filters for status (All | Today | Unassigned)
- Back arrow returns to previous view
- Swipe back gesture supported

**Feedback Patterns:**
- Immediate visual response to all taps
- Status changes animate smoothly
- Checklist items show check animation
- Save operations show brief success indicator

**Error Patterns:**
- Inline validation (don't wait for submit)
- Missing required fields highlighted immediately
- Network errors show retry option
- Never lose user data (auto-save drafts)

### Flow Optimization Principles

1. **Minimize taps to value** - Tech can start job in 2 taps from app open
2. **Progressive disclosure** - Show essentials first, details on demand
3. **Smart defaults** - Due date defaults to today, hours estimate reasonable
4. **Confidence through visibility** - Progress always visible, no hidden state
5. **Graceful degradation** - Works with spotty network, queues actions

## Component Strategy

### Design System Components (shadcn/ui)

**Using directly from shadcn/ui:**
- `Button` - Primary and secondary actions
- `Card` - Base container (customized for WorkOrderCard)
- `Badge` - Base badge (extended for StatusBadge, JobTypeBadge)
- `Checkbox` - Checklist items with custom styling
- `Input` - Text inputs with consistent styling
- `Textarea` - Multi-line inputs (instructions, notes)
- `Select` - Dropdowns (technician picker, job type)
- `Dialog` - Confirmation dialogs
- `Tabs` - Status filter tabs
- `Avatar` - Technician initials

**Customizations needed:**
- Larger touch targets (44px minimum)
- Custom color tokens for status/job type
- Mobile-optimized sizing

### Custom Components

#### WorkOrderCard

**Purpose:** Primary work order display in technician list view

**Anatomy:**
```
┌─────────────────────────────────────┐
│ [Customer Name]          [Status]   │
│ [Address]                           │
│                                     │
│ [JobType Badge]                     │
│ ─────────────────────────────────── │
│ [Progress] 2/4    [Due: Today]      │
└─────────────────────────────────────┘
```

**Props:**
- `workOrder: WorkOrder` - Full work order data
- `onClick: () => void` - Navigate to detail

**States:**
- Default (white background)
- Pressed (slight scale down, opacity change)
- Complete (subtle green left border)

#### WorkOrderCardCompact

**Purpose:** Dense list item for dispatcher mobile view

**Anatomy:**
```
┌─────────────────────────────────────┐
│ ● [Customer]        [JobType Badge] │
│   [Address]                         │
└─────────────────────────────────────┘
```

**Props:**
- `workOrder: WorkOrder`
- `onClick: () => void`

**States:**
- Status dot color indicates state
- Tap feedback on press

#### StatusBadge

**Purpose:** Visual status indicator with semantic meaning

**Variants:**

| Status | Color | Icon |
|--------|-------|------|
| Unassigned | Gray `#9CA3AF` | ○ |
| Assigned | Amber `#F59E0B` | ◐ |
| In Progress | Blue `#3B82F6` | ◑ |
| Complete | Green `#22C55E` | ● |

**Props:**
- `status: 'unassigned' | 'assigned' | 'in_progress' | 'complete'`
- `size?: 'sm' | 'md'`

#### JobTypeBadge

**Purpose:** Distinguish hourly vs fixed price jobs

**Variants:**

| Type | Color | Label |
|------|-------|-------|
| Hourly | Blue `#DBEAFE` bg, `#1E40AF` text | "Hourly" or hours if logged |
| Fixed | Green `#D1FAE5` bg, `#065F46` text | "Fixed Price" or "Invoice Ready" |

**Props:**
- `type: 'hourly' | 'fixed'`
- `hoursLogged?: number`
- `isComplete?: boolean`

#### ChecklistProgress

**Purpose:** Visual indicator of checklist completion

**Variants:**
- Ring (circular progress) - for card view
- Bar (horizontal progress) - for detail view

**Props:**
- `completed: number`
- `total: number`
- `variant?: 'ring' | 'bar'`

**States:**
- 0% - Empty/gray
- 1-99% - Partial fill with color
- 100% - Full green with optional check icon

#### BottomNav

**Purpose:** Mobile navigation in thumb zone

**Anatomy:**
```
┌───────────────────────────────────────────┐
│   [Jobs]       [History]      [Settings]  │
│     ●             ○              ○        │
└───────────────────────────────────────────┘
```

**Props:**
- `activeTab: 'jobs' | 'history' | 'settings'`
- `onTabChange: (tab) => void`

**Behavior:**
- Fixed at bottom of viewport
- 64px height
- Safe area padding for notched phones

#### KanbanColumn

**Purpose:** Status column in dispatcher desktop view

**Props:**
- `status: Status`
- `workOrders: WorkOrder[]`
- `onCardClick: (id) => void`

**Features:**
- Header with status name + count badge
- Scrollable card area
- Drop zone styling (future: drag & drop)

#### StatCard

**Purpose:** Dashboard summary count

**Anatomy:**
```
┌─────────────┐
│     3       │
│  Complete   │
└─────────────┘
```

**Props:**
- `count: number`
- `label: string`
- `color?: string`
- `onClick?: () => void`

### Component Implementation Strategy

**Build Order (based on journey criticality):**

**Phase 1 - Core (needed for basic demo):**
1. `StatusBadge` - Used everywhere
2. `JobTypeBadge` - Distinguishes job types
3. `WorkOrderCard` - Tech list view
4. `BottomNav` - Mobile navigation
5. `ChecklistProgress` - Progress visibility

**Phase 2 - Complete Flow:**
6. `WorkOrderCardCompact` - Dispatcher mobile
7. `StatCard` - Dashboard overview
8. `KanbanColumn` - Desktop dispatcher

**Phase 3 - Polish:**
- Animation refinements
- Gesture enhancements
- Accessibility audit

### Implementation Roadmap

**Week 1 Focus:**
- Set up Tailwind + shadcn/ui base
- Build Phase 1 components
- Tech job list view functional

**Week 2 Focus:**
- Phase 2 components
- Dispatcher views functional
- Work order creation form

**Week 3 Focus:**
- Polish and refinement
- Mobile optimization
- Testing across devices

## UX Consistency Patterns

### Button Hierarchy

**Primary Actions:**
- One primary button per view/context
- Blue background (`#2563EB`), white text
- Used for: "Start Job", "Mark Complete", "Save", "+ New Work Order"
- Full width on mobile forms, auto-width on desktop

**Secondary Actions:**
- Gray outline or ghost style
- Used for: "Cancel", "Back", filter tabs
- Less visual weight than primary

**Destructive Actions:**
- Red text/outline, never red fill (too alarming)
- Used for: "Delete Work Order" (rare)
- Always require confirmation dialog

**Button States:**

| State | Visual Treatment |
|-------|------------------|
| Default | Full opacity, normal |
| Hover | Slight darken (desktop only) |
| Pressed | Scale down 98%, opacity 90% |
| Disabled | 50% opacity, no pointer |
| Loading | Spinner replaces text |

### Feedback Patterns

**Success Feedback:**
- Brief toast/snackbar (2-3 seconds)
- Green accent, checkmark icon
- Position: bottom center on mobile, top right on desktop
- Examples: "Job started", "Changes saved", "Marked complete"

**Error Feedback:**
- Persistent until dismissed or fixed
- Red accent, alert icon
- Inline for form errors, toast for system errors
- Always provide recovery action
- Examples: "Required field missing", "Network error - tap to retry"

**Loading States:**
- Skeleton screens for initial load (not spinners)
- Inline spinners for button actions
- Optimistic updates where possible (assume success)
- Never block entire screen for background operations

**Empty States:**
- Friendly illustration or icon
- Clear message explaining the state
- Action button if user can do something
- Examples:
  - "No jobs assigned yet" (tech view)
  - "All caught up!" (no pending jobs)
  - "Create your first work order" (dispatcher)

### Form Patterns

**Field Validation:**
- Validate on blur (when leaving field)
- Show error immediately, don't wait for submit
- Red border + error message below field
- Clear error when user starts fixing

**Required Fields:**
- Mark required with asterisk (*) in label
- Don't mark optional fields (assume required is default)
- Show "Required" in error message, not just "Invalid"

**Input Behavior:**
- Auto-capitalize first letter of names/addresses
- Numeric keyboard for hours input
- Date picker for due dates (default to today)
- Auto-save drafts every 30 seconds

**Form Layout:**
- Single column on mobile (always)
- Labels above inputs (not inline)
- Generous spacing between fields (16px)
- Primary action button at bottom, sticky on long forms

### Navigation Patterns

**Mobile Navigation:**
- Bottom nav bar with 3 items max
- Active state: filled icon + color
- Inactive state: outline icon + gray
- No labels on very small screens if needed

**View Transitions:**
- Push right for drilling into detail
- Pop left for going back
- Fade for tab/filter changes
- No transitions for loading states

**Back Button Behavior:**
- Always return to previous view
- Preserve scroll position when returning
- Confirm if unsaved changes exist

**Deep Linking:**
- Every view has a shareable URL
- Job detail: `/jobs/:id`
- Dispatcher board: `/dispatch`
- Tech view: `/my-jobs`

### Status Transition Patterns

**Status Changes:**
- Single tap to advance (no confirmation for forward motion)
- Confirmation for backward motion (rare)
- Immediate visual feedback
- Optimistic update (assume success)

**Status Flow:**
```
Unassigned → Assigned → In Progress → Complete
     ↓           ↓            ↓
   [can delete] [can unassign] [can reopen - rare]
```

**Visual Status Indicators:**
- Color coding consistent everywhere
- Icon + text, never color alone
- Animate transitions smoothly (300ms)

### Interaction Patterns

**Tap Targets:**
- Minimum 44px × 44px
- 8px gap between adjacent targets
- Full card/row is tappable for drill-down

**Swipe Actions:**
- Swipe left on job card: Quick actions (call, navigate)
- Pull to refresh: Reload data
- Swipe back: Return to previous view (iOS pattern)

**Long Press:**
- Reserved for secondary actions
- Show context menu after 500ms
- Haptic feedback on trigger

### Confirmation Patterns

**When to confirm:**
- Destructive actions (delete)
- Backward status changes (reopen completed job)
- Unassigning a job from a tech

**When NOT to confirm:**
- Forward progress (starting job, checking item, completing)
- Saving changes
- Switching views

**Confirmation Dialog:**
- Clear statement of action
- Destructive button on right (mobile thumb zone)
- Cancel button on left
- Descriptive button labels ("Delete Job" not just "Delete")

## Responsive Design & Accessibility

### Responsive Strategy

**Mobile-First Approach:**
Design and build for mobile screens first, then enhance for larger screens. This ensures the core experience works perfectly on the primary use case (techs in the field).

**Device-Specific Strategies:**

**Mobile (375px - 767px):**
- Single column layouts
- Bottom navigation (always visible)
- Full-width cards and forms
- Large touch targets (44px minimum)
- Sticky action buttons at bottom
- Tech view as default

**Tablet (768px - 1023px):**
- Same as mobile for tech views (portrait orientation assumed)
- Dispatcher view can show list + detail side-by-side
- Touch-friendly, but more content density

**Desktop (1024px+):**
- Kanban board for dispatcher (4-column layout)
- Sidebar navigation option
- Hover states enabled
- Keyboard shortcuts available
- Forms in modals instead of full-page

### Breakpoint Strategy

**Tailwind Breakpoint Usage:**

| Breakpoint | Tailwind | Primary Use |
|------------|----------|-------------|
| Base | (no prefix) | Mobile default |
| sm | 640px | Minor adjustments |
| md | 768px | Tablet threshold |
| lg | 1024px | Desktop threshold |
| xl | 1280px | Large desktop |

**Key Layout Changes:**

| View | Mobile | Tablet (md) | Desktop (lg) |
|------|--------|-------------|--------------|
| Tech List | Full-width cards | Same | Same (tech rarely on desktop) |
| Job Detail | Full page | Full page | Modal or side panel |
| Dispatcher List | Compact cards, grouped by tech | Same | Optional Kanban |
| Kanban Board | Hidden | Horizontal scroll | Full 4-column |
| Work Order Form | Full page, stacked fields | Same | Modal, 2-column optional |
| Navigation | Bottom nav | Bottom nav | Header or sidebar |

### Accessibility Strategy

**Target Compliance: WCAG 2.1 AA**

This is the industry standard for good accessibility without excessive constraints.

**Color & Contrast:**
- Text contrast: 4.5:1 minimum (body text)
- Large text: 3:1 minimum (headings, 18px+)
- UI component contrast: 3:1 minimum (buttons, inputs)
- Never rely on color alone for meaning (always pair with icons/text)

**Keyboard Navigation:**
- All interactive elements focusable
- Logical tab order (top-to-bottom, left-to-right)
- Visible focus indicators (2px blue outline)
- Skip links for repetitive navigation
- Escape key closes modals/dialogs

**Screen Reader Support:**
- Semantic HTML elements (nav, main, header, footer)
- ARIA labels for icon-only buttons
- ARIA live regions for dynamic status updates
- Proper heading hierarchy (h1 → h2 → h3)
- Form labels associated with inputs

**Motor Accessibility:**
- 44px × 44px minimum touch targets
- 8px minimum gap between targets
- No time-limited interactions
- No gestures required for core functionality (swipe is enhancement only)

### Testing Strategy

**Responsive Testing:**

| Method | Tools/Approach |
|--------|----------------|
| Browser DevTools | Chrome/Safari responsive mode |
| Real devices | iPhone, Android phone, iPad |
| BrowserStack | Cross-browser testing |
| Lighthouse | Performance + mobile-friendliness |

**Accessibility Testing:**

| Method | Tools/Approach |
|--------|----------------|
| Automated | axe DevTools, Lighthouse A11y |
| Screen Reader | VoiceOver (Mac/iOS), TalkBack (Android) |
| Keyboard | Tab through entire app without mouse |
| Color | Colorblind simulation tools |

**Testing Checklist:**
- [ ] Can complete all journeys with keyboard only
- [ ] Screen reader announces all content meaningfully
- [ ] No color-only information (check status indicators)
- [ ] Touch targets are large enough on mobile
- [ ] Text is readable at 200% zoom
- [ ] Forms have proper labels and error messages

### Implementation Guidelines

**Responsive Development (Mobile-First):**
```css
/* Mobile default */
.container { padding: 16px; }

/* Tablet enhancement */
@media (min-width: 768px) {
  .container { padding: 24px; }
}

/* Desktop enhancement */
@media (min-width: 1024px) {
  .container { padding: 32px; }
}
```

**Tailwind Responsive Classes:**
```html
<!-- Mobile: stack, Desktop: side-by-side -->
<div class="flex flex-col lg:flex-row">...</div>

<!-- Mobile: full width, Desktop: fixed width -->
<div class="w-full lg:w-96">...</div>
```

**Accessibility Implementation:**
```html
<!-- Button with icon needs aria-label -->
<button aria-label="Start job"><PlayIcon /></button>

<!-- Status updates announced to screen readers -->
<div aria-live="polite" aria-atomic="true">
  Job marked as complete
</div>

<!-- Form field with label association -->
<label htmlFor="customer">Customer Name *</label>
<input id="customer" type="text" required />
```

**Focus Management:**
- Trap focus inside modals when open
- Return focus to trigger element when modal closes
- Skip links at top of page for keyboard users
