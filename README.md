# SupaCode Slidev Starter

> Brand System v5-styled presentation deck. Cream surface, coral accent, Fraunces italic display, Edison voice on the divider slides.

## Quick start

```bash
pnpm install
pnpm dev
```

Open http://localhost:3030.

## Edit the deck

Everything is in `slides.md`. Slides separated by `---`. Layouts and components are standard Slidev:

```yaml
---
layout: default
---

# Slide heading
- Bullet
- Another bullet
```

## Build and export

```bash
pnpm build    # static SPA in dist/
pnpm export   # PDF export
```

## File map
```
supacode-slidev/
├── slides.md                     # The deck
├── components/EdisonQuote.vue    # Reusable quote block
├── styles/
│   └── layouts.css               # Brand v5 overrides
└── public/                       # Static assets
```

## License

MIT. — SupaCode · Let's build.
