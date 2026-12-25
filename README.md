<img src=".github/banner.jpg" alt="Portofolio Website: rows of the word PORTOFOLIO sliding out of frame around the title, as in its preloader" width="100%">

# Portofolio Website

A one-page portfolio that opens like a film, with its own title sequence:

| Second | On screen |
|---:|---|
| 2 | PORTOFOLIO, once, in the middle |
| 2.25 to 3.75 | Fourteen more above and below it, solid and outlined in turns |
| 4.5 | The rows slide out, half to the left and half to the right |
| 5.5 | Two bars rise in the middle |
| 7 | The bars pull apart and leave HALO behind |
| 10 | The black screen folds away |
| 11.25 | Scrolling unlocks |
| 12 | "Hi," as large as the window |
| 13 | It shrinks, and the introduction opens under it |

Then come the projects, about and contact, with a slide-down menu, from phone to desktop.

To see it, `npm install && npm run dev`. To change the timing of the opening, edit the delays in `preloader.css` and `content.css` under `src/presentation/components`, and `timerDuration` in `src/presentation/layout/_app.tsx`.

React 18, TypeScript, Vite, Tailwind CSS, Framer Motion. `npm run build` type-checks and writes to `dist`.

Work in progress: the project grid holds six numbered placeholder boxes, and the menu, contact and social links still need addresses.
