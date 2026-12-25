<div align="center">

<img src="front-end/public/mm-logo_4.png" alt="" width="112">

# MoodMent

A web app for checking signs of depression and finding mental health services in Thailand.

`React 17` `MUI` `Sass` `NestJS 8` `TypeORM` `PostgreSQL` `Jest` `Cypress`

</div>

<img src="preview.png" alt="The service center page with three made-up centers, a search box and filters" width="100%">

Six students built it in 2022 for the Software Development Tools and Environments class at KMITL.

- Take a short assessment and see suggested service centers
- Browse service centers and open their details
- Find centers near you

Reviews, favorites, accounts and the Happy Box were planned but are not finished.

> This is a student project. The assessment is not a medical diagnosis.

## Quick start

You need Node.js 16 and a running PostgreSQL database.

```sh
git clone https://github.com/pengpal/moodment.git
cd moodment
```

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

## How it works

The assessment has two questions. After it, the app suggests centers near you: the backend measures the distance to every center, keeps those within 30 km and puts the closest first.

```ts
.filter((serviceCenter) => serviceCenter.distance < 30 * 1000)
.sort((a, b) => a.distance - b.distance);
```

```
front-end/    React app and Cypress tests
back-end/     NestJS API and Jest tests
docs/wiki/    project wiki, mostly in Thai: flows, API and database documents
```

Start the wiki with [Home](docs/wiki/Home.md).

The class was mostly about teamwork and delivery, so the repo also has unit, component, integration and end-to-end tests, a Jenkins pipeline, GitHub Actions and Docker Compose files.

## Known issues

- The repo has no service center data, so the lists are empty until you add rows to the database.
- The deploy files point to servers that no longer exist.

## Team

[@pengpal](https://github.com/pengpal), [@chayanpx](https://github.com/chayanpx), [@Kanapakan](https://github.com/Kanapakan), [@it62070040](https://github.com/it62070040), [@it62070041](https://github.com/it62070041), [@ApichaJA](https://github.com/ApichaJA)

<br>

<a href="https://github.com/pengpal#gh-light-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/moodment-light.svg" alt="Back to pengpal's profile"></a>
<a href="https://github.com/pengpal#gh-dark-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/moodment-dark.svg" alt="Back to pengpal's profile"></a>
