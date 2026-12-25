# MoodMent

A web app for checking signs of depression and finding mental health services in Thailand. Six students built it in 2022 for the Software Development Tools and Environments class at KMITL.

> This is a student project. The assessment is not a medical diagnosis.

## What works

- Take a short assessment and see suggested service centers
- Browse service centers and open their details
- Find centers near you

The class was mostly about teamwork and delivery, so the repo also has unit, component, integration and end-to-end tests, a Jenkins pipeline, GitHub Actions and Docker Compose files.

Reviews, favorites, accounts and the Happy Box were planned but are not finished.

## Built with

- `front-end`: React 17, MUI, Sass, Cypress
- `back-end`: NestJS 8, TypeORM, PostgreSQL, Jest
- `docs/wiki`: the project wiki, mostly in Thai, with flows, API and database documents. Start with [Home](docs/wiki/Home.md).

## Run it

Use Node 16 and a running PostgreSQL database.

Backend, on port 3000:

1. Put your database values in `back-end/.env`, and set `POSTGRES_SYNC="true"` the first time to create the tables.
2. Run:

```sh
cd back-end
npm install --legacy-peer-deps
npm run start:dev
```

Frontend, on port 3001:

1. Set `BASE_URL` in `front-end/src/services/settings.js` to `http://localhost:3000`.
2. Set the CORS `origin` in `back-end/src/main.ts` to `http://localhost:3001`.
3. Run:

```sh
cd front-end
npm install --legacy-peer-deps @mui/base@5.0.0-alpha.75
PORT=3001 npm start
```

The frontend uses `@mui/base` but does not list it in `package.json`, so the install command adds it.

## Known issues

- The repo has no service center data, so the lists are empty until you add rows to the database.
- The deploy files point to servers that no longer exist.

## Team

[@pengpal](https://github.com/pengpal), [@chayanpx](https://github.com/chayanpx), [@Kanapakan](https://github.com/Kanapakan), [@it62070040](https://github.com/it62070040), [@it62070041](https://github.com/it62070041) and [@ApichaJA](https://github.com/ApichaJA)
