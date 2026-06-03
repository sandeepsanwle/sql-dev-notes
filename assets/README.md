# 🖼️ Assets

This folder holds images, diagrams, and other static assets used throughout the repository.

## What goes here

- ER diagrams (PNG/SVG exports)
- Architecture diagrams
- Screenshots of execution plans
- Any illustrations referenced by the notes

## Conventions

- Use descriptive names: `ecommerce-er-diagram.svg`, `btree-index.png`.
- Prefer **SVG** for diagrams (scalable, crisp).
- Reference assets with relative paths from a note, e.g.:

```markdown
![E-commerce ER Diagram](../assets/ecommerce-er-diagram.svg)
```

## Note on diagrams

Most diagrams in this repo are written **inline as [Mermaid](https://mermaid.js.org/)** so they render directly on GitHub and stay version-controlled as text. Use this folder for assets that can't be expressed as Mermaid (exported images, photos, etc.).
