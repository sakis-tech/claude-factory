# Software Factory

Regeln für jede Änderung in diesem Repo:

1. Jede Änderung bekommt eine Zeile in `CHANGELOG.md`, oben: Datum und ein Satz, ohne Issue-Nummern.
2. Die README nur bei sichtbaren Änderungen anpassen (neue Funktion, neue Einstellung, anderer Ablauf, andere Installation). Details gehören in die Themen-Dateien unter `docs/`.
3. Neutral schreiben, wie ein normaler Mensch es versteht: keine Projektnamen, Projekt-Issue-Nummern, Server-Adressen oder Bildsprache. Bei einer Regel steht nur der allgemeine Grund, keine Vorfallgeschichte. Das gilt auch für Commit-Nachrichten: keine Nummern mit `#`, keine Links zu Chats.
4. Ein Fund aus einem Projekt (z. B. aus der Retro) wird zuerst dort ausgewertet, im privaten Projekt-Issue. Hierher kommt nur, was jedem Projekt nützt, neutral formuliert. Was nur für ein Projekt gilt, bleibt in dessen Repo oder in der Server-Einstellung (`/etc/software-factory/`).

Der Neutralitäts-Test in `runner/main.test.ts` muss grün sein: `node --test runner/main.test.ts`. Seine Muster stehen in `.githooks/muster.txt`, die Namen des eigenen Projekts auf dem Server in `/etc/software-factory/eigene-namen.txt` (je Zeile ein Muster); der pre-push hook in `.githooks/` prüft damit vor jedem Push die Commit-Nachrichten. Hält er an: Nachricht neu schreiben, nie `--no-verify`.
