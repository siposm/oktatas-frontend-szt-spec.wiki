## GYAKORLÓ HÁZI FELADAT – Bootstrap

### 🔖 A feladat célja

Készítsen egy **több aloldalból álló, reszponzív statikus weboldalt** egy tetszőlegesen választott témában, HTML és **Bootstrap 5.3** használatával!

A feladat célja, hogy gyakorlatot szerezzen a Bootstrap CSS-keretrendszer használatában, az előre definiált komponensek és segédosztályok alkalmazásában, valamint a reszponzív weboldalak kialakításában.

**Fontos:** A feladat során elsősorban a Bootstrap beépített lehetőségeit használja! Egyedi CSS alkalmazása megengedett, de törekedjen arra, hogy a formázásokat Bootstrap-osztályok segítségével valósítsa meg. JavaScript programozásra nincs szükség.

### 📌 1. Projekt létrehozása

- Hozzon létre egy új projektmappát, majd nyissa meg a Visual Studio Code fejlesztőkörnyezetben.
- Hozzon létre egy `index.html` nevű fájlt, amely a weboldal főoldala lesz.
- Készítse el a szabványos HTML-dokumentum alapstruktúráját.
- Kapcsolja hozzá a projekthez a Bootstrap 5.3 CSS- és JavaScript-fájljait CDN segítségével.
- Gondoskodjon a reszponzív megjelenítéshez szükséges `viewport` metaelem beállításáról.
- A projektben hozzon létre egy `assets` mappát a képek és egyéb erőforrások tárolására.

### 📌 2. Főoldal elkészítése

Készítse el a weboldal főoldalát, amely bemutatja a választott témát, és navigációs lehetőséget biztosít a további aloldalakhoz.

A főoldal tartalmazza az alábbi elemeket:

- **Fejléc:** Az oldal címe és egy rövid bemutatkozó szöveg.
- **Navigáció:** Bootstrap `navbar` komponens használatával kialakított navigációs menü.
- **Fő tartalom:** A választott téma bemutatása, megfelelő címsorokkal, bekezdésekkel és képekkel.
- **Kártyák:** Legalább három Bootstrap `card` komponens, amelyek különböző tartalmakat mutatnak be.
- **Lábléc:** Az oldal készítőjének neve és egyéb tetszőleges információk.

A weboldal tartalmának elrendezéséhez használja a Bootstrap `container`, `row` és `col` osztályait.

### 📌 3. Navigáció és aloldalak létrehozása

Hozzon létre **legalább három további HTML-oldalt**, amelyek tartalma kapcsolódik a főoldalon bemutatott témához.

- Minden oldalon jelenjen meg azonos felépítésű navigációs menü.
- A navigációhoz használja a Bootstrap `navbar` komponensét.
- A navigációs menü kisebb képernyőkön legyen összecsukható (`navbar-toggler`, `collapse`).
- A menüpontok segítségével lehessen navigálni a főoldal és az aloldalak között.
- Az aktuális oldal menüpontját jelölje megfelelő Bootstrap-osztállyal (`active`).
- Legalább egy aloldalon helyezzen el külső weboldalra mutató hivatkozást.

### 📌 4. Bootstrap Grid és reszponzív elrendezés

Alakítson ki legalább egy olyan tartalmi részt, amelynek elrendezése a képernyő szélességétől függően változik.

Használja a Bootstrap Grid rendszerét az alábbiak megvalósítására:

- Mobilon a tartalmi elemek egymás alatt jelenjenek meg.
- Tableten két oszlopban helyezkedjenek el.
- Asztali képernyőn három oszlopban jelenjenek meg.

Ehhez használja például a `col-12`, `col-md-6` és `col-lg-4` osztályokat.

Próbálja ki a Bootstrap térközkezelő osztályait is (`m-*`, `p-*`, `g-*`, `gap-*`).

### 📌 5. Bootstrap komponensek alkalmazása

A weboldalon használjon fel **legalább négy különböző Bootstrap-komponenst** az alábbiak közül:

- **Card:** Tartalmak megjelenítése kártyákban.
- **Alert:** Figyelmeztető vagy tájékoztató üzenet.
- **Badge:** Kategóriák, címkék vagy állapotok megjelenítése.
- **Accordion:** Lenyitható tartalmi részek.
- **Button:** Különböző megjelenésű gombok.
- **List group:** Listák megjelenítése.
- **Table:** Bootstrap-osztályokkal formázott táblázat.
- **Carousel:** Képek közötti lapozás.

A komponenseket a választott témához kapcsolódó, értelmes tartalommal töltse fel.

### 📌 6. Képek és beágyazott tartalmak

- Helyezzen el legalább két képet az `assets` mappában, és jelenítse meg őket a weboldalon.
- Használja az `img-fluid` osztályt a képek reszponzív megjelenítéséhez.
- Próbálja ki a Bootstrap képekkel kapcsolatos formázási lehetőségeit (`rounded`, `rounded-circle`, `img-thumbnail`).
- Ágyazzon be egy YouTube-videót valamelyik aloldalba `iframe` segítségével.
- A beágyazott videó reszponzív megjelenítéséhez használja a Bootstrap `ratio` segédosztályait.

### 📌 7. Kapcsolatfelvételi űrlap

Hozzon létre egy `contact.html` nevű aloldalt, amelyen egy Bootstrap segítségével formázott kapcsolatfelvételi űrlap található.

Az űrlap tartalmazza az alábbi mezőket:

- Név (`input type="text"`).
- E-mail-cím (`input type="email"`).
- Telefonszám (`input type="tel"`).
- Tárgy kiválasztása legördülő listából (`select`).
- Kapcsolatfelvétel módjának kiválasztása rádiógombokkal (`radio`).
- Adatkezelési feltételek elfogadása jelölőnégyzettel (`checkbox`).
- Üzenet megadása többsoros szövegmezőben (`textarea`).
- Küldés és alaphelyzetbe állítás gombok.

Az űrlap kialakítása során:

- Használja a Bootstrap `form-control`, `form-select`, `form-check`, `form-label` osztályait.
- Alkalmazzon megfelelő térközöket az űrlapmezők között.
- A gombokhoz használja a Bootstrap `btn` osztályait és színvariációit.
- Próbálja ki a `form-floating` osztályt legalább egy megfelelő beviteli mezőn.
- Az űrlap elrendezéséhez használja a Bootstrap Grid rendszerét.
- Alkalmazza a HTML beépített űrlapellenőrzési lehetőségeit (`required`, `minlength`, `maxlength`).

**Megjegyzés:** Az űrlap tényleges adatfeldolgozását nem szükséges megvalósítani.

### 📌 8. Bootstrap segédosztályok használata

A weboldal különböző részein alkalmazzon Bootstrap utility classokat az alábbi célokra:

- Szövegszínek és háttérszínek (`text-*`, `bg-*`).
- Szövegigazítás (`text-start`, `text-center`, `text-end`).
- Betűméretek és betűvastagságok (`fs-*`, `fw-*`).
- Margók és belső térközök (`m-*`, `p-*`).
- Szegélyek és lekerekítések (`border`, `rounded`).
- Árnyékok (`shadow`, `shadow-sm`, `shadow-lg`).
- Elemek igazítása Flexbox segítségével (`d-flex`, `justify-content-*`, `align-items-*`).
- Reszponzív megjelenítés (`d-none`, `d-md-block` stb.).

Törekedjen arra, hogy a formázásokhoz ne hozzon létre felesleges saját CSS-szabályokat, amennyiben a kívánt eredmény Bootstrap-osztályokkal is megvalósítható.

### 📌 9. További Bootstrap-lehetőségek kipróbálása

A kötelező feladatok teljesítése után próbáljon ki néhány további Bootstrap-funkciót:

- **Modal:** Felugró ablak megjelenítése.
- **Tooltip:** Kiegészítő információ megjelenítése egy elem fölé húzott egérmutatóval.
- **Offcanvas:** Oldalról becsúszó menü vagy tartalom.
- **Progress:** Folyamatjelző sáv.
- **Dropdown:** Legördülő menü.
- **Bootstrap Icons:** Ikonok elhelyezése a weboldalon.

Ezek használata nem kötelező, de lehetőséget biztosít a Bootstrap további komponenseinek megismerésére.

### 📌 10. Ellenőrzés és tesztelés

A feladat elkészítése után:

- Ellenőrizze, hogy minden HTML-oldalon megfelelően betöltődik-e a Bootstrap.
- Próbálja ki a navigáció és a különböző Bootstrap-komponensek működését.
- Vizsgálja meg a weboldal megjelenését mobilos, tabletes és asztali képernyőméreten.
- Ellenőrizze a képek, a beágyazott videó és az űrlap megjelenését.
- Használja a böngésző fejlesztői eszközeit (DevTools) a reszponzív megjelenés ellenőrzéséhez.
- Győződjön meg arról, hogy a weboldal minden aloldala megfelelően elérhető.

### 🎯 Elvárt eredmény

A feladat végére rendelkezzen egy **legalább négy HTML-fájlból álló, reszponzív, Bootstrap 5.3 alapú statikus weboldallal**, amely:

- Egységes navigációval és megjelenéssel rendelkezik.
- Használja a Bootstrap Grid rendszerét.
- Legalább négy különböző Bootstrap-komponenst tartalmaz.
- Reszponzívan jeleníti meg a tartalmakat és képeket.
- Tartalmaz egy Bootstrap segítségével formázott kapcsolatfelvételi űrlapot.
- A formázásokhoz elsősorban Bootstrap utility classokat alkalmaz.

A hangsúly a **Bootstrap alapvető működésének megértésén, a komponensek és segédosztályok megfelelő használatán, valamint az egyszerű, reszponzív weboldalak kialakításán** van.