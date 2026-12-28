# CLAUDE.md – Finanzen (Repo tomhaecker/tomhaecker.github.io)

Startseite „Finanzen“: Gesamtvermögen über Konten, Aktien und Krypto. Reine Seite ohne eigenen Lauf. Hier sitzt auch „Update einspielen“ für alle drei Apps (erkennt Dateien an der ersten Zeile und lädt nur neuere Versionen hoch).

## Aufbau

- `index.html`: Zeile 2 `<!-- Finanzen – Startseite – Version N – TT.MM.JJJJ -->` und `<meta name="app-version" content="Finanzen Version N">` – beide bei jeder Änderung hochzählen.
- `sw.js` (Offline-Zwischenspeicher, eigene Versionsnummer), `manifest.webmanifest`, Symbole.
- Abgleich Handy↔PC: Schlüssel und Secrets werden dabei nie übertragen.

## Bekannte offene Punkte

Siehe `NOTIZEN.md` im Krypto-Repo.
## Für wen und wie

- Der Nutzer heißt Tom. Er arbeitet nur am Handy (Samsung, Chrome) und spricht oft per Sprache ein. Antworte auf Deutsch, kurz und in einfachen Worten, ohne Fachjargon.
- Schreib in jede Antwort Datum und Uhrzeit (Europe/Berlin).
- Am Ende jeder Aufgabe: in 3–5 Sätzen sagen, was geändert wurde, wie getestet wurde und was Tom tun muss (meist: Änderung übernehmen / Pull Request zusammenführen).

## Feste Regeln (immer einhalten)

1. **Versionsnummer:** Jede ausgelieferte Änderung bekommt eine neue, höhere Versionsnummer – auch kleine Fixes. Die Nummer steht ganz oben in der Datei (genaues Format siehe unten), denn die App „Update einspielen“ und „Stand im Repo“ lesen sie dort. Auch die Anzeige in der Kopfzeile der Seite muss die neue Nummer zeigen.
2. **Nichts aus Versehen löschen:** Jeder Knopf, der Daten, Schlüssel/Secrets oder Verbindungen löscht oder zurücksetzt, braucht vorher eine Bestätigung (Funktion `sure()`).
3. **Geheimes bleibt geheim:** Schlüssel nur als GitHub-Secrets, nie im Code. Schlüssel werden nie über den Abgleich Handy↔PC übertragen. Positionen und Beträge bleiben nur auf Toms Geräten. Die Repos sind öffentlich: in `notify.json` und allen veröffentlichten Dateien keine Beträge; Depot-Symbole nur als HMAC-Hash.
4. **Strategien nie umbauen:** Bestehende Strategien bleiben, wie sie sind (zum Vergleich). Neues (z. B. ein zusätzlicher Filter) kommt als **neue** Strategie daneben.
5. **Einheitlich:** Finanzen, Aktien und Krypto sollen gleich aussehen und gleich bedienbar sein (nur eigene App-Farbe). Der gemeinsame Teil für Einstellungen/Updates/Benachrichtigungen ist in allen drei Repos derselbe Code – wird er in einem Repo geändert, muss er in den anderen beiden genauso geändert werden. Bei jeder Änderung, die es ähnlich auch in der anderen App gibt (Aktien ↔ Krypto), Tom vorher fragen, ob sie in beiden Apps kommen soll.
6. **Keine bezahlten Datendienste.** Nur kostenlose, öffentliche Quellen.
7. **Fremde Zweige nicht anfassen:** `bitget-daten`, `kurse`, `hl-daten` werden von eigenen Läufen geschrieben.
8. **Ehrlich auswerten:** Ergebnisse nicht schönrechnen – nach Kosten, wo nötig nach Steuern, Vergleich mit „Halten“, Gegenprobe in zwei Zeithälften. Tom will langfristig Vermögen aufbauen.
9. **Sammeln statt sofort bauen:** Wünsche, die nicht ausdrücklich zum Bauen freigegeben sind, kommen in `NOTIZEN.md`. Eine Aufgabe, die Tom hier startet und die „bauen“ sagt, ist die Freigabe.
10. Kleine Fixes bei Aktien/Krypto möglichst mit dem nächsten größeren Update zusammen ausliefern (jeder Lauf dauert lange). Finanzen-Änderungen dürfen sofort raus.

## Prüfen vor dem Abschluss

- Python: `python3 -c "import ast;ast.parse(open('update.py').read())"`
- JavaScript: alle `<script>`-Blöcke aus der Seite herausziehen und mit `node --check` prüfen.
- Wenn möglich ein Probelauf ohne Netz (`OFFLINE=1`, wo vorhanden) oder mit nachgebauten Antworten. Was nicht getestet werden konnte, Tom ehrlich sagen.
- Arbeiten auf einem eigenen Zweig und als Pull Request vorschlagen. Erst das Zusammenführen in `main` startet den Lauf.

## Berichte

Die App erzeugt Berichte für Claude in Paketen 1–5 (5 = alles). Neue Auswertungen bekommen dort einen eigenen Abschnitt. Wenn du Zahlen aus echten Läufen brauchst, sag Tom, welches Paket er schicken soll.

## Dauerregeln (ergänzt 28.12.2026)
- Daten sammeln: Alles, was abgerufen wird und später nicht mehr (kostenlos) abrufbar ist, wird immer mitgespeichert und über die Zeit gesammelt (eigene Zweige wie hl-daten/kurse; öffentlich nur ohne Beträge/Positionen). Neue Quellen von Anfang an so bauen. Speichern ohne Verlust: nichts wegwerfen oder vergröbern (Minutenwerte bleiben), sondern gepackt speichern (z. B. gzip) und so, dass die Git-Historie nicht unnötig wächst. Wird ein Repo zu groß (Richtwert ab ca. 1 GB), Archive in eigene öffentliche Daten-Repos auslagern, z. B. eins pro Jahr – nur Kurs-/Marktdaten, nie Beträge/Positionen; muss Tom dafür ein Repo anlegen oder einen Schlüssel erweitern, sagt Claude Code ihm das vorher.
- Ehrlich testen: Jede neue Strategie läuft automatisch durch den Ehrlichkeits-Check (Walk-Forward auf ungesehenen Zeiträumen, Zufallsvergleich, Stabilität der Einstellungen, Mehrfach-Test-Strafe) und wird immer nach Kosten und Steuer gerechnet, nie nur brutto.
