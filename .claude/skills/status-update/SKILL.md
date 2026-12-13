---
name: status-update
description: Schreibt aus einem Ticket-Export einen Status-Entwurf für eine Zielgruppe (Team, Kundin oder Geschäftsführung). Aufrufen mit der Zielgruppe, z. B. „/status-update Kundin“, wenn ein aktueller Export in input/tickets/ liegt.
---

# Status-Update

Du schreibst einen Entwurf, lässt ihn von Prüfagenten prüfen und verbesserst ihn, bis er besteht. Verschicken tut der Mensch selbst.

## Kontext

- **Statisch:** `context/projekt.md` (Ziel, Termin, Team) und `context/empfaenger.md` (wer was in welchem Ton will).
- **Dynamisch:** die neueste Datei in `input/tickets/`. Gibt es eine ältere, vergleiche damit. Liegen in `input/meetings/` Notizen der letzten zwei Wochen, lies sie mit: Dort steht oft, wer was zugesagt hat.
- **Zielgruppe:** kommt beim Aufruf. Fehlt sie, frag nach: Team, Kundin oder Geschäftsführung?

## Vorgehen

1. **Lage verstehen.** Lies Ziel, Termin und Startvoraussetzungen aus `projekt.md`. Nimm nur Tickets mit dem Projektkürzel aus `projekt.md`. Ordne jedes Ticket ein: erledigt (seit dem letzten Export, falls es einen gibt, sonst insgesamt), in Arbeit, blockiert, offen und überfällig (Status „Offen“ oder „In Arbeit“ und seit mehr als 7 Tagen vor dem Exportdatum nicht geändert). Was als Duplikat oder verworfen markiert ist, zählt nicht als erledigt. Widerspricht ein Ticket einem Meeting (z. B. noch offen, obwohl dort entschieden), nenne es im internen Teil.
2. **Risiken finden.** Was gefährdet Ziel oder Termin? Blockaden, Abhängigkeiten zu anderen, Kennzahlen unter dem Ziel. Nenne zu jedem Risiko, woran du es festmachst (Ticket und Notiz).
3. **Ampel begründen.** Grün: Termin und Ziel halten. Gelb: Es gibt ein Risiko, und es gibt einen konkreten, rechtzeitigen Weg, es zu lösen, auch wenn dafür noch jemand zustimmen muss. Rot: Einen solchen Weg gibt es nicht mehr; ohne Entscheidung über Termin, Umfang oder Budget hält es nicht. Die Ampel steht nie ohne Grund und nächsten Schritt. Der nächste Schritt hat eine Person, die in den Daten genannt ist (Team, Kundin oder jemand, den sie nennen); ist sie nicht erkennbar, schreib „wer: offen“.
4. **Für die Zielgruppe schreiben.** Halte dich an Länge, Ton und Regeln aus `empfaenger.md`. Schlechte Nachrichten zuerst. Für die Kundin nur, was in Tickets oder in Meetings mit ihr steht: Interne Meetings, Urlaube und Lasttests bleiben im internen Teil.
5. **Selbst prüfen.** Steht jede Aussage in den Tickets oder im Kontext? Wenn nicht: streichen oder als Frage an den Menschen markieren.

## Ergebnis

Schreibe nach `output/status-<zielgruppe>-<JJJJ-MM-TT>.md`, Zielgruppe klein und ohne Umlaute (`team`, `kundin`, `geschaeftsfuehrung`):

```
# Status <Projekt>, <Datum> – für <Zielgruppe>

<Text für die Zielgruppe, mit Ampel nur, wenn `empfaenger.md` sie für diese Zielgruppe vorsieht>

---
Für dich, nicht zum Verschicken:
- Ampel: <Farbe> – <Begründung>. Nächster Schritt: <was, wer>
- Belege: <welche Tickets hinter welcher Aussage stehen>
- Unsicher: <was du nicht aus den Daten ablesen konntest>
- Prüfprotokoll: <Runden>
```

## Prüfen mit Prüfagenten (Schleife)

Bevor du den Entwurf zeigst, lässt du ihn prüfen. Starte dazu 2 Subagenten parallel. Jeder bekommt nur, was unten steht, nicht deinen Gedankengang. „Entwurf“ heißt: der ganze Entwurf, auch der interne Teil.

1. **Beleg-Prüfer** – bekommt Entwurf, beide Ticket-Exporte (falls es zwei gibt), die Meeting-Notizen, die du gelesen hast, `context/projekt.md` und `context/empfaenger.md`, dazu die Definitionen aus Schritt 1 und 3 (überfällig, Ampel). Prüft jede Aussage: Steht sie in den Daten oder im Kontext? Ist eine Zahl, ein Datum, eine Frist oder eine Option erfunden?
2. **Testleser in der Rolle der Zielgruppe** – bekommt nur den Text zum Verschicken, seine Zeile aus der Tabelle in `context/empfaenger.md` und die Regeln darunter. Beantwortet: Weiß ich, ob der Termin hält? Weiß ich, ob ich etwas tun muss, und was? Wo bin ich hängen geblieben? Passen Länge und Ton zu meiner Zeile in `empfaenger.md`?

Jeder Prüfagent antwortet mit **bestanden** oder **nicht bestanden** und einer Liste konkreter Stellen.

- Gib den Prüfagenten nur die genannten Inhalte: im Prompt oder als Kopie in einem eigenen Ordner außerhalb des Projekts, den sie allein lesen. Sag ihnen das heutige Datum.
- Ist etwas nicht bestanden: überarbeite den Entwurf und starte **neue** Prüfagenten, damit sie frisch lesen. Hinweise bei „bestanden“ kannst du übernehmen, musst aber nicht. Jede inhaltliche Änderung braucht eine neue Runde, auch nach „bestanden“.
- **Belege gehen vor.** Wünscht sich ein Prüfagent etwas, das nicht in den Daten steht (eine Frist, einen Zugang, einen Grund), erfinde es nicht. Schreib, dass es offen ist, oder nimm es als Frage in den internen Teil.
- Höchstens drei Runden. Danach darfst du nur noch streichen oder abschwächen. Meldet ein Prüfagent in der letzten Runde, dass etwas fehlt, das so im Material steht, nimm es auf und vermerke es im Prüfprotokoll als „nach Runde 3 ergänzt, ungeprüft“. Besteht der Entwurf nicht, zeig ihn trotzdem und nenne, was offen ist.
- Halte die Runden im internen Teil fest: `Prüfprotokoll: Runde 1: … / Runde 2: …`

## Fertig, wenn

(Hinweis für Menschen, die diesen Skill anpassen: Die Kriterien sind Beispiele, nicht vollständig. Ergänzt sie um das, worauf es euch ankommt.)

- der Beleg-Prüfer keine unbelegte Aussage mehr findet,
- der Testleser beide Fragen (Termin, eigene Aufgabe) ohne Rückfrage beantworten kann,
- Länge und Ton zu `empfaenger.md` passen.
