# Lumio — CRM Dashboard

A premium, enterprise-grade CRM dashboard UI built with React, Tailwind CSS, Recharts and Lucide icons.

Currently only the **Leads** workspace is fully wired up (filters, search, tabs, table, pagination, lead drawer, add lead modal). Every other sidebar link opens a "Page in progress" placeholder.

## Getting started

```bash
npm install
npm start
```

The app runs at [http://localhost:3000](http://localhost:3000).

## Build for production

```bash
npm run build
```

This outputs a production build into the `build/` folder.

## Tech stack

- React 18 (Create React App / react-scripts)
- Tailwind CSS 3
- Recharts (charts)
- Lucide React (icons)

## Project structure

```
src/
  App.jsx       -> the entire dashboard (sidebar, topbar, leads workspace, etc.)
  index.js      -> React entry point
  index.css     -> Tailwind directives + base styles
public/
  index.html    -> HTML shell
tailwind.config.js
postcss.config.js
package.json
```
