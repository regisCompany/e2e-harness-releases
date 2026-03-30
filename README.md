# E2E Test Harness — Desktop Extension Releases

Download the latest `.mcpb` file from [Releases](https://github.com/regisCompany/e2e-harness-releases/releases) and double-click to install in Claude Desktop.

This extension adds automated DOM assertion checking, tiered evaluation, and self-healing selectors to the [E2E Test Harness](https://claude.ai/cowork) Cowork plugin.

## Quick Start

1. Install the **E2E Harness** plugin in [Claude Cowork](https://claude.ai/cowork)
2. Download the latest `.mcpb` from [Releases](https://github.com/regisCompany/e2e-harness-releases/releases)
3. Double-click to install in Claude Desktop
4. When prompted, point to your project's `e2e.config.json`
5. Start a new Cowork session
6. Run: `/e2e-harness run TC-1.01`

## What It Does

- **check_assertions** — connects to Chrome via CDP, runs all DOM assertions, returns verdict
- **Tiered evaluation** — deterministic checks first (free, instant), LLM judge for ambiguous cases
- **Self-healing selectors** — auto-updates stale CSS selectors when the app's DOM changes
- **Auto-launches Chrome** with debug port when needed

## Requirements

- Claude Desktop (macOS)
- Node.js 20+
- The E2E Harness plugin installed in Cowork
