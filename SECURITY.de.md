🇩🇪 Deutsch | 🇬🇧 [English](SECURITY.md)

# Sicherheit

## Eine Lücke melden

Bitte **nicht als öffentliches Issue.** Nutzen Sie bei GitHub die private
Meldung: *Security → Report a vulnerability*. Die Funktion ist für dieses
Repository eingeschaltet; was Sie dort schreiben, sieht nur ich.

Dies ist ein Kurs für Anfänger, kein Produkt mit Bereitschaftsdienst. Eine
Antwort kann ein paar Tage dauern. Ein Dankeschön gibt es trotzdem.

## Welche Stände gepflegt werden

Nur `main` und das jeweils neueste Release.

## Angriffsfläche

Die kleinste aller Repositories hier, und das aus einem Grund, der erwähnt
gehört: **dieser Kurs hat keine einzige Abhängigkeit.** Er kommt mit dem aus,
was das JDK mitbringt — kein Build-Werkzeug, kein Framework, nichts zu
installieren. Damit gibt es auch keine Lieferkette, die kompromittiert werden
könnte.

Die Spiele unter [`courses/`](courses/) laufen lokal mit Swing: kein Dienst,
kein Netz, keine Anmeldung, keine Daten von Dritten.

Was bleibt, ist **was der Kurs lehrt.** Er ist dafür gebaut, unverändert
weitergegeben zu werden, und richtet sich an Menschen, die noch nie
programmiert haben. Was hier steht, wird abgeschrieben. Eine echte Meldung ist
deshalb: der Kurs stellt eine unsichere Vorgehensweise als richtig dar.

Dass ein Spiel keine Eingabeprüfung hat, die eine Netzanwendung bräuchte, ist
**keine** Lücke — sofern der Text nicht behauptet, so gehöre es überall.

## Was dafür getan ist

| Maßnahme | Wo |
|---|---|
| Übersetzen, Verweise, Dateipaare und Kapitelform bei jedem Pull Request | `.github/workflows/ci.yml` |
| Keine Abhängigkeiten, nur das JDK | `courses/` |
| Dependabot hält die Actions aktuell; Sicherheitswarnungen, private Meldung | `.github/dependabot.yml`, Repository-Einstellungen |
