# Für Entwickler der Factory

Aufbau der Factory, was mit Absicht fehlt, und wie man an ihr arbeitet.

## Bestandteile

- **Runner** (`runner/`): Dienst auf dem Server. Holt Issues, startet je Lauf einen Docker-Container, setzt Labels und Board-Status. Schreibt selbst keinen Code.
- **Job-Image** (`image/`): Claude Code, GitHub CLI, git, Node und Chromium.
- **Handbuch** (`workflows/pocock/`, `stacks/`): die Anweisungstexte für die Agenten.
- **Lokaler Skill** (`local-skills/init`) und **Startpaket** (`template/`) für neue Projekte.
- **Extras** (`extras/`): Statusseite und Wächter, optional.

## Bewusst weggelassen

Diese Bausteine gab es oder waren geplant; sie fehlen mit Absicht. Bitte nicht ohne neuen Grund wieder einbauen.

- **Verbesserungs-Lauf** (ein eigener Lauf, der das Handbuch selbst ändert): Die Retro nach jedem Merge ändert höchstens eine Sache und misst sie; ein zweiter Weg würde sich mit ihr überschneiden.
- **Speicher-Messung vor Tests** (auf freien Speicher warten): Was gerade startet, wächst erst danach; feste Plätze im Test-Schloss und eine feste Speichergrenze je Container sind berechenbar.
- **Prüffrei-Nachtrag** (Dateien, deren Änderung keinen Prüflauf braucht): In vielen Bauten lief kein voller Prüflauf nur wegen Doku; der Nutzen trägt die zusätzliche Regel nicht.
- **Ausdünnen auf Vorrat** (Browser-Tests vorsorglich streichen): spart wenige Sekunden je Lauf; ausgedünnt wird erst, wenn das Zeitbudget reißt, gezielt bei den langsamsten Tests.
- **Alte Labels umstellen** (Status-Labels aus der ersten Version): Kein Issue trägt sie noch, und das Status-Modell ist seitdem gleich.
- **Rückweg für ein altes `gh`** (ohne Feld `parent`): Das Image und `setup.sh` bringen eine passende Version mit; mit einem zu alten `gh` soll die Factory scheitern statt Sub-Issues still zu übersehen.
- **Prüfung auf geänderte Spec-Dateien** im Repo: Die Spec ist das Issue; den Issue-Text ändert die Factory nie.
- **Wächter-Chat je Ereignis** (ein neuer Chat bei jeder Rückfrage, jedem Fehler und nach dem Merge): Ein Chat je Feature begleitet es von der Spec bis zur Retro in einem Fenster; zwei Wege nebeneinander hätten doppelte Regeln gebraucht.
- **Altes Board-Feld „Factory“ löschen:** Das Feld stammt aus der ersten Version; wer es noch hat, entfernt es einmal von Hand, statt dass der Runner bei jedem Start danach sucht.
- **`factory-stats`**: Was es zeigte, zeigt `factory-measure` im Abschnitt „Läufe“; zwei Mess-Befehle zeigten fast dasselbe.

## Entwickeln

Tests für den Runner: `node --test runner/main.test.ts` (Node 22.6+, ohne GitHub und Docker). Dazu gehört ein Neutralitäts-Test, der das Repo frei von Projekt-Eigenem hält. Dieselben Muster (`.githooks/muster.txt`) prüft der pre-push hook in den Commit-Nachrichten; `setup.sh` und `factory-rollout` schalten ihn ein. Namen des eigenen Projekts (Projektname, Domain) gehören nicht in diese öffentliche Datei, sondern auf den Server nach `/etc/software-factory/eigene-namen.txt`: je Zeile ein Muster (Regex, Groß/klein egal), `#` für Kommentare. Test und hook lesen sie, wenn es sie gibt. Regeln für Änderungen: [CLAUDE.md](../CLAUDE.md).

Neue Version auf den Server holen: `factory-rollout` (nur, wenn kein Bau läuft). Rückweg: Commit zurücknehmen, dann `factory-rollout`.

