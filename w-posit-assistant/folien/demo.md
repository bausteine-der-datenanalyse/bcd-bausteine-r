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
- Im Probelauf prüfen: Wie lange braucht KI:connect für eine Antwort?

## Was du über die Daten wissen musst

- Dieselben Daten wie in der Einführung, dort mit `rdwd` geladen (zusätzlich mit den aktuellen Werten von 2026). Hier nur die historischen Werte, 1935 bis 2025.
- Semikolon als Trennzeichen, Zahlen mit Leerzeichen davor, auch in der Kopfzeile vor manchen Namen (` TMK`), am Ende eine Spalte `eor` (*end of record*).
- `MESS_DATUM` ist eine Zahl wie `19350101`, mit `ymd()` wird daraus ein Datum.
- `TMK` ist das Tagesmittel der Lufttemperatur in °C, `TXK` das Maximum, `TNK` das Minimum. Die anderen Spalten beschreibt `daten/Metadaten_Parameter_klima_tag_01303.txt`.
- `-999` steht für einen fehlenden Wert. In `TMK`, `TXK` und `TNK` kommt das nicht vor, in anderen Spalten schon, etwa beim Wind (`FX`, `FM`, je rund 8800 Tage) oder bei der Schneehöhe (`SHK_TAG`).
- Es fehlen die Jahre 1937 und 1945 bis 1947 ganz. Alle anderen Jahre sind vollständig, also 87 Jahre.

## Die Schritte

### 1. Datei ansehen, nur lesen

Im Chat *Schau dir die ersten Zeilen von `daten/produkt_klima_tag_19350101_20251231_01303.txt` an. Was steht drin? Nur erklären, nichts ändern.*

- Erwartet: Beschreibung der Spalten, vielleicht der Hinweis auf `-999`.
- Zeigen: Nur die ersten Zeilen, die ganze Datei (31778 Zeilen) wäre viel zu viel für den Kontext und kostet Tokens. „Nichts ändern“ ist nur eine Bitte an das Modell, Code ausführen will Posit Assistant ohnehin nur nach Rückfrage.

### 2. Einlesen, Rückfrage und Freigabe

*Lies die Datei ein und zeig mir die Struktur.*

- Bei der Rückfrage den Code vorlesen und erklären, dann „einmal“ freigeben. Die drei Möglichkeiten zeigen: einmal, für die Sitzung, für das Projekt.
- Ändert er `auswertung.qmd`, die Änderung im Editor zeigen (behalten oder rückgängig machen).
- Fallstrick: `read_delim(…, delim = ";")` allein entfernt die Leerzeichen nicht (anders als `read_csv`). Dann sind 18 von 19 Spalten `character`, und die Temperatur heißt ` TMK` mit Leerzeichen, `klima$TMK` gibt es nicht. Merkt er das nicht, fragen: *Warum ist die Temperatur vom Typ character?* Gute Gelegenheit zu zeigen, dass man die Ausgabe von `glimpse` lesen muss.
- Ideal: `read_delim(…, delim = ";", trim_ws = TRUE, na = "-999")`. Dann sind alle Spalten außer `eor` Zahlen, 31778 Zeilen und 19 Spalten.
- Für Schritt 3 merken, wie er den Dataframe genannt hat (unten `klima`).

### 3. Fehlermeldung erklären lassen

Selbst in `auswertung.qmd` schreiben und ausführen, so wie es Studierende auch versuchen würden, die das Datum auf der x-Achse haben möchten:

```r
ggplot(klima, aes(datum, TMK)) + geom_line()
```

Ergebnis: `object 'datum' not found`. Dann im Chat *Erkläre mir die Fehlermeldung, aber behebe sie nicht.*

- Erwartet: `klima` hat keine Spalte `datum`. Das Datum steckt in `MESS_DATUM` als Zahl wie `19350101`, mit `mutate(datum = ymd(MESS_DATUM))` wird daraus eins.
- Zeigen: Posit Assistant sieht die Ausgabe in der Konsole und die Spalten von `klima` in der Session. Er erklärt, ändert aber nichts, denn den Fehler sollen die Studierenden selbst verstehen und beheben.
- Leitet zu Schritt 4 über: Für das Jahresmittel braucht man das Jahr aus dem Datum.
- Alternative, ein typischer Fehler im Kurs: `klima |> ggplot(aes(MESS_DATUM, TMK)) |> geom_line()`, also `|>` statt `+`. Die Meldung endet mit „Did you use `%>%` or `|>` instead of `+`?“, erklärt sich also fast selbst.

### 4. Jahresmitteltemperatur zeichnen

*Zeichne die Jahresmitteltemperatur als Zeitreihe.*

- Erwartet: Jahr aus `MESS_DATUM`, `summarise(mean(TMK), .by = jahr)`, `geom_line`.
- Die Studierenden fragen: *Fällt Ihnen etwas auf?* `geom_line` verbindet über die fehlenden Jahre 1937 und 1945 bis 1947 hinweg, die Lücken sieht man nicht. Nachfragen: *Fehlen Jahre?* Abhilfe zum Beispiel mit `geom_point` oder `complete(jahr = 1935:2025)`.
- Zum Prüfen: Die kältesten Jahre sind 1956, 1962 und 1940 (je 8.2 °C), das wärmste ist 2022 (12.0 °C), danach 2018 und 2023 (je 11.9 °C), 2020 und 2024 (je 11.8 °C).
- Falls jemand fragt: Der heißeste Tag war der 25.07.2019 mit 40.0 °C (`TXK`), der kälteste der 27.01.1942 mit −24.0 °C (`TNK`).
- Botschaft: Ein plausibler Plot heißt nicht, dass er richtig ist. Dazu muss man die Daten kennen.

### 5. Trend mit Plan

*Ich möchte den linearen Trend der Jahresmitteltemperatur seit 1950. Mach erst einen Plan und zeig ihn mir.*

- Erwartet: Plan als Antwort im Chat, etwa Jahre ab 1950 auswählen, `lm`, Steigung angeben, Trendgerade zeichnen. Führt er gleich Code aus, ist das ein Beispiel dafür, dass „erst planen“ nur eine Bitte ist.
- Den Plan gemeinsam lesen und ergänzen, etwa: *Gib die Steigung in °C pro Jahrzehnt an und zeichne die Trendgerade in den Plot.* Dann *Setz den Plan um.*
- Zum Prüfen: 76 Jahre (1950 bis 2025), alle vollständig. Steigung 0.028 °C pro Jahr, also 0.28 °C pro Jahrzehnt, R² = 0.45. Mittel 1961 bis 1990: 9.6 °C, 1991 bis 2020: 10.6 °C.
- Nimmt er alle Jahre ab 1935 (Steigung 0.23 °C pro Jahrzehnt), hat er den Auftrag nicht befolgt.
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
