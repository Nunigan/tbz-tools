# tbz-tools

Eigenständige HTML-Übungswerkzeuge für den Unterricht (Technische
Berufsschule Zürich). Wird über GitHub Pages ausgeliefert; die Quelle
der Werkzeuge liegt im (privaten) Unterrichts-Repo `tbz` und wird von
dort hierher kopiert.

- `projektionsmethode-trainer.html` – TZ Kap. 2, sechs Ansichten nach
  Projektionsmethode 1 zuordnen (drehbares 3D-Modell).
- `isometrie-trainer.html` – TZ Kap. 2 (Übungstyp 2.3.3): aus den drei
  Ansichten V, D, SL den Körper isometrisch auf dem Iso-Raster zeichnen
  (Linien von Rasterpunkt zu Rasterpunkt, sichtbar/verdeckt), Prüfung
  mit Rückmeldung (fehlend, überzählig, falscher Linientyp), Lösung und
  drehbares 3D-Modell.
- `skript-aufgaben.html` – TZ Kap. 2.3, die Werkstücke der
  Skript-Aufgaben S. 18–21 als 3D-Modell; Ansichten aufdecken oder als
  Quiz zuordnen (vom Trainer aus verlinkt). Dazu die vier Teile der
  Übung 2.3.3 (S. 24, ISO aus V, D, SL): Lösung ist der Körper selbst,
  zuerst verdeckt, mit Taste für die isometrische Lage.
- `ansichten-zeichnen-loesungen.html` – TZ Kap. 2.5.2 (Skript S. 31,
  Übung «Ansichten zeichnen»): die drei Werkstücke einzeln als drehbares
  3D-Modell, dazu Vorderansicht, Seitenansicht von links und Draufsicht
  als Lösung zum Aufdecken. Modelle und Ansichten stammen aus
  CadQuery-Modellen im Unterrichts-Repo (`musterloesung-werkstuecke.py
  --web`). Direkt-Links: `?teil=2`, `?loesung`.
- `schnitt-trainer.html` – TZ Kap. 2.6 Schnitte: Schnittlinie in der
  Ansicht selbst ziehen (gerade oder mit Stufen, Blickrichtung
  umkehrbar) und sofort den Schnitt A–A und das aufgeschnittene
  Werkstück in 3D sehen (rundum drehbar, auch auf die Unterseite). Fünf
  eigene Werkstücke; Übung 1 «Schnitt zuordnen» (Draufsicht mit
  Schnittverlauf und das ganze Werkstück in 3D), Übung 2
  «Schnittverlauf finden». Reiter «Skript 2.6.3»:
  die vier Teile der Skript-Übungen a) bis d) (S. 34–36) mit den
  Lösungen zum Aufdecken, angeordnet wie auf dem Blatt (Schnitte in
  Projektionslage, verdeckte Kanten, Halbschnitt); auch auf diesen
  Teilen kann man selber schneiden. Die Teile sind Deutungen der
  Skriptbilder wie in der Musterlösung des Unterrichts-Repos
  (`musterloesung-schnitte.py`), die Schnittflächen sind gegen jenes
  CadQuery-Modell geprüft. Direkt-Links: `#zuordnen`, `#finden`,
  `#skript`, `#skript-b`.
- `konstante-beschleunigung-animation.html` – Physik Kap. 2, Bewegung
  mit konstanter Beschleunigung: Fahrzeug, Zerlegung
  x = x₀ + v₀·t + ½·a·t² und die drei Diagramme x–t, v–t, a–t.
- `konstante-beschleunigung-ohne-zeit.html` – Physik Kap. 2, Gleichung
  ohne Zeit v² = v₀² + 2·a·(x − x₀): gesuchte Grösse wählen (v, v₀, a
  oder x), Rechnung mit Vereinfachung und eingesetzten Zahlen, beide
  Wurzel-Vorzeichen, Fahrzeug auf der Strecke, Diagramme v–x, v²–x und
  v–t (Herkunft).
- `schiefe-ebene-simulation.html` – Physik Versuch 1, Wagen auf der
  schiefen Ebene ohne Reibung, Höhe einstellbar; Diagramme s–t, v–t,
  a–t und Messreihe a(h) bzw. a(α).
- `wurf-simulator.html` – Physik Kap. 3, Wurfbewegungen: schiefer
  Wurf mit Vektoren und Diagrammen, zwei Kugeln (waagrechter Wurf und
  freier Fall gleichzeitig), Affenschuss (Ziel fällt im Schussmoment),
  Reichweite gegen Winkel und virtuelles Labor «g bestimmen» auf einem
  unbekannten Planeten.
- `kreisbewegung-simulator.html` – Physik Kap. 3.6, gleichförmige
  Kreisbewegung: v tangential und a_R zum Mittelpunkt mit Diagrammen,
  Herleitung über Δv = v₂ − v₁ (Δt verkleinern, Δv/Δt → v²/r),
  Loslassen (Faden reisst, Ball fliegt tangential; Ziel treffen),
  Messreihen a_R(v) und a_R(r) und virtuelles Labor «Radius bestimmen»
  (Handy in der Salatschleuder).
- `ti-nspire.html` – Physik/Algebra Kap. 0, TI-Nspire CX II-T CAS:
  Tutorial und Trainer in zehn Stationen (Lernen mit Tastenfeld und
  Bildschirm-Nachbau, Üben in drei Stufen mit Aufgaben aus den Skripten).

## TI-Nspire – Tutorial & Trainer

![TI-Nspire Tutorial & Trainer](ti-nspire-screenshot.png)

**<https://nunigan.github.io/tbz-tools/ti-nspire.html>** – den TI-Nspire
CX II-T CAS Schritt für Schritt lernen (Tastenfeld und Bildschirm-Nachbau,
Tasten leuchten auf) und mit dem Gerät daneben üben (drei Stufen pro
Station, Aufgaben mit Zufallszahlen und Rückmeldung zu typischen Fehlern).
Stationen: Start, Rechnen, Terme (CAS), Gleichungen, Variablen,
Trigonometrie, Graphs, Einheiten, Messreihen, Sensoren. Für Berufsschule,
BMS und Gymnasium, erstes Jahr; deutsches Gerätemenü. Eine HTML-Datei,
keine Abhängigkeiten, läuft offline; Fortschritt bleibt im Browser.

**Lizenz:** `ti-nspire.html` steht unter
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.de)
(M. Schmid, Technische Berufsschule Zürich) – frei nutzen, anpassen und
weitergeben, mit Namensnennung und unter gleicher Lizenz. Die übrigen
Werkzeuge in diesem Repo sind vorerst nur für den Unterrichtsgebrauch
freigegeben.

**Mitmachen:** Stimmt ein Tastenweg auf deinem Gerät nicht, fehlt eine
Aufgabe, ist etwas unklar? Bitte ein
[Issue](https://github.com/Nunigan/tbz-tools/issues) eröffnen. Alle
Tastenwege sind gegen das TI-Handbuch geprüft; einzelne Menünummern noch
nicht am Gerät.
