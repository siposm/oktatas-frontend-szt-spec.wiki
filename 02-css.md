## GYAKORLÓ HÁZI FELADAT – CSS alapok

### 🔖 A feladat célja

Egészítse ki a korábbi házi feladat során elkészített, több aloldalból álló statikus weboldalát **CSS-stílusokkal**!

A feladat célja, hogy gyakorlatot szerezzen a CSS alapvető használatában, a különböző szelektorok és tulajdonságok alkalmazásában, valamint a weboldalak megjelenésének testreszabásában.

**Fontos:** A feladat során elegendő az órán tanult alapvető CSS-ismeretek alkalmazása. Összetett animációk, speciális elrendezések vagy külső CSS-keretrendszerek használata nem szükséges.

### 📌 1. Közös CSS-stíluslap létrehozása

- Hozzon létre egy `styles.css` nevű fájlt, és kapcsolja hozzá a korábban elkészített HTML-oldalakhoz.
- Alakítsa ki a weboldal egységes megjelenését az alábbi tulajdonságok használatával:
  - Háttérszín (`background-color`).
  - Szövegszín (`color`).
  - Betűtípus és betűméret (`font-family`, `font-size`).
  - Szövegigazítás (`text-align`).
  - Margók és belső térközök (`margin`, `padding`).
  - Szegélyek és lekerekítések (`border`, `border-radius`).
- Formázza meg a címsorokat, bekezdéseket és hivatkozásokat.
- Alkalmazzon legalább egy-egy **elemszelektort, osztályszelektort és azonosítószelektort**.

### 📌 2. Aloldalak egyedi formázása

- Hozzon létre az egyes aloldalakhoz külön CSS-fájlokat (például `contact.css`).
- Az oldalspecifikus CSS-fájlok kizárólag az adott aloldalra vonatkozó, egyedi stílusokat tartalmazzák.
- A közösen használt formázásokat továbbra is a `styles.css` fájlban helyezze el.
- Figyelje meg, hogyan működik a CSS-szabályok öröklődése és felülírása.
- Próbálja ki a `class` és `id` attribútumok használatát a különböző HTML-elemek formázásához.

### 📌 3. Navigáció és tartalmi elemek formázása

- Alakítsa át a főoldal navigációs menüjének megjelenését:
  - Módosítsa a hivatkozások színét és hátterét.
  - Távolítsa el a hivatkozások alapértelmezett aláhúzását.
  - Használja a `:hover` pszeudoosztályt az egérmutató alatti megjelenés megváltoztatásához.
- Formázza meg legalább egy lista vagy táblázat megjelenését.
- Állítson be megfelelő méreteket és térközöket a képekhez.
- Alkalmazza a `width`, `max-width`, `margin` és `padding` tulajdonságokat a tartalmi elemek elrendezéséhez.

### 📌 4. Kapcsolatfelvételi űrlap formázása

A korábban elkészített `contact.html` oldalon található űrlapot egészítse ki CSS-formázásokkal.

- Állítson be egységes megjelenést a szöveges beviteli mezőkhöz, legördülő listákhoz és gombokhoz.
- Használjon megfelelő belső térközöket és szegélyeket.
- Formázza az űrlap feliratait (`label`).
- Alkalmazza a `:focus` pszeudoosztályt valamelyik beviteli mezőn.
- **Készítsen egyedi megjelenést az űrlap elküldésére szolgáló gombhoz**, beleértve a háttérszínt, szövegszínt, szegélyt és lekerekítést.
- A gomb megjelenésének elkészítéséhez használhat online CSS-generátort is (például [CSS Button Generator](https://www.cssportal.com/css3-button-generator/)).

### 📌 5. Reszponzív megjelenés – Media Query

Legalább egy oldalon (például `index.html`) valósítson meg egyszerű, képernyőmérettől függő megjelenést **CSS Media Query** segítségével.

Alakítson ki eltérő stílusbeállításokat az alábbi három képernyőmérethez:

- **Mobil:** 576 px alatt.
- **Tablet:** 576–991 px között.
- **Asztali:** 992 px-től.

A különböző méreteken legalább egy jól látható tulajdonság változzon meg, például:

- A weboldal háttérszíne.
- A címsorok betűmérete.
- A navigációs elemek elrendezése.
- A tartalom szélessége vagy belső térköze.

A megvalósítást ellenőrizze a böngésző fejlesztői eszközeinek segítségével, különböző képernyőméreteket szimulálva.

### 📌 6. További CSS-lehetőségek kipróbálása

Az alapfeladatok teljesítése után próbáljon ki néhány további CSS-tulajdonságot:

- Egyszerű árnyékok alkalmazása (`box-shadow`, `text-shadow`).
- Színátmenetes háttér kialakítása (`linear-gradient`).
- Egéreseményre változó megjelenés (`:hover`).
- Egyszerű áttűnés alkalmazása (`transition`).
- Háttérkép beállítása (`background-image`).
- Egy vagy több elem középre igazítása.
- Egyszerű elrendezés kialakítása `display: flex` segítségével.

Ezek a lehetőségek nem kötelezőek, de segíthetnek a CSS további megismerésében.

### 📌 7. Ellenőrzés és tesztelés

A feladat elkészítése után:

- Ellenőrizze, hogy minden HTML-oldalon megfelelően betöltődnek-e a CSS-fájlok.
- Vizsgálja meg, hogy a közös stílusok egységesen jelennek-e meg az aloldalakon.
- Próbálja ki a `:hover` és `:focus` állapotok működését.
- Ellenőrizze a reszponzív megjelenést különböző képernyőméreteken.
- Használja a böngésző fejlesztői eszközeit (DevTools) a CSS-szabályok megvizsgálására és módosítására.

### 🎯 Elvárt eredmény

A feladat végére a korábban elkészített HTML-weboldal rendelkezzen **egységes, CSS-alapú megjelenéssel**, amelyet közös és oldalspecifikus stíluslapok segítségével alakított ki.

A weboldalon jelenjenek meg az alapvető szöveg-, szín-, háttér-, térköz- és szegélyformázások, egyedi navigációs és űrlapstílusok, valamint legalább egy egyszerű, három képernyőméretre kialakított reszponzív megoldás.

A hangsúly a **CSS alapvető működésének megértésén, a szelektorok és tulajdonságok helyes használatán, valamint a HTML és CSS összekapcsolásának gyakorlásán** van.