# sport-os-docs

[![CI](https://github.com/valentinmariusdynu-tech/sport-os-docs/actions/workflows/ci.yml/badge.svg)](https://github.com/valentinmariusdynu-tech/sport-os-docs/actions/workflows/ci.yml)

Platform documentation for Sport-OS — architecture guides, API references, and contribution guidelines.

## Stack
Docusaurus 3 · MDX · Mermaid · Node 20

## Structure
```
docs/
├── architecture/ — system design and ADRs
├── api/          — API reference (OpenAPI + prose)
├── guides/       — developer how-tos
└── firmware/     — SFR hardware documentation
src/
├── components/   — custom MDX components
└── pages/        — non-doc pages (landing, etc.)
static/           — images and diagrams
```

## Quick Start
```bash
npm install
npm run start     # dev server at http://localhost:3000
```

## Dev Commands
```bash
npm run build     # production build
npm run serve     # preview production build locally
npm run typecheck # TypeScript check
```

## Related Repos
| Repo | Role |
|---|---|
| [sport-os-backend](https://github.com/valentinmariusdynu-tech/sport-os-backend) | Documented here |
| [sport-os-mobile](https://github.com/valentinmariusdynu-tech/sport-os-mobile) | Documented here |
| [sport-os-ai](https://github.com/valentinmariusdynu-tech/sport-os-ai) | Documented here |
| [sport-os-infra](https://github.com/valentinmariusdynu-tech/sport-os-infra) | Documented here |
| [sfr-firmware](https://github.com/valentinmariusdynu-tech/sfr-firmware) | Documented here |
