<div align="center">

# 🎨 UI/UX Arsenal

**Design tokens · UI kit · single-file templates — dark-glass aesthetic, zero build step.**

[![License: MIT](https://img.shields.io/badge/License-MIT-8b5cf6?style=flat-square)](LICENSE)
[![Templates](https://img.shields.io/badge/templates-4-06b6d4?style=flat-square)](templates/)
[![Zero dependencies](https://img.shields.io/badge/dependencies-0-22c55e?style=flat-square)](#quick-start)
[![Live previews](https://img.shields.io/badge/live-previews-f59e0b?style=flat-square)](https://wilfried-25.github.io/ui-ux-arsenal/templates/landing-glass.html)

A UI/UX collection by [wilfried-25](https://github.com/wilfried-25).
No framework lock-in. Every template is one self-contained HTML file:
open it, study it, copy what you like, ship your own version.

</div>

## ✨ Previews

| Landing glass | Dashboard dark |
|---|---|
| [![Landing glass](previews/landing-glass.jpg)](https://wilfried-25.github.io/ui-ux-arsenal/templates/landing-glass.html) | [![Dashboard dark](previews/dashboard-dark.jpg)](https://wilfried-25.github.io/ui-ux-arsenal/templates/dashboard-dark.html) |
| SaaS landing · hero, features, pricing, FAQ · [live ↗](https://wilfried-25.github.io/ui-ux-arsenal/templates/landing-glass.html) | Admin dashboard · charts, stat cards, table · [live ↗](https://wilfried-25.github.io/ui-ux-arsenal/templates/dashboard-dark.html) |

| Portfolio | Pricing |
|---|---|
| [![Portfolio](previews/portfolio.jpg)](https://wilfried-25.github.io/ui-ux-arsenal/templates/portfolio.html) | 3-tier pricing with monthly/yearly toggle, comparison table and FAQ. |
| Creator portfolio · project grid, services, contact · [live ↗](https://wilfried-25.github.io/ui-ux-arsenal/templates/portfolio.html) | [live ↗](https://wilfried-25.github.io/ui-ux-arsenal/templates/pricing.html) · [`templates/pricing.html`](templates/pricing.html) |

## 📦 What's inside

| Piece | Path | What it is |
|---|---|---|
| Design tokens | [`tokens/`](tokens/) | Dark-first token set as JSON + CSS variables: color scales, spacing, radius, shadows, typography, motion |
| UI kit | [`ui-kit/`](ui-kit/) | Live component demo: buttons, cards, inputs, badges, nav, modal, toast, table, pricing toggle |
| Landing template | [`templates/landing-glass.html`](templates/landing-glass.html) | SaaS landing — hero, features, pricing, FAQ, CTA, scroll animations |
| Dashboard template | [`templates/dashboard-dark.html`](templates/dashboard-dark.html) | Admin dashboard — sidebar, stat cards, SVG chart, data table |
| Pricing template | [`templates/pricing.html`](templates/pricing.html) | 3-tier pricing with monthly/yearly toggle |
| Portfolio template | [`templates/portfolio.html`](templates/portfolio.html) | Creator portfolio with project grid and contact CTA |
| UI prompts | [`prompts/ui-prompts.md`](prompts/ui-prompts.md) | 20 copy-ready prompts for generating UI with AI, constraints baked in |
| UX audit checklist | [`checklists/ux-audit-checklist.md`](checklists/ux-audit-checklist.md) | The practical checklist run before anything ships |

## 🚀 Quick start

```bash
git clone https://github.com/wilfried-25/ui-ux-arsenal.git
cd ui-ux-arsenal
open templates/landing-glass.html   # or just double-click the file
```

Use the tokens in your own project:

```html
<link rel="stylesheet" href="tokens/tokens.css">
<style>
  .card{
    background:var(--surface);
    border:1px solid var(--border);
    border-radius:var(--radius-xl);
    padding:var(--space-6);
    box-shadow:var(--shadow-inner),var(--shadow-md);
    transition:transform var(--dur-base) var(--ease-emphasized);
  }
</style>
```

## 🧭 Design principles

1. **Dark-first, glass, restrained.** One accent gradient, neutral surfaces, glow used sparingly.
2. **Tokens before components.** Every value traces back to `tokens/` — change the token, change the product.
3. **Motion with intent.** 160–420ms, emphasized easing, `prefers-reduced-motion` respected.
4. **Mobile is not an afterthought.** Every template is responsive down to 360px.
5. **Zero dependencies.** Vanilla HTML/CSS/JS. Google Fonts is the only external call, and it's optional.

## 🧰 More collections

- 🧰 [free-tools-arsenal](https://github.com/wilfried-25/free-tools-arsenal) — curated free AI, video, design and coding tools
- 🤖 [agent-skills](https://github.com/wilfried-25/agent-skills) — battle-tested AI agent skills

## 📄 License

**MIT** — use it in personal and commercial projects, attribution appreciated.

Built by [wilfried-25](https://github.com/wilfried-25).
