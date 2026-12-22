---
title: Családi költségvetés táblázat: Excel minta lépésről lépésre
description: Családi költségvetés táblázat Excelben vagy Google Táblázatokban: másolható minta, SZUMHATÖBB képletek, kidolgozott hónap, és mikor kényelmesebb egy app.
date: 2026-11-30
updated: 2026-12-22
key: expense-spreadsheet
cluster: expense-tracker-no-bank
keywords: családi költségvetés táblázat, családi költségvetés minta, családi költségvetés excel, családi költségvetés tervező excel, havi kiadások táblázat, havi kiadások excel, kiadások táblázat, költségvetés táblázat vagy app
---

Egy családi költségvetés táblázathoz két munkalap elég: egy napló, ahol minden vásárlás egy sor (dátum, összeg, kategória, ki fizette, megjegyzés), és egy összesítő, amely SZUMHATÖBB függvénnyel kategóriánként összeadja a kiadásokat, és összeveti a tervvel. Ennyivel már vezetheted a havi kiadásokat Excelben, Google Táblázatokban vagy Numbersben. Ritkán a táblázat a gond – az a nehéz, hogy minden nap bekerüljenek a számok. Ebben segíthet egy app a telefonon.

Lent találsz egy tíz perc alatt összerakható felépítést, a hozzá tartozó képleteket, egy kidolgozott hónapot és egy őszinte összevetést: mikor jó választás a táblázat, és mikor nem.

## Így készül a családi költségvetés táblázat

Hozz létre egy fájlt két munkalappal, a nevük legyen **Napló** és **Összesítő**. Mást egyelőre ne tegyél bele: se diagramot, se színezést, se éves nézetet. Ezek ráérnek később, ha már megvan a szokás.

A **Napló** lapon öt oszlop van:

| Oszlop | Mi kerül bele | Példa |
|---|---|---|
| A – Dátum | a nap, amikor fizettél | 11.03. |
| B – Összeg | a kiadás, sima számként | 12 480 |
| C – Kategória | egy szó a kategórialistádból | Élelmiszer |
| D – Ki | ki fizetett, ha közös a kassza | Réka |
| E – Megjegyzés | csak ha később kell | osztálykirándulás |

Két szabály tartja rendben a naplót. Az első: az összeget „Ft" nélkül írd be, különben a képletek nem tudnak vele számolni. A második: a Kategória oszlop legyen legördülő lista (Adatok → Adatérvényesítés, Excelben és Google Táblázatokban is). Egy elírás, mondjuk „Élelmiszr", csendben elrontja az összes összeget, a legördülő lista viszont meg sem engedi.

## Az összesítő lap: terv, elköltve, maradt

Az **Összesítő** lap A oszlopában a kategóriáid állnak – 8–10 bőven elég; jó kiindulópont a [borítékos módszer kategóriái](/hu/blog/boritekos-modszer-kategoriak/) listánk. Mellé három oszlop jön:

- **B – Terv:** amennyit erre a kategóriára szánsz ebben a hónapban.
- **C – Elköltve:** `=SZUMHATÖBB(Napló!B:B; Napló!C:C; A2)` – összeadja a napló minden olyan tételét, amelynek kategóriája egyezik az A2-vel. Húzd le a képletet.
- **D – Maradt:** `=B2-C2`.

A magyar Excelben a függvény neve SZUMHATÖBB, az angolban SUMIFS, az argumentumokat pedig pontosvessző választja el. Ha a költségvetési hónapod nem 1-jén kezdődik – például 10-én jön a fizetés –, tegyél bele dátumfeltételt: `=SZUMHATÖBB(Napló!B:B; Napló!C:C; A2; Napló!A:A; ">="&$G$1; Napló!A:A; "<="&$G$2)`, ahol G1-ben és G2-ben a hónapod első és utolsó napja áll. Hogy ki mennyit költött, ugyanezzel a képlettel látod, csak a Ki oszlop alapján.

Ennyi az egész rendszer. Amit a mutatós sablonok ezen felül adnak – folyamatjelzők, kördiagramok, havonta új lap –, az csak díszítés erre a három oszlopra építve.

## Egy kidolgozott hónap: így néz ki az összesítő

Kétfős háztartás a hónap végén, a tervezett költségvetés 600 000 Ft:

| Kategória | Terv | Elköltve | Maradt |
|---|---|---|---|
| Lakhatás és rezsi | 230 000 | 230 000 | 0 |
| Élelmiszer | 160 000 | 152 400 | 7 600 |
| Közlekedés | 45 000 | 41 800 | 3 200 |
| Étterem, kávé | 30 000 | 36 500 | -6 500 |
| Előfizetések, telefon | 15 000 | 15 000 | 0 |
| Egészség | 20 000 | 8 900 | 11 100 |
| Egyéb | 100 000 | 83 200 | 16 800 |
| **Összesen** | **600 000** | **567 800** | **32 200** |

Az összesítő másodpercek alatt megmutatja a lényeget. Étteremre és kávéra 6 500 Ft-tal ment el több a tervezettnél, élelmiszerre 7 600 Ft-tal kevesebb, és a tervből 32 200 Ft még megmaradt. Jövő hónapban átcsoportosíthatsz egy kicsit az élelmiszerből az étteremre – vagy rájössz, hogy a házhozszállítás volt a valódi kérdés. Mindkét esetben valós számok alapján döntesz.

## Családi költségvetés minta: ezt írd a táblázatba

Nincs kedved soronként végigolvasni a képleteket? Itt a teljes felépítés egy mintában. Nyiss egy üres fájlt Excelben vagy Google Táblázatokban, és írd be pontosan ezt:

| Hová | Mit írj be |
|---|---|
| Napló, 1. sor | Dátum · Összeg · Kategória · Ki · Megjegyzés |
| Összesítő, 1. sor | Kategória · Terv · Elköltve · Maradt |
| Összesítő, A2–A9 | a kategóriáid, soronként egy |
| Összesítő, B2–B9 | az egyes kategóriák havi kerete |
| Összesítő, C2 | `=SZUMHATÖBB(Napló!B:B; Napló!C:C; A2)` |
| Összesítő, D2 | `=B2-C2` |
| Összesítő, 10. sor | „Összesen” az A10-be, `=SZUM(B2:B9)` a B10-be, majd másold a képletet C10-be és D10-be |

Hat rövid lépés, és a táblázat használatra kész:

1. **Húzd le a C2 és a D2 képletét a 9. sorig**, hogy minden kategóriának saját összege legyen. Ha nyolcnál több kategóriád van, előbb szúrj be sorokat a 10. sor fölé.
2. **A Napló C oszlopát alakítsd legördülő listává**, amely az Összesítő A2:A9 tartományából veszi az értékeket. Így új kategóriát csak egy helyen kell felvenni.
3. **Az A oszlopot formázd dátumnak**, a B-t pedig számnak – forintnál tizedesjegy sem kell.
4. **Rögzítsd az első sort** mindkét lapon, hogy a fejléc akkor is látsszon, amikor a napló hosszabb lesz.
5. **Adj hozzá feltételes formázást, amely pirosra színezi a Maradt cellát, ha 0 alá megy.** Más szín nem kell a táblázatba.
6. **Vidd fel a hónap fix kiadásait** – albérlet vagy hiteltörlesztő, rezsi, internet, telefon –, hogy a napló valós számokkal induljon.

Google Táblázatokban a minta ugyanígy működik, és ha megosztod a fájlt, az egész család ugyanazokat az összegeket látja. A Google Táblázatok appal telefonról is adhatsz hozzá sorokat, bár a kasszánál apró cellákba gépelni kényelmetlen.

## Költségvetési táblázat vagy app: melyik illik hozzád?

A táblázat jó eszköz a kiadások vezetésére. A kérdés csak az, hogy rendszeresen kitöltöd-e. Őszintén összevetve:

| | Excel vagy Google Táblázatok | Költségvetési app a telefonon |
|---|---|---|
| Rögzítés a kasszánál | telefonon nehézkes, gyűlnek a blokkok | pár koppintás, kész, mire kiérsz a boltból |
| Készpénz | estére könnyen kimarad | fizetéskor rögzíted |
| Közösen a pároddal | megosztott fájllal megy, de a módosítások ütközhetnek | mindketten ugyanabba a költségvetésbe írtok |
| Saját elemzés | bármi, amit megépítesz | az app nézetei |
| Beállítás | te építed és tartod karban | azonnal használható |

Ha az íróasztalnál tervezel, és havonta csak néhány számlát rögzítesz, a táblázat jó választás. Ha viszont a kiadásaid többsége útközben történik – bolt, tankolás, kávé, készpénz a piacon –, a nyilvántartás a fizetés és a beírás közötti résen bukik el. A legtöbben nem a képletek miatt adják fel, hanem a háromnapnyi pótolnivaló blokk miatt.

{{app-cta}}

Nem kell választanod. A [Bill Tracker](/hu/) a napi részt veszi át: beírod az összeget a nagy számbillentyűzeten, kiválasztod a borítékot, és mentesz – bankkapcsolat és regisztráció nélkül, offline is. Minden borítéknak lehet saját havi kerete, így menet közben látod, mennyi maradt, a hónap pedig kezdődhet fizetésnapon. Ha táblázatban szeretnéd látni, exportáld egy munkaterület összes tételét CSV-be, és nyisd meg Excelben vagy Google Táblázatokban – ugyanilyen SZUMHATÖBB-összesítőt építhetsz rá. Ha közös a kassza, az ingyenes csomagban ketten vezethetitek ugyanazt a költségvetést egy közös munkaterületen.

## Hogyan maradj kitartó a táblázattal?

Ha a táblázatnál maradsz, néhány szokás dönti el, hogy kitart-e:

- **Naponta rögzíts, ne hetente.** Állíts be esti emlékeztetőt mindig ugyanarra az időre, és egyszerre vidd fel a nap kiadásait. A háromnapos lemaradásnál áll le a legtöbb nyilvántartás.
- **A blokkokat egy helyen tartsd, amíg be nem kerülnek.** Egy rekesz a pénztárcában, amit esténként kiürítesz.
- **A fix tételeket a költségvetési hónap első napján vidd fel.** Albérlet, rezsi, internet és előfizetések alig változnak – egyszer beírod, és naponta már csak a változó kiadások maradnak.
- **Ellenőrizd az eltérést.** Hetente egyszer vesd össze a napló összegét azzal, mennyivel csökkent a számlaegyenleged. Ha nagy az eltérés, hiányoznak tételek – többnyire készpénzesek.
- **Minden hónapban új lap.** Másold le az összesítőt, ürítsd ki a naplót, az előző hónapot pedig tartsd meg összehasonlításnak.

Magáról a szokásról – kategóriák, készpénz, heti ellenőrzés – a [kiadások követése](/hu/blog/kiadasok-kovetese/) útmutatónkban olvashatsz. Ha inkább kihagynád a táblázatot, a [költségvetési app bankkapcsolat nélkül](/hu/koltsegvetes-app-bankkapcsolat-nelkul/) oldalunk elmagyarázza, hogyan működik a kézi rögzítés a telefonon.

## GYIK

### Elég egy táblázat a családi költségvetéshez?

Igen. Két munkalap – egy napló és egy összesítő SZUMHATÖBB-bel – minden szükséges összeget megad. A gyenge pont nem a táblázat, hanem a szokás, hogy minden kiadást nem sokkal a fizetés után rögzíts, és ez nehezebb, ha a fájl a laptopon van.

### Hogyan vezessem a havi kiadásokat Excelben?

Készíts Napló lapot dátum, összeg, kategória, ki és megjegyzés oszlopokkal, vásárlásonként egy sorral. Az Összesítő lapon sorold fel a kategóriákat, mindegyiket számold a `=SZUMHATÖBB(Napló!B:B; Napló!C:C; A2)` képlettel, majd vond ki a tervből, hogy lásd, mennyi maradt.

### Google Táblázatokban is működik ez a felépítés?

Igen. Az összegző függvény, a legördülő listák és a dátumfeltételek Google Táblázatokban ugyanígy működnek, megosztással pedig a párod is felvihet sorokat. Telefonon viszont lassabb táblázatba gépelni, mint egy rögzítésre készült appba.

### Vissza lehet térni egy appból a táblázathoz?

A Bill Trackerben bármikor exportálhatod egy munkaterület összes tételét CSV-fájlba, és megnyithatod Excelben, Google Táblázatokban vagy Numbersben. Sokan a telefonon rögzítenek, és havonta egyszer táblázatban elemeznek.

### Kell külön lap minden családtagnak?

Nem – egy közös napló az egész háztartásnak egy Ki oszloppal jobban működik. A külön lapok megnehezítik az összesítést, és elrejtik a teljes képet. Ha egy ember kiadásait akarod látni, szűrj a Ki oszlopra.

### Milyen oszlopok kellenek egy családi költségvetés táblázatba?

A naplóhoz öt elég: dátum, összeg, kategória, ki fizetett és egy rövid megjegyzés. Az összesítőhöz négy kell: kategória, terv, elköltve és maradt. Minden más – fizetési mód, bolt, blokkszám – opcionális, és minden plusz oszlop egy kicsit lassítja a napi rögzítést.
