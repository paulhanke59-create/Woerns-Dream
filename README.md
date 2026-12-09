# Wörns Dream

Ein Escape-Room-Spiel für das Handy, das wie ein Traum abläuft.

Wörns wacht mit mehreren Augenschlägen in einem Zimmer auf. Alles ist verschwommen. Auf einem Zettel steht ein 6-stelliger Code für die Tür, aber ohne Brille kann er ihn nicht lesen. Also muss die Brille gefunden werden.

## Spielen

Die Seite `index.html` öffnen. Für das Handy über GitHub Pages veröffentlichen:
**Settings → Pages → Branch `main`, Ordner `/ (root)`**.
Auf dem Handy lässt sich das Spiel über "Zum Startbildschirm hinzufügen" wie eine App installieren.

- Wischen oder Pfeile: Wand wechseln
- Antippen: Gegenstände untersuchen
- Glitzernde Punkte zeigen noch ungelöste Stellen
- Der Fortschritt wird automatisch auf dem Gerät gespeichert

## Spielablauf

Vier Wände, eine durchgehende Rätselkette:

1. Traumbild ansehen und das Symbolschloss der Nachttischschublade öffnen (Taschenlampe)
2. Schiebepuzzle am Spielzeugroboter lösen (Batterien)
3. Mit dem Lichtkegel das Schattenspiel am Regal lesen (3-stellige Zahl)
4. Zahlenschloss am Koffer öffnen (Uhrzeiger)
5. Spiegelschrift lesen und die Uhr auf die richtige Zeit stellen (Notenblatt)
6. Die Melodie auf dem Glockenspiel nachspielen (zerrissenes Foto)
7. Das Foto zusammensetzen und die Brille unter den Blättern der Pflanze finden
8. Brille aufsetzen, den Zettel lesen und den Code am Tastenfeld der Tür eingeben

Alle Codes, Zeiten und Melodien werden bei jedem neuen Traum zufällig erzeugt.

Geplant: mehr Traumeffekte (Raum verändert sich), Musik, weitere Räume.

## Technik

Eine einzelne `index.html` ohne Abhängigkeiten (SVG-Grafik, CSS-Effekte, Web Audio). Von Oliver Brockhoff.
