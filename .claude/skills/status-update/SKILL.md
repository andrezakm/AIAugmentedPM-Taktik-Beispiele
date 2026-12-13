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

1. **Lage verstehen.** Lies Ziel, Termin und Startvoraussetzungen aus `projekt.md`. Ordne jedes Ticket ein: erledigt (seit dem letzten Export, falls es einen gibt, sonst insgesamt), in Arbeit, blockiert, offen und überfällig (offen und seit mehr als 7 Tagen nicht geändert).
2. **Risiken finden.** Was gefährdet Ziel oder Termin? Blockaden, Abhängigkeiten zu anderen, Kennzahlen unter dem Ziel. Nenne zu jedem Risiko, woran du es festmachst (Ticket und Notiz).
3. **Ampel begründen.** Grün: Termin und Ziel halten. Gelb: Es gibt ein Risiko, und es gibt einen konkreten, rechtzeitigen Weg, es zu lösen, auch wenn dafür noch jemand zustimmen muss. Rot: Einen solchen Weg gibt es nicht mehr; ohne Entscheidung über Termin, Umfang oder Budget hält es nicht. Die Ampel steht nie ohne Grund und nächsten Schritt. Der nächste Schritt hat eine Person aus `projekt.md`; ist sie nicht erkennbar, schreib „wer: offen“.
4. **Für die Zielgruppe schreiben.** Halte dich an Länge, Ton und Regeln aus `empfaenger.md`. Schlechte Nachrichten zuerst.
5. **Selbst prüfen.** Steht jede Aussage in den Tickets oder im Kontext? Wenn nicht: streichen oder als Frage an den Menschen markieren.

## Ergebnis

Schreibe nach `output/status-<zielgruppe>-<JJJJ-MM-TT>.md`, Zielgruppe klein und ohne Umlaute (`team`, `kundin`, `geschaeftsfuehrung`):

```
# Status <Projekt>, <Datum> – für <Zielgruppe>

<Text für die Zielgruppe, mit Ampel nur, wenn `empfaenger.md` sie für diese Zielgruppe vorsieht>

---
Für dich, nicht zum Verschicken:
- Ampel: <Farbe> – <ein Satz Begründung>
- Belege: <welche Tickets hinter welcher Aussage stehen>
- Unsicher: <was du nicht aus den Daten ablesen konntest>
```

## Prüfen mit Prüfagenten (Schleife)

Bevor du den Entwurf zeigst, lässt du ihn prüfen. Starte dazu 2 Subagenten parallel. Jeder bekommt nur, was unten steht, nicht deinen Gedankengang. „Entwurf“ heißt: der ganze Entwurf, auch der interne Teil.

1. **Beleg-Prüfer** – bekommt Entwurf, Ticket-Export, die Meeting-Notizen, die du gelesen hast, und `context/projekt.md`, dazu die Definitionen aus Schritt 1 und 3 (überfällig, Ampel). Prüft jede Aussage: Steht sie in den Daten oder im Kontext? Ist eine Zahl, ein Datum, eine Frist oder eine Option erfunden?
2. **Testleser in der Rolle der Zielgruppe** – bekommt nur den Text zum Verschicken, seine Zeile aus der Tabelle in `context/empfaenger.md` und die Regeln darunter. Beantwortet: Weiß ich, ob der Termin hält? Weiß ich, ob ich etwas tun muss, und was? Wo bin ich hängen geblieben? Passen Länge und Ton zu meiner Zeile in `empfaenger.md`?

Jeder Prüfagent antwortet mit **bestanden** oder **nicht bestanden** und einer Liste konkreter Stellen.

- Ist etwas nicht bestanden: überarbeite den Entwurf und starte **neue** Prüfagenten, damit sie frisch lesen.
- Höchstens drei Runden. Besteht der Entwurf dann noch nicht, zeig ihn trotzdem und nenne, was offen ist.
- Änderst du nach dem Bestehen noch etwas am Inhalt, prüfe noch einmal. Reine Tippfehler brauchen keine neue Runde.
- Halte die Runden im internen Teil fest: `Prüfprotokoll: Runde 1: … / Runde 2: …`

## Fertig, wenn

Die Kriterien in diesem Abschnitt sind Beispiele, nicht vollständig. Ergänze sie um das, worauf es dir ankommt.

- der Beleg-Prüfer keine unbelegte Aussage mehr findet,
- der Testleser beide Fragen (Termin, eigene Aufgabe) ohne Rückfrage beantworten kann,
- Länge und Ton zu `empfaenger.md` passen.
