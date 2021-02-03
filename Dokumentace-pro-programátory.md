Aplikace se skládá ze 3 souborů, jeden, `index.ts` slouží jako entry point pro soubory `browser.ts` a `demo.ts`, další mohou být přidány podobným způsobem.

Obě aplikace využívají tyto knihovny:
* [datatables.net](https://datatables.net/) - zobrazení dat do tabulky
* [sparql-http-client](https://www.npmjs.com/package/sparql-http-client) - čtení dat ze SPARQL rozhraní

Typescript a použití knihovny využívají [reaktivní programování](https://en.wikipedia.org/wiki/Reactive_programming) nebo, jinými slovy, [asynchronní programování](https://en.wikipedia.org/wiki/Asynchrony_(computer_programming)) a to prostřednictvím konstrukcí [async/await](https://en.wikipedia.org/wiki/Async/await) a využítí [promise](https://en.wikipedia.org/wiki/Futures_and_promises).

