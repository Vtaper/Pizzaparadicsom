# Pizza Paradicsom – honlap prototípus

Élő oldal (main): https://vtaper.github.io/Pizzaparadicsom/

## `redesign` branch

Letisztított újratervezés: krémszínű papír háttér, egyetlen paradicsompiros kiemelő szín, Fraunces serif címsorok + Inter szövegtörzs, sok levegő.

Statikus oldal, build és sablonmotor nélkül:
- `index.html` – markup, CSS és sima JS egy fájlban. Az étlap adatai a `MENU` tömbben, a képhozzárendelés az `IMG` objektumban (ugyanaz az adat, mint a main branchen).
- `fonts/` – saját hosztolt Fraunces és Inter (latin + latin-ext), nem kell Google Fonts.
- A kosár a böngésző localStorage-ában marad meg újratöltés után is.
- `*.webp` – ételfotók; a `cut-*` fájlok átlátszó hátterű kivágások.
