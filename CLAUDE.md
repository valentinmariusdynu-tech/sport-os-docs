# CLAUDE.md — sport-os-docs

## Purpose
Docusaurus 3 documentation site for the Sport-OS platform. Covers architecture, API references, developer guides, and SFR hardware docs.

## Stack
- Docusaurus 3, MDX
- Mermaid (diagrams-as-code)
- Node 20, TypeScript

## Key Directories
- `docs/architecture/` — system design docs and ADRs
- `docs/api/` — API references (prose + OpenAPI snippets)
- `docs/guides/` — developer how-to guides
- `docs/firmware/` — SFR device documentation
- `src/components/` — custom MDX React components
- `static/` — images and static assets

## Dev Commands
```bash
npm run start       # dev server
npm run build       # production build
npm run serve       # preview prod build
```

## Conventions
- One file per concept; keep docs files under 300 lines
- Use Mermaid for architecture diagrams (renders natively in Docusaurus)
- ADRs in `docs/architecture/decisions/` with format `NNN-title.md`
- API changes must be documented before merge

## Related Repos
- All other sport-os repos — this is the single documentation hub
