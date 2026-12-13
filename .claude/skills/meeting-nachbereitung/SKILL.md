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
   - Eine Aufgabe braucht eine Person und ein Datum. Fehlt eins davon, kommt sie in die Tabelle mit „offen“ in der leeren Spalte. Sagt jemand nur „wir machen das“, ist die Person offen. Erfinde nichts.
   - Vage Sätze ohne Zusage („machen wir mal“, „sollten wir irgendwann“) und „muss ich klären“ ohne Datum sind keine Aufgabe, sondern eine offene Frage. Wer klären will, steht dahinter.
   - Relative Angaben wie „morgen“ oder „Montag“ rechnest du vom Meetingdatum aus in ein Datum um. Wurde ein Datum im Meeting korrigiert, gilt das korrigierte. Passen Wochentag und Datum dann immer noch nicht zusammen, weise im internen Teil darauf hin.
   - Wurde eine Entscheidung im Meeting später revidiert, gilt die letzte. Die frühere erwähnst du nur im internen Teil.
   - Was nur mitgeteilt und hingenommen wurde (z. B. ein Umfang), steht unter „Entschieden“ mit „Bestätigt:“ davor.
   - Als Entscheidung zählt auch, was bestätigt wurde, wenn es für die weitere Arbeit wichtig ist (z. B. ein Termin).
3. **Abgleichen.** Widerspricht eine Entscheidung einer früheren im Entscheidungslog? Dann weise darauf hin. Gefährdet etwas den Termin oder das Ziel aus `projekt.md`, weil es sonst zu spät fertig wird? Dann markiere es im internen Teil.
4. **Schreiben.** Kurz, ohne Nacherzählung des Gesprächs. Die Mail geht an alle Teilnehmenden, auch an Externe: keine internen Abkürzungen, keine Ticketnummern, keine Einschätzungen über Personen, keine Gründe für Abwesenheiten. Was ausdrücklich als intern bezeichnet oder erst besprochen wurde, nachdem Externe gegangen sind, kommt nur in den internen Teil. Fakten wie Mailadressen nimmst du aus `projekt.md`.
5. **Log ergänzen, nachdem der Entwurf die Prüfung bestanden hat** (oder nach der letzten Runde). Hänge die Entscheidungen an `output/entscheidungslog.md` an, als Tabellenzeilen: `| Datum | Entscheidung | Wer hat entschieden | Warum (nur wenn im Gespräch genannt) | Quelle |`. Lege die Datei mit Kopfzeile an, falls es sie nicht gibt.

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
- … (wer klärt es, nur wenn das jemand zugesagt hat)

<ein Satz Abschluss>

---
Für dich, nicht zum Verschicken:
- Aufgaben ohne Person oder Datum: …
- Hinweise zum Termin oder zu früheren Entscheidungen: … (eigene Einschätzungen als „Einschätzung:“ kennzeichnen)
- Nur intern: …
- Prüfprotokoll: <Runden>
```

## Prüfen mit Prüfagenten (Schleife)

Bevor du den Entwurf zeigst, lässt du ihn prüfen. Starte dazu 2 Subagenten parallel. Jeder bekommt nur, was unten steht, nicht deinen Gedankengang. „Entwurf“ heißt: der ganze Entwurf, auch der interne Teil.

1. **Vollständigkeits-Prüfer** – bekommt Transkript, Entwurf, `context/projekt.md` und das bisherige Entscheidungslog (oder den Hinweis, dass es noch keins gibt), dazu die Regel aus Schritt 4, dass interne Punkte nur in den internen Teil gehören. Sucht jede Zusage, Entscheidung und offene Frage im Transkript und prüft, ob sie im Entwurf steht. Prüft, ob jede Aufgabe eine Person und ein Datum hat oder als offen markiert ist, und ob die Daten zum Meetingdatum passen.
2. **Beleg-Prüfer** – bekommt Transkript, Entwurf, `context/projekt.md` und das bisherige Entscheidungslog. Prüft jede Zeile im Entwurf: Wurde das so gesagt? Ist etwas zugespitzt, erfunden oder eine Einschätzung über Personen?

Jeder Prüfagent antwortet mit **bestanden** oder **nicht bestanden** und einer Liste konkreter Stellen.

- Gib den Prüfagenten nur die genannten Inhalte: im Prompt oder als Kopie in einem eigenen Ordner außerhalb des Projekts, den sie allein lesen. Sag ihnen das heutige Datum.
- Ist etwas nicht bestanden: überarbeite den Entwurf und starte **neue** Prüfagenten, damit sie frisch lesen. Hinweise bei „bestanden“ kannst du übernehmen, musst aber nicht. Jede inhaltliche Änderung braucht eine neue Runde, auch nach „bestanden“.
- **Belege gehen vor.** Wünscht sich ein Prüfagent etwas, das nicht in den Daten steht (eine Frist, einen Zugang, einen Grund), erfinde es nicht. Schreib, dass es offen ist, oder nimm es als Frage in den internen Teil.
- Höchstens drei Runden. Danach darfst du nur noch streichen oder abschwächen. Meldet ein Prüfagent in der letzten Runde, dass etwas fehlt, das so im Material steht, nimm es auf und vermerke es im Prüfprotokoll als „nach Runde 3 ergänzt, ungeprüft“. Besteht der Entwurf nicht, zeig ihn trotzdem und nenne, was offen ist.
- Halte die Runden im internen Teil fest: `Prüfprotokoll: Runde 1: … / Runde 2: …`

## Fertig, wenn

(Hinweis für Menschen, die diesen Skill anpassen: Die Kriterien sind Beispiele, nicht vollständig. Ergänzt sie um das, worauf es euch ankommt.)

- der Vollständigkeits-Prüfer nichts mehr vermisst,
- der Beleg-Prüfer keine Zeile findet, die so nicht gesagt wurde,
- jede Aufgabe eine Person und ein Datum hat oder ausdrücklich als offen markiert ist.
