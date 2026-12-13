# Low-Code Workflow Engine – Practicum Project

> A visual, graph-based editor for building and managing automated workflows, developed by a team of four during my software development practicum at **Softtek** (2026).

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![React Flow](https://img.shields.io/badge/React_Flow-FF0072)
![Zustand](https://img.shields.io/badge/Zustand-443E38)

> **About this repository:** the project's source code belongs to the organization and is not public.
> This repository is a **showcase** of the product and of **my personal contributions** to it.

---

## Table of contents

- [The product](#the-product)
- [My contributions](#my-contributions)
- [Tech stack](#tech-stack)
- [Team workflow](#team-workflow)
- [Screenshots](#screenshots)
- [What I learned](#what-i-learned)

---

## The product

A **low-code workflow engine** lets users design automated processes visually, by placing steps (nodes) on a canvas and connecting them (edges), instead of writing code.

Main capabilities:
- An interactive **graph editor** for building workflows
- **Saving and loading** workflows through a REST API
- **Managing** workflows: listing, creating and editing
- **Sign-in** and user-facing management screens

---

## My contributions

### Graph-based workflow editor
Built interactive editor components with **React Flow**:
- **Node and edge management:** adding, connecting, moving and removing steps on the canvas
- **Node Palette:** a panel of available step types that can be added to the workflow
- **Node Inspector:** a side panel for viewing and editing the selected node's properties

### Centralized state management
Implemented the editor's state with **Zustand**:
- **Change tracking**, so every edit to the workflow is recorded
- **Dirty state**, so the app knows when there are unsaved changes
- **Undo / redo** for editor actions

### API integration
- Integrated **REST APIs** for workflow persistence (save and load)
- Kept application state **synchronized** with the server

### Application screens
- Workflow **management** and **creation** interfaces
- **Sign-in** interface

---

## Tech stack

| Area | Technology |
|---|---|
| Language | TypeScript |
| Framework | React, Next.js |
| Styling | Tailwind CSS |
| Graph editor | React Flow |
| State management | Zustand |
| Server communication | REST APIs |
| Collaboration | Git, GitHub |

---

## Team workflow

A four-developer team working with professional development practices:
- **Feature branches** for every change
- **Pull requests** and **code reviews** before merging
- Shared **development standards** across the team

---

## Screenshots

<!-- TODO: add screenshots or a short demo GIF of the editor (only with the organization's approval, and without sensitive data). -->

| Workflow editor | Node Inspector |
|---|---|
| _screenshot coming soon_ | _screenshot coming soon_ |

---

## What I learned

<!-- TODO: write 2–3 points in your own words. Examples to adapt:
- Designing state for an interactive editor, where undo/redo and dirty state must stay consistent
- Working with a graph library and keeping UI state and server state in sync
- Working in a team through pull requests and code reviews
-->

---

## Author

**Tamar Drain**, Software Developer
<!-- TODO: add LinkedIn URL -->
