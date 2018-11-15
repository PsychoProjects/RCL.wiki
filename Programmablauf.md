# Überblick
Das Programm versucht dem Versuchsaufbau von Choi et. al. nahezukommen. Leider ist das Programm in deren Artikel nur sehr unzureichend beschrieben, so dass einige Annahmen gemacht werden müssen. Ansonsten wurde auf die Programmbeschreibung aus der Originalliteratur von Raymond, Shapiro et. al. zurückgegriffen (siehe [Literatur & Links](https://github.com/PsychoProjects/RCL/wiki#literatur--links)).

Im Kern geht es aber um die Anzeige einer Stimulus-Sequenz, die folgendem Aufbau entspricht:

![](http://www.pnas.org/content/pnas/109/30/12242/F1.large.jpg)

Es gibt also einen Test und ein Training. Das Programm kann sowohl den Test als auch das Training abbilden.

## 1. Auswahl des Modus
![](https://github.com/PsychoProjects/RCL/blob/master/Documentation/choice_of_mode.JPG)

* Für Pre-Test und Post-Test wählt der **Versuchsleiter** den Modus _Experiment_.
* Für das Training wählt der **Versuchsleiter** den Modus _Training mit hervorgehobener Ziffer_.
* Der Modus _Training ohne hervorgehobener Ziffer_ entspricht einem anderem von Choi et. al. durchgeführten Experiment-Aufbau.

Der Programmablauf ist in allen Fällen der selbe. Nur die Positionierung von T2 und die Hervorhebung von T2 ist im Training anders als im Experiment.

## 2. Anleitung für den Probanden
![](https://github.com/PsychoProjects/RCL/blob/master/Documentation/Instructions.JPG)

## 3. Anzeige der Rundeninformation
![](https://github.com/PsychoProjects/RCL/blob/master/Documentation/lap_info.JPG)

## 4. Anzeige der Stimulus-Sequenzen
Die Stimulus-Sequenzen werden 10 mal angezeigt und anschließend die gesehenen Ziffern abgefragt.

### 4.a Abfrage der Ziffern
![](https://github.com/PsychoProjects/RCL/blob/master/Documentation/ask_t1_t2.JPG)

# 5. Nächste Runde
Bis alle Runden durchlaufen sind, wiederholen sich die Schritte 3, 4 und 4a.

# 6. Feedback
Der Proband erfährt, wie hoch seine Trefferquote war.

# 7. Ende des Programms
