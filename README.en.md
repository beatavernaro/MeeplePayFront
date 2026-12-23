<p align="center">
  🇧🇷 <a href="README.md">Português</a> &nbsp;|&nbsp; 🇺🇸 <b>English</b>
</p>

# MeeplePay (front)

> [!NOTE]
> The code (routes, entities, API fields, etc.) is in Portuguese because the project's requirements document asked for it.

Front end of the board game café's digital tab, built with Angular. Customers enter their name and phone number, browse the menu, fill their cart and follow their own tab. Admins use a panel to manage tabs and products. The API lives in [MeeplePayBack](https://github.com/beatavernaro/MeeplePayBack).

## Screens

**Customer**

| Route | Screen |
| --- | --- |
| `/` | Home page |
| `/start` | Name and phone number; opens a new tab or returns to the open tab for that phone number |
| `/cardapio` | Active products, with search and category filter |
| `/carrinho` | Tab items, quantity adjustments and closing the tab |
| `/encerrada` | Notice that the tab is closed (with the Pix key to pay) or paid |

`/cardapio` and `/carrinho` require an active tab (`sessionGuard`).

**Admin** (requires login, `adminAuthGuard`)

| Route | Screen |
| --- | --- |
| `/admin/login` | Admin login |
| `/admin/dashboard` | Tab and revenue totals, tabs in progress and latest closed tabs |
| `/admin/comandas` | Tabs by status, with search by number or phone and server-side pagination |
| `/admin/comandas/:id` | Tab items, closing and payment confirmation |
| `/admin/produtos` | Product list and stock |
| `/admin/produtos/novo`, `/admin/produtos/:id/editar` | Create and edit a product |
| `/admin/produtos/:id` | Product details and sales statistics |

## Stack

- Angular 21 with standalone components, signals and lazy-loaded routes
- Angular Material 21 and [lucide-angular](https://lucide.dev) icons
- RxJS 7.8 and TypeScript 5.9
- Tests with Vitest 4 (`@angular/build:unit-test` builder) and jsdom

## Running locally

Prerequisites: Node.js and npm (`package.json` declares `npm@10.9.2`).

```bash
npm install
npm start          # ng serve at http://localhost:4200
```

`npm start` uses `src/environments/environment.ts`, which points to the DEV API (`https://meeplepayback-dev.onrender.com/api`). To use a local API, change `apiUrl` in that file. The API must allow `http://localhost:4200` in CORS, and the back end already allows it by default.

Other scripts:

```bash
npm test           # unit tests (Vitest)
npm run build      # production build in dist/
npm run build:hml  # build with the DEV environment
npm run start:hml  # ng serve with the DEV environment
```

## Environments

| File | Used by | `apiUrl` |
| --- | --- | --- |
| `environment.ts` | `npm start` | DEV API on Render |
| `environment.hml.ts` | `hml` configuration (`build:hml`, `start:hml`) | DEV API on Render |
| `environment.prod.ts` | production build | `https://api.meeplepay.com.br/api` |

The environments also hold the Pix details shown on `/encerrada`.

On Vercel, [vercel.json](vercel.json) picks the build from the `VERCEL_ENV` variable: `production` runs `npm run build`, and previews (such as the `develop` branch) run `npm run build:hml`.

## Structure

```text
src/app/
  public/pages/   customer screens (landing, start, cardapio, carrinho, encerrada)
  admin/          panel layout and screens (dashboard, comandas, produtos, login)
  core/           API services, guards and AuthInterceptor
  shared/         components (header, footer-nav, confirm-dialog), API interfaces, icons and paginator labels
```

`AuthInterceptor` sends the right token on each call: the customer token on public screens and the admin token in the panel. It also handles 401 and 403 errors.

## Documentation

[DOCUMENTACAO.md](DOCUMENTACAO.md) (in Portuguese) describes the components, services, models, guards and data flows in detail.
