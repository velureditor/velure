# Velure

A modular SDK for building complex interactive web components as extensible editors, with reusable capabilities designed for developers and AI agents.

## Built for AI Agents and Complex Components

Velure is designed to make heavy, complex components reusable by AI agents through a planned MCP server that will expose the components available in the library. Instead of asking an LLM to build and maintain a graphics engine or complex state system from scratch—potentially thousands of lines of code and subtle low-level behaviour—an agent can assemble and configure existing components.

Velure takes a generalist approach: almost any complex interactive component can be modelled as an editor. It ingests data, lets users manipulate it through a UI, and produces an output. The shared editor infrastructure is built once; domain-specific behaviour is added through plugins: Starters provide an editing environment, Tools transform state, and Exporters produce output. This model can apply to image, video, audio, document, 3D, calendar, dashboard, spreadsheet, and other workflows, allowing agents to work with reusable building blocks instead of maintaining their low-level internals.

## Architecture

The detailed architecture, module boundaries, and plugin responsibilities are documented in the [architecture guide](.clinerules/architecture.md).

## Getting Started

### Prerequisites

- **Node.js** >= 18.0.0
- **pnpm** (recommended package manager)

### Installation

```bash
pnpm install
```

### Development

Build all packages:

```bash
pnpm build
```

Run the development server with the example app:

```bash
pnpm serve
```

Then open `http://localhost:8080` in your browser.

### Testing

Run unit tests:

```bash
pnpm test:unit
```

### Linting

```bash
pnpm lint
```

## Usage

```javascript
import {
  appendEditor,
  setPlugins,
  plugin_fast,   // Starter — image editing environment
  plugin_crop,   // Tool — crop transformation
  plugin_filter, // Tool — filter transformation
  plugin_png,    // Exporter — PNG output
} from "./dist/velure.js";

// Register the plugins
setPlugins(plugin_fast, plugin_crop, plugin_filter, plugin_png);

// Initialise the editor
appendEditor(".my-editor", {
  locale: { /* ... */ },
});
```

> This example configures image editing.

## License

This project is proprietary software. A valid paid annual subscription is required for any use.

## Author

**Saifeddine Essid**

---

<p align="center">
  <a href="https://github.com/velureditor/velure">GitHub</a> •
  <a href="https://github.com/velureditor/velure/issues">Issues</a> •
  <a href="https://github.com/velureditor/velure#readme">Homepage</a>
</p>
