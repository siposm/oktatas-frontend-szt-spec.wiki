## GYAKORLÓ HÁZI FELADAT – JavaScript DOM-kezelés

### 🔖 A feladat célja

Készítse el az alábbi JavaScript gyakorlófeladatokat a korábban megszerzett programozási ismereteinek felhasználásával!

A feladat célja, hogy gyakorlatot szerezzen a **DOM (Document Object Model) kezelésében**, a HTML-elemek JavaScript segítségével történő létrehozásában, lekérdezésében és módosításában, valamint a felhasználói események kezelésében.

**Fontos követelmények:**

- Az egyes feladatokat külön függvényekkel (és ahol szükséges, osztályokkal) valósítsa meg.
- Használjon saját algoritmusokat, ne a feladatot közvetlenül megoldó beépített tömbmetódusokat (`filter`, `map`, `find` stb.).
- A HTML-elemek kezeléséhez alkalmazza a tanult DOM-metódusokat és tulajdonságokat.
- Használjon eseménykezelőket (`addEventListener`) a felhasználói interakciók megvalósításához.
- Az elkészített függvényeket és osztályokat dokumentálja **JSDoc-kommentekkel**.

### 📌 Projekt létrehozása

Hozzon létre egy új HTML- és JavaScript-projektet, amelyben az alábbi feladatokat valósítja meg.

A feladatokhoz használja az alábbi HTML-struktúrát, amelyet szükség szerint egészítsen ki további elemekkel:

```html
<div>
  <!-- 1. feladat megoldásai ide jönnek -->
  <p id="1-result"></p>
  <hr>

  <!-- 2. feladat megoldásai ide jönnek -->
  <h4 id="student-name"></h4>
  <ul>
    <li id="neptun"></li>
    <li id="year"></li>
    <li id="credit"></li>
  </ul>
  <ul id="subjects"></ul>
  <hr>

  <!-- 3. feladat megoldásai ide jönnek -->
  <p id="student-list"></p>
  <hr>

  <!-- 5. feladat megoldásai ide jönnek -->
  <div id="courses"></div>
</div>
```

A JavaScript-kódot külön `.js` állományban helyezze el, amelyet hivatkozzon be a HTML-dokumentumba.

### 📌 Első feladat – Számok feldolgozása

Készítsen egy egyszerű felületet, amelyen a felhasználó számokat adhat meg, majd a program feldolgozza azokat.

1. Hozzon létre egy szöveges beviteli mezőt, amelyben a felhasználó vesszővel elválasztott egész számokat adhat meg (például `10,2,33,5`).
2. Helyezzen el egy gombot, amelynek megnyomására a program kiolvassa a beviteli mező tartalmát.
3. Darabolja fel a megadott szöveget, és alakítsa át az egyes értékeket számokká.
4. A program **legfeljebb öt számot dolgozzon fel**. Amennyiben a felhasználó ennél többet ad meg, kizárólag az első öt értéket vegye figyelembe.
5. Válogassa ki a 10-nél nagyobb és 20-nál kisebb számokat egy új tömbbe.
6. Jelenítse meg a kiválogatott számokat a megadott HTML-elemben (`<p id="1-result"></p>`).

### 📌 Második feladat – Hallgató keresése és megjelenítése

Az alábbi tömb hallgatók adatait tartalmazza JavaScript-objektumok formájában.

```javascript
let students = [
  {
    name: "Kovács Anna",
    neptun: "ABC123",
    enrollmentYear: 2022,
    completedCredits: 86,
    completedSubjects: ["Programozás I.", "Adatbázisok", "Webprogramozás"]
  },
  {
    name: "Nagy Péter",
    neptun: "DEF456",
    enrollmentYear: 2021,
    completedCredits: 132,
    completedSubjects: [
      "Programozás I.",
      "Programozás II.",
      "Adatbázisok",
      "Szoftvertervezés"
    ]
  },
  {
    name: "Szabó Dóra",
    neptun: "GHI789",
    enrollmentYear: 2023,
    completedCredits: 54,
    completedSubjects: ["Programozás I.", "Matematika I."]
  },
  {
    name: "Tóth Bence",
    neptun: "JKL012",
    enrollmentYear: 2022,
    completedCredits: 98,
    completedSubjects: [
      "Programozás I.",
      "Programozás II.",
      "Webprogramozás",
      "Számítógép-hálózatok"
    ]
  }
];
```

Készítse el az alábbi funkciókat:

1. Hozzon létre egy beviteli mezőt, amelyben a felhasználó megadhatja egy hallgató nevét vagy Neptun-kódját.
2. Helyezzen el egy keresésre szolgáló gombot.
3. Gombnyomás hatására keresse meg a megfelelő hallgatót a tömbben.
4. A megtalált hallgató adatait jelenítse meg az előre megadott HTML-elemekben:
   - Hallgató neve (`student-name`).
   - Neptun-kód (`neptun`).
   - Beiratkozás éve (`year`).
   - Teljesített kreditek (`credit`).
   - Teljesített tantárgyak (`subjects`).
5. A teljesített tantárgyakat dinamikusan létrehozott listaelemekkel (`li`) jelenítse meg.
6. Ha nem található a keresett hallgató, jelenítsen meg megfelelő tájékoztató üzenetet.

### 📌 Harmadik feladat – Hallgatók listázása

A második feladatban megadott `students` tömböt felhasználva jelenítse meg az összes hallgató adatait a HTML-oldalon.

- A megjelenítéshez használja a `student-list` azonosítójú HTML-elemet.
- Minden hallgató összes tulajdonsága jelenjen meg, beleértve a teljesített tantárgyakat is.
- A HTML-elemeket JavaScript segítségével, dinamikusan hozza létre.
- A megjelenítéshez tetszőleges HTML-elemeket és CSS-formázást használhat.
- Az egyes hallgatók adatai egymástól jól elkülöníthetően jelenjenek meg.

### 📌 Negyedik feladat – Új hallgató létrehozása

Bővítse a korábbi feladatokat egy új hallgató felvitelére szolgáló felülettel.

1. Hozzon létre beviteli mezőket a hallgató adatainak megadásához:
   - Név.
   - Neptun-kód.
   - Beiratkozás éve.
   - Teljesített kreditek.
   - Teljesített tantárgyak.
2. Minden tulajdonsághoz külön beviteli mezőt használjon.
3. A teljesített tantárgyakat egyetlen mezőben kérje be, ahol az egyes tantárgyakat `@` karakter választja el (például `Programozás I.@Adatbázisok@Webprogramozás`).
4. Helyezzen el egy gombot az új hallgató létrehozásához.
5. Gombnyomás hatására:
   - Olvassa ki a megadott adatokat.
   - Alakítsa át azokat a megfelelő adattípusokra.
   - Hozzon létre egy új hallgatói objektumot.
   - Adja hozzá az objektumot a `students` tömbhöz.
6. Az új hallgató létrehozását követően **automatikusan frissítse a harmadik feladatban elkészített hallgatói listát**.

### 📌 Ötödik feladat – Dinamikus listák és eseménykezelés

Az alábbi többdimenziós tömb különböző tantárgyakhoz tartozó hallgatókat tartalmaz.

```javascript
let classes = [
  ["Alexandra Kovács", "Zoltán Szabó", "Eszter Nagy", "Bence Tóth", "Dóra Molnár"],
  ["Viktória Kiss", "Gábor Varga", "Dóra Molnár"],
  ["Viktória Kiss", "Gábor Varga", "Petra Bálint"],
  ["Máté Farkas", "Petra Bálint", "László Horváth"]
];
```

Az egyes belső tömbök egy-egy tantárgy hallgatóit reprezentálják.

Készítse el a következő feladatokat:

1. Jelenítse meg az adatokat a `courses` azonosítójú HTML-elemen belül, **egymásba ágyazott listák segítségével**.
2. Az egyes tantárgyakat sorszámmal azonosítsa, a hozzájuk tartozó hallgatókat pedig listaelemekkel jelenítse meg.

   Például:

   ```text
   1. TÁRGY:
      • Alexandra Kovács
      • Zoltán Szabó
      • Eszter Nagy
      • Bence Tóth
      • Dóra Molnár

   2. TÁRGY:
      • Viktória Kiss
      • Gábor Varga
      • Dóra Molnár

   ...
   ```

3. Minden hallgató nevéhez rendeljen kattintási eseménykezelőt.
4. Amikor a felhasználó egy hallgató nevére kattint, az adott név **félkövér betűstílussal és kék színnel** jelenjen meg.
5. CSS segítségével állítsa be, hogy a hallgatók neve előtt egy tetszőlegesen választott emoji jelenjen meg.

### 📌 Hatodik feladat – TODO Manager bővítése

Bővítse az órán elkészített TODO Manager alkalmazást az alábbi funkciókkal:

1. **Teendők csoportosítása:** A kész és a még nem teljesített teendőket különítse el egymástól, például két külön táblázat segítségével.
2. **Üres listák kezelése:** Ha egy adott kategóriában nem található teendő, a táblázat helyett jelenjen meg egy tájékoztató üzenet, például:
   - `"Nincs még elem."`
   - `"Mindennel készen van! :)"`
3. **Statisztikák megjelenítése:** A teendőket tartalmazó táblázatok felett jelenítsen meg számlálókat:
   - Az összes teendő száma.
   - A teljesített teendők száma.
4. A megjelenített listák és számlálók automatikusan frissüljenek a teendők állapotának megváltozásakor.

### 📌 Kódminőség és dokumentáció

A feladatok megoldása során ügyeljen az alábbi szempontokra:

- Használjon beszédes változó- és függvényneveket.
- A DOM-műveleteket megfelelő JavaScript-metódusokkal valósítsa meg (`querySelector`, `getElementById`, `createElement`, `appendChild` stb.).
- Törekedjen a felesleges kódismétlések elkerülésére.
- Használjon `addEventListener` metódust az események kezelésére.
- Az elkészített függvényekhez és osztályokhoz készítsen **JSDoc-dokumentációt**, amely tartalmazza azok célját, paramétereit és visszatérési értékeit.

### 📌 Ellenőrzés és tesztelés

A feladatok elkészítése után:

- Nyissa meg a HTML-oldalt böngészőben.
- Ellenőrizze az egyes gombok és beviteli mezők működését.
- Próbálja ki a keresési és adatfelviteli funkciókat.
- Győződjön meg arról, hogy az új adatok megjelennek a megfelelő HTML-elemekben.
- Ellenőrizze a dinamikusan létrehozott listaelemeket és eseménykezelőket.
- Használja a böngésző fejlesztői eszközeit (DevTools) a DOM-struktúra vizsgálatához és a JavaScript-hibák felderítéséhez.

### 🎯 Elvárt eredmény

A feladat végére rendelkezzen egy **JavaScript segítségével dinamikusan működő HTML-oldallal**, amelyben:

- Képes a felhasználó által megadott adatok feldolgozására.
- JavaScript segítségével hoz létre, kérdez le és módosít HTML-elemeket.
- Felhasználói eseményeket kezel.
- Tömbökben és objektumokban tárolt adatokat jelenít meg.
- Új adatok felvitelét követően frissíti a felhasználói felületet.
- Megfelelően alkalmazza a DOM-kezelés alapvető műveleteit.
- JSDoc-kommentekkel dokumentálja az elkészített függvényeket és osztályokat.

A hangsúly a **DOM működésének megértésén, a JavaScript és HTML összekapcsolásán, valamint a dinamikus felhasználói felületek alapvető műveleteinek gyakorlati alkalmazásán** van.