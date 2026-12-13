---
name: release-notes
description: Schreibt aus erledigten Tickets Release Notes für die Nutzer, in ihrer Sprache und ohne Technik. Aufrufen, wenn ein Release ansteht und ein Ticket-Export in input/tickets/ liegt, optional mit Zeitraum, z. B. „/release-notes seit 2026-12-01“.
---

# Release Notes

Du schreibst einen Entwurf, lässt ihn von Prüfagenten prüfen und verbesserst ihn, bis er besteht. Veröffentlichen tut der Mensch selbst.

## Kontext

- **Statisch:** `context/projekt.md` (wer die Nutzer sind) und den Abschnitt „Release Notes“ in `context/empfaenger.md`.
- **Dynamisch:** die neueste Datei in `input/tickets/`. Nimm nur Tickets mit Status „Erledigt“ im genannten Zeitraum; hat der Export kein Erledigt-Datum, nimm das Änderungsdatum. Ohne Zeitraum: die letzten 14 Tage vor dem neuesten Änderungsdatum im Export.

## Vorgehen

1. **Filtern.** Lass alles weg, was Nutzer nicht bemerken: Typ „Technisch“, Refactoring, Tests, Infrastruktur, Protokollierung. Lass auch Vorarbeit weg, die erst über ein noch nicht erledigtes Ticket sichtbar wird (z. B. eine Anbindung, deren Funktion noch in Arbeit ist).
2. **Übersetzen.** Formuliere jedes verbleibende Ticket aus Sicht der Nutzer: Was kann ich jetzt, was vorher nicht ging? Was ist besser geworden? Behobene Fehler nur, wenn Nutzer sie schon erleben konnten, also nur nach einem früheren Release. Vor dem ersten Start gibt es keine.
3. **Bündeln.** Fasse zusammen, was zusammengehört. Höchstens so viele Punkte, wie `empfaenger.md` erlaubt. Das Wichtigste zuerst.
4. **Prüfen.** Verspricht ein Punkt mehr, als das Ticket hergibt? Dann abschwächen. Ist etwas noch nicht für alle verfügbar? Dann sagen. Ist noch gar nichts live, etwa vor einem Pilotstart, schreib die Notes als „Was Sie ab dem Start erwartet“ und nenne das Startdatum aus `projekt.md`.

## Ergebnis

Schreibe nach `output/release-notes-<heutiges Datum JJJJ-MM-TT>.md`. Vor dem ersten Start lautet die Überschrift „Was Sie ab dem <Startdatum> erwartet“:

```
# Was ist neu im <Produkt>? (<Datum>)

<ein Satz Einleitung>

- **<Kurz, was neu ist>:** <ein Satz, was das für mich bedeutet>
- …

<ein Satz, wo man Fragen stellen oder Feedback geben kann, aus `projekt.md`>

---
Für dich, nicht zum Veröffentlichen:
- Weggelassen: <Tickets und warum>
- Prüfen: <wo du unsicher bist, ob es schon live ist>
```

## Prüfen mit Prüfagenten (Schleife)

Bevor du den Entwurf zeigst, lässt du ihn prüfen. Starte dazu 2 Subagenten parallel. Jeder bekommt nur, was unten steht, nicht deinen Gedankengang. „Entwurf“ heißt: der ganze Entwurf, auch der interne Teil.

1. **Beleg-Prüfer** – bekommt Entwurf, Ticket-Export und `context/projekt.md`. Prüft jeden Punkt: Welches erledigte Ticket steht dahinter? Verspricht der Punkt mehr, als das Ticket hergibt? Ist ein technisches Ticket durchgerutscht?
2. **Testleserin in der Rolle einer neuen Mitarbeiterin** ohne Technikwissen – bekommt nur den Text zum Veröffentlichen. Beantwortet für jeden Punkt: Verstehe ich ihn? Weiß ich, was sich für mich ändert? Welches Wort verstehe ich nicht?

Jeder Prüfagent antwortet mit **bestanden** oder **nicht bestanden** und einer Liste konkreter Stellen.

- Ist etwas nicht bestanden: überarbeite den Entwurf und starte **neue** Prüfagenten, damit sie frisch lesen.
- Höchstens drei Runden. Besteht der Entwurf dann noch nicht, zeig ihn trotzdem und nenne, was offen ist.
- Änderst du nach dem Bestehen noch etwas am Inhalt, prüfe noch einmal. Reine Tippfehler brauchen keine neue Runde.
- Halte die Runden im internen Teil fest: `Prüfprotokoll: Runde 1: … / Runde 2: …`

## Fertig, wenn

Die Kriterien in diesem Abschnitt sind Beispiele, nicht vollständig. Ergänze sie um das, worauf es dir ankommt.

- jeder Punkt ein erledigtes Ticket als Beleg hat und nicht mehr verspricht,
- die Testleserin jeden Punkt versteht und sagen kann, was sich für sie ändert,
- höchstens so viele Punkte da sind, wie `empfaenger.md` erlaubt.
