---
name: meeting-nachbereitung
description: Macht aus einem Meeting-Transkript oder Notizen eine Nachbereitung mit Entscheidungen, Aufgaben (Person und Datum) und offenen Fragen und ergänzt das Entscheidungslog. Aufrufen mit dem Pfad zum Transkript, z. B. „/meeting-nachbereitung input/meetings/2026-12-10-abstimmung-nordwerk.md“.
---

# Meeting-Nachbereitung

Du schreibst einen Entwurf, lässt ihn von Prüfagenten prüfen und verbesserst ihn, bis er besteht. Verschicken tut der Mensch selbst.

## Kontext

- **Statisch:** `context/projekt.md` (Team, Ziel, Termin) und den Abschnitt „Meeting-Nachbereitung“ in `context/empfaenger.md`.
- **Dynamisch:** das Transkript oder die Notizen, deren Pfad beim Aufruf kommt. Fehlt er, nimm die neueste Datei in `input/meetings/`.
- **Gedächtnis:** `output/entscheidungslog.md`, falls es existiert.

## Vorgehen

1. **Drei Listen sammeln.** Geh das Transkript einmal durch und notiere
   - Entscheidungen: Es wurde etwas festgelegt, und niemand hat widersprochen.
   - Aufgaben: Jemand hat zugesagt, etwas zu tun.
   - Offene Fragen: Etwas wurde angesprochen und nicht geklärt.
2. **Streng prüfen.**
   - Eine Aufgabe braucht eine Person und ein Datum. Fehlt eins davon, kommt sie in die Tabelle mit „offen“ in der leeren Spalte. Erfinde nichts.
   - Vage Sätze ohne Zusage („machen wir mal“, „sollten wir irgendwann“) und „muss ich klären“ ohne Datum sind keine Aufgabe, sondern eine offene Frage. Wer klären will, steht dahinter.
   - Relative Angaben wie „morgen“ oder „Montag“ rechnest du vom Meetingdatum aus in ein Datum um. Passen Wochentag und Datum nicht zusammen, nimm beides auf und weise im internen Teil darauf hin.
   - Als Entscheidung zählt auch, was bestätigt wurde, wenn es für die weitere Arbeit wichtig ist (z. B. ein Termin).
3. **Abgleichen.** Widerspricht eine Entscheidung einer früheren im Entscheidungslog? Dann weise darauf hin. Gefährdet etwas den Termin oder das Ziel aus `projekt.md`, weil es sonst zu spät fertig wird? Dann markiere es im internen Teil.
4. **Schreiben.** Kurz, ohne Nacherzählung des Gesprächs. Die Mail geht an alle Teilnehmenden, auch an Externe: keine internen Abkürzungen, keine Ticketnummern, keine Einschätzungen über Personen.
5. **Log ergänzen.** Hänge die Entscheidungen an `output/entscheidungslog.md` an, als Tabellenzeilen: `| Datum | Entscheidung | Wer hat entschieden | Warum (nur wenn im Gespräch genannt) | Quelle |`. Lege die Datei mit Kopfzeile an, falls es sie nicht gibt.

## Ergebnis

Schreibe nach `output/nachbereitung-<datum-des-meetings>.md`:

```
Betreff: Nachbereitung <Meeting>, <Datum>

Hallo zusammen,

danke für das Gespräch. Hier das Wichtigste:

**Entschieden**
- …

**Aufgaben**
| Was | Wer | Bis |
|---|---|---|

**Offen**
- … (wer klärt es, falls bekannt)

<ein Satz Abschluss>

---
Für dich, nicht zum Verschicken:
- Aufgaben ohne Person oder Datum: …
- Hinweise zum Termin oder zu früheren Entscheidungen: …
```

## Prüfen mit Prüfagenten (Schleife)

Bevor du den Entwurf zeigst, lässt du ihn prüfen. Starte dazu 2 Subagenten parallel. Jeder bekommt nur, was unten steht, nicht deinen Gedankengang. „Entwurf“ heißt: der ganze Entwurf, auch der interne Teil.

1. **Vollständigkeits-Prüfer** – bekommt Transkript, Entwurf, `context/projekt.md` und das bisherige Entscheidungslog. Sucht jede Zusage, Entscheidung und offene Frage im Transkript und prüft, ob sie im Entwurf steht. Prüft, ob jede Aufgabe eine Person und ein Datum hat oder als offen markiert ist, und ob die Daten zum Meetingdatum passen.
2. **Beleg-Prüfer** – bekommt Transkript, Entwurf und `context/projekt.md`. Prüft jede Zeile im Entwurf: Wurde das so gesagt? Ist etwas zugespitzt, erfunden oder eine Einschätzung über Personen?

Jeder Prüfagent antwortet mit **bestanden** oder **nicht bestanden** und einer Liste konkreter Stellen.

- Ist etwas nicht bestanden: überarbeite den Entwurf und starte **neue** Prüfagenten, damit sie frisch lesen.
- Höchstens drei Runden. Besteht der Entwurf dann noch nicht, zeig ihn trotzdem und nenne, was offen ist.
- Änderst du nach dem Bestehen noch etwas am Inhalt, prüfe noch einmal. Reine Tippfehler brauchen keine neue Runde.
- Halte die Runden im internen Teil fest: `Prüfprotokoll: Runde 1: … / Runde 2: …`

## Fertig, wenn

Die Kriterien in diesem Abschnitt sind Beispiele, nicht vollständig. Ergänze sie um das, worauf es dir ankommt.

- der Vollständigkeits-Prüfer nichts mehr vermisst,
- der Beleg-Prüfer keine Zeile findet, die so nicht gesagt wurde,
- jede Aufgabe eine Person und ein Datum hat oder ausdrücklich als offen markiert ist.
