# React Todo App

A clean, modern todo application built with **React** and **Vite**.

## Features

- Add, edit (double-click or Edit button), toggle, and delete todos
- Filter by All / Active / Completed
- Clear all completed todos at once
- Items-left counter
- Persists to `localStorage` so todos survive page reloads
- Responsive layout with a polished, modern UI

## Getting started

```bash
npm install
npm run dev
```

Then open the URL printed in the terminal (typically http://localhost:5173).

## Build

```bash
npm run build
npm run preview
```

## Project structure

```
src/
  App.jsx                  # Top-level state, filters, persistence
  main.jsx                 # React entry point
  styles.css               # Global styles
  components/
    TodoForm.jsx           # Input + add button
    TodoList.jsx           # Renders list of items
    TodoItem.jsx           # Single todo with toggle / edit / delete
```
