---
title: Budsjett mal Excel: en privat budsjettmal du kan kopiere
description: Budsjett mal i Excel eller Google Regneark: en privat budsjettmal du kan kopiere, formler med SUMMER.HVIS.SETT, en gjennomregnet måned og når en app er enklere.
date: 2026-11-30
updated: 2026-12-22
key: expense-spreadsheet
cluster: expense-tracker-no-bank
keywords: budsjett mal excel, budsjettmal excel, budsjett mal excel privat, budsjett mal google regneark, budsjettmal, familiebudsjett excel, hvordan lage budsjett i excel, budsjett i regneark, budsjett app eller excel
---

En budsjettmal i Excel trenger bare to ark: en logg der hvert kjøp får én rad (dato, beløp, kategori, hvem som betalte, notat), og et sammendrag som summerer hver kategori med SUMMER.HVIS.SETT og sammenligner med budsjettet ditt. Mer skal ikke til for å føre utgiftene i Excel, Google Regneark eller Numbers. Det er sjelden regnearket som er problemet – det vanskelige er å få tallene inn hver dag. Der kan en app på mobilen hjelpe.

Under finner du et oppsett du lager på ti minutter, formlene du trenger, en gjennomregnet måned og en ærlig sammenligning av når regnearket passer, og når det ikke gjør det.

## Hvordan lage budsjett i Excel: to ark holder

Lag en ny fil med to ark og kall dem **Logg** og **Sammendrag**. Hold alt annet ute foreløpig: ingen diagrammer, ingen fargekoder, ingen årsoversikt. Det kan du legge til når vanen sitter.

Arket **Logg** får fem kolonner:

| Kolonne | Hva som står der | Eksempel |
|---|---|---|
| A – Dato | dagen du betalte | 03.11 |
| B – Beløp | utgiften som et rent tall | 486,50 |
| C – Kategori | ett ord fra kategorilisten din | Mat |
| D – Hvem | den som betalte, hvis dere deler utgifter | Ingrid |
| E – Notat | bare hvis du trenger det senere | klassetur |

To regler holder loggen ryddig. For det første: skriv beløpet uten «kr», ellers kan ikke formlene regne med det. For det andre: gjør kategorikolonnen til en nedtrekksliste (Data → Datavalidering i både Excel og Google Regneark). En skrivefeil som «Matt» ødelegger stille alle summene – med en nedtrekksliste kan den ikke skje.

## Sammendraget: budsjett, brukt og igjen

På arket **Sammendrag** står kategoriene dine i kolonne A – 8 til 10 er nok; listen vår over [konvoluttbudsjett-kategorier](/nb/blog/konvoluttbudsjett-kategorier/) er et godt sted å starte. Så kommer tre kolonner:

- **B – Budsjett:** beløpet du setter av til kategorien denne måneden.
- **C – Brukt:** `=SUMMER.HVIS.SETT(Logg!B:B; Logg!C:C; A2)` – legger sammen alle beløp i loggen der kategorien er lik A2. Kopier formelen nedover.
- **D – Igjen:** `=B2-C2`.

I norsk Excel heter funksjonen SUMMER.HVIS.SETT, i engelsk SUMIFS, og argumentene skilles med semikolon. Starter ikke budsjettmåneden den 1. – for eksempel fordi lønna kommer den 20. –, legger du til en datobetingelse: `=SUMMER.HVIS.SETT(Logg!B:B; Logg!C:C; A2; Logg!A:A; ">="&$G$1; Logg!A:A; "<="&$G$2)`, med første og siste dag i budsjettmåneden i G1 og G2. Vil du se hvem som brukte hva, bruker du samme formel med Hvem-kolonnen i stedet for kategorien.

Det er hele systemet. Det de flotte malene ellers har – fremdriftsstolper, kakediagrammer, ett ark per måned – er pynt oppå disse tre kolonnene.

## En gjennomregnet måned: slik ser sammendraget ut

En husstand på to ved slutten av måneden, med et planlagt budsjett på 42 000 kr:

| Kategori | Budsjett | Brukt | Igjen |
|---|---|---|---|
| Bolig og regninger | 19 000 | 19 000 | 0 |
| Mat og dagligvarer | 9 000 | 8 640 | 360 |
| Transport | 3 000 | 2 780 | 220 |
| Kafé og takeaway | 1 800 | 2 150 | -350 |
| Abonnementer og mobil | 1 200 | 1 200 | 0 |
| Helse | 1 000 | 420 | 580 |
| Annet | 7 000 | 5 910 | 1 090 |
| **Totalt** | **42 000** | **40 100** | **1 900** |

Sammendraget svarer på det viktigste på sekunder. Kafé og takeaway gikk 350 kr over, mat og dagligvarer 360 kr under, og 1 900 kr av planen er fortsatt ubrukt. Neste måned flytter du kanskje litt fra mat til kafé – eller innser at det var takeawayen som var problemet. Uansett tar du beslutningen basert på ekte tall.

## Budsjettmal til å kopiere – for privat budsjett eller hele familien

Vil du slippe å lese formlene linje for linje? Her er hele oppsettet som en mal. Åpne en tom fil i Excel eller Google Regneark og skriv inn nøyaktig dette:

| Hvor | Hva du skriver |
|---|---|
| Logg, rad 1 | Dato · Beløp · Kategori · Hvem · Notat |
| Sammendrag, rad 1 | Kategori · Budsjett · Brukt · Igjen |
| Sammendrag, A2 til A9 | kategoriene dine, én per rad |
| Sammendrag, B2 til B9 | månedsbeløpet for hver kategori |
| Sammendrag, C2 | `=SUMMER.HVIS.SETT(Logg!B:B; Logg!C:C; A2)` |
| Sammendrag, D2 | `=B2-C2` |
| Sammendrag, rad 10 | «Sum» i A10, `=SUMMER(B2:B9)` i B10, og kopier formelen til C10 og D10 |

Deretter gjør seks korte steg malen klar til bruk:

1. **Kopier C2 og D2 ned til rad 9**, så hver kategori får sin egen sum. Har du flere enn åtte kategorier, setter du inn rader over rad 10 først.
2. **Gjør kolonne C i Logg til en nedtrekksliste** som henter valgene fra Sammendrag A2:A9. Da legger du inn nye kategorier på ett sted.
3. **Formater kolonne A i Logg som dato** og kolonne B som tall med to desimaler.
4. **Frys rad 1** på begge arkene, så overskriftene blir stående når loggen vokser.
5. **Legg inn betinget formatering som farger Igjen rødt under 0.** Det er den eneste fargen malen trenger.
6. **Før månedens faste regninger** – husleie eller boliglån, strøm, internett, mobil – så starter loggen med ekte tall.

Et privat budsjett for én person trenger ikke Hvem-kolonnen; la den stå tom eller slett den. I Google Regneark fungerer malen på samme måte, og deler du arket, ser alle i husstanden de samme summene. Med Google Regneark-appen kan du også legge inn rader på mobilen, men det er tungvint å taste i små celler ved kassa.

## Budsjett-app eller Excel: hva passer for deg?

Et regneark er et godt verktøy for å føre utgifter. Spørsmålet er om du faktisk fører i det. En ærlig sammenligning:

| | Excel eller Google Regneark | Budsjett-app på mobilen |
|---|---|---|
| Føre ved kassa | tungvint på mobilen, kvitteringene hoper seg opp | noen trykk, ferdig før du er ute av butikken |
| Kontanter | lett å glemme til kvelden | ført når du betaler |
| Dele med partneren | mulig med delt fil, men endringer kan kollidere | begge fører i samme budsjett |
| Egne analyser | alt du klarer å bygge | visningene appen tilbyr |
| Oppsett | du bygger og vedlikeholder selv | klar til bruk |

Planlegger du ved skrivebordet og fører bare noen få regninger, er regnearket et godt valg. Skjer det meste av forbruket ute – butikken, bensinstasjonen, kaffen, kontanter på loppis –, er det gapet mellom å betale og å taste inn som får oversikten til å sprekke. De fleste gir ikke opp på grunn av formlene, men fordi tre dager med kvitteringer skal tas igjen.

{{app-cta}}

Du trenger ikke velge. [Bill Tracker](/nb/) tar den daglige delen: du taster beløpet på et stort talltastatur, velger konvolutt og lagrer – uten bankkobling, uten konto og uten nett. Hver konvolutt kan ha sitt eget månedsbudsjett, så du ser hva som er igjen underveis, og måneden kan starte på lønningsdagen. Når du vil se alt i regneark, eksporterer du alle transaksjonene i et område som CSV og åpner filen i Excel eller Google Regneark – der kan du bygge samme type sammendrag. Deler dere utgifter, kan to personer føre i samme budsjett i et felles område på gratisplanen.

## Slik holder du budsjettmalen i gang

Holder du deg til regnearket, er det noen vaner som avgjør:

- **Før daglig, ikke ukentlig.** Sett en påminnelse til samme tid hver kveld og legg inn dagens utgifter i én omgang. Etter tre dagers etterslep gir de fleste opp.
- **Hold kvitteringene på ett sted til de er ført.** En egen lomme i lommeboka som tømmes hver kveld.
- **Før faste regninger den første dagen i budsjettmåneden.** Husleie, strøm, internett og abonnementer endrer seg lite – før dem én gang, så gjenstår bare det variable forbruket.
- **Sjekk gapet.** Én gang i uka: sammenlign summen i loggen med hvor mye saldoen på kontoen har sunket. Et stort gap betyr manglende føringer – som regel kontanter.
- **Nytt ark hver måned.** Kopier sammendraget, tøm loggen og behold forrige måned til sammenligning.

Om selve vanen – kategorier, kontanter, ukessjekken – kan du lese i guiden vår om å få [oversikt over utgifter](/nb/blog/oversikt-over-utgifter/). Vil du heller droppe regnearket, forklarer siden om [budsjett-app uten bankkobling](/nb/budsjett-app-uten-bankkobling/) hvordan manuell føring på mobilen fungerer.

## Ofte stilte spørsmål

### Holder det med et regneark for å føre budsjett?

Ja. To ark – en logg og et sammendrag med SUMMER.HVIS.SETT – gir alle summene du trenger. Det svake punktet er ikke regnearket, men vanen med å føre hver utgift kort tid etter at du har betalt, og den er vanskeligere når filen ligger på PC-en.

### Hvordan lager jeg budsjett i Excel?

Lag et Logg-ark med dato, beløp, kategori, hvem og notat, én rad per kjøp. På Sammendrag-arket lister du kategoriene og summerer hver med `=SUMMER.HVIS.SETT(Logg!B:B; Logg!C:C; A2)`, og trekker summen fra budsjettet for å se hva som er igjen.

### Fungerer oppsettet i Google Regneark?

Ja. Summeringsfunksjonen, nedtrekkslister og datobetingelser fungerer på samme måte i Google Regneark, og ved å dele arket kan partneren også legge inn rader. På mobilen er det likevel tregere å taste inn i et regneark enn i en app som er laget for føring.

### Kan jeg gå fra en budsjett-app tilbake til Excel?

I Bill Tracker kan du når som helst eksportere alle transaksjonene i et område som en CSV-fil og åpne den i Excel, Google Regneark eller Numbers. Mange fører på mobilen og går gjennom tallene i regneark én gang i måneden.

### Bør et familiebudsjett i Excel ha ett ark per person?

Nei – én felles logg for hele husstanden med en Hvem-kolonne fungerer bedre. Egne ark gjør summene tungvinte og skjuler helheten. Vil du se én persons forbruk, filtrerer du på Hvem-kolonnen.

### Hvilke kolonner bør en budsjettmal i Excel ha?

Loggen klarer seg med fem: dato, beløp, kategori, hvem som betalte og et kort notat. Sammendraget trenger fire: kategori, budsjett, brukt og igjen. Alt annet – betalingsmåte, butikk, kvitteringsnummer – er valgfritt, og hver ekstra kolonne gjør den daglige føringen litt tregere.
