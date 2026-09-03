# To Do List

A simple, project-based to-do list app built with vanilla JavaScript. Organize tasks into projects, track due dates and priorities, and everything persists locally in the browser.

**[Live demo](https://matgmarcelino.github.io/to-do-list-top/)**

## Features

- Create, rename, and delete projects (with a default "My Tasks" project that's always kept around)
- Add, edit, complete, and delete tasks within a project
- Tasks support a title, due date, priority (`low`, `medium`, `high`, `none`), and description
- Sidebar lists all projects with their tasks, and can be expanded/collapsed per project
- Main view shows the active project's tasks as cards, sorted by due date
- Data is persisted to `localStorage`, so your projects and tasks survive a page reload

## Tech Stack

- Vanilla JavaScript (ES modules), no framework
- Webpack for bundling and dev server
- `gh-pages` for deployment to GitHub Pages

## Project Structure

```
src/
  index.html              # App shell and dialog markup
  style.css               # Global styles
  js/
    index.js              # Entry point: wires up DOM events and rendering
    api/
      project.js          # Project factory
      task.js              # Task factory
      projectsManager.js  # In-memory project/task state and mutations
      storage.js           # localStorage persistence
    components/
      cards.js             # Renders task cards in the main view
      sidebar.js            # Renders the project/task sidebar
      header.js             # Renders the active project's header
      modals.js             # Reads/fills the project and task modal forms
```

## Getting Started

Install dependencies:

```bash
npm install
```

Start the dev server (opens the app in your browser with hot reload):

```bash
npm start
```

Build for production (outputs to `dist/`):

```bash
npm run build
```

Deploy the production build to GitHub Pages:

```bash
npm run deploy
```
