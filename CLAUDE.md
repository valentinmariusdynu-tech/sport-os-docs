# sport-os-docs — Stack Conventions

## Stack
- Docusaurus 3.x (Node.js 20+)
- Markdown / MDX
- Mermaid for diagrams (built-in)

## Code Conventions
- All docs in docs/ directory
- Front matter required: title, sidebar_position
- Internal links use relative paths only
- Code samples must match the referenced repo version

## Testing
- npm run build must pass with zero warnings
- docusaurus-plugin-broken-link-checker in CI

## Git
- Conventional commits (docs: prefix)
- PRs require one team reviewer
- Deploy preview on every PR (Netlify or GitHub Pages)
