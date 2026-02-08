# TaskManager

A polished, real-time task manager built as a single-page web application using vanilla HTML, CSS, and JavaScript. No frameworks, no build tools, no external dependencies — just open `index.html` in any browser.

## Features

### Task Management
- **Create, edit, and delete tasks** with title, description, due date, priority, and project assignment
- **Inline editing** — click any task title or description to edit directly in place
- **Priority levels** — High, Medium, Low, or None, with color-coded left borders on task cards
- **Due dates** — click to edit with a native date picker; displays relative labels ("Today", "Tomorrow") and highlights overdue tasks in red
- **Completion toggle** — click the circular checkbox to mark tasks complete; completed tasks show strikethrough styling and fade to reduced opacity
- **Recurring tasks** — set tasks to repeat Daily, Weekly, or Monthly; completing a recurring task automatically creates the next occurrence with the correct due date

### Subtasks
- **Nested subtasks** within any task, each with its own completion checkbox
- **Progress bar** showing subtask completion at a glance
- **Collapsible** subtask lists to keep the UI clean
- Add and remove subtasks from the task edit modal

### Tags & Labels
- **Add tags** to any task for flexible categorization
- **Remove tags** with the inline X button
- **Double-click to rename** a tag directly on the task card
- **Search by tag** — the search bar matches against tag names

### Projects
- **Create multiple projects** to organize tasks into groups
- **Color-coded** project indicators with 8 color options
- **Switch between projects** by clicking in the sidebar
- **Edit and delete projects** — deleting a project moves its tasks to the first remaining project
- **Drag tasks to projects** — drag a task card onto a sidebar project to move it

### Filtering & Sorting
- **Status filter** — All, Active, or Completed
- **Priority filter** — All, High, Medium, or Low
- **Due date filter** — All, Today, This Week, or Overdue
- **Sort options** — Manual order, Priority, Due date, Alphabetical, or Newest first
- **Search** — real-time debounced search across task titles, descriptions, and tags

### Drag & Drop
- **Reorder tasks** by dragging within the task list; a blue drop indicator shows the insertion point
- **Move tasks between projects** by dragging a task card onto a project in the sidebar
- **Visual feedback** — dragged cards fade, drop targets highlight

### Keyboard Shortcuts
| Shortcut | Action |
|---|---|
| `Cmd/Ctrl + N` | Create new task |
| `Cmd/Ctrl + S` | Force save |
| `Cmd/Ctrl + D` | Toggle completion on focused task |
| `Cmd/Ctrl + Delete` | Delete focused task |
| `Arrow Up/Down` | Navigate between tasks |
| `/` | Focus search bar |
| `Escape` | Close modal |

### Theming
- **Light and dark mode** with a toggle in the header
- Smooth 400ms transition between themes
- Theme preference persists across sessions via localStorage

### Persistence
- All data saved to **localStorage** automatically
- **Debounced auto-save** — saves after 2 seconds of inactivity to avoid excessive writes
- **Force save** with `Cmd/Ctrl + S`
- **Save indicator** in the header shows "Saving..." / "Saved" status
- Data survives browser restarts; no server or account needed

### Collapsible Sidebar
- Toggle sidebar visibility with the hamburger menu button
- Sidebar state persists across sessions
- Projects and Filters sections can be independently collapsed

## Tech Stack

- **HTML5** — semantic markup with ARIA attributes for accessibility
- **CSS3** — CSS Grid layout, custom properties (CSS variables) for theming, smooth transitions and animations, responsive design
- **Vanilla JavaScript (ES6+)** — IIFE module pattern, event delegation, pub/sub event system, no dependencies

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/blendax/taskmanager46team.git
   ```
2. Open `index.html` in any modern browser — no server required.

Alternatively, serve it locally:
```bash
cd taskmanager46team
python3 -m http.server 8080
# Open http://localhost:8080
```

## Architecture

The app is structured as two JavaScript modules in a single file:

- **`TaskManager`** — Core data layer. Handles state management, CRUD operations, filtering, sorting, recurring task logic, theme management, and localStorage persistence with debounced auto-save. Exposes a pub/sub event system for UI reactivity.

- **`UI`** — Presentation layer. Handles DOM rendering, event delegation, inline editing, modal management, drag & drop, keyboard shortcuts, toast notifications, and search. Subscribes to `TaskManager` events to stay in sync with data changes.

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge). Requires ES6+ support and `localStorage`.
