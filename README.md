# Scrollfolio

A portfolio that builds itself as you scroll. A full-screen desk scene narrows to an avatar, then a 5 × 3 wall of projects forms around it.

**[See it live → projectlibrary.indevs.in](https://projectlibrary.indevs.in)**

![Scrollfolio's opening scene: an illustrated avatar working on a laptop at a desk](docs/screenshots/hero.jpg)

## How it flows

![Four stages of the scroll animation, from desk scene to finished project wall](docs/screenshots/flow.jpg)

1. **Open.** The desk scene fills the screen.
2. **Narrow.** The scene closes in on the avatar, then the background fades away.
3. **Reveal.** Three layers of project cards fade and scale in, each with its own easing.
4. **Settle.** The avatar takes the centre cell of the finished wall, surrounded by 14 projects.

Every project card opens its GitHub repository and shows its name on hover or keyboard focus. Hovering over the avatar flips it to show my GitHub accounts:

![The avatar card flipped to show GitHub profile links](docs/screenshots/flip.jpg)

## Features

- **Driven by CSS.** The scroll position controls the animation through `view-timeline`, `animation-timeline` and `animation-range`.
- **Works without them too.** Browsers that don't support scroll-driven animations get a GSAP ScrollTrigger version.
- **Respects reduced motion.** The scroll animation and ink trail are off for visitors who ask for less motion.
- **Light and dark.** Colours follow the system theme.
- **Ink cursor.** The pointer leaves an ink trail, drawn with WebGL through OGL.

**Built with** React 19, TypeScript, Vite, CSS subgrid, GSAP, OGL and Vercel Speed Insights.

## Run it locally

```bash
git clone https://github.com/namans1201/Scrollfolio.git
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

## Add or change a project

1. Put the card image in `public/images/`.
2. Edit its entry in [`src/data.ts`](src/data.ts):

```ts
{
  src: '/images/my-project.jpg',
  href: 'https://github.com/username/my-project',
  name: 'my-project',
}
```

The three layers hold 6, 6 and 2 projects. Replace an entry rather than adding one, so the 5 × 3 grid stays full.

## Where things are

| File | Contents |
|---|---|
| [`src/data.ts`](src/data.ts) | Projects, hero images and GitHub accounts |
| [`src/styles/playbook.css`](src/styles/playbook.css) | Scroll timelines, grid and card styles |
| [`src/hooks/usePlaybook.ts`](src/hooks/usePlaybook.ts) | Hero alignment and the GSAP fallback |
| [`src/components/InkCursor.tsx`](src/components/InkCursor.tsx) | The ink trail |

## Where it started

The original version is kept on the [`v1`](https://github.com/namans1201/Scrollfolio/tree/v1) branch, with its own README and screenshots. All current work happens on `main`, which Vercel deploys to the live site. The two branches have separate histories, so `v1` should not be merged into `main`.
