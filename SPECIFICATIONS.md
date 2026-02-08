# TaskManager — Technical Specifications

## Overview

Build a real-time task manager app as a single-page web application using vanilla HTML, CSS, and JavaScript in a single `index.html` file. No frameworks, no CDN dependencies. The app should look polished and production-quality, not like a demo.

## Technology Constraints

- **Single file**: All HTML, CSS, and JS must live in one `index.html`
- **No frameworks**: No React, Vue, Angular, etc.
- **No build tools**: No bundlers, transpilers, or preprocessors
- **No CDN dependencies**: No external libraries loaded from CDNs
- **Vanilla only**: Pure HTML5, CSS3, and ES6+ JavaScript
- **Modern CSS**: Use CSS Grid, custom properties (variables), and transitions
- **Drag & drop**: Implement manually or use a lightweight helper library

## Functional Requirements

### 1. Task List

A main task list view displaying tasks as cards. Each task must include:

| Field | Type | Required | Description |
|---|---|---|---|
| Title | String | Yes | Short name for the task |
| Description | String | No | Detailed text about the task |
| Due Date | Date | No | When the task is due |
| Priority | Enum | Yes | `high`, `medium`, `low`, or `none` |
| Completion Status | Boolean | Yes | Whether the task is done |

Tasks should be displayed as cards with visual priority indicators (color-coded left border). Completed tasks should show strikethrough styling and reduced opacity.

### 2. Projects & Filters

A **collapsible sidebar** containing:

**Projects/Lists**
- Users can create, edit, and delete projects
- Each project has a name and color
- Tasks belong to exactly one project
- Clicking a project filters the task list to show only that project's tasks
- Display task count per project

**Filters** (apply on top of the active project)
- **Status**: All | Active | Completed
- **Priority**: All | High | Medium | Low
- **Due Date**: All | Today | This Week | Overdue

### 3. Persistence

All application state must be saved to `localStorage`:

- **Auto-save with debounce**: After any state change, wait 2 seconds of inactivity before saving. Reset the timer on each new change.
- **Force save**: Immediate save triggered by keyboard shortcut (no debounce delay)
- **Save indicator**: Visual feedback showing "Saving..." / "Saved" status
- **Data stored**: Tasks, projects, active project, filter state, theme preference, sidebar collapsed state, sort preference
- **Migration/validation**: On load, validate and migrate saved data to handle schema changes gracefully
- **Default data**: If no saved state exists, create a default "Inbox" project with sample tasks

### 4. Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Cmd/Ctrl + S` | Force save (prevent default browser save dialog) |
| `Cmd/Ctrl + N` | Open new task creation modal (prevent default browser new window) |
| `Cmd/Ctrl + D` | Mark the currently focused/selected task as complete |
| `Cmd/Ctrl + Delete` | Delete the currently focused/selected task (with confirmation) |

Additional recommended shortcuts:
- Arrow keys for task navigation
- `Escape` to close modals
- `/` to focus search

Shortcuts must be suppressed when the user is actively editing text in an input, textarea, or contenteditable element (except `Cmd/Ctrl + S` which should always work).

### 5. Theming

- **Light mode** (default) and **dark mode**
- Toggle via a button in the header
- Theme preference persists across sessions via localStorage
- Implementation: Use `data-theme` attribute on `<html>` element with CSS custom properties that swap values between themes
- Smooth transition between themes (recommended: 300-400ms)

### 6. Drag & Drop

- **Reorder tasks** within a list by dragging task cards
- **Move tasks between projects** by dragging a task card onto a project in the sidebar
- **Visual feedback**: Show a drop indicator line at the insertion point, fade the dragged card, highlight drop targets
- **Persist order**: Save the new task order after drag operations
- Implementation: Use the HTML5 Drag and Drop API (`draggable`, `dragstart`, `dragover`, `drop`, `dragend` events)

### 7. Task Features

#### Subtasks
- Each task can have zero or more subtasks
- Each subtask has a title and completion status (checkbox)
- Display subtask progress (e.g., "2/5 subtasks") with a visual progress bar
- Subtask list should be collapsible within the task card

#### Recurring Tasks
- Tasks can be set to recur: None | Daily | Weekly | Monthly
- When a recurring task is marked complete, automatically create the next occurrence with the appropriate due date offset
- Visual indicator on recurring tasks (e.g., recurring icon)

#### Tags / Labels
- Tasks can have zero or more tags (free-form text labels)
- Tags displayed as chips/badges on task cards
- Add tags via the task edit modal (type and press Enter)
- Remove tags with an X button on each chip
- Double-click a tag to rename it inline

#### Inline Editing
- Click a task's title to edit it directly in place (contenteditable)
- Click a task's description to edit it directly in place
- Click a due date to show a date picker
- Press Enter or blur to save, Escape to cancel
- Changes auto-persist through the debounced save system

## Non-Functional Requirements

### Visual Design
- **Polished, production-quality appearance** — not a prototype or demo
- Modern, clean aesthetic with proper spacing, shadows, and typography
- System font stack for fast rendering
- Smooth transitions and micro-animations (hover effects, modal open/close, completion toggle, drag states)
- Custom scrollbars
- Responsive layout that degrades gracefully on narrow screens (sidebar collapses)

### CSS Architecture
- CSS custom properties for all colors, spacing, typography, shadows, and transitions
- Both themes defined as variable overrides (light as `:root` default, dark as `[data-theme="dark"]`)
- CSS Grid for overall app layout (sidebar + header + main content)
- BEM-style class naming for component encapsulation
- No `!important` overrides in normal styles

### JavaScript Architecture
- **Module pattern**: Use IIFE or class-based modules for encapsulation
- **Separation of concerns**: Separate data/state layer from UI/rendering layer
- **Event system**: Pub/sub pattern so the UI can react to state changes
- **Event delegation**: Attach event listeners to parent containers where practical
- **No direct DOM manipulation from the data layer**: Data layer should only manage state; UI layer handles rendering
- **Immutable returns**: API methods should return cloned objects, not references to internal state

### Accessibility
- Semantic HTML5 elements (`<header>`, `<aside>`, `<main>`, `<nav>`, `<article>`, etc.)
- ARIA attributes where needed (`aria-label`, `aria-expanded`, `aria-checked`, `role`, `aria-live` for toasts)
- Keyboard navigable (focus visible styles, tab order)
- Screen reader friendly labels on interactive elements

### Performance
- Debounced search input (200-250ms delay)
- Debounced auto-save (2000ms delay)
- Use `requestAnimationFrame` for smooth drag animations
- Use `DocumentFragment` for batch DOM insertions
- Minimize reflows by batching DOM reads/writes

## Data Model

### Task
```
{
  id: string,           // Unique identifier (UUID or timestamp-based)
  title: string,        // Task name
  description: string,  // Detailed text
  dueDate: string|null, // ISO date string (YYYY-MM-DD) or null
  priority: string,     // 'high' | 'medium' | 'low' | 'none'
  completed: boolean,   // Completion status
  completedAt: string|null, // ISO timestamp when completed
  projectId: string,    // ID of parent project
  tags: string[],       // Array of tag strings
  subtasks: Subtask[],  // Array of subtask objects
  recurring: string,    // 'none' | 'daily' | 'weekly' | 'monthly'
  order: number,        // Sort position within project
  createdAt: string,    // ISO timestamp
  updatedAt: string     // ISO timestamp
}
```

### Subtask
```
{
  id: string,           // Unique identifier
  title: string,        // Subtask name
  completed: boolean    // Completion status
}
```

### Project
```
{
  id: string,           // Unique identifier
  name: string,         // Display name
  color: string,        // Hex color code
  order: number,        // Sort position in sidebar
  createdAt: string     // ISO timestamp
}
```

### AppState
```
{
  tasks: Task[],
  projects: Project[],
  activeProjectId: string|null,
  filters: {
    status: 'all' | 'active' | 'completed',
    priority: 'all' | 'high' | 'medium' | 'low',
    dueDate: 'all' | 'today' | 'week' | 'overdue'
  },
  sortBy: string,
  theme: 'light' | 'dark',
  sidebarCollapsed: boolean
}
```

## UI Layout

```
+-------------------------------------------------------+
|                      HEADER                            |
| [Toggle] [Title] [    Search    ] [Save] [Theme]      |
+------------+------------------------------------------+
|  SIDEBAR   |           MAIN CONTENT                    |
|            |  [Project Name] [Count] [Sort] [+Add]     |
| Projects   |                                           |
|  - Inbox   |  +--------------------------------------+ |
|  - Work    |  | [ ] Task Title            [Edit][Del]| |
|  + Add     |  |     Description text...              | |
|            |  |     [Due] [Priority] [tag1] [tag2]   | |
| Filters    |  |     > 2/4 subtasks ████░░            | |
|  Status    |  +--------------------------------------+ |
|  Priority  |  +--------------------------------------+ |
|  Due Date  |  | [ ] Another Task          [Edit][Del]| |
|            |  +--------------------------------------+ |
+------------+------------------------------------------+
```

## Modals

### New/Edit Task Modal
Fields: Title (required), Description, Due Date, Priority (select), Project (select), Recurring (select), Tags (input with Enter to add), Subtasks (list with add/remove)

### New/Edit Project Modal
Fields: Name (required), Color (swatch picker with 8 preset colors)

### Confirm Delete Modal
Message with Cancel and Delete buttons. Used for task and project deletion.

## Toast Notifications

Brief, auto-dismissing notifications (3 seconds) for user feedback:
- Task created / updated / deleted
- Project created / updated
- Save completed
- Tag added / removed
- Task moved / reordered
- Theme switched

Display in bottom-right corner with enter/exit animations. Click to dismiss early.

## Build Process

This project was built using a **4-agent parallel team**:

| Agent | Responsibility | Output |
|---|---|---|
| **css-builder** | CSS design system, layout, theming, component styles | `css-output.html` |
| **html-builder** | HTML structure, templates, semantic markup, ARIA | `html-output.html` |
| **js-core-builder** | Data model, state management, persistence, events | `js-core-output.js` |
| **js-ui-builder** | DOM rendering, event handling, drag & drop, shortcuts | `js-ui-output.js` |

A **team lead** agent coordinated the work, assembled the four outputs into a single `index.html`, and resolved integration issues (class name mismatches, API surface alignment, DOM selector reconciliation).
