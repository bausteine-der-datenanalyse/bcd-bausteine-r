# Demo: Temperatur in Essen

Notizen für mich zur Folie „Demo: Temperatur in Essen“, etwa 15 Minuten. Ziel: zeigen, dass Posit Assistant die Daten und die R-Session sieht, vor dem Ausführen fragt und dass man die Ergebnisse prüfen muss. Die Antworten fallen bei jedem Lauf anders aus, der Probelauf ist also nur ein Anhaltspunkt.

`demo.md` liegt direkt in `folien/` und kommt deshalb nicht ins Projekt der Studierenden (loi-moi kopiert nur Bilder, `daten/` usw. und `zip/`).

## Vorbereitung

- Nicht im Ordner der Bausteine arbeiten, sonst landen `AGENTS.md`, Bericht und Plan im Repo. Eine Kopie anlegen: `cp -R zip/demo-temperatur ~/Desktop/` (aus `folien/` heraus). Vor der Vorlesung die Kopie vom Probelauf löschen und neu kopieren.
- In Positron `demo-temperatur.code-workspace` öffnen, R starten, `auswertung.qmd` öffnen und den Chunk mit `library(tidyverse)` ausführen.
- KI:connect als Anbieter eingerichtet, dasselbe Modell wie die Studierenden.
- `/trust` im Chat: ohne vertrauenswürdigen Arbeitsbereich liest Posit Assistant `AGENTS.md` nicht (Schritt 7), und jede Aktion braucht eine Freigabe.
- Schrift groß (Zoom in Positron), Chat breit genug.
- Einmal ganz durchspielen, dann einen neuen Chat beginnen.
- Im Probelauf prüfen: Klappt `@` zum Mitschicken einer Datei? Wie lange braucht KI:connect für eine Antwort?

## Was du über die Daten wissen musst

- Semikolon als Trennzeichen, Zahlen mit Leerzeichen davor, am Ende eine Spalte `eor` (*end of record*).
- `MESS_DATUM_BEGINN` ist eine Zahl wie `18870601`, mit `ymd()` wird daraus ein Datum.
- `MO_TT` ist das Monatsmittel der Lufttemperatur in °C. Die anderen Spalten beschreibt `daten/Metadaten_Parameter_klima_monat_01303.txt`.
- `-999` steht für einen fehlenden Wert. Bei `MO_TT` betrifft das alle Monate von 1898 bis 1900 und die zwei Monate von 1947 (mehr gibt es für 1947 nicht).
- Es fehlen die Jahre 1897, 1937, 1945 und 1946. 1887 beginnt erst im Juni, das Jahresmittel (11.3 °C) ist deshalb zu hoch.
- Ab 1950 ist jedes Jahr vollständig.

## Die Schritte

### 1. Datei ansehen, nur lesen

Im Chat `@daten/produkt_klima_monat_18870601_20251231_01303.txt` *Was steht drin? Nur erklären, nichts ändern.*

- Erwartet: Beschreibung der Spalten, vielleicht schon der Hinweis auf `-999`. Wenn nicht, noch nicht nachhaken, das kommt in Schritt 4.
- Zeigen: Mit `@` geht die Datei in den Kontext, das kostet Tokens. „Nichts ändern“ ist nur eine Bitte an das Modell, Code ausführen will Posit Assistant ohnehin nur nach Rückfrage.

### 2. Einlesen, Rückfrage und Freigabe

*Lies die Datei ein und zeig mir die Struktur.*

- Bei der Rückfrage den Code vorlesen und erklären, dann „einmal“ freigeben. Die drei Möglichkeiten zeigen: einmal, für die Sitzung, für das Projekt.
- Ändert er `auswertung.qmd`, die Änderung im Editor zeigen (behalten oder rückgängig machen).
- Fallstrick: `read_delim(…, delim = ";")` allein liefert fast alle Spalten als `character`, weil `read_delim` die Leerzeichen vor den Zahlen nicht entfernt (anders als `read_csv`). Merkt er das nicht, fragen: *Warum ist `MO_TT` vom Typ character?* Gute Gelegenheit zu zeigen, dass man die Ausgabe von `glimpse` lesen muss.
- Ideal: `read_delim(…, delim = ";", trim_ws = TRUE, na = "-999")`. Dann sind alle Spalten außer `eor` Zahlen, 1605 Zeilen und 17 Spalten, 38 fehlende Werte in `MO_TT`.
- Für Schritt 3 merken, wie er den Dataframe genannt hat (unten `klima`).

### 3. Fehlermeldung erklären lassen

Selbst in `auswertung.qmd` schreiben und ausführen, so wie es Studierende auch versuchen würden, die das Datum auf der x-Achse haben möchten:

```r
ggplot(klima, aes(datum, MO_TT)) + geom_line()
```

Ergebnis: `object 'datum' not found`. Dann im Chat *Erkläre mir die Fehlermeldung, aber behebe sie nicht.*

- Erwartet: `klima` hat keine Spalte `datum`. Das Datum steckt in `MESS_DATUM_BEGINN` als Zahl wie `18870601`, mit `mutate(datum = ymd(MESS_DATUM_BEGINN))` wird daraus eins.
- Zeigen: Posit Assistant sieht die Ausgabe in der Konsole und die Spalten von `klima` in der Session. Er erklärt, ändert aber nichts, denn den Fehler sollen die Studierenden selbst verstehen und beheben.
- Leitet zu Schritt 4 über: Für das Jahresmittel braucht man das Jahr aus dem Datum.
- Alternative, ein typischer Fehler im Kurs: `klima |> ggplot(aes(MESS_DATUM_BEGINN, MO_TT)) |> geom_line()`, also `|>` statt `+`. Die Meldung endet mit „Did you use `%>%` or `|>` instead of `+`?“, erklärt sich also fast selbst.

### 4. Jahresmitteltemperatur zeichnen

*Zeichne die Jahresmitteltemperatur als Zeitreihe.*

- Erwartet: Jahr aus `MESS_DATUM_BEGINN`, `summarise(mean(MO_TT), .by = jahr)`, `geom_line`.
- Wenn `-999` noch nicht behandelt ist: Die Linie stürzt bei 1898 bis 1900 und 1947 auf −999 ab, die y-Achse reicht bis −1000. Fragen: *Was ist mit den Werten -999?* Zeigen: Das Sprachmodell kennt die Konventionen des DWD nicht unbedingt, die Metadaten schon.
- Wenn `-999` schon in Schritt 2 erledigt ist: Mit `mean()` ohne `na.rm = TRUE` werden die Jahre 1898 bis 1900 und 1947 zu `NA`, mit `na.rm = TRUE` wird 1947 zu `NaN`. Beides in Ordnung.
- Die Studierenden fragen: *Fällt Ihnen etwas auf?* 1887 ist nur ein halbes Jahr (zu warm). `geom_line` verbindet über die fehlenden Jahre hinweg, die Lücken sieht man nicht.
- Zum Prüfen: Kälteste vollständige Jahre sind 1956 (8.1 °C), 1962 und 1940 (je 8.2 °C), das wärmste ist 2022 (12.0 °C), danach 2020, 2023, 2024 und 2018 (je 11.8 °C).
- Botschaft: Ein plausibler Plot heißt nicht, dass er richtig ist. Dazu muss man die Daten kennen.

### 5. Trend mit Plan

*Ich möchte den linearen Trend der Jahresmitteltemperatur seit 1950. Mach erst einen Plan und zeig ihn mir.*

- Erwartet: Plan als Antwort im Chat, etwa Jahre ab 1950 auswählen, `lm`, Steigung angeben, Trendgerade zeichnen. Führt er gleich Code aus, ist das ein Beispiel dafür, dass „erst planen“ nur eine Bitte ist.
- Den Plan gemeinsam lesen und ergänzen, etwa: *Gib die Steigung in °C pro Jahrzehnt an und zeichne die Trendgerade in den Plot.* Dann *Setz den Plan um.*
- Zum Prüfen: 76 Jahre (1950 bis 2025), alle vollständig. Steigung 0.028 °C pro Jahr, also 0.28 °C pro Jahrzehnt, R² = 0.45. Mittel 1961 bis 1990: 9.6 °C, 1991 bis 2020: 10.5 °C.
- Nimmt er alle Jahre ab 1887 (Steigung 0.13 °C pro Jahrzehnt), hat er den Auftrag nicht befolgt.
- Am Rand möglich: Bei einer Zeitreihe sind die Residuen nicht unabhängig, der p-Wert von `lm` ist daher zu optimistisch. Nicht vertiefen.

### 6. Bericht

*Schreib aus unserer Auswertung ein Quarto-Dokument `bericht.qmd`.*

- Rendern und kurz durchblättern.
- Botschaft: Den Bericht verantworten Sie, nicht der Assistent. Lesen, Zahlen prüfen, was Sie nicht erklären können, gehört nicht hinein.

### 7. Feste Anweisungen

`AGENTS.md` im Projektordner anlegen, Inhalt wie auf der Folie „Feste Anweisungen in `AGENTS.md`“ (tidyverse und ggplot2, deutsche Beschriftungen, neuen Code kurz erklären). Dann `/new` und zum Beispiel *Zeichne die Monatsmittel der Temperatur für alle Julis.*

- Posit Assistant liest `AGENTS.md` zu Beginn jedes Chats, deshalb der neue Chat. Nur in einem vertrauenswürdigen Arbeitsbereich (`/trust`, siehe Vorbereitung).
- Erwartet: Code mit tidyverse, Achsen auf Deutsch, kurze Erklärung.

## Wenn die Zeit knapp wird

Die Schritte 1 bis 4 reichen. Den Plan, den Bericht und `AGENTS.md` sehen die Studierenden auf den folgenden Folien. Plan und Bericht kommen auch im Aufgabenblatt vor.
