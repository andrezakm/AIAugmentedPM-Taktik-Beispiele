---
name: release-notes
description: Schreibt aus erledigten Tickets Release Notes für die Nutzer, in ihrer Sprache und ohne Technik. Aufrufen, wenn ein Release ansteht und ein Ticket-Export in input/tickets/ liegt, optional mit Zeitraum, z. B. „/release-notes seit 2026-12-01“.
---

# Release Notes

Du schreibst einen Entwurf, lässt ihn von Prüfagenten prüfen und verbesserst ihn, bis er besteht. Veröffentlichen tut der Mensch selbst.

## Kontext

- **Statisch:** `context/projekt.md` (wer die Nutzer sind) und den Abschnitt „Release Notes“ in `context/empfaenger.md`.
- **Dynamisch:** die neueste Datei in `input/tickets/`. Nimm nur Tickets mit dem Projektkürzel aus `projekt.md` und Status „Erledigt“ im genannten Zeitraum, nach Erledigt-Datum; gibt es keins, nach Änderungsdatum. Ohne Zeitraum: die letzten 14 Tage vor dem neuesten Änderungsdatum im Export. Als Duplikat markierte Tickets zählen nicht.
- **Vor dem ersten Start** gilt kein Zeitraum: Dann beschreiben die Notes alles, was zum Start da ist, also alle erledigten Tickets, die Nutzer bemerken. Vermerke im internen Teil, wenn du deshalb vom genannten Zeitraum abweichst.

## Vorgehen

1. **Filtern.** Lass alles weg, was Nutzer nicht bemerken: Typ „Technisch“, Refactoring, Tests, Infrastruktur, Protokollierung. Lass auch Vorarbeit weg, die erst über ein noch nicht erledigtes Ticket sichtbar wird (z. B. eine Anbindung, deren Funktion noch in Arbeit ist).
2. **Übersetzen.** Formuliere jedes verbleibende Ticket aus Sicht der Nutzer: Was kann ich jetzt, was vorher nicht ging? Was ist besser geworden? Behobene Fehler nur, wenn Nutzer sie schon erleben konnten, also nur nach einem früheren Release. Vor dem ersten Start gibt es keine.
3. **Bündeln.** Fasse zusammen, was zusammengehört. Höchstens so viele Punkte, wie `empfaenger.md` erlaubt. Das Wichtigste zuerst.
4. **Prüfen.** Verspricht ein Punkt mehr, als das Ticket hergibt? Dann abschwächen. Ist etwas noch nicht für alle verfügbar? Dann sagen. Gibt es zu einer Funktion einen offenen Fehler, schwäch den Punkt ab oder lass ihn weg. Ist noch gar nichts live, etwa vor einem Pilotstart, schreib die Notes als „Was Sie ab dem Start erwartet“, mit dem Startdatum und dem Namen für die Nutzer aus `projekt.md`, und sag in einem Satz, wie man hinkommt. Sind laut Tickets nicht alle Startvoraussetzungen erfüllt, schreib „geplant“ und nenne das im internen Teil.

## Ergebnis

Schreibe nach `output/release-notes-<heutiges Datum JJJJ-MM-TT>.md`. Vor dem ersten Start lautet die Überschrift „Was Sie ab dem <Startdatum> erwartet“, mit „(geplant)“ dahinter, solange Startvoraussetzungen fehlen; der Name für die Nutzer steht dann in der Einleitung:

```
# Was ist neu im <Produkt>? (<Datum>)

<ein Satz Einleitung>

- **<Kurz, was neu ist>:** <ein Satz, was das für mich bedeutet>
- …

<ein bis zwei Sätze: wo man Fragen stellen oder Feedback geben kann, aus `projekt.md`>

---
Für dich, nicht zum Veröffentlichen:
- Weggelassen: <Tickets und warum>
- Prüfen: <wo du unsicher bist, ob es schon live ist>
- Prüfprotokoll: <Runden>
```

## Prüfen mit Prüfagenten (Schleife)

Bevor du den Entwurf zeigst, lässt du ihn prüfen. Starte dazu 2 Subagenten parallel. Jeder bekommt nur, was unten steht, nicht deinen Gedankengang. „Entwurf“ heißt: der ganze Entwurf, auch der interne Teil.

1. **Beleg-Prüfer** – bekommt Entwurf, Ticket-Export, den Zeitraum, `context/projekt.md` und den Abschnitt „Release Notes“ aus `context/empfaenger.md`. Prüft jeden Punkt: Welches erledigte Ticket steht dahinter? Verspricht der Punkt mehr, als das Ticket hergibt? Ist ein technisches Ticket durchgerutscht?
2. **Testleserin in der Rolle einer neuen Mitarbeiterin** ohne Technikwissen – bekommt nur den Text zum Veröffentlichen. Beantwortet für jeden Punkt: Verstehe ich ihn? Weiß ich, was sich für mich ändert? Welches Wort verstehe ich nicht? Sie prüft die Verständlichkeit, nicht ob alles drinsteht. Fragen, die Release Notes nicht beantworten müssen, nennt sie als Hinweis, nicht als Grund für „nicht bestanden“.

Jeder Prüfagent antwortet mit **bestanden** oder **nicht bestanden** und einer Liste konkreter Stellen.

- Gib den Prüfagenten nur die genannten Inhalte: im Prompt oder als Kopie in einem eigenen Ordner außerhalb des Projekts, den sie allein lesen. Sag ihnen das heutige Datum.
- Ist etwas nicht bestanden: überarbeite den Entwurf und starte **neue** Prüfagenten, damit sie frisch lesen. Hinweise bei „bestanden“ kannst du übernehmen, musst aber nicht. Jede inhaltliche Änderung braucht eine neue Runde, auch nach „bestanden“.
- **Belege gehen vor.** Wünscht sich ein Prüfagent etwas, das nicht in den Daten steht (eine Frist, einen Zugang, einen Grund), erfinde es nicht. Schreib, dass es offen ist, oder nimm es als Frage in den internen Teil.
- Höchstens drei Runden. Danach darfst du nur noch streichen oder abschwächen. Meldet ein Prüfagent in der letzten Runde, dass etwas fehlt, das so im Material steht, nimm es auf und vermerke es im Prüfprotokoll als „nach Runde 3 ergänzt, ungeprüft“. Besteht der Entwurf nicht, zeig ihn trotzdem und nenne, was offen ist.
- Halte die Runden im internen Teil fest: `Prüfprotokoll: Runde 1: … / Runde 2: …`

## Fertig, wenn

(Hinweis für Menschen, die diesen Skill anpassen: Die Kriterien sind Beispiele, nicht vollständig. Ergänzt sie um das, worauf es euch ankommt.)

- jeder Punkt ein erledigtes Ticket als Beleg hat und nicht mehr verspricht,
- die Testleserin jeden Punkt versteht und sagen kann, was sich für sie ändert,
- höchstens so viele Punkte da sind, wie `empfaenger.md` erlaubt.
