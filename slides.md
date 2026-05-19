---
theme: seriph
background: '#F4F4F1'
class: 'text-ink'
highlighter: shiki
lineNumbers: false
info: |
  ## SupaCode Slidev Starter
  Editorial-mode presentation template — Brand System v5.

  Built by [SupaCode](https://supacode.dev).
drawings:
  persist: false
transition: slide-left
mdc: true
title: SupaCode Slidev Starter
hideInToc: true
---

# Editorial slides,<br/>without the boilerplate.

<div class="pt-8 text-ink-soft text-lg">
A SupaCode-themed Slidev deck. Cream surface, coral accent, Fraunces italic display.
</div>

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-3 py-2 cursor-pointer border border-ink hover:bg-coral hover:text-paper transition">
    Press Space to advance →
  </span>
</div>

<div class="abs-br m-6 font-mono text-xs uppercase tracking-widest opacity-60">
  SUPACODE · v0.1
</div>

---
layout: default
class: 'text-ink'
---

# Five things this template does for you

<v-clicks>

- **Brand System v5 surface** — cream, coral, ink, square corners
- **Fraunces italic** for display headings; Inter Tight for body
- **Edison voice** on the title and divider slides
- **Conservative supply-chain stance** — pinned Slidev minor
- **Easy export** — `pnpm export` writes a PDF; `pnpm build` writes a static site

</v-clicks>

<style>
  h1 { font-family: Fraunces, serif; font-style: italic; font-weight: 500; color: #1A1A1A; }
  ul li { line-height: 1.8; }
</style>

---
layout: quote
---

# &ldquo;Aviation visibility check, sir. Pre-flight green across the board.&rdquo;

<div class="pt-4 font-mono text-xs uppercase tracking-widest text-mute">
  — Edison, the SupaCode persona
</div>

<style>
  h1 {
    font-family: Fraunces, serif;
    font-style: italic;
    font-weight: 500;
    font-size: 2.5rem;
    line-height: 1.2;
    color: #B84628;
    max-width: 28ch;
  }
</style>

---
layout: two-cols
---

# Editing this deck

The deck is a single `slides.md`. Each slide is separated by `---`.

```yaml
---
layout: default
---

# Slide heading
- Bullet one
- Bullet two
```

Add your own components in `components/` and use them inline as Vue components.

::right::

# Running it

```bash
pnpm install
pnpm dev          # interactive editor
pnpm build        # static SPA
pnpm export       # PDF
```

Slidev is built on Vue 3 + Vite + UnoCSS. Edit anything; HMR reloads instantly.

---
layout: center
class: 'text-center'
---

# Let&rsquo;s build.

<div class="pt-8 font-mono text-xs uppercase tracking-widest text-mute">
  supacode.dev
</div>

<style>
  h1 {
    font-family: Fraunces, serif;
    font-style: italic;
    font-weight: 500;
    color: #D85A3E;
    font-size: 4rem;
  }
</style>
