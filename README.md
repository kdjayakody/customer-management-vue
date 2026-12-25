# KDJ CUSTO (customer-manager)

A customer management system landing page built with Vue 3 and Quasar. The home page presents the product with a hero section, feature cards, testimonials and a call to action.

**Live demo:** [https://kdjayakody.github.io/customer-management-vue/](https://kdjayakody.github.io/customer-management-vue/)

This repository is a **front-end landing page**. It does not include customer records, a database, authentication, or a backend API.

## What's included

- Landing page (`src/pages/IndexPage.vue`) with:
  - Hero section with "Get Started" and "Watch Video" buttons and a dashboard image
  - Stats section
  - Features section with six cards: 360° Customer View, Automated Workflows, Advanced Analytics, Secure Data, Team Collaboration and Mobile Access
  - Testimonials section
  - Call-to-action section ("Start Your Free Trial")
- Main layout (`src/layouts/MainLayout.vue`)
- 404 page for unknown routes
- Axios and Vue I18n boot files, and a Pinia example store
- ESLint and Prettier configuration
- GitHub Pages deployment workflow (`.github/workflows/deploy-pages.yml`)
- Licensed under GPL-3.0

## Tech stack

- Vue 3.5
- Quasar 2 (Quasar CLI with Vite, `@quasar/app-vite`)
- Vue Router 4, Pinia 3, Vue I18n 11, Axios
- SCSS

## Getting started

**Prerequisites:** Node.js (see the `engines` field in `package.json`) and npm or Yarn.

### Install the dependencies

```bash
npm install
# or
yarn
```

### Start the app in development mode (hot-code reloading, error reporting, etc.)

```bash
npm run dev
# or
quasar dev
```

The dev server runs at [http://localhost:9000](http://localhost:9000) by default.

### Lint the files

```bash
npm run lint
# or
yarn lint
```

### Format the files

```bash
npm run format
# or
yarn format
```

### Build the app for production

```bash
npm run build
# or
quasar build
```

The production build is written to `dist/spa`. Production assets are served from `/customer-management-vue/` so the GitHub Pages project site loads correctly. Vue Router uses hash mode, which GitHub Pages can host without extra rewrite rules.

To preview the production build locally under the same path GitHub Pages uses:

```bash
npm run build
mkdir -p /tmp/pages-preview
ln -sfn "$(pwd)/dist/spa" /tmp/pages-preview/customer-management-vue
npx --yes serve /tmp/pages-preview
```

Then open the printed local URL with `/customer-management-vue/` appended.

### Customize the configuration

See [Configuring quasar.config.js](https://v2.quasar.dev/quasar-cli-vite/quasar-config-js).

## GitHub Pages

Pushes to `main` run `.github/workflows/deploy-pages.yml`, which builds the SPA and deploys `dist/spa` with GitHub Actions Pages (`configure-pages`, `upload-pages-artifact`, and `deploy-pages`).

If the site is not live yet, enable Pages in the repository settings: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).
