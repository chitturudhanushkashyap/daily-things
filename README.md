# Dayflow

A responsive, dependency-free daily planner. Open `index.html` in a browser or serve the folder with any static server.

Features: dated tasks, custom categories, priorities, task editing, search, completion filters, a focus timer, progress tracking, JSON export/import, and browser-local persistence. Sample tasks are included on first use and can be deleted.

## Vercel

Import this repository at https://vercel.com/new. Select **Other** as the framework. Leave the build command empty and use `.` as the output directory. Deploy.

Tasks are stored only in the current browser's localStorage. They do not sync across devices. Export a backup before clearing browser data. No credentials or backend configuration are needed.
