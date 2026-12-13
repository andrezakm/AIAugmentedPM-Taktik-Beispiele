# So ist dieser Skill entstanden

Ein Beispiel, kein fertiges Werkzeug. Die Tickets sind erfunden. Bei dir kommen sie aus Jira, Azure DevOps, einem Changelog oder einer Liste. Der Weg ist derselbe: der goldene Dreiklang.

**1. Wie sieht ein gutes Ergebnis aus?**
Höchstens fünf Punkte. Jeder sagt, was sich für die Nutzer ändert, nicht was gebaut wurde. Nichts Technisches. Nichts, was die Tickets nicht hergeben.

**2. Welchen Kontext braucht es?**
- Statisch: wer die Nutzer sind und was sie wissen (`context/projekt.md`), wie lang und in welchem Ton (`context/empfaenger.md`).
- Dynamisch: die erledigten Tickets seit dem letzten Release.

**3. Welche Zwischenschritte helfen?**
Erst filtern, dann übersetzen, dann bündeln. Wer gleich schreibt, bekommt eine umformulierte Ticketliste. Der Übersetzungsschritt ist der Kern: aus „Agent nennt Ansprechperson pro Thema“ wird „Sie erfahren direkt, wen Sie fragen können“.

**Und dann prüfen lassen: Looping.**
Zwei Prüfagenten prüfen den Entwurf: Einer sucht zu jedem Punkt das Ticket, eine liest ihn als neue Mitarbeiterin ohne Technikwissen. Der Skill überarbeitet, bis beide zufrieden sind, höchstens drei Runden lang. So loopt ein Skill, und ihr könnt in der Datei nachlesen, wie das geht. Die Prüfkriterien sind Beispiele, nicht vollständig. Ergänzt sie um das, worauf es euch ankommt.

**Ausprobieren:** `/release-notes seit 2026-12-01`. Dann ändere in `empfaenger.md`, für wen die Notes sind, etwa nur für die Personalabteilung, und vergleiche.
