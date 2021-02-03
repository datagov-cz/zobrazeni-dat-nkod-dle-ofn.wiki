Kód je napsán v jazyce [TypeScript](https://en.wikipedia.org/wiki/TypeScript), který se [transpiluje](https://cs.wikipedia.org/wiki/Transpiler) do [JavaScriptu](https://cs.wikipedia.org/wiki/JavaScript). Aplikace se skládá ze 3 souborů, jeden, [`index.ts`](https://github.com/opendata-mvcr/zobrazeni-dat-nkod-dle-ofn/blob/main/src/index.ts) slouží jako entry point pro soubory [`browser.ts`](https://github.com/opendata-mvcr/zobrazeni-dat-nkod-dle-ofn/blob/main/src/browser.ts) a [`demo.ts`](https://github.com/opendata-mvcr/zobrazeni-dat-nkod-dle-ofn/blob/main/src/demo.ts), další mohou být přidány podobným způsobem.

Obě aplikace využívají tyto knihovny:
* [datatables.net](https://datatables.net/) - zobrazení dat do tabulky
* [sparql-http-client](https://www.npmjs.com/package/sparql-http-client) - čtení dat ze SPARQL rozhraní
* [jQuery](https://cs.wikipedia.org/wiki/JQuery)

TypeScript a použití knihovny využívají [reaktivní programování](https://en.wikipedia.org/wiki/Reactive_programming) nebo, jinými slovy, [asynchronní programování](https://en.wikipedia.org/wiki/Asynchrony_(computer_programming)) a to prostřednictvím konstrukcí [async/await](https://en.wikipedia.org/wiki/Async/await) a využítí [promise](https://en.wikipedia.org/wiki/Futures_and_promises).

## Programátorská rozhodnutí
* pro vykreslování HTML obsahu z aplikace jsou vytvořeny jednoduché metody, v případě složitějších dat či struktur by bylo možné použít specializovanější knihovnu, jako třeba [vue.js](https://vuejs.org/).
* klíčová funkce je [loadFromSPARQL](https://github.com/opendata-mvcr/zobrazeni-dat-nkod-dle-ofn/blob/54080fed6d6976295c3fa4ca4b8ca4b42b4f7f9b/src/common.ts#L49), pomocí které je možné načíst surová data, nebo je nechat transformovat do tabulky s použitím konkréního vykresovače (rendereru) dat.
* `loadFromSPARQL` zapouzdřuje přečtení výsledku ze [Node.js - Stream API](https://nodejs.org/api/stream.html) do jednoho `Promise` a dovoluje tak využí další rovinu abstrakce a funkcí async/await. Předpokládá, že výsledná data budou dostatečně malá, aby se vešla do paměti prohlížeče. Pokud by hrozilo, že vrácená data budou mít desetisíce a víc položek, bylo by vhodné přepsat kód na využití reaktivního [RxJS](https://rxjs-dev.firebaseapp.com/guide/overview) a načítat do tabulky vždy jen data o velikosti jedné stránky, s využitím datového typu `Observable`.

### demo.ts
Pro vykreslení dat ze SPARQLje předána funkce [useData](https://github.com/opendata-mvcr/zobrazeni-dat-nkod-dle-ofn/blob/54080fed6d6976295c3fa4ca4b8ca4b42b4f7f9b/src/demo.ts#L59), která je využita, jakmile jsou v průběhu zpracování nějaká data získána v asynchronním čtení vzdálených zdrojů (URL, URL odkazované těmi URL).

### browser.ts
Pro zobrazení dat je využita funkce [valueRenderer](https://github.com/opendata-mvcr/zobrazeni-dat-nkod-dle-ofn/blob/54080fed6d6976295c3fa4ca4b8ca4b42b4f7f9b/src/browser.ts#L107), která je použita pro transformaci dat ze SPARQL, a převedena do formy tabulky.
