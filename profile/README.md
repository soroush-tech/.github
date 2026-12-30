<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=28&duration=2600&pause=900&color=00FC40&center=true&vCenter=true&width=900&lines=soroush.tech;Design+systems%2C+tooling+%26+the+web;Built+in+the+open)](https://soroush.tech)

**Open-source building blocks for the modern web.**

Small, focused, fully-typed TypeScript packages — each one ships its own types, a license, and 100% test coverage.

<a href="https://www.npmjs.com/org/soroush.tech"><img alt="npm org" src="https://img.shields.io/badge/npm-@soroush.tech-CB3837?style=for-the-badge&logo=npm&logoColor=white"></a>
<a href="https://www.npmjs.com/org/umber-style"><img alt="UmberStyle on npm" src="https://img.shields.io/badge/npm-@umber--style-8A3324?style=for-the-badge&logo=npm&logoColor=white"></a>
<a href="https://www.npmjs.com/org/gild-ui"><img alt="Gild UI on npm" src="https://img.shields.io/badge/npm-@gild--ui-D4A017?style=for-the-badge&logo=npm&logoColor=white"></a>
<a href="https://soroush.tech"><img alt="Website" src="https://img.shields.io/badge/soroush.tech-00FC40?style=for-the-badge&logo=googlechrome&logoColor=black"></a>

</div>

---

## ✨ Highlights

Three projects, each built on the one before: **UmberStyle** styles it, **Gild UI** gives it components,
and **Soroush Studio** designs it while it runs.

### [UmberStyle](https://github.com/soroush-tech/umber-style)

[![npm](https://img.shields.io/npm/v/%40umber-style%2Freact?color=8A3324&label=npm)](https://www.npmjs.com/package/@umber-style/react)
[![downloads](https://img.shields.io/npm/dm/%40umber-style%2Freact?color=181717&label=downloads)](https://www.npmjs.com/package/@umber-style/react)

One styling engine for React, Vue, React Native and plain JavaScript. Theme tokens are CSS variables, so
switching a theme re-renders nothing. It works in server components, brings typed animation, and can write
your static styles to CSS files at build time with Vite or Next.js.

```tsx
import { styled } from '@umber-style/react'

const Card = styled('div')(({ theme }) => ({
  padding: theme.spacing.md,
  background: theme.palette.surface,
  '&:hover': { background: theme.palette.raised },
}))
```

| Platform | Package |
| --- | --- |
| React | [`@umber-style/react`](https://www.npmjs.com/package/@umber-style/react) |
| Next.js | [`@umber-style/next`](https://www.npmjs.com/package/@umber-style/next), beside the React package |
| Vue | [`@umber-style/vue`](https://www.npmjs.com/package/@umber-style/vue) |
| React Native | [`@umber-style/react-native`](https://www.npmjs.com/package/@umber-style/react-native) |
| Animation, on each of them | [`@umber-style/motion`](https://www.npmjs.com/package/@umber-style/motion) |

Try it in your browser:
[React](https://stackblitz.com/github/soroush-tech/umber-style/tree/main/examples/showcase?file=src/App.tsx) ·
[Next.js](https://stackblitz.com/github/soroush-tech/umber-style/tree/main/examples/next?file=app/page.tsx) ·
[Vue](https://stackblitz.com/github/soroush-tech/umber-style/tree/main/examples/vue?file=src/App.vue) ·
[React Native](https://stackblitz.com/github/soroush-tech/umber-style/tree/main/examples/react-native?file=App.tsx)
— or read the [docs](https://github.com/soroush-tech/umber-style/blob/main/docs/README.md).

### [Gild UI](https://github.com/soroush-tech/gild-ui)

[![npm](https://img.shields.io/npm/v/%40gild-ui%2Freact?color=D4A017&label=npm)](https://www.npmjs.com/package/@gild-ui/react)
[![downloads](https://img.shields.io/npm/dm/%40gild-ui%2Freact?color=181717&label=downloads)](https://www.npmjs.com/package/@gild-ui/react)

A design system built on UmberStyle: the same components, props and themes for
[React](https://www.npmjs.com/package/@gild-ui/react), [Vue](https://www.npmjs.com/package/@gild-ui/vue) and
[React Native](https://www.npmjs.com/package/@gild-ui/react-native), with a
[command line](https://www.npmjs.com/package/@gild-ui/cli) that sets it up in your app or starts a new one.
Markdown editing and rendering come as packages of their own, and an
[MCP server](https://www.npmjs.com/package/@gild-ui/mcp) lets AI coding tools read the components and tokens.

### [Soroush Studio](https://soroush.studio)

<a href="https://soroush.studio"><img alt="Early access" src="https://img.shields.io/badge/early_access-soroush.studio-6DC791?style=flat-square"></a>

Design your live product, right where it runs. The studio opens your running app as the canvas — its pages,
its data, its components — and every change made on it lands in the code as a normal commit.

---

## 📦 Packages

More reusable pieces published to npm, most under the [`@soroush.tech`](https://www.npmjs.com/org/soroush.tech) scope.

### [`@soroush.tech/styled-system`](https://www.npmjs.com/package/@soroush.tech/styled-system)

[![npm](https://img.shields.io/npm/v/%40soroush.tech%2Fstyled-system?color=00FC40&label=npm)](https://www.npmjs.com/package/@soroush.tech/styled-system)
[![downloads](https://img.shields.io/npm/dm/%40soroush.tech%2Fstyled-system?color=181717&label=downloads)](https://www.npmjs.com/package/@soroush.tech/styled-system)

A type-safe styled-props design system. Build components from theme tokens with `system()` — spacing,
color, typography, and variants, all inferred from your theme with zero manual union types.

### [`@soroush.tech/vite-plugin-msw-server`](https://www.npmjs.com/package/@soroush.tech/vite-plugin-msw-server)

[![npm](https://img.shields.io/npm/v/%40soroush.tech%2Fvite-plugin-msw-server?color=FF6A33&label=npm)](https://www.npmjs.com/package/@soroush.tech/vite-plugin-msw-server)
[![downloads](https://img.shields.io/npm/dm/%40soroush.tech%2Fvite-plugin-msw-server?color=181717&label=downloads)](https://www.npmjs.com/package/@soroush.tech/vite-plugin-msw-server)

🎭 **Made for end-to-end tests.** Mock the *server side* of your app — runs an `msw/node` server inside
Vite so SSR data loaders and SSG prerendering resolve against your mocks. No network flake, no seeded backend.

### [`@soroush.tech/playwright-coverage`](https://www.npmjs.com/package/@soroush.tech/playwright-coverage)

[![npm](https://img.shields.io/npm/v/%40soroush.tech%2Fplaywright-coverage?color=2EAD33&label=npm)](https://www.npmjs.com/package/@soroush.tech/playwright-coverage)
[![downloads](https://img.shields.io/npm/dm/%40soroush.tech%2Fplaywright-coverage?color=181717&label=downloads)](https://www.npmjs.com/package/@soroush.tech/playwright-coverage)

Collect V8 coverage from your Playwright runs and fold it into your coverage report — so e2e counts
toward the same 100% bar as unit and component tests.

### [`@soroush.tech/bench`](https://www.npmjs.com/package/@soroush.tech/bench)

[![npm](https://img.shields.io/npm/v/%40soroush.tech%2Fbench?color=2496ED&label=npm)](https://www.npmjs.com/package/@soroush.tech/bench)
[![downloads](https://img.shields.io/npm/dm/%40soroush.tech%2Fbench?color=181717&label=downloads)](https://www.npmjs.com/package/@soroush.tech/bench)

Run A/B function and package-version benchmarks inside a CPU/RAM-pinned Docker sandbox —
stable numbers on noisy machines, results as markdown tables.

### [`oxfmt-quick`](https://www.npmjs.com/package/oxfmt-quick)

[![npm](https://img.shields.io/npm/v/oxfmt-quick?color=32F3E9&label=npm)](https://www.npmjs.com/package/oxfmt-quick)
[![downloads](https://img.shields.io/npm/dm/oxfmt-quick?color=181717&label=downloads)](https://www.npmjs.com/package/oxfmt-quick)

🧹 **For the [Oxc](https://oxc.rs) toolchain.** Runs `oxfmt` on the files you actually changed and
re-stages them — what `pretty-quick` is to Prettier. A file staged and then edited again is
formatted but deliberately left unstaged, so a commit is never widened with work you chose not to
stage. Published unscoped, in [its own repository](https://github.com/soroush-tech/oxfmt-quick).

---

## ⚙️ Actions

### [`soroush-tech/bench-action`](https://github.com/soroush-tech/bench-action)

A benchmark gate for CI: discovers your `*.bench.ts` files, runs them with `@soroush.tech/bench`
in a pinned-CPU sandbox, fails the job when a case drops below your minimum speed ratio, and
keeps one sticky PR comment with the results — posted as the bench bot via an OIDC-verified
relay, zero token setup.

On the [GitHub Marketplace](https://github.com/marketplace/actions/soroush-bench) · branded
comments via the [bench GitHub App](https://github.com/apps/soroush-bench).

```yaml
- uses: soroush-tech/bench-action@v1
  with:
    bench-dir: bench
    baseline-case: previous
    min-ratio: '80'
```

---

## 🎯 How we build

- **Fully typed** — strict TypeScript, no `any`, types inferred not hand-written.
- **100% coverage** — every published package, enforced. No ignore pragmas.
- **Zero-bloat deps** — packages stay decoupled; you own your framework and versions.
- **Open by default** — MIT-licensed, developed in the open.

## 🧰 Built with

<p>
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
<img alt="React" src="https://img.shields.io/badge/React-149ECA?style=flat-square&logo=react&logoColor=white">
<img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white">
<img alt="Vue" src="https://img.shields.io/badge/Vue-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white">
<img alt="Vite" src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white">
<img alt="Vitest" src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white">
<img alt="Playwright" src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white">
<img alt="MSW" src="https://img.shields.io/badge/MSW-FF6A33?style=flat-square&logo=mockserviceworker&logoColor=white">
<img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white">
<img alt="pnpm" src="https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white">
</p>

<div align="center">

**[🌐 soroush.tech](https://soroush.tech)** · **[📦 npm](https://www.npmjs.com/org/soroush.tech)**

<sub>Need a break? <a href="https://minesweeper.is/">Play Minesweeper</a> 💣</sub>

</div>
