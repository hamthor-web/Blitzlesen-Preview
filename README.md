# Blitzlesen – Pull-Request-Vorschauen

Dieses Repository veröffentlicht Browser-Vorschauen für interne Pull Requests von `hamthor-web/Blitzlesen`.

Im [veröffentlichten Manifest](https://hamthor-web.github.io/Blitzlesen-Preview/manifest.json) stehen die Nummern und vollständigen Commit-IDs der aktuell ausgelieferten Vorschauen. Jede Vorschau liegt im Ordner `pr-<Nummer>/`. Der Workflow entfernt den Ordner beim nächsten Abgleich, sobald der Pull Request geschlossen ist.

Ein Abgleich lässt sich unter **Actions → Blitzlesen-Vorschauen → Run workflow** manuell starten. Die Datei `preview-commit.txt` im Vorschauordner nennt den tatsächlich ausgelieferten Commit. Vorschauen verwenden eine eigene Domain und sind für Online-Tests gedacht.

Ein Testprofil und seine Spielstände sind im Browser von der Produktionsseite getrennt. Beim erneuten Öffnen derselben Vorschau bleibt das dort angelegte Profil erhalten.
