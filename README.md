# Kesar Da Dhaba

A responsive restaurant website celebrating the food, people and heritage of Kesar Da Dhaba in Amritsar.

[@PRABHMANNAT](https://github.com/PRABHMANNAT)

## Pages and features

- Homepage with food photography, kitchen films and restaurant highlights.
- Responsive menu with dish search, category filters and a downloadable PDF.
- Family legacy, awards and recognition, notable visitors and reviews.
- Shop with WhatsApp enquiries, visit information and directions.
- Journal with seven local articles, reading progress and related stories.
- Mobile navigation, keyboard controls and reduced-motion support.

## Run locally

Requires Node.js. Building and serving the static website use Node's built-in modules; no dependency installation is needed for these commands.

```sh
npm run build
npm run check
npm run dev
```

Open [http://127.0.0.1:4173](http://127.0.0.1:4173). Deploy the `dist` directory to a static host. The included `vercel.json` configures the build command and output directory for Vercel.

## Project structure

| Location | Purpose |
| --- | --- |
| `build.mjs` | Generates the HTML pages, sitemap and robots file |
| `*.mjs` | Page content, components and shared layout |
| `dist/` | Deployable site, styles, scripts, images, fonts and films |
| `footer.mjs` | Shared restaurant footer |
| `docs/screenshots/` | Website screenshots embedded below |
| [Implementation notes](docs/implementation.md) | Detailed page, asset and interaction documentation |

## Website screenshots

24 actual browser captures of the website at desktop and mobile sizes. Images are stored in this repository so the gallery renders on GitHub.

### Homepage · desktop

| View | View |
| --- | --- |
| ![home desktop — view 1](docs/screenshots/home-desktop-01.jpg) | ![home desktop — view 2](docs/screenshots/home-desktop-02.jpg) |
| ![home desktop — view 3](docs/screenshots/home-desktop-03.jpg) | ![home desktop — view 4](docs/screenshots/home-desktop-04.jpg) |
| ![home desktop — view 5](docs/screenshots/home-desktop-05.jpg) | ![home desktop — view 6](docs/screenshots/home-desktop-06.jpg) |

### Homepage · mobile

| View | View |
| --- | --- |
| ![home mobile — view 1](docs/screenshots/home-mobile-01.jpg) | ![home mobile — view 2](docs/screenshots/home-mobile-02.jpg) |
| ![home mobile — view 3](docs/screenshots/home-mobile-03.jpg) | ![home mobile — view 4](docs/screenshots/home-mobile-04.jpg) |
| ![home mobile — view 5](docs/screenshots/home-mobile-05.jpg) | ![home mobile — view 6](docs/screenshots/home-mobile-06.jpg) |
| ![home mobile — view 7](docs/screenshots/home-mobile-07.jpg) | ![home mobile — view 8](docs/screenshots/home-mobile-08.jpg) |

### Menu · desktop

| View | View |
| --- | --- |
| ![menu desktop — view 1](docs/screenshots/menu-desktop-01.jpg) | ![menu desktop — view 2](docs/screenshots/menu-desktop-02.jpg) |
| ![menu desktop — view 3](docs/screenshots/menu-desktop-03.jpg) | ![menu desktop — view 4](docs/screenshots/menu-desktop-04.jpg) |
| ![menu desktop — view 5](docs/screenshots/menu-desktop-05.jpg) | ![menu desktop — view 6](docs/screenshots/menu-desktop-06.jpg) |
| ![menu desktop — view 7](docs/screenshots/menu-desktop-07.jpg) | ![menu desktop — view 8](docs/screenshots/menu-desktop-08.jpg) |

### Homepage · recognition

| Awards | Punjab recognition |
| --- | --- |
| ![Homepage awards](docs/screenshots/home-desktop-07.jpg) | ![Homepage Punjab recognition](docs/screenshots/home-desktop-08.jpg) |

## Content and assets

Restaurant copy, photography, films and fonts are drawn from the supplied collection and the restaurant's published website. Source details are recorded in the asset manifests and [implementation notes](docs/implementation.md). Third-party assets retain their original rights.

Shop enquiries use WhatsApp; the site has no checkout or reservation backend. Confirm current restaurant details and asset permissions before production use. Set the canonical origin in `build.mjs` to your deployment domain.

