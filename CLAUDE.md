# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a learning/experimentation playground with two independent components:

- **`app/react-app/`** — A Create React App TypeScript project (React 18, TypeScript 4.9)
- **`regression/`** — A Jupyter notebook (`01sra.ipynb`) covering simple linear regression (単回帰), written in Japanese and originally created in Google Colab

## React App Commands

All commands run from `app/react-app/`:

```bash
yarn start        # dev server at http://localhost:3000
yarn build        # production build
yarn test         # run tests (watch mode)
yarn test --watchAll=false  # run tests once (CI mode)
```

To run a single test file:
```bash
yarn test App.test.tsx --watchAll=false
```

## Docker

The docker-compose setup mounts `app/react-app/` into a Node 20 Alpine container and runs `yarn start` on port 3000:

```bash
docker-compose up   # starts React dev server on http://localhost:3000
```

## Architecture Notes

### React App

Standard CRA structure under `app/react-app/src/`. TypeScript strict mode is enabled. Tests use `@testing-library/react`. There is no custom webpack config or ejected setup — `react-scripts` manages everything.

### Regression Notebook

`regression/01sra.ipynb` is a self-contained Python notebook using `numpy`, `matplotlib`, and `japanize-matplotlib`. It requires a Python environment with those packages (or Google Colab). It does not connect to the React app.
