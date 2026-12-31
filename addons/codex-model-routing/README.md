# Modellwahl für Codex-Subagenten

Dieses Beispiel ist inaktiv. Kopiere den [Einrichtungsprompt](integration-prompt.md)
in Codex, Claude oder ChatGPT. Der Assistent fragt bei Bedarf nach deiner
aktuellen Codex-Modellauswahl und schlägt für jede Rolle und jeden aktiven
Skill ein Modell und einen Denkaufwand vor. Ohne Projektzugriff kannst du
die relevanten Dateien im Chat bereitstellen.

Beispielantwort für die Auswahl:

> Übernimm die Vorschläge mit zwei Ausnahmen. Für Textpflege möchte ich das
> Modell erben und den Denkaufwand auf low setzen. Für tdd möchte ich das
> aktuell ausgewählte Modell fest eintragen und high verwenden.

Wenn etwa `tdd` und `diagnosing-bugs` beide im selben Backend-Subagenten laufen,
teilen sie dessen Konfiguration. Der Assistent fragt bei abweichenden Wünschen
nach einem gemeinsamen Wert. Die Vorlage konfiguriert Codex-Rollen.

## Beispiel für die Aufgabenverteilung

| Rolle | Beispielaufgabe | Modell | Denkaufwand |
| --- | --- | --- | --- |
| project-manager | Abhängigkeiten planen | geerbt | medium |
| content-editor | Metadaten pflegen | schnell | low |
| backend-developer | API implementieren | geerbt | medium |
| frontend-developer | Formular umsetzen | geerbt | medium |
| qa-engineer | Regression eingrenzen | geerbt | high |
| devops-engineer | Migration planen | leistungsstark | high |
| technical-lead | Architekturentscheidung prüfen | leistungsstark | high |
| security-reviewer | Explizit angefordertes Sicherheitsreview | leistungsstark | high |

„Schnell“ und „leistungsstark“ sind Platzhalter für deine Modellauswahl.
Die [TOML-Vorlage](roles.toml) enthält nur die Denkaufwände.
Jeder Abschnitt bezeichnet eine Datei unter `.codex/agents/`.
Übernimm nur die Felder unter der Abschnittsüberschrift in die jeweilige
Datei, vor `developer_instructions`. Für ein festes Modell ergänze dort
`model = "<Modell-ID>"` mit der tatsächlichen ID.

## Wann wechselt das Modell?

Bei einer kleinen API-Korrektur kann der Hauptagent die Backend-Rolle selbst
übernehmen. Sein Modell bleibt dabei aktiv. Delegiert er eine größere
API-Implementierung an `backend-developer`, gelten dessen Einstellungen.
Bei einer zusätzlichen Architekturprüfung kann `technical-lead` ein anderes
Modell verwenden. Die Auswahl der Rolle allein startet keinen Subagenten.

Ohne eigene Vorgabe gelten die Codex-Standardwerte für Subagenten, üblicherweise
die Einstellungen des Hauptagenten. Prüfe, welche Denkaufwände dein Modell
unterstützt. [Codex-Dokumentation](https://developers.openai.com/codex/subagents/)

Zur [Deaktivierung](deactivation-prompt.md) brauchst du die bei der Einrichtung
ausgegebenen Ausgangswerte.
