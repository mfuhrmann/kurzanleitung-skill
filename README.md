# Kurzspielregel-Skill

Ein Skill für [Claude Code](https://claude.com/claude-code), der aus einem Regelheft eine
**deutsche Kurzspielregel (KSR)** zu einem Brettspiel macht: schwarz-weiß, druckfertig als HTML und PDF,
als A5 zum Falten oder A4 hoch.

Fertige Beispiele: [mfuhrmann/kurzanleitungen](https://github.com/mfuhrmann/kurzanleitungen)

## Was der Skill macht

1. Ausgabe, Regelheft, Umfang und Format klären
2. Regelheft lesen, auch die Abbildungen
3. KSR schreiben, mit den Begriffen vom Material und Strichskizzen statt Fotos
4. Gegen das Regelheft prüfen, Annahmen kennzeichnen
5. PDF bauen, dabei auf abgeschnittenen Text prüfen
6. Unabhängiger Review durch einen frischen Subagenten, dann Funde beheben

## Installieren

```sh
git clone https://github.com/mfuhrmann/kurzanleitung-skill.git ~/.claude/skills/kurzspielregel
```

Danach in Claude Code zum Beispiel:

> Erstelle eine Kurzspielregel zu „Mein Spiel“, das Regelheft liegt in ~/Downloads/regeln.pdf

oder direkt `/kurzspielregel Mein Spiel`.

## Voraussetzungen

- Chromium oder Chrome (sonst `CHROME=` setzen)
- Schriften Liberation Sans und Liberation Mono
- poppler-utils (`pdftotext`, `pdftoppm`) zum Lesen der Regelhefte und für die Vorschau

## Inhalt

| Datei | Zweck |
|---|---|
| `SKILL.md` | Anleitung für Claude |
| `assets/ksr.css` | Layout und Bausteine |
| `assets/template.html` | Gerüst für eine neue KSR |
| `assets/build.sh` | Überlauf-Prüfung und PDF |
| `assets/README.md` | Werkzeug im Detail, auch ohne Claude nutzbar |

## Lizenz

[GPL-3.0](LICENSE)
