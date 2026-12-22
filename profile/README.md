# 4Before

We are a group of five students from a technical high school course. 4Before
was our team name for a school project: **Bratz**, a point-of-sale system for
small markets.

**See it working:** https://4before-ifc.github.io/

## Bratz

Most point-of-sale software is built for big companies. Bratz does the few
things a small market needs: the cashier finds products by name or code,
applies the customer's discounts, takes the payment and gives the change, while
the server does the math and keeps the stock.

| Repository | What it is |
|---|---|
| [BratzCORE](https://github.com/4Before-ifc/BratzCORE) | REST API in Flask + PostgreSQL. The server computes every sale; OpenAPI spec, tests against a real Postgres, Docker and CI. |
| [BratzCAIXA](https://github.com/4Before-ifc/BratzCAIXA) | Cashier app in Flutter, with one BLoC per screen. Tests for repositories and blocs, CI with analyze, tests and a web build. |
| [4before-ifc.github.io](https://github.com/4Before-ifc/4before-ifc.github.io) | The project page, in SvelteKit. |

The project started in July 2025 with a vision document and a wireframe, had a
first working version in August 2025 and was finished in December 2026.

## Team

- **Vitor Mignoni** ([@vichsort](https://github.com/vichsort)): tech lead; software design, the whole API, app integration and the December 2026 restart.
- **Gabriel Schumann** ([@schumann7](https://github.com/schumann7)): wireframe, first structure of the app, brand images.
- **João Victor Peruzzo** ([@SoJoaomesmo](https://github.com/SoJoaomesmo)): first screens, customers screen, home screen, themes.
- **Rômulo Horn** ([@Romulooo](https://github.com/Romulooo)): product registration, screens prepared for the API, the spinning logo on the project page.
- **Álvaro Schenatto**: project manager.

Everything is open source under the MIT license.
