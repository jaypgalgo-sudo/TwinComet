# TwinComet

Multi-project build and release engine with cycle-safe dependency orchestration.

**Tagline:** Orchestrating code like a cosmic DJ — clean, precise, unstoppable.

TwinComet is a deterministic automation engine for managing, building, and releasing multiple VS Code extensions or projects.  
It automatically resolves dependencies, detects cycles, handles version bumps, compiles, packages VSIX, and pushes releases — all in a safe, reproducible workflow.  

## Features

- Multi-project dependency-safe builds
- Automatic topological build ordering
- Cycle detection & failure propagation
- Version bumping & Git tagging
- VSIX packaging & GitHub release automation

## Quick Start

```bash
# Install dependencies
npm install

# Compile TypeScript
npx tsc

# Run the TwinComet engine
bash scripts/raptor_mini.sh
