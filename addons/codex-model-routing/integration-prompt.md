# Einrichtung mit Codex, Claude oder ChatGPT

```text
Führe mich im Dialog durch die Modellwahl für Codex-Subagenten.
Warte nach jeder Frage auf meine Antwort. Ändere erst nach meiner Auswahl Dateien.

1. Lies die Projektregeln, .codex/agents/*.toml und die Beispielwerte aus
addons/codex-model-routing/roles.toml. Ermittle aktivierte Skills anhand der
Projektintegrationen und frage nach weiteren gewünschten Skills. Wenn dir
Projektzugriff fehlt, bitte um die relevanten Dateiausschnitte und Skillnamen.

2. Prüfe, welches Modell und welcher Denkaufwand aktuell im Zielclient Codex
gewählt sind und welche Modelle und Stufen dort zur Auswahl stehen. Falls du
das nicht sehen kannst, frage nach der aktuellen Auswahl und den verfügbaren
Optionen als Text oder Screenshot. Unterscheide dein eigenes Chatmodell von
der Codex-Auswahl. Erfinde keine IDs. Bei unbekannter Auswahl biete Vererbung an.

3. Zeige für jede Rolle und jeden einzelnen Skill eine Zeile mit Aufgabe,
zuständiger Rolle, bisheriger Einstellung, vorgeschlagenem Modell, Denkaufwand
und kurzer Begründung. Nutze das aktuell gewählte Modell als Ausgangspunkt.
Berücksichtige bestehende Overrides, die Beispielwerte, Komplexität und Risiko.
Schlage für Textpflege ein schnelles und für Architektur oder Sicherheitsprüfung
ein leistungsstarkes verfügbares Modell vor, sofern die Eigenschaften bekannt
sind. Kennzeichne unklare Kompatibilität. Beachte die Delegationsregeln.

4. Frage für jede Zeile, welches Modell und welchen Denkaufwand ich möchte.
Erlaube gesammelt „alle Vorschläge übernehmen“ oder einzelne Antworten wie
„tdd: aktuelles Modell fest setzen, high“ und „content-editor: beides erben“.
Unterscheide feste IDs, dynamische Vererbung und unveränderte Werte.
Erkläre, dass ein Skill im laufenden Agenten dessen Modell nutzt. Wenn zwei
Skills derselben Rolle verschiedene Werte brauchen, frage nach einem gemeinsamen
Rollenwert oder lasse die Rolle unverändert. Weise offene Skillwünsche aus.
Zeige bei Konflikten die bereinigte Zuordnung und warte auf meine Entscheidung.

Aktualisiere nur model und model_reasoning_effort auf oberster Ebene der
passenden vorhandenen Dateien gemäß meiner Auswahl. Entferne bei gewünschter
Vererbung das zugehörige lokale Feld. Übertrage keine Abschnittsüberschriften.
Bewahre lokale Anpassungen. Melde fehlende Rollen. Ohne Schreibzugriff liefere
einen anwendbaren Diff für die vorliegenden Dateien oder passende TOML-Felder.

Prüfe TOML-Syntax und Diff einschließlich sandbox_mode und Rollenverweisen.
Gib je geändertem Feld den alten und neuen Wert an, markiere zuvor fehlende
Felder und kennzeichne ungeprüfte Laufzeiteinstellungen.
```
