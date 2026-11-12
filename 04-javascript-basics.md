## GYAKORLÓ HÁZI FELADAT – JavaScript alapok

### 🔖 A feladat célja

Készítse el az alábbi JavaScript programozási feladatokat a korábban megszerzett programozási ismereteinek felhasználásával!

A feladat célja, hogy gyakorlatot szerezzen a **JavaScript nyelv szintaktikájában, sajátosságaiban és alapvető programozási lehetőségeiben**, valamint a korábbi tantárgyak során megismert algoritmusok JavaScript nyelven történő megvalósításában.

A feladatok során különböző adattípusokkal és adatszerkezetekkel kell dolgoznia, többek között számokkal, szövegekkel, tömbökkel és objektumokkal.

**Fontos követelmények:**

- Minden részfeladatot külön függvény segítségével valósítson meg.
- Ahol indokolt, használjon paramétereket és visszatérési értékeket.
- A feladatokat **saját algoritmusokkal oldja meg**, ne a problémát közvetlenül megoldó beépített tömbmetódusokkal (`sort`, `filter`, `map`, `reduce`, `find` stb.).
- Használjon ciklusokat, elágazásokat és változókat az algoritmusok megvalósításához.
- A függvények eredményeit jelenítse meg a böngésző konzolján (`console.log`).
- Ahol szükséges, hozzon létre saját osztályokat és objektumokat.

### 📌 1. Projekt létrehozása

Hozzon létre egy új projektet, amelyben az egyes feladatcsoportokat külön JavaScript-fájlokban valósítja meg.

A projekt az alábbi fájlokat tartalmazza:

```text
javascript-practice/
├── index.html
├── numbers.js
├── strings.js
├── arrays.js
└── objects.js
```

Az `index.html` fájlban hivatkozza be a JavaScript-állományokat:

```html
<script src="numbers.js"></script>
<script src="strings.js"></script>
<script src="arrays.js"></script>
<script src="objects.js"></script>
```

Az egyes fájlokban külön függvények segítségével oldja meg a hozzájuk tartozó feladatokat.

**Megjegyzés:** A feladatok megoldásához nincs szükség HTML-felület kialakítására. Az eredményeket a böngésző fejlesztői eszközeinek konzolján jelenítse meg. A különböző fájlokban deklarált változók és függvények elnevezése során ügyeljen a névütközések elkerülésére.

### 📌 2. Egyszerű feladatok számokkal (`numbers.js`)

Hozzon létre egy 30 elemből álló tömböt, amelyet kézzel megadott, tetszőleges egész számokkal tölt fel.

A tömb tartalmazzon ismétlődő értékeket is, valamint 10-nél kisebb, 10 és 20 közötti, illetve 20-nál nagyobb számokat.

Készítsen külön függvényeket az alábbi feladatok megoldására:

1. **Minimumkeresés:** Határozza meg a tömb legkisebb elemét.
2. **Maximumkeresés:** Határozza meg a tömb legnagyobb elemét.
3. **Rendezés:** Rendezze a tömb elemeit növekvő, majd csökkenő sorrendbe saját rendezési algoritmus segítségével. Mindkét esetben jelenítse meg az első öt elemet.
4. **Kiválogatás:** Válogassa ki a 10-nél nagyobb és 20-nál kisebb számokat egy új tömbbe.
5. **Ismétlődések eltávolítása:** Hozzon létre egy új tömböt, amelyben az eredeti tömb minden különböző értéke pontosan egyszer szerepel.

**Követelmény:** A feladatokhoz használjon saját algoritmusokat. A rendezés során például alkalmazhatja a korábban tanult egyszerű rendezési algoritmusok valamelyikét.

### 📌 3. Összetett feladatok szövegekkel (`strings.js`)

Az alábbi tömb filmek adatait tartalmazza szöveges formában.

```javascript
let movies = [
  "Inception#Sci-Fi#2010#8",
  "The Godfather#Bűnügyi#1972#9",
  "Interstellar#Sci-Fi#2014#8",
  "The Dark Knight#Akció#2008#9",
  "Pulp Fiction#Bűnügyi#1994#8",
  "Parasite#Dráma#2019#8",
  "Gladiator#Történelmi#2000#8"
];
```

Az egyes filmek adatai `#` karakterrel vannak elválasztva, az alábbi sorrendben:

`cím#kategória#megjelenési_év#értékelés`

A feladatok megoldásához dolgozza fel a szöveges adatokat, és szükség esetén alakítsa át őket a megfelelő adattípusra.

Készítsen külön függvényeket az alábbi feladatok megoldására:

1. **Régi filmek keresése:** Határozza meg, hogy található-e 20 évnél régebbi film a tömbben. Amennyiben igen, jelenítse meg az összes ilyen film címét. A számításhoz az aktuális évet vegye figyelembe.
2. **Átlagértékelés:** Számítsa ki a filmek átlagos értékelését.
3. **Leghosszabb cím:** Határozza meg, melyik film rendelkezik a leghosszabb címmel.
4. **Kategória szerinti keresés:** Készítsen függvényt, amely paraméterként kap egy kategóriát (például `"Sci-Fi"`), és visszaadja az adott kategóriához tartozó filmek címeit.
5. **Összetett keresés:** Határozza meg a második legmagasabb különböző értékelést. Számítsa ki az ezzel megegyező értékelésű filmek átlagos megjelenési évét.

**Követelmény:** A szövegek feldolgozásához használhatja a JavaScript beépített szövegkezelő metódusait (például `split`, `includes`, `substring`), de a keresési, kiválogatási és összesítési algoritmusokat saját maga valósítsa meg.

### 📌 4. Összetett feladatok többdimenziós tömbökkel (`arrays.js`)

Az alábbi tömb öt európai város havi átlaghőmérsékleti adatait tartalmazza.

```javascript
let temperatures = [
  [
    "Budapest",
    [2, 4, 9, 15, 20, 24, 27, 26, 21, 15, 8, 3]
  ],
  [
    "Vienna",
    [1, 3, 8, 14, 19, 23, 26, 25, 20, 14, 7, 2]
  ],
  [
    "Prague",
    [0, 2, 7, 13, 18, 22, 25, 24, 19, 13, 6, 1]
  ],
  [
    "Rome",
    [8, 9, 12, 16, 21, 25, 28, 28, 24, 19, 14, 10]
  ],
  [
    "Berlin",
    [1, 3, 7, 13, 18, 22, 24, 24, 19, 13, 7, 3]
  ]
];
```

Az egyes városokhoz tartozó 12 hőmérsékleti érték januártól decemberig követi egymást.

Készítsen külön függvényeket az alábbi feladatok megoldására:

1. **Adatok megjelenítése:** Jelenítse meg a konzolon az összes város adatait, a város nevével, éves átlaghőmérsékletével és a hónapok hőmérsékleti értékeivel együtt.

   Például:

   ```text
   Budapest (Éves átlag: X °C)
     Január: 2 °C
     Február: 4 °C
     Március: 9 °C
     ...
     December: 3 °C
   ```

2. **Legmelegebb július:** Határozza meg, melyik városban volt a legmagasabb júliusi átlaghőmérséklet. Holtverseny esetén jelenítse meg az összes érintett várost.
3. **Éves átlag:** Számítsa ki Budapest éves átlaghőmérsékletét.
4. **Meleg hónapok:** Keresse meg azokat a városokat, amelyekben legalább három hónap átlaghőmérséklete meghaladta a 25 °C-ot.
5. **Hőmérséklet-különbség:** Határozza meg, melyik városban volt a legnagyobb különbség az éves minimum- és maximumhőmérséklet között.
6. **Város szerinti keresés:** Készítsen függvényt, amely paraméterként kap egy városnevet, és visszaadja, hány hónapban haladta meg a havi átlaghőmérséklet a 20 °C-ot.

**Követelmény:** A feladatokat egymásba ágyazott ciklusok és saját algoritmusok használatával oldja meg, ahol ez indokolt.

### 📌 5. Összetett feladatok objektumokkal (`objects.js`)

Az alábbi tömb különböző autók adatait tartalmazza JavaScript-objektumok formájában.

```javascript
let cars = [
  {
    brand: "BMW",
    model: "M3",
    year: 2022,
    extras: ["Bőrülés", "Navigáció", "Tolatókamera"]
  },
  {
    brand: "Audi",
    model: "RS6",
    year: 2021,
    extras: ["Panorámatető", "Adaptív tempomat", "Ülésfűtés"]
  },
  {
    brand: "Mercedes",
    model: "C63 AMG",
    year: 2023,
    extras: ["Sportülés", "360° kamera", "Head-up display"]
  },
  {
    brand: "Ford",
    model: "Mustang",
    year: 2020,
    extras: ["Bőrülés", "Apple CarPlay", "Sport kipufogó"]
  }
];
```

A feladatok megoldásához használja az objektumok tulajdonságait, a tömbök kezelését és a korábban tanult algoritmusokat.

Készítsen külön függvényeket az alábbi feladatok megoldására:

1. **Régebbi autók keresése:** Határozza meg, hogy található-e öt évnél régebbi autó a tömbben. Amennyiben igen, jelenítse meg az összes ilyen autó márkáját és modelljét. A számításhoz az aktuális évet vegye figyelembe.
2. **Átlagos évjárat:** Számítsa ki az autók átlagos gyártási évét.
3. **Leghosszabb modellnév:** Határozza meg, melyik autó rendelkezik a leghosszabb modellnévvel.
4. **Extrák szerinti keresés:** Készítsen függvényt, amely paraméterként kap egy extrát (például `"Bőrülés"`), és visszaadja az ezzel rendelkező autók márkáját és modelljét.
5. **Leggyakoribb márka:** Határozza meg, melyik márkából szerepel a legtöbb autó a tömbben. Holtverseny esetén jelenítse meg az összes érintett márkát.
6. **Különböző extrák száma:** Számítsa meg, hány különböző extra szerepel összesen az autók között.
7. **Legtöbb extrával rendelkező autó:** Határozza meg, melyik autónak van a legtöbb extrája.
8. **Extrák száma szerinti kiválogatás:** Adja vissza azoknak az autóknak a márkáját és modelljét, amelyek legalább három extrával rendelkeznek.
9. **Ismétlődő extrák:** Határozza meg, mely extrák fordulnak elő egynél több különböző autónál.
10. **Összetett keresés:** Határozza meg a második legrégebbi különböző gyártási évet, majd számítsa ki az ezzel megegyező évjáratú autók átlagos extraszámát.
11. **Objektumorientált megoldás:** Készítsen egy `Car` nevű osztályt, amely rendelkezik az autók adatainak megfelelő tulajdonságokkal (`brand`, `model`, `year`, `extras`). Járja be a `cars` tömböt, és minden névtelen objektumból hozzon létre egy-egy `Car` típusú példányt. Az új példányokat tárolja egy külön tömbben.

**Követelmény:** A feladatok megoldása során megfelelően használja az objektumok tulajdonságait, a tömbbejárást, valamint az osztályok és konstruktorok JavaScript-szintaktikáját.

### 📌 6. Függvények és kódminőség

A feladatok megoldása során ügyeljen az alábbi szempontokra:

- Használjon beszédes változó- és függvényneveket.
- A függvények lehetőség szerint egyetlen jól meghatározott feladatot lássanak el.
- Kerülje az azonos kódrészletek felesleges ismétlését.
- Használja megfelelően a `let` és `const` kulcsszavakat.
- Ahol lehetséges, a függvények `return` utasítással adják vissza az eredményt, ne kizárólag a konzolra írjanak.
- Kezelje az egyszerűbb speciális eseteket is (például üres tömb, nem létező város vagy kategória).
- A megoldásokhoz rövid megjegyzéseket is fűzhet, amelyek segítik az algoritmusok megértését.

### 📌 7. Ellenőrzés és tesztelés

A feladatok elkészítése után:

- Nyissa meg az `index.html` fájlt böngészőben.
- A fejlesztői eszközök konzoljában ellenőrizze az egyes JavaScript-fájlok futását.
- Hívja meg az elkészített függvényeket különböző paraméterekkel.
- Ellenőrizze, hogy a számítások és keresések megfelelő eredményt adnak-e.
- Próbálja ki a függvények működését néhány módosított bemeneti adattal is.
- Ellenőrizze, hogy nem jelennek-e meg JavaScript-hibák a konzolon.
- Használja a böngésző hibakereső eszközeit (`debugger`, töréspontok) az algoritmusok működésének megfigyelésére.

### 📌 8. Szorgalmi feladatok

A kötelező feladatok teljesítése után próbáljon ki néhány további lehetőséget:

- Készítsen függvényt, amely meghatározza egy számtömb mediánját.
- Bővítse a filmek adatait további filmekkel és kategóriákkal.
- Készítsen olyan függvényt, amely a hőmérsékleti adatok alapján meghatározza a legmelegebb évszakot.
- Bővítse a `Car` osztályt saját metódusokkal, például az autó adatainak szöveges megjelenítésével.
- Próbálja meg az elkészült algoritmusokat később beépített JavaScript-tömbmetódusokkal is megvalósítani, majd hasonlítsa össze a különböző megoldásokat.

### 🎯 Elvárt eredmény

A feladat végére rendelkezzen egy **négy külön JavaScript-fájlban megvalósított, működő gyakorlófeladat-gyűjteménnyel**, amelyben:

- Saját algoritmusokkal oldja meg a keresési, kiválogatási, rendezési és összesítési feladatokat.
- Megfelelően alkalmazza a JavaScript vezérlési szerkezeteit.
- Függvényeket hoz létre paraméterekkel és visszatérési értékekkel.
- Képes szöveges adatok, tömbök és objektumok feldolgozására.
- Alkalmazza az objektumorientált programozás alapjait.
- A megoldások eredményeit a böngésző konzolján ellenőrzi.

A hangsúly a **JavaScript nyelv alapvető szintaktikájának elsajátításán, az algoritmikus gondolkodás fejlesztésén és a korábban megszerzett programozási ismeretek gyakorlati alkalmazásán** van.