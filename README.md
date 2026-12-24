# Scrollfolio v1

The original version of Scrollfolio, my scroll-driven portfolio wall. A full-screen avatar shrinks into the centre of a 5 × 3 grid of projects as you scroll, using CSS scroll-driven animations.

> **You're on the `v1` branch, which keeps the first version as it was.**
> The current version is on [`main`](https://github.com/namans1201/Scrollfolio/tree/main) and live at **[projectlibrary.indevs.in](https://projectlibrary.indevs.in)**. The two branches have separate histories, so `v1` should not be merged into `main`.

## How it flows

![Four stages of the scroll animation, from full-screen avatar to finished project wall](docs/screenshots/flow.jpg)

1. **Open.** The avatar card fills the screen.
2. **Scroll.** The card shrinks towards the centre cell of the grid.
3. **Reveal.** Three layers of project cards fade and scale in around it, each with its own easing.
4. **Settle.** The wall is complete: 14 projects plus the avatar. Every project card opens its GitHub repository.

Once the wall has settled, hovering over the avatar flips it to show my GitHub accounts:

![The avatar card flipped to show GitHub profile links](docs/screenshots/flip.jpg)

## From v1 to the current version

```mermaid
flowchart LR
    A["v1<br/>avatar card shrinks into the grid"] --> B["Landscape desk scene<br/>narrows to the avatar"]
    B --> C["main<br/>tuned, optimised and deployed"]
    C --> D["projectlibrary.indevs.in"]
```

This version was originally a separate repository called `projects-library`. Its landscape hero became the first commit on `main`.

![v1 and the current version compared at the start and end of the scroll](docs/screenshots/compare.jpg)

| | v1 | Current version |
|---|---|---|
| Opening | Avatar on a plain card | Full desk scene that narrows to the avatar |
| Project names | Not shown on the cards | Shown on hover or keyboard focus |
| Cursor | Default | Ink trail drawn with WebGL |
| Images | PNG | Compressed JPG and WebP |
| Production build | about 41 MB | about 4 MB |
| Status | Kept as the original version | Live and current |

## How it works

The animation is declared in CSS with `view-timeline`, `animation-timeline` and `animation-range`, so the scroll position drives it directly. Subgrid keeps the three layers aligned to the same 5 × 3 grid. In browsers without scroll-driven animations, GSAP ScrollTrigger plays an equivalent version.

A small React hook measures the screen to set the hero's starting size, and marks when the wall has settled so the card can't flip mid-scroll.

**Built with** React 19, TypeScript, Vite, CSS scroll-driven animations, CSS subgrid and GSAP.

## Run it locally

```bash
git clone --branch v1 --single-branch https://github.com/namans1201/Scrollfolio.git
cd Scrollfolio
npm install
npm run dev
```

| Command | What it does |
|---|---|
| `npm run dev` | Starts the dev server |
| `npm run build` | Type-checks and builds for production |
| `npm run preview` | Serves the production build |
| `npm run lint` | Runs ESLint |

## Where things are

| File | Contents |
|---|---|
| [`src/data.ts`](src/data.ts) | The project list, in three layers |
| [`src/styles/playbook.css`](src/styles/playbook.css) | The scroll timelines and grid |
| [`src/hooks/usePlaybook.ts`](src/hooks/usePlaybook.ts) | Hero sizing and the GSAP fallback |
| [`src/App.tsx`](src/App.tsx) | Page layout |
