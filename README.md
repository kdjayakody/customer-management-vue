# KDJ CUSTO (customer-manager)

A customer management system landing page built with Vue 3 and Quasar. The home page presents the product with a hero section, feature cards, testimonials and a call to action.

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
- Licensed under GPL-3.0

The current code is a front-end landing page; it does not include customer records, a database or authentication.

## Tech stack

- Vue 3.5
- Quasar 2 (Quasar CLI with Vite, `@quasar/app-vite`)
- Vue Router 4, Pinia 3, Vue I18n 11, Axios
- SCSS

## Getting started

**Prerequisites:** Node.js (see the `engines` field in `package.json`) and npm or Yarn.

### Install the dependencies

```bash
yarn
# or
npm install
```

### Start the app in development mode (hot-code reloading, error reporting, etc.)

```bash
npm run dev
# or
quasar dev
```

### Lint the files

```bash
yarn lint
# or
npm run lint
```

### Format the files

```bash
yarn format
# or
npm run format
```

### Build the app for production

```bash
npm run build
# or
quasar build
```

### Customize the configuration

See [Configuring quasar.config.js](https://v2.quasar.dev/quasar-cli-vite/quasar-config-js).

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).
