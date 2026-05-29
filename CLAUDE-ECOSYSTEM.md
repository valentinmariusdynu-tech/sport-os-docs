# CLAUDE-ECOSYSTEM.md — sport-os

## Arhitectură multirepo

| Repo | Rol | Stack |
|------|-----|-------|
| sport-os-backend | API + DB | FastAPI, PostgreSQL, Alembic |
| sport-os-mobile | App mobil | React Native |
| sport-os-ai | AI layer | Python, modele ML |
| sport-os-infra | Infrastructură | Docker, Hetzner CX22→CX32 |
| sport-os-docs | Documentație | ADR-uri, wiki |
| sfr-firmware | Firmware | dispozitive hardware |

## Decizii arhitecturale (ADR)
- D-NEW-01: backend dev — 1 mid full-time, 4.000 EUR/2 luni
- D-NEW-03: Hetzner Cloud CX22→CX32, Helsinki sau Nuremberg
- D-NEW-05: AI layer în sport-os-ai repo separat

## Flux de lucru
1. Feature branch din main
2. PR cu tests verzi
3. Review obligatoriu
4. Merge în main
