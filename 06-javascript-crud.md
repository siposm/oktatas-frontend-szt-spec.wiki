## GYAKORLÓ HÁZI FELADAT – JavaScript OOP és DOM-kezelés

### 🔖 A feladat célja

Készítsen egy egyszerű, **filmek kezelésére alkalmas webalkalmazást** HTML, CSS és JavaScript segítségével!

A feladat célja, hogy gyakorlatot szerezzen a **JavaScript objektumorientált programozási lehetőségeiben**, az osztályok használatában, valamint a programlogika és a HTML-megjelenítés elkülönítésében.

Az alkalmazás segítségével filmeket lehessen felvenni, megjeleníteni és törölni.

**Fontos követelmények:**

- Használjon `Movie`, `Logic` és `Renderer` osztályokat.
- A filmek megjelenítéséhez alkalmazza a HTML `<template>` elemét.
- A DOM-műveleteket a `Renderer` osztályban valósítsa meg.
- Az osztályokat és metódusokat dokumentálja **JSDoc-kommentekkel**.
- Az adatkezelési feladatokat saját algoritmusokkal oldja meg, ne beépített tömbmetódusokkal (`filter`, `find`, `map` stb.).
- Az alkalmazás kizárólag kliensoldalon működjön, backend és adatbázis használata nem szükséges.

### 📌 1. Projekt létrehozása

Hozzon létre egy új projektet az alábbi fájlstruktúrával:

```text
movie-manager/
├── index.html
├── styles.css
├── movie.js
├── logic.js
├── renderer.js
└── app.js
```

A HTML-oldalon alakítson ki egy egyszerű felületet, amely tartalmazza:

- Új film felvitelére szolgáló űrlapot.
- A filmek megjelenítésére szolgáló listát vagy táblázatot.
- A filmek számát megjelenítő számlálót.

A megjelenítéshez használhat Bootstrap 5.3 komponenseket és segédosztályokat is.

### 📌 2. Movie osztály – Filmek reprezentálása

Hozzon létre egy `Movie` nevű osztályt, amely egy film adatait tárolja.

Az osztály rendelkezzen az alábbi tulajdonságokkal:

- `id` – A film egyedi azonosítója.
- `title` – A film címe.
- `year` – A film megjelenési éve.
- `genre` – A film műfaja.

Az osztály konstruktorán keresztül lehessen létrehozni az egyes filmobjektumokat.

### 📌 3. Logic osztály – Üzleti logika

Hozzon létre egy `Logic` nevű osztályt, amely az alkalmazás filmjeit és a hozzájuk kapcsolódó műveleteket kezeli.

Az osztály feladatai:

1. A filmeket tároló tömb kezelése.
2. Új film létrehozása és hozzáadása a tömbhöz.
3. Film törlése az egyedi azonosító alapján.
4. Az összes film lekérdezése.
5. A filmek számának meghatározása.

Az alkalmazás indulásakor a tömb tartalmazzon **legalább három előre megadott filmet**.

**Követelmény:** A `Logic` osztály kizárólag az adatok kezelésével foglalkozzon, közvetlen DOM-műveleteket ne végezzen.

### 📌 4. Renderer osztály – Megjelenítés

Hozzon létre egy `Renderer` nevű osztályt, amely a HTML-felület kezeléséért felel.

Az osztály feladatai:

1. A filmek megjelenítése a HTML-oldalon.
2. Az új film adatainak kiolvasása az űrlapmezőkből.
3. A filmekhez tartozó törlés gombok létrehozása és eseménykezelése.
4. A filmek számát megjelenítő számláló frissítése.
5. A megjelenített lista frissítése új film létrehozása vagy törlése után.

**Követelmény:** A HTML-elemek létrehozása és módosítása a `Renderer` osztályban történjen. Az adatkezelési műveleteket a `Logic` osztály megfelelő metódusain keresztül hajtsa végre.

### 📌 5. HTML template használata

A filmek megjelenítéséhez használja a HTML `<template>` elemét.

- Hozzon létre egy sablont, amely egy film megjelenítéséhez szükséges HTML-struktúrát tartalmazza.
- A sablon jelenítse meg a film címét, megjelenési évét és műfaját.
- Minden filmhez tartozzon egy törlés gomb.
- A `Renderer` osztályban a `cloneNode()` metódus segítségével klónozza a sablont.
- Töltse fel a klónozott elemeket az adott film adataival.
- A törlés gombokhoz rendeljen eseménykezelőt az `addEventListener()` használatával.

### 📌 6. Az alkalmazás működése

Az `app.js` fájlban hozza létre a szükséges osztálypéldányokat, és kapcsolja össze az alkalmazás működését.

Az alkalmazás biztosítsa az alábbi funkciókat:

1. **Filmek listázása:** Az oldal betöltésekor jelenjenek meg az előre megadott filmek.
2. **Új film létrehozása:** A felhasználó az űrlap kitöltésével és a mentés gombra kattintva új filmet vehessen fel.
3. **Film törlése:** A film mellett található törlés gomb segítségével az adott film eltávolítható legyen.
4. **Számláló frissítése:** Film létrehozása vagy törlése után automatikusan frissüljön a filmek száma.
5. **Üres lista kezelése:** Ha nem található film a rendszerben, jelenjen meg a `"Nincs megjeleníthető film."` üzenet.

### 📌 7. Kódminőség és dokumentáció

A megoldás során ügyeljen az alábbi szempontokra:

- Használjon beszédes osztály-, metódus- és változóneveket.
- Alkalmazza megfelelően a konstruktorokat és a `this` kulcsszót.
- Az eseménykezeléshez használja az `addEventListener()` metódust.
- Kerülje az azonos kódrészletek felesleges ismétlését.
- Az osztályok és metódusok működését dokumentálja JSDoc-kommentekkel.
- Törekedjen a `Logic` és `Renderer` osztályok felelősségi köreinek egyértelmű elkülönítésére.

### 🎯 Elvárt eredmény

A feladat végére rendelkezzen egy **egyszerű, objektumorientált JavaScript segítségével megvalósított filmkezelő alkalmazással**, amelyben:

- A filmeket `Movie` típusú objektumok reprezentálják.
- Az adatok kezeléséért a `Logic` osztály felel.
- A HTML-megjelenítést a `Renderer` osztály végzi.
- A filmek dinamikusan, HTML `<template>` elemek felhasználásával jelennek meg.
- Lehetőség van filmek létrehozására, listázására és törlésére.
- A felhasználói felület automatikusan frissül az adatok módosításakor.

A hangsúly a **JavaScript osztályok használatán, az objektumorientált szemlélet gyakorlásán és a programlogika, valamint a megjelenítés elkülönítésén** van.