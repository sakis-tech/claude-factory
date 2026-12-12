# Software Factory

Du beschreibst im Gespräch mit Claude, was deine Software können soll. Die Factory baut es auf deinem eigenen Server, prüft es selbst und legt es dir zur Freigabe vor.

**Du entscheidest, was gebaut wird. Die Factory baut es. Übernommen wird nur, was du freigibst.**

## So arbeitest du damit

1. **Wunsch klären.** Auf deinem Rechner stellt dir Claude Code mit `/mattpocock-skills:grill-with-docs` Fragen zu deinem Wunsch, bis alles klar ist.
2. **Vorgabe schreiben.** Im selben Gespräch schreibt `/mattpocock-skills:to-spec` daraus eine Vorgabe (*Spec*). Sie landet als *Issue* in deinem GitHub-Projekt. Ein Issue ist ein Eintrag in der Aufgabenliste des Projekts. Die Markierung (*Label*) `factory` übergibt die Vorgabe an die Factory.
3. **Die Factory baut.** Auf deinem Server prüft ein Agent die Vorgabe und fragt im Issue nach, wenn etwas unklar ist. Ein zweiter Agent zerlegt sie in Teilaufgaben, baut sie und testet sie. Ein dritter Agent prüft das Ergebnis unabhängig, mit Tests, die der Entwickler nie gesehen hat.
4. **Du gibst frei.** Die Factory schickt dir einen Änderungsvorschlag (*Pull Request*) mit Belegen und einem Link zur Vorschau, in der du das Ergebnis ausprobieren kannst. Passt es, übernimmst du es (*mergen*). **Das macht immer nur du.**

Fehler gehen auch ohne Vorgabe: Lege ein Issue mit den Labels `bug` und `factory` an und schreibe, was falsch ist und was du erwartest. Die Factory sucht die Ursache, zeigt den Fehler mit einem Test und repariert ihn.

Wo ein Bau gerade steht, zeigen das GitHub-Board und auf Wunsch eine kleine Statusseite ([Funktionsweise](docs/funktionsweise.md)).

## Was du brauchst

- Einen Linux-Server mit Ubuntu 24.04 und Docker. Das kann auch ein Rechner bei dir zu Hause sein.
- Ein Claude-Abo (Pro, Max, Team oder Enterprise) **oder** einen Anthropic-API-Key
- Ein GitHub-Konto
- Auf deinem eigenen Rechner: Claude Code

## Einrichten

Auf dem Server:

```bash
git clone https://github.com/sakis-tech/claude-factory.git /opt/software-factory
cd /opt/software-factory
./setup.sh
```

`setup.sh` fragt alles Nötige ab und schlägt vor, wie viel Speicher die Factory bekommt. Danach meldest du dich bei Claude und GitHub an, startest die Factory und bindest dein Projekt an. Schritt für Schritt, auch für deinen eigenen Rechner: [docs/einrichtung.md](docs/einrichtung.md).

## Mehr lesen

| Thema | Datei |
|---|---|
| Einrichtung vom leeren Server bis zum ersten Pull Request | [docs/einrichtung.md](docs/einrichtung.md) |
| Alle Einstellungen (`config.json`, `.factory/setup.json`, `factory-lead.env`) | [docs/einstellungen.md](docs/einstellungen.md) |
| Funktionsweise: Board, Tests, Hänger, Pausen, Skills, Messen, Grenzen | [docs/funktionsweise.md](docs/funktionsweise.md) |
| Extras: Statusseite und Wächter | [docs/extras.md](docs/extras.md) |
| Ablauf nach Matt Pocock | [docs/pocock-workflow.md](docs/pocock-workflow.md) |
| Neuen Stand von Matt Pococks Skills übernehmen | [docs/skill-update.md](docs/skill-update.md) |
| Für Entwickler: Aufbau, was mit Absicht fehlt, Tests | [docs/entwickeln.md](docs/entwickeln.md) |
| Was sich geändert hat | [CHANGELOG.md](CHANGELOG.md) |

## Hinweis

Das ist ein privates Projekt, kein Angebot von Anthropic. Du kannst gerne Issues öffnen oder Änderungen vorschlagen, es gibt aber keine Zusage für Antworten oder Hilfe.

Lizenz: MIT, siehe [LICENSE](LICENSE).

## Danke

Die Factory ist aus der [Software Factory von AlexPEClub](https://github.com/AlexPEClub/software-factory) entstanden. Danke für die Grundlage!
