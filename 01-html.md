## GYAKORLÓ HÁZI FELADAT – HTML alapok

### 🔖 A feladat célja

Készítsen egy **több aloldalból álló, statikus weboldalt** egy tetszőlegesen választott témában, kizárólag HTML használatával.

A feladat célja, hogy gyakorlatot szerezzen a HTML-dokumentumok létrehozásában, a különböző HTML-elemek és attribútumok használatában, a weboldalak összekapcsolásában, valamint a Visual Studio Code fejlesztőkörnyezet lehetőségeinek megismerésében.

**Fontos:** A feladat során kizárólag HTML-ismereteket alkalmazzon! CSS, JavaScript vagy egyéb technológia használata nem szükséges.

### 📌 1. Projekt létrehozása

- Hozzon létre egy új mappát a projekt számára, majd nyissa meg a Visual Studio Code szerkesztőben.
- Hozzon létre egy `index.html` nevű fájlt, amely a weboldal főoldala lesz.
- Készítse el a szabványos HTML-dokumentum alapstruktúráját (`DOCTYPE`, `html`, `head`, `body`).
- Állítsa be a dokumentum nyelvét, karakterkódolását és az oldal címét.
- Használja a VS Code beépített Emmet funkcióit a HTML-kód gyorsabb elkészítéséhez.

### 📌 2. Főoldal elkészítése

Készítse el a weboldal főoldalát, amely bemutatja a választott témát, és navigációs lehetőséget biztosít a további aloldalakhoz.

A főoldal tartalmazza az alábbi elemeket:

- **Fejléc:** Az oldal címe és egy rövid bemutatkozó szöveg.
- **Navigáció:** Hivatkozások a főoldalra és a létrehozott aloldalakra.
- **Fő tartalom:** A választott téma részletesebb bemutatása, megfelelő címsorokkal és bekezdésekkel.
- **Listák:** Legalább egy számozott (`ol`) és egy számozatlan (`ul`) lista.
- **Táblázat:** Legalább egy táblázat (`table`), amely fejlécet és több adatsort tartalmaz.
- **Lábléc:** Az oldal készítőjének neve és egyéb tetszőleges információk.

Törekedjen a szemantikailag megfelelő HTML-elemek használatára (`header`, `nav`, `main`, `section`, `article`, `footer`).

### 📌 3. Aloldalak létrehozása

Hozzon létre **legalább három további HTML-oldalt**, amelyek tartalma kapcsolódik a főoldalon bemutatott témához.

#### 3.1. Navigáció és hivatkozások

- Kösse össze a létrehozott HTML-oldalakat az `a` elem segítségével.
- Minden aloldalról biztosítsa a visszanavigálás lehetőségét a főoldalra.
- Helyezzen el legalább egy külső weboldalra mutató hivatkozást.
- Próbálja ki a hivatkozások `target` és `title` attribútumait.
- Hozzon létre egy oldalon belüli hivatkozást, amely az adott dokumentum egy meghatározott szakaszára ugrik.

#### 3.2. Képek megjelenítése

- Hozzon létre egy `assets` nevű mappát a projektben.
- Töltsön le legalább két, a választott témához kapcsolódó képet, és helyezze el ebben a mappában.
- Jelenítse meg a képeket valamelyik aloldalon az `img` elem segítségével.
- Használja megfelelően a `src`, `alt`, `width` és `height` attribútumokat.
- Próbálja ki a relatív elérési utak használatát.

#### 3.3. Videó beágyazása

- Keressen a választott témához kapcsolódó YouTube-videót.
- Ágyazza be a videót valamelyik aloldalba az `iframe` HTML-elem segítségével.
- Adjon meg megfelelő címet (`title` attribútum) a beágyazott tartalomnak.
- Próbálja ki a beágyazás méretének módosítását a HTML-attribútumok segítségével.

### 📌 4. Kapcsolatfelvételi űrlap

Készítsen egy `contact.html` nevű aloldalt, amely egy kapcsolatfelvételi űrlapot tartalmaz.

Az űrlapban használja fel az alábbi HTML-elemeket:

- **Szöveges mező:** Név megadása (`input type="text"`).
- **E-mail-cím:** E-mail-cím megadása (`input type="email"`).
- **Telefonszám:** Telefonszám megadása (`input type="tel"`).
- **Rádiógombok:** Egy lehetőség kiválasztása több opció közül (`input type="radio"`).
- **Jelölőnégyzetek:** Egy vagy több lehetőség kiválasztása (`input type="checkbox"`).
- **Legördülő lista:** Választási lehetőségek megadása (`select`, `option`).
- **Többsoros szövegmező:** Üzenet megadása (`textarea`).
- **Gombok:** Az űrlap elküldésére és alaphelyzetbe állítására szolgáló gombok.

Az űrlap elkészítése során:

- Használjon `label` elemeket az egyes mezők feliratozásához.
- Kapcsolja össze a feliratokat és az űrlapmezőket a `for` és `id` attribútumok segítségével.
- Alkalmazza a `required`, `placeholder`, `minlength` és `maxlength` attribútumokat, ahol indokolt.
- Használjon `fieldset` és `legend` elemeket az összetartozó mezők csoportosítására.
- Próbálja ki a böngésző beépített HTML-űrlapellenőrzési lehetőségeit.

**Megjegyzés:** Az űrlap tényleges adatfeldolgozását vagy elküldését nem szükséges megvalósítani. A feladat kizárólag a HTML-űrlap elkészítésére és működésének megismerésére irányul.

### 📌 5. További HTML-elemek kipróbálása

A korábbi feladatok teljesítése után egészítse ki a weboldalt további HTML-elemekkel.

Néhány javaslat:

- Szövegformázó elemek használata (`strong`, `em`, `mark`, `small`, `sub`, `sup`).
- Rövidítések és idézetek megjelenítése (`abbr`, `blockquote`, `q`).
- Vízszintes elválasztó vonal (`hr`) alkalmazása.
- Részletek megjelenítése és elrejtése (`details`, `summary`).
- Képek és képaláírások összekapcsolása (`figure`, `figcaption`).
- Dátumok és időpontok szemantikus megadása (`time`).
- Letölthető fájlra mutató hivatkozás létrehozása a `download` attribútummal.

### 📌 6. Ellenőrzés és tesztelés

A feladat elkészítése után ellenőrizze a weboldal működését.

- Nyissa meg a főoldalt és az aloldalakat böngészőben.
- Ellenőrizze, hogy minden navigációs hivatkozás megfelelően működik-e.
- Győződjön meg arról, hogy a képek és a beágyazott videó megjelennek.
- Próbálja ki az űrlap különböző mezőit és a HTML-alapú ellenőrzéseket.
- Ellenőrizze, hogy a HTML-elemek megfelelően vannak-e egymásba ágyazva és lezárva.
- Vizsgálja meg az elkészült dokumentumokat a [W3C HTML Validator](https://validator.w3.org/) segítségével, és javítsa a feltárt hibákat.

### 📌 7. Szorgalmi feladatok

Amennyiben a kötelező feladatokkal elkészült, az alábbi lehetőségeket is kipróbálhatja:

- Készítsen egy egyszerű, HTML-elemekre épülő GYIK (gyakran ismételt kérdések) oldalt.
- Hozzon létre egy képgalériát a `figure` és `figcaption` elemek használatával.
- Készítsen önéletrajzot vagy portfólióoldalt kizárólag HTML segítségével.
- Használjon további űrlapmezőtípusokat (`date`, `number`, `range`, `color`, `file`).
- Hozzon létre egy oldalt, amely különböző HTML-elemek működését mutatja be példákon keresztül.

### 🎯 Elvárt eredmény

A feladat végére rendelkezzen egy **legalább négy HTML-fájlból álló, egymással összekapcsolt, működő statikus weboldallal**, amelyben a tanult HTML-elemeket és attribútumokat megfelelően alkalmazza.

A hangsúly nem a weboldal vizuális megjelenésén, hanem a **HTML-dokumentumok helyes felépítésén, a szemantikus elemek használatán és a megszerzett ismeretek gyakorlati alkalmazásán** van.