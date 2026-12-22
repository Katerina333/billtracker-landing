---
title: Haushaltsbuch Excel: Vorlage zum Nachbauen in 6 Schritten
description: Haushaltsbuch in Excel oder Google Tabellen: eine Vorlage zum Abtippen, Formeln mit SUMMEWENNS, ein Beispielmonat und wann eine App am Handy einfacher ist.
date: 2026-11-30
updated: 2026-12-22
key: expense-spreadsheet
cluster: expense-tracker-no-bank
keywords: Haushaltsbuch Excel, Haushaltsbuch Excel Vorlage, Haushaltsbuch Vorlage, Haushaltsbuch anlegen, Ausgaben tracken Excel, Budgetplanung Excel, Haushaltsbuch Google Tabellen, Haushaltsbuch App oder Excel
---

Ein Haushaltsbuch in Excel braucht nur zwei Tabellenblätter: eine Liste, in der jeder Einkauf eine Zeile bekommt (Datum, Betrag, Kategorie, wer bezahlt hat, Notiz), und eine Übersicht, die mit SUMMEWENNS jede Kategorie zusammenzählt und mit deinem Budget vergleicht. Das reicht, um deine Ausgaben in Excel, Google Tabellen oder Numbers zu tracken. Die Tabelle ist selten das Problem – schwierig ist, die Zahlen jeden Tag hineinzubekommen. Genau da kann eine App auf dem Handy helfen.

Unten findest du einen Aufbau, den du in zehn Minuten anlegst, die Formeln dazu, einen Beispielmonat und einen ehrlichen Vergleich: Wann ist Excel das richtige Werkzeug, wann nicht?

## Haushaltsbuch in Excel anlegen: zwei Blätter genügen

Leg eine neue Datei mit zwei Blättern an und nenn sie **Buchungen** und **Übersicht**. Alles andere lässt du erst einmal weg: keine Diagramme, keine Farben, keine Jahresansicht. Das kommt, wenn die Gewohnheit sitzt.

Das Blatt **Buchungen** bekommt fünf Spalten:

| Spalte | Was hineinkommt | Beispiel |
|---|---|---|
| A – Datum | der Tag, an dem du bezahlt hast | 03.11. |
| B – Betrag | die Ausgabe als reine Zahl | 42,80 |
| C – Kategorie | ein Wort aus deiner Kategorienliste | Lebensmittel |
| D – Wer | wer bezahlt hat, wenn ihr euch Kosten teilt | Jonas |
| E – Notiz | nur, wenn du sie später brauchst | Klassenfahrt |

Zwei Regeln halten die Liste sauber. Erstens: Den Betrag ohne Euro-Zeichen eintippen, damit die Formeln rechnen können. Zweitens: Die Spalte Kategorie als Dropdown-Liste anlegen (in Excel unter Daten → Datenüberprüfung, in Google Tabellen unter Daten → Datenvalidierung). Ein Tippfehler wie „Lebensmitel" verfälscht still jede Summe – mit einem Dropdown kann er gar nicht erst passieren.

## Die Übersicht: Budget, ausgegeben, übrig

Im Blatt **Übersicht** stehen deine Kategorien in Spalte A – 8 bis 10 reichen völlig; unsere Liste der [Umschlagmethode-Kategorien](/de/blog/umschlagmethode-kategorien/) ist ein guter Start. Dazu kommen drei Spalten:

- **B – Budget:** der Betrag, den du für diese Kategorie im Monat einplanst.
- **C – Ausgegeben:** `=SUMMEWENNS(Buchungen!B:B; Buchungen!C:C; A2)` – zählt alle Beträge zusammen, deren Kategorie zu A2 passt. Formel nach unten ziehen.
- **D – Übrig:** `=B2-C2`.

Im deutschen Excel heißt die Funktion SUMMEWENNS und die Argumente werden mit Semikolon getrennt; in einer englischen Version heißt sie SUMIFS. Fängt dein Monat nicht am 1. an – etwa weil das Gehalt am 27. kommt –, ergänzt du eine Datumsbedingung: `=SUMMEWENNS(Buchungen!B:B; Buchungen!C:C; A2; Buchungen!A:A; ">="&$G$1; Buchungen!A:A; "<="&$G$2)`, mit dem ersten und letzten Tag deines Budgetmonats in G1 und G2. Wer wie viel ausgegeben hat, siehst du mit derselben Formel über die Spalte Wer statt über die Kategorie.

Das ist das ganze System. Was Haushaltsbuch-Vorlagen sonst noch bieten – Fortschrittsbalken, Tortendiagramme, ein Blatt pro Monat –, ist nur Deko obendrauf.

## Ein Beispielmonat: So sieht die Übersicht aus

Ein Zwei-Personen-Haushalt am Monatsende, geplantes Budget 2.600 €:

| Kategorie | Budget | Ausgegeben | Übrig |
|---|---|---|---|
| Miete und Nebenkosten | 1.250 | 1.250 | 0 |
| Lebensmittel | 620 | 583 | 37 |
| Mobilität | 230 | 214 | 16 |
| Essen gehen | 160 | 192 | -32 |
| Abos und Handy | 65 | 65 | 0 |
| Gesundheit | 50 | 18 | 32 |
| Sonstiges | 225 | 171 | 54 |
| **Summe** | **2.600** | **2.493** | **107** |

Die Übersicht beantwortet die wichtigen Fragen in Sekunden: Essen gehen lag 32 € drüber, Lebensmittel 37 € drunter, und 107 € vom Plan sind noch übrig. Nächsten Monat schiebst du vielleicht 20 € von Lebensmitteln zum Essen gehen – oder du merkst, dass der Lieferdienst das eigentliche Thema war. In beiden Fällen entscheidest du anhand echter Zahlen.

## Haushaltsbuch-Excel-Vorlage zum Abtippen

Keine Lust, die Formeln Zeile für Zeile nachzulesen? Hier ist der komplette Aufbau als Vorlage. Öffne eine leere Datei in Excel oder Google Tabellen und tipp genau das ein:

| Wo | Was du eintippst |
|---|---|
| Buchungen, Zeile 1 | Datum · Betrag · Kategorie · Wer · Notiz |
| Übersicht, Zeile 1 | Kategorie · Budget · Ausgegeben · Übrig |
| Übersicht, A2 bis A9 | deine Kategorien, eine pro Zeile |
| Übersicht, B2 bis B9 | den Monatsbetrag je Kategorie |
| Übersicht, C2 | `=SUMMEWENNS(Buchungen!B:B; Buchungen!C:C; A2)` |
| Übersicht, D2 | `=B2-C2` |
| Übersicht, Zeile 10 | „Summe“ in A10, `=SUMME(B2:B9)` in B10, Formel nach C10 und D10 kopieren |

Mit sechs kurzen Schritten wird daraus ein Haushaltsbuch, das du sofort nutzen kannst:

1. **C2 und D2 bis Zeile 9 nach unten ziehen**, damit jede Kategorie ihre eigene Summe bekommt. Hast du mehr als acht Kategorien, fügst du vorher Zeilen über Zeile 10 ein.
2. **Spalte C in Buchungen zur Dropdown-Liste machen**, die ihre Werte aus Übersicht A2:A9 holt. Neue Kategorien trägst du dann nur an einer Stelle ein.
3. **Spalte A als Datum formatieren**, Spalte B als Zahl mit zwei Nachkommastellen.
4. **Zeile 1 fixieren** (Ansicht → Fenster fixieren), damit die Überschriften sichtbar bleiben, wenn die Liste wächst.
5. **Eine bedingte Formatierung anlegen, die Übrig rot färbt, sobald der Wert unter 0 fällt.** Mehr Farbe braucht das Haushaltsbuch nicht.
6. **Die Fixkosten des Monats eintragen** – Miete, Nebenkosten-Abschlag, Strom, Internet, Handy –, damit die Liste mit echten Zahlen startet.

In Google Tabellen funktioniert die Vorlage genauso, und wenn ihr die Datei teilt, seht ihr alle dieselben Summen. Über die Google-Tabellen-App kannst du auch am Handy Zeilen ergänzen – an der Kasse sind die kleinen Zellen allerdings mühsam.

## Haushaltsbuch-App oder Excel: Was passt zu dir?

Excel ist ein gutes Haushaltsbuch. Die Frage ist nur, ob du es regelmäßig fütterst. Ein ehrlicher Vergleich:

| | Excel oder Google Tabellen | Haushaltsbuch-App auf dem Handy |
|---|---|---|
| Eintragen an der Kasse | auf dem Handy mühsam, Belege stapeln sich | ein paar Taps, erledigt, bevor du aus dem Laden bist |
| Bargeld | wird bis zum Abend leicht vergessen | gleich beim Bezahlen erfasst |
| Mit dem Partner teilen | per geteilter Datei möglich, Änderungen können sich überschneiden | beide tragen ins selbe Budget ein |
| Eigene Auswertungen | alles, was du bauen kannst | die Ansichten, die die App bietet |
| Einrichtung | du baust und pflegst sie selbst | sofort startklar |

Planst du am Schreibtisch und trägst nur ein paar Rechnungen ein, ist Excel eine gute Wahl. Passiert der Großteil deiner Ausgaben unterwegs – Supermarkt, Tanken, Bäcker, Bargeld auf dem Wochenmarkt –, dann scheitert das Haushaltsbuch an der Lücke zwischen Bezahlen und Eintippen. Die meisten geben nicht wegen der Formeln auf, sondern weil drei Tage Kassenzettel nachzutragen sind.

{{app-cta}}

Du musst dich nicht für eins entscheiden. [Bill Tracker](/de/) übernimmt den täglichen Teil: Betrag auf dem großen Ziffernblock eintippen, Umschlag wählen, speichern – ohne Kontoanbindung, ohne Registrierung, und es funktioniert offline. Jeder Umschlag kann ein eigenes Monatsbudget haben, sodass du unterwegs siehst, was übrig ist, und der Monat kann am Zahltag beginnen. Willst du die Excel-Ansicht, exportierst du alle Buchungen eines Bereichs als CSV und öffnest sie in Excel oder Google Tabellen – darauf baust du dieselbe Art von Übersicht mit SUMMEWENNS. Teilt ihr euch Kosten, können im kostenlosen Plan zwei Personen in einem gemeinsamen Bereich ins selbe Budget eintragen.

## So bleibst du mit dem Excel-Haushaltsbuch dran

Bleibst du bei der Tabelle, machen ein paar Gewohnheiten den Unterschied:

- **Täglich eintragen, nicht wöchentlich.** Stell dir jeden Abend zur selben Zeit eine Erinnerung und trag die Ausgaben des Tages in einem Rutsch ein. Drei Tage Rückstand sind das Ende der meisten Haushaltsbücher.
- **Belege an einem Ort sammeln, bis sie eingetragen sind.** Ein Fach im Portemonnaie, das abends geleert wird.
- **Fixkosten am ersten Tag des Budgetmonats eintragen.** Miete, Nebenkosten-Abschlag, Internet und Abos ändern sich kaum – einmal eintragen, dann bleiben nur die variablen Ausgaben.
- **Die Lücke prüfen.** Vergleich einmal pro Woche die Summe deiner Buchungen damit, wie stark dein Kontostand gesunken ist. Eine große Lücke heißt: Es fehlen Einträge, meistens Bargeld.
- **Jeden Monat ein neues Blatt.** Übersicht kopieren, Buchungen leeren, den Vormonat zum Vergleich behalten.

Wie du die Gewohnheit selbst aufbaust – Kategorien, Bargeld, der Wochen-Check –, steht in unserem Ratgeber [Haushaltsbuch führen](/de/blog/haushaltsbuch-fuehren/). Möchtest du die Tabelle ganz weglassen, erklärt unsere Seite zur [Haushaltsbuch-App ohne Kontoanbindung](/de/haushaltsbuch-app-ohne-kontoanbindung/), wie das Eintragen von Hand auf dem Handy funktioniert.

## FAQ

### Reicht ein Haushaltsbuch in Excel aus?

Ja. Zwei Blätter – Buchungen und eine Übersicht mit SUMMEWENNS – liefern alle Summen, die du brauchst. Die Schwachstelle ist nicht die Tabelle, sondern die Gewohnheit, jede Ausgabe bald nach dem Bezahlen einzutragen. Das fällt schwerer, wenn die Datei auf dem Laptop liegt.

### Welche Formel brauche ich für ein Haushaltsbuch in Excel?

Vor allem SUMMEWENNS: `=SUMMEWENNS(Buchungen!B:B; Buchungen!C:C; A2)` addiert alle Beträge einer Kategorie. Das Budget minus diese Summe zeigt, was übrig ist. Für einen Monat, der nicht am 1. beginnt, ergänzt du zwei Datumsbedingungen.

### Funktioniert der Aufbau auch in Google Tabellen?

Ja. Summenfunktion, Dropdown-Listen und Datumsbedingungen funktionieren in Google Tabellen genauso, und über eine geteilte Tabelle kann auch dein Partner Zeilen ergänzen. Auf dem Handy ist das Eintippen in eine Tabelle allerdings langsamer als in eine App, die fürs Erfassen gebaut ist.

### Kann ich von einer Haushaltsbuch-App zurück zu Excel wechseln?

Mit Bill Tracker kannst du jederzeit alle Buchungen eines Bereichs als CSV exportieren und in Excel, Google Tabellen oder Numbers öffnen. Viele erfassen unterwegs auf dem Handy und werten einmal im Monat in der Tabelle aus.

### Braucht ein Familien-Haushaltsbuch ein Blatt pro Person?

Nein – eine gemeinsame Liste für den ganzen Haushalt mit einer Spalte Wer funktioniert besser. Getrennte Blätter machen die Summen umständlich und verstecken das Gesamtbild. Wenn du die Ausgaben einer Person sehen willst, filterst du nach der Spalte Wer.

### Welche Spalten braucht ein Haushaltsbuch in Excel?

Für die Buchungen reichen fünf: Datum, Betrag, Kategorie, wer bezahlt hat und eine kurze Notiz. Die Übersicht braucht vier: Kategorie, Budget, Ausgegeben und Übrig. Alles Weitere – Zahlungsart, Geschäft, Belegnummer – ist optional, und jede zusätzliche Spalte macht das tägliche Eintragen etwas langsamer.
