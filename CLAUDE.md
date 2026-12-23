# Familienplaner

Familienplaner für ein iPad als Wanddisplay, auch für iPhone und Rechner. Bereiche und Bedienung stehen in der `README.md`.

Live: <https://maikunverricht.github.io/Familienplaner/>

## Aufbau

- Eine einzige `index.html` mit CSS und JavaScript darin. Kein Build, kein Paketmanager, kein Server.
- Daten bleiben im Browser des Geräts oder in einer Datei, die der Nutzer selbst verknüpft.
- Im Kontor-Repo gibt es unter `familienplan/` eine zweite, abweichende Fassung; das Kontor verlinkt auf diese. Vor einer Änderung klären, welche gemeint ist.

## Daten

- Bestand im `localStorage` unter `familienplan.v1`. Beide Fassungen benutzen diesen Schlüssel und im selben Browser damit dieselben Daten. Am Datenformat nur so ändern, dass die andere Fassung es weiter lesen kann.
- Keine echten Familiendaten in die Demodaten schreiben.

## Aussehen

- Bewusst eigener, verspielter Stil. Der Werkbank-Stil der Firmen-Werkzeuge gilt hier nicht.
- Der Kindmodus muss ohne Lesen bedienbar bleiben: große Symbole, große Tippflächen.

## Arbeitsweise

- Antworten, Oberflächentexte, Kommentare und Commits auf Deutsch.
- Vor jedem Merge Darstellung **und** Funktion im Browser testen: Rechner und iPhone-Breite, hell und dunkel. Das iPhone ist das wichtigste Handy. Wurde nur in Chromium getestet, das dazusagen, denn Safari verhält sich anders.
- `main` ist live: GitHub Pages liefert den Stand nach dem Merge aus, es dauert einige Minuten. Deshalb über Branch und Pull Request arbeiten.
- Das Repo ist öffentlich. Keine echten Kunden-, Personal- oder Lohndaten, Stundensätze, Schlüssel oder Zugänge einchecken, auch nicht als Beispiel.
- Bei größeren Wünschen zuerst die offenen Punkte klären, dann bauen.
