## GYAKORLÓ HÁZI FELADAT – JavaScript aszinkron programozás és API-kezelés

### 🔖 A feladat célja

Készítse el az alábbi JavaScript gyakorlófeladatokat a korábban megszerzett programozási és DOM-kezelési ismereteinek felhasználásával!

A feladat célja, hogy gyakorlatot szerezzen az **aszinkron JavaScript-programozásban, a Fetch API használatában, a Promise-ok kezelésében**, valamint a külső API-król érkező adatok feldolgozásában és HTML-elemekben történő megjelenítésében.

**Fontos követelmények:**

- Az egyes API-hívásokat a gyakorlás érdekében **`.then()` láncolással és `async/await` szintaxissal is valósítsa meg**.
- Az API-hívásokhoz használja a `fetch()` függvényt.
- A feladatokat külön függvények segítségével oldja meg.
- Az adatok feldolgozásához használja a tanult JavaScript-tömbmetódusokat.
- A HTML-elemek létrehozásához és módosításához alkalmazza a DOM-kezelési ismereteit.
- A felhasználói felület kialakításához használjon **Bootstrap 5.3** komponenseket és segédosztályokat.
- Az elkészített függvényeket dokumentálja JSDoc-kommentekkel.

A feladatban említett komponensek (például `card`, `badge`, `button`) minden esetben a Bootstrap megfelelő komponenseire vonatkoznak.

### 📌 1. Szavak letöltése és feldolgozása

Az alábbi API-végpont szavakat tartalmazó adatokat szolgáltat:

`https://api.siposm.hu/word`

Készítsen függvényt, amely a `fetch()` segítségével letölti a szavakat, majd feldolgozza és megjeleníti azokat a böngésző konzolján.

A feldolgozás során alkalmazza az alábbi szabályokat:

1. Azokat a szavakat, amelyek **„a” betűvel kezdődnek**, alakítsa nagybetűssé.
2. Azokat a szavakat, amelyek nem „a” betűvel kezdődnek, és **hat karakternél hosszabbak**, jelenítse meg alulvonások közé helyezve (például `_balaton_`).
3. A többi szó változatlan formában jelenjen meg.

A feladatot valósítsa meg `.then()` láncolással és `async/await` használatával is.

### 📌 2. Szavak dinamikus megjelenítése Bootstrap-komponensekkel

Az előző feladatban használt API-végpont segítségével töltse le a szavakat, és jelenítse meg azokat a HTML-oldalon.

`https://api.siposm.hu/word`

A megjelenítés során:

1. Válogassa szét a szavakat karakterszámuk alapján:
   - **Páros karakterszámú szavak:** zöld Bootstrap `badge` (`bg-success`).
   - **Páratlan karakterszámú szavak:** piros Bootstrap `badge` (`bg-danger`).
2. A két szócsoportot külön-külön Bootstrap `card` komponensben jelenítse meg.
3. A kártyák címe jelezze, hogy páros vagy páratlan karakterszámú szavakat tartalmaznak.
4. Az egyes szavakhoz rendeljen kattintási eseménykezelőt.
5. Amikor a felhasználó egy szóra kattint, az adott szó jelenjen meg nagybetűs formában.

A Bootstrap-kártyák és badge-ek létrehozásához használja a tanult DOM-műveleteket.

### 📌 3. Paraméterezett API-hívások és eredmények tárolása

Készítsen egy egyszerű felületet, amelyen a felhasználó megadhatja, hány szót szeretne letölteni.

Az API-végpont a `count` paraméter segítségével hívható meg:

`https://api.siposm.hu/word?count=szam`

A feladat megvalósítása:

1. Hozzon létre egy szám típusú beviteli mezőt és egy gombot.
2. Gombnyomás hatására olvassa ki a megadott számot.
3. Az API-hívás előtt JavaScript segítségével ellenőrizze, hogy a szám **1 és 100 közötti egész szám** legyen.
4. Amennyiben a megadott érték nem megfelelő, jelenítsen meg tájékoztató üzenetet.
5. Megfelelő érték esetén hívja meg az API-t a megadott paraméterrel.
6. A sikeres API-hívások válaszait tárolja el egy tömbben.
7. A korábbi hívások eredményei maradjanak meg, és minden újabb eredmény jelenjen meg a HTML-oldalon.

A megjelenítés első körben egyszerű HTML-elemekkel történjen:

```text
1. hívás:
alma, körte, barack, nyúl, macska

2. hívás:
körte, barack

3. hívás:
barack, nyúl, macska, kutya, delfin
```

Miután az alapmegoldás működik, alakítsa át a megjelenítést Bootstrap-kártyák használatával:

- A kártya címe (`card-title`) tartalmazza a hívás sorszámát.
- A kártya tartalma (`card-body`) jelenítse meg a letöltött szavakat.
- Minden sikeres API-hívás külön kártyában jelenjen meg.

### 📌 4. Fejlesztői adatok feldolgozása és módosítása

Az alábbi végpont fejlesztők adatait szolgáltatja:

`https://api.siposm.hu/getDevelopers`

Töltse le az adatokat, majd a JavaScript beépített tömbmetódusainak segítségével készítse el a következő feladatokat.

#### 4.1. Adatok lekérdezése és feldolgozása

1. **HTML-ismeretek:** Határozza meg, hány fejlesztő rendelkezik `"HTML"` kompetenciával.
2. **Életkor szerinti keresés:** Keresse meg a 30 és 50 év közötti fejlesztőket, és jelenítse meg a nevüket.
3. **Cég szerinti keresés:** Keresse meg az `"alphatech"` cégnél dolgozó fejlesztőket, és jelenítse meg az e-mail-címüket.
4. **Év végi bónusz számítása:** A legfeljebb 30 éves fejlesztők év végi bónuszt kapnak, amelynek mértéke a fizetésüktől és a kompetenciáik számától függ.

   A bónusz kiszámításának szabálya: **minden kompetencia 1% bónuszt jelent az aktuális fizetésből**.

   Például egy öt kompetenciával rendelkező fejlesztő a fizetése 5%-át kapja meg bónuszként.

   Jelenítse meg a konzolon az érintett fejlesztők:
   - Nevét.
   - Jelenlegi fizetését.
   - Bónuszának százalékos mértékét.
   - Bónuszának összegét.
   - Bónusszal növelt fizetését.

#### 4.2. Fizetésemelés API-hívásokkal

Hozzon létre a HTML-oldalon egy **„Fizetésemelés”** feliratú gombot.

A gomb megnyomásakor az alábbi műveletek történjenek:

1. Kérdezze le a fejlesztők aktuális adatait.
2. Válogassa ki a frontend fejlesztőket.
3. Számítsa ki az érintett fejlesztők **3%-kal megemelt fizetését**.
4. A megfelelő API-végpont és HTTP-metódus használatával módosítsa a fejlesztők fizetését.
5. Mivel több fejlesztő adatait is módosítani kellhet, a kéréseket **`Promise.all()`** segítségével hajtsa végre.
6. A művelet befejezését követően jelenítsen meg tájékoztató üzenetet az eredményről.

**Fontos:** Az API minden felhasználó számára ugyanazt az adatbázist használja. Ha valaki módosítja az adatokat, a változtatások másoknál is megjelennek. Emiatt előfordulhat, hogy egyes adatok többször módosulnak. A rendelkezésre álló reset végpont segítségével az adatok visszaállíthatók az alapértelmezett állapotukba.

### 📌 5. Többoldalas alkalmazás készítése API-adatokból

Készítsen egy egyszerű, több aloldalból álló webalkalmazást a félév során tanult HTML-, Bootstrap- és JavaScript-ismeretek felhasználásával.

Az alkalmazás rendelkezzen az alábbi oldalakkal:

- **Főoldal:** Tetszőleges bemutatkozó tartalommal.
- **Fejlesztők:** A fejlesztők adatainak megjelenítése.
- **Kompetenciák:** A rendelkezésre álló kompetenciák kategorizált megjelenítése.
- **Munkakörök:** Az elérhető munkakörök listázása.

Az oldalak között Bootstrap `navbar` segítségével lehessen navigálni.

Az egyes aloldalak a következő API-végpontokat használják:

| Aloldal | API-végpont |
|---|---|
| Fejlesztők | https://api.siposm.hu/getDevelopers |
| Kompetenciák | https://api.siposm.hu/skill |
| Munkakörök | https://api.siposm.hu/job |

#### 5.1. Fejlesztők megjelenítése

- Töltse le a fejlesztők adatait az API-ról.
- Jelenítse meg a fejlesztőket tetszőleges Bootstrap-elrendezésben.
- A megjelenítéshez használhat például `card` vagy `table` komponenst.
- A fejlesztők legfontosabb adatai legyenek láthatók.

#### 5.2. Kompetenciák kategorizálása

Töltse le az elérhető kompetenciákat az API-ról, majd sorolja azokat három kategóriába.

Minden kategória külön Bootstrap `card` komponensben jelenjen meg.

- A kategória neve szerepeljen a `card-title` elemben.
- A kategóriához tartozó kompetenciákat listaként jelenítse meg.
- A három kategóriához különböző háttérszínű Bootstrap-kártyákat használjon.

**1. kategória – Software Development**

<text color="success">Zöld kártya (`text-bg-success`)</text>

Programozási nyelvek, frontend és backend technológiák, adatbázisok, API-k, adatelemzés és AI.

```text
Java, JavaScript, TypeScript, Python, Ruby, HTML, CSS,
SCSS, Sass, Angular, React, Vue.js, Redux, RxJS,
Node.js, Express, Django, Flask, Rails, Spring,
Spring Boot, Hibernate, RESTful APIs, GraphQL,
WebAssembly, SQL, MySQL, PostgreSQL, MongoDB,
CouchDB, Redis, Machine Learning, Pandas,
Scikit-Learn, TensorFlow, Apache Spark
```

**2. kategória – DevOps, Infrastructure & Quality Assurance**

Sárga kártya (`text-bg-warning`)

Üzemeltetés, automatizálás, tesztelés, biztonság és monitorozás.

```text
Docker, Kubernetes, CI/CD, Automated Testing,
Manual Testing, E2E Testing, Selenium, Zephyr,
Network Security, Penetration Testing, SIEM,
Ansible, Chef, Puppet, Terraform, Vagrant,
Bash, Webpack, Nginx, Apache Kafka, RabbitMQ,
Elasticsearch, Logstash, Kibana, Grafana,
Prometheus, Zabbix
```

**3. kategória – Design, UX & Project Management**

Kék kártya (`text-bg-primary`)

Felhasználói élmény, vizuális tervezés, prototípuskészítés és projektmenedzsment.

```text
Figma, Sketch, Interaction Design, Visual Design,
Prototyping, Wireframing, User Research,
User Testing, Agile Methodologies, Scrum, JIRA,
Product Management, Roadmap Planning,
Stakeholder Management
```

A kategorizálást **JavaScript segítségével, a letöltött kompetenciák alapján** valósítsa meg. A megadott felsorolásokat használja a besorolás meghatározásához.

#### 5.3. Munkakörök megjelenítése

- Töltse le a munkaköröket az API-ról.
- Jelenítse meg azokat tetszőleges Bootstrap-komponensekkel.
- A megjelenítéshez használhat például `list-group`, `badge` vagy `card` elemeket.

### 📌 6. Kódminőség és hibakezelés

A feladatok megoldása során ügyeljen az alábbi szempontokra:

- Használjon beszédes függvény- és változóneveket.
- Alkalmazza megfelelően a `fetch()`, `then()`, `async`, `await` és `Promise.all()` lehetőségeit.
- Az API-hívások során ellenőrizze a HTTP-válaszok sikerességét (`response.ok`).
- Az esetleges hibákat kezelje `.catch()` vagy `try/catch` segítségével.
- Ahol szükséges, használjon `map`, `filter`, `reduce`, `find` és egyéb tömbmetódusokat.
- Kerülje a felesleges kódismétléseket.
- Az elkészített függvényeket dokumentálja JSDoc-kommentekkel.

### 📌 7. Ellenőrzés és tesztelés

A feladatok elkészítése után:

- Ellenőrizze az API-hívások működését a böngésző fejlesztői eszközeinek Network paneljén.
- Vizsgálja meg a letöltött és feldolgozott adatok helyességét.
- Próbálja ki a felhasználói interakciókat és az eseménykezelőket.
- Ellenőrizze, hogy a dinamikusan létrehozott HTML-elemek megfelelően jelennek-e meg.
- Próbálja ki az alkalmazást különböző képernyőméreteken.
- Ellenőrizze az esetleges hibák kezelését.

### 🎯 Elvárt eredmény

A feladat végére rendelkezzen egy **aszinkron API-hívásokat és dinamikus HTML-megjelenítést alkalmazó JavaScript-gyakorlóprojekttel**, amelyben:

- Képes külső API-k adatainak lekérdezésére és feldolgozására.
- Megfelelően alkalmazza a `.then()` és `async/await` szintaxisokat.
- Paraméterezett API-hívásokat hajt végre.
- Több párhuzamos aszinkron műveletet kezel `Promise.all()` segítségével.
- API-adatok alapján dinamikusan hoz létre HTML-elemeket.
- Bootstrap-komponensekkel jeleníti meg a letöltött adatokat.
- Képes egyszerű adatmódosító API-hívások megvalósítására.
- Többoldalas, API-alapú webalkalmazást készít.

A hangsúly az **aszinkron JavaScript-programozás gyakorlati alkalmazásán, a Fetch API működésének megértésén, a Promise-ok kezelésén és az API-adatok dinamikus megjelenítésén** van.