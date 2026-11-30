# Pizza Paradicsom – honlap prototípus

Élő oldal (main): https://vtaper.github.io/Pizzaparadicsom/

## `redesign-v2` branch

Karakteresebb irány, a frontend-design skill alapján. A hely lényege, hogy éjjel-nappal nyitva van, ezért a hero egy élő óra (budapesti idő). Alatta egy mondat megmondja, mit lehet most csinálni: rendelni (10:00–21:45, telefonon és online), vagy csak beülni.

- Színek a helyszínből: éjkék (#15223A), fényfüzér-sárga (#F2C14E, csak az órán), paradicsompiros (#D62F1F, csak a fő gombokon), krétaszürke háttér (#ECEEEA), táblazöld (#23302B).
- Betűk: Big Shoulders Display (címek, árak, óra) és Hanken Grotesk (szöveg), saját hosztolva a `fonts/` mappában.
- Zárás után a kosár megmarad, a gomb „Rendelés 10:00-tól” feliratot kap.
- `index.html`: markup, CSS és sima JS egy fájlban; az étlap adatai a `MENU`, a képek az `IMG` objektumban.
