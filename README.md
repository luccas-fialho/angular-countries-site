# angular-countries-site

**Português** · [English](README.en.md)

Explorador de países feito em Angular, como solução do desafio [REST Countries API with color theme switcher](https://www.frontendmentor.io/challenges/rest-countries-api-with-color-theme-switcher-5cacc469fec04111f7b848ca) do Frontend Mentor.

🔗 **Demo:** [angular-countries-site.vercel.app](https://angular-countries-site.vercel.app)

## Funcionalidades

- Lista de todos os países, com bandeira, população, região e capital
- Busca por nome
- Filtro por região
- Página de detalhes de cada país, com nome nativo, sub-região, moedas, idiomas e países vizinhos (é possível navegar entre eles)
- Tema claro e escuro
- Layout para celular e computador

## Como funciona

Os dados vêm de um arquivo `data.json` local, fornecido pelo desafio. Dois services (`CardService` e `DetailService`) transformam esses dados nos modelos usados pelos componentes, e as páginas de lista e de detalhes usam o roteamento do Angular.

## Stack

Angular 14 · TypeScript · RxJS

## Rodando localmente

```bash
npm install
npm start       # http://localhost:4200
```
