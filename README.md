# Foreigners Map (Japan)

Interactive web map that visualizes the distribution of foreign residents in Japan using official e-Stat data.

Frontend application built with Vue 3 + TypeScript and Leaflet.

## Live architecture

Frontend: Vue 3 + TypeScript  
Backend: Kotlin + Spring Boot  
Database: PostgreSQL  
Data source: Japanese government statistics (e-Stat)

Backend repository:
👉 https://github.com/JuliettKhar/foreigners-map-back

---

## Features

- Prefecture-level visualization
- Choropleth-style map coloring
- Data-driven UI
- API-based data fetching
- Clean component structure

---

## Tech Stack

- Vue 3
- TypeScript
- Vite
- Leaflet
- Axios
- ESLint + Prettier

---

## Local Development

```bash
npm install
npm run dev


### Install & run
```bash
npm install
npm run dev


## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Type-Check, Compile and Minify for Production

```sh
npm run build
```

### Lint with [ESLint](https://eslint.org/)

```sh
npm run lint
```

## Roadmap

- [x] Basic prefecture-level visualization
- [x] Backend API with PostgreSQL
- [ ] Automated e-Stat ingestion
- [ ] Docker setup
- [ ] Test coverage
- [ ] CI pipeline
