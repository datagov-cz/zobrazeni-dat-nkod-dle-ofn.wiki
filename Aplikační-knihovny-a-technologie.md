# Aplikační knihovny
* [Bootstrap](https://getbootstrap.com/) - využítí již hotových stylů
* [datatables.net](https://datatables.net/) - zobrazení dat do tabulky
* [sparql-http-client](https://www.npmjs.com/package/sparql-http-client) - čtení dat ze SPARQL rozhraní
* [jQuery](https://cs.wikipedia.org/wiki/JQuery) - knihovna pro snadnou manipulaci s DOM modelem webové stránky

# Programovací nástroje
* Typescript - programovací jazyk
* [node.js](https://nodejs.org/en/)
* [NPM](https://en.wikipedia.org/wiki/Npm_(software))
* [Webpack](https://webpack.js.org/) - pro sestavení výsledného 

# Kvalita kódu
* [ESLint](https://eslint.org/) - linter - analýza kvality kódu
* [JestJS.io](https://jestjs.io/) - testy

# Continuos intergation (průběžné sestavování)
Jsou využity prostředky portálu GitHub, ktde je tento kód.
* [Github Actions](https://docs.github.com/en/actions) - reagují na změny v kódu a kód průběžně sestavují a testují (konfigurace je v [`.github/workflows`](https://github.com/opendata-mvcr/zobrazeni-dat-nkod-dle-ofn/tree/main/.github/workflows)). 
* Výsledek GitHub Actions je uložen do [GitHub Pages](https://pages.github.com/). Ty se nachází na github.io, místo, které hostuje zkompletovanou aplikaci.