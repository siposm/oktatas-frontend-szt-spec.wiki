## GYAKORLÓ HÁZI FELADAT – JavaScript tömbmetódusok és modulok

### 🔖 A feladat célja

Készítse el az alábbi JavaScript gyakorlófeladatokat a megadott adatforrások felhasználásával!

A feladat célja, hogy gyakorlatot szerezzen a **JavaScript beépített tömbmetódusainak használatában**, különösen az adatok szűrésében, átalakításában, rendezésében és összesítésében. Emellett megismerkedjen a JavaScript modulrendszerével és a programkód több fájlra történő felbontásával.

**Fontos követelmények:**

- A feladatokat külön függvények segítségével valósítsa meg.
- Elsősorban a JavaScript beépített tömbmetódusait használja (`map`, `filter`, `reduce`, `find`, `sort`, `some`, `every` stb.).
- A műveleteket lehetőség szerint hagyományos `for` és `while` ciklusok nélkül oldja meg.
- A függvények az eredményeket visszatérési értékként adják vissza.
- A megoldásokat szervezze külön JavaScript-modulokba.
- Az elkészített függvényekhez használjon JSDoc-kommenteket.

### 📌 1. Projekt létrehozása

Hozzon létre egy új JavaScript-projektet, amely az alábbi fájlokat tartalmazza:

```text
javascript-array-practice/
├── index.html
├── data.js
├── number-utils.js
├── student-utils.js
└── app.js
```

Az `index.html` fájlban az alkalmazás belépési pontját modulként hivatkozza be:

```html
<script type="module" src="app.js"></script>
```

Az egyes feladatokat a megfelelő JavaScript-fájlokban valósítsa meg. Az eredményeket a böngésző konzolján jelenítse meg.

### 📌 2. Adatforrások (`data.js`)

A feladatok megoldásához használja az alábbi két tömböt:

```javascript
export const numbers = [12, 5, 8, 21, 3, 16, 9, 30, 7, 14, 25, 6]

export const students = [
  { id: 1, name: "Anna", age: 21, grade: 5, active: true },
  { id: 2, name: "Béla", age: 24, grade: 3, active: true },
  { id: 3, name: "Csilla", age: 20, grade: 4, active: false },
  { id: 4, name: "Dávid", age: 23, grade: 2, active: true },
  { id: 5, name: "Eszter", age: 22, grade: 5, active: true },
  { id: 6, name: "Ferenc", age: 25, grade: 1, active: false },
  { id: 7, name: "Gábor", age: 19, grade: 4, active: true },
  { id: 8, name: "Hanna", age: 22, grade: 3, active: false }
]
```

A `numbers` tömb egész számokat, míg a `students` tömb hallgatói adatokat tartalmaz.

Az adatforrásokat a későbbi moduláris felépítés során a `data.js` fájlból tegye elérhetővé a többi modul számára.

### 📌 3. Számok feldolgozása (`number-utils.js`)

A `numbers` tömb felhasználásával készítsen külön függvényeket az alábbi feladatok megoldására:

1. **Tömb létrehozása:** Készítsen egy új tömböt, amely a 10 és 25 közötti számokat tartalmazza, a határértékeket is beleértve.
2. **Páratlan számok összege:** Számítsa ki a tömbben található páratlan számok összegét.
3. **Átlagszámítás:** Határozza meg a 20-nál nagyobb számok átlagát.
4. **Második legnagyobb érték:** Keresse meg a tömb második legnagyobb különböző számát.

**Követelmény:** A megoldások során használja a megfelelő beépített tömbmetódusokat, különösen a `filter`, `reduce` és `sort` metódusokat.

### 📌 4. Hallgatói adatok feldolgozása (`student-utils.js`)

A `students` tömb felhasználásával készítsen külön függvényeket az alábbi feladatok megoldására:

1. **Jeles hallgatók száma:** Határozza meg, hány hallgató kapott 5-ös érdemjegyet.
2. **Legidősebb aktív hallgató:** Keresse meg a legidősebb aktív hallgatót, és adja vissza az adatait.
3. **Nevek átalakítása:** Készítsen egy új tömböt, amely kizárólag a hallgatók neveit tartalmazza, csupa nagybetűvel.
4. **Hallgatók rendezése:** Rendezze a hallgatókat érdemjegy szerint csökkenő sorrendbe. Azonos érdemjegy esetén a neveket ábécérendben jelenítse meg.
5. **Sikeres teljesítés ellenőrzése:** Vizsgálja meg, hogy minden inaktív hallgató sikeresen teljesített-e, vagyis legalább 2-es érdemjegyet szerzett.
6. **Hallgatói statisztika:** Készítsen egy objektumot, amely tartalmazza az aktív és inaktív hallgatók számát.

   Az eredmény például az alábbi struktúrával rendelkezzen:

   ```javascript
   {
     active: 5,
     inactive: 3
   }
   ```

**Követelmény:** A feladatok során alkalmazza a `filter`, `map`, `find`, `sort`, `every` és egyéb megfelelő tömbmetódusokat.

A rendezés során ügyeljen arra, hogy az eredeti `students` tömb tartalma ne módosuljon.

### 📌 5. JavaScript-modulok használata

A korábban elkészített függvényeket szervezze külön JavaScript-modulokba az alábbi felosztás szerint:

- **`data.js`:** A feladatokhoz szükséges `numbers` és `students` tömbök tárolása és exportálása.
- **`number-utils.js`:** A számok feldolgozásához kapcsolódó függvények.
- **`student-utils.js`:** A hallgatói adatok feldolgozásához kapcsolódó függvények.
- **`app.js`:** Az alkalmazás belépési pontja, ahol a szükséges függvényeket meghívja és az eredményeket megjeleníti.

A modulok kialakítása során:

1. Használja az `export` kulcsszót a függvények és adatok elérhetővé tételéhez.
2. Használja az `import` kulcsszót a más modulokban található függvények és adatok felhasználásához.
3. Az `app.js` fájlban hívja meg az összes elkészített függvényt.
4. A függvények visszatérési értékeit jelenítse meg a böngésző konzolján.

### 📌 6. Kódminőség és dokumentáció

A megoldás során ügyeljen az alábbi szempontokra:

- Használjon beszédes függvény- és változóneveket.
- Alkalmazza megfelelően a `const` és `let` kulcsszavakat.
- Használjon arrow function kifejezéseket a tömbmetódusok callback függvényeinél.
- Kerülje a felesleges kódismétléseket.
- A függvények lehetőség szerint ne módosítsák az eredeti adatforrásokat.
- A függvények működését dokumentálja JSDoc-kommentekkel.

### 📌 7. Ellenőrzés és tesztelés

A feladatok elkészítése után:

- Nyissa meg a projektet egy helyi fejlesztői szerveren keresztül (például VS Code Live Server).
- Ellenőrizze, hogy a JavaScript-modulok megfelelően betöltődnek-e.
- Vizsgálja meg az egyes függvények eredményeit a böngésző konzolján.
- Próbálja ki a függvényeket módosított bemeneti adatokkal is.
- Ellenőrizze, hogy az adatok szűrése, rendezése és összesítése megfelelően működik-e.
- Győződjön meg arról, hogy nem jelennek meg JavaScript-hibák a konzolon.

### 🎯 Elvárt eredmény

A feladat végére rendelkezzen egy **moduláris felépítésű JavaScript-alkalmazással**, amelyben:

- A számokkal és hallgatókkal kapcsolatos műveleteket külön függvények végzik.
- A feladatokat elsősorban beépített JavaScript-tömbmetódusok segítségével oldja meg.
- Megfelelően alkalmazza a szűrési, leképezési, rendezési és összesítési műveleteket.
- Az adatforrások és a feldolgozó függvények külön modulokban találhatók.
- Az egyes modulok az `import` és `export` kulcsszavak segítségével kapcsolódnak egymáshoz.
- Az eredmények az `app.js` fájlon keresztül, a böngésző konzolján jelennek meg.

A hangsúly a **JavaScript beépített tömbmetódusainak magabiztos használatán, a függvényalapú adatfeldolgozáson és a moduláris programfelépítés gyakorlati elsajátításán** van.