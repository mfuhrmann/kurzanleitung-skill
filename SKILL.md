---
name: kurzspielregel
description: Deutsche Kurzspielregel (KSR) zu einem Brettspiel erstellen, überarbeiten oder gegen das Regelheft prüfen. Druckfertig als HTML und PDF, als A5 oder A4 hoch. Auslöser: "KSR", "Kurzspielregel", "Kurzanleitung", "Spielhilfe zum Ausdrucken", eine KSR prüfen oder ein Regelheft zusammenfassen.
---

# Kurzspielregel (KSR) erstellen

Eine KSR fasst die Regeln eines Brettspiels so zusammen, dass man damit am Tisch spielen kann, auch ohne das Spiel zu kennen. Erklärtext auf Deutsch, schwarz-weiß, druckfreundlich.

Das Werkzeug liegt in diesem Skill unter `assets/`: `ksr.css` (Layout), `template.html` (Gerüst mit allen Bausteinen), `build.sh` (Überlauf-Prüfung und PDF über Headless Chromium). `build.sh` ohne Argumente zeigt die Hilfe.

## 1. Vorbereitung: Ausgabe, Material, Regelheft

Vor dem Schreiben klären, nicht raten:

- **Welche Ausgabe und Sprache hat das Material?** Begriffe der KSR richten sich danach (siehe Abschnitt 3). Liegt nur ein Regelheft in anderer Sprache vor, das sagen.
- **Wo liegt das Regelheft?** Den Nutzer fragen oder im Arbeitsordner und in `~/Downloads` suchen. PDF mit `pdftotext` lesen (ohne `-layout` ist mehrspaltiger Text meist besser lesbar), Bilder und Scans ansehen. **Achtung, Symbole gehen beim Textauslesen verloren:** Einzelne Zahlen ohne Bezug, Lücken im Satz, „Bildtext“-Fragmente oder Sätze, die ohne Symbol keinen Sinn ergeben, sind ein Zeichen dafür. Dann die Seite rendern (`pdftoppm -r 100 -png -f N -l N regelheft.pdf <scratchpad>/seite`) und als Bild lesen, vor allem bei Wertung, Kosten und Bedingungen.
- **Hat der Nutzer das Spiel vor sich?** Wenn nicht: alles, was nur am Material zu sehen ist (Symbole, Platzwerte auf dem Plan, Kartenseiten, Farben), als **nummerierte offene Fragen** sammeln und in der KSR als Annahme kennzeichnen. Die Liste der offenen Fragen gehört in den Bericht an den Nutzer, **nicht als eigener Abschnitt in die KSR**: Dort steht nur eine kurze Markierung an der betroffenen Stelle („(Annahme)“, „im Regelheft nicht geregelt“). Antworten (oft Fotos) später einarbeiten.
- **Umfang:** nur Grundspiel oder mit Erweiterungen und Varianten? Im Zweifel Grundspiel und den Rest nennen. „Grundspiel“ heißt: alles, was man in den ersten Partien am Tisch braucht. Bei Kampagnen-, Legacy- oder Szenario-Spielen gehören dazu auch Symbole, Token und Abläufe, die ab der ersten regulären Mission oder Partie vorkommen, selbst wenn das Regelheft sie in einen Anhang stellt. Weggelassen werden nur echte Erweiterungen, Varianten und Inhalte, die erst später freigeschaltet werden und eigens erklärt sind.
- **Druckformat:** A5 oder A4 hoch? Abfragen, mit kurzer Abwägung (siehe Abschnitt 2), es sei denn, der Nutzer hat sich schon festgelegt.
- **Ablage:** Nur lokal, oder in einem Git-Repo committen und ggf. auf GitHub pushen? Abfragen, wenn nicht aus dem Projekt ersichtlich.

Die Fragen zu Ausgabe, Regelheft, Umfang, Format und Ablage möglichst gebündelt in **einer** Rückfrage stellen, nicht nacheinander.

## 2. Arbeitsordner und Format

Struktur: ein Ordner je Spiel, daneben ein gemeinsamer Ordner `ksr/` mit dem Werkzeug:

```
<arbeitsordner>/
  ksr/ksr.css, ksr/build.sh, ksr/template.html
  <spiel>/<spiel>_ksr.html  (bindet ../ksr/ksr.css ein)
```

Gibt es `ksr/` im Arbeitsordner schon, das vorhandene Werkzeug benutzen. Es kann neuer sein als die Kopie im Skill; vor dem Überschreiben nachfragen. Sonst `assets/` nach `<arbeitsordner>/ksr/` kopieren. Dann `template.html` in den Spielordner kopieren und ausfüllen.

Jedes `.sheet` enthält genau 2 `.panel`, in Lesereihenfolge. Zwei Formate:

| Format | Wie | Drucken |
|---|---|---|
| **A5** (Standard) | `<body>`: A4 quer, 2 A5-Seiten je Blatt. Normalfall sind 2 Seiten = 1 Blatt einseitig; erst wenn das Spiel es braucht 4 Seiten, dann schießt `build.sh` als Heft aus. | 2 Seiten: einseitig, in der Mitte falten. 4 Seiten: beidseitig, Wenden an der **kurzen** Kante, falten |
| **A4 hoch** | `<body class="a4hoch">`: jedes `.sheet` = eine A4-Seite hoch, die Panels sind 2 Spalten. Kein Ausschießen. | beidseitig, Wenden an der **langen** Kante |

Abwägung: A4 hoch ist einfacher zu drucken und man blättert weniger (ganzer Zug auf einer Seite). A5 passt in die Schachtel und braucht weniger Platz am Tisch, Tabellen haben mehr Breite. Das Format fragt Abschnitt 1 ab. Beim Wechsel zwischen den Formaten muss sich am Inhalt nichts ändern; Kopfzeilen dann nach Inhalt benennen („Spielerzug“) statt „Seite x von 4“.

## 3. Schreiben

**Begriffe wie auf dem Material.** Karten-, Material- und Spielbegriffe so schreiben, wie sie auf dem Material der Ausgabe stehen, auch wenn diese englisch ist („Deity tile“, „Worship token“). Nur der Erklärtext ist deutsch. Mitspieler müssen den Begriff am Tisch wiederfinden. Dazu gehören auch Spielbegriffe, die auf Übersichtskarten oder Spielerhilfen stehen (Bereiche, Aktionen).

**Begriffe mit Aussehen einführen.** Beim ersten Auftreten sagen, wie das Teil aussieht: Form, Farbe, Symbol, Rückseite („Worship tokens (weiße Würfel)“). In Effekt-Tabellen links das Symbol in Worten. Spielt ein Plan eine Rolle, früh einen Kasten „Der Plan“ mit den Plan-Begriffen (Feld, Gebiet, Verbindungen, Sonderfelder) und ihrem Aussehen.

**Keine Fotos vom Material.** Strichskizzen sind erlaubt (Inline-SVG, schwarz-weiß, beschriftet). Für Beispiele mit Bild auf die Seite im Regelheft verweisen („Beispiel mit Bild: Regelheft S. 11“), statt sie nachzubauen.

**Länge ans Spiel anpassen:** Ein leichtes Karten- oder Familienspiel bekommt etwa 2 Seiten, ein mittleres 2–4, nur ein Expertenspiel mehr. Die KSR soll am Tisch schnell lesbar sein, nicht das Regelheft ersetzen. Lieber auf das Regelheft verweisen als alles abschreiben. **Vor dem Schreiben die Zielseitenzahl festlegen** (das Format gibt sie nicht vor) und im Abschlussbericht nennen; wird sie überschritten, dort begründen, was die Extraseiten rechtfertigt.

**Material-Tabelle nur, wo sie hilft:** nur Teile aufnehmen, die man verwechseln kann oder deren Name nicht verrät, wie sie aussehen. Selbsterklärende Teile („Startspieler-Marker“) nicht auflisten, sondern beim ersten Auftreten im Text kurz beschreiben. Regeln gehören nicht in die Material-Tabelle. Für jede Zeile fragen: Würde jemand das Teil ohne diese Zeile falsch benutzen oder am Tisch nicht finden? Wenn nein, streichen. Was ein Achtung-Kasten schon erklärt, nicht zusätzlich in die Tabelle. Oft reichen 3–5 Zeilen oder gar keine Tabelle.

**Kernmechanik als Überblick:** Wandern Teile im Kreis oder haben sie einen nicht offensichtlichen Lebenslauf (z. B. Marker, die ausgegeben werden und später zurückkommen, Arbeiter, Karten zwischen Stapel, Hand und Ablagen, Energie oder Geld), dafür **einen** kompakten Überblick geben: Kreislauf als Skizze (Inline-SVG oder Text-Diagramm mit Pfeilen) oder kurze Liste „woher – wohin – wann zurück“. Dazu, falls das Regelheft sie nennt oder sie direkt aus den Regeln folgt, die Folge fürs Spiel („nur 1 kommt je Runde zurück ⇒ verteilen“). Die Einzelregeln verweisen dann darauf, statt den Weg der Teile verstreut zu erklären. Ein solcher Überblick gehört nahe an den Anfang, vor den Zugablauf.

**Jede Regel genau einmal:** Eine Zugübersicht nur als kurzer Kasten, nicht zusätzlich als eigener Abschnitt mit demselben Inhalt. Startspieler, Sonderkarten usw. an einer Stelle erklären und sonst höchstens verweisen („siehe Seite 3“).

**Aufbau einer KSR:** Spielidee und Ziel (kurz) ➡ ggf. Material/Plan ➡ Aufbau als nummerierte Liste ➡ Ablauf einer Runde ➡ Zug in Schritten (die Schrittnamen wie auf der Spielerhilfe des Spiels) ➡ Sonderregeln, Effekte als Tabelle ➡ Wertung ➡ Spielende und Gleichstand.

**Genau bleiben:**
- **Kann oder muss?** „You may“ ⇒ „darfst“. Optionale Aktionen nicht als Pflicht formulieren.
- **Zeitpunkte:** sofort, am Zugende, bei Spielende. Zählt etwas schon im selben Zug?
- **Gleichstände, Limits, Vorrat** (begrenzt oder unbegrenzt), Sonderfälle wie „kann nicht ausgeführt werden“.
- **Verwechslungsgefahren aktiv suchen:** gleiche oder ähnliche Namen für verschiedene Dinge (z. B. ein Plättchen und eine Karte, die beide „Joker“ heißen, aber unterschiedlich zählen), Teile, die sich ähnlich sehen, Begriffe mit zwei Bedeutungen. Dafür einen eigenen Kasten „Achtung: …“ mit Gegenüberstellung und einem kurzen Zahlenbeispiel. Solche Stellen fallen sonst erst am Tisch auf.
- **Wörtlich übersetzen reicht nicht:** gemeint ist, was die Regel meint. Steht da „after playing another card“, ist meist „direkt nach deiner eigenen Karte“ gemeint, nicht „nach irgendeiner Karte eines Mitspielers“. Bei Unklarheit beide Lesarten nennen.
- **Jede Annahme kennzeichnen, auch kleine** (auch in Aufzählungen mit „zum Beispiel“: wer dort eine Karte unter „das zählt als Zug“ aufführt, behauptet es): Alles, was nicht im Regelheft steht, als Annahme markieren (z. B. „(Annahme)“ oder in den offenen Fragen), auch Nebensätze wie „zählt als Zug“, „wohin kommen die Karten danach“ oder „wer keine Teile mehr hat, scheidet aus“. Nichts Plausibles stillschweigend ergänzen.
- **Abbildungen im Regelheft sind Belege:** Beispielbilder, Materialfotos und darauf lesbarer Kartentext belegen eine Angabe genauso wie der Fließtext; dann mit „(Bild Regelheft S. x)“ kennzeichnen statt mit „(Annahme)“. Was aus Angaben des Regelhefts zwingend folgt (z. B. durch Nachrechnen), ist ebenfalls keine Annahme.
- **Namen exakt übernehmen:** Kartennamen so schreiben, wie Regelheft oder Karte sie schreiben („Cursed“ bleibt „Cursed“, nicht „Curse“). Weichen Regelheft und Karte voneinander ab, beide nennen. **Durchgehend denselben Namen** verwenden: keine deutschen Kurzformen oder Synonyme im Wechsel mit dem Materialbegriff, sonst hält man sie am Tisch für verschiedene Teile. Ein deutscher Zusatz nur bei der Einführung („Victory token (goldene Krone)“), danach immer der Materialbegriff.
- **Tipps aus dem Regelheft** übernehmen, wenn sie Fehler vermeiden (z. B. „erst Marker setzen, dann ersetzen“).
- Bausteine aus `template.html` verwenden: `ol` für Schritte, `ul.dia` für Regelpunkte, `.box.grey` für Zugübersicht, Tabellen mit `td.k`, `.note` für Hinweise, `.foot` mit Quelle („Kurzspielregel nach VERLAG „TITEL“. Inoffiziell, ohne Gewähr.“).

## 4. Prüfen gegen das Regelheft

Jede KSR vor der Abgabe Abschnitt für Abschnitt mit dem Regelheft vergleichen. Erfahrungsgemäß findet das 2–4 echte Punkte pro Spiel, meist fehlende Randregeln oder unpassende Begriffe, selten falsche Regeln. Checkliste:

- Vollständig: jeder Schritt von Aufbau, Zug, Wertung, Spielende vorhanden?
- Korrekt: Zahlen, Kosten, Reichweiten, Bedingungen (und/oder) stimmen?
- Kann/Muss, Zeitpunkte, Gleichstände, Limits (siehe oben)
- Begriffe wie auf dem Material, jeder mit Aussehen eingeführt? Namen exakt und durchgehend gleich?
- Verwechslungsgefahren mit eigenem Kasten und Beispiel entschärft?
- Jeder Satz durch das Regelheft gedeckt? Sonst als Annahme markiert? Gezielt nach Nebensätzen suchen, die nur plausibel sind.
- Bevor eine Angabe als Annahme markiert oder als unbelegt gestrichen wird: die Abbildungen der betreffenden Seiten ansehen. Bei einer Überarbeitung belegte Angaben nicht ohne Gegenbeleg entfernen.
- Widersprüche zwischen Regeltext und Kartenbildern im Regelheft gesucht und genannt?
- Gibt es einen Kreislauf von Teilen oder Ressourcen? Dann als ein Überblick zusammengefasst (Abschnitt 3)?
- Material-Tabelle: jede Zeile nötig (Abschnitt 3)?
- **Grenzfälle systematisch durchgehen:** Jede Regel, die etwas sucht, zählt oder nimmt („zieh bis zum nächsten …“, „geh X Felder, zähl nur …“, „nimm vom Stapel“, „lege auf ein freies Feld“), einmal mit der Frage prüfen: **Was, wenn es das nicht (mehr) gibt?** Also kein passendes Ziel mehr, Weg oder Plan zu Ende, Stapel oder Vorrat leer, weniger Felder als die Zahl verlangt. Gilt besonders für Teile, die das Spiel selbst bewegt (Gegner, Verfolger, Automatik). Regelt das Regelheft den Fall, gehört er in die KSR; sonst als offene Frage in den Bericht (in der KSR höchstens als „im Regelheft nicht geregelt“).
- Bewusst Weggelassenes nennen (Dinge ohne Einfluss aufs Spiel dürfen fehlen).
- **Zum Schluss kürzen:** Was steht doppelt? Was greift nicht ins Spiel ein? Was erklärt das Material selbst (Kartentext)? Passt die Länge zum Spiel und zur festgelegten Zielseitenzahl (siehe Abschnitt 3)?
- Keine eigenen Faustregeln als Regel ausgeben (z. B. „im Zweifel gilt X“), außer sie stehen im Regelheft oder sind als Vorschlag markiert.

Dem Nutzer das Ergebnis berichten: was geändert wurde, was bewusst fehlt, was nur angenommen ist.

## 5. Bauen und ansehen

```sh
<arbeitsordner>/ksr/build.sh <spiel>/<spiel>_ksr.html      # prüfen + PDF
<arbeitsordner>/ksr/build.sh -c <spiel>/<spiel>_ksr.html   # nur prüfen
```

- Die Prüfung meldet je Seite (bei A4 hoch: je Spalte) den freien Platz. Bei `ÜBERLAUF` wird Text abgeschnitten: kürzen, umverteilen oder Seiten ergänzen. Ein `.sheet` mehr = 2 Seiten mehr.
- **Schriftgröße und Seitenzahl:** Grundschrift (`--ksr-fs`) zwischen 8,5 und etwa 10 pt; unter 8,5 pt nur ausnahmsweise und im Abschlussbericht nennen. Passt der Inhalt nicht auf die Zielseitenzahl, in dieser Reihenfolge vorgehen: 1. kürzen (Abschnitt 4, „Zum Schluss kürzen“), 2. Schrift bis 8,5 pt verkleinern, 3. erst dann Seiten ergänzen. Beim A5-Format verdoppelt ein weiteres Blatt die Seitenzahl (2 ⇒ 4); das lohnt sich nur, wenn danach nicht viel Platz leer bleibt.
- **Seiten ausgewogen füllen:** Nach jedem Bauen die freien mm aller Seiten (bzw. Spalten) vergleichen. Ist eine Seite fast voll, während eine andere viel Platz hat (Faustwert: mehr als 25 mm Unterschied), Abschnitte umverteilen, bevor die Schrift angepasst wird. Ein Abschnitt darf dafür auf die nächste Seite rutschen, solange zusammengehörige Teile (Zugablauf, eine Tabelle) beisammen bleiben.
- Danach noch viel Platz frei ⇒ Schrift vergrößern über `<style>:root { --ksr-fs: …; --ksr-lh: …; --ksr-fs-head: …; --ksr-fs-h2: …; --ksr-fs-h3: …; }</style>` nach dem `<link>`. Mehrere Größen durchprobieren.
- **Achtung:** `build.sh -n` (Lesereihenfolge) schreibt in **dasselbe** PDF wie der normale Lauf. Danach immer noch einmal ohne `-n` bauen, sonst ist das Druck-PDF falsch.
- Ergebnis immer ansehen: `pdftoppm -r 60 -png datei.pdf <scratchpad>/vorschau` und die Bilder lesen.
- Voraussetzungen: Chromium oder Chrome (sonst `CHROME=` setzen), Schriften Liberation Sans/Mono, für die Vorschau poppler-utils.

## 6. Review mit frischem Blick (immer)

Die eigene Prüfung aus Abschnitt 4 übersieht regelmäßig Fehler, weil man beim Lesen ergänzt, was man gemeint hat. Deshalb nach dem Bauen und **vor** dem Abschlussbericht immer **einen** Review-Lauf ohne Vorwissen machen. Dieser Skill beauftragt das ausdrücklich, keine Rückfrage nötig:

- Einen neuen Subagenten starten (Agent-Werkzeug, `general-purpose`, kein `fork`, denn der kennt die eigenen Gedankengänge). Gibt es kein Agent-Werkzeug: selbst Satz für Satz gegen das Regelheft lesen und im Bericht sagen, dass der unabhängige Review fehlt.
- Auftrag: Pfade zu KSR und Regelheft (Text **und** PDF, Seiten mit Symbolen als Bild ansehen), Umfang und bewusst Weggelassenes nennen. Nur lesen, nichts ändern. Nur Fehler melden, die am Tisch zu falschem Spiel führen, je mit Stelle in der KSR, Seite im Regelheft, Beispiel und Vorschlag. Keine Stil- oder Geschmacksfragen.
- Schwerpunkte: Reihenfolge der Schritte (vor allem, wo Erweiterungen eingebaut sind), beim Kürzen mehrdeutig gewordene Sätze (worauf bezieht sich „je …“?), offen oder geheim, kann oder muss, Zeitpunkte, fehlende Teilschritte.
- Jeden Fund selbst am Regelheft nachprüfen, bestätigte beheben, neu bauen und ansehen. Nicht bestätigte Funde nicht übernehmen, aber im Bericht nennen.
- **Bei einem Lauf bleibt es.** Ein weiterer nur, wenn danach ganze Abschnitte neu geschrieben wurden oder der Nutzer es möchte.
- Funde und Korrekturen kurz im Abschlussbericht nennen.

## 7. Abschluss

- **Ablage wie in Abschnitt 1 vereinbart.** Kein Git gewünscht ⇒ HTML und PDF einfach im Ordner lassen und den Pfad nennen. Git gewünscht ⇒ committen nach den Regeln des Projekts; pushen nur, wenn der Nutzer das wollte oder jetzt bestätigt. Vor dem ersten Push fragen, falls noch offen.
- Regelheft-PDFs und Fotos vom Material nicht ins Repo, außer der Nutzer will das.
- Hat der Ordner eine Übersicht (README mit Tabelle der Spiele), die neue KSR dort eintragen.
- Bei unbekanntem Format oder neuem Drucker: Druckeinstellungen vom Nutzer bestätigen lassen und als Notiz festhalten.
