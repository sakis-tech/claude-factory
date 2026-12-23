# Software Factory

Regeln für jede Änderung in diesem Repo:

1. Jede Änderung bekommt eine Zeile in `CHANGELOG.md`, oben: Datum und ein Satz, ohne Issue-Nummern.
2. Die README nur bei sichtbaren Änderungen anpassen (neue Funktion, neue Einstellung, anderer Ablauf, andere Installation). Details gehören in die Themen-Dateien unter `docs/`.
3. Neutral schreiben, wie ein normaler Mensch es versteht: keine Projektnamen, Projekt-Issue-Nummern, Server-Adressen oder Bildsprache. Bei einer Regel steht nur der allgemeine Grund, keine Vorfallgeschichte. Das gilt auch für Commit-Nachrichten: keine Nummern mit `#`, keine Links zu Chats.

Der Neutralitäts-Test in `runner/main.test.ts` muss grün sein: `node --test runner/main.test.ts`. Seine Muster stehen in `.githooks/muster.txt`; der pre-push hook in `.githooks/` prüft damit vor jedem Push die Commit-Nachrichten. Hält er an: Nachricht neu schreiben, nie `--no-verify`.
