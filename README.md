# Yafiet Sanity Studio

This folder hosts the Sanity Studio that powers the public profile in `../yafiet_front`. Editors can manage content types such as projects, honors, skills, and contact submissions.

## Setup

```bash
npm install --cache .npm-cache
npm start
```

The studio bootstraps at `http://localhost:3333`. It uses the shared Sanity project ID `nbusimoo` and dataset `production`. Update `sanity.config.ts` if you need to work against another dataset or want to add custom plugins.

## Schemas

- `works`, `abouts`, `honors`, `skills`, and `contact` are the only document types required by the frontend.
- Each schema now includes validation so editors can’t publish a project without a title/description or an honor without a company name.
- Contact entries store `name`, `email`, `message`, and a read‑only `submittedAt` timestamp so you can audit submissions coming from the `/api/contact` endpoint.

The legacy “researches” schema was removed, and the frontend navigation no longer references a research section.

## Building / Deploying

```bash
npm run build
```

The command outputs a static studio inside `dist/`. Deploy it using Sanity’s managed hosting (`sanity deploy`) or any static hosting provider. Remember to restrict access via Sanity’s role-based permissions if you expose the studio publicly.
