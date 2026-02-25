# ng-workflow-builder

A visual drag-and-drop workflow builder built with **Angular 17** (standalone components). Design, configure, and publish data integration workflows through an interactive canvas — no backend required to get started.

---

## What It Does

This tool lets you visually design data workflows by connecting **source**, **destination**, and **switch** nodes on a canvas. Once a workflow is ready, you can publish it and get both a raw config payload and a processed execution payload (topologically sorted).

### Use Cases
- Designing ETL / data integration pipelines visually
- Configuring scheduled file transfers (SFTP, NAS, S3)
- Setting up automated email or fax delivery workflows
- Prototyping workflow logic before implementing it in a backend engine

---

## Features

| Feature | Details |
|---|---|
| **Visual Canvas** | Drag-and-drop nodes, draw connections, pan & zoom |
| **Node Types** | Source, Destination, Switch |
| **Source Connectors** | Amazon S3, MySQL, NAS, PostgreSQL, SFTP |
| **Destination Connectors** | Amazon S3, E-Mail, FAX, NAS, SFTP |
| **Node Configuration** | Per-node config panel: query editor, field mappings, path settings |
| **Pre/Post Processing** | Attach scripts (SQL, Python, Bash, JS) or webhooks per node |
| **Workflow Settings** | Trigger (manual / cron scheduler), retry policy, notifications |
| **Publish** | Generates RAW config + PROCESSED execution payload (topo-sorted), POSTs to endpoint |
| **Undo / Redo** | Full history stack — Ctrl+Z / Ctrl+Y or toolbar buttons |
| **Keyboard Shortcuts** | Delete node, Escape deselect, Ctrl+Z/Y undo/redo |
| **Rich Text Editor** | Quill.js for email/fax body fields |
| **Code Editor** | Monaco Editor (VS Code engine) for SQL/script fields |
| **Light Theme** | Clean GitHub-style light UI throughout |

---

## Tech Stack

- **Angular 17** — standalone components, `OnPush` change detection
- **RxJS** — `BehaviorSubject` state management in `WorkflowService`
- **SVG** — canvas rendering (nodes, edges, minimap)
- **Monaco Editor 0.44** — via CDN (AMD loader)
- **Quill.js 1.3.7** — via CDN
- **Google Fonts** — JetBrains Mono, Material Icons

No additional npm packages are required beyond the standard Angular CLI setup.

---

## Getting Started

### Prerequisites
- Node.js 18+
- Angular CLI 17+

```bash
npm install -g @angular/cli
```

### Install & Run

```bash
git clone https://github.com/YOUR_USERNAME/ng-workflow-builder.git
cd ng-workflow-builder
npm install
ng serve
```

Open [http://localhost:4200](http://localhost:4200)

---

## Project Structure

```
src/app/
├── models/
│   └── workflow.model.ts          # All TypeScript interfaces and types
├── services/
│   └── workflow.service.ts        # State management, undo/redo, publish payload builder
└── components/
    ├── toolbar/                   # Top bar: Add node, Undo/Redo, Publish
    ├── canvas/                    # SVG drag-and-drop canvas + minimap
    ├── sidebar/                   # Node palette + workflow stats
    ├── node-config/               # Right panel: per-node settings form
    ├── workflow-settings/         # Right panel: global workflow settings
    ├── quill-editor/              # Reusable rich-text editor (ControlValueAccessor)
    └── monaco-editor/             # Reusable code editor (ControlValueAccessor)
```

---

## Publish Payload

Clicking **Publish** generates two payloads:

**RAW** — full workflow config as-is (use for saving/loading):
```json
{
  "name": "My Workflow",
  "nodes": [ ... ],
  "edges": [ ... ],
  "settings": { ... }
}
```

**PROCESSED** — topologically sorted execution steps with only relevant fields per connector type (use for workflow engine):
```json
{
  "workflowName": "My Workflow",
  "trigger": { "type": "scheduler", "cronExpression": "0 9 * * 1-5" },
  "executionSteps": [
    { "id": "node-1", "type": "source", "connectionType": "SFTP", "label": "Input Files", ... },
    { "id": "node-2", "type": "destination", "connectionType": "E-Mail", "destinationConfig": { "emailTo": "...", "emailSubject": "..." } }
  ]
}
```

---

## Integrating into an Existing Angular Project
https://github.com/augustinraja2209/ng-workflow-builder/tree/main
1. Copy the `src/app/models/`, `src/app/services/`, and `src/app/components/` folders into your project
2. Add CDN tags to your `index.html` (see below)
3. Add `provideHttpClient()` to your `app.config.ts`
4. Add a route pointing to `AppComponent` (or rename it to `WorkflowPageComponent`)

**Required CDN tags for `index.html`:**
```html
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;700;800&display=swap" rel="stylesheet">
<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
<link href="https://cdn.quilljs.com/1.3.7/quill.snow.css" rel="stylesheet">
<script src="https://cdn.quilljs.com/1.3.7/quill.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/monaco-editor@0.44.0/min/vs/loader.js"></script>
<script>
  require.config({ paths: { vs: 'https://cdn.jsdelivr.net/npm/monaco-editor@0.44.0/min/vs' } });
</script>
```

---

## License

MIT
