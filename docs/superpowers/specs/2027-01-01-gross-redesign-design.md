# Redesign «Gross»

## Absicht

itsneverlupus ist eine eigene Marke neben samuelming.ch und die Seite ist vor
allem für den Besitzer selbst da. Heute wirkt sie leer, austauschbar und trägt
den alten Portfolio-Look. Neu trägt der Name die Seite: riesig, flächig, ruhig.

## Ziele

- Der Name «its / never / lupus» füllt auf drei Zeilen den Bildschirm.
- Zwei Farben: fast schwarze Schrift (`#17140a`) auf Gelb (`#f5c518`). Ist
  das Gerät auf dunkel gestellt, tauschen die beiden Farben die Rollen.
- Eine Schrift: Familjen Grotesk, mit der Seite ausgeliefert statt von Google.
- Text, englisch: «a home for projects, tools and experiments.» und «the name is
  borrowed from house, m.d., where lupus is almost never the answer.»
- Links: «web, this site» (Repo), `dev@itsneverlupus.ch` (neu auch als Ziel des
  Links) und GitHub.
- Beim Laden gleiten die drei Wörter nacheinander an ihren Platz, zusammen unter
  einer Sekunde. Bei reduzierter Bewegung stehen sie sofort da.

## Nicht dabei

Weitere Projekte, Projektstatus, Spielelemente und ein Link zu samuelming.ch.
Das Favicon bleibt.

Nachtrag: Das Favicon ist inzwischen durch ein eigenes Logo ersetzt, ein kleines
«l» mit Punkt, immer fast schwarz auf gelbem Quadrat. Das gleiche Logo dient als
GitHub-Profilbild, die Link-Vorschau zeigt den Namen gross wie auf der Seite.

## Darf nicht passieren

Nachgebaute Objekte, aufgetragener Arzt-Humor, zusätzliche Schriften oder
Farben, ein Look, der mit dem Portfolio verwechselt wird.

## Ansätze

Verworfen wurden Whiteboard, Beipackzettel, Röntgenbild und Patientenakte
(kitschig, zu viel los). Zur Wahl standen danach «Ruhig», «Terminal»,
«Verfeinert» und «Gross». Gewählt: «Gross».

## Aufbau

- Breite Fenster: links der Name, rechts eine schmale Spalte mit dem Text oben
  und der Linkliste unten. Handys und Tablets im Hochformat: alles in einer
  Spalte, Name zuerst. Ein Handy im Querformat bekommt die zwei Spalten.
- Die Schriftgrösse richtet sich nach Höhe und Breite des Fensters, damit alle
  drei Zeilen sichtbar sind. Nichts läuft seitlich über, auch nicht bei 360 px.
- Links kehren beim Überfahren die Farben um und haben einen sichtbaren Fokus.
- Screenreader lesen den Namen als ein Wort.

## Technik

- Vite ohne Framework bleibt. Einzige neue Abhängigkeit ist die Schrift
  (`@fontsource-variable/familjen-grotesk`).
- Projekte und Kontakte werden weiter in `src/links.js` gepflegt. Neue Projekte
  verlängern die Liste, das Layout muss dafür nicht geändert werden.
- Das README wird angepasst, weil der Look nicht mehr dem Portfolio folgt.

## Abnahme

Build läuft durch. Ansicht hell und dunkel bei 360, 390, 720 und 1280 px sowie
auf einem niedrigen Fenster geprüft, dazu Linkziele, Tastaturfokus und
reduzierte Bewegung. Abgabe als Pull Request, ein Merge auf `main` veröffentlicht.

## Entscheidungen beim Bauen

Genaue Abstände, Zeilenhöhen und Zeitkurven, solange der Eindruck dem
freigegebenen Entwurf entspricht.
