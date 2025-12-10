# Todo App Development Prompt for AI Agent

## Project Overview
Build a fully functional todo application with modern, clean UI and real-time data persistence. The app should be intuitive, responsive, and feature-rich without being overwhelming.

## Core Features (Required)

### 1. Task Categories & Tags
- Allow users to create custom categories (e.g., Work, Personal, Health)
- Support multiple tags per task for flexible organization
- Display category/tag pills with distinct colors
- Filter tasks by clicking on categories or tags

### 2. Due Dates & Reminders
- Date picker for setting task deadlines
- Customizable reminder options: at time-of, 1 hour before, 1 day before, 1 week before
- Visual indicators for overdue tasks (red/warning styling)
- Optional browser notifications for reminders

### 3. Priority Levels
- Three priority tiers: High (red), Medium (yellow), Low (gray)
- Sort tasks by priority
- Visual indicators (icons or color backgrounds)
- Quick-action buttons to change priority

### 4. Recurring Tasks
- Options: Daily, Weekly, Monthly, or Custom recurring patterns
- When a recurring task is marked complete, automatically generate the next occurrence
- Display next occurrence date
- Ability to skip or modify individual occurrences

### 5. Subtasks & Checklists
- Nested subtasks under parent tasks
- Individual checkboxes for each subtask
- Progress bar showing subtask completion percentage
- Ability to collapse/expand subtask lists
- Auto-mark parent task complete when all subtasks are done (optional toggle)

### 6. Multi-Device Sync
- Real-time synchronization across all devices
- Use browser localStorage or a backend database (if backend available)
- Sync status indicator (syncing/synced/offline)
- Handle offline mode gracefully with queue for sync when online

### 7. Collaboration & Sharing
- Ability to share task lists with other users (by email or link)
- Assign tasks to specific team members
- View assignee on each task
- Comment or note activity on shared tasks
- Permission levels: view-only, edit, or admin

### 8. Search & Filtering
- Search bar that filters by task title and description in real-time
- Advanced filters: by date range, priority, category, assignee, completion status
- Saved filter presets (e.g., "My High Priority Tasks", "Due This Week")
- Clear visual indication of active filters

### 9. Notes & Attachments
- Rich text editor for task descriptions (basic formatting)
- Ability to attach files, links, or images
- Display attachments as thumbnails or links
- Notes preview in task list view (first 50 characters)

### 10. Dark Mode & Customization
- Toggle between light and dark themes
- Persist theme preference across sessions
- Customizable accent color palette
- Optional font size adjustment
- Responsive design for mobile, tablet, and desktop

## Tech Stack (MVP - Fastest Start)

### Frontend
- **React 18** with **TypeScript** — Component-driven, modern, excellent developer experience
- **Vite** — Lightning-fast build tool and dev server
- **Tailwind CSS** — Utility-first CSS, rapid styling and responsive design
- **shadcn/ui** — Pre-built, accessible components (based on Radix UI)
- **Lucide React** — Clean, consistent icon library

### State Management
- **Zustand** — Lightweight state management with minimal boilerplate
- Persist state to localStorage automatically for offline capability
- Undo/redo functionality built into state store
- Loading and error states with user feedback

### Data Persistence
- **localStorage** — Client-side only, no backend required
- JSON serialization of all task data
- Automatic persistence on every state change
- Works seamlessly offline with single-device sync
- Data schema supports all 10 features

### Utilities & Libraries
- **date-fns** — Date manipulation for due dates and reminders
- **sonner** — Toast notifications (success/error/info feedback)
- **zod** — Schema validation for task objects

### Testing & Quality
- **Vitest** — Lightning-fast unit testing
- **React Testing Library** — Component and integration testing
- **ESLint** + **Prettier** — Code quality and formatting

### User Experience
- Onboarding tutorial for new users
- Empty state messaging with call-to-action
- Confirmation dialogs for destructive actions
- Toast notifications for success/error feedback
- Keyboard shortcuts for power users (e.g., Cmd+K for search)
- Smooth animations and transitions

## Design Specifications

### UI Principles
- Clean, minimal interface with ample whitespace
- Consistent color scheme and typography
- Icons for visual recognition (checkmark, calendar, tag, etc.)
- Micro-interactions for task completion and state changes

### Layout
- Left sidebar for categories/navigation (collapsible on mobile)
- Main content area showing task list
- Right panel for task details (collapsible)
- Floating action button for creating new tasks

### Color Palette (Example)
- Primary: #007AFF (blue)
- Success: #34C759 (green)
- Warning: #FF9500 (orange)
- Error: #FF3B30 (red)
- Neutral: #8E8E93 (gray)

## Development Workflow

1. **Setup** - Quick project initialization:
   ```bash
   npm create vite@latest todo-app -- --template react-ts
   cd todo-app
   npm install zustand date-fns sonner zod lucide-react
   npm install -D tailwindcss postcss autoprefixer
   npx tailwindcss init -p
   npx shadcn-ui@latest init
   npm run dev
   ```

2. **Structure** - Create folder organization:
   ```
   src/
   ├── components/        # Reusable UI components
   ├── pages/             # Page-level components
   ├── store/             # Zustand store & hooks
   ├── types/             # TypeScript interfaces
   ├── utils/             # Helper functions
   └── App.tsx
   ```

3. **Core Features** - Implement in priority order:
   - Features 1-5 for MVP (Categories, Due Dates, Priority, Recurring, Subtasks)
   - Features 6-10 for Phase 2 (Sync, Sharing, Search, Notes, Dark Mode)

4. **Styling** - Apply Tailwind CSS with consistent design system

5. **Testing** - Unit tests with Vitest, component tests with React Testing Library

6. **Optimization** - Performance tuning and code cleanup

## Deployment

**Recommended:** Vercel or Netlify (both free tier available)

### Setup Instructions
1. Push repository to GitHub
2. Connect repo to Vercel/Netlify (automatic builds on push)
3. Set environment variables if needed (none required for MVP)
4. Deploy with zero configuration (both auto-detect Vite)

**Result:** Your todo app is live at `yourapp.vercel.app` or similar

**Cost:** Free until you exceed generous free tier limits

## Success Criteria

- All 10 features fully functional and tested
- Responsive design works on mobile (375px), tablet (768px), and desktop (1920px+)
- Task CRUD operations are smooth and performant
- Data persists across browser sessions
- No console errors or warnings
- Accessible to users with keyboard navigation
- Load time under 3 seconds
- Intuitive enough for new users without extensive tutorials

## Optional Enhancements (Nice-to-Have)

- Analytics dashboard (productivity stats, streak tracking)
- Calendar view for tasks
- Pomodoro timer integration
- Email digest of upcoming tasks
- Habit tracking integration
- Task templates for recurring workflows
- Import/export functionality (CSV, JSON)
- Mobile app version (React Native, Flutter)
- Dark mode variants (OLED, high contrast)

## Notes for AI Agent

- **Tech Stack**: This is a frontend-only MVP using Zustand + localStorage. No backend needed.
- **Start Fast**: Initialize with `npm create vite` and install only what's needed (avoid over-engineering)
- **localStorage Pattern**: Create a Zustand middleware to auto-persist state on every change
- **MVP First**: Build features 1-5 first (Categories, Due Dates, Priority, Recurring, Subtasks), then add 6-10
- **Testing**: Write tests for Zustand store logic and critical UI components
- **Code Quality**: Use TypeScript strictly, add ESLint + Prettier from the start
- **Accessibility**: Use shadcn/ui components (already accessible), add ARIA labels where needed
- **Performance**: React 18 + Vite will be fast by default; focus on clean component structure
- **Responsive Design**: Mobile-first with Tailwind; test on 375px, 768px, and 1920px breakpoints
- **Error Handling**: Validate task objects with Zod before persisting to localStorage
- **User Feedback**: Use sonner toasts for all success/error messages
- **Deployment Ready**: Code will deploy directly to Vercel/Netlify with zero config
