# QR Inn — Platform Admin

The platform administration panel of **QR Inn**, a hotel management system built around QR codes.
Platform super admins use it to onboard hotels and manage their user accounts.

Part of the QR Inn system:
[`hotel-backend`](https://github.com/aligulmaliyev/hotel-backend) (API) ·
[`hotel-fe`](https://github.com/aligulmaliyev/hotel-fe) (hotel panel) ·
[`menu-fe`](https://github.com/aligulmaliyev/menu-fe) (guest menu) ·
**`admin-fe`** (platform admin).

![Sign-in screen](docs/login.png)

## Features

- **Dashboard** – totals of hotels, active hotels and hotel admins.
- **Hotels** – create, edit and remove hotels.
- **Users** – create hotel users and assign their roles.
- Sign-in for platform admins (JWT).

The interface is in Azerbaijani.

## Tech stack

- React 19, TypeScript, Vite
- Tailwind CSS 4 and [shadcn/ui](https://ui.shadcn.com/) components
- React Router 7, Zustand, React Hook Form + Zod, Axios

## Getting started

Requirements: Node.js 20+, Yarn 1, and a running [`hotel-backend`](https://github.com/aligulmaliyev/hotel-backend)
(its `docker compose up` starts the API on port 8080; its README explains how to create the first
admin account).

```bash
cp .env.example .env
yarn install
yarn dev          # http://localhost:3000
```

| Variable | Description |
|----------|-------------|
| `VITE_BASE_URL` | Base URL of the API, e.g. `http://localhost:8080/v1/api` |

### Production build

```bash
yarn build        # outputs dist/
docker build -t qr-inn-admin-fe .   # serves dist/ with nginx on port 80
```

`VITE_*` variables are read at build time, so set them before `yarn build`.

## Scripts

| Command | Description |
|---------|-------------|
| `yarn dev` | Development server |
| `yarn build` | Type-check and build to `dist/` |
| `yarn lint` | ESLint |
| `yarn preview` | Serve the production build locally |

## License

[MIT](LICENSE)
