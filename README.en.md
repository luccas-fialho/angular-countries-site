# angular-countries-site

[Português](README.md) · **English**

A country explorer built with Angular, as a solution to Frontend Mentor's [REST Countries API with color theme switcher](https://www.frontendmentor.io/challenges/rest-countries-api-with-color-theme-switcher-5cacc469fec04111f7b848ca) challenge.

🔗 **Demo:** [angular-countries-site.vercel.app](https://angular-countries-site.vercel.app)

## Features

- List of every country, with flag, population, region and capital
- Search by name
- Filter by region
- A details page for each country, with native name, subregion, currencies, languages and border countries (you can navigate between them)
- Light and dark themes
- Mobile and desktop layouts

## How it works

The data comes from a local `data.json` file provided by the challenge. Two services (`CardService` and `DetailService`) map that data into the models the components use, and the list and details pages use Angular routing.

## Stack

Angular 14 · TypeScript · RxJS

## Running locally

```bash
npm install
npm start       # http://localhost:4200
```
