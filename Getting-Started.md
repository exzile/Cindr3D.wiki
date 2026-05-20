# Getting Started

This page covers the common local setup path for Cindr3D.

![Cindr3D home overview](images/cindr3d-home-overview.png)

## Requirements

- Node.js 22.12.0 or newer
- npm
- A modern browser with WebGL support

The project is a Vite-powered React and TypeScript app. It can run locally during development or be built into static files for deployment.

## Install

```bash
npm install
```

## Run Locally

```bash
npm run dev
```

Open the local Vite URL printed by the command, usually:

```text
http://localhost:5173
```

## Fresh Dev Server

If Vite cache state looks stale:

```bash
npm run dev:fresh
```

## Build

```bash
npm run build
```

The production output is written to:

```text
dist/
```

The built app is a static single-page app. Any static host can serve it as long as unknown routes fall back to `index.html`.

## Useful Checks

Run these before submitting changes:

```bash
npm run typecheck
npm run lint
npm run test:run
npm run build
```

During active development, the faster pre-check is:

```bash
npm run typecheck
npm run lint
```
