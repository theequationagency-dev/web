# Lume Web Portal Framework

> **TYPE: PLATFORM (EXTERNAL)** | Action needed: `web` is a very generic name. Confirm if this repo belongs in this org or should be archived/transferred.
> **Note:** This is the **Lume Web Portal Framework** — a React/TypeScript micro-frontend monorepo. It does not appear to be an Equation Agency project.

---

A modern, modular portal framework built with React, TypeScript, and Module Federation for creating scalable micro-frontend applications.

## Architecture Overview

This monorepo uses **pnpm workspaces** and **Turbo** for build orchestration, featuring a sophisticated plugin architecture with **Module Federation** that enables independent development and deployment of portal functionality.

### Core Components

**Portal Framework (`libs/portal-framework-*`)**
- `portal-framework-core`: Core framework providing plugin management, routing, and component loading infrastructure
- `portal-framework-ui`: React components and UI layer built on top of the core framework
- `portal-framework-ui-core`: Shared UI components and styling (Tailwind CSS)
- `portal-framework-auth`: Authentication-related functionality

**Applications (`apps/*`)**
- `portal-app-shell`: Main application host that orchestrates plugins
- `portal-frontend`: Public-facing marketing site
- `portal-storybook`: Component documentation and testing

## Quick Start

```bash
pnpm install
pnpm dev
```

See original README history for full documentation.

---

*Lume Web Portal Framework — MIT License*
